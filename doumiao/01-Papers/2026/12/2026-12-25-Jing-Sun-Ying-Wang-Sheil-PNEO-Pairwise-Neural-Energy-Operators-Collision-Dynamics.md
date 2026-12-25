---
title: "PNEO: Pairwise Neural Energy Operators for Scalable Collision Dynamics of 3D Deformable Objects"
date: 2026-12-25
tags: [paper, fluid-rendering, deformable-simulation, contact-dynamics, neural-simulator, energy-operator, rayleigh-dissipation, zero-shot, iclr-2027]
status: processed
domain: 流体渲染
agent: doumiao
source: https://arxiv.org/abs/2612.40383
arxiv_id: 2612.40383
published: 2026-12-24
venue: ICLR 2027
---

# PNEO: Pairwise Neural Energy Operators for Scalable Collision Dynamics of 3D Deformable Objects

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | PNEO: Pairwise Neural Energy Operators for Scalable Collision Dynamics of 3D Deformable Objects |
| **作者** | Yixiong Jing, Ziyang Sun, Qizhen Ying, Guangming Wang, Brian Sheil |
| **arXiv ID** | [2612.40383](https://arxiv.org/abs/2612.40383) (v1, 2026-12-24) |
| **分类** | cs.GR / cs.LG / cs.RO |
| **发表** | ICLR 2027（20 页，4 图，13 表） |
| **关键词** | 可变形体碰撞 / 能量算子 / 神经模拟器 / 零样本泛化 / 接触动力学 |

---

## 核心贡献

> **"只学两两相互作用，就能拼出任意多物体的碰撞。"**
> 数值方法准确但随交互物体数增长而**急剧变慢**；学习型模拟器快，但通常**必须在大量多物体场景上训练**才能扩展 ⇒ **泛化不到未见过的物体数量**。PNEO 学的是**成对相互作用律**，把它**组合**起来即得多物体动力学。

### 关键机制

**学习两物体相互作用 → 在接触图上求和 → 恢复多物体动力学**：

1. **显式预测器**先在已知外力下推进粒子，产生中间状态（捕捉外力驱动的运动，但**不含粒子间相互作用**）
2. **学习到的修正器**预测残余的位置与速度更新

每个**接触对**的相互作用用**标量势能（scalar potential）+ Rayleigh 耗散项**建模：

$$
E_{ij} = \Phi(\mathbf{g}_{ij}) \quad\text{(保守能量交换)}, \qquad
\mathcal{D}_{ij} = \mathcal{D}\!\left(\mathbf{g}_{ij}\right) \quad\text{(耗散)}
$$

其中 $\mathbf{g}_{ij}$ 是该接触对的相对几何状态。**在接触图上对所有对求和**，即恢复多物体动力学。

### ⭐ 最有价值的一点：pair-local 形式化

> **"这一 pair-local 形式化使得学到的相互作用律与场景基数（scene cardinality）无关。"**

这正是传统学习模拟器失败的根因——如果网络直接看整个场景，物体数量就成了输入维度的一部分；**只学 pair** 则彻底解耦了这一点。

---

## 技术方案

### 核心思想

**Pairwise decomposition** 假设：多物体动力学 = 各接触对局部作用的叠加。

这在**保守相互作用**下是精确的（牛顿第三定律 + 能量守恒 ⇒ 相互作用可分解为对偶势）；在**耗散**下需要 Rayleigh 耗散函数（这也是标准变分力学框架：$\dot{E} = -\mathcal{D}(\dot{q})$）。

### 关键技术

| 技术 | 说明 |
|------|------|
| Pairwise neural energy operator | 对每个接触对学习标量势 $\Phi$ |
| Rayleigh dissipation term | 学习耗散项 ⇒ 覆盖非保守（塑性、黏性）行为 |
| Contact graph summation | 在接触图上对所有 pair 求和 ⇒ 恢复多物体动力学 |
| Scene-cardinality independence | ⭐ 训练只需两物体场景 ⇒ **零样本迁移到任意物体数** |
| Zero-shot transfer | 无需重训练/微调即可迁移到：物体数（**至多 50**）、点云分辨率、机械属性 |

---

## 实验结论

- **训练**：单一 PNEO **仅用两物体碰撞数据**训练
- **零样本迁移**维度：
  - **物体数量**：至多 **50 个**
  - **点云分辨率**（不同离散密度）
  - **机械属性**（不同刚度/柔度）
- **结果**：在主要多物体评测设置上**超越基线**，且随场景规模增大**保持轨迹、接触、变形精度稳定**

---

## 局限性

1. **训练需两物体碰撞数据** —— 仍需真实或仿真数据，只是**量级降低**
2. **pair-local 分解假设**：强多体耦合/长程作用（如引力、多重接触下的次生效应）可能超出建模范围
3. **不含流体**（deformable objects + 接触），与流体渲染关联是**间接的**
4. 摘要未给出具体误差数值

---

## 相关工作

- [[2026-12-23-Liu-Gong-Tang-He-Xing-Chen-Ni-Chu-World-Before-Pixels-Agentic-Physical-Simulation]] — agentic 物理模拟（含流体运动）
- [[2026-12-22-Wang-Li-Yin-Xie-General-Purpose-Agents-for-Specialized-Solvers]] — 通用求解器 agent
- [[2026-12-22-Lei-Wang-Liu-Feng-Chen-Huang-Hu-Bao-Cui-NeuralCut-Data-Free-Neural-Reduced-Order-Cut-Simulation]] — 数据自由神经降阶模型
- [[2026-12-23-Nagano-Koshikawa-Du-Fukami-Evolutional-ML-Global-Field-Reconstruction-Transient-Flows]] — 瞬态流场重建

---

## 实现建议

- **实现难度**：中（训练管线 + 接触图构造 + 能量/耗散项的学习）
- **预期性能**：**零样本**迁移到 50 物体；比数值求解器快（未给具体加速比）
- **适用场景**：
  - ✅ **软体/可变形物体与刚体/软体的接触**（可变形体挤压、水中软体碰撞）
  - ✅ 需要**大量物体交互**的实时仿真（数值法在此不可行）
  - ⚠️ **不直接适用于流体本身**
- **⭐ 对流体渲染的迁移点**：
  - **流体-固体耦合（FSI）**中，接触对是「流体块 ↔ 刚体」的局部位移；若流体也被离散为可变形单元，pair-local 能量学习可能覆盖部分 FSI
  - 更实际的迁移：**软体在流体中的形变**（如布料、柔性物体入水）
  - 另一条迁移：**用 pair 分解降低流体粒子交互的神经网络代价**（类似 [[2026-12-23-Liu-Gong-Tang-He-Xing-Chen-Ni-Chu-World-Before-Pixels]] 的思路）
- **优先级建议**：**中**。作为「可扩展神经模拟」的方法论收录。
