# 资产迁移报告（旧版 1.x → V2 2.0.0）

> 来源：GitHub `taonai4097-prog/golden-judgment` 分支 `main` @ `e3fb74547f97444b4ddf53ee45583b61442bcfec`
> 旧版保留：`main` 分支与工作区 `golden-judgment/` 子目录未删改，可随时回滚。
> 完整逐项审计表见 `rebuild-audits/01-asset-audit.md`（64 个资产条目）。

## 处置统计

| 处理方式 | 数量 | 含义 |
|---|---:|---|
| 保留 | 24 | 内容基本正确，直接迁移 |
| 修改 | 17 | 有价值，调整载体或表述后迁移 |
| 拆分 | 14 | 原文件混合多个职责，拆至多个 V2 位置 |
| 合并 | 8 | 多处重复定义，收敛到单一权威源 |
| 废弃 | 1 | 不再符合 V2 目标（固定 11 步流水线与相关流程产物） |
| 待验证 | 0 | — |

## 核心资产去向

| 旧版资产 | 处置 | V2 去向 |
|---|---|---|
| frontmatter 触发词 + 意图门槛 | 修改 | `SKILL.md` frontmatter + §8；重复的启动话术废弃 |
| §2.5 三性纪律 | 保留 | `quality/output-validation.md` |
| §2.6 E1–E6 证据分级 + E1/E3 边界 | 拆分/合并 | `quality/uncertainty-management.md` 单一权威源；`M04`；`T04` |
| §2.7 风险评分与分级口径（四处重复） | 拆分/合并 | `methods/fmea/method.md` 单一权威源；`T15` 仅引用 |
| 步骤1 苏格拉底追问 + 不回答 6 条 | 修改 | `M02` 跳过规则 + `M03` + `quality/uncertainty-management.md`（不答处理） |
| 步骤2 多视角三模式（A/B/C 会审） | 修改 | `M06` 多视角（降级为条件触发）；反伪造纪律进 `quality/anti-shortcut-rules.md` |
| 步骤3 第一性原理四类法 A/B/C/D | 保留 | `M03` 约束分类 + `M05` 机制分析；`T03` |
| 步骤4 扩散-收敛 + 评分模式 A/B 互斥 | 拆分 | `M06` 选项构建 + `methods/decision-matrix/method.md`（不授权不加权、定性模式） |
| 步骤5 事前验尸/末日测试 | 拆分 | `M07` 对抗审查 + `methods/mvp/method.md`（实验卡 T16） |
| 步骤6/7/8 WBS / MECE / SMART + 资源真实性 | 拆分 | 执行引擎 `methods/wbs|mece|smart`；SMART 保留资源真实性纪律；`T12–T14` |
| 步骤9 红队对抗 + 风险表 | 拆分 | `M07` 四层对抗 + `methods/fmea` / `methods/risk-register` |
| 步骤10 奥卡姆两问（价值/风险分开） | 修改 | `M08` 收敛 + `methods/prioritization` |
| 步骤11 金字塔汇报 + 残值扫描 | 保留 | `M11` 交付 + `T10` Decision Brief |
| §4.5 渐进式披露 + 判断解释卡 | 保留 | `M11` + `T10`（L1/L2/L3） |
| §4.6 状态快照与跨会话恢复 | 保留 | `architecture/state-management.md` + `T22` |
| §6 异常兜底与降级 8 类 | 拆分 | 各模块 Skip/Re-entry/Stop 规则 + `quality/` |
| §7 按需加载 | 保留（增强） | `architecture/progressive-loading.md`（显式读取 + 单一权威源 + 失败声明） |
| 方法卡 19 张（5 Whys/议题树/切斯特顿栅栏/SCAMPER/反事实/事前验尸/FMEA/风险矩阵/帕累托/SCQA/RACI 等） | 保留/拆分 | 归入 `methods/method-registry.md` 注册表与对应方法文件；新增 10 个执行方法独立架构文件（11 项结构） |
| 模板 16 个 | 拆分/合并/修改 | 重构为 `templates/` T01–T22 + Action Plan（按 workflow/modules/methods/final-deliverables 四类） |
| 旧版测试（TEST-CASES/TEST-REPORT） | 修改 | 重建为 `tests/` 分层测试体系：动态路由、方法主动调用、防偷懒、输出质量、回归 |
| 旧版测试中“仅测规则执行、未测主动调用召回/反面证据/判断质量增量”的缺口 | 新增 | B 组主动调用召回、C 组防偷懒、D 组质量；判断质量增量仍不宣称（需对照实验） |
| “绝不跳步的 11 步流水线”及相关固定流程产物 | 废弃 | 由动态路由 + 状态机替代；产物中的有效字段迁入 T03–T08 |
| MIT 许可与作者 Laoyang4097 | 保留 | `SKILL.md` frontmatter 与 README 授权段 |

## 迁移原则执行说明

- 不继承旧版文件结构：V2 目录按 `architecture/modules/methods/templates/quality/tests` 重新组织。
- 不机械塞入：旧版步骤 6–9 的执行方法只在“要落地/任务本身是规划”时由 M09–M10 触发，而非默认走完。
- 解决旧版重复定义：所有触发/评分/证据规则收敛到单一权威源，其他文件改为引用。
- 旧版有效能力经 E 组 8 个回归用例验证通过（见 `TEST-REPORT.md` §3E）。
