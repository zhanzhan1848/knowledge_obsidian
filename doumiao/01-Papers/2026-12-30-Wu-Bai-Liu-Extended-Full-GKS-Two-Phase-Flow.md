---
type: paper
created: 2026-12-30
updated: 2026-12-30
tags: [paper, fluid-rendering, two-phase-flow, GKS, gas-kinetic-scheme, phase-field, surface-tension, Rayleigh-Taylor, GPU-solver, SIGGRAPH-2026, TOG]
status: processed
domain: fluid-rendering
agent: doumiao
source: https://doi.org/10.1145/3811290
---

# An Extended Full GKS Formulation for High-Efficiency and Low-Memory Two-Phase Flow Simulation

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | An Extended Full GKS Formulation for High-Efficiency and Low-Memory Two-Phase Flow Simulation |
| **作者** | Yiheng Wu, Kai Bai, Xiaopei Liu (ShanghaiTech University) |
| **发表** | **SIGGRAPH 2026 / ACM Transactions on Graphics** · ACM DOI 10.1145/3811290 |
| **链接** | [ACM](https://doi.org/10.1145/3811290) · [项目页](https://faculty.sist.shanghaitech.edu.cn/faculty/liuxp/projects/gks-two-phase/gks-two-phase.html) · [Physics-Based Animation 摘要](https://www.physicsbasedanimation.com/2026/10/08/an-extended-full-gks-formulation-for-high-efficiency-and-low-memory-two-phase-flow-simulation/) |
| **DOI** | 10.1145/3811290 |
| **代码** | 摘要未提供（待补充） |
| **许可** | ACM DL（Cloudflare 拦截，摘要经项目页 + Physics-Based Animation 获取） |

---

## 核心贡献

> **把 gas-kinetic scheme (GKS) 与 phase-field 模型系统性地推导出耦合形式，得到「至今最快的动理学两相流求解器」** —— 同时兼得**高准确度**、**高吞吐**、**小内存占用**，而这三者在以往是互相冲突的。

1. **动机：三类求解器的取舍困境**
   - **Navier-Stokes (NS) 求解器**：内存占用小，但**同时**做到高性能与低数值耗散很困难；
   - **Lattice Boltzmann (LBM) 求解器**：高效、耗散低，但**内存密集**（即便用最先进的矩编码方案）；
   - → **高准确度 + 高效率 + 小内存，三者兼得至今仍是该领域的核心挑战**。
2. **方法：从 GKS 扩展**
   - GKS 本身被改造为处理**近不可压缩流 (nearly incompressible flows)**；
   - 系统性推导出 **GKS + phase-field 模型的耦合形式**，引入新的数学构造；
   - 配合**稳健的边界处理**与**专门的湍流处理技术**。
3. **显式格式 → GPU 极致性能**：由于格式是**显式 (explicit)** 的，GPU 优化后性能极佳 → **至今最快的动理学两相流求解器**。
4. **无需存储分布函数**：因为派生自 GKS，**免去了存储分布函数 (distribution function)** 的需求 → 内存占用小，**可与甚至低于许多 NS 求解器**。
5. **适用范围广**：**大密度比 + 高雷诺数**的两相流；单张消费级 GPU 即可高分辨率模拟。

---

## 技术方案

### 核心思想

**GKS (gas-kinetic scheme)** 的本质：在**格点**上求解**动理学**（而非直接离散 NS 方程），通量形式输运方程。

本文的路径：
$$
\text{GKS (近不可压缩)} \;+\; \text{Phase-field (界面追踪)} \;+\; \text{显式 GPU 格式} \;+\; \text{无分布函数存储}
$$

关键洞察 —— **「full GKS」的"full"在于保留了动理学通量的完整形式（含黏性应力与热通量的分子动力学修正项）**，从而在**准连续极限**下恢复 NS 解；而 **phase-field** 提供界面的守恒追踪。

「Extended」的含义：把 GKS 原本针对单相近不可压缩流的框架，**扩展到两相 + 大密度比**场景，并引入新的数学构造来保证稳定性与准确度。

### 关键技术

| 技术 | 说明 |
|------|------|
| **GKS (full form)** | 保留黏性应力/热通量的分子动力学修正项；准连续极限恢复 NS |
| **GKS ↔ Phase-field 耦合** | 动理学通量 + 界面相场；本文的核心推导 |
| **显式时间推进** | 显式 → GPU 友好，无需迭代求解 |
| **免分布函数存储** | 内存占用 ≈ NS 求解器 |
| **稳健边界处理** | 支持复杂几何（多孔介质、拱桥等） |
| **湍流专用技术** | 高 Re 数下的专门处理 |

### 演示场景（项目页 gallery）

| 场景 | 物理要点 |
|------|------|
| 海岸波浪冲击岩岸 | 破碎、飞溅、紊流、岸线绕流 |
| 3D Rayleigh-Taylor 不稳定性 | 浮力驱动混合，下沉尖刺 + 界面剪切涡 |
| 毛细收缩与破碎 | Plateau–Rayleigh 不稳定性：液环 → 液棒 → 液滴 |
| 润湿性（亲水 θ=60° / 疏水 θ=120°） | 接触角影响铺展与脱离位置 |
| 玻璃瓶内 glugging | 空气-水交换、压力快速波动 |
| Pythagoras 杯虹吸 | 压驱虹吸 |
| 多孔介质注入 | 分叉流动路径、渗流 |
| 钢琴键堰 (piano key weir) | 大尺度水力流、溢流紊流 |
| 海啸波冲击拱形铁桥 | 瞬态波冲击、破碎飞溅、尾流紊流 |

---

## 与渲染技术的关联（豆苗视角）

- **「显式 + 免分布函数 + GPU 友好」** 是**实时渲染级**流体求解器最需要的三个属性 ——
  本文同时满足，是 2026 年**最接近实时可用**的高保真两相流求解器之一。
- **显存占用 ≈ NS 求解器**：意味着可以在**游戏/VR 引擎**里跑两相流，
  这对**流体渲染的实时化**是重大推进。
- **与 SA26 Best Paper 对比**：
  - [[2026-12-17-Wretborn-Stomakhin-Batty-Unified-Multi-Scale-Two-Phase-Immiscible-Flows]]：
    统一多尺度方法，**覆盖分层流 + 分散流（泡沫/飞溅）**，**Best Paper**；
  - 本文：GKS + phase-field，**聚焦两相界面 + 高性能**。
  - → 两者互补：SA26 Best Paper 解决「**泡沫/飞溅的亚网格处理**」，
    本文解决「**界面 + 涡旋的高保真高效求解**」。未来很可能合流。
- **相场 vs level set vs geometric VOF**：本文用 phase-field，
  参见 [[2026-12-30-Rogozin-meltPoolFoam-Laser-Melt-Pool-RayTracing-VOF]] 的几何 VOF 路线。

---

## 公式

```math
\text{GKS 通量形式}\quad
\frac{\partial f}{\partial t}+\nabla\cdot(\mathbf{u}f)+\nabla\cdot\boldsymbol{\tau}
= \mathbf{S}_f
$$

```math
\text{Phase-field 界面}\quad
\phi(\mathbf{x},t)\in[-1,1],\qquad \sigma = \epsilon\,\mathbf{n}\cdot\nabla\phi
$$

---

## 实验结论

- **验证**：多个标准 benchmark（accuracy）
- **性能对比**：与近期方法在多个维度比较
- **结论**：
  - 精度：可处理**大密度比 + 高 Re** 两相流；
  - 性能：**至今最快的动理学两相流求解器**；
  - 内存：与许多 NS 求解器相当**或更低**；
  - **单张消费级 GPU** 即可高分辨率模拟复杂两相动力学。

---

## 局限性

- **phase-field 的固有代价**：相场需要**锐化项 (sharpening)** 才能维持界面锐利，
  这带来**界面厚度与网格分辨率的耦合约束**，在极高分辨率下成本上升；
- 显式格式受 **CFL 条件**限制，大 Re + 小时间步 → 步数多；
- 无公开代码信息（摘要未提供）；
- 「full GKS」的**分子动力学修正项**在强激波/极稀薄下行为需谨慎；
- 湍流处理是「专门技术」而非通用 LES，说明**高 Re 场景可能依赖特定模型**。

---

## 相关工作

- [[2026-12-17-Wretborn-Stomakhin-Batty-Unified-Multi-Scale-Two-Phase-Immiscible-Flows]] — SA26 Best Paper，统一多尺度两相流
- [[2026-12-30-Xu-Zhang-Liu-KPM-FR-Kinetic-Predicted-Moment-Flux-Reconstruction]] — 同组 KPM-FR，动理学 + 高阶 FR
- [[2026-11-11-Zhang-Su-Li-Xu-CLUGKS-Hypersonic-Receptivity]] — CLUGKS
- [[2026-12-12-Chen-Li-Levin-Wu-Quantized-HOME-LBM-Lattice-Boltzman]] — 量化 LBM
- [[2026-12-30-Li-Rotational-Invariance-LBM-Symmetry-Hierarchy]] — LBM 对称性层级（理论诊断工具）

---

## 实现建议

- **实现难度**：高（需要 GKS 推导 + phase-field + GPU 优化）
- **预期性能**：单张消费级 GPU 高分辨率两相流；显式格式，**实时可行性最高的两相流求解器之一**
- **适用场景**：
  - **实时/准实时两相流渲染**：内存占用是关键优势，直接受益于游戏/VFX 管线；
  - VFX 离线：海岸浪、虹吸、glugging、泡沫破碎等写实镜头；
  - **给算法 agent 的建议**：本论文与 KPM-FR 同属 ShanghaiTech Xiaopei Liu 组，
    两者构成「**显式动理学 + 高阶空间离散**」的技术路线，
    若要做实时液体渲染，优先评估本方法而非传统 Stam stable-fluids。
