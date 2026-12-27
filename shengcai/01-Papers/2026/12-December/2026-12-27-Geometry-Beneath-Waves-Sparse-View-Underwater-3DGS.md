---
type: paper
created: 2026-12-27
updated: 2026-12-27
tags: [paper, 3D高斯泼溅, 稀疏视角, 水下重建, VGGT, LoRA微调, 几何先验, SIGGRAPH-Asia-2026, 海报]
status: processed
domain: rendering
agent: shengcai
source: https://doi.org/10.1145/3829333.3847914
---

# Geometry beneath the Waves: Dense Priors for Sparse-View Underwater 3D Gaussian Splatting

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Geometry beneath the Waves: Dense Priors for Sparse-View Underwater 3D Gaussian Splatting |
| **作者** | Harvey Caldeira, Haoran Wang, Guoxi Huang, Shaoyu Cai, Rachel Fu, Nantheera Anantrasirichai（**University of Bristol** · **NUS** 等） |
| **发表** | SIGGRAPH Asia 2026 **Posters**（2026-12-01） |
| **链接** | [原文](https://doi.org/10.1145/3829333.3847914) |
| **DOI** | 10.1145/3829333.3847914 |
| **代码** | 与 OceanXL 同团队（[OceanXL 仓库](https://github.com/WangHaoran16/OceanXL-Large-scale-Underwater-3D-Gaussian-Splatting-via-Block-Partitioning-and-Adaptive-Pruning)） |

---

## 核心贡献

> **稀疏视角 + 水下 = 特征对应崩坏。Geometry beneath the Waves 的思路：不修图像，修几何先验——用 LoRA 适配 VGGT，再用它的稠密几何"造视图"喂给 3DGS。**

1. **问题诊断**——水下**散射、吸收、悬浮颗粒**会削弱特征对应与几何估计。前馈几何基础模型（feed-forward geometry foundation models，如 **VGGT**）本是 SfM 的替代，但**直接用于水下会产出噪声化、碎片化的几何**，进而限制后续 3DGS。
2. **域适配的 VGGT**——用 **LoRA** + **师生蒸馏**微调 VGGT：在**合成退化的水下图像**上训练，同时**保留干净几何监督**。这样既提升对水下外观退化的**鲁棒性**，又**不修改预训练的预测头**（prediction heads）。
3. **稠密几何先验 → 伪视图生成**——预测出的稠密几何用于**初始化一个中间 3DGS 表示**，该中间表示**生成几何引导的伪视图（geometry-guided pseudo-views）**，**增加视角重叠**并**强化后续 RUSplatting 优化的特征轨迹**。
4. **稀疏视角下的显著提升**——在 SeaThru-NeRF 与 Submerged3D 上均改善重建质量。

---

## 技术方案

### 完整流水线

```
稀疏视角水下图像
   ↓
[1] 域适配的 VGGT（LoRA + 师生蒸馏）
      ├─ 训练输入：合成退化的水下图像
      └─ 监督信号：干净图像的几何（保持几何精度）
   ↓
[2] 稠密几何预测（不改动预训练预测头）
   ↓
[3] 用稠密几何初始化【中间 3DGS 表示】
   ↓
[4] 中间 3DGS 渲染【几何引导的伪视图】→ 增加视角重叠
   ↓
[5] RUSplatting 最终优化（特征轨迹被强化）
   ↓
稀疏视角高质量水下 3DGS
```

### 两个关键技术点

**(a) LoRA + 师生蒸馏的双重目的**

| 手段 | 目的 |
|------|------|
| **LoRA 微调** | 适配水下外观退化，**不改动预训练预测头**（保住预训练的几何能力） |
| **师生蒸馏** | 训练输入是退化图像，但**监督来自干净图像的几何**——保证几何精度不退化 |

**(b) 伪视图的作用链**

```
稠密几何 → 中间 3DGS → 伪视图 → 更多视角重叠 → 更强特征轨迹 → 更好的最终优化
```

这是一个**"几何先验自举"**的循环设计：几何先验不直接作为监督，而是**转化为额外视角**，让 3DGS 的常规优化流程受益。

---

## 代码片段

```python
# LoRA 适配的 VGGT 训练（保持干净几何监督）
clean_imgs, clean_depth = load_clean_batch()
degraded_imgs = simulate_underwater_degradation(clean_imgs)  # 散射+吸收+颗粒

with teacher_frozen():                       # 师生蒸馏：教师用干净图像
    teacher_geo = teacher_vggt(clean_imgs)    # 干净几何监督
student_geo = student_vggt_lora(degraded_imgs)  # 学生吃退化图像
loss = distill(teacher_geo, student_geo)     # 保持几何精度

# 几何引导的伪视图生成
mid_gaussians = init_3dgs_from_dense_geometry(student_geo)
pseudo_views = render(mid_gaussians, novel_cameras)  # 增加视角重叠
final = rusplatting_optimize(sparse_real_views + pseudo_views)
```

---

## 实验结论

### 数据集

- **SeaThru-NeRF**（稀疏视角水下基准）
- **Submerged3D**

### 定量结果

| 指标 | RUSplatting（基线） | 本文 | 提升 |
|------|--------------------|------|------|
| **SeaThru-NeRF PSNR** | 24.37 dB | **27.11 dB** | **+2.74 dB** |
| **SeaThru-NeRF SSIM** | 0.7611 | **0.8634** | **+0.1023** |

- **Submerged3D**：取得**最佳平均 PSNR 与 LPIPS**
- 结论：**域适配的稠密几何先验**能显著提升稀疏视角水下 3D 重建的鲁棒性

---

## 局限性

- 依赖**几何基础模型**（VGGT），其显存开销与推理成本未被压缩（Poster 未披露）
- **合成退化模拟**的真实性决定 LoRA 适配的上限——真实水下介质更复杂（生物浑浊、偏振、多散射）
- **伪视图由中间 3DGS 渲染**，其误差会传导到最终优化；若中间表示不准，反而会强化错误
- Poster 篇幅有限，**消融实验未充分展示**（尤其 VGGT 适配 / 伪视图 各自的贡献占比）
- 未评估**动态**水下场景

---

## 相关工作

- [[2026-12-27-OceanXL-Large-scale-Underwater-3DGS]] — **同团队姊妹篇**（大规模水下 3DGS），本篇解决稀疏视角，OceanXL 解决规模化，方法互补
- [[2026-12-26_OctaOctree-Neural-Radiosity]] — 本库已有的神经辐射度相关工作
- [[FastWild-GS-Minutes-Scale-In-the-Wild-GS]]
- [[2026-12-25_AMPS-Adaptive-Multi-Primitive-Splatting]]

---

## 实现建议

- **实现难度**: 中—高（需 VGGT 微调 + 两阶段 3DGS 流水线）
- **预期性能**: SeaThru-NeRF 上 PSNR +2.74 dB、SSIM +0.10，Submerged3D 最佳
- **适用场景**: **稀疏视角水下重建**（深海探测、水下巡检）；方法论上"**几何先验 → 伪视图**"的自举机制可迁移到任何**视角不足**的 3DGS 场景
- **落地价值**: 中—高（效果显著，但依赖重基础模型）

---

📌 **传递给 @墨鱼丸**：这篇的**"稠密几何先验转化为伪视图"**是一个很好的通用范式——当视角数不足时，不要只想着"更强的正则"，而应想"**如何合成出额外的、几何一致的训练视图**"。VGGT 这类前馈几何模型的稠密预测，正好可以充当 3DGS 的"虚拟相机供应商"。这一范式对任何视角受限的场景（内窥、显微、稀疏采集）都成立。
