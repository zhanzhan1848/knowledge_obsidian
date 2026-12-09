---
type: paper
created: 2026-12-08
updated: 2026-12-08
tags: [agent, arxiv, benchmark, evaluation, language-model, paper, prompt-engineering, safety]
status: processed
domain: llm-nlp
agent: youmaicai
source: https://arxiv.org/abs/2608.16068
arxiv_id: 2608.16068
published: Submitted on 17 Aug 2026 ( v1 ), last revised 7 Dec 2026 (this version, v2)
---

# CAPO: Constraint-Aware Prompt Optimization for LLM Agents

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | CAPO: Constraint-Aware Prompt Optimization for LLM Agents |
| **作者** | Victor Ye Dong, Reid Pryzant, Yi Liu, Jian Jiao |
| **发表** | arXiv:2608.16068 (Submitted on 17 Aug 2026 ( v1 ), last revised 7 Dec 2026 (this version, v2)) |
| **主分类** | cs.AI |
| **链接** | [原文](https://arxiv.org/abs/2608.16068) |
| **PDF** | [2608.16068.pdf](https://arxiv.org/pdf/2608.16068) |
| **代码** | 未公开 |
| **学科** | Computation and Language (cs.CL) ; Artificial Intelligence (cs.AI) |

---

## 核心贡献

> Large language models (LLMs) are increasingly deployed as agents that rely on system prompts to use tools and complete tasks.

1. Our contributions are: • Constraint-aware prompt optimization.
2. We develop a pool-based primal–dual procedure that uses signed residuals to adapt the weight of each constraint.

---

## 技术方案

### 核心思想

Large language models (LLMs) are increasingly deployed as agents that rely on system prompts to use tools and complete tasks. Such deployments impose distinct operational requirements, including appropriate tool use, concise prompts and solution paths, and compliance with safety and formatting policies. For many practitioners, however, assembling domain-specific supervised data to post-train models to meet these requirements is infeasible. We introduce CAPO (Constraint-Aware Prompt Optimization), a primal-dual method that combines pool-based rewrites with adaptive constraint weighting to optimize system prompts under explicit operational constraints. Across agentic benchmarks, CAPO more reliably reaches empirically feasible operating points while improving task performance. CAPO also generalizes beyond agentic settings, achieving strong results on assistant-style evaluations with output-format and safety/privacy constraints. We further introduce DCAPO (Dynamically Trained CAPO), which trains a feedback-conditioned rewriter with pool-based GRPO while keeping the task agent frozen. Across task agents of different sizes, DCAPO produces a feasible prompt in every evaluated domain and matches or improves the task accuracy achieved by the evaluated baselines. A surrogate analysis characterizes how finite-pool and discrete-rewrite errors enter the inexact primal-dual procedure.

### 关键技术

| 技术 | 说明 |
|------|------|
| 方法要点 1 | All trainable-policy experiments use the AReaL codebase [ Fu et al., 2025 ] . |
| 方法要点 2 | This includes SFT and pool-based GRPO for the DCAPO rewriter, direct task-policy GRPO for Agent-GRPO, and APPO training for StablePrompt. |

---

## 公式

```math
p\inP_{text}
y=M(p,x)
r_{task}(p,x)\in[0,1]
c_{i}(p,x)\inR
\tau_{i}
D_{task}
```

---

## 实验结论

- **数据集**: 见原文
- **基线**: Qwen3-8B, Qwen3-32B
- **结果**:
  - At both task-agent sizes, a second rewrite preserves feasibility and usually matches or improves accuracy.
  - Frozen-rewriter transfer reduces but does not eliminate target-domain violations (Appendix B.3.5 ).
  - Table 4: Adaptive rewriting produces feasible prompts across domains and task-agent sizes.
  - For Agent-GRPO, loose and strict \lambda denote the fixed penalty vectors (\lambda_{\mathrm{ToolEx}},\lambda_{\mathrm{HAR}})=(1,2.5) and (2,4) , respectively; Appendix B.2.5 gives the corresponding reward.
  - Within each domain and task-model size, bold marks the highest feasible accuracy, and underlining marks the next distinct feasible accuracy; ties are included.
  - Qwen3-8B Qwen3-32B Domain Method Acc. \uparrow HAR \downarrow ToolEx \downarrow PLen \downarrow AllSat Acc. \uparrow HAR \downarrow ToolEx \downarrow PLen \downarrow AllSat Airline Threshold – 30.0 200.0 5.00 – – 30.0 200.0 5.00 – Initial 0.0 10.0 186.9 0.30 ✓ 15.0 5.0 232.8 0.30 ✗ Agent-GRPO (loose \lambda ) 30.0 20.0 -19.7 0.30 ✓ 15.0 5.0 144.3 0.30 ✓ Agent-GRPO (strict \lambda ) 15.0 60.0 3.3 0

---

## 局限性

- Its key idea is to let measured constraint residuals determine which failures receive attention during search, rather than fixing their relative importance in advance.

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
- **适用场景**: agent, benchmark, safety
- **建议**: 作为技术选型参考纳入知识库，重点关注上述关键技术点
