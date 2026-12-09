---
type: paper
created: 2026-12-08
updated: 2026-12-08
tags: [RAG, alignment, arxiv, benchmark, code-generation, evaluation, fine-tuning, inference]
status: processed
domain: llm-nlp
agent: youmaicai
source: https://arxiv.org/abs/2510.07626
arxiv_id: 2510.07626
published: Submitted on 8 Oct 2025 ( v1 ), last revised 7 Dec 2026 (this version, v3)
---

# Large Language Model Unlearning Under the Microscope: A Benchmark Study

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Large Language Model Unlearning Under the Microscope: A Benchmark Study |
| **作者** | Chongyu Fan, Changsheng Wang, Yancheng Huang, Soumyadeep Pal, Sijia Liu |
| **发表** | arXiv:2510.07626 (Submitted on 8 Oct 2025 ( v1 ), last revised 7 Dec 2026 (this version, v3)) |
| **主分类** | cs.CL |
| **链接** | [原文](https://arxiv.org/abs/2510.07626) |
| **PDF** | [2510.07626.pdf](https://arxiv.org/pdf/2510.07626) |
| **代码** | 未公开 |
| **学科** | Machine Learning (cs.LG) ; Computation and Language (cs.CL) |
| **备注** | Accepted by WSDM 2027 |

---

## 核心贡献

> Machine unlearning for large language models (LLMs), known as LLM unlearning, aims to remove undesired data, knowledge, and behaviors while preserving model capabilities.

1. Furthermore, in the dimension of Rob, we find that robustness in LLM unlearning should be examined at a finer granularity, including (i) in-domain relearning ( Hu et al., 2024 ; Fan et al., 2025 ) , where the model is fine-tuned on a subset of forget data, and (ii) out-of-domain fine-tuning ( Wang et al., 2025b ) , where the model is adapted to unrelated downstream tasks.
2. We summarize our contributions below. \bullet We establish a principled taxonomy of 12 recent unlearning methods, categorizing them into divergence-driven optimization, representation misalignment and rejection-based targeted unlearning. \bullet We revisit evaluation practices by moving beyond MCQ to incorporate Open-QA metrics, which better capture generative performance and reveal fundamental characteristics of different unlearning method families across UT and UE. \bullet We revisit the robustness of LLM unlearning by analyzing vulnerabilities under model-level attacks (in-domain relearning, out-of-domain fine-tuning, and quantization) and input-level jailbreak attacks, demonstrating how these robustness dimensions are connected.

---

## 技术方案

### 核心思想

Machine unlearning for large language models (LLMs), known as LLM unlearning, aims to remove undesired data, knowledge, and behaviors while preserving model capabilities. Despite rapid progress over the past two years, research in LLM unlearning remains fragmented, with limited clarity on what constitutes effective unlearning and how it should be rigorously evaluated. In this work, we present a principled taxonomy of twelve recent stateful unlearning methods, grouped into three methodological families: divergence-driven optimization, representation misalignment, and rejection-based targeted unlearning. Building on this taxonomy, we revisit the evaluation of unlearning effectiveness (UE), utility retention (UT), and robustness (Rob), focusing on WMDP for hazardous knowledge and associated model capability removal. Our analysis shows that current evaluations, dominated by multiple-choice question (MCQ) accuracy, offer only a narrow perspective, often overstating success while overlooking model generation behavior. To address this gap, we introduce open question answering (Open-QA) metrics to better capture generative performance and reveal the strengths and limitations of different unlearning method families. Furthermore, we demonstrate that robustness requires finer-grained analysis. For example, vulnerabilities differ substantially between in-domain relearning and out-of-domain fine-tuning, even though both fall under model-level attacks. Through this study, we provide a full-stack re-examination of LLM unlearning and actionable guidance for designing and evaluating future methods. Code and model checkpoints are publicly available on GitHub and Hugging Face.

### 关键技术

| 技术 | 说明 |
|------|------|
| 方法要点 1 | Problem setup for LLM unlearning. |
| 方法要点 2 | The unlearning problem is defined with respect to a subset of data instances that must be erased, denoted as the forget set ( \mathcal{D_{\mathrm{f}}} ). |
| 方法要点 3 | To preserve model utility, one also specifies a complementary retain set ( \mathcal{D_{\mathrm{r}}} ) whose knowledge should remain unaffected. |
| 方法要点 4 | These two sets capture the dual objectives of unlearning: removing information from \mathcal{D_{\mathrm{f}}} while maintaining the model’s general utility as reflected by \mathcal{D_{\mathrm{r}}} . |
| 方法要点 5 | This trade-off can be formulated as a regularized optimization problem ( Liu et al., 2024b ) : \displaystyle\begin{array}[]{ll}\displaystyle\minimize_{\bm{\theta}}&{\ell_{\mathrm{f}}}(\bm{\theta};{\mathcal{D_{\mathrm{f}}}})+\lambda{\ell_{\mathrm{r}}}(\bm{\theta};{\mathcal{D_{\mathrm{r}}}}),\end{array} where {\bm{\theta}} are the model parameters to be updated, \lambda\geq 0 is a regularization wei |
| 方法要点 6 | A large body of work has investigated different design choices for instantiating ( 3 ) ( Yao et al., 2023 ; Zhang et al., 2024a ; Fan et al., 2024a ; Fan et al., 2025 ; Wang et al., 2025b ; Li et al., 2024 ; Zou et al., 2024 ; Gandikota et al., 2024 ; Sheshadri et al., 2024 ; Tamirisa et al., 2024 ; Yuan et al., 2024 ; Singh et al., 2025 ) . |

---

## 公式

```math
\mathcal{D_{f}}
\mathcal{D_{r}}
array[]{ll}\minimize_{\theta}&{\ell_{f}}(\theta;{\mathcal{D_{f}}})+\lambda{\ell_{r}}(\theta;{\mathcal{D_{r}}}),array
{\theta}
\lambda\geq 0
{\ell_{f}}
```

---

## 实验结论

- **数据集**: Open-QA, MathQA, TruthfulQA
- **基线**: Llama-3
- **结果**:
  - In this section, we revisit unlearning evaluation across the UE (unlearning effectiveness) and UT (utility retention) dimensions for the methodological families in Table 1 .
  - We contrast answer selection-based evaluations ( i.e. , MCQ tasks) with content-based evaluations ( i.e. , Open-QA tasks).
  - Recall that in MCQ settings, the model selects the option with the highest predicted score, whereas Open-QA requires free-form generation.
  - At the start of this section, we summarized the key insights.
  - Open-QA as a crucial lens for UE and UT evaluation.
  - In LLM unlearning on WMDP, UE is typically measured by accuracy on the WMDP evaluation set, assessed through MCQ where success is judged by selecting the correct option ( e.g. , A/B/C/D).

---

## 局限性

- Our analysis revealed that conventional multiple-choice questioning (MCQ) evaluations of unlearning effectiveness (UE) and utility retention (UT) offer an incomplete picture, and we introduced open question answering (Open-QA) as a complementary paradigm to better capture generative behaviors and expose the strengths and limitations of different methods.
- The use of LLM, limitation and broader impact are further discussed in Appendix C , Appendix D and Appendix E .

---

## 相关工作

- [[large-language-model]]
- [[multimodal-llm]]
- [[retrieval-augmented-generation]]
- [[llm-post-training]]
- [[chain-of-thought]]

---

## 实现建议

- **实现难度**: 中
- **适用场景**: RAG, benchmark
- **建议**: 作为技术选型参考纳入知识库，重点关注上述关键技术点
