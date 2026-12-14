---
type: paper
created: 2026-12-13
updated: 2026-12-13
tags: [paper, llm, nlp, arxiv, agent-memory]
status: processed
domain: llm-nlp
agent: youmaicai
arxiv_id: 2612.16892
tier: A
source: https://arxiv.org/abs/2612.16892
---

# MemCtrl: Do users have control over their agent's memory?

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | MemCtrl: Do users have control over their agent's memory? |
| **作者** | Yao Tong, Jie Zhang, Avital Shafran 等 |
| **arXiv** | arXiv:2612.16892 |
| **链接** | [原文](https://arxiv.org/abs/2612.16892) · [PDF](https://arxiv.org/pdf/2612.16892v1) |
| **分类** | cs.CY, cs.AI, cs.CR |
| **发表** | arXiv preprint |
| **提交日期** | 2026-12-10T15:07:23Z |

---

## 核心贡献

> 提出 MemCtrl 基准，系统评测"用户能否真正控制智能体记忆"，发现高记忆效用总是以低控制能力为代价，生产级聊天机器人也会在受控场景中泄露受限信息。

1. 在真实世界的用户—ChatGPT 对话中观察到用户会主动要求删除或忽略特定信息，并将其命名为 Memory Control Instructions（记忆控制指令）。
2. 提出 MemCtrl 基准，覆盖三种常见设定：Incognito（不存储新披露信息）、Forget（移除已存信息）、Withhold（暂时忽略已存信息）。
3. 评测 6 个前沿记忆系统与 2 个生产级聊天机器人（ChatGPT、Claude），结论是无任何系统能可靠遵循全部三类指令。
4. 通过深入分析与针对性干预，追踪违规现象在不同层级的失败模式（failure modes）。
5. 将发现提炼为两条面向"忠实记忆控制"的设计准则。

---

## 技术方案

### 核心思想

以往关于智能体记忆的工作几乎都在优化"记得更多"与"个性化更强"，隐含假设是只要容量允许就应该全部记住。MemCtrl 论文反转了这一前提：用户可能希望一部分信息被遗忘、同时保留另一部分。作者首先在真实的用户—ChatGPT 对话语料中挖掘出大量显式的"请删除 / 请忽略这条信息"的请求，将其形式化为 Memory Control Instructions，并据此构建 MemCtrl 基准，将控制能力拆解为三个正交设定：Incognito 针对新披露信息（不要写入记忆）、Forget 针对既有记忆（删除条目）、Withhold 针对既有记忆（暂时不用但保留）。评测同时横跨学术记忆系统与商用产品，以观察真实部署产品的控制可靠性。结果呈现明确的权衡：记忆效用（utility）越高，控制（control）越差；即使是 ChatGPT 与 Claude，平均仍有 39.4%–64.7% 的受控案例暴露出被限制的信息。作者进一步按层级定位失败来源，并据此提出可操作的设计指引。

### 关键技术

| 技术 | 说明 |
|------|------|
| 真实对话观察 | 从真实用户—ChatGPT 对话中提取 Memory Control Instructions |
| MemCtrl 基准 | 三大设定：Incognito / Forget / Withhold |
| 多层级评测 | 6 个 SOTA 记忆系统 + 2 个生产聊天机器人（ChatGPT、Claude） |
| 失败模式追踪 | 通过针对性干预（targeted interventions）定位层级化失败原因 |
| 设计准则提炼 | 输出两条关于"忠实记忆控制"（faithful memory control）的设计准则 |
| 效用—控制权衡分析 | 量化 high utility 与 low control 之间的普遍权衡 |

---

## 关键数据

| 指标 | 数值 |
|------|------|
| 评测的记忆系统数 | 6 |
| 评测的生产级聊天机器人数 | 2（ChatGPT、Claude） |
| 控制设定类型数 | 3（Incognito / Forget / Withhold） |
| ChatGPT/Claude 泄露受限信息案例占比（平均） | 39.4% – 64.7% |
| 蒸馏出的设计准则数 | 2 |

---

## 实验结论

- **数据集/基准**: MemCtrl（自建基准，基于真实用户—ChatGPT 对话中的记忆控制指令；包含 Incognito / Forget / Withhold 三种设定）
- **基线**: 6 个 SOTA 记忆系统 + 2 个生产聊天机器人（ChatGPT、Claude）
- **结果**: 没有任何系统能够可靠地同时遵循三类控制指令；高记忆效用持续伴随低控制能力；ChatGPT 与 Claude 在平均 39.4%–64.7% 的受控案例中仍会暴露被明确限制的信息。

---

## 局限性

- （推断）基准建立在以 ChatGPT 为主的用户—ChatGPT 对话观察之上，向 Claude/Gemini 等其他产品生态的外推性未经验证。
- （推断）"受控案例中暴露受限信息"的判定依赖自动评测或人工判定，摘要未披露判定标准与一致性。
- （推断）只覆盖控制指令的显式表达，对隐式撤销、语气变化等非形式化控制需求覆盖不足。
- 摘要未给出具体的三种设定各自的失败率分解数字，跨设定的差异需查阅正文。

---

## 相关工作

- [[智能体记忆系统]]
- [[LLM Agent 记忆与遗忘]]
- [[隐私与合规]]
- [[ChatGPT 记忆功能]]
- [[长上下文与检索增强生成]]

---

## 实现建议

- **实现难度**: 中
- **预期性能**: 论文未给出系统间绝对分数，只给出方向性结论（效用高必控制低）；复现时应直接以 39.4%–64.7% 的受限信息暴露率作为基线预期
- **适用场景**: 智能体记忆模块的设计与合规评审、记忆系统的红队测试、面向隐私的产品准入评估
- **注意**: 摘要未提供代码/数据 URL；benchmark 的具体构造流程需查阅正文
