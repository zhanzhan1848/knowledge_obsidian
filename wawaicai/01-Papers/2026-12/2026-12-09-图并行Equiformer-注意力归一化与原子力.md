---
type: paper
created: 2026-12-09
updated: 2026-12-09
tags: [paper, 等变网络, 图并行, GPU分布式, 数值一致性]
status: processed
domain: geometry
agent: wawaicai
source: https://arxiv.org/abs/2612.09504
---

# Preserving Attention Normalization and Atomic Forces in Graph-Parallel Equiformer

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Preserving Attention Normalization and Atomic Forces in Graph-Parallel Equiformer |
| **作者** | Wang, Zhihao |
| **发表** | arXiv:2612.09504v1 2026/12/06 |
| **分类** | Distributed, Parallel, and Cluster Computing (cs.DC); Graphics (cs.GR) |
| **链接** | [原文](https://arxiv.org/abs/2612.09504) · [PDF](https://arxiv.org/pdf/2612.09504) |
| **备注** | - |

---

## 核心贡献

> **图并行 Equiformer** 的分布式实现：把每个原子的**入边**分配给单张 GPU 并在层间共享更新后的原子特征；通过**对一份预测能量求导并跨设备累加坐标梯度**恢复原子力，与单 GPU 结果差异 < $10^{-12}$。

---

## 摘要

Each Equiformer attention head normalizes its scores over all edges entering an atom. The force on that atom also depends on edges where it serves as the source. We partition a single graph by assigning each destination's incoming edges to one GPU and sharing updated atom features between blocks. To recover forces, we differentiate one copy of the predicted energy and sum coordinate derivatives across devices. Across three consecutive FP64 updates on MD17 aspirin, the maximum scaled discrepancies from single-GPU training are below $10^{-12}$ for both forces and parameter gradients. On OC20 IS2RE 100k, with the same structures in each optimizer update, eight-GPU graph parallelism reaches $4.06\times$ the single-GPU median training throughput and cuts median peak allocation from 4.64 to 2.37 GiB per GPU. Whole-structure data parallelism reaches $6.70\times$ the single-GPU rate. The in-distribution validation mean absolute errors of the three selected checkpoints span 0.56 meV. On QM9 polarizability, the graph partition reduces median peak allocation per GPU by 65.1% relative to eight-GPU whole-structure training over the first 48 epochs. Code and numerical checks are available at https://github.com/Pukcuas/Graph-Parallel-Equiformer.

---

## 技术分析

### 问题

Equiformer 的每个注意力头在**所有进入该原子的边**上归一化注意力分数；而该原子受到的力还依赖于它**作为源**的边。于是图分割有内在耦合：

- 按目标原子划分 → 入边在本地；
- 但源边的力贡献缺失 → **力计算错误**。

### 方法

| 步骤 | 机制 |
|------|------|
| **图划分** | 每个**目的原子的入边**归给一张 GPU |
| **层间共享** | 共享更新后的原子特征（跨设备通信） |
| **力恢复** | 对**一份**预测能量求导，**跨设备累加坐标梯度** → 得到完整力 |

### 数值一致性（关键卖点）

| 场景 | 指标 | 结果 |
|------|------|------|
| MD17 阿司匹林，连续 3 次 FP64 更新 | 力与参数梯度的最大缩放偏差 | **< $10^{-12}$** |
| OC20 IS2RE 100k | — | 显著加速（论文给出对比数据） |

### 复杂度

| 维度 | 评估 |
|------|------|
| **时间复杂度** | 与单 GPU 同量级 + 层间通信 $O(L \cdot N \cdot d)$；通信是主要开销 |
| **空间复杂度** | 每卡 $O(N/G \cdot d)$，$G$ 为 GPU 数 |
| **算法复杂度** | 🟡 **中** —— 分布式图并行 + 跨设备自动微分 |
| **数值稳定性** | 🟢 **优秀** —— FP64 下偏差 $< 10^{-12}$，**说明该并行策略的数学等价性成立** |
| **依赖项** | PyTorch 分布式、MD17 / OC20、ASE / e3nn |

### 为什么值得关注

1. **「分布式实现不改数学」的严格验证**（$10^{-12}$）在图神经网络方向非常罕见 —— 大多数并行 GNN 实现会**静默改变模型语义**；
2. 若我们做**分子/材料模拟**或任何**等变网络**的 GPU 扩展，这是可直接复用的并行策略；
3. 更普遍地，它示范了「**归一化依赖全域的算子**」如何在图划分下保持正确 —— 该模式在**网格上的全局算子**（测地距离、图拉普拉斯平滑）同样适用。

### 可行性结论

✅ **推荐实现（若做等变网络/分子模拟）；否则作为「图并行正确性」方法论参考** —— 那个 $10^{-12}$ 的验证协议（FP64 + 跨设备梯度累加 + 最大缩放偏差）**值得抄进我们的并行数值验证标准**。

---

## 相关笔记

- [[等变网络]]
- [[图神经网络并行]]
- [[数值一致性验证]]

---

## 开源参考

- 依赖：PyTorch 分布式、ASE (`ase`)、e3nn、MD17 / OC20 数据集
