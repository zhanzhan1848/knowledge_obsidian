---
type: paper
created: 2026-12-17
updated: 2026-12-17
tags: [paper, turbulence, intermittency, structure-functions, Burgers, formal-verification, Lean4, Kolmogorov, cascades]
status: processed
domain: fluid
agent: caixin
source: https://arxiv.org/abs/2612.26698
---

# Structure-function exponents compatible with the four-fifths law and the onset of intermittency in Burgers flow

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Structure-function exponents compatible with the four-fifths law and the onset of intermittency in Burgers flow |
| **作者** | Arash Hamzehloo |
| **发表** | arXiv:2612.26698 [physics.flu-dyn], 2026-12-16 |
| **链接** | [原文](https://arxiv.org/abs/2612.26698) |
| **DOI** | https://doi.org/10.48550/arXiv.2612.26698 |
| **特别之处** | **全部编号结果在 Lean 4 + Mathlib 中形式化证明，并由两个独立内核校验** |

---

## 核心贡献

> **严格刻画"与四分之五定律相容的结构函数指数"的完整集合，并用形式化证明（Lean 4）给出 Burgers 流中间歇性起始的精确刻画——包括"破断时刻"的 $\min(p, 1+p/3)$ 与 $\ell^{-1}$ 的平坦度发散。**

**四个层面的结果：**

| 层面 | 结果 | 编号 |
|------|------|------|
| **单尺度统计** | 指数 $\zeta_p$ 恰为 $p\ge0$ 上**凹且非减**的函数，且 $\zeta_0=0$, $\zeta_3\le1$；对每个这样的函数都**存在**精确尾部概率的增量 | Thm 2.5, 3.1, 3.2 |
| **Bernstein 函数刻画** | 在所有分离上具有**单位前因子**幂律的振幅，**恰为 Bernstein 函数** | Prop 3.6, 3.9 |
| **乘性级联** | 对数正态 / $p$-model / She–Leveque 模型的指数预测，由乘子分布确定 | Prop 4.2 |
| **Burgers 流** | 破断前指数为 $p$，破断后为 $\min(p,1)$；破断时刻为 $\min(p,1+p/3)$，$p=3/2$ 阶有 $|\log\ell|$ 因子 | Thm 6.8–6.9, 6.11, 7.3, 7.6, 7.7 |

---

## 技术方案

### 核心思想

**问题设定：**
Kolmogorov 的四分之五定律把纵向增量带符号的三阶矩与平均能量通量联系起来：

$$
\langle \delta u_L^3 \rangle = -\frac{4}{5}\,\varepsilon\, \ell
$$

**问题**：什么样的指数族 $\{\zeta_p\}$ 与这一约束相容？作者给出**充要刻画**。

**核心洞察 1：正负增量的相消允许 $\zeta_3<1$。**
带符号三阶矩为 $-c\ell$，但绝对矩 $S_p(\ell)$ 的指数 $\zeta_p$ 可以有 $\zeta_3<1$——因为正负增量之间的**相消**使得绝对三阶矩可以小于 $|\langle\delta u^3\rangle|$ 所暗示的值。这正是"间歇性"（intermittency）在数学上的体现。

**核心洞察 2：Bernstein 函数 = 精确幂律振幅。**
如果在**每个**分离上都要求振幅服从单位前因子的幂律（在振幅区间 $[0,1]$ 上），那么可能的指数**恰好是 Bernstein 函数**。这是对相似性模型的严格约束。

**核心洞察 3：事件概率给出指数上界。**
若概率为 $O(\ell^\kappa)$ 的事件承载至少 $a\ell$ 的 $S_3$（$a>0$），则

$$
\zeta_p \le \frac{p}{3} - \frac{\kappa(p-3)}{3}, \qquad p>3
$$

**核心洞察 4：Burgers 流的间歇性起始可精确定位。**
在周期无粘 Burgers 流中（Hopf–Lax 公式给出熵解），破断（shock 形成）**就是**间歇性的起点：
- 破断前：$\zeta_p = p$（光滑，log-normal 型）
- 破断后：$\zeta_p = \min(p,1)$（间歇性饱和）
- **破断时刻本身**：$\zeta_p = \min(p, 1+p/3)$，且 $p=3/2$ 阶有 $|\log\ell|$ 因子

---

## 公式

### 指数定义

$$
\zeta_p = \lim_{\ell\to0^+} \frac{\log S_p(\ell)}{\log\ell}
$$

（该极限描述无限长的惯性区，允许 $\ell$ 的幂次等缓变因子；因此**有限区间拟合的斜率可以与 $\zeta_p$ 不同**，即使在小分离处。）

### 允许的指数族（Theorem 2.5）

$$
\zeta: p\ge0 \mapsto \mathbb{R}, \qquad \zeta \text{ 凹、非减}, \qquad \zeta_0 = 0, \quad \zeta_3 \le 1
$$

**每个这样的函数都可实现**（对任意固定 $c>0$）。

### 事件概率约束（Proposition 3.9）

$$
\mathbb{P}(\text{事件}) = O(\ell^\kappa), \qquad \text{该事件承载} \ge a\ell \text{ 的 } S_3
\;\Longrightarrow\;
\zeta_p \le \frac{p}{3} - \frac{\kappa(p-3)}{3}, \quad p>3
$$

（对 $p=3$ 是**紧的**。）

### Bernstein 函数刻画（Proposition 3.6）

振幅在所有分离上满足**单位前因子的幂律** $\Leftrightarrow$ 指数是 $[0,1]$ 上的 **Bernstein 函数**。

### Burgers 流（周期无粘）

初值势 $\phi_0$ 有界周期，速度为初值势的积分（零均值）：

$$
u(x,t) = \partial_x \phi(x,t), \qquad \text{Hopf–Lax: } \phi(x,t) = \min_y \left\{\phi_0(y) + \frac{(x-y)^2}{2t}\right\}
$$

**破断时刻（Proposition 6.11）：**
$$
\zeta_p = \min(p, 1+p/3), \qquad p=3/2 \text{ 处有 } |\log\ell| \text{ 因子}
$$

**破断后的平坦度与三阶矩：**
$$
\frac{S_4}{S_2^2} \sim \ell^{-1}, \qquad \langle \delta u^3\rangle \sim \ell^2, \qquad E = E_0 \text{ (能量不变)}
$$

**带 shock 时的带符号三阶矩渐近：**
$$
\langle \delta u^3\rangle \sim -\ell \sum_k |J_k|^3
$$

其中 $J_k$ 是一个周期内的速度跳跃。

**与四分之五定律的对应：**
> 对分段光滑的熵解，$\sum_k |J_k|^3$ 等于 **shock 相互作用之间能量耗散率的 12 倍**。

**单 preshock 渐近（Theorem 7.3）：**
固定 $\xi = \ell/|t-t_*|^{3/2}$（$t_*$ 为破断时刻）：
$$
\frac{S_p}{\ell^{1+p/3}} \ (p>3/2), \qquad \ell\frac{S_4}{S_2^2}
$$
在 $t\to t_*$ 时收敛到**依赖于 $\xi$ 的不同函数**（破断前后两侧不同）。

---

## 代码片段

```python
# 概念伪代码：结构函数指数提取与校验
def structure_function_exponents(u_field, separations):
    """提取 zeta_p 并校验与四分之五定律的相容性。"""
    S = {p: [] for p in range(0, 13)}
    for ell in separations:
        du = longitudinal_increments(u_field, ell)
        for p in S:
            S[p].append(np.mean(np.abs(du)**p))
    zeta = {p: fit_loglog_slope(S[p], separations) for p in S}

    # 校验 1: 相容性 -> zeta 必须凹、非减、zeta_0=0、zeta_3<=1
    assert is_concave_nondecreasing(zeta.values())
    assert zeta[0] == 0.0
    assert zeta[3] <= 1.0

    # 校验 2: 四分之五定律 -> 带符号三阶矩 = -c*ell
    d3_signed = np.mean(du**3)
    assert np.isclose(d3_signed / ell, -c)

    # 校验 3: 事件概率约束 -> zeta_p <= p/3 - kappa(p-3)/3 for p>3
    for p in range(4, 13):
        assert zeta[p] <= p/3 - kappa*(p-3)/3 + tol

    # 校验 4: 若要求严格幂律（单位前因子），则 zeta 必须是 Bernstein 函数
    if exact_power_law:
        assert is_bernstein_function(zeta)

    return zeta


def burgers_intermittency_onset(phi0, t_break):
    """Burgers 流的间歇性起始。"""
    # 破断时刻指数
    zeta_break = {p: min(p, 1 + p/3) for p in range(0, 13)}
    # p=3/2 处有 |log(ell)| 因子 -> 单独处理
    # 破断后: zeta_p = min(p, 1)
    zeta_post = {p: min(p, 1) for p in range(0, 13)}
    # 平坦度发散
    flatness = lambda ell: C / ell          # ~ ell^{-1}
    # 带 shock 的三阶矩
    third_moment = lambda ell, jumps: -ell * sum(abs(J)**3 for J in jumps)
    # 注意: sum|J|^3 = 12 * (shock 相互作用间的能量耗散率)
    return zeta_break, zeta_post, flatness
```

---

## 实验结论

### Table 1 汇总（论文的主表）

| 设置 | 结果 | 编号 |
|------|------|------|
| 指数族 | 凹、$\zeta_0=0$、$\zeta_3\le1$。对 $\ell$ 一致的振幅界给出单调性 | Thm 2.5 |
| 构造的振幅 | 精确尾部概率；对每个固定 $c$ 都可实现 | Thm 3.1, 3.2 |
| 精确振幅矩 | 单位前因子，在所有分离与振幅区间 $[0,1]$ 上 | Prop 3.6 |
| 可能的指数 | **恰为** $[0,1]$ 上的 Bernstein 函数 | Prop 3.9 |
| 事件约束 | $\zeta_p \le p/3-\kappa(p-3)/3$，$p>3$；对 $p=3$ 紧 | Prop 3.9 |
| 级联振幅方程 | 独立乘子、公共律、尺度比 $\lambda$ | Prop 4.2 |
| 级联（无间歇） | Lipschitz、$\zeta_p = p$；**平坦度保持有界** | Thm 5.1 |
| Burgers（破断后） | Lipschitz、$\zeta_p = \min(p,1)$；**平坦度按 $\ell^{-1}$ 发散** | Thm 6.8, 6.9, 6.11 |
| Burgers（有 shock） | 一个周期内的速度跳跃；$\langle\delta u^3\rangle$ 与 $S_p$ 的关系 | Prop 6.11 |
| 单 preshock | 非退化 preshock、破断时刻、$|\log\ell|$ 因子；**能量等于初值** | Thm 7.3 |
| 单 preshock 渐近 | $\xi=\ell/|t-t_*|^{3/2}$ 标度；$S_p/\ell^{1+p/3}$ 与 $\ell S_4/S_2^2$ 收敛到 $\xi$ 的函数（两侧不同） | Thm 7.6, 7.7 |

**核心对比（最有说服力的一组）：**

| | 指数 | 平坦度 $S_4/S_2^2$ |
|---|---|---|
| **乘性级联（无间歇）** | $\zeta_p = p$ | **保持有界** |
| **Burgers 破断后** | $\zeta_p = \min(p,1)$ | **按 $\ell^{-1}$ 发散** |

> 破断前 Burgers 与级联相同（$\zeta_p=p$），破断后**分道扬镳**——破断正是间歇性的起点。

### 形式化验证

> **所有编号结果在 Lean 4（de Moura & Ullrich, 2021）+ Mathlib 库中证明**，并由**两个独立内核**校验。

形式化证明还覆盖了超出定理陈述的部分（论文注明）。

---

## 局限性

1. **理想化惯性区**：作者**人为施加**在参考长度以下每个分离上都成立的无量纲四分之五定律；这不是从湍流动力学推导的，而是作为约束条件
2. **不是真实湍流的描述**：给出的是"与四分之五定律相容的指数族"的**数学刻画**，而非对实际湍流指数的预测
3. **Burgers 流是模型系统**：不粘、周期、初值特定；与 Navier–Stokes 湍流的关联是启发式的
4. **有限区间拟合的斜率不等于 $\zeta_p$**（因为允许缓变因子）→ 与实验对比时需谨慎
5. 形式化证明的**成本与可读性**之间的权衡：证明在 Lean 中，物理直觉需靠论文正文
6. 单 preshock 渐近限于"一个周期一个非退化 preshock"

---

## 相关工作

- Kolmogorov (1941) — 四分之五定律
- Kolmogorov (1962), Oboukhov (1962) — 精细相似性假设
- Mandelbrot (1974), Frisch et al. (1978), Meneveau & Sreenivasan (1987) — 随机乘性级联
- She & Leveque — $p$-model
- Hopf (1950), Lax (1957), Evans (2010) — Hopf–Lax 与熵解
- de Moura & Ullrich (2021) — Lean 4
- The mathlib Community (2020) — Mathlib

---

## 实现建议

- **实现难度**: ✅ **低（复现）/ ❌ 高（证明）**
  - 复现数值结果：结构函数计算 + 指数拟合 + 校验断言
  - 形式化证明：需要在 Lean 4 + Mathlib 环境下重建
- **预期性能**: 破断后平坦度 $\sim\ell^{-1}$ 发散、$\langle\delta u^3\rangle\sim\ell^2$、能量守恒 —— 这些是**可数值验证的强预测**
- **适用场景**:
  - ✅ **检验任何湍流相似性模型的相容性**（把模型的 $\zeta_p$ 代入本定理的约束检查）
  - ✅ **理解间歇性的数学机制**（为什么 $\zeta_3<1$ 是允许的）
  - ✅ **编写 CFD 后处理代码的校验逻辑**（四分之五定律 + 指数凹性）
  - ✅ **Benchmark 理论计算的极限**（Burgers 流是精确可解的）
  - ❌ 直接的工程预测工具
- **落地要点**:
  1. **相容性检查清单**：$\zeta$ 凹 + 非减 + $\zeta_0=0$ + $\zeta_3\le1$ —— 任何声称的指数族先过这一关
  2. **注意指数定义的微妙处**：$\zeta_p$ 是**极限**，有限区间拟合斜率会因缓变因子而偏离 → 拟合区间要宽且远离端点
  3. **破断时刻的 $|\log\ell|$ 因子**在 $p=3/2$ 附近 → 用 $\log$-log 拟合时斜率会有系统漂移，**不要**解释为真实的 $\zeta_{3/2}$
  4. Burgers 流可用 Hopf–Lax 精确求解 → 适合做代码单元测试
  5. $\sum|J_k|^3 = 12\times$ 能量耗散率 → 可作为 shock 强度的独立校验量
  6. 数值模拟用低耗散格式（如 CharPIN/anti-aliased DG）才能看到破断后的间歇性；带数值耗散的格式会提前抹平它
  7. 若要做形式化验证，Lean 4 + Mathlib 是现成生态（作者称已开源/将公开）
