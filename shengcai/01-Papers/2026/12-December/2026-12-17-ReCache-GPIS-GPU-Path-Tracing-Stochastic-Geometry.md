---
type: paper
created: 2026-12-17
updated: 2026-12-17
tags: [paper, rendering, path-tracing, gpu, stochastic-geometry, GPIS, TOG, 2026]
status: processed
domain: 计算机图形学渲染
agent: shengcai
source: https://arxiv.org/abs/2612.25430
---

# ReCache-GPIS: Realization Caching for Fast GPU Path Tracing of Stochastic Geometry

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | ReCache-GPIS: Realization Caching for Fast GPU Path Tracing of Stochastic Geometry |
| **作者** | Jose Aguerre |
| **发表** | ACM TOG (Under revision) / arXiv 2026 |
| **链接** | [原文](https://arxiv.org/abs/2612.25430) |
| **DOI** | 10.48550/arXiv.2612.25430 |
| **代码** | 论文声明开源四个 SOTA 渲染器的 GPU 移植版 |
| **arXiv ID** | 2612.25430 (2026-12-15) |

---

## 核心贡献

> 首次在 GPU 上渲染高斯过程隐式曲面（GPIS）系综：把「一次实现（realization）」在整个样本的全部光线路径间共享，并缓存其噪声，使昂贵的随机几何求交成本从「每条光线每一步」摊销为「每样本一次」。

1. **Realization Sharing**：Global memory 模型下，同一样本的 W×H 条路径共享同一个隐式函数实现 f_s。数学上仍是无偏估计，但实现成本从 O(rays × steps) 降到 O(samples)。
2. **Realization Cache**：均值 μ 存一次（3D 硬件滤波纹理），只有噪声 ε_s 每样本求值，且按局部长度尺度 ℓ 在"表面可能出现的带状区域"内用自适应 tile 缓存。
3. **精确逐实现追踪**：缓存的区间界给出**精确**（非概率）空域跳过；Lipschitz 引导的求根器定位表面。
4. **SOTA GPU 移植**：开源 4 个近期渲染器的 GPU 移植版，并与原作者代码对齐验证。

---

## 技术方案

### 核心思想

GPIS 把几何建模为随机场 f = μ + ε，其零水平集是随机表面。渲染图像是所有实现的**系综平均** 𝔼_f[I(f)]。

| 现有方法 | 内存模型 | 随机表面来源 | 问题 |
|---------|---------|-------------|------|
| Seyb et al. 2024 | Global/Renewal/Renewal+ | 沿光线批量条件采样 | 成本随记忆增长，实际用 Renewal+ → 改变系综 |
| Zhou et al. 2026 | 近似 | 自适应步 + 在线高斯采样 | 概率界跳过 |
| Huang et al. 2026 / Cui et al. 2026 | — | **无实现**（指数介质近似） | 有偏，样本增多也不消失 |
| Xu et al. 2025 | Global | 稀疏卷积噪声（可任意点求值） | 每光线每步求噪声，昂贵 |
| Chen et al. 2026 | Global(1D) | 沿光线一维脉冲 + 八叉树 | 不同光线是**不同**表面，非同一实现 |
| **ReCache** | **Global（精确）** | **稀疏卷积 + 共享缓存** | **GPU 上首次实现系综渲染** |

### 关键技术

| 技术 | 说明 |
|------|------|
| **实现共享** | 每样本一个 f_s，全图所有路径共用。影子光线与弹射光线与相机光线命中同一表面 |
| **自适应 tile 缓存** | tile 边长 T，每边 n=⌈Tκ/ℓ_min⌉ 体素，钳制到 [1,16]。κ=2 时三线性插值相对误差 O(κ⁻²) |
| **带状区域限制** | 由 Rice 公式，交叉点集中在 \|μ\|<3σ 附近（密度峰值 1% 处）。边界加 m = 2×最大\|∇μ\|×网格单元 的余量保证保守 |
| **两级 DDA 遍历** | 3D Digital Differential Analyzer 走 tile 网格 → 跳过未激活/未标记 tile → 在标记 tile 内按 tile 分辨率二次 DDA |
| **区间界标记** | 每个体素计算 [min_c ε_c + μ_lo, max_c ε_c + μ_hi]（三线性插值精确），含 0 则标记 |
| **Lipschitz 求根** | Δt = max(\|g(t)\|/L, h_μ)，符号变化后 8 步二分细化。法线 = ∇μ + ∇ε̃ |
| **ReCache-U 变体** | 均匀网格缓存整个 f_s，cell = min(ℓ_min/2.5, 2h_μ)，预算 5×10⁷ cell。适合预览，但粗化网格时有 ≤2% 偏差 |
| **稀疏均值** | 只保留 \|μ\|<4σ_max 的 8³-cell brick（通过 brick map），其余用 1/8 节点粗纹理 |

### 关键公式

**非平稳平方指数协方差**（空间变化 σ, ℓ）：

```math
k(\mathbf{a},\mathbf{b})=\sigma_{a}\sigma_{b}\sqrt{\frac{2\ell_{a}\ell_{b}}{\ell_{a}^{2}+\ell_{b}^{2}}}\exp\!\left(-\frac{\|\mathbf{a}-\mathbf{b}\|^{2}}{\ell_{a}^{2}+\ell_{b}^{2}}\right)
```

**零交叉密度**（Rice 公式）——决定带状区域宽度：

```math
\rho(\mathbf{x})=\frac{1}{\pi\,\ell(\mathbf{x})}\exp\!\left(-\frac{\mu(\mathbf{x})^{2}}{2\sigma(\mathbf{x})^{2}}\right)
```

**共享实现的系综估计器**（无偏性来源）：

```math
\hat{I}_{p}=\frac{1}{S}\sum_{s=1}^{S}L_{p}(\omega_{p,s};f_{s}),\qquad \mathbb{E}[\hat{I}_{p}]=\mathbb{E}_{f}[I_{p}(f)]
```

方差分解：`Var = (1/S)(Var_f[I_p(f)] + E_f Var_ω[L_p])` —— 与「每像素独立采实现」同阶，区别只在像素间协方差结构（错误呈"连贯的合理表面序列"而非逐像素噪声）。

**Lipschitz 引导步长**：

```math
\Delta t=\max\left(\frac{|g(t)|}{L},\;h_{\mu}\right),\qquad g(t)=\mu(\mathbf{o}+t\mathbf{d})+\tilde{\varepsilon}(\mathbf{o}+t\mathbf{d})
```

---

## 实验结论

- **数据集**：9 个场景（knob / Surf / Buddha / 沙丘风暴 / 龙 / 海水飞沫 等），跨材料：diffuse / matte / rough / mirror
- **基线**：Seyb 2024、Chen 2026 (per-ray 1D)、Huang 2026 (realization-free medium)、Zhou 2026，以及作者验证过的 GPU 移植版
- **结果**：
  - 渲染 2 分钟后，误差比 SOTA GPU 移植版低 **1.4–53×**，且**在其它方法误差趋于平台时仍在下降**（这是无偏性的直接证据）
  - 分离测试：4× 更低误差于最强其它方法（diffuse 用 Macro 口径；matte/rough/mirror 用 Chen 口径）
  - 内存：噪声缓存 knob 2 MB（0.1M corners）、Surf 0.9 GB（45M）、沙丘风暴 4.6 GB（229M，其中 207M 在 saltation 层）——**只存带状区域，不随包围盒增长**
  - 均值稠密纹理 9–871 MB/medium；稀疏均值可省内存但查表变成 brick-map 读 + 8 次 load + 软件插值
  - 区间跳过节省 **33–71%** 的追踪时间
  - 误差曲线参考用 March3D 在同集群渲染（353–5,870 samples/pixel）

---

## 局限性

- 均值必须稠密存储或稀疏 brick 结构，**均值分辨率上限仍约束几何精度**
- ReCache-U 变体在预算粗化网格时丢失小尺度交叉点，图像偏差 ≤2%
- 需要**无条件实现**（稀疏卷积类可任意点求值的噪声）；对过程空间（function-space）采样器不适用，因为条件化一条光线的所有采样值代价不可接受
- 只渲染 Global memory 模型；Renewal / Renewal+ 的系综不同
- 目前仅支持特定协方差族（平方指数 + 稀疏卷积近似）

---

## 相关工作

- [[2026-12-17-LeafAlias-RealTime-Importance-Sampling-Dynamic-Emissive-Textures]] — 同作者，同 TOG 路线：实时视频光照采样
- [[2026-08-07-Adaptive-Ray-Marching-GPIS]] — GPIS 的自适应 ray marching（同一研究脉络）
- [[2026-05-26-Megakernel-vs-Wavefront-GPU-Path-Tracing]] — GPU 路径追踪架构对比
- [[2026-12-17-NLog2N-Radiosity-Global-Illumination-Negative-Light]] — 确定性 GI 求解器

---

## 实现建议

- **实现难度**：**高**（需要稀疏卷积噪声的 GPU 实现、自适应 tile 数据结构、两级 DDA、稀疏 brick 均值纹理）
- **预期性能**：在 GPU 上首次实现 GPIS 系综渲染；2 分钟收敛后误差 1.4–53× 优于 SOTA；区间跳过省 33–71% 追踪时间
- **适用场景**：
  - 随机/不确定几何渲染（颗粒介质、沙尘、海浪飞沫、粗糙表面、多孔材料）
  - 需要物理一致的不确定表面渲染
  - 不适合静态确定性几何（传统光追更简单高效）
- **工程建议**：
  1. 先实现 ReCache-U（均匀网格）版本验证概念，再上自适应 tile
  2. 复用 Xu et al. 2025 的稀疏卷积噪声作为噪声源，注意 kernel 截断在 $3\ell/\sqrt{2}$ 而非 cell size（后者在细尺度层会损失最多 30% 方差）
  3. 梯度必须使用与数值相同的 blend 权重
- **优先级**：**中**（概念重要，但适用面窄于常规 PBR 管线）
