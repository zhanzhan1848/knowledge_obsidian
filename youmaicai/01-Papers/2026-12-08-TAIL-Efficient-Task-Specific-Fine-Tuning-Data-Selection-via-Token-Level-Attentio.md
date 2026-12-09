---
type: paper
created: 2026-12-08
updated: 2026-12-08
tags: [arxiv, attention, efficiency, fine-tuning, inference, language-model, memory, paper]
status: processed
domain: llm-nlp
agent: youmaicai
source: https://arxiv.org/abs/2612.11042
arxiv_id: 2612.11042
published: Submitted on 7 Dec 2026
---

# TAIL: Efficient Task-Specific Fine-Tuning Data Selection via Token-Level Attention-Guided In-Context Learning

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | TAIL: Efficient Task-Specific Fine-Tuning Data Selection via Token-Level Attention-Guided In-Context Learning |
| **作者** | Kaiyuan Tian, Linbo Qiao, Gongqingjian Jiang, Baihui Liu, Yifu Gao, Shanshan Li |
| **发表** | arXiv:2612.11042 (Submitted on 7 Dec 2026) |
| **主分类** | cs.AI |
| **链接** | [原文](https://arxiv.org/abs/2612.11042) |
| **PDF** | [2612.11042.pdf](https://arxiv.org/pdf/2612.11042) |
| **代码** | 未公开 |
| **学科** | Computation and Language (cs.CL) ; Artificial Intelligence (cs.AI) |
| **备注** | Accepted by AAAI 2027 |

---

## 核心贡献

> Task-specific fine-tuning improves the practical utility of large language models, but training on the full task dataset can be computationally expensive.

1. In this paper, we propose TAIL, a task-specific fine-tuning data selection framework based on T oken-level A ttention-guided I n-context L earning.
2. Our contributions can be summarized as follows: • We introduce a teacher-forced token-level utility score that avoids answer generation, gradient computation, and auxiliary training during selection. • We incorporate token-level attention into the aggregation of token utilities, emphasizing query response tokens whose predictions depend more strongly on the candidate demonstration.

---

## 技术方案

### 核心思想

Task-specific fine-tuning improves the practical utility of large language models, but training on the full task dataset can be computationally expensive. Data selection aims to reduce this cost while preserving downstream performance by selecting a compact training subset. However, existing methods often rely on costly procedures, whose overhead can offset or even exceed the savings from reduced fine-tuning. To reduce selection overhead while preserving the benefits of data selection, we introduce TAIL, an efficient task-specific fine-tuning data selection framework based on **T**oken-level **A**ttention-guided **I**n-context **L**earning. TAIL scores each candidate sample by comparing the target model's teacher-forced log-likelihood of a query response with and without the candidate as a demonstration. This forward-only comparison utilizes in-context learning as a probe to provide a lightweight token-level utility signal. Since response tokens differ in their dependence on the candidate demonstration and informativeness, TAIL further aggregates token-level utilities with attention-guided weights, emphasizing response tokens that attend more strongly to the candidate demonstration. Extensive experiments across various settings show that TAIL improves or matches downstream performance compared with state-of-the-art baselines. TAIL also substantially improves selection efficiency, achieving a 7.16$\times$ speedup in data selection and reducing peak GPU memory usage by 51.45\% in a representative setting.

### 关键技术

| 技术 | 说明 |
|------|------|
| 方法要点 1 | Figure 1: An overview of TAIL. |
| 方法要点 2 | For each candidate sample d_{i} , TAIL retrieves a related query sample q_{i} and constructs paired inputs. |
| 方法要点 3 | The target model then performs forward computation. |
| 方法要点 4 | The resulting token-level likelihood differences estimate the candidate’s marginal utility, and attention-guided weighting aggregates these token utilities into a final selection score. |

---

## 公式

```math
D=\{(x_{i},y_{i})\}_{i=1}^{N}
\rho\in(0,1]
D_{\rho}\subseteqD
|D_{\rho}|=\lfloor\rho N\rfloor
D_{\rho}
D_{test}
```

---

## 实验结论

- **数据集**: 见原文
- **基线**: 见原文
- **结果**:
  - Table 1 reports the performance of TAIL and baseline methods across datasets, base models, and selection budgets.
  - Overall, TAIL improves or matches the strongest baseline in most settings, with consistent gains on BioInstruct and CLINC150.
  - This demonstrates the effectiveness of TAIL, which leverages token-level in-context utility to select task-specific fine-tuning data.
  - The benefits of TAIL vary by task type.
  - For BioInstruct, TAIL outperforms Data Whisperer across nearly all model and budget settings and achieves the best results at larger budgets for all three backbones.
  - Biomedical question answering involves many domain-specific entities and knowledge-bearing response tokens, so preserving token-level utility helps identify samples that improve predictions of informative content.

---

## 局限性

- In this work, we propose TAIL, a lightweight data selection framework that utilizes in-context learning as a probe for task-specific fine-tuning utility.
- TAIL is based on the observation that, when query samples already have reference responses, candidate utility can be estimated without selection-time answer generation.
- Instead, TAIL performs a forward-only teacher-forced log-likelihood comparison with and without the candidate demonstration.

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
- **适用场景**: efficiency
- **建议**: 作为技术选型参考纳入知识库，重点关注上述关键技术点
