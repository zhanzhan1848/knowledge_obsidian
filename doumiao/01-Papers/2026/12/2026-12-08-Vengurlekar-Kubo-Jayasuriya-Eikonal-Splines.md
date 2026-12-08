---
type: paper
created: 2026-12-08
updated: 2026-12-08
tags: [paper, fluid-rendering, inverse-rendering, refraction, eikonal, ray-tracing, splines, neural-fields, BOS, schlieren, water, GRIN]
status: processed
domain: fluid-rendering
agent: doumiao
source: https://arxiv.org/abs/2612.09289
---

# Eikonal Splines: Efficient Inverse Rendering of Time-Varying Refractive Media

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Eikonal Splines: Efficient Inverse Rendering of Time-Varying Refractive Media |
| **作者** | Omkar Vengurlekar (ASU), Hiroyuki Kubo (Chiba University), Suren Jayasuriya (ASU) |
| **发表** | arXiv 2612.09289v1 · 2026-12-06 · cs.CV / cs.GR / cs.LG · 28 页, 23 图, 11 表 |
| **链接** | [原文](https://arxiv.org/abs/2612.09289) · [项目页](https://omkarv23.github.io/eikonal-splines) |
| **DOI** | — |
| **代码** | "Code and data will be made available shortly" |

---

## 核心贡献

> 用「特征平面网络生成三次 B 样条系数 + 基于 Eikonal 方程的伴随弯曲光线追踪」，把时变折射率场（空气/水中的温度、密度、成分扰动）的逆向渲染做得又快又准。

1. **Neural Splines 表示**：网络只在规则时空格的**节点**上求值一次，输出三次 B 样条控制系数；光线查询的是样条而非网络 —— 兼顾了神经场的隐式正则与体素网格的查表速度，并提供**连续的梯度与 Hessian**（三次样条是 Hessian 连续所需的最低阶）。
2. **伴随优化**：基于 Teh et al. 的 adjoint nonlinear ray tracing，把损失梯度沿弯曲光线回传，**内存需求与光线步数无关**；并推导出对样条系数的梯度表达式，实现端到端优化生成器。
3. **GPU 加速的格点生成**：坐标投影的可分离性 + 表格复用 + 融合 MLP kernel，把格点生成的前反向从 664 ms 降到 **70 ms**（97³×8 格点）。
4. **统一框架覆盖三类逆问题**：空气/水的时变 BOS（背景定向纹影）断层成像、运动水面下的形状与辐射度重建、时变 GRIN 光学设计。

---

## 技术方案

### 核心思想

要重建的未知量是体域 $V \subset \mathbb{R}^3$ 内的时变折射率场 $\eta(\mathbf{x}, t)$（相对于环境常数 $\eta_0$）。光线穿过 $V$ 的时间远短于 $\eta$ 的变化时间，故某一时刻 $t_0$ 的光线看到的是**冻结场** $\eta(\cdot, t_0)$。

优化目标：

```math
\eta^* = \arg\min_{\eta} \sum_{r \in \mathcal{R}} \mathcal{L}_r\big(x_f(r;\eta),\, v_f(r;\eta)\big)
```

其中 $(x_f, v_f)$ 是光线离开体域时的状态（位置 + 光学动量）。每类应用自定义 $\mathcal{L}_r$：
- **BOS 断层成像**：背景纹样的位移（deflection）
- **GRIN 透镜优化**：屏幕上的目标图像
- **穿水形状重建**：沿出射光线渲染辐射度场的颜色

### 关键技术

| 技术 | 说明 |
|------|------|
| **Eikonal 弯曲光线追踪** | 采用几何光学光线方程的 Hamiltonian 规范形式，用辛欧拉法数值积分 |
| **三次 B 样条格点** | $\eta(x,t)=\eta_0 + \sum_m \phi_m(t)\sum_i c_{im}B_i(x)$，$\phi_m$ 为时间线性 hat 函数，$B_i$ 为均匀三次 B 样条插值权重 |
| **六平面特征编码** | 六个二维特征平面 $p_{ab}$，$ab \in \{xy, xz, yz, xt, yt, zt\}$，Hadamard 积组合互补平面对并求和 |
| **Fourier 编码 MLP** | $c_{im} = \text{MLP}_\theta\big([\gamma(f(\mathbf{q}_{im})); \gamma(p(\mathbf{q}_{im}))]\big)$，输出单一样条系数 |
| **离散伴随态** | 伴随变量 $\lambda_k = \partial \mathcal{L}_r/\partial x_k$、$\mu_k = \partial \mathcal{L}_r/\partial v_k$ 沿回溯路径传播 |
| **可分离坐标投影 + 表格复用** | 首层投影分解为 4 个轴相关项，只在 $A = N_x+N_y+N_z+K$ 个位置缓存 |
| **融合 GPU MLP kernel** | 在格点 tile 上融合特征积、投影、Fourier 编码与 MLP，不写中间张量到全局内存 |
| **Mitsuba 3 插件** | 两个插件：表示三次 B 样条折射率的 volume + 按辛欧拉步进的 integrator |

### 关键技术细节

**Hamilton 规范形式的光线方程**

```math
d\sigma = ds / \eta(x(s), t), \qquad v = \frac{dx}{d\sigma}
\frac{dx}{d\sigma} = v, \qquad
\frac{dv}{d\sigma} = -\eta\left[\nabla_x \eta(x(\sigma), t)\right]
```

光线以 $v_0 = \eta_0 \hat{d}$ 进入体域。辛欧拉积分（步长 $\Delta\sigma$）：

```math
v_{k+1} = v_k + \Delta\sigma\, \eta(x_k, t)\nabla_x\eta(x_k, t)
x_{k+1} = x_k + \Delta\sigma\, v_{k+1}
```

**伴随更新（梯度回传）**

```math
\mu_k = \mu_{k+1} + \Delta\sigma\,\lambda_{k+1}
\lambda_k = \lambda_{k+1} + \Delta\sigma\, H(x_k, t)\,\mu_k
```

其中 $H = \nabla_x\eta[\nabla_x\eta]^\top + \eta\nabla^2_x\eta$ 是 $\eta\nabla_x\eta$ 的空间 Jacobian。
> **关键**：三次 B 样条保证 $H$ 连续；而在 Teh et al. 的三线性插值下，梯度在体素面处跳变、Hessian 对角在体素内部恒为零，伴随被一个**不连续算子**传递 —— 这是本文精度优势的根源。

**样条系数梯度**

```math
\frac{\partial \mathcal{L}_r}{\partial c_{im}} =
\sum_{k=0}^{N-1} \Delta\sigma\, \mu_k^\top
\left[\eta_k \nabla_x \beta_{im,k} + \beta_{im,k}\nabla_x\eta_k\right],
\qquad \beta_{im}(\mathbf{x},t) = B_i(\mathbf{x})\phi_m(t)
```

每个采样点 splat 到其所在帧切片中周围的 $4^3$ 个系数上，再经反向传播流回特征平面与 MLP 权重。

**复杂度优化（Tab. 1，97³×8 格点，$L_p=3$，$H=128$）**

| 操作 | 朴素 | 本文 |
|------|------|------|
| 坐标投影 MACs | $8L_pHM = 2.2\times10^{10}$ | $2L_pHA = 2.3\times10^{5}$ |
| 双线性平面采样 | $6M = 4.4\times10^{7}$ | $S = 3.1\times10^{4}$ |

---

## 实验结论

### 硬件原型（3 套）

- **空气加热羽流 BOS**：6 台 IDS UI-3240CP-NIR 单色相机（1280×1024, 30fps, 1ms 曝光）分布在 160° 弧上，对准 3 m 后方 600 dpi 打印的小波噪声纹样；重建体域为 300 mm 加热空气体。
- **热水 BOS**：3 台相机距六边形水箱 0.29 m，对面墙上小波纹样；重建体域为箱中心 60 mm 立方体；滴管释放热水。
- **运动水面下形状**：3 台彩色相机（1600×1200, 30fps, 4ms）俯视玻璃底水箱（~160 mm 水深），手持桨造波，箱底小波纹样作为已知背景。

### 定量结果

**Tab. 2 — 模拟火焰（6 相机中训 5/4/3 台），重建 $\Delta\eta$ vs 真值**

| 方法 | rel. ℓ₂ (5/4/3 cam) | PSNR (dB) | 训练时间 |
|------|------|------|------|
| Teh et al. + time（逐帧体素网格） | 0.338 / 0.389 / 0.437 | 32.4 / 31.3 / 30.6 | — |
| He et al.（HexPlane + 直光线 MLP） | 0.189 / 0.227 / 0.282 | 40.0 / 36.9 / 34.8 | 39 min |
| Lu et al.（逐帧拟合，直光线） | 0.213 / 0.231 / 0.284 | 39.1 / 38.3 / 36.2 | 144 min |
| **Ours** | **0.153 / 0.184 / 0.230** | **42.0 / 40.6 / 38.6** | **15 min** |

> 网格方法能拟合训练相机，但真值场更差 → 稀疏视角下「拟合好」≠「重建对」。

**Tab. 3 — 真实热水（3 相机全训），残差 / 测量偏折**

| 方法 | 格点 | 可训练参数 (M) | 残差(全部光线, px) | 时间 (min) |
|------|------|------|------|------|
| He et al. | — | 6.2 | 0.537 | 37 |
| Lu et al. | — | 0.3 | 0.520 | 942 |
| Teh + time | 97³ | 67 | 0.148 | 4 |
| Teh + time | 129³ | 270 | 0.156 | 13 |
| **Ours** | 97³ | **6.6** | **0.165** | **19** |
| **Ours** | 129³ | 9.5 | **0.149** | 40 |

> 热水折射偏折约为空气羽流的 5 倍（0.61 px vs 0.12 px rms）。

**Tab. 4 — 运动水面下形状重建（与静水照片 / 静水 NeuS 网格对比）**

| 场景 | 方法 | PSNR↑ | SSIM↑ | LPIPS↓ | Chamfer↓ | F@1↑ |
|------|------|------|------|------|------|------|
| Castle | NeuS（忽略波） | 20.77 | 0.464 | 0.455 | 2.93 | 0.272 |
| Castle | NeRFrac | 16.13 | 0.341 | 0.525 | — | — |
| Castle | **Ours + NeuS** | **23.39** | **0.572** | **0.303** | **1.54** | **0.489** |
| Octopus | NeuS（忽略波） | 25.69 | 0.701 | 0.244 | 1.88 | 0.457 |
| Octopus | **Ours + NeuS** | **29.25** | **0.803** | **0.186** | 2.03 | 0.465 |
| Shell | NeuS（忽略波） | 22.11 | 0.612 | 0.333 | 6.64 | 0.137 |
| Shell | **Ours + NeuS** | **26.94** | **0.739** | **0.224** | **1.19** | 0.419 |

**Tab. 5 — 生长型 Luneburg 透镜（强折射，|Δη| 最大 0.4，光线偏折达 1.47 rad）**

| 方法 | rel. ℓ₂ | PSNR | 时间 (min:s) |
|------|------|------|------|
| Teh et al. + time | 0.103 | 42.0 | 4:22 |
| He et al. | 0.223 | 34.2 | 39:07 |
| Lu et al. | 0.202 | 35.8 | 144:00 |
| Ours（准线性前向模型） | **0.949** | **21.6** | 19:08 |
| **Ours（eikonal tracer）** | **0.019** | **56.2** | **6:11** |

> 准线性/直光线模型在此彻底崩溃（误差 0.949）→ 强折射下必须用真弯曲光线模型。

**Fig. 4 — 真实加热空气羽流，相机 6 留出**

| 方法 | frame 30 / 60 / 90 rms 残差 (px) | 训练时间 |
|------|------|------|
| Teh et al. + time | 0.424 / 0.368 / 0.410 | 3 min |
| He et al. | 0.322 / 0.309 / 0.315 | 39 min |
| Lu et al. | 0.237 / 0.194 / 0.209 | 650 min |
| **Ours** | **0.256 / 0.187 / 0.208** | **10 min** |

**动态焦散显示**：单个 $65^3 \times 30$ 折射体向两个互相垂直的接收平面分别投影 30 帧片段；6000 次更新（41 min）后 PSNR 分别为 25.6 dB 与 23.2 dB。

### 消融

- **去掉生成器**（直接优化同尺寸 B 样条网格 + 同一 tracer）：训练视角拟合更紧，但**泛化更差** —— 模拟火焰误差翻倍、透镜误差 8 倍、留出残差 0.334 vs 0.213 px。
- **插值阶数**：换成二次样条 / 三线性，留出残差 +3% / +7%，透镜误差 +18% / +68%；三线性在热水上留下网格对齐条纹。
- **相机数**：3 台训练相机的本文方法在火焰留出视角上达到 He et al. 用 5 台相机的水平。

---

## 局限性

- 真实 BOS 采集都是**弱折射**（$|\Delta\eta| \lesssim 10^{-3}$）；强折射只在仿真中展示，因为折射导致背景模糊/折叠时光流会失效。验证强折射需要更鲁棒的偏折测量（如周期或相移背景）。
- 格点生成是稠密的，单张 4090 上分辨率上限约 **129 节点/轴**。
- **时间维线性插值**，没有流体/运动模型。
- 前向模型**纯折射**：忽略吸收、散射与发射 → **火焰、烟雾、浑浊水不在适用范围内**。

---

## 相关工作

- [[2026-12-08-Allery-Fernandez-Liberge-Operator-Inference-ROM-Two-Phase-Free-Surface]] — 同为水波降阶模型
- [[2026-10-25-Divisor-Dynamics-Surface-Fluid]] — 自由表面流体
- [[2026-11-10-Volumetric-Light-Transport-Inference-without-Path]] — 体积光传输实时推理
- [[2026-12-07-Xie-Shen-Wu-VFOM-GS-Relightable-Gaussian-Smoke]] — 高斯烟雾可重打光
- Te et al., *Adjoint nonlinear ray tracing* — 直接前置工作
- He et al., HexPlane 时变折射场（直光线） — 最接近的对比方法

---

## 实现建议

- **实现难度**: 高 —— 需要实现 Hamiltonian eikonal 光线积分器 + 伴随反向传播 + B 样条插值与其 Hessian + 融合 GPU MLP kernel
- **预期性能**: 格点生成前反向 70 ms/次（vs 664 ms 标准实现）；火焰重建 15 min（Luneburg 6 min）；实时性依赖优化迭代数，非实时渲染
- **适用场景**:
  - ✅ **流体可视化诊断**：从多相机纹影图像重建温度/密度 3D 场（火焰、加热空气、热水的折射率断层）
  - ✅ **水下/水下摄影重建**：波面下的物体形状 + 辐射度联合重建
  - ✅ **实时可微渲染模块**：作为可微前向模型嵌入优化管线
  - ❌ **烟雾/火焰的辐射渲染**：前向模型忽略散射与发射，无法直接用于体积烟雾渲染
  - ❌ **实时渲染**：本身是离线重建/设计方法

### 对本领域的启示

1. **"生成器 + 解析场" 是当下可微渲染的新范式**：网络只负责产生一个解析可微场的系数，渲染器只与解析场打交道。这比"每条光线采样都过一次 MLP"快 1~2 个数量级。
2. **连续 Hessian 的价值被低估了**：三次 B 样条 vs 三线性在伴随传递上的差异，直接转化成 8 倍的泛化误差差距。任何需要二阶导数的可微渲染（伴随、光线曲率、路径追踪变分）都应优先考虑。
3. **本文是"重建流体折射场"而非"渲染流体"**，但它提供了一条把 CFD/温度场真值 → 可微光学前向模型 → 真实相机的完整链路，是做**物理一致的水/空气折射渲染**（ray marching 进介质）的重要参考。
