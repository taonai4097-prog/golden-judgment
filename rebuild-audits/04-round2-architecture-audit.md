# Golden Judgment V2 · 第二轮架构审计报告（对抗式审查）

> 审计日期：2026-12-18 ｜ 分支：`feature/golden-judgment-v2-rebuild`（HEAD `9a2591d`）
> 范围：运行时加载链、Skill frontmatter、M02 基线默认行为、方法跨引擎调用、方法架构、模块测试、测试可复核性
> 方法：逐文件读取 + YAML 实际解析 + 引用反查（grep）+ 静态链路推演；行为部分在修复后用独立上下文子 Agent 重测

## 0. 结论摘要

| 编号 | 问题 | 级别 | 证据 | 修复 |
|---|---|---|---|---|
| R2-1 | `description` 实际嵌套在 `metadata` 下，顶层无 `description` | P0 | YAML 解析 `top-level description=False` | 提升为顶层字段，重排 frontmatter |
| R2-2 | 运行时加载链断点：`active-invocation-control.md`、`anti-shortcut-rules.md` 从未出现在 SKILL 加载映射；`module-registry.md` 不在 SKILL 任何读取指令中（仅 M01 自述）；判断任务的方法扫描无加载入口 | P0 | 引用反查：三文件在 SKILL.md 0 次命中 | 新增 `architecture/runtime-load-chain.md`，SKILL.md 新增 N0–N6 强制节点表 |
| R2-3 | 模板无"执行时必读"指令；`output-validation.md` 仅一句"输出前质检"，未绑定为交付前置门 | P0 | SKILL §7 表 | 绑定 N3（模板）/N5（质检）并设"未读不得输出"条款 |
| R2-4 | M02 默认行为写为"默认可跳过"（SKILL/README/注册表），与"默认先获取基线再深度分析"冲突 | P1 | registry 第 14 行、SKILL §4 | 改默认启用 + 渐进获取阶梯（提取/只问 1 题/跳过/拒答保留未知） |
| R2-5 | 方法跨引擎调用未定义：`decision-matrix` 只在 SKILL 出现在 M06 行，FMEA/MVP/优先级/MECE 在判断引擎无入口；无调用矩阵 | P1 | SKILL §7、method-registry | 新增 `methods/cross-engine-invocation-matrix.md` 并同步各模块 |
| R2-6 | 关键路径/优先级/风险登记/验收 4 个方法仅 13 行，执行步骤与质量门槛不可验收 | P1 | 方法结构统计 | 重写 4 个方法为可执行、可验收版本 |
| R2-7 | 模块测试缺 M01/M07/M09/M10/M11 | P1 | tests/module-tests 仅 8 个 | 补 5 个模块测试并留原始输出 |
| R2-8 | TEST-REPORT 的 30/30 结论无原始输出留存，不可独立复核 | P1 | 无 raw 记录文件 | 新增 `tests/raw/`，重跑并如实分层标注 |

## 1. 运行时链路逐节点审计（修复前）

链路：`用户请求 → SKILL入口 → 意图门槛 → M00/M01 路由 → 文件加载 → 模块执行 → 方法扫描 → M11 交付 → 质量检查 → 输出`

| 节点 | 触发条件 | 修复前读取文件 | 读取失败处理 | 下一节点 | 绕过漏洞（修复前） |
|---|---|---|---|---|---|
| N0 宿主加载 | 宿主按 frontmatter 索引 Skill | 仅 SKILL.md frontmatter | 无定义 | 用户请求触发 | **description 在 metadata 内、顶层缺失**；description 内含豁免句，模型可自行判定"不启动" |
| N1 意图门槛 | 每次请求 | 仅 SKILL §8 文本 | 无 | 通过→N2；不通过→直答 | 门槛只有一句话，未绑定"通过后必须先做 N2 读取"；可自称简单问题绕过全部加载 |
| N2 入口诊断 M00 | 过意图门槛 | SKILL §7 未列 `modules/M00-intake/module.md` | 仅全局一句"读取失败须声明" | N3 | M00 模块文件从未被要求读取，14 项结构不生效；只凭 SKILL 摘要即可编造 T01 |
| N3 路由 M01 | 每个新任务 | §7 只列 `dynamic-routing.md`、`T01`；**未列 `module-registry.md`** | 同上一句 | N4 | M01 的"必读三份"写在自己 module.md 里，但 SKILL 不要求读 module.md → 循环依赖；实际可跳过注册表，凭 §4 摘要路由 |
| N4 基线 M02 | 需形成判断 | `modules/M02...`、`T02`（有映射） | 同上一句 | N5 | 默认标"可跳过"，模型倾向不问；T02 无"未答/拒答"状态字段 |
| N5 模块执行 M03–M10 | 由可达子集决定 | §7 有模块行；模板路径无扩展名（如 `T01`），且**未声明"执行时必须打开模板文件"** | 同上一句 | N6 | 可凭记忆复述模板字段；模块文件未读也可凭模块名产出"像样"输出 |
| N6 方法扫描（主动调用） | **应为任何将输出实质结论的任务** | SKILL §5 提到 `activation-rules.md`；§7 只在"执行方法触发"行挂 `activation-rules + method.md`；**`quality/active-invocation-control.md` 全文件 0 次出现**；判断任务无方法扫描加载入口 | 无 | N7（模块执行） | 判断类任务可完全不读触发矩阵；MECE/FMEA/MVP/决策矩阵在判断引擎的调用无加载路径；防偷懒控制文件在运行时是"死文件" |
| N7 质量检查 | 输出前 | §7 仅一行"输出前质检：output-validation.md、T11、T22"；**`anti-shortcut-rules.md` 从未进入加载映射** | 无 | N8 | 未绑定为 M11 前置门；模型可直接交付不读质检文件、不写 T11 |
| N8 交付 M11 | 工作结束 | `modules/M11`、`T10`（有映射） | 无 | 输出 | 无"未过 N7 不得输出"的硬约束；T22 状态快照在短会话中可不更新 |

### 1.1 读取失败处理的缺陷
- 修复前只有 progressive-loading.md 的一句"读取失败须声明…按主入口最小规则继续"；未规定**哪些步骤在缺文件时必须降级、哪些必须停止**。
- 修复后规则（写入 `architecture/runtime-load-chain.md`）：
  - **关键规则文件缺失**（module-registry / activation-rules / active-invocation-control / output-validation）：必须显式声明"未加载 X，本步按 SKILL 最小规则 + 低置信执行"，写入 T22 `open_questions`，且不得声称"已按模板/已调用方法/已通过质检"。
  - **模块文件缺失**：不得按模块名编造流程，标 `blocked-missing-input`。
  - **模板缺失**：可使用 SKILL 声明的输出字段最小集，但须声明"未加载模板，字段可能不完整"。
  - **禁止**：静默继续、假装已读、凭记忆伪造模板字段或方法结构。

### 1.2 绕过漏洞清单与封堵
| 漏洞 | 封堵条款（修复后） |
|---|---|
| 自称"简单问题"跳过全部加载 | 意图门槛判定必须给出 `simple_direct_answer` 的明确依据；凡输出含建议/方案/计划/风险/分类/原因判断，一律视为非简单直答，必须走 N2→N6 |
| M01 不读注册表凭摘要路由 | SKILL N2 明确列 `architecture/module-registry.md` 为 M01 强制首读；未读不得产出 Route Decision |
| 方法名出现当调用 | N4 强制读 active-invocation-control + activation-rules；未写 T11 不得输出实质结论 |
| 不读质检直接交付 | N5 设为 M11 的前置门：未完成 output-validation 检查项，不得进入交付 |
| 模板凭记忆 | N3 声明模板必须从 `templates/` 读取，产物头与字段以文件为准 |

## 2. Frontmatter 审计

修复前解析结果（`yaml.safe_load`）：
```
keys: ['name', 'license', 'metadata']
top-level description: False
metadata keys: [..., 'description']
```
即 `description:` 行有 2 空格缩进，落在 `metadata` 内；宿主按顶层 `description` 取不到。同时 `trigger` 也在 `metadata` 下，依赖宿主是否支持嵌套字段；对照宿主自带 Skill（computer-use / library / sites 等），规范为扁平：`name`、`description` 必填，`version`/`author` 等扁平。

修复方案：
- `name: golden-judgment-v2`（与目录名一致）
- `description:` 顶层（第二字段），保留触发语与边界说明
- `version: "2.1.0"`、`author: Laoyang4097`、`license: MIT` 顶层
- 保留 `metadata` 仅放展示/说明性信息（display_name、trigger、copyright、license_note）
- 校验：YAML 解析 + 宿主 `~/.codebuddy/skills/` 实际安装目录结构 + 宿主校验（见第 5 节实测记录）

## 3. M02 默认行为审计

修复前：
- `module-registry.md` M02 关键度="默认启用可跳过"，但 SKILL §4 摘要写"默认可跳过"、README 同；
- 排除条件写"用户已充分表达则 inferred 提取"（把"已表达"当成排除，而应是获取方式）；
- T02 只有 explicit/inferred/skipped，无 partial / refused / unknown；
- 用户未表达时，规则不明确"问不问、问几个"。

修复目标（渐进获取）：
1. 判断类任务默认启用 M02：先取初始判断，再进深度分析；纯事实查询/纯执行规划可跳过。
2. 方式：已表达→直接提取（explicit），长文已表达→inferred 提取不重问；
3. 未表达且该项影响判断→只问 **1 个** 最关键问题（不问问卷、不要求填表）；
4. 用户明确允许跳过→skipped + skip_reason；
5. 用户拒答/不答→refused/unknown，保留未知、不编造、下游标"结论依赖该未知"；
6. 获取完成后即停，不追问剩余项。

## 4. 跨引擎方法调用审计

修复前问题：
- 方法注册表与 activation-rules 默认方法属于执行引擎；判断引擎只有 decision-matrix 在 SKILL §7 M06 行出现一次；
- M07 写"使用 FMEA"但未规定调用产出 T15 还是仅引用口径；
- M08 写"验证实验→M09"，但 MVP 方法归属不清；
- 同方法两处用途（MVP：判断验证 vs 执行落地；FMEA：决策风险审查 vs 流程风险控制）无输入/输出区分。

修复：新增 `methods/cross-engine-invocation-matrix.md`，矩阵 10 方法 × {判断引擎模块/目的/输入/输出, 执行引擎模块/目的/输入/输出}，并在 activation-rules、method-registry、M06/M07/M08/M09/M10 建立指针（详见该文件）。

## 5. 其余审计项

### 5.1 方法文件完整度
- 10/10 含 11 个标题项；但 `critical-path`、`prioritization`、`risk-register`、`acceptance` 仅 13 行，单行流程无法逐项验收（如"估时有据或标区间"无合格判据）。修复：重写为可执行步骤 + 可勾选门槛 + 反例。
- 其余 6 个方法保留，仅补"跨引擎用途"指引行（不扩写）。

### 5.2 模块测试覆盖
- 已有 M00/M02/M03/M04/M05/M06/M08/M12；缺 M01/M07/M09/M10/M11。修复：新建 5 个，含输入/读取文件/预期/实际原始输出（`tests/raw/round2/`）/判定/失败原因/修复/回归。

### 5.3 测试可复核性
- 上轮 5 组 L3 只留摘要结论，没有原始输出文件 → 分类为"已执行但未保留完整原始记录（不可独立复核）"。
- 本轮重跑并保存原始输出到 `tests/raw/round2/`，TEST-REPORT 增加"证据等级 / 原始记录路径"两列，区分：已执行且有原始记录 / 已执行无原始记录 / 仅静态 / 未执行。
- 不追溯伪造历史记录；旧结论保留但降级标注。

## 6. 失败模式预判（修复后仍需警惕）
1. 模型把 N1–N6 当"可跳过的清单"——封堵：SKILL 首屏"硬门"条款 + 产物必须带 `loaded_files`（T22 记录实际读取文件清单）。
2. 模型读了文件但只输出摘要不产出结构——封堵：N4 T11 + 伪调用判定。
3. M02 一次问多题——封堵：M02 门槛"只问 1 个；问题数 >1 即失败"。
4. 判断引擎调用方法时误输出执行计划——封堵：跨引擎矩阵限定输出为 T04–T08 对应字段，不生成 T12–T21 计划。
5. 宿主不识别 trigger 嵌套字段——封堵：触发语写入顶层 description 首句，metadata.trigger 仅备份。
