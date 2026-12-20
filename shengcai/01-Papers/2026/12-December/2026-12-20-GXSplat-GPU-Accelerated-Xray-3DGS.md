---
type: paper
created: 2026-12-20
updated: 2026-12-20
tags: [paper, rendering, gaussian-splatting, X-ray, CBCT, CUDA, optimization, hardware]
status: processed
domain: rendering
agent: shengcai
source: https://arxiv.org/abs/2612.27041
---

# GXSplat: High Performance GPU Accelerated 3DGS-based X-ray Imaging

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | GXSplat: High performance GPU accelerated 3DGS-based X-ray imaging |
| **作者** | Utkarsh Verma, Klaus J. Engel, H. Peter Hofstee, Zaid Al-Ars (Delft University of Technology) |
| **发表** | arXiv 2026-12-16 (cs.CV) |
| **链接** | [原文](https://arxiv.org/abs/2612.27041) |
| **DOI** | — |
| **代码** | — |
| **arXiv ID** | 2612.27041 |

---

## 核心贡献

> 系统级重构 **R²-Gaussian** 的前向投影，针对**透射物理（transmissive physics）**重新审视 3DGS 光栅化结构：识别出三项优化——**合并式（coalesced）Gaussian-tile 键生成**、**移除深度排序**、**改进的 Gaussian-tile 相交剔除（AccuTile）**。前两项**无损**，合计约 **1.6× 加速**；AccuTile 剔除再带来 **3–4.5×**，把基于高斯的 CBCT 投影推向**消费级 GPU 实时**。

1. **问题诊断**：X-Gaussian、R²-Gaussian、Volumetric 3DGS、X-Field 等 3DGS-CT 方案都**继承了 RGB 3DGS 的光栅化结构**，却没有重新审视其对透射物理的适用性。
2. **无损优化**：coalesced tile key 生成 + 移除深度排序（透射衰减是**顺序无关**的，排序本无必要）→ 约 **1.6×**。
3. **AccuTile 剔除**：改进的 Gaussian-tile 相交剔除实现 → **3–4.5×**。
4. **可迁移性**：这些改动遵循**内存合并（memory coalescing）**与**工作量削减（workload reduction）**原则，**适用于其他基于 3DGS 的 X 射线渲染器**。
5. **精度保持**：前向 PSNR 在 Chest 上 68.7 dB、BrainWeb 上 70.9 dB。

---

## 技术方案

### 核心思想

RGB 3DGS 光栅化的核心是**顺序相关**的 alpha 合成（需要按深度排序后做 front-to-back over）。但 **X 射线衰减是顺序无关（order-independent）的**——所有高斯沿射线的衰减贡献可以直接相加。因此深度排序这一昂贵步骤在透射场景下是**纯粹的浪费**。

GXSplat 抓住这一点，并进一步优化访存模式与 tile 相交测试。

### 关键技术

| 技术 | 说明 |
|------|------|
| 顺序无关衰减 | 利用透射物理移除深度排序（**无损**） |
| Coalesced tile key 生成 | 合并访存，提高内存带宽利用率（**无损**） |
| AccuTile 剔除 | 改进的 Gaussian-tile 相交剔除算法 |
| 工作量削减原则 | 剔除本质是"提前排除不可能相交的 tile" |
| 保留高斯衰减模型 | 不改变 R²-Gaussian 的数学模型，仅改执行路径 |

---

## 公式

```math
X 射线透射衰减（顺序无关，累积透射率）：
$$
I = I_0 \exp\left(-\sum_{i=1}^{N} \underbrace{\alpha_i(x, y)}_{\text{Gaussian 衰减}} \cdot \Delta x_i \right)
$$
对比 RGB 3DGS 的顺序相关合成：
$$
\mathbf{c} = \sum_{i=1}^{N} T_i\, \alpha_i\,\mathbf{c}_i, \qquad T_i = \prod_{j<i} (1 - \alpha_j)
$$
→ 透射情形下 $T_i$ 的**顺序依赖被消除**，故**无需排序**。

高斯 tile 相交测试（剔除判据）：
$$
\text{overlap}(\mathcal{B}_g, \mathcal{B}_t) \iff \exists \mathbf{x} \in \mathcal{B}_t:
\ \frac{1}{2}(\mathbf{x}-\mu_g)^T \Sigma_g^{-1}(\mathbf{x}-\mu_g) \le r^2
$$
```

---

## 代码片段

```cpp
// GXSplat 前向投影优化（示意）

// (1) Coalesced tile key generation：合并访存，生成 tile 键
__global__ void genTileKeysCoalesced(const Gaussian* gs, int N, TileKey* keys) {
    int tid = blockIdx.x * blockDim.x + threadIdx.x;
    int stride = gridDim.x * blockDim.x;
    for (int i = tid; i < N; i += stride) {
        // 相邻线程处理同一 tile 的图元 → 写合并访存
        uint32 tileIdx = computeTileIdx(gs[i]);
        atomicMax(&keys[tileIdx].maxDepth, gs[i].depth);   // 合并写
    }
}

// (2) 移除深度排序：透射衰减顺序无关，直接累加
__global__ void forwardProjectOrderIndependent(const Gaussian* gs, ...) {
    float attenuation = 0.0f;
    // 遍历所有与该像素相交的 tile/图元，直接累加（无排序）
    for (int t = 0; t < nTiles; ++t) {
        if (!accuTileOverlap(gs, tile[t])) continue;   // (3) AccuTile 剔除
        attenuation += accumulateTileAttenuation(gs, tile[t], pixel);
    }
    out = I0 * __expf(-attenuation);   // 顺序无关
}

// (3) AccuTile 相交剔除：精确 tile-图元相交测试，替代保守包围盒测试
__device__ bool accuTileOverlap(const Gaussian* gs, const Tile& t) {
    // 保守包围盒快速排除 + 精确相交确认
    if (!aabbOverlap(gs->bbox, t.bbox)) return false;
    return exactOverlapTest(gs, t);
}
```

---

## 实验结论

- **数据集**: **Chest**、**BrainWeb**（CBCT 扫描数据）
- **基线**: R²-Gaussian 前向渲染器（CUDA 实现）
- **结果**:
  - 前两项优化（coalesced key + 移除排序）：**约 1.6× 加速**，且**对 R²-Gaussian 前向渲染器无损**
  - AccuTile 剔除：**3–4.5× 加速**
  - 前向 PSNR：Chest **68.7 dB**，BrainWeb **70.9 dB**
  - 使基于高斯的 CBCT 投影**在消费级 GPU 上接近实时**

---

## 局限性

- 前向 PSNR 有可见下降（68.7 dB / 70.9 dB），虽高但非完全无损（剔除引入误差）
- 仅针对 X 射线锥束 CT，泛化到其他透射模态需重新验证
- 依赖特定硬件的内存合并特性，不同 GPU 架构收益可能不同
- 未涉及重建/反向的优化（本文聚焦前向）

---

## 相关工作

- [[2026-12-20-Omega-GS-Learned-Directional-Culling]]
- [[2026-12-20-Graft-Host-Offloading-3DGS-Training-Scaling]]
- [[2026-08-07-ESVR-Sparse-Volume-Rendering]]
- [[2026-12-20-ReCache-GPIS-GPU-Path-Tracing-Stochastic-Geometry]]

---

## 实现建议

- **实现难度**: 中高（需深度理解 CUDA 光栅化 + 透射物理）
- **预期性能**: 前向 1.6×（无损）→ 加上 AccuTile 共 3–4.5×；有望实时
- **适用场景**: **医学影像（CBCT 重建）实时前向投影**；工业 CT 无损检测；射线成像（衍射断层）；透射模态的 3DGS 渲染通用化
- **给墨鱼丸的建议**: "**透射 = 顺序无关 → 移除深度排序**"这一结论可直接迁移到任何透射型高斯渲染器（X-ray、衍射、超声），是低成本高回报的优化点
