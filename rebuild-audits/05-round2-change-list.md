# 第二轮修改清单（对应审计报告 04）

> 分支 `feature/golden-judgment-v2-rebuild`；均未触碰 `main`。

## P0 修复

| 要求 | 修改文件 | 具体改动 |
|---|---|---|
| 修复运行时加载链：实质判断任务加载 active-invocation-control | `SKILL.md` §5 N4 + §8；`architecture/runtime-load-chain.md` | 新增 N4 节点：任何将输出实质结论的任务必读 `quality/active-invocation-control.md`；未读且无 T11 不得输出实质结论（硬门 2） |
| activation-rules 在实际方法扫描中读取 | `SKILL.md` §5 N4/§6；`architecture/runtime-load-chain.md`；`methods/activation-rules.md` | N4 显式读取 `methods/activation-rules.md`（独立于 M09）；新增 §0 引擎用途判别 |
| anti-shortcut-rules 何时必须读取 | `SKILL.md` §5 N6；`architecture/runtime-load-chain.md` | N6（每次交付前恒定）首读 `quality/anti-shortcut-rules.md`；缺它禁止进入 N7 |
| module-registry 如何被 M01 实际使用 | `SKILL.md` §5 N2；`architecture/runtime-load-chain.md`；`modules/M01-routing/module.md` | N2 明确 `module-registry.md` 为 M01 首读，缺它停止路由；`dynamic-routing.md` 同步 |
| 模板如何在模块执行时加载 | `SKILL.md` §5 N3/N7、§8；`architecture/runtime-load-chain.md` | N3 规定按可达子集读取模板文件，缺模板须声明；禁止凭记忆复述字段（硬门 4） |
| output-validation 如何在最终交付前执行 | `SKILL.md` §5 N6/硬门 3；`architecture/runtime-load-chain.md`；`quality/output-validation.md` | N6 必读 `output-validation.md` 并逐项核对；未过不得进 N7；T22 记 `loaded_files` + 加载缺口 |
| 逐节点审计表 | `rebuild-audits/04-round2-architecture-audit.md` §1；`architecture/runtime-load-chain.md` §1 | 每节点标注 触发条件 / 读取文件 / 读取失败处理 / 下一节点 / 绕过漏洞与封堵 |
| 修复 frontmatter（description 顶层） | `SKILL.md` frontmatter | `description` 从 metadata 缩进内提升为顶层第二字段；`version`/`author`/`license` 扁平；`name: golden-judgment-v2` 与目录名一致；`metadata.trigger` 保留备份 |
| 宿主校验 | `/root/.codebuddy/skills/golden-judgment-v2/` | 实际安装到宿主 skills 目录，用宿主 Skill 加载器成功加载（输出含 Base directory 与完整正文）；详见 TEST-REPORT §4 |

## P1 修复

| 要求 | 修改文件 | 具体改动 |
|---|---|---|
| M02 默认先取基线 + 渐进获取 | `modules/M02-judgment-baseline/module.md`、`templates/workflow/T02-judgment-baseline.md`、`architecture/module-registry.md`、`architecture/dynamic-routing.md`（新增 §4.1）、`architecture/dependency-map.md`、`SKILL.md`、`README.md`、`tests/module-tests/M02.md` | 默认启用；L0 提取已表达 / L1 未表达且影响判断只问 1 个关键问题 / L2 不影响则标未知 / L3 明确跳过记 skipped / L4 拒答保留未知；T02 增 partial/refused/提问记录/对下游影响；一次最多 1 问 |
| 方法跨引擎调用审计与矩阵 | 新增 `methods/cross-engine-invocation-matrix.md`；更新 `methods/method-registry.md`、`methods/activation-rules.md`、`modules/M06`、`M07`、`M08`、`M09`、`M10`、全部 10 个 `methods/*/method.md`（第 12 项跨引擎用途）、`SKILL.md` §5/§8/单一权威源 | 10 方法 × 判断/执行用途/输入/输出/区分要点；明确判断引擎可调用 MECE/SMART/FMEA/MVP/优先级/关键路径(可行性)/风险登记/决策矩阵，不得调用 WBS/验收清单；T11 标注用途 |
| 补齐方法架构（关键路径/优先级/风险登记/验收） | `methods/critical-path/method.md`、`prioritization/method.md`、`risk-register/method.md`、`acceptance/method.md` | 11 项必含内容 + 第 12 项跨引擎用途；执行流程分步化；质量门槛改为可勾选清单（含明确失败条件与反例） |
| 补齐模块测试 M01/M07/M09/M10/M11 | `tests/module-tests/M01.md`、`M07.md`、`M09.md`、`M10.md`、`M11.md` | 每个记录：测试目的/输入/读取文件/预期/实际原始输出路径+摘要/是否通过/失败原因/修复及回归 |
| 测试结果可复核化 | `TEST-REPORT.md`、`tests/test-plan.md`、`tests/raw/round2/`（8 份原始输出） | 新增证据等级 EVD-1..4；逐项标注证据等级与原始记录路径；2.0.0 行为测试降级为 EVD-2（不可独立复核）；本轮 8 组重跑/新测为 EVD-1 |
| 文档同步 | `README.md`、`CHANGELOG.md`（2.1.0）、`architecture/progressive-loading.md`、`architecture/state-management.md`、`templates/workflow/T22-state-snapshot.md` | 版本、加载链、M02 默认、跨引擎矩阵、目录结构、loaded_files 字段同步 |
| 审计/交付文档 | `rebuild-audits/04-round2-architecture-audit.md`、`rebuild-audits/05-round2-change-list.md` | 本轮审计报告与修改清单 |

## 测试过程中发现并修复
| 发现 | 处理 |
|---|---|
| `SKILL.md` §5 N1 行误写"本文件 §0、§8"（意图门槛实际为 §9） | 修正为 §0、§9 |
| 旧 `tests/routing-tests/routing-cases.md` 的 A1 预期与新意图门槛冲突 | 更新 A1 预期为 2.1.0 简单直答口径；A2/A5 同步 |
| 2.0.0 记录的 B 组"10/10 方法覆盖"在本轮重测中未复现（模型按更严格触发矩阵裁剪为 4 called + 1 blocked + 5 skipped-valid） | 如实记录在 TEST-REPORT；不视为召回失败（跳过有依据），列为上下文敏感性观察项 |

## 未修改（保持）
- 模块编号 M00–M12、模板编号 T01–T22、13 个模块 14 项结构、10 个方法命名、单一权威源分工、旧版 `golden-judgment/`（main 分支内容）均未改动。
