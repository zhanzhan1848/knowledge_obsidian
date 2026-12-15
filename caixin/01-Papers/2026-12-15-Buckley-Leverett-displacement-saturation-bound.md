---
type: paper
created: 2026-12-15
updated: 2026-12-15
tags: [paper, MultiphaseFlow, PorousMedia, BuckleyLeverett, EntropyInequality, ReservoirSimulation]
status: processed
domain: fluid
agent: caixin
source: https://arxiv.org/abs/2612.22453
---

# Buckley--Leverett Displacement as a Universal Bound on Saturation Distributions in Heterogeneous Reservoirs

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Buckley--Leverett Displacement as a Universal Bound on Saturation Distributions in Heterogeneous Reservoirs |
| **arXiv ID** | 2612.22453v1 |
| **作者** | Sofianos-Panagiotis Fotias |
| **分类** | cs.CE, physics.flu-dyn |
| **发表** | arXiv 2026-12-14 |
| **链接** | [原文](https://arxiv.org/abs/2612.22453) |
| **PDF** | https://arxiv.org/pdf/2612.22453 |
| **代码** | 未提供 |

---

## 核心贡献

> 证明经典 Buckley-Leverett 解不仅给出累产油量基准，还通过水守恒方程的熵不等式，给出**任意孔隙体积分数内水侵入量的普适上界**——该界与渗透率分布和流场演化完全无关。

1. **普适上界**：对任何给定的孔隙体积分数，水侵入累积量不超过 Buckley-Leverett 剖面的对应值
2. **与渗透率无关**：上界**独立于渗透率分布**与速度场的演化
3. **贯穿突破前后**：界在突破前与突破后均成立
4. **锐界 (sharp bound)**：BL 剖面给出的界是**锐的**（sharp）
5. **附加约束**：已知累产油量时，界进一步收紧可行饱和度分布，并给出水饱和度**必须增加的最小孔隙体积**
6. **理论定位**：把 Buckley-Leverett 理论从"累产基准"扩展为"储层内驱替浓度分布的基本参照"

---

## 控制方程

**不可压两相流**（初始未侵入的储层，共同的单调分流量函数，忽略重力与毛管力）：

$$\nabla\cdot(\mathbf{u}_t) = 0, \qquad \mathbf{u}_t = -\mathbf{K}\frac{k_{r,\alpha}(S_w)}{\mu_\alpha}\nabla p_\alpha$$

$$\phi\frac{\partial S_w}{\partial t} + \nabla\cdot(\mathbf{u}_w) = q_w$$

**Buckley-Leverett 方程**（一维，等效）：

$$\frac{\partial S_w}{\partial t} + \frac{\partial f(S_w)}{\partial x} = 0, \qquad f(S_w) = \frac{k_{r,w}/\mu_w}{k_{r,w}/\mu_w + k_{r,o}/\mu_o}$$

**熵不等式**（源自水守恒方程）给出对任意孔隙体积分数 $V$ 的水侵入量上界：

$$\int_{S_w > S_{\rm th}} \phi S_w\, dV \le \mathcal{S}(S_{\rm th}, \; W_i), \qquad \mathcal{S} \text{ 由 BL 解确定}$$

其中 $W_i$ 为累计注入量。界的形式为：

$$\boxed{\;\mathcal{W}(V) \le \mathcal{W}_{\rm BL}(V; W_i)\;}$$

---

## 数值方法

- **离散化**：解析推导 + 多维数值模拟验证
- **求解器**：一维 BL 解析解作为参照；多维均质/非均质储层的显式有限体积模拟
- **稳定性**：
  - 熵不等式对任意离散化成立（是连续方程的弱性质）
  - 数值模拟中计算累产油量与水侵入分布以验证界的锐度
- **适用条件**：单调分流量函数 $f(S_w)$、忽略重力与毛管力、初始未侵入

---

## 计算成本

- **网格需求**：多维储层网格（验证部分），生产中为后处理分析
- **时间步长**：显式输运推进，CFL 约束
- **并行性**：完全并行
- **优势**：界的检验是**后处理 O(N)** 操作，可作为油藏模拟器的**内建 QC 检查**

---

## 实验结论

- **数据集**：异质储层，含动态变化的井控（well controls）
- **基线**：经典 Buckley-Leverett 理论（仅作为累产油量基准）
- **结果**：
  - BL 累积极限分布在**每一个孔隙体积分数**上都是**锐的上界**
  - 突破前与突破后**均成立**
  - 上界**独立于渗透率分布与流场演化**
  - 已知累产油量时，界进一步限制可行分布并给出**最小孔隙体积**（水饱和度必须增加的体积）
  - 动态井控下的模拟展示了这些限制的实际意义及其对分流量关系的依赖

---

## 局限性

- 假设单调分流量函数（强非均质与毛管力主导时失效）
- 忽略重力与毛管力（实际储层中重力分异重要）
- 仅适用于不可压两相流
- "锐性"在极端非均质 + 复杂井控下的数值验证有限
- 未给出界被违反的物理条件清单

---

## 相关工作

- [[2026-12-15-Hybrid-numerical-neural-two-phase-porous-media]]
- [[2026-12-15-particle-collision-multiplicity-inertia-size-ratio]]

## 实现建议

- **实现难度**：✅ 推荐实现 — 界的计算是解析的（由 BL 解给出），可作为后处理模块快速集成
- **预期性能**：O(N) 后处理开销，可忽略；可用于在线监测
- **适用场景**：油藏数值模拟的**质量守恒校验**、历史拟合合理性检查、水驱效率评估、反演/历史拟合中的正则化约束；建议集成到生产级油藏模拟器作为内建诊断工具
