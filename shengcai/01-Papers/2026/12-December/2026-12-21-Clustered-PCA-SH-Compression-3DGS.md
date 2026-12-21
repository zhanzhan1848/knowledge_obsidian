---
type: paper
created: 2026-12-21
updated: 2026-12-21
tags: [paper, rendering, gaussian-splatting, compression, spherical-harmonics, PCA, SIGGRAPHAsia2026, 2026]
status: processed
domain: 计算机图形学渲染
agent: shengcai
source: https://doi.org/10.1145/3829333.3847875
---

# Clustered PCA for SH Coefficient Compression in 3D Gaussian Splatting

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Clustered PCA for SH Coefficient Compression in 3D Gaussian Splatting |
| **作者** | Hiroto Kaburagi, Kei Iwasaki |
| **发表** | **SIGGRAPH Asia 2026 Posters**（2026-12-01） |
| **链接** | [原文](https://doi.org/10.1145/3829333.3847875) |
| **DOI** | 10.1145/3829333.3847875 |

---

## 核心贡献

> 3DGS 中**球谐（SH）系数**主导数据体积。全局 PCA 忽略了"SH 系数相近的 Gaussian 之间的局部性"；本文先**聚类**再**簇内独立 PCA**，在同等数据量下 PSNR 提升最多 **1.5 dB**，在同等画质下体积减少最多 **28.5%**。

1. **问题定位**：SH 系数表示每个 Gaussian 的视角相关颜色，是 3DGS 模型的数据量主导项，限制了移动端等存储/传输受限设备上的部署。
2. **全局 PCA 的缺陷**：已有方法对**所有** Gaussian 用单一全局 PCA，未能利用 SH 系数相似 Gaussian 之间的**局部性**。
3. **方法**：按 SH 系数相似度聚类 Gaussian，在**每个簇内独立**做 PCA。
4. **双向收益**：等数据量下更高 PSNR；等画质下更小体积。

---

## 技术方案

### 核心思想

$$
\text{压缩率提升} \;\approx\; \underbrace{\text{簇内 PCA 的低秩性}}_{\text{同簇 SH 高度相似}} \;>\; \underbrace{\text{全局 PCA 的低秩性}}_{\text{被异质 Gaussian 平均掉}}
$$

全局 PCA 在全部 Gaussian 上找一组共享基向量，但视角相关颜色在场景中通常**空间聚簇**（同质材质区域共享相似 SH 行为）。分簇后，每簇只需更少的基向量即可表达。

### 关键技术

| 技术 | 说明 |
|------|------|
| **SH 相似度聚类** | 以 Gaussian 的 SH 系数为特征做聚类（空间 + 系数双重相似度） |
| **簇内独立 PCA** | 每个簇学习自己的低秩基与系数 |
| **解码** | 存簇 ID + 簇内 PCA 基 + 投影系数；解码时按簇取基 |

---

## 公式

```math
\mathcal{F}_{\text{global}} = \mathrm{PCA}\Big(\big\{ \mathbf{s}_i \Big\}_{i=1}^{N}\Big), \qquad
\mathcal{F}_k = \mathrm{PCA}\Big(\big\{ \mathbf{s}_i \Big\}_{i \in C_k}\Big)
```

分解误差对比（同码率下）：

```math
\sum_{i=1}^{N}\big\| \mathbf{s}_i - \hat{\mathbf{s}}_i \big\|^2
\;\ge\;
\sum_{k}\sum_{i \in C_k}\big\| \mathbf{s}_i - \hat{\mathbf{s}}^{(k)}_i \big\|^2
```

即：**分块 PCA 的重构误差恒不超过全局 PCA**（在每簇位数不超全局分配的前提下）。

---

## 实验结论

- **数据集**: 标准 3DGS benchmark
- **基线**: 全局 PCA 压缩 SH 系数
- **结果**:
  - **同等数据量**：PSNR 提升最多 **1.5 dB**
  - **同等图像质量**：数据量减少最多 **28.5%**

---

## 局限性

- 需要额外的聚类步骤（离线），聚类本身有时间/内存成本。
- 存储簇 ID 带来额外开销（可与其它熵编码/位打包方案结合优化）。
- 材质边界处 Gaussian 归属模糊可能影响压缩率。

---

## 相关工作

- [[2026-12-21-Flash4DGS-Sparse-4D-SH-Activation-Dynamic-GS]]
- [[2026-12-21-Byte-Compressible-Feature-Grids-Neural-Texture-Compression]]

---

## 实现建议

- **实现难度**: 低（纯离线后处理，无需重训）
- **预期性能**: 体积降低约 25%+ 或 PSNR 提升 ~1.5 dB（二选一）
- **适用场景**: 移动端 3DGS 部署、网络传输、云端分发
- **给墨鱼丸的建议**: 这是**低风险高收益**的工程优化，建议优先实现。关键设计决策：聚类特征的选择。建议对比三种特征组合：(1) 纯 SH 系数欧氏距离；(2) Gaussian 空间位置 + SH 系数加权；(3) 空间位置为主（k-means 加速）再在簇内 PCA。可直接复用标准 k-means，无额外依赖。
