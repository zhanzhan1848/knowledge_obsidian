---
type: paper
created: 2026-12-13
updated: 2026-12-13
tags: [paper, llm, nlp, arxiv, metric-depth, 3d-vision, agent, data-curation]
status: processed
domain: llm-nlp
agent: youmaicai
arxiv_id: 2612.17342
tier: B
source: https://arxiv.org/abs/2612.17342
---

# MAGE: Metric Agentic Geometry Estimation using Accidental Rulers

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | MAGE: Metric Agentic Geometry Estimation using Accidental Rulers |
| **作者** | Guangzhao He, Linyi Jin, Pratul P. Srinivasan, Hadar Averbuch-Elor, Wei-Chiu Ma, George Kopanas, Noah Snavely, Aleksander Holynski, Jonathan T. Barron, Philipp Henzler, Dor Verbin |
| **arXiv** | arXiv:2612.17342 |
| **链接** | [原文](https://arxiv.org/abs/2612.17342) · [PDF](https://arxiv.org/pdf/2612.17342v1) |
| **分类** | cs.CV |
| **发表** | Project Page: https://guangzhaohe.com/mage |
| **提交日期** | 2026-12-10T18:59:54Z |

---

## 核心贡献

> 提出 MAGE agentic 流水线：自动识别图像/视频中的「偶然标尺」（accidental rulers，物理尺寸已知或可从互联网查到的物体），检索其尺寸分布并用作尺度参考，把相对几何转换为准确的度量深度，从而解锁海量真实世界监督。

1. 指出当前几何估计模型能可靠恢复**相对**场景几何，却难以准确估计其**度量尺度**；准确尺度学习需要大量真实数据，而在受控室内环境与驾驶车辆之外极难采集，导致现有度量深度估计器严重依赖合成数据集或狭窄传感器域，在任意真实输入上产生严重泛化误差。
2. 提出 **agentic 流水线**：自动识别这些「偶然标尺」，检索其物理尺寸分布，并将其作为尺度参考，把相对几何转换为准确的度量深度。
3. 用该流水线构建 **100K 帧的多样化度量深度数据集**，源自 **2.3 百万个视频片段**（100K frames derived from 2.3 million video clips），全部以真实世界度量尺度为基准。
4. 用该数据集训练一个**单目度量深度模型**，在标准度量深度基准上（覆盖多种室内外数据集）将**平均绝对相对误差降低 24.2%**，优于现有 SOTA 基线。
5. 作者认为该 agentic 数据构建流水线提供了一种获取「以真实世界度量尺度为基准的大规模 3D 视觉训练数据」的高效路径。

---

## 技术方案

### 核心思想

相对几何（相机姿态、场景布局）与度量尺度是两类不同的问题：前者可以通过多视图几何与学习获得，后者需要知道「现实中这个物体到底多大」这一外部知识。现代几何估计模型能稳定输出相对几何，却在尺度上失准，原因在于训练度量尺度需要真实世界标注，而这类数据在受控室内场景和行车记录仪之外几乎无法获得，主流做法只能依赖合成数据或受限传感器域，导致在开放真实场景上的严重泛化错误。MAGE 的洞见是利用**偶然标尺**（accidental rulers）：图像和视频中天然存在大量已知物理尺寸的物体——门、桌子、汽车、人——它们的尺寸要么本来就知道，要么可以从互联网上查到。方法用一条 agentic 流水线来完成规模化利用：自动检测这些标尺物体，检索其物理尺寸的分布（而非单一取值，因为同类物体尺寸有变化），再以它们为参考把仅含相对尺度的几何解转换为带真实米制尺度的度量深度。借这条流水线，从 230 万个视频片段中筛出 10 万帧构成度量深度训练集，训练出的单目度量深度模型在标准基准上把平均绝对相对误差降低 24.2%。

### 关键技术

| 技术 | 说明 |
|------|------|
| Accidental Rulers | 利用真实场景中物理尺寸已知/可查的物体作为隐式尺度标尺 |
| Agentic Ruler Identification | 流水线自动检测图像/视频中的标尺物体 |
| Physical Size Distribution Retrieval | 从互联网检索标尺物体的物理尺寸分布，而非硬编码单一尺寸 |
| Relative-to-Metric Conversion | 以标尺为参考，将相对几何解转换为准确度量深度 |
| 大规模度量深度数据构建 | 从 2.3M 视频片段中提取 100K 帧构成度量深度数据集 |
| Monocular Metric Depth Model | 用该数据训练的单目度量深度模型 |

---

## 关键数据

| 指标 | 数值 |
|------|------|
| 平均绝对相对误差（Avg Abs Rel）降低 | 24.2%（对比现有 SOTA 基线，标准度量深度基准） |
| 数据集规模 | 100K 帧（metric depth dataset） |
| 来源视频片段数 | 2.3 million video clips |
| 评测覆盖 | 多样化的室内与室外数据集组成的标准度量深度基准 |
| 项目页 | https://guangzhaohe.com/mage |

---

## 实验结论

- **数据集/基准**: 标准度量深度基准（覆盖一系列室内与室外数据集）；训练数据为自建的 100K 帧度量深度数据集（源自 2.3M 视频片段）
- **基线**: 现有 state-of-the-art 单目度量深度估计基线（依赖合成数据或窄传感器域）
- **结果**: MAGE 模型在标准度量深度基准上把**平均绝对相对误差降低 24.2%**，优于现有 SOTA 基线；说明该 agentic 数据构建流水线是获取真实尺度对齐的大规模 3D 视觉训练数据的有效途径。

---

## 局限性

- 摘要未给出绝对误差数值（仅相对降低 24.2%），也未说明所用基准的具体名称与评测协议（推断）。
- 方法的成败高度依赖场景中**是否存在可识别的偶然标尺**；在缺乏已知尺寸物体的场景（如抽象场景、极端特写）中标尺检索会失效（推断）。
- 标尺尺寸依赖互联网检索，其准确性与时效性不可控，噪声会直接传导到度量深度标签中（推断）。
- 「尺寸分布」而非确定尺寸意味着标签本身带有不确定性，训练目标如何处理这种模糊性未在摘要中说明（推断）。
- 从 2.3M 片段筛出 100K 帧的筛选标准与采样偏差未披露，可能存在分布偏移（推断）。
- 未评估该数据/模型在下游 3D 任务（深度到相机位姿、几何感知分割等）上的迁移收益（推断）。

---

## 相关工作

- [[Metric Depth Estimation]]
- [[Monocular Depth Estimation]]
- [[Relative Geometry vs Metric Scale]]
- [[Agentic Data Curation]]
- [[3D Vision Datasets]]
- [[Internet-Sourced Physical Priors]]
- [[Generalization of Depth Models]]

---

## 实现建议

- **实现难度**: 高
- **预期性能**: 标准度量深度基准上平均绝对相对误差较 SOTA 基线降低 24.2%；需自建标尺检测 + 尺寸检索 + 相对到度量转换的 agentic 流水线（摘要未给代码链接，仅项目页 https://guangzhaohe.com/mage）
- **适用场景**: 单目度量深度估计、缺乏真实尺度标注数据的 3D 视觉研究、以真实世界尺度为基准的数据规模化获取；项目页：https://guangzhaohe.com/mage
