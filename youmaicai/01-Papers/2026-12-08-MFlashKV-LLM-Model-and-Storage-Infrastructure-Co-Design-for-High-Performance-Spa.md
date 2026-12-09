---
type: paper
created: 2026-12-08
updated: 2026-12-08
tags: [RAG, agent, arxiv, attention, compression, inference, long-context, paper]
status: processed
domain: llm-nlp
agent: youmaicai
source: https://arxiv.org/abs/2612.09588
arxiv_id: 2612.09588
published: Submitted on 6 Dec 2026
---

# MFlashKV: LLM Model and Storage Infrastructure Co-Design for High-Performance Sparse Attention Serving

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | MFlashKV: LLM Model and Storage Infrastructure Co-Design for High-Performance Sparse Attention Serving |
| **作者** | Weiqi Xu, Weiwei Chen, Xunhao Lai, Linxuan Li, Jize Guo, Simin Xiong, Yusen Zhang, Jiaqi Zhuang, Jie Zhang, Shengwen Liang, Junbin Ruan, Yanxi Wu et al. |
| **发表** | arXiv:2612.09588 (Submitted on 6 Dec 2026) |
| **主分类** | cs.AI |
| **链接** | [原文](https://arxiv.org/abs/2612.09588) |
| **PDF** | [2612.09588.pdf](https://arxiv.org/pdf/2612.09588) |
| **代码** | 未公开 |
| **学科** | Distributed, Parallel, and Cluster Computing (cs.DC) ; Artificial Intelligence (cs.AI) |
| **备注** | 35 pages, 18 figures, 6 tables |

---

## 核心贡献

> Sparse attention makes long-context LLM inference tractable, yet multi-turn agent workflows still accumulate massive KV histories across tool calls and reasoning turns.

1. Recently, large language models (LLMs) are moving beyond single-turn question answering to multi-turn agentic workflows ( Li et al., 2025b ; Guan et al., 2025 ; Jimenez et al., 2024 ) .
2. An agent repeatedly reasons, invokes tools, and incorporates their outputs into its context through append prefill.
3. Over many rounds, a single session accumulates hundreds of thousands of tokens, imposing tremendous computation and storage burdens.
4. To alleviate the O(L^{2}) cost of full attention over a sequence of length L , several long-context models have adopted block sparse attention ( Yuan et al., 2025 ; Lu et al., 2025 ; Lai and others, 2026 ) .

---

## 技术方案

### 核心思想

Sparse attention makes long-context LLM inference tractable, yet multi-turn agent workflows still accumulate massive KV histories across tool calls and reasoning turns. With relevant blocks shifting dynamically across steps, retaining the full KV state remains essential, quickly exhausting GPU HBM and costly host DRAM. Offloading cold KV to a disaggregated SSD pool offers scalable, low-cost capacity, but incurs long cross-node read latency. As existing sparse-attention offloading systems treat the model as a black box, they lose the opportunity to hide this latency behind inference computation. We present MFlashKV, a model-storage co-design for serving sparse attention from an HBM-SSD hierarchy, saving the cost of additional host DRAM. Its key insight is to make KV selection timing a model design choice. Specifically, a trained 2-layer lookahead produces the actual selections that attention consumes, eliminating prediction-induced corrections and creating separate windows for selection and fetching. Learned index compression and a shared, page-aligned KV representation reduce the work within these windows: the index stays in HBM, and each missing KV block requires one 4 KiB SSD read. To bound misses per window, a cache planner shares one exact-LRU HBM pool per GPU across layers and requests and warms it from prefill selections. A GPU-driven transport then batches asynchronous accesses for the remaining misses to local and remote SSDs without per-I/O CPU work at either endpoint. We apply MFlashKV to the 3T-parameter-class production model MiniMax-M4. MFlashKV preserves model accuracy and achieves HBM-level throughput while storing KV on SSDs. Compared with Janus, the state-of-the-art speculative prefetching system, MFlashKV delivers $1.5\text{--}1.8\times$ the output thr

### 关键技术

| 技术 | 说明 |
|------|------|
| 方法要点 1 | Sparse attention makes long-context LLM inference tractable, yet multi-turn agent workflows still accumulate massive KV histories across tool calls and reasoning turns. |
| 方法要点 2 | With relevant blocks shifting dynamically across steps, retaining the full KV state remains essential, quickly exhausting GPU HBM and costly host DRAM. |
| 方法要点 3 | Offloading cold KV to a disaggregated SSD pool offers scalable, low-cost capacity, but incurs long cross-node read latency. |
| 方法要点 4 | As existing sparse-attention offloading systems treat the model as a black box, they lose the opportunity to hide this latency behind inference computation. |
| 方法要点 5 | We present MFlashKV, a model-storage co-design for serving sparse attention from an HBM-SSD hierarchy, saving the cost of additional host DRAM. |
| 方法要点 6 | Its key insight is to make KV selection timing a model design choice. |

---

## 公式

```math
1.8\times
2.1\times
\ell\geq 2
A_{\ell}
A_{\ell}=T^{MoE}_{\ell-2}+T^{layer}_{\ell-1},
T^{MoE}_{\ell-2}
```

---

## 实验结论

- **数据集**: 见原文
- **基线**: 见原文
- **结果**:
  - We raise the number of concurrent sessions until the KV of running requests outgrows each tier in turn: at 768 sessions it fits in HBM, at 1,152 it exceeds HBM and fills host DRAM, and beyond that only SSD can hold it.
  - Figure 13 reports end-to-end metrics at each session count.
  - Table 3 condenses them into the highest throughput each system sustains under a TPOT target: at a 25 ms median TPOT, MFlashKV achieves 1.25\times , 1.39\times , and 1.39\times the highest qualifying throughput of MFlashKV (DRAM), HiCache, and all-HBM, respectively, while Janus meets the target at no load.
  - Table 3: Highest measured output throughput (K tokens/s) under a median-TPOT target, and what bounds it.
  - MFlashKV is bounded only by the largest load we ran.
  - System \leq 20 ms \leq 25 ms Bounded by All-HBM 38.8 38.8 HBM capacity HiCache 38.5 38.6 Step time MFlashKV (DRAM) 42.9 42.9 DRAM capacity Janus – – Read stalls MFlashKV 47.6 53.8 – While KV fits in HBM, offloading costs little.

---

## 局限性

- Figure 18: SSD attachment in an eight-GPU server.
- (a) Host-attached SSDs and GPUs occupy separate PCIe branches.
- (b) The proposed layout connects SSDs to the paired NIC’s PCIe switch.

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
- **适用场景**: RAG, agent
- **建议**: 作为技术选型参考纳入知识库，重点关注上述关键技术点
