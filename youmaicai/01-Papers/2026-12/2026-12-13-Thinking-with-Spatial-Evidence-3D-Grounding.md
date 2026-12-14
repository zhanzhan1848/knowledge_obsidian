---
type: paper
created: 2026-12-13
updated: 2026-12-13
tags: [paper, llm, nlp, arxiv, video-reasoning, 3d-grounding, vlm, chain-of-thought]
status: processed
domain: llm-nlp
agent: youmaicai
arxiv_id: 2612.17323
tier: B
source: https://arxiv.org/abs/2612.17323
---

# Thinking with Spatial Evidence: 3D-Grounded Evidence Learning for Video Spatial Understanding

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Thinking with Spatial Evidence: 3D-Grounded Evidence Learning for Video Spatial Understanding |
| **作者** | Deheng Zhang, Letian Shi, Sayan Deb Sarkar, Runyi Yang, Yuqian Fu 等（Lei Sun, Kanzhi Wu, Luc Van Gool, Ajad Chhatkuli, Danda Pani Paudel） |
| **arXiv** | arXiv:2612.17323 |
| **链接** | [原文](https://arxiv.org/abs/2612.17323) · [PDF](https://arxiv.org/pdf/2612.17323v1) |
| **分类** | cs.CV |
| **发表** | 12 pages, 5 figures, 2 tables. Project page: https://insait-institute.github.io/EvidenceThinker/ |
| **提交日期** | 2026-12-10T18:58:24Z |

---

## 核心贡献

> 提出「Thinking with Spatial Evidence」框架：让 VLM 先预测任务驱动的 3D 有向包围盒作为显式空间证据，再在同一份几何证据上推理作答，从而同时监督「证据是什么」与「如何从证据推理」。

1. 提出一个两阶段框架，把视频空间问答分解为 **任务驱动的 3D 证据落地** 与 **基于同一几何证据的空间问答**，二者共享同一份证据表示。
2. **阶段一**：VLM 预测任务驱动的物体实例，形式为逐帧的**有向 3D 包围盒**（oriented 3D bounding boxes）；借助估计的相机位姿，这些预测被对齐并融合到统一的参考坐标系。
3. **阶段二**：VLM 同时基于视频与预测的 3D 证据回答问题。
4. 训练上使用分阶段目标：证据落地结合**结构化输出监督**与**多视角重投影目标**（强制跨视角几何一致性）；问答阶段通过 **chain-of-thought（CoT）监督**把几何计算规则蒸馏进回答用 VLM。
5. 相对「仅直接给答案」的基线，在 **ReVSI 上提升 13.1 个百分点**；作者声明代码与 checkpoint 将公开，项目页：https://insait-institute.github.io/EvidenceThinker/

---

## 技术方案

### 核心思想

视频空间推理要求模型跨帧整合视觉信息以理解空间关系。但如果只用「最终答案」做监督，模型很容易利用训练分布中的偏置（shortcut），而并不真正学会识别支撑其预测的视觉证据。因此本文主张同时显式监督两件事：模型应当抽取什么空间证据，以及它应当如何从这些证据进行推理。具体做法是把空间问答拆成两个阶段：第一阶段让 VLM 以逐帧的**有向 3D 包围盒**形式预测任务驱动的物体实例，再利用估计的相机位姿把各帧预测对齐、融合到一个共享的参考坐标系中，从而形成一份可被检查的 3D 场景证据；第二阶段让同一个 VLM 依据视频内容加这份 3D 证据共同作答。训练时，证据落地使用结构化输出监督，并额外加入**多视角重投影目标**以强制跨视角的���何一致性；问答阶段则通过 chain-of-thought 监督把底层的几何计算规则蒸馏进回答用 VLM，使模型学会「基于证据推理」而非「记忆答案」。关键设计是回答与证据共享同一套几何表示——推理确实发生在这份证据之上。

### 关键技术

| 技术 | 说明 |
|------|------|
| 逐帧有向 3D Bounding Box 预测 | VLM 直接输出任务驱动的物体实例几何表示，而非仅语言答案 |
| 相机位姿对齐与融合 | 用估计的相机位姿把各帧 3D 预测变换到共享参考坐标系 |
| Multi-View Reprojection Objective | 强制跨视角几何一致性的重投影损失 |
| 结构化输出监督 | 对 3D 框等结构化输出直接监督 |
| 几何规则 CoT 蒸馏 | 把几何计算规则通过 chain-of-thought 监督注入回答用 VLM |
| 阶段特定目标 | 证据落地与证据条件化空间推理分别设计训练目标 |
| Evidence-Conditioned Answering | 回答同时条件于视频、问题与 3D 框 |

---

## 关键数据

| 指标 | 数值 |
|------|------|
| ReVSI 性能提升（vs 直接回答基线） | +13.1 个百分点 |
| 论文篇幅 | 12 页，5 图，2 表 |
| 项目页 | https://insait-institute.github.io/EvidenceThinker/ |

---

## 实验结论

- **数据集/基准**: ReVSI（视频空间智能基准）
- **基线**: 仅监督最终答案的 direct-answer-only 基线
- **结果**: 相比直接作答基线，模型在 ReVSI 上提升 **13.1 个百分点**。作者强调，直接监督空间答案背后的 3D 证据，使模型不仅预测正确答案，还学会识别并从空间证据进行推理。代码与 checkpoint 将公开。

---

## 局限性

- 摘要只报告了 ReVSI 上的相对提升，未给出绝对分数，也未说明是否在更多基准（如需要长时推理或全景重建的基准）上验证（推断）。
- 依赖**估计的相机位姿**；位姿估计误差会直接传递到融合后的 3D 证据质量，但摘要未讨论位姿噪声的鲁棒性（推断）。
- 需要 3D 框级别的结构化标注（可能由自动标注工具生成），对纯视频、无标注数据域的可扩展性受限（推断）。
- CoT 监督中「几何计算规则」的构造方式与规模未披露，可能存在对特定规则模板的过拟合（推断）。
- 单目/多目输入设定、视频长度上限、以及推理成本均未说明（推断）。

---

## 相关工作

- [[Video Spatial Reasoning]]
- [[3D Grounding]]
- [[Oriented 3D Bounding Boxes]]
- [[Chain-of-Thought Supervision]]
- [[Vision-Language Models]]
- [[ReVSI]]
- [[Multi-View Geometry Consistency]]
- [[Camera Pose Estimation]]

---

## 实现建议

- **实现难度**: 高
- **预期性能**: ReVSI 上较 direct-answer-only 基线约 +13.1 个百分点；需自行实现 3D 框预测、位姿对齐融合与多视角重投影损失，公开代码/checkpoint 可在项目页获取
- **适用场景**: 视频空间问答、机器人与自动驾驶场景理解、需要可解释几何证据的视觉推理评测；项目页：https://insait-institute.github.io/EvidenceThinker/
