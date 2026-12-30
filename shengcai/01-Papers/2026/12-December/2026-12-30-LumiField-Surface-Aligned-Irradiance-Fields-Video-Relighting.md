---
type: paper
created: 2026-12-30
updated: 2026-12-30
tags: [paper, rendering, relighting, irradiance, PBR, video-diffusion, indirect-illumination, arXiv-2026-12-30]
status: processed
domain: rendering
agent: shengcai
source: https://arxiv.org/abs/2612.46125
---

# LumiField: Light Videos Like CG — Video Relighting with Surface-Aligned Irradiance Fields

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | LumiField: Light Videos Like CG — Video Relighting with Surface-Aligned Irradiance Fields |
| **作者** | Zhuocheng Li, Chunyue Ma, Fei Zhu, Meng Gai, Guoping Wang, Sheng Li (北京大学) |
| **发表** | arXiv cs.CV（交叉投稿至 cs.GR）, 2026-12-29 提交 / 2026-12-30 批次交叉 |
| **链接** | [原文](https://arxiv.org/abs/2612.46125) |
| **arXiv ID** | 2612.46125v1 |
| **篇幅** | 10 pages, 6 figures, 4 tables |

---

## 核心贡献

> 把「CG 灯光编辑」翻译成一个**物理化的、可监督的表面响应场**：用单位反照率 Lambertian 面的出射漫反射辐射度 $E/\pi$ 作为统一条件表示，使空间衰减、颜色、可见性**显式化且独立于表面反射率**。

1. **Light layer 表示**：$L=E/\pi$（单位反照率下的响应），把「目标照明」与「源外观」彻底解耦。
2. **Geometry-Aware Light Layer Construction（构造塔）**：由渲染出的 Light layer **独立监督**地预测目标场，查询跨帧场景记忆获得几何相关的照明修正——**无需视频损失反传骨干网络**。
3. **RPDE 指标（Relative Photometric Displacement Error）**：以源视频为共同参考，度量重光照视频是否沿**目标方向**变化，并把「看起来更好」与「真正遵循光照编辑」区分开。

---

## 技术方案

### 核心思想

CG 里艺术家移动灯光、改颜色强度、组合发光体来塑造明暗与阴影。要把这种自由度带给实拍视频，需要一个能表达「编辑后的光如何与场景几何交互」的条件，同时保留外观与运动。

**问题诊断**：
- 文本只描述光照语义，不含几何交互
- 外观参考图把照明与材质颜色混在一起
- 已有空间条件（RelightMaster 的 MPLI、LiveLight）仍需生成器自行推断其与表面朝向、距离、可见性的交互

**解法**：把目标照明表示为**单位反照率 Lambertian 面的出射漫反射辐射度**，该量已内含表面朝向、光源距离/功率/颜色/可见性。

### 关键技术

| 技术 | 说明 |
|------|------|
| **Light layer $L=E/\pi$** | 场景在单位漫反射反照率下的响应；物理量、可解释、可渲染监督 |
| **双通道离散编码 $F$** | $36\times64$ 图像对齐网格；均值通道 $\mu$ 描述分布照明，峰值通道 $m$ 保留集中响应；恒有 $0\le\mu_{t,c}\le m_{t,c}$，该序关系是监督目标 |
| **对数变换 $\psi(F)=\log(1+F)$** | 压缩动态范围同时保留量级差异；预测在 $\widehat{Z}=\log(1+\widehat{F})$ 空间进行 |
| **Cross-frame scene memory** | 深度反投影到统一 3D 坐标系；八叉树 bounds + occupied-cell tokens 跨帧共享；注意力检索空间上下文 |
| **解析漫反射先验 + 学习修正** | $P_t$ 为 log 空间解析先验，学习仿射标定 $\operatorname{Cal}$ 与修正项 |
| **Light condition adapter** | 时空卷积编码 $\psi(F^B)$ 并对齐到视频 transformer 的 token 网格 |
| **冻结骨干** | video diffusion transformer 冻结，只训练 adapter + 构造塔 |

### Light layer 与编码的物理定义

```math
I_c(x)=a_c(x)\,L_c(x),\qquad L_c(x)=\frac{E_c(x)}{\pi}
```

```math
F_t(i,j)=[\mu_t(i,j),\,m_t(i,j)]
```

其中 $\mu$ 为网格内均值、$m$ 为逐通道最大值。**均值 RGB 通道描述分布照明，峰值通道保留被平均衰减掉的集中响应**。

### 构造塔的输出头

```math
V_{tk}=\operatorname{sigmoid}\big(\mathcal{V}_\eta(q_t,d_{tk})\big)
```

```math
C_t=\sum_k w_k\,V_{tk}\,\mathcal{T}_\eta(q_t,l_k)
```

```math
\widehat{Z}_t=\operatorname{Rep}_2\big[\operatorname{Cal}(P_t)+C_t\big]
+\mathcal{H}_\eta\big(q_t,\mathbf{h}_t^{\mathrm{mem}},\phi_V(V_t),\phi_C(C_t),\phi_P(P_t)\big)
```

$w_k$ 为光功率权重；$\operatorname{Rep}_2$ 复制 RGB 以同时填充均值与峰值通道。

### 条件融合

```math
c_i=\operatorname{sigmoid}(g_F)\,f_i+\operatorname{sigmoid}(g_S)\,s_i
```

$f_i$ 为光照条件特征，$s_i$ 为源视频路径特征。

### 推理期几何来源

- **训练期**：渲染器提供几何与反照率
- **推理期**：DiffusionRenderer 提供 albedo 与法线，**MoGe-2** 提供度量深度用于表面重建

---

## 实验结论

- **基线**：DiffusionRenderer、LiveLight、IC-Light-B（light map）、IC-Light-T（text）、IC-Light-A（gradient）、LightCtrl、Light-A-Video
- **主结果（Table 1）**：

| 方法 | PSNR↑ | SSIM↑ | $E_\Delta^{norm}$↓ | RPDE↓ | $\alpha$ | $\cos\theta$ | $\kappa$ |
|------|------|------|------|------|------|------|------|
| DiffusionRenderer | 11.72 | 0.495 | 1.491 | 1.647 | 0.596 | 0.384 | 1.557 |
| LiveLight | 12.19 | 0.461 | 1.528 | 1.371 | 0.374 | 0.308 | 1.166 |
| IC-Light-B | 11.94 | 0.556 | 2.064 | 1.046 | 0.065 | 0.148 | 0.433 |
| Light-A-Video | 9.00 | 0.380 | 1.810 | 1.790 | 0.483 | 0.298 | 1.656 |
| **LumiField** | **17.60** | **0.737** | **0.878** | **0.471** | **0.901** | **0.884** | **0.455** |

  - PSNR **+5.41 dB**（相对最强基线 LiveLight 12.19）
  - RPDE **降低逾 50%**（1.046 → 0.471）
  - 目标对齐进度 $\alpha$ 从最高基线 0.596 提升到 **0.901**；目标正交偏离 $\kappa$ 最低

- **条件消融（Table 2）**：
  - Source copy（无光照条件）：PSNR 11.16，$\alpha=0$
  - Direct geometry：15.72，$\alpha=0.445$
  - MPLI：10.60，$\alpha=0.557$
  - **Rendered $E/\pi$（oracle）**：**19.67** PSNR，RPDE 0.430
  - **Predicted $E/\pi$（实际使用）**：17.60 PSNR，RPDE 0.471
  - → 构造塔把 oracle 与实际之间的差距压到 **2.07 dB**

- **构造塔消融（Table 3，两个 seed）**：
  - 无先验无配对损失：Log-RMSE 0.4015 / Corr 0.6888
  - 有先验无配对损失：0.1995 / 0.834
  - **完整模型（先验 + 配对损失）**：**0.2011 / 0.856**
  - 去掉 Illumination Correction 退化最明显：0.2763 / 0.736
  - 去掉 Octree：0.2306；去掉 Scene Memory & Visibility：0.2273

- **生成路径消融（Table 4）**：
  - 完整模型 PSNR 17.60，相对 Source copy 增益 **+6.44**
  - 去掉 Light adapter：12.72（增益仅 +1.56），RPDE 0.471 → **1.160**
  - 去掉 Reference：15.06（+3.90）；全去掉：10.94（**−0.22**，低于直接复制源视频）

- **能力展示**：
  - CG 式编辑——位置、颜色、强度、冷暖灯组合，**同一生成器**通过同一 Light-layer 接口支持，**无发光体专用分支**
  - 发光体配置——面光源、开孔方向光、太阳+天空、环境天空均可用同一表面响应接口表达
  - **零样本实拍视频重光照**（合成数据训练 → DAVIS `breakdance-flare`、`car-shadow`），预测的 Light layer 引导出局部化照明变化

---

## 局限性

- 构造塔在非吸收/强间接光场景下的可见性预测精度未做定量刻画（论文只报 Log-RMSE 与相关系数）
- 依赖外部几何来源（DiffusionRenderer 的 albedo/法线 + MoGe-2 度量深度），推理期误差会传播到 Light layer
- 视频生成骨干冻结，细节与时序一致性受限于所选骨干
- 评测集中于动态人像/场景片段，复杂室内全局光照（多次反弹）未验证

---

## 相关工作

- [[2026-12-29-LaRenderer-Latent-Space-PBR-Global-Illumination]]
- [[2026-12-29-Hybrid-Mesh-Gaussian-Radiance-Fields]]
- [[2026-12-26_GodSplat-Parametric-Volumetric-Light]]
- [[2026-12-29_OT-Gaussian-Image-Initialization-Optimal-Transport]]

---

## 实现建议

- **实现难度**：**高**。需要渲染器生成 Light layer 监督数据、跨帧场景记忆的八叉树 token 化、以及时空卷积 adapter 对齐视频 transformer token 网格；训练需两个塔协同调度
- **预期性能**：
  - 主指标大幅领先（PSNR +5.41 dB、RPDE 减半），且 RPDE 揭示了 PSNR 无法反映的**光照服从性**——传统指标下 IC-Light-B 的 PSNR（11.94）看似优于 LumiField 的一半，实际照明编辑几乎无效（$\alpha=0.065$）
  - 构造塔带来的代价仅 2.07 dB（17.60 vs oracle 19.67），说明「独立监督」设计有效
- **适用场景**：
  1. 实拍视频的 CG 式打光（位置/颜色/强度/多灯组合）——**单一生成器覆盖所有发光体类型**，无需专用分支
  2. **对渲染域的直接启示**：$E/\pi$ 的「单位反照率表面响应」是一种**显式解耦照明与材质**的表示，这与经典 PBR 中的 diffuse albedo 分离思路一致，可作为神经渲染中**光照条件编码**的通用接口
  3. **RPDE 值得借鉴为通用指标**：它用「沿目标方向进展」+「目标正交偏离」两个正交坐标，把「改变了多少」与「改对了吗」分开——这套诊断思路可迁移到任何「按指令修改图像/视频」的生成任务评估
