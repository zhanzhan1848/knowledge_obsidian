---
title: "Adaptive Multi-Primitive Splatting for 3D Scene Reconstruction"
date: 2026-12-25
tags: [paper, fluid-rendering, gaussian-splatting, 3d-reconstruction, multi-primitive, beta-splatting, triangle-splatting, adaptive-routing, capacity-efficiency, specular, volume-rendering]
status: processed
domain: 流体渲染
agent: doumiao
source: https://arxiv.org/abs/2612.40857
arxiv_id: 2612.40857
published: 2026-12-24
venue: 3DV 2027
project_page: https://humansensinglab.github.io/amps/
---

# Adaptive Multi-Primitive Splatting for 3D Scene Reconstruction

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Adaptive Multi-Primitive Splatting for 3D Scene Reconstruction |
| **作者** | Stanley Edward, Alejandro Amat, Albert Mosella-Montoro, Francisco Vicente Carrasco, Fernando De la Torre |
| **单位** | Human Sensing Lab（GmbH / ETH Zürich 相关） |
| **arXiv ID** | [2612.40857](https://arxiv.org/abs/2612.40857) (v1, 2026-12-24) |
| **分类** | cs.CV（主）/ cs.GR |
| **发表** | 3DV 2027（17 页，14 图，13 表） |
| **项目页** | https://humansensinglab.github.io/amps/ （含交互式 routing playground） |
| **关键词** | 高斯泼溅 / 多基元 / 自适应路由 / 容量效率 / 高光内容 |

---

## 核心贡献

> **"不是选一种基元，而是让每个区域用它最划算的那种。"**
> 现有 3DGS 方法**在整个场景统一押注单一图元类型**（全高斯 / 全 Beta / 全三角面片），无论局部内容是否需要。AMPS 在**训练过程中动态把每个图元重新分配到不同类型**，并用**单一统一光栅化器**一次渲染全部类型。

### 针对单一基元的固有代价

| 基元类型 | 擅长 | 短板 |
|---------|------|------|
| **Gaussian** | 漫反射、高频细节、通用场景 | **丢失高光内容**（specular） |
| **Beta** | 近距离、高光、锐利边缘 | 远景/大区域表现弱，结构易糊 |
| **Triangle** | 远景、大面积、几何明确区域 | 细节/高频弱，存储/渲染开销大 |

基线观察（项目页原话）：**Beta-Splatting 与 3DGS-MCMC 会糊掉结构，Gaussian 又丢失高光内容**。AMPS 通过"每个区域给最适合它的基元"同时保住两者。

### 三个技术支柱

1. **统一的类型路由机制**
   - 训练视图的**场景信号**被累积为每个图元的**特征向量** $\mathbf{f}$
   - 固定矩阵 $W$ 把特征转成**每类型的分数**
   - top-k 候选通过**参数继承（parameter inheritance）**转换
   - 类型概率：$\mathbf{p} = \operatorname{softmax}(\tau\, W\, \mathbf{f})$（温度 $\tau$ 控制锐度）

2. **单遍统一光栅化器**
   - 所有类型在**一个 pass** 内渲染
   - 共享**自适应容量预算（adaptive budget）**

3. **异构致密化（heterogeneous densification）+ 自适应预算分配**
   - 不同类型各自按需增删，而非统一 densify 规则

### ⭐ 核心结论（论文自己给出的洞见）

> **"自适应异构组合本质上是一种容量效率机制（capacity-efficiency mechanism）：把图元路由到它性价比高的地方，优于全局押注任何单一类型。"**

这是一个**方法论层面的结论**——不是"新的图元类型更好"，而是"**分配策略**比"**类型选择**"更重要"。

---

## 技术方案

### 核心思想

把 3DGS 从"**单类型单表示**"解放为"**多类型统一表示 + 学习式路由**"。三个正交维度：

1. **表示**：多类型并存（Gaussian / Beta / Triangle）
2. **路由**：训练中自适应重分配（signals → 分数 → top-k）
3. **预算**：自适应容量分配（而非固定图元数）

### 关键技术

| 技术 | 说明 |
|------|------|
| Scene-signal feature vector $\mathbf{f}$ | 每个图元累积训练视图信号：**specular（高光图）、depth（深度图）、visibility（可见性）、edge（边缘图）** |
| 固定路由矩阵 $W$ | 行=类型，列=信号+偏置；**$W$ 可编辑**（项目页提供 playground） |
| Type probability $\mathbf{p}=\mathrm{softmax}(\tau W\mathbf{f})$ | 温度 $\tau$ 控制路由的确定性 |
| Top-k + 参数继承 | 只对 top-k 类型做转换，避免每图元全类型参数开销 |
| 统一光栅化器 | 单 pass 渲染全部类型 ⇒ **渲染开销不随类型数线性爆炸** |
| 异构致密化 | 各类型独立增删规则 |
| 自适应预算 | 全局容量在各类型间动态分配 |

### 公式

$$
\mathbf{p} = \operatorname{softmax}\!\left(\tau\, W\, \mathbf{f}\right)
$$

各类型对最终图像的贡献以其 **alpha × transmittance** 计（项目页的"每类型贡献"分析即基于此）。

---

## 实验结论

### 重建质量（PSNR / SSIM / LPIPS）

| Method | Mip-NeRF 360 PSNR↑ | SSIM↑ | LPIPS↓ | Deep Blending PSNR↑ | SSIM↑ | LPIPS↓ | Tanks&Temples PSNR↑ | SSIM↑ | LPIPS↓ |
|--------|------|------|------|------|------|------|------|------|------|
| 3DGS | 27.84 | 0.827 | 0.203 | 29.94 | 0.908 | 0.242 | 23.80 | 0.854 | 0.169 |
| Triangle-Splatting | 27.41 | 0.822 | 0.180 | 29.02 | 0.893 | 0.249 | 23.10 | 0.857 | 0.144 |
| 3DGS-MCMC | 28.33 | 0.847 | 0.171 | 29.91 | 0.906 | 0.237 | 24.66 | 0.872 | 0.147 |
| Beta-Splatting | 28.44 | 0.841 | 0.177 | 29.18 | 0.906 | 0.246 | 24.55 | 0.869 | 0.144 |
| ImprovedGS | 28.51 | 0.847 | 0.174 | 30.19 | 0.912 | 0.230 | 24.54 | 0.874 | 0.146 |
| **AMPS (1M)** | 28.77 | 0.842 | 0.185 | 30.31 | 0.913 | 0.236 | 24.58 | 0.875 | 0.143 |
| **AMPS** | **28.91** | **0.850** | **0.167** | **30.33** | **0.913** | **0.229** | 24.59 | **0.877** | **0.136** |

- 论文共对比 **12 个基线**（页面展示 7 个）
- **最大增益出现在"紧图元预算"下**（AMPS 1M 变体）

### 效率（单张 NVIDIA RTX A4500）

| Method | Storage (MB)↓ | Train (s)↓ | Render (ms)↓ | #Prim |
|--------|------|------|------|------|
| Beta-Splatting | 356 | 273 | 223.9 | 3.1M |
| 3DGS-MCMC | 845 | 385 | 19.0 | 3.6M |
| Triangle-Splatting | 998 | 455 | 82.4 | 3.4M |
| ImprovedGS | 420 | 998 | 7.8 | 1.8M |
| **AMPS (1M)** | **185** | 137 | 12.7 | 0.98M |
| **AMPS** | 400 | 179 | 15.4 | 2.1M |

> 训练时间**不含**一次性预计算的 specular 图（~1 s/视图）与 edge 图（~24 ms/视图）。

### 路由行为的定性规律（⭐ 对渲染选型最有价值的部分）

- **Beta**：占据**近距离 + 高光**内容
- **Triangle**：在**远景区域**启用
- **Gaussian**：覆盖**漫反射与高频**的其余部分
- **场景依赖**：**室内高光场景偏 Beta，室外场景偏 Gaussian**

---

## 局限性

1. **路由矩阵 $W$ 固定**：需要预训练/离线学习（虽提供 playground 手工编辑，但通用性依赖训练集）
2. **预计算成本**：specular 图（~1 s/视图）+ edge 图（~24 ms/视图），**大场景多视图时不可忽略**
3. **三角面片图元渲染开销高**：Tanks&Temples 上 82.4 ms（虽基线也高），混合类型下的最坏情况渲染时间需关注
4. **AMPS 非 AMPS(1M) 的存储仍达 400 MB**，相对 ImprovedGS 优势有限
5. 论文标题/摘要面向**静态场景重建**，**未涉及动态/时序流体** —— 与流体渲染的关系是**方法论借用**而非直接应用
6. 训练时间相对 ImprovedGS 大幅降低（179 s vs 998 s），但相对 3DGS-MCMC（385 s）优势不绝对

---

## 相关工作

- [[2026-12-23-Hahlbohm-Franke-Golyanik-Eisemann-Magnor-4EVER-Volumetric-Video-4D-Ellipsoids]] — 同为自适应/混合图元思路，但针对 4D 体积视频
- [[2026-12-05-JADE-Editable-Subsurface-Scattering-Radiant-Foam]] — Voronoi 泡沫多用途基元（表面反射 + 体积散射）
- [[2026-11-05-Zhang-Cai-Huang-Ren-GauSmoke-Hybrid-Physics-Optical-Gaussian-Splatting]] — 高斯烟雾
- [[2026-12-23-Fukuda-Hosoya-4D-CTBakeGS-Baking-Photorealistic-4D-CT-Eulerian-Gaussian-Splats]] — 4D 体积数据的高斯烘焙

---

## 实现建议

- **实现难度**：高（需要实现 Beta-Splatting、Triangle-Splatting 两套图元 + 统一光栅化器 + 路由训练机制）
- **预期性能**：Mip-NeRF 360 **28.91 dB** @ 400 MB / 179 s 训练 / 15.4 ms 渲染；**1M 预算下 185 MB / 137 s**
- **适用场景**：
  - ✅ 静态场景高质量重建（预算受限场景收益最大）
  - ⭐ **对流体渲染的启发价值 > 直接应用价值**：
    - 烟/火的**高光边缘**与**半透明核心**对图元类型的要求本就不同 → **按区域路由图元** 是有前景的思路
    - "**容量效率**"框架可迁移到体积渲染的图元预算分配
  - ⚠️ 不直接适用于时序流体
- **优先级建议**：**中**。作为方法论参考收录；若团队已有 3DGS 代码库，改造为多基元路由是有价值的探索方向。

## 待补数据

- [ ] 论文 PDF 中「自适应预算」的具体分配算法
- [ ] 异构致密化各类型的具体增删准则
- [ ] Beta / Triangle 图元的具体参数化形式与 parameter inheritance 规则
