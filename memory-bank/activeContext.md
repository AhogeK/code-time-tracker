# Active Context

## [2026-12-17] - Marketplace 发布（版本 0.22.2）

- 商店页现状（发布前核对）：仅 0.8.10（251.0+，2025.1/Java 21 文案）；缺少 Cloud Sync 功能条目、隐私描述"never sent to external servers"与可选同步矛盾、changeNotes 仍为 "Initial version"
- 元数据修正：`plugin.xml` 增加 Cloud Sync 条目并改写隐私边界（本地 SQLite；同步可选且只连接用户配置的自托管服务）；`build.gradle.kts` changeNotes 改为真实更新说明；服务端地址 tooltip 改为生产示例；版本 0.22.1 → 0.22.2（v0.22.1 tag 已发布，不可移动，新增 PATCH）
- 发布地址核对：官网 `https://ctt.ahogek.com/`（ctt-web 与 ctt-server 同源，API 前缀 `/ctt-server`）；`-Pctt.webUrl=https://ctt.ahogek.com/settings/api-keys`（API Key 页，未登录会带 redirect 跳登录）、`-Pctt.serverUrl=https://ctt.ahogek.com/ctt-server`
- 线上路径实测：`/api/v1` 全部 6 个插件调用（ApiKey 探测、devices GET/POST、sync pull/push、users/me）以无效 key 探测均返回 `401 AUTH_003`（服务端响应）；错误上下文路径落到 SPA 200，确认路径直达 API
- 产物核对：`buildPlugin` 以生产属性构建，解包 `SyncWebConfig` 为生产 URL、jar 内无 localhost 字符串；147/147 测试通过；包 `code-time-tracker-0.22.2.zip` sha256 `abae939963c521cd9d1ca8c90db34bc9018da22e0794cb1ee86093ab6114c5b7`
- 提交：develop `d2e9231`（元数据/提示）+ `1c84410`（0.22.2）；master cherry-pick 为 `673ceea` + `3172b2f`；tag `v0.22.2` + GitHub Release
- Marketplace：Stable 渠道上传成功，版本 0.22.2（id 1237883，Compatibility 261.0+，13.04 MB，What's New 已更新），状态 **Under review**（人工审核，等待 JetBrains 审核通过，期间公开页仍显示 0.8.10）
- 规则补充：AGENTS §6 新增发布包必须注入生产地址并解包核对；禁止上传 localhost 配置包

## [2026-12-17] - 例行依赖升级与发布收尾准备（版本 0.22.1）

- 检测：`./gradlew dependencyUpdates`（release 通道）→ 可升级项 gson、sqlite-jdbc、Kotlin、IPGP、ben-manes、Gradle wrapper；JDK 25.0.5.1 已是 LTS 线内；IntelliJ 编译平台 2026.1（sinceBuild 261）按项目边界不升级（pluginVerification 已含 2026.2.6）
- 分层升级并逐层 `clean build`（147/147 全绿）：gson 2.14.0→2.15.0 + sqlite-jdbc 3.53.4.0→3.55.0.0 → IPGP 2.19.0→2.20.1 + ben-manes 0.64.0→0.67.0 → Gradle wrapper 9.8.0→9.9.4 → Kotlin 2.4.20→2.5.0（2.x 内小版本，无需确认）
- 关联项目已发布：ctt-server 最新 tag `v0.125.4`（appVersion 0.125.10）已含 `replayFromChangeId` 与 IDE 元数据字段；ctt-web `v0.80.3`；插件侧协议兼容无回归
- 记忆/计划同步：implementation-plan Phase 3 服务端项完成；sync-protocol meta/references 更新 replay 落地状态；新增 `.omp/plans/dependency-upgrade-plan.md`；版本 0.22.0 → 0.22.1（PATCH）；README badge、techContext、progress 同步
- 发布：v0.22.1 tag + GitHub Release 已创建；补发 0.9.0–0.22.0 历史版本不在本次范围

## [2026-12-17] - AGENTS 架构落地（文档/规则重构）

- 按 ctt-web 与全局 AGENTS 方案重构本仓库规则：`AGENTS.md` 从旧编号制改为按执行阶段分节（§0–§9），移除历史编号与映射
- 新增 `memory-bank/index.yaml`（纯路径索引，不记行数）与 `memory-bank/domains/ai-workflow/` 五件套，记忆/提交/跨仓/资源规则沉淀进领域层
- 同步更新 activeContext/decisions/domains 中的旧编号引用；`.omp/README.md` 指向新章节；移除过时的 `.opencode` 命令；`.gitignore` 忽略 `.worktrees/`
- 文档/规则变更，不升 `pluginVersion`；随本轮依赖升级一并提交（代码 → 版本 → 记忆分开）
- 发布状态：master 已是 0.22.0；历史 v0.8.10 之后 0.9.0–0.22.0 没有 tag/GitHub Release；AGENTS §6 与 ai-workflow 已补 release 硬规则，后续 v0.22.1 / v0.22.2 按规则发布（不得把 AI/文档提交打进 tag）

## [2026-11-06] - pull 失败页重放 + 响应 gzip（版本 0.22.0）

- **问题**：服务端交付页之前就推进 watermark，普通 pull 的 `queryCursor = max(watermark, client)` 会跳过客户端应用失败的页——数据丢失；插件侧无页级重试（apply 失败即结束本轮），下一轮也拿不回该页
- **重放**：`SyncPullRequest.replayFromChangeId` + `SyncCoordinator.pullPage`，每次 pull 恒发本地游标（服务端 `min(replay, watermark)` 读取、`nextCursor` 不回卷）；进程被杀也能续上，无需新增持久化状态
- **兼容**：旧服务端不识别该字段（Jackson 2 默认 400 / Jackson 3 忽略）→ 同轮回退为不带字段的请求；只有 400 消息点名 `replayFromChangeId` 才暂停重放，且 1 小时后自动重探（混部发布不会永久失能），其它 400 只回退
- **收口**：首拉/翻页/reconcile 统一走 `pullPage` → `sendPull`，吊销自愈（404 COMMON_002 → 重注册 → 重试同一请求）覆盖所有取页点（此前只有首拉有）
- **gzip**：每个请求带 `Accept-Encoding: gzip`；按响应 `Content-Encoding` 解压 + UTF-8 解码；解压失败归 UNKNOWN。首次全量 53 MB → 约 7 MB（稳态页 <2 KB 不压缩）
- **测试**：+8（重放起点、400 回退、探测过期重试、翻页吊销自愈、请求体字段出现/缺省、gzip 解析、Accept-Encoding、损坏 gzip 归类），147/147
- **构建确定性**：签名变更后旧测试字节码会从构建缓存/增量编译还原（`rm -rf build` 无效）→ `compileTestKotlin` 不进缓存 + `kotlin.incremental=false`（`--info` 验证 NON_INCREMENTAL_COMPILER）；AGENTS §5 与 practices 已记录
- **审查修复**：README 折叠块缩进回归、普通 pull 请求构造三处重复、变量命名与"每进程一次"文档不符、缺请求体序列化断言——均已修
- **服务端事实**：2026-11-06 核对时 replay 字段仅在 `../ctt-server` 工作树；2026-12-17 复核：ctt-server 正式发布（tag `v0.125.4`）已含该字段与 IDE 元数据；插件对旧服务端的 400 回退仍保留以兼容未升级实例
- 版本 0.21.2 → 0.22.0（MINOR，协议能力新增）

## 已归档（2026-08-27 ~ 2026-09-26）

> 见 `memory-bank/archive/2026-11-06-activecontext-2026-08-09.md`（原文保留，归档规则）

## [2026-10-26] - .omp 产物归档：按类型 + 日期分目录（无代码变更）

- 根目录 14 个文件 → `delivery|requirements|qa/<YYYY-MM-DD>/`（日期取 mtime），移动前后逐文件核对字节数与 SHA-256 全一致；新增 `.omp/README.md`（布局/命名唯一权威 + 旧→新迁移表）；AGENTS §1.2 与 activeContext 的 `.omp/` 引用同步；`memory-bank/archive/` 旧路径保持不变（只写不改）；顺带按提交日校正三条记忆日期（0.21.x=10-26、0.20.4=09-26、规则吸收=09-15）

## [2026-10-26] - 会话级 IDE 元数据（0.21.0 发送 / 0.21.1 pull 侧补齐）

- **需求（ctt-web）**：IDE 从"设备注册展示字段"改为每条会话自带：`CodingSession.ideVersion` + SQLite `ide_version`（幂等迁移）+ `SyncSessionMapper` 逐会话发送 `ideName/ideVersion`；deviceId 与注册路径不变
- **push（0.21.0）**：模型、MigrationManager、SessionRepository（8 处 SQL/映射）、TimeTrackerService、DataExportImportService（报告未覆盖：导出/导入需携带，否则丢字段）、SyncSessionDto、Mapper；`ide_name/ide_version` 属会话身份字段（`ON CONFLICT` 不更新）
- **pull（0.21.1）**：`SyncChangeDto` 增可选 `ideName/ideVersion`；applier 新建行优先采用服务端值、缺失回退本地——服务端未上线时行为不变
- **服务端**：当时未实施（DTO/表无 IDE 字段）。2026-11-06 更正：当时"Jackson 忽略未知字段"是推断而非验证——服务端若由 Jackson 2 默认 mapper 反序列化会 400，Jackson 3 才默认忽略；插件现对 400 做回退（见 0.22.0 条目）
- **测试**：+8（push 6 + pull 2），红-绿通过，138/138；坑：Kotlin 签名变更后 `clean test` 仍可能命中陈旧 class（`NoSuchMethodError`）→ 当时用 `rm -rf build`，2026-11-06 更正为 `--no-build-cache --rerun-tasks`（缓存会放回旧测试类）
- **迁移加固（0.21.2）**：加列改为"先查列 → 缺失才 ALTER → 被拒后复查（并发 IDE 场景）→ 仍缺失必抛出"；只读库测试证明加列失败不再被静默吞掉；测试 139/139
- 版本 0.20.4 → 0.21.0（MINOR）→ 0.21.1（PATCH，补完 pull 侧）→ 0.21.2（PATCH，迁移加固）；AGENTS §5 增"签名变更后陈旧编译"预防；`.idea/*` 删除属外部改动，已恢复不入提交
