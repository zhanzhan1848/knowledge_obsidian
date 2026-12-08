---
type: paper
created: 2026-12-08
updated: 2026-12-08
tags: [paper, fluid-rendering, ocean, water-waves, two-layer, interfacial-instability, floquet, stokes-drift, spectral-analysis]
status: processed
domain: fluid-rendering
agent: doumiao
source: https://arxiv.org/abs/2612.09336
---

# Two Growing Modes and Intersecting Spectral Figure Eights in Two-Layer Water Waves

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Two Growing Modes and Intersecting Spectral Figure Eights in Two-Layer Water Waves |
| **作者** | Zhibo Hou, Liang Li, Quan Wang (Chinese Academy of Sciences / 中国科学院) |
| **发表** | arXiv 2612.09336v1 · 2026-12-06 · math.AP / physics.flu-dyn |
| **链接** | [原文](https://arxiv.org/abs/2612.09336) |
| **DOI** | — |
| **代码** | 未提供 |

---

## 核心贡献

> 考察两层流体（各为常密度、常涡度）中的小振幅周期 Euler 波：当**表面模态与内部模态以相同的 Floquet 指数增长**时，刻画其失稳结构 —— 包括失稳带随上层厚度的阈值行为，以及两条谱"8 字"曲线的**横截相交**现象。

1. **Floquet 双模态共振**：表面模态与内部模态可以以**相同的 Floquet 指数**增长（共振失稳）。
2. **普适失稳阈值**：对于纯重力且 Bernoulli 偏移相等的情形，**每一条外部长波碰撞在超过某一绝对阈值后都会朝向失稳开放**，该阈值与可容许的密度、剪切、下层深度**无关**。
3. **内部失稳带的任意比例**：内部失稳带可以是被指定为**任意正倍数**的一流体深水带（leading order）。当倍数 > 1 时，内部增长率与一流体增长率之比的下确界，在 $0 < s^2 \le D^{-N/2}$（$N$ 充分大）区间上渐近为
$$\text{显式常数} \times D^{5/4}$$
其中 $D$ 是以载体（carrier）为单位的**上层深度**，$s$ 是表面振幅。
4. **谱 8 字曲线的横截相交**：第二个机制中，两条谱 8 字曲线在**八个点处横截相交**。作者给出相对于载体尖端的两个正相交高度，并计算了具有八个交点的参数区域的**渐近面积**。
5. **带界面张力的构造**：构造了一个**平坦流 (flat current)**，其相速度在所有波数处均为实数，且其分岔出的 Stokes 波具有**两个增长模态**。围绕其唯一中性值改变界面张力，配合非退化长波分裂，会在有限波数处打开一个失稳区间。

---

## 技术方案

### 核心思想

两层不可压流体系统（每层常密度 $\rho_i$、常涡度）上的小振幅周期波，用 **Floquet 理论**分析其稳定性。表面波与内部波的色散关系都是波数 $k$ 的超越函数，一般情形下它们的增长率曲线在 $(\sigma, k)$ 平面画成两条"8 字"形曲线（spectral figure eight）——每条曲线对应一个 Floquet 分支。

本文的两个发现：
- **机制 A（共振）**：两条 8 字曲线各自在表面模态与内部模态分支上同时增长 → 增长率相等
- **机制 B（相交）**：两条谱 8 字曲线在参数空间中横截相交于 8 个点

### 关键技术

| 技术 | 说明 |
|------|------|
| **Floquet 理论** | 处理周期流体的时空准周期结构 |
| **Euler 波线性稳定性** | 小振幅线性化，含涡度层结 |
| **长波渐近分析** | $k \to 0$ 的展开，导出阈值与幂律 |
| **谱 8 字曲线 (spectral figure eight)** | Floquet 分支在增长率-波数平面上的几何结构 |
| **参数区域面积计算** | 几何方法量化 8 个交点的参数区域 |
| **界面张力参数化** | 通过唯一中性值附近的扰动打开失稳区间 |

### 关键量

- $D$：上层深度（以载体单位 carrier units 计）
- $s$：表面振幅
- $N$：充分大的整数（保证渐近成立）
- 内部失稳带 = $\lambda \times$ 一流体深水带，$\lambda > 0$ 可任意指定

---

## 公式

```math
% 内部增长率 / 一流体增长率之比的下确界（渐近）
\inf_{\text{open one-fluid band}}
\frac{g_{\text{internal}}}{g_{\text{one-fluid}}}
\sim C \times D^{5/4},
\qquad 0 < s^2 \le D^{-N/2},\; N \text{ 充分大}

% 失稳开放条件（纯重力 + 相等 Bernoulli 偏移）
\text{上层深度} > \text{绝对阈值}
\quad\Longrightarrow\quad
\text{每条外部长波碰撞均开放失稳}
\quad(\text{与密度/剪切/下层深度无关})

% 界面张力：唯一中性值附近的非退化长波分裂
\gamma = \gamma_0 + \varepsilon
\;\Longrightarrow\;
\text{有限波数处打开失稳区间}
```

---

## 实验结论

- **方法**：纯理论推导 + 渐近分析（含匹配渐近与几何面积计算）
- **验证**：给出显式常数与参数区域的渐近面积
- **结果**：
  - 表面模态与内部模态可在同一 Floquet 指数下同时增长
  - 失稳阈值是**绝对**的（不依赖密度比、剪切、下层深度）
  - 内部失稳带宽度可以是外部一流体深水带的任意正倍数
  - 谱 8 字曲线可在 8 点处横截相交，并计算了参数区域的渐近面积
  - 界面张力的中性值唯一，围绕它的扰动配合长波分裂打开有限波数失稳区间

---

## 局限性

- **线性稳定性分析**：只覆盖小振幅线性阶段，不涉及非线性饱和、破碎、湍流
- 纯理论论文，**无实验/仿真验证**
- 仅两层结构（实际海洋为连续分层）
- 界面张力仅作为参数扰动处理，不涉及变张力波（浪花、飞沫）

---

## 相关工作

- [[2026-12-08-Liu-McWilliams-AlShehhi-Eulerian-Doppler-Wave-Current-Model]] — 波-流耦合能量
- [[2026-12-08-Siviglia-Hierarchical-Linearised-Riemann-Solver-Shallow-Water-Exner]] — 浅水/形态动力学
- [[2026-12-08-Allery-Fernandez-Liberge-Operator-Inference-ROM-Two-Phase-Free-Surface]] — 两相自由面 ROM
- Craik (1965) — Craik-Leibovich
- Dysthe &_NEWELL (1979) — Modulational instability
- Benjamin (1970) / Davey & Stewartson (1970) — 分层剪切波

---

## 实现建议

- **实现难度**: 高（理论）—— 实现层面无直接工程量，但理解与迁移到仿真需要功底
- **预期性能**: N/A（理论工作）
- **适用场景**:
  - ✅ **分层海洋渲染的物理依据**：为"温跃层导致的不稳定性"提供理论基础（内波失稳、锋面破碎）
  - ✅ **波浪生成器设计的约束**：表面模态与内部模态共振区域 = 特殊声光效应（内波-表面波相互作用）的成因
  - ✅ **解释渲染中的伪影**：若分层水体仿真出现莫名的自发增长，可对照本文的失稳带
  - ❌ **直接用于渲染管线**

### 对本领域的启示

1. **双层水体中的失稳带与密度比、剪切无关，只由上层深度决定**（纯重力情形）—— 这对做**分层海洋场景的分层参数选择**有直接指导：只要上层深度足够，就必然存在内部模态失稳带，不管你怎么调密度剖面。
2. **"谱 8 字"曲线**是波动理论中处理 Floquet 分支的可视化工具 —— 在做**内波可视化/频谱分析**时可以借用这套几何直觉。
3. 对渲染的间接提示：**内波失稳是海洋渲染中常被忽略的动态源**。多数海洋 shader 只有风浪，没有温跃层内波，两者在视觉上（波纹尺度、方向性）差异明显。
