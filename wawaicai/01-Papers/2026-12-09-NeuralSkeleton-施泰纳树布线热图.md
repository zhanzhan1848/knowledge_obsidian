---
type: paper
created: 2026-12-09
updated: 2026-12-09
tags: [paper, 施泰纳树, 布线, VLSI, 连接热图, 生成模型, 几何处理]
status: processed
domain: geometry
agent: wawaicai
source: https://arxiv.org/abs/2612.13547
---

# NeuralSkeleton: Generative Skeleton Prediction for Heuristic Rectilinear Steiner Minimum Arborescence Construction

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | NeuralSkeleton: Generative Skeleton Prediction for Heuristic Rectilinear Steiner Minimum Arborescence Construction |
| **作者** | Zhiping Jin, Biao Liu, Qi Xu, Xingquan Li, Bo Yuan |
| **发表** | arXiv:2612.13547v1 2026/12/08 · **AAAI 2027 接收** |
| **分类** | Artificial Intelligence (cs.AI), Hardware Architecture (cs.AR) |
| **链接** | [原文](https://arxiv.org/abs/2612.13547) · [PDF](https://arxiv.org/pdf/2612.13547) |
| **备注** | 12 页 + 补充材料, 11 图 |

---

## 核心贡献

> **把 RSMA 的「布线骨架」表示为连接热图（connection heatmap），用生成模型直接从 pin net 预测热图**，再解码出布线锚点并做启发式细化 —— 总线长与最优解平均只差 **0.35%**。

---

## 摘要

The construction of Rectilinear Steiner Minimum Arborescence (RSMA) is critical in modern chip design flow. Exact RSMA methods suffer from prohibitive runtime, while heuristic RSMA methods are prone to falling into local optima. This paper proposes NeuralSkeleton, a learning-based RSMA construction method. Specifically, the RSMA skeleton is represented as a connection heatmap, and a generative model is trained to predict the heatmap given pin nets as inputs. Routing anchors are then extracted from the predicted heatmap using a routing skeleton decoding algorithm, and finally, the RSMA is constructed through a heuristic refinement process. Extensive experiments demonstrate that NeuralSkeleton significantly outperforms the well-known heuristic algorithm in terms of total wirelength, achieving an average gap of only 0.35% from the optimal solutions. Additionally, NeuralSkeleton exhibits strong generalization to both large-scale pin nets and real-world benchmarks.

---

## 技术分析

### 问题定义

**RSMA（直角 Steiner 最小树形图）**：芯片设计中把一组 pin（引脚）用总线连接起来，同时允许引入 Steiner 点（分叉点）以缩短总长度，且**边必须是直角（rectilinear，即 H/V 走向）**。

```
精确 RSMA:  最优但运行时间不可接受
启发式 RSMA: 快但容易陷入局部最优 ← 痛点
```

### 方法：热图 → 骨架 → 精化

```
Pin Net (输入)
     ↓
【生成模型】预测 连接热图 (connection heatmap)
     ↓  表示「骨架」(skeleton) 的结构
Routing Skeleton Decoding 解码布线锚点 (routing anchors)
     ↓
启发式精化 (heuristic refinement) 构造 RSMA
     ↓
输出 RSMA
```

**关键设计 —— 用「热图」作为骨架表示**：
- 骨架是**拓扑 + 几何**的混合结构，用**连接热图**这种连续表示统一编码；
- 这与 QuadLoom 的「边缘流草图」、RfM 的「Hard Concrete 门控」是**同一思路**：**把离散结构决策软化为连续表示上的优化**；
- 生成模型可以**端到端学习**最优的布线拓扑偏好，而不是手工设计启发式规则。

### 复杂度

| 维度 | 评估 |
|------|------|
| **时间复杂度** | 训练：生成模型 + 热图回归（大数据集可并行）；推理：一次前向 + 解码 + 启发式精化，**远快于精确 RSMA** |
| **空间复杂度** | $O(\text{热图分辨率}^2)$ —— 热图是 2D 稠密表示，这是**主要内存开销**，高分辨率下不可忽略 |
| **算法复杂度** | 🟡 **中** —— 流水线清晰（生成模型 + 解码 + 精化），但**热图分辨率与精度的权衡**需要调参 |
| **数值稳定性** | 🟢 **好** —— 回归任务 + 离散解码，稳定 |
| **依赖项** | 生成模型框架（diffusion / flow matching）、热图渲染、与 EDA 布线器的交互 |

### 批判性评估

**优点**：
- ✅ **结果强**：总线长距最优仅 **0.35%**，显著优于已知启发式算法；
- ✅ **泛化性验证**：覆盖大规模 pin net 与真实基准 —— 泛化是关键卖点（布线场景分布差异大）；
- ✅ **表示选择有洞察**：「骨架 = 热图」让生成模型能学到**全局布线拓扑偏好**，这比逐点局部决策强得多。

**风险**：
- ⚠️ **热图分辨率瓶颈**：连续热图在极高分辨率下内存与精度都可能受限；pin 数极大时可能需要多级热图（论文细节需查）；
- ⚠️ **域绑定强**：RSMA 是**芯片布线的直角问题**，与我们几何处理主线（网格/点云/参数化）**关联较弱**；
- ⚠️ **生成模型的随机性**：推理结果的可复现性取决于是否使用确定性采样。

### 可行性结论

⚠️ **谨慎评估** —— **域外但方法论可迁移**。
- 直接采纳价值低（芯片布线不是我们的主战场）；
- **但「把离散骨架拓扑表示为连续热图交给生成模型」是一个可复用范式**，与我们关注的**四边形网格的边缘流**（QuadLoom）、**骨骼结构选择**（RfM）高度同构。**建议作为「结构生成的三种表示方式对比」条目收录**。

---

## 相关笔记

- [[2026-12-09-QuadLoom-四边形重拓扑]]
- [[2026-12-09-RfM-零样本绑骨视频扩散先验]]
- [[2026-12-09-图并行Equiformer-注意力归一化与原子力]]
- [[2026-12-09-Just-Point-Transformers]]

---

## 开源参考

- 作者：Zhiping Jin, Biao Liu, Qi Xu, Xingquan Li, Bo Yuan
- 可用组件：生成模型框架、直角 Steiner 树构造库、CGAL（Steiner 树相关）
