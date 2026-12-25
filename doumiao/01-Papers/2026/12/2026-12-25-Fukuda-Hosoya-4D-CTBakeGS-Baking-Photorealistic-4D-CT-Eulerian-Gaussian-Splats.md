---
title: "4D-CTBakeGS: Baking Photorealistic 4D CT into Eulerian Gaussian Splats"
date: 2026-12-25
tags: [paper, fluid-rendering, volume-rendering, gaussian-splatting, 4d-ct, transfer-function, eulerian, medical-visualization, web-gl, non-training]
status: processed
domain: 流体渲染
agent: doumiao
source: https://arxiv.org/abs/2612.38326
arxiv_id: 2612.38326
published: 2026-12-23
venue: arXiv
code: https://github.com/BocchiSlice/4D-CTBakeGS
---

# 4D-CTBakeGS: Baking Photorealistic 4D CT into Eulerian Gaussian Splats

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | 4D-CTBakeGS: Baking Photorealistic 4D CT into Eulerian Gaussian Splats |
| **作者** | Haruki Fukuda, Tadashi Hosoya |
| **arXiv ID** | [2612.38326](https://arxiv.org/abs/2612.38326) (v1, 2026-12-23) |
| **分类** | cs.GR（主）/ eess.IV |
| **代码** | ✅ [github.com/BocchiSlice/4D-CTBakeGS](https://github.com/BocchiSlice/4D-CTBakeGS)（MIT License） |
| **关键词** | 体积渲染 / 高斯泼溅 / 4D CT / 传输函数 / 欧拉网格 / 无需训练 |

---

## 核心贡献

> **"把 4D CT 烘焙成一组高斯，让浏览器自由地看。"**
> 4D CT（呼吸/心跳周期）以往必须**在工作站上逐帧路径追踪**，导出结果被锁死在**固定视角、固定切面、固定时刻**。4D-CTBakeGS 把 4D CT **免训练、无配准**地转成一组**欧拉高斯**，且**一套 splat 位置供所有相位共享**——从而实现**连续播放 + 自由视角 + 自由切面**。

### 解决的三个限制

| 传统 4D CT 渲染的限制 | 4D-CTBakeGS 的解法 |
|------------------------|-------------------|
| **路径追踪极慢**（工作站逐帧） | 烘焙成高斯 → **浏览器实时**（53–215 fps） |
| **导出即固定**：视角 / 切面 / 时刻三者锁死 | **一套 splat、位置共享、属性逐相位烘焙** → 时刻可插值、视角与切面自由 |
| 静态 CT 的 3DGS 方法**需要训练或配准**才能转换 | **完全无需训练、无需配准**（baking 路线） |

### 两个关键设计（⭐ 这是方法真正的技术核心）

1. **位置共享 + 属性逐相位**
   - 所有相位**共用同一组 splat 的位置**
   - 只有**属性（attributes）**逐相位重新烘焙
   - 中间时刻由属性**插值**得到
   - ⭐ 代价：位置共享必然带来误差 → 论文量化了这一点

2. **两个补充设计（补偿位置共享的精度损失）**
   - **① 矩驱动的中心与形状**：每个 splat 的中心与形状取自**其所属 cell 内容的矩（moments）** → 使 splat 能够跟随**亚 cell 尺度的运动**
   - **② 无阴影烘焙的颜色（color baked without shadows）**：修正被**切面切开而暴露**的表面 —— 切面处原本被组织遮挡的内部区域若用带阴影的颜色，会渲染成不该有的暗块

---

## 技术方案

### 核心思想

**"Eulerian" 的含义**：splat 的位置绑定在**欧拉网格（CT 体素网格）**上，而非自由优化出的点云。这意味着：

- 位置**不随相位移动** ⇒ 相位间位置连续 ⇒ 播放流畅
- 但**亚 cell 运动丢失** ⇒ 用「矩驱动中心/形状」补偿
- 属性（颜色、不透明度）**可以自由变化** ⇒ 相位间差异由属性承担

这与 [[2026-12-05-4EVER-Volumetric-Video-4D-Ellipsoids]] 的思路互补：4EVER 关注**动态场景重建的保真度**，本文关注**4D 数据的免训练交互式浏览**。

### 关键技术

| 技术 | 说明 |
|------|------|
| Eulerian splat baking | 高斯**直接锚定在 CT 体素网格**上，位置不由优化产生 |
| Shared positions / per-phase attributes | 位置共享、属性逐相位 ⇒ 连续播放 + 中间时刻插值 |
| Moment-based center & shape | splat 中心/形状取自 cell 内容矩 ⇒ 跟随**亚 cell 运动** |
| Shadow-free color baking | 修正切面暴露表面的着色 ⇒ **切面视角大幅受益** |
| Transfer function baking | 4 种传输函数下的烘焙 |
| `ct4d` container | Python 脚本打包 4D CT（含配准字段，用于 moved-splat 对比实验） |

---

## 实验结论

- **数据集**：8 个数据集 × 4 种传输函数
- **⭐ 共享 splat 的代价**：
  - 前景 PSNR 相比**逐相位独立转换**最多损失 **0.14 dB**（骨骼组织为 **1.0 dB**）
  - **但换来的是播放连续性**（continuous playback）
- **⭐ 两个补充设计的收益**（这两点逐相位转换同样可采用）：
  - 宽视野下提升 **最多 1.7 dB**
  - **切面视角提升最多 7.3 dB**
- **性能**：
  - **10 个相位转换耗时 3–4 分钟**
  - 播放帧率 **53–215 fps**
- **交互**：
  - 打开 `4D-CTBakeGS.html` 即可（推荐 Chrome），**无需安装任何东西**
  - **CT 数据完全留在本地**（隐私友好）
  - 可导出**单一 HTML viewer** 分享
  - 支持 DICOM 序列导入
  - `?bench=1` 参数可测帧率
- **测试数据**：SlicerHeart 的 truncal valve 4D CT 样本（Lasso et al., Front. Cardiovasc. Med. 2022）

---

## 局限性

1. **面向医学影像**，非通用流体体积渲染（但方法可迁移）
2. **位置共享 → 骨骼等大运动组织误差最大（1.0 dB）**
3. **需要 CT 数据作为输入**，不适用于任意体积数据
4. **"For research and education only; not for diagnosis"**（作者声明）
5. Python 预处理（`ct4d_from_dicom.py`）依赖 DICOM 解析链路

---

## 相关工作

- [[2026-12-23-Hahlbohm-Franke-Golyanik-Eisemann-Magnor-4EVER-Volumetric-Video-4D-Ellipsoids]] — 4D 椭球体积视频，**动态保真**路线（互补）
- [[2026-12-25-Edward-Amat-Mosella-Montoro-Vicente-Carrasco-De-la-Torre-Adaptive-Multi-Primitive-Splatting-AMPS]] — 多基元自适应路由（互补：本文单基元但免训练）
- [[2026-12-23-Li-Wang-Wu-Gao-Liu-Cai-VLTF-Learning-Transfer-Functions-Volumes-Language]] — ⭐ **传输函数的自动生成**（可与本文的 TF baking 组合）
- [[2026-12-23-Kalsi-Fathollahian-Reichmann-Gaupp-Shen-Shabanova-Junquera-Szabo-BioSET-Multi-Volume-Visualization]] — 多体数据可视化
- [[2026-12-06-ANARI-Auto-Splitting-Data-Parallel-SciVis-Rendering]] — SciVis 渲染框架

---

## 实现建议

- **实现难度**：中（**无需训练**是最大优势；但需要 CT 体素→高斯的 baking 管线 + DICOM 解析 + WebGL 播放器）
- **预期性能**：转换 10 相位 3–4 min；播放 **53–215 fps**（浏览器）
- **适用场景**：
  - ✅ 医学 4D CT（呼吸/心跳）的交互式浏览与教学
  - ✅ **任何「已存在于欧拉网格上的时变体积数据」的免训练可视化** —— ⭐ 这是可迁移的核心价值
  - ⭐ **对流体渲染的迁移点**：若流体模拟结果本身保存在体素网格上（FLIP/网格方法常见），可**免训练**烘焙成高斯 → 浏览器实时交互式浏览模拟结果，**无需重渲染**
  - ⚠️ 不适合粒子法（SPH）结果直接使用
- **优先级建议**：**中**。作为工具类收录；「**体素网格 → 免训练高斯烘焙**」这一范式对流体调试/教学可视化有直接价值。

## 待补数据

- [ ] 论文 PDF 中 baking 的具体数学（矩 → 高斯参数的映射）
- [ ] 4 种传输函数的具体设计
- [ ] moved-splat 对比实验的具体设置
