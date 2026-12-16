# PLAN-D12-APPROVAL-DURABLE

> 状态：待实施（design approved）
> 日期：2026-12-16
> 主题：审批状态跨重启存活（D1 tier 持久化 + D2 pending marker 消费）
> 范围：`pkg/memory`、`pkg/session`、`pkg/agent`，无前端改动

## 背景

现状（代码实证）：

- **D1 会话档位不落盘**。`/approve always`、`/approve all` 的授权保存在 `approvalHook.sessionRules`（纯内存 `sync.Map` + 6 小时 TTL）。`pkg/agent/approval_hook.go:150` 注释自认 "in-memory, expired rather than persisted — a restart or a quiet half-day re-arms the question"。网关重启后危险命令的授权凭空消失，用户需要重新批准。
- **D2 pending 审批重启即成孤儿**。`memory.ApprovalMarker` 的落盘设施**已存在**（`pkg/memory/approval_marker.go` 的 `WriteApprovalMarker`/`ClearApprovalMarker`/`ReadApprovalMarker`，web 侧 `HandleGetSession` 已能从 marker 恢复卡片）。缺口在于：`pkg/agent/restart_recovery.go` 的 `recoverOneSession` 只处理 turn marker（`session.InflightTurn`），从不读取审批 marker——重启后残留的审批 marker 无人消费，等待中的 turn 被 seal 掉，用户端卡片成为永久孤儿。

两者同根因：**审批状态链不 durable**。

## 目标

一个 PR、两个 commit：

- **D1（opt-in，默认关）**：`/approve always`、`/approve all` 的会话档位落盘，重启后按原 TTL 恢复。
- **D2（无条件）**：重启后消费残留的 pending approval marker——清除孤儿卡，通知里说明「待审批已随重启取消」。

## 关键设计决策

1. **D2 无条件、D1 opt-in**。D2 是纯卫生（清理孤儿卡 + 一句说明，无安全面变化）；D1 改变安全语义（授权跨重启存活 6 小时），必须默认关闭。
2. **不掺 SQLite 收敛**。沿用 JSONL + 文件 marker 的既有范式，与 `approval_marker.go` 同构。
3. **落盘点选唯一生产调用簇，不改 hook 方法语义**。`setAllowAll` / `addSessionRule` / `revokeSessionTiers` 保持纯内存方法，测试面完全不变；持久化集中在 `tryHandleApprovalReply` 的调用点。
4. **幂等恢复**。tier 文件每次变更全量重写；恢复只读不删，连续重启两次不丢状态。
5. **D1 × D2 协同闭环**。persist 开启时，重启被 seal 的 turn 用户重跑命令 → 恢复的 tier 直接自动放行，无需再次审批。

## 改动清单

### Commit 1：D2 — 重启消费审批 marker

| 文件 | 改动 |
|---|---|
| `pkg/session/approval_marker.go` | `ApprovalMarkerStore` 接口增加读方法 `PendingApproval(key) (*memory.ApprovalMarker, bool)`；`JSONLBackend` 转发到 `ReadApprovalMarker`；`SessionManager` 读内存 map |
| `pkg/agent/restart_recovery.go` | `recoverOneSession` 中读取该 session 的审批 marker；若存在且 `StartedAt < recoveryStart`（防误杀本次重启后新生的 waiter）→ 清除；`notify` 生效时通知文案追加「有一项待批准的操作已随重启取消」 |

测试锚点（`pkg/agent/restart_recovery_*_test.go`）：

- `TestRestartRecovery_ClearsPendingApprovalMarker` — 有 marker → 清除 + 通知含取消说明
- `TestRestartRecovery_LeavesFreshApprovalMarkerAlone` — `StartedAt > recoveryStart`（活跃 waiter）→ 不动
- 无 marker 时通知文案与现状逐字一致（防回归）

### Commit 2：D1 — tier 持久化（opt-in）

| 文件 | 改动 |
|---|---|
| `pkg/memory/approval_tier_marker.go`（新增） | 镜像 `approval_marker.go` 范式：`SessionTiers` 结构（`SessionKey`、`Rules map[string]time.Time`、`AllowAllUntil`、`SavedAt`）+ `WriteSessionTiers` / `ReadSessionTiers` / `ClearSessionTiers`；`fileutil.WriteFileAtomic` + `sanitizeKey` + `.tiers.json` 后缀，落 sessions 目录 |
| `pkg/session/` | 暴露 `ApprovalTierStore` 接口（Save / Clear）；`JSONLBackend` 持久化、`SessionManager` 内存兜底——照抄 marker 的双层模式 |
| `pkg/agent/approval_hook.go` | ① `approvalHookConfig` 增加 `persist_tiers bool`（默认 false）；② `tryHandleApprovalReply` 的三个变更点（`setAllowAll` / `addSessionRule` / `revokeSessionTiers` 调用处）后追加落盘调用，经 `approvalMarkerStoreFor` 同款 registry 解析；③ 回执文案：persist 开启时去掉「或重启失效」字样 |
| `pkg/agent/`（启动装配） | 新增 `restoreApprovalSessionTiers(al)`：遍历各 agent sessions 目录 → 读 tier 文件 → 剪除已过期条目 → 灌入 `al.approvalHook.sessionRules`；挂在 `RunRestartRecovery` 调用处旁，**不受** `restart_recovery.enabled` 门控（两个独立开关）；用 `seenStores` 去重防多 agent 同目录双写 |

测试锚点：

- `pkg/memory`：round-trip、空 session key 拒绝、幂等 clear（抄 `approval_marker_test.go` 骨架）
- `pkg/agent`：
  - `TestApprovalTierPersist_RestoreAfterRestart` — 重启后 `ruleActive` 仍为真
  - `TestApprovalTierPersist_PrunesExpired` — 过期条目不恢复
  - `TestApprovalTierPersist_RevokeClearsFile` — `/approve off` 同时清磁盘文件
  - `TestApprovalTierPersist_DefaultOffWritesNothing` — 默认配置下磁盘无 tier 文件（钉住安全默认）

复用现有测试范式：`approvalTestHook`、`al.approvalHook = h` 直挂、`newRestartRecoveryLoop`。

### 文档（随 PR）

- `docs/guides/configuration.zh.md` — `persist_tiers` 一段（默认关、语义、安全考量）
- `docs/design/fork-overview.zh.md` — 功能地图加一行

## 验证命令

```bash
go build ./...
go test ./pkg/memory/... ./pkg/session/... -count=1
go test ./pkg/agent/... -count=1 -run 'Approval|RestartRecovery'
# 收尾全量
go test ./pkg/...
```

## 风险与边界

- **安全**：`persist_tiers` 打开后「always」授权跨重启存活 6 小时——这正是默认关闭的原因，文档必须写明。
- **并发**：tier 文件采用与 marker 同款的原子写；多 agent 同目录由 `seenStores` 去重。
- **旧库兼容**：无 `.tiers.json` 文件即无操作，零迁移。
- **改动量预估**：D2 约 80 行（含测试），D1 约 250 行（含测试），无前端改动。

## 验收标准

1. 默认配置（`persist_tiers` 未设置）下，`/approve always` 后重启 → 该授权失效（与现状一致）。
2. 开启 `persist_tiers` 后，`/approve always` 后重启 → 授权仍在且 TTL 从原始写入时刻计算（不因重启延长）。
3. 任意重启后，残留 pending approval marker 被清除，且通知中包含「待审批已随重启取消」。
4. 重启后新产生的活跃 waiter 不被 recovery 误杀。
5. 全部 `pkg/agent`、`pkg/session`、`pkg/memory` 测试通过，无回归。
