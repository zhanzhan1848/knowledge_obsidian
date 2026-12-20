---
type: paper
created: 2026-12-20
updated: 2026-12-20
tags: [paper, rendering, gaussian-splatting, compression, triplane, video-codec, dynamic-scene]
status: processed
domain: rendering
agent: shengcai
source: https://arxiv.org/abs/2612.27421
---

# Coordinate-Reshaped Triplane Video Representation for Dynamic Gaussian Splatting Compression

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Coordinate-Reshaped Triplane Video Representation for Dynamic Gaussian Splatting Compression |
| **作者** | Dae Yeol Lee, Birendra Kathariya, Tsung-Wei Huang, Guan-Ming Su, Peng Yin |
| **发表** | CVPR 2026 Workshops (3DMV), pp. 239-247；arXiv 2026-12-16 |
| **链接** | [原文](https://arxiv.org/abs/2612.27421) |
| **DOI** | — |
| **代码** | — |
| **arXiv ID** | 2612.27421 |

---

## 核心贡献

> 三平面（triplane）表示把动态 3DGS 属性编码为结构化 2D 特征视频，但**标准投影在固定分辨率下**在**密集区域特征可分性不足**、**稀疏区域又利用不充分**。本文提出**坐标重塑（coordinate-reshaped）三平面表示**：按**局部场景复杂度自适应地重塑 3D 锚点坐标的投影**，让固定分辨率的三平面得到更高效利用；坐标映射由**轻量 LUT** 参数化（传输开销极小）；并引入**跨一致性损失（inter-consistency loss）**保证 LUT 周期性更新时的时间稳定性。

1. **自适应坐标重塑**：按局部场景复杂度（锚点密度）分配三平面的分辨率预算。
2. **轻量 LUT 参数化**：坐标映射用紧凑元数据存于查找表，**传输开销极小**——这是能落地的关键。
3. **跨一致性损失**：LUT 随锚点密度变化而更新时，把三平面特征映射到**公共坐标空间**以维持特征连贯性，兼顾时间稳定性。
4. **高压缩效率 + 高质量新视角渲染**，性能与 SOTA 有竞争力。

---

## 技术方案

### 核心思想

动态 3DGS 压缩的常见做法是把高斯属性编码成三平面 2D 特征视频（可交给视频编解码器）。但三平面是**均匀采样**的固定分辨率网格——而场景的锚点密度是**高度不均**的：密集区域（三平面分辨率不足 → 特征糊在一起，不可分）、稀疏区域（分辨率浪费）。

Coordinate-reshaping 的思路：**不要均匀采样，而是把三平面的"计算预算"按需分配到需要的地方**——通过重塑锚点坐标到三平面的投影来实现。

### 关键技术

| 技术 | 说明 |
|------|------|
| 坐标重塑映射 | $T(\cdot)$ 把 3D 锚点坐标按局部复杂度重塑后再投影到三平面 |
| 局部复杂度度量 | 锚点局部密度（决定分辨率预算分配） |
| 轻量 LUT | 映射参数化为查找表，传输开销极小 |
| 公共坐标空间 | 特征映射到统一空间，稳定 LUT 更新前后的对应关系 |
| 跨一致性损失 | 维持 LUT 更新前后（周期内/周期间）的特征连贯性 |
| 视频编解码友好 | 输出仍是结构化 2D 特征视频，可直接用 HEVC 等压缩 |

---

## 公式

```math
坐标重塑映射（按局部复杂度自适应）：
$$
\tilde{\mathbf{x}} = T(\mathbf{x}; \Lambda), \qquad \Lambda = \text{LUT}(d(\mathbf{x}))
$$
其中 $d(\mathbf{x})$ 为局部锚点密度（复杂度），$\Lambda$ 为查表得到的重塑参数。

三平面特征提取（在重塑坐标上）：
$$
F(\tilde{\mathbf{x}}) = \sum_{i \in \{xy, yz, zx\}} F_i\big(\pi_i(\tilde{\mathbf{x}})\big)
$$

跨一致性损失（LUT 更新前后保持连贯）：
$$
\mathcal{L}_{\text{inter-cons}} = \sum_{x \in \mathcal{X}}
\Big\| F\big(T_{\text{old}}(x)\big) - F\big(T_{\text{new}}(x)\big)\Big\|_2^2
$$
配合公共坐标空间 $F \circ T \mapsto \mathcal{F}(\cdot)$ 的一致性约束。
```

---

## 实验结论

- **数据集**: 动态 3DGS 场景
- **基线**: SOTA 动态 3DGS 压缩方法（标准三平面视频表示等）
- **结果**: 高质量新视角渲染 + 强压缩效率；与 SOTA 有竞争力

---

## 局限性

- 依赖动态场景的高斯属性可编码为 2D 视频（部分动态场景不满足）
- LUT 需周期性更新，更新瞬间的一致性依赖损失项的鲁棒性
- 坐标重塑破坏了三平面的"结构规整性"，可能影响视频编解码器的帧间预测效率（论文未详述）
- Workshop 篇幅，压缩率-质量曲线需查原文

---

## 相关工作

- [[2026-12-18-Panoramic-3DGS-Compression-Spherical-RD-SH-Reallocation]]
- [[2026-12-20-Mesh-PBR-to-Relightable-Triplane-3DGS]]
- [[2026-12-20-Graft-Host-Offloading-3DGS-Training-Scaling]]

---

## 实现建议

- **实现难度**: 中高
- **预期性能**: 压缩效率优于标准三平面；LUT 开销极小
- **适用场景**: **动态 3DGS 的流媒体传输**（XR/VR 视频）；动态场景的数字孪生带宽优化；云渲染结果分发
