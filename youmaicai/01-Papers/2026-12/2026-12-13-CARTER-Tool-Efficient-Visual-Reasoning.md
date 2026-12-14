---
type: paper
created: 2026-12-13
updated: 2026-12-13
tags: [paper, llm, nlp, arxiv, reinforcement-learning]
status: processed
domain: llm-nlp
agent: youmaicai
arxiv_id: 2612.16930
tier: B
source: https://arxiv.org/abs/2612.16930
---

# CARTER: Capability-Aware Reinforcement for Tool-Efficient visual Reasoning

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | CARTER: Capability-Aware Reinforcement for Tool-Efficient visual Reasoning |
| **作者** | Jingyi Wang, Lele Xie, Song-Li Wu 等 |
| **arXiv** | arXiv:2612.16930 |
| **链接** | [原文](https://arxiv.org/abs/2612.16930) · [PDF](https://arxiv.org/pdf/2612.16930v1) |
| **分类** | cs.CV |
| **发表** | arXiv preprint |
| **提交日期** | 2026-12-10T15:28:29Z |

---

## 核心贡献

> 提出 CARTER 强化学习框架，通过"能力感知"训练让多模态大模型学会在需要时才调用工具、并以更低成本完成推理，在保持甚至提升准确率的同时大幅减少工具调用次数。

1. 识别出两类破坏智能体视觉推理效率的"工具过度使用"：**不必要的工具调用**（Unnecessary Tool Invocation，模型在内部推理能力已足够时仍调用工具）与**冗余的工具交互**（Redundant Tool Interaction，过多低产出的调用抬高推理轨迹成本）。
2. 用**轻量内部探针**（lightweight internal probe）从生成前的隐藏状态估计工具必要性。
3. 训练时**分配直接推理引导**（direct-reasoning guidance）同时保持工具可用；并以**正确性条件化的从属优势**（correctness-conditioned adherence advantage）强化在引导下成功的直接作答。
4. 提出**相对效率优势**（relative efficiency advantage），在无引导探索阶段偏好低成本且正确的轨迹，以同一查询上已验证正确解的最低观测成本作为参考基准。
5. 机制把"能力引导的探索"转化为"对直接作答的习得偏好"，推理阶段**无需额外引导**即可提升工具辅助推理效率。

---

## 技术方案

### 核心思想

外部工具确实扩展了多模态大模型（MLLM）在复杂视觉任务上的问题求解能力，但作者发现现有视觉智能体的工具使用存在两类系统性低效。其一是"不必要的工具调用"：模型在自身推理能力已足以应付时仍然调用工具；其二是"冗余的工具交互"：大量低产出的调用推高整条推理轨迹的交互成本。CARTER 的思路是把"该不该用工具、怎么用得省"直接写进策略偏好里，而不是靠提示词在推理时约束。技术上，模型内部挂一个轻量探针，从生成前的隐藏状态估计当前任务需要工具的必要性；训练阶段依据该估计，为部分样本分配"直接推理"引导分支（工具仍然可调用，只是不强制），并用正确性条件化的从属优势奖励那些在引导下答对的直接输出，从而把探针的判断内化为稳定偏好。另一侧，针对冗余交互，定义相对效率优势：在无引导的自由探索阶段，以同一查询上"已验证正确解所观测到的最低成本"为参考，偏好更低成本的正确轨迹。两者合起来把能力引导式的探索转化为对直接作答的稳定偏好，且推理时不需要额外引导开销。

### 关键技术

| 技术 | 说明 |
|------|------|
| Capability-Aware Reinforcement (CARTER) | 面向选择性工具调用与高效工具交互的强化学习框架 |
| Lightweight Internal Probe | 从生成前隐藏状态估计工具必要性 |
| Direct-Reasoning Guidance | 训练期分配直接推理引导，工具保持可用但不强制 |
| Correctness-Conditioned Adherence Advantage | 正确性条件化的从属优势，强化引导下成功的直接完成 |
| Relative Efficiency Advantage | 以同一查询已验证正确解的最低观测成本为参考，偏好低成本正确轨迹 |
| Unguided Exploration | 在无引导探索阶段使用相对效率优势 |
| Capability-Guided Exploration | 把能力引导探索转化为习得偏好，推理期零额外引导 |

---

## 关键数据

| 指标 | 数值 |
|------|------|
| 评测基准数量 | 12 个（覆盖高分辨率视觉搜索、感知推理、视觉数学） |
| 平均任务准确率提升 | +2.21 ~ +2.31 个百分点（相对基线方法） |
| 每查询平均工具调用次数降低 | 76.38% ~ 90.89% |
| 工具低效类型 | Unnecessary Tool Invocation、Redundant Tool Interaction |

---

## 实验结论

- **数据集/基准**: 12 个基准，涵盖高分辨率视觉搜索（high-resolution visual search）、感知推理（perceptual reasoning）、视觉数学（visual mathematics）三类任务
- **基线**: 摘要仅表述为 "baseline methods"，未具名具体基线
- **结果**: 相比基线方法，平均任务准确率提升 2.21–2.31 个百分点，同时每查询平均工具调用次数减少 76.38%–90.89%；推理阶段无需额外引导

---

## 局限性

- 摘要未列出具体基线名称与逐基准数值，结果仅给出区间，难以逐任务复现分析（推断）。
- 内部探针估计"工具必要性"的可靠性受隐藏状态信息量限制，若任务难度分布变化，探针可能失准（推断）。
- 相对效率优势以"最低观测成本"为参考，可能受探索覆盖不足影响而偏向过度保守（少用工具）（推断）。
- 仅在视觉类基准上验证，对文本、音频等其他模态的工具使用效率是否同样成立未说明（推断）。
- 准确率提升幅度较小（2.21–2.31 pp），与基线选择和训练预算高度相关（推断）。
- 探针与 RL 训练流程的额外计算开销未被量化（推断）。

---

## 相关工作

- [[Multimodal Large Language Models]]
- [[Tool Use]]
- [[Agentic Visual Reasoning]]
- [[Reinforcement Learning]]
- [[Hidden State Probing]]
- [[Efficiency of Reasoning]]
- [[High-Resolution Visual Search]]
- [[Visual Mathematics]]
- [[RAG]]

---

## 实现建议

- **实现难度**: 中—高（需要实现隐藏状态探针、定制化的两种优势函数与完整 RL 训练循环）
- **预期性能**: 平均准确率 +2.21~2.31 pp；平均工具调用次数 −76.38%~−90.89%
- **适用场景**: 工具增强的多模态智能体在成本敏感的视觉搜索/感知推理/视觉数学任务上做推理成本优化
