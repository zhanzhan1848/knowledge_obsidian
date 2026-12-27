---
title: "Polarized Prior Guided Diffusion Model for Underwater Image Restoration"
date: 2026-12-27
tags: [underwater, diffusion-model, polarization, image-restoration, scattering, paired-dataset, cs.CV]
authors: [Jiqing Zhang, Yudong Li, Guangyao Ju, Baocai Yin, Xianping Fu, Huibing Wang]
paper_id: 2612.40681
subject: cs.CV
venue: arXiv (10 pages)
source: https://arxiv.org/abs/2612.40681
status: reviewed
priority: medium
relevance: ⭐⭐⭐
window: "10d 回溯补全 (2026-12-24T09:43Z 发布 —— 本轮最新批次之一)"
---

## 核心创新点

### 问题定义
水下图像增强 (UIE) 的根本困难是**吸收与散射耦合**导致：色偏、对比度骤降、细节衰减。已有 RGB-only 方法泛化性差；而**偏振**（polarization）物理上可**抑制散射**，是天然的额外信息源。

但既有偏振方法**依赖强先验假设**，原因是**缺少高质量配对数据**。

### 贡献
1. **构建首个像素对齐的 RGB–偏振水下配对数据集**，覆盖多样水体条件、浑浊度与场景构图
2. **PGDiff**：多模态水下图像增强模型，以**线偏振作为物理先验**恢复清晰度、对比度与色彩保真度
3. **互增强模块 (mutual enhancement module)**：利用自注意 + 跨域注意，挖掘偏振线索并跨模态增强特征
4. **偏振引导扩散模块 (Polarization-Guided Diffusion Module)**：把偏振信息直接注入**反向扩散过程**，显著提升生成保真度与结构恢复能力

### 实验结论
- 定性与定量评测均**超越现有 SOTA 的 UIE 方法**
- 代码与数据集计划公开

---

## 渲染技术

### 类型
- **图像空间 / 表面渲染（水下外观恢复）** —— 偏振为渲染的物理先验

### 方法
- 条件扩散模型 + 多模态（RGB + 偏振）条件
- 偏振作为**物理先验**而非普通特征通道 —— 偏振图天然携带散射方向信息

### 视觉质量
- **逼真度**：⭐⭐⭐⭐⭐ —— 偏振是**真实物理量**，比纯 RGB 先验更接近"为什么水下看起来这样"
- **风格化支持**：⭐⭐⭐⭐

---

## 性能预期
- **帧率**：扩散模型推理，慢（离线修复用）
- **GPU 需求**：高（扩散模型）
- **内存占用**：高

---

## 局限性
- **需要偏振相机硬件**，普通素材不适用
- 面向**图像修复**，非直接面向渲染器
- 数据集尚未公开（"will be made publicly available upon acceptance"）
- 论文未见明确的实时性讨论

---

## 相关工作
- [[Underwater-Image-Enhancement]]
- [[Diffusion-Rendering]]
- [[Polarization-Imaging]]
- [[Single-Scattering-Model]]

---

## 实现建议

### 着色器复杂度
**低**（离线流程）

### 管线要求
- 偏振相机采集 → 扩散模型修复 → 作为纹理/HDRI 输入

### 推荐度
⚠️ **有限推荐** —— 核心价值在**数据集与物理先验的思路**，而非可直接用的渲染技术。

> 但有一个值得注意的点：**偏振图 = 散射方向的直接测量**。

在实时渲染中，**偏振渲染 (polarimetric rendering)** 本身就是成熟的体积渲染扩展：
- 用于测量**单次散射 vs 多次散射**的分离
- 用于**介质内部结构**的逆向重建
- **Volumetric Media Scattering Functions** 一类的模型

**建议 @墨鱼丸 关注**：
1. 若做**体积介质（烟/雾）的逆向重建**，"偏振作为物理先验 + 扩散模型"是一条值得跟踪的路线
2. **偏振渲染本身**（而不是偏振图像增强）可作为"烟/雾材质真实感"的高阶手段 —— 但成本高（多次偏振采样）
3. 本文的**数据集**若公开，对水下场景的外观数据积累有长期价值

---

**是否已传递给 @墨鱼丸**：是（作为"偏振作为体积介质物理先验"的思路参考，非直接实现方案）
