---
type: paper
created: 2026-12-08
updated: 2026-12-08
tags: [paper, 网格处理, 表面重建, 八叉树, 双轮廓化, VAE, 可微几何]
status: processed
domain: geometry
agent: wawaicai
source: https://arxiv.org/abs/2612.08339
---

# Adaptive Octree Contouring for Scalable High-Fidelity Mesh Representation

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Adaptive Octree Contouring for Scalable High-Fidelity Mesh Representation |
| **作者** | Koushlendra Singh Jadon, Christopher May, Philip Becker-Ehmck, Botond Cseke, Jörg Franke, Sebastian Reitelshöfer（FAU Erlangen-Nürnberg & Volkswagen AG） |
| **发表** | arXiv:2612.08339v1 [cs.CV] 2026-12-04（cs.GR 交叉） |
| **链接** | [原文](https://arxiv.org/abs/2612.08339) |
| **DOI** | - |
| **代码** | -（论文未给出明确仓库；项目页待确认） |

---

## 核心贡献

> 用「自适应八叉树 + 无标量场的 dual contouring」替代统一体素网格，把网格压缩表示的分辨率上限从 2048³ 推到 16384³，同时活跃体素和输出面片数大幅下降。

1. **AOC 表示**：无场（field-free）的自适应八叉树表示。每个叶子只存 20 个数值的 leaf token，靠跨层级 dual contouring 闭式重建网格，**无需任何标量场、无需 marching cubes**。
2. **两级细分判据**：拓扑判据（cell 内不连通曲面片数 $K_c > 1$）+ 几何判据（QEF 归一化残差 $r_c > \tau$，以 cell 宽度为单位）。相比 OAT 只做 quadric error，额外加入拓扑判据且阈值与物体尺寸解耦。
3. **AOC-VAE**：复用预训练 Trellis-2 稀疏卷积主干（512³→128³ 三段），外加八叉树 ingest funnel 与 refinement cascade，在 **2048³** 上自编码并保持原八叉树结构。

---

## 技术方案

### 核心思想

统一体素网格的根本问题是：**所有表面体素都必须存在 finest resolution**，与该处含有多少几何无关。AOC 把分辨率预算改为**按需分配**——只有当一个 cell 内含多个曲面片、或一个顶点无法在阈值内拟合该曲面时才细分。

这带来两个直接收益：
- 网格编码/解码完全**闭式、无学习组件**，可用梯度反传（anchor 可微）；
- VAE 版本比 Trellis-2 输出面片数少 2.6–3.8 倍，同时精度更高。

### 关键技术

| 技术 | 说明 |
|------|------|
| **双轮廓化 dual contouring** | Dual Contouring (Ju et al.) 用 Hermite 数据（边交点 + 法向）恢复尖锐特征 |
| **自适应八叉树** | cell 级别 $\ell_c$，宽度 $h_c = s \cdot 2^{-\ell_c}$，s=1（归一化立方体 $[-s/2, s/2]^3$） |
| **QEF 残差判据** | 三角面片平面拟合的面积加权 RMS 距离，以 cell 宽度归一化 |
| **Leaf token (20 值)** | $[b_c, a_c, n_c, \phi_c, u_c]$：leaf 标志、锚点 anchor(3)、法向(3)、12 条边的符号、unresolved 标志 |
| **Cross-level dual polygons** | 跨层收集 + walk-up 到覆盖 leaf，闭式生成过渡面片 |
| **Face balance** | 共享面的 leaf 级别差 ≤ 1（解码器需要） |
| **Piercing pass** | 修复混合接点处粗 leaf 锚点越过细 leaf 导致的折叠自交 |
| **Flux baking** | 修复「掠射」leaf（表面沿边走而非穿越）导致的孔洞 |
| **Trellis-2 主干复用** | 稀疏卷积 shape VAE，128³ latent |
| **Structure plan** | 仅由 cell 坐标算出，teacher forcing 退化为 gather |

---

## 公式

```math
# QEF 与归一化残差
E_c(x) = \sum_{i \in I_c} w_i \left\| \nu_i^\top (x - p_i) \right\|^2
r_c^2 = \frac{E_c(x_c^\star)}{h_c^2 \sum_{i \in I_c} w_i}

# 细分判据（Eq. 1）：拓扑 OR 几何
split(c) \iff \ell_c < \ell_{max} \;\land\; (K_c > 1 \;\lor\; r_c > \tau),  \tau = 0.05

# Leaf token 定义
t_c = [b_c, a_c, n_c, \phi_c, u_c] \in \mathbb{R}^{20}

# 法向与第一基本形式（用于 UV 域曲率度量，AtlasField 论文）
J_x = [\partial_u x, \partial_v x], \quad
n = \frac{\partial_v x \times \partial_u x}{\|\partial_v x \times \partial_u x\|}, \quad
G = J_x^\top J_x
```

**关键设计点**：$r_c$ 以 cell 宽度为单位归一化，因此阈值 $\tau$ 与物体尺度无关——这是相对 Adaptive OCNN（平面片判据）和 OAT（quadric error 判据）的改进。

---

## 代码片段

```python
# 编码核心逻辑（Algorithm 1 伪代码化）
def encode(mesh, l0, lmax, tau=0.05):
    # 1. 归一化到 [-s/2, s/2]^3
    cells = seed_base_cells(mesh, l0)          # 精确 triangle-box 测试
    for c in cells:
        while c.level < lmax and should_split(c):
            c.children = split_and_prune_empty(c.children, mesh)  # 8 叉子，丢弃无表面子节点
            c = advance(c)
    # 2. Face balance：最粗优先拆分直到共享面 leaf 级别差 <= 1
    balance_faces(tree)
    # 3. 每个 leaf 裁剪三角面片并拟合 anchor / normal / 12 边符号
    for leaf in tree.leaves:
        leaf.anchor  = fit_enhanced_qef(leaf, clip_triangles(leaf))
        leaf.normal  = area_weighted_mean_normal(leaf)
        leaf.signs   = edge_crossing_signs(leaf)     # 仅依赖 triangle winding
    # 4. 两处修正
    piercing_pass(tree)     # 修复 hybrid junction 折叠
    flux_baking(tree)       # 修复 grazing leaf 孔洞
    return sorted_leaf_tokens(tree)   # 按 level + 坐标排序

# 解码核心逻辑（Algorithm 2）
def decode(leaf_tokens):
    for leaf in leaf_tokens:
        if leaf.b: continue                     # 非 leaf 跳过
    for edge in active_edges(leaves):          # 符号非零的边
        cells = gather4(edge.level)            # 同层四格
        for missing in cells:
            cells[missing] = walk_up(missing)  # 上溯到覆盖它的更大 leaf
        anchors = [leaf.anchor for leaf in cells]
        poly = polygon_from_anchors(anchors)   # 3+ anchor 才成面
        face = orient_by_sign(poly, edge.sign)
        tris = triangulate_non_folding_diag(poly)
    return indexed_mesh(vertices, tris)
```

---

## 实验结论

- **数据集**: Toys4K（105 类，VAE 用每类 5 个共 525 个）、Dora-bench（1850 个 ABO/GSO/Meta 物体，500 条子集）、Objaverse-XL（500 个，消融用）
- **基线**: O-Voxel [Trellis-2]、FCT (Faithful Contouring)、SparseFlex、SparseFlex†、Trellis-2
- **结果**:
  - AOC 512/2048 相对 O-Voxel 1024³ / FCT 1024³：CD / HD95 / HD99 全面更优，token 数 **0.35×**，输出面片 **0.34×**，自交面积低一个数量级
  - 缩放性：网格 token 随分辨率**二次增长**（2048³→16384³ 需 64× token），而 AOC 只需 **4.4×**
  - AOC 1024/8192：CD 达 O-Voxel 1536³ 的 **0.43×**、FCT 2048³ 的约 1/3，HD99 与法向偏差为所有设置最低
  - 自交面积缩减：AOC 512/2048→1024/8192 缩至 **0.32×**，对比 O-Voxel 0.87×、FCT 0.55×
  - VAE (AOC-VAE, 512/2048, 128³ latent) vs Trellis-2：CD 低 **27.1%**（Toys4K）/ **35.0%**（Dora-bench），MD 低 **63.2%** / **52.0%**
  - 消融：关闭残差判据使平均 CD 上升 **34.6%–43.9%**（仅省 ≤4.0% token）；τ 从 0.05 收紧到 0.00625 使 CD 再降 16.6%–22.3%，代价是 token +6.4%–11.7%

---

## 局限性

- AOC-VAE 重建**仍含孔洞与错误连接的三角面**，尤见于不同尺寸 leaf 之间的面片（对解码误差天然更敏感）
- leaf token 仅 20 值，编码器仍需 exact triangle-box test（O(N) 级别），大网格编码时间线性增长
- 仅实现 VAE（自编码），**flow-based 生成留作未来工作**
- 输入非水密也可（无需 inside/outside 标签），但 unresolved 标记仍存在（ℓmax 处仍含多片曲面或折叠）
- 论文未提供开源代码链接

---

## 相关工作

- [[2026-12-08-Adaptive-Octree-Contouring-AOC]] — 本文
- [[AtlasField-连续图集场参数化]] — UV 域连续场 + 度量引导网格化（互补路线）
- [[2026-12-08-LE-Filter-点云去噪]]
- [[Dual-Contouring-无场表面重建]] — 方法学根源
- [[Trellis-2-稀疏结构化体素生成]] — 被复用的主干
- [[Octree-渐进式网格压缩]]

---

## 实现建议

- **实现难度**: **高**。编码器需要 exact triangle-box 相交测试、QEF 求解、增强 QEF anchor 拟合、边符号提取、piercing/flux baking 两种修正，以及跨层 walk-up 收集逻辑。算法本身无学习组件，可独立实现。
- **预期性能**: 解码是闭式的，复杂度大致 O(活跃边数 × 邻域常数)，远低于 marching cubes 的 O(格子数)；编码主要开销在 triangle-box 测试与 QEF 求解。
- **适用场景**:
  1. 高分辨率网格压缩/传输（远超 2048³ 的表面细节保留）
  2. 生成式 3D 的几何主干替换（面片数大幅下降 → 管线更快）
  3. CAD/游戏资产管线的网格压缩中间格式
  4. 需要**可微**网格表示的场景（anchor 可微，VAE 可训）
- **数值稳定性**: QEF 求解需注意病态矩阵（平面片共面时 $x_c^\star$ 不唯一）——需加正则项；$\tau$ 用 cell 宽度归一化是重要的稳定性设计
- **开源参考**:
  - libigl: `igl::winding_number`, `igl::signed_distance`, `igl::quadric`（QEF 相关）
  - 双轮廓化实现可参考 `manifold` (Google) 的 DualContouring 与 `vcglib`
  - 论文对比基线：Trellis-2、O-Voxel、FCT、SparseFlex
