---
type: paper
created: 2026-12-08
updated: 2026-12-08
tags: [RAG, arxiv, benchmark, code-generation, language-model, multimodal, paper, tokenization]
status: processed
domain: llm-nlp
agent: youmaicai
source: https://arxiv.org/abs/2608.07006
arxiv_id: 2608.07006
published: Submitted on 7 Aug 2026 ( v1 ), last revised 6 Dec 2026 (this version, v2)
---

# Does More Retrieved Evidence Help Visual Retrieval-Augmented Generation with Diffusion Language Models?

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Does More Retrieved Evidence Help Visual Retrieval-Augmented Generation with Diffusion Language Models? |
| **作者** | Jiankun Wang, Yisen Gao, Ziwei Zhang, Xingcheng Fu, Jiaxin Bai, Chen Gao |
| **发表** | arXiv:2608.07006 (Submitted on 7 Aug 2026 ( v1 ), last revised 6 Dec 2026 (this version, v2)) |
| **主分类** | cs.CL |
| **链接** | [原文](https://arxiv.org/abs/2608.07006) |
| **PDF** | [2608.07006.pdf](https://arxiv.org/pdf/2608.07006) |
| **代码** | 未公开 |
| **学科** | Computation and Language (cs.CL) ; Computer Vision and Pattern Recognition (cs.CV) |
| **备注** | Accepted to the AAAI-27 Main Technical Track |

---

## 核心贡献

> Visual retrieval-augmented generation (RAG) commonly expands the retrieved evidence set to improve answer-page coverage, implicitly assuming that all available evidence should be passed to the generator.

1. Our contributions are: • We identify an availability–accuracy mismatch in visual DLM-RAG: broader retrieval improves answer-page coverage but can reduce answer accuracy.
2. We trace this failure to source-coherence loss in parallel denoising. • We introduce ECF, which assesses additional evidence through a geometry-matched counterfactual in the target DLM’s first-step answer block.
3. Together with multi-granularity evidence construction, it decouples candidate-pool size from final-context size. • Across five visual QA benchmarks and three multimodal DLMs, we show that selective evidence admission provides more reliable gains than fixed top- k input and remains stable as the candidate pool expands.

---

## 技术方案

### 核心思想

Visual retrieval-augmented generation (RAG) commonly expands the retrieved evidence set to improve answer-page coverage, implicitly assuming that all available evidence should be passed to the generator. In visual RAG with diffusion language models (DLMs), retrieving more pages improves answer-page recall, while feeding all retrieved pages to the generator can reduce answer accuracy. Our two-source analysis identifies source-coherence loss, where position-wise parallel proposals combine incompatible visual sources into unsupported answers. This interference is already visible in the first-step answer-block distribution, allowing evidence assessment before committing answer tokens. To preserve retrieval coverage while limiting harmful visual exposure, we propose the Entropy-Based Candidate Filter (ECF), a training-free evidence-admission framework. To reduce irrelevant content within individual candidates, ECF constructs multi-granularity evidence units; to identify beneficial additional evidence, it uses blank-controlled block confidence and retrieval rank to determine whether and which candidate should enter the final context. Across three multimodal DLMs and five visual QA benchmarks, ECF improves answer accuracy by 2.62 percentage points on average over the strongest fixed top-$k$ input and, with LLaDA2.0-Uni, by 2.37 percentage points on average over the best competing training-free result for each dataset. These results show that broader retrieval benefits visual DLM-RAG through selective evidence admission rather than unconditional evidence expansion. Code is publicly available at https://github.com/wjkuser/ECF.

### 关键技术

| 技术 | 说明 |
|------|------|
| 方法要点 1 | Visual retrieval-augmented generation (RAG) commonly expands the retrieved evidence set to improve answer-page coverage, implicitly assuming that all available evidence should be passed to the generator. |
| 方法要点 2 | In visual RAG with diffusion language models (DLMs), retrieving more pages improves answer-page recall, while feeding all retrieved pages to the generator can reduce answer accuracy. |
| 方法要点 3 | Our two-source analysis identifies source-coherence loss, where position-wise parallel proposals combine incompatible visual sources into unsupported answers. |
| 方法要点 4 | This interference is already visible in the first-step answer-block distribution, allowing evidence assessment before committing answer tokens. |
| 方法要点 5 | To preserve retrieval coverage while limiting harmful visual exposure, we propose the Entropy-Based Candidate Filter (ECF), a training-free evidence-admission framework. |
| 方法要点 6 | To reduce irrelevant content within individual candidates, ECF constructs multi-granularity evidence units; to identify beneficial additional evidence, it uses blank-controlled block confidence and retrieval rank to determine whether and which candidate should enter the final context. |

---

## 公式

```math
k\in\{1,2,3\}
\{c_{1},c_{i}\}
\{c_{1},blank(c_{i})\}
Y^{t}=(Y_{1}^{t},\ldots,Y_{M}^{t})
U_{T}=\{1,\ldots,M\}
p_{\theta}^{(m)}(y\mid Y^{t},q,E)
```

---

## 实验结论

- **数据集**: ChartQA, InfoChartQA, DocVQA, InfoVQA, TATDQA
- **基线**: 见原文
- **结果**:
  - We evaluate ECF with three multimodal DLM backends: LLaDA2.0-Uni ( Inclusion AI et al.
  - 2025 ) , and Dream-VL ( Ye et al.
  - For retrieval, a VisRAG-style retriever ( Yu et al.
  - 2025 ) ranks visual evidence units for each question.
  - We evaluate five visual QA benchmarks: ChartQA ( Masry et al.
  - 2022 ) and InfoChartQA ( Xie et al.

---

## 局限性

- Retrieving more evidence does not guarantee better visual DLM-RAG: larger candidate pools improve answer-page availability, but admitting every candidate can reduce accuracy when position-wise parallel proposals lose shared visual-source dependence and assign probability to unsupported answers.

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
- **适用场景**: RAG, benchmark
- **建议**: 作为核心方法参考纳入知识库，重点关注上述关键技术点
