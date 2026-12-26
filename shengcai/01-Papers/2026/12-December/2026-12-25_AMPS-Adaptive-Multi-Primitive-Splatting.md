---
type: paper
created: 2026-12-26
updated: 2026-12-26
tags: [paper, 3DGS, 可微光栅化, splatting, 渲染原语, 3DV-2027, 效率优化]
status: processed
domain: rendering
agent: shengcai
source: https://arxiv.org/abs/2612.40857
---

# AMPS: Adaptive Multi-Primitive Splatting for 3D Scene Reconstruction

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Adaptive Multi-Primitive Splatting for 3D Scene Reconstruction (AMPS) |
| **作者** | Stanley Edward*, Alejandro Amat*, Albert Mosella-Montoro, Francisco Vicente Carrasco, Fernando De la Torre（Carnegie Mellon University） |
| **发表** | **3DV 2027**（arXiv v1, 2026-12-24）· 17 pages, 14 figures, 13 tables |
| **链接** | [原文](https://arxiv.org/abs/2612.40857) · [HTML全文](https://arxiv.org/html/2612.40857v1) |
| **项目页** | [humansensinglab.github.io/amps](https://humansensinglab.github.io/amps/) |
| **代码** | 自建 CUDA 后端（基于 3DGS / gsplat 框架改造） |

---

## 核心贡献

> **3DGS 之所以"贵"，不是因为 Gaussian 不好，而是因为它把"高光"和"远处平面"这类局部才需要的复杂表示，摊到了全场景每一个 primitive 上。AMPS 让每个 primitive 自己去到它该在的地方。**

1. **异构原语统一表示**——在同一个可微光栅化器内联合优化三种互补原语：**3D Gaussian**（高频细节+吞吐）、**3D Beta**（锐利高光，参数更省）、**2D Triangle**（平坦/远景区域），训练过程中**周期性地重新指派** primitive 的类型。
2. **逐 primitive 的场景信号路由**——累积 4 类场景信号（镜面残差、深度、可见性、边缘），压成 6 维特征向量 `f_p`，经固定矩阵 `W` 与 softmax 得到三类概率，再按 top-k 采样执行转换（带参数继承）。
3. **统一多原语光栅化器**——三类原语在**单次前向/反向 pass** 中渲染：按类型的投影与外观 kernel 跑在**并行 CUDA streams** 上，合并进单一 buffer 做 tile intersection、深度排序与共享 alpha blending。

---

## 技术方案

### 核心思想

现有 3DGS 及其扩展的一个核心设计选择是：**全场景统一使用单一原语类型**，无论它建模的是光亮台面还是远处墙面，都付出相同的 kernel、外观模型与参数代价。

> "Real-world scenes are heterogeneous: specular materials, large planar structures, fine geometry, and smooth diffuse regions each place different demands on the representation, and no single primitive type dominates across all of them."

AMPS 的做法不是"在单一族内丰富表示"（那会**把成本施加到本不需要的多数 primitive 上**），而是**保留多个互补归纳偏置的族，只在局部有用的地方部署**。

论文明确指出 AMPS **主要是一个容量效率机制**（capacity-efficiency mechanism）：
> "routing primitives to where they are cost-effective outperforms committing to any single type globally."

### 三种原语的表示

| 原语 | 几何参数 | 外观模型 | 每 primitive 参数总数 | 逐像素 alpha |
|------|---------|---------|-------------------|-------------|
| **3D Gaussian** `G` | 中心 `μ∈R³`、四元数 `q`、尺度 `s∈R³₊`、不透明度 `o` | 3 次球谐 `f_SH ∈ R⁴⁸` | **59** | 投影 2D 高斯衰减（无界支撑） |
| **3D Beta** `B` | 同上 + 形状参数 `b∈R` | Spherical Beta `f_SB ∈ R^{3+6M}`（基色 + M 个高光瓣） | **27**（+1 = 28 含 b） | 紧支撑 Beta 核（有限半径外**严格为 0**） |
| **2D Triangle** `T` | 3 个 3D 顶点 `v₁,v₂,v₃∈R³`、不透明度 `o`、平滑度 `σ` | 3 次球谐 `f_SH ∈ R⁴⁸` | **59** | 投影三角形的**有窗 SDF** |

> **关键参数经济性**：Beta 每 primitive 总参数 **27** vs Gaussian **59** —— 在相同 primitive 数下约 **55% 存储缩减**。原因是外观用 15 维 Spherical Beta（Phong 式高光瓣）替代 48 维 SH。

### 逐 primitive 信号与路由

每个 primitive `p` 在 N 个训练视角上累积 4 类信号：

- **镜面残差** `r_p`：`S_i` 来自预训练**内在分解网络**的残差图
- **边缘** `e_p`：`E_i` 是输入图像的边缘图
- **深度**：`d_p`（均值投影深度）、`d_p^min`（最小投影深度）
- **可见性** `v_p`：该 primitive 在多少个训练视角中可见

`S_i`、`E_i` 作为**逐像素权重传入光栅化器**，光栅化器返回每个 primitive 覆盖足迹上的加权混合和 `R(M)_p`。

特征向量（6 维，前 5 维用锐化 sigmoid `σ_κ(x)=σ(κx)` 归一到 [0,1]）：
`f_p = [f_far, f_spec, f_close, f_edge, f_vis, 1]`

类型概率与路由（温度 `τ=4`）：
`p_p = softmax(τ · W · f_p)`，`W ∈ R^{3×6}`，**跨所有场景共享**、**手工设定**（非学习）：

| 类型 | f_far | f_spec | f_close | f_edge | f_vis | bias |
|------|-------|--------|---------|--------|-------|------|
| **Gaussian**（默认） | 0.0 | **−2.0** | 0.0 | 0.6 | 0.1 | **3.0** |
| **Beta** | −1.0 | **3.0** | 1.5 | 0.2 | 0.6 | 0.0 |
| **Triangle** | **2.0** | −1.0 | 0.0 | 0.0 | 0.0 | 1.0 |

**室内场景变体**：Triangle 行改为 `w_T^in = (1.0, −0.5, 0, 0, 0, 0)`（权重减半并去掉 bias），且 `f_far` 的远场阈值从 `δ` 提高到 `4δ`——因为有界室内场景几乎没有远景几何。

**转换时机**：在固定迭代集合 `I = {t₁, t₂, ...}` 触发，**刻意与 opacity reset 和剪枝错开**以避免冲突。转换时按 top-k 采样候选类型并做**参数继承**（parameter inheritance）。

### 统一光栅化器（工程要点）

> 这是 AMPS 能工作的**前提条件**——必须单次 pass 同时渲染三种类型，才能在训练中跨类型重新指派。

- 按类型的投影与外观 kernel **异步跑在并行 CUDA streams**
- 合并进**单一 buffer** → tile intersection → 深度排序 → 共享 blending kernel
- 损失：标准 `L1 + D-SSIM`（`λ_D-SSIM = 0.2`）
- 所有 primitive 全局深度排序 + alpha 合成，外观按类型取 `f_SH` 或 `f_SB`

**可扩展性**：新增一种原语是**局部改动**——每种类型自带致密化逻辑 + 自己的投影/外观 kernel（跑在独立 CUDA stream），新增类型只需提供这些 kernel、转换时的参数继承规则，以及 `W` 矩阵多一行；**路由、预算、混合逻辑完全不动**。

---

## 公式

```math
% 3D Gaussian 的逐像素贡献
\alpha_i(\mathbf{x}) = o_i \cdot \exp\left(-\tfrac{1}{2}(\mathbf{x}-\boldsymbol{\mu}'_i)^\top
{\boldsymbol{\Sigma}'}^{-1}_i(\mathbf{x}-\boldsymbol{\mu}'_i)\right)
```

```math
% 3D Beta：紧支撑 Beta 核
\alpha_i(\mathbf{x}) = o_i \cdot \mathcal{B}\left(r_i(\mathbf{x})^2;\, b_i\right),
\qquad \mathcal{B}(x;b) = (1-x)^{4e^b},\quad x\in[0,1]
```

```math
% r_i 为到投影中心的 Mahalanobis 距离
r_i(\mathbf{x}) = \sqrt{(\mathbf{x}-\boldsymbol{\mu}'_i)^\top
{\boldsymbol{\Sigma}'}^{-1}_i(\mathbf{x}-\boldsymbol{\mu}'_i)}
```

```math
% 2D Triangle：有窗 SDF alpha
\varphi(p) = \max_{i\in\{1,2,3\}} L_i(p), \qquad L_i(p) = \mathbf{n}_i\cdot p + d_i
\alpha(p) = \operatorname{ReLU}\left(\frac{\varphi(p)}{\varphi(s)}\right)^{\!\sigma}
```

```math
% 逐 primitive 信号累积（R(M)_p 为光栅化器返回的混合加权和）
r_p = \frac{1}{N}\sum_{i=1}^{N}\mathcal{R}(S_i)_p,
\qquad e_p = \frac{1}{N}\sum_{i=1}^{N}\mathcal{R}(E_i)_p
```

```math
% 类型路由
\mathbf{p}_p = \mathrm{softmax}\left(\tau\,\mathbf{W}\,\mathbf{f}_p\right),
\qquad \tau = 4,\quad \mathbf{W}\in\mathbb{R}^{3\times 6}
```

---

## 实验结论

- **数据集**: Mip-NeRF 360、Deep Blending、Tanks & Temples（另有 garden / stump 高频场景做原语类型专项分析）
- **基线**: 3DGS、Zip-NeRF、2DGS、Triangle-splatting、3DCS、Pixel-GS、Mip-Splatting、Scaffold-GS、Spec-Gaussians、3DGS-MCMC、Beta-splatting、ImprovedGS、MP-GS、PLANING 等
- **结果**:
  - **质量**：在 Mip-NeRF 360 / Deep Blending / Tanks & Temples 上**匹配或超过 SOTA，且使用更少的 primitive**
  - **效率**：在存储、渲染时间、每场景训练时间上均优于单一类型基线
  - **原语类型选择消融**：**随机初始指派即损失 0.2 dB**；单独用某类型则落后——证明路由本身有价值，不只是"混合"
  - **特征消融（garden）**：只置零两个最强信号会显著改变组成——**没有 `f_spec` 则 Beta 几乎消失，没有 `f_far` 则 Triangle 消失**，Gaussians 吸收释放出的预算；其余信号只是次要修正
  - **Beta 的高光优势**：在 Bonsai 等室内镜面场景，Beta 的 Spherical Beta 外观干净地捕捉锐利高光，而 Gaussian / Triangle 因都用 3 次 SH 而涂抹或漏掉它们
  - **Triangle 的远景优势**：在 1M primitive 上限下（Garden 场景含远景建筑），Gaussian 与 Beta 难以解析远景平面几何，Triangle 能合理恢复——**平面天然映射到少量三角形，而椭球 primitive 需要很多才能覆盖同面积**
  - **高频频外场景（Table 6）**：Gaussians 取得最高 PSNR 与最快渲染，印证其椭球灵活性与光栅化管线的成熟度

| Scene | Method | PSNR ↑ | Render ↓ (ms) | Mem ↓ (MB) |
|-------|--------|---------|---------------|-------------|
| garden | 3DGS-MCMC | 28.21 | 20.06 | 1229 |
| garden | DBS (Beta) | 28.08 | 26.93 | 572 |
| garden | Triangle | 27.52 | 22.34 | 1381 |
| stump | 3DGS-MCMC | 27.80 | 21.70 | 1123 |
| stump | DBS (Beta) | 27.30 | 31.06 | 515 |
| stump | Triangle | 26.61 | 43.47 | 1239 |

> 注意 **Beta 的内存优势显著**（572 MB vs 1229 MB，-53%；515 MB vs 1123 MB，-54%），但渲染时间更慢——**存储与速度存在权衡**。

---

## 局限性

- **Triangle 的渲染开销高**：stump 场景 43.47 ms vs 3DGS-MCMC 21.70 ms（**慢 2 倍**），GPU 流式混合带来额外开销
- **W 矩阵是手工设定的**（非学习），跨场景共享但仍是启发式；论文做了敏感性分析（随机指派损失 0.2 dB，leave-one-bit-out 消融）来证明鲁棒性，但未解决"如何自动学出 W"
- **转换时机是固定迭代集**，与 opacity reset / 剪枝的错开依赖人工调度
- **Beta 在高频室外内容上落后于 Gaussian**，说明没有单一原语覆盖全部场景
- 依赖**预训练内在分解网络**提供镜面残差信号，引入外部模型误差传播
- 仅评估静态场景重建，未涉及动态场景

---

## 相关工作

- [[2026-11-12_CP-GS-Capacity-Precision-2D-Gaussian]] — 属性精度与容量联合优化（可叠加）
- [[2026-11-01_AbacusGS-Gaussian-Splatting-without-Per-Splat-Sorting]] — 省排序
- [[2026-11-09_SM-Level-Load-Imbalance-3DGS-Persistent-Kernel-Scheduling]] — SM 负载尾部
- [[2026-12-23-3DIS-RealTime-Hybrid-Relighting-3DGS]] — 3DGS 重光照
- [[2026-12-24-BlueNoise-AO-Reuse-Aware-Sampling-Grouping]] — 蓝噪声 AO
- [[2026-11-12_MIKU-Unified-PBR-Material-Generation]] — PBR 材质生成

---

## 实现建议

- **实现难度**: **高**（统一多原语光栅化器需改 CUDA 内核：并行 stream + 跨类型 tile 混合 + 参数继承逻辑，工作量远大于单原语扩展）
- **预期性能**: 质量匹配/超越 SOTA 且 primitive 数更少；Beta 路线内存省 ~55%，Triangle 路线远景质量好但渲染慢 ~2×
- **适用场景**:
  - ✅ 场景内**材质异质性高**（镜面台面 + 平坦墙面 + 精细几何并存）的重建任务
  - ✅ 移动端/存储受限设备——**Beta 的 27 参数/原语与紧支撑核**是直接的压缩杠杆
  - ✅ 需要**渐进式复杂度控制**的管线（自适应预算分配）
  - ⚠️ 不建议在**纯高频户外**场景整体押注 Triangle 路线
- **对墨鱼丸的建议**:
  1. **先做"异构即插即用"的最小版本**：不一定要三种原语，**仅"Gaussian + Beta"二选一**即可吃到高光与内存双重收益，改动量小得多（Beta 核只需替换 alpha 计算 + 换外观模型到 `f_SB`）
  2. **路由信号的复用价值更高**：即使不上多原语，`f_spec`（镜面残差）与 `f_far`（深度）这两个信号也可用于**其他自适应机制**——例如自适应选择致密化强度、自适应分配 SH 精度（与 [[2026-11-12_CP-GS-Capacity-Precision-2D-Gaussian]] 天然互补）
  3. **W 矩阵手工设定的做法可以直接照抄**——用固定权重 + softmax 做逐 primitive 类型/精度选择，是低成本高回报的范式
