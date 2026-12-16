# Project Brief

> 项目目标与范围

## 目标

JetBrains 平台插件：自动追踪编码时间并提供可视化统计分析，数据完全本地存储，注重隐私。

## 核心价值

- **全自动追踪**：无需手动操作，编辑器键鼠活动自动记录
- **数据隐私**：数据完全本地存储（SQLite），不上传任何数据
- **可视化**：工具窗口 + 状态栏 Widget 实时展示今日/本周/本月/本年统计

## 范围

- 当前版本：0.22.2（`gradle/libs.versions.toml` → `pluginVersion`）
- 目标平台：JetBrains IDE 2026.1+（Build 261+）
- 云同步：**已实现**（A–E 阶段，0.17.0 起；0.20.0 分页 + 批量 upsert；0.21.x 会话级 IDE 元数据；0.22.0 失败页重放 + gzip）——可选功能，对接自托管 [ctt-server](https://github.com/AhogeK/ctt-server)；协议与契约见 `memory-bank/domains/sync-protocol/`

## 用户故事

- 作为开发者，我希望 IDE 自动记录编码时间，无需手动操作
- 作为开发者，我希望在状态栏和统计窗口看到今日/本周/本月/本年编码时长
- 作为开发者，我希望数据只存在本地，不被上传（云同步为显式可选）

## 里程碑

- [x] v0.8.10：状态栏与统计页时间显示一致性修复（2026-03-17）
- [x] 云同步 A–E 全阶段（0.9.0 → 0.20.1）：详见 `progress.md` 版本里程碑表
- [x] ctt-server 契约跟进（0.20.0 分页 + 批量 upsert；0.21.x IDE 元数据；0.22.0 失败页重放 + gzip）
- [x] 例行依赖升级（0.22.1）
- [x] 0.22.1 发布：tag `v0.22.1` + GitHub Release；0.22.2：商店元数据修正 + tag `v0.22.2` + GitHub Release
- [ ] 0.22.2 JetBrains Marketplace 审核通过并公开（已上传 Stable 渠道，Under review）
- [ ] 下一阶段：待用户指示（无进行中计划）
