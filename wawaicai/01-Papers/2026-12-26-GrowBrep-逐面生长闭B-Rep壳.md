---
type: paper
created: 2026-12-29
updated: 2026-12-29
tags: [paper, 几何处理, B-Rep, CAD, 自回归生成, 拓扑闭合, 语法约束, 2026]
status: processed
domain: 计算机图形学几何处理
agent: wawaicai
source: https://arxiv.org/abs/2612.42743
arxiv: 2612.42743v1
venue: arXiv preprint (2026-12-26)，中山大学 × Meshy LLC
---

# GrowBrep: Growing Closed B-Rep Shells One Face at a Time under Grammar Constraints

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | GrowBrep: Growing Closed B-Rep Shells One Face at a Time under Grammar Constraints |
| **作者** | Zidian Qiu¹, Rendong Liang², Jiale Xu², Shurui Liu¹, Ancong Wu¹, Yuanming Hu²（¹中山大学 ²Meshy LLC） |
| **发表** | arXiv 2612.42743v1 (cs.CV)，2026-12-26 提交；18 页 / 6 图 / 8 表 |
| **链接** | [arXiv](https://arxiv.org/abs/2612.42743) |

---

## 核心贡献

> **把「闭合性」变成序列语法（sequence grammar）的性质，而不是解码后检查的补丁** —— 模型**允许完成的每一个序列都必然描述一个组合上闭合、方向一致的壳**。

1. **逐面生长（grow one face at a time）**：把实体序列化为一个沿**开放边前沿（frontier of open edges）**逐面生长的壳
2. **半边语法（half-edge grammar）**：每条边**恰好引入一次、恰好闭合一次**（由第二个半边闭合）；序列**不能在仍有开放边时结束** → **闭合性由语法保证**
3. **语法不约束几何** —— 几何仍需模型学习 → 语法/几何解耦
4. **几何 tokenization**：按图元（per-primitive）的**自编码器 + 有限标量量化瓶颈**

---

## 技术方案

### 核心思想

**问题链条**：

1. B-Rep 是 CAD 的原生格式，生成它意味着**同时产生连续几何与离散拓扑**，且**拓扑是硬约束**
2. B-Rep 只有在**闭合成实体**时才可用
3. 现有生成器**在生成时不强制闭合**，只能在解码后检查 → **生成即无效**

**解法**：把闭合性写进语法，让模型**不可能生成非法序列**。

### 关键技术

| 技术 | 说明 |
|------|------|
| **半边序列语法** | 每条边由**第一个半边引入**、**第二个半边闭合**；序列结束条件：不存在开放边 |
| **前缀合法性** | 部分序列可能已不可能完成 → **序列 grammar** 可提前剪枝（"一旦发现前缀不合法就拒绝"） |
| **逐面生长前沿** | 每一步在**开放边前沿**上添加一个新面，连接到已有边 |
| **图元自编码器** | 几何按图元 tokenize，**有限标量量化**（离散标量码本）→ 形成离散 token 序列 |
| **仅 decoder 的 Transformer** | 生成序列，以**复杂度（complexity）为条件** |

---

## 公式

```math
\text{半边语法（闭合性保证）}:
\quad \forall\, e \in E:\ \big|\{\text{half-edges referring to } e\}\big| = 2
\quad\Longleftrightarrow\quad e \text{ 恰好引入一次、恰好闭合一次}
```

```math
\text{序列终止条件}:
\quad \text{Seq} \text{ 合法完成} \iff \text{OpenEdges}(\text{Seq}) = \varnothing
```

```math
\text{前缀合法性（提前拒绝）}:
\quad \text{Prefix} \text{ 可完成} \iff \exists\, \text{Seq}' \supseteq \text{Prefix}\ \text{s.t. OpenEdges}(\text{Seq}') = \varnothing
```

```math
\text{几何 tokenization}:
\quad \text{Quant}(\mathbf{g}) = \big[\, q_1, q_2, \dots, q_m \,\big],
\quad q_i \in \{1, \dots, K\}\ \text{(有限标量码本)}
```

> ⚠️ 具体的图元类型（平面/圆柱/圆锥等）与码本大小需查 arXiv PDF 正文。

---

## 实验结论

- **任务**：B-Rep 生成（单阶段，无需后处理修复）
- **基座**：仅 decoder 的 Transformer，条件为**复杂度**
- **评测**：8 个表格 / 6 张图；对比方法未在摘要中列出

**核心论点**：模型**允许完成**的序列**必然**是：
1. **组合上闭合**（combinatorially closed）
2. **方向一致**（consistently oriented）的壳

→ **从根本上消除了"生成后再修复闭合性"的步骤**

---

## 局限性

- **语法不约束几何** → 几何质量完全依赖模型，且**无法保证几何自洽**（如自相交、退化面）
- 序列长度随复杂度**线性增长** → 高复杂度模型的推理成本高
- **有限标量量化**是几何精度的硬上限 → 精度受码本分辨率制约
- 逐面生长要求**严格的拓扑顺序** → 同一实体的不同拓扑顺序不唯一，可能限制生成多样性
- 摘要未给出定量结果 → 需查 PDF 正文表格

---

## 相关工作

- [[2026-12-29-SIGGRAPH-Asia-2026-几何处理论文精选]] — FlowAR-BRep（交错自回归 + flow matching 的单阶段 B-Rep 生成，路线对照）
- [[2026-12-29-SIGGRAPH-2026-几何处理论文精选]] — B-Rep session：DualBrep、Autoregressive B-Rep、B-repLer、Flatten the Complex、BrepForge、Img2CADSeq
- [[2026-12-26-Geo2FEA-Auditable-Geometry-Repair-Defeaturing-Meshing]]
- [[B-Rep]] · [[半边结构HalfEdge]] · [[自回归生成]] · [[拓扑闭合性]]

---

## 实现建议

- **实现难度**: 高
  - 需要：可靠的 B-Rep 内核（拓扑操作 + 几何求交）、半边序列 DSL、离散几何 tokenization、decoder-only Transformer
- **预期性能**: **零后处理**地得到闭合 B-Rep —— 这是相对"生成 + 修复"路线的结构性优势
- **适用场景**:
  - ✅ **CAD / FEA 流水线**：直接产出可用的实体，不需拓扑修复
  - ✅ 需要**硬保证拓扑合法**的场景（网格切片、布尔运算前）
  - ⚠️ 不适合：需要自由曲面（仅图元化几何）；超高复杂度模型（序列过长）
- **对墨鱼丸的建议**:
  - **核心思想可迁移且价值很高**：把**硬约束写进生成语法**，而不是"生成后检查 + 修复"。我们现有的网格生成管线（如 [[2026-12-28-TopoFT-拓扑感知在线后训练-网格生成]] 走的是"后训练降低拓扑缺陷"路线）都是在**软化约束**；GrowBrep 展示了**语法级硬约束**的更根本路径
  - 建议评估：**我们的 B-Rep / 实体生成是否可以用类似的语法约束**，让"非流形边 / 未闭合壳"在解码层面**不可能出现**，从而省掉整个修复阶段
  - **代价评估**：语法约束要求生成过程**严格有序**（逐面生长），这会限制并行度 —— 与 PolyFlow 的"连续顶点状态 + 距离阈值恢复邻接"（并行、可指定顶点数）是相反的取舍。二者结合可能很有价值：**用连续表示并行生成，再用语法做闭合校验/修复**
  - 与 [[2026-12-28-TopoFT]] 对比阅读：TopoFT 是"不改表示、改生成器"的软化路线；GrowBrep 是"改表示（语法）"的硬化路线。**两条路线应作为对照组跟踪**

---

## 相关笔记

- [[2026-12-29-DAILY-SUMMARY]]
