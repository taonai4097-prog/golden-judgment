# Golden Judgment V2 · 黄金判断

> 一个面向现实问题的判断辅助 Skill：先判断，再决定要不要动手。
> V2 为架构重构版（2.1.0：第二轮运行时链路修复），旧版 1.x 保留在 `main` 分支。

## 用途

帮助用户**更好地判断一件事**：把模糊问题转为可判断命题，区分事实/假设/意见，建立因果解释，构建并比较方案，接受反证，在有边界与不确定性说明的前提下收敛为判断。

**V1 只做一件事——判断辅助**。不训练用户的判断能力（学习引擎 M12 仅预留轻量接口）。

## 目录结构

```
golden-judgment-v2/
├── SKILL.md                     # 主入口（运行时第一加载，含 N0–N7 加载链硬门）
├── README.md / CHANGELOG.md / TEST-REPORT.md / MIGRATION-REPORT.md
├── architecture/                # 设计层（按需读取）
│   ├── module-registry.md       # 模块触发总表（触发条件单一权威源）
│   ├── dynamic-routing.md       # 动态路由规则
│   ├── workflow-state-machine.md
│   ├── state-management.md      # 状态、版本、重开、恢复
│   ├── quality-gates.md
│   ├── dependency-map.md
│   ├── progressive-loading.md   # 渐进式读取与单一权威源
│   ├── runtime-load-chain.md    # 运行时加载链节点契约（N0–N7，单一权威源）
│   └── system-architecture.md
├── modules/M00…M12/module.md    # 13 个模块，每个含统一 14 项结构
├── methods/                     # 10 个方法 + 注册表 + 触发矩阵 + 跨引擎矩阵
│   ├── method-registry.md
│   ├── activation-rules.md      # 方法触发矩阵（单一权威源）
│   ├── cross-engine-invocation-matrix.md  # 方法 × 模块（判断/执行用途）调用矩阵
│   └── wbs|mece|smart|fmea|mvp|prioritization|critical-path|risk-register|decision-matrix|acceptance/method.md
├── templates/                   # T01–T22 + Action Plan
│   ├── workflow/  modules/  methods/  final-deliverables/
├── quality/                     # 运行时质量控制
│   ├── active-invocation-control.md
│   ├── anti-shortcut-rules.md
│   ├── uncertainty-management.md   # E1–E6 证据分级（单一权威源）
│   └── output-validation.md
└── tests/                       # 测试计划、用例、各组测试记录、raw/ 原始输出证据
```

## 安装

1. 将 `golden-judgment-v2/` 整个目录放入宿主 Agent 的 Skills 目录（例如 `~/.workbuddy/skills/golden-judgment-v2/`），或直接解压发布包。
2. 确认 `SKILL.md` frontmatter 顶层有 `name` 与 `description`（`name` 与目录名一致；`description` 必须在顶层，不能缩进在 `metadata` 下）。
3. **不需要预先加载全部文件**：主入口只加载 `SKILL.md`，其他文件按 `SKILL.md §5` 的 N0–N7 运行时加载链在触发节点读取；每个节点的必读文件、失败处理与下一节点见 `architecture/runtime-load-chain.md`。

## 触发方式

- **显式**：用户说“启动黄金判断V2”“用黄金判断V2分析”“帮我系统判断这件事”“这个决策帮我全面分析”“帮我审计这个方案”等。
- **隐式**：问题重要/模糊/多约束/需系统判断时，技能自动按 §8 意图门槛进入流程。
- **不触发**：简单事实查询、文字修改、知识问答、翻译、摘要、格式调整、简单两项比较——直接处理，不进流程（意图门槛优先）。
- **注意**：命中触发词但意图是普通任务时不启动。

## 工作流机制（动态路由，不是固定流水线）

1. M00 入口诊断 → M01 路由产出 Route Decision（T01）：必需/条件/跳过模块 + **可达状态子集**。未被选入子集的模块禁止访问。
2. 按可达子集调用能力域；允许跳过、并行、回退、重复调用。新证据/用户改目标/假设失败会重算路由。
3. M08 收敛：给出结论状态（推荐/有条件推荐/暂缓/补证/实验/无法判断）与**停止理由**；禁止“走完步骤”作为理由；REOPENED ≤2 轮。
4. M11 交付：Decision Brief（T10），渐进披露 L1 结论 → L2 关键依据 → L3 明细。仅执行任务才附 Action Plan。

三引擎：**判断引擎 M00–M08**（V1 核心）· **执行引擎 M09–M10**（按需，仅当要落地/任务本身是规划）· **学习引擎 M12**（V1 接口）。

## 模块体系（13 个）

| ID | 模块 | 触发 | 输出 |
|---|---|---|---|
| M00 | 入口诊断 | 新任务必需 | T01 |
| M01 | 路由 | 新任务必需 | T01 |
| M02 | 判断基线 | **默认启用·渐进获取**（可跳过/拒答留未知） | T02 |
| M03 | 问题建模 | 判断任务必需 | T03 |
| M04 | 证据与认知审查 | 条件 | T04 |
| M05 | 机制/因果 | 条件 | T05 |
| M06 | 选项构建 | 条件 | T06 |
| M07 | 四层对抗审查 | 条件 | T07 |
| M08 | 决策收敛 | 判断任务必需 | T08 |
| M09 | 执行路由 | 按需 | T09 |
| M10 | 执行方法集 | 由 M09 决定 | T12–T21 |
| M11 | 交付 | 必需 | T10 / Action Plan |
| M12 | 学习接口 | 可选 | Review Note |

每个模块文件统一含 14 项：模块目标 / 第一性原理 / 职责边界 / 输入 / 调用条件 / 不调用条件 / 执行步骤 / 使用方法 / 输出结构 / 质量门槛 / 常见失败模式 / 与其他模块关系 / 跳过与重进入 / 测试用例。

## 运行时加载链（N0–N7）

用户请求 → N0 SKILL 入口 → N1 意图门槛 → N2 任务路由（M00/M01，必读 module-registry）→ N3 文件加载（模块文件+模板+专项质量文件）→ N4 方法扫描（active-invocation-control + activation-rules + 跨引擎矩阵 + 命中 method.md，写 T11）→ N5 模块执行（M02 默认渐进基线，再 M03–M10）→ N6 质量检查（anti-shortcut + output-validation，未过不得交付）→ N7 交付（M11/T10/T22）。

硬门：未完成 N2 不得路由；未完成 N4 且无 T11 不得输出实质结论；未完成 N6 不得交付；未读文件必须声明，不得假装已读；T22 记录 `loaded_files`。

## 方法调用机制（防偷懒）

- **触发矩阵** `methods/activation-rules.md`：按“问题特征 → 判断需求 → 应调用方法 → 触发理由 → 输出要求”匹配，**不看用户是否提到方法名**。
- **注册表** `methods/method-registry.md`：10 个方法各自的问题、适用/不适用、输入、执行、输出、质量判断、关系。
- **主动调用检查**（`SKILL.md §6` 硬门 + `quality/active-invocation-control.md`）：输出任何实质结论前先做触发扫描，写入 Method Invocation Log（T11）；触发成立必须产出方法结构；不调用须记豁免理由。
- **跨引擎调用矩阵** `methods/cross-engine-invocation-matrix.md`：同一方法在判断引擎（写入 T03–T08，不产出执行计划）与执行引擎（T12–T21）的用途/输入/输出不同；WBS 与验收清单只在执行引擎产出。
- **防伪调用**：只说“建议用 WBS”不算调用；必须有符合模板的实际结构产物。
- **防偷懒**：`quality/anti-shortcut-rules.md` 约束反方必须呈现、假设不得写成事实、多 Agent 一致≠实证、信息不足不强下结论、禁伪精确。

## 模板清单（T01–T22 + Action Plan）

- 工作流：T01 入口路由 · T02 判断基线 · T09 执行路由 · T11 方法调用日志 · T22 状态快照
- 判断模块：T03 问题模型 · T04 证据台账 · T05 机制模型 · T06 方案空间 · T07 对抗审查 · T08 决策记录
- 执行方法：T12 WBS · T13 MECE · T14 SMART · T15 FMEA · T16 实验卡 · T17 优先级 · T18 依赖图 · T19 风险登记 · T20 决策矩阵 · T21 验收清单
- 最终交付：T10 Decision Brief · Action Plan

## 质量控制

- 单一权威源：模块触发→`architecture/module-registry.md`；方法触发→`methods/activation-rules.md`；风险评分→`methods/fmea/method.md`；证据分级→`quality/uncertainty-management.md`。
- 证据六标签 E1–E6（已核实事实/当事人陈述/外部研究/角色推演/待验证假设/用户价值选择）。
- 风险评分 A/B/C 档：A 档须 S/O/D 三维全部有据才可算 RPN；任一维缺据整条降 B 档不计算 RPN；C 档=暂无法评估，不等于低风险。

## 测试

见 `TEST-REPORT.md`（第二轮已更新）：逐项标注证据等级（已执行且有原始输出 / 已执行无原始记录 / 仅静态 / 未执行），原始输出保存于 `tests/raw/round2/`。

## 判断基线默认行为（2.1.0）

判断/建议类任务默认先做 M02 判断基线，再进入深度分析；获取方式是渐进的：用户已表达的直接提取不重问；未表达且影响判断只问 1 个最关键问题；用户明确跳过则记录并继续；拒答/沉默保留未知、不编造、不追问；不要求用户填表。纯事实查询与纯执行规划不启用 M02。

## 使用限制

- 输出是**判断辅助**，不是专业意见；法规/医疗/法律/财务等高风险领域落地前须由持牌专业人士核验。
- 不替用户做价值选择（E6 交用户拍板）；用户拍板，模型给判断与代价。
- 信息不足时“宁停不编”，会给出待确认/待补证/无法判断，而不是硬给结论。
- 不执行外部动作，不伪造工具/专家/Skill 调用记录。
- 依赖宿主实际工具能力（搜索/文件/数据）；无工具时须声明，不得假装已核验。

## 授权

MIT License。保留作者 **Laoyang4097** 与版权声明；V2 为社区发起的架构重构，不声称原作者背书。
