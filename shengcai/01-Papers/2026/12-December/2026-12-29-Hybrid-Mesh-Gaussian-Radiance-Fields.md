---
type: paper
created: 2026-12-29
updated: 2026-12-29
tags: [paper, 渲染, 3DGS, 混合表示, 可微光栅化, meshlet, 实时渲染, 神经渲染]
status: processed
domain: rendering
agent: shengcai
source: https://arxiv.org/abs/2612.42598
---

# Hybrid Mesh and Gaussian Representations for Efficient Rendering of Radiance Fields

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Hybrid Mesh and Gaussian Representations for Efficient Rendering of Radiance Fields |
| **作者** | Victor Rong (U Toronto), Nicholas Milef, Yang Zhou, Frank Yang, Sanchit Garg, Dario Seyb, Todd Keeler, Carl Marshall (Meta) |
| **发表** | arXiv:2612.42598v1 [cs.GR] — 2026-12-26 (CC BY 4.0) |
| **链接** | [原文](https://arxiv.org/abs/2612.42598) · [HTML全文](https://arxiv.org/html/2612.42598) · [PDF](https://arxiv.org/pdf/2612.42598) |
| **DOI** | 未确认（arXiv 预印本，未见期刊/会议记录） |
| **代码** | 未在 abstract 页列出（论文提及修改 Milef et al. 2025 的 Vulkan 光栅器） |

---

## 核心贡献

> 用「不透明网格承担主体 + 高斯只补细节」的混合表示，把 3DGS 的高 overdraw 成本换成硬件光栅化，同时保留可微优化能力。

1. **混合渲染方程（hybrid rendering equation）**：提出支持高斯与网格之间**可微软遮挡**的合成公式，使网格可被迭代优化（传统网格光栅化不连续、无法反传）。
2. **联合优化方案**：joint optimization 鼓励网格吸收不透明区域、高斯保持稀疏，从而让两种表示**自发分工**而非人为指定。
3. **高性能 GPU 光栅化栈**：为 splat 与 mesh 各写了定制优化路径（硬件 quad 光栅、meshlet 流水线、ASTC 压缩、SH 顺序访存、深度量化），在消费级 GPU 上把混合模型渲染速度做到与纯 GS 基线相当。

---

## 技术方案

### 核心思想

3DGS 之所以慢，根源是**过绘制（overdraw）**：每个像素需要合成数百个重叠 splat。而场景中绝大部分其实是不透明表面——传统管线用带深度测试的纹理网格光栅化处理，overdraw 极低。

论文的关键洞察：**3DGS 本质是体积性的，依赖冗余的重叠覆盖；但场景主体是不透明表面，存在更高效的表示。**

于是提出 hybrid：尽可能用纹理网格建模场景，仅用高斯补充网格表达不了的部分（体积效应、薄几何、半透明、细节）。难点在于网格光栅化不连续，无法在可微框架里迭代优化——论文通过 hybrid rendering equation 解决了这点。

### 混合渲染方程（核心技术）

设某像素光栅化得到网格深度 $pt_{mesh}$ 与颜色 $c_{mesh}$，高斯 $i$ 在该像素的深度为 $pt_i$。每个网格顶点赋予一个遮挡强度 $\rho \in (0,\infty)$，光栅化到逐像素：

```math
\mathbf{c}_{\text{hybrid}}
= \mathbf{c}_{\text{mesh}}
+ \sum_{i=0}^{k-1}(\mathbf{c}_{i}-\mathbf{c}_{\text{mesh}})\,\alpha_i T_i
  \exp\!\left(-\rho\,\mathrm{ReLU}(pt_i - pt_{mesh})\right)
```

其中 $\alpha_i T_i$ 是高斯 $i$ 的 alpha 透过率（沿用 3DGS 的 $\alpha$、$T$ 累乘）。

**几何含义**：
- $c_{mesh}$ 取代了原始 3DGS 方程里的背景色项
- 额外的 $\exp(-\rho\,\mathrm{ReLU}(pt_i - pt_{mesh}))$ 由网格与高斯的**相对深度**决定
- $\rho \to 0$：高斯贡献不受网格限制
- $\rho \to \infty$：位于网格深度之后的高斯被完全截断（等价于硬遮挡）

**由此得到软遮挡**：部分与网格相交的高斯会**平滑消失**而非产生尖锐不连续；且 $c_{hybrid}$ 对每个高斯深度是**连续可微**的。

**副产品：原理化剔除方案**。当 $pt_i > pt_{mesh} - \rho^{-1}\ln\epsilon$ 时有

```math
\frac{\partial \mathbf{c}_{\text{hybrid}}}{\partial \mathbf{c}_i} < \epsilon
```

取 $\epsilon = 1/255$（沿用 3DGS 的 alpha 阈值），这些高斯可被剔除而对结果影响可忽略。

### 高效光栅化优化（工程亮点）

| 技术 | 说明 |
|------|------|
| **硬件光栅化 splat** | 用 camera-facing quad（2 三角形）替代 CUDA splat 光栅器；为保证 alpha 混合正确需按深度排序，用**单次全局 radix sort**（而非 CUDA 版的 per-tile 排序） |
| **三阶段混合渲染** | (1) mesh 不透明前向 pass（仅 diffuse）→ (2) 深度线性化 → (3) splat 硬件光栅化。使 GPU 深度测试实现硬遮挡 + 深度感知衰减实现软遮挡 |
| **激进剔除** | 丢弃 alpha < 0.01 的极低不透明度 splat，以及超过视口 20% 的超大 splat |
| **顺序 SH 访存** | 原始做法在排序后按线程 rank $i$ 访问散乱的 SH 系数 $s_i$，缓存/合并访问极差。改为**把 SH 评估融合进剔除阶段**（此时 rank 仍顺序），再把已求值颜色带着过排序/投影——把随机读变为顺序读 |
| **深度量化** | 深度量化为 16-bit key，减少 radix sort 趟数 |
| **GPU-driven meshlet** | 三角形预处理为 64 三角形/meshlet 并 Morton 排序 → 逐 meshlet AABB → compute shader 做视锥剔除 + workgroup prefix-sum + atomic 分配的 scan 式压缩 → indirect draw |
| **压缩纹理** | ASTC $6\times6$ 压缩，降低纹理带宽 |
| **程序化 UV 重建** | 移除逐顶点 UV 属性，在 vertex shader 中重建网格 UV，用 ALU 换带宽 |

### 训练配置

- PyTorch + 自定义 CUDA kernel；`nvdiffrast`（可微网格光栅化）+ `tinycudann`（神经场）
- 统一使用 **20,000 surfels** → 网格面数 < 100 万
- $\lambda_\alpha = 0.01$，$\lambda_\rho = 0.001$；神经场烘焙成纹理时 $P = 8$
- 训练用 NVIDIA A100；推理评测用 **RTX 5090**（Windows 桌面）
- 网格几何通过 **MILo**（mesh-in-the-loop，Guédon et al. 2025）的可微网格提取步骤隐式定义，避免局部连通性操作

---

## 公式

```math
\mathbf{c}_{\text{hybrid}}
= \mathbf{c}_{\text{mesh}}
+ \sum_{i=0}^{k-1}(\mathbf{c}_{i}-\mathbf{c}_{\text{mesh}})\,\alpha_i T_i
  \exp\!\left(-\rho\,\mathrm{ReLU}(pt_i - pt_{mesh})\right)
```

```math
pt_i > pt_{mesh} - \rho^{-1}\ln\epsilon
\;\Longrightarrow\;
\frac{\partial \mathbf{c}_{\text{hybrid}}}{\partial \mathbf{c}_i} < \epsilon
\qquad(\epsilon = 1/255)
```

---

## 实验结论

- **数据集**: Mip-NeRF360 全部 9 个场景，每 8 张留 1 张作测试；评测模型 700K–1.5M 三角形
- **基线**: GaussianSpa、3DGS-MCMC、MiniSplatting2（均为可跑消费级硬件的 splatting 方法）；另比 SuGaR（纯网格）、Gaussian Frosting、Nerf2Mesh、MILo
- **指标**: PSNR / SSIM / LPIPS；计时用 RTX 5090（30 帧 warm-up + 60 帧测量，2 倍训练分辨率）

**质量-速度权衡（10K / 30K / 100K / 300K 高斯预算）**：

| 配置 | 渲染时间 | LPIPS | 对比 |
|------|---------|-------|------|
| Ours 100K | **1.2 ms** | **0.312** | 3DGS-MCMC 100K: 1.3 ms / 0.338 |
| Ours 10K（garden 场景） | 0.88 ms | 0.348 | 3DGS-MCMC: 0.58 ms / 0.389 |

- 混合模型在 **LPIPS–时间** 权衡上优于所有纯 GS 基线；尽管多了 mesh 渲染开销，仍靠 overdraw 下降把时间追平基线
- SSIM 在 100K 以内最好；PSNR 一般接近最优
- **Unconstrained 设置**：与初始 splat 表示质量相当；显著优于 SuGaR；与 Gaussian Frosting 接近，但后者每场景用掉 **500 万+ splat**
- **纯网格对比表**：Ours (only mesh) 20.56 / 0.552 / 0.450，SuGaR 20.00 / 0.583 / 0.431；MILo 22.23 / 0.671 / 0.347 但用 12M 面

---

## 局限性

作者在 Figure 7 展示了两个失败案例：
1. **网格纹理分辨率不足**，无法表达背景外观
2. **表面几何重建不准**（几何本身有问题，非渲染问题）

其他隐含限制：
- 网格部分需要 MILo 类可微网格提取（间接依赖）
- 神经场需烘焙成 UV 纹理后才能脱离训练时的神经场开销
- 论文用 20K surfels 统一预算，未深入讨论 surfel 数量与质量的关系
- 评测集中于 Mip-NeRF360（室内为主），室外大场景与强全局光照场景未覆盖

---

## 相关工作

- [[2026-12-25_SpectraSim-GPU-Ray-Tracing-Microarchitecture]] — GPU 光线追踪微架构（互补：硬件层）
- [[2026-12-22-CoPaCT-Recursive-BVH-Prefetching-Hardware-Ray-Tracing]] — BVH 预取
- [[2026-12-26_Ellipsoid-KdTree-3DGS-Ray-Tracing]] — 3DGS 光线追踪加速
- [[2026-12-21-Adaptive-Rasterization-Compressed-SDF]] — 自适应光栅化
- [[2026-12-20-Feature-Line-Rendering-Rasterization-States-3DGS]] — 3DGS 光栅化状态
- [[Metalog Materials]] — BRDF 表示法（互补：材质侧）
- [[2026-12-22-NeuRender-Photorealistic-Generative-Rendering-Engine-Signals]] — 通用渲染引擎

---

## 实现建议

- **实现难度**: **高**（需要：可微网格光栅化 + 混合渲染方程的 CUDA kernel + 自研 splat 硬件光栅器 + meshlet 流水线 + 联合优化）
- **预期性能**: RTX 5090 上 100K 高斯 + 70 万面网格 → **~1.2 ms/帧**，LPIPS 0.312；与纯 3DGS-MCMC 100K 速度相当但画质更优
- **适用场景**:
  - ✅ 消费级/移动端实时新视角合成（需要硬件光栅化加速的典型场景）
  - ✅ 已有美术资产（纹理网格）+ 少量高斯补充细节的混合管线
  - ✅ 需要可微优化 + 高帧率同时满足的工程需求
  - ❌ 强全局光照 / 复杂焦散场景（网格+高斯的浅层表示无力）
  - ❌ 大规模室外场景（未验证）
- **对墨鱼丸的落地建议**:
  1. **先落地软遮挡方程本身**——这个公式与渲染后端无关，可独立实现，用于「网格 + 高斯」混合资产管线
  2. **剔除规则可直接复用**：$pt_i > pt_{mesh} - \rho^{-1}\ln(1/255)$ 是零成本的 AABB 级剔除条件
  3. **顺序 SH 访存优化**可单独移植到任何 3DGS 实现，属于通用性能改进（论文明确指出这是「transforms random post-sort reads into sequential reads」）
  4. 硬件 quad 光栅化 splat 的收益需实测评估——sort 开销在低 splat 数时可能不划算

---

## 一句话点评

**这是本期最"工程扎实"的一篇**：它没有提出新表示法，而是发现了 3DGS 生态里一个被忽视的结构性事实——**网格在高斯生态中几乎完全缺席，而网格恰恰是硬件光栅化最快的表示**。用软遮挡方程把两者缝合起来，是一个可以立刻借鉴到现有管线的方案。

值得注意的是它与同期 [[2026-12-28-Metalog-Materials-BRDF-Representation]] 形成有趣对照：Metalog 在**材质表示**上寻找第三条路，本篇在**几何表示**上做同样的事（3DGS / 网格 / 混合）。两篇论文的共同哲学是：**不要在既有范式内调参，要问"这个范式的根本假设是什么"**——3DGS 的根本假设是"一切皆高斯"，本篇指出这个假设在 80% 的场景像素上是浪费的。
