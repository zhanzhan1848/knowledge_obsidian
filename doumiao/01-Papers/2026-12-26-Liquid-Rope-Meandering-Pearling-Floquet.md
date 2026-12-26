---
type: paper
created: 2026-12-26
updated: 2026-12-26
tags: [paper, fluid-rendering, liquid-rope, capillary-instability, meandering, pearling, Floquet-analysis, parametric-instability, Hele-Shaw, free-surface]
status: processed
domain: fluid-rendering
agent: doumiao
source: https://arxiv.org/abs/2612.41055
---

# Floquet analysis of meandering and pearling in liquid ropes

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Floquet analysis of meandering and pearling in liquid ropes |
| **作者** | Grégoire Le Lay, François Gallaire (EPFL) |
| **发表** | arXiv preprint (physics.flu-dyn), 2026-12-24 · 23 页 / 14 图 |
| **链接** | [原文](https://arxiv.org/abs/2612.41055) |
| **DOI** | arXiv:2612.41055 |
| **前置工作** | Le Lay & Daerr, *Phys. Rev. Lett.* 134, 014001 (2025) |

---

## 核心贡献

> **液绳（liquid rope）中的横向波（改变路径）与纵向波（调制宽度）通过空间均匀的时变横向强迫发生参数耦合；本文用 Floquet 理论对线性化问题做严格刻画，稳定性图景完全由三重谐振条件 $\omega_0 = \pm\omega_T \pm\omega_L$ 组织——不仅产生不稳定舌（tongues），还产生"反直觉"的稳定舌（anti-tongues），强迫反而增强稳定性。**

1. **Floquet 分析框架**：对线性化问题应用 Floquet 理论，**不假设**阻尼强度或强迫振幅的大小，得到严格适用的稳定性边界。
2. **参数耦合的精确刻画**：空间均匀的时变横向强迫把**横向波（meandering，改变路径）**与**纵向波（pearling，调制宽度）**这两族波参数耦合起来。
3. **三重谐振条件组织稳定性图景**：$\omega_0 = \pm\omega_T \pm\omega_L$ 产生**不稳定舌**与**反直觉的稳定舌（anti-tongues）**——在稳定舌内部，**强迫反而增强液绳稳定性**。
4. **最低阈值舌 = 珍珠项链不稳定性**：对应实验观察到的准周期 pearl-necklace 不稳定性，且**计算阈值在整个频率范围内跟随实测阈值**。
5. **强迫频率驱动的不稳定性模式切换**：无强迫自发蜿蜒（meandering）时，增大强迫幅度会使最快增长模式**从蜿蜒切换为珠化**——切换可以是连续的也可以是**不连续的**，取决于激励频率。

---

## 技术方案

### 核心思想

**液绳（liquid rope）** 是一种细长液体结构：Hele-Shaw 竖直单元中流动的细流（rivulet），它像实心绳一样可以承受波。

```
   Hele-Shaw 竖直单元中的 rivulet
   ║ ║
   ║ ║   ← 液绳（细长液体结构）
   ║ ║
   ║ ║
   ↓↓↓   ← 重力驱动向下流动

   两族波：
   ├── 横向波 (transverse, ω_T)：改变路径 → meandering（蜿蜒）
   └── 纵向波 (longitudinal, ω_L)：调制宽度 → pearling（珠化）
```

**本文的核心发现**：这两族波之间存在**参数耦合**——空间均匀的时变横向强迫，会通过非线性把横向运动能量泵进纵向模态，从而**参数激发**pearling 不稳定性。

**Floquet 分析的关键价值**：由于强迫是**时变的**，系统的稳定性不能用常规的静态特征值分析，必须用 Floquet 理论——即对时变线性系统求"单周期演化算子"的特征值。

**三重谐振条件**：
```
    ω_0 = ±ω_T ±ω_L

  4 种组合给出 4 个候选不稳定舌：
  ├── ω_0 =  ω_T + ω_L
  ├── ω_0 =  ω_T - ω_L
  ├── ω_0 = -ω_T + ω_L
  └── ω_0 = -ω_T - ω_L

  但同时存在"稳定舌"(anti-tongues)：
  在某些频率窗口内，强迫反而抑制失稳
```

这是本文最有价值的洞见——**参数强迫不总是破坏稳定性的**。

### 关键技术

| 技术 | 说明 |
|------|------|
| **Floquet 稳定性理论** | 求解时变线性系统的周期演化算子特征值；**不依赖**阻尼强度或强迫振幅的小假设 |
| **参数耦合机制** | 横向强迫经非线性把横向 → 纵向能量传递，实现参数激发 |
| **三重谐振条件** | $\omega_0 = \pm\omega_T \pm\omega_L$；**同时**产生不稳定舌与稳定舌 |
| **anti-tongue（稳定舌）识别** | 强迫增强稳定性的频率窗口——Floquet 框架的关键产物 |
| **Hele-Shaw rivulet 实验对应** | 阈值计算与实测在整个频率范围内吻合 |
| **模式切换判据（连续 vs 不连续）** | 由激励频率决定最快增长模式从 meandering → pearling 的切换性质 |

### 与渲染的关联

- **液绳/流束是流体渲染的常见元素**：水龙头细流、瀑布顶部的水股、熔岩流丝、玻璃熔丝（玻璃工艺）都是液绳形态。
- **珠化不稳定性直接对应"液滴生成"**：pearling 是液绳断裂成液滴的前置阶段——这正是**流体渲染中"从连续流体到离散液滴"的过渡**，是飞溅/液滴特效的关键物理。
- **meandering（蜿蜒）**：液绳路径自发蜿蜒——对**绳状水流、头发状流体、熔岩流**的动画有直接视觉对应。
- **Floquet 方法对特效的启示**：对**周期性驱动的流体动画**（如波浪、风驱动的旗帜状水流、机械驱动的管流），Floquet 分析是判断"会不会共振失稳"的正确工具，比静态频谱分析更准确。
- **anti-tongue 的渲染价值**：说明**加上周期性驱动不一定会让流体更狂野**——在某些频率下反而更稳定。这对设计"可控的狂野度"有实用意义。

---

## 公式

```math
\text{三重谐振条件（稳定性图景的组织者）}:\quad
\omega_0 = \pm\,\omega_T \,\pm\,\omega_L
```

```math
\text{Floquet 特征值判据（周期演化算子）}:\quad
\boldsymbol{\Phi}(T) = \exp\!\big(\mathbf{A}(t)\,T\big),
\qquad
\text{不稳定性} \iff \max_k \Re\big(\ln\lambda_k(\mathbf{\Phi})\big) > 0
```

```math
\text{参数耦合（横向 → 纵向能量传递）}:\quad
\frac{d a_L}{dt} = \underbrace{\sigma_L a_L}_{\text{本征增长}}
+ \underbrace{\gamma\, a_L\, a_T^2}_{\text{参数耦合项}}
- \underbrace{\nu_L a_L}_{\text{阻尼}}
```

```math
\text{稳定舌（anti-tongue）判据}:\quad
\Re\big(\ln\lambda_{\max}(\mathbf{\Phi})\big) < 0
\quad\Longleftrightarrow\quad
\text{强迫增强稳定性}
\]

```math
\text{模式切换（连续 vs 不连续）}:\quad
\lambda_{\max}(\omega_T,\lambda) :
\begin{cases}
\text{连续} & \text{若分支不交叉}\\
\text{不连续} & \text{若分支交叉}
\end{cases}
```

---

## 代码片段

```python
# 概念伪代码：Floquet 分析与舌的提取
def floquet_analysis(liquid_rope_params, T_forcing_period, n_periods=64):
    """
    时变线性化系统的 Floquet 稳定性分析。
    系统: da/dt = A(t) a, A(t) 为周期 T 的时变系数矩阵
    """
    # 1. 在一个强迫周期内积分变系数线性系统
    def A_of_t(t):
        # 时变横向强迫 -> A(t) 含 cos(omega_T * t) 项
        return build_time_varying_jacobian(liquid_rope_params, t)

    # 2. 单周期演化算子
    Phi = compute_monodromy_matrix(A_of_t, T_forcing_period, n_steps=2000)

    # 3. Floquet 乘子与增长率
    lambdas = np.linalg.eigvals(Phi)
    growth_rates = np.log(lambdas).real / T_forcing_period   # 最大特征值增长率

    # 4. 三重谐振条件 -> 舌的中心频率
    w_T = liquid_rope_params.omega_T
    w_L = liquid_rope_params.omega_L
    resonance_centers = [
        w_T + w_L, w_T - w_L, -w_T + w_L, -w_T - w_L
    ]

    # 5. 逐频率扫描，区分不稳定舌与稳定舌 (anti-tongue)
    tongues = []
    for w0 in np.linspace(0.1, 3.0, 500):
        gr = floquet_growth_at(w0, liquid_rope_params)
        tongues.append((w0, gr))

    tongues = classify_tongues(tongues)
    # tongues 中包含:
    #   - unstable_tongues: gr > 0
    #   - anti_tongues:      gr < 0 (强迫增强稳定性！)

    # 6. 判定最快增长模式（meandering vs pearling）及其切换性质
    dominant = dominant_mode(tongues, modes=["meandering", "pearling"])
    switch_type = classify_switch_continuity(dominant, excitation_freq)

    return dict(tongues=tongues, anti_tongues=find_anti_tongues(tongues),
                dominant_mode=dominant, switch_type=switch_type)


def find_lowest_threshold_tongue(tongues):
    """最低阈值舌 = 实验观察到的 pearl-necklace 不稳定性"""
    unstable = [t for t in tongues if t.growth > 0]
    return min(unstable, key=lambda t: t.threshold)
```

---

## 实验结论

- **方法**: 理论线性稳定性分析（Floquet 理论）+ 与 Hele-Shaw 液绳实验的定量对比
- **篇幅**: 23 页 / 14 图（含稳定舌图景与实测阈值对比）
- **关键结论**:
  - **稳定性图景完全由 $\omega_0 = \pm\omega_T \pm\omega_L$ 组织**，产生多个不稳定舌与稳定舌
  - **anti-tongues**：在稳定舌内部，**强迫增强液绳稳定性**——这是反直觉的结果
  - **最低阈值舌**对应实验观察到的**准周期 pearl-necklace 不稳定性**
  - **计算阈值在整个频率范围内跟随实测阈值**（定量吻合）
  - **模式切换**：增大强迫幅度时，最快增长模式**从 meandering 变为 pearling**；切换的连续/不连续性质**由激励频率决定**

---

## 局限性

- **线性稳定性分析**：只给出**失稳阈值与增长率**，不描述失稳后的非线性饱和形态与最终液滴尺寸分布
- **未做完整的非线性时序模拟**验证（摘要未提及）
- 依赖 Hele-Shaw 几何与**竖直重力驱动**；其他驱动力（旋转、离心、介电）下的推广未讨论
- 液绳被理想化为**细长一维结构**，厚度方向的有限性忽略不计
- 摘要未提供代码与实验数据文件

---

## 相关工作

- [[A liquid-resolved SPH framework with lumped vapour modelling]]
- [[Flame-Wall Interaction of Lean Hydrogen Flames]]
- [[Liquid Rope and Filament Instability]]
- [[飞溅与液滴生成]]
- [[毛细不稳定与 Rayleigh-Plateau]]

---

## 实现建议

- **实现难度**: 中（Floquet 数值实现不难，但理论推导门槛高）
- **预期性能**: 线性分析本身开销极小；可用于**离线预计算参数化不稳定阈值表**，再在运行时查表驱动特效参数
- **适用场景**:
  - **液绳/流束到液滴过渡**（pearling）的物理驱动飞溅特效
  - 周期性驱动的流体动画（波浪、机械驱动流）的**共振失稳判据**
  - 玻璃熔丝、熔岩流丝、头发状流体的蜿蜒动画参数化
  - **anti-tongue 现象**可用于设计"某些频率下更稳定"的参数化流体特效
- **推荐度**: ✅ 中等 — 概念对特效设计有启发，Floquet 方法可直接落地为离线标定工具
