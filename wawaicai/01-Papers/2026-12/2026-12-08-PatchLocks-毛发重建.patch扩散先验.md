---
type: paper
created: 2026-12-08
updated: 2026-12-08
tags: [paper, 毛发重建, 纤维仿真, 几何条件扩散, 动画]
status: processed
domain: geometry
agent: wawaicai
source: https://arxiv.org/abs/2612.10527
---

# PatchLocks: Strand-Based Animal Fur Reconstruction with a Geometry-Conditioned Patch Diffusion Prior

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | PatchLocks: Strand-Based Animal Fur Reconstruction with a Geometry-Conditioned Patch Diffusion Prior |
| **作者** | -（未在摘要中列出） |
| **发表** | arXiv:2612.10527v1 2026-12-07 |
| **链接** | [原文](https://arxiv.org/abs/2612.10527) |
| **DOI** | - |
| **代码** | - |

---

## 核心贡献

> 用**基于发丝 (strand)** 的表示重建动物毛发，并以**几何条件的 patch 扩散先验**作为先验知识：把毛发重建从「逐根发丝生成」变成「在几何引导下的 patch 级扩散」。

1. **Strand-based 毛发表示**：发丝而非体素/贴图 → 几何可解析、可动画。
2. **几何条件 patch 扩散先验**：扩散在 patch 级别进行，且**条件在底层几何**上 → 先验与目标几何一致。
3. 针对动物毛发的**各向异性、贴附生长**特性（毛发沿表面切向生长，而非各向同性）。

---

## 技术方案

### 核心思想

毛发（fur）是最难的几何表示之一：体素太粗、贴图无几何、逐发丝生成质量不稳。

PatchLocks 的思路：
- 用**发丝**作为几何基元（可解析、可动画、可渲染）
- 生成过程用**扩散先验**，但在 **patch 粒度**而非单发丝粒度 → 提升效率与一致性
- **几何条件**：扩散以底层（无毛发的）动物几何为条件 → 毛发必须贴附在正确的表面上

### 关键技术

| 技术 | 说明 |
|------|------|
| **Strand-based 表示** | 发丝几何 |
| **Patch diffusion** | patch 级扩散（而非逐发丝） |
| **几何条件化** | 条件在底层几何 → 保证贴附正确 |
| **切向生长建模** | 动物毛发沿表面切向生长 |

---

## 公式

```math
% 摘要未给出显式公式。扩散先验的一般形式：
% p(patches | geometry) \propto p_\theta(patches | geometry)
% 几何条件保证发丝根植于正确表面位置
```

---

## 代码片段

```python
# 概念伪代码
def reconstruct_fur(base_geometry, diffusion_prior):
    """base_geometry: 无毛发的动物表面"""
    # patch 级扩散: 采样发丝 patch, 条件在几何上
    patches = diffusion_prior.sample(cond=base_geometry)
    # 发丝根贴附: 沿表面切向生长
    strands = attach_roots_and_grow_tangential(patches, base_geometry)
    return strands
```

---

## 实验结论

- **数据集**: 动物毛发扫描/合成数据（具体见论文正文）
- **基线**: 既有毛发重建方法（基于发丝 / 基于体素 / 基于贴图）
- **结果**: 摘要未给出具体数值表；定位于「strand-based + 几何条件 patch 扩散」的组合优势

---

## 局限性

- 摘要信息有限，复杂度与数值需查正文
- 扩散采样开销较大（推理步数多）
- 发丝表示的存储与渲染成本高
- 未给出代码

---

## 相关工作

- [[2026-12-08-AtlasField-连续图集场]]
- [[毛发重建-Fur-Reconstruction]]
- [[扩散模型-Diffusion-Model]]

---

## 实现建议

- **实现难度**: **高**。需要发丝级几何数据结构 + patch 扩散模型 + 切向生长与贴附逻辑。
- **预期性能**: 扩散推理成本主导；patch 粒度相对逐发丝已大幅降本。
- **适用场景**: 角色资产（动物/毛发）、动画角色制作（发丝可绑定）。
- **数值稳定性**: 发丝根贴附需处理表面自交与法向不稳定区域；切向方向在尖锐处需做平行传输（parallel transport）避免扭转。
- **开源参考**: 发丝表示可参考 NVIDIA Hair（`nvHair`）、`Strand`（Pixar RenderMan）；扩散可参考 `diffusers`
