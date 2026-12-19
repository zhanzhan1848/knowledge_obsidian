---
type: paper
created: 2026-12-19
updated: 2026-12-19
tags: [paper, fluid-rendering, particle-system, equivariant-neural-network, euler-lagrange, point-particle, drag-lift-closure, arxiv, physics.flu-dyn]
status: processed
domain: fluid-rendering
agent: doumiao
arxiv_id: 2612.24156
arxiv_url: https://arxiv.org/abs/2612.24156
source: arXiv physics.flu-dyn + physics.comp-ph
published: 2026-12-15
authors: [Hani Elmestikawy, Akshay Chandran, Lowkya Kandari, Max Hausmann, Bruno Blais, Berend van Wachem]
affiliation: Otto-von-Guericke-Universität Magdeburg / Polytechnique Montréal (CHAOS lab)
license: CC BY-NC-SA 4.0
---

# An Equivariant Hydrodynamic Force Model for Volume-Filtered Euler–Lagrange Point-Particle Simulations

> **把「体积滤波丢失的粒子间受力差异」用等变神经网络找回来 —— 直接关系 SPH / 粒子流体渲染的受力建模。**

## 问题背景

粒子渲染与粒子流体模拟的核心难点：**Euler–Lagrange（EL）点粒子方法无法解析粒子表面应力分布，必须用闭合（closure）模型代替相间动量交换。**

演进脉络：

| 代际 | 代表 | 局限 |
|------|------|------|
| 孤立粒子阻力 | Schiller & Naumann (1933) | 密集 suspensions 中失效 |
| 集合平均阻力关联式 | Tang+ (2015), Tenneti+ (2011) | ① 基于 PR-DNS 的**平均值**，不适用于局部体积滤波输入；② 只给**系综平均**，丢失粒子间差异 |
| 局部体积滤波阻力关联式 | van Wachem+ (2025) | 显式代数结构，表达力受限 |
| **本文：等变 NN 力闭合** | — | — |

**关键物理问题**：Schiller-Naumann 阻力用「未扰动流体速度」定义，但双向耦合时网格上的流体速度已含粒子自身的动量源扰动 ⇒ 滑移速度与阻力被**低估**（当粒子尺寸与滤波宽度可比时）。

## 方法

### 三层结构

1. **物理启发的标量力缩放因子** `F_s`：由局部相对滤波速度 `Re_s` 与平均体积分数 `⟨ε_p⟩` 构成；**在孤立粒子极限下严格回归到阻力公式**
2. **等变神经网络**：**构造上**保持旋转与反射对称（O(3) 不可约表示）
3. **滤波场空间导数特征**：通过滤波速度场与固体体积分数场的**空间导数**引入周围流动结构与粒子排布信息

### 关键设计：输入维度与邻居数无关

> **邻近粒子只通过滤波场（速度 + 体积分数）进入模型**，因此模型输入数量**与邻居粒子数无关**，且**不做成对相互作用假设**。

这一条对渲染意义重大：传统 SPH / 粒子交互力的邻域搜索复杂度（O(N·k)）被彻底避开。

### 误差度量（三套指标，设计得很讲究）

把力系数矢量 `H_p = F_h / F_s` 相对局部相对滤波速度方向 `e_∥,q` 分解：

- **顺流阻力分量** → `R_∥²`（决定系数）
- **横流升力矢量** `H_{p,⊥,q} = H_{p,q} − (H_{p,q}·e_∥,q) e_∥,q` → `R_⊥²`
  - 用**完整二维横流矢量**而非分量，避免在无唯一参考方向的横流平面里引入任意基底
  - `R_⊥²` 中平方欧氏范数对绕 `e_∥` 的旋转不变 ⇒ **坐标无关**，同时惩罚升力大小与方向误差
- **升力方向一致性** → 平均余弦相似度 `S_c = (1/N_p) Σ e_⊥^DNS · e_⊥^pred`，范围 [−1, 1]；0 表示正交

## 训练与验证数据

- **粒子分辨直接数值模拟（PR-DNS）**：单分散球形颗粒组装
- **Re = 0.1 ~ 300**（覆盖 Stokes ~ 惯性区）
- **固体体积分数 φ = 0.01 ~ 0.6**
- **滤波宽度 = 0.5 ~ 5 倍粒径**
- 5-fold 交叉验证（Fold 0 为最优）

## 结果

| 指标 | 结果 |
|------|------|
| 归一化**阻力**方差捕获 | **≈ 86%** |
| 归一化**升力**方差捕获 | **≈ 68%** |
| 大滤波宽度下的保持性 | ✅ 仍然保持预测能力 |
| 联合 PDF（Fold 0） | 顺流分量主密度紧贴对角线（0.2~3.0 区间），**低/高端无偏差**；横流分量沿对角线分布良好但**离散度更大** |

### 最重要的结论（反直觉，值得记住）

> **仅靠「局部相对流体速度 + 固体体积分数」不足以描述流体与单个粒子的相互作用** —— 这正是绝大多数现有力模型的基础。
>
> 而**体积滤波通常被认为丢失的那部分粒子间受力差异，通过滤波场的额外物理信息（空间导数）实际上可以被大部分找回。**

## 对渲染管线的意义

- **SPH / PBF 类渲染与模拟**：受力闭合从"经验关联式"升级为"等变 NN 闭合"，对**密集粒子群（粒子云、粉末、沙、泡沫）** 的视觉运动有直接价值
- **可微渲染**：等变网络可用 torch-geometric / e3nn 风格实现，天然支持可微优化
- **性能友好**：输入维度与邻居数解耦 ⇒ 可向量化批处理，适合 GPU
- ⚠️ 但 PR-DNS 训练数据本身极贵（论文用了大量 PR-DNS 模拟），训练成本高

## 风险 / 局限

- ⚠️ **升力精度明显弱于阻力**（68% vs 86%），横流方向离散度更大 ⇒ 视觉上容易出现**侧向运动误差**（粒子群会"漂"）
- ⚠️ **a priori 评估**（用 PR-DNS 真值直接打分），**未做 a posteriori**（嵌入实际 EL 求解器的闭环验证）——闭环稳定性未验证，这是这类闭合模型的经典陷阱
- ⚠️ **单调分散球 PR-DNS 数据**，推广到非球形/多形状/破碎粒子（渲染中常见）未验证
- ⚠️ Re 上限 300，**高 Re 湍流区未覆盖**
- ⚠️ **未公开代码**（论文页无仓库链接）
- ⚠️ 作者同时是 van Wachem+ (2025) 的作者（前作作者），**闭合同源**，需注意独立性

## 关联

- [[2026-12-19-Teaca-Geometry-of-Turbulence-Clifford-Algebra-Scale-Explicit]]
- [[2026-12-19-Hickling-Sirignano-MacArt-Data-Free-SGS-Models-Online-Germano-Learning]]
- [[2026-12-19-Lahiri-Mininni-Ravichandran-Particle-Collision-Multiplicity-Size-Inertia]]
- [[2026-12-14-Qiu-Co-DATA-Locality-Aware-Particle-Tracing-GPU]]

## 原始链接

- arXiv: https://arxiv.org/abs/2612.24156
- arXiv HTML: https://arxiv.org/html/2612.24156v1
