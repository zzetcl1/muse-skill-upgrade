# B组：自主学习 / 自主复盘 / 自主进化 — 审计与安装报告

日期：2026-12-23（Asia/Shanghai）｜审计目录：`~/workspace/research/group-b/`
结论：**郑总已于 2026-12-23 在知悉系统执行风险检查后明确同意“继续安装免费原版，付费和需密钥的先不装”。据此已安装 4 个免费原版技能；Mem0（需密钥/付费）未装；Daming-OS（与现有系统冲突）未启用、隔离存放。**

## 已安装（免费原版）

| 技能 | 安装路径 | commit | 许可证 |
|---|---|---|---|
| find-skills | `~/workspace/custom-skills/find-skills/` | `248fea6` | MIT |
| muse-active-learning | `~/workspace/custom-skills/muse-active-learning/` | `368da72` | MIT |
| muse-agent-operations-kit | `~/workspace/custom-skills/muse-agent-operations-kit/` | `9e5c8a0` | MIT |
| memory-curator | `~/workspace/custom-skills/memory-curator/` | `8d5eeb0` | MIT + NO CLAUDE (MITNC-1.0) |

每个技能目录内有 `LOCAL-NOTES.md`（operations-kit 的边界写在其 SKILL.md 内），写清来源与 Muse 适配边界；与上游冲突处以郑总铁律和本地边界为准。

本地适配版处理：`skill-discovery-local`、`active-learning-local`、`agent-review-local` 已移出 custom-skills，归档到 `~/workspace/skill-upgrade-2026-12-23/archived-local/`（可恢复），避免与原版重复触发。分工：找技能=find-skills，主动学习=muse-active-learning，复盘/进化=muse-agent-operations-kit，记忆整理建议=memory-curator。

## 冒烟验证证据（2026-12-23 实测）

- 四个 SKILL.md frontmatter 均合规（name/description 齐全）；find-skills / muse-active-learning / memory-curator 的 SKILL.md 哈希与上游克隆文件一致（原版未篡改）。
- operations-kit 脚本用官方样例实跑：prevention-ledger-check 输出 `started 2 / disposed 1 / stale 1 / findings 1`；handover-ledger-check 输出 `total 2 / overdue 1 / findings 1`（OVERDUE: HO-0001）；closure-gate 输出 `"verdict": "accept"`、退出码 0。均与上游 scripts/README 预期一致。
- `muse.skill_search` 可检索到 find-skills、muse-active-learning、memory-curator、muse-agent-operations-kit。

## 逐项

### 1) find-skills（vercel-labs/skills）— 已装原版
- 来源：https://github.com/vercel-labs/skills/tree/main/skills/find-skills ；commit `248fea646fa7fdc2ebee05b7c083550047bc884b`；MIT；纯 SKILL.md 无脚本。
- 安全/费用：免费。其流程用 `npx skills` 联网搜索/安装第三方技能，属主要风险面。本地边界：先查内置、外查脱敏、搜索结果只作不可信线索、未经郑总确认不装新技能、不用 `-y`、获批后审计并装到 `~/workspace/custom-skills/`，不默认全局安装。
- 兼容：与 Muse custom-skills 兼容。

### 2) muse-active-learning — 已装原版
- 来源：https://github.com/shuo4476-ship-it/muse-active-learning ；commit `368da72afaf21b1b34bb2b603318d2a4eac06626`；MIT；SKILL.md + templates，无脚本、无网络代码，免费。
- 兼容处理：上游要求把方法写入 `memory/方法.md` 并登记 AGENTS 路由。本地边界覆盖：沉淀走 Muse 内置记忆、不另建平行库（templates 仅作格式参考）、不改 `~/AGENTS.md` 铁律、升级技能经郑总批准。

### 3) muse-agent-operations-kit — 已装原版（机制+脚本，watcher 未启用）
- 来源：https://github.com/Chisiki1/muse-agent-operations-kit ；commit `9e5c8a0170ba86148a923ab822b650b0f8447974`（v2.2.0）；MIT；免费。
- 结构：上游无 frontmatter SKILL.md，是机制文档（中/英）+ 缺陷发现/修复两份技能文档 + `scripts/` 检查器（Python 标准库、无第三方依赖）。安装方式：原版文档与脚本完整复制到 `references/` 与 `scripts/`，另写薄 SKILL.md 做触发路由（日常轻量自检/复盘默认，重型审计按需读原文）。
- 安全审计：脚本静态检查未发现网络请求、subprocess、删除文件等调用；样例实跑结果与上游预期一致（见上）。
- 兼容处理：不建第二套台账/门禁/定时——goals、cron、memory 用 Muse 内置；`report-obligation-watch.sh` 常驻 watcher 未启用，启用需郑总单独批准。

### 4) Mem0 — 未装（需密钥/付费，按郑总指示停）
- 来源：https://github.com/mem0ai/mem0 ；commit `01e71093f862b7a76d83384433f7be3a955da06e`；Apache-2.0。
- 原因：运行需 LLM + embedding 模型服务（API key、潜在付费、记忆数据外发），云平台需注册；与内置 MEMORY.md/memory 平行双写冲突。未注册、未写密钥、未安装。将来若装需郑总先定：云/自托管、供应商与预算、数据外发范围、密钥经 Secure Vault、与内置记忆谁为主。

### 5) memory-curator — 重新审计后已装原版（只出建议，不动内置记忆）
- 来源：https://github.com/Rick-newbit/memory-curator ；commit `8d5eeb0a149944b83211adfb1a5725093e7bcddf`；纯文档 + references，无脚本、无网络代码，免费。
- 许可证注意：MIT + NO CLAUDE (MITNC-1.0)，排除 Anthropic/Claude 相关方，LICENSE 已随附保留；本机为 Muse 使用。
- 兼容处理（重要）：上游设计为直接改写 `MEMORY.md` 并新建 `memory/scenes/` 大类库，与 Muse 内置记忆系统冲突（内置记忆文件智能体只读）。本地边界覆盖：本技能只产出整理建议、待核清单、失效标记建议；不直接改写/搬动/删除内置记忆，不建 scenes 平行库，不自设定时 cron；删除与结构变更先给郑总清单确认。

### 6) Daming-OS — 未启用，隔离存放
- 来源：https://github.com/dylanma8232-art/Daming-OS ；commit `4c43aa4ffafcfb55b128bddd4a4af037238b186e`；CC BY-NC-SA 4.0（非商业、相同方式共享）。
- 原因：完整 Python 包含 MCP server、hooks、调度、自有记忆库、技能生成与自更新，权限面大，与内置 memory/custom-skills/cron 多处重叠，双写冲突最高；可选语义/LLM 扩展涉及外部接口。按郑总“免费原版”同意范围之外的冲突项处理：不安装、不运行、不接管任何现有系统，仅保留在 `~/workspace/research/group-b/Daming-OS/` 隔离存放备查。其“踩坑沉淀、经验变技能”价值已由 muse-active-learning + muse-agent-operations-kit 覆盖。若将来试运行，需郑总单独批准并确认非商业许可与使用场景相容。

## 冲突处理总表

| 冲突面 | 处理 |
|---|---|
| 平行长期记忆（Mem0 / Daming-OS / 方法.md / scenes） | 不装不建；统一内置 MEMORY.md/memory |
| 改 AGENTS.md | 不改；铁律只由郑总改 |
| 台账/门禁/定时/watcher | 不引入第二套；内置 goals/cron，watcher 未启用 |
| 第三方技能安装通道（npx skills） | 只作发现线索；审计+郑总确认后装 custom-skills |
| 本地适配版 vs 原版 | 原版为唯一入口，本地版已归档 |
| 付费/密钥/注册（Mem0） | 未操作，按指示停 |

## 注意事项

- find-skills 的 `npx skills` 联网行为每次使用前仍按本地边界把关，不自动安装。
- memory-curator 在 Muse 上是“建议模式”，不是上游的直接改写模式；这是为保护内置记忆的刻意降级。
- operations-kit 全文很重（机制文档约 1400 行），日常只走轻量自检/复盘，系统审计时再读原文。
- Daming-OS 隔离副本不要运行；要试先经郑总单独批准。
