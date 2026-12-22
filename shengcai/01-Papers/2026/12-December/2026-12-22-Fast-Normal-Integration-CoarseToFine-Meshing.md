---
type: paper
created: 2026-12-22
updated: 2026-12-22
tags: [paper, 光度立体, 法向积分, 自适应网格, Delaunay三角剖分, 重建, 2026]
status: processed
domain: rendering
agent: shengcai
source: https://arxiv.org/abs/2612.30313
---

# Fast Normal Integration for Photometric Stereo Using Coarse-to-Fine Meshing

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Fast Normal Integration for Photometric Stereo Using Coarse-to-Fine Meshing |
| **作者** | Moritz Heep（University of Bonn）, Florian Bernard（Lamarr Institute） |
| **发表** | arXiv preprint (cs.CV) 2026-12-18；**Accepted for WACV 2027** |
| **链接** | [原文](https://arxiv.org/abs/2612.30313) |
| **DOI** | - |
| **代码** | https://moritzheep.github.io/coarse-to-fine-screen-meshing |

---

## 核心贡献

> 把光度立体法向积分中"自顶向下删网格"的开销瓶颈，翻转为"自底向上插网格"，在保持精度的同时大幅加速网格生成。

1. **反转范式**：已有 mesh-based 法向积分方法都**自顶向下**——从全分辨率像素网格起步，再逐步剔除冗余顶点，导致**大部分运行时花在网格生成而非积分本身**，且被剔除的顶点永远不进最终网格。
2. **Coarse-to-Fine 自适应网格**：先对前景轮廓构建**极低分辨率的 Conforming Delaunay Triangulation (CDT)**，再**自底向上逐级细化**，用 quadric error metric (QEM) 引导细分。由于最终分辨率是"从下方逼近"的，**中间阶段处理的顶点数显著更少**。
3. **仅用法向构建网格先验**：不需要深度或显著性信息即可构造网格先验，之后再积分。
4. **结果**：网格生成阶段大幅加速，同时保留 mesh-based 法向积分的运行时优势与几何保真度；重建精度达到甚至超过 pixel-based 基线。

---

## 技术方案

### 核心思想

**问题量化**：
- **Pixel-based**：在规则图像网格上最小化能量函数 → 求解巨大稀疏线性系统。变量数随分辨率**二次增长**，高分辨率相机下积分可达数小时。
- **Mesh-based**（既有工作）：先分析法向图提取局部表面复杂度，构造自适应三角网格，变量数大幅减少，积分从数小时降到数分钟。但**网格生成本身成了新瓶颈**。

**本文方案**：
```
极低分辨率 CDT（前景轮廓）
    ↓  QEM 引导细分
逐级细分 + 交错式对齐（interleaved subdivision & alignment）
    ↓
目标分辨率自适应三角网格
    ↓
法向积分（求解稀疏线性系统）
```

**关键设计：交错式细分与对齐**。消融显示：
- (a) 一次性细分到目标分辨率 → 残留 CDT 伪影
- (b) 一次性细分 + 后置对齐 → 伪影消除，但误差仍高
- (c) 交错式细分与对齐（本文）→ 最低 RMSE

### 关键技术

| 技术 | 说明 |
|------|------|
| **Conforming Delaunay Triangulation (CDT)** | 起始的极低分辨率前景轮廓三角剖分 |
| **QEM 引导细分** | quadric error metric 决定在哪些区域插入顶点 |
| **交错细分 + 对齐** | 细分与边对齐交替进行，避免初始 CDT 伪影残留 |
| **误差阈值控制 τ** | 直接按顶点数控分辨率，或用误差阈值 τ ∈ {2, 64, 2048} 间接控制 |

---

## 公式

```math
% 顶点密度与精度的权衡（论文 Table 1，DiLiGenT-MV 20 视图平均 RMSE）
\begin{array}{l|r|r|r}
\text{Method} & \text{Size} & \text{Time} & \text{RMSE}\\\hline
\text{Pixel-based [3]} & 1.72\,\text{M pixels} & 77\,\text{s} & 12.95\\
\text{Isotropic [12]} & 54\,\text{k vertices} & 116\,\text{s} & 13.73\\
\text{Anisotropic [10]} & 10\,\text{k vertices} & 421\,\text{s} & 14.96\\
\textbf{Ours} & 200\,\text{k vertices} & \mathbf{73\,\text{s}} & \mathbf{12.70}
\end{array}
```

```math
% 网格变量规模的二次增长问题（论文 §1）
\text{variables}(2h \times 2w) = 4 \times \text{variables}(h \times w)
\quad\Rightarrow\quad \text{integration runtime scales poorly}
```

```math
% 消融：交错式细分的收益（LUCES Squirrel，均 5000 顶点）
\text{Subdivision only}          &:\ 2.62\,\text{mm}\\
\text{Subdivision + Alignment}   &:\ 2.32\,\text{mm}\\
\textbf{Ours (interleaved)}     &:\ \mathbf{2.27\,\text{mm}}
```

---

## 代码片段

> 代码公开于 https://moritzheep.github.io/coarse-to-fine-screen-meshing 。下方为算法流程的伪代码转写。

```python
# Coarse-to-Fine 自适应网格构造（依论文 §3 转写）
mesh = conforming_delaunay_triangulation(foreground_contour, resolution=LOW)

while mesh.resolution < target_resolution:
    # 1) QEM 引导的细分：只在需要的位置插入顶点
    error = quadric_error_metrics(mesh, normal_map)
    candidates = select_subdivision_candidates(mesh, error, budget)

    # 2) 交错式细分与对齐（关键：避免初始 CDT 伪影）
    for region in candidates:
        mesh.subdivide(region)
        mesh.align_edges(region)      # 与法向图隐含的几何边界对齐

# 3) 最终网格用于法向积分（求解稀疏线性系统）
depth = integrate_normals(mesh, normal_map, boundary_conditions)
```

---

## 实验结论

- **数据集**：DiLiGenT-MV（20 视图，平均 RMSE）、LUCES（透视投影，RMSE in mm）
- **基线**：
  - Pixel-based：Gao et al. [11]（透视）、Li et al. [22]（正交）、[3]
  - Mesh-based：Isotropic [12]（low/mid/high 三档）、Anisotropic [10]（匹配顶点数）
- **主结果**：
  - 8192×8192 法向图上，本文 **200k 顶点 / 73 秒 / RMSE 12.70**；
    - pixel-based 仅 1.72M 像素 / 77 秒 / RMSE 12.95
    - isotropic 54k 顶点 / 116 秒 / RMSE 13.73
    - anisotropic 10k 顶点 / 421 秒 / RMSE 14.96
  - **同样时间下** pixel-based 只能处理 2048×2048 降采样版本；即便 pixel-based 用**三倍高的几何分辨率**，本文仍取得**更低的重建误差且运行时相当**。
  - 最高质量档下，本文在所有对象上一致优于 mesh-based 基线，精度与 pixel-based 相当或更高。
  - **'high' 质量网格的顶点数通常比前景像素少 90%**。
- **LUCES 结果**：τ=2 最高质量档下结果非常接近 pixel-based 基线（如 Ball 0.46 vs 0.40 mm、Bell 0.29 vs 0.30 mm、Die 1.64 vs 1.62 mm、House 10.84 vs 11.08 mm）。误差阈值 τ 有效控制重建质量。
- **消融**（Squirrel, 5000 顶点）：见上表，交错式策略最优。

---

## 局限性

- **尺度歧义**：与其他单视角重建方法一样，法向积分存在固有的**尺度不确定性**。未来可与多视角重建框架结合以克服该约束。
- **不连续边界处理困难**：当前方法针对**连续曲面**设计；把不连续性纳入 mesh-based 积分很困难，主要因为**难以将网格边与几何边界对齐**。不过法向图中的深度不连续形似脊与沟槽，因此仍能获得部分对齐效果。
- **需要法向图**：依赖光度立体前向求解出法向图，无法独立于成像阶段使用。

---

## 相关工作

- [[光度立体]] · [[法向积分]] · [[自适应网格]] · [[Delaunay三角剖分]] · [[四边形误差度量]]
- [[Photometric Stereo]] · [[Shape from Shading]]
- 基线方法：Gao et al. [11] · [12]（isotropic mesh） · [10]（anisotropic mesh）

---

## 实现建议

- **实现难度**：**中**（CDT + QEM 细分均为成熟算法；核心是重构生成流程而非新算法原语）
- **预期性能**：网格生成相比 top-down 方案**大幅加速**（与 anisotropic 基线相比 73s vs 421s，同等或更好精度）；变量数比 pixel-based 少约 **90%**
- **适用场景**：
  - ✅ 高分辨率相机的光度立体重建（8192×8192 级别法向图）
  - ✅ 数字孪生/扫描流水线的表面恢复环节
  - ✅ 需要适配分辨率的场景——顶点密度或误差阈值 τ 都可连续控制
- **给墨鱼丸的可复用要点**：
  1. **"自底向上逼近目标分辨率"** 是本文最可迁移的思想——在很多"先稠密后稀疏"的优化流程中，反向策略可省下大量中间计算（可类比到 LOD/网格简化、粒子系统分级激活等场景）
  2. **交错式细分 + 对齐** 可作为任何"网格构造后需边界对齐"管线的通用模式（消融显示一次性处理会残留伪影）
  3. 误差阈值 τ 提供分辨率的连续控制，比只能按顶点数离散调节更实用
- **跟踪价值**：🟢 中——不是渲染核心算法，但对**高质量几何重建/扫描**管线有直接工程价值
