---
type: paper
created: 2026-12-05
updated: 2026-12-05
tags: [paper, SIGGRAPH-Asia-2026, Conference-Papers, 医学超声, 可微渲染, SDF逆向设计]
status: processed
domain: geometry
agent: wawaicai
source: https://doi.org/10.1145/3829339.3847840
---

# UltraDiff: Differentiable Ray Tracing in Ultrasound for Shape Optimization

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | UltraDiff: Differentiable Ray Tracing in Ultrasound for Shape Optimization |
| **作者** | SIGGRAPH Asia 2026 Art Gallery（作者见 ACM 记录）；arXiv 预印本 2610.07941 |
| **发表** | **SIGGRAPH Asia 2026 Art Gallery** |
| **链接** | [ACM DOI](https://doi.org/10.1145/3829339.3847840) / [arXiv](https://arxiv.org/abs/2610.07941) |
| **DOI** | 10.1145/3829339.3847840 |
| **代码** | 见 arXiv 预印本 |

---

## 核心贡献

> 把**可微渲染**范式从光传输**扩展到医学超声**：超声图像形成类似**瞬态渲染**，回波按飞行时间**分箱**而非投影到像平面。

1. **范式扩展**：基于物理的可微渲染使**基于梯度的场景参数优化**成为可能（匹配渲染图像与测量），但此前主要关注**光传输**。本文将其扩展到**医学超声**。
2. **成像物理的差异**：超声图像形成是**类瞬态渲染**——**回波按飞行时间（time-of-flight）分箱**，而非投影到图像平面。
3. **UltraDiff 框架**：模块化的**可微超声光线追踪**。
   - 把超声图像形成表述为**路径空间积分（path-space integral）**；
   - 用**换能器到组织界面的传播时间**做**门控**；
   - 推导**前向模型与其对场景参数梯度的蒙特卡洛估计器**。
4. **应用（逆向几何估计）**：从**球体**出发，优化一个 **SDF** 直至**模拟回波与实测回波匹配**，从而**恢复椎体表面**。

---

## 技术方案

### 核心思想

```
场景参数（尤其是 SDF）
   ↓
可微超声路径空间积分（前向模型）
   路径按飞行时间分箱 ⇒ 模拟回波
   ↓
模拟回波 vs 实测回波
   ↓
可微蒙特卡洛估计器 ⇒ 对场景参数的梯度
   ↓
梯度下降优化 SDF
   ↓
恢复目标形状（椎体表面）
```

**关键洞察**：**超声成像 = 瞬态渲染**。既然光学路径追踪的可微化已经成熟，**同一套路径空间 + 蒙特卡洛 + 可微化 machinery 可以直接迁移**，只需把"投影到像平面"换成"按飞行时间分箱"。

### 关键技术

| 技术 | 说明 |
|------|------|
| Path-Space Integral Formulation | 超声图像形成 = 路径空间积分 |
| Time-of-Flight Binning | 按飞行时间分箱（区别于平面投影） |
| Travel-Time Gating | 换能器↔组织界面的传播时间门控 |
| Differentiable MC Estimator | 前向与梯度均可微的蒙特卡洛估计器 |
| SDF Inverse Geometry | 由球体出发优化 SDF 恢复椎体表面 |

---

## 公式

```math
\text{(1) 超声前向模型}\quad
I(t) = \int_{\mathcal{P}} W\!\left(\text{path}\right)\,
\delta\!\left(t - \tau(\text{path})\right)\, d\text{path}
\quad\text{（回波按飞行时间 }t\text{ 分箱）}

\text{(2) 门控}\quad
\tau(\text{path}) = \tau_{\text{transducer}\to\text{interface}}
+ \tau_{\text{interface}\to\text{transducer}}

\text{(3) 可微梯度}\quad
\nabla_\theta I = \mathbb{E}\!\left[
\frac{\partial W}{\partial \theta}\,\delta(t-\tau)
+ W\,\frac{\partial}{\partial\theta}\delta(t-\tau)
\right]
\quad\text{（含 } \delta'\text{ 的路径空间求导）}

\text{(4) 逆向优化}\quad
\theta^{\star} = \arg\min_{\theta}
\bigl\| I_{\theta}(\text{SDF}_\theta) - I_{\text{meas}} \bigr\|^2
```

---

## 实验结论

- **发表**：SIGGRAPH Asia 2026 Art Gallery（短文）
- **应用**：从球体出发优化 SDF，**恢复模拟数据中的椎体表面**
- **意义**：证明"**可微超声光线追踪**"框架可行，且可承担**逆向几何估计**任务

---

## 局限性

- **Art Gallery 短文**，技术细节与实验规模有限
- 演示基于**模拟回波**，真实超声的散斑噪声与多路径干扰未充分处理
- 门控假设简化了组织界面模型
- 通用性：目前聚焦脊椎等特定解剖结构

---

## 相关工作

- [[可微渲染]]
- [[2026-12-05-FOMOS-Feature-Oriented-Meshing-SDFs]]
- [[2026-12-05-SIGGRAPHAsia2026-Adaptive-Rasterization-Compressed-SDF]]
- [[2026-12-05-Complete3D-Unified-Reconstruction-Completion]]

---

## 实现建议

- **实现难度**: 🔴 高（路径空间积分 + 可微蒙特卡洛 + 梯度估计器）
- **数值稳定性**: 🟡 中（$\delta$ 函数的求导需谨慎离散化；建议用软化核/平滑 binning）
- **依赖**: PyTorch（可微蒙特卡洛）；Mitsuba 或自研路径追踪内核
- **推荐**: ⚠️ **谨慎评估（但"瞬态渲染 = 路径空间积分"范式可借鉴）** — 领域特定（医学超声），但核心洞察有迁移价值：**任何"信号按到达时间/距离分箱"的成像问题都可以表述为路径空间积分**。若自研涉及**超声/雷达/ToF 传感**，这个框架可直接套用；且其"SDF 直接优化"的逆向几何思路与自研的隐式形状优化相容
- **开源参考**: Mitsuba 3（可微路径追踪）；PyTorch
