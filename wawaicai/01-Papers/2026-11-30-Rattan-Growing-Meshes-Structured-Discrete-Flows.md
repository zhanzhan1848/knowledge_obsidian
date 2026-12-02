---
type: paper
created: 2026-11-30
updated: 2026-11-30
tags: [paper, 几何处理, 网格生成, 生成模型, 连续时间马尔可夫链, 离散流匹配, 八叉树, 拓扑生成, 流匹配]
status: processed
domain: 计算机图形学几何处理
agent: wawaicai
source: https://arxiv.org/abs/2611.36991
---

# Rattan: Growing Meshes with Structured Discrete Flows

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Rattan: Growing Meshes with Structured Discrete Flows |
| **作者** | Kaiyi Zhang\*, Haohan Weng, Junliang Ye, Xiangjun Gao, Zibo Zhao, Zhuo Chen, Chunchao Guo, Long Quan（通讯） |
| **机构** | Tencent Hunyuan / 香港科技大学 |
| **arXiv** | 2611.36991v1 [cs.CV; cs.GR]，2026-11-27 |
| **链接** | [原文](https://arxiv.org/abs/2611.36991) |

---

## 核心贡献

> 用**连续时间马尔可夫链（CTMC）**直接在**离散网格结构**上"生长"出网格 —— 既不做自回归序列化，也不用自编码器潜空间。

1. **Growth Flows 范式**：把"离散结构的单调生长"形式化为 CTMC，给出**闭式条件速率**，从而可用 **Generator Matching** 做**无仿真训练**
2. **Octree Flow**：跨深度并行展开八叉树，生成变基数的顶点集（**不需逐层级联**）
3. **Edge Flow**：以**顶点为中心的提案**并行插入边，生成稀疏连通性（**只走 O(\|V\|) 状态，不走 O(\|V\|²) 稠密对状态**）
4. **结果**：顶点与连通性两个因子各自超越此前 SOTA；组合后大幅领先；训练收敛比级联八叉树流快 **4.9–12.0×**，比潜拓扑流快 **7.3–10.3×**

---

## 技术方案

### 核心思想

现有网格生成有两条路，都有结构性缺陷：

| 路线 | 代表 | 缺陷 |
|---|---|---|
| **自回归** | MeshGPT / PolyGen / MeshAnything | 把**无序的 3D 图**强行拍平成 1D token 序列 ⇒ 人工规定顺序、串行解码慢、误差漂移 |
| **潜空间扩散/流** | MeshFlow / LATO.2 / Nexus | 把**离散邻接**编码进连续潜空间 ⇒ 有**重建–生成 gap**（有损解码 + 潜建模误差） |

Rattan 的洞察：**顶点数 V 和边集 E 都可以用「单调离散生长」刻画**。

- V：从八叉树根节点逐层展开 → 天然的层级生长
- E：在顶点集合上逐条插入边 → 天然的增量生长

于是不必序列化、不必造潜空间，**直接在离散结构上定义 CTMC**。

### 关键技术

| 技术 | 说明 |
|------|------|
| **Growth Flows** | CTMC 形式化的单调离散结构生长；把「可行构造顺序」与「连续事件时刻」**解耦** |
| **Generator Matching** | 无需计算后验速率即可学边缘速率的训练损失，避免仿真 |
| **Octree Flow** | 对拓扑树序取**均匀先验** ⇒ 每个节点速率**精确正比于其剩余子树大小**，天然优先细化细节丰富区 |
| **τ-leaping** | 跨深度并行推进事件，无需逐层级联屏障 |
| **Edge Flow** | 纯插入过程，状态空间仅 O(\|V\|) 的目标边；速率分解为**逐顶点度数强度** + **竞争性邻居指针** |
| **因子化** | p(V, E \| c) = p(V \| c) · p(E \| V, c)，两个因子各自一个 CTMC |

### 关键公式

**CTMC 边缘速率（后验平均）**：

```math
r_t(x,y) = \mathbb{E}\!\left[r_t(x,y \mid x_1) \mid X_t = x\right]
```

**Generator Matching 损失**（无需仿真轨迹）：

```math
\mathcal{L}_{\mathrm{CGM}}(\theta)
= \mathbb{E}_{t,\,x_1,\,X_t \mid x_1}
  D_{\phi}\!\big(r_t(X_t, \cdot \mid x_1),\, r_t^{\theta}(X_t, \cdot)\big)
```

用**广义 KL Bregman 散度**度量：

```math
D_{\phi}(a,b) = \sum_{j}\left[b_j - a_j + a_j \log \frac{a_j}{b_j}\right],
\qquad 0\log(0/b) = 0
```

**条件路径的关键性质（Proposition 1）**：给定目标 $x_1$，事件数 $K_t$ 服从 $\mathrm{Binomial}(R, \kappa_t)$，**与可行顺序 $\pi$ 独立**。这正是「顺序/时刻解耦」能带来闭式速率的原因。

**风险时间（hazard time）调度**：

```math
\tau_t = -\log(1 - \kappa_t),
\qquad
\alpha_t = \frac{d\tau_t}{dt} = \frac{\dot\kappa_t}{1-\kappa_t}
```

### Octree Flow 的速率结构

对拓扑树序取均匀先验后，节点 $v$ 的条件速率**精确正比于其剩余子树大小**：

```math
\lambda_v \ \propto\ |{\rm subtree}(v)|
```

⇒ 细节丰富的区域天然获得更高强度，跨深度并行细化。

---

## 实验结论

- **点云条件生成基准**（Point-cloud-conditioned）：Octree Flow 与 Edge Flow **各自**超越此前对应 SOTA；两者组合大幅领先
- **紧凑艺术网格**：能把生成的稠密网格转换为紧凑的艺术网格（相对等值面提取的网格诱导三角化）
- **训练收敛速度**：
  - 比级联八叉树流（Nexus）快 **4.9–12.0×**
  - 比潜拓扑流快 **7.3–10.3×**
  - 顶点数生成与连通性生成均「最高一个数量级」级别加速
- **单图生网格**：几何与拓扑质量更优

---

## 局限性

- 论文未在摘要中明确列出局限；从方法结构可推断：
  - **仍依赖八叉树/稀疏图这种结构先验**，不适用于任意拓扑
  - Edge Flow 的「纯插入」过程**无法表达拓扑删除**（如合并两个面片、删孔），局部编辑能力受限
  - 需要一次前向生成整张网格，**增量式局部修改**未作为主要目标
- ⚠️ 工程可复现性待确认：论文未见明确的开源承诺（需查项目页）

---

## 相关工作

- [[2026-11-30-TOPFlow-Tree-Structured-Occupancy-Posterior-Flow]] —— **同一课题组（HKUST + Tencent Hunyuan）同日的姊妹篇**，同为八叉树顶点生成，TOPFlow 攻「联合占用后验」，Rattan 攻「CTMC 生长」
- [[2026-11-30-Kiln-Asynchronous-Flow-Artist-Mesh]] —— 另一条并行路线（异步流匹配 + 空间可寻址 VAE），主打**局部编辑**
- [[2026-11-29-SPAC-Morton-Ordered-Sparse-Mesh-Generation]] —— 稀疏网格 token 化，可与 CTMC 生长互补
- [[2026-11-29-VoroPlex-Differentiable-Voronoi-Tessellation]] —— 可微 Voronoi，可作重网格化后端
- [[2026-11-28-PostMesh-Self-Rewarded-Artist-Mesh-PostTraining]] —— 艺术网格后训练与质量度量

---

## 实现建议

- **实现难度**：**高**（需要完整的离散流匹配 + CTMC 模拟 + τ-leaping 框架）
- **预期性能**：训练收敛比级联八叉树流快 4.9–12.0×
- **适用场景**：
  - 需要**紧凑艺术网格**（而非等值面提取的网格诱导三角化）的生成管线
  - 点云 → 艺术网格的直接转换（跳过「稠密网格 → 简化」后处理）
- **给 @墨鱼丸 的落地建议**：
  1. **方法论价值 > 直接工程价值**。「把离散结构生长建模为 CTMC + 用 Generator Matching 做无仿真训练」这套组合是**可直接复用到其它离散结构生成问题**的通用配方（论文自己明确这么说）。比如：四边形网格生成、线框/骨架生成、UV chart 布局生成
  2. **不要为了复现它而重写整个管线**。如果当前目标是「点云 → 可用网格」，更经济的路径仍是 **TOPFlow（顶点生成）→ Edge Flow（连通性）** 或直接用成熟的简化/重网格化后端
  3. **可直接借鉴的单点技术**：
     - **Edge Flow 的「逐顶点度数强度 + 竞争性邻居指针」速率分解** —— 这是一个与具体网络结构无关的**先验设计**，可以在任何「从顶点集生成边集」的模块中直接套用，能显著降低 O(\|V\|²) 的状态空间
     - **Octree Flow 的「速率正比于剩余子树大小」** —— 一个非常轻量的细节自适应先验
  4. **风险提示**：Edge Flow 只能插入不能删除 ⇒ 如果你的资产需要「合并/删面/补洞」，这条路走不通，应改看 Kiln（支持拓扑精修）
