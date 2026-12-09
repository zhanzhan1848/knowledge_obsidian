---
type: paper
created: 2026-12-09
updated: 2026-12-09
tags: [paper, 设计生成, 生成模型, 多模态先验, 残差建模]
status: processed
domain: geometry
agent: wawaicai
source: https://arxiv.org/abs/2612.10989
---

# Prior-informed Design: Text-to-Design Generation with Multimodal Priors

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Prior-informed Design: Text-to-Design Generation with Multimodal Priors |
| **作者** | Yang, Shirong, Cao, Ying |
| **发表** | arXiv:2612.10989v1 2026/12/07 |
| **分类** | Graphics (cs.GR); Computer Vision and Pattern Recognition (cs.CV); Machine Learning (cs.LG) |
| **链接** | [原文](https://arxiv.org/abs/2612.10989) · [PDF](https://arxiv.org/pdf/2612.10989) |
| **备注** | - |

---

## 核心贡献

> **数据高效**的图形设计生成框架：利用两个**冻结**预训练模型（LLM + 文生图）提供的现成设计知识，只训练**设计潜空间中的残差**生成器 —— 无需从零学习全部设计知识。

---

## 摘要

Graphic design generation from text has recently achieved remarkable progress, with various generative models being developed to synthesize visually appealing and editable designs. Existing models rely heavily on design data during training to acquire all the knowledge required for design generation and, therefore, suffer from the scarcity of high-quality layered data in the graphic design domain. In this paper, we present a data-efficient framework for graphic design generation, Prior-informed Design (PriDe), which effectively capitalizes on readily available design-related knowledge from two frozen pre-trained models: a large language model and a text-to-image model, instead of learning all design knowledge from scratch. To fully leverage multimodal priors from the pre-trained models, the proposed framework trains a generative model of residuals in a design latent space, where the residual is defined relative to an encoded prior design directly constructed using the pre-trained models. We condition the model on prior designs by decoupling multimodal design knowledge from them and augmenting the model tokens of a specific type with the most relevant knowledge.Through the effective use of pre-trained multimodal knowledge, our framework reduces the burden on the generator to learn rich design knowledge, thus achieving data efficiency: it allows us to train a strong design generative model using limited data. Our experiments show that our method outperforms existing open approaches and is better than proprietary models, despite being trained on only 10K layered designs. Furthermore, we show that our method can work reasonably well even in low-data regimes, demonstrating its superior data efficiency.

---

## 技术分析

### 问题

文本到图形设计生成进展显著，但现有模型**严重依赖设计数据**来获取全部知识，在高质量**分层（layered）**设计数据稀缺的领域受限。

### 方法

| 要素 | 说明 |
|------|------|
| **先验来源** | 两个冻结模型：LLM + 文生图模型 |
| **训练目标** | **残差**生成器 —— 残差定义在**编码后的先验设计**（由预训练模型直接构造）相对之上 |
| **条件化** | 通过**解耦多模态设计知识**与先验设计来条件化 |

### 复杂度

| 维度 | 评估 |
|------|------|
| **时间复杂度** | 训练需先验构造（LLM + 文生图调用）+ 残差生成器训练 $O(I \cdot N)$ |
| **空间复杂度** | $O(N \cdot d)$ |
| **算法复杂度** | 🟡 **中** —— 依赖两个冻结大模型 |
| **数值稳定性** | 🟢 **好** |
| **依赖项** | PyTorch、LLM API、扩散模型 |

### 可行性结论

⚠️ **谨慎评估** —— 属平面设计方向（非三维几何）。但「**冻结预训练模型 + 残差学习**」是**降低领域进入成本的通用范式**，与我们把 3D 基础模型适配到特定垂类（如医疗/工业）时高度相关，可作为方法论参考。

---

## 相关笔记

- [[生成模型]]
- [[残差学习]]
- [[冻结预训练模型]]

---

## 开源参考

- 依赖：PyTorch、LLM / 文生图 API
