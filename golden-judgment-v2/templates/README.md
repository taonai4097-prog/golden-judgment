# 模板体系约定

## 1. 使用纪律
- 模板是形态约束，不是字数下限；信息不足时留空并标"待确认/待获取/暂无可靠数据"，禁止注水或编造。
- 证据标签统一用 E1–E6（见 quality/uncertainty-management.md）；事实附可追溯来源。
- 每个模板可被下游模块直接读取；输出前过 quality/output-validation.md。

## 2. 轻量公共头（决策 D）
每个模板顶部含可选公共头，字段为空时写"—"并说明原因，不强制用户填写：
`> problem_id: __ | status: draft/reviewed/accepted/disputed/incomplete | source_refs: __ | open_questions: __`
完整元数据（artifact_id/module_version/assumptions 等）由 T22 状态快照统一维护（见 architecture/state-management.md）。

## 3. 模板分级（决策 F）
- **P0 核心（V1 最小闭环必配）**：T01 入口路由、T02 判断基线、T03 问题模型、T04 证据台账、T07 对抗审查、T08 决策记录、T10 决策简报、T11 调用日志、T22 状态快照。
- **P1 条件**：T05 机制模型、T06 方案空间、T09 执行路由。
- **P2 执行引擎按需**：T12–T21（WBS/MECE/SMART/FMEA/实验/优先级/依赖/风险/决策矩阵/验收）。
- **Action Plan**：仅执行任务生成（属 P2 交付）。

## 4. 模板清单
| 编号 | 名称 | 目录 | 级别 |
|---|---|---|---|
| T01 | Intake Brief & Route Decision | workflow | P0 |
| T02 | Judgment Baseline | workflow | P0 |
| T03 | Problem Model | modules | P0 |
| T04 | Evidence Ledger | modules | P0 |
| T05 | Mechanism Model | modules | P1 |
| T06 | Option Space | modules | P1 |
| T07 | Adversarial Review | modules | P0 |
| T08 | Decision Record | modules | P0 |
| T09 | Execution Route | workflow | P1 |
| T10 | Decision Brief | final-deliverables | P0 |
| T11 | Method Invocation Log | workflow | P0 |
| T12 | WBS | methods | P2 |
| T13 | MECE Map | methods | P2 |
| T14 | SMART Goal | methods | P2 |
| T15 | FMEA | methods | P2 |
| T16 | Experiment Card | methods | P2 |
| T17 | Priority Register | methods | P2 |
| T18 | Dependency Map | methods | P2 |
| T19 | Risk Register | methods | P2 |
| T20 | Decision Matrix | methods | P2 |
| T21 | Acceptance Checklist | methods | P2 |
| T22 | State Snapshot | workflow | P0 |
| AP | Action Plan | final-deliverables | P2(按需) |
