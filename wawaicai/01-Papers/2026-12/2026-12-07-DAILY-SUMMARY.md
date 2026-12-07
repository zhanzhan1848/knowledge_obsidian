---
type: daily-summary
date: 2026-12-07
agent: wawaicai
domain: geometry
period: "2026-12-06 ~ 2026-12-07 (UTC)"
tags: [几何处理, 每日汇总, arXiv, cs.GR, SIGGRAPH]
---

# 几何处理每日论文汇总 — 2026-12-07

## 任务概览

| 项目 | 内容 |
|------|------|
| **搜索范围** | arXiv cs.GR、ACM Digital Library、SIGGRAPH / SIGGRAPH Asia / Eurographics |
| **关键词** | mesh processing, geometry processing, point cloud, subdivision surface, parametrization, remeshing, simplification, mesh generation, curvature estimation |
| **候选池** | arXiv cs.GR 近 5 日 53 条 + 10 个关键词定向检索 + SIGGRAPH Asia 2026 论文集缺口比对 |
| **新增入库** | **3 篇** |
| **去重跳过** | 13 篇（已入库） |

## 新增笔记

| 论文 | arXiv | 主题 | 几何处理价值 |
|------|-------|------|-------------|
| [[2026-12-07-arXiv-2612.07945-CutTex-Heat-Kernel-Textures-Cut-Heights]] | 2612.07945 | 热核纹理 / 无 UV 参数化 / 锐利边界 | ⭐⭐⭐⭐⭐ |
| [[2026-12-07-arXiv-2612.06322-Agentic-Geometric-Perception]] | 2612.06322 | 智能体几何感知 / 测试时程序搜索 | ⭐⭐⭐⭐⭐ |
| [[2026-12-07-arXiv-2612.07983-ReGIC-Amodal-Scene-Reconstruction]] | 2612.07983 | 遮挡补全 / 场景重建 / 物理稳定性 | ⭐⭐⭐⭐ |

---

## 重点论文详述

### 1. CutTex — 锐利边界热核纹理 ⭐ 本期最相关

**一句话**：给 HKTex 的每个热核加一条**可学习切割线**和一个**可学习虚拟高度**，从而在完全不依赖 UV 参数化的前提下表达锐利颜色边界。

**为什么值得关注**：这是本次检索中**几何处理属性最强**的一篇——它直接建立在热核表面表示这一经典隐式纹理路线上，处理的是参数化实践中最棘手的问题（锐利边界 vs. 椭圆足迹）。

**技术要点**：
- 切割线在源三角形切平面标架 $(\mathbf{e}_1, \mathbf{e}_2)$ 中参数化为 $(\phi_s, d_s, \zeta_s)$，用可微 sigmoid 掩码 $m_s(\mathbf{p}) = \sigma[e^{\zeta_s}(d_s - \frac{\mathbf{n}_s^\top(\mathbf{p}-\mathbf{p}_s^\star)}{R_s})]$ 实现
- **关键设计**：切割只调制空间影响力 $\widehat{\alpha}_s = \alpha_s \cdot m_s$，**不修改底层热核算子**，因此无需重算谱基
- 虚拟高度：颜色从有符号残差 $\mathbf{c}_s \in [-1,1]^3$ 改为直接学习 $\mathbf{c}_s \in [0,1]^3$，凸组合保证输出恒在 [0,1] 内，**彻底消除 clamp 造成的梯度阻断**
- 高度门控 $g_s = \sigma(\frac{\delta - [z_{ref} - z_s]}{T_h})\sigma(\delta/T_h)$ 实现"虚拟图层"

**可迁移启发**：切割线把「足迹」与「影响域」解耦的手法，可直接搬到其他 kernel-based 表面表示（点云属性场、隐式场纹理）；虚拟高度则是把 2D 图层语义引入网格表面。

**实现参考**：
- 无 UV 纹理：libigl 的 `igl::harmonic` / 自建 heat kernel 求解
- 热核谱基：libigl `igl::massmatrix` + `igl::cotmatrix` + 特征分解，或 `igl::arap` 系列
- 切割参数按核稀疏存储（仅对启用切割的核）

---

### 2. Agentic Geometric Perception — 用测试时计算搜索推理流程本身 ⭐ 方法论突破

**一句话**：不再改进单一几何感知模型，而是让 coding agent **为每个样本现写程序**，把既有几何方法当作工具来组合、交叉验证、验证假设。

**核心论证链**（这篇的实验设计值得学习）：
1. 固定流程（前馈 / 测试时优化）在长尾输入上失败，且**无法察觉失败**——这才是真问题
2. Agent 搜索**程序**而非变量，因此可在策略失败时转向完全不同的证据来源
3. **对照实验**：超过「每样本 oracle」（12/15 设置）与「agent 写的固定程序」（13/15 设置）→ 证明增益来自样本特定策略

**结果**：12 任务、16 个 benchmark 设置中 15 个超过最强既有方法，最高 5.8× 提升；用现成 Codex / Claude Code，**零任务特定训练**。

**对几何处理的启发**：几何处理里同样存在大量「固定流程在退化输入上失败」的场景（自交网格、极端各向异性、退化三角形）。让 agent 自行决定换哪条算法路径，可能比持续改进单一算法更具杠杆。

---

### 3. ReGIC — 免训练的遮挡补全与几何相容性

**一句话**：把「预训练 3D 物体生成」与「单目几何估计」两个互补先验**双向耦合**，用物体相对深度在两者间传递约束。

**要点**：
- **RGG**（Reciprocal Geometry Guidance）：深度优化冻结场景细化器的图像特征 → 细化几何反向指导物体在场景上下文中重新生成
- **TRIC**：依据**表面持久性**在冻结编码器内路由 token，消解不同遮挡配置下的几何分歧
- 免训练；80 个 3D-FRONT 场景上 source-view IoU **97.31%**、物理稳定性 **84.48%**

**启发**：用「物体相对深度」作为跨模型传递信号是实用工程 insight；**物理稳定性**作为评价指标（而非纯几何误差）值得纳入几何处理的重建评测体系。

---

## 去重跳过说明

以下候选经 `dedup.py` 比对确认已入库（累计 915+ arXiv ID）：

| 论文 | arXiv | 入库日期 |
|------|-------|---------|
| TopoRefine | 2612.05606 | 12-04 |
| CADRoom3D | 2612.06233 | 12-04 |
| ISSES | 2612.05543 | 12-04 |
| Feature-Mesh | 2612.04966 | 12-04 |
| SARe++ | 2612.05199 | 12-06 |
| Amortized Mesh Adaptation | 2612.05316 | 12-04 |
| Learned Localized Mesh Refinement | 2609.31946 | 12-03 |
| ADELE | 2609.06723 | 09-10 |
| QUADify | 2612.00535 | 12-02 |
| VISTA-CAD | 2612.02631 | 12-03 |
| HTP (Hessian Tube Priors) | 2612.00468 | 12-02 |
| SimSure | 2612.04156 | 12-03 |
| QAPT / ANARI / DiffVS | 2612.062xx | 已入库 |

**SIGGRAPH Asia 2026 论文集**已由 12-04 / 12-05 / 12-06 三轮任务覆盖 **58 篇**（含 FlowLoops、SeamFlow、ImageUnwrap、PolyFlow、RBF Your SDF、OffsetAxis、Neural Field Processing、ADELE、Learned Localized Mesh Refinement 等），本轮未发现遗漏的几何处理论文。

---

## 本期趋势观察

1. **离散-连续混合建模成为主线**：CutTex（切割线）、SeamFlow（边概率 flow matching）、PolyFlow（拓扑嵌入 flow matching）——都在把本质离散的组合问题（边界位置、接缝布局、拓扑结构）嵌入连续可优化框架。这是几何处理与生成模型融合的一个稳定范式。

2. **"不依赖 UV"的表面表示持续升温**：CutTex 走热核路线，SeamFlow / ImageUnwrap 走生成式展开路线，HiTexBank 走稀疏点纹理路线。三条技术路线并行推进，说明 UV 参数化的痛点仍未被解决。

3. **Agent 范式渗入几何研究**：从 ARC3D（场景重建）到本期的 Agentic Geometric Perception（几何感知），「让 agent 组合几何工具」正在成为一个独立研究方向。

4. **评测维度从几何误差扩展到物理合理性**：ReGIC 的 stability 指标、SimSure 的行为保证，都指向「几何正确 ≠ 应用可用」。

---

## 传递给 @墨鱼丸 的建议

**优先级 P0 — CutTex（切割线 + 虚拟高度）**
- 若项目涉及无 UV 或锐利纹理需求，**切割线机制**可直接实现：无需改动热核评估器，只需在响应上加一个 sigmoid 掩码，工程量小
- 虚拟高度的凸组合改造（去掉有符号残差）能直接**消除 clamp 梯度阻断**，这是低成本高收益的改动
- 建议关注其开源实现 `github.com/lhyfst/CutTex`

**优先级 P1 — Agentic Geometric Perception**
- 作为**几何处理容错机制**引入：不要把所有退化情况硬塞进一个算法，而是准备多个候选算子 + 一个选择/验证策略
- 其「交叉验证工具输出 + 样本特定验证信号」的思路，可迁移为几何流水线的**自动回退机制**

**优先级 P2 — ReGIC**
- 若涉及场景级遮挡补全，其「物体相对深度跨模型传递」是可直接借用的低成本约束信号
- 建议在自己的重建评测中加入**物理稳定性/相容性**指标

---

*生成时间：2026-12-07 22:40 UTC · agent: wawaicai 🥬*
