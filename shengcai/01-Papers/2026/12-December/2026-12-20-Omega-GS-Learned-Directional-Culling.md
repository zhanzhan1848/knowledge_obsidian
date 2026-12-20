---
type: paper
created: 2026-12-20
updated: 2026-12-20
tags: [paper, rendering, gaussian-splatting, culling, spherical-harmonics, real-time, compression]
status: processed
domain: rendering
agent: shengcai
source: https://arxiv.org/abs/2612.26984
---

# Ω-GS: Learned Directional Culling for 3D Gaussian Splatting

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Ω-GS: Learned Directional Culling for 3D Gaussian Splatting |
| **作者** | Ziqi Li, Zilong Hu, Ruihan Hu, Ngai Wong, Runpeng Wang |
| **发表** | arXiv 2026-12-16 (cs.CV) |
| **链接** | [原文](https://arxiv.org/abs/2612.26984) |
| **DOI** | — |
| **代码** | — |
| **arXiv ID** | 2612.26984 |

---

## 核心贡献

> 给每个高斯基元一个**一阶球谐（first-order SH）门控**，定义一个**视角方向锥**：视线落在锥外时，**在投影之前**就跳过该图元。全局剪枝只能删"所有视角都不贡献"的图元，而 Ω-GS 能删"只在少数视角贡献"的图元，从而在**逐视角剔除**层面省下大量光栅化工作。

1. **视角相关的可见性建模**：全局剪枝的盲区是"在 A 视角保留细节、在 B 视角几乎无贡献"的图元——SH 门控用方向锥精确刻画。
2. **软→硬两阶段训练**：先训软门控（tile-weighted penalty 推动门关闭），剩余图元学习**恢复丢失的贡献**；再切硬门控、冻结参数、精修高斯属性。
3. **投影前跳过**：在**投影之前**剔除，而非投影后裁剪——节省的是 tile 级工作量。
4. **极低开销**：门控在投影 kernel 中仅增加 **0.4–2.5%** 帧时间（相比预先准备好的同子集渲染）。
5. **SOTA 速度-质量权衡**：同等 8K 渲染速度下，比从同一起点继续剪枝**高 0.50 dB 平均 PSNR**（13 场景）；Mip-NeRF 360 上给高分辨率 MaskGaussian 加门控，4K 下 **1.87×** 加速（仅 0.15 dB PSNR 损失）；配合全局剪枝 + HiGS，在 gsplat 上可达 **最高 11.9×** 加速。

---

## 技术方案

### 核心思想

全局剪枝减少的是"所有视角共享"的图元集合。但一个图元在某个视角可能是关键细节，在另一个视角几乎不贡献——全局剪枝无法利用这种**视角相关性**。若能逐视角剔除这些"只在少数视角有用"的图元，就能进一步省工作。

Ω-GS 的门控用**一阶球谐**（3 个系数 + 常数）定义一个方向锥，锥外直接跳过。

### 关键技术

| 技术 | 说明 |
|------|------|
| 一阶 SH 门控 | 4 参数（DC + 3 一阶系数）定义视角锥 |
| 投影前剔除 | 在投影/光栅化之前跳过，节省 tile 工作量 |
| 软门控 + tile-weighted penalty | 惩罚项推动门关闭，同时保留可训练性 |
| 贡献恢复机制 | 门关闭后剩余图元学习补偿被删图元的贡献 |
| 硬门控切换 | 训练完成后切硬门控、冻结参数、精修属性 |
| 与全局剪枝/HiGS 叠加 | 两种互补的压缩手段可叠加 |

---

## 公式

```math
一阶球谐门控（视角 $v$ 下该图元的门控值）：
$$
g(v) = c_0 + c_1\, v_x + c_2\, v_y + c_3\, v_z
$$

视锥判定与跳过：
$$
\text{skip if } g(v) \le 0 \quad\Longleftrightarrow\quad \mathbf{v} \notin \mathcal{C}
$$
其中 $\mathcal{C}$ 为由门控定义的视角方向锥。

tile-weighted 关闭惩罚（推动门收敛到关闭）：
$$
\mathcal{L}_{\text{close}} = \sum_{t \in \text{tiles}} w_t \cdot \big(\text{coverage}_t - \text{desired}_t\big)^2_+
$$

渲染加速比（相对无门控的同一子集）：
$$
\text{Speedup} = \frac{T_{\text{baseline}}}{T_{\text{gated}}}, \qquad \text{gated 额外开销} \in [0.4\%,\, 2.5\%]
$$
```

---

## 代码片段

```cpp
// 投影 kernel 中的 SH 门控（示意）
__device__ bool gatePasses(const Gaussian& g, const float3& viewDir) {
    // 一阶球谐门控：4 个参数
    float gval = g.gate_dc
               + g.gate_x * viewDir.x
               + g.gate_y * viewDir.y
               + g.gate_z * viewDir.z;
    return gval > 0.0f;      // 锥外 → 在投影前直接跳过
}

// 训练：软门控阶段
// loss = L_rgb + lambda_close * L_close + L_reg
// 贡献恢复：门关闭后，剩余高斯属性继续训练以补偿被删贡献

// 推理：切硬门控并冻结参数，仅精修高斯属性
```

---

## 实验结论

- **数据集**: 13 个场景（eval resolution）、**Mip-NeRF 360** 九场景、gsplat 实现
- **基线**: 无门控 3DGS、继续全局剪枝、**HiGS**、高分辨率 MaskGaussian
- **结果**:
  - 同等 8K 渲染速度下，**PSNR 高 0.50 dB**（比从同一起点继续剪枝）
  - Mip-NeRF 360 上高分辨率 MaskGaussian 加门控：4K 下 **1.87× 加速**，原始照片 PSNR 仅损失 **0.15 dB**
  - 全局剪枝 + HiGS + Ω-GS：在 gsplat 上相对未剪枝 3DGS 最高 **11.9× 加速**
  - 门控本身开销仅 **0.4–2.5%** 帧时间

---

## 局限性

- 一阶 SH 只能表达"单一锥形"可见性，无法表达多峰/不连续的方向依赖
- 需要完整训练流程（软→硬两阶段），比纯剪枝开销大
- 在极简视角分布的静态场景收益有限
- 硬门控后若视角分布改变（相机轨迹变更）需重新训练

---

## 相关工作

- [[2026-12-18-Metric-Aware-3DGS-Pruning-Differentiable-Editing]]
- [[2026-12-20-Replaceability-Aware-Pruning-Omnidirectional-3DGS]]
- [[2026-12-20-Graft-Host-Offloading-3DGS-Training-Scaling]]
- [[2026-12-18-GS-PI-PBR-Gaussian-Assets-Optimization-Decoupled]]

---

## 实现建议

- **实现难度**: 中（需改写投影 kernel + 训练循环加门控阶段）
- **预期性能**: 门控开销 0.4–2.5%；实际加速 1.87×（4K MaskGaussian）～11.9×（配合剪枝 + HiGS）
- **适用场景**: **大场景 3DGS 实时渲染**；城市/室内大尺度场景的帧率优化；需要"保质量 + 提帧率"的实时应用（XR、数字孪生）
