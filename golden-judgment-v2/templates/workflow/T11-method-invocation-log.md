# T11 · Method Invocation Log 【P0】
> problem_id: __ | status: __ | source_refs: __ | open_questions: __

| 方法 | 触发信号 | 是否触发 | 调用状态 | 产物引用 | 未调用理由 | 质量检查 |
|---|---|---|---|---|---|---|

调用状态：called / skipped-valid / blocked-missing-input / user-declined / deferred。
只写"考虑过/建议使用"不算 called。
审计：触发召回率 = 实际调用应触发数/应触发数（目标100%）；伪调用率 = 无实质产物调用数/声称调用数（目标0%）；误调用率；模板合格率（目标≥90%）。
