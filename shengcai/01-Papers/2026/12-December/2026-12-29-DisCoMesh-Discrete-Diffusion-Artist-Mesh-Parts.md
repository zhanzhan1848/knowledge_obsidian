---
type: paper
created: 2026-12-29
updated: 2026-12-29
tags: [paper, 渲染, 网格生成, 离散扩散, 语义部件, 稀疏注意力, AI生成资产]
status: processed
domain: rendering
agent: shengcai
source: https://arxiv.org/abs/2612.42270
---

# DisCoMesh: Efficient and Flexible Artist Mesh Generation via Sparse Computation powered Discrete Diffusion

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | DisCoMesh: Efficient and Flexible Artist Mesh Generation via Sparse Computation powered Discrete Diffusion |
| **作者** | Kaixu Chen, Xinyu Lian, Weipeng Zhong, Li Luo, Bo Dai, Feng Zhao, Zhaoyang Lyu |
| **发表** | arXiv:2612.42270v1 [cs.CV] — 2026-12-25 |
| **链接** | [原文](https://arxiv.org/abs/2612.42270) · [HTML全文](https://arxiv.org/html/2612.42270) · [PDF](https://arxiv.org/pdf/2612.42270) · [项目页](https://moondok.github.io/research/projects/DisCoMesh/) |
| **DOI** | 未确认（arXiv 预印本） |
| **代码** | 项目页 https://moondok.github.io/research/projects/DisCoMesh/ |

---

## 核心贡献

> 语义部件之间**没有明确的顺序依赖**——那就不该强行规定一个生成顺序。DisCoMesh 用"部件集合 + 稀疏全局关系"建模artist mesh，所有部件**同时去噪**。

1. **离散扩散的部件集合建模**：把artist mesh 建模为**由稀疏全局关系耦合的部件集合**，共享一个离散扩散模型**同时**对所有部件去噪，**取消人为的部件生成顺序**。
2. **Part canonicalization**：每个部件被规范化（canonicalized）以**利用完整坐标词表**，在多尺度下保留细粒度几何。
3. **PASSA（Part-Aware Sparse Self-Attention）**：部件感知的稀疏自注意力，结合三条互补路径——压缩全局交互 + 内容自适应交互 + 空间邻居交互——解决稠密跨部件注意力的二次代价。
4. **选择性部件重生成**：支持只重新生成部分部件、保留其余网格。

---

## 技术方案

### 核心思想

**问题**：游戏与交互式 3D 应用需要的不只是准确几何，还有**干净拓扑、精细细节、可编辑的语义部件**。但现有生成方法无法在实用计算预算内产出这类资产。

**关键观察**：**语义部件之间缺乏明确的顺序依赖**（lack of clear sequential dependencies）。而现有方法——无论是自回归的"先生成主部件再生成附件"，还是全局体素/图方法——都隐含或显式地假设了一个顺序或全局结构。

DisCoMesh 的选择：**把 mesh 建模为集合（set）而非序列**，用离散扩散同时去噪所有部件。

### PASSA：三条互补的跨部件交互路径

稠密跨部件注意力在总序列长度上是**二次代价**。PASSA 用三条路径组合：

| 路径 | 机制 | 作用 |
|------|------|------|
| **压缩全局交互** | 每个部件沿序列维池化得 $\bar{x}^{(j)}$，对查询部件 $i$ 拼接其他部件的压缩 token 作上下文：$\mathbf{O}_i^{\mathrm{cmp}}=\operatorname{CrossAttn}_{\mathrm{cmp}}(\mathbf{x}^{(i)},\mathbf{C}_i^{\mathrm{cmp}})$ | 提供**物体级全局上下文**（低成本） |
| **内容自适应交互** | 度量查询序列与各源部件压缩 token 的内容亲和度 $s_{ij}$，保留 top-$k_r$ 个源部件：$\mathcal{S}_i=\operatorname{TopK}_{j\neq i}(s_{ij},k_r)$ | **细粒度**关系，通过**未压缩 token** 交互 |
| **空间邻居交互** | 空间邻近部件 | 保持空间关系连贯 |

**三条路径都排除查询部件自身**，把**部件内依赖**留给 PASA（part-aware self-attention）。

> 💡 这是一个清晰的三级注意力设计：**全局摘要（便宜）→ 内容相关（精确）→ 空间相邻（几何合理）**，且三者职责不重叠。

---

## 公式

```math
\mathcal{S}_i=\operatorname{TopK}_{j\neq i}(s_{ij},k_r)
```

```math
\mathbf{O}_i^{\mathrm{cmp}}
=\operatorname{CrossAttn}_{\mathrm{cmp}}(\mathbf{x}^{(i)},\mathbf{C}_i^{\mathrm{cmp}})
```

---

## 实验结论

- **数据集**: Artist Meshes（艺术家网格）与 Dense Meshes（稠密网格）两组
- **基线**: DeepMesh、FastMesh、MeshMosaic、MeshRipple、MeshSilksong、MeshFlow、TSSR、LATO.2
- **指标**: $\mathrm{CD}_{\ell_1}$、$\mathrm{CD}_{\ell_2}$、HD（豪斯多夫距离）、$|NC|$（连通分量数）、EF1

### Artist Meshes

| Method | CD $\ell_1$ ↓ | CD $\ell_2$ (×10³) ↓ | HD ↓ | \|NC\| ↑ | EF1 ↑ |
|--------|--------------|----------------------|-------|---------|--------|
| DeepMesh | 0.0107 | 0.132 | 0.0562 | 0.878 | 0.373 |
| FastMesh | 0.0204 | 0.402 | 0.0590 | 0.796 | 0.131 |
| MeshMosaic | 0.0106 | 0.141 | 0.0624 | 0.884 | 0.429 |
| MeshRipple | 0.0127 | 0.203 | 0.0673 | 0.852 | 0.239 |
| MeshSilksong | 0.0121 | 0.162 | 0.0602 | 0.859 | 0.236 |
| MeshFlow | 0.0161 | 0.197 | 0.0442 | 0.797 | 0.082 |
| TSSR | 0.0090 | 0.099 | 0.0513 | 0.917 | 0.536 |
| LATO.2 | 0.0113 | 0.111 | 0.0448 | 0.835 | 0.200 |
| **DisCoMesh** | **0.0077** | **0.048** | 0.0281 | **0.934** | **0.683** |

### Dense Meshes

| Method | CD $\ell_1$ ↓ | CD $\ell_2$ (×10³) ↓ | HD ↓ | \|NC\| ↑ | EF1 ↑ |
|--------|--------------|----------------------|-------|---------|--------|
| DeepMesh | 0.0143 | 0.221 | 0.0716 | 0.839 | 0.109 |
| FastMesh | 0.0207 | 0.424 | 0.0781 | 0.760 | 0.033 |
| MeshMosaic | 0.0125 | 0.170 | 0.0708 | 0.855 | 0.163 |
| MeshRipple | 0.0209 | 0.494 | 0.1054 | 0.752 | 0.034 |
| MeshSilksong | 0.0171 | 0.355 | 0.0873 | 0.838 | 0.078 |
| MeshFlow | 0.0195 | 0.266 | 0.0544 | 0.754 | 0.012 |
| TSSR | 0.0123 | 0.128 | 0.0604 | 0.895 | 0.111 |
| LATO.2 | 0.0126 | 0.113 | 0.0472 | 0.824 | 0.068 |
| **DisCoMesh** | **0.0100** | **0.079** | **0.0446** | **0.920** | **0.267** |

### 关键观察

- **CD $\ell_2$ 提升最显著**：Artist Meshes 上 0.048 vs 次优 TSSR 的 0.099（**~2× 改善**）；Dense Meshes 上 0.079 vs 次优 0.113
- **EF1（边折叠误差，越高越好）大幅领先**：0.683 vs 0.536（Artist）；0.267 vs 0.163（Dense）——说明**拓扑质量**提升明显，这正是"artist mesh"区别于普通几何的关键
- **连通分量数 $|NC|$ 最高**（0.934 / 0.920）——生成的网格**碎片更少**
- ⚠️ Artist Meshes 上 HD（0.0281）略逊于 MeshFlow（0.0442？—— 注：DisCoMesh 0.0281 实为**最优**），实际 DisCoMesh HD 最优

### 下游能力

- **选择性部件重生成**（只重生成部分部件、保留其余）
- 推理速度与现有方法**有竞争力**（competitive inference speed）
- 支持多种下游应用

---

## 局限性

论文未设独立 Limitations 节，可推断：

- **依赖部件分割**：方法的"部件集合"建模假设输入已有语义部件划分；端到端的"从图像到带部件网格"仍需外部部件感知模块
- **离散扩散**通常比连续扩散**推理步数多**，论文称速度"competitive"但未给出与连续方法的详细对比
- **Part canonicalization** 是关键假设——若部件形状超出训练分布，规范化可能失效
- 评测集规模未在摘要中量化
- 与 [[2026-12-29-Hybrid-Mesh-Gaussian-Radiance-Fields]] 的关系：两篇都在做"artist mesh"（纹理网格 + 语义部件），但路径相反——本篇生成，Hybrid 渲染

---

## 相关工作

- [[2026-12-22-BVHMesh-FaceFirst-Mesh-Generation-BVH]] — BVH 面优先网格生成（**同方向**）
- [[2026-12-25_From-Parts-to-Sim-Sim-Ready-3D-Assets]] — 部件到可仿真资产（**强相关：语义部件**）
- [[2026-12-29-Hybrid-Mesh-Gaussian-Radiance-Fields]] — 混合网格 + 高斯渲染（**互补：渲染侧**）
- [[2026-12-13-Dust-Small-Open-Models-Write-3D-Assets-as-Code]] — 3D 资产代码生成
- [[2026-12-21-MATE-CAD-Mechanical-Assembly-CAD-Generation-Benchmark]] — CAD 生成基准

---

## 实现建议

- **实现难度**: **高**（离散扩散 + 部件级集合建模 + 三路稀疏注意力 + 部件规范化）
- **预期性能**: Artist Meshes CD $\ell_2$ **0.048**（次优 0.099）；EF1 **0.683**（次优 0.536）
- **适用场景**:
  - ✅ 游戏/交互资产的**语义部件级**网格生成
  - ✅ 需要**局部重生成**（改一个部件，保留其余）的编辑流程
  - ✅ 对**拓扑质量**（EF1、连通分量）要求高的生产资产
  - ❌ 无部件标注的原始图像到网格
  - ❌ 需要实时生成（离散扩散步数多）
- **对墨鱼丸的落地建议**:
  1. **PASSA 的三路注意力分工**（全局摘要 / 内容自适应 top-k / 空间邻居）是可迁移的通用模式，尤其适合"部件级"或"对象集合"建模任务
  2. **"语义部件无顺序依赖 → 不要强行排序"** 这个判断值得推广——很多生成管线假设"主件先行"，但若数据不支持这个先验，强行排序会引入不必要的错误传播
  3. **Part canonicalization 让每个部件使用完整坐标词表**——这是一个很实用的工程技巧（避免部件因偏移而浪费词表分辨率）

---

## 一句话点评

**DisCoMesh 的核心贡献是"去掉一个不必要的假设"**：它指出语义部件之间没有顺序依赖，因而取消自回归生成顺序，改为集合式同时去噪。

这与本期 [[2026-12-29-Hybrid-Mesh-Gaussian-Radiance-Fields]] 形成有趣对照——那篇论文说"**不要在既有范式内调参，要问这个范式的根本假设是什么**"；本篇是同一哲学在生成侧的体现：**自回归生成顺序本身就是那个该被质疑的假设**。

结果也支持这个判断：CD $\ell_2$ 提升 ~2×、EF1（拓扑质量）大幅领先，说明"去掉错误假设"的收益往往大于"加更好的模块"。
