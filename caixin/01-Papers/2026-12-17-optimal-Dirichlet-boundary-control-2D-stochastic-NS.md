---
type: paper
created: 2026-12-17
updated: 2026-12-17
tags: [paper, CFD, stochastic-Navier-Stokes, optimal-control, adjoint, Dirichlet-boundary, PDE-control, rigor]
status: processed
domain: fluid
agent: caixin
source: https://arxiv.org/abs/2612.25192
---

# Optimal Dirichlet Boundary Control for 2D Stochastic Navier-Stokes Flows

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Optimal Dirichlet Boundary Control for 2D Stochastic Navier-Stokes Flows |
| **作者** | Nguyen Duc Phuong（Industrial University of Ho Chi Minh City）, Erkan Nane（Auburn University）, Suleyman Ulusoy（American University of Ras Al Khaimah） |
| **发表** | arXiv:2612.25192 [math.OC; math-ph; math.PR]，2026-10-14（跨列提交至 math-ph） |
| **链接** | [原文](https://arxiv.org/abs/2612.25192) |
| **DOI** | https://doi.org/10.48550/arXiv.2612.25192 |
| **MSC** | 60H15, 76D05; 49J20, 93E20, 35R60 |
| **规模** | 27 页，投稿中 |

---

## 核心贡献

> **二维随机不可压缩 N-S 的最优 Dirichlet 边界控制：完整的一阶最优性体系——控制规定边界速度、动力学由乘性噪声驱动；用无 solenoidal Stokes 提升得到齐次变分形式，进而建立最优性存在性、指数可积性、线性化随机 Oseen 方程、单侧 Gâteaux 可微性，以及伴随方程给出的变分对偶恒等式与边界牵引表示。**

**与实际流控的关联：**
> 边界驱动是影响受限域内不可压缩流动最自然的机制，**因为在许多应用中可用的执行器就位于壁面**。

---

## 技术方案

### 核心思想

**问题设定：**
- 二维随机不可压缩 N-S，有界域
- **控制**：规定边界速度（Dirichlet 边界数据）
- **噪声**：**乘性噪声 (multiplicative noise)** 驱动动力学
- **代价**：二次速度跟踪代价

**核心技术：Stokes 提升 (Stokes lifting)**

用**无散 (solenoidal) Stokes 提升**处理 Dirichlet 边界条件：
$$
u = \mathcal{S}v + \mathcal{S}_0 u_0
$$

其中 $\mathcal{S}$ 是 Stokes 算子，$\mathcal{S}_0 u_0$ 是无散的齐次部分（处理零通量边界数据）。

→ 这给出**齐次变分形式 (homogeneous variational formulation)**，进而得到**能量界**与**加权稳定性估计**。

### 关键技术

| 技术 | 说明 |
|------|------|
| **Solenoidal Stokes 提升** | 把非齐次 Dirichlet 边界数据转为齐次变分形式 |
| **乘性噪声** | 噪声乘在速度上（不是加性） |
| **指数可积性 (exponential integrability)** | 在扩散衰减条件 + 有界数据路径范数下建立 |
| **线性化随机 Oseen 方程** | 控制-状态映射的线性化 |
| **单侧 Gâteaux 可微性** | 只在一个方向可微（成本含二次项） |
| **后向伴随方程** | 给出变分对偶恒等式 |
| **强伴随正则性** | 在附加指数矩条件下成立 |
| **边界牵引表示** | 边界导数 = **负的伴随牵引** (negative adjoint traction) |
| **加权 Hilbert 投影** | 到完整可行集的投影 |
| **通量乘子 (flux multiplier)** | 归约到逐点 box 公式所需 |

---

## 公式

### 随机 N-S 与控制

$$
\partial_t u + (u\cdot\nabla)u + \nabla p = \nu\Delta u + f + \sigma u\, dW_t, \qquad \nabla\cdot u = 0
$$

$$
u|_{\partial\Omega} = g \quad (\text{控制变量})
$$

### 齐次变分形式（Stokes 提升后）

$$
u = \mathcal{S}v + \mathcal{S}_0 u_0, \qquad \nabla\cdot\mathcal{S}v = 0
$$

### 代价函数

$$
J(u, g) = \tfrac{1}{2}\mathbb{E}\int_0^T |u - u_{\text{target}}|^2\,dt + \tfrac{\alpha}{2}|g|_{L^2(\partial\Omega)}^2
$$

### 伴随方程（后向）

$$
-\partial_t z + \nu\Delta z - \nabla\cdot(z\otimes u) + \nabla q = u - u_{\text{target}}
$$

**边界表示（式 8.14 / 8.17）：**
$$
\frac{\partial J}{\partial g}\Big|_{\partial\Omega} = \underbrace{-\boldsymbol{\tau}_{\text{adjoint}}}_{\text{负的伴随牵引}}
$$

### 一阶最优性条件（Theorem 10.1）

$$
(10.3):\quad \text{变分形式的一阶条件（始终成立）}
$$

$$
(10.4):\quad \text{边界牵引形式（需附加正则性 (8.14)）}
$$

> **(8.17) 是该边界形式的充分噪声强度条件。**

**重要限定（作者明确声明）：**
> 这些条件是**必要的**；**并未断言**它们对非线性约化代价是**充分的**。

### 投影刻画（Corollary 10.2）

$$
(10.5):\quad g^* = \Pi_{\mathcal{U}}\big(-\tfrac{1}{\alpha}\lambda z\big)
$$

**关于投影的注意事项：**
> **必须保留所有约束**才能得到投影公式。装备**等价的加权内积**后，$\mathcal{U}$ 在加权 Hilbert 空间中闭且凸 → 加权 Hilbert 投影良定义。
> **归约到逐点 box 公式需要一个通量乘子与额外的可行性条件。**

---

## 代码片段

```python
# 概念伪代码：一阶最优性系统的求解结构
def optimality_system(mesh, target_velocity, alpha, T, noise_intensity):
    # --- 前向伴随 ---
    # 1) Stokes 提升: 把 Dirichlet 边界数据 g 转为齐次变分形式
    #    u = S(v) + S0(u0);  u0 满足零通量
    S, S0 = build_stokes_operators(mesh)

    # 2) 求解随机 N-S (乘性噪声) -> 速度场轨迹 u(t, omega)
    u_traj = solve_stochastic_ns(S, S0, g, sigma=noise_intensity, T=T)

    # 3) 后向伴随方程
    z_traj = solve_backward_adjoint(u_traj, target_velocity)

    # 4) 伴随边界牵引 (需强伴随正则性 (8.14))
    if strong_adjoint_regularity_holds:
        dJ_dg = -adjoint_traction(z_traj)          # 边界形式 (10.4)
    else:
        dJ_dg = variational_form(z_traj)           # 变分形式 (10.3)

    # --- 投影 ---
    # 5) 加权 Hilbert 投影到完整可行集 (含 box + 通量约束)
    g_new = project_weighted_hilbert(-dJ_dg / alpha, U_admissible,
                                      inner_product=weighted_ip)

    # 6) 若要归约到逐点 box 公式: 需要通量乘子 + 额外可行性
    #    g_box = clip(g_new, lower, upper)  仅在额外条件满足时有效
    return g_new
```

---

## 实验结论

### 理论成果（无实验，全部为定理）

| 定理 | 内容 |
|------|------|
| **Lipschitz 连续性** (Ch. 3) | 解映射的 Lipschitz 连续性 |
| **最优控制存在性** (Ch. 4) | 在**非空紧凸可行类**上（带 **box 约束与通量约束**）存在最优控制 |
| **指数可积性** (Ch. 5) | 需附加**扩散衰减条件**与**有界数据路径范数** |
| **线性化随机 Oseen 方程** (Ch. 6) | 控制-状态映射的线性化 |
| **单侧 Gâteaux 可微性** (Ch. 7) | 仅单方向可微（成本含二次项） |
| **伴随方程** (Ch. 8) | 后向方程存在性、唯一性与估计；强形式与边界牵引 |
| **变分对偶恒等式** (Ch. 9) | 由伴随问题导出 |
| **一阶最优性条件** (Thm 10.1) | 变分形式（无条件）与边界形式（需 (8.14)） |
| **投影刻画** (Cor 10.2) | 加权 Hilbert 投影到完整可行集 |

### 关键技术细节与限定

1. **可行性类的构造**：
   - 在**零通量子空间**上，**相差一个空间常数法向分量**的伴随代表**定义相同的泛函** → 代表的不唯一性是内在的
   - **零延拓 + 零总法向通量**的更大 Hilbert 空间集合（仅 box 约束）也做了投影

2. **边界导数表示需要强伴随正则性**：
   - 变分形式**总是**可用
   - 显式边界表示（负伴随牵引）**需要** (8.14)
   - **(8.17) 是该边界形式的充分噪声强度条件**

3. **条件的性质**：**必要，非充分**（对非线性约化代价）

4. **投影必须保留所有约束** → 否则需要**通量乘子**与额外可行性

---

## 局限性

1. **仅二维**；三维的控制-状态映射与伴随正则性远 harder
2. **控制只作用于速度边界的 Dirichlet 数据**——不含压力/体积控制
3. **最优性条件是必要的，充分性未证**
4. **需要较强的附加假设**（扩散衰减 + 指数矩条件 + 强伴随正则性）
5. **纯理论**：无数值算例，无收敛性分析，无算法实现
6. **乘性噪声的具体形式**受限（文中给出具体模型），未涵盖一般 SDE 噪声
7. **投稿中**（arXiv 上标注 "submitted for publication"）

---

## 相关工作

- Lin et al. — 不可压缩 N-S 的最优控制文献
- Stokes 提升 / 无散提升：用于非齐次 Dirichlet 边界条件
- 随机 PDE 的最优控制：指数可积性 (Ch.); 伴随方法与强形式 (Ch. 8)
- Gâteaux 可微性与单侧可微性 (Ch. 7)
- Adjoint regularization / boundary traction 表示 (Ch. 8.3)
- Obstacle-type problems (Ch. 10.3)
- 变分不等式 (Ch. 7)

---

## 实现建议

- **实现难度**: ⚠️ **中** — 理论上需要 Stokes 提升 + 随机求解器 + 伴随求解器 + 约束投影；**数值实现可行**，但需小心噪声与正则性
- **预期性能**: 无实验数据；性能取决于求解器与伴随求解的一致性
- **适用场景**:
  - ✅ **壁面执行器控制流动**（边界速度控制是工程上最可实现的控制类型）
  - ✅ **含随机扰动的流场主动控制**（乘性噪声建模湍流扰动）
  - ✅ **为数值优化算法提供理论保证**（一阶必要条件的推导）
  - ⚠️ 需要充分性保证的最优解（本文未证）
  - ❌ 三维高雷诺数湍流控制（理论不覆盖）
- **落地要点**:
  1. **Stokes 提升是第一步**：不做齐次化，伴随方程的边界条件会很麻烦
  2. **乘性噪声的强度影响伴随正则性** → 噪声太大时 (8.14) 可能不成立，需退回变分形式
  3. **实现伴随时优先用变分形式**，它无条件成立；边界牵引形式作为可选的加速/解释
  4. **投影时务必保留全部约束**（box + 通量），否则结果不正确
  5. 若用逐点 box 公式（比投影简单得多），**必须验证通量乘子条件与可行性**
  6. **伴随代表的不唯一性**（零通量子空间上相差常数法向分量）→ 实现时选一个规范固定
  7. 数值验证时用**一阶必要条件做残差检查**（伴随一致性检验）
