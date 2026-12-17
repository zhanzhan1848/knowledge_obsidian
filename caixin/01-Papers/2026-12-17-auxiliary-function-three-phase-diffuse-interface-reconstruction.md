---
type: paper
created: 2026-12-17
updated: 2026-12-17
tags: [paper, CFD, multiphase, diffuse-interface, VOF, level-set, curvature, surface-tension, three-phase, reconstruction]
status: processed
domain: fluid
agent: caixin
source: https://arxiv.org/abs/2612.26697
---

# An Auxiliary-Function-Based Method for High-Accuracy Geometric Reconstruction of Diffuse Interfaces in Compressible Three-Phase Flows

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | An Auxiliary-Function-Based Method for High-Accuracy Geometric Reconstruction of Diffuse Interfaces in Compressible Three-Phase Flows |
| **作者** | Hangfan Xiong, Tianyang Qiao, Hongyu Qu, Zixi Zhao, Wangxia Wu, Honghui Teng |
| **发表** | arXiv:2612.26697 [physics.comp-ph; physics.flu-dyn], 2026-12-14（跨列提交） |
| **链接** | [原文](https://arxiv.org/abs/2612.26697) |
| **DOI** | https://doi.org/10.48550/arXiv.2612.26697 |

---

## 核心贡献

> **用"辅助函数"重建弥散界面几何：证明了仅依赖网格平均体积分数的算法，曲率二阶精度就是最优上界（无法超越）；同时首次把三相交汇点定位精度做到 10⁻¹⁰ 量级。**

1. **统一重建方法**：对**光滑辅助函数**拟合局部三次多项式，约束条件是**非线性的单元积分体积分数约束**。解析微分直接给出成对界面法向与曲率；三相交汇点通过**辅助函数相等处**直接定位。
2. **最优性定理（Theorem 2 + 最坏情形下界）**：对具有一致 $C^4$ 有界符号距离函数的两相界面，最小二乘重建达到**二阶单元中心曲率精度**；且**任何仅依赖网格平均体积分数的算法**都无法更好——因为存在两族相差半周期平移的界面在所有单元产生**完全相同的体积分数**，但曲率不同，构成下界。
3. **FAST 两相快速通道**：绝大多数界面区域（除三相交汇点外）本质是两相，用局部平面模型反演辅助函数到各 stencil 单元中心，再做三次线性最小二乘拟合 → 精度不变但**成本大幅下降**。
4. **动态算例验证**：激波致气泡溃灭（shock-induced bubble collapse）与乳液液滴微爆炸（emulsion-droplet micro-explosion），解析大变形、破碎与拓扑变化。

---

## 技术方案

### 核心思想

**辅助函数 (auxiliary function)**：对第 $\alpha$ 相，定义归一化的相指示函数（由体积分数经 logit 变换得到）。在局部平衡（local equilibrium）下，**成对辅助函数之差与符号距离 $\phi$ 成正比**：

$$
\text{Aux}_\alpha - \text{Aux}_\beta \propto \phi
$$

关键洞察：**$\phi$ 在局部平面界面附近近似线性，即使相变层内 $\text{Aux}$ 本身是非线性的**。这正是可以用多项式局部逼近 $\phi$ 的理由。

> 直觉：相变的过渡层厚度随网格间距缩放时，常规差分格式的曲率误差**随网格细化而增大**（不是减小！）。这是弥散界面方法长期存在的反常问题。本文通过"重建辅助函数再解析微分"绕开它。

### 三相交汇点的定位原理

三相交汇点 = **辅助函数两两相等的位置**。不需要额外的曲率零检测或拓扑算法。

### 关键技术

| 技术 | 说明 |
|------|------|
| **辅助函数法向 (Eq. 17)** | 解析地写成**体积分数梯度**形式（Ruiz-Gutiérrez et al. 2024），无需显式符号距离 |
| **完整三次多项式** | 法向需一阶导、曲率需二阶导 → 每个混相单元用完整三次多项式 |
| **Gauss-Legendre 求积** | 计算单元积分形式的重建体积分数（每单元 $N_q$ 个求积点） |
| **约化残差** | 因给定与重建的体积分数和均为 1，每单元只有 **2 个独立残差分量**（3 相） |
| **Levenberg-Marquardt 阻尼** | 复杂界面几何 + 近纯单元会导致病态 → 用 LM 阻尼 + 增益比自适应阻尼（Nielsen 1999） |
| **列缩放** | 按欧氏范数缩放 Jacobian 列，补偿不同多项式次数的残差敏感度差异 |
| **两阶段初始化** | 先用线性多项式跑 LM 得到初值，再初始化完整三次（此时二次/三次系数置零）→ 大幅提升收敛性 |
| **FAST 两相通道** | 局部平面模型反演 + 三次线性最小二乘 |
| **一维局部坐标 (Eq. 18)** | 2D 分析中以界面中心建立局部无量纲坐标 |
| **符号距离有界性** | 误差分析假设符号距离函数在固定宽度邻域内有一致界 |

---

## 公式

### 辅助函数与法向

$$
\mathrm{Aux}_\alpha(\mathbf{x}) = \tanh\!\left(\frac{\alpha_\alpha(\mathbf{x}) - \alpha_0}{b}\right)
$$

$$
\hat{\mathbf{n}}_{\alpha\beta} = \frac{\nabla(\mathrm{Aux}_\alpha - \mathrm{Aux}_\beta)}{\|\nabla(\mathrm{Aux}_\alpha - \mathrm{Aux}_\beta)\|}
$$

### 体积分数约束（重建必须满足）

$$
\frac{1}{|\mathcal{C}_i|}\int_{\mathcal{C}_i} \alpha_\alpha(\mathbf{x})\,d\mathbf{x} = \bar{\alpha}_\alpha^i
$$

### 最小二乘目标

$$
\min_{\mathbf{c}_\alpha}\ \sum_{i \in \mathcal{S}} w_i\left[\frac{1}{|\mathcal{C}_i|}\int_{\mathcal{C}_i}\alpha_\alpha(\mathbf{x};\mathbf{c}_\alpha)\,d\mathbf{x} - \bar{\alpha}_\alpha^i\right]^2
$$

**三相情形：50 个独立约束 vs 20 个未知系数 → 超定非线性系统**（两相同样超定）。

### LM 更新（带列缩放）

$$
(\mathbf{J}^T \mathbf{W}^2 \mathbf{J} + \lambda \mathbf{D}^2)\,\Delta\mathbf{c} = -\mathbf{J}^T \mathbf{W}^2 \mathbf{r}
$$

列缩放：$\mathbf{D}_{jj} = \|\mathbf{J}_{:,j}\|_2$。

### 自适应阻尼（增益比）

$$
\rho = \frac{\text{实际目标下降}}{\text{线性化预测下降}}
$$

接受条件：$\rho$ 有限、预测下降为正、且 $\rho > \eta$；否则增大 $\lambda$ 并重算。

### 收敛判据

残差范数或缩放梯度范数满足阈值即停（容差在文中给出）。

---

## 代码片段

```python
# 概念伪代码：三相通用重建
def reconstruct_three_phase(cells, alpha_bar, stencil, r=3):
    # 1) 两阶段初始化
    c = init_constant_from_cell_average(alpha_bar[target])
    c = lm_solve(c, use_polynomial_degree=1)     # 先线性
    c = lift_to_cubic(c)                          # 二次/三次系数置零

    # 2) LM 迭代（Levenberg-Marquardt + Nielsen 自适应阻尼）
    for it in range(max_iter):
        J, r_res = assemble_jacobian_residuals(c, cells, stencil,
                                               quadrature="gauss_legendre")
        # 约化：每单元仅 2 个独立残差分量（3 相）
        r_red = reduce_residuals(r_res)
        D = column_norms(J)                       # 列缩放
        lam = initial_lambda
        while True:
            Jr, rr = scale(J, D), scale(r_red, D)
            delta = solve_augmented_lsq(Jr, rr, lam)
            c_new = c + unscaled(delta, D)
            rho = gain_ratio(objective(c_new), objective(c), linear_pred)
            if rho > eta and predicted_decrease > 0:
                c = c_new; break
            lam *= 10                               # Nielsen 自适应
        if residual_norm < tol or grad_norm < tol:
            break

    # 3) 解析微分：法向 + 曲率
    normal, curvature = analytic_differentiate(c)

    # 4) 三相交汇点：辅助函数两两相等处
    junctions = locate_junctions(c)                # O(1e-10) 精度
    return normal, curvature, junctions


def reconstruct_fast_two_phase(cells, alpha_bar, stencil):
    # FAST 通道：局部平面模型反演到单元中心 + 三次线性最小二乘
    centers = invert_local_planar(cells, alpha_bar)
    return cubic_least_squares_fit(centers)
```

---

## 实验结论

### 精度定理（核心贡献）

> **Theorem 2 + 最坏情形下界：**
> - 等权两相最小二乘重建在**单元中心法向达到三阶精度**
> - 在**单元中心与单元平均曲率上均达到二阶精度**
> - **匹配的最坏情形下界证明：仅依赖网格平均体积分数的算法，单元中心曲率误差至少为 $\mathcal{O}(h^2)$** —— 二阶就是最优

**下界的证明构造（非常漂亮）**：构造两族界面，其在目标单元中心处曲率不同，但两者的体积分数场相差**半周期平移**；由于每个网格单元跨越一个完整周期，**两族界面在所有单元产生完全相同的体积分数**。因此任何仅依赖单元平均体积分数的算法**必须对两者给出相同的曲率估计** → 误差不可能更小。

### 对比实验

| 方法 | 圆界面测试下的表现 |
|------|------------------|
| **本文最小二乘重建** | **二阶收敛**（确认理论） |
| **直接有限差分** | 网格细化时误差**增大** |
| **logit 变换有限差分** | 网格细化时误差**增大** |

> ⚠️ 这是对现有弥散界面几何方法的一个**实质性负面结论**：直接差分与 logit 变换在网格细化时曲率误差变大，说明它们在过渡层厚度随 $h$ 缩放时**不是一致收敛的**。

### 三相交汇点定位

- 静态三相基准算例：**交汇点定位精度达 $\mathcal{O}(10^{-10})$**

### 动态算例

- **激波致气泡溃灭**（shock-induced bubble collapse）
- **乳液液滴微爆炸**（emulsion-droplet micro-explosion）
- 均能解析大界面变形、破碎（breakup）与拓扑变化（topological changes）

---

## 局限性

1. **仅依赖网格平均体积分数**——这是一个根本性限制（虽然作者证明了它本身是天花板，但也意味着信息已被截断）
2. **假设符号距离函数一致 $C^4$ 有界**（误差分析前提）；真实粗糙/破碎界面不满足
3. **LM 非线性求解**：每个 stencil 单元需稠密线性最小二乘 + 迭代；虽有三相通用路径，但比 FAST 两相慢
4. **三相情形超定严重**（50 约束 vs 20 未知），病态可能来自"近纯单元"与复杂几何
5. 快速通道（FAST）**不能用于三相交汇点附近**——该区域仍需完整非线性求解
6. 论文未给出完整的开源实现细节（未在摘要中提供代码链接）

---

## 相关工作

- Ruiz-Gutiérrez et al. (2024) — 辅助函数法向的体积分数梯度表示
- Ii et al. (2012), Xie & Xiao (2017), Qian et al. (2018) — tanh 界面重建，本文 FAST 通道的基础
- Diffuse-interface methods in fluid mechanics (Anderson, McFadden & Wheeler 1998)
- Levenberg (1944), Marquardt (1963) — LM 算法
- Nielsen (1999) — 自适应阻尼增益比

---

## 实现建议

- **实现难度**: ⚠️ 中等 — 需要：辅助函数变换、体积分数求积、LM 求解器（含列缩放与自适应阻尼）、解析微分；无需深度学习或高性能计算
- **预期性能**:
  - 三相交汇点附近：LM 迭代（每迭代一次稠密 LSQ + 求积）
  - 两相区域（>95% 界面）：FAST 通道，成本大幅降低
- **适用场景**:
  - ✅ **可压缩三相流**（气泡-液体-气体、乳液微爆炸）
  - ✅ 表面张力主导的界面演化（Marangoni、破碎、拓扑变化）
  - ✅ 需要**曲率高精度**的界面输运（接触角、毛细力）
  - ⚠️ 网格加密时的曲率精度要求（本方法二阶，其他方法不收敛）
  - ❌ 大规模工业算例（LM 迭代成本可能超预算，需全程用 FAST + 局部三相修正）
- **落地要点**:
  1. **必须**先用 FAST 通道铺全场，仅在三相交汇点邻域切到完整三相 LM
  2. 两阶段初始化（线性→三次）是收敛的关键，**不可省略**
  3. LM 的列缩放对近纯单元的病态至关重要
  4. 建议在残差上加单元面积权重（$w_i$），避免小单元主导
  5. 与 level-set 曲率平滑（LSM）对比时，注意 LSM 引入的额外体积分数误差
  6. 三相交汇点定位精度 10⁻¹⁰ 依赖辅助函数的符号一致性，需确保相编号全局一致
