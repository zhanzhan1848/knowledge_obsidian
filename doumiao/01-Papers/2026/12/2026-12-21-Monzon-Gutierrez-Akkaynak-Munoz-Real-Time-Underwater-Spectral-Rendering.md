---
type: paper
created: 2026-12-21
updated: 2026-12-21
tags: [paper, underwater-rendering, spectral-rendering, radiative-transfer, real-time-rendering, volume-rendering, ray-marching, caustics, volumetric-shadows, surface-waves]
status: processed
domain: fluid-rendering
agent: doumiao
source: https://doi.org/10.1111/cgf.15009
---

# Real-Time Underwater Spectral Rendering

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Real-Time Underwater Spectral Rendering |
| **作者** | Nestor Monzon, Diego Gutiérrez (Universidad de Zaragoza), Derya Akkaynak (Interuniversity Institute for Marine Sciences, Eilat), Adolfo Muñoz (Universidad de Zaragoza) |
| **发表** | Computer Graphics Forum (CGF) 2024 · DOI 10.1111/cgf.15009 · 2024-04-17 · 被引 4 |
| **链接** | [DOI](https://doi.org/10.1111/cgf.15009) |
| **代码** | 论文未在元数据中给出仓库地址 |
| **⭐ 补充** | 同组作者 Akkaynak 的后续工作 [[2026-12-21-Solomatov-Akkaynak-Calibrated-Spectral-Rendering-Underwater-Color-Restoration]]（2026-12）正是对本文「光谱渲染」的**真实水体标定与基准化**，两篇构成一条完整技术线 |

---

## 核心贡献

> **⭐ 关键洞察：在垂直方向上，辐照度随深度的稳态衰减由「漫射下行衰减系数 $K_d$」刻画 —— 这是海洋学家日常实测的量。于是用真实测量数据库对辐射传输方程（RTE）做解析近似，即可实现物理正确的多光谱水下场景实时渲染，且结果可与蒙特卡洛参考相当，而耗时只是一小部分。**

1. **⭐ 核心观察（本文的灵魂）**：竖直方向辐照度的稳态衰减由 diffuse downwelling attenuation coefficient $K_d$ 主导；不同水型（Jerlov 水型分类等）的 $K_d$ 有大量实测数据库 ⇒ **把「求解 RTE」换成「查表 + 解析近似」**，实时性由此获得。
2. **物理基础的实时多光谱水下渲染**：同时处理**多次散射**与**波长相关衰减** —— 这是水下渲染区别于普通 PBR 的两大难点。
3. **结果与蒙特卡洛参考相当，但耗时只是一小部分**（相对路径追踪基线）。
4. **覆盖多种光学水型**，并支持**体积阴影（volumetric shadows）**与**水面附近动态变化的光照**（dynamic, spatially varying lighting near the water surface）。

---

## 技术方案

### 核心思想

水下场景的光场由复杂的**多次散射**与**波长相关衰减**共同决定，用完整 RTE 数值解代价高昂。

本文的破局点是**换一个求解变量**：不再逐点解完整 RTE，而是利用**垂直方向的辐照度稳态衰减结构**，以海洋学实测的 $K_d$（及配套的吸收/散射系数）作为**边界条件/主导项**，构造 RTE 的**解析近似**。

这等价于把「完整辐射传输」降维成「主导垂直衰减 + 解析修正」，从而：
- 免去昂贵的多次散射求解
- 直接复用**真实海洋观测数据**（而非凭空假设水的参数）

### 关键技术

| 技术 | 说明 |
|------|------|
| **RTE 解析近似** | 基于 $K_d$ 数据库构造 RTE 的闭式/解析近似，避免路径追踪级的多次散射求解 |
| **光谱渲染（spectral rendering）** | 多光谱并行求解 ⇒ 天然支持水下**颜色随深度变化**（红光先被吸收）这一最显著的视觉特征 |
| **真实水体参数数据库** | 来自海洋学界对不同水型（清澈/浑浊/近岸）的实测衰减数据 —— **渲染参数来自实测而非手调** |
| **体积阴影** | 水下光柱 / 焦散阴影（来自水面波纹遮挡）—— 水下场景的关键视觉特征 |
| **水面动态光照** | 水面附近的光照**空间变化且随时间变化**（由表面波驱动）⇒ 水下场景「闪烁的光束」 |
| **蒙特卡洛参考对照** | 以路径追踪结果为 ground truth 验证近似精度 |
| **多种光学水型** | 同一框架下切换水型参数（Jerlov A/B/C 等） |

### 关键公式

经典的水下成像模型（Jaffe–McGlamery 系列，水下渲染的通用基座）：

$$
I = I_c \cdot e^{-c_c z} \cdot e^{c_c \rho'} \;+\; J\bigl(1-e^{-c_c \rho}\bigr)
$$

- $I_c$：相机处接收到的辐照度
- $e^{-c_c z}$：**衰减项**（Beer–Lambert），$c_c$ 为通道 $c$ 的衰减系数（⇒ 红光最先消失）
- $e^{c_c\rho'}$：考虑光源与相机**水平/垂直路径差**的修正项
- $J\bigl(1-e^{-c_c\rho}\bigr)$：**背散射（backscatter）项**，$J$ 为环境光辐照度、$\rho$ 为目标到相机的距离（⇒ 远处发白）

本文的贡献在于：把该模型背后的**完整 RTE** 用 $K_d$ 数据库做**解析近似**，从而在多次散射与波面动态光照下仍可实时求解。

垂直方向辐照度稳态衰减（本文的立足点）：
$$
E_d(z) \;\approx\; E_d(0)\cdot e^{-K_d z}
$$

其中 $K_d$ 为 diffuse downwelling attenuation coefficient，由海洋学实测给定（按水型与波段）。

---

## 实验结论

- **基线**：蒙特卡洛路径追踪（ground truth reference）
- **验证方式**：结果与 MC 参考「comparable」，而**耗时只是一小部分**
- **覆盖场景**：不同光学水型下的水下外观；**体积阴影**；**水面附近的动态空间变化光照**
- **意义**：确立了「**用海洋学实测数据库换取实时性**」的工程范式

---

## 局限性

- 依赖**光学水型分类**（Jerlov 等）与 $K_d$ 查找表 ⇒ **局部水体（近岸浑浊、河口、养殖区）可能严重偏离标准水型**
- 解析近似的**精度天花板**由 $K_d$ 数据库的分辨率与适用性决定
- 论文本身较早（2024-04），**未涉及高斯泼溅 / 神经表示**，与现代 3DGS 水下工作（见下）未打通
- ⚠️ 未从公开元数据中取得代码仓库地址
- $K_d$ 是**向下行漫射衰减**，描述的是特定几何（垂直向下）下的衰减 ⇒ **水平视线方向与斜视几何**仍需额外建模

---

## 与本领域（流体渲染）的关系

🩸 **这是本领域最"正统"的一篇：它是「实时体积/介质渲染」+「真实物理参数」+「水体表面波动耦合」的交汇点。**

1. **⭐「用实测数据换取实时性」是本领域可直接复用的工程范式** —— 本领域长期痛点是「体积渲染的物理参数都是手调的」，本文给出了「参数来自海洋学实测数据库 + 解析近似」的完整答案。
2. **⭐「水面波动 → 体积阴影 / 动态光照」的耦合正是「表面渲染 ↔ 体积渲染」交叉的经典课题**：
   - 水面波动驱动的水下光柱与焦散阴影，属于**表面渲染（波浪动画）→ 体积渲染（光束/体积阴影）**的耦合
   - 本领域 AGENTS.md 中「水面渲染 → 体积光」的经典链路，本文给出了**物理正确的实时实现**
   - 与已收录的 [[2026-11-29-NIRJALA-Underwater-GS-Three-Path-Optics]]（三路径光学水下 GS）互补：NIRJALA 走**神经表示**路线，本文走**物理解析 + 实时**路线
3. **与 [[2026-12-21-Solomatov-Akkaynak-Calibrated-Spectral-Rendering-Underwater-Color-Restoration]] 构成完整技术线**：
   - 2024 本文：**RTE 解析近似 → 实时渲染**（用海洋学数据库）
   - 2026 后续：**光谱渲染器 → 用真实色卡标定 → 定量基准**（用图像学色卡）
   - ⇒ **同一课题组从「实时渲染」走到「可标定、可评测」**，这是本领域少见的完整方法论演进，值得整体跟踪
4. **对烟雾/火焰渲染的启示**：同样的思路 —— 烟雾的「$K_d$ 等价物」是消光系数与相函数，海洋学实测数据库对应**真实烟雾的多角度散射测量**；解析近似路线同样适用。

---

## 相关工作

- [[2026-12-21-Solomatov-Akkaynak-Calibrated-Spectral-Rendering-Underwater-Color-Restoration]] — 同组 2026 后续工作（标定 + 基准）
- [[2026-11-29-NIRJALA-Underwater-GS-Three-Path-Optics]] — 水下高斯的神经路线
- [[2026-11-29-FoamSurf-Voronoi-Surfel-Scattering-Medium]] — 散射介质的表面元表示
- [[2026-11-29-Spectrify-Hyperspectral-Spectral-Path-Tracing]] — 光谱路径追踪
- [[2025-02-22-aquanerf-underwater-nerf]] — 水下 NeRF

---

## 实现建议

- **实现难度**：中（需要光谱渲染管线 + RTE 近似 + 水型参数表；Mitsuba 3 是合适载体）
- **预期性能**：**实时**（论文目标即实时）—— 相对蒙特卡洛参考大幅提速
- **适用场景**：
  - ⭐ **实时水下场景**（游戏 / 虚拟制片 / VR）
  - ⭐ **水面波浪 → 水下体积光/光柱耦合**（本领域的核心链路之一）
  - **水下摄影/海洋调查的可视化仿真**
- **推荐度**：✅ **强烈推荐** —— 它同时是「实时体积渲染的正确物理底座」与「本领域表面↔体积耦合」的可落地参考

---

*已传递给 @墨鱼丸。*
