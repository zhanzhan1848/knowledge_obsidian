---
type: paper
created: 2026-12-08
updated: 2026-12-08
tags: [MLLM, RLHF, arxiv, benchmark, code-generation, distillation, fine-tuning, inference]
status: processed
domain: llm-nlp
agent: youmaicai
source: https://arxiv.org/abs/2612.08174
arxiv_id: 2612.08174
published: Submitted on 4 Dec 2026
---

# CoFE: Advancing Visual Document Understanding with Coarse-plus-Fine Encoding in Multimodal Large Language Models

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | CoFE: Advancing Visual Document Understanding with Coarse-plus-Fine Encoding in Multimodal Large Language Models |
| **作者** | Jiaxin Duan, Shuai Zhao, Dian Jiao, Jiabing Leng |
| **发表** | arXiv:2612.08174 (Submitted on 4 Dec 2026) |
| **主分类** | cs.CL |
| **链接** | [原文](https://arxiv.org/abs/2612.08174) |
| **PDF** | [2612.08174.pdf](https://arxiv.org/pdf/2612.08174) |
| **代码** | 未公开 |
| **学科** | Computer Vision and Pattern Recognition (cs.CV) ; Computation and Language (cs.CL) |
| **备注** | 22 pages, 15 figures, accepted by AAAI 2027 (submission ID 41488) |

---

## 核心贡献

> This paper studies visual document understanding (VDU), where a multimodal large language model (MLLM) performs reading comprehension directly on scanned documents without preceding OCR-based parsing.

1. Document understanding is a fundamental capability of large language models, supporting information retrieval ( Mathew et al.
2. 2022 ) , form analysis ( Masry et al.
3. 2022 ) , report reading ( Singh et al.
4. 2019 ) , and knowledge-intensive decision-making ( Zhang et al.

---

## 技术方案

### 核心思想

This paper studies visual document understanding (VDU), where a multimodal large language model (MLLM) performs reading comprehension directly on scanned documents without preceding OCR-based parsing. We disclose a conflict in prevalent visual encoders: \textbf{non-native-resolution encoding} compacts the visual context by sacrificing image definition, whereas \textbf{native-resolution encoding} preserves fine details but suffers context overhead. We untie this knot with CoFE, an MLLM augmentation and fine-tuning framework built upon Coarse-plus-Fine differential-resolution Encoding. Inspired by human scanning a thumbnail, thereby locating informative regions, CoFE 1) branches the visual stream with resolution-conditioned LoRA and encodes a page at native and thumbnail resolutions, 2) reduces native-resolution features through cascaded learnable-query resampling and thumbnail-gated masking, and 3) concatenates the reduced features with thumbnail features and re-encodes their positions in a reconstructed 2D coordinate space. By tuning only lightweight modules, CoFE compensates for details omitted by the thumbnail with a few abstract tokens while preserving compact input. We align the augmented visual encoder through OCR supervision scheduled by information volume and then fine-tune the LLM through resolution-differential on-policy self-distillation (RD-OPSD). The compact representation further unlocks reinforcement learning with verifiable rewards for VDU-oriented optimization. Consequently, CoFE compresses the context of Qwen3-VL by approximately $5\times$ and yields a 13\% gain over mPLUG-DocOwl2. At 8B scale, it improves the previous best scores by 0.7\% to 5.5\% across six VDU benchmarks and exceeds vanilla Qwen3-VL by 6.16 and 9.99 points on two long-text benchmarks

### 关键技术

| 技术 | 说明 |
|------|------|
| 方法要点 1 | Native-resolution encoding is especially expensive for long PDFs. |
| 方法要点 2 | For an A4 page rendered at 120 DPI, Qwen3-VL produces approximately 1,320 visual tokens after patching and spatial merging (see Figure 1 ); this cost accumulates linearly over pages. |
| 方法要点 3 | CoFE addresses this overload by combining the conditionally distilled native features of an image and its low-resolution features. |
| 方法要点 4 | Given a document page I , we render its native-resolution view I^{h}=\mathcal{R}_{r_{h}}(I) and thumbnail I^{l}=\mathcal{R}_{r_{l}}(I) , where r_{h}=120 DPI and r_{l}=40 DPI in default. |
| 方法要点 5 | A shared visual backbone encodes both views, a DRFF module extracts compact differential features, and position re-encoding constructs the final visual sequence: (I^{h},I^{l})\rightarrow(H^{h},H^{l})\rightarrow(Z^{d},Z^{l})\rightarrow\widetilde{Z}\rightarrow\mathrm{LLM}, (1) where H^{h} and H^{l} are native and thumbnail features, Z^{d} is the compact native-resolution detail representation, Z^{l} |
| 方法要点 6 | Figure 3 illustrates the complete information flow. |

---

## 公式

```math
\sim 5\times
I^{h}=R_{r_{h}}(I)
I^{l}=R_{r_{l}}(I)
r_{h}=120
r_{l}=40
(I^{h},I^{l})\rightarrow(H^{h},H^{l})\rightarrow(Z^{d},Z^{l})\rightarrowZ\rightarrowLLM,
```

---

## 实验结论

- **数据集**: 见原文
- **基线**: Qwen3-VL
- **结果**:
  - We assess the contribution of Stage-II alignment through downstream RLVR success-rate dynamics in Figure 5 .
  - Under the same training setup, our rd-opsd-warmup is compared with SFT on the same filtered data ( sft-warmup ), RD-OPSD on randomly sampled synthetic data ( rd-opsd-random ), and direct RLVR after OCR alignment ( cold-start ).
  - The cold-start model remains at a low reward and eventually collapses to zero, indicating that OCR alignment alone does not place the policy in a region from which RLVR can learn reliably.
  - All three Stage-II variants avoid this failure, but their asymptotic behavior differs.
  - Our default RD-OPSD warm-up rises rapidly and remains the strongest curve throughout most of training.
  - Replacing the objective with SFT yields a consistently lower success rate despite using the same examples, showing that supervision on static target sequences does not align the model as effectively with the prefixes encountered during RLVR.

---

## 局限性

- These contrasts indicate that low-resolution reading is a structural limitation rather than merely an optimization deficiency : SFT on a single stream cannot recover visual evidence that was lost during low-DPI rendering.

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
- **适用场景**: MLLM, benchmark
- **建议**: 作为核心方法参考纳入知识库，重点关注上述关键技术点
