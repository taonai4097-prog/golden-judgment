# 工作流状态机（可达状态图，非必经流水线）

> **铁律**：状态是能力位置，不是待办清单。只有被 Route Decision 选入 reachable_states 的状态才可访问；未被选中的状态禁止访问。禁止"因为还有状态没走完"而继续分析。

## 1. 状态定义
`INTAKE` 入口 → `ROUTED` 已路由 → `BASELINE` 基线已获取/跳过 → `MODELED` 问题已建模 → `EVIDENCE` 证据台账 → `MECHANISM` 机制分析 → `OPTIONS` 选项 → `REDTEAM` 对抗审查 → `DECIDED` 已收敛/暂缓 → `EXECUTION` 执行引擎 → `DELIVERED` 已交付 → `REOPENED` 因新信息重开。

## 2. 状态是"可达集合"，路径由路由决定
状态之间的箭头表示**允许的依赖方向**，不表示必须依次经过。典型路径：
- 事实核查：INTAKE→ROUTED→MODELED→EVIDENCE→REDTEAM(证据反查)→DECIDED→DELIVERED
- 执行规划(目标清晰)：INTAKE→ROUTED→EXECUTION→DELIVERED
- 因果解释：INTAKE→ROUTED→MODELED→EVIDENCE→MECHANISM→DECIDED→DELIVERED

绝不允许：因为 BASELINE/OPTIONS/MECHANISM 状态"还存在"就去访问它。

## 3. 阶段门槛（进入 / 通过 / 可退回）
| 状态 | 进入条件 | 通过条件 | 可退回 |
|---|---|---|---|
| INTAKE | 收到请求 | 识别任务/交付/风险/复杂度 | — |
| ROUTED | 入口完成 | Route Decision 八字段齐全 | INTAKE |
| BASELINE | 需判断且未跳过 | 有初始倾向/未知状态/跳过标记 | ROUTED |
| MODELED | 已路由 | 命题/边界/目标约束清晰 | BASELINE/ROUTED |
| EVIDENCE | 有事实主张 | 关键主张有来源/状态/缺口 | MODELED |
| MECHANISM | 因果/预测/解释 | 机制链+假设明确，或说明不适用 | EVIDENCE |
| OPTIONS | 有选择空间 | 有真实可行选项或说明无选择空间 | MODELED/MECHANISM |
| REDTEAM | 有实质结论 | 高影响攻击被回应或保留为风险 | 任一上游 |
| DECIDED | 关键分析完成 | 输出结论状态+停止理由 | EVIDENCE/MECHANISM/OPTIONS |
| EXECUTION | 用户要落地/任务即规划 | 有可执行计划+验收 | DECIDED |
| DELIVERED | 判断/规划结束 | 简报可独立阅读 | — |

## 4. 停止条件（满足任一即可停止深入）
- 关键结论已足以支持用户当前决策，新增信息预期价值低于成本（VOI 闸门）。
- 关键未知当前无法解决，且已明确其影响范围。
- 用户选择停止或明确只要简版。
- 风险/专业边界要求转交专业人士或现实验证。
- 再分析只会重复已有论点，不改变选项排序或结论。

**禁止**：以"已走完步骤"为停止理由；以"还可以再分析"无限延长。

## 5. 重开条件与上限
- 触发：新证据推翻关键事实；目标/约束改变；关键假设失败；执行反馈改变可行性；红队发现未处理致命漏洞。
- **上限**：REOPENED 最多 2 轮；超过则强制冻结为"当前最佳判断 + 不确定性清单"，交用户决定是否继续。
- 重开保留旧决策记录，不覆盖历史判断。

## 6. 分析预算（防无限展开）
- 判断引擎单轮核心模块调用预算 ≤7 个；超出须在 T11 说明为何必要。
- 每次模块调用须有新的输入或新问题；重复调用无新信息视为违规。
