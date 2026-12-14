---
type: paper
created: 2026-12-14
updated: 2026-12-14
tags: [paper, fluid-rendering, siggraph-asia-2026, best-paper, differentiable-rendering, gaussian-splatting, splatting, inverse-problems, terahertz, wave-propagation, coherent-sensing]
status: processed
domain: fluid-rendering
agent: doumiao
source: https://dirichlet.xingyuchen.me/
---

# Dirichlet Splatting: Differentiable Rendering for Wave-Based Inverse Problems

> 🏆 **SIGGRAPH Asia 2026 Best Paper Award**（2026-12-08 官方公布；本笔记收录于 2026-12-14）

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Dirichlet Splatting: Differentiable Rendering for Wave-Based Inverse Problems |
| **作者** | Xingyu Chen, Wuqiong Zhao, Xinyu Zhang, Tzu-Mao Li (UC San Diego) |
| **发表** | ACM TOG · **SIGGRAPH Asia 2026 Best Paper** |
| **链接** | [项目页](https://dirichlet.xingyuchen.me/) · [arXiv 2610.00618](https://arxiv.org/abs/2610.00618) · [DOI](https://doi.org/10.1145/3842559) |
| **代码** | [GitHub: Asixa/Dirichlet-Splatting](https://github.com/Asixa/Dirichlet-Splatting) |
| **关联笔记** | [[2026-12-11-Szu-Tu-Wu-Chang-Syu-Liu-Chao-Liu-VITRO-Gaussian-Ray-Tracing-Refractive-Containers]] · [[2026-12-11-Zheng-Liao-Zhang-Gao-TimeResGS-Temporally-Resamplable-4D-Gaussian]] |

---

## 核心贡献

> 「Splatting 的基函数应当从图像形成物理推导出来」——在相干传感（雷达/声呐/太赫兹）中，点目标的点扩散函数是 **Dirichlet 核**而非 Gaussian。把 3DGS 的 Gaussian 换成 Dirichlet 核，参数数量少一个数量级。

1. **Dirichlet 点扩散函数（PSF）**：矩形窗 DFT 下，有限长复指数点反射体的响应为 Dirichlet 核

   $$\kappa_N(\Delta) = e^{-j\pi\frac{N-1}{N}\Delta}\cdot\frac{\sin(\pi\Delta)}{\sin(\pi\Delta/N)}$$

   其中 $N$ 为 DFT 窗长，$\Delta$ 为评估点与反射体中心的偏移。响应是**复数、振荡、周期**的；矩形窗约 **10% 连续谱能量落在主瓣之外**。旁瓣比与相位律由 $N$ 决定，**无需拟合**。

2. **相干合成（coherent compositing）**：前向模型为复数谱张量的**相干叠加**

   $$\hat Y(\mathbf f) = \sum_i \mathrm{splat}_i(\mathbf f), \qquad \text{power} = |\hat Y|^2$$

   **不需要深度排序也不需要 opacity**，天然支持 surfel 间的并行求值与干涉。

3. **Surfel-aware Dirichlet splat**：每个 surfel 二次辐射复振幅，幅度来自**面积、双向散射收缩 $V_i$、Fresnel 响应 $F_i$、自由空间扩散 $R_i^{-\gamma}$**，相位来自往返传播路径；位置/速度通过 Fourier 中心 $\mu_{i,\ell}$ 映射到 range / Doppler / azimuth 轴。

4. **Dirichlet Sliding Frank–Wolfe（DSFW）**：针对 Dirichlet 旁瓣带来的崎岖非凸优化地形，引入
   - **变量投影**：固定中心时闭式解复振幅 $b^\star=(G+\lambda I)^{-1}q$，把振幅从非线性搜索中消去；
   - **残差证书（residual certificate）**：$s(\mathbf x)=|\langle a(\mathbf x), \mathbf y - A b^\star\rangle|/\|a(\mathbf x)\|$，在候选网格上定位当前局部盆之外的潜在反射体位置；
   - **硬替换 + 滑动**：在证书极大值处替换效用最低的 primitive，并可选 Levenberg–Marquardt 联合精修中心。

---

## 技术方案

### 物理动机：为什么不是 Gaussian？

| | 3D Gaussian Splatting | Dirichlet Splatting |
|---|---|---|
| 观测模型 | 光学相机，直线传播 | 相干传感（雷达/声呐/太赫兹），**带限傅里叶空间** |
| PSF | Gaussian（无零点） | **Dirichlet 核**（有零点 + 旁瓣 + 依赖偏移的相位律） |
| 合成规则 | alpha blending（需深度排序、opacity） | **相干叠加**（无排序、无 opacity） |
| 基元 | 3D Gaussian（球） | **平面 surfel**（法向 + 面积） |
| 每基元自由度 | **58**（位置3 + 朝向3 + 尺度3 + SH48 + opacity1） | **13**（位置3 + 法向2 + 面积1 + 速度3 + 复振幅2 + 阻抗2） |

⭐ **自由度对比 58 → 13**，其中外观参数化的贡献最大（标量复反射率 + 材料阻抗 vs 方向性 RGB 球谐系数）。

### 前向模型保真度

在合成的三反射体距离谱上：
- **3 个 Dirichlet primitive** → NMSE **−120 dB**（数值下限）
- **96 个定宽 Gaussian primitive** → NMSE **−30.1 dB**（多用 **32×** 基元）

### 优化：DSFW 为什么必要？

Dirichlet 旁瓣会在目标函数中诱导**局部极小**：矩形窗第一旁瓣约 **−13 dB**，冷启动时梯度优化容易收敛到旁瓣极小而非真实反射体中心。DSFW 的四步组合正对这三个难点：

| 难点 | 对策 |
|---|---|
| 旁瓣极小 | 残差证书在候选网格上做全局搜索，跳出局部盆 |
| 振幅收缩 | 变量投影 + 硬替换，避免用"缩小错误基元振幅"来降残差 |
| 基元间耦合（干涉导致非对角曲率） | 证书用归一化残差相关，把邻域未表达贡献纳入效用度量 |
| 支撑扩散 | 硬替换限制基元预算，抑制向旁瓣与噪声扩张 |

---

## 与流体渲染的关系

⭐ **渲染方法论层面的强相关**（虽非直接面向流体）：

1. **「基函数应从物理推导」的范式**可直接迁移到流体渲染：
   - 烟雾/火焰的**粒子 splatting** 中，PSF 应反映湍流介质中的**多次散射**，而非简单的 Gaussian；
   - 水面**飞溅粒子**在空气中的扩散有各向异性 + 随距离的展宽特性。
2. **相干合成 vs alpha blending**：对**体积介质多次散射**（烟雾、雾、火焰），相干累加（复振幅求和再取模）比 alpha 混合更接近物理 —— 这与 [[2026-12-11-Szu-Tu-Wu-Chang-Syu-Liu-Chao-Liu-VITRO-Gaussian-Ray-Tracing-Refractive-Containers]] 的折射容器渲染同属"物理驱动的可微渲染"路线。
3. **速度作为基元属性**（Doppler 偏移）——若推广到**动态流场**（粒子速度 → 相位/频移），可能得到"速度感知的流场 splatting"，对**流体密度场重建**（如 PIV 粒子成像）有直接启发。

---

## 视觉质量

- **逼真度**：⭐⭐⭐⭐⭐（物理驱动的 PSF，参数效率极高）
- **风格化支持**：否（面向物理测量重构，非风格化）

## 性能预期

| 项 | 评估 |
|---|------|
| **计算类型** | 迭代优化（DSFW：变量投影 + 证书 + 硬替换 + LM 精修） |
| **参数效率** | 比 3DGS **少一个数量级**（每基元 58 → 13 自由度；基元数 32× 减少） |
| **收敛速度** | 论文报告**更快收敛 + 更高精度**（THz 断层成像） |
| **GPU 需求** | 中等；复数谱域运算为主 |

## 实现建议

- **着色器复杂度**：高（复数相干合成 + Fourier 域 splat）
- **管线要求**：复数张量运算、DFT 窗口、自适应基元管理；可作为可微渲染后端接入
- **推荐度**：⚠️ **谨慎推荐** —— 目标模态（THz/雷达）与流体渲染不直接对应，但**方法论价值高**：值得跟踪其"物理推导基函数"思路在流体粒子/体积渲染中的迁移

---

## 追踪要点

1. ⭐ 关注作者是否将 Dirichlet/相干合成推广到**光学相干**（数字全息、SAC 干涉）——若能，**流体密度场的光学重建**将直接受益。
2. 关注速度属性 → 相位模型的推广（对应流场重建的 Doppler 概念）。
3. 关注 DSFW 与其他非凸稀疏优化（匹配追踪、FIST）的对比。
4. 代码已开源（GitHub Asixa/Dirichlet-Splatting），可在本地验证其 demo 页面中的浏览器对比实验。
