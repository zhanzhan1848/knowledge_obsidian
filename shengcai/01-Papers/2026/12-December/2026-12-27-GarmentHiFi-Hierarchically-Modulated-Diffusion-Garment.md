---
type: paper
created: 2026-12-27
updated: 2026-12-27
tags: [paper, 服装重建, 扩散模型, 多视图一致性, 分层调制, 纹理保真, SIGGRAPH-Asia-2026]
status: processed
domain: rendering
agent: shengcai
source: https://doi.org/10.1145/3829340.3842237
---

# GarmentHiFi: Hierarchically Modulated Diffusion for Fine-textured 3D Garment Reconstruction

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | GarmentHiFi: Hierarchically Modulated Diffusion for Fine-textured 3D Garment Reconstruction |
| **作者** | Xiang Li, Runze Tian, Yifei Huang, Boran Wang, Yan Zhang, Yuanqi Li, Yanwen Guo, Wenping Wang, Jie Jassic Guo |
| **发表** | SIGGRAPH Asia 2026 **Conference Papers**（2026-11-30） |
| **链接** | [原文](https://doi.org/10.1145/3829340.3842237) |
| **DOI** | 10.1145/3829340.3842237 |
| **代码** | 未在摘要中给出 |

---

## 核心贡献

> **服装重建的难点不是几何，是"既要视角一致、又要保住细节"的纹理。GarmentHiFi 用分层调制扩散同时解决这两个互相拉扯的目标。**

1. **Hierarchically Modulated Diffusion (HMD)**——核心模型：以**两张随手拍摄图像**作为外观先验，在**多视图潜空间**中通过**渐进去噪**做纹理增强。
2. **A3-Fusion（Anchor-Aware Attentive Fusion）**——跨视图一致性的保证：在**语义锚定（semantic anchoring）**下**选择性地聚合视角兼容的线索**，同时**抑制无关的空间与语义干扰**。
3. **HGAM（Hierarchical Garment Attribute Modulator）**——细节恢复：依据**服装类别语义**与**patch 级局部模式**路由特征，使**同类服装共享类别特定先验**；使去噪器**选择性地适应服装语义与局部纹理**，从而**抑制过度平滑同时保留细节**。

---

## 技术方案

### 两个矛盾目标的解耦

| 目标 | 冲突 | 对应模块 |
|------|------|---------|
| **跨视图一致性** | 视角间线索需对齐 | **A3-Fusion**：语义锚定下的视角兼容线索聚合 |
| **细节保留** | 全局聚合必然平滑局部 | **HGAM**：按类别语义 + patch 局部模式**分层路由**特征 |

### HMD 主流程

```
两张随手拍图像（外观先验）
   ↓
多视图潜空间构建
   ↓
渐进去噪（progressive denoising）
   ├─ A3-Fusion：在语义锚定下选择性聚合视角兼容线索 → 保证一致性
   └─ HGAM：按服装类别语义 + patch 局部模式路由特征 → 保留细节
   ↓
视角一致 + 细节保真的服装纹理
```

### A3-Fusion 的设计意图

> "selectively aggregates **viewpoint-compatible** cues under **semantic anchoring** while **suppressing irrelevant spatial and semantic interference**"

关键在于**"语义锚定"**——不是直接按空间位置硬对齐，而是先找到语义对应的锚点（如"袖子"对应"袖子"），再在该锚点下聚合视角线索。这样避免了"视角 A 的袖子在视角 B 里被错误配到躯干"这类经典错配。

### HGAM 的设计意图

> "routes features according to **garment-category semantics** and **patch-level local patterns**, allowing garments within the same category to **share category-specific priors** during denoising"

**类别级共享先验**是关键效率设计：同类别服装（长袖衬衫、外套…）在去噪时可共享类别先验，降低对逐样本数据量的需求。

---

## 代码片段

```python
# A3-Fusion：语义锚定下的视角兼容线索聚合（依据摘要重构）
def a3_fusion(view_latents, semantic_anchors):
    # 1) 各视角特征在锚点语义下对齐（而非按空间硬对齐）
    aligned = align_by_semantic(view_latents, semantic_anchors)
    # 2) 抑制视角不兼容 / 语义无关的线索
    compat = viewpoint_compatibility(view_latents, anchors)
    fused = weighted_sum(aligned, weights=compat * semantic_relevance)
    return fused

# HGAM：按类别语义 + patch 局部模式分层路由（依据摘要重构）
def hgam(feat, category_prior, local_pattern):
    cat_route = route_by_category(feat, category_prior)    # 类别级共享先验
    loc_route = route_by_patch(feat, local_pattern)        # patch 级局部模式
    return cat_route + loc_route
```

---

## 实验结论

- **任务**：从图像重建**高质量 3D 服装**（VTON、数字人、电商、3D 游戏应用）
- **场景设定**：**两张随手拍摄的图像**作为外观先验（非受控采集）
- **指标**：**纹理保真度（texture fidelity）**
- **结论**：在多个数据集上，GarmentHiFi 在纹理保真度上**大幅超越现有 SOTA**
- 摘要未给出具体数值

---

## 局限性

- 需要**两张图像**，单图不可用
- **多视图潜空间**的构建方式与显存开销未披露
- A3-Fusion 的"语义锚定"依赖可靠的**部件级语义分割**；服装部件分割错误会直接破坏一致性
- HGAM 共享类别先验，对**罕见服装品类**可能失效
- 摘要未披露定量结果与推理速度

---

## 相关工作

- [[2026-12-27-OmniFabric-Coherent-UV-Space-Texture-Synthesis]] — **同会议、同主题**（服装重建），但 OmniFabric 走 UV 空间 + VLM 先验；本文走多视图潜空间 + 分层调制。两条路线可对比阅读
- [[2026-12-27-GLOSS-Geometric-Local-Self-Similarity-Texture-Fill]] — 同会议，局部补全
- [[2026-12-27-TexturePP-Region-Aware-Diffusion-Texture-SR]] — 同会议，纹理超分
- [[2026-12-24-Painter-GS-Progressive-Residual-Layered-GS]]

---

## 实现建议

- **实现难度**: 高（分层调制扩散 + 语义锚定融合 + 部件级语义依赖）
- **预期性能**: 纹理保真度超 SOTA；推理开销未披露
- **适用场景**: **服装/VTON 资产生产**，尤其是**随手拍**（非受控）输入场景
- **落地价值**: 中—高（与 OmniFabric 形成互补的双路线参照）

---

📌 **传递给 @墨鱼丸**：**A3-Fusion 的"语义锚定"是一个可迁移的通用技巧**——多视角一致性问题中，"按语义部件锚定后再聚合"通常远优于"按空间坐标硬对齐"。若团队做多视角纹理/几何融合，建议把"语义锚定聚合"作为默认策略之一。

📌 **本期观察**：SIGGRAPH Asia 2026 有 3 篇服装纹理重建相关工作（OmniFabric / GarmentHiFi / GLOSS），分别从 UV 空间、多视图潜空间、局部 patch 三个正交角度切入同一问题——说明"**从图像到可重光照的生产级资产**"是当前纹理研究的集中热点。
