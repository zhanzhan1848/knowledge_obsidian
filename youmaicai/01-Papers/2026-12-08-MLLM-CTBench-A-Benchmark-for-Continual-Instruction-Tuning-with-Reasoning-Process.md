---
type: paper
created: 2026-12-08
updated: 2026-12-08
tags: [CoT, MLLM, arxiv, benchmark, evaluation, fine-tuning, instruction-tuning, language-model]
status: processed
domain: llm-nlp
agent: youmaicai
source: https://arxiv.org/abs/2508.08275
arxiv_id: 2508.08275
published: Submitted on 31 Jul 2025 ( v1 ), last revised 7 Dec 2026 (this version, v4)
---

# MLLM-CTBench: A Benchmark for Continual Instruction Tuning with Reasoning Process Diagnosis

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | MLLM-CTBench: A Benchmark for Continual Instruction Tuning with Reasoning Process Diagnosis |
| **作者** | Haiyun Guo, Zhiyan Hou, Yandu Sun, Jinghan He, Yu Chen, Yuzhe Zhou, Yuheng Jia, Jinqiao Wang, Tat-Seng Chua |
| **发表** | arXiv:2508.08275 (Submitted on 31 Jul 2025 ( v1 ), last revised 7 Dec 2026 (this version, v4)) |
| **主分类** | cs.AI |
| **链接** | [原文](https://arxiv.org/abs/2508.08275) |
| **PDF** | [2508.08275.pdf](https://arxiv.org/pdf/2508.08275) |
| **代码** | 未公开 |
| **学科** | Computation and Language (cs.CL) ; Artificial Intelligence (cs.AI) |
| **备注** | comment accepted by TMM |

---

## 核心贡献

> Continual instruction tuning(CIT) during the post-training phase is crucial for adapting multimodal large language models (MLLMs) to evolving real-world demands.

1. To catalyze research progress in continual instruction tuning for MLLMs, we present MLLM-CTBench—a comprehensive benchmark designed to address the key limitations above.
2. We propose a two-tiered assessment framework: macro-level metrics (final answer accuracy) and micro-level reasoning analysis encompassing visual grounding fidelity (for VQA tasks), logical coherence, and domain knowledge retention ( Tan et al.
3. We benchmark eight mainstream continual learning algorithms across four methodological categories: regularization-based ( Aich 2021 ; Zheng et al.

---

## 技术方案

### 核心思想

Continual instruction tuning(CIT) during the post-training phase is crucial for adapting multimodal large language models (MLLMs) to evolving real-world demands. However, the progress is hampered by the lack of benchmarks with rigorous, protocol-consistent evaluation. To bridge this gap, we introduce MLLM-CTBench, a comprehensive benchmark for CIT of MLLMs, covering seven challenging tasks across six diverse domains. MLLM-CTBench makes three key contributions. First, we establish a multidimensional evaluation framework that jointly assesses final-answer accuracy and process-level reasoning quality, where Chain-of-Thought (CoT) traces serve as an observable signal to diagnose catastrophic forgetting beyond answer-only evaluation. Second, we conduct a large-scale evaluation of continual learning methods by systematically assessing eight representative algorithms from four major families under a unified protocol across task orders, providing actionable insights for algorithm design. Third, we expand the scope from Supervised Fine-Tuning (SFT) to Reinforcement Fine-Tuning (RFT) in CIT. By investigating GRPO, an on-policy RL algorithm that stabilizes updates through explicit KL-divergence control to a prior policy, we aim to analyze how this mechanism affects cross-task knowledge retention. Our experiments yield several findings:(1) Process-level reasoning quality is often more resilient to catastrophic forgetting than final-answer accuracy, and forgetting is primarily driven by degradation in domain knowledge. (2) Model capability is critical factor influencing continual learning outcomes, with stronger baseline models exhibiting greater resistance to catastrophic forgetting. (3) On-policy RFT (GRPO), with its inherent KL control, achieves more stable cross-task retention t

### 关键技术

| 技术 | 说明 |
|------|------|
| 方法要点 1 | Continual instruction tuning(CIT) during the post-training phase is crucial for adapting multimodal large language models (MLLMs) to evolving real-world demands. |
| 方法要点 2 | However, the progress is hampered by the lack of benchmarks with rigorous, protocol-consistent evaluation. |
| 方法要点 3 | To bridge this gap, we introduce MLLM-CTBench, a comprehensive benchmark for CIT of MLLMs, covering seven challenging tasks across six diverse domains. |
| 方法要点 4 | MLLM-CTBench makes three key contributions. |
| 方法要点 5 | First, we establish a multidimensional evaluation framework that jointly assesses final-answer accuracy and process-level reasoning quality, where Chain-of-Thought (CoT) traces serve as an observable signal to diagnose catastrophic forgetting beyond answer-only evaluation. |
| 方法要点 6 | Second, we conduct a large-scale evaluation of continual learning methods by systematically assessing eight representative algorithms from four major families under a unified protocol across task orders, providing actionable insights for algorithm design. |

---

## 公式

```math
\geq 80\%
\rightarrow
\{T_{1},\dots,T_{S}\}
\{D_{1},\dots,D_{S}\}
f_{\theta}
L_{T_{i}}=1{N_{i}}\sum_{j=1}^{N_{i}}\ell(f_{\theta}(X_{i,j}^{img},X_{i,j}^{ins}),X_{i,j}^{ans}),
```

---

## 实验结论

- **数据集**: MLLM-CTBench
- **基线**: Qwen2.5-VL, LLaVA-1.5
- **结果**:
  - In the main paper, we compared the CoT reasoning analysis of Qwen2.5-VL and LLaVA-1.5 under two task orders (Order-A and Order-B) on MLLM-CTBench .
  - Here, we extend this analysis to include the performance of different continual learning methods under the same two task orders.
  - The detailed results are provided in Tables 10 and 11 , corresponding to LLaVA-1.5 and Qwen2.5-VL , respectively.
  - Table 10: Chain-of-Thought reasoning analysis of LLaVA-1.5 on MLLM-CTBench under two task orders (A and B) across different continual‐learning methods.
  - Method Order Math QA Arts VQA Math VQA Economics QA Medicine VQA OCR VQA Science VQA AP BWT ER Order-A 87.45 64.64 61.24 81.45 63.78 56.92 75.69 70.17 – 88.09( \uparrow 0.64) 63.99( \downarrow 0.65) 61.43( \uparrow 0.19) 81.39( \downarrow 0.06) 62.74( \downarrow 1.04) 56.67( \downarrow 0.25) 75.69 70.00 -0.17 Order-B 89.45 64.12 60.44 81.74 63.57 56.05 78.21 70.51 – 89.45 63.99( \downarrow 0.13) 6
  - Method Order Math QA Arts VQA Math VQA Economics QA Medicine VQA OCR VQA Science VQA AP BWT ER Order-A 93.18 65.45 69.04 79.81 63.23 68.69 81.16 74.37 – 90.19( \downarrow 2.99) 59.77( \downarrow 5.68) 65.08( \downarrow 3.96) 80.62( \uparrow 0.81) 63.54( \uparrow 0.31) 67.02( \downarrow 1.67) 81.16 72.48 -1.88 Order-B 92.68 63.45 68.87 83.95 64.37 72.53 80.80 75.24 – 92.68 57.17( \downarrow 6.28) 6

---

## 局限性

- We present MLLM-CTBench , a benchmark for evaluating continual instruction tuning in MLLMs.
- It features: (i) a two-tiered evaluation combining answer accuracy and CoT-level diagnostics; (ii); and (iii) comprehensive comparisons of eight continual learning methods and the GRPO reinforcement learning paradigm.
- Experiments on LLaVA-1.5 and Qwen2.5-VL reveal: (1) stronger general-purpose capabilities correlate with lower forgetting; (2) reasoning degrades slower than answers, supporting a hierarchical forgetting view; and (3) method effectiveness varies by model capacity.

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
- **适用场景**: MLLM, benchmark
- **建议**: 作为技术选型参考纳入知识库，重点关注上述关键技术点
