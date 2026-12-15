---
type: paper
created: 2026-12-15
updated: 2026-12-15
tags: [paper, ParticleDynamics, TwoWayCoupling, InertialParticles, CollisionEfficiency, Granular]
status: processed
domain: fluid
agent: caixin
source: https://arxiv.org/abs/2612.22061
---

# Beyond first contact: the influence of particle size and inertia on collision multiplicity

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Beyond first contact: the influence of particle size and inertia on collision multiplicity |
| **arXiv ID** | 2612.22061v1 |
| **作者** | Kaustuv Lahiri, Pablo Mininni, S. Ravichandran |
| **分类** | physics.flu-dyn |
| **发表** | arXiv 2026-12-14（18 页，7 图） |
| **链接** | [原文](https://arxiv.org/abs/2612.22061) |
| **PDF** | https://arxiv.org/pdf/2612.22061 |
| **代码** | 未提供 |

---

## 核心贡献

> 通过直接数值模拟研究惯性粒子与有限尺寸收集体的**多次碰撞**，发现单次接触截断假设严重低估碰撞机会：低惯性粒子最多可再发生 47% 的附加碰撞，尾流脱落区高阶碰撞中"背向碰撞"比例从约 4% 升至约 70%。

1. **多次碰撞建模**：粒子从收集体表面**弹性反弹**并继续被流场携带，而非首次接触即终止轨迹
2. **两个独立参数**：粒子惯性与粒子/收集体尺寸比**独立变化**
3. **首次碰撞效率**：随惯性与尺寸比**双增**（与惯性碰撞和拦截一致）
4. **后续行为复杂依赖**：二次及以上碰撞行为对惯性与尺寸比的依赖复杂
5. **显著的附加碰撞量**：低惯性 $St=0.2$ 且有限尺寸的粒子，若至少碰撞一次，可再发生**高达 47%** 的附加碰撞
6. **高阶碰撞的方向反转**：在 $Re=100$ 的脱落尾流中，背向碰撞比例从首次碰撞的约 **4%** 升至第四次碰撞的约 **70%**

---

## 控制方程

**二维流绕圆柱收集体的直接数值模拟**，惯性粒子单向耦合：

$$\frac{d\mathbf{x}_p}{dt} = \mathbf{u}(\mathbf{x}_p), \qquad \frac{d\mathbf{v}_p}{dt} = \frac{\mathbf{F}_{\rm drag}}{m_p}$$

**线性 Stokes 阻力**：

$$\mathbf{F}_{\rm drag} = 6\pi\mu a_p(\mathbf{u} - \mathbf{v}_p) \quad (Re_p \ll 1)$$

**Stokes 数（惯性参数）**：

$$St = \frac{\tau_p}{T} = \frac{\rho_p a_p^2 u_{\rm typ}}{18\mu L}$$

**碰撞后**：粒子从收集体表面**弹性反弹**（恢复系数 1），继续单向耦合地被流场平流。

**碰撞效率**定义：$\eta = \text{实际碰撞粒子数}/\text{总粒子数}$；高阶碰撞效率：$\eta_k = \text{第 } k \text{ 次碰撞粒子数}/\text{总粒子数}$。

---

## 数值方法

- **离散化**：2D 直接数值模拟（DNS）+ 亚网格位置的粒子追踪（sub-grid positions）
- **求解器**：直接求解 N-S 方程得到流场；粒子用线性 Stokes 阻力单向耦合
- **碰撞处理**：几何碰撞检测 + 弹性反弹（恢复系数 $e=1$）
- **稳定性**：
  - 粒子为被动（无质量反馈），无双向耦合不稳定性
  - DNS 需解析脱落涡（$Re=100$）→ 网格要求高
  - 亚网格粒子追踪避免粒子穿越涡核
- **参数扫描**：$St$ 与尺寸比独立变化，最多统计 4 次碰撞

---

## 计算成本

- **网格需求**：DNS 需分辨 $Re=100$ 的脱落涡（$Re$ 越高越贵）
- **粒子数**：统计 4 阶碰撞需大量粒子样本
- **时间步长**：受 DNS CFL 与粒子轨迹精度限制
- **并行性**：粒子追踪完美并行；DNS 并行良好
- **成本**：中等（2D DNS + 大量粒子）

---

## 实验结论

- **数据集**：二维绕圆柱流动，$Re=100$；独立扫描 $St$ 与尺寸比
- **基线**：传统"首次接触即终止"的碰撞效率计算
- **结果**：
  - 首次碰撞效率随惯性与尺寸比双增（惯性碰撞 + 拦截）
  - $St=0.2$、有限尺寸、至少碰撞一次的粒子 → **最多 47% 附加碰撞**
  - 脱落尾流（$Re=100$）：背向碰撞比例 **4%（首次）→ 约 70%（第四次）**
  - **结论**：粒子惯性控制对收集体的**接近通道**，而惯性与有限尺寸**共同决定首次撞击是否终结该相互作用**

---

## 局限性

- 二维（真实收集体为三维球体）
- 单向耦合（忽略粒子对流场的反作用）→ 多体效应缺失
- 线性 Stokes 阻力（$Re_p \ll 1$），高惯性区需非线性阻力与升力
- 弹性反弹（恢复系数 1）——实际冰晶-霰过程为部分粘附
- 统计最多 4 次碰撞，更高阶未考察

---

## 相关工作

- [[2026-12-15-online-ML-DMS-rarefied-gas-collision-model]]
- [[2026-12-15-Buckley-Leverett-displacement-saturation-bound]]
- [[2026-12-15-active-rotating-particles-slow-flow]]

## 实现建议

- **实现难度**：✅ 推荐实现 — 在既有 DNS + 粒子追踪框架上仅需改碰撞逻辑（反弹 vs 终止）
- **预期性能**：额外成本极小；粒子数需求增加
- **适用场景**：冰雹-霰碰撞、过滤器/采样器效率、粉尘捕集、催化器结垢、聚合物流体力学中的粒子碰撞统计；可修正既有仅统计首次碰撞的效率公式
