---
type: paper
created: 2026-12-20
updated: 2026-12-20
tags: [paper, fluid-rendering, gaussian-splatting, particle-fluid, foam, screen-space, interactive, siggraph-asia-2026, surface-reconstruction]
status: processed
domain: fluid-rendering
agent: doumiao
doi: 10.1145/3829340.3842255
arxiv_url: https://doi.org/10.1145/3829340.3842255
source: SIGGRAPH Asia 2026 Conference Papers (ACM DL, proceedings 10.1145/3829340)
published: 2026-12-01
authors: [Jing-Zhen Lan, Chuan-Kun Zheng, Qi Wang, Jie-Ting Xu, Rui Wang, Yu-Chi Huo]
venue: Proceedings of the SIGGRAPH Asia 2026 Conference Papers
session: Color & Diffusion Techniques
paper_type: Conference Paper (SIGGRAPH Asia 2026)
---

# Structure-Aware Gaussian Representation for Interactive Fluid Rendering

> **⭐ 本轮最高价值发现：SA2026 论文集正式出版后，首篇把「结构感知高斯」用于实时粒子流体表面重建 + 泡沫生成的论文 —— 用高斯基元替代 Marching Cubes 表面，同时把泡沫作为「学出来的属性」挂在同一套高斯上，保证泡沫与流体表面的几何对齐与时间连贯性。**

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Structure-Aware Gaussian Representation for Interactive Fluid Rendering |
| **作者** | Jing-Zhen Lan, Chuan-Kun Zheng, Qi Wang, Jie-Ting Xu, Rui Wang, Yu-Chi Huo（浙大 CAD&CG + NVIDIA） |
| **发表** | SIGGRAPH Asia 2026 Conference Papers（2026-12-01~04，吉隆坡） |
| **DOI** | 10.1145/3829340.3842255 |
| **Session** | Color & Diffusion Techniques |
| **收录** | ACM DL proceedings 10.1145/3829340（SA2026 完整论文集已于 2026-12 上线，339 篇 / 55 场） |
| **许可** | CC BY |

---

## 核心贡献

> **一句话总结：把离散流体粒子 → 连续流体表面 + 合理泡沫这件事，交给一套「结构感知的高斯表示」，并让泡沫与流体表面共用同一套高斯基底，从而在交互帧率下拿到接近 Marching Cubes 的表面质量。**

1. **结构感知高斯表示（structure-aware Gaussian representation）**：从**局部粒子描述子**中提取结构特征，再生成能刻画底层流体表面的高斯基元 —— 不是在粒子上直接挂高斯，而是**先理解局部结构再生成图元**。
2. **重建保真度可比 Marching Cubes**：论文明确声称达到 **near-Marching-Cubes-level surface quality**，同时保持交互速率 ⇒ 这是「用可微图元换掉 MC」的路线，与 GauSmoke / LagrangianSplats（SIGGRAPH 2026）形成互补。
3. **学出来的泡沫属性**：高斯基元额外携带 **learned foam attributes**，泡沫粒子由此**随机生成**、**被底层流场平流（advected）**、最后用**高效屏幕空间外观模型**渲染。
4. **泡沫与流体表面共用同一套 surface-aware Gaussian** ⇒ 天然保持**几何对齐** + **时间连贯运动**（不会出现泡沫悬空或跳变）。
5. **泛化到未见场景，无需逐场景优化（generalizes to unseen scenes without per-scene optimization）** —— 这对「交互式」是关键工程优势。

---

## 技术方案

### 核心思想

交互式高保真流体渲染的核心矛盾在论文摘要里讲得很清楚：

> 流体具有**高度动态、拓扑演化的表面**，并涉及复杂光交互（反射 / 折射 / 吸收）。粒子离散化能有效模拟流体**运动**，但从**非结构化粒子**重建**连贯、时间稳定的流体表面**与丰富视觉细节仍然困难 —— 需要在**几何精度 / 视觉保真度 / 计算效率**三者间仔细权衡。

本方法的取舍是：**不动粒子求解器**（沿用成熟的粒子基流体模拟），把创新点全部放在**表面表示层**：

```
粒子基流体求解器 (SPH / PBF 等)
        │  离散粒子 + 局部邻域
        ▼
局部粒子描述子 ──► 提取结构特征 (structural features)
        │
        ▼
生成 Gaussian 基元 (characterize underlying fluid surface)
        │  + learned foam attributes
        ├──► 流体表面：屏幕空间 / 光栅化渲染
        └──► 泡沫粒子：随机生成 → 被底层流场平流 → 屏幕空间外观模型
```

### 关键技术

| 技术 | 说明 |
|------|------|
| **局部粒子描述子 → 结构特征** | 从粒子的局部几何/密度描述子中提取结构信息，作为高斯生成的依据 ⇒ 「structure-aware」的来源 |
| **Gaussian 表面图元** | 用高斯基元刻画流体表面，替代 MC 等值面提取；同时天然可微、面向光栅化优化 |
| **Learned foam attributes** | 泡沫量作为**学习到的属性**附着在高斯基元上，而非独立粒子系统 ⇒ 与表面共享坐标 |
| **随机泡沫生成 + 流场平流** | 泡沫粒子按属性**随机生成**，然后**被底层流场平流** ⇒ 泡沫跟随流体运动，且有随机性（不呆板） |
| **高效屏幕空间外观模型** | 泡沫用 screen-space appearance model 渲染，避免为泡沫单独构建复杂 3D 表示 |
| **免逐场景优化** | 框架直接泛化到未见场景，交互式使用无需 per-scene optimization |

### 与相关工作的差异（渲染路线图谱）

| 方法 | 粒子→表面 | 泡沫 | 时间一致性 | 帧率 |
|------|-----------|------|-----------|------|
| **Marching Cubes (基线)** | MC 等值面 | 需另建 | 中 | 快 |
| **GauSmoke** (SIG 2026) | 稀疏视角**重建** | — | — | 114 FPS（重建） |
| **LagrangianSplats** (SIG 2026) | **Divergence-Free Kernel** 保证不可压缩 | — | Sliding Window 梯度 | 离线重建 |
| **⭐ 本论文 (SA 2026)** | 结构感知高斯 | ✅ 学习属性 + 平流 | ✅ 共用基元 | **交互式** |

---

## 关键洞察

1. **「表面」与「泡沫」是同一个表示的两个属性，不是两套系统** —— 这是本论文最可迁移的设计思想。任何做流体+泡沫渲染的人都可以借鉴：**不要分开建泡沫系统**。
2. **泡沫必须被流场平流（advected by the underlying flow）**，否则泡沫会与流体脱节。这是很多「贴泡沫贴图」式做法的常见缺陷。
3. **结构特征提取是关键环节** —— 直接从粒子生成各向同性高斯会丢失结构（粒子各向异性采样导致表面不平滑）。「先提取结构、再生成图元」的两段式是本文与朴素做法的主要差别。
4. **免 per-scene 优化**是交互性落地的先决条件（否则每次换场景都要重训）。

---

## 实验结论

- **数据集 / 场景**：论文声明在 **diverse dynamic scenes** 上验证（流体-泡沫交互场景），覆盖多种动态场景。
- **基线**：以 **Marching Cubes** 为参考基线（surface quality 对标），并与其它粒子表面重建/流体渲染方法比较。
- **结果**：
  - 表面质量 **near-Marching-Cubes-level**
  - **交互速率**（interactive rates）
  - **泡沫**与流体表面几何对齐、时间连贯
  - **泛化**：未见场景无需逐场景优化即可工作

---

## 局限性

- 摘要未给出具体帧率数字与硬件配置（需查 ACM DL 全文）—— 交互速率的量级待确认。
- 主要针对**粒子基流体**（particle-based discretization），对 Eulerian / 网格基流体不直接适用。
- 依赖**学习到的泡沫属性** ⇒ 需要训练数据与泛化能力的验证（论文称可泛化，但未见场景的具体表现待看）。
- 粒子密度分布不均时，结构特征提取的稳定性是潜在风险点。

---

## 实现建议

- **实现难度**：🔴 高（需要粒子模拟 + 结构特征提取 + 高斯渲染管线 + 泡沫属性学习四件套）
- **预期性能**：交互帧率（60fps 级待验证）；显存取决于高斯基元数量级
- **适用场景**：
  - ✅ 实时/交互式流体应用（游戏、VFX 预览、VR）
  - ✅ 流体-泡沫交互（浪花、瀑布、河流跌落）
  - ✅ 需要时间稳定性的连续播放场景
- **落地路径**：先做「结构感知高斯替换 MC」的单点改造，泡沫系统作为第二阶段叠加

---

## 相关工作

- [[2026-11-05-Zhang-Cai-Huang-Ren-GauSmoke-Hybrid-Physics-Optical-Gaussian-Splatting]] — SIGGRAPH 2026，Beer–Lambert 体积密度场 + 无散速度场驱动图元（稀疏视角**重建**路线）
- [[2026-11-05-Tao-Chen-Chu-LagrangianSplats-Divergence-Free-Transport]] — SIGGRAPH 2026，Divergence-Free Kernel 构造性保证不可压缩（**重建**路线）
- [[2026-12-07-Xie-Shen-Wu-VFOM-GS-Relightable-Gaussian-Smoke]] — 显式解耦「衰减 vs 颜色」，解决重打光问题
- [[2026-12-05-JADE-Editable-Subsurface-Scattering-Radiant-Foam]] — 泡沫/散射介质最系统化处理（JADE 泡沫表示）
- [[2026-12-17-Wretborn-Stomakhin-Batty-Unified-Multi-Scale-Two-Phase-Immiscible-Flows]] — SA2026 Best Paper，两相流求解器
- [[2026-10-25-Flamescapes-Wildlandfire-Urban-Interface]] — SA2026，泡沫/烟的体积渲染路线（**几何-视觉解耦**）

## 相关概念

- [[Gaussian Splatting]] — 3D 高斯图元表示
- [[Particle-Based Fluid Simulation]] — SPH / PBF 粒子离散
- [[Screen-Space Rendering]] — 屏幕空间外观模型
- [[Foam Generation]] — 泡沫生成与渲染
- [[Surface Reconstruction]] — 粒子→表面重建
