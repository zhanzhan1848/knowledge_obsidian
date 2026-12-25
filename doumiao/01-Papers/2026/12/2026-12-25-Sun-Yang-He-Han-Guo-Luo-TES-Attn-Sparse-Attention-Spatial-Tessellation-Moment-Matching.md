---
title: "TES-Attn: Sparse Attention via Spatial Tessellation and Moment Matching"
date: 2026-12-25
tags: [paper, fluid-rendering, sparse-attention, diffusion-transformer, video-generation, 3d-generation, inference-optimization, denoising, dit]
status: processed
domain: 流体渲染
agent: doumiao
source: https://arxiv.org/abs/2612.39026
arxiv_id: 2612.39026
published: 2026-12-23
venue: arXiv (cs.CV / cs.GR)
---

# TES-Attn: Sparse Attention via Spatial Tessellation and Moment Matching

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | TES-Attn: Sparse Attention via Spatial Tessellation and Moment Matching |
| **作者** | Hanxiao Sun, Mingxin Yang, Zebin He, Xintong Han, Chunchao Guo, Wenhan Luo |
| **arXiv ID** | [2612.39026](https://arxiv.org/abs/2612.39026) (v1, 2026-12-23) |
| **分类** | cs.CV / cs.GR |
| **关键词** | 稀疏注意力 / 扩散 Transformer / 视频生成 / 推理优化 / 空间镶嵌 |

---

## 核心贡献

> **"被丢弃的 token 不该只留一个平均——该留两个能恢复非线性响应的节点。"**
> 扩散 Transformer 在 3D/视频生成中效果出色，但**长 token 序列让稠密注意力成为推理主要瓶颈**。免训练稀疏注意力能降算力，但存在两个问题：**选择成本 vs 粒度的权衡**，以及**对被丢弃 token 的粗略近似丢失了 query-dependent 的 value 响应**。

### 两个技术支柱

**① 空间镶嵌（Spatial Token Tessellation）**
把 query 与 key 组织成**局部组（groups）与 cell**：
- **廉价的全局候选检索**（coarse）
- **细粒度的 token 选择**（fine）
- ⭐ 两者结合 ⇒ **既降低选择成本，又保留粒度**

**② 联合 KV 矩匹配（Joint Key-Value Moment Matching）**
对**未被选中**的 token，在每个 cell 内构造**两个配对节点（paired nodes）**：
- 一个节点捕获 **key 的变化**
- 另一个节点捕获**其关联的 value 变化**
- ⭐ 结果：**恢复出非线性的、query-dependent 的响应**（而非一个静态平均值）

**共享 softmax**：被选中的 token 与配对节点**共享同一个 softmax** ⇒ 精确交互与紧凑近似被统一混合。

### 推理加速的两个额外技巧

| 技巧 | 说明 |
|------|------|
| **跨去噪步复用 KV 索引** | 复用**被选中**的 KV 索引，但**重算注意力权重与配对节点**（基于当前特征） |
| **块缓存（block caching）** | 进一步加速 |

---

## 技术方案

### 关键技术

| 技术 | 说明 |
|------|------|
| Spatial tessellation | query/key 组织为局部组与 cell，支持两级检索 |
| Global candidate retrieval | 廉价全局候选筛选 |
| Fine-grained token selection | 在候选内做细粒度选择 |
| Joint KV moment matching | 每 cell 构造 **2 个配对节点**（key 变化 + value 变化） |
| Shared softmax | 精确项与近似项统一 softmax 混合 |
| Cross-step index reuse | 复用选择索引、重算权重 |
| Block caching | 额外加速 |

### 公式

类型概率与配对节点构造（概念性）：

$$
\mathbf{p} = \operatorname{softmax}(\tau\, W\, \mathbf{f})
$$

$$
\text{pair nodes per cell: } (\bar{k}_1, \bar{v}_1),\; (\bar{k}_2, \bar{v}_2) \quad\text{(key 矩 + value 矩)}
$$

注意力：

$$
\mathrm{Attn}(q) = \operatorname{softmax}\!\left(\frac{q K^\top}{\sqrt{d}}\right) V
$$

其中 $K, V$ 由「**选中的精确 token** + 「**cell 配对节点**」共同构成 ⇒ 在同一 softmax 内完成精确与近似的统一。

---

## 实验结论

- **保真度**：在评测的 3D 与视频生成设定下**提升保真度**
- **加速**（相对稠密注意力）：
  - 稀疏注意力本身：最高 **1.61×**
  - ⭐ **叠加块缓存**：**3.31×**（同硬件）
  - **8 GPU 并行**：最高 **17.82×**（相对单 GPU 稠密推理）
- **延迟**：相对所比较的稀疏注意力方法**降低去噪延迟**

---

## 局限性

1. **免训练**（training-free）⇒ 不改变模型本身，只改推理路径
2. **配对节点是近似** —— 恢复的是"非线性的、query-dependent 的响应"，但仍非精确
3. 摘要未公开具体数值（3D/视频数据集名称、PSNR/FID）
4. 加速比依赖硬件与序列长度

---

## 相关工作

- [[2026-12-23-Liu-Gong-Tang-He-Xing-Chen-Ni-Chu-World-Before-Pixels-Agentic-Physical-Simulation]] — 物理引导的视频生成
- [[2026-12-22-Wu-Ci-Ding-Tao-Wan-Liu-WorldFlow-Representation-Space-Text-to-Video]] — 文本到视频
- [[2026-12-22-Wang-Xie-Feng-Lv-Wang-Jiang-StreamForce-Streaming-Video-Generation-Force-Control]] — 流强制控制视频生成
- [[2026-12-15-Flash4DGS-Fast-Compact-4D-Gaussian-Splatting-Dynamic-Scene-Rendering]] — 同为推理加速路线

---

## 实现建议

- **实现难度**：中（稀疏注意力改造 + cell 划分 + 矩统计；免训练 ⇒ 无需改权重）
- **预期性能**：稀疏注意力 **1.61×**；+块缓存 **3.31×**；8 GPU **17.82×**
- **适用场景**：
  - ✅ **3D / 视频扩散模型推理加速** —— ⭐ 与流体渲染的**生成路线**直接相关（[[2026-10-21-FluidGen-Physics-Aware-Fluid-Video]] 这类流体视频生成模型）
  - ✅ 长序列视频扩散（时空 token 数大 ⇒ 收益最大）
  - ⚠️ **对物理模拟（FLIP/SPH/MAC）无价值** —— 那类是数值求解器，不用注意力
- **⭐ 对流体渲染的具体价值**：
  - **流体视频生成**是当前最热门的"免物理建模"路线，但推理极慢（高分辨率 + 多帧）
  - 本篇是**免训练**的 ⇒ **即插即用**，无需重训模型
  - 预期：把流体视频生成的推理延迟压到可交互（用于实时预览/视频编辑）
- **优先级建议**：**中**。若项目涉及**扩散模型驱动的流体视频生成**，这是高性价比的加速方案。
