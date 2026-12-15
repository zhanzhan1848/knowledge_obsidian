---
type: paper
created: 2026-12-15
updated: 2026-12-15
tags: [paper, PINN, HyperbolicPDE, RelaxationSystem, RiemannSolver, ShockCapturing]
status: processed
domain: fluid
agent: caixin
source: https://arxiv.org/abs/2612.22003
---

# A relaxation system approach in Physics-Informed Neural Networks for hyperbolic conservation laws

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | A relaxation system approach in Physics-Informed Neural Networks for hyperbolic conservation laws |
| **arXiv ID** | 2612.22003v1 |
| **作者** | Jorge F. Urbán, José A. Pons |
| **分类** | physics.flu-dyn |
| **发表** | arXiv 2026-12-14 |
| **链接** | [原文](https://arxiv.org/abs/2612.22003) |
| **PDF** | https://arxiv.org/pdf/2612.22003 |
| **代码** | 未提供 |

---

## 核心贡献

> 建立 PINN 与经典近似 Riemann 求解器之间的统一松弛系统框架，揭示数值耗散选择对 PINN 解析双曲守恒律间断解能力的关键影响；提出选择性松弛压力/磁应力的策略，显著优于全通量松弛。

1. **统一松弛框架**：将 PINN 的数值耗散统一表述为松弛系统，辅助变量近似**完整物理通量**或**选定应力分量**
2. **PINN ↔ Riemann 求解器桥梁**：明确建立 PINN 与经典近似 Riemann 求解器的理论联系
3. **局部波速估计**：用局部波速估计确定松弛参数
4. **空间变松弛时间**：将耗散集中于**压缩区**（稀疏波区保持低耗散）
5. **二维 MHD 松弛推广**：引入 Bouchut 等人应力松弛系统在理想磁流体力学中的**二维扩展**
6. **选择性松弛策略**：仅松弛压力与磁应力贡献（而非全通量），改善接触间断与涡结构的分辨率，且**所需辅助变量更少**

---

## 控制方程

双曲守恒律：

$$\frac{\partial \mathbf{U}}{\partial t} + \nabla\cdot\mathbf{F}(\mathbf{U}) = 0$$

**全通量松弛系统** (Bouchut-James)：

$$\frac{\partial \mathbf{U}}{\partial t} + \nabla\cdot\mathbf{F}(\mathbf{U}) = -\frac{1}{\lambda}\left(\mathbf{Z} - \mathbf{U}\right),\qquad \frac{\partial \mathbf{Z}}{\partial t} + \nabla\cdot\left(\frac{\mathbf{Z}\otimes\mathbf{F}(\mathbf{U})}{\mathbf{U}}\right) = 0$$

**选择性（应力）松弛**：仅对部分源项引入松弛项：

$$\frac{\partial \mathbf{U}}{\partial t} + \nabla\cdot\mathbf{F}(\mathbf{U}) = -\frac{1}{\lambda}(\mathbf{Z} - \mathbf{U}) + \frac{1}{\lambda}(\mathbf{Z}_{\m non\,relaxed})$$

压力松弛（对 Euler/理想 MHD）：$Z$ 近似压力相关的应力项；磁应力松弛：$Z$ 近似 $\mathbf{B}\otimes\mathbf{B}$。

---

## 数值方法

- **离散化**：PINN（神经网络代理解），损失函数含 PDE 残差 + 辅助变量方程残差
- **求解器**：松弛系统；松弛参数 $\lambda$ 由**局部波速估计**动态确定
- **耗散结构**：
  - 空间变松弛时间 $\lambda(\mathbf{x},t)$：压缩区取小值（强耗散，锐化激波），稀疏波区取大值（弱耗散，保留结构）
  - 局部波速 $a(\mathbf{x}) = \max(|u|+c)$ 决定耗散尺度
- **选择性松弛优势**：接触间断与涡结构的分辨率提升；辅助变量数量从全通量松弛的 $n$ 降到压力/应力松弛的更少

---

## 计算成本

- **网格需求**：PINN 传统使用 collocation points（$N$ 个空间点 × $N_t$ 时间点），非结构化
- **时间步长**：PINN 通常全时间窗训练（非时间步进），松弛参数控制耗散强度
- **并行性**：**天然高度可并行** — 损失函数求和可完全并行，GPU 友好
- **成本瓶颈**：训练成本（$O(N^2 N_t)$ 网格点 × 网络宽度 × 迭代数）远高于传统格式；对比求解器时需注意此点

---

## 实验结论

- **测试集**：经典与相对论流体力学、理想磁流体力学；二维推广测试
- **结果**：
  - 成功捕获复杂波系，**锐利解析激波与接触间断**
  - 二维测试揭示松弛系统**底层结构的重要性**
  - **选择性松弛压力与磁应力**在接触间断与涡结构分辨率上**优于全通量松弛**
  - 所需辅助变量**更少**（计算效率更高）
  - 所提方法的解精度**可与经典数值方法竞争**（对所考察流动）

---

## 局限性

- 训练成本高，实时性差；不适用于快速瞬态
- PINN 谱偏差 (spectral bias) 仍是根本挑战，连续松弛时间依赖
- 接触间断虽改善但仍是难点（张量分裂带来的误差）
- 未涉及复杂湍流与高维问题
- 与解析解严格对比只在较简单算例上完成

---

## 相关工作

- [[2026-12-15-continuous-FEM-compressible-Euler-dispersion-SGS-viscosity]]
- [[2026-12-15-EDAC-Riemann-solvers-variable-density-incompressible]]
- [[2026-12-15-Operator-Language-Model-PDE-world-model]]
- [[2026-12-15-PINN-isentropic-Navier-Stokes-solver]]

## 实现建议

- **实现难度**：⚠️ 谨慎 — 实现本身不难（PINN + 松弛残差），但**训练调参困难**；松弛参数与波速估计的耦合敏感
- **预期性能**：训练需数小时到数天（GPU）；推理极快但精度受限
- **适用场景**：无标签数据下的稀疏观测重建、参数反演、罕见工况（如激波-边界层干扰）；不推荐替代生产级求解器
