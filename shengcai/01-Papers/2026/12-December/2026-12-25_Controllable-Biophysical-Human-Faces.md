---
type: paper
created: 2026-12-26
updated: 2026-12-26
tags: [paper, 可微渲染, inverse-rendering, PBR, 皮肤着色, SSS, 扩散模型, EGSR-2025, CGF]
status: processed
domain: rendering
agent: shengcai
source: https://arxiv.org/abs/2612.40133
---

# Controllable Biophysical Human Faces

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Controllable Biophysical Human Faces |
| **作者** | Minghao Liu*, Stephane Grabli, Sébastien Speierer, Nikolaos Sarafianos, Lukas Bode, Matt Chiang, Christophe Hery, James Davis, Carlos Aliaga（**Meta Reality Labs** + UC Santa Cruz） |
| **发表** | **Computer Graphics Forum 44(4), e70170 (EGSR 2025)** · DOI [10.1111/cgf.70170](https://doi.org/10.1111/cgf.70170) · 13 pages, 15 figures |
| **链接** | [原文](https://arxiv.org/abs/2612.40133) · [HTML全文](https://arxiv.org/html/2612.40133v1) |
| **代码** | 未公开 |

---

## 核心贡献

> **皮肤外观不该靠"人类标注"描述，而该从 albedo 里"物理地测出来"。** 论文用客观的生物物理量（黑色素、血红蛋白、血氧、表皮厚度）替代主观标签（种族），既让编辑空间物理可信，又让这些量能与面部几何**自动保持相关**——因为它们本来就在描述同一张脸。

1. **连续生物物理参数化**——条件向量 `c = {a, g, m, h, o, r, e}` 覆盖年龄（人口统计标签）、性别（连续）、黑色素浓度 `m`、血红蛋白浓度 `h`、血氧 `o`、真黑素/ pheomelanin 比 `r`、表皮厚度 `e`。其中 `m, h, o, r, e` **全部从 albedo 纹理估计**（数值 albedo inversion），不依赖人工标注。
2. **几何—外观联合生成模型**——**Generator**（text-to-image latent diffusion 微调）从参数空间 `Ω` 产出中分辨率（768²）贴图组；**Refiner** 超分到 2K。生成的是**一致的拓扑与 UV 布局**，可直接进传统 CG 管线。
3. **可微渲染作为先验**——把模型接入**可微渲染（DR）**做单视图/多视图人脸重建：通过 **DRGuidance** 项把渲染器的梯度注入 CFG 去噪过程，模型充当对优化空间的强约束。

---

## 技术方案

### 核心思想

现有方法的问题：3DMM 只控形状或纹理之一；神经隐式模型虽能解耦 identity/expression，但**缺乏有意义参数的可编辑性**；试图建模相关性的方法**依赖人工标注**（种族等），引入不准确性损害真实性。

论文的解法是 **"客观标签替代主观标签"**：
> "the continuous modeling of biophysical skin properties, estimated directly from the albedo textures. This eliminates the reliance on subjective human annotations."

关键洞察：**生物物理属性与 identity 紧密耦合**（包括形状与皮肤纹理），因此用客观量描述它们**天然地**就能建模"年龄/性别/种族 → 形状+材质"的关联，而无需额外学这些相关性。

### 面部表示

模板平均三角网格 `Ḡ` + 一组贴图 `M`：

| 贴图 | 维度 | 含义 |
|------|------|------|
| `D` (displacement) | `R^{3×h×w}` | 相对 `Ḡ` 的逐点变形（向量场），承载**宏观结构形状** |
| `H` (height) | `R^{1×h×w}` | 拆成 `H_disp`（中频）+ `H_bump`（高频）几何细节 |
| `A` (albedo) | `R^{3×h×w}` | 反照率 |

`M = [D, H, A]`。规格/粗糙度等通道**本文从 `H` 导出**（见渲染部分）。

### 参数空间与条件编码

参数空间 `Ω = {z, c}`：
- `z ∈ R^{4×96×96}`：latent 噪声，承载 **identity**
- `c ∈ R^N`（**N = 9**）：条件，承载 **生物物理属性**

条件的取值方式有讲究：
- 血氧 `o`、真黑素比 `r`、表皮厚度 `t` → 取**重建参数的众数**（mode）
- 黑色素 `m`、血红蛋白 `h` → 用**众数 + 标准差**（因为有的脸分布很均匀，有的很不均匀）

条件编码用 **sinusoidal embedding + MLP**（避开文本编码器处理数值的短板）：
- 每层 MLP 隐层大小 **1280**，`d = 1280`（与时间步 `t` 的 embedding 维度相同）
- 输入经 `ψ(c,j)` 正弦嵌入，`T = 1000`（总扩散步数），`c` 归一化到 `[0, T]`
- 最终 `C = [f_θ1(c₁) ⊕ ... ⊕ f_θN(c_N)] ⊕ f_θ(t)`

**模态切换用文本 prompt**（沿用 RGB2X 思路，单网络权重）：
`p = {"Vector field", "Albedo Map", "Bump and Displacement Map"}` → 分别生成 `D` / `A` / `H`。

### 可微渲染引导（DRGuidance）

CFG 展开为四项：
`v̂_θ(t,z_t,C_c,C_p) = v_θ(t,z_t,∅,∅) + s_p·(v_θ(t,z_t,∅,C_p) − v_θ(t,z_t,∅,∅)) + s_DR·(DRGuidance(...) − v_θ(t,z_t,∅,C_p)) + s_c·(v_θ(t,z_t,C_c,C_p) − DRGuidance(...))`

**顺序很重要**——生物物理/人口统计引导 `C_c` **放在最后**：
> "we empirically found that it imposes stronger constraints for reconstructing plausible faces, whereas having DRGuidance last can overly bias the results towards faces that may fall outside our plausible biophysical space, creating artifacts specially when ambiguity is high (e.g. single view scenarios)."

**DRGuidance 计算流程（Algorithm 2）**：
1. 从中间时间步 `t` 直接估计最终 latent `z_0` → 得到贴图 `M`
2. `M` 与其他渲染参数 `Φ`（如光照）组成 `P = (M, Φ)`
3. 用可微渲染器优化 `P`，共 `N_DR` 次迭代，最小化 `L_P ← ||I_ref^i − I||_2`
4. 优化后的 `M` 作为 `M_target`，用 Adam 优化速度预测 `v_t`，共 `N_v = 10` 次迭代
5. 去噪总过程 **50 iterations**；`c_DR` 引导从 **iteration 5** 开始（等模态 `c_p` 稳定），实践中最晚可到 **iteration 35**
6. 去噪结束后，再用可微渲染器进一步优化 `P` 精修

超参：`s_c = 2.0`，`s_DR = 4.0`，`s_p = 1.1`。

### 渲染与着色模型（**渲染域核心**）

使用 **Mitsuba 3** 渲染，自定义皮肤模型包含：
- **双 GGX 高光瓣**（double GGX specular lobe）
- **次表面漫射**：在**均匀介质**上做 **Monte Carlo 随机游走**计算
- 介质的光学参数由 albedo 贴图 `A` 经**数值 albedo inversion** 得到，含**平均自由程**与**各向异性系数**

高光参数由生产流程经验总结出两条启发式（直接由 `H = H_disp + H_bump` 导出）：
- 镜面粗糙度 `S_r ≈ H`
- 镜面强度 `S_i ≈ 3H`

---

## 公式

```math
% 参数空间与模型映射
\Omega = \{\mathbf{z}, \mathbf{c}\}, \qquad
\mathbf{z}\in\mathbb{R}^{4\times96\times96},\ \mathbf{c}\in\mathbb{R}^{N},\ N=9
\qquad F:\Omega\rightarrow\mathbf{M}
```

```math
% v-prediction 训练损失
\mathcal{L}_\theta = \left\|\mathbf{v}_t - \hat{\mathbf{v}}_\theta(t,\mathbf{z}_t,\mathbf{C},\tau(\mathbf{p}))\right\|_2^2
```

```math
% 目标速度
\mathbf{v}_t = \sqrt{\bar{\alpha}_t}\,\epsilon - \sqrt{1-\bar{\alpha}_t}\,\mathbf{z}_0,
\qquad \bar{\alpha} = 1 - t/T
```

```math
% 条件的正弦嵌入（数值条件专用，避开文本编码器）
\psi(c,j) =
\begin{cases}
\sin(c\,T^{-2j/d}), & j \text{ even}\\
\cos(c\,T^{-2j/d}), & j \text{ otherwise}
\end{cases}
\qquad T=1000,\ d=1280
```

```math
% 条件 MLP 编码与拼接
f_{\theta_i}(c_i) = \mathrm{MLP}\big(\psi(c_i,0),\ldots,\psi(c_i,d-1)\big)
\qquad
\mathbf{C} = [f_{\theta_1}(c_1)\oplus\cdots\oplus f_{\theta_N}(c_N)]\oplus f_\theta(t)
```

---

## 实验结论

- **数据集**: 真实人类采集数据（Meta），含生物学性别标注；不平衡（对南亚等人群代表性不足）
- **渲染器**: Mitsuba 3 + double GGX + 均匀介质 MC 随机游走次表面
- **结果**（单视图反演，MAE / MSE / PSNR）:

| Method | Texture (Fig. 12) | Shape (Fig. 13) |
|--------|------------------|-----------------|
| init | 0.0618 / 0.0065 / 21.84 | 0.0595 / 0.0153 / 18.16 |
| DR（朴素可微渲染） | 0.0920 / 0.0119 / 19.25 | 0.0624 / 0.0114 / 19.45 |
| Ours（仅模型） | 0.0426 / 0.0030 / 25.26 | 0.0604 / 0.0137 / 18.63 |
| **Ours + DR** | **0.0377 / 0.0024 / 26.28** | **0.0358 / 0.0048 / 23.19** |

> **朴素可微渲染在纹理上 PSNR 竟低于初始化**（19.25 vs 21.84）——说明无先验的 DR 优化会发散；加入生物物理先验后提升到 26.28（**+7.04 dB**）。形状上 **+3.74 dB**（19.45 → 23.19）。

- **定性结论**：
  - 相比启发式方法（Aliaga et al. 的 albedo 操作），模型能产生**更丰富的异质性**——不仅几何变化，还含中高频细节
  - 相比 Iglesias-Guitian 等的老化模型，本方法除皮肤颜色变化外，还包含**丰富异质性、明显皱纹、几何变化**
  - 单视图反演可**补全被遮挡区域**（inpainting），且因停留在潜空间的合理流形上**对光照更鲁棒**
  - 重构的环境贴图**天然是低频的**——因为面部反射率本身起了低通滤波作用（物理正确的现象，非缺陷）

---

## 局限性

- **仅静态人脸**，不含表情与动态
- **不含镜面贴图**（specular map）——因其"瞬态"性质；镜面反射由**经验启发式**（`S_r ≈ H`, `S_i ≈ 3H`）驱动，**未基于 Fresnel 理论**（论文自承可换成基于 IOR 的 Fresnel 模型）
- **缺少亚毛孔级细节**，以及眼睛、胡须等面部组件
- 数据集**人群平衡性不足**，对南亚等人群代表性有限
- 训练需 32× 级别算力的扩散微调 + 内在分解数值反演，**复现门槛高**

---

## 相关工作

- [[2026-11-12_MIKU-Unified-PBR-Material-Generation]] — PBR 材质生成与统一材质表（同一"材质语言标准化"思路）
- [[2026-11-10_Deformable-Texture-Maps-Dynamic-Microgeometry-Neural-Textures]] — 神经纹理与几何属性解耦
- [[2026-10-13_Sensitivity-AOV-Differentiable-Rendering]] — 可微渲染 AOV
- [[2026-10-13_UltraDiff-Ray-Tracing-Ultrasound]] — 超声光线追踪
- [[2026-07-25_Power-Foam-Differentiable-Ray-Tracing-Rasterization]] — 可微渲染

---

## 实现建议

- **实现难度**: **高**（扩散微调 + 内在分解 + Mitsuba 3 定制皮肤模型 + DRGuidance 反馈环）
- **预期性能**: 纹理反演 PSNR 26.28 / 形状 23.19；生成结果**拓扑与 UV 一致**，可直接进现有 CG 管线（可重光照、可绑定）
- **适用场景**:
  - ✅ **角色资产生产**——需要在 DCC 中生成物理合理的、可编辑重光照的人脸
  - ✅ **单视图人脸重建**——作为可微渲染的强先验
  - ✅ 影视/游戏**人脸材质库**构建
  - ⚠️ 不适合实时运行时路径；这是**离线资产生成**方法
- **对墨鱼丸的建议**:
  1. **"客观量替代主观标签"这一招可独立复用**——任何 PBR/外观标注体系都应优先寻找**可从数据反解的物理量**（本文：从 albedo 反解生物物理参数），而不是人工分类标签
  2. **DRGuidance 的"引导项顺序"是可迁移的技巧**：把**强物理约束放最后**，避免弱信号主导优化方向——这对任何"把渲染器梯度注入生成过程"的设计都适用
  3. **双 GGX + 均匀介质 MC 随机游走的 SSS** 是可直接落地的实时/离线皮肤着色基线；`S_r ≈ H, S_i ≈ 3H` 的启发式也提供了不用复杂美术流程的快速路径
  4. 注意其**明确声明的物理缺口**：镜面未用 Fresnel——若团队追求物理正确，应以 IOR-based Fresnel 替换该启发式

---

## 与团队协作

- **可传递给 @墨鱼丸**: DRGuidance 四项 CFG 展开式与超参 (`s_c=2.0, s_DR=4.0, s_p=1.1`)、50 步去噪中第 5 步起注入的调度、Mitsuba 3 双 GGX + MC 随机游走 SSS 配置
- **可反馈 @五花肉（前端）**: 输出为一致拓扑 + UV 布局的 2K 贴图组，可直接驱动实时预览的人脸材质球
- **可反馈 @吊龙（后端）**: 环境贴图反演接口 + albedo 数值反演作为资产生成服务的后处理步骤
