# 渐进式读取规则

## 1. 常驻层
只有 `SKILL.md`。主入口正文 <200 行，含：frontmatter（顶层 name/description）、三引擎一句话、最小调度规则、模块触发总表摘要（13 行）、运行时加载链 N0–N7 表（触发/读取/失败处理/下一节点）、主动调用宪法、停止/收敛、按需加载映射、意图门槛。

## 2. 单一权威源（禁止重复定义）
| 规则 | 唯一权威文件 | 其他文件做法 |
|---|---|---|
| 运行时加载链节点契约 | architecture/runtime-load-chain.md | SKILL §5 只放执行摘要表 |
| 模块触发条件 | architecture/module-registry.md | 主入口只放摘要，模块文件引用 |
| 方法触发矩阵 | methods/activation-rules.md | 各方法文件引用，不重写矩阵 |
| 方法跨引擎用途（判断/执行） | methods/cross-engine-invocation-matrix.md | 模块只写"用哪个方法+哪种用途"，不重写矩阵 |
| 风险评分 S/O/D | methods/fmea/method.md | 风险登记/红队引用 |
| 证据分级与置信度 | quality/uncertainty-management.md | 模块与模板引用 |
| 停止/重开 | architecture/workflow-state-machine.md | 主入口引用 |
| 产物元数据 | architecture/state-management.md | 模板只放公共头 |

## 3. 加载映射表（SKILL §8 的完整版；执行时以 runtime-load-chain N0–N7 为准）
| 节点/条件 | 读取 |
|---|---|
| N2 任一任务入口 | architecture/module-registry.md、architecture/dynamic-routing.md、templates/workflow/T01-intake-route.md、modules/M00-intake/module.md、modules/M01-routing/module.md |
| N3 判断基线 M02 | modules/M02-judgment-baseline/module.md、templates/workflow/T02-judgment-baseline.md |
| N3 问题建模 M03 | modules/M03-problem-modeling/module.md、templates/modules/T03-problem-model.md |
| N3 事实主张/不确定性 M04 | modules/M04-evidence-analysis/module.md、templates/modules/T04-evidence-ledger.md、quality/uncertainty-management.md |
| N3 因果/预测/机制 M05 | modules/M05-mechanism-analysis/module.md、templates/modules/T05-mechanism-model.md |
| N3 有选择空间 M06 | modules/M06-option-construction/module.md、templates/modules/T06-option-space.md、methods/decision-matrix/method.md |
| N3 中高复杂度/高影响/审计 M07 | modules/M07-adversarial-review/module.md、templates/modules/T07-adversarial-review.md、methods/fmea/method.md（涉风险时） |
| N3 需形成判断 M08 | modules/M08-decision-convergence/module.md、templates/modules/T08-decision-record.md |
| N3 要落地/规划 M09–M10 | modules/M09-execution-router/module.md、templates/workflow/T09-execution-route.md、modules/M10-execution-methods/module.md |
| N4 方法扫描（所有实质任务） | quality/active-invocation-control.md、methods/activation-rules.md、methods/method-registry.md、methods/cross-engine-invocation-matrix.md；命中：methods/<method>/method.md + templates/methods/T12–T21 |
| N6 输出前质检 | quality/anti-shortcut-rules.md、quality/output-validation.md、quality/uncertainty-management.md（涉证据时）、T11、T22 |
| N7 交付 | modules/M11-delivery/module.md、templates/final-deliverables/T10-decision-brief.md（+action-plan.md）、templates/workflow/T22-state-snapshot.md |
| 复盘 M12 | modules/M12-learning-interface/module.md |

## 4. 加载纪律
- 主入口只声明"读哪个文件"，不复制文件内容。
- 读取失败须按 runtime-load-chain.md §2 的统一格式声明缺口，不得假装已读。
- 不因加载增加而全量通读；触发到哪读到哪；但 N2/N4/N6 的硬阻断文件不可省。
- 模板必须从文件读取；T22 须记录 `loaded_files`。
