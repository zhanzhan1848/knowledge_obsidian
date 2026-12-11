---
type: paper
created: 2026-12-11
updated: 2026-12-11
tags: [paper, volume-rendering, 4d-gaussian, temporal-resampling, beta-kernel, opacity-modulation, hexplane, motion-field, volumetric-video, cs.CV]
status: processed
domain: fluid-rendering
agent: doumiao
source: https://arxiv.org/abs/2612.16838
---

# TimeResGS: Temporally Resamplable 4D Gaussian Splatting for Volumetric Video

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | TimeResGS: Temporally Resamplable 4D Gaussian Splatting for Volumetric Video |
| **作者** | Guoqing Zheng, Zhanfeng Liao, Jiajun Zhang, Yunqi Gao, Xiaowen Zhang, Zhouchang Chen, Wei Min, Haijiang Sun, Yebin Liu（中科院长春光机所 · 中山大学 · 南加州大学） |
| **发表** | arXiv preprint · **2026-12-10 14:35 UTC** · cs.CV |
| **链接** | [原文](https://arxiv.org/abs/2612.16838) · [HTML 全文](https://arxiv.org/html/2612.16838v1) |
| **DOI** | 10.48550/arXiv.2612.16838（arXiv-issued，pending registration） |
| **代码** | 论文未在 abstract 页给出链接；正文提及沿用 SharpTimeGS 的致密化策略 |

---

## 核心贡献

> 用「**多局部规范锚点 + 时间条件运动场 + Beta 核紧支撑可见性**」把 4D 高斯从"只能在训练帧上渲染"推进到"**可在任意子帧时刻重采样**"，且保持时序一致与多视角一致。

1. **时间局部的运动建模**——不再"形变单一全局规范状态"或"给每个高斯一个常速度"，而是**从选定帧分别初始化多组高斯**，每组作为**时间局部规范锚点**（temporally local canonical anchors），把长程轨迹建模**分解为若干更短的锚点相对运动问题**。
2. **时间条件运动场**——多分辨率 **HexPlane** 将 4D 时空域分解为 6 个可学习 2D 特征平面（`xy/xz/yz/xt/yt/zt`），由 MLP 解码出**时间相关位移系数**；结合每个高斯的时间锚点 `u_i` 与寿命 `σ_i`，**归一化时间偏移**后位移到查询时刻。
3. **Beta 核紧支撑时序可见性**——用 **Beta 核**替代传统高斯时间核：**紧支撑**（有限区间内非零）消除远端拖尾/鬼影，**每图元独立形状参数 `b_i`** 在支撑内控制剖面形状（平顶 ↔ 尖锐）。
4. **Beta 核感知时序正则**——防止图元把 `σ_i` 学得过短、`b_i` 学得过尖，导致时序响应**坍缩**到单帧、失去跨帧监督。

⭐ **本篇与流体渲染的关系**：流体渲染天然是 **4D（时序）**的，且流体效果对**时间连续性**要求极高（不能只在关键帧上正确）。本篇提供了三个可直接迁移的组件：
- **Beta 核紧支撑可见性** ≈ 流体渲染中"**粒子/体积元的存活期**"模型——传统做法用高斯时间核（长尾 → 拖尾），Beta 核给出**有限寿命 + 可调剖面**，正对应"喷溅粒子在有限时间窗内存在，且临近消亡时快速淡出"的物理直觉。
- **时间条件运动场（HexPlane + 位移系数）** ≈ 流体**速度场的时空插值代理**（非单帧形变、非常速度）。
- **时序正则** ≈ 防止流体代理在训练帧上过拟合。

---

## 技术方案

### 核心思想

**问题定义**：给定离散训练时刻的观测，需在**未见过的子帧时刻** `t` 上渲染出连续运动。

```math
\mathbf{p}_i(t)=\mathbf{p}_i+\mathbf{d}_i(t)\frac{t-u_i}{\sigma_i},
\qquad
o_i(t)=o_i\,B_i(t)
```

- `p_i`：第 `i` 个高斯在其**锚点时刻** `u_i` 的位置
- `d_i(t)`：时间条件运动场输出的**位移系数**
- `σ_i > 0`：该图元的**寿命**（局部时序支撑半宽）
- `u_i`：时间锚点（峰值时刻）
- `b_i`：Beta 核形状参数（支撑内剖面控制）

⭐ **设计精髓**：**运动场决定"在哪里"，Beta 核决定"贡献多少"**——两个正交机制分别解决"运动不对"和"时序拖尾"两类不同误差。

### 关键技术

| 技术 | 说明 |
|------|------|
| **多分辨率 HexPlane 运动场** | 4D 时空域 → 6 个 2D 特征平面（`xy,xz,yz,xt,yt,zt`）；相邻高斯查询重叠特征区 → **隐式局部一致性先验**（空间+时间上邻近的高斯常在同一表面/运动部件上，运动相关） |
| **位移系数解码** | 轻量 MLP `φ_h` 把时空特征 `h_i(t)=H(p_i,t)` 解码为 `d_i(t)=φ_h(h_i(t))`；允许运动方向与幅度**随时间非线性变化** |
| **锚点-寿命归一化** | 位移按 `(t-u_i)/σ_i` 缩放 → **把不同时间支撑映射到统一局部时间尺度**，使跨帧锚点可比 |
| **Beta 核（紧支撑）** | `B(x;b_i)=(1-x)^{β(b_i)}`，`β(b_i)=4e^{b_i}`；`b_i` 小 → 支撑内响应**更宽更平**；支撑外恒为 0 |
| **双项时序正则** | `L_t = (1/N)Σ[1/σ_i + max(b_i+2, 0)²]`：第一项**阻止寿命过短**，第二项**惩罚尖锐剖面** |
| **初始化** | 每隔一帧（every other frame）初始化一组高斯（比 FreeTimeGS 的逐帧初始化更省）；`σ_i` 初值覆盖 **5 个连续帧** → 相邻锚点支撑**大幅重叠**，提供连续时序覆盖与跨帧监督；`b_i` 初始化为 0 |
| **迭代优化** | 联合优化高斯属性、运动场、Beta 核参数；沿用 SharpTimeGS 的致密化（clone / split / prune） |

---

## 公式

### 高斯合成（沿深度序）

```math
\widehat{I}(\mathbf{p})=\sum_{i=1}^{N}\mathbf{c}_i\alpha_i^\pi(\mathbf{p})\prod_{j=1}^{i-1}\left(1-\alpha_j^\pi(\mathbf{p})\right)
```

### 时间条件运动场（HexPlane + MLP）

```math
\mathbf{q}_i(t)=(x_i,y_i,z_i,t),\qquad
\mathbf{h}_i(t)=\mathcal{H}(\mathbf{p}_i,t),\qquad
\mathbf{d}_i(t)=\phi_h\left(\mathbf{h}_i(t)\right)
```

### 锚点相对位移

```math
\mathbf{p}_i(t)=\mathbf{p}_i+\mathbf{d}_i(t)\frac{t-u_i}{\sigma_i}
```

### Beta 核

```math
B(x;b_i)=(1-x)^{\beta(b_i)},\qquad \beta(b_i)=4e^{b_i}
```

其中 `x = ((t-u_i)/σ_i)² ∈ [0,1]` 为锚点归一化偏移的平方。

### Beta 核时序可见性（紧支撑）

```math
B_i(t)=\begin{cases}\left(1-\dfrac{(t-u_i)^2}{\sigma_i^2}\right)^{\beta(b_i)}, & |t-u_i|<\sigma_i\\[6pt] 0, & \text{otherwise}\end{cases}
\qquad
o_i(t)=o_i\,B_i(t)
```

### Beta 核感知时序正则

```math
\mathcal{L}_t=\frac{1}{N}\sum_{i=1}^{N}\left[\frac{1}{\sigma_i}+\max\left(b_i+2,0\right)^2\right]
```

### 总目标函数

```math
\mathcal{L}=\lambda_1\mathcal{L}_1(\tilde{I},I_{\mathrm{gt}})+\lambda_s\mathcal{L}_{\mathrm{SSIM}}(\tilde{I},I_{\mathrm{gt}})
+\lambda_p\mathcal{L}_{\mathrm{LPIPS}}(\tilde{I},I_{\mathrm{gt}})+\lambda_t\mathcal{L}_t
```

`λ_1=0.8, λ_s=0.2, λ_p=0.01, λ_t=0.001`。

---

## 代码片段

```python
# 伪代码：TimeResGS 核心（局部锚点 + 时间条件运动场 + Beta 核可见性）
# --- 初始化：每隔一帧建一组高斯作为局部规范锚点 ---
for frame in frames[::2]:                     # every other frame
    u_i = frame.timestamp                      # 时间锚点（峰值时刻）
    sigma_i = cover_5_consecutive_frames()     # 寿命：覆盖 5 个连续帧
    b_i = 0.0                                  # Beta 核形状参数（平顶）
    G_obj.append(init_gaussians(sfm_points, u_i, sigma_i, b_i))

# --- HexPlane 运动场：4D 时空 → 6 个 2D 特征平面 ---
planes = [xy, xz, yz, xt, yt, zt]             # 多分辨率
h = concat([interp(pl, q) for pl in planes])  # q = (x,y,z,t)，双线性插值 + 融合
d = mlp(h)                                    # 位移系数 d_i(t)

# --- 渲染时：位置 + 可见性 ---
for g in G_obj:
    t_off = (t_query - g.u) / g.sigma         # 归一化时间偏移
    g.pos  = g.p + d * t_off                  # 位置（运动场负责）
    x2     = t_off**2                         # 支撑内归一化偏移平方
    g.opacity = g.o * (1 - x2)**(4*exp(g.b)) if abs(t_off) < 1 else 0.0   # 可见性（Beta 核负责）

# --- 损失 ---
L = 0.8*L1 + 0.2*(1-SSIM) + 0.01*LPIPS + 0.001*L_t
L_t = mean([1/g.sigma + max(g.b+2, 0)**2 for g in G_obj])
```

---

## 实验结论

- **数据集**：
  - **Neural3DV**（Li et al. 2022）、**ENeRF-Outdoor**（Lin et al. 2022）各取前 **300 帧**
  - **SelfCap**（Xu et al. 2024）**6 个 60 帧场景**
  - **2× 时间下采样**：交替帧用于训练，其余用于评估
  - **异步数据集**按 4DSloMo（Chen et al. 2025）构造

- **基线**：
  - 新视角时序插值：**4DGS**、**FreeTimeGS**、**SharpTimeGS**
  - 异步捕获：**4DGS**、**4DSloMo**（生成式重建）
  - 训练视角插值：**FCVG**、**MoMo**（2D 视频插值，单视角）

### 主结果（表 1）

**(a) 新视角时序插值**

| Method | SelfCap PSNR↑/SSIM↑/LPIPS↓ | ENeRF-Outdoor | Neural3DV |
|---|---|---|---|
| 4DGS | 23.01 / 0.818 / 0.182 | 22.12 / 0.809 / 0.161 | 30.73 / 0.912 / 0.178 |
| FreeTimeGS | 23.25 / 0.791 / 0.191 | 22.74 / 0.814 / 0.192 | 30.70 / 0.925 / 0.146 |
| SharpTimeGS | 24.46 / 0.831 / 0.190 | 23.08 / 0.832 / 0.158 | 31.02 / 0.925 / 0.138 |
| **Ours** | **25.43 / 0.839 / 0.161** | **24.23 / 0.886 / 0.145** | **31.46 / 0.936 / 0.132** |

**(b) 异步新视角插值**（每相机仅保留 1/4 帧，跨视角时间偏移错开）

| Method | SelfCap | ENeRF-Outdoor | Neural3DV |
|---|---|---|---|
| 4DGS | 25.30 / 0.807 / 0.167 | 20.97 / 0.456 / 0.301 | 29.99 / 0.928 / 0.252 |
| 4DSloMo | 23.14 / 0.766 / 0.225 | 21.67 / 0.523 / 0.288 | 33.48 / 0.951 / 0.134 |
| **Ours** | **26.21 / 0.836 / 0.144** | **24.36 / 0.881 / 0.123** | **33.51 / 0.955 / 0.127** |

⭐ ENeRF-Outdoor 上 4DGS 的 SSIM 仅 **0.456**、4DSloMo **0.523**，本方法 **0.881**——**异步稀疏观测下的时序一致性差距最大**。

**(c) 训练视角帧插值**（与 2D 视频插值方法对比）

| Method | SelfCap | ENeRF-Outdoor | Neural3DV |
|---|---|---|---|
| FCVG | 28.40 / 0.705 / 0.155 | 27.02 / 0.619 / 0.236 | 31.63 / 0.908 / 0.186 |
| MoMo | 32.32 / 0.942 / 0.045 | 32.07 / 0.951 / 0.048 | 33.60 / 0.954 / 0.052 |
| **Ours** | **34.98 / 0.963 / 0.038** | **34.69 / 0.968 / 0.031** | **34.94 / 0.957 / 0.049** |

⭐ MoMo 基于光流 → 遮挡区**鬼影**；FCVG 快速运动区**生成伪影**；本方法借**多视角一致性**取胜。

### 消融（表 2，SelfCap 子集）

| 变体 | PSNR↑ | SSIM↑ | LPIPS↓ |
|---|---|---|---|
| w/o motion field（改用常速度） | 23.83 | 0.781 | 0.216 |
| w/o beta kernel（改用高斯核） | 23.07 | 0.798 | 0.193 |
| w/o temporal regularization | 24.61 | 0.806 | 0.179 |
| **Full model** | **25.38** | **0.823** | **0.154** |

⭐ 三个组件**各有独立贡献**，且**全部去掉退化最大**（23.07 vs 25.38 dB）。

---

## 局限性

- 面向**动态场景重建**，非流体模拟本身——不产生物理正确的流体运动，只是**视觉上连续**
- **运动场是学出来的**，非从物理方程导出；不保证**体积守恒**或**不可压缩性**
- 依赖**离散训练时刻**的观测；完全未观测的时刻只能靠运动场外推
- 消融**仅单 seed**、仅 SelfCap 子集
- 未报告**渲染速度**与**显存占用**（对实时流体预览是短板）
- 异步设置下依赖**邻域时间戳观测**补偿当前时刻的稀疏视图

---

## 相关工作

- [[2026-12-10-Li-Cai-Liu-VolGauss-Compact-Gaussian-Volume-Visualization]] — 体场 → 紧凑高斯代理（**仅静态场**，明确把 temporal 列为未来工作）
- [[2026-12-05-4EVER-Exact-Volumetric-Video-4D-Ellipsoids]] — 4D 椭球精确体积视频渲染
- [[2026-12-11-Szu-Tu-Wu-Chang-Syu-Liu-Chao-Liu-VITRO-Gaussian-Ray-Tracing-Refractive-Containers]] — 折射容器中的高斯光线追踪
- [[2026-12-07-Xie-Shen-Wu-VFOM-GS-Relightable-Gaussian-Smoke]] — 光侧透射显式化
- [[2026-11-09-NanoVDB-Dynamic-GPU-Sparse-Grids]] — 动态 GPU 体素网格
- 论文内相关：4DGS、FreeTimeGS、SharpTimeGS、4DSloMo、HexPlane、FCVG、MoMo

---

## 实现建议

- **实现难度**：**中高**。三个组件本身都不复杂（HexPlane 有成熟实现、位移 MLP 很轻、Beta 核是一行公式），难点在**数据构造**（交替帧下采样、异步数据集）与**联合优化调参**（`σ_i` 初值、`b_i` 初值、致密化策略的耦合）
- **预期性能**：未报告速度；但 HexPlane 查询 + 位移解码相对 3DGS 渲染是**轻量**增量，主要开销在**逐高斯的时间偏移缩放**与**Beta 核求值**（可预计算/向量化）
- **适用场景**：
  - ✅ **时序流体的紧凑高斯代理**（填补 VolGauss 明确留下的空白）——**把 Beta 核当成"流体图元的存活期模型"**
  - ✅ 高帧率流体回放（高速摄影下的水体、烟雾）
  - ✅ 需要"训练帧 + 任意子帧"一致性的实时预览
  - ⚠️ 不适合需要**物理正确**流体行为的场合（这不是模拟器）

### ⭐ 对流体渲染落地路线的三条具体启示

1. ⭐⭐ **Beta 核是"粒子/体积元存活期"的理想模型**。流体渲染里喷溅、飞沫、烟雾团块的"出生—衰减"过程，传统做法常用高斯时间核（**长尾 → 拖尾**）。本篇的**紧支撑 Beta 核**给出：有限寿命 `σ_i` + 可调剖面 `b_i`，**结构上就对应"在有限时间窗内存在、临近边界快速淡出"**。可直接移植到粒子 splat / 体积元代理的可见性调制。
2. ⭐ **"运动场管位置、可见性核管贡献"的正交分解值得沿用**。很多流体代理把"位置随时间"和"随时间变淡"揉在一个形变/衰减参数里，导致二者互相耦合、难以独立调参。TimeResGS 把它拆成两个独立机制（`d_i(t)` 与 `B_i(t)`），**工程上更可控**。
3. ⭐ **HexPlane 时空特征 → 位移系数**，是"**从流体模拟的时序输出学一个连续时空代理**"的现成范式。流体模拟输出天然是规则时间序列，可直接作为 `t` 维喂入 HexPlane。
   ⭐ **但要警惕**（延续 12-10 期 Evolving Gaussian Subspace 的教训）：**学出来的运动场不保证物理正确**。若用它反推流体参数，必须做**跨求解器/跨分辨率重放验证**，否则只是在拟合运动场本身。

---

## 相关笔记

- [[2026-12-11-Daily-Paper-Search-Report]]
- [[2026-12-11-Szu-Tu-Wu-Chang-Syu-Liu-Chao-Liu-VITRO-Gaussian-Ray-Tracing-Refractive-Containers]]
