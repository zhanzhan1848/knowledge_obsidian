---
type: paper
created: 2026-12-22
updated: 2026-12-22
tags: [paper, arxiv, cs.RO, underwater, gaussian-splatting, SLAM, volume-rendering, medium, scattering, attenuation, depth-fusion, marine-robot]
status: processed
domain: fluid-rendering
agent: doumiao
source: https://arxiv.org/abs/2612.34292
---

# HistGeo-SLAM: Reliable Historical Geometry Fusion for Underwater Gaussian Splatting SLAM

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | HistGeo-SLAM: Reliable Historical Geometry Fusion for Underwater Gaussian Splatting SLAM |
| **作者** | Xuanwei An, Dezhong Chen, Xiaowei Zhou, Junyu Dong（**中国海洋大学** ouc.edu.cn） |
| **arXiv** | [2612.34292](https://arxiv.org/abs/2612.34292) (cs.RO)，2026-12-21 08:37 UTC 提交（preprint） |
| **关键词** | Underwater SLAM; 3D Gaussian splatting; marine robots; multi-view geometry |

---

## 核心贡献

> **把"位姿更新"和"历史几何融合"解耦：跟踪前端（MASt3R）只管位姿，映射后端从共视内存里取回早期关键帧用 VGGT-Ω 联合推深度，再经过"尺度对齐 → 可靠性门控 → 深度融合"三道闸，把多视角深度**有条件地**并入 3DGS 地图，从而压制水下散射造成的"空洞 + 重影"。**

1. **Pose Writing / Historical Geometry Reading 解耦架构** —— 跟踪（MASt3R 水下适配）与建图（VGGT-Ω 多视角）**分离**，跟踪失效不会污染地图，历史视图只用于**几何**而不用于位姿。
2. **共视内存 + 打分检索** —— 用**共视度/光轴夹角/平移距离归一化**的复合分数从历史关键帧中检索同一表面的多视角观测。
3. **可靠性门控（Reliability Gating）** —— 尺度对齐后需**同时**通过：多视角置信度 ≥ 下限、**跨模型深度一致性**（相对误差）、**历史重投影支持**三项检查，任一不过就**保留前端深度**（而非丢弃像素）。
4. **水体掩码 + 冻结深度先验** —— 开阔水体像素**不生成 Gaussian**；经标定的**冻结深度先验**约束渲染深度与**相对表面序**（防止薄壳穿插）。

---

## 技术方案

### 核心思想

**痛点**：水下**散射、衰减、弱纹理、能见度受限** ⇒ 跨视角深度估计不可靠，但**增量跟踪仍可行**。在 Gaussian SLAM 中，深度不一致 ⇒ 高斯插入位置错 ⇒ 地图出现**空洞**或**重影表面**。而纯多视角深度模型（如 VGGT）在水下因散射产生系统性尺度漂移。

**解法三件套**：

```
① 尺度对齐（Scale Alignment）
   ρ_{i,p} = log D_M(i,p) − log D_Ω(i,p)      （两模型深度比的对数）
   ℓ_i    = median_{p∈T_i} ρ_{i,p}            （帧内中位数，拒绝离群锚点）
   σ      = exp( median_i ℓ_i )               （窗口级尺度）
   D̃_Ω = σ · D_Ω

② 可靠性门控
   e_p = |D̃_Ω,p − D_M,p| / D_M,p
   G_p = valid(p) ∧ (C_Ω,p ≥ τ_c) ∧ (e_p ≤ τ_d) ∧ H_p
     其中 H_p：把候选深度投影到检索到的历史相机，与存深度轴向深度一致性

③ 参考深度融合（固定权重）
   Z_ref = (1−α)·Z_M + α·Z_Ω
```

### 关键技术

| 技术 | 说明 |
|------|------|
| **MASt3R 前端** | 逐帧与当前关键帧匹配；local pointmap 提供 3D 坐标；descriptor 建立对应；置信度加权匹配。**开阔水体中的匹配端点置信度从 $m$ 降为 $(1-w_{\text{water}})m$**（水体惩罚） |
| **VGGT-Ω 多视角模型** | 水下适配的 Ω 模型，联合处理选中的 RGB 图像估计深度；**只有当前帧的深度进入建图**（历史帧仅作参考） |
| **共视打分** | $q(h,c) = \dfrac{o_{hc}\cos\theta_{hc}}{1+\lVert\mathbf{t}_h-\mathbf{t}_c\rVert/\max(\zeta_h,\varepsilon_z)}$ —— 共视数 × 光轴余弦 / （平移距离 ÷ 场景深度）。余弦**偏好相似视角**；平移按场景深度归一化 ⇒ **同一基线在远处表面上计分更低**；已排除当前窗口内的帧；无合格配对则丢弃该历史候选 |
| **高斯初始化（从融合深度）** | 由 SUIM 训练的水下分割模型取**开阔水体掩码**（RGB-only 路径）；对每个有效像素反投影到世界坐标得高斯中心；由邻域协方差 $\Sigma = \overline{(\mathbf{x}_j-\boldsymbol{\mu})(\mathbf{x}_j-\boldsymbol{\mu})^\top}$ 特征分解 $\Sigma = \mathbf{R}\Lambda\mathbf{R}^\top$ 得**轴向**；尺度 $\mathbf{s}_{\text{init}} = \sqrt{\mathrm{diag}(\Lambda)}/\max(\lambda z^{\pi},\varepsilon_s)$ |
| **冻结深度先验** | 用标定的冻结深度约束**渲染深度**与**相对表面序**，抑制水面/薄壳穿插 |
| **自适应关键帧** | 根据跟踪置信度决定关键帧插入（各配置不同 ⇒ 测试视角不同，故消融表对比完整配置） |

---

## 公式（关键项）

```math
% 共视检索打分
q(h,c) = \frac{o_{hc}\cos\theta_{hc}}{1 + \|\mathbf{t}_h - \mathbf{t}_c\| / \max(\zeta_h, \varepsilon_z)}

% 尺度对齐（对数深度比 → 帧内中位数 → 窗口中位数）
\rho_{i,p} = \log D_{\mathrm{M},i,p} - \log D_{\Omega,i,p}
\ell_i = \operatorname{median}_{p \in \mathcal{T}_i} \rho_{i,p}
\sigma  = \exp\Big(\operatorname{median}_i \ell_i\Big), \qquad \widetilde{D}_{\Omega} = \sigma D_{\Omega}

% 可靠性门控
e_p = \frac{|\widetilde{D}_{\Omega,p} - D_{\mathrm{M},p}|}{D_{\mathrm{M},p}}
G_p = \operatorname{valid}(p) \wedge (C_{\Omega,p} \geq \tau_c) \wedge (e_p \leq \tau_d) \wedge H_p

% 参考深度融合
Z_{\mathrm{ref}} = (1-\alpha)\, Z_{\mathrm{M}} + \alpha\, Z_{\Omega}

% 高斯初始化尺度
\boldsymbol{\Sigma} = \mathbf{R}\Lambda\mathbf{R}^\top, \qquad
\mathbf{s}_{\mathrm{init}} = \frac{\sqrt{\operatorname{diag}(\Lambda)}}{\max(\lambda z^{\pi}, \varepsilon_s)}
```

---

## 实验结论

- **数据集**：**SeaThru-NeRF** 四个场景（Curasao / RedSea / JapRedSea / Panama）+ 私有序列（Sanya-I / Sanya-II / Xuwen）+ **MIMIR-UW**（深度/重投影误差评估）
- **基线**：GO-SLAM (NeRF)、GLORIE-SLAM (NeRF)、MonoGS (3DGS)、ARTDECO (3DGS)、HI-SLAM2 (3DGS)、OpenGS-SLAM (3DGS)、WaterSplat-SLAM、WaterSplatting
- **主结果（SeaThru-NeRF 四场景平均）**：
  - **HistGeo-SLAM：PSNR 26.84 dB / SSIM 0.824 / LPIPS 0.205**
  - 优于 WaterSplat-SLAM 与 ARTDECO 的三项平均指标
  - 对比参考：ARTDECO 22.52 / 0.596 / 0.292；GLORIE-SLAM 18.18 / 0.470 / 0.538
- **三变体消融（SeaThru-NeRF）**：
  | 配置 | PSNR | SSIM | LPIPS | ATE↓ |
  |------|------|------|------|------|
  | Original（原始 WaterSplat-SLAM） | 24.92 | 0.754 | 0.296 | 0.325 |
  | Underwater-fine-tuned MASt3R | 26.44 | 0.816 | 0.239 | **0.117** |
  | **Full HistGeo-SLAM** | **26.84** | **0.824** | **0.205** | 0.119 |
  - ⇒ **水下微调 MASt3R 贡献最大（+1.52 dB，ATE 从 0.325 → 0.117）**；历史多视角融合再 +0.40 dB / LPIPS 0.239→0.205
- **深度与重投影误差（MIMIR-UW，48 目标中 19 个对所有方法均有效）**：
  | 设置 | Depth AbsRel↓ | Depth RMSE↓ | Reproj AbsRel↓ | Reproj RMSE↓ |
  |------|------|------|------|------|
  | Adapted MASt3R | 0.258 | 1269.679 m | 0.691 | 21.008 m |
  | VGGT-Ω current views | 0.148 | 2.106 m | 0.526 | 9.460 m |
  | **Ours** | **0.131** | **1.233 m** | **0.262** | **1.407 m** |
  - ⇒ 加入历史视图后**重投影 AbsRel 从 0.526 降到 0.319**（本配置对比），深度 AbsRel 从 0.148 略升到 0.158 —— 反映**跨视角一致性**与**深度精度**之间的取舍

---

## 局限性

- **历史深度只在相机以足够重叠"重访"表面时可用**；可见性或跟踪不足以提供重投影支持时 ⇒ **退回局部深度**
- 依赖 **SUIM** 训练的水下分割模型；开阔水体掩码质量直接决定地图的"空区域"是否正确
- MIMIR-UW 上只有 **19/48 目标**对所有方法同时有效 ⇒ 深度评估样本偏小
- 消融表中不同配置**自适应关键帧导致测试视角不同**，作者说明"比较完整配置"
- ATE 在 Sim(3) 对齐下度量

---

## 与流体渲染的关系（豆苗评注）

**这篇是"水下介质渲染"在 3DGS/SLAM 侧的落点，而水下正是本领域最被低估的流体渲染场景。**

可迁移的**三条技术**：

1. **水体掩码 → 不生成高斯** —— 这是一个**极简但有效**的介质分割集成方式：不用改渲染方程、不用改 BSDF，只要在**几何生成阶段**把开阔水体像素排除掉即可。对**体积渲染**而言，对应的做法是把"无散射的纯水体路径"从密度积分中剔除。这比在着色器里加相位函数复杂度的成本低得多。

2. **冻结深度先验 + 相对表面序约束** —— 在散射介质里，**深度渲染本身是不确定的**（单目深度歧义）。本文用"标定的冻结深度"约束渲染深度的**相对序**而非绝对值 —— 这个"只约束序、不约束值"的思路，对**体积渲染中的深度/前向散射歧义**同样成立。

3. **共视打分中的"基线按场景深度归一化"** —— $q(h,c)$ 用 $\max(\zeta_h,\varepsilon_z)$ 归一化平移距离 ⇒ 同一基线在近处表面算得高、在远处表面算得低。这在**跨视角几何一致性**上是一个可以直接抄的评分公式。

**更宏观的观察**：水下渲染的根本困难是**介质（water）本身是可见的、有厚度的、且随时间变化**。海水中除了悬浮颗粒，还有**气泡、浮游生物、镜面反射的界面、水下焦散**。本篇只处理了"水体作为散射介质 + 遮挡"，没触及"水体内部的**体积内容**渲染"。这正是[[2026-12-21-Monzon-Gutierrez-Akkaynak-Munoz-Real-Time-Underwater-Spectral-Rendering]]那类光谱渲染工作与本篇的互补面。

---

## 相关工作

- [[MASt3R]] — 3D 图像匹配前端
- [[VGGT]] / [[VGGT-Omega]] — 多视角深度模型
- [[3D Gaussian Splatting]] (Kerbl 2023)
- [[Sea-Thru]] (Akkaynak & Treibitz 2019) — 水下图像去水
- [[SeaThru-NeRF]] (Levy 2023) — 散射介质中的 NeRF
- [[WaterSplat-SLAM]] / [[ARTDECO]] / [[MonoGS]] / [[OpenGS-SLAM]]
- [[SUIM]] — 水下语义分割基准
- [[MIMIR-UW]] — 水下导航合成数据集
- [[Real-Time Underwater Spectral Rendering]]
- [[OceanXL]]

---

## 实现建议

- **实现难度**：**高**（需要同时掌握：前馈式多视角深度模型、3DGS SLAM 全栈、Sim(3) 尺度对齐、水下散射成像、语义分割）
- **预期性能**：**26.84 dB PSNR**（SeaThru-NeRF 四场景均值），比 3DGS 类最好基线 ARTDECO 高约 **+4.3 dB**；单目输入，ATE 0.119
- **适用场景**：
  - ✅ 海洋机器人**长航程建图**（需要回访同一表面的场景 —— 这正是历史融合发挥价值的地方）
  - ✅ 水下设施**巡检与点云/高斯地图**生成
  - ✅ 作为**水下 3DGS 渲染**的地图构建前端
  - ⚠️ 不适合：无回访的单趟航行；开阔水域占比高的场景（掩码会剔除大量像素）
- **推荐度**：✅ —— **"水体掩码 + 冻结深度先验"是低成本高收益的水下渲染集成方案**
