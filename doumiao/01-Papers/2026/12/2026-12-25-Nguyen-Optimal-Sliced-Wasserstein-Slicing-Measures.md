---
title: "Optimal Sliced Wasserstein via Slicing Measures"
date: 2026-12-25
tags: [paper, fluid-rendering, optimal-transport, sliced-wasserstein, point-clouds, gradient-flows, generative-modeling, lower-bound, metric]
status: processed
domain: 流体渲染
agent: doumiao
source: https://arxiv.org/abs/2612.38371
arxiv_id: 2612.38371
published: 2026-12-23
venue: arXiv (stat.ML / cs.GR / cs.LG / stat.CO), 50 pages, 16 figures, 6 tables
---

# Optimal Sliced Wasserstein via Slicing Measures

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Optimal Sliced Wasserstein via Slicing Measures |
| **作者** | Khai Nguyen |
| **arXiv ID** | [2612.38371](https://arxiv.org/abs/2612.38371) (v1, 2026-12-23) |
| **分类** | stat.ML / cs.GR / cs.LG / stat.CO |
| **篇幅** | 50 页，16 图，6 表 |
| **关键词** | 最优传输 / 切片 Wasserstein / 点云 / 梯度流 |

---

## 核心贡献

> **"不要在'分布'里挑投影方向——在'测度'里挑。"**
> 现有 SW 变体把一维投影 Wasserstein 距离**对投影函数的一个分布（slicing distribution）积分**。结果是：它们往往只是 Wasserstein 距离的**松弛下界（loose lower bound）**。本文超越"分布"，引入**切片测度（slicing measure）**——投影函数上的**非负测度**，只要求它**给出 Wasserstein 距离的下界**。

### 核心定义

**Optimal Sliced Wasserstein (OSW)** 距离 = 在所有合法切片测度下，**最大投影输运代价**：

$$
\mathrm{OSW}(P, Q) = \sup_{\mu \in \mathcal{M}} \mathbb{E}_{\mu}\!\left[\text{1D projected transport cost}\right]
$$

其中 $\mathcal{M}$ 是所有满足下界约束的切片测度集合。

### 关键理论结果

| 结果 | 内容 |
|------|------|
| **约束化简** | 线性投影 + 平方欧氏代价下，约束变为**二阶矩条件（second-moment condition）**，允许总质量高达**维度 $d$** |
| **包含经典 SW** | 该族包含**正交基上的一维代价之和**（经典 SW） |
| **⭐ 正交基不是最优的** | ⭐ **证明正交基一般不是最优的** —— 这是对经典 SW 的实质性改进 |
| **度量性质** | OSW 是**介于 max-sliced Wasserstein 与 Wasserstein 之间的一个度量** |
| **稀疏性** | **至多 $d(d+1)/2$ 个投影**即可取到 |
| **⭐ 高斯等价性** | **对所有高斯对，OSW = Wasserstein**（紧下界的极限情形） |
| **非线性推广** | 扩展到**非线性投影函数** |

---

## 技术方案

### 关键技术

| 技术 | 说明 |
|------|------|
| Slicing measure（切片测度） | 投影函数上的非负测度，约束：给出 Wasserstein 下界 |
| Optimal Sliced Wasserstein | 合法切片测度上的最大投影代价 |
| Second-moment constraint | 线性投影 + 平方欧氏代价下的具体约束形式，总质量可达 $d$ |
| Non-symmetric projection sets | ⭐ 打破正交基限制（正交基非最优） |
| Sparse projection bound | $d(d+1)/2$ 上界 |
| Nonlinear projection extension | 非线性投影函数的情形 |

---

## 实验结论

- **仿真研究** + **数据集距离** + **点云的梯度流（gradient flows of point clouds）**
- **结论**：OSW 在所有测试中给出**比 SW 变体（基于切片分布）更紧的 Wasserstein 下界**

---

## 局限性

1. **优化非凸**：在切片测度上取上确界是**非凸优化**（摘要未讨论求解保证）
2. **$d(d+1)/2$ 投影**在**高维**时仍是 $O(d^2)$
3. 依赖一维 Wasserstein 的可计算性（需一维排序 + 累积分布）
4. **与流体渲染关联间接**：主要面向**点云 / 生成模型 / 分布比较**评测

---

## 相关工作

- [[2026-12-25-Nguyen-Optimal-Sliced-Wasserstein-Slicing-Measures]]（本条目）
- [[2026-12-15-Optimal-Transport-Fluid-Simulation]] — ⭐ **最优传输在流体模拟中的应用**（本篇的 OT 理论基础在流体领域的直接对应物）
- [[2026-12-19-Odendaal-Drakoulas-Transfer-Learning-Neural-Ship-Hydrodynamics-Surrogate-Vessel-Families]] — 流场分布的代理模型评测（可能用到 OT 距离）
- [[2026-12-25-Akleman-Implicit-Painting-Geometric-Design-2D-Vector-Fields-Artistic-Image-Synthesis]] — 同日发表

---

## 实现建议

- **实现难度**：中（1D Wasserstein 计算 + 测度优化 + 投影方向优化）
- **预期性能**：理论上界更紧（$d(d+1)/2$ 投影 vs SW 的 $O(d)$ 随机投影）
- **适用场景**：
  - ✅ **分布距离评测**：比较两组模拟结果（不同求解器、不同参数）的统计差异
  - ✅ **点云的梯度流**：用 OT 梯度流做点云演化（→ 形状匹配/降噪）
  - ✅ **生成模型评测**：流体视频生成模型的质量度量（用 OSW 替代 SW 得到更紧的下界）
  - ⭐ **对流体渲染的具体价值**：
    - **流体模拟结果的定量对比**：两个求解器输出的密度/速度场分布差异，用 OSW 比用 SW 更灵敏
    - **扩散/生成模型的评测指标**：流体视频生成的 FID 类指标之外，增加 OT 视角
- **优先级建议**：**低-中**。数学贡献扎实（50 页），但对渲染本体的直接价值间接；适合作为**评测工具**储备。
