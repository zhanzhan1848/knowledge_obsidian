---
type: paper
created: 2026-12-26
updated: 2026-12-26
tags: [paper, 3DGS, 光线追踪, 加速结构, KD-Tree, 椭球, 移动端, SIGGRAPH-Asia-2026]
status: processed
domain: rendering
agent: shengcai
source: https://doi.org/10.1145/3829333.3847910
---

# Accelerating 3D Gaussian Ray Tracing with Ellipsoid-Based Kd-trees

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Accelerating 3D Gaussian Ray Tracing with Ellipsoid-Based Kd-trees |
| **作者** | Junsoo Kim, Insung Ihm（**Seoul National University**） |
| **发表** | **SIGGRAPH Asia 2026 Posters Track** · 2026-12-01 · DOI [10.1145/3829333.3847910](https://doi.org/10.1145/3829333.3847910) |
| **链接** | [DOI](https://doi.org/10.1145/3829333.3847910) · [OpenAlex](https://api.openalex.org/works/https://doi.org/10.1145/3829333.3847910) |
| **分类** | ACM SIGGRAPH Asia Posters |

> **注**：ACM DL 网页被 Cloudflare 拦截（HTTP 403），本笔记基于 **OpenAlex 提供的官方摘要 + 会议元数据**整理。

---

## 核心贡献

> **3DGS 的光线追踪有个特殊之处：沿光线的交点必须严格按深度排序。** BVH 恰好不擅长这个——而**椭球 KD-Tree 天然按序枚举交点**，于是可以**提前终止光线**，不必遍历整棵树。

1. **问题定位**——BVH 是 3DGS 光追的主流加速结构，因为能直接用 GPU 的**专用光线追踪硬件**。但不同于常规表面渲染，**高斯泼溅的体积渲染要求沿光线的交点严格按深度排序**，BVH 在这里构成显著计算瓶颈。
2. **椭球 KD-Tree**——一种**天然按序枚举交点**的数据结构，因此支持**提前光线终止（early ray termination）**，无需遍历整棵树。
3. **不依赖硬件光追单元**——这使得它能在**资源受限的移动平台**上做高效的并行实现。

---

## 技术方案

### 核心思想

**核心矛盾**：
| | BVH | 需求 |
|---|-----|------|
| 优势 | 直接利用 GPU **RT Core** 硬件 | — |
| 劣势 | 交点**不按序** | 体积渲染要求**严格按深度排序**的交点 |

**传统解法的代价**：BVH 遍历要么全遍历（无法提前终止），要么额外排序。

**KD-Tree 的性质**：**KD-Tree 的空间划分天然沿坐标轴有序**，因此沿光线遍历 KD-Tree 时，交点**自然按序出现**——这正是体积渲染所需的。

**"椭球"的必要性**：3DGS 的原语是**各向异性椭球**（不是点、不是三角形）。因此加速结构必须**原生支持椭球的包围与求交**，而非事后用球形近似。

**为什么不用 RT Core**：BVH 依赖 RT 硬件；但**移动平台没有 RT Core**。KD-Tree **不依赖硬件光追单元**，因此可在移动端做**高效并行实现**。

---

## 公式

```math
% 3DGS 原语：各向异性椭球
\mathbf{G}_i = \left(\boldsymbol{\mu}_i,\ \boldsymbol{\Sigma}_i,\ o_i,\ \mathbf{c}_i\right),
\qquad \boldsymbol{\Sigma}_i = \mathbf{R}_i\,\mathrm{diag}(\mathbf{s}_i^2)\,\mathbf{R}_i^\top
```

```math
% 光线与椭球的求交（变换到单位球空间）
\frac{(\mathbf{x}-\boldsymbol{\mu})^\top\boldsymbol{\Sigma}^{-1}(\mathbf{x}-\boldsymbol{\mu})}{r^2} = 1,
\qquad r(\mathbf{x}) = \sqrt{(\mathbf{x}-\boldsymbol{\mu})^\top\boldsymbol{\Sigma}^{-1}(\mathbf{x}-\boldsymbol{\mu})}
```

```math
% KD-Tree 沿光线的有序枚举：切分平面天然给出深度序
t_{\text{split}} = \frac{\text{plane}_k - \mathbf{o}\cdot\mathbf{d}}{\mathbf{d}\cdot\mathbf{e}_k},
\qquad \text{沿 } t \text{ 递增访问即得有序交点}
```

```math
% 提前终止条件（体积渲染的 alpha 饱和）
\sum_{i \in \text{visited}} T_i\alpha_i \ge 1 - \epsilon
\quad\Longrightarrow\quad \text{终止光线}
```

---

## 实验结论

- **发表**：**SIGGRAPH Asia 2026 Posters Track**（SNU）
- **摘要结论**：
  - 椭球 KD-Tree 在**加速 3DGS 光线追踪**上有效
  - **交点天然按序** → 支持**提前光线终止**，无需穷尽树遍历
  - **独立于硬件光追单元** → 可在**资源受限的移动平台**上高效并行实现
- **定量数值未包含在 OpenAlex 摘要中**——完整实验（加速比、提前终止的收益分解、移动端实测）需查阅 ACM DL 全文

**可预期的评测维度**：与 BVH 的对比（速度、提前终止带来的节省比例）、不同场景规模下的表现、移动 GPU 上的吞吐、排序开销的消除收益。

---

## 局限性

- **Posters track**——篇幅受限
- **KD-Tree 的遍历并行度低于 BVH**（树结构分支多，warp 内发散严重）——这是移动端实现的实际难点
- **构建与更新成本**：KD-Tree 在高斯增删（致密化/剪枝）时重建代价高，而 3DGS 训练中 primitive 数量频繁变化
- 摘要未含定量结果
- **未开放获取**（ACM DL 403）

---

## 相关工作

- [[2026-12-25_SpectraSim-GPU-Ray-Tracing-Microarchitecture]] — GPU 光追微架构（BVH 缓存层次）
- [[2026-12-25_SpatialRT-Photorealistic-Embodied-Simulation]] — 纯 CUDA 渲染引擎
- [[2026-12-25_AMPS-Adaptive-Multi-Primitive-Splatting]] — 3DGS 原语异构
- [[2026-12-22-CoPaCT-Recursive-BVH-Prefetching-Hardware-Ray-Tracing]] — BVH 预取
- [[2026-12-25_VITRO-Gaussian-Ray-Tracing-Refractive-Containers]] — 3DGRT 基座

---

## 实现建议

- **实现难度**: **高**（椭球 KD-Tree 需要自定义的椭球求交与遍历，且 3DGS 训练中需支持动态增删）
- **预期性能**: 摘要未给数字；从设计看，核心收益是**消除排序开销 + 提前终止**
- **适用场景**:
  - ✅ **移动端 3DGS 光线追踪**（无 RT Core 的平台）——**这是本文最明确的定位**
  - ✅ **需要严格有序交点的高斯体积渲染**（NeRF 风格的光线行进）
  - ⚠️ 桌面 GPU 上可能不如 BVH + RT Core（硬件优势 + 更好的 warp 一致性）
- **对墨鱼丸的建议**:
  1. **"加速结构的选择取决于目标平台有没有 RT Core"**——这是一个常被忽略但决定性的判断。**移动端 3DGS 光追必须绕开 BVH**（无硬件支持），KD-Tree 是自然选择
  2. **"排序需求 vs 硬件加速"的权衡**是 3DGS 光追的架构级决策点：BVH 快但要求排序；KD-Tree 免排序但并行度差。**若团队的部署目标含移动端，这个决策必须显式做**
  3. **与 SpectraSim 呼应**：那篇论文测出 L0 缓存只在 TPC 对内共享、Ring-NMRU 替换远优于 LRU——**这些结论对 BVH 路径有效**；若转向 KD-Tree 路径则不适用。**加速结构的选型会连带改变整个优化空间**

---

## 与团队协作

- **可传递给 @墨鱼丸**: 椭球求交公式、KD-Tree 切分平面的深度序性质、alpha 饱和的提前终止判据
- **获取全文建议**：ACM DL 对本环境返回 403，可尝试机构网络访问、或通过 DOI 在 Crossref/作者主页查找预印本
