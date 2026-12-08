---
type: paper
created: 2026-12-08
updated: 2026-12-08
tags: [paper, fluid-rendering, ocean, wave-current-interaction, craik-leibovich, wave-decay, stokes-drift, energy-conservation]
status: processed
domain: fluid-rendering
agent: doumiao
source: https://arxiv.org/abs/2612.09523
---

# Energy Conservation and Wave-Decay Transfers in an Eulerian–Doppler Wave-Current Model

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Energy conservation and wave-decay transfers in an Eulerian-Doppler wave-current model |
| **作者** | Guoqiang Liu, James C. McWilliams (UCLA), Maryam R. Al Shehhi (NYU Abu Dhabi) |
| **发表** | arXiv 2612.09523v1 · 2026-12-06 · physics.flu-dyn · 28 页, 3 图 |
| **链接** | [原文](https://arxiv.org/abs/2612.09523) |
| **DOI** | — |
| **代码** | 未提供 |

---

## 核心贡献

> 针对**斜压 (barotropic) 波-流耦合**方程组（Eulerian 流以 Craik-Leibovich 涡旋力形式演化，波作用方程的 Doppler 频移使用同一流场），证明了两条精确结果：(1) 无波衰减时存在**精确局域能量守恒律**，能量密度为 Eulerian 流能量 + 本征波能量 + 交互能量 $I_E = \mathbf{u}\cdot\mathbf{p}$ 之和；(2) 当波衰减把损失的伪动量**局域地**全部传递给流场时，能量守恒**决定了波能量的去向**。

1. **精确能量守恒律**：在无波衰减情形下，模型存在精确的局域能量守恒律：
$$E = \underbrace{\tfrac{1}{2}|\mathbf{u}|^2}_{\text{Eulerian 流能量}} + \underbrace{\text{本征波能量}}_{\text{以 } \sigma \text{ 计}} + \underbrace{\mathbf{u}\cdot\mathbf{p}}_{I_E \text{ 交互能量}}$$
2. **波衰减的能量去向被定量确定**：波衰减时损失的伪动量若局域地传给流场，则**每单位损失的波作用，未解析运动获得的能量是 $\sigma - \mathbf{k}\cdot\mathbf{s}$，而非完整的本征能量 $\sigma$**。这里 $\mathbf{s} = \mathbf{p}/D$ 是深度平均 Stokes 漂移，$D$ 为水深。
3. **交互能量是两条结果的纽带**：它给波能量加上 Doppler 频移 $\mathbf{k}\cdot\mathbf{u}$；并使作用在流上的力 $\mathbf{F}$ 的功率等于 $\mathbf{v}\cdot\mathbf{F}$，其中 $\mathbf{v} = \mathbf{u} + \mathbf{s}$ 是**拉格朗日流速**。
4. **精确解验证**：给出精确的斜压解（波驱动流）用于验证。

---

## 技术方案

### 核心思想

这是海洋/波浪渲染中**波-流耦合 (wave-current interaction)** 的基础理论。实际海洋中：

- **Eulerian 流** $\mathbf{u}$：欧拉视角的平均流
- **波**：海面上的行波
- **Stokes 漂移** $\mathbf{s}$：波浪自身的净输运
- **伪动量 (pseudomomentum)** $\mathbf{p}$：波作用方程中"动量"的有效载体，$\mathbf{p} = D\mathbf{s}$

模型设定：
- Eulerian 流以 **Craik-Leibovich 涡旋力形式**演化
- 波作用方程的 **Doppler 频移使用同一流场**，波频率为
$$\omega_0 = \sigma + \mathbf{k}\cdot\mathbf{u}$$
其中 $\sigma$ 是本征频率，$\mathbf{k}$ 是波矢

### 关键技术

| 技术 | 说明 |
|------|------|
| **Craik-Leibovich 涡旋力** | 流演化的非线性涡旋力耦合 |
| **Doppler 频移一致性** | 波频 $\omega_0 = \sigma + \mathbf{k}\cdot\mathbf{u}$ |
| **伪动量 $\mathbf{p}$ / Stokes 漂移 $\mathbf{s} = \mathbf{p}/D$** | 波浪净输运的载体 |
| **交互能量 $I_E = \mathbf{u}\cdot\mathbf{p}$** | 连接流与波的能量交叉项 |
| **拉格朗日流速 $\mathbf{v} = \mathbf{u} + \mathbf{s}$** | 力的功率 $\mathbf{v}\cdot\mathbf{F}$ |
| **精确斜压解** | 用于数值验证 |

---

## 公式

```math
% 波频率（Doppler）
\omega_0 = \sigma + \mathbf{k}\cdot\mathbf{u}

% 能量密度（无波衰减时的精确守恒律）
E = \tfrac{1}{2}|\mathbf{u}|^2 + E_{\text{wave}}(\sigma) + I_E,
\qquad I_E = \mathbf{u}\cdot\mathbf{p}

% 伪动量与 Stokes 漂移
\mathbf{s} = \frac{\mathbf{p}}{D}

% 力的功率 = 拉格朗日流速点乘
\mathbf{v} = \mathbf{u} + \mathbf{s},
\qquad \text{Power} = \mathbf{v}\cdot\mathbf{F}

% 波衰减时的能量分配：每单位损失波作用
\Delta E_{\text{unresolved}} = \sigma - \mathbf{k}\cdot\mathbf{s}
\quad (\text{而非完整的 } \sigma)
```

---

## 实验结论

- **方法**：解析推导 + 精确斜压解（波驱动流）的数值验证
- **基线**：Craik-Leibovich 经典形式（未显式分解交互能量与衰减去向）
- **结果**：
  - 无衰减时模型有精确局域能量守恒律
  - 有衰减时，损失能量中**未解析运动只得到 $\sigma - \mathbf{k}\cdot\mathbf{s}$**，而非完整的 $\sigma$ —— 这是一个此前常被忽略的量级修正
  - 交互能量 $I_E$ 把 Doppler 频移加到波能量上，并使力的功率具有拉格朗日形式

---

## 局限性

- 斜压 (barotropic) 假设，不处理真实海洋的频率相关色散
- 深度平均 Stokes 漂移（一维深度结构）
- 只处理波浪-流的线性耦合与涡旋力非线性，不含波破碎、耗散闭合、边界层
- 以理论推导为主，数值验证规模有限（3 图）

---

## 相关工作

- [[2026-12-08-Hou-Li-Wang-Two-Layer-Water-Waves-Figure-Eights]] — 双层水波失稳
- [[2026-12-08-Siviglia-Hierarchical-Linearised-Riemann-Solver-Shallow-Water-Exner]] — 浅水-Exner
- [[2026-12-08-Allery-Fernandez-Liberge-Operator-Inference-ROM-Two-Phase-Free-Surface]] — 两相自由面降阶
- Craik (1965) — Craik-Leibovich vortex force
- McWilliams (2017) — wave-current interaction review

---

## 实现建议

- **实现难度**: 中（理论）—— 公式本身不复杂，难点在正确处理伪动量/交互能量的分解
- **预期性能**: 解析常数级计算；可用于实时校正项
- **适用场景**:
  - ✅ **海洋渲染的物理一致性**：做海面与流的耦合动画（流场 + 波场交互）时，作为能量分配的参考基准
  - ✅ **Stokes 漂移驱动的浮标/油污输运**：$\mathbf{s} = \mathbf{p}/D$ 直接给出输运速度场
  - ✅ **浪驱动流的视觉表现**：真实海浪会把表层水往前推（Ekman 输运、流向偏转），这是很多海洋特效缺失的部分
  - ⚠️ **破碎波白浪**：不含破碎与耗散闭合
  - ❌ **风暴潮 / 极端海况**

### 对本领域的启示

1. **"波-流耦合"在渲染中普遍被简化掉**。多数海洋渲染只做 Gerstner 波 + 独立的流场贴图，二者没有能量/动量交换，视觉上会出现"浪打在脸上但身体不被推"的违和感。本文给出了正确的耦合形式。
2. **$\sigma - \mathbf{k}\cdot\mathbf{s}$ 的修正项**提醒我们：把波能量"全额"转给未解析运动的常见做法是错的，量级差异在小 Stokes 漂移时不明显，但在强浪/浅水时会显著。
3. **拉格朗日流速 $\mathbf{v} = \mathbf{u} + \mathbf{s}$** 是把"欧拉流场"与"波浪致输运"统一起来做可视化的实用量 —— 在做浮标、泡沫、污染物可视化时应使用它。
