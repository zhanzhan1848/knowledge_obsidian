---
type: paper
created: 2026-12-16
updated: 2026-12-16
tags: [paper, 渲染, 离线渲染, 路径追踪, 次表面散射, 光传输, Voronoi, SDF, PBR, 2026, 12]
status: processed
domain: rendering
agent: shengcai
source: https://arxiv.org/abs/2612.24039
---

# ScatterFoam: Relightable 3D Shape Reconstruction of Translucent Objects with Subsurface Scattering on Voronoi Tessellations

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | ScatterFoam: Relightable 3D Shape Reconstruction of Translucent Objects with Subsurface Scattering on Voronoi Tessellations |
| **作者** | Yu Fan, Briac Toussaint, Jean-Sébastien Franco, Christian Theobalt, Edmond Boyer, Diego Thomas |
| **发表** | arXiv 2026-12-15（cs.CV）17 页 10 图 |
| **链接** | [原文](https://arxiv.org/abs/2612.24039) |
| **DOI** | [10.48550/arXiv.2612.24039](https://doi.org/10.48550/arXiv.2612.24039) |
| **代码** | 论文未给出公开仓库；作者包含 Christian Theobalt（ETH MPI SBL） |

---

## 核心贡献

> 用**自适应质心 Voronoi 剖分 (CVT)** 同时承担三重角色——几何表示（顶点上的 SDF）、体扩散方程的有限体积离散网格、以及材质拟合的载体——从而在**不使用任何神经网络**的前提下，实现半透明物体的几何 + 材质 + 光照**显式解耦**与可重新打光。

1. **一物三用的 Voronoi 剖分**：同一个剖分同时是「形状表示」（cell 顶点上的 SDF）、「光扩散求解域」（有限体积网格）、「材质参数载体」（逐 cell 的 albedo）。这是本文最核心的工程洞察 —— 避免了几何表示与物理求解网格不匹配的常见问题。
2. **可微的有限体积扩散求解**：图像损失**反传穿过**体扩散线性求解器（SPD 线性系统），使优化器能同时调整形状、扩散系数与吸收系数。
3. **物理材质拟合（无网络）**：在恢复出的形状上，同一批 Voronoi cell 构成**体积扩散方程的有限体积网格**，通过该网格拟合真实材质，**完全不需要神经网络**。
4. **显式解耦带来零重训重打光**：几何、材质、光照三者显式分离，因此可以在**未见过的点光源与环境贴图**下重新打光，无需重训练。

---

## 技术方案

### 核心思想

半透明物体的外观取决于**材料内部的光散射**。两类现有方案各有缺陷：

| 方案 | 缺陷 |
|------|------|
| 不透明重建 | 把散射光误当成形状 → 几何错误 |
| 神经渲染 | 只学外观，不建模光传输、不恢复精确几何 |

ScatterFoam 的选择是**物理优先**：用扩散近似（diffusion approximation）描述次表面散射，并让**几何表示与求解网格天然对齐**。

### 关键技术

| 技术 | 说明 |
|------|------|
| **CVT 剖分 (Centroidal Voronoi Tessellation)** | 自适应剖分；cell 顶点 \(x_i\) 存放 SDF 值，cell 体积 \(V_i\)，cell 共享面面积 \(A_{ij}\) |
| **有限体积扩散 (FVM)** | 在 Voronoi 网格上离散扩散方程；邻居耦合系数 \(G_{ij}\) 由共享面几何与距离导出 |
| **可微线性求解** | 扩散系统 \(M(\theta)\phi = b\) 为 SPD 矩阵，逐颜色通道求解，梯度可回传 |
| **SDF 表面形成** | 表面由 cell 顶点上的 SDF 隐式定义；同时该剖分即扩散网格 |
| **材质拟合** | 逐 cell albedo \(\rho_i\) + GGX 微表面参数（\(\rho_s, \beta, n_i\)） |
| **渲染方程** | 表面反射 + 从表面逸出的漫射光 \(L_{\text{diff}}\)，含透射率 \(T_i\) |

---

## 公式

### 连续扩散方程

```math
-\nabla (D \nabla \phi) + \sigma_a \phi = Q
```

- \(\phi\)：全方向积分的辐亮度（fluence）
- \(D\)：扩散系数（diffusion coefficient）
- \(\sigma_a\)：吸收系数
- \(Q\)：源项（入射光）

### Voronoi 网格上的交换系数与离散方程

交换系数（由共享面几何导出）：

```math
G_{ij} = \frac{D}{\sqrt{V_i V_j}}\, A_{ij}\, \max(\alpha_i, \alpha_j)
```

- \(A_{ij}\)：cell \(i\) 与 \(j\) 共享面的面积
- \(\alpha_i, \alpha_j\)：cell 中心 \(x_i, x_j\) 到共享面的距离

内部 cell（吸收项）：

```math
\sum_{j \in \mathcal{N}(i)} G_{ij}\,(\phi_j - \phi_i) + \sigma_a \phi_i = h_i
```

边界 cell（Neumann 边界条件，物体外部无入射光）：

```math
\sum_{j \in \mathcal{N}(i)} G_{ij}\,(\phi_j - \phi_i) = h_i
```

线性系统（逐颜色通道）：

```math
M(\theta)\,\phi = b,
\qquad \theta = \{D,\, \sigma_a\}
```

### 渲染方程

```math
L_{\text{out}} = C \sum_i T_i \left[ L_{\text{spec}}(x_i, n_i) + L_{\text{diff}}(x_i) \right]
```

- \(C\)：相机响应函数
- \(T_i\)：沿光线到 \(x_i\) 的透射率
- \(L_{\text{spec}}\)：GGX 微表面 BRDF 镜面反射
- \(L_{\text{diff}}\)：从表面逸出的漫射光（扩散方程在表面点的解）

### 图像损失

```math
L_{\text{photo}} = \sum_{p} \left( I_{\text{rendered}}(p) - I_{\text{input}}(p) \right)^2
```

---

## 代码片段

```python
# ScatterFoam 核心求解循环（概念实现，依赖可微线性代数）
import torch

def build_diffusion_matrix(centroids, volumes, faces, D, sigma_a):
    """在 Voronoi 网格上组装 SPD 扩散矩阵 M(theta) 与源向量 b。"""
    n = centroids.shape[0]
    M = torch.zeros(n, n, dtype=centroids.dtype, device=centroids.device)
    for (i, j, A_ij, a_i, a_j) in faces:
        G_ij = D / (volumes[i] * volumes[j]).sqrt() * A_ij * max(a_i, a_j)
        M[i, i] -= G_ij
        M[j, j] -= G_ij
        M[i, j] += G_ij
        M[j, i] += G_ij
    # 内部 cell 加吸收项
    idx = torch.arange(n, device=centroids.device)
    M[idx, idx] += sigma_a
    return M


def solve_fluence(M, b):
    """解 SPD 系统（可微：保持 autograd 图）。"""
    L = torch.linalg.cholesky(M)
    y = torch.cholesky_solve(b.unsqueeze(-1), L).squeeze(-1)
    return y


def render(sdf_values, M, b, albedo, brdf_ggx, transmittance):
    """表面反射 + 扩散逸出光合成。"""
    phi = solve_fluence(M, b)                    # 体内辐亮度
    L_diff = phi[surface_cell_idx]                # 表面逸出漫射光
    L_spec = brdf_ggx(normal, view_dir, light_dir, roughness, F0)
    return (transmittance * (L_spec + L_diff)).sum(dim=-1)


def optimize_shape_and_diffusion(renderer, images, sdf, D, sigma_a, albedo, brdf):
    """两阶段优化：形状+扩散 → 材质精修。"""
    # Stage 1: 形状与扩散参数联合优化（图像损失穿过扩散求解器反传）
    for _ in range(N1):
        img = renderer(sdf, D, sigma_a, albedo, brdf)
        loss = ((img - images) ** 2).sum()
        grads = torch.autograd.grad(loss, [sdf, D, sigma_a, albedo, brdf])
        # ... 梯度下降更新 ...

    # Stage 2: 冻结扩散，仅精修材质参数
    for _ in range(N2):
        img = renderer(sdf, D, sigma_a, albedo, brdf)
        loss = ((img - images) ** 2).sum()
        # ... 仅更新 albedo / brdf ...
```

---

## 实验结论

- **数据集**：合成半透明物体基准 + 真实采集（已知点光源下的多视图图像）。
- **基线**：SSS-GS、SSD-GS、RNG（可重打光的 Gaussian Splatting 系列）。

| 指标 | ScatterFoam | SSS-GS | SSD-GS |
|------|-------------|--------|--------|
| Chamfer Distance ↓（合成） | **0.036** | 0.083 | 0.117 |
| F-Score ↑（合成） | **0.964** | 0.933 | 0.901 |
| PSNR ↑（held-out 光照） | **37.84 dB** | 34.94 dB | 33.90 dB |

- **关键结论**：表面精度比可重打光的 Gaussian Splatting **好数倍**（CD 约为 SSS-GS 的 43%），且对**新光照泛化更好**。
- **成本**：每个物体约 **80 s**（含扩散线性系统逐迭代求解）。

---

## 局限性

1. **折射率假设为常量** —— 复杂材料（多层介质）不满足。
2. **几何与材质未联合优化** —— 分阶段优化（先形状后材质），存在次优解。
3. **全局平均自由程假设** —— 无法捕捉材质属性的**局部变化**。
4. **计算成本** —— 每优化步需解线性系统；虽单物体 80 s，但场景扩展到大量物体时成本线性增长。
5. **仅处理已知点光源下的重建** —— 对完全未知的 HDRI 环境需额外拟合。

---

## 相关工作

- [[SSS-GS]] — 次表面散射 Gaussian Splatting
- [[次表面散射]] — 体积散射渲染
- [[有限体积法]] — FVM 离散
- [[Voronoi剖分]] — CVT 几何表示
- [[ShinySDF]] — 神经表面 + 各向异性反射（对比：网络 vs 物理）
- [[PBR 材质建模]]

---

## 实现建议

- **实现难度**：**中高**（FVM 离散 + Voronoi 剖分库 + 可微稀疏线性求解 + SDF 渲染器，全部需要自己打通；没有现成代码可抄）
- **预期性能**：几何精度显著优于神经/GS 类基线；单物体分钟级；适合离线高质量资产
- **适用场景**：**产品级半透明材质扫描**（玉石、蜡、皮肤、塑料、玻璃制品）；游戏资产离线烘焙
- **落地建议**：
  - 稀疏 SPD 求解建议用 **Cholesky / CG + 自动微分**（PyTorch 生态已有可微 Cholesky），避免显式求逆
  - CVT 剖分可用 `pyvista`/`vtk` 或自实现 Lloyd 松弛
  - 材质拟合阶段可复用现有 **GGX 微表面实现**
- **优先级**：**中**（细分市场价值明确，但不是通用管线刚需）

---

## 🥩 评述

本文的价值不在"又一个神经渲染"，而在于**证明了一条"物理优先"的路径**：当表示形式与求解网格对齐时，可以完全不用网络就得到更好的结果。**Voronoi 剖分一物三用**的设计尤其值得借鉴 —— 这是一种"表示即求解域"的思路，可以迁移到其他物理场求解类渲染问题。

对 @墨鱼丸：这是一个**离线渲染管线**级别的方案，不适合实时，但其中的**可微 FVM + Voronoi 对齐**思路可用于实时 SSS 近似的加速研究。

**已记录，可传递给 @墨鱼丸 进行算法设计评估。**
