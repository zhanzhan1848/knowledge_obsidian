---
type: paper
created: 2026-12-13
updated: 2026-12-13
tags: [paper, llm, nlp, arxiv, benchmark]
status: processed
domain: llm-nlp
agent: youmaicai
arxiv_id: 2612.17023
tier: A
source: https://arxiv.org/abs/2612.17023
---

# RSIGames-PlayBench: Versioned Real-Time Game Evaluation Data, Score Recalculation, and Evidence Boundaries

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | RSIGames-PlayBench: Versioned Real-Time Game Evaluation Data, Score Recalculation, and Evidence Boundaries |
| **作者** | Lin Wang, YiJun Jiang, JunYe Chen 等（三人等贡献；ChiHeng Xu 为通讯作者） |
| **arXiv** | arXiv:2612.17023 |
| **链接** | [原文](https://arxiv.org/abs/2612.17023) · [PDF](https://arxiv.org/pdf/2612.17023v1) |
| **分类** | cs.AI, cs.LG |
| **发表** | 56 pages, 30 figures, 28 tables. Code and data: https://github.com/Coolnextai/RSIGames-PlayBench. Companion report: RSIGames-Play |
| **提交日期** | 2026-12-10T16:15:23Z |

---

## 核心贡献

> 发布带版本号的实时游戏评测数据 RSIGames-PlayBench，并用其中一批完全公开的数据检验这类数据能在多大程度上支撑"模型能自我学习"的论断，给出因果主张所需的控制项清单。

1. 提出 RSIGames-PlayBench：面向实时游戏智能体的开放数据发布，其设计前提是"每个数字都能追溯到某个回合、某个版本、某个角色"。
2. 在 Learner-as-Coach 协议下，于 3 个 Super Mario Bros. 关卡上评测 9 个 learner 模型：先跑 baseline，再通过修订规则来 coach 一个共享的 executor，最后由 executor 在相同起点上冻结规则重测（frozen retest）。
3. 精确重算了全部 324 个回合分数，验证了 120 回合的历史批次与 531 次尝试的短任务归档，并匹配了 3 个 SHA-256 承诺。
4. 用精确分解（exact decomposition）把增益拆为 rule effect 与 executor swap 两个成分；并用事后 executor-only 对照（post-hoc executor-only control）做因果归因。
5. 给出面向自学习的因果主张所需的控制项清单，并发布 data card 与 model-free 验证路径。

---

## 技术方案

### 核心思想

"游戏智能体能否从自己的游玩中学习"这类问题在近年成为热点，但要回答它，数据必须满足一个硬性要求：每一个分数都能追溯到具体的回合（episode）、版本（version）与角色（role）。RSIGames-PlayBench 正是围绕这一可追溯性设计：所有分数被精确重算（而非沿用旧记录），并配合 SHA-256 承诺、model-free 验证路径与 data card。评测协议采用 Learner-as-Coach：9 个 learner 模型先各自跑一段 baseline，然后通过不断修订规则去 coach 一个共享的 executor，最后 executor 冻结这些规则、在相同起点上重测。这一设计是为了分离"学习"与"执行"两种能力——因为若只比较最终成绩，无法判断提升来自 learner 写出的好规则，还是来自 executor 本身的更换。作者随后用精确分解与事后 executor-only 对照量化了这两部分贡献，并给出统计检验（以 learner 为单位的 95% 区间与符号翻转检验）。最终结论相当克制：部分 learner 层面的证据并不支持因果性的自我学习主张，因此推荐按 frozen H 而非按增益来排名。

### 关键技术

| 技术 | 说明 |
|------|------|
| Learner-as-Coach 协议 | learner 修订规则 → coach 共享 executor → executor 冻结规则重测 |
| 版本化数据发布 | 每个分数可追溯到 episode / version / role |
| 精确分数重算 | 重算全部 324 个回合分数，验证 120 回合历史批次与 531 次尝试短任务归档 |
| SHA-256 承诺匹配 | 3 个承诺全部匹配 |
| 精确分解（exact decomposition） | 将总增益拆为 rule effect 与 executor swap |
| 事后 executor-only 对照 | 把增益归因到 executor（+3.08）与 rules（+0.86） |
| 符号翻转检验（sign-flip test） | 以 learner 为单位的非参数显著性检验 |
| model-free 验证路径 + data card | 无需模型即可验证数据；随发布提供数据说明文档 |
| 控制项清单 | 给出关于"自学习"因果主张所需的控制项清单 |

---

## 关键数据

| 指标 | 数值 |
|------|------|
| Super Mario Bros. 关卡数 | 3 |
| learner 模型数 | 9 |
| 精确重算的回合分数数 | 324 |
| 验证的历史批次回合数 | 120 |
| 短任务归档尝试数 | 531 |
| SHA-256 承诺匹配数 | 3 |
| frozen retest 胜出 baseline 的匹配起点数 | 63 / 81 |
| 平均调和分数变化 | 9.88 → 13.81（+39.8%） |
| 以 learner 为单位的 95% 区间 | [0.68, 7.12] |
| 符号翻转检验 p 值 | 0.0625 |
| 总增益分解 | +3.94（+3.08 executor / +0.86 rules） |
| rules 贡献 95% CI | [-2.11, 4.29] |
| 规则包表现 | 3 个可信优于无规则，1 个可信有害 |
| frozen 分数与 learner 自身游玩的相关性 | r = -0.01 |
| 短任务：反思式 harness 通过数 | 77 / 100（与独立重试持平，同为三尝试预算） |
| 论文篇幅 | 56 pages, 30 figures, 28 tables |

---

## 实验结论

- **数据集/基准**: RSIGames-PlayBench（3 个 Super Mario Bros. 关卡、9 个 learner 模型、324 个回合分数；另含 120 回合历史批次与 531 次尝试的短任务归档）
- **基线**: 无规则的 baseline；无反思的独立重试 harness；executor-only 事后对照
- **结果**: frozen retest 在 81 个匹配起点中的 63 个击败 baseline，平均调和分数从 9.88 升至 13.81（+39.8%）。但以 learner 为单位，95% 区间为 [0.68, 7.12]、符号翻转检验 p=0.0625，证据不足以支撑因果性自我学习主张。精确分解与事后对照显示 +3.94 的总增益中 +3.08 来自 executor、仅 +0.86 来自 rules（95% CI [-2.11, 4.29]）；3 个规则包可信优于无规则，1 个可信有害。frozen 分数与 learner 自身游玩几乎不相关（r=-0.01），故建议以 frozen H 而非增益排名。短任务上反思式 harness 与独立重试在同为三尝试预算下打平（各 77/100 通过）。

---

## 局限性

- 论文本身给出了明确的"证据边界"：单个公开批次不足以支撑"模型可从自身游玩中学习"的因果结论，需额外的对照项。
- （推断）以 learner 为单位的 95% 区间 [0.68, 7.12] 很宽，说明 9 个 learner 样本量偏小、方差大。
- （推断）实验仅覆盖 Super Mario Bros. 三个关卡，规则修订能否迁移到其他游戏类型未知。
- （推断）executor 的更换贡献了绝大部分增益（+3.08/3.94），意味着当前协议在设计上仍难以把"学习"与"执行"干净分开。
- 摘要未披露具体使用了哪些 learner 模型与基准 LLM。

---

## 相关工作

- [[游戏智能体基准]]
- [[可复现性研究]]
- [[因果推断与对照实验]]
- [[智能体自我学习]]
- [[RSIGames-Play]]

---

## 实现建议

- **实现难度**: 中
- **预期性能**: 可复现"63/81 起点胜出、平均调和分 9.88→13.81（+39.8%）"量级；同时应复现 p=0.0625 的不显著结果，避免过度解读
- **适用场景**: 游戏智能体的自学习能力评测、agent 基准数据治理与版本化发布、因果主张的实验设计参考
- **代码与数据**: https://github.com/Coolnextai/RSIGames-PlayBench
- **配套报告**: [[RSIGames-Play]]

---

## 复现要点

- 全部 324 个回合分数为精确重算，而非引用历史记录
- 3 个 SHA-256 承诺全部匹配
- 提供 data card、model-free 验证路径与因果主张控制项清单
- 排名指标建议使用 frozen H（冻结规则重测的调和分数），而非相对增益
