# CHANGELOG

## 2.1.0 — 2026-12-18（第二轮架构审计与运行时修复）

> 对抗式审查后的针对性修复，不推翻 2.0.0 文件体系；分支 `feature/golden-judgment-v2-rebuild`。

### Fixed（修复）
- **Frontmatter**：`description` 从 `metadata` 嵌套提升为顶层字段（2.0.0 实际 YAML 解析发现顶层无 description）；`version`/`author`/`license` 改扁平字段，`name` 与目录名一致。
- **运行时加载链**：新增 `architecture/runtime-load-chain.md`（N0–N7 逐节点契约）；SKILL.md 新增 §5 加载链表与 5 条硬门；补齐 `quality/active-invocation-control.md`、`methods/activation-rules.md`、`methods/cross-engine-invocation-matrix.md`、`quality/anti-shortcut-rules.md`、`quality/output-validation.md`、`architecture/module-registry.md`、模块文件与模板的显式读取节点；读取失败按"硬阻断/软降级"统一格式声明。
- **M02 判断基线默认行为**：由"默认可跳过"改为"判断类任务默认启用·渐进获取"（已表达直接提取；未表达且影响判断只问 1 个关键问题；明确跳过记 skip_reason；拒答/不答保留未知不编造）；T02 增加 partial/refused/提问记录/对下游影响；同步 registry、dynamic-routing、dependency-map、SKILL、README、测试。
- **方法跨引擎调用**：新增 `methods/cross-engine-invocation-matrix.md`（10 方法 × 判断/执行引擎用途/输入/输出/区分点）；activation-rules 增加引擎判别；M06/M07/M08/M09/M10 与全部 method.md 建立指针。
- **方法架构补强**：重写 `critical-path`、`prioritization`、`risk-register`、`acceptance` 为可执行步骤 + 可勾选质量门槛 + 反例；其余 6 个方法补跨引擎用途行。
- **模块测试**：补齐 M01、M07、M09、M10、M11 五个独立模块测试（含输入/读取文件/预期/实际原始输出/判定/修复/回归）。
- **测试可复核性**：TEST-REPORT 增加证据等级与原始记录路径；新增 `tests/raw/round2/` 保存独立上下文子 Agent 的原始输出；2.0.0 的无原始记录测试如实降级标注。
- **T22 状态快照**：新增 `loaded_files` 与"加载缺口"字段，作为加载链可核验证据。

### Added（新增）
- `architecture/runtime-load-chain.md`
- `methods/cross-engine-invocation-matrix.md`
- `tests/module-tests/M01.md`、`M07.md`、`M09.md`、`M10.md`、`M11.md`
- `tests/raw/round2/`（独立上下文行为测试原始输出）
- `rebuild-audits/04-round2-architecture-audit.md`、`05-round2-change-list.md`

### Changed（变更）
- SKILL.md 主入口重排为 N0–N7 强制节点 + 硬门条款；"简单直答"若含建议/方案/计划/风险/分类/因果判断须升级为实质任务。

## 2.0.0 — 2026-12-18（架构重构）

> 独立分支 `feature/golden-judgment-v2-rebuild`，旧版 1.x 保留在 `main`（原始 commit `e3fb745`）。
> 不是版本升级，而是系统级重构：目标架构来自 Golden Judgment 2.0 重构架构包（ZIP），旧版作为资产来源经审查后迁移。

### Added（新增）
- **主入口 `SKILL.md`**：100 行调度规则（ZIP 架构包缺少 SKILL.md，本次补齐），含三引擎职责、最小调度规则、模块触发摘要、主动调用宪法、停止与收敛、按需加载映射、意图门槛。
- **动态路由**：M01 产出 Route Decision（T01）与「可达状态子集」；非固定 10 阶段流水线。
- **13 个模块 M00–M12**（`modules/*/module.md`），统一 14 项结构：目标/第一性原理/职责边界/输入/调用条件/不调用条件/执行步骤/使用方法/输出结构/质量门槛/常见失败模式/关系/跳过与重进入/测试用例。
- **执行引擎独立化**（M09 执行路由 + M10 方法集）：仅当用户要落地或任务本身是规划时启动，不因分析问题默认生成 WBS。
- **学习引擎 M12**：V1 仅预留轻量接口（复盘记录），不强制、不画像、不进入主工作流。
- **方法系统**：方法注册表 `methods/method-registry.md`、方法触发矩阵 `methods/activation-rules.md`、10 个方法文件（WBS/MECE/SMART/FMEA/MVP/优先级/关键路径/风险登记/决策矩阵/验收）。
- **主动调用与防偷懒运行时文件**：`quality/active-invocation-control.md`、`quality/anti-shortcut-rules.md`、`quality/uncertainty-management.md`、`quality/output-validation.md`，配合 T11 Method Invocation Log 强制审计。
- **完整模板体系**：T01–T22 + Action Plan（23 个模板 + 模板约定 README），统一轻量公共头，标注 P0/P1/P2。
- **架构设计文档 8 份**：`architecture/` 下系统架构、动态路由、状态机、状态管理、质量门槛、依赖图、渐进式读取、模块注册表。
- **测试体系**：`tests/` 下测试计划、5 组行为用例、10 个方法测试、8 个模块测试、测试报告 `TEST-REPORT.md`。
- **迁移报告** `MIGRATION-REPORT.md`：旧版资产逐项处置说明。

### Changed（变更）
- **固定 11 步流程 → 动态路由**：能力域清单不是待办清单；允许跳过/并行/回退/重复；须记 skip_reason；须给停止理由。
- **方法触发**：从「描述性触发条件」升级为「特征→需求→方法→理由→输出→验收」的触发矩阵，并可测试。
- **风险评分口径**：由四处重复定义收敛为 `methods/fmea/method.md` **单一权威源**（A 档逐维准入、B 档不计算 RPN、C 档语义、五种状态保留）。
- **证据分级**：E1–E6 及 E1/E3 边界收敛为 `quality/uncertainty-management.md` **单一权威源**。
- **模块编号**：全仓统一 M00–M12；模板编号 T01–T22 与文件一一对应。
- **交付物**：Decision Brief（T10）结构化并可动态裁剪；Action Plan 仅在执行任务附出。

### Preserved（保留的旧版有效资产）
- E1–E6 证据分级与 E1/E3 归类边界、证据追溯表。
- A 档逐维准入门槛、五种风险状态、C 档不等于低风险。
- 意图门槛、不回答/拒答处理 6 条、资源真实性（不虚构责任人/日期/预算）。
- 三性纪律（客观/全面/一针见血）、渐进式披露 L1/L2/L3、判断解释卡、状态快照与跨会话恢复、按需加载纪律。
- 切斯特顿栅栏、事前验尸（末日测试）、帕累托定性边界、评分模式 A/B 互斥（不授权不加权、禁伪精确）。
- MIT 许可与作者 Laoyang4097 版权声明。

### Deprecated / Removed（废弃/不再继承）
- 固定“绝不跳步的 11 步流水线”。
- 全局强制的多视角会审流程（改为 M06/M07 条件触发）。
- 多处重复的规则副本（保留单一权威源 + 引用）。
- “以培养用户独立判断为首要目标”的旧版隐性定位（V1 以判断辅助为唯一核心目标）。
