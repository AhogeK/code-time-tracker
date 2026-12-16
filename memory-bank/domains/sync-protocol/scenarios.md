# sync-protocol — scenarios

## 服务端发布新版本，要对接插件侧

1. 读 `../ctt-server` 对应源码（只读）核对契约：端点、DTO 字段、默认值、边界语义（AGENTS.md §1.4）
2. 判断兼容性：新字段必须能给旧插件安全默认（如 `hasMore: Boolean = false`——缺字段 = 单页）
3. 检查失败语义变化：新错误码 → `SyncErrorMapper` 映射；新 4xx/5xx → 用户提示
4. 实现 + 测试（新 DTO 默认值用例、循环/边界用例）
5. 更新本领域 `references.md`（契约表）与 `meta.md` 核对基线

## 同步失败排查（设置页显示错误 / 数据未收敛）

| 症状 | 检查 |
|---|---|
| `Cannot reach the server` | 地址、网络、`SyncHttpClient` 超时；429 退避是否生效 |
| API key 类错误 | `SyncErrorKind` 映射是否正确（401/403 分支） |
| 设备 404 | 是否触发自愈（重注册+重试）；key 与设备绑定关系 |
| 拉取停在半路 | 游标值 vs 服务端 watermark（缺口=失败页被跳过，见 principles #3）；`lastSyncError` 消息 |
| 数据来回翻转 | LWW 链（delete→serverVersion→clientVersion→clientModifiedAt）；两边 clientVersion 是否递增 |
| 换绑后统计串号 | owner 过滤是否生效（`owner_user_id = ? OR IS NULL`）；换绑 reset 是否执行 |

## 修改分页循环 / 游标逻辑

- 保持顺序：apply 本页 → `setPullCursor` → 下一页
- 保留卡死护栏（`hasMore && nextCursor <= cursor` → Failure）
- 保留异常 → Failure 转换（不得穿透）
- 所有取页（首拉/翻页/reconcile）都走 `pullPage`；不允许绕过（重放、回退、吊销自愈都在那里）
- 测试：多页推进、中途失败停成功页、缺 hasMore 单页、护栏触发

## pull 页应用失败 → 重放（0.22.0 起）

- 症状：设置页出现 `Failed to apply the pull page starting at cursor N (X changes): ...`
- 原因：该页在本地 apply/持久化失败；服务端 watermark 已越过该页，普通 pull 不会重发
- 现状：`pullPage` 每次 pull 都带 `replayFromChangeId = 本地游标`，下一轮从该页起点重读；游标停在最后成功页（principles #2/#3）
- 旧服务端：400 且消息点名 `replayFromChangeId` → 同轮回退并暂停重放 1 小时；其它 400 只回退不暂停
- 排查：消息里的 cursor + 变更条数 → 查服务端该 changeId 范围的数据（坏时间戳/DB 错误）；不要用"跳过失败页"来修——那是主动丢数据

## 改 SessionRepository 同步写路径

- 批量 upsert 单事务（`autoCommit=false` + `addBatch` + `executeBatch` + 单 `commit`），失败**抛出**（游标才不会前进）
- `ON CONFLICT` 字段表：更新业务字段 + `is_synced=1` + `synced_at` + `sync_version` + `owner_user_id` + `is_deleted=0`；**不动** `session_uuid`/`user_id`/`platform`/`ide_name`（保持原行身份）
- 逐条 API 已被批量版替换（clean cutover），新调用方一律用 `upsertSyncedSessions`

## applier 增删操作顺序

- upsert 缓冲为**连续段**批量写；DELETE 前必须先 flush（同页 `upsert A → delete A` 的顺序语义）
- 同 uuid 多条 upsert：缓冲内按序执行，后者覆盖前者（与逐条语义一致）
- 变更无 sessionUuid → 跳过（契约字段缺失的降级）

## 一次同步轮次的完整时序（修改 `doSyncOnce` 前必读）

```
读取本地游标
 ├─ 首轮 pull（每次带 replayFromChangeId=游标；404 → 重注册 → 重试一次；400 → 去字段重试）→ pullAndApplyPages（分页直到 hasMore=false）
 ├─ getDirtySessions → 分批 push（每批 500）
 │    └─ 每批：404 → 重注册重试；成功 → markSynced；失败 → 记录首个错误
 │         └─ 任一失败 → 返回 Failure（dirty 保留）
 ├─ reconcile pull（从首轮最终游标）→ pullAndApplyPages
 └─ setLastSyncAt → Success（UI 刷新经 messageBus）
```

## Push 返回 400 VALIDATION_ERROR（确定性失败）

症状：设置页持续显示 validation 错误；某个 push 批永不收敛，但**其他批正常**（push 循环不中断）。

判断与处置：

- 确定性错误——重试必复现，**不要**当瞬时错误处理（不要加循环重试/退避）
- 排查本地数据：`SELECT COUNT(*) FROM coding_sessions WHERE is_synced=0 AND (language IS NULL OR TRIM(language)='' OR LENGTH(language)>50 OR project_name IS NULL OR TRIM(project_name)='' OR LENGTH(project_name)>255)`
- 当前架构行为（改动前先读 `SyncCoordinator.doSyncOnce`）：批失败记录首个错误、**继续后续批**；存在失败批时本轮 `return Failure`（跳过 reconcile pull 与 `lastSyncAt` 更新）；失败批保留 dirty → 每轮同步重试一次（间隔 5 分钟起，非紧循环）
- **不要**用"跳过违规会话"来修——那是主动丢数据；先定位违规行的来源（生产路径见 `TimeTrackerService` 的 `project.name` / `fileType.name`）
- 边界值现状（2026-09 核查）：真实数据零违规，宽度上界（255/50）距实际取值（max 19）余量充足

## 换绑 / 解绑账号

- 换绑（serverUserId 变化）：`resetForUserSwitch()` —— 清游标、旧会话 markAllSynced、清 serverUserId/statsOwner
- 绑定：注册设备成功 → 解析 `/users/me` → 设 statsOwner → 触发初始同步
- 解绑：清除 key 与设备状态；本地数据保留（不删）
