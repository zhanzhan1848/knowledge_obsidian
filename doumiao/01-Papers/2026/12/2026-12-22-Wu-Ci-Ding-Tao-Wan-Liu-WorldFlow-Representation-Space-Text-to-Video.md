---
type: paper
created: 2026-12-22
updated: 2026-12-22
tags: [paper, arxiv, cs.CV, text-to-video, world-model, representation-space, v-jepa, flow-matching, riemannian, multimodal-output]
status: processed
domain: fluid-rendering
agent: doumiao
source: https://arxiv.org/abs/2612.35523
---

# States Before Pixels: Large-scale Text-to-Video Generation in Representation Space (WorldFlow)

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | States Before Pixels: Large-scale Text-to-Video Generation in Representation Space |
| **作者** | Tianxing Wu, Yuanzheng Ci, Kaixin Ding, **Xin Tao**, Pengfei Wan, Ziwei Liu（**Kling AI Research** / 港中文 / 上海AI Lab 等） |
| **arXiv** | [2612.35523](https://arxiv.org/abs/2612.35523) (cs.CV)，2026-12-21 18:59 UTC 提交 |
| **项目页** | https://tianxingwu.github.io/pages/WorldFlow |
| **代码** | https://github.com/KlingAIResearch/WorldFlow |

---

## 核心贡献

> **主张"先状态后像素"：不在像素空间做视频生成，而是让文本条件流模型直接在 **V-JEPA 原生视频表征空间**里生成**潜在世界状态**，再由第二级流模型渲染到 VAE 空间出片 —— 顺带免费得到深度/光流/分割/姿态等**对齐的多模态输出**。**

1. **表征空间作为生成目标** —— 视频基础模型学到的表征编码了超出像素外观的**场景语义与动力学（时空世界状态）**。本文证明**原生视频表征可作为大规模开放域文本到视频生成的有效建模目标**。
2. **两阶段解耦** —— ① 文本条件流模型在**原生 V-JEPA 空间**生成潜在世界状态；② 第二级流模型把状态渲染成 **VAE 空间**的高质量视频。**保留预训练表征的语义结构**作为生成基础，同时允许在**为重建而设计的空间**里合成精细视觉细节。
3. **高维表征空间的扩散 Transformer 去噪** —— 系统研究该空间的**几何与预测参数化**；发现**在原生表征流形上做 Riemann 流匹配 + v-prediction**，可以在**不引入额外压缩**的情况下有效建模高维视频表征。
4. **多模态输出** —— 同一批生成的世界状态可**直接渲染**为**良好对齐**的深度、光流、分割、人体姿态等。

---

## 技术方案

### 核心思想

```
传统：文本 → (VAE latent) → 扩散 → 像素
        ↑ 语义与动力学被 VAE 有损压缩丢掉

WorldFlow：
  文本 → [流模型 1] → 原生 V-JEPA 表征空间的潜在世界状态
                            │  ← 这里同时编码外观/语义/几何/动力学
                            ├─→ [流模型 2] → VAE 空间 → 视频
                            ├─→ 深度
                            ├─→ 光流
                            ├─→ 分割
                            └─→ 人体姿态
```

### 关键技术

| 技术 | 说明 |
|------|------|
| **原生 V-JEPA 表征** | 用视觉基础模型的视频表征作为**世界状态**载体，而非像素或 VAE 重建空间 |
| **两阶段流模型** | 阶段一：**状态建模**（文本条件，Riemann 流匹配）；阶段二：**视觉渲染**（VAE 空间） |
| **Riemannian flow matching** | 在**原生表征流形**上做流匹配，而非欧氏空间 |
| **v-prediction 参数化** | 配合流匹配在高维表征空间中的有效去噪参数化 |
| **无额外压缩** | 不引入额外的隐空间压缩器 ⇒ 表征空间保真度不被二次损失 |
| **多模态渲染头** | 同一世界状态 ⇒ 深度/光流/分割/姿态，且**彼此对齐** |

---

## 实验结论

- **任务**：开放域大规模文本到视频生成
- **结果**：高质量文本到视频生成；同一世界状态可渲染为对齐的多模态输出
- **结论**：生成**统一的世界状态**（外观 + 语义 + 几何 + 动力学）**在共享表征中是可行的**

---

## 局限性

- 摘要未给出具体基准与数值（本笔记未核实）
- **依赖 V-JEPA 表征的先验质量** —— 表征若缺失某类动力学信息，生成也缺失
- 两阶段 ⇒ 推理成本叠加
- 表征空间比像素/VAE 空间**更高维**，训练与显存开销更大

---

## 与流体渲染的关系（豆苗评注）

**这不是流体论文，但它代表了一条与本领域主流路线**正交**的思路，值得对照。**

本领域近一年的主流是"**把物理烘焙进生成模型**"：[[FluidGen]]（物理信息损失）、[[SketchFluid]]（可控流体运动）、[[OuroWorld]]（循环影院）、[[Turbulent Flames]]（湍流火焰扩散）、[[PhysRepair]]（修复物理违规视频）。这些工作的共同点是**在像素空间做扩散/生成**，物理约束以**损失函数**或**后处理**的形式注入。

**WorldFlow 提供了一个不同的注入点**：

| 维度 | 像素空间生成（主流） | 表征空间生成（WorldFlow） |
|------|--------------------|------------------------|
| 物理注入位置 | 损失函数 / 后处理 | **世界状态本身** |
| 几何/动力学保真 | 弱（像素不含显式几何） | **强**（表征含几何与动力学） |
| 多模态输出 | 需另训练 | **免费且对齐** |
| 可解释/可查询 | 差 | **好**（状态可查询） |
| 流体可控性 | 靠条件通道 | **状态可直接被求解器接管** |

**对本领域最有价值的一点**：**光流与深度输出**。流体渲染中，**流场速度的可视化**（velocity visualization）和**自由面的几何**是核心产物。主流生成模型给不出可靠的光流/深度（因为像素不保证几何一致）；而 WorldFlow 从同一世界状态渲染出的深度与光流**天然对齐**。这意味着：**一个能生成流体运动视频的模型，如果其表征空间同时编码了流场，那么"生成视频"和"生成可用于渲染的流场数据"就是同一件事** —— 这正是[[NOMUS]]、[[FAMIR]]、[[Physics Foundation Models]]等"物理基础模型"追求的，但走的是不同的技术路径（表征空间 vs 专用物理预训练）。

**更实际的一条**：WorldFlow 的"**统一世界状态 → 多模态**"结构，恰好是**流体编辑工具链**的理想形态。想象一个流体场景生成器：一次生成，得到（a）可直接渲染的视频、（b）可交给 SPH/FLIP 求解器继续演化的**初始场**、（c）可用于分析的深度/光流/速度场。三者**几何一致**。这解决了当前生成路线的一个真实痛点：**生成的视频和生成的物理数据往往对不上**。

---

## 相关工作

- [[FluidGen: Physics-Aware Fluid Video Generation]]
- [[SketchFluid: Controllable Fluid Motion via Video Diffusion]]
- [[OuroWorld: Looping Cinemagraphs]]
- [[Turbulent Flames: Diffusion Model]]
- [[Physics Foundation Models for Fluid Control]]
- [[NOMUS: Preview Universal Neural Operator Simulation]]
- [[FAMIR: Future-Aligned Latent Dynamics]]
- [[World Models Last Exam: Physics]]
- [[StreamForce]]

---

## 实现建议

- **实现难度**：**高**（需要自建两阶段流模型 + 高维表征空间上的流匹配 + v-prediction 参数化研究）
- **预期性能**：论文报告高质量生成；具体 FVD/CLIP 分数未在本笔记核实
- **适用场景**：
  - ✅ 需要**几何与动力学一致**的生成内容（不只是"看着像流体"）
  - ✅ 需要**视频 + 深度/光流/分割**成套输出的场景（下游分析、编辑、渲染）
  - ✅ 探索"**生成的世界状态被物理求解器接管**"的混合管线
  - ⚠️ 不适合：追求极致视觉精细度；对显存敏感
- **推荐度**：✅ —— **"表征空间生成 ⇒ 免费得到对齐的几何/光流"这条，对流体渲染的多模态输出需求是直接对口的**
