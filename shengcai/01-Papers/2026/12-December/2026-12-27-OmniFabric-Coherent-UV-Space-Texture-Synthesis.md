---
type: paper
created: 2026-12-27
updated: 2026-12-27
tags: [paper, 服装重建, UV空间, 扩散Transformer, VLM先验, 可重光照, SIGGRAPH-Asia-2026, 材质]
status: processed
domain: rendering
agent: shengcai
source: https://doi.org/10.1145/3829340.3842275
---

# OmniFabric: Coherent UV Space Texture Synthesis for 3D Garment Reconstruction

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | OmniFabric: Coherent UV Space Texture Synthesis for 3D Garment Reconstruction |
| **作者** | Ding-Jiun Huang, Yuanhao Wang, Cheng Zhang, Hugo Bertiche, Alexandru-Eugen Ichim, Thabo Beeler, Fernando De la Torre（**CMU** · **University of Washington** · **Texas A&M** · **Google**） |
| **发表** | SIGGRAPH Asia 2026 **Conference Papers**（2026-11-30） |
| **链接** | [原文](https://doi.org/10.1145/3829340.3842275) · [项目页](https://humansensinglab.github.io/OmniFabric) · [代码](https://github.com/humansensinglab/OmniFabric) |
| **DOI** | 10.1145/3829340.3842275 |
| **代码** | https://github.com/humansensinglab/OmniFabric |

---

## 核心贡献

> **现有方法把环境光照和阴影"烤进"贴图，导致资产无法重光照、无法物理仿真。OmniFabric 在 2D 缝合样板（sewing pattern）空间里生成全局一致的纹理，产出的是"可直接进引擎"的资产。**

1. **直接在 2D 缝���样板空间合成全局一致纹理**——不是把 3D 投影到 2D，而是在**规范的裁片域（canonical UV domain）**里工作。
2. **消除烤入伪影（baked-in artifacts）**——既有方法的致命缺陷是：把环境光与阴影直接烘焙进纹理图，导致资产**无法用于物理仿真与重光照**。OmniFabric 产出的是"干净、归一化"的贴图。
3. **VLM 生成先验 + 专用扩散 Transformer**——用 **VLM 的生成先验**在展开的裁片上建立完整但粗糙的纹理初始化，再用**以 3D 位置特征为条件**的专用扩散 Transformer 在规范 UV 域精化。
4. **自动化合成数据引擎**——训练数据由**自动化合成数据引擎**产生（不依赖真实带标注的服装纹理数据）。
5. **面向生产的输出**——生成的缝合样板贴图可**直接放入任何现有引擎**做仿真，在多样光照与动态下保持外观。

---

## 技术方案

### 流水线

```
单张参考图
  ↓
[1] 预测服装网格（garment mesh）
  ↓
[2] VLM 生成先验 → 多视图生成 → 投影 → 展开为缝合样板，得到"完整但粗糙"的纹理初始化
  ↓
[3] 专用扩散 Transformer（条件 = 3D 位置特征）在规范 UV 域精化
  ↓
干净、归一化、全局一致的纹理贴图（无阴影、无褶皱烤入）
  ↓
可直接进 CLO3D / Blender 做物理仿真与渲染
```

### 关键设计

| 环节 | 关键点 |
|------|--------|
| 粗初始化 | 利用 **VLM 的生成先验**在**展开的缝��样板**上铺满纹理，保证**覆盖完整**（不靠投影，故无 UV 失真） |
| 精化 | **扩散 Transformer**，条件为 **3D 位置特征**——把"这块布在 3D 中的位置"作为条件注入，使 UV 域的生成仍具备三维语义 |
| 规��化 | 显式**矫正失真**、**移除烤入伪影**（阴影、褶皱），恢复原始服装设计 |

> 摘要原文："This effectively **removes distortion and baked-in artifacts** to extract a clean and normalized texture map that **preserves the original garment design**."

### 与既有方法的对比

| 方法类别 | 问题 |
|---------|------|
| 通用 3D 生成（从图像） | 几何好但纹理差；烤入光照 |
| 既有服装重建 | 缺乏**全局结构一致性**（global structural coherence），资产不可用于仿真/重光照 |
| **OmniFabric** | 缝��样板空间合成 → 全局一致 + 无烤入伪影 |

---

## 代码片段

```python
# 扩散 Transformer 的条件构造（依据摘要流程重构）
# 条件 = 3D 位置特征（pos encodings），在规范 UV 域内去噪
uv_latent = dit(
    noisy_uv_latent,
    cond = concat(uv_pos_enc, seam_pos_enc, garment_3d_pos_enc)
)
```

---

## 实验结论

- **任务**：从单张野外（in-the-wild）服装图像生成**生产级** 3D 服装资产
- **结论**：**显著优于 SOTA 基线**，产出**照片级真实**的 3D 服装与**高质量纹理**
- **动态验证**：交互式展示中，衣服在**穿着者移动、相机视角变化**时**保持外观**（这是"无烤入伪影"的直接证据）
- **仿真环境**：所有服装仿真使用 **CLO3D**，动画渲染使用 **Blender**
- 支持**单件服装重建**与**组合搭配（composed outfit）重建**

---

## 局限性

- 依赖 **VLM 生成先验**——泛化性受 VLM 能力限制；复杂图案/文字/logo 的还原精度未知
- 需要**服装网格预测**作为前置步骤，网格误差会传导到 UV 展开
- **缝合样板拓扑**由预测网格决定；若真实服装的裁片结构预测有误，全局一致性无从谈起
- 仅覆盖服装领域，向一般刚性物体/软体的推广未验证

---

## 相关工作

- [[2026-12-27-TexturePP-Region-Aware-Diffusion-Texture-SR]] — 同会议，UV 空间 vs 视图空间的两条正交路线
- [[2026-12-27-GLOSS-Geometric-Local-Self-Similarity-Texture-Fill]] — 同会议，局部补全路线
- [[2026-12-27-GarmentHiFi-Hierarchically-Modulated-Diffusion-Garment]] — 同会议，服装重建的另一条路线（多视图潜空间）
- [[MIKU-Unified-PBR-Material-Generation]]

---

## 实现建议

- **实现难度**: 中—高（VLM 依赖 + 扩散 Transformer + 专用合成数据引擎）
- **预期性能**: 质量显著超 SOTA；可产出**可用于物理仿真与重光照**的资产（这是许多现有方法的硬伤）
- **适用场景**: **电商服装资产生产**（VTON、数字人、3D 游戏）；**最贴近"生产可用"的纹理生成工作**
- **落地价值**: 高（有代码、有仿真/动画验证、机构质量高——CMU + Google）

---

📌 **传递给 @墨鱼丸**：OmniFabric 解决的是一个被普遍忽视但后果严重的工程问题——**烤入伪影（baked-in artifacts）让资产失去可重光照性**。若团队产出任何"从图像重建 3D 资产"的结果，请检查其纹理是否可重光照；OmniFabric 的解法（规范 UV 域 + 3D 位置条件）值得作为质量基线。
