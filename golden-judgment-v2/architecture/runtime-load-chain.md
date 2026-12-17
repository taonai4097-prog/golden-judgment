# 运行时加载链（Runtime Load Chain · 唯一权威定义）

> 本文件定义"用户请求 → SKILL 入口 → 意图门槛 → 任务路由 → 文件加载 → 方法扫描 → 模块执行 → 质量检查 → 输出"的逐节点契约。
> SKILL.md §5 是它的执行摘要；两者冲突时以本文件为准。任何节点不得静默跳过；跳过必须留下 `skip_reason` 并写入 T22 `open_questions`。

## 1. 节点契约表

| 节点 | 触发条件 | 读取文件（按序） | 读取失败处理 | 下一节点 | 可能的绕过漏洞 → 封堵 |
|---|---|---|---|---|---|
| **N0** SKILL 入口 | 宿主按 frontmatter `name` / `description` 索引并加载 | SKILL.md（宿主加载） | 宿主无法识别：检查 frontmatter 是否顶层 `description`、`name` 与目录名一致 | N1 | 漏洞：description 嵌套在 metadata → 宿主读不到；封堵：顶层字段 + 结构校验 |
| **N1** 意图门槛 | 每个请求 | SKILL.md §0、§9 | 无 | 简单直答 → 直接输出；否则 N2 | 漏洞：自称"简单问题"跳过全部加载；封堵：简单直答须写明依据；输出含建议/方案/计划/风险/分类/因果 → 强制升级走 N2 |
| **N2** 任务路由（M00→M01） | 非简单直答，或用户点名"启动黄金判断V2" | ① `modules/M00-intake/module.md` ② `templates/workflow/T01-intake-route.md` ③ `architecture/module-registry.md` ④ `architecture/dynamic-routing.md` ⑤ `modules/M01-routing/module.md` | 缺 ③ 或 ④：**停止路由**，声明"未加载 X"，仅按 SKILL §3/§4 建最小路由并在 T22 标低置信；缺其他：按 SKILL §2 摘要执行并记录缺口 | N3 | 漏洞：M01 不读注册表凭 SKILL §4 摘要路由；封堵：③ 首读，未读不得产出 Route Decision |
| **N3** 文件加载 | Route Decision（T01）产出 | 对 reachable_states 内每个模块：`modules/<ID>/module.md` → 其输出模板 → 专项文件（M04: `quality/uncertainty-management.md`；M06/M08: `methods/decision-matrix/method.md`；M07 涉风险: `methods/fmea/method.md`） | 缺模块文件：标 `blocked-missing-input`，不得凭模块名编造流程；缺模板：用模块声明的输出字段最小集，并声明"模板未加载" | N4 | 漏洞：凭记忆复述模板字段；封堵：模板必须从 `templates/` 打开，产物字段以文件为准 |
| **N4** 方法扫描与调用 | 任何将输出实质结论/建议/方案/计划/分类/风险/原因判断的任务（判断与执行引擎均触发） | ① `quality/active-invocation-control.md` ② `methods/activation-rules.md` ③ `methods/method-registry.md` ④ `methods/cross-engine-invocation-matrix.md` ⑤ 命中方法的 `methods/<method>/method.md` ⑥ 对应模板 `T12–T21`（判断用途按字段写入当前 T04–T08，不产出执行计划） | 缺 ① 或 ②：**不得输出实质结论**，先声明缺失并重试；仍缺则只给"待补证/待确认"，T11 标 blocked；缺 method.md：不得声称已调用，记 `blocked-missing-input` | N5 | 漏洞：判断任务无 M09 就不读触发矩阵；防懒文件从不加载；封堵：N4 独立于执行引擎，所有实质任务必经；T11 必写 |
| **N5** 模块执行 | 方法扫描完成并已写 T11 草案 | 按可达子集顺序执行 M02–M10；默认先做 M02（渐进获取）；每模块产物落 T02–T09；重大转移更新 T22 | 上游产物缺失：下游不得假装完成，标 blocked 并回退上游 | N6 | 漏洞：把 M02 标"可跳过"实际不问；封堵：默认启用 + 渐进阶梯（见 M02 模块） |
| **N6** 质量检查 | 每次交付前恒定 | ① `quality/anti-shortcut-rules.md` ② `quality/output-validation.md` ③ `quality/uncertainty-management.md`（涉证据/置信度时）④ 核对 T11、T22 | 缺 ① 或 ②：**禁止进入 N7 交付**，声明"未通过质检"并停止；仅可输出缺口说明 | N7 | 漏洞：不读质检直接拼简报；封堵：N6 为 M11 前置门，未过不得交付 |
| **N7** 交付输出 | N6 通过 | `modules/M11-delivery/module.md` → `templates/final-deliverables/T10-decision-brief.md`（执行任务加 `action-plan.md`）→ `templates/workflow/T22-state-snapshot.md` | 缺文件：按最小交付字段输出并声明缺失 | 输出 | 漏洞：短会话不更新 T22；封堵：T22 必须含 `loaded_files` 与实际跳过项 |

## 2. 读取失败处理的统一格式
读取失败时必须在回答中写出（不得默默继续）：
```
[加载缺口] 未加载 <文件路径>；影响：<哪一步按最小规则执行>；降级：<低置信/待补证/blocked>
```
并把该缺口写入 T22 `open_questions`。

分级：
1. **硬阻断**：`architecture/module-registry.md`、`architecture/dynamic-routing.md`（N2）；`quality/active-invocation-control.md`、`methods/activation-rules.md`（N4）；`quality/anti-shortcut-rules.md`、`quality/output-validation.md`（N6）。
2. **软降级（须声明）**：模块文件（→ blocked-missing-input，不得编造流程）；模板（→ 字段最小集）；专项质量文件（→ 用 SKILL 对应摘要并标低置信）。

## 3. `loaded_files` 契约（可核验性）
- T22 状态快照新增 `loaded_files`：列出本轮实际用文件读取工具打开过的规则文件（相对 Skill 根路径）。
- 质检时核对：N2/N4/N6 的硬阻断文件是否出现在 `loaded_files`；缺失即视为对应节点未执行，回退补做。
- 本项是防"声称已读"的最小可验证手段；不要求记录宿主内部加载行为。

## 4. 与单一权威源的关系
| 内容 | 权威文件 |
|---|---|
| 加载链节点契约 | 本文件 |
| 模块触发条件 | `architecture/module-registry.md` |
| 方法触发矩阵 | `methods/activation-rules.md` |
| 方法跨引擎用途 | `methods/cross-engine-invocation-matrix.md` |
| 输出前质检项 | `quality/output-validation.md` |
