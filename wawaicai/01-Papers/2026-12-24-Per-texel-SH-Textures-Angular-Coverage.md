---
title: "Beyond the Captured Views: Angular Coverage and Regularization in Per-Texel Spherical Harmonic Textures"
arxiv: 2612.32675
date: 2026-12-20
tags: [几何处理, 几何, 纹理映射, 球谐函数, UV展开, 正则化, 摄影测量, 覆盖率诊断]
source: arxiv
venue: arXiv preprint (cs.GR)
code: 论文未给出公开仓库
status: processed
---

# Beyond the Captured Views: Angular Coverage and Regularization in Per-Texel Spherical Harmonic Textures

## 一句话总结
对「逐像素球谐（per-texel SH）纹理」在**视角覆盖缺口**内的实际增益做了一次严谨的**批判性评测**——通过**留出连续相机扇区（hold out contiguous camera sectors）**构造真正的覆盖缺口，发现 degree-3 SH 相对漫反射纹理的 PSNR 优势会从近到远**衰减 1.95–5.56 dB**，并提出**局部杠杆诊断（local leverage diagnostic）**定位「支撑不足」的方向，用**单一岭正则权重**即可让 degree 3 在全部 44 个远端视角上保持领先。

## 问题定义
**背景**：稠密摄影测量捕获通常在**交错视角**上留测试集——这些测试视角与训练相机**非常接近**，因此**高估**了逐像素 SH 纹理的泛化能力。

**核心问题**：在**真正的覆盖缺口**（相机扇区连续缺失）内，逐像素 SH 纹理是否仍然优于简单漫反射纹理？若不优，多少正则化可以挽回？

**实验设计（本论文的方法论贡献）**：
- **留出连续相机扇区**而非交错视角 → 制造真实的覆盖缺口
- 两类纹理使用**相同的网格、相同的 UV atlas、相同的训练照片** → 严格控制变量

## 核心方法与结果

### 1. 基准度量的衰减
在 **6 个场景、12 个扇区（arcs）**上测量：

| 视角距离 | degree-3 SH 相对漫反射的 PSNR 优势 |
|----------|------------------------------------|
| 近（near） | 基准 |
| 远（far） | **下降 1.95 – 5.56 dB** |

### 2. 局部杠杆诊断（local leverage diagnostic）
- 用于**找出支撑不足的方向**
- 关键发现：**即使在高频拍摄的 patch 上，也存在支撑不足的方向**
  - 即「拍得多」不等于「每个方向都拍到」——多视角只覆盖部分方向时，某些 SH 基函数方向仍是欠约束的

### 3. 岭正则化（Ridge regularization）
- 在**三个原始核心扇区**上，**单一岭权重**即可让 degree 3 在**全部 44 个远端视角**上保持领先于漫反射
- 这说明：**SH 拟合的病态性（ill-conditioning）是可由一个全局超参廉价修正的**

### 4. 缺口内的目标：3DGS 渲染作为监督
- 用**在相同照片上训练的 Gaussian Splatting 模型**渲染出**缺口内部**的目标图像
- 这些目标让 **degree 1** 在每个测试扇区上**超过所有 photo-only SH 拟合**
  - 但在 Garden 场景上 **LPIPS 更差**（感知质量与 PSNR 的经典权衡）

### 5. 最终资产结构
- 保留**原始网格与 UV atlas**
- 使用**两张纹理 + 一个 shader**

## 创新点
1. **评测方法论**：留出连续扇区而非交错视角 → 揭示真实覆盖缺口下的泛化衰减（这本身是可复用的评测协议）
2. **局部杠杆诊断**：逐 patch、逐方向地诊断 SH 基的支撑不足，比全局诊断精细得多
3. **单一岭权重**即达成的正则化结论：极简且实用的处方
4. **3DGS 作为缺口内目标**：用神经渲染模型为「无照片区域」生成伪真值，填补评测与训练的监督空洞
5. **degree 1 vs degree 3 的权衡分析**：低阶 SH 反而在缺口内更稳（过拟合少），给出明确的选型建议

## 复杂度分析
- **SH 拟合**：每 texel 求解一个 $(n_{\text{texel}} \times 4)$ 的最小二乘（degree 3 → 16 项），$O(16 \cdot n_{\text{texel}} \cdot n_{\text{views}})$
- **杠杆诊断**：本质上是对每 texel 的 SH 正规方程做 Cholesky 分解后逐方向评估 → $O(n_{\text{texel}} \cdot 16^2)$
- **岭正则**：只需一次额外求解 → 可并入初次拟合
- **3DGS 训练**：$O(N_{\text{iters}} \cdot N_{\text{gaussians}})$，为离线成本
- **空间复杂度**：$O(n_{\text{texel}} \times 16)$ 系数

## 数值稳定性
- **SH 拟合的经典病态**：degree 3 的 16×16 正规方程在覆盖不足时条件数极大（可达 $10^{12}$ 以上）
  - 岭正则 $\lambda$ 正是控制这个条件数的手段
  - **λ 的选取是本文的核心实用结论**——单一权重即可，说明病态是良性的
- **杠杆诊断**本质上是条件数/奇异值分析，实现时用 **SVD 而非 Cholesky** 更稳健（能直接读出各方向的有效支撑）
- **评估时的 UV 对齐**：论文用**最小二乘 realign** 预测 UV 与真值后再算指标——避免因 UV 参数化的**测地差异**污染评估。**这是评测 UV 预测类方法的必要步骤**
- **degree 1 的 LPIPS 退化**：低阶 SH 在高细节纹理上 PSNR 好但感知差——评估需同时报告 PSNR 与 LPIPS

## 实现建议
- **算法复杂度**：**低**。核心是线性代数 + 诊断工具
- **依赖项**：`tinycudann` / `gsplat`（3DGS）、`nerfstudio`、`tiny-cuda-nn`、SH 工具（`spherical-harmonics` 或自研）
- **适用场景**：摄影测量纹理化流程的**质量评估与调参**、数字孪生资产交付前的覆盖度检查
- **优先级建议**：**中—高**。作为**评测协议**价值极高——「留出连续扇区」这个简单改动能立刻提升整个领域的评测可信度；作为方法价值中等
- **落地切入点**：
  1. 实现局部杠杆诊断（对 UV atlas 的每 texel 做 SVD）→ 给出「哪些区域/方向不可靠」的可视化
  2. 在现有纹理化管线中加岭正则，用诊断图自动选 λ
  3. 缺口区域用 3DGS 渲染做伪目标，做 inpainting

## 开源参考
- **libigl**：`igl::texture`, `igl::harmonic`（UV 相关）；`igl::read_triangle_mesh`
- **OpenImageIO / `tinyexr`**：纹理 IO
- **3DGS**：`gsplat`（NVIDIA）、`nerfstudio`（含 SH 与 PLY 工具）
- **相关工作**：
  - Russo et al. — Neural Jacobian Fields（per-texel SH 基调）
  - Mülling et al. — Neural Jacobian Fields (SIGGRAPH 2021)
  - Barron et al. — SplineRNN / 神经纹理基函数

## 相关笔记
- [[2026-12-19-arXiv-2612.25265-View-Consistent-3D-Material-Editing-PBIR]] — UV 参数化 + 材质编辑
- [[2026-12-23-BVHMesh-Face-First-Mesh-Generation]] — 网格生成
- [[2026-12-18-DAILY-SUMMARY]] — 同批次论文汇总
- [[几何处理]] · [[纹理映射]] · [[UV展开]] · [[参数化]]
