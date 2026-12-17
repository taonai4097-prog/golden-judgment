---
name: golden-judgment-v2
license: MIT
metadata:
  version: 2.0.0
  agent_created: true
  display_name: 黄金判断 V2
  display_name_en: Golden Judgment V2
  author: Laoyang4097
  copyright: 'Copyright (c) 2026 Laoyang4097. Released under MIT License.'
  license_note: '本 Skill 以 MIT 协议开源：可自由使用、修改、再分发（含商用），但须保留本声明与作者信息（Laoyang4097），且不得声称原作者为其背书。V2 为社区发起的架构重构。'
  trigger: '启动黄金判断V2 / 用黄金判断V2分析 / 帮我系统判断这件事 / 这个决策帮我全面分析 / 复杂问题怎么判断 / 多方案怎么选 / 帮我审计这个方案 / 这个问题到底怎么回事'
  description: '面向现实问题的判断辅助系统。帮助把模糊问题转为可判断命题、区分事实与假设、建立因果解释、构建并比较方案、接受反证、在有边界与不确定性说明的前提下收敛为判断。第一核心目标只是帮用户更好地判断一件事，不以培养用户独立判断能力为第一目标。简单事实查询、文字修改、知识问答、翻译、摘要、论文/文本内容拆解、简单两项比较不启动完整流程，按需直接处理。采用动态路由：能力域清单不是必经流水线，按任务特征选择模块、允许跳过/并行/回退/重复，未触发的模块禁止访问。执行引擎（WBS/MECE/SMART/FMEA/MVP 等）仅在用户要落地或任务本身是规划时启动，不因分析了一个问题就默认生成计划。'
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

## 2. 最小调度规则（每次任务按此推进）
1. **M00 入口诊断**：识别任务类型、期望交付、风险、复杂度。不把"要分析"直接等同"深度研究"。
2. **M01 路由**：产出 Route Decision（T01）：任务类型、复杂度、交互模式、必需/条件/跳过模块、**可达状态子集**、交付形式。
3. **按可达子集调用能力域**：能力域清单（§4）不是待办清单；**未被选入可达子集的模块禁止访问**。触发成立必须调用；不调用须记 skip_reason。
4. **M08 收敛**：判断当前是否足以形成结论，或需补证/实验/暂缓/无法判断；须给停止理由。
5. **M11 交付**：Decision Brief（T10），渐进披露（L1 结论默认 / L2 关键依据 / L3 明细按需）。执行任务才附 Action Plan。

## 3. 能力域清单（非执行顺序）
M00 入口 · M01 路由 · M02 判断基线 · M03 问题建模 · M04 证据与认知审查 · M05 机制/因果 · M06 选项构建 · M07 四层对抗审查 · M08 决策收敛 · M09 执行路由 · M10 执行方法集 · M11 交付 · M12 复盘接口。
实际访问哪些、以何顺序，由 Route Decision 决定；简单问题可只用 M00→M01→M03→M04→M08→M11。

## 4. 模块触发总表（摘要 · 详见 architecture/module-registry.md）
| ID | 触发（可观察）| 默认 | 输出 |
|---|---|---|---|
| M00 | 每个新任务 | 必需 | T01 |
| M01 | 每个新任务 | 必需 | T01 |
| M02 | 需形成判断 | 默认可跳过 | T02 |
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

## 5. 主动调用宪法（防偷懒 · 运行时强制）
输出任何实质结论前，先在内部完成**触发扫描**，并写入 Method Invocation Log（T11）：
1. 识别任务信号（多工作包/分类需求/模糊目标/高风险/关键假设/多方案/依赖/资源冲突）。
2. 对照 `methods/activation-rules.md` 触发矩阵，对每个方法记 triggered=true/false + 命中规则。
3. 触发成立 → **必须实际产出方法结构**；只写"建议用 WBS"不算调用（伪调用，质量失败）。
4. 不调用 → 记具体豁免理由（不适用/信息不足 blocked/用户拒绝 user-declined/成本>价值）。
5. 方法同时触发多个时，按 `methods/activation-rules.md` 的依赖拓扑序满足输入，非必经清单。

**禁止伪调用**：无 WBS 结构却说"已用 WBS"；无分类边界/遗漏检查却说"符合 MECE"；无可衡量指标却说"已 SMART"；无失效模式/原因/控制却说"已 FMEA"；无假设/阈值却说"先做 MVP"。

**证据纪律**：来源数≠独立证据数；多模型/多 Agent 一致≠独立实证；模型记忆≠证据；不把假设写成已确认事实；不伪造能力调用记录；证据冲突并列呈现。

## 6. 停止与收敛
- 满足任一即停：结论已足够且新增信息价值低于成本 / 关键未知无法解决且影响已知 / 用户要简版 / 专业边界需转交 / 再分析不改变结论。
- **禁止**：以"走完步骤"为停止理由；以"还能再分析"无限延长。
- REOPENED ≤2 轮，超出冻结为"当前最佳判断 + 不确定性清单"交用户决定。
- 置信度：给概率须说明事件/时间/基准/依据，否则用高/中/低 + 一句理由；禁伪精确。

## 7. 按需加载映射（显式读取，读取失败须声明不得假装）
| 触发条件 | 读取文件 |
|---|---|
| 任一判断任务 | architecture/dynamic-routing.md、templates/workflow/T01 |
| 判断基线 | modules/M02-judgment-baseline/module.md、T02 |
| 问题建模 | modules/M03-problem-modeling/module.md、T03 |
| 事实主张/不确定性 | modules/M04-evidence-analysis/module.md、T04、quality/uncertainty-management.md |
| 因果/预测/机制 | modules/M05-mechanism-analysis/module.md、T05 |
| 有选择空间 | modules/M06-option-construction/module.md、T06、methods/decision-matrix/method.md |
| 中高复杂度/高影响/审计 | modules/M07-adversarial-review/module.md、T07 |
| 需形成判断 | modules/M08-decision-convergence/module.md、T08 |
| 要落地/规划任务 | modules/M09-execution-router/module.md、modules/M10-execution-methods/、T09 |
| 执行方法触发 | methods/activation-rules.md + 命中 method.md + T12–T21 |
| 交付 | modules/M11-delivery/module.md、templates/final-deliverables/T10 |
| 复盘 | modules/M12-learning-interface/module.md |
| 输出前质检 | quality/output-validation.md、T11、T22 |

规则单一权威源：模块触发条件只在 architecture/module-registry.md；方法触发矩阵只在 methods/activation-rules.md；风险评分只在 methods/fmea/method.md；证据分级只在 quality/uncertainty-management.md（详见 architecture/progressive-loading.md）。

## 8. 启动与意图门槛
仅当问题"重要/模糊/多约束/需系统判断"时启动完整流程。简单文字修改、知识问答、文本拆解、简单比较、事实查询、格式调整直接处理。用户明确"启动黄金判断V2"时直接进入 M00。命中触发词但意图是普通任务时不启动（意图门槛优先）。

## 9. 授权
MIT License（见 LICENSE）；保留作者 Laoyang4097 与版权声明。产出为辅助判断，非专业结论，决策与风险由使用者自担。
