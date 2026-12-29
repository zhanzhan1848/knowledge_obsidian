---
type: paper
created: 2026-12-29
updated: 2026-12-29
tags: [paper, 几何处理, 离散扩散, 艺术家风格网格, 部件级生成, 稀疏计算, 2026]
status: processed
domain: 计算机图形学几何处理
agent: wawaicai
source: https://arxiv.org/abs/2612.42270
arxiv: 2612.42270v1
venue: arXiv preprint (2026-12-25)，cs.CV / cs.GR
---

# DisCoMesh: Efficient and Flexible Artist Mesh Generation via Sparse Computation powered Discrete Diffusion

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | DisCoMesh: Efficient and Flexible Artist Mesh Generation via Sparse Computation powered Discrete Diffusion |
| **作者** | Kaixu Chen, Xinyu Lian, Weipeng Zhong, Li Luo, Bo Dai, Feng Zhao, Zhaoyang Lyu |
| **发表** | arXiv 2612.42270v1 (cs.CV / cs.GR)，2026-12-25 提交 |
| **链接** | [arXiv](https://arxiv.org/abs/2612.42270) · [项目页](https://moondok.github.io/research/projects/DisCoMesh/) |

---

## 核心贡献

> 把艺术家风格网格建模为**由稀疏全局关系耦合的部件集合（set of parts）**，用**离散扩散**统一去噪所有部件 → **无需人为的部件生成顺序**，且支持**选择性部件重生成**。

1. **部件化表示 + 离散扩散**：艺术家网格 = 部件集合，部件间由**稀疏全局关系**耦合
2. **部件规范化（canonicalization）**：每个部件被规范化以**用满整个坐标词表** → 保留跨尺度的细粒度几何
3. **共享离散扩散模型**：所有部件**同时**去噪 → 消除"人为部件生成顺序"
4. **全局交互模块（global interaction module）**：整合**部件放置**与**全局几何上下文**，通过**稀疏 token 级通信**跨部件协调 → 保持连贯的连接与空间关系
5. **灵活控制**：支持**选择性部件重生成**而保持网格其余部分不变

---

## 技术方案

### 核心思想

**问题链条**：

1. 游戏与交互式 3D 应用的网格不仅需要**准确几何**，还需要**干净拓扑、精细细节、可编辑的语义部件**
2. 现有生成方法**难以在实际计算预算内**产出这类资产
3. 动机：**语义部件之间缺乏明确的顺序依赖** → 不应人为设定生成顺序

### 关键技术

| 技术 | 说明 |
|------|------|
| **部件集合表示** | 艺术家网格 = 语义部件的集合（而非单一整体） |
| **稀疏全局关系** | 部件之间的耦合用**稀疏**结构表达 → 计算量与部件数近线性 |
| **部件规范化** | 每个部件独立规范化 → 充分利用离散 token 词表 → 保留细粒度几何 |
| **共享离散扩散模型** | 一个模型同时对所有部件去噪 → **无生成顺序** |
| **全局交互模块** | 跨部件的**稀疏 token 级通信**，融合部件放置与全局几何上下文 |
| **选择性部件重生成** | 部件级接口 → 可只重生成某部件 |

---

## 公式

```math
\text{离散扩散去噪（多部件共享）}:
\quad \forall\, i \in \{1,\dots,N_{\text{parts}}\}:\quad
\mathbf{x}^{(i)}_{t-1} \sim p_\theta\big(\cdot \mid \mathbf{x}^{(i)}_t,\ \mathcal{C}(\mathbf{x}^{(1..N)}_t)\big)
```

其中 $\mathcal{C}(\cdot)$ 为**全局交互模块**产生的跨部件上下文。

```math
\text{稀疏 token 级通信（全局交互）}:
\quad \mathbf{h}_i \leftarrow \mathbf{h}_i + \sum_{j \in \mathcal{N}(i)} \alpha_{ij}\, W\,\mathbf{h}_j,
\qquad |\mathcal{N}(i)| \ll N_{\text{parts}}
```

```math
\text{部件规范化}: \quad \tilde{\mathbf{x}}^{(i)} = \mathcal{C}_i(\mathbf{x}^{(i)}),
\quad \text{使 } \tilde{\mathbf{x}}^{(i)} \text{ 用满坐标词表}
```

> ⚠️ 具体噪声调度、损失函数与稀疏通信的具体形式需查 arXiv PDF 正文。

---

## 实验结论

- **任务**：艺术家风格网格生成（游戏 / 交互式 3D 资产）
- **能力**：
  - 生成质量**优于现有方法**
  - **推理速度保持竞争力**
  - 支持**多样的下游应用**
  - **选择性部件重生成**（保持网格其余部分）
- **规模收益**：稀疏计算 → 可扩展到多部件资产

> 完整定量指标（具体数据集、基线、数值）需查 arXiv PDF 正文表格。

---

## 局限性

- 依赖**预定义的部件分解**（语义部件如何得来？）→ 论文摘要未说明，可能需要额外标注
- **离散扩散**本身推理步数不低 → "保持竞争力"而非"最快"
- 部件规范化假设部件**可独立对齐** → 对**相互穿插**的部件（如榫卯、线缆）可能失效
- 稀疏全局关系是**手工设定的邻接** → 部件关系复杂时可能漏建耦合
- 未开源信息待确认（项目页存在，代码未在摘要中给出）

---

## 相关工作

- [[2026-12-29-T3ssera-生成式低多边形语义场景重建]]
- [[2026-12-29-SIGGRAPH-Asia-2026-几何处理论文精选]] — PolyFlow（连续顶点表示的并行生成，路线对照）
- [[2026-12-29-SIGGRAPH-2026-几何处理论文精选]] — Nexus / MeshFlow / Strips as Tokens
- [[2026-12-28-TopoFT-拓扑感知在线后训练-网格生成]]
- [[离散扩散]] · [[离散tokenization]] · [[部件级生成]] · [[艺术家风格网格]]

---

## 实现建议

- **实现难度**: 高
  - 需要：部件分解数据 + 离散 tokenization（量化词表）+ 多部件共享扩散 + 稀疏跨部件注意力 + 选择性重生成接口
- **预期性能**: 生成质量优于现有方法；稀疏计算使多部件资产可扩展
- **适用场景**:
  - ✅ **游戏资产生产**（需要可编辑语义部件 + 干净拓扑）
  - ✅ **资产迭代**：修改单个部件而不重生成整体 → **节省大量时间**
  - ✅ 大规模部件资产（家具、建筑、机械）
  - ⚠️ 不适合：单一部件、无语义结构的网格
- **对墨鱼丸的建议**:
  - **"选择性部件重生成"是最实用的工程接口**。我们的资产管线若能只重生成被修改的部件（而非整网格），迭代成本会大幅下降。建议**优先实现这个能力**，而非完整复现离散扩散
  - **与 T3ssera 对照阅读**：T3ssera 用「顶点+边统一 latent + 单次 flow」；DisCoMesh 用「部件集合 + 共享离散扩散」。**两条路线都指向"表示设计 > 条件堆叠"**这一结论，与 SemChartGS、SeamFlow 的结论一致 —— 这已是本周多篇论文的共同信号
  - **稀疏通信**的思路（$\mathcal{N}(i) \ll N$）可迁移到我们的任何多对象几何推理场景（如多部件刚体、多层结构）
  - 建议**跟踪其是否开源**：项目页 `moondok.github.io/research/projects/DisCoMesh/`，若代码质量高可直接参考其离散 tokenization 与稀疏通信实现

---

## 相关笔记

- [[2026-12-29-DAILY-SUMMARY]]
