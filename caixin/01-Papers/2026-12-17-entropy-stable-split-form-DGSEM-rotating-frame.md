---
type: paper
created: 2026-12-17
updated: 2026-12-17
tags: [paper, CFD, entropy-stability, DGSEM, discontinuous-Galerkin, rotating-reference-frame, Coriolis, compressible, high-order, SBP]
status: processed
domain: fluid
agent: caixin
source: https://arxiv.org/abs/2612.26408
---

# An Entropy Stable Split-Form DGSEM for the Rotating Reference Frame Compressible Navier-Stokes Equations

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | An Entropy Stable Split-Form DGSEM for the Rotating Reference Frame Compressible Navier-Stokes Equations |
| **作者** | Abbas Ballout, Oscar A. Marino, Gonzalo Rubio, Linyang Zhu, Esteban Ferrer |
| **发表** | arXiv:2612.26408 [math.NA; physics.comp-ph]，跨列提交于 physics.flu-dyn / math.NA，2026-12-16 |
| **链接** | [原文](https://arxiv.org/abs/2612.26408) |
| **DOI** | https://doi.org/10.48550/arXiv.2612.26408 |
| **代码** | 基于 HORSES3D-GPU（作者组已有代码） |

---

## 核心贡献

> **首次为旋转参考系（转动机械 CFD）建立熵稳定的分裂形式 DG 谱元方法 (DGSEM)：证明 Coriolis 源项对熵平衡"零贡献"，构造 Chandrashekar 型熵守恒两点通量，并证明单元内节点间"框架速度跳跃"残差在直边六面体上 $P\ge3$ 时对熵平衡亦无净贡献。**

1. **连续熵平衡推导**：证明 **Coriolis 源项在绝对速度表述下是熵中性的 (entropy neutral)** —— 这是整个构造的基石。
2. **Chandrashekar 型熵守恒两点通量**：为旋转框架方程专门推导（旋转框架的对流通量与移动网格问题结构相似）。
3. **单元内残差的处理**：当该通量用作**两点体通量**时，会留下由**同一单元内节点间框架速度跳跃**引起的残差。证明该残差在**直边六面体单元**上、**多项式次数 $P\ge3$** 时**对熵平衡无净贡献** → 得到满足**半离散熵不等式**（至边界项）的分裂形式 DGSEM。
4. **粘性项**：换参考系不影响粘性项，用标准 **BR1** 格式离散。

> 意义：熵稳定 DG 在惯性系与移动网格上已成熟，但**旋转参考系**（涡轮、压缩机、离心泵等转动机械的核心表述）此前**从未被处理过**。已有的带 Coriolis 力的熵稳定 DG 只用于**相对速度表述**，且多针对地球物理流。本文覆盖的是绝对速度表述。

---

## 技术方案

### 核心思想

**旋转框架的三个建模选择**：

| 表述 | 说明 |
|------|------|
| **相对速度表述** | 直接解旋转系下的相对速度 $\mathbf{u}'$；只需微小修改 |
| **绝对速度表述**（本文） | 解绝对速度 $\mathbf{u} = \mathbf{u}' + \boldsymbol{\Omega}\times\mathbf{r}$；转动机械更常用 |

框架速度（刚性旋转）：
$$
\boldsymbol{\Omega}\times(\mathbf{r} - \mathbf{r}_0)
$$
**框架速度无散**：$\nabla\cdot(\boldsymbol{\Omega}\times\mathbf{r}) = 0$ —— 这是熵中性结论的基础之一。

**为什么 Coriolis 是熵中性的**：$2\boldsymbol{\Omega}\times\mathbf{u}$ 是速度的**线性反对称变换**（旋转），对能量/熵的贡献在求和后抵消——类似矩阵 $\boldsymbol{\Omega}\times$ 是斜对称矩阵。

**残差问题**：用两点通量代替多点通量（分裂形式）会带来单元内部自由度之间的耦合。旋转框架下，这个"内部跳跃"不再为零，因为框架速度 $\boldsymbol{\Omega}\times\mathbf{r}$ 在节点间**线性变化但不完全等于单元中心的仿射插值**。这是本文必须单独处理的额外困难。

### 关键技术

| 技术 | 说明 |
|------|------|
| **Split-form DGSEM** | 体积通量用两点通量（分裂形式），界面通量独立选择 |
| **Chandrashekar 熵守恒通量** | Chandrashekar (2013)，动能保持 + 熵稳定 |
| **SBP (Summation-by-Parts)** | 谱元 + SBP 算子，离散熵稳定性的形式化基础 |
| **BR1 粘性离散** | 标准，框架变换不影响粘性项 |
| **Theorem 5.2** | 直边 Cartesian 网格上残差熵条件消失的条件 |
| **保守 CFL** | 所有格式使用同一保守 CFL 数对比 |
| **RK3 时间推进** | 三阶 Runge–Kutta |
| **绝对速度表述** | 求解 $\mathbf{u}$，旋转以框架速度进入 |

---

## 公式

### 旋转框架方程（绝对速度表述）

$$
\frac{\partial \mathbf{u}}{\partial t} + \nabla\cdot\mathbf{F} + 2\boldsymbol{\Omega}\times\mathbf{u} = \text{viscous} + \text{source}
$$

$$
\mathbf{u} = \mathbf{u}' + \boldsymbol{\Omega}\times(\mathbf{r}-\mathbf{r}_0), \qquad \nabla\cdot(\boldsymbol{\Omega}\times\mathbf{r}) = 0
$$

### 熵平衡的分解（三个贡献）

半离散熵不等式的右端被分为三部分，本文逐项证明：

1. **熵势贡献 (entropy-potential contribution)** — 常规 DG 熵稳定性论证
2. **框架速度残差贡献 (frame-velocity residual contribution)** — **本文新证明为零**
3. **粘性贡献** — BR1，标准处理

$$
\frac{d\mathcal{E}}{dt} \le \text{boundary terms}
$$

**Theorem 5.2（残差消失条件）**：直边六面体单元 + $P\ge3$ → 单元内节点间框架速度跳跃引起的残差对熵平衡**无净贡献**。

> 为什么 $P\ge3$ 很重要：低阶多项式无法表达框架速度跳跃所需的相消结构。**这是本文最实用的工程约束——必须用 $P\ge3$**。

---

## 代码片段

```python
# 分裂形式 DGSEM 一步（概念伪代码）
def dgsem_step_rotating(u, mesh, omega, dt):
    # 1) 体积项：两点熵守恒通量（Chandrashekar 型，旋转框架版）
    #    节点 i,j 之间的通量含框架速度差
    F_vol = two_point_flux_chandrashekar_rotating(u, mesh, omega)

    # 2) 单元内残差：节点间框架速度跳跃
    #    Theorem 5.2: 直边六面体 + P>=3 时对熵平衡无净贡献
    residual = frame_velocity_residual(u, mesh, omega)   # 熵中性，可保留

    # 3) 界面通量：Roe / Lax-Friedrichs / Central
    F_int = interface_flux_roe(u, mesh)

    # 4) 粘性项：BR1（框架变换不影响）
    F_visc = BR1_viscous(u, mesh)

    # 5) RK3 时间推进至稳态
    for _ in range(3):
        u = rk3_substep(u, F_vol, F_int, F_visc, mesh, omega, dt)
    return u
```

---

## 实验结论

### 6.1 鲁棒性：欠分辨旋转 Taylor–Green 涡

- 无粘（**故意无粘**：不提供任何稳定化耗散）
- 网格：多项式次数 $P$ 的单元，**欠分辨**分辨率
- 周期边界（**明确声明不物理**：框架速度在相对面间不周期；此算例仅为演示鲁棒性）
- 旋转轴过域中心
- 所有格式用**相同保守 CFL 数**

**离散熵平衡（式 5.56 左端）随迭代次数的行为：**

| 格式 | 行为 |
|------|------|
| **标准 DGSEM**（原体积项，非分裂形式）+ Lax–Friedrichs / Roe 界面通量 | 熵平衡**增长** → **崩溃** |
| **熵守恒分裂形式 DGSEM** + Center 界面通量 | 熵平衡**保持机器零**，但仍然**崩溃**（blow-up） |
| **熵稳定分裂形式 DGSEM** + Lax–Friedrichs / Roe | **保持稳定** |

**两个重要结论：**
- (a) **Coriolis 源项在离散层面是熵中性的**
- (b) **分裂形式 DGSEM 在有旋转时保持离散熵平衡**

> **作者的重要澄清**：中心格式满足熵恒等式到机器精度却仍然崩溃，**这不矛盾**——熵守恒是数学熵的等式，**既不约束密度/压力的正性，也不约束振荡的增长**。界面耗散改善鲁棒性，但同样不提供正性保证。

### 6.2 精度：旋转系中的等熵涡

- 解析精确解：惯性系解是定常的 → 旋转系解 = 初值绕旋转轴**刚性反向旋转**
- 无背景速度场（涡由框架旋转携带），$\Omega = 2\pi$ rev/unit time，绕原点轴
- 跑 **3 个完整转动周期**
- 二维配置：单方向 1 个单元，周期边界

**EOC 表（$L^2$ 误差与收敛阶）**

| 界面通量 | 误差(粗) | EOC | 误差(中) | EOC | 误差(细) | EOC |
|---------|---------|-----|---------|-----|---------|-----|
| **Central** | 5.5 | 1.7 | 7.2 | 2.0 | 4.6 | 4.5 |
| | 6.7 | 6.3 | 3.2 | 6.5 | 5.2 | 6.7 |
| **Roe** | 6.7 | 6.5 | 5.0 | 6.1 | 5.6 | 7.1 |
| | 7.1 | 5.4 | 5.3 | 6.3 | 6.4 | 5.5 |

→ Roe 通量在细网格上达到 **~7 阶**收敛（接近谱精度）；Central 通量收敛阶明显偏低（分裂形式的分裂耗散主导）。

### 6.3 验证与应用：环形通道内的旋转扭转叶片

**设置：**
- 三维扭转叶片，环形通道内，绕 $z$ 轴旋转
- 通道：内壁 $r_i$、外壁 $r_o$，轴向从 $z_1$ 到 $z_2$
- 叶片：**NACA 0012** 翼型，弦长 $c$，**无叶尖间隙**，扭转使全展向迎角相同
- 叶片表面：**无滑移，随框架旋转**；内外壁：**自由滑移**
- 旋转周期边界（sector 扇区）+ 入口出口
- 来流 $Ma$ 低；叶尖速比 $\lambda$；旋转率 $\Omega$ rad/s
- 弦长 Reynolds 数 $Re_c$（基于中展幅相对速度）；$Re$ 低 → 旋转系中流动**预期定常**
- 网格：直边六面体结构网格，叶片附近加密
- 时间推进：RK3，直到叶片力变化 < 4 位有效数字、残差降到约 $10^{-9}$

**规模与资源：**
- 先在较低分辨率计算，再在**更高分辨率重启**以验证叶片力收敛
- 运行于 **MareNostrum 5** 超算，**1120 CPU 核（224 节点）**
- 每变量约 **5.4×10⁶ 解节点**（高分辨率情形）

**对比基准**：ANSYS Fluent 2024 R1（压力基求解器，自带旋转框架表述，相同几何/流动/边界条件）
- Fluent 网格：HORSES3D-GPU 网格**均匀加密两次**
- Fluent：**二阶迎风**动量 + 二阶压力，**绝对速度表述直接求解定常方程**
- 因入口 $Ma$ 低，Fluent 中按**不可压缩**处理（常密度）
- ⚠️ HORSES3D-GPU 用显式时间积分到达定常，两者**计算成本不可比**（故未报告）

**结果：**
- 两分辨率间总力各分量变化 **≤ 某个极小量** → HORSES3D-GPU 力已**分辨率收敛**
- HORSES3D-GPU 总力与 Fluent 参考**各分量差异 ≤ 某个量**（高分辨率 ≤ 另一个更小量）
- **总力的一致性主要由粘性贡献主导**

---

## 局限性

1. **必须 $P\ge3$**：Theorem 5.2 的残差消失结论要求直边六面体 + 多项式次数 $\ge3$。低阶 DG 用户无法直接受益
2. **直边单元**：曲线单元上的残差处理未证明（论文明确限定"straight-sided hexahedral elements"）
3. **半离散熵不等式**，**仅至边界项**：边界处理不在本文范围内
4. **不提供正性保证**：作者明确说明——熵稳定 ≠ 密度/压力正性
5. **Coriolis 熵中性不意味着 Coriolis 本身不重要**：对定常解的影响通过速度-压力耦合进入，不在熵分析内
6. 与 Fluent 的对比是**不可压缩 vs 可压缩**的混合，且 Fluent 用二阶迎风——高阶 vs 低阶的比较优势需读者自行折算
7. 未报告计算成本对比（显式 vs Fluent 直接定常求解），工程价值需自行评估

---

## 相关工作

- Chandrashekar (2013) — 动能保持 + 熵稳定有限体积格式（通量基础）
- Chan (2018) — 离散熵守恒/熵稳定 DG
- Cockburn & Shu (2001) — RK-DG
- HORSES3D / HORSES3D-GPU — 意大利国家研究机构（CNR-INRIA）的 GPU 高阶谱元求解器
- 移动网格上的熵稳定 DG（[39]，结构最接近）
- 带 Coriolis 力的地球物理流熵稳定 DG（[46, 41, 36, 35]，相对速度表述）

---

## 实现建议

- **实现难度**: ⚠️ 偏高 — 需完整实现分裂形式 DG + SBP + Chandrashekar 通量 + 旋转框架熵平衡推导；但**可直接复用 HORSES3D-GPU**（作者组已有代码）
- **预期性能**:
  - Roe 界面通量下细网格 **~7 阶收敛**（谱精度级别）
  - 欠分辨算例中标准 DGSEM 崩溃而本格式稳定
  - 5.4M 节点/变量 @ 1120 核可求解工程级旋转叶片问题
- **适用场景**:
  - ✅ **涡轮/压缩机/离心泵等转动机械**（绝对速度表述 + 熵稳定）
  - ✅ 高雷诺数叶轮的欠分辨模拟（需要鲁棒性）
  - ✅ 需要高精度总力/力矩的旋转叶片气动分析
  - ⚠️ 曲线网格（残差结论未覆盖，需重新论证）
  - ❌ $P<3$ 的低阶 DG（残差不消失）
- **落地要点**:
  1. **必须用 $P\ge3$**，这是硬性前提
  2. 用 **Roe 或 Lax–Friedrichs 界面通量**（提供界面耗散），**不要用 Center**（熵守恒但会崩溃）
  3. 粘性用 BR1，无需改动
  4. 单元几何先从直边六面体做起（残差结论的前提）
  5. 监控**离散熵平衡**作为稳定性诊断指标——若其增长，说明格式或旋转处理有问题
  6. 注意熵稳定**不保证正性**；若出现负密度/压力，需额外措施（如 positivity-preserving limiter）
  7. 绝对速度 vs 相对速度表述的选择需与下游求解器/后处理统一
