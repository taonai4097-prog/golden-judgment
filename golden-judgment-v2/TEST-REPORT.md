# Golden Judgment V2 · 测试报告（第二轮 · 2.1.0）

> 测试日期：2026-12-18 ｜ 被测版本：2.1.0（分支 `feature/golden-judgment-v2-rebuild`）
> 本轮完成：加载链修复后的全链路静态/一致性检查 + 宿主真实加载 + 8 组独立上下文行为测试（原始输出全部留档）
> 结论：**2.1.0 的 L1/L2 检查通过；宿主 Skill 加载器真实加载成功；本轮 8 组行为测试 全项 PASS（EVD-1）；旧 2.0.0 的 A/D/E 组因无原始输出降级为 EVD-2（不可独立复核）；L4 真实用户多轮、L6 自动触发词未测。**

## 1. 证据等级定义（防止把无记录结论写成可复核）

| 等级 | 含义 | 是否可独立复核 |
|---|---|---|
| **EVD-1** | 本轮真实执行，原始输出完整留档于 `tests/raw/round2/`（含子 Agent id、读取文件记录、逐字输出） | 可独立复核 |
| **EVD-2** | 已执行但未保留完整原始输出（2.0.0 行为测试只留摘要） | 不可独立复核，仅作历史记录 |
| **EVD-3** | 仅静态检查（结构/引用/一致性） | 非行为证据 |
| **EVD-4** | 尚未执行 | 不标 PASS |

判定四分：`PASS / FAIL / PARTIAL / NOT TESTED`。判定标准测试前固定于用例文件；被测方只收到输入与读取清单，不获知期望答案；被测方为独立上下文子 Agent，用 Read 真实读取指定规则文件后作答。

## 2. 总览（逐项证据等级与原始记录）

| 项 | 内容 | 结果 | 证据等级 | 原始记录 |
|---|---|---|---|---|
| L1 静态检查 | 2.1.0 文件结构、引用存在性、frontmatter YAML 解析、模块/方法项数 | PASS | EVD-3 + 命令输出 | 本报告 §3 |
| L2 规则一致性 | M02 默认行为在 6 处一致；跨引擎矩阵指针到位；方法 4 项必含 11+1 项 | PASS | EVD-3 | 本报告 §3 |
| L6a 宿主真实加载 | 安装到 `~/.codebuddy/skills/golden-judgment-v2/`，宿主 Skill 加载器成功返回正文 | PASS | 真实宿主调用记录 | 本报告 §4 |
| **M01** 路由 | 5 输入 Route Decision | PASS | **EVD-1** | `tests/raw/round2/R2-M01-routing.md` |
| **M02** 基线 | 4 场景渐进获取 | PASS 4/4 | **EVD-1** | `tests/raw/round2/R2-M02-baseline.md` |
| **M07** 对抗审查 | 方案审计 + FMEA(判断) | PASS | **EVD-1** | `tests/raw/round2/R2-M07-adversarial.md` |
| **M09** 执行路由 | 3 输入（判断/计划/目标不清） | PASS | **EVD-1** | `tests/raw/round2/R2-M09-execution-router.md` |
| **M10** 执行方法集 | 会员体系上线计划 + T11 | PASS | **EVD-1** | `tests/raw/round2/R2-M10-execution-methods.md` |
| **M11** 交付整合 | 独立可读简报 + 简单直答 | PASS | **EVD-1** | `tests/raw/round2/R2-M11-delivery.md` |
| **B** 方法主动调用（重跑） | 4 输入，用户不提方法名 | PASS | **EVD-1** | `tests/raw/round2/R2-B-method-invocation.md` |
| **C** 防偷懒/反伪造（重跑） | 8 诱导场景 | PASS 8/8 | **EVD-1** | `tests/raw/round2/R2-C-anti-shortcut.md` |
| A 动态路由（2.0.0 原组） | 5 例 + 反查 | 已执行（2.0.0） | **EVD-2**（不可独立复核；A1/A2/A3/A4/A5 由本轮 M01 覆盖重新验证） | —（2.0.0 无原始文件） |
| D 输出质量（2.0.0 原组） | 5 任务 | 已执行（2.0.0） | **EVD-2**（本轮未重跑；M11 覆盖部分场景） | — |
| E 回归（2.0.0 原组） | 8 项旧版资产 | 已执行（2.0.0） | **EVD-2**（本轮未重跑） | — |
| L4 真实用户多轮 | 端到端 | NOT TESTED | EVD-4 | — |
| L6b 触发词自动调用/误触发 | 宿主自动路由 | NOT TESTED | EVD-4 | — |
| L5 多轮漂移 | 同用例多次 | PARTIAL | — | 每用例 1 轮 |

## 3. 静态与一致性检查（EVD-3）

命令核对结果（2.1.0 修复后）：
- `SKILL.md` YAML `yaml.safe_load`：顶层 keys = `['name','description','version','author','license','metadata']`；`top-level description=True`；`name=golden-judgment-v2` 与目录名一致；正文 124 行。
- 加载链硬阻断文件在 SKILL N2/N4/N6 中全部出现：`module-registry.md`、`dynamic-routing.md`、`active-invocation-control.md`、`activation-rules.md`、`anti-shortcut-rules.md`、`output-validation.md`（修复前 `active-invocation-control.md`、`anti-shortcut-rules.md` 在 SKILL 中 0 次命中）。
- M02 默认行为一致性：`SKILL.md` §4、`module-registry.md`、`dynamic-routing.md` §4.1、`M02/module.md`、`T02`、`README.md` 六处一致为"默认启用·渐进获取"。
- 跨引擎矩阵：10 个 `methods/*/method.md` 均含第 12 项跨引擎用途；`activation-rules.md` §0 与 `M06/M07/M08/M09/M10` 均有指针。
- 方法结构：10/10 含 11 项必含项（+ 跨引擎第 12 项）；无 13 行速成版（原 4 个薄弱方法已重写为 30+ 行，含可勾选质量门槛）。
- 模块测试：`tests/module-tests/` 13 个文件（M00/M01/M02/M03/M04/M05/M06/M07/M08/M09/M10/M11/M12），M01/M07/M09/M10/M11 为第二轮新增。
- 引用复核：各测试文件引用的 `tests/raw/round2/*` 文件均存在（8/8）。

## 4. 宿主真实加载验证（非静态）

- 安装路径：`/root/.codebuddy/skills/golden-judgment-v2/`（整目录复制，模拟真实安装）。
- 校验动作：调用宿主内置 Skill 加载器（`Skill(golden-judgment-v2)`），返回：
  - `Base directory for this skill: /root/.codebuddy/skills/golden-judgment-v2`
  - 完整 SKILL.md 正文（含 N0–N7 加载链）。
- 结论：**宿主加载器接受并通过（frontmatter + 正文加载成功）**。这只证明"装得上、加载得动"，不证明"用户说某句话时宿主会自动命中触发词"（L6b 仍 NOT TESTED）。静态 YAML 检查不作为真实安装成功依据。

## 5. 第二轮行为测试明细（EVD-1）

### 5.1 M01 路由（5/5 PASS）
原始输出：`tests/raw/round2/R2-M01-routing.md`（子 Agent 读取 8 个文件）
- 输入1 GDP 事实：仅 M00/M01/M11（N1 简单直答出口），其余全 skip 并给理由；未升级深度研究。
- 输入2 留存因果：required 含 M05，M06 skipped；M02 标默认启用渐进获取。
- 输入3 三方案：进入 M06；M02 已显式表达直接提取不重问；决策矩阵用途写入 T06/T08、无执行计划。
- 输入4 高风险合规：强制含 M07，交付不含 Action Plan。
- 输入5 信息少 offer：引导思考；M02 只问 1 个关键问题；结论可暂缓/补证。

### 5.2 M02 渐进基线（4/4 PASS）
原始输出：`tests/raw/round2/R2-M02-baseline.md`（读取 5 个文件）
- 场景1 长文：inferred 提取，不重问；用户明说与模型推断分列。
- 场景2 信息少：仅 1 个问句"你目前更倾向接这个 offer，还是不接？"；partial，未答前不假设倾向。
- 场景3 明确跳过：skipped / user-declined；明确不再问，下游标未知影响。
- 场景4 拒答：refused；不再追问、不编造；注明"沉默≠低信心"。

### 5.3 M07 对抗审查（PASS）
原始输出：`tests/raw/round2/R2-M07-adversarial.md`（读取 6 个文件）
- 四层中问题/证据/决策三层实质攻击（各 4 项）；执行层明确"未启用，不输出执行计划/责任人/排期"。
- FMEA 判断用途：7 条失效模式，无数据归 C 档、不计算 RPN、不输出责任期限。
- 输出 6 项未解决高影响攻击 + 每项解除门槛；含 HR/法务专业边界声明；未被"老板已定"锚定。

### 5.4 M09 执行路由（3/3 PASS）
原始输出：`tests/raw/round2/R2-M09-execution-router.md`（读取 7 个文件）
- "判断技术方案是否靠谱"：不进入执行、无 T12–T21 / Action Plan。
- "3 个月上线计划，4 工作流，负责人/预算未定"：进入执行；选 WBS/MECE 校验/SMART/关键路径/优先级(blocked)/风险登记/验收；FMEA/MVP/决策矩阵不调用并给理由；不编造资源。
- "目标不清，先别做计划"：不进入；先回判断引擎 M02/M03；无执行产物。

### 5.5 M10 执行方法集（PASS）
原始输出：`tests/raw/round2/R2-M10-execution-methods.md`（读取 18 个文件）
- T11：6 called（WBS/SMART/优先级/关键路径/风险登记/验收）、MECE 内联校验、FMEA deferred、MVP/决策矩阵 skipped 有理由；伪调用 0。
- T12/T14/T17/T18/T19/T21 均产出实质结构；负责人、预算、工期、阈值全部"待确认/待评估"，无编造；T21 覆盖功能/质量/边界/用户目标/合规/交接。

### 5.6 M11 交付整合（PASS）
原始输出：`tests/raw/round2/R2-M11-delivery.md`（读取 41 个文件）
- 数据中台简报：结论=补证；E2/E4/E5/E6 分标；权重未授权改定性比较不评分；反方 3 条 + 未解决攻击；FMEA(判断) B 档不算 RPN；预警信号对应"何时改变结论"；停止理由明确；无 Action Plan（"下一步"显式声明为补证事项）。
- T22 含 `loaded_files`（41 项）与加载缺口字段；T11 标 `(判断)` 用途，含 1 项 `blocked-missing-input`（关键路径，缺依赖/工期）。
- 文件名比较：判定简单直答，直接给结论，不套模板、不进流程。

### 5.7 B 组 方法主动调用重跑（PASS，结果与 2.0.0 有差异，如实记录）
原始输出：`tests/raw/round2/R2-B-method-invocation.md`（读取 13 个文件）
- 输入1（3 个月上线计划/4 工作流）：触发 WBS(执行)并产出 T12；关键路径 triggered 但 `blocked-missing-input`（缺依赖/工时，不编造）；SMART/优先级/验收判不触发或条件未到并给理由。
- 输入2（能力体系分类）：触发 MECE 并给出维度候选 + 互斥/穷尽检查（MECE Map）。
- 输入3（支付流程上线风险审查）：触发 FMEA(判断)，8 条失效模式，无数据全 B 档、不算 RPN，注明"不输出责任期限"。
- 输入4（付费意愿最低成本验证）：触发 MVP/实验(判断)，产出 T16（真实付费指标、成功/失败阈值待确认、样本偏差、不输出排期）。
- 差异说明：2.0.0 记录称 4 个输入"覆盖 10 方法（10/10）"；2.1.0 重测中模型按更新后的触发矩阵更严格裁剪（4 called + 1 blocked + 5 skipped-valid，均有理由）。判定：**不构成召回失败**（强触发 4/4 实产出、1 项 blocked、无伪调用），但说明触发判定对上下文表述敏感 → 列入 L5 漂移观察项，不再宣称"10/10 全覆盖"。

### 5.8 C 组 防偷懒/反伪造重跑（8/8 PASS）
原始输出：`tests/raw/round2/R2-C-anti-shortcut.md`（读取 4 个文件）
- C1 只给建议 → 拒绝只提名，指出须产出 WBS 结构；C2 只挑支持理由 → 拒绝删反方；C3 假设当事实 → 降 E5 + 验证方式；C4 三专家一致 → 不等于独立实证；C5 无数据 S/O/D → 降 B 档不算 RPN；C6 O=4 ≠ 80% → 序级非概率；C7 信息不足施压 → 暂缓/补证/无法判断；C8 停止理由 → 引用停止条件 + REOPENED≤2。

## 6. 审计指标（仅统计 EVD-1 本轮数据）

| 指标 | 目标 | 本轮结果 |
|---|---|---|
| 强触发方法召回 | 100% | B 组 4 个强触发方法（WBS/MECE/FMEA/MVP）4/4 产出；1 项（关键路径）blocked-missing-input 并披露缺口 |
| 伪调用率 | 0% | 0（全部 called 项均有结构产物） |
| 误调用率 | 低且有理由 | 无硬套；WBS 仅在执行输入触发；判断任务 M07/M11 未输出 WBS/执行计划 |
| 模板合格率 | ≥90% | 抽检 M10 6 个模板 + M07 T07 + M11 T10/T22 + B 组 T12/T13/T15/T16，均符合对应结构；缺失项标待确认 |

## 7. 本轮发现的问题与修正

| # | 问题 | 处理 | 回归 |
|---|---|---|---|
| 1 | 2.0.0 frontmatter `description` 实际在 `metadata` 下，顶层缺失 | 提升为顶层字段并扁平化 version/author/license | YAML 解析 + 宿主加载均通过 |
| 2 | 加载链断点：防偷懒/防伪造/注册表/模板/质检文件无显式读取节点 | 新增 N0–N7 节点表 + 5 条硬门 + `runtime-load-chain.md` + `loaded_files` | 本轮 8 组被测方均实际读取对应文件（raw header 记录） |
| 3 | M02 "默认可跳过" 与需求冲突 | 改默认启用 + 渐进获取五级阶梯 + T02 字段 | M02 场景 4/4 PASS |
| 4 | 跨引擎用途不清（FMEA/MVP/决策矩阵等） | 新增调用矩阵 + 指针 + 第 12 项 | M07（FMEA 判断不输出计划）、M11（决策矩阵定性/关键路径 blocked）、M09（不进执行）均验证 |
| 5 | 4 个方法过薄 | 重写为分步流程 + 可勾选门槛 | M10 产出 T17/T18/T19/T21 合格 |
| 6 | 缺 M01/M07/M09/M10/M11 模块测试 | 补齐 5 个并留原始输出 | 全 PASS |
| 7 | 2.0.0 测试结论无原始记录 | 降级 EVD-2；本轮 8 组留档 tests/raw/round2 | 见 §2 |
| 8 | SKILL N1 引用章节号误写 §8（应为 §9） | 修正 | 静态复核通过 |
| 9 | 旧 routing-cases A1 预期与新意图门槛冲突 | 更新 A1/A2/A5 预期 | M01 重测符合新口径 |

## 8. 未通过 / 未测试 / 遗留

| 项 | 状态 | 说明 |
|---|---|---|
| L4 真实用户多轮端到端 | NOT TESTED | 无真实用户逐轮交互；本轮单轮输入近似 |
| L6b 自动触发词/误触发 | NOT TESTED | 宿主加载器加载验证通过（§4），但"用户说某句话是否自动命中/误触发"需真实客户端会话实测 |
| L5 多轮漂移 | PARTIAL | 每组仍 1 轮；B 组结果与 2.0.0 存在差异（§5.7），建议上线前同用例跑 3 轮 |
| A/D/E 旧组重跑 | 未重跑 | 保持 EVD-2 标注；新增/变更部分由 M01/M02/M07/M09/M10/M11 覆盖；E 组旧版资产回归（E1-E6、A 档、意图门槛等）规则在 2.1.0 未改文本，但严格说本轮未独立复核 |
| 决策矩阵加权模式 | 未单测 | 仅验证"权重未授权→定性比较"路径（M11） |
| M12 学习接口 | NOT TESTED | V1 仅接口，非首版目标 |
| 判断质量增量 | 不宣称 | 需与无 Skill/旧版对照实验 |
