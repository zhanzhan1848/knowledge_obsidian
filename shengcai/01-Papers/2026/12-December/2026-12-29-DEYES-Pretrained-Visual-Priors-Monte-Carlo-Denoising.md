---
type: paper
created: 2026-12-29
updated: 2026-12-29
tags: [paper, 渲染, 蒙特卡洛渲染, 降噪, path-tracing, 神经先验, DINOv3, INT8推理]
status: processed
domain: rendering
agent: shengcai
source: https://arxiv.org/abs/2612.41484
---

# DEYES: Denoise Everything You Ever Saw — Pretrained Visual Priors for Spatiotemporal Monte Carlo Denoising

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | DEYES: Denoise Everything You Ever Saw: Pretrained Visual Priors for Spatiotemporal Monte Carlo Denoising |
| **作者** | Vaibhav Vavilala, D. A. Forsyth（UIUC） |
| **发表** | arXiv:2612.41484v1 [cs.CV] — 2026-12-24，**Accepted at ICLR 2027**（CC BY 4.0） |
| **链接** | [原文](https://arxiv.org/abs/2612.41484) · [HTML全文](https://arxiv.org/html/2612.41484) · [PDF](https://arxiv.org/pdf/2612.41484) · [项目页](https://deyes-denoise.pages.dev) |
| **DOI** | 未确认（arXiv 预印本；ICLR 2027 录用待正式出版） |
| **代码** | 项目页 https://deyes-denoise.pages.dev |

---

## 核心贡献

> 回答一个此前少有人正面问的问题：**从照片学到的视觉先验，能不能迁移到蒙特卡洛渲染降噪？** 答案：能，而且迁移的是"通用视觉先验"本身，不是某个特定模型。

1. **DEYES 架构**：把预训练 DINOv3 ConvNeXt 编码器的特征读出为**多尺度核金字塔**，用**非负权重**滤波线性辐射度。
2. **全面超越生产级基线**：在 **1–512 spp 全采样数区间**的 PSNR 上击败 OIDN 2.5 与 OptiX 9.1；在 Noisebase 视频的**所有时序指标**上击败 OIDN / OptiX / NPPD。
3. **消融定位迁移的本质**：ConvNeXt + ImageNet-1k 掩码重建预训练即可恢复 DINOv3 几乎全部增益；而 **DINOv3 权重结构打乱后增益归零**——迁移的是通用视觉先验，不是 DINOv3 本身。

---

## 技术方案

### 核心思想

**问题设定**：物理渲染是现代机器学习训练数据的主要来源（VGGT 的 17 个训练集约一半是渲染的；Depth Anything V2 教师用 595K 合成图像训练、无真实标注；Marigold 只用 Hypersim + Virtual KITTI；CoTracker 只用 Kubric）。渲染的保真度与成本**直接决定了模型学到什么**。

**降噪问题的特殊性**：降噪器必须重建**无界的线性 HDR 辐射度**，且噪声是**重尾（heavy-tailed）**的——这与照片修复是完全不同的问题。

**核心提问**：从照片学到的视觉表示能迁移到蒙特卡洛降噪吗？

### 架构：预训练特征 → 核预测滤波

DEYES 是一个**核预测型降噪器（kernel-predicting denoiser）**，特征提取器是预训练图像编码器。

> **关键设计**：除每帧一个标量（用于归一化输入辐射度的均值）外，**所有算子都是局部的**。因此在 $256^2$ 窗口上训练的模型可以**单次前向**处理 $1920\times1024$ 的整帧，无需分块（tiling）。

输出通过**预测的非负核**滤波线性辐射度得到。两个核心组件：

1. **预训练主干**（pretrained trunk）：承载照片域的视觉表示
2. **特征读出为核**（readout as kernels）：让输出**无论如何仍是"被滤波的渲染辐射度"**——即使输入离主干的训练图像很远

### 输入构造（工程细节丰富）

| 输入 | 处理 |
|------|------|
| 当前帧噪声线性辐射度 $x_t$ | 逐像素/通道均值 $\bar{x}_t$ 归一化 + **μ-law 压缩**（$\mu=16$） |
| 深度 | $\log(1+1/z)$ |
| 着色法线、漫反射反照率 | 直接输入 |
| 采样数平面 | $2\log_2(\min(s,s_{\max}))/\log_2 512 - 1$ —— 告诉网络噪声水平 |
| 历史帧 | 沿渲染器运动向量重投影（双线性） |

**μ-law 压缩公式**：

```math
\tilde{x}_t=\mathrm{clip}\!\left(
2\ln(1{+}\mu x_t/\bar{x}_t)/\ln(1{+}\mu)-1,\;-1,\;3
\right),\qquad \mu=16
```

**历史累积（SVGF 风格）**：

```math
A_t=\rho\,m_g\,\mathcal{M}(A_{t-1})+(1-\rho\,m_g)\,x_t,
\qquad \rho=0.5
```

其中 $m_g$ 是**几何有效性掩码**，标记历史何时可信：双线性足迹落在上一帧内的比例；**warp 后深度偏差 > 5% 或法线余弦 < 0.8 处清零**，使累积在**去遮挡（disocclusion）处重启**。

### 关键技术

| 技术 | 说明 |
|------|------|
| **学习式上采样器** | 馈给主干的输入先经一个学习式 $4\times$ 上采样器，抵消 ConvNeXt stem 的 $4\times$ 下采样（主干最细特征分辨率不足） |
| **辅助塔（auxiliary tower）** | 承载预训练 RGB stem 无法接收的输入（深度、法线、albedo、采样数、历史缓冲） |
| **多尺度核金字塔** | 轻量解码器预测多尺度核，由**分块金字塔（partitioning pyramid）**施加到线性辐射度上 |
| **视频时序处理** | ±3 帧窗口（前 3 后 3）warp 到帧 $t$，由**时序核**直接滤波；配合**针对拖影的噪声相关性线索** |
| **重数据增强** | 帮助泛化到模型从未见过的渲染器 |
| **自定义 CUDA kernel + INT8 部署** | 使推理足够快 |

---

## 公式

```math
\tilde{x}_t=\mathrm{clip}\!\left(
\frac{2\ln(1{+}\mu x_t/\bar{x}_t)}{\ln(1{+}\mu)}-1,\;-1,\;3
\right),\qquad \mu=16
```

```math
A_t=\rho\,m_g\,\mathcal{M}(A_{t-1})+(1-\rho\,m_g)\,x_t,
\qquad \rho=0.5
```

```math
\text{采样数平面:}\quad
\frac{2\log_2(\min(s,s_{\max}))}{\log_2 512}-1
```

---

## 实验结论

- **数据集**: Noisebase（开放语料，含 video）；评测用**未见过模型**渲染的 **Mitsuba 3** 的 39 个场景；另用 Noisebase 的 NB-warm / NB-cold
- **基线**: **OIDN 2.5**（Intel 生产级）、**OptiX 9.1**（NVIDIA 生产级）、**NPPD**（神经网络路径追踪降噪器）
- **硬件**: NVIDIA A40（训练与 INT8 推理）

### 质量

- 在 **39 个 Mitsuba 场景**上，**1–512 spp 的每一个采样数**下 PSNR 均击败 OIDN 2.5 与 OptiX 9.1
- 在 Noisebase 视频上，**所有时序指标**均击败 OIDN / OptiX / NPPD
- 仅在开放 Noisebase 语料上微调 **7,500 步**（约 **8.9 A40-小时**）即在 Mitsuba / NB-warm / NB-cold 的每个采样数上 PSNR 与 $\mathcal{L}_1$ 击败 OIDN、OptiX、NPPD 中的最佳者
- **仅用 1/8 训练数据**即在同样三个集合上以平均 PSNR 击败全部基线

### 端到端时间节省（最具工程价值的结果）

在 39 个 Mitsuba 场景上聚合，**渲染时间 + 降噪时间**总计：

| 质量目标 | 节省 |
|---------|------|
| PSNR（32–512 spp） | **31–45%** |
| $\mathcal{L}_1$ | **50–61%** |
| LPIPS | **58–81%** |

- 逐场景看：39 个场景中 **31–37 个**在 PSNR 上节省时间，**24–34 个**在 LPIPS 上节省
- 噪声基底：默认模型在两个协议的每个采样数上削减 NPPD 均方误差 **23–39%**；在 199 ms 时比 NPPD 的 8-spp 与 32-spp 检查点更快
- ⚠️ 诚实说明：单个场景 `banner_06` 占平均每采样渲染成本的 **77%**；剔除它后节省降为 PSNR **19–42%**、$\mathcal{L}_1$ **35–54%**、LPIPS **38–79%**

### 推理速度（INT8，单张 A40，1920×1024）

| 变体 | 帧率 |
|------|------|
| 默认（default） | **~5 fps** |
| 交互（interactive） | **~18 fps** |

### 消融（论文最有价值的一节）

论文用一组精巧的控制实验回答"到底什么在起作用"：

| 控制实验 | 结论 |
|---------|------|
| 等训练步数下，从 DINOv3 初始化 vs 从零训练 | **从 DINOv3 初始化在每个评测集上都更好** |
| ConvNeXt + ImageNet-1k 掩码重建预训练 | **恢复 DINOv3 几乎全部增益** |
| **DINOv3 权重结构打乱** | **增益完全消失（归零）** |
| 数据缩放（1/8 数据） | 仍击败全部基线 |

> **结论**：迁移的是**通用预训练视觉先验**，不是 DINOv3 这个特定模型。这是个重要的科学论断——它说明这类"从照片到渲染"的迁移是**架构级别**的，不是模型特定的。

---

## 局限性

论文未设独立 Limitations 节，但可从内容推断：

- **不是物理正确重建**：降噪器输出"合理的"辐射度，不是无偏估计；用于需要无偏估计的场景（如测量学、科学可视化）需谨慎
- **重尾噪声 + 无界 HDR** 是被处理的对象，但非负核滤波这一架构约束可能限制对某些噪声结构的表达能力
- **依赖预训练主干**：若目标域（纯渲染的奇幻场景、极简几何）远离照片域，增益会缩小
- **INT8 部署下 5 fps** 对交互式路径追踪编辑仍偏慢（interactive 变体 18 fps 较好）
- 训练语料依赖开放的 Noisebase；Mitsuba 3 是"未见过渲染器"，但其他渲染器（Arnold、RenderMan、vulkan）未验证
- 与 OptiX/OIDN 的对比依赖各自**公开版本**（OIDN 2.5 / OptiX 9.1），可能非最新内部版本

---

## 相关工作

- [[2026-12-18-Tabula-Rasa-Monte-Carlo-Unit-Variance-Noise]] — 蒙特卡洛单位方差噪声（**强互补**：那篇处理采样噪声分布，本篇处理降噪网络）
- [[2026-12-18-Image-Space-Russian-Roulette-Monte-Carlo-Rendering]] — 图像空间俄罗斯轮盘赌
- [[2026-12-18-Geometric-Antithetic-Sampling-Spatiotemporal-Modulated-Light]] — 几何反变量采样
- [[2026-12-18-Log-Linear-Kernel-Cluster-Distillation-Neural-Denoising]] — 神经降噪
- [[2026-12-18-Diffusion-Restore-Interactive-MCMC-Light-Transport]] — MCMC 光传输
- [[2026-12-17-NLog2N-Radiosity-Global-Illumination-Negative-Light]] — 全局光照
- [[2026-12-29-LaRenderer-Latent-Space-PBR-Global-Illumination]] — 潜空间 PBR 渲染（**互补**：那篇做渲染，本篇做渲染的降噪）

---

## 实现建议

- **实现难度**: **中**（架构不复杂，但工程量大：自定义 CUDA kernel、INT8 部署、多缓冲区输入构造、时序 warp、噪声相关性线索）
- **预期性能**: A40 + INT8，1920×1024 下 5 fps（默认）/ 18 fps（交互）；端到端省 31–81% 时间
- **适用场景**:
  - ✅ 路径追踪 / 蒙特卡洛渲染的**实时预览与交互式调参**
  - ✅ 渲染农场的大批量离线渲染（节省采样数 → 省时间）
  - ✅ 神经渲染训练数据生成（PBR 渲染数据成本直接下降）
  - ✅ 需要跨渲染器泛化的通用降噪器
  - ❌ 需要**无偏估计**的测量/科学场景
  - ❌ 实时 30fps 以上（除非用 interactive 变体）
- **对墨鱼丸的落地建议**:
  1. **μ-law 压缩 + 逐帧均值归一化**是把无界 HDR 喂进"在显示域图像上训练的主干"的标准做法，**可直接移植**到任何自建渲染器的降噪网络
  2. **几何有效性掩码**（深度偏差 > 5% / 法线余弦 < 0.8 → 清零累积）在任何时序累积的渲染管线里都值得实现——它解决去遮挡处的拖影
  3. **非负核滤波线性辐射度**这个架构约束很值得注意：它保证了输出"仍是渲染辐射度"，这是把照片先验引入渲染域时的关键安全阀
  4. **"打乱预训练权重结构 → 增益归零"** 这个消融非常值得在自己的实验里复现——它是区分"预训练真的有用"与"只是多参数/多初始化"的**决定性实验**
  5. **1/8 数据仍胜出**说明这类迁移对数据量需求很低，可能是一个性价比很高的工程选项

---

## 一句话点评

**这是本期科学价值最高的一篇**：它没有提出新架构，而是用一个干净的控制实验回答了一个重要问题——**预训练视觉先验能否跨域迁移到物理渲染？**

答案的精确程度令人欣赏："迁移的是**通用**预训练先验，不是 DINOv3"——这个结论既解释了为什么 ImageNet 预训练的 ConvNeXt 也能用，又排除了"DINOv3 有某种特殊魔法"的猜测。这种把功劳归给**结构 + 预训练流程**而非**具体模型**的定位，本身就是可复用的研究方法论。

从工程角度，这篇论文给出的数字非常硬：**端到端省 31–81% 的渲染+降噪时间**，且在 1–512 spp 全区间 PSNR 领先生产级基线。对做渲染基础设施的人，这几乎是一个可以直接落地的方案。

一个值得注意的行业信号：**OptiX 9.1 和 OIDN 2.5 这两个生产级降噪器被一个学术方法在全线区间击败**。虽然样本数与实现细节需要谨慎对比，但这说明「预训练视觉先验 + 轻量适配」这条路线在渲染领域已经**追平甚至超过**了手工优化多年的专用网络。
