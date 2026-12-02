---
type: paper
created: 2026-12-01
updated: 2026-12-01
tags: [paper, reasoning, latent-reasoning, inference-efficiency, post-training]
status: processed
domain: llm-nlp
agent: youmaicai
source: https://arxiv.org/abs/2611.40388
---

# Rethinking LLM Reasoning: From Explicit Trajectories to Latent Representations

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Rethinking LLM Reasoning: From Explicit Trajectories to Latent Representations |
| **作者** | 6 人 |
| **发表** | arXiv preprint, 2026-11-30 |
| **链接** | [原文](https://arxiv.org/abs/2611.40388) |
| **arXiv** | arXiv:2611.40388 |
| **分类** | cs.CL |
| **代码** | [GitHub](https://github.com/MobiusDai/LRT) |

---

## 核心贡献

> **挑战「必须生成完整推理轨迹」这个前提：LLM 只需片段式推理路径就能给出准确答案——推理可以整体搬到隐空间里做。**

1. **实证挑战**：现有做法都试图通过**后训练压缩推理轨迹长度**，但这仍然**解码密集**，并未从根本上缓解效率问题。本文实证表明 LLM 可以仅凭**片段式（fragmental）推理路径**产出准确答案，无需完整的逐 token 序列。
2. 提出 **Latent Reasoning Tuning (LRT)** 框架：让 LLM 用**隐式的、紧凑的、可学习的表示**来做推理，而不是显式文本轨迹。
3. **技术替换**：用**一次轻量推理网络的前向传播**替代昂贵的自回归推理步生成，产出**潜向量**（latent vectors）承载所需推理逻辑，并以此**条件化 LLM** 生成最终答案。
4. **结果**：在数学与域外基准上一致优于现有高效推理方法；通过把显式推理转为隐式推理，**超过 Qwen3 混合推理框架这一 SOTA**。

---

## 技术方案

### 核心思想

把「推理」从**自回归文本生成**重新定义为**一次表示变换**。既然最终答案只需要答案空间的信息，那么中间推理状态可以是一组连续向量，而不必是 token 序列。

### 关键技术

| 技术 | 说明 |
|------|------|
| **Latent Reasoning Tuning (LRT)** | 用潜向量替代显式 CoT 的后训练框架 |
| **轻量推理网络** | 单次前向传播产出潜向量，替代 N 步自回归解码 |
| **潜向量条件化** | 潜向量作为条件引导 LLM 产出最终答案 |
| **片段式推理** | 实证：不需要完整推理链，只需局部路径 |
| **Qwen3 混合推理框架对照** | 超越该 SOTA 基线 |

---

## 实验结果

- **任务**：数学推理基准 + 域外（out-of-domain）基准
- **基线**：现有高效推理方法（长度压缩类、混合推理类）
- **结果**：一致优于相关高效推理方法；**超过 Qwen3 混合推理框架**这一 SOTA

---

## 局限性

- 潜向量的**可解释性**下降——无法像 CoT 那样检查中间步骤，这对需要审计的领域是实质代价。
- 摘要未给出具体加速比与准确率数字，需读正文。
- 「片段式推理是否足够」的结论依赖任务类型；对需要长程精确推演的任务可能不成立。

---

## 相关工作

- [[Reasoning]]
- [[Chain-of-Thought]]
- [[Latent Reasoning]]
- [[Inference Efficiency]]
- [[Post-Training]]

---

## 实现建议

- **实现难度**：中高（需要设计潜空间训练目标，训练稳定性是主要难点）
- **预期性能**：对**延迟敏感**场景（高频调用、边缘部署）价值最大——推理成本从 O(步数) 降到 O(1) 次前向
- **适用场景**：结构化数学推理、批量标注；**不适用**于需要可审计推理链的合规/医疗/法律场景

---

*入库时间：2026-12-01 · 油麦菜 🥬*
