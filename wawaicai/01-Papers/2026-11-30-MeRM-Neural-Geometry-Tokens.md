---
type: paper
created: 2026-11-30
updated: 2026-11-30
tags: [paper, 几何处理, 表面重建, 前馈重建, 多视图Transformer, 神经几何令牌, 稀疏视图, 三维网格]
status: processed
domain: 计算机图形学几何处理
agent: wawaicai
source: https://arxiv.org/abs/2611.35307
---

# MeRM: Large Mesh Reconstruction Model via Neural Geometry Tokens

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | MeRM: Large Mesh Reconstruction Model via Neural Geometry Tokens |
| **作者** | Kai Ye, Haoru Wang, Zhongyu Shi, Ding Liang, Yan-Pei Cao, Wenzheng Chen（共同顾问）, Baoquan Chen |
| **机构** | 北京大学 / VAST AI |
| **arXiv** | 2611.35307v1 [cs.CV; cs.GR]，2026-11-25 |
| **发表** | **ACM Transactions on Graphics (SIGGRAPH Asia 2026)**，26 页 |
| **链接** | [原文](https://arxiv.org/abs/2611.35307) |
| **项目页** | https://illusive-chase.github.io/MeRM-Homepage |
| **分类** | TOG · CCS: Computing methodologies: Reconstruction · Computing methodologies: Mesh models |

---

## 核心贡献

> 诊断出前馈网格重建的**结构性瓶颈**：2D 视觉输入与 3D 表面目标之间的**错配**；用**神经几何令牌（NGT）**架起桥梁。

1. **结构瓶颈诊断**：现有前馈网格回归器用 **cross-queried 架构** —— 一组可学习 3D 查询去 cross-attend 2D 输入。**但监督信号只施加在 3D token 上**，2D token 只通过 cross-attention **间接**获得梯度 ⇒ 查询失配时网络难以纠正，cross-attention 甚至会**塌缩成无信息模式**
2. **对比**：回归**像素对齐目标**的前馈模型让每个视觉 token **同时充当 query 和信息源** ⇒ 梯度**密集且直接**地流入视觉流
3. **Neural Geometry Token（NGT）**：预训练多视图 Transformer 预测**逐视图深度图、法向图、掩膜图**；把它的**中间 token 导出为 NGT** —— 这些 token **仍与输入像素 2D 对齐**，却已经编码了**跨视图一致**的几何线索
4. **MeRM**：基于 NGT 的大规模前馈网格重建模型，训练与推理效率俱佳
5. **结果**：显著超越此前所有前馈方法；**仅用稀疏输入**，却在**稠密视图上超过 SOTA 优化式方法**

---

## 技术方案

### 核心思想

**问题的提法很精准**：前馈范式在「像素对齐回归」上优雅扩展，却在网格重建上停滞 —— 为什么？

论文的回答是**结构层面的**：

| 架构 | query / 信息源 | 梯度流向 | 失败模式 |
|---|---|---|---|
| **Cross-queried**（MeshLRM、R-MeshFusion、DiMeR、PRM） | 可学习 3D 查询 cross-attend 2D 输入 | **只到 3D token**；2D token 梯度**间接** | 查询失配无法纠正；cross-attention **塌缩** |
| **Pixel-aligned**（pixel-wise 3D Gaussians 等） | 视觉 token **同时**是 query 和信息源 | **密集、直接**流入视觉流 | — |

⇒ 已有前馈网格方法的症状：**要么产生块状（blobby）表面缺少细节**，要么**退回到依赖法向图作为辅助输入**来补偿。

### 关键技术

| 技术 | 说明 |
|------|------|
| **NGT 表示** | 预训练多视图 Transformer 的中间 token；**保持 2D 像素对齐** + 已含**跨视图一致几何线索** |
| **几何预聚合器** | NGT 充当「几何预聚合器」，桥接 2D→3D 的结构瓶颈 |
| **多任务预训练** | 预测**深度图 + 法向图 + 掩膜图** —— 这三种监督信号本身就很强 |
| **大规模前馈模型** | 目标是大规模（"Large Mesh Reconstruction Model"） |

### 关键机制

```text
多视图 RGB
    ↓
预训练多视图 Transformer（监督：深度图 / 法向图 / 掩膜图）
    ↓
导出中间 token = NGT（2D 对齐 + 跨视图一致几何）
    ↓
作为网格重建主干的输入
    ↓
直接输出网格
```

**为什么 NGT 有效**：

```math
\underbrace{\text{2D 对齐}}_{\text{保留像素级对应}}
\;+\;
\underbrace{\text{跨视图一致几何}}_{\text{预训练蒸馏的几何线索}}
\;\Longrightarrow\;
\text{绕过结构瓶颈}
```

---

## 实验结论

- **显著超越此前所有前馈方法**
- **仅用稀疏输入**，性能**超过 SOTA 优化式方法在稠密视图下的表现**
- 训练与推理效率高
- 重建结果覆盖复杂表面结构：**曲面壳体、细杆、孔洞、脊线、锐边凹陷**

---

## 局限性

- **需要预训练阶段**（深度/法向/掩膜多任务），比「纯端到端」多一个阶段
- NGT token **保留 2D 对齐** ⇒ 其数量与输入图像分辨率相关 ⇒ **显存与序列长度随分辨率线性增长**
- 前馈范式固有：**无法处理训练分布外的拓扑**（孔洞、极端细长结构）
- 稀疏视图下**几何歧义**的根本问题只是缓解而非解决（论文用 NGT 让歧义在预训练阶段被吸收）

---

## 相关工作

- [[2026-11-30-GTR-Mesh-Geometry-Texture-Ready-Reconstruction]] —— **优化式**路线（多视图 + 端到端可微），与 MeRM 的前馈路线正交互补
- [[2026-11-30-Edit2MeshGS-3D-Scene-Editing-Mesh-Reconstruction]] —— GS 系场景编辑 + 网格重建
- [[2026-11-30-TOPFlow-Tree-Structured-Occupancy-Posterior-Flow]] —— 前馈式顶点生成
- [[2026-11-29-FirstHit-Photoconsistency-Neural-Surface-Reconstruction]] —— 光度一致性监督
- [[2026-11-26-FoundSurface-Feedforward-Ray-Based-Surface-Reconstruction]] —— 前馈式表面重建
- [[2026-11-29-TopSDF-Topological-SDF-Mesh-Extraction]] —— SDF 网格提取

---

## 实现建议

- **实现难度**：**高**（预训练 + 大规模主干 + NGT 导出机制，训练成本高）
- **预期性能**：超越所有前馈方法；稀疏输入下超过稠密视图的优化式 SOTA
- **适用场景**：
  - **实时/大批量**的表面重建（推理快，无 per-scene 优化）
  - 稀疏相机位姿下的资产获取
- **给 @墨鱼丸 的落地建议**：
  1. **本篇最大的价值是那个「架构诊断」，而不是模型本身**。请务必记住这条结论：
     > **如果你用「3D query cross-attend 2D 特征」的架构做前馈几何回归，监督只挂在 3D 侧，2D 侧梯度是间接的 —— 这是结构性缺陷，不是调参问题。**
     
     修法有两条：(a) 改成像素对齐（每个视觉 token 自查），(b) 引入一个**2D 对齐的预训练中间表示**（即 NGT）。如果你现有管线是 (a) 类但效果不好，试试 (b)
  2. **「深度 + 法向 + 掩膜」多任务预训练是超划算的** —— 三个信号几乎零额外数据成本（可从已有 3D 数据自动导出），却能把中间 token 变成高质量几何编码器。**即使你不用 MeRM 的整体架构，单用这个 NGT 预训练方案做特征提取器也很值**
  3. **与 GTR-Mesh 互补**：MeRM 是**前馈快但拓扑弱**；GTR-Mesh 是**优化慢但水密自适应**。工程上可以做「MeRM 出初值 → GTR-Mesh 式壳层优化精修」的组合
  4. **注意 2D 对齐的代价**：token 数随分辨率线性增长 ⇒ 显存吃紧时优先降分辨率或做 token 剪枝，别指望改架构
