---
type: paper
created: 2026-12-08
updated: 2026-12-08
tags: [MLLM, RAG, agent, alignment, arxiv, benchmark, code-generation, interpretability]
status: processed
domain: llm-nlp
agent: youmaicai
source: https://arxiv.org/abs/2612.09463
arxiv_id: 2612.09463
published: Submitted on 6 Dec 2026
---

# NativeTouch: Native Tactile Alignment with the MLLM Hierarchical Perceptual Interface

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | NativeTouch: Native Tactile Alignment with the MLLM Hierarchical Perceptual Interface |
| **作者** | Yang Liu, Haiwei Dong, Abdulmotaleb El Saddik |
| **发表** | arXiv:2612.09463 (Submitted on 6 Dec 2026) |
| **主分类** | cs.AI |
| **链接** | [原文](https://arxiv.org/abs/2612.09463) |
| **PDF** | [2612.09463.pdf](https://arxiv.org/pdf/2612.09463) |
| **代码** | 未公开 |
| **学科** | Computer Vision and Pattern Recognition (cs.CV) ; Artificial Intelligence (cs.AI); Multimedia (cs.MM); Robotics (cs.RO) |
| **备注** | 22 pages, 7 figures, NeurIPS Workshop |

---

## 核心贡献

> Foundation models are moving from interpreting observations toward supporting embodied interaction, making physical understanding an increasingly important capability.

1. To address this gap, we introduce NativeTouch , which jointly adapts tactile representations and their delivery to the MLLM.
2. This work makes two contributions.
3. We introduce a method that adapts tactile features to the perceptual hierarchy of an MLLM.

---

## 技术方案

### 核心思想

Foundation models are moving from interpreting observations toward supporting embodied interaction, making physical understanding an increasingly important capability. In this setting, tactile sensing provides physical agents with direct evidence of how objects respond to contact. Existing tactile language models typically align tactile features with an external vision and language space before passing them to a text LLM through a prefix or adapter. However, this endpoint design does not match the hierarchical perceptual interface now shipped by multimodal LLMs (MLLMs) built on DeepStack, including the Qwen3-VL family and Cosmos~3, which condition language generation jointly on final visual tokens and intermediate readouts. To address this gap, we introduce NativeTouch, which co-designs tactile alignment with the downstream interface of such an MLLM. It aligns a tactile encoder with the intermediate and final visual readouts consumed by the MLLM, then delivers tactile features through dedicated native tokens and DeepStack without another large projector. On a tactile understanding benchmark with examples from HCT and SSVTP, the NativeTouch-Nano and NativeTouch-Super versions achieve relative gains over TVL of 65.12% and 62.15% in CKA, 5.59% and 6.23% in tactile-vision Top 1 retrieval, and 9.21% and 6.93% in judge score.

### 关键技术

| 技术 | 说明 |
|------|------|
| 方法要点 1 | NativeTouch replaces the conventional tactile adapter with a native perceptual interface and trains the tactile path to use this interface. |
| 方法要点 2 | Figure 2 (a) shows how the interface works. |
| 方法要点 3 | Instead of compressing a tactile frame into a single projected prefix token, NativeTouch places a dedicated tactile sequence directly in reserved prompt positions. |
| 方法要点 4 | Panels (b) to (d) show how the sequence is learned. |
| 方法要点 5 | Hierarchical alignment brings tactile representations into the MLLM’s native visual space. |
| 方法要点 6 | Interface pretraining enables the sequence to condition the frozen language model. |

---

## 公式

```math
R^{v}_{o}(x^{v})\inR^{N\times d}
R^{v}_{\ell}(x^{v})
R^{t}_{o}(x^{t})\inR^{N\times d}
\langle|haptic\_start|\rangle,\underbrace{\langle|haptic\_pad|\rangle,\ldots,\langle|haptic\_pad|\rangle}_{N\ positions},\langle|haptic\_end|\rangle.
R^{t}_{o}(x^{t})
224\times 224
```

---

## 实验结论

- **数据集**: 见原文
- **基线**: Qwen3-VL
- **结果**:
  - Table 1: Tactile encoder alignment evaluation.
  - We compare released tactile encoders with controlled CLIP and native alignment variants.
  - Tactile–text uses a matched median threshold within each evaluation space (Appendix A ), while tactile–vision uses exact paired retrieval.
  - Bold and underlined values mark the best and second-best tactile results within each group.
  - Tactile encoder Alignment target Supervision Evaluation space Tactile–Text Tactile–Vision Vision–Text Top-1 Top-5 Top-1 Top-5 CKA Top-1 Top-5 TVL ( Fu et al., 2024 ) CLIP-L/14 Output CLIP-L/14 66.92 90.17 77.86 94.28 0.539 60.32 92.66 UniTouch ( Yang et al., 2024 ) ImageBind Output ImageBind 54.35 88.43 0.37 1.00 0.356 60.45 93.53 AnyTouch ( Feng et al., 2025 ) CLIP-L/14 Output CLIP-L/14 58.46 91.
  - First, hierarchical alignment should make tactile features compatible with the representations used by the MLLM.

---

## 局限性

- On the other side, The tactile benchmark also has limitations in its released training and evaluation splits.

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
- **适用场景**: MLLM, RAG, agent, benchmark
- **建议**: 作为技术选型参考纳入知识库，重点关注上述关键技术点
