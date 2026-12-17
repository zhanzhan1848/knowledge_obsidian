---
type: paper
created: 2026-12-17
updated: 2026-12-17
tags: [paper, CFD, LBM, lattice-Boltzmann, quantum-computing, mean-field, Richardson-extrapolation, fault-tolerant, BGK]
status: processed
domain: fluid
agent: caixin
source: https://arxiv.org/abs/2612.26592
---

# Mean-field quantum algorithm for the nonlinear lattice Boltzmann method

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Mean-field quantum algorithm for the nonlinear lattice Boltzmann method |
| **作者** | Lukas C. Birk, Josef M. Winter, Felix Tennie, Daniel Berger, **Nikolaus A. Adams**（慕尼黑工大 TUM / Siemens） |
| **发表** | arXiv:2612.26592 [physics.comp-ph; quant-ph]，2026-12-09（跨列提交至 physics.comp-ph） |
| **链接** | [原文](https://arxiv.org/abs/2612.26592) |
| **DOI** | https://doi.org/10.48550/arXiv.2612.26592 |
| **资助** | Siemens Digital Industries Software |

---

## 核心贡献

> **在单一量子线路内实现完整的非线性 LBM 碰撞（包括二次不可压平衡态与三次弱可压平衡态），跨多时间步不提取任何信息；并首次通过不同副本数的外推消除平均场算法的有限-$n$ 误差。**

论文针对量子 LBM 的根本矛盾：**LBM 碰撞是非线性的，而量子演化是线性的**。

**现有方案的三条死路（作者逐一分析）：**
| 路线 | 问题 |
|------|------|
| 只做线性动力学（对流-扩散） | 丢掉碰撞，非线性性缺失 |
| **Carleman 线性化** | 需截断无穷张量幂级数；**仅在弱非线性时准确** |
| **混合方案**（每步测量-重编码） | 可能破坏量子优势 |
| **后选择非酉碰撞** | **每步损失成功概率** |

**本文的三项核心创新：**
1. **平均场嵌入 (mean-field embedding)**：用 $n$ 个线性演化的副本表示格点状态动力学，只有平衡态计算耦合副本。**无需截断张量幂级数**（与 Carleman 的本质区别）
2. **平衡态注入 (equilibrium injection)**：把振幅从**平衡源**旋转进**应力**，受**伙伴副本的动量态**控制 → **平衡态从不被显式求值，而是从控制概率中"涌现"**
3. **副本数的 Richardson 外推**：首次消除平均场算法的有限-$n$ 误差

**关键工程结论：**
- **不需要在时间步之间提取信息**（无需中间测量）
- **每时间步成本只随格点规模多对数增长**（polylogarithmically）
- 前因子由副本数决定；因有限-$n$ 误差**随时间近似线性增长**，故 $n$ 必须随时间步数**成比例增长**

---

## 技术方案

### 核心思想

**LBM 结构回顾：**
格点节点上的介观粒子分布 $f_i(\mathbf{x}_s, t)$，宏观流动从集体演化中涌现。速度集固定（$\mathrm{D}D_n\mathrm{Q}_m$，如 D1Q3、D2Q9）。

**平均场表示：**
每个副本持有**整个格点**，只有平衡态计算耦合副本。矩变换、弛豫、平流**各自独立作用于每个副本**。

**"从控制概率中涌现"的机制（本文最漂亮的一点）：**

想象你在计算一个二次平衡态项 $\mathbf{u}\cdot\mathbf{u}$。在量子线路中，你不做"求值"，而是：
1. 有一个**平衡源** (equilibrium source) 存储在某个未使用的速度基态中
2. 一个**伙伴副本**（partner replica）的动量态**控制**一次旋转的角度
3. 旋转把振幅从源"倾倒"进应力
4. **结果**：二次项的数值 = 控制概率，**平衡态从未被求值**

> 这就像"不计算乘积，而是让两个副本的耦合自动产生乘积"——是量子力学意义上的"涌现非线性"。

### 关键技术

| 技术 | 说明 |
|------|------|
| **平均场嵌入** | Lloyd et al. 的构造；$n$ 个副本线性演化，非线性从交互中涌现 |
| **平衡态注入** | 核心；旋转在源与应力之间，受伙伴副本动量态控制 |
| **双层注入** | 弛豫前后各一层 → 只把**非平衡应力**暴露给弛豫 → **减少源的耗散** |
| **三副本耦合** | 产生可压平衡态的**三次项** |
| **Hermite 矩变换** | 由于加权，变成速度量子比特上的**酉门** |
| **酉扩张 (unitary dilation)** | 实现弛豫；把耗散振幅标记进**历史寄存器**；**每次运行都成功，无需后选择** |
| **Fourier 空间平流** | 沿速度方向在格点上平流 → 在 Fourier 空间是**对角的**；每个位置量子比特 + 每个运动方向只需一个受控相位门 |
| **符号场恢复** | 最后从**密度矩阵非对角元**恢复有符号场 |
| **Richardson 外推** | 对不同副本数 $n$ 的结果加权求和，逐阶抵消有限-$n$ 误差 |
| **对称子空间模拟器** | 利用副本置换对称性；把状态分解为平均场凝聚态 + 正交激发；**成本与 $n$ 无关** |
| **历史寄存器** | 记录耗散振幅，使其永不返回流动 |

---

## 公式

### LBM 与其线性/非线性分解

$$
f_i(\mathbf{x}_s + \mathbf{c}_i\,\delta t, t+\delta t) = f_i(\mathbf{x}_s,t) - \frac{1}{\tau}\left(f_i - f_i^{eq}\right)
$$

$$
f_i^{eq} = w_i\left[\rho + \frac{\mathbf{c}_i\cdot\mathbf{u}}{c_s^2} + \frac{(\mathbf{c}_i\cdot\mathbf{u})^2 - c_s^2|\mathbf{u}|^2}{2c_s^4} + \dots\right]
$$

- **二次项**（$\propto |\mathbf{u}|^2$）→ 不可压平衡态的核心非线性
- **三次项** → 弱可压平衡态

### 平均场展开与外推

带 $n$ 个副本的可观测量展开为幂级数：
$$
O(n) = O_\infty + c_1\, n^{-1} + c_2\, n^{-2} + \dots
$$

系数与 $n$ 无关（只要所有运行按**同一固定规则**施加成对旋转）。不同 $n$ 的运行让领头项相消：

$$
O_{\text{Rich},2} = \frac{4\,O(n_1) - O(n_2)}{3} \quad\text{（两次运行：消除 } n^{-1}\text{，留下 } n^{-2}\text{）}
$$

**代价**：更大的统计误差——权重最多把每次运行的散粒噪声放大 $O(n)$ 倍。

### 平流的 Fourier 对角化

每维度：
$$
\text{shift} = \mathrm{QFT}^\dagger \left[\prod_{\text{position qubits}} \text{phase}(c_i)\right] \mathrm{QFT}
$$

**QFT 主导成本**（每维度 $O(L\log L)$ 门）。

---

## 代码片段

```python
# 概念伪代码：一个完整时间步（在单一量子线路内）
def qbm_step(replicas, source_state, history_reg, pauli_or_mpo=None):
    # 1) 逆矩变换：population 基 -> 动量基（酉门，加权 Hermite 变换）
    for rep in replicas:
        rep.moments = inverse_hermite_moment_transform(rep.populations)

    # 2) 弛豫：酉扩张，把耗散振幅标记进历史寄存器
    #    每次运行都成功，无需后选择
    for rep in replicas:
        rep.dissipated = unitary_dilation_relaxation(rep.moments, tau)
        history_reg.mark(rep.dissipated)     # 耗散振幅永不返回

    # 3) 平衡态注入（核心）—— 分两层，夹住弛豫
    #    第 1 层：二次（不可压）项 —— 两副本耦合
    #    第 2 层：三次（可压）项 —— 三副本耦合
    for rep in replicas:
        # 旋转振幅：源 <-> 应力；角度由【伙伴副本的动量态】控制
        angle = controlled_by_partner_replica_momentum(rep, partner=replicas[1])
        rotate_amplitude(source_state -> rep.stress, angle)
        # 平衡态从未被求值 —— 它从控制概率中涌现
        rep.equilibrium = None   # 不需要显式值！

    # 4) 第二次弛豫（只看到非平衡应力 -> 减少源的耗散）
    for rep in replicas:
        rep.moments = unitary_dilation_relaxation(rep.stress, tau)

    # 5) 逆矩变换 -> population 基
    for rep in replicas:
        rep.populations = inverse_hermite_moment_transform(rep.moments)

    # 6) 平流：Fourier 空间对角相位
    for rep in replicas:
        rep.populations = streaming_in_fourier(rep.populations)  # 每位置比特一个受控相位门

    # 无需任何时间步之间的测量/信息提取！
    return replicas

def postprocess(replicas, n_runs_with_different_n):
    # 从密度矩阵非对角元恢复有符号场
    field = recover_signed_field(replicas[0].density_matrix)

    # Richardson 外推（消除有限-n 误差）
    # 权重按 1/n^p 排比；注意统计误差被放大
    field_extrapolated = richardson_extrapolate(field_by_n)
    return field_extrapolated
```

---

## 实验结论

### 验证设置

- **基准**：**D1Q3**（1 维，3 个速度方向）—— 最简单的算例
- **两种平衡态**：不可压（二次）与可压（三次）
- **两种仿真方式**：
  1. **门级仿真**：Qiskit Aer，statevector 方法
  2. **经典模拟器**：利用副本置换对称性（Lewin et al.），在**对称玻色子子空间**内传播；分解为平均场凝聚态 + 正交激发；**成本与 $n$ 无关**

### Table 1：门级仿真规模

| 步数 | 副本数 $n$ | 量子比特数 | Qiskit Aer 模式 | 相对模拟器的最大偏差 |
|------|-----------|-----------|---------------|-------------------|
| 2 | 2 | 17 | statevector | 0 |
| 3 | 2 | 24 | statevector | 0 |
| 4 | 2 | 29 | statevector | 见脚注 |

- **超过 29 量子比特，CPU 电路仿真不再可行**
- 脚注：为适配标准 CPU，Qiskit Aer 的原生多控制旋转替代 AND 梯 → 移除 2 个辅助比特，**不改变副本上的操作**
- $n=2$ 时成对旋转**可交换**；$n=4$ 时偏差来自它们的**排序**，这**打破了置换对称性**（即"对称性破缺误差"）
- 模拟器在对称子空间内工作 → **无法表示这种有序乘积**，因此不含对称性破缺误差

### 关键数值结果

| 结果 | 数值 |
|------|------|
| Richardson 外推对偏差的改善 | **2 到 9 倍** |
| 有限-$n$ 误差增长 | **随时间近似线性增长**（误差包络 **增长超过一个数量级**） |
| 误差振荡周期 | **声学半周期 ≈ 7 步** |
| 注入误差 | **随时间几乎恒定**（因为共轭注入让源保持接近初值） |
| 对数标度下不同 $n$ 的曲线 | **平移副本**；按 $n$ 缩放后**近似坍缩到单一曲线**（确认展开在整个运行中成立） |

### 物理正确性的关键验证

- 初始波是**单一模式**；BGK LBM 相对线性 LBM 的偏差**具有二倍波数**——这是**平衡态二次项生成的二次谐波**
- **尽管二次项从未被显式求值**（只从伙伴副本的控制概率中涌现），结果在**形状和符号上**都复现了该谐波（直到有限-$n$ 偏移）
- 随 $n$ 增加，结果**单调趋向** BGK 解（符合平均场闭合的预期）
- 可压平衡态下，速度剖面与不可压情形**视觉上无法区分**；只有它们的**差值**才揭示可压贡献——该贡献**在第一步消失**（初始密度均匀），在声波建立密度偏差后才出现

### 一个重要的负面/警示结果

> **单个副本数较少的运行会逐渐损失非线性信号**（有限-$n$ 误差随积分时间增长），**而外推后的误差仍明显低于该非线性信号**。

**推论：更长的积分时间需要更多副本。**

---

## 局限性

1. **仍处"容错"而非"含噪中等规模"**：注入中的多控制门与二次数量的成对旋转 → 属于**容错量子计算范畴**，**不是当前含噪硬件可跑**
2. **副本数必须随时间步数线性增长**：因有限-$n$ 误差线性增长 → 门数最终超线性，**长积分时间在大格点上是核心障碍**
3. **Richardson 外推放大统计误差**（权重最多放大 $O(n)$ 倍散粒噪声）；且**注入误差存活于外推之外**（需第二次外推，且只有在注入误差明显超过外推后有限-$n$ 误差时才划算）
4. **仅验证 D1Q3 一维基准**；D2Q9/D3Q27/MRT 的扩展**在论文中是"直接跟随"的几何论证，未做数值验证**
5. **无壁面边界条件**（论文明确指出）
6. **仅 1D、极小规模**；距离实际 CFD 无可类比
7. 门级仿真受 CPU 限制在 29 量子比特以内

---

## 相关工作

- Lloyd et al. — 平均场嵌入（本文的基础构造）
- Carleman (1932) — 线性化（本文批评的对象：需截断无穷张量幂级数）
- Liu, Kolden, Krovi, Loureiro, Trivisa, Childs (2021, PRL 118 352005) — 量子非线性耗散方程
- Leyton & Osborne (2008) — 首个量子非线性微分方程算法（**每步消耗的副本数随积分时间指数增长**）
- Xue et al. — 同伦摄动级数嵌入
- Joseph — Koopman–von Neumann 表述（需离散化整个状态空间）
- Yepez — 量子格子气自动机（LBM 的离散前身）
- Lewin et al. — 对称子空间方法
- Schalkers & Möller — 量子 LBM 矩变换构造
- Draper (2011) — Fourier 空间平流
- Harrow-Hassidim-Lloyd (2009), Berry et al. (2017) — 线性代数/线性 ODE 的量子加速

---

## 实现建议

- **实现难度**: ❌ **极高（研究级）** — 需量子线路编程 + 副本间受控多体门 + 历史寄存器 + 对称子空间模拟器
- **预期性能**: 每时间步成本**多对数增长**于格点规模；但**副本数必须随时间步线性增长**，抵消了大部分优势
- **适用场景**:
  - ✅ 长期研究方向的**奠基性工作**（证明量子 LBM 的碰撞非线性**不是根本障碍**）
  - ✅ 作为**经典 LBM + 平均场/多副本方法的参考**——即使不关心量子，"用副本耦合实现非线性"的思想可迁移到经典多体方法
  - ⚠️ 远期应用
  - ❌ 近期工程
- **落地要点**:
  1. **最值得借鉴的通用思想**："不求值非线性项，而是让它从耦合中涌现"——这个模式可迁移到经典的**多体/多副本物理**（如涡方法中的涡度散布、粒子法）
  2. 二次谐波的符号与形状被正确复现，是验证该涌现机制有效性的**关键判据**——可在经典多副本模拟中复用这个验证
  3. 有限-$n$ 误差随时间线性增长 → 若做经典多副本近似，**必须做时间步数与副本数的联合扩展**
  4. Richardson 外推的代价是统计误差放大 $O(n)$ —— 经典模拟中同样适用（多次运行成本上升）
  5. 对称子空间模拟器的技巧（凝聚态 + 激发分解）对经典的平均场理论求解同样有用
  6. 若做经典版："弛豫前后双层注入"以减少源耗散的结构可直接照搬
