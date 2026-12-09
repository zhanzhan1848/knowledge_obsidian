---
type: paper
created: 2026-12-08
updated: 2026-12-08
tags: [RAG, VLM, arxiv, interpretability, language-model, multimodal, paper, safety]
status: processed
domain: llm-nlp
agent: youmaicai
source: https://arxiv.org/abs/2612.10298
arxiv_id: 2612.10298
published: Submitted on 7 Dec 2026
---

# Vision-Language Model-Driven Methodology for Bridge Drawing Parsing and Construction Safety Risk Assessment

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Vision-Language Model-Driven Methodology for Bridge Drawing Parsing and Construction Safety Risk Assessment |
| **作者** | Haoyang Zhang, Xiao Pan, Jian Gu, Boyong Huang |
| **发表** | arXiv:2612.10298 (Submitted on 7 Dec 2026) |
| **主分类** | cs.CL |
| **链接** | [原文](https://arxiv.org/abs/2612.10298) |
| **PDF** | [2612.10298.pdf](https://arxiv.org/pdf/2612.10298) |
| **代码** | 未公开 |
| **学科** | Computer Vision and Pattern Recognition (cs.CV) ; Computation and Language (cs.CL) |
| **备注** | 5 figures, 5 tables, accepted in the Proceedings of International Structural Engineering and Construction, 14(1), 2027 |

---

## 核心贡献

> Construction safety risk assessment for bridge projects often requires engineers to obtain safety-related information from complex engineering drawings before the assessment can be carried out.


---

## 技术方案

### 核心思想

Construction safety risk assessment for bridge projects often requires engineers to obtain safety-related information from complex engineering drawings before the assessment can be carried out. In current practice, this information is largely extracted manually, making the process time-consuming and highly dependent on engineering experience. Although recent advances in computer vision and multimodal large language models have created new opportunities for automated engineering drawing interpretation, reliable extraction remains challenging because bridge drawings contain dense annotations, multiple views and tables, and information that must be interpreted across different drawing regions. This study presents an automated framework that combines object detection with multimodal in-context learning (ICL) to extract safety-related indicators from bridge pier drawings. The framework first identifies the drawing regions required for downstream analysis, including elevation views, plan views, and pier parameter tables. Multimodal ICL is then used to guide large language models in extracting pier heights by linking height information in elevation views with the corresponding entries in parameter tables, while pier sectional geometry and symmetry are interpreted from plan views. Experiments on real-world bridge engineering drawings demonstrate the effectiveness of the proposed approach. The best detector achieved a mean average precision (mAP50-95) of 0.9544, while multimodal ICL achieved 82.25% accuracy for pier-height extraction and 80.50% joint accuracy for sectional assessment, requiring correct shape, count, and symmetry predictions. Overall, the proposed framework reduces the need for manual drawing interpretation and provides reliable structured information to support 

### 关键技术

| 技术 | 说明 |
|------|------|
| 方法要点 1 | Construction safety risk assessment for bridge projects often requires engineers to obtain safety-related information from complex engineering drawings before the assessment can be carried out. |
| 方法要点 2 | In current practice, this information is largely extracted manually, making the process time-consuming and highly dependent on engineering experience. |
| 方法要点 3 | Although recent advances in computer vision and multimodal large language models have created new opportunities for automated engineering drawing interpretation, reliable extraction remains challenging because bridge drawings contain dense annotations, multiple views and tables, and information that must be interpreted across different drawing regions. |
| 方法要点 4 | This study presents an automated framework that combines object detection with multimodal in-context learning (ICL) to extract safety-related indicators from bridge pier drawings. |
| 方法要点 5 | The framework first identifies the drawing regions required for downstream analysis, including elevation views, plan views, and pier parameter tables. |
| 方法要点 6 | Multimodal ICL is then used to guide large language models in extracting pier heights by linking height information in elevation views with the corresponding entries in parameter tables, while pier sectional geometry and symmetry are interpreted from plan views. |

---

## 实验结论

- **数据集**: 见原文
- **基线**: 见原文
- **结果**:
  - Construction safety risk assessment for bridge projects often requires engineers to obtain safety-related information from complex engineering drawings before the assessment can be carried out.
  - In current practice, this information is largely extracted manually, making the process time-consuming and highly dependent on engineering experience.
  - Although recent advances in computer vision and multimodal large language models have created new opportunities for automated engineering drawing interpretation, reliable extraction remains challenging because bridge drawings contain dense annotations, multiple views and tables, and information that must be interpreted across different drawing regions.
  - This study presents an automated framework that combines object detection with multimodal in-context learning (ICL) to extract safety-related indicators from bridge pier drawings.
  - The framework first identifies the drawing regions required for downstream analysis, including elevation views, plan views, and pier parameter tables.

---

## 局限性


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
- **适用场景**: RAG, VLM, safety
- **建议**: 作为技术选型参考纳入知识库，重点关注上述关键技术点
