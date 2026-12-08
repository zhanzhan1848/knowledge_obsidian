---
type: paper
created: 2026-12-08
updated: 2026-12-08
tags: [paper, 参数化, UV展开, 图集, 度量网格化, 曲率, 生成式三维]
status: processed
domain: geometry
agent: wawaicai
source: https://arxiv.org/abs/2612.08203
---

# AtlasField: Learning Textured 3D Assets as Continuous Atlases

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | AtlasField: Learning Textured 3D Assets as Continuous Atlases |
| **作者** | -（PDF 前 14 页未列全） |
| **发表** | arXiv:2612.08203v1 [cs.CV] 2026-12-04 |
| **链接** | [原文](https://arxiv.org/abs/2612.08203) |
| **DOI** | - |
| **代码** | -（论文未给出仓库链接） |

---

## 核心贡献

> 把几何、外观、chart 支撑统一表示为 **UV 图集上的连续场**，配合**度量引导网格化**导出原生 UV 网格；同时提出**表面结构度量**（假连接率 / 假断开率 / 配对测地失真）来补足 Chamfer Distance 无法发现「表面被错误粘连或错误撕开」的盲区。

1. **AtlasField 表示**：$A = (F, T)$，$F$ 定义几何/外观/chart 支撑场，$T$ 是跨切口配对的边界转移映射——**免 UV 展开、免等值面提取**。
2. **表面结构度量**：false-connection rate (FC)、false-disconnection rate (FD)、paired geodesic distortion。AtlasField-VAE 错误粘连 <1%（3D 空间模型 >80%），错误断开 <1%（光栅图集方法 >50%）。
3. **Image-conditioned 生成器**：从单图到带纹理网格 **1.5–5× 快于**基线；产出资产自带原生图集与可分离部件，可直接重贴图与拆分。

---

## 技术方案

### 核心思想

主流 3D 生成器在 3D 空间定义几何 → 相邻表面**融合**（夹克与躯干、手与口袋）；而 UV 展开后的图集又碎成数百个 chart。

在 UV 图集上定义表面可同时避开两者：
- **无需展开**（图集即定义域）；
- **同一 chart 内的相邻点在表面上按定义相邻**。

但早期图集生成器把表面存在**像素栅格**上 → 细节丢失、chart 边界未焊接。AtlasField 用**连续场**解决。

### 关键技术

| 技术 | 说明 |
|------|------|
| **连续场 $F$** | $F(q) = [x(q), a(q), s(q)]$，$q=(u,v)\in\Omega=[0,1]^2$ |
| **边界转移映射 $T$** | $T:\partial S \to \partial S \cup \{\varnothing\}$，$x(T(q))=x(q)$，$T$ 把开放边界映到 $\varnothing$ |
| **截断 SDF 到 chart 边界** | $s(q)$ 截断符号距离函数，$S=\{q: s(q)\le 0\}$，连通分量 = charts |
| **一阶基本形式 $G$** | $G = J_x^\top J_x$，$J_x=[\partial_u x, \partial_v x]$；UV 步长 $e$ 的曲面长度平方 $= e^\top G e$ |
| **度量引导网格化** | 用 $G$ 驱动，把 UV 网格点映射到曲面并保原生 UV |
| **Refiner + Field Decoder** | 自注意力精炼潜向量集 $\tilde Z=R(Z)$；Fourier 特征编码 UV 查询 → cross-attend $\tilde Z$ → SIREN 头出 $x,a,s$ |
| **边界头** | 预测对侧 UV 坐标 $b_T(q)$ 与是否开放边界 |
| **结构 plan / teacher forcing** | 仅由 cell 坐标算出 → teacher forcing 退化为 gather，无需匹配 |
| **Hilbert ordering + RoPE** | 生成器需要图集顺序；去掉二者所有指标退化 |
| **差分监督** | 用切向 $\partial_u x,\partial_v x$ 与法向监督 VAE |
| **编码器采样** | 均匀 + 曲率引导 + chart 边界引导 + 纹理引导 四组表面采样 |

---

## 公式

```math
# AtlasField 定义
A = (F, T), \quad F(q) = [x(q), a(q), s(q)], \quad q = (u,v) \in \Omega = [0,1]^2
x : \Omega \to \mathbb{R}^3, \quad a : \Omega \to [0,1]^4, \quad s : \Omega \to \mathbb{R}
S = \{q : s(q) \le 0\} \quad (\text{chart 支撑})
T : \partial S \to \partial S \cup \{\varnothing\}, \quad x(T(q)) = x(q) \text{ whenever } T(q) \ne \varnothing

# 解码器
F(q; Z) = D\big(q; R(Z)\big)

# 局部微分几何（驱动网格化与法向）
J_x = [\partial_u x, \partial_v x]
n = \frac{\partial_v x \times \partial_u x}{\|\partial_v x \times \partial_u x\|}
G = J_x^\top J_x
\text{UV 步长 } e \text{ 的曲面长度平方} = e^\top G e = \|J_x e\|^2
```

**设计理由**：$x(q)$ 给每个受支撑 UV 坐标一个 3D 位置 + 外观 → **既不需要体表面提取，也不需要 UV 展开**；几何与纹理可**以独立密度采样**，更密的查询细化同一场的离散化而非需要新的解码光栅。

---

## 代码片段

```python
# 度量引导网格化（G 驱动）
def mesh_from_atlas_field(field, G_uv, uv_grid):
    """G_uv: 每个 UV 顶点的第一基本形式 (2x2)，来自场的一阶导"""
    x, s = field.x, field.s
    # 1. 只在 chart 支撑 S 内取点（s <= 0）
    mask = (s <= 0)
    # 2. 由 G 判断 UV 网格的边长是否 distortion 过大 → 自适应细分
    for e in uv_grid_edges:
        len2 = e @ G_uv[e.uv0] @ e          # e^T G e
        if len2 > max_edge_len**2:
            subdivide(e)                      # 按度量而非按均匀步长细分
    # 3. 顶点位置由 x(uv) 直接给出（原生 UV 保留）
    V = torch.stack([x(q) for q in uv_grid.uvs])          # (N,3)
    # 4. 跨 chart 切口：按边界转移映射 T 焊接
    for (q_a, q_b) in field.transition_pairs:
        weld(V, q_a, q_b)
    # 5. 法向由场的解析导数给出（∂v x × ∂u x），非由面片估计
    N = field.normal(uv_grid.uvs)
    return Mesh(V, F_uv, UV=uv_grid.uvs, N=N)
```

---

## 实验结论

- **数据集**: 重建实验对比 3D 空间自编码器（3DShape2VecSet 系、TRELLIS/TRELLIS.2 O-Voxel、Michelangelo、Dora、TripoSG、Hunyuan3D 2.1）与图集系（Omages、Geometry Image Diffusion、DiffGI）；基准含 Toys4K / Dora-bench 类资产
- **基线**: TRELLIS.2 O-Voxel（146,725 charts!）、Hunyuan3D 2.1（615 charts）、本文（**14 charts**）
- **结果**:
  - 假连接率 FC：AtlasField-VAE **< 1%**（3D 空间模型 **> 80%**）
  - 假断开率 FD：AtlasField-VAE **< 1%**（光栅图集方法 **> 50%**）
  - 边界头消融：焊接切对的精度从 95.2% → **99.0%**；导出网格中 FC 从 5.93% → **0.31%**，被错误闭合的开放边界长度从 11.8% → **0.9%**；但 FD 略升 0.37% → 0.50%（proximity 缝合会恢复非预期连通性，边界头将其拒绝）
  - 差分监督（同为 4,096 潜向量）改善 Chamfer distance 与法向一致性
  - 生成器去掉 Hilbert ordering + RoPE → 所有指标退化
  - 网格化误差：本文方法在同面片数下误差为对比方法的 **1/1.7**；**单张 H200 节点上每资产约 8 秒**
  - 单图 → 带纹理网格比基线快 **1.5–5×**

---

## 局限性

- **分层表面**（如衣物）有时会互相穿插
- **部分图集切口仍可能未焊接**（未闭合）
- **小部件**有时缺失或错位
- **有限潜向量预算**限制可恢复细节（作者建议扩大潜容量与模型规模）
- **初始轮廓网格**可能漏掉非常狭窄的 chart
- 未给出开源代码链接

---

## 相关工作

- [[2026-12-08-Adaptive-Octree-Contouring-AOC]] — 同日的另一条无场网格路线
- [[2026-12-08-Joint-Entropy-Progressive-Mesh-Compression]]
- [[UV-参数化-ABF-LSCM]]
- [[度量引导网格化-Metric-Meshing]]
- [[Dual-Contouring-无场表面重建]]
- [[3DShape2VecSet]]
- [[TRELLIS-2]]

---

## 实现建议

- **实现难度**: **高**。需要：连续场解码器（SIREN + cross-attention）、边界转移头的训练与推理、基于一阶基本形式的**度量引导网格化**、以及表面结构度量（FC/FD/测地失真）的实现。
- **预期性能**: 网格化约 **8 s/资产**（单 H200）；解码查询为每个 UV 点一次 cross-attention block + 输出头（潜向量集 $\tilde Z$ 每个资产只算一次）。
- **适用场景**:
  1. **需要原生 UV 的生成式资产**（可重贴图、可拆分）
  2. 需要**避免表面错误粘连**的 3D 资产生产（服装、手部接触）
  3. 作为**几何质量评测的新基线**（FC/FD/测地失真应纳入标准指标）
- **数值稳定性**: 截断 SDF $s(q)$ 与边界转移映射需要边界条件的连续性处理；SIREN 训练需注意频率选择；Fourier 特征编码 UV 查询有混叠风险
- **开源参考**:
  - libigl: `igl::harmonic` / `igl::flip_mesh`（UV 展开与一致化对照）
  - CGAL: `CGAL::Polygon_mesh_processing`（网格化与拓扑检查）
  - 对照实现：3DShape2VecSet、TRELLIS.2、DiffGI
  - 度量网格化理论可参考 Geometry Image / 经典参数曲面文献 [5, 13]
