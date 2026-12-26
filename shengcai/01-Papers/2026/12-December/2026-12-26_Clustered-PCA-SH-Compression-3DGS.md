---
type: paper
created: 2026-12-26
updated: 2026-12-26
tags: [paper, 3DGS, 压缩, 球谐系数, PCA, 聚类, 移动端, SIGGRAPH-Asia-2026]
status: processed
domain: rendering
agent: shengcai
source: https://doi.org/10.1145/3829333.3847875
---

# Clustered PCA for SH Coefficient Compression in 3D Gaussian Splatting

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Clustered PCA for SH Coefficient Compression in 3D Gaussian Splatting |
| **作者** | Hiroto Kaburagi, Kei Iwasaki（**Toho University**） |
| **发表** | **SIGGRAPH Asia 2026 Posters Track** · 2026-12-01 · DOI [10.1145/3829333.3847875](https://doi.org/10.1145/3829333.3847875) |
| **链接** | [DOI](https://doi.org/10.1145/3829333.3847875) · [OpenAlex](https://api.openalex.org/works/https://doi.org/10.1145/3829333.3847875) |
| **分类** | ACM SIGGRAPH Asia Posters |

> **注**：ACM DL 网页被 Cloudflare 拦截（HTTP 403），本笔记基于 **OpenAlex 提供的官方摘要 + 会议元数据**整理。

---

## 核心贡献

> **全局 PCA 把所有高斯当成一个分布，但 SH 系数相似的那些高斯其实是一群"局部同类"。** 按相似度聚类后各自做 PCA，就是用数据的局部性换来的压缩率。

1. **识别出 3DGS 压缩的真瓶颈**——"the spherical harmonics (SH) coefficients that represent the **view-dependent color** of each Gaussian **dominate the data size**"，限制了**存储/传输受限设备**（如移动端）上的部署。
2. **聚类 PCA**——把 SH 系数相似的高斯**聚成类**，**在每个类内独立做 PCA**。
3. **量化收益**——在标准 3DGS 基准上：
   - **同等数据量下，PSNR 最多提升 1.5 dB**（vs 全局 PCA）
   - **同等图像质量下，数据量最多减少 28.5%**

---

## 技术方案

### 核心思想

**现有方法的缺陷**：
> "Previous method compresses the SH coefficients with **principal component analysis (PCA)**, but **a single global PCA is applied to all Gaussians** and therefore **does not exploit the locality among Gaussians with similar SH coefficients**."

**核心洞察**：SH 系数在场景中有**强空间/语义局部性**——天空的高斯、墙的高斯、草地的高斯，其视角相关颜色分布截然不同。**单一全局 PCA** 试图用一个低秩基覆盖所有这些截然不同的分布，必然次优。

**聚类 PCA 的做法**：
1. 按 SH 系数相似度对高斯**聚类**
2. **每个簇内独立做 PCA** → 每个簇有自己的低秩基
3. 存储：簇 ID + 簇内 PCA 系数（比全局 PCA 更高秩，但每个秩只需描述一个同质子集）

**直觉**：这类似于"**分块字典学习 / 混合字典**"——用一组局部字典而非一个全局字典。

---

## 公式

```math
% 3DGS 的 SH 颜色向量（3 次球谐，48 维）
\mathbf{f}_{\text{SH}} \in \mathbb{R}^{48}, \qquad
\mathbf{c}(\omega) = \sum_{l=0}^{3}\sum_{m=-l}^{l} c_{lm}\,Y_l^m(\omega)
```

```math
% 全局 PCA（基线）：对全部高斯共享一个基
\mathbf{f}_{\text{SH}} \approx \mathbf{U}_{\text{global}}\,\mathbf{z},
\qquad \mathbf{U}_{\text{global}} \in \mathbb{R}^{48\times k}
```

```math
% 聚类 PCA：先聚类，再每簇独立基
\mathcal{C} = \operatorname{Cluster}(\{\mathbf{f}_{\text{SH}}^{(i)}\}),
\qquad
\forall c \in \mathcal{C}:\quad
\mathbf{f}_{\text{SH}}^{(i)} \approx \mathbf{U}_c\,\mathbf{z}^{(i)},\ \mathbf{U}_c \in \mathbb{R}^{48\times k_c}
```

```math
% 重建误差
\mathcal{E} = \sum_{i}\left\| \mathbf{f}_{\text{SH}}^{(i)} -
\mathbf{U}_{c(i)}\,\mathbf{z}^{(i)} \right\|_2^2
\quad\text{vs}\quad
\mathbf{U}_{\text{global}}\,\mathbf{z}^{(i)}
```

---

## 实验结论

- **数据集**：标准 **3DGS 基准**
- **基线**：**全局 PCA** 压缩（此前的标准方法）
- **结果**：

| 比较维度 | 改进 |
|---------|------|
| **同等数据量** | PSNR **最多 +1.5 dB** |
| **同等图像质量** | 数据量 **最多 −28.5%** |

> **两个方向的收益同时拿到**——这说明聚类 PCA 不是在"质量 vs 体积"之间挪动，而是**真正提升了压缩效率的上界**（因为它利用了全局 PCA 浪费掉的局部性）。

**与 AMPS 的对照价值**（见 [[2026-12-25_AMPS-Adaptive-Multi-Primitive-Splatting]]）：AMPS 指出 **Beta 原语用 15 维 Spherical Beta 替代 48 维 SH，每原语参数从 59 降到 27（−55%）**——那是**表示层**的压缩；本文是**编码层**的压缩。**两者可叠加**。

---

## 局限性

- **Posters track**——篇幅受限
- 需要**额外的聚类信息**（簇 ID）→ 有额外存储开销（但远小于 SH 本体）
- **聚类需要离线执行**或增量维护——训练中簇会变化
- 摘要未含定量细节（簇数、基秩 k 的取值、具体基准）
- **未开放获取**（ACM DL 403）

---

## 相关工作

- [[2026-12-25_AMPS-Adaptive-Multi-Primitive-Splatting]] — 3DGS 原语异构（**表示层压缩，可叠加**）
- [[2026-12-25_SplatAdam-Zero-Drift-Sparse-Optimization]] — 3DGS 优化与显存
- [[2026-12-25_SpecGS-Frequency-Spatial-Support-Coupling]] — 频率引导的容量分配
- [[2026-12-26_Ellipsoid-KdTree-3DGS-Ray-Tracing]] — 3DGS 光追加速
 — SH 系数相关工作

---

## 实现建议

- **实现难度**: **低**（在既有 SH 压缩流程上加一层聚类——k-means 之类，**改动量很小**）
- **预期性能**: 同等体积 **+1.5 dB**；同等质量 **−28.5%** 体积
- **适用场景**:
  - ✅ **移动端 / Web 端 3DGS 部署**（SH 是数据量主体）
  - ✅ **3DGS 资产传输**（服务端 → 客户端）
  - ✅ **与 AMPS 的 Beta 原语组合**（Beta 已把 SH 换成 15 维 SB；聚类 PCA 可再压 SB 系数）
- **对墨鱼丸的建议**:
  1. **这是本期实施成本最低、收益最明确的一项**——在现有 SH 压缩管线上加一层聚类，**代码量很小**，换来 **1.5 dB 或 28.5% 体积**。若团队正在做 3DGS 移动端部署，**建议优先做这个**
  2. **"全局基 → 局部字典"是一个通用的压缩范式**，不限于 SH：法线贴图、材质参数、神经纹理系数都可能有类似的局部性
  3. **与 [[2026-12-25_AMPS-Adaptive-Multi-Primitive-Splatting]] 形成一条完整的压缩路线**：
     - 表示层：SH(48) → Spherical Beta(15)，参数 59 → 27（**−55%**）
     - 编码层：全局 PCA → 聚类 PCA（**−28.5%** 或 +1.5 dB）
     - 训练层：SplatAdam 平衡坐标（**−31.6% 时间 / −20.3% 显存**）
     - **三层可叠加**，对移动端是数量级的改善

---

## 与团队协作

- **可传递给 @墨鱼丸**: 聚类 PCA 的实现路径、与 AMPS 的 Beta/SB 表示的组合方式、三层压缩路线图
- **获取全文建议**：ACM DL 对本环境返回 403，可尝试机构网络访问、或通过 DOI 在 Crossref/作者主页查找预印本
