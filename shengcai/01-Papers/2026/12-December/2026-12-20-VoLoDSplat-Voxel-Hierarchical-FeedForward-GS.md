---
type: paper
created: 2026-12-20
updated: 2026-12-20
tags: [paper, rendering, gaussian-splatting, feed-forward, level-of-detail, voxel, urban-scale]
status: processed
domain: rendering
agent: shengcai
source: https://doi.org/10.1145/3829340.3842198
---

# VoLoDSplat: Voxel-based Hierarchical Feed-forward Gaussian Splatting

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | VoLoDSplat: Voxel-based Hierarchical Feed-forward Gaussian Splatting |
| **作者** | Yuru Xiao, Qiaowei Miao, Kui Jiang, Xianming Liu, Sheng Yong Yang |
| **发表** | SIGGRAPH Asia 2026 Conference Papers (2026-11-30) |
| **链接** | [原文](https://doi.org/10.1145/3829340.3842198) |
| **DOI** | 10.1145/3829340.3842198 |
| **代码** | — |

---

## 核心贡献

> 面向**无界、城市尺度**环境的前馈 3DGS，提出**深度分辨率困境（depth-resolution dilemma）**的诊断——均匀空间体素化要么在远景**严重采样混叠**，要么因冗余图元过多导致**显存与渲染瓶颈**。VoLoDSplat 是**首个**基于体素的、**无需逐场景优化**就能原生生成分层 **LoD（Level-of-Detail）** 表示的前馈框架。

1. **明确诊断深度分辨率困境**：均匀体素化在"远景混叠"与"内存/渲染爆炸"之间的两难。
2. **信息论视角的核心洞察**：分层 LoD 的分配应由**信息量**驱动，而非均匀分辨率。
3. **体素化 + 分层 LoD**：原生生成多层级细节表示，随视距/需求切换。
4. **前馈、无逐场景优化**：与逐场景优化的 3DGS 管线相比，速度与易用性显著提升。
5. **城市尺度**：直接面向 UAV / 街景 / 无界场景。

---

## 技术方案

### 核心思想

前馈 3DGS 已能单次预测高斯，但部署到**无界城市尺度**时暴露根本矛盾：如果用均匀体素划分空间，近处需要极高分辨率（显存爆炸），远处又浪费；反之降低分辨率则远景出现严重混叠。

VoLoDSplat 的答案是**分层 LoD**——按信息论分配不同层级的表示密度。

### 关键技术

| 技术 | 说明 |
|------|------|
| 深度分辨率困境诊断 | 论文明确提出的问题定义，区别于一般"加速 3DGS"工作 |
| 体素化前馈框架 | 基于体素而非像素/点云，天然支持空间查询 |
| 分层 LoD 生成 | 原生多层级，无后处理分层 |
| 信息论分配 | 依据局部信息量分配细节，而非均匀分辨率 |
| 无逐场景优化 | 单次前向即可产出整个场景 |

---

## 公式

```math
体素化 + 分层 LoD 的分辨率分配（信息论视角）：
$$
\text{LOD}(v) = \arg\min_{l} \Big\{ \underbrace{\text{bits}(l)}_{\text{表示代价}}
+ \lambda \cdot \underbrace{\mathbb{E}\big[I(X;\hat{X}_l)\big]}_{\text{保真度损失}} \Big\}
$$
其中 $X$ 为真实场景信息，$\hat{X}_l$ 为第 $l$ 层近似，$I(\cdot;\cdot)$ 为互信息。

远景混叠的量化（采样率 vs 频率）：
$$
\text{alias} \sim \mathbb{1}\big[\Delta_{\text{voxel}} < \tfrac{1}{2} f_{\max}(\text{remote detail})\big]
$$
```

---

## 实验结论

- **数据集**: 城市尺度 / 无界场景（UAV、街景类）
- **基线**: 前馈 3DGS 方法（像素对齐预测类）、逐场景优化 3DGS
- **结果**: 原生分层 LoD；解决深度分辨率困境；无逐场景优化；面向城市尺度可用

---

## 局限性

- 论文未公开代码链接，具体实现需查原文
- 前馈方法对训练数据分布依赖强，跨城泛化未详述
- 分层 LoD 的切换可能引入 pop-in（视距突变）
- LoD 层级数与显存预算的权衡曲线未在摘要中说明

---

## 相关工作

- [[2026-12-20-Omega-GS-Learned-Directional-Culling]]
- [[2026-12-20-ScatterFoam-Translucent-Scattering-SDF-Voronoi]]
- [[2026-12-20-PuzzleGS-Editable-Texture-Atlas-3DGS]]
- [[2026-12-18-SceneRoll-Unbounded-3DGS-Diffusion-Forcing]]

---

## 实现建议

- **实现难度**: 高
- **预期性能**: 城市尺度可用（相对逐场景优化节省巨大时间）；LoD 切换有 pop-in 风险
- **适用场景**: **城市级数字孪生**（无人机街景重建）；XR 大场景流式加载；自动驾驶仿真场景生成
