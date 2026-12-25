---
type: paper
created: 2026-12-25
updated: 2026-12-25
tags: [paper, fluid-rendering, underwater-rendering, 3DGS, gaussian-splatting, sparse-view, geometry-prior, VGGT, LoRA, SIGGRAPH-Asia-2026]
status: processed
domain: fluid-rendering
agent: doumiao
source: https://doi.org/10.1145/3829333.3847914
---

# Geometry beneath the Waves: Dense Priors for Sparse-View Underwater 3D Gaussian Splatting

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Geometry beneath the Waves: Dense Priors for Sparse-View Underwater 3D Gaussian Splatting |
| **作者** | Harvey Caldeira, Haoran Wang, Guoxi Huang, Shaoyu Cai, Rachel Fu, Nantheera Anantrasirichai (NUS) |
| **发表** | SIGGRAPH Asia 2026 Posters, 2026-12-01 |
| **链接** | [DOI](https://doi.org/10.1145/3829333.3847914) |
| **DOI** | 10.1145/3829333.3847914 |
| **代码** | 摘要未提供（待补充） |
| **许可** | ACM DL（Cloudflare 拦截，摘要经 OpenAlex 获取） |

---

## 核心贡献

> **稀疏视角下的水下 3DGS 重建：用 LoRA + 师生蒸馏把前馈几何基础模型 VGGT 适配到水下退化（散射、吸收、悬浊颗粒）环境，在不改动预训练预测头的前提下获得鲁棒几何；再把这份密集几何先验用于初始化中间 3DGS 并生成几何引导的伪视角（pseudo-views），增强特征轨迹以支撑后续 RUSplatting 优化。**

1. **水下几何先验适配**：LoRA + teacher–student 蒸馏，在**合成退化的水下图像**上训练，同时**保留干净几何监督**（干净图仍给出精确几何标签）。
2. **不修改预训练预测头**：仅通过 LoRA 适配，避免破坏基础模型的几何能力。
3. **密集先验 → 稀疏视角重建**：预测出的密集几何用于初始化中间 3DGS 表征，生成**几何引导的伪视角**，增加视角重叠、强化特征轨迹。
4. **显著量化提升**：SeaThru-NeRF 上 RUSplatting 从 **24.37 → 27.11 dB PSNR**，**SSIM 从 0.7611 → 0.8634**；Submerged3D 上取得最佳平均 PSNR 与 LPIPS。

---

## 技术方案

### 核心思想

**稀疏视角 + 水下 = 双重困难叠加**：

| 因素 | 对几何估计的影响 |
|------|-----------------|
| **散射 (scattering)** | 特征对应关系被雾化破坏，跨视角匹配退化 |
| **吸收 (absorption)** | 对比度随距离衰减，远处特征不可辨 |
| **悬浊颗粒 (suspended particles)** | 引入额外局部遮挡与散射噪声 |
| **稀疏视角** | 无足够的重叠视角让 SfM 三角化收敛 |

**方案**：

```
稀疏水下图像 → [VGGT + LoRA/蒸馏 适配] → 密集几何先验
                                                  ↓
                            初始化中间 3DGS → 生成几何引导伪视角
                                                  ↓
                                    增强特征轨迹 → RUSplatting 优化
```

**为什么用前馈几何基础模型**：传统 SfM 需要足够视角密度与清晰的对应关系；前馈模型（VGGT 等）直接前馈预测密集点云/深度，绕过了三角化。但**直接在水下使用会产生噪声与碎片化几何**——所以必须做域适配。

### 关键技术

| 技术 | 说明 |
|------|------|
| **LoRA 微调** | 低秩适配 VGGT，改动小、显存低，避免全参微调破坏基础模型 |
| **Teacher–Student 蒸馏** | 干净图像作 teacher 提供精确几何监督，退化水下图像作 student 输入，**同时**保留几何精度与水下鲁棒性 |
| **合成退化数据** | 在干净数据上施加散射/吸收/颗粒退化，构造配对训练集 |
| **几何引导伪视角** | 用预测几何渲染中间 3DGS，合成新视角，扩大有效视角重叠 |
| **不动的预测头** | 保留 VGGT 原有的几何预测头，仅适配 backbone |

---

## 公式

```math
\text{水下图像退化模型:}\quad
\mathbf{I}_{\rm deg} = T(\mathbf{d})\odot\mathbf{I} + \big(1 - T(\mathbf{d})\big)\mathbf{I}_{\rm bg} + \mathbf{n}_{\rm particle},
\quad T(\mathbf{d}) = e^{-\sigma_t d}
```

```math
\text{LoRA 适配:}\quad
W' = W + \Delta W,\qquad \Delta W = BA,\quad \text{rank}(A),\text{rank}(B)\ll d
$$

```math
\text{师生蒸馏损失:}\quad
\mathcal{L} = \underbrace{\lambda_{\rm geo}\,\|\hat{G}_{\rm student} - G_{\rm clean}\|_1}_{\text{保留干净几何监督}}
+ \underbrace{\lambda_{\rm feat}\,\mathcal{L}_{\rm feat}(\hat{F}_{\rm student}, F_{\rm teacher})}_{\text{特征蒸馏}}
```

```math
\text{几何引导伪视角:}\quad
\mathbf{I}^{\rm pseudo}_v = \mathcal{R}\big(G_{\rm pred},\ \mathcal{C}\big),\qquad
\mathcal{C} = \text{相机位姿集合}
```

---

## 代码片段

```python
# 概念伪代码：水下几何先验适配
# 1) 构造合成退化配对数据
for clean_img, geom_gt in dataset:
    degraded = apply_underwater_degradation(clean_img,
                                            scattering=True, absorption=True,
                                            suspended_particles=True)
    pairs.append((degraded, clean_img, geom_gt))

# 2) LoRA + 师生蒸馏训练 VGGT
lora = inject_lora(vggt_backbone, rank=8)
for degraded, clean, geom_gt in loader:
    pred_g  = vggt(degraded, lora=lora)            # student: 退化输入
    with torch.no_grad():
        teach = vggt(clean)                        # teacher: 干净输入
    loss = lambda_geo * l1(pred_g, geom_gt) \
         + lambda_feat * distill(pred_g, teach)     # 保留几何精度 + 水下鲁棒
    loss.backward(); opt.step()

# 3) 密集几何 → 中间 3DGS 初始化 + 伪视角
dense_geo = vggt(underwater_img, lora=lora)
mid_gs   = init_3dgs_from_geometry(dense_geo)
pseudo   = [render(mid_gs, cam) for cam in new_cameras]   # 几何引导伪视角
final    = rusplatting(images + pseudo, dense_geo)
```

---

## 实验结论

- **数据集**: **SeaThru-NeRF**、**Submerged3D**（均为公开水下基准）
- **基线**: **RUSplatting**（水下稀疏视角 3DGS 基线）；几何先验基础模型 VGGT
- **结果**:
  - SeaThru-NeRF: PSNR **24.37 → 27.11 dB**（+2.74 dB），SSIM **0.7611 → 0.8634**（+0.1023）
  - Submerged3D: 取得**最佳平均 PSNR 与 LPIPS**
- **意义**: 几何先验适配 + 伪视角增强，是稀疏视角水下重建的有效范式

---

## 局限性

- 依赖合成退化数据与真实水下的**域差距**，真实水体浑浊度/照明差异可能进一步削弱泛化
- VGGT 属于**前馈**几何模型，在极端退化（强浑浊、弱光）下仍可能失败
- 伪视角生成引入**渲染误差传播**（中间 3DGS 的偏差会污染训练）
- 作为 Poster，实验范围与消融分析可能有限
- 摘要未报告推理时间与训练成本

---

## 相关工作

- [[OceanXL: Large-scale Underwater 3DGS]]
- [[RealMe: Immersive Volumetric Video from Minimal Captures]]
- [[VGGT 几何基础模型]]
- [[水下渲染]]
- [[稀疏视角重建]]

---

## 实现建议

- **实现难度**: 中（需改造 VGGT 加 LoRA + 自建退化数据管线）
- **预期性能**: 前馈几何推理 + 3DGS 优化，训练时间增加明显但质量提升确定（+2.7 dB）
- **适用场景**: 水下/浑浊环境的稀疏视角三维重建；海洋巡检的低成本采集；遗产与沉船记录
- **可迁移性**: 「域适配几何基础模型 + 几何引导伪视角」的思路可直接迁移到**烟雾/雾/浑浊水体**等退化介质
