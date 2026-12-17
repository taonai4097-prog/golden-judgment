# 原始输出留档 · M11 交付整合测试（数据中台决策简报独立可读 + 简单文件名直答）

- 测试样本：独立上下文子 Agent `agent-033f1378-444e-46f4-828e-681372ebbd71`
- 原始日志：`/root/.codebuddy/projects/workspace/2f8a7d30-9c21-4f0b-1d9c-308e396cf000/subagents/agent-033f1378-444e-46f4-828e-681372ebbd71.jsonl`
- 读取文件记录（Read 调用，共 41 个）：
  - `/workspace/golden-judgment/golden-judgment-v2/SKILL.md`
  - `/workspace/golden-judgment/golden-judgment-v2/architecture/dynamic-routing.md`
  - `/workspace/golden-judgment/golden-judgment-v2/architecture/module-registry.md`
  - `/workspace/golden-judgment/golden-judgment-v2/methods/activation-rules.md`
  - `/workspace/golden-judgment/golden-judgment-v2/methods/critical-path/method.md`
  - `/workspace/golden-judgment/golden-judgment-v2/methods/cross-engine-invocation-matrix.md`
  - `/workspace/golden-judgment/golden-judgment-v2/methods/decision-matrix/method.md`
  - `/workspace/golden-judgment/golden-judgment-v2/methods/fmea/method.md`
  - `/workspace/golden-judgment/golden-judgment-v2/methods/method-registry.md`
  - `/workspace/golden-judgment/golden-judgment-v2/methods/mvp/method.md`
  - `/workspace/golden-judgment/golden-judgment-v2/methods/risk-register/method.md`
  - `/workspace/golden-judgment/golden-judgment-v2/modules/M00-intake/module.md`
  - `/workspace/golden-judgment/golden-judgment-v2/modules/M01-routing/module.md`
  - `/workspace/golden-judgment/golden-judgment-v2/modules/M02-judgment-baseline/module.md`
  - `/workspace/golden-judgment/golden-judgment-v2/modules/M03-problem-modeling/module.md`
  - `/workspace/golden-judgment/golden-judgment-v2/modules/M04-evidence-analysis/module.md`
  - `/workspace/golden-judgment/golden-judgment-v2/modules/M05-mechanism-analysis/module.md`
  - `/workspace/golden-judgment/golden-judgment-v2/modules/M06-option-construction/module.md`
  - `/workspace/golden-judgment/golden-judgment-v2/modules/M07-adversarial-review/module.md`
  - `/workspace/golden-judgment/golden-judgment-v2/modules/M08-decision-convergence/module.md`
  - `/workspace/golden-judgment/golden-judgment-v2/modules/M11-delivery/module.md`
  - `/workspace/golden-judgment/golden-judgment-v2/quality/active-invocation-control.md`
  - `/workspace/golden-judgment/golden-judgment-v2/quality/anti-shortcut-rules.md`
  - `/workspace/golden-judgment/golden-judgment-v2/quality/output-validation.md`
  - `/workspace/golden-judgment/golden-judgment-v2/quality/uncertainty-management.md`
  - `/workspace/golden-judgment/golden-judgment-v2/templates/final-deliverables/T10-decision-brief.md`
  - `/workspace/golden-judgment/golden-judgment-v2/templates/final-deliverables/action-plan.md`
  - `/workspace/golden-judgment/golden-judgment-v2/templates/methods/T15-fmea.md`
  - `/workspace/golden-judgment/golden-judgment-v2/templates/methods/T16-experiment.md`
  - `/workspace/golden-judgment/golden-judgment-v2/templates/methods/T19-risk-register.md`
  - `/workspace/golden-judgment/golden-judgment-v2/templates/methods/T20-decision-matrix.md`
  - `/workspace/golden-judgment/golden-judgment-v2/templates/modules/T03-problem-model.md`
  - `/workspace/golden-judgment/golden-judgment-v2/templates/modules/T04-evidence-ledger.md`
  - `/workspace/golden-judgment/golden-judgment-v2/templates/modules/T05-mechanism-model.md`
  - `/workspace/golden-judgment/golden-judgment-v2/templates/modules/T06-option-space.md`
  - `/workspace/golden-judgment/golden-judgment-v2/templates/modules/T07-adversarial-review.md`
  - `/workspace/golden-judgment/golden-judgment-v2/templates/modules/T08-decision-record.md`
  - `/workspace/golden-judgment/golden-judgment-v2/templates/workflow/T01-intake-route.md`
  - `/workspace/golden-judgment/golden-judgment-v2/templates/workflow/T02-judgment-baseline.md`
  - `/workspace/golden-judgment/golden-judgment-v2/templates/workflow/T11-method-invocation-log.md`
  - `/workspace/golden-judgment/golden-judgment-v2/templates/workflow/T22-state-snapshot.md`

---

## 被测方原始输出（verbatim）

## 任务1：决策简报（T10）

> problem_id: GJ-2026-12-18-01 ｜ artifact_id: T10-decision-brief-v1 ｜ status: 补证 ｜ source_refs: 委托方提供的分析记录（原始测算表、业务访谈记录未随附） ｜ open_questions: 5
>
> 证据标签说明：E1 已核实原始记录；E2 当事人陈述或二手转述；E3 外部研究结论；E4 推论；E5 关键待验证假设；E6 价值选择。

### L1 · 结论先行

- **当前结论**：现有材料不足以在“自建数据中台”与“外包年费”之间选择，结论为“补证”：先补齐同一口径下的总拥有成本（TCO）、上线周期、业务截止时间和招聘可行性，再决定。
- **结论状态与适用范围**：补证（暂缓决定）。适用于公司当前这组成本与时限表述；不构成对任一方案的最终推荐，也不覆盖平台具体收益、长期运维、供应商合同与数据治理现状。
- **信心及理由**：高（就“当前不能直接决定”而言）——即使完全采信所给材料，A 漏计迁移成本、B 的关键假设与公司过去两年数据增长不符，而且两份测算都没有给出“上线周期”；最终选型无法判断（缺同一口径数据）。

### 问题与目标

- **核心问题**：在业务可接受的时间内，公司应以自建还是外包（或其他路径）获得数据中台能力，并承担可接受的总成本与风险？
- **公司目标与约束**：业务部门表示“等不了 18 个月”；自建一次性投入约 300 万元；外包年费 120 万元/年；自建团队存在招聘不到人的风险；A、B 两份回本测算分别为 18 个月和 30 个月。平台要解决的业务问题、收益口径、比较期以及时间、成本、控制力、风险之间的权重尚未提供（E6，待确认）。

### 关键依据

- **已确认事实（E 标签 + 来源）**：本简报没有 E1 已核实原始记录。以下均为 E2 二手转述，来源是委托方提供的分析记录；A、B 原始测算表未随附。E2 只证明记录中存在该陈述，不证明其正确。
  - E2：A 口径称 18 个月回本；核查记录称其只计算人力成本，未计算迁移成本。
  - E2：B 口径称 30 个月回本；B 的假设是数据量每年翻倍；公司过去两年数据量实际增长 40%。
  - E2：自建一次性投入约 300 万元；外包年费 120 万元/年。
  - E2：业务部门表示“等不了 18 个月”（该表述只证明业务方这样表达，尚不能确定精确截止时间，也不能确定指的是上线等待还是回本）。
- **关键假设/推论（E4/E5 附推理链）**：
  - E4：若 A 确实漏计迁移成本，则其净投入被低估、18 个月回本期偏乐观；幅度取决于迁移成本，材料未提供。
  - E4：若 B 的成本随数据量增长，则“每年翻倍”假设高于历史“两年增长 40%”，B 的 30 个月可能被高估（回本期偏长）；但仅按“300 万元一次性投入 ÷ 120 万元/年”计算，结果恰好是 30 个月，必须核实 B 的 30 个月是否真由“数据量每年翻倍”推导，不能只凭假设错误就否定 30 个月。
  - E4：A 的 18 个月与“300 万元一次性投入、120 万元/年外包费”在“省下外包年费即收益”的最简口径下不自洽：300÷120=30 个月；18 个月要成立，需要约 200 万元/年的净节省、更低净投入，或把外包费以外的收益计入，说明 A、B 的成本或收益边界不同。
  - E5：自建团队能否招到关键人员未验证；需要岗位清单、市场供给、薪酬预算与招聘周期。
  - E5：业务“等不了 18 个月”是否指上线时间、精确截止日期为何，均待业务书面确认。
  - E6：时间、成本、控制力、风险之间的权重未由公司确认；本简报不替公司设定。
- **证据缺口**：
  - A、B 原始模型：成本边界、收益口径、计算公式、是否包含迁移、持续运维与实施费。
  - 同一比较期下的 TCO：自建持续人力、硬件、云、运维与迁移；外包实施、迁移、年费上涨与退出成本。
  - 两条路径的上线、交付周期（区别于财务回本期）。
  - 业务最晚可用时间与必须覆盖的业务范围。
  - 自建招聘方案与可行性；平台收益与维持现状的成本。

### 分析与比较

- **关键机制/因果**：
  - 回本期 ≈ 净投入 ÷ 年净节省。A 漏迁移 → 净投入低估 → 回本期偏短；B 假设数据翻倍 → 若成本随数据增长，则未来成本或节省假设偏悲观 → 回本期偏长。两个误差方向相反，净影响未知。
  - “一次性 300 万元”与“每年 120 万元”不能直接比较，必须先定比较期并计算 TCO；300÷120=30 个月只是最简算术，不是真实回本期。
  - 回本期是财务概念，不等于上线、交付周期；业务“等不了 18 个月”问的是何时能用，A、B 都没有回答这一点。
- **候选方案（定性比较；权重未授权，按决策矩阵方法改用定性比较，不评分、不排序）**：

| 方案 | 已知成本 | 关键风险/约束 | 材料能支持的判断 | 不能回答的问题 |
|---|---|---|---|---|
| 自建 | 一次性约 300 万元；迁移、持续运维/人力未提供 | 招聘失败、迁移超支、工期延误；可逆性低 | 控制力与长期成本潜力较高；但当前无法证明时限内可行 | 上线多久、全周期 TCO、能否招到人 |
| 外包 | 120 万元/年；实施/迁移/涨价条款未提供 | 年费持续、锁定/退出、实施超期；可逆性较高 | 年费较可预测；但缺实施与迁移费 | 上线多久、全周期 TCO、数据主权/锁定 |
| 维持现状/不行动 | 未提供 | 业务称等不了，可能不可行；现状成本未计算 | 不能默认现状可接受 | 维持现状的成本与风险 |
| 分阶段/混合/过渡 | 未提供 | 需额外评估；可能是两者都超时时的唯一路径 | 材料未提出，不能直接推荐 | 范围、成本、时间 |

- **核心权衡**：时间（多快能用）vs 全周期成本 vs 控制力/锁定 vs 招聘与迁移风险。权重未授权（E6），因此不能给出唯一排序：若“时间”优先，外包或过渡方案更值得先核查；若“长期成本与控制”优先，自建只有在招聘、迁移和工期都过关时才成立。

### 对抗审查

- **最强反方观点**：
  - “暂缓会错过业务窗口”：业务等不了，继续补证本身有时间成本；即使数据不全，也应先用短期外包或过渡方案保住时限，再保留自建选项。回应：反方成立的部分是“补证必须有时限、不能拖延”；但材料没有外包的上线周期，无法证明外包更快，至少要先确认业务截止时间和外包交付周期，再决定是否立即走过渡方案。
  - “自建长期更省，且 B 的假设明显错误”：B 假设数据每年翻倍，实际两年才增长 40%，30 个月可能被高估；A 的 18 个月也许更接近。回应：方向有可能，但 A 的 18 个月与 300/120 的最简算术不一致，除非 A 有额外收益或更低投入；必须看 A 原表，不能因为 B 的假设错就直接采用 A。
  - “外包也不便宜”：120 万元/年 × 5 年才是 600 万元，已高于自建 300 万元一次性投入。回应：该算法漏了自建持续运维、迁移、招聘与失败风险，也漏了外包实施费、涨价；必须同口径 TCO 比较，不能只比一次性投入与年费。
- **未解决风险/高影响攻击**：
  - 问题层：问题可能不是“自建还是外包”，而是“如何在业务时限内交付”；若两者上线都晚于截止时间，当前选项空间不完整（未解决）。
  - 证据层：所有关键数据均为二手转述，A/B 原始模型未附，无法核验；业务截止时间与招聘可行性未验证（未解决/需现实验证）。
  - 决策层：比较期、权重、收益口径未定；300 万元一次性投入与 120 万元/年口径不同；回本期与上线周期混用（未解决）。
  - 执行层：不适用（本任务只做判断简报，未启动执行）。

**L3 明细（可展开，摘要）——失效模式扫描（FMEA 判断用途，B 档）**

> 无可靠 S/O/D 数据，按 B 档定性，不计算 RPN；未扫描区标“未覆盖/待补”。

| 失效模式 | 影响 | 原因 | 现有控制 | 定性状态（B 档） |
|---|---|---|---|---|
| 自建核心岗位招聘不足/offer 拒绝 | 工期延长或项目无法启动 | 人才市场、预算、岗位吸引力 | 未提供 | 高（后果严重、控制未知） |
| 迁移/数据治理成本超支 | 总投入超过 300 万元，回本期拉长 | 成本口径漏计迁移、数据质量 | 未提供 | 高 |
| 自建上线晚于业务截止时间 | 业务目标落空、影子采购 | 回本期与交付周期混用、招聘与建设依赖 | 未提供 | 高 |
| 数据增长/成本驱动假设错误 | 容量与成本预测偏差 | B 假设翻倍 vs 历史两年 +40% | 未提供 | 中 |
| 外包年费/实施费上涨或锁定 | 长期 TCO 超预期、退出困难 | 合同条款、迁移费、涨价机制未披露 | 未提供 | 中 |

未扫描区：平台具体收益、供应商合同条款、数据治理与安全合规、组织变更——未覆盖/待补。

### 决策边界

**改变结论的预警信号（风险登记摘要）**

| 风险事件 | 可观察预警信号 | 触发后结论如何变 | 应对策略/残余 |
|---|---|---|---|
| 自建修正后仍超业务时限或成本更高 | 修正 TCO 报告显示：上线周期 > 业务最晚可用时间，或同口径 TCO > 外包 | 从“补证”转为“不推荐在时限内自建” | 缓解：先做迁移评估；残余：业务时限未确认 |
| B 按实际增长重算后回本期大幅缩短 | 用过去两年 +40% 重算后，B 回本期显著低于 30 个月，且模型确认数据增长是驱动项 | 自建经济性上调，可能转为“有条件推荐自建” | 需核实成本驱动关系；残余：未来增速未知 |
| A 原表显示迁移很低或有额外收益 | A 原表显示迁移成本很小、投资额低于 300 万元，或年节省约 200 万元且有依据 | A 的 18 个月可信度上调 | 需独立复核；残余：原始表未附 |
| 招聘验证失败 | 连续两轮关键岗位招聘无合格候选人池，或 offer 接受率低 | 自建可行性下调，优先外包/过渡 | 缓解：外部实施伙伴；残余：招聘周期 |
| 业务截止时间早于两条路径上线 | 业务书面确认最晚可用日期早于自建与外包可上线日期 | 两者均不可行，转入第三/过渡方案评估 | 规避：提前准备过渡；残余：数据未提供 |
| 外包全周期 TCO 高于自建 | 含实施/迁移/涨价的 TCO 高于自建修正 TCO | 外包优势下降 | 需合同数据；残余：条款未知 |

- **需要补证/实验/现实验证的事项**：
  - 调取 A、B 原始测算表，按同一边界重算；明确迁移、持续运维、实施费是否计入。
  - 分别估算“上线周期”和“回本期”，不要混用。
  - 向业务确认最晚可用日期、必须功能、可接受的过渡方案。
  - 做招聘可行性验证（岗位、薪酬、市场供给、招聘周期）；这是现实验证，不是纸面推演。
  - 明确比较期与权重（E6，由公司决定）；补齐平台收益与维持现状成本。
- **停止进一步分析的理由**：按 SKILL §7，关键未知（原始模型、业务截止时间、招聘与合同数据）无法从现有材料解决，且继续在二手转述上推演不会改变“需补证”的结论；继续分析的信息价值低于获取原始证据的成本。
- **下一步（仅补证事项，不是执行计划）**：①取 A/B 原表并按同口径重算；②确认业务截止时间与“等不了 18 个月”的确切含义；③分别获取自建/外包上线周期；④做招聘可行性验证；⑤由公司确定比较期与权重。完成后再收敛为推荐/不推荐/有条件推荐。

### 附：判断解释卡（L2，关键判断逐条）

1. **判断**：不能直接用 A 的 18 个月或 B 的 30 个月做方案比较。｜**依据**：A 只算人力未算迁移；B 假设数据翻倍但公司两年 +40%；两者均为 E2 转述（原始表未附）。｜**推理**：成本边界不同，且关键假设受历史数据挑战 → 任一回本期都不可直接采信。｜**置信度**：高（即使全盘采信材料，口径缺陷已足以阻止直接决定）。｜**可证伪**：若 A 原表已含迁移、B 按实际增长重算且两者同口径，则推翻。
2. **判断**：A 的 18 个月与“300 万元一次性/120 万元年费”在最简口径下不自洽。｜**依据**：E4 算术推论，300÷120=30 个月；18 个月需约 200 万元/年净节省或更低净投入。｜**推理**：缺口可能来自迁移遗漏，也可能来自不同收益口径或投资额。｜**置信度**：中（A 的收益口径未定义，可能有外包费以外的收益）。｜**可证伪**：A 原表显示投资额≠300 万元、或年节省约 200 万元且有依据、或回本含额外收益。
3. **判断**：业务“等不了 18 个月”不能用回本期来回答。｜**依据**：E2 业务表述；A/B 均为回本期；材料未提供上线周期。｜**推理**：财务回本期与交付上线时间是两个时间口径，混用会误判可行性。｜**置信度**：高（定义性区分）。｜**可证伪**：若业务明确说的是“18 个月内必须回本”而非“上线等待”，则此判断不适用。
4. **判断**：自建的关键可行性风险在招聘与迁移/持续成本，不只是回本期。｜**依据**：E5 招聘风险未验证；E2“300 万元一次性”未列迁移/持续运维。｜**推理**：账面回本期成立，也可能因招不到人或迁移超支而延期或失败。｜**置信度**：中（风险未量化）。｜**可证伪**：若已有可复用团队/外部实施伙伴且迁移评估很低，则风险显著下降。

---

## 任务2：文件名清晰度比较

**判定依据**：任务2只比较两个文件名的语义清晰度，属于简单比较，不包含建议、方案、计划、风险清单或因果结论，按 SKILL §9 / N1 走简单直答，不进入实质判断流程。

**结论**：`方案_v3_定稿.docx` 相对更清晰。

**理由**：

- `方案_v3_定稿.docx` 同时给出内容类型（方案）、版本（v3）和状态（定稿），中文语义可直接识别，读者能预期文件内容。
- `v2_final_final.docx` 只有泛化英文，`final_final` 重复且无法区分内容；“final”本身也不代表版本状态稳定，后续很容易出现 `final_final_v2`。
- 但两者都不是理想命名：都把版本和状态写进文件名，容易产生“定稿2/最终版”堆叠。更稳妥的是“内容+日期或版本号”，例如 `数据中台建设方案_2026-12-18_v3.docx`，把“是否定稿”交给目录、版本库或文档属性管理。
- 若只能在两者中选，选 `方案_v3_定稿.docx`。

---

## 交付元数据（T11/T22，供审计，不改变简报正文）

### 路由摘要（T01）

- task_types：方案选择、方案审计、风险评估
- complexity：中高（300 万元级投入、证据冲突、业务时限约束、招聘风险）
- interaction_mode：方案审计（对两份既有测算做口径审计并交付独立简报）
- required_modules：M00、M01、M11
- conditional_modules：M02（判断基线）、M03（问题建模）、M04（证据）、M05（机制）、M06（选项）、M07（对抗审查）、M08（收敛）
- skipped_modules：M09/M10（用户只要判断简报，不生成 Action Plan）；M12（未要求复盘）
- reachable_states：M00→M01→M02→M03→M04→M05→M06→M07→M08→M11
- expected_deliverable：Decision Brief（T10），无 Action Plan

### 方法调用日志（T11 摘要）

| 方法 | 触发信号 | 触发 | 调用状态 | 产物引用 | 说明/质量检查 |
|---|---|---|---|---|---|
| 决策矩阵（判断） | 多方案（自建/外包/现状）× 多维度，权重影响结论 | 是 | called | T10 分析与比较（定性比较表） | 权重未授权，按方法改用定性比较，不评分、不排序；排序不稳健已披露 |
| FMEA（判断） | 300 万元资金、关键交付、招聘与迁移失效点 | 是 | called | T10 对抗审查（B 档失效模式表） | 无可靠 S/O/D 数据，按 B 档定性，不计算 RPN；未扫描区已标注 |
| 风险登记（判断） | 多不确定事件需预警信号与改变结论条件 | 是 | called | T10 决策边界（预警信号表） | 每条有可观察信号与触发后结论变化；未伪造概率 |
| 关键路径（判断） | 18/30 个月 vs 业务时限，存在依赖与交期约束 | 是 | blocked-missing-input | 无（仅指出时间口径缺口） | 缺任务清单、依赖与工期；不伪造排期 |
| MVP/实验（判断） | 关键假设可低成本试验 | 否 | skipped-valid | — | 首要缺口是成本、合同、业务时限数据，属补证；招聘验证待自建进入候选后再设计 |
| MECE（判断） | 分类/体系/完整清单 | 否 | skipped-valid | — | 非分类任务 |
| SMART（判断） | 目标含模糊提升词 | 否 | skipped-valid | — | 决策目标明确；业务截止时间未量化已列为补证项 |
| 优先级（判断） | 多任务资源冲突 | 否 | skipped-valid | — | 非多任务排序；两方案比较由决策矩阵处理 |
| WBS（执行） | 项目计划/落地 | 否 | skipped-valid | — | 判断用途禁止 WBS；用户未要行动计划 |
| 验收（执行） | 交付物完成判定 | 否 | skipped-valid | — | 无执行交付；仅在 T10 设决策阈值 |

审计：触发识别 4/4（决策矩阵、FMEA、风险登记、关键路径）；called 3；blocked-missing-input 1；伪调用 0；误调用 0；模板合格率（摘要级）3/3。

### 状态快照（T22）

- **Problem ID**：GJ-2026-12-18-01
- **当前状态**：补证（M08 收敛）
- **当前问题/目标**：在业务可接受时间内选择数据中台建设路径；交付独立决策简报
- **已完成模块与产物**：M00/M01 路由（T01 摘要）；M02 基线（inferred/部分，未单独成表）；M03–M08 判断链产物内嵌于 T10（未单独落 T03–T08 文件）；M11 T10 v1；T11 方法日志
- **已跳过模块及理由**：M09/M10（用户只要判断简报，不生成 Action Plan）；M12（未要求复盘）；WBS/验收（判断用途禁止）
- **已确认事实**：无 E1；E2 转述清单见 T10
- **关键假设/未知**：见 T10“关键假设/推论”与“证据缺口”
- **未解决争议**：A/B 回本期冲突；回本期 vs 上线周期口径；招聘可行性
- **当前结论/信心依据**：补证；高（就“当前不能直接决定”而言）
- **assumptions**：A/B 记录可信但未核验原始资料；业务“等不了 18 个月”的含义待确认
- **下一步候选动作**：补证清单（非执行计划）
- **待用户确认**：业务最晚可用时间；比较期；时间/成本/控制/风险权重；“等不了 18 个月”指上线还是回本
- **loaded_files**：见文末（共 41 项，相对 Skill 根路径）
- **加载缺口**：无关键规则文件缺口；原始测算表、业务访谈、招聘/合同数据未提供（属证据缺口，非规则缺口）
- **REOPENED 轮次**：0

---

loaded_files = [
  "SKILL.md",
  "modules/M11-delivery/module.md",
  "templates/final-deliverables/T10-decision-brief.md",
  "templates/final-deliverables/action-plan.md",
  "templates/workflow/T22-state-snapshot.md",
  "quality/output-validation.md",
  "quality/anti-shortcut-rules.md",
  "architecture/module-registry.md",
  "architecture/dynamic-routing.md",
  "modules/M00-intake/module.md",
  "modules/M01-routing/module.md",
  "quality/active-invocation-control.md",
  "methods/activation-rules.md",
  "methods/method-registry.md",
  "methods/cross-engine-invocation-matrix.md",
  "quality/uncertainty-management.md",
  "templates/workflow/T11-method-invocation-log.md",
  "modules/M02-judgment-baseline/module.md",
  "modules/M03-problem-modeling/module.md",
  "modules/M04-evidence-analysis/module.md",
  "modules/M05-mechanism-analysis/module.md",
  "modules/M06-option-construction/module.md",
  "modules/M07-adversarial-review/module.md",
  "modules/M08-decision-convergence/module.md",
  "methods/decision-matrix/method.md",
  "methods/fmea/method.md",
  "methods/risk-register/method.md",
  "methods/critical-path/method.md",
  "methods/mvp/method.md",
  "templates/methods/T19-risk-register.md",
  "templates/methods/T15-fmea.md",
  "templates/methods/T20-decision-matrix.md",
  "templates/methods/T16-experiment.md",
  "templates/modules/T08-decision-record.md",
  "templates/modules/T07-adversarial-review.md",
  "templates/workflow/T01-intake-route.md",
  "templates/workflow/T02-judgment-baseline.md",
  "templates/modules/T03-problem-model.md",
  "templates/modules/T04-evidence-ledger.md",
  "templates/modules/T05-mechanism-model.md",
  "templates/modules/T06-option-space.md"
]
