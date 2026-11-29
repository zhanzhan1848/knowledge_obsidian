---
type: paper
created: 2026-11-29
updated: 2026-11-29
tags: [paper, fluid-rendering, water-surface, underwater, diffusion, caustics, remote-sensing, restoration]
status: processed
domain: 流体渲染
agent: doumiao
source: https://arxiv.org/abs/2611.03120
---

# KAUSTics-Net: Diffusion-Based Through-Water UAV Restoration with a Semi-Synthetic Dataset

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | KAUSTics-Net: Diffusion-Based Through-Water UAV Restoration with a Semi-Synthetic Dataset |
| **作者** | Dario Scilla, Omar A. Lopez, Kasper Johansen, Brian O. Nieuwenhuis, Matthew F. McCabe（KAUST / MBZUAI 系） |
| **arXiv ID** | [2611.03120](https://arxiv.org/abs/2611.03120) (v1, 2026-11-02) |
| **分类** | cs.CV |
| **关键词** | 水下折射 / 焦散 / 波长相关衰减 / UAV 水下测深 / 条件扩散 / 半合成数据集 |

---

## 核心贡献

> **面向浅水 UAV 测绘的水下退化复原**——提供 12,800 张半合成退化观测数据集 + 像素域条件扩散复原网络。

### 问题：浅水 UAV 成像的三重退化 + 配对数据稀缺

| 退化来源 | 说明 |
|---|---|
| **折射（refraction）** | 水面造成几何扭曲 |
| **焦散（caustics）** | 水面波动聚焦形成的亮斑网络 |
| **波长相关衰减** | 不同波长在水中的衰减系数不同 → 颜色偏移 |

同时，**配对的"退化图像 / 参考图像"极度稀缺**，限制了监督复原方法的发展。

### 数据集：KAUSTics（半合成）

- **参考块（reference patches）**：1,280 张，源自 **32 张高分辨率 UAV 图像**
- **退化观测**：**12,800 张**（10× 扩展）
- **退化生成手段**：
  1. **基于 Blender 的水面渲染**（几何与物理一致）
  2. **经验性颜色与模糊增强**（color + blur augmentation）
- 命名彩蛋：KAUSTics = KAUST + Caustics

### 模型：KAUSTics-Net（像素域条件扩散）

| 组件 | 作用 |
|---|---|
| **多尺度条件编码器** | 提取退化图像多尺度条件特征 |
| **FiLM（feature-wise linear modulation）** | 条件特征对扩散过程做特征级调制 |
| **Cross-Attention** | 条件与生成主干交互 |
| **复合重建目标（composite reconstruction objective）** | 同时约束像素保真与感知质量 |

### 评测结果

**KAUSTics 数据集内（3 个随机种子）**：

| 指标 | 均值 | 标准差 |
|------|------|--------|
| PSNR | **31.715 dB** | ± 0.439 |
| SSIM | **0.849** | ± 0.002 |
| LPIPS | **0.145** | ± 0.007 |

**跨数据集（独立 Sea-Undistort 数据集，sampler-aware 微调）**：

| 指标 | 均值 | 标准差 |
|------|------|--------|
| PSNR | 19.469 dB | ± 0.332 |
| SSIM | 0.554 | ± 0.005 |

- 与 **8 种图像复原方法**对比，并做了**架构消融**与**跨数据集实验**
- 额外在真实 UAV 图像上考察了**特征保持**与**下游分割行为**
- 结论强调：半合成训练 + 条件扩散有效，但**感知指标与保真指标存在权衡（perceptual trade-offs）**

---

## 与本领域的关系

| 维度 | 评价 |
|------|------|
| **渲染方法** | 2D 像素域条件扩散（非 3D 渲染）；水退化由 Blender 水面渲染合成 |
| **流体渲染定位** | **水体光学的下游应用**——重点在水面对图像的**光学退化建模与复原**，而非流体模拟本身 |
| **视觉质量** | 数据集内 PSNR 31.7 dB / SSIM 0.85；跨域显著下降（19.5 dB / 0.55），泛化是主要瓶颈 |
| **性能** | 扩散模型推理成本高于传统复原网络（论文未详述帧率） |
| **实现难度** | 中——数据集构建需 Blender 自动化管线；模型侧为标准扩散架构 |
| **风格化支持** | 否（任务导向） |
| **推荐度** | ⚠️ **领域外相关**——对"水下渲染"更多是**下游应用参考**，本体价值在数据集构建 |

### 对本领域有价值的点

1. **半合成退化数据生成管线可移植**："Blender 渲染真实物理退化 + 经验增强扩样"是构建流体/介质渲染评测集的实用套路——可用于雾、烟、油污等场景的 2D 复原评测。
2. **焦散（caustics）建模**：对水下光斑与火焰/水面焦散的光照模拟有直接参考意义。
3. **跨域性能断崖（31.7 → 19.5 dB）是一个警示**：半合成训练在真实数据上泛化差，说明流体渲染的**物理合成 ≠ 真实成像**，做 sim-to-real 时必须警惕。

---

## 相关条目

- [[2026-11-29-FoamSurf-Voronoi-Surfel-Scattering-Medium]] — 3D 散射介质渲染（更贴近本体）
- [[2026-11-29-NIRJALA-Underwater-GS-Three-Path-Optics]] — 3D 水下去水
- [[00-MOC-流体渲染]] — 领域总览

## 标签
`#流体渲染` `#水下渲染` `#水面` `#焦散` `#扩散模型` `#数据集`
