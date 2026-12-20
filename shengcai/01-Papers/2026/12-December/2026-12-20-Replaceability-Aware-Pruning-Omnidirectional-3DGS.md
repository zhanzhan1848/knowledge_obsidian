---
type: paper
created: 2026-12-20
updated: 2026-12-20
tags: [paper, rendering, gaussian-splatting, pruning, omnidirectional, ERP, 360, SIGGRAPH-Asia-2026]
status: processed
domain: rendering
agent: shengcai
source: https://doi.org/10.1145/3829333.3847953
---

# Replaceability-Aware Pruning for Omnidirectional 3D Gaussian Splatting

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Replaceability-Aware Pruning for Omnidirectional 3D Gaussian Splatting |
| **作者** | Takumi Ishii, Masaki Bandai (University of Electro-Communications, Japan) |
| **发表** | SIGGRAPH Asia 2026 Posters (2026-12-01) |
| **链接** | [原文](https://doi.org/10.1145/3829333.3847953) |
| **DOI** | 10.1145/3829333.3847953 |
| **代码** | — |

---

## 核心贡献

> 现有 3DGS 剪枝方法面向**透视图像**设计，在**高压缩率**下会连带删除天空与天花板区域，在 **360° 场景中导致场景崩塌**。本文提出**可替换性感知（replaceability-aware）剪枝**：给"难以被替代"的高斯更高重要性（移除后会造成场景覆盖缺口），并**修正等距柱状投影（ERP）的像素密度偏差**。

1. **可替换性分数**：一个高斯若"移除后会让场景某部分失去覆盖"，则**难以被替换**，应给更高重要性权重。
2. **ERP 像素密度偏差修正**：等距柱状投影在两极附近像素密度剧烈变化，直接按像素统计会误判重要性——本文予以修正。
3. **高压缩率下保护天空/天花板**：在 360° 场景中，剪枝不再破坏整体结构完整性。
4. **量化结果**：在 **OmniBlender** 上，**87.75% 高斯削减率**下，相对现有基线**平均值**提升 **PSNR +1.85 dB、SSIM +0.034、LPIPS +0.036**。

---

## 技术方案

### 核心思想

透视投影下，"被剪掉的高斯能否由邻居替代"大致成立。但在 **360° ERP** 中有两个额外问题：

1. **覆盖缺口不可容忍**：360° 视野中没有"画面外的背景"可兜底，删掉一个高斯可能直接留出黑洞。
2. **ERP 像素密度不均**：赤道附近像素多、两极附近像素少（纬度越低，水平像素拉伸越厉害），导致基于像素计数的统计量被系统性偏置。

### 关键技术

| 技术 | 说明 |
|------|------|
| 可替换性分数 | 移除后是否导致场景覆盖缺口 → 重要性权重 |
| ERP 像素密度偏差修正 | 对等距柱状投影的采样密度做归一化 |
| 高压缩率鲁棒性 | 在 87.75% 削减下仍保持场景结构完整 |
| 天空/天花板保护 | 避免误删大面积低纹理区域 |

---

## 公式

```math
可替换性分数（覆盖缺口检测）：
$$
\text{Replaceable}(g) = \mathbb{1}\left[\text{Removing } g \text{ leaves any pixel under-covered}\right],
\qquad
\text{importance}(g) = 1 - \text{Replaceable}(g) \cdot \alpha
$$

ERP 像素密度修正（纬度 $\phi$ 对应的水平拉伸）：
$$
w_{\text{ERP}}(\phi) = \cos\phi \quad \text{（等距柱状投影在两极的像素密度按 }\cos\phi\text{ 缩减）}
$$
$$
\text{corrected score}(g) = \frac{\text{raw score}(g)}{w_{\text{ERP}}(\phi_g)}
$$
```

---

## 实验结论

- **数据集**: **OmniBlender**
- **基线**: 现有 3DGS 剪枝方法的平均值
- **结果**: 在 **87.75% 高斯削减率**下，**PSNR +1.85 dB、SSIM +0.034、LPIPS +0.036**（相对基线平均）；避免了透视方法导致的场景崩塌

---

## 局限性

- 仅针对**等距柱状投影（ERP）**；Cube-map / 鱼眼等其他 360° 投影需重新推导密度修正
- 覆盖缺口检测的计算开销随高斯数增长（摘要未给出复杂度）
- 为 Poster 篇幅，方法描述较简略
- 在极低压缩率（<50%）下相对基线优势可能不明显

---

## 相关工作

- [[2026-12-20-Omega-GS-Learned-Directional-Culling]]
- [[2026-12-18-Metric-Aware-3DGS-Pruning-Differentiable-Editing]]
- [[2026-12-18-Panoramic-3DGS-Compression-Spherical-RD-SH-Reallocation]]

---

## 实现建议

- **实现难度**: 中低（剪枝分数 + 密度修正，工程量小）
- **预期性能**: 在 87.75% 削减率下 +1.85 dB PSNR；计算开销小
- **适用场景**: **360° 视频/照片转 3DGS** 的压缩；XR 全景内容分发；VR/AR 全景资产的存储与流式传输
