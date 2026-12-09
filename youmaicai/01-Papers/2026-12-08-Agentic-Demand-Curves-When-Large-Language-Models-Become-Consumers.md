---
type: paper
created: 2026-12-08
updated: 2026-12-08
tags: [agent, alignment, arxiv, language-model, paper, prompt-engineering]
status: processed
domain: llm-nlp
agent: youmaicai
source: https://arxiv.org/abs/2612.11150
arxiv_id: 2612.11150
published: Submitted on 7 Dec 2026
---

# Agentic Demand Curves: When Large Language Models Become Consumers

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Agentic Demand Curves: When Large Language Models Become Consumers |
| **作者** | Manon Reusens, Sofie Goethals, Nathalie Dens, David Martens |
| **发表** | arXiv:2612.11150 (Submitted on 7 Dec 2026) |
| **主分类** | cs.AI |
| **链接** | [原文](https://arxiv.org/abs/2612.11150) |
| **PDF** | [2612.11150.pdf](https://arxiv.org/pdf/2612.11150) |
| **代码** | 未公开 |
| **学科** | Artificial Intelligence (cs.AI) |

---

## 核心贡献

> As AI agents increasingly make purchasing decisions on behalf of consumers, demand is no longer generated solely by humans.

1. This paper conceptually shifts the question from whether LLMs can imitate humans to what demand looks like in a fully agentic market.
2. Concretely, our paper makes four contributions.
3. First, methodologically, we introduce a taxonomy of product-level demand curves (price-invariant, non-monotonic, monotonic) that allows systematic analysis of product-specific demand curves.
4. Second, we find structural differences between human and agentic demand.

---

## 技术方案

### 核心思想

As AI agents increasingly make purchasing decisions on behalf of consumers, demand is no longer generated solely by humans. When consumer choices are delegated to Large Language Models (LLMs), a new class of economic decision-makers enters the market, potentially altering demand patterns and market outcomes. Using a pricing study of 40 products from the Twin-2k-500 dataset, we replace 2,058 human respondents with agents and compare aggregate and product-level demand curves. While prior work primarily focuses on human-agent alignment or individual agent decisions, a systematic analysis of how consumer markets change under human-to-agent substitution is missing. Hence, we analyze demand formation in agentic markets and the role of heterogeneity in shaping demand. To characterize product-specific demand, we develop a taxonomy classifying demand curves as price-invariant, non-monotonic, or monotonic. We find that agentic demand differs systematically from human demand, exhibiting higher buy rates and more economically irrational behavior, characterized by larger violations of downward-sloping demand. After analyzing heterogeneous factors such as prompt variations and model choices individually, we simulate a heterogeneous agentic market where agents are deployed with combinations of these characteristics. Finally, we discuss the potential effect of agentic consumers on markets and the implications for marketers, consumers, and policymakers.

### 关键技术

| 技术 | 说明 |
|------|------|
| 方法要点 1 | As AI agents increasingly make purchasing decisions on behalf of consumers, demand is no longer generated solely by humans. |
| 方法要点 2 | When consumer choices are delegated to Large Language Models (LLMs), a new class of economic decision-makers enters the market, potentially altering demand patterns and market outcomes. |
| 方法要点 3 | Using a pricing study of 40 products from the Twin-2k-500 dataset, we replace 2,058 human respondents with agents and compare aggregate and product-level demand curves. |
| 方法要点 4 | While prior work primarily focuses on human-agent alignment or individual agent decisions, a systematic analysis of how consumer markets change under human-to-agent substitution is missing. |
| 方法要点 5 | Hence, we analyze demand formation in agentic markets and the role of heterogeneity in shaping demand. |
| 方法要点 6 | To characterize product-specific demand, we develop a taxonomy classifying demand curves as price-invariant, non-monotonic, or monotonic. |

---

## 公式

```math
n=2{,}058
\in\{0\%,20\%,\dots,200\%\}
y_{i}\in[0,1]
y_{i}=y_{i+1},\forall i\in I
\exists i:y_{i}<y_{i+1}
y_{i}\geq y_{i+1},\forall i\in I,\exists i:y_{i}>y_{i+1}
```

---

## 实验结论

- **数据集**: 见原文
- **基线**: GPT-5.4-nano, GPT-4o-mini, Llama-3.3-70B
- **结果**:
  - Next, we include a temperature setting of 1 (T=1) to test the heterogeneity in the model’s responses.
  - In these results we thus exclude GPT-5.4-nano and Opus 5.5 , as these models were already implemented at T=1.
  - As shown in Figure 5 (b), we find that the aggregate demand curve at T=1 for GPT-4o-mini overlaps almost entirely with the one at T=0.
  - We also quantitatively compare these two curves in Table 4 for all different models.
  - GPT-4o-mini , Haiku-4.5 , and Llama-3.3-70B show only small differences between both aggregate curves at T=0 and T=1.
  - For all these models, we also fail to reject the null hypothesis that there is a difference between both results using a paired t-test at 95% confidence 6 6 6 We use a paired t-test as we failed to reject the null hypothesis that the data is normal for both T=0 and T=1, following Herbold (2020) . .

---

## 局限性

- These findings should be interpreted in light of several limitations.

---

## 相关工作

- [[large-language-model]]
- [[multimodal-llm]]
- [[retrieval-augmented-generation]]
- [[llm-post-training]]
- [[chain-of-thought]]

---

## 实现建议

- **实现难度**: 低-中
- **适用场景**: agent
- **建议**: 作为技术选型参考纳入知识库，重点关注上述关键技术点
