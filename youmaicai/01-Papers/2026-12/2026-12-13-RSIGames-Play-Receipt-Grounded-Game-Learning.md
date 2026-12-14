---
type: paper
created: 2026-12-13
updated: 2026-12-13
tags: [paper, llm, nlp, arxiv, game-agents]
status: processed
domain: llm-nlp
agent: youmaicai
arxiv_id: 2612.17004
tier: A
source: https://arxiv.org/abs/2612.17004
---

# RSIGames-Play: A Receipt-Grounded Framework for Cross-Episode Game Learning, Execution Contracts, and Reproducibility Boundaries

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | RSIGames-Play: A Receipt-Grounded Framework for Cross-Episode Game Learning, Execution Contracts, and Reproducibility Boundaries |
| **作者** | Lin Wang, YiJun Jiang, JunYe Chen 等（三人等贡献；ChiHeng Xu 为通讯作者） |
| **arXiv** | arXiv:2612.17004 |
| **链接** | [原文](https://arxiv.org/abs/2612.17004) · [PDF](https://arxiv.org/pdf/2612.17004v1) |
| **分类** | cs.AI, cs.LG |
| **发表** | 51 pages, 21 figures, 25 tables. Code: https://github.com/Coolnextai/RSIGames-Play |
| **提交日期** | 2026-12-10T16:08:29Z |

---

## 核心贡献

> 提出 RSIGames-Play 框架，用"回执（receipt）"机制把智能体的每一个动作主张绑定到游戏真实发生的执行结果上，并只在回执支持的成对证据上跨回合学习规则，从根本上抑制错误归因的传播。

1. 指出一类特殊错误：智能体不仅可能选错动作，还可能"以为某个动作发生了而游戏实际做了别的事"；跨回合学习会放大后者，因为一条基于错误归因蒸馏出的规则会把错误带入之后每一个回合。
2. 提出 RSIGames-Play 开源框架：通过双函数适配器（two-function adapters）连接不同游戏，用回执为每个动作主张提供依据。
3. 设计"回执支撑执行"（receipt-grounded execution, RGE）契约：每个快照打上 session / revision / expiry 标记；在执行边界重新校验每个意图；下发前持久化；仅在匹配的终止回执出现时才释放；模糊结果一律保留为 unknown。
4. 学习接口仅在提案引用了已完成回执且预先声明双臂对比（two-arm comparison）时才接受该提案，并返回 supported / refuted / unknown 三态。
5. 按可复现性层级（从 artifact hash 到原生回放到 live 重新执行）给每条声明评级，并指明该框架的能力边界。

---

## 技术方案

### 核心思想

实时游戏中的语言模型智能体有两类错误：选错动作（第一类），以及"相信某动作发生了而游戏实际做了别的事"（第二类，更隐蔽）。RSIGames-Play 的核心洞见是第二类错误在跨回合学习场景下会持续放大——一条从错误归因中蒸馏出的规则会被固化并传递到后续所有回合。为此框架引入"回执"这一机制：游戏侧为每次真实发生的动作产出一条 receipt，智能体对动作的任何声称都必须由 receipt 支撑。RGE 契约把它制度化：快照携带 session、revision 与 expiry 三元标记以支持过期与并发判定；每个意图在执行边界被重新校验（防止 TOCTOU 式漂移）；意图在下发给游戏前先持久化；只有出现匹配的终止回执才视为执行完成；任何模糊结果既不算成功也不算失败，而是保留为 unknown。学习接口进一步收紧：一条待学规则必须引用已完成的回执并预先声明双臂对比（否则无法判断规则本身还是偶然起了作用），学完返回 supported / refuted / unknown 三态。

### 关键技术

| 技术 | 说明 |
|------|------|
| 双函数适配器（two-function adapters） | 以统一接口把不同游戏接入框架 |
| Receipt（回执） | 由游戏侧产生的执行凭据，是一切动作主张的依据 |
| RGE 执行契约 | session / revision / expiry 标记；执行边界重校验；下发前持久化；匹配终止回执才释放；模糊结果保留 unknown |
| 回执支撑的成对证据学习 | 跨回合只从有回执支撑的配对证据中提炼规则 |
| 双臂对比预声明 | 提案必须预先声明 two-arm comparison，否则不予接受 |
| 三态学习返回 | supported / refuted / unknown |
| 可复现性分级 | artifact hash → 原生回放 → live 重新执行，逐级标注声明强度 |
| 固定 commit 取证 | 所有证据在 pinned commit 上取证，并匹配 SHA-256 承诺 |

---

## 关键数据

| 指标 | 数值 |
|------|------|
| 实时 boss 游戏 | CAIRNFALL |
| 从零知识学到的规则数 | 17 条 |
| 密封种子对局胜场 | 28 / 30 |
| 胜率 Wilson 95% 区间 | [0.79, 0.98] |
| SHA-256 承诺匹配数 | 3 / 3 |
| 归档回合数 | 62 |
| 归档原生步数 | 1,050 |
| 回执派生规则的泛化验证 | 53 个未见种子上预测岩浆致死，零误报 |
| GTA VI 故事模式无人工干预游玩时长 | 15.16 小时 |
| 论文篇幅 | 51 pages, 21 figures, 25 tables |

---

## 实验结论

- **数据集/基准**: 实时 boss 游戏 CAIRNFALL（密封种子对局、未见种子集）；62 回合 / 1,050 原生步的归档轨迹；GTA VI 故事模式（作为 unranked showcase）
- **基线**: 空知识起点（从零规则开始学习）与回执支撑证据对比
- **结果**: 学习器在空知识起点下写出 17 条规则控制器，在 30 场密封种子对局中赢下 28 场（Wilson 95% CI [0.79, 0.98]），3 个 SHA-256 承诺全部匹配；62 回合归档可精确回放。回执派生规则在 53 个未见种子上准确预测岩浆致死且无误报，但其首次在实战中的成对测试停留在天花板水平——原因是适配器本身已经向智能体提供了同样的信息（存在信息泄漏式的"平凡验证"）。GPT-6.2 Sol 通过同一契约在无人工干预下完成 15.16 小时 GTA VI 故事模式游玩（作为不参与排名的展示）。

---

## 局限性

- 论文自陈的能力边界：回执派生规则在实战中的首次成对测试"停留在天花板"，因为适配器已经给了智能体同样的信息，说明在某些规则族上该框架无法提供超越基线的额外证据。
- （推断）依赖游戏侧能提供高质量回执；对于不暴露执行细节或无法生成回执的第三方/闭源游戏，框架的核心机制会失效。
- （推断）17 条规则、30 场密封种子对局的规模偏小，胜率区间的下界（0.79）仍距离完全可靠有距离。
- （推断）"unknown"三态策略意味着大量中间状态需要人工或额外机制消解，端到端任务完成率可能被稀释；摘要未给出 GTA VI 展示的量化成绩。

---

## 相关工作

- [[智能体游戏]]
- [[经验回放与跨回合学习]]
- [[可复现性研究]]
- [[执行契约与状态一致性]]
- [[LLM 智能体的自我归因]]

---

## 实现建议

- **实现难度**: 高
- **预期性能**: 可复现"从空知识学到 17 条规则、30 局赢 28 局"量级的结果；但需注意框架在信息已冗余的场景无法提供超越基线的证据增益
- **适用场景**: 需要可信执行记录的实时游戏智能体、跨回合经验蒸馏系统、需要可审计声明与可复现证据链的 agent 评测
- **代码链接**: https://github.com/Coolnextai/RSIGames-Play

---

## 复现要点

- 所有实验在 pinned commit 上取证，匹配 3 个 SHA-256 承诺
- 归档的 62 回合 / 1,050 步可精确回放（native replay）
- 声明按可复现性层级评级：artifact hash → 原生回放 → live 重新执行
