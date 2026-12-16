# AGENTS.md - code-time-tracker 项目记忆与行为约束

> 本文件由 AI 自动维护，人类请勿手动编辑。
>
> 本文件只放**核心边界、触发条件和执行规则**；可复用的领域知识在 `memory-bank/domains/`，
> 历史条目在 `memory-bank/archive/`。AI 工作产物放 `.omp/`，不散落到仓库根目录。
>
> 通用行为（多 agent 协作、Git/PR/issue 规范、证据与评审、语言、资源清理）由全局
> `~/.omp/agent/AGENTS.md` 提供；本文件保留 code-time-tracker 的项目边界与显式覆盖，冲突时以本文件为准。

## 0. 执行顺序

1. **会话开始**：读 `memory-bank/index.yaml` 定位，再读 `AGENTS.md`、`projectbrief.md`、
   `techContext.md`、`systemPatterns.md`、`activeContext.md`、`progress.md` 与命中领域；
   看 `git status --short` 与当前分支，确认未提交改动。
2. **技能**：先列出同类技能，再按任务加载；技能是方法，不替代本文件的硬边界。
3. **计划**：3 步以上建 todo；`>5` 文件、架构/契约变更、需求不清，先写计划并评审，再实施。
4. **实施**：先完整读要改的文件与相邻实现（`src/` 代码、`build.gradle.kts`、`memory-bank/domains/`），
   复用现有模式；不在未理解全局时局部改代码。片段读取无法解决时直接读取整个文件，不反复片段读取同一文件。
5. **验证**：先跑本阶段门禁，再交付；行为变更跑对应测试/命令，边界场景逐项执行，不靠推理代替运行。
6. **收尾**：同步记忆、文档与版本；清理自己启动的资源；交审查材料。没有证据的项写「未完成/待验证」，
   不自行宣布完成。

## 1. 记忆、知识与产物位置

### 1.1 记忆更新

- 每轮结束**立即**更新：任务与最近变化 → `activeContext.md`；版本里程碑 → `progress.md`；
  架构模式/横切规范 → `systemPatterns.md`；技术栈/依赖 → `techContext.md`；
  项目范围/里程碑 → `projectbrief.md`；重大决策过程 → `decisions.md`。
- 更新格式：`[YYYY-MM-DD] - 变更标题` + 文件/影响说明。
- `activeContext.md`/`progress.md` 上限 200 行；溢出先归档到 `memory-bank/archive/`，不丢失事实。
- 编辑记忆必须锚定目标行自身；改完用 `git diff -- <file>` 核对「除预期行外零变动」。
- `memory-bank/index.yaml` 是**纯路径索引**：`files` 为路径列表，`domains` 为领域 → 路径列表；
  不记录行数，只校验路径存在与归属。新增/删除/改名知识文件时同轮更新索引。
- 领域知识按 `memory-bank/domains/<domain>/` 五件套沉淀；单文件 ≤200 行，禁占位、changelog 化、
  把推断当事实。高风险语义（同步协议、数据模型、SQLite schema、统计口径）必须有回源依据；
  代码变化不得直接覆盖这些高风险结论，语义确认归用户。
- 每个领域 `meta.md` 声明核对基线、覆盖范围与已知漂移；按需渐进读取，不一次全读。

### 1.2 AI 产物与文档位置

- `.omp/`：AI 报告、设计、计划、需求、交付、QA、临时研究；根目录只放目录级文件，
  按 `.omp/README.md` 的类型/日期规则归子目录；`.omp/` 已 gitignore，不进 git。
- `.omp/plans/<feature>-plan.md`：实施计划（不带日期，日期写文件内 `Date:` 字段）；
  是项目已定义的计划位置，覆盖全局 `./plans/` 回退。
- `.omp/requirements/<YYYY-MM-DD>/<topic>.md`：交给关联项目的需求报告。
- `.omp/delivery/<YYYY-MM-DD>/<topic>.md`、`.omp/qa/<YYYY-MM-DD>/<topic>.md`、`.omp/design/<topic>.md`：按类型归档。
- `docs/`（尚未建立，如未来创建）只放面向用户的英文项目文档；`README.md` 面向开源用户。
- `memory-bank/docs/` 只保留历史设计快照；当前有效结论沉淀到 `memory-bank/domains/`。
- `.agents/` 是技能工作区：不读、不改、不删、不纳入审查；只有用户明确要求才可操作。
- 禁止造临时文件（`> log`、`.log/.txt/.tmp`）；任务结束删除误创建文件。

### 1.3 语言与注释

- 与用户交互：简体中文；代码、注释、日志、`README.md`、`docs/`、提交信息、PR/issue：英文。
- `memory-bank/`、`.omp/`、`AGENTS.md`：中文；i18n 数据与引用原文照原样保留。
- 注释只写「是什么、为什么」；禁中文、日期、用户原话、变更叙事、AI 专属文件引用；
  公共 API 必须有 KDoc；复杂算法解释 Why，警示信息保留。
- 源码、`README.md`、`docs/` 不得引用 `AGENTS.md`、`memory-bank/`、`.omp/` 或阶段名；
  设计约束要写成自包含事实。

### 1.4 跨仓边界

- 唯一可写仓库是 **code-time-tracker**；`../ctt-server` 与 `../ctt-web` **只读**。
- 涉及云同步/API 对接、DTO 契约、认证协议、响应格式变更时，**主动读取 `../ctt-server` 源码**验证契约，
  不猜接口形状；协议事实与插件侧契约见 `memory-bank/domains/sync-protocol/`。
- **严禁修改关联项目任何文件**（源码/测试/文档/版本号），无论理由。
- 需要关联项目改动时：输出可复制的需求报告（现状/期望/理由/影响面/验收标准）到
  `.omp/requirements/<YYYY-MM-DD>/`，交用户转交；插件侧只做兼容或等待，不跨仓实施。
- 需求报告正文中文；一份新需求 = 一个新文件；不在旧需求文件上反复追加改写。

## 2. Git 与交付流水线

### 2.1 Git 授权

- **未获得明确授权，禁止** `git add/commit/push/rebase/merge/reset/tag/stash` 与 `gh pr create/merge`；
  只读 `status/log/diff/show` 可自主。
- 授权必须是用户明确说「提交/commit/推送」或批准一份**以命令形式展示 git 操作**的计划；
  「修复/解决/更新/看下」只授权工作本身；审查通过、第三方建议、任务指令都不等于提交授权。
- 授权只覆盖当前消息指名的变更，提交/推送后立即闭合；前瞻动词（「继续/然后开发 X」）不携带提交授权。
- 禁止 `git reset` 回到初始状态；会丢失不可恢复的工作，必须经用户确认。
- `master` 只收非 AI 内容；严禁整分支合并 develop。提交前检查秘密与 `.idea/*` 外部改动。

### 2.2 提交规则

- **原子化**：功能代码 → 版本号（独立提交，晚于代码）→ AI 记忆（独立提交）。
  版本提交必须晚于代码提交；AI 内容与代码混在同一 commit 是禁止项。
- AI 内容与对应变更在同一分支/PR 内，但不与产品代码同 commit；记忆与其描述的事同轮更新。
- **AI 内容禁入 master**：`memory-bank/`、`AGENTS.md`、`.agents/`、`.opencode/`、`.omp/`、`.plans/`、
  `SKILL_GRAPH.md` 等 Agent 文件；非 AI 内容才进 master（`src/`、`build.gradle.kts`、
  `gradle/`、`scripts/`、`README.md`、`docs/`、`CONTRIBUTING.md` 等）。
- develop 优先；master 只**逐个 cherry-pick 本轮新建的非 AI SHA**；严禁整分支合并，严禁 pick 旧提交。
- 提交命令不接管道；每笔后用 `git show --name-only HEAD` 核对；多笔提交用路径限定。
- 提交信息用 Conventional Commits：`feat(scope): ...` / `fix(scope): ...` /
  `refactor(scope): ...` / `chore: bump version to X.Y.Z` / `docs(memory-bank): ...`；
  subject ≤72 字符。
- 版本：修复 PATCH、功能 MINOR、破坏性 MAJOR（须确认）；JetBrains 发布制品不使用 `-SNAPSHOT` 后缀，
  开发中版本按变更类型正常推进。纯文档/README 轮不升版本。
- `.idea/*` 的外部改动提交前用 `git checkout -- .idea` 恢复，不得混入功能提交。

### 2.3 工作流

`计划 -> 评审计划 -> 实施（worktree） -> 自测 -> PR -> 独立 review -> 修复 -> 合并 -> 记忆`

- 非 trivial 任务先开 issue：标题写现象/需求，正文用 Summary / Expected / Actual / Evidence；
  类型/优先级用标签，不把 `fix(scope):` 当 issue 标题。
- 分支名统一 `<type>/<kebab-purpose>`（如 `feature/sync-replay`、`fix/migration-recheck`）；
  禁止把 `Rxx`、阶段号或纯 issue 编号写进分支名，编号只放 issue、Project 与计划。
  文档-only 且无冲突可直接在 `develop`。
- develop PR 是增量交付，不跑完整套件；master PR 是阶段交付，标题用该阶段交付物的完整描述性英文
  （禁止 `type(scope):` 前缀，禁止叫 "sync"）。两类 PR 正文都含
  Summary / Verification / Residual risk / Checklist；链接 issue；不按单个提交刷 PR。
- 每个 PR 有 1 个 owner（GitHub assignee），并在正文或评论记录固定角色行：
  `**Fixed roles (process record):** implementer: <name> · reviewer: <name>`；
  reviewer 不得是实施者；返工回到同一 implementer、复审回到同一 reviewer 直到合并。
- 合并前 checklist 必须清零：`gh pr view N --json body | grep -c '^- \[ \]'` 为 0；
  已带未勾项合并的 PR 必须补勾并附证据。
- 本仓库目前没有 PR hygiene workflow；上述标题/正文/角色规则在合并前人工核对，不伪造自动门禁。
- 现有 CI（`.github/workflows/ci.yml`、`qodana_code_quality.yml`）只在 `pull_request` 指向 `master` 时触发；
  develop 走本地门。CI 必须看本次 run，失败/取消都不是绿；合并后用低频率 API 确认 merge commit 的 run。
- 高风险 PR（同步协议、数据模型、SQLite schema、安全、发布）至少两路独立评审；作者不得自行合并。

### 2.4 分支、worktree 与并行

- `develop` 是唯一开发分支（含 AI 内容）；`master` 是生产分支（永远无 AI 文件）。
- 复杂或并行任务使用 `.worktrees/<kebab-purpose>-<role>/`（角色用 `impl`/`review`/`release` 等语义名）；
  任务开始才建，合并/失败/取消后立即 `git worktree remove` 并删临时分支。
- 多个 agent 共用一个 worktree 时写集必须不重叠，主 agent 派发时声明边界；重叠就拆独立 worktree。
- 结束前 `git worktree list` 只允许仍在运行的任务目录；所有分支 clean，最后回到 `develop`。

### 2.5 角色、通知与效率

- **主 agent（路由器/CTO）**：留在 `develop`，负责拆解、分派、验收、PR/issue 协调、计划与记忆；
  不长期占用实现分支，不以自己的结论代替独立评审；先出并行方案再分派。
- **实施 agent**：独立 worktree/分支完成一个可验收小阶段，自己跑门禁、提交并开 PR（仅限已授权批次）。
- **评审 agent**：独立于实施者，只读审查；finding 带文件/行号/规则或可复现命令；修复后由原 reviewer 复核。
- **发布/集成 agent**：只执行已评审合并的主分支同步/发布与回滚，按版本与证据要求执行。
- 每个 worker 必须有显式身份/角色名（implementer、reviewer、researcher、auditor 等）；不得跨角色，
  也不得在未重新分派时接手另一个 agent 的 PR/issue。GitHub 共用账号，因此角色名必须记录在
  PR/issue 描述或评论中；同一 PR/issue 不得由两个 worker 共享或中途换角色。
- 能并行的独立切片不串行；主 agent 不因等待而空转，可同时准备计划、评审、验收或下一项。
  agent 间可用 `agent://` 或 PR 评论直接交互；阻塞时用通知/选项告诉人，并给出中间总结。
- **startup gate**：任务/loop 开始先做并行方案矩阵——lane、issue、worktree、写集、依赖、reviewer、验收；
  矩阵存在前主 agent 不写代码。默认先派 2+ 个互不依赖的 lane；只有单 lane 时说明原因，
  并至少拆出独立 review/test lane。每波完成后重算队列并补派。
- **Issue/PR/Projects**：Issue 是工作项；Project 是看板（Status/Phase 跟踪，不复制 issue 正文）；
  状态同步走 GitHub 事件、Actions 或低频对账，不高频轮询 `gh api`。
  每个可验收小阶段收口时发一次 master 阶段交付 PR（stage-delivery），包含该阶段非 AI 内容，
  不叫 "sync"；纯 AI/文档阶段不发。
- **通知**：阶段完成、长任务开始、PR 合并、阻塞但不需要立刻回答时用 notify；需要用户本人动作时用
  ask 给 2–5 个具体选项。等待用户时继续推进其他不依赖该回答的 lane，不线性空等。
  长任务默认继续；只有可能失控消耗资源或不可逆时才给 Pause / Stop；不得静默重启。
- **自我进化**：同一问题出现 2 次以上，不只修实例：更新 AGENTS/领域规则，或沉淀技能（创建 skill 前先询问用户）；
  写清触发条件与验证方式。新任务先列可用 skill/MCP，再选最贴合的；不重复造已有能力。
- **效率**：交付以可验收阶段为批次；验证按风险分层，日常 develop 用最快本地门，完整套件/Qodana/
  master 校验放 master 阶段交付 PR；finding 汇总后再修、基线核对后再跑；不为「以后可能用」建分支、
  worktree 或看板项。效率不等于省步骤：证据、隐私、安全、回滚不可省。

## 3. 决策、协作与边界

### 3.1 证据与决定

- 外部能力、版本、上游行为、依赖选型、架构与重大决策先取一手证据；记忆与推断只能作为线索。
  不确定时先验证或提问，禁止盲目猜测；用户报告的状态是事实，不再重复验证。
- **禁止擅自修改**：Kotlin/JVM 版本、IntelliJ Platform 版本（2026.1+ / Build 261+）、架构设计、
  数据模型/SQLite schema、`plugin.xml` 配置、依赖版本。只读取不猜测，只实现不决策，有疑问必须问。
- 项目一致性优先：任务需求与现有模式冲突时，先 grep 现有 ErrorCode/命名/Repository/Service 模式，
  以证据和独立评审定夺，不新建第二套约定。
- **「已决」只认用户当场明确说过的话**；计划/记忆/评审里写的「已决」只是记录，不是授权。
- 讨论信号（「为什么/能不能/是否应该/你看呢」）先给分析+方案，确认后才实施；用户用位置/形状描述时，
  先用一句话复述所指再动手。有异议当场说，给理由+替代方案；被驳回后执行并记录分歧。
- 变更溯源：发现与预期/记忆不一致时，先检查 `git diff`/提交历史确认是否用户修改；验证当前业务逻辑，
  用户修改过就更新记忆适应新逻辑，不恢复旧版本。
- 安全/不可逆/数据类变更仍先停下来确认，不因「自主判断」冒险；生产/数据删除类破坏性操作
  必须两路独立 reviewer 取证批准。

### 3.2 决策分级与评审

- 常规、可逆、仓库内改动能由当前 agent 判断；架构、契约、安全、发布、数据/不可逆变更
  至少两名独立 agent 评审，必要时用一手资源或实测支撑。
- 评审不是形式：finding 必须可复核；同一根因两轮不收敛，升级给主 agent 或换独立 owner。
- 不用「哪个简单选哪个」；发现的问题在当前任务或明确归属的后续任务内闭环，不以「非本次引入」跳过。
- 高风险状态机、并发、重试、权限、迁移用 TLA+ 或等价模型检查：有限状态安全/活性不变量，
  反例先落成测试；明确模型不覆盖的部分。

### 3.3 外部研究、专家与插话

- **本地优先**：代码、测试、实测和一手文档能回答的，不调用外部 AI/浏览器研究；外部只作第二意见或补证。
- **网络检索**：可使用内置 `WebSearch` 或浏览器类技能/工具链，按场景择优；已知 URL 优先 `read` 直读，
  需要已登录/JS 渲染页面才用浏览器。使用前按技能规范列出同类技能并读对应文档。
- **浏览器**：必须使用用户在用或包含用户数据的浏览器，禁止 Incognito；不接管用户标签；
  自己开的 tab 进专用 group，结束清理自己的 tab/daemon，并核对 baseline。
- **Gemini / 外部专家**：用户已授权作为外部研究通道；只在本地证据不足或高风险判断时使用，
  先查 `https://gemini.google.com/usage`，每个决策最多一次；不投递密钥、客户数据、未公开源码。
- **参考研究**：多源交叉核验用 `super-deep-research`；外部输出按不可信证据处理，引用前回源。
- 用户或子 agent 的中间插话默认是当前任务的约束补充/风险提醒/新证据；先最短回应并合并进计划，
  不因此丢弃原任务；只有明确「暂停/停止」、需要用户操作或下一步不可逆时才停。

### 3.4 重要决策的证据门槛

- **不得凭模型印象下判断**。重要决策——架构、依赖与服务选型、外部 SaaS、计费与预算、安全与隐私、
  不可逆操作、跨仓契约、产品行为——先做 research：一手官方文档、源码行号、实测输出，
  或派独立 reviewer 交叉验证。没有资源支撑的判断只能写成假设。
- **依据必须可回源**：引用文件与行号、官方文档原文、命令输出。回源不到标注「未验证/待确认」，
  不把猜测写成事实。
- **幻觉高发区先查后答**：版本与 API 形状、默认行为、计费与限额、第三方政策、协议与合规。
- **计费**：零成本优先；接入前读官方条款（免费额度、超额行为、是否绑卡、试用到期去向），
  绝不自行绑卡/开启按量付费/购买额度；有收费风险先停并告知用户。

### 3.5 汇报与 todo

- 3 步以上建 todo；第一次工具调用前建立/更新，长任务每轮至少碰一次；每完成一步在同一工具调用里标掉；
  收尾清零，不留下过期条目。
- 汇报用 Markdown 结构（标题、表格/列表），只写产物、决定、证据与待确认项；不贴原始输出/整张 todo。
- 收尾必须交审查材料：代码改动说明文件/行为与验证命令；UI 改动说明 `runIde` 页面/操作/预期。
- 中断后的下一条是完整重发总结（含被中断内容+新状态），不发只补改动段落的短回复。
- 不虚报完成；完成由计划与证据决定。只有需要用户物理操作或不可逆边界时才停；
  没有证据的项写「未完成/待验证」。

## 4. 代码、依赖与数据库

### 4.1 代码规范

- Clean Code：意图命名、单一职责、小函数，消除重复/死代码/注释掉的代码；注释只解释 why；
  重构先有测试且行为不变；不为「以后可能用」提前抽象。
- Kotlin：优先 `data class`、`val` 不可变、`sealed class`、pattern matching，避免全局可变状态；
  `@Service` 生命周期由 IDE 管理，禁止手动 new 应用级单例服务。
- Swing/EDT：UI 组件必须在 EDT 创建/更新，耗时操作放后台线程（`invokeLater` / `executeOnPooledThread`），
  禁止阻塞 EDT。
- 命名：PascalCase（类）、camelCase（方法/属性）、UPPER_SNAKE_CASE（常量）、全小写（包）。
- 测试：JUnit 5 + AssertJ 多断言链式调用 `.isX().isY().isZ()`，方法名 `shouldX_whenY`；
  覆盖空集合/空关联与边界。
- 编辑前验证（强制）：先读完整文件 → 编辑后 LSP diagnostics → 编译验证 → 运行相关测试。
  禁止在代码中错误使用全限定类名（import 除外）。

### 4.2 依赖管理

- 禁止擅自添加依赖（`gradle/libs.versions.toml`）；添加前必须提供分析（目的、选型理由、影响评估、
  替代方案）并获得用户同意。红线：禁止冗余依赖、重复功能包，优先复用现有依赖。
- 依赖升级：先查官方/BOM 版本；升级后跑 `./gradlew clean build` 验证；失败先定位升级原因或回退该依赖，
  不一次性全升；升级同批更新 `techContext.md` 与版本号。

### 4.3 数据库规范

- SQLite schema 变更**必须**通过 `MigrationManager` 增加迁移脚本，禁止直接修改建表语句破坏已有用户数据。
- **加列迁移必须幂等且失败可见**：先用 `PRAGMA table_info` 判断列是否存在，缺失才执行 `ALTER`；
  被拒绝时复查（另一 IDE 进程可能已加列），复查仍缺失则抛出——禁止把「加列失败」当成「列已存在」静默吞掉；
  建表 SQL 同时含新列（新库直接就位）。
- 数据模型变更（`CodingSession`/`Stats` 等）需同步统计逻辑与 UI 展示。
- `CodingSession` 云同步预留字段（`isSynced`、`syncVersion`）语义不可滥用。
- SQL 变更必须有测试覆盖空库、已有数据、反复迁移、并发被拒的边界。

### 4.4 版本号管理

- 版本单一来源：`gradle/libs.versions.toml` 的 `pluginVersion`（`build.gradle.kts` 通过
  `libs.versions.pluginVersion` 引用）；禁止硬编码其他位置。
- 格式 `MAJOR.MINOR.PATCH`；插件发布制品不使用 `-SNAPSHOT` 后缀。
- 变更规则：Bug 修复 → PATCH+1；新功能 → MINOR+1；破坏性 → MAJOR+1（须确认）。
- 每次代码修改后立即：确定新版本号 → 更新 `pluginVersion` → 同步 README 版本 badge →
  全局搜索硬编码 → 记录 `activeContext.md`。禁止代码变更不更新、跳版本、未经确认升 MAJOR。

### 4.5 同步协议与外部契约

- 云同步已实现（LWW 冲突裁决 + 游标 + 服务端分页 + 批量 upsert + 墓碑 + 失败页重放 + gzip）；
  协议事实、端点、字段、错误语义以 `memory-bank/domains/sync-protocol/` 为准，改动前回源 `../ctt-server`。
- Gson DTO 缺字段走默认值：新字段必须带默认；兼容旧服务端时按 `practices.md` 的 400 回退规则处理。
- 统计口径见 `memory-bank/domains/stats-aggregation/`；重叠区间一律并集合并，
  `TimeRangeUtils.mergeIntervals` 是唯一实现，禁止任何一处退化为简单累加。

## 5. 测试、构建与质量门

- 常用命令：`./gradlew test`、`./gradlew build`、`./gradlew check`；只改测试相关时至少跑对应测试类。
- 构建确定性：签名变更后旧测试字节码可能从缓存/增量编译还原（`rm -rf build` 无效）；
  `compileTestKotlin` 不进缓存 + `kotlin.incremental=false` 已配置；应急用
  `./gradlew test --no-build-cache --rerun-tasks`。
- 覆盖率目标 ≥80%；当前构建未接入 JaCoCo 门禁时，仍按新增逻辑补测并在 IDE/审查中核对覆盖，
  修改行为同步更新现有断言。
- 提交前审查清单：项目一致性（grep 现有模式）、Clean Code（无冗余注释）、测试覆盖、编译通过、
  无回归、覆盖率目标 ≥80%。
- 测试必须断言行为，不 mock 掉正被怀疑的层；新增断言要能红（破坏实现验证变红）；
  不写成恒真或只断言源码文本。
- 行为变更的验证要跑对应命令/测试；边界场景逐项执行；不要用推理代替运行。
- 时间/日期结论必须取自系统时钟（`date -u` / `Date`），不得凭记忆；讨论门禁/窗口时同时写
  UTC 与本地时间以及剩余小时数。
- UI/EDT 改动：用 `runIde` 真实点击/截图验证；只看代码或单元测试不算完成。
- Qodana 结果按真实规则处理；不为了消警告降低工具链或把新问题留在 PR 里。
- 本地绿不等于 CI 绿；CI 只在 master PR 触发，必须看本次 run 的最终 conclusion，失败/取消都不是绿。

## 6. 发布与主分支同步

- `master` 是稳定/生产分支，永远不带 AI 文件；任何 AI 文档/记忆只能在 `develop` 与其分支。
- master 同步：从固定起点只 cherry-pick 本轮新建的非 AI SHA；逐笔核对 `git show --name-only`；
  同步前后检查 `git ls-tree -r --name-only master | grep -E '^(AGENTS|memory-bank|\.agents|\.opencode|\.omp)'` 为空，
  并跑 `./gradlew build` 通过。
- 禁止直接 merge develop、在 master 创建 AI 文件、在 master 提交 `docs(memory-bank)`、
  `git reset --hard develop`、反向 cherry-pick（master→develop）、在 master 直接改代码。
- 事故恢复：立即停止 → 确认污染 → 请用户确认后再处理；禁止静默 reset / force-push 历史。
- 版本发布前：`pluginVersion` 与 README badge 一致；`gradle/libs.versions.toml` 单一来源；
  CHANGELOG/Release notes 如存在需写确切版本与提交。
- **发布包必须注入生产地址**：构建 Marketplace 包时显式传入
  `-Pctt.webUrl=... -Pctt.serverUrl=...`（当前为 `https://ctt.ahogek.com/settings/api-keys` 与
  `https://ctt.ahogek.com/ctt-server`），并在打包前核对 `build/generated/syncConfig/.../SyncWebConfig.kt`、
  打包后解包核对 `SyncWebConfig` 与 jar 内不含 `localhost`；禁止上传带本地服务配置的包。
- 上传 Marketplace 的版本必须与已打 tag 的 `master` commit 一致，选 Stable 渠道；上传后记录版本 id、
  渠道与审核状态（Under review 不是已发布）。
- **阶段性完成必须有 release**：非 AI 产品代码/版本变更合入 `master` 且构建通过后，
  在产出该版本的**确切 master commit** 上打 annotated tag `v<pluginVersion>` 并推送，再发同名
  GitHub Release（英文 release notes，写明变更、兼容性/平台要求与验证）；tag/Release 不可变，
  禁止移动、删除或复用已发布 tag；tag 不得指向 develop、AI 提交或之后仅 CI/文档的 master commit。
- 纯 AI/文档/规则变更不创建产品 release；若某版本只有文档变更，不重复打 tag。
- 历史缺失的 release 不伪造内容；只对当前可验证的 master 版本补发，发布前检查
  `git tag --list`、`gh release list` 与 `git show master:gradle/libs.versions.toml`。
- 发布/同步证据必须对应当前 commit；旧版本证据不能当当前代码证明。

## 7. Agent 边界与资源清理

- 审查/调查类子任务严格只读：禁 `--fix`、禁格式化、禁写文件；验证只用只读检查。
- 使用过资源必须关；持续服务后台静默启动、日志单独输出；收尾核对并报告残留。
- 只杀自己启动的进程：启动时记 PID；禁按端口/名字 `pkill`/`killall`；归属不明就留着并报告。
- 浏览器任务按 §3.3：用户真实 profile、专用 group、只操作自己的 tab、结束清理并核对 baseline；
  禁止关闭 Docker Desktop、用户容器或用户自己的浏览器标签。
- 截图保存至 `/Users/ahogek/Pictures/screenshots/`。
- 仅用户本人可做：密码、OTP/验证码、Passkey/生物验证（Touch ID 等）、账号控制台授权/危险确认、
  支付或不可逆操作的最后确认。需要时给最小步骤与选项，不索要凭据。
- 其余一律自己做：注册第三方账号（OAuth 点击授权）、点同意/继续、导入仓库、生成 token、改设置、填表、
  导航——凡是握鼠标点几下能完成且已有登录态或走 OAuth 点击通过的，全部由 AI 用浏览器工具完成。
- 能自己验证就自己验证：`computer`、截图、读图、`chrome-devtools` 与无头浏览器都是可用手段；
  不要交给用户看页面效果。
- `.agents/` 技能区不读不改；`.opencode/` 不再作为项目 agent 入口；`.omp/` 不进 git；
  worktree、临时文件、测试 profile 用完即清。
- 递归/重复问题：同一问题解决 2 次以上，沉淀为领域规则或 skill（创建 skill 前先询问用户）。

## 8. 规则维护

- 新规则写入最接近的执行段落，不新增 `Rxx` 编号，也不保留历史编号映射。
- 规则变更同轮更新 `memory-bank/domains/ai-workflow/meta.md` 的核对基线，并在变更说明里写清影响面。
- 规则与实现冲突时，以代码和用户当场明确指令为准；记忆与计划只能作为待验证线索。
- 删除规则前先确认没有被其他记忆/计划/技能引用；有引用则先迁移到新章节。
- `memory-bank/index.yaml` 的路径与领域映射必须与目录同步；索引本身不是事实，只是定位。

## 9. 工具链

- Kotlin/JVM 25；Gradle Kotlin DSL + IntelliJ Platform Gradle Plugin；SQLite + Gson；JUnit 5 + AssertJ；
  Qodana。工具链版本以 `gradle/libs.versions.toml`、`gradle.properties` 与 `build.gradle.kts` 为准。
- 构建/测试优先用 `./gradlew`；IDE 侧真实运行用 `runIde` 或项目已配置的 run configuration。
- `memory-bank/techContext.md` 记录技术栈与依赖变更；工具行为异常先查证据/日志，不凭记忆猜版本。

## 执行流程速查

会话开始 → 读 index/记忆/命中领域 → 建 todo → 计划（>5 文件/架构变更先评审）→ 实施 → 自测 →
review 修改 → 提交推送（已授权）→ PR（如需）→ review PR → 合并 → 同步记忆/版本 → 清理资源 → 汇报。
