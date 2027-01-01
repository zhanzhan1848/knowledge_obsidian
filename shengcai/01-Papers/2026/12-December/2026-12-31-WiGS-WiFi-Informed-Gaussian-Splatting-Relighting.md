---
type: paper
created: 2026-12-31
updated: 2026-12-31
tags: [paper, rendering, inverse-rendering, gaussian-splatting, PBR, relighting, Fresnel, polarimetry, 2026]
status: processed
domain: 计算机图形学渲染
agent: shengcai
source: https://arxiv.org/abs/2612.47329
---

# WiGS: WiFi-Informed Gaussian Splatting for Physically Grounded Reconstruction and Relighting

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | WiGS: WiFi-Informed Gaussian Splatting for Physically Grounded Reconstruction and Relighting |
| **作者** | Weiying Chen (Alibaba Group), Hongliang Li (University of Alberta), Hang Li, Zhitang Chen (Huawei Noah's Ark Lab, Canada) |
| **发表** | arXiv cs.CV 2026-12-29 |
| **链接** | [原文](https://arxiv.org/abs/2612.47329) |
| **DOI** | 10.48550/arXiv.2612.47329 |
| **机构** | Alibaba Group / University of Alberta / Huawei Noah's Ark Lab |
| **arXiv ID** | 2612.47329 (2026-12-29) |

---

## 核心贡献

> 把 **RF（射频）材质证据**引入 GS 逆渲染：用**连续 metalness 参数**统一电介质/导体的 Fresnel 响应，配合**可微 Wi-Fi 前向模型**约束材质估计，并用 RF 门控**自适应施加偏振（Stokes）监督**——解决「导体与电介质在有限光照下外观相似」导致的材质歧义与重光照错误。

1. **Conductor-aware Gaussian 渲染器**：用连续 metalness $m^{v}\in[0,1]$ 统一电介质/导体的 Fresnel 反射（RGB 与 Stokes 两条路径），无需预定义材质 mask。
2. **可微 Wi-Fi 前向模型**：RF 响应依赖介电常数/电导率，**与可见光照无关** → 提供独立于 RGB 的材质约束。
3. **RF 条件化偏振门控**：按推断材质**选择性地**施加 Stokes 监督，避免在导体表面引入冲突约束。
4. **合成数据集**：17 个 3DReflecNet 网格 × 2 材质 × 6 混合材质场景，36 视角 + 32 条 Wi-Fi 链路。

---

## 技术方案

### 核心思想

**问题**：基于物理的逆渲染要估计几何、材质、照明以支持重光照。但**导体与电介质在有限光照下外观相似** → 材质估计歧义 → 重光照不准。现有框架用环境贴图捕获复杂光照，在 in-the-wild 场景下**本质欠定且不稳定**。

**解法**：引入 **RF 侧通道**——电磁传播依赖介电常数与电导率，这些是**与可见光照无关的独立物理量**，可作为材质证据。

### 关键技术

| 技术 | 说明 |
|------|------|
| **2D Gaussian surfel** | 中心 + 两条切向轴 + 尺度 + 不透明度 + 材质属性；延迟着色（deferred shading）光栅化出 G-buffer（法线/深度/材质属性） |
| **统一材质参数** | 反照率 $\mathbf{a}\in[0,1]^3$、粗糙度 $r\in[0,1]$、折射率 $\eta$、metalness $m^{v}\in[0,1]$、边缘染色 $\mathbf{g}$ |
| **统一 Fresnel 项** | 电介质 $F_0^{d}(\eta)$ 与导体 $F_0^{c}=\mathbf{a}$ 按 metalness 混合 |
| **GGX 微表面 BRDF** | 延迟 diffuse–specular 着色；漫反射按 $(1-m^{v})$ 加权，镜面用混合后的 $F_0$ |
| **偏振着色** | 遵循 PANDORA / PhyGaP 的电介质偏振反射模型，导体用复折射率 $(n,\kappa)$ 扩展 |
| **可微 Wi-Fi 前向模型** | 从重建几何预测材质相关散射；$\mathcal{L}_{\mathrm{wifi}}$ 耦合光学材质与 RF 观测 |
| **RF 条件化门控** | 有偏振时按推断材质选择性施加 Stokes 监督（$m^{\mathrm{RF}}$ 与渲染 metalness 共同决定） |

### 关键公式

**电介质法向入射 Fresnel 反射率**：

```math
F_{0}^{\mathrm{d}}(\eta)=\left(\frac{\eta-1}{\eta+1}\right)^{2}
```

**统一 Fresnel 项**（metalness 混合电介质/导体）：

```math
F_{0}=(1-m^{\mathrm{v}})\,F_{0}^{\mathrm{d}}(\eta)+m^{\mathrm{v}}\,\mathbf{a}
```

> 漫反射贡献按 $(1-m^{v})$ 加权；导体采用 Gulbrandsen 的 artist-friendly 参数化——反照率 $\mathbf{a}$ 指定法向反射率，边缘染色 $\mathbf{g}$ 通过复折射率 $n+j\kappa$ 决定角度 Fresnel 响应。

**偏振着色分支混合**：

```math
R_{\perp,\parallel}=(1-m^{\mathrm{v}})\,R^{\mathrm{d}}_{\perp,\parallel}(\eta)+m^{\mathrm{v}}\,R^{\mathrm{c}}_{\perp,\parallel}(n,\kappa)
```

**镜面偏振贡献**：

```math
L_{s}\left[1,\rho_{s}\cos 2\psi,-\rho_{s}\sin 2\psi\right]^{\top},
\qquad
\rho_{s}=(R_{\perp}-R_{\parallel})/(R_{\perp}+R_{\parallel})
```

---

## 实验结论

- **数据集**：
  - 合成材质数据集：17 个 3DReflecNet 网格（闹钟、瓶子、刷子、长笛、法槌、吉他、竖琴、储蓄罐、胶带、电话、小提琴等），14 个单物体网格 × 铝/釉面陶瓷 × 2 底色（beige/blue），6 个混合材质场景
  - 每场景 36 视角（31 训练 / 5 held-out）+ 32 条模拟 Wi-Fi 链路
  - 公开基准：SMVP3D（david/snail/squirrel）、RMVP3D（BALL/DOG/FROG），无 RF 测量 → 赋予釉面陶瓷 RF 属性并模拟 Wi-Fi
- **基线**：IRGS、GIR、PhyGaP、NeISF++、PhyGaP+M
- **NVS（训练光照下）**：
  - SMVP3D **25.07 dB**，RMVP3D **26.41 dB**
  - 铝：Ref-Gaussian 28.23 dB，WiGS 25.69 dB；陶瓷：PhyGaP 30.27 dB，WiGS 30.00 dB
  - **关键洞察**：复现观测外观 ≠ 解决材质歧义（各方法材质估计差异明显）
- **重光照 PSNR（held-out 视角）**：

| 方法 | 偏移点光 金属 | 偏移点光 陶瓷 | 均值 | 环境光 金属 | 环境光 陶瓷 | 均值 |
|------|------|------|------|------|------|------|
| IRGS | 16.32 | 14.44 | 15.38 | 16.29 | 15.13 | 15.71 |
| GIR | 14.04 | 11.01 | 12.52 | 14.02 | 12.57 | 13.29 |
| PhyGaP | 13.68 | 20.20 | 16.94 | 14.85 | 21.21 | 18.03 |
| PhyGaP+M | 13.01 | 20.44 | 16.72 | 13.99 | 21.47 | 17.73 |
| WiGS (仅 $\mathcal{L}_{\mathrm{wifi}}$) | 15.95 | 17.73 | 16.84 | 16.34 | 18.69 | 17.52 |
| **WiGS (full)** | 15.86 | **20.15** | **18.01** | 16.31 | 21.13 | **18.72** |

- **暗光照训练（1/8 强度）**：WiGS 仍保持最高均值重光照 PSNR **15.79**（点光）/ **16.29**（环境光）

---

## 局限性

- **涂层与分层材质**：RF 前向模型对涂层/多层材质不适用（作者自述 Appendix A 讨论）
- **RF 测量依赖**：需要 RF 观测；对无 RF 硬件的场景需模拟
- 合成数据集为主（真实 RF + 偏振 + 多视角的联合数据集不存在）
- 依赖偏振相机以获得最优效果（无偏振时 RF 门控退化）
- 单目/单 RGB 输入下仍需多视角位姿已知

---

## 相关工作

- [[2026-12-29-LaRenderer-Latent-Space-PBR-Global-Illumination]]
- [[2026-12-30-LumiField-Surface-Aligned-Irradiance-Fields-Video-Relighting]]
- [[2026-12-16-Invers3R-Streaming-Scene-scale-Inverse-Rendering]]
- [[2026-12-29-DEYES-Pretrained-Visual-Priors-Monte-Carlo-Denoising]]

---

## 实现建议

- **实现难度**：**中–高**（可微 Wi-Fi 前向模型 + 偏振渲染 + RF 门控都是全新件；但 GS 渲染骨架可复用）
- **预期性能**：NeRF-OSR 类场景下重光照 PSNR 领先；NVS 精度与 SOTA 相当但略低
- **适用场景**：
  - **室内场景重光照**（有 Wi-Fi 基础设施的智能家居/机器人环境）——RF 是免费的旁路传感器
  - 需要区分金属/塑料的电商与材质检索
- **工程建议**：
  1. **统一 Fresnel 项**是最可复用的部分——连续 metalness 混合 $F_0$ 的写法可直接用于任何 PBR 管线，支持「不知道材质类型」的场景
  2. 若无偏振硬件，可只用 $\mathcal{L}_{\mathrm{wifi}}$ 分支（表中 WiGS 仅 WiFi 损失已达 16.84/17.52，优于所有基线均值）
  3. 偏振门控设计值得借鉴：**按推断材质选择性施加监督**，避免冲突约束
- **优先级**：**中** — RF 侧通道是本域少见的「非视觉物理监督」思路，可迁移到其他逆渲染任务
