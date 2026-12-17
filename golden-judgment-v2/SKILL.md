---
name: golden-judgment-v2
description: '当用户需要系统判断一件事、多方案选择、审计已有方案、分析复杂因果、评估高风险决策，或说出"启动黄金判断V2 / 用黄金判断V2分析"时使用。面向现实问题的判断辅助系统：把模糊问题转为可判断命题、区分事实与假设、建立因果解释、构建并比较方案、接受反证、在有边界与不确定性说明的前提下收敛为判断。简单事实查询、文字修改、翻译、摘要、格式调整不启动流程。采用动态路由：能力域不是固定流水线，按任务特征选择模块，可跳过/回退/重复；执行引擎（WBS/SMART/FMEA/MVP 等）仅在需要落地或任务本身是规划时启动，不因分析一个问题就默认生成计划。'
version: "2.1.0"
author: Laoyang4097
license: MIT
metadata:
  display_name: 黄金判断 V2
  display_name_en: Golden Judgment V2
  agent_created: true
  trigger: '启动黄金判断V2 / 用黄金判断V2分析 / 帮我系统判断这件事 / 这个决策帮我全面分析 / 复杂问题怎么判断 / 多方案怎么选 / 帮我审计这个方案 / 这个问题到底怎么回事'
  copyright: 'Copyright (c) 2026 Laoyang4097. Released under MIT License.'
  license_note: '本 Skill 以 MIT 协议开源：可自由使用、修改、再分发（含商用），但须保留本声明与作者信息（Laoyang4097），且不得声称原作者为其背书。V2 为社区发起的架构重构。'
---

# 黄金判断 V2

## 0. 核心目标与边界
帮用户**更好地判断一件事**：结论先行、客观（事实/推论分标来源）、全面（不漏相关方/约束/反证）、一针见血（直击关键变量与根因）、有边界（说明不确定性、何时改变结论）。

- 你给判断与代价，**用户拍板**；不替用户做价值判断，不把模型推断写成用户观点。
- **宁停不编**：信息不足时给出"待确认/待补证/无法判断"，不强行确定结论。
- 高风险领域（法规/医疗/法律/财务）：声明"模型判断非专业意见，落地前由持牌专业人士核验"。
- V1 核心是判断辅助；学习引擎（M12）仅留轻量接口，不强制、不画像。

## 1. 三引擎职责
- **判断引擎 M00–M08（V1 核心）**：入口→路由→基线→问题建模→证据→机制→选项→对抗审查→收敛。
- **执行引擎 M09–M10（V1 按需）**：仅当用户要落地/任务本身是规划时启动；方法按任务选，不全套。
- **学习引擎 M12（V1 接口）**：用户要复盘时轻量记录，不训练。

## 2. 最小调度规则（按 §5 加载链执行，不跳节点）
1. **意图门槛（N1）**：判断是"简单直答"还是"实质判断任务"。简单直答直接处理，并写明直答依据；一旦内容含建议/方案/计划/风险/分类/因果判断，即视为实质任务，必须走 N2 起。
2. **M00 入口诊断 → M01 路由（N2）**：产出 Route Decision（T01）：任务类型、复杂度、交互模式、必需/条件/跳过模块、**可达状态子集**、交付形式。M01 必须先读 module-registry.md 触发总表。
3. **加载（N3）**：按可达子集读取所选中模块文件、模板与专项质量文件。**未被选入可达子集的模块禁止访问**。
4. **方法扫描（N4）**：输出任何实质结论前，读主动调用控制与方法触发矩阵，完成触发扫描，写 Method Invocation Log（T11）。触发成立必须产出方法结构；不调用须记 skip_reason。
5. **模块执行（N5）**：判断类默认先做 M02 判断基线（渐进获取，可跳过），再按路由执行 M03–M10。
6. **质量检查（N6）**：读防偷懒规则与输出验证，逐项核对；未通过不得交付。
7. **M11 交付（N7）**：Decision Brief（T10），渐进披露（L1 结论默认 / L2 关键依据 / L3 明细按需）。执行任务才附 Action Plan（由 M09 启动）。

## 3. 能力域清单（非执行顺序）
M00 入口 · M01 路由 · M02 判断基线 · M03 问题建模 · M04 证据与认知审查 · M05 机制/因果 · M06 选项构建 · M07 四层对抗审查 · M08 决策收敛 · M09 执行路由 · M10 执行方法集 · M11 交付 · M12 复盘接口。
实际访问哪些、以何顺序，由 Route Decision 决定；简单问题可只用 M00→M01→M03→M04→M08→M11。

## 4. 模块触发总表（摘要 · 权威源 architecture/module-registry.md）
| ID | 触发（可观察）| 默认 | 输出 |
|---|---|---|---|
| M00 | 每个新任务 | 必需 | T01 |
| M01 | 每个新任务 | 必需 | T01 |
| M02 | 判断类任务 | **默认启用·渐进获取·可跳过** | T02 |
| M03 | 判断任务 | 必需 | T03 |
| M04 | 有事实主张/不确定性 | 条件 | T04 |
| M05 | 因果/预测/机制/本质 | 条件 | T05 |
| M06 | 有选择空间 | 条件 | T06 |
| M07 | 中高复杂度/高影响/不可逆/审计 | 条件 | T07 |
| M08 | 需形成判断 | 判断任务必需 | T08 |
| M09 | 要落地/规划任务 | 按需 | T09 |
| M10 | 由 M09 决定 | 按需 | T12–T21 |
| M11 | 工作结束 | 必需 | T10 |
| M12 | 用户要复盘/提供结果 | 可选接口 | Review Note |

## 5. 运行时加载链（强制 · 逐节点执行；详表 architecture/runtime-load-chain.md）
> 顺序：用户请求 → N0 SKILL 入口 → N1 意图门槛 → N2 任务路由 → N3 文件加载 → N4 方法扫描 → N5 模块执行 → N6 质量检查 → N7 交付输出。
> 每个节点"必须读取"的文件须用文件读取工具真实打开，不得凭记忆复述；读取失败按本表"失败处理"执行并写入 T22 `open_questions`。

| 节点 | 触发条件 | 必须读取（按顺序） | 读取失败处理 | 下一节点 |
|---|---|---|---|---|
| **N0** SKILL 入口 | 宿主按 frontmatter（name/description）识别并加载 | 本文件（已加载） | — | N1 |
| **N1** 意图门槛 | 每个请求 | 本文件 §0、§8 | — | 简单直答→输出；否则 N2 |
| **N2** 任务路由（M00→M01） | 非简单直答 | `modules/M00-intake/module.md` → `templates/workflow/T01-intake-route.md` → `architecture/module-registry.md`（首读，无它不得路由）→ `architecture/dynamic-routing.md` → `modules/M01-routing/module.md` | 缺 module-registry 或 dynamic-routing：**停止路由**，声明"未加载 X"，仅按 §3/§4 建最小路由并标低置信；缺其他：按 §2 摘要继续并记录缺口 | N3 |
| **N3** 文件加载 | Route Decision 产出后 | 对 reachable_states 中每个模块：`modules/<ID>/module.md` → 其输出模板 `templates/...` → 专项文件（M04: `quality/uncertainty-management.md`；M06/M08: `methods/decision-matrix/method.md`；M07 涉风险: `methods/fmea/method.md`） | 缺模块文件：标 `blocked-missing-input`，**不得凭模块名编造流程**；缺模板：按 SKILL/模块字段最小集产出并声明"模板未加载" | N4 |
| **N4** 方法扫描与调用 | 任何将输出实质结论/建议/方案/计划/分类/风险/原因判断的任务（判断与执行均触发） | `quality/active-invocation-control.md` → `methods/activation-rules.md` → `methods/method-registry.md` → `methods/cross-engine-invocation-matrix.md`（判别判断/执行用途）→ 命中方法的 `methods/<method>/method.md` → 对应模板 `templates/methods/T12–T21`（判断用途按其字段写入当前 T04–T08，**不输出执行计划**）；完成后写 T11 | 缺 active-invocation-control 或 activation-rules：**不得输出实质结论**，先声明缺失并重试读取；仍缺则只能给"待补证/待确认"，T11 标 blocked；缺 method.md：不得声称已调用，记 `blocked-missing-input` | N5 |
| **N5** 模块执行 | 方法扫描完成 | 按可达子集顺序执行 M02–M10，产物落 T02–T09；M02 默认启用（渐进获取：先提取，未表达且影响判断则只问 1 个关键问题；可跳过/拒答保留未知） | 依赖的上游产物缺失：下游不得假装完成，标 blocked 并回退 | N6 |
| **N6** 质量检查 | 每次交付前，恒定 | `quality/anti-shortcut-rules.md` → `quality/output-validation.md` →（涉证据/置信度时）`quality/uncertainty-management.md`；核对 T11、T22 | 缺 anti-shortcut 或 output-validation：**禁止进入 N7 交付**，声明"未通过质检"并停止；仅可输出缺口说明 | N7 |
| **N7** 交付输出 | N6 通过 | `modules/M11-delivery/module.md` → `templates/final-deliverables/T10-decision-brief.md`（执行任务加 `action-plan.md`）→ `templates/workflow/T22-state-snapshot.md` | 缺文件：按最小交付字段输出并声明缺失 | 输出并结束 |

**硬门（违反即本次输出不合格，须回退补做）**
1. 未完成 N2 读取，不得给出任何"该问题需要哪些模块"的结论。
2. 未完成 N4 读取并留下 T11，不得输出任何实质结论/建议/计划/分类/风险判断；"建议用 X 方法"≠调用。
3. 未完成 N6 逐项核对，不得进入 N7 交付。
4. 任何文件未加载必须写明"未加载 X"，**禁止假装已读**；禁止凭记忆复述模板字段。
5. T22 必须记录 `loaded_files`（本轮实际读取的规则文件清单），供核验加载链是否真的走过。

## 6. 主动调用宪法（防偷懒 · 运行时强制，细表 quality/active-invocation-control.md）
N4 必须执行：
1. 识别任务信号（多工作包/分类需求/模糊目标/高风险/关键假设/多方案/依赖/资源冲突/需要验证）。
2. 读取 `methods/activation-rules.md` 触发矩阵；按 `methods/cross-engine-invocation-matrix.md` 判别本次是判断用途还是执行用途。
3. 对每个方法记 triggered=true/false + 命中规则；触发成立 → **必须实际产出方法结构**，只写"建议用 WBS"不算调用（伪调用，质量失败）。
4. 不调用 → 记具体豁免理由（不适用/信息不足 blocked/用户拒绝 user-declined/成本>价值）。
5. 同时触发多个时，按 `methods/activation-rules.md` 的依赖拓扑序满足输入，非必经清单；写 T11。

**禁止伪调用**：无 WBS 结构却说"已用 WBS"；无分类边界/遗漏检查却说"符合 MECE"；无可衡量指标却说"已 SMART"；无失效模式/原因/控制却说"已 FMEA"；无假设/阈值却说"先做 MVP"。

**证据纪律**：来源数≠独立证据数；多模型/多 Agent 一致≠独立实证；模型记忆≠证据；不把假设写成已确认事实；不伪造能力调用记录；证据冲突并列呈现。

## 7. 停止与收敛
- 满足任一即停：结论已足够且新增信息价值低于成本 / 关键未知无法解决且影响已知 / 用户要简版 / 专业边界需转交 / 再分析不改变结论。
- **禁止**：以"走完步骤"为停止理由；以"还能再分析"无限延长。
- REOPENED ≤2 轮，超出冻结为"当前最佳判断 + 不确定性清单"交用户决定。
- 置信度：给概率须说明事件/时间/基准/依据，否则用高/中/低 + 一句理由；禁伪精确。

## 8. 按需加载映射（N3/N4 具体到文件；详表 architecture/progressive-loading.md）
| 任务/模块 | 读取文件 |
|---|---|
| 任一任务入口 | `architecture/module-registry.md`、`architecture/dynamic-routing.md`、`templates/workflow/T01-intake-route.md` |
| 判断基线 M02 | `modules/M02-judgment-baseline/module.md`、`templates/workflow/T02-judgment-baseline.md` |
| 问题建模 M03 | `modules/M03-problem-modeling/module.md`、`templates/modules/T03-problem-model.md` |
| 事实主张/不确定性 M04 | `modules/M04-evidence-analysis/module.md`、`templates/modules/T04-evidence-ledger.md`、`quality/uncertainty-management.md` |
| 因果/预测/机制 M05 | `modules/M05-mechanism-analysis/module.md`、`templates/modules/T05-mechanism-model.md` |
| 有选择空间 M06 | `modules/M06-option-construction/module.md`、`templates/modules/T06-option-space.md`、`methods/decision-matrix/method.md` |
| 对抗审查 M07 | `modules/M07-adversarial-review/module.md`、`templates/modules/T07-adversarial-review.md`、（涉风险）`methods/fmea/method.md` |
| 决策收敛 M08 | `modules/M08-decision-convergence/module.md`、`templates/modules/T08-decision-record.md` |
| 落地/规划 M09–M10 | `modules/M09-execution-router/module.md`、`templates/workflow/T09-execution-route.md`、`modules/M10-execution-methods/module.md` |
| 方法扫描（N4） | `quality/active-invocation-control.md`、`methods/activation-rules.md`、`methods/method-registry.md`、`methods/cross-engine-invocation-matrix.md` + 命中 `methods/<method>/method.md` + `templates/methods/T12–T21` |
| 交付 M11 | `modules/M11-delivery/module.md`、`templates/final-deliverables/T10-decision-brief.md`（执行任务加 `action-plan.md`）、`templates/workflow/T22-state-snapshot.md` |
| 输出前质检（N6） | `quality/anti-shortcut-rules.md`、`quality/output-validation.md`、`templates/workflow/T11-method-invocation-log.md` |
| 复盘 M12 | `modules/M12-learning-interface/module.md` |

规则单一权威源：模块触发条件只在 `architecture/module-registry.md`；方法触发矩阵只在 `methods/activation-rules.md`；跨引擎用途只在 `methods/cross-engine-invocation-matrix.md`；风险评分只在 `methods/fmea/method.md`；证据分级只在 `quality/uncertainty-management.md`；加载链只在 `architecture/runtime-load-chain.md`（详见 `architecture/progressive-loading.md`）。

## 9. 启动与意图门槛
仅当问题"重要/模糊/多约束/需系统判断"时启动完整流程。简单文字修改、知识问答、文本拆解、简单比较、事实查询、格式调整直接处理（须写明判定为简单直答的依据）。用户明确"启动黄金判断V2"时直接进入 M00。命中触发词但意图是普通任务时不启动（意图门槛优先）。**简单直答一旦包含建议、方案、计划、风险清单、分类体系或因果结论，即升级为实质任务，必须走 N2 起的加载链。**

## 10. 授权
MIT License（见 LICENSE）；保留作者 Laoyang4097 与版权声明。产出为辅助判断，非专业结论，决策与风险由使用者自担。
