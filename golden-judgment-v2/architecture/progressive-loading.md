# 渐进式读取规则

## 1. 常驻层
只有 `SKILL.md`。主入口正文 <500 行，含：frontmatter、三引擎一句话、最小调度规则、模块触发总表摘要（13 行）、主动调用宪法（触发扫描铁律+防伪调用+Method Invocation Log+停止/收敛）、加载映射表。

## 2. 单一权威源（禁止重复定义）
| 规则 | 唯一权威文件 | 其他文件做法 |
|---|---|---|
| 模块触发条件 | architecture/module-registry.md | 主入口只放摘要，模块文件引用 |
| 方法触发矩阵 | methods/activation-rules.md | 各方法文件引用，不重写矩阵 |
| 风险评分 S/O/D | methods/fmea/method.md | 风险登记/红队引用 |
| 证据分级与置信度 | quality/uncertainty-management.md | 模块与模板引用 |
| 停止/重开 | architecture/workflow-state-machine.md | 主入口引用 |
| 产物元数据 | architecture/state-management.md | 模板只放公共头 |

## 3. 加载映射表（主入口据此显式读取）
| 条件 | 读取 |
|---|---|
| 任一判断任务 | architecture/dynamic-routing.md、templates/workflow/T01 |
| 判断基线 | modules/M02/module.md、T02 |
| 问题建模 | modules/M03/module.md、T03 |
| 事实主张/不确定性 | modules/M04/module.md、T04、quality/uncertainty-management.md |
| 因果/预测/机制 | modules/M05/module.md、T05 |
| 有选择空间 | modules/M06/module.md、T06、methods/decision-matrix/method.md |
| 中高复杂度/高影响/审计 | modules/M07/module.md、T07 |
| 需形成判断 | modules/M08/module.md、T08 |
| 要落地/规划任务 | modules/M09/module.md、modules/M10/、T09 |
| 执行方法触发 | methods/activation-rules.md + 命中 method.md + T12–T21 |
| 交付 | modules/M11/module.md、templates/final-deliverables/T10 |
| 复盘 | modules/M12/module.md |
| 输出前 | quality/output-validation.md、T11、T22 |

## 4. 加载纪律
- 主入口只声明"读哪个文件"，不复制文件内容。
- 读取失败须声明"该文件未加载，本步按主入口最小规则继续，细节缺失"，不得假装已读。
- 不因加载增加而全量通读；触发到哪读到哪。
