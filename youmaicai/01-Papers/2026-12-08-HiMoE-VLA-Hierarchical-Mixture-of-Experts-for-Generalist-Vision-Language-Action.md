---
type: paper
created: 2026-12-08
updated: 2026-12-08
tags: [MoE, RAG, VLM, arxiv, code-generation, paper]
status: processed
domain: llm-nlp
agent: youmaicai
source: https://arxiv.org/abs/2512.05693
arxiv_id: 2512.05693
published: Submitted on 5 Dec 2025 ( v1 ), last revised 5 Dec 2026 (this version, v3)
---

# HiMoE-VLA: Hierarchical Mixture-of-Experts for Generalist Vision-Language-Action Policies

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | HiMoE-VLA: Hierarchical Mixture-of-Experts for Generalist Vision-Language-Action Policies |
| **作者** | Zhiying Du, Bei Liu, Yaobo Liang, Yichao Shen, Haidong Cao, Xiangyu Zheng, Zhiyuan Feng, Zuxuan Wu, Jiaolong Yang, Yu-Gang Jiang |
| **发表** | arXiv:2512.05693 (Submitted on 5 Dec 2025 ( v1 ), last revised 5 Dec 2026 (this version, v3)) |
| **主分类** | cs.AI |
| **链接** | [原文](https://arxiv.org/abs/2512.05693) |
| **PDF** | [2512.05693.pdf](https://arxiv.org/pdf/2512.05693) |
| **代码** | 未公开 |
| **学科** | Robotics (cs.RO) ; Artificial Intelligence (cs.AI) |

---

## 核心贡献

> Generalist vision--language--action (VLA) policies are typically trained on heterogeneous mixtures of robot demonstrations spanning diverse embodiments, action spaces, and observation configurations.

1. In this paper, we introduce HiMoE-VLA, a vision–language–action (VLA) framework grounded in a Hierarchical Mixture-of-Experts (HiMoE) architecture, designed to enable robust knowledge transfer across diverse robotic datasets.
2. To address this challenge, we propose a hierarchical expert structure composed of three complementary components.
3. To further enhance this hierarchical abstraction process, we introduce two targeted regularizations.
4. Our contributions are summarized as follows: • We propose a new Vision–Language–Action framework targeted at handling diverse robotic data with heterogeneity - ranging from action and state spaces to embodiments and sensor configurations - into shared knowledge representations, thus facilitating effective cross-domain transfer. • We introduce a hierarchical Mixture-of-Expert architecture with an Action-Space MoE (AS-MoE) and a Heterogeneity-Balancing MoE (HB-MoE), supported by targeted regularizations.

---

## 技术方案

### 核心思想

Generalist vision--language--action (VLA) policies are typically trained on heterogeneous mixtures of robot demonstrations spanning diverse embodiments, action spaces, and observation configurations. Modeling such heterogeneity with a shared dense action module can induce negative transfer, particularly when action spaces or visual observations differ across data sources. We address this issue with HiMoE-VLA, a VLA framework built around a Hierarchical Mixture-of-Experts (HiMoE) action module. HiMoE uses Action-Space MoE layers at the input/output boundaries to specialize computation for distinct action spaces, Heterogeneity-Balancing MoE layers in neighboring layers to provide balanced capacity for residual variation in observations, scenes, and embodiments, and dense Transformer blocks in the middle to integrate shared representations. Two auxiliary objectives further guide this hierarchy: a contrastive Action-Space Regularization objective for boundary specialization and a load-balancing objective for stable expert utilization. HiMoE-VLA reaches 3.98 on CALVIN, 98.0\% on LIBERO, and 75.0\% and 63.7\% average success on real xArm7 and ALOHA tasks; under controlled heterogeneous co-training, it turns the negative transfer observed in strong baselines into positive transfer. The code and models are publicly available at https://github.com/ZhiyingDu/HiMoE-VLA.

### 关键技术

| 技术 | 说明 |
|------|------|
| 方法要点 1 | Figure 2: Detailed structure of the Hierarchical Mixture-of-Experts (HiMoE). |
| 方法要点 2 | The architecture follows a layered hierarchy: AS-MoE modules at the boundaries specialize in action-space variations, adjacent HB-MoE modules address broader heterogeneity, and the central Transformer blocks serve as shared layers for cross-domain knowledge integration. |

---

## 公式

```math
A_{t}=[a_{t},a_{t+1},\ldots,a_{t+H-1}]
\pi:(l,q_{t},o_{t})\mapsto A_{t},
o_{t}=[I^{1}_{t},\ldots,I^{n}_{t}]
I^{i}_{t}
L=L_{flow}+\lambda_{AS}\,L_{AS}+\lambda_{HB}\,L_{HB},
\lambda_{AS}
```

---

## 实验结论

- **数据集**: 见原文
- **基线**: 见原文
- **结果**:
  - We perform a set of experiments and ablations on the CALVIN benchmark to analyze the contributions of different components in HiMoE-VLA and assess its ability to handle heterogeneous data.
  - Effect of Initialization and Pretraining.
  - Table 6 (a) compares models fine-tuned on CALVIN-D with different initialization strategies.
  - Removing MoE re-initialization during fine-tuning ( w/o init ) slightly degrades performance compared to the full model, while training from scratch without pretrained weights ( w/o pretrain ) leads to a more notable drop.
  - These results highlight the importance of leveraging pretrained representations and carefully initialized experts for effective adaptation in data-scarce regimes.
  - Table 7: Evaluation of heterogeneous action co-training from scratch on CALVIN.

---

## 局限性

- This design introduces two practical limitations.
- Adaptively filtering or weighing VLM features could further improve the system, and exploring such mechanisms is an important direction for future work.
- Another limitation concerns data and model scale.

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
- **适用场景**: RAG, VLM
- **建议**: 作为技术选型参考纳入知识库，重点关注上述关键技术点
