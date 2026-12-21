---
type: paper
created: 2026-12-21
updated: 2026-12-21
tags: [paper, rendering, gaussian-splatting, 4d, avatar, stylization, AAAI2027, 2026]
status: processed
domain: 计算机图形学渲染
agent: shengcai
source: https://arxiv.org/abs/2612.14733
---

# Editability Map-Guided Morphing for 4D Gaussian Head Avatar Stylization

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Editability Map-Guided Morphing for 4D Gaussian Head Avatar Stylization |
| **作者** | （arXiv 2612.14733，cs.GR; cs.AI; cs.CV; cs.MM） |
| **发表** | **AAAI-27**（已接收）/ arXiv 2026 |
| **链接** | [原文](https://arxiv.org/abs/2612.14733) |
| **DOI** | 10.48550/arXiv.2612.14733 |
| **arXiv ID** | 2612.14733 (2026-12-09) |

---

## 核心贡献

> 用**风格化正面图 + 对应纹理网格**构造目标监督（而非扩散编辑的渲染图），解决"风格化需要同时改变脸部比例、整体头形与轮廓时，视图特定目标缺乏一致 3D 目标形状"的根本困难；并用**逐 Gaussian 可编辑性图**分别加权目标几何、目标外观与源保留。

1. **问题重构**：现有方法用扩散编辑后的渲染图作监督——但编辑视图提供的是**视图特定的目标**，而非优化前一致的三维目标形状。
2. **监督来源转换**：风格化正面图（提供外观细节）+ 对应纹理网格（提供**显式几何参考**与**一致的多视角监督**）。
3. **逐 Gaussian 可编辑性图**：为每个 Gaussian 分别加权三项目标——目标几何、目标外观、源身份保留。
4. **可动画性保持目标**：在**未见过的姿态与表情**下保持渲染质量，**无需动画帧监督**。

---

## 技术方案

### 核心思想

| 监督来源 | 提供的信息 | 缺陷 |
|---------|-----------|------|
| 扩散编辑的渲染图 | 外观 | 视图特定 → 几何不一致 → 优化到错误形状 |
| **正面风格图 + 纹理网格** | 外观细节 + **显式几何参考** + **一致多视角监督** | 需要能产出配对网格的编辑流程 |

"风格化 + 网格"这个组合是关键创新：**网格提供多视角一致的几何先验**，正面图提供无法从网格得到的外观细节。

### 关键技术

| 技术 | 说明 |
|------|------|
| **逐 Gaussian 可编辑性图** | 三张图（或一组通道）：$E_{\text{geom}}, E_{\text{app}}, E_{\text{src}}$，分别控制几何、外观、源保留 |
| **加权目标** | 每个 Gaussian 按其可编辑性图决定被目标几何/外观拉动还是被源约束拉住 |
| **可动画性保持目标** | 在未见姿态/表情下约束渲染质量，避免"只在训练视角像" |
| **无动画帧监督** | 不需要目标角色的动画序列，降低数据要求 |

---

## 公式

```math
\mathcal{L} = \sum_j \Big(
\lambda_{\text{geom}}\, w^{\text{geom}}_j \big\| \mathbf{c}_j - \mathbf{c}^{\text{tgt}}_j \big\|^2
+ \lambda_{\text{app}}\, w^{\text{app}}_j \big\| \mathbf{s}_j - \mathbf{s}^{\text{tgt}}_j \big\|^2
+ \lambda_{\text{src}}\, w^{\text{src}}_j \big\| \mathbf{c}_j - \mathbf{c}^{\text{src}}_j \big\|^2
\Big)
```

其中 $(\mathbf{c}, \mathbf{s})$ 分别为 Gaussian 的位置/几何与外观（SH）参数，$w^{\cdot}_j$ 为逐 Gaussian 的可编辑性权重。

---

## 实验结论

- **数据集**: 多样化的目标角色
- **基线**: 基于扩散编辑渲染图监督的 4D Gaussian 头像风格化方法
- **结果**: 目标一致性与动画稳定性**优于**基线

---

## 局限性

- 依赖能产出**风格化图 + 配对网格**的编辑流程（前置成本）。
- 只在头部头像场景验证。
- 可编辑性图需要额外构造（人工或算法）。

---

## 相关工作

- [[2026-12-21-Flash4DGS-Sparse-4D-SH-Activation-Dynamic-GS]]
- [[2026-12-15-DAMN-GS-Decoupled-Appearance-Motion-Nonrigid-GS]]

---

## 实现建议

- **实现难度**: 中（核心是监督构造方式 + 逐 Gaussian 权重图）
- **预期性能**: 目标一致性、动画稳定性提升
- **适用场景**: 4D 头像风格化、虚拟形象定制、IP 角色迁移
- **给墨鱼丸的建议**: "**逐要素可编辑性图**"（把目标几何/目标外观/源保留解耦为三个独立权重场）是一个可迁移的**通用正则化结构**——它本质上是把**风格迁移中的多目标冲突**显式建模为通道权重。建议把这一结构抽成可复用模块，尝试用于 3DGS 的材质编辑 / relighting（此时三通道可对应 albedo / lighting / geometry）。
