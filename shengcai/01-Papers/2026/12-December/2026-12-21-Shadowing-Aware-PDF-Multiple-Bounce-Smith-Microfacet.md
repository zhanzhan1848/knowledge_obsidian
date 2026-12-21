---
type: paper
created: 2026-12-21
updated: 2026-12-21
tags: [paper, rendering, PBR, BRDF, microfacet, MIS, importance-sampling, light-transport, SIGGRAPHAsia2026, 2026]
status: processed
domain: 计算机图形学渲染
agent: shengcai
source: https://doi.org/10.1145/3829333.3847915
---

# A Shadowing-Aware PDF of Multiple-Bounce Smith Microfacet BRDFs for Multiple Importance Sampling

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | A Shadowing-Aware PDF of Multiple-Bounce Smith Microfacet BRDFs for Multiple Importance Sampling |
| **作者** | Siyuan Zhang, Takuya Funatomi, Yuki Fujimura, Yasuhiro Mukaigawa, Suren Jayasuriya, Hiroyuki Kubo |
| **发表** | **SIGGRAPH Asia 2026 Posters**（2026-12-01，Kuala Lumpur） |
| **链接** | [原文](https://doi.org/10.1145/3829333.3847915) |
| **DOI** | 10.1145/3829333.3847915 |
| **arXiv ID** | —（ACM DL 通道，网页 403，摘要经 OpenAlex 获取） |

---

## 核心贡献

> 针对**多次弹射 Smith 微表面 BRDF** 缺少闭式 PDF、导致多重重要性采样（MIS）权重不准的问题，提出一个**考虑遮挡（shadowing）的 PDF 近似**，比现有近似更贴近真值，并显著降低渲染噪声。

1. **问题定位**：MIS 需要每个重要性采样策略的 PDF 来计算权重；但多次弹射 Smith 微表面 BRDF 的精确 PDF 因无闭式表达而难以求值。
2. **现有近似缺陷**：已有近似在**掠射角（grazing angles）附近普遍高估 PDF**。
3. **关键物理观察**：掠射角附近的出射方向**更容易被遮挡并继续散射**，因此其真实概率密度应当**更低**。
4. **Shadowing-aware PDF**：基于该观察构造新的 PDF，与真值吻合度更高，渲染噪声更少。

---

## 技术方案

### 核心思想

| 要素 | 说明 |
|------|------|
| **MIS 权重** | $w_i(x) = \frac{n_i(x)\,p_i(x)}{\sum_j n_j(x)\,p_j(x)}$，其中 $p_i(x)$ 是第 $i$ 个采样策略的 PDF |
| **多次弹射 Smith BRDF** | 弹射次数 >1 时，微表面遮蔽-遮蔽（masking-shadowing）耦合随入射/出射角非线性变化，闭式 PDF 缺失 |
| **高估的代价** | $p_i$ 高估 → 该策略的 MIS 权重被高估 → 有效样本数下降 → 方差上升 → 噪声增多 |

### 关键技术

| 技术 | 说明 |
|------|------|
| **Shadowing-aware PDF** | 在 PDF 中引入遮挡修正项，使掠射角区域概率密度下调 |
| **多次弹射建模** | 显式考虑弹射过程中的遮蔽累积效应 |
| **真值对照** | 与 ground-truth PDF 对比验证吻合度 |
| **噪声量化** | 通过渲染方差/噪声指标验证改进 |

---

## 公式

```math
w_i(x) = \frac{n_i(x)\, p_i(x)}{\sum_{j=1}^{k} n_j(x)\, p_j(x)}
```

其中对于掠射角出射方向，真实遮挡概率更高，故应有

```math
p_{\text{true}}(\omega_o) < p_{\text{approx}}(\omega_o)
\quad \text{当 } \omega_o \text{ 接近掠射角时}
```

论文提出的修正可写成方向性衰减因子 $s(\omega_o) \le 1$：

```math
p_{\text{shadow-aware}}(\omega_o) = s(\omega_o)\cdot p_{\text{approx}}(\omega_o)
```

---

## 实验结论

- **基线**: 现有 PDF 近似（grazing angle 高估版本）
- **结果**: 新 PDF 与 ground truth 吻合度更高；渲染噪声降低

---

## 局限性

- Poster 篇幅（2 页），实现细节与完整定量表未公开。
- Shadowing 修正依赖对微表面遮蔽项的额外求值，需评估额外 ALU 开销。

---

## 相关工作

- [[2026-12-21-Byte-Compressible-Feature-Grids-Neural-Texture-Compression]]
- [[2026-12-17-NLog2N-Radiosity-Global-Illumination-Negative-Light]]
- [[2026-12-17-ReCache-GPIS-GPU-Path-Tracing-Stochastic-Geometry]]

---

## 实现建议

- **实现难度**: 中（需要在已有 Smith BRDF 多次弹射求值器上叠加方向性 PDF 修正）
- **预期性能**: 质量提升（噪声降低），可能有轻微 ALU 开销
- **适用场景**: 离线路径追踪、多弹射 glossy 材质、多次弹射全局光照求解器
- **给墨鱼丸的建议**: 这是一个**小改动、高收益**的经典 MIS 优化点。建议在现有多弹射 BRDF 采样器中，对掠射角区域做 PDF 衰减修正，并对比"修正前/后"的路径追踪方差（同一 spp 下的像素方差指标）。修正因子 $s(\omega_o)$ 的形式需要查阅全文补充材料。
