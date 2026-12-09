---
type: paper
created: 2026-12-08
updated: 2026-12-08
tags: [RAG, arxiv, attention, benchmark, compression, inference, language-model, paper]
status: processed
domain: llm-nlp
agent: youmaicai
source: https://arxiv.org/abs/2612.10261
arxiv_id: 2612.10261
published: Submitted on 7 Dec 2026
---

# Every Token Counts: Mass-Preserving Visual Token Compression for Video LLMs

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Every Token Counts: Mass-Preserving Visual Token Compression for Video LLMs |
| **作者** | Huacong Tang, Fang Sun, Zhou Ziheng, Ying Nian Wu, Demetri Terzopoulos, Yizhou Sun, Hao Ji |
| **发表** | arXiv:2612.10261 (Submitted on 7 Dec 2026) |
| **主分类** | cs.LG |
| **链接** | [原文](https://arxiv.org/abs/2612.10261) |
| **PDF** | [2612.10261.pdf](https://arxiv.org/pdf/2612.10261) |
| **代码** | 未公开 |
| **学科** | Computer Vision and Pattern Recognition (cs.CV) ; Machine Learning (cs.LG) |
| **备注** | 27 pages, 9 figures, 5 tables. Project page: this https URL |

---

## 核心贡献

> Video large language models (Video-LLMs) turn every sampled frame into hundreds of visual tokens, which the language model must prefill before it answers, with an attention cost that grows quadratically with their number.

1. Building on this identity, we propose MassVID, a training-free compressor that treats compression as vector quantization of the visual tokens rather than selection of a subset.
2. Our contributions are as follows: • We observe that most training-free compressors lose the multiplicity of the tokens they replace, and we formulate compression as quantization with mass preservation: grouping tokens in key/value space and delivering each group with its size approximates the original attention. • We propose MassVID, which groups tokens in the first-layer key/value space of the language model, allocates the budget across frames by leveling marginal quantization cost (CBA), and carries group sizes and a second-order correction into the attention of the language model (MPD). • Experiments on four video benchmarks and two backbones show that MassVID surpasses prior training-free compressors in average score at every retention ratio.

---

## 技术方案

### 核心思想

Video large language models (Video-LLMs) turn every sampled frame into hundreds of visual tokens, which the language model must prefill before it answers, with an attention cost that grows quadratically with their number. Training-free token compression reduces them to a fixed budget without touching any model weight. Existing methods differ mainly in how they choose the tokens that represent the rest, yet every delivered token still counts as one token in attention, so the language model cannot tell how much of the video each one stands for. We start from a simple identity: $m$ tokens that share a key and value are attended exactly as one of them with its attention score raised by $\log m$, for any query, including question tokens the compressor never sees. On this identity we build MassVID, a training-free compressor in which every visual token is counted. MassVID measures distances in the first-layer key/value space of the language model and splits the budget across frames with Curve-based Budget Allocation (CBA). It quantizes each frame into groups, each delivered as one token at its centroid, and Mass-Preserving Delivery (MPD) adds the log of each group's size to its attention scores. Experiments with Qwen2.5-VL-7B and Qwen3-VL-8B on four video benchmarks show that MassVID achieves the best average score at every retention ratio from 10% to 25%. With only 10% of the visual tokens, MassVID preserves 97.6% and 97.5% of the vanilla model's performance on Qwen2.5-VL-7B and Qwen3-VL-8B, respectively.

### 关键技术

| 技术 | 说明 |
|------|------|
| 方法要点 1 | This section derives the method in one chain, from the space in which the first decoder layer reads visual tokens to the attention bias a delivered token carries. |
| 方法要点 2 | 1 , 4 , 5 , 6 and 7 and imports four short statements from Appendix B : Lemmas 11 , 10 , 12 and 13 ; it also refers to Theorem 2 , whose constant it uses, and to Theorem 3 , whose bound it restates. |
| 方法要点 3 | All statements are made under the following standing assumptions. |
| 方法要点 4 | A query q scores a token with key k by e^{q\cdot k} , as in Eq. |
| 方法要点 5 | 3 , with 1/\sqrt{d_{h}} absorbed into the query. |
| 方法要点 6 | The rotary rotation of queries and keys is left out; equivalently, all tokens that are compared sit at one position . |

---

## 公式

```math
R\in\{25\%,20\%,15\%,10\%\}
B=\sum_{t}b_{t}\ll N
\beta_{j}=\log m_{j}+1{2}\lVert L_{j}^{\top}q\rVert^{2}
X_{t}=\bigl(x_{t,1},\dots,x_{t,N_{f}}\bigr)\inR^{N_{f}\times D},
N=L\,N_{f}
\theta_{t}
```

---

## 实验结论

- **数据集**: 见原文
- **基线**: Qwen2.5-VL-7B, Qwen3-VL-8B
- **结果**:
  - The additional ablations use the backbone, frame count and benchmark of Sec.
  - 4.3 at the four retention ratios of Tab.
  - 1 ; the visualization of delivered groups uses R=12.5\% .
  - Figure 5 : Per-video comparison at all retention ratios.
  - One point per video on 102 Video-MME videos, with the full method on the vertical axis and one replacement on the horizontal axis; a point below the dashed diagonal is a video in which the full method has the lower value, and each panel gives the share and the number of such videos.
  - Relative first-layer read error against (a) groups formed in the projector output space, (b) an equal split of the budget across frames, (d) no attention bias and (e) the bias \log m without the second-order term.

---

## 局限性

- Four limitations bound these claims.
- First, on EgoSchema with Qwen2.5-VL the accuracy does not grow monotonically with the budget: it peaks at R=15\% on both the subset and the full set, and at R=10\% the subset falls by 7.5 points while the full set falls by 1.0.
- Characterizing this non-monotonicity is future work.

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
