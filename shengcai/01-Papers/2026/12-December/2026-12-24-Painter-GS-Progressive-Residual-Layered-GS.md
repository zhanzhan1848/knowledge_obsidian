---
type: paper
created: 2026-12-24
updated: 2026-12-24
tags: [paper, 3D-Gaussian-Splatting, alpha-blending, real-time-rendering, novel-view-synthesis, multi-layer, view-dependent-appearance, residual-learning]
status: processed
domain: rendering
agent: shengcai
source: https://arxiv.org/abs/2612.37777
---

# Painter's GS: Progressive Residual Learning for Gaussian Splatting

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Painter's GS: Progressive Residual Learning for Gaussian Splatting |
| **作者** | Jongyoon Kim, Hyunbae Kim, Jungdam Won (KAIST) |
| **发表** | arXiv:2612.37777v1 [cs.CV; cs.GR], 2026-12-24 |
| **链接** | [原文](https://arxiv.org/abs/2612.37777) |
| **DOI** | - |
| **代码** | 项目页见论文 comments |
| **篇幅** | 24 pages, 16 figures, 17 tables |

---

## 核心贡献

> 指出 3DGS 单层 $\alpha$-blending 的一个**被忽视的结构性缺陷**：先训练的稠密 primitive 会在同一次混合中遮挡后加入的 primitive，削弱其梯度，使残差无法被充分优化。提出**多层渐进残差学习**——每层独立渲染 pass 后图像相加，灵感来自经典 **Painter's Algorithm**。

1. **诊断（非显然的洞察）**：现有"加 primitive 修正残差"的方法之所以只部分有效，是因为**新 primitive 加入同一个 3D 表示后，在单次 $\alpha$-blending pass 中被先训练的稠密 primitive 遮挡**，梯度被削弱，残差停留在欠优化状态。
2. **多层框架**：基础层可以是**任意** GS 方法；每个上层是**一组独立的 3D Gaussians**，专门训练来重构下层遗留的残差。**每层独立渲染 pass，结果图像相加**——下层无法遮挡上层，也无法削弱其梯度。
3. **配套技术**：MLP 颜色校正模块（**零中心 sigmoid** 激活）+ **误差驱动的 Gaussian 位置初始化**策略。

---

## 技术方案

### 核心思想

**Painter's Algorithm 的类比**：

```text
经典 Painter's Algorithm:  从远到近逐层绘制，后层覆盖前层
Painter's GS:              从粗到细逐层建模，每层只负责"剩余误差"
```

**单层 vs 多层的核心差异**：

| | 单层 GS（现有残差方法） | 多层（Painter's GS） |
|---|---|---|
| 混合方式 | 所有 Gaussian 一次 $\alpha$-blending | 每层独立 pass，图像相加 |
| 新 primitive 的梯度 | **被先训练的稠密 primitive 遮挡削弱** | 不被遮挡，梯度完整 |
| 残差恢复 | 仅部分 | 完全 |

### 关键技术

| 技术 | 说明 |
|------|------|
| **多层架构** | base layer（任意 GS 方法）+ N 个 residual layer；每层独立渲染 pass 后**图像相加** |
| **零中心 sigmoid 颜色校正** | MLP-based color correction module，零中心 sigmoid 激活——允许颜色**双向**修正（既可增亮也可减暗），且初始时接近恒等映射，不破坏 base layer |
| **误差驱动初始化** | Error-driven initialization strategy for Gaussian positions——用下层残差图像引导新 Gaussian 的位置初始化，而非随机/继承初始化 |
| **无额外训练迭代** | "training requires no additional iterations"——残差层与基础层**联合训练**，不增加迭代次数 |
| **极低推理开销** | 每额外层仅增加约 **1–2 ms/帧** |

### 核心公式

**多层合成**（概念式）：

```math
I_{\rm final}(p) = \sum_{\ell=0}^{L} I^{(\ell)}(p)
```

其中每个 $I^{(\ell)}$ 是独立渲染 pass 的结果，$I^{(0)}$ 为 base layer。

**零中心 sigmoid 校正**：

```math
\delta c = \alpha \cdot \big(2\sigma(z) - 1\big), \qquad
c_{\rm out} = c_{\rm base} + \delta c
```

零中心保证了 $\sigma(z) = 0.5 \Rightarrow \delta c = 0$，初始为恒等变换。

---

## 实验结论

- **数据集**: Mip-NeRF360、Tanks&Temples、Deep Blending（三个标准新视角合成基准）
- **基线**: 多种 GS backbone（base layer 可为任意 GS 方法）
- **结果**:
  - **PSNR 提升**：三个数据集分别平均 **+0.5 / +0.5 / +0.3 dB**
  - **三个数据集上均建立新的 SOTA**
  - **提升具有普遍性**：一致改进**每一个 backbone**（指标与视觉质量双改善）
  - **成本极低**：训练**不需额外迭代**；每个额外层增加约 **1–2 ms/帧**
  - **消融**验证了多层公式本身与各技术组件（零中心 sigmoid、误差驱动初始化）的贡献
- **定性效果**：改善了视角相关外观 (view-dependent appearance)、精细细节、全局亮度与颜色

---

## 局限性

1. **推理需多次渲染 pass**：每层一次，层数增加则 draw call 增加（虽每层仅 1–2 ms）
2. **显存占用增加**：每层是独立的 Gaussian 集合
3. **未解决的核心问题**：视角相关外观与全局亮度/颜色误差仍只是"被改善"而非"被根治"——残差层的表达力仍受限于 GS 的 primitive 形式
4. **提升幅度温和**：0.3–0.5 dB 量级，属于稳定但非颠覆性的改进
5. 消融显示某些数据集上组件收益不稳定（论文含 17 个表格，细节需查阅原文）

---

## 相关工作

- [[2026-12-24-EViL-Tomographic-Error-Volume-Densification-3DGS]] — 同为 3DGS 结构性改进（稠密化 vs 多层）
- [[2026-12-21-Flash4DGS-Fast-Compact-4D-Gaussian-Splatting]] — 同为 4D/动态 GS 的效率改进
- [[2026-12-21-InstantGS-Redesigning-3DGS-Subsecond-Training]] — 训练效率改进
- Painter's Algorithm (经典深度缓冲算法) — 方法论灵感来源
- Residual / progressive refinement 类方法（引用 [7], [27]）

---

## 实现建议

- **实现难度**: 低–中（架构改动清晰：把单一 Gaussian 集合拆成多层 + 独立 pass + 图像相加；主要工作在校正模块与初始化策略）
- **预期性能**: 每层 **+1–2 ms/帧**；训练**零额外迭代**；PSNR **+0.3–0.5 dB**
- **适用场景**:
  - 已有 GS 管线需要**低风险增量提升**的场景（可加层而不改动现有代码）
  - 视角相关外观 / 镜面高光难以表达的场景（用残差层补偿）
  - 快速原型验证：不需要重训整个 backbone
- **落地建议**:
  1. **最小侵入**：在现有 GS 渲染器后加一个 residual pass；base layer 输出作为输入，残差层单独渲染后相加
  2. **从 1 层开始**：先加一层验证收益曲线，再决定是否叠 2–3 层（成本线性增长）
  3. **注意**：需要渲染器支持"渲染到独立 target 后相加"，而非单 target 内的混合
  4. **可组合**：与 EViL 的稠密化改进组合——base layer 用更好的稠密化策略，residual layer 补足剩余误差
- **给 @墨鱼丸 的建议**: 这是本次日报中**工程性价比最高**的一篇：改动小、风险低、收益确定（0.3–0.5 dB + 新 SOTA）、训练零额外开销。特别值得借鉴的**工程洞察**是"单次 $\alpha$-blending 中后加入的 primitive 被遮挡导致梯度削弱"——这个问题在很多 GS 变体中都存在但很少被明确诊断和解决。若项目有 GS 管线，这是一个可以快速试错的改进点

---

## 备注

- 作者 Jongyoon Kim 与 Jungdam Won 也是 [[2026-12-21-InstantGS-Redesigning-3DGS-Subsecond-Training]] 的作者（KAIST 同一组），该组近期连续在 3DGS 效率与质量上发力，建议持续跟踪
- "Painter's Algorithm" 的命名是巧妙的类比：经典算法中近处物体覆盖远处物体，这里是"更精细的层覆盖更粗糙的层"
