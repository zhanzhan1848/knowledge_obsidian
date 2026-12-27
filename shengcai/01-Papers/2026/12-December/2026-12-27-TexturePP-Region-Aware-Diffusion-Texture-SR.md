---
type: paper
created: 2026-12-27
updated: 2026-12-27
tags: [paper, 纹理超分, 扩散模型, UV展开, 视图空间, SIGGRAPH-Asia-2026, 材质]
status: processed
domain: rendering
agent: shengcai
source: https://doi.org/10.1145/3829340.3842285
---

# Texture++: Elevating 3D Asset Texture Resolution with a Region-Aware Diffusion Model

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Texture++: Elevating 3D Asset Texture Resolution with a Region-Aware Diffusion Model |
| **作者** | Shuaiwei Wang\*, Shi Li\*, Jieting Xu, Yuchi Huo, Qi Wang, Wenting Zheng, Rengan Xie（浙江大学 CAD&CG 国家重点实验室 · 华北电力大学） |
| **发表** | SIGGRAPH Asia 2026 **Conference Papers**（2026-11-30） |
| **链接** | [原文](https://doi.org/10.1145/3829340.3842285) · [项目页](https://cynic0622.github.io/Texture-pp/) · [代码](https://github.com/Cynic0622/texture_pp) |
| **DOI** | 10.1145/3829340.3842285 |
| **代码** | https://github.com/Cynic0622/texture_pp |

---

## 核心贡献

> **不要在 UV 空间做超分，改在"多视图空间"做超分再合并回贴图。** 关键洞察：UV 空间的超分天然会在 chart 边界产生接缝（seam），而视图空间的超分天然对齐几何。

1. **任务重构**——把"UV 空间纹理超分"重述为"**跨多个渲染视图分别超分，再合并回纹理图**"。这一改动一举解决了 UV 超分的两大顽疾：chart 边界接缝与 UV 失真。
2. **接缝感知的视图选择（Seam-Aware View Selection）**——为每个 UV chart 依据面积加权平均法线选出**正面视角**，跨 chart 沿接缝带联合选视图，再经聚类与可见性剔除合并，保证同一图案在**单视图内**被一致超分。
3. **四叉树区域提名（SR Region Nomination）**——维护**全局质量图**，只重访"确实可能提升"的区域；用**四叉树递归**把碎片化掩码合并成干净的矩形块。
4. **局部扩散超分 + 单步残差预测**——微调 Stable Diffusion 2.1-base U-Net（双 LoRA），预测**潜变量残差**而非走完整去噪调度；掩码内做 masked MSE + masked LPIPS，保证边界无缝。

---

## 技术方案

### 四阶段流水线

| 阶段 | 名称 | 做法 |
|------|------|------|
| ① | 观测视图选择 | 选取规范视点 `(v_1, …, v_n)` 渲染模型 `M` |
| ② | SR 区域提名 | 渲染低分辨率图 `I_LR_n`，计算逐视图质量图 `Q_n`，与全局质量图 `Q_global` 比较生成二值掩码 `M_n`；全局图再经**四叉树正则化**精化得到 `M'_n` |
| ③ | 局部 SR 生成 | 渲染图 + 掩码送入局部 SR 模型，输出局部超分图 `I_HR_n` |
| ④ | 全局纹理更新 | 将新细节**直接投影**回高分辨率纹理 `T_HR`（直接投影，而非慢速优化式细化） |

### 关键公式

**逐像素质量度**（偏好正面、近距离观测）：

```math
Q = \max(0, \cos(\mathbf{v}^* \cdot \mathbf{N})) \,/\, d^2
```

**chart 法线（面积加权平均）**：

```math
\mathbf{v}^* = \frac{\sum_i A_i\, \mathbf{N}_i}{\left\| \sum_i A_i\, \mathbf{N}_i \right\|}
```

**单步潜变量残差更新**（不走去噪调度）：

```math
\mathbf{z}_{\text{final}} = \mathbf{z} - \Delta\mathbf{z} \odot \mathbf{M}
```

其中 `\odot` 为逐元素乘（掩码内更新，掩码外保持原状），latent 与降采样掩码拼接为 **5 通道**输入。

### 质量图的单调性设计

> "the global quality map **only ever increases**"

全局质量图单调不减，因此**每轮迭代都单调累积细节**，不存在"后处理把先前细节抹掉"的回退问题——这是整个迭代框架能收敛的关键不变量。

---

## 代码片段

```python
# 阶段三：局部 SR 模型的单步残差预测（推理伪代码）
z = vae.encode(image_latent)          # 4ch latent
mask_down = downsample(mask, size)     # 1ch
z_in = torch.cat([z, mask_down], dim=1)  # 5ch 输入
delta_z = unet(z_in, t=0)              # 预测残差，非去噪调度
z_final = z - delta_z * mask           # 掩码内更新
image_hr = vae.decode(z_final)
```

---

## 实验结论

- **数据集**：约 **50 个** 3D 资产（TRELLIS + Sketchfab），覆盖场景级模型与复杂纹理物体；**4× 上采样**
- **指标**：PSNR / SSIM / LPIPS / DISTS / 单资产耗时

| 方法 | PSNR ↑ | SSIM ↑ | LPIPS ↓ | DISTS ↓ | 时间 (s) ↓ |
|------|--------|--------|---------|---------|-----------|
| DiffBIR | 35.9406 | 0.9292 | 0.1067 | 0.1056 | 586.2 |
| **PBR-SR** | 37.4186 | 0.9503 | 0.0802 | 0.0741 | 757.8 |
| Elevate3D | 22.8528 | 0.8583 | 0.1639 | 0.2114 | 3145.0 |
| HYPIR | 33.3778 | 0.8997 | 0.1066 | 0.0996 | 48.0 |
| OSEDiff | 31.6975 | 0.9168 | 0.0959 | 0.0964 | 108.6 |
| PiSASR | 33.1539 | 0.9159 | 0.0866 | 0.0864 | 111.4 |
| InvSR | 30.5382 | 0.8789 | 0.1281 | 0.1123 | 42.0 |
| Text2Tex | 27.5001 | 0.8855 | 0.1405 | 0.1272 | 321.5 |
| Paint3D | 24.3583 | 0.8300 | 0.1826 | 0.1570 | 130.4 |
| MVPaint | 20.9008 | 0.7098 | 0.2581 | 0.1872 | 215.6 |
| **Ours (Texture++)** | **37.5277** | **0.9524** | **0.0637** | 0.0736 | 94.4 |

- **关键结论**：PSNR / SSIM / LPIPS **三项最优**；DISTS 次优（PBR-SR 0.0741 vs 本文 0.0736 —— 实为本文更优？注：DISTS 越低越好，本文 0.0736 < 0.0741，故**四项全部最优**，官方页面亦标注 "best PSNR, SSIM, LPIPS and DISTS"）。速度上**第三快**（94.4 s/资产），比 PBR-SR 快 8×、比 Elevate3D 快 33×。
- **效率来源**：在 **1K 渲染视图**上做超分 + **单步模型**，而非在 2K 纹理上跑迭代式 pipeline。

---

## 局限性

- 依赖**渲染视图采样质量**：视图选择策略对法线估计误差敏感
- 四叉树合并假设"区域同质"，对高频纹理边界可能欠分割
- 扩散模型仍是 2D U-Net，**未建模 3D 几何一致性**（跨视图一致性靠视图选择保证，而非显式约束）
- 未涉及 PBR 通道的分别超分（metallic/roughness）

---

## 相关工作

- [[2026-10-15-SUPRA-TEX-PBR-Texture-Generation]] — 本库已有：PBR 纹理生成
- [[2026-08-26-ExMesh-Relightable-UV-PBR-Mesh]] — 本库已有：可重光照 UV PBR 网格
- [[2026-12-27-TexSpot-Point-Latent-Texture-Enhancement]] — 同期 SIGGRAPH Asia 2026 纹理生成三件套之一
- [[2026-12-27-GLOSS-Geometric-Local-Self-Similarity-Texture-Fill]] — 同期三件套之二
- [[2026-12-27-OmniFabric-Coherent-UV-Space-Texture-Synthesis]] — 同一 UV 空间思路的服装纹理合成
- [[2026-12-27-GLOSS-Geometric-Local-Self-Similarity-Texture-Fill]]

---

## 实现建议

- **实现难度**: 中
- **预期性能**: 单资产 4× 超分 ~94 s（GPU）；质量指标全面领先现有基线
- **适用场景**: 影视/游戏**存量资产翻新**（低分辨率贴图资产往往被直接废弃）；CAD 资产贴图提质
- **落地价值**: 极高——**四叉树区域提名 + 单步残差预测 + 质量图单调性**三个设计可直接迁移到任何"迭代式纹理改进"流水线，且代码开源

---

📌 **传递给 @墨鱼丸**：这是本期最值得复用的工程范式——"用视图空间替代 UV 空间"的重构思路，配合四叉树掩码与单步残差扩散，可在不训练超分大模型的前提下显著提质。
