---
type: paper
created: 2026-12-16
updated: 2026-12-16
tags: [paper, WaterWaves, NLS, modulationalInstability, Stokes, CrossingSeas, StokesTheory]
status: processed
domain: fluid
agent: caixin
source: https://arxiv.org/abs/2612.25003
---

# Modulational instabilities of short-crested waves due to crossing seas in deep water

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Modulational instabilities of short-crested waves due to crossing seas in deep water |
| **作者** | Malek Abid, Christian Kharif, Marc Francius (École Polytechnique / LMAP4 / FRANCOISE) |
| **发表** | arXiv 2612.25003v1, 2026-12-15；29 页 |
| **链接** | [原文](https://arxiv.org/abs/2612.25003) · [PDF](https://arxiv.org/pdf/2612.25003) |
| **分类** | physics.flu-dyn (primary), nlin.SI |

---

## 核心贡献

> 用**耦合非线性薛定谔方程 (CNLS)** 研究深水中交叉海（crossing seas）产生的短峰波 (short-crested waves, SCW) 的调制不稳定性，并给出两类四波共振的**严格分类**。

1. 识别两类四波共振：class Ia（耦合两个基频分量与两个边带）与 class Ib（分别对应每个入射波列的简并四波相互作用）
2. 证明 class Ib 下单个入射波严格由**经典标量 1+1D NLS 方程**支配，其最大增长率**与夹角无关**
3. 给出 CNLS 相对 Euler / Zakharov 方程的适用性边界：弱陡度区一致性好，陡度增大时偏差上升
4. 指出 class Ia 在 $\theta_w < 55°$（即 $2\theta > 70°$）时 CNLS 预测失效（接近聚焦-去聚焦过渡区）

---

## 技术方案

### 核心思想

短峰波 (SCW) 由两列**相同**的平行波列以夹角 $2\theta$ 相交形成，等价于从垂直海墙反射（$\theta_w = \pi/2 - \theta$）。深水中弱非线性波的调制不稳定性由包络方程控制。

### 四波共振分类

| 类别 | 构成 | 特点 |
|------|------|------|
| **class Ia** | 两个 SCW 基频分量耦合到两个边带 | 交叉几何的真正特征项，随夹角强烈变化 |
| **class Ib** | 分别关联每个入射波列的两个简并四波相互作用 | 各波列独立，标量 NLS 适用 |

### 关键技术

| 技术 | 说明 |
|------|------|
| **耦合 NLS (CNLS)** | 两个包络方程的耦合系统，描述交叉波列的相互作用 |
| **标量 1+1D NLS** | class Ib 下的精确约化方程 |
| **Euler 方程** | 无色散参考模型 |
| **Zakharov 方程** | 含色散项的完整非线性波动方程 |
| **聚焦-去聚焦过渡** | 判据 CNLS 适用性的关键参数区 |

### 标量 NLS 约化条件

class Ib 的约化要求 CNLS 解满足**第二包络模的空间均匀且时间恒定**的子集：

$$|\mathbf{A}_2(x,t)| = \text{const}, \quad \text{independent of } x \text{ and } t$$

在此条件下，第二个包络的作用**退化为一个可去的相位移动 (removable phase shift)**。

---

## 公式

$$\text{交叉角 } 2\theta, \qquad \theta_w = \pi/2 - \theta$$

$$\text{class Ib 最大增长率} \;\text{与夹角无关}$$

$$\text{失效判据: } \theta_w < 55° \;\Leftrightarrow\; \theta > 35° \;\Leftrightarrow\; 2\theta > 70°$$

---

## 实验结论

- **方法**: 解析（四波共振分析）+ 三种模型（CNLS / Euler / Zakharov）的最大增长率对照
- **结论**:
  - 弱陡度区：CNLS 与 Euler/Zakharov 结果**吻合良好**，class Ib 尤其好
  - 陡度增大：**定量偏差上升**
  - class Ia：$\theta_w < 55°$ 时 CNLS 预测退化，因为约化模型逼近聚焦-去聚焦过渡区

---

## 局限性

- 弱非线性假设（深水、小陡度）
- 只处理**两列相同**波列的完全交叉
- 有限水深、破碎、耗散未纳入

---

## 相关工作

- [[2026-12-15-gravity-water-wave-kinetic]] — 重力波动力学
- [[2026-12-15-vortex-breakdown-hydropower-draft-tube]] — 涡旋与螺旋流

---

## 实现建议

- **实现难度**: 🟢 低 — 纯解析工作，CNLS 可用谱方法在无量纲空间求解
- **预期性能**: 计算量极小；可用于参数扫描
- **适用场景**: 交叉海况下的短峰波破碎预测、海洋工程结构物波浪载荷
- **验证要点**: class Ib 下应能复现"最大增长率与夹角无关"这一强判据
