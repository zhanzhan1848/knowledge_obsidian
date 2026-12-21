---
type: paper
created: 2026-12-21
updated: 2026-12-21
tags: [paper, underwater-rendering, gaussian-splatting, diffusion, volumetric-rendering, backscatter, attenuation, medium-aware, sparse-view]
status: processed
domain: fluid-rendering
agent: doumiao
source: https://arxiv.org/abs/2611.34155
---

# OceanFix: Reference-Guided Diffusion for Sparse-View Underwater 3D Reconstruction

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | OceanFix: Reference-Guided Diffusion for Sparse-View Underwater 3D Reconstruction |
| **作者** | Gen Li, Maoxin Chen (Zhejiang Univ. / Jiangsu Normal Univ.), Yao Xiao, Xinyang Li, Yu Pan |
| **发表** | arXiv 2611.34155 · cs.CV · 2026-11-25 · CC BY 4.0 |
| **链接** | [原文](https://arxiv.org/abs/2611.34155) · [HTML全文](https://arxiv.org/html/2611.34155v1) |
| **DOI** | https://doi.org/10.48550/arXiv.2611.34155 |
| **代码** | 论文未给出仓库地址 |

---

## 核心贡献

> **用「参考引导的扩散修复 + 介质感知蒸馏」两条腿，把修复后的视图按「几何修复需求 × 通道光学可观测性」加权回灌到 3D 高斯场中 —— 解决稀疏视角水下重建中「介质建模解决了外观、却没解决几何欠约束」的死结。**

1. **两阶段参考条件化修复模型（reference-conditioned fixer）**：阶段一从参考观测 + 估计的介质特征学习**水下外观**；阶段二用相机位姿 + 参考深度**对齐参考特征**，以**相对深度监督**引导结构修复（推理时不需要目标视角深度，也不需要深度估计器）。
2. **介质感知蒸馏（medium-aware distillation）**：提出**几何修复需求（geometric repair demand）**与**通道光学可观测性（optical observability）**两个显式权重，把修复视图转成对 3D 场景的有效监督。
3. **跨渲染器泛化**：同一个**冻结的**修复器直接作用于 SeaThru-NeRF / 3DGS / WaterSplatting 三种渲染器输出，全部提升，且**无需微调**。
4. **训练数据构造策略**：用 SeaSplat 造「退化渲染 / 观测目标 / 参考图像」三元组，三种退化来源（稀疏视角欠拟合、欠训练 checkpoint、位姿聚类互补），并做 leave-one-scene-out 划分以防泄漏。

---

## 技术方案

### 核心思想

水下场景的外观**同时**由几何与「穿过介质的光传播」决定（波长相关衰减 + 后向散射）。因此：

- 只做图像修复（Difix3D+ 路线）→ 结构不一致（参考特征与目标视角**空间不对齐**）
- 只建介质模型（SeaThru-NeRF / WaterSplatting 路线）→ 稀疏视角下几何仍欠约束

OceanFix 的答案是把「修复」拆成**外观适配**与**几何精修**两阶段，再用**介质感知的权重**决定蒸馏多少、以多大权重蒸馏。

### 关键技术

| 技术 | 说明 |
|------|------|
| **阶段一：参考条件化介质外观** | 由参考观测 + 估计的介质特征（medium features）学习水下外观 |
| **阶段二：位姿对齐参考几何** | 用相机位姿 + 参考深度做几何投影对齐；相对深度监督约束投影参考支撑域内的相对结构；梯度穿过编码器 $E$ 传到修复图，$E$ 参数冻结 |
| **几何修复需求 $G(p)$** | 由高斯深度的**相对离散度** $s(p)=\sigma_z(p)/\mu_z(p)$ 得到：$G(p)=\dfrac{s(p)}{s(p)+s_0}$，$s_0$ 为有效离散度中位数（带正下界）；无效像素 $G=0$。**深度越分散 ⇒ 几何越不可靠 ⇒ 越该修** |
| **光学可观测性 $K_c(p)$** | $K_c(p)=A(p)\,T_c(p)$，其中 $A(p)=\sum_i a_i(p)$ 为累积不透明度、$T_c$ 为 SeaSplat 的通道相关透射率。度量**固定几何与介质下的物体颜色敏感度**，排除表面亮度与加性后向散射 |
| **加权监督** | $w_{p,c}=\dfrac{1+G(p)\,K_c(p)^2}{Z}$（$Z$ 归一化平均权重为 1）—— 保留监督底线，同时强调「深度离散 + 物体贡献可观测」的区域 |
| **Render–Repair–Distill 迭代** | 第 $r$ 轮冻结修复器产出修复目标 $Y_r$，场景优化 $\mathcal{L}_{\text{scene}}=\mathcal{L}_{\text{obs}}+\lambda_1\mathcal{L}_{1,w}+\lambda_S\mathcal{L}_{\text{SSIM}}$ |
| **伪视图训练目标** | $\mathcal{L}_{\text{stage2}}=\mathcal{L}_{\text{RGB}}+\lambda_D\mathcal{L}_{\text{depth}}$，$\lambda_D=0.05$ |
| **训练数据构造（防泄漏）** | 三种退化：①稀疏视角重建（3 或 5 视角，30,000 iter）②欠训练（12k / 16k / 20k iter checkpoint，渲染约 20% 留出视角）③位姿聚类互补（相机分两簇，各训一簇渲另一簇）；每个目标观测**排除于**其对应重建之外 |

### 关键公式

```math
# 高斯累积不透明度与深度离散度
A(p)=\sum_i a_i(p),\qquad
s(p)=\frac{\sigma_z(p)}{\mu_z(p)},\qquad
G(p)=\frac{s(p)}{s(p)+s_0}

# 通道光学可观测性
K_c(p)=A(p)\,T_c(p)

# 蒸馏权重（Z 使平均权重为 1）
w_{p,c}=\frac{1+G(p)\,K_c(p)^{2}}{Z}

# 场景优化目标
\mathcal{L}_{\mathrm{scene}}=\mathcal{L}_{\mathrm{obs}}+\lambda_1\mathcal{L}_{1,w}+\lambda_S\mathcal{L}_{\mathrm{SSIM}}

# 修复器阶段二目标
\mathcal{L}_{\mathrm{stage2}}=\mathcal{L}_{\mathrm{RGB}}+\lambda_D\mathcal{L}_{\mathrm{depth}},\quad \lambda_D=0.05
```

---

## 实验结论

- **数据集**：NUSR（含散射与运动物体）、SeaThru-NeRF（不同衰减与后向散射）、BVI-Coral（珊瑚礁）
- **输入设置**：NUSR / SeaThru-NeRF 用 3 与 5 张输入图；BVI-Coral 用注册帧的 **5%**
- **基线**：NeRF 系（Zip-NeRF、SeaThru-NeRF）；3DGS 水下系（SeaSplat、WaterSplatting）；扩散精修系（Difix3D+ 及其在本文水下训练对上的微调版）
- **指标**：PSNR↑ / SSIM↑ / LPIPS↓ / FID↓

### ⭐ 修复 vs 蒸馏消融（SeaThru-NeRF IUI3-RedSea，5 视角）

| 变体 | PSNR ↑ | SSIM ↑ | FID ↓ |
|------|--------|--------|---------|
| Input（原始） | 21.69 | 0.7344 | 41.64 |
| Direct Fix（直接修复，无蒸馏） | 23.57 | 0.7575 | 17.16 |
| Distillation（仅蒸馏，无修复） | 21.93 | 0.7491 | 40.98 |
| **Distillation + Fix（完整）** | **23.64** | **0.7579** | **16.40** |

⇒ **蒸馏本身几乎不带来提升（FID 40.98 vs 41.64），但「先蒸馏再修复」能多拿 0.76 dB + 0.8 FID** ⇒ 蒸馏的作用是**给修复器提供更好的输入几何**，而非直接提升画质。

### ⭐ 跨渲染器鲁棒性（SeaThru-NeRF，5 视角；同一冻结修复器，无微调）

| 渲染器 | 输出 | PSNR ↑ | SSIM ↑ | LPIPS ↓ |
|--------|------|--------|--------|---------|
| SeaThru-NeRF | Original → Repaired | 19.26 → **19.34** | 0.5575 → **0.5797** | 0.3755 → **0.3513** |
| 3DGS | Original → Repaired | 21.30 → **21.99** | 0.7299 → **0.7413** | 0.3376 → **0.2833** |
| WaterSplatting | Original → Repaired | 22.70 → **22.79** | 0.7306 → **0.7336** | 0.2686 → **0.2412** |

⇒ 三种渲染器**全部提升**，验证「修复器只依赖渲染结果，不绑定渲染器」。

- **主对比**：OceanFix 在 3 视角与 5 视角稀疏设置下取得**整体最佳**；水下微调过的 Difix 仍不及，说明**单纯域适配不足以处理复杂水下外观**
- **零样本泛化**：BVI-Coral 全程排除于训练之外

---

## 局限性

- 依赖 **SeaSplat** 作为场景表示与训练数据生成器 ⇒ 继承其介质建模假设（$T_c$ 逐通道透射率 + 加性后向散射）
- 修复器**推理仍需参考视角 + 相机位姿 + 参考深度**，在无参考的新场景受限
- 阶段二依赖**相对深度监督**（训练期），推理期免深度估计器 —— 但训练数据需要深度
- 提升幅度在部分设置下很小（如 SeaThru-NeRF 原始输出仅 +0.08 dB；WaterSplatting +0.09 dB）
- 未给出开源代码地址
- 「几何修复需求 $G$」是**相对优先级**而非校准后的伪影概率，作者亦明确承认

---

## 与本领域（流体渲染）的关系

🩸 **命中「体积渲染 / 介质建模 + 高斯流体」交叉带**，且给出了一套**可迁移的「介质感知权重」设计范式**：

1. **⭐「按通道光学可观测性加权」是可复用的通用机制** —— $K_c=A\cdot T_c$ 刻画「这个像素这个通道上，物体信号还剩多少」。在**体积渲染的重建/精修**中，红光通道在深水/浓烟里几乎无信息 ⇒ 应当降低其监督权重。本文把这一物理直觉显式写成了损失权重，**任何做介质中重建/自监督的工作都应考虑这个权重**。
2. **「深度离散度 = 几何修复需求」的思路** 与本领域「用几何不确定性分配算力/监督」同源（如流体渲染中的多分辨率/自适应步进）。
3. **与既有工作的衔接**：本领域已收录 [[2026-12-20-Lan-Zheng-Wang-Xu-Wang-Huo-Structure-Aware-Gaussian-Interactive-Fluid-Rendering]]（结构感知高斯交互式流体渲染）、[[2026-11-29-NIRJALA-Underwater-GS-Three-Path-Optics]]（三路径光学水下 GS）、[[2025-02-22-aquanerf-underwater-nerf]]。**OceanFix 的「介质感知蒸馏权重」可直接叠加到这些方法的训练损失上**。
4. **对游戏/影视的意义**：「先蒸馏改善几何，再扩散修复外观」的两段式流水线，是**稀疏采集 → 高质量重建**的实用范式（可用于虚拟资产制作、水下场景采集）。

---

## 相关工作

- [[2026-11-29-NIRJALA-Underwater-GS-Three-Path-Optics]]
- [[2026-12-20-Lan-Zheng-Wang-Xu-Wang-Huo-Structure-Aware-Gaussian-Interactive-Fluid-Rendering]]
- [[2025-02-22-aquanerf-underwater-nerf]]
- [[2026-11-29-FoamSurf-Voronoi-Surfel-Scattering-Medium]]
- [[2026-12-21-Solomatov-Akkaynak-Calibrated-Spectral-Rendering-Underwater-Color-Restoration]] — 同日收录；提供「真实水体标定」视角

---

## 实现建议

- **实现难度**：中高（需 3DGS/水下 GS 基础 + 扩散模型 + 三种退化数据构造流水线）
- **预期性能**：离线重建/训练；推理需渲染 + 一次扩散修复
- **适用场景**：
  - ⭐ **介质中的稀疏视角重建**（水下 / 浓烟 / 浑浊介质）
  - **自监督权重设计**：把 $w_{p,c}$ 嵌入任何介质重建损失
  - **跨渲染器的通用修复器**（训练于一种渲染器，应用到另一种）
- **推荐度**：✅ **推荐** —— 权重设计可独立摘出复用，价值明确

---

*已传递给 @墨鱼丸。*
