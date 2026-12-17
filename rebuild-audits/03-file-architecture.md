# 阶段三交付物 · V2 正式文件架构与渐进式读取设计

## 1. 设计目标
- 每个文件职责单一，依赖关系清楚，可独立测试。
- **主入口 SKILL.md 常驻只加载最小调度规则**，其余文件按触发条件显式读取——解决"模型每次启动读全部文件"的上下文膨胀问题。
- 编号全局统一：模块 M00–M12（与 ZIP 架构包、T01–T22 模板、阶段二审计报告一致）。

## 2. 完整目录树与职责

```
golden-judgment-v2/
├── SKILL.md                          ★主入口：frontmatter + 常驻调度规则（常驻读取）
├── README.md                         维护/使用文档（非运行时）
├── CHANGELOG.md                      版本变化（非运行时）
├── LICENSE                           MIT，保留 Laoyang4097
│
├── architecture/                     【设计文档层，模型按需读，非常驻】
│   ├── system-architecture.md        三引擎、能力域清单（非执行顺序）
│   ├── workflow-state-machine.md     可达状态图 + 状态转移 + 门槛
│   ├── dynamic-routing.md            五种模式、任务类型、路由规则、Route Decision
│   ├── module-registry.md            ★模块触发总表（M00–M12 全字段）
│   ├── dependency-map.md             模块依赖拓扑 + 层次
│   ├── state-management.md           状态快照、字段、重开与恢复
│   ├── quality-gates.md              门槛定义、审计指标
│   └── progressive-loading.md        渐进式读取规则（何时读哪个文件）
│
├── modules/                          【运行时模块层，按需加载】
│   └── M00-intake/ ... M12-learning-interface/
│       └── module.md                 单模块：目标/第一性原理/职责/输入/触发/
│                                     不触发/步骤/方法/输出/质量门槛/失败模式/
│                                     关系/跳过与重入/测试用例（14 项齐全）
│   （模块不内嵌输出模板，统一引用 templates/modules/ 与 final-deliverables/）
│
├── methods/                          【执行引擎方法层，按需加载】
│   ├── method-registry.md            ★方法总表：名称/解决问题/适用/不适用/输入/输出/质量
│   ├── activation-rules.md           ★方法触发矩阵（阶段五核心，运行时常驻于"主动调用"读取）
│   └── wbs/ mece/ smart/ fmea/ mvp/ prioritization/ critical-path/
│       risk-register/ decision-matrix/ acceptance/
│       └── method.md                 单方法：原理/场景/触发/不触发/输入/流程/
│                                     输出模板/质量门槛/常见错误/关系/自动调用测试
│
├── templates/                        【产物模板层，渲染产物时读取】
│   ├── workflow/                     T01 入口路由、T02 基线、T09 执行路由、T11 调用日志、T22 状态快照
│   ├── modules/                      T03 问题模型、T04 证据台账、T05 机制、T06 方案空间、T07 对抗审查、T08 决策记录
│   ├── methods/                      T12–T21（WBS/MECE/SMART/FMEA/实验/优先级/依赖/风险/决策矩阵/验收）
│   └── final-deliverables/           T10 Decision Brief、Action Plan（执行任务按需）
│
├── quality/                          【运行时质量控制层】
│   ├── active-invocation-control.md  ★强制前置扫描 + 触发扫描清单（阶段五核心）
│   ├── anti-shortcut-rules.md        ★防偷懒/防伪调用（阶段五核心）
│   ├── output-validation.md          输出验证：三性纪律、契约字段、模bt板合格
│   └── uncertainty-management.md     不确定性表达、置信度、证据分级、禁伪精确
│
└── tests/                            【测试文档层，非运行时】
    ├── test-plan.md                  测试计划、判定口径（PASS/FAIL/NOT TESTED/PARTIAL）、分层
    ├── routing-tests/                动态路由测试（简单事实/因果/多方案/高风险/信息不足/改目标等）
    ├── module-tests/                 逐模块测试
    ├── method-invocation-tests/      主动调用测试（用户不提方法名，任务需要）
    ├── adversarial-tests/            防偷懒/伪调用/伪造证据测试
    ├── output-quality-tests/         模板约束、模块间传递、简报可独立阅读
    └── regression-tests/             旧版有效能力迁移验证
```

## 3. 三个 ★ 文件为何是运行时关键
| 文件 | 作用 | 若缺失的后果 |
|---|---|---|
| SKILL.md | 唯一加载入口 | 无入口，所有规则不可见（阶段二 P1） |
| architecture/module-registry.md | M00–M12 触发总表 | 路由 M01 无逐条判定依据（P3） |
| methods/activation-rules.md | 方法触发矩阵 | 主动调用无据，退回旧版"描述性触发"（P2 阶段一） |
| quality/active-invocation-control.md | 强制前置扫描 | 模型可跳过方法而不留痕 |
| quality/anti-shortcut-rules.md | 防伪调用 | "只提方法名不算调用"无法落地 |

## 4. 渐进式读取机制（关键设计）

### 4.1 常驻层（每次启动必读）
只有 `SKILL.md`。其内容严格限制为：
1. frontmatter（name/license/metadata/trigger/description）
2. 三引擎职责一句话
3. **最小调度规则**：入口→路由→能力域清单（声明非执行顺序）→收敛→交付
4. **模块触发总表的摘要**（13 行表，只读触发条件与输出类型，不含细节）
5. **主动调用宪法**：触发扫描铁律 + 防伪调用定义 + Method Invocation Log 要求 + 停止/收敛条件
6. **加载指令**：明确列出"何时必须读取哪个文件"的映射表

### 4.2 按需层（触发条件满足才读）
| 触发条件 | 读取文件 |
|---|---|
| 任一判断任务 | architecture/dynamic-routing.md（路由细化）、T01 |
| 需要判断基线 | modules/M02/module.md、T02 |
| 问题需建模 | modules/M03/module.md、T03 |
| 有事实主张/不确定性 | modules/M04/module.md、T04、quality/uncertainty-management.md |
| 因果/预测/机制 | modules/M05/module.md、T05 |
| 有选择空间 | modules/M06/module.md、T06、methods/decision-matrix/method.md |
| 中高复杂度/高影响/审计 | modules/M07/module.md、T07 |
| 需形成判断/补证决策 | modules/M08/module.md、T08 |
| 用户要落地/任务即规划 | modules/M09/module.md、modules/M10/*、T09 |
| 执行方法触发 | methods/activation-rules.md + 命中方法的 method.md + 对应 T12–T21 |
| 交付 | modules/M11/module.md、T10 |
| 用户要复盘/提供结果 | modules/M12/module.md |
| 输出前质量检查 | quality/output-validation.md、T11、T22 |

### 4.3 加载纪律
- 主入口只声明"去读哪个文件"，不复制文件内容（避免重复定义，阶段二 P1）。
- 读取失败时须声明"该文件未加载，本步按主入口最小规则继续，细节缺失"，不得假装已读（继承旧版 §7 纪律）。
- 每个规则单一权威源：风险评分口径只在 fmea/method.md，证据分级只在 quality/uncertainty-management.md，其余文件一律引用不重写。

## 5. 内容分层：主入口该放什么、不该放什么
| 放主入口 | 不放主入口（放按需文件） |
|---|---|
| 模块触发总表摘要 | 模块内部执行步骤 |
| 主动调用宪法与停止条件 | 方法详细执行流程与模板 |
| 路由的"必读映射表" | 22 个模板的完整字段 |
| 三引擎一句话职责 | 证据分级/风险评分的详细口径 |
| frontmatter 触发词 | 测试用例、架构论证、版本史 |

## 6. 与阶段二修正决策的对应
- 决策 A（补主入口）→ SKILL.md + 4.1/4.2 渐进式读取
- 决策 B（能力域非流水线）→ architecture/workflow-state-machine.md + 主入口"非执行顺序"声明
- 决策 C（触发总表）→ architecture/module-registry.md（★）
- 决策 D（契约与模板对齐）→ 模板公共头 + T22 统一元数据（阶段六落地）
- 决策 E（厘清重叠）→ 各模块/方法职责边界段（阶段四/五落地）
- 决策 F（模板分级）→ 模板 README 标注 P0/P1/P2（阶段六落地）
- 决策 G（收敛约束）→ architecture/state-management.md + 主入口停止条件
- 决策 H（注册表字段）→ architecture/module-registry.md 采用精简实用字段集

## 7. 阶段三结论与进入下一阶段条件
- 目录结构、每目录/文件职责、引用关系、★关键文件、常驻/按需分层、主入口内容边界均已明确。
- 模块编号 M00–M12 全局统一，消除不一致隐患。
- 进入阶段四条件：满足。下一步实现核心工作流（判断引擎 8 模块 + 执行引擎 + 学习接口）与 SKILL.md 主入口。
