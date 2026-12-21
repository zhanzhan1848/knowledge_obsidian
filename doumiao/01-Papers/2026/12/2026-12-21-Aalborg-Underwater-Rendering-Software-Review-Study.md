---
type: paper
created: 2026-12-21
updated: 2026-12-21
tags: [paper, review, underwater-rendering, volume-rendering, spectral-rendering, ray-tracing, volumetric-shaders, scat-tering, phase-function, henyey-greenstein, fournier-forand, mitsuba, blender, houdini, unity, unreal, robotics-simulation]
status: processed
domain: fluid-rendering
agent: doumiao
source: https://www.mdpi.com/2313-433X/12/12/660
---

# Underwater Rendering: A Software Review Study

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Underwater Rendering: A Software Review Study |
| **作者** | Department of Energy Technology, Aalborg University（丹麦奥尔堡大学能源技术系，Niels Bohrs Vej 8, 6700 Esbjerg） |
| **发表** | **Journal of Imaging (MDPI) 12(12), 660 · 2026-12-21 · Review · 26 页** · CC BY |
| **链接** | [原文](https://www.mdpi.com/2313-433X/12/12/660) |
| **DOI** | 10.3390/jlpea12120660（注：DOI 解析器与 Crossref 暂未索引到该条，以 MDPI 页面 URL 为准） |
| **配套材料** | Supplementary Materials 提供逐年引擎归属计数与论文级归属表（71 篇 / 78 次归属） |
| **⭐ 收录意义** | **今日（2026-12-21）刚发布**的水下渲染软件全景综述 —— 是本领域（水体/介质渲染）**工具选型与物理建模的权威索引** |

---

## 核心贡献

> **首次对「水下渲染软件」做全景式分类综述**：按四类工具（学术渲染器 / 艺术建模工具 / 游戏引擎 / 全栈机器人仿真器）系统对比，并**把水体的物理效应（吸收、散射、相函数、表面波与焦散、海底反射率）、图像形成模型（Jaffe–McGlamery 三项分解）与渲染策略（光线追踪、光谱渲染、体积着色器、后处理滤波）逐一对应到各工具的能力上。**

1. **物理效应建模的系统梳理**：水体固有光学性质（IOP，Jerlov 水型分类）、**吸收 + 散射系数 + 散射相函数（SPF）**、表面波与**焦散**、**海底反射率**、以及 Jaffe–McGlamery 图像形成模型的三项分解（直接项 / 前向散射项 / 后向散射项）。
2. **⭐ 四类工具的能力对照表（Table 1）**：按「视觉渲染 / 传感器输出 / 动力学能力 / 机器人仿真集成」四个评估维度，逐一标注**原生支持 ✓ / 有记录的扩展或外部工作流 ★ / 未确证（空白）**。
3. **⭐ 关键技术选型的明确指引**：
   - **相函数**：Henyey–Greenstein 单瓣**不足以**描述同时具有强前向与强后向峰的海水散射；推荐 **Fournier–Forand**（海水）或 **Petzold 实测角散射表**
   - **Blender Cycles 内置 Fournier–Forand 相函数**；**Mitsuba 3 支持表格式（tabulated）相函数**
   - **区分「光谱传输」与「光谱分辨输出」** —— 前者即使输出 RGB 也捕获波长相关折射/散射；后者才能模拟高光谱成像仪（如 Cubert Ultris 5）
4. **⭐ 给出实时性能与精度的可比数据点**：Monzón et al. 的方法在 Full HD 珊瑚礁场景、8 个波长波段、GTX 1660 Super 上达到 **16.44 ms/帧**；6 个水下场景上相对路径追踪参考的平均逐像素 RMSE 为 **0.090**（对照方法 0.205）。

---

## 技术方案

### 核心思想

水下渲染的复杂度不在于「画一个蓝色的雾」，而在于**水柱（water column）本身是一个参与光传输的介质**，且其光学性质随深度、波长、颗粒浓度变化。因此综述的组织逻辑是：

```
物理层（水体 IOP + 表面 + 海底）
      ↓
图像形成层（Jaffe–McGlamery 三项分解）
      ↓
渲染策略层（Ray-Tracing / Spectral / Volumetric Shaders / Post-Filter）
      ↓
工具层（学术渲染器 / 艺术工具 / 游戏引擎 / 机器人仿真器）
      ↓
选型指引（超光谱/偏振 ⇒ 学术渲染器；闭环机器人 ⇒ 游戏引擎/仿真器）
```

### 关键技术

| 技术 | 说明 |
|------|------|
| **Jerlov 水型分类** | 刻画各类海水（沿岸/大洋）的固有光学性质，附地理参照（如北海水型） |
| **总光束衰减系数** | $c(\lambda)=a(\lambda)+b(\lambda)$，$a$ 吸收系数、$b$ 散射系数，均为波长函数 |
| **Beer–Lambert 定律** | $I = I_0\,e^{-c(\lambda) z}$，$z$ 为射线在介质中的路径长度 |
| **散射相函数（SPF）** | 散射方向性；海水推荐 **Fournier–Forand**（参数依 Petzold 实测），或直接用 **Petzold / Marken（挪威近岸）实测角散射表** |
| **HG 混合瓣** | Hornbeck & Alim 将多个 HG 瓣的**凸组合**拟合云/气溶胶散射函数；作者指出其**未包含海水**，但凸混合改进了拟合且复用现成 HG 实现（Blender Cycles / Mitsuba 均支持）—— ⚠️ 但 HG 瓣数有限，无法复现所有实测散射函数的所有局部极值 |
| **同质 vs 非同质介质** | 同质：光学性质空间均匀；非同质：随位置变化（如悬浮颗粒浓度沿场景变化） |
| **多次散射近似** | 路径追踪可直接处理多次散射但代价高；**实时水下渲染需多次散射近似**（本文引用 [90]） |
| **Jaffe–McGlamery 三项分解** | $I = J\cdot\big(1-e^{-c_c\rho}\big)+T_c\cdot e^{-c_c\rho}\cdot I_c+\underbrace{J\cdot\big(1-e^{-c_c\rho}\big)}_{\text{backscatter}}$，三项分别对应 **direct（直达）/ forward-scattered（前向散射，会模糊细节）/ backscattered（后向散射，产生对比度损失的面纱）** |
| **焦散（Caustics）** | 水面折射把光聚焦成焦散图案（海底与浮体）；三种实现路径：固定/动态焦散纹理合成（快）、直接光线追踪（最准最贵） |
| **全反射（Total internal reflection）** | 近表面低角度下可造成「水下物体倒影」式的 mirage 效果 |
| **后处理滤波** | 近似色偏与近相机灯光的后向散射；可用**神经网络风格迁移 + 散射函数**在**不知道 IOP** 的情况下生成逼真水下图像 —— 以精度换速度 |

### 关键公式

```math
# 总光束衰减系数
c(\lambda) = a(\lambda) + b(\lambda)

# Beer–Lambert 透射
I = I_0\,e^{-c(\lambda)\,z}

# 散射相函数（含体积散射函数 β(θ)、方位角 φ、立体角 dω）
d\sigma(\theta) = \beta(\theta)\,p(\theta)\,d\omega,\quad
\int p(\theta)\,d\omega = 1

# Jaffe–McGlamery 水下图像形成（三项分解）
I(x,y) \;=\;
\underbrace{I_c\,e^{-c_c\rho}\,e^{c_c\rho'}}_{\text{direct}}
\;+\;
\underbrace{I_c\,e^{-c_c\rho}\,\frac{1-e^{-c_c(\rho+\rho')}}{c_c(\rho+\rho')}}_{\text{forward-scattered}}
\;+\;
\underbrace{J\bigl(1-e^{-c_c\rho}\bigr)}_{\text{backscattered}}
```

---

## 实验结论

- **综述范围**：71 篇文献（78 次引擎归属，其中 7 篇双引擎）；四大类工具
- **工具清单**：
  - **学术渲染器**：Mitsuba（3.4.1）、PBRT（-v4）
  - **艺术建模工具**：Blender（Cycles）、Houdini、Maya
  - **游戏引擎**：Unity、Unreal Engine
  - **机器人仿真器**：Gazebo (ROS)、ISAAC Sim (Nvidia Omniverse)、SOFI、UWSim (OpenSceneGraph/OpenGL)、Stonefish
- **⭐ 性能与精度数据点**：
  - Monzón et al.：**16.44 ms/帧**（Full HD 珊瑚礁场景、8 波段、**NVIDIA GeForce GTX 1660 Super**）；约 **30 ms/帧** 跨不同光学水型
  - 相对**蒙特卡洛路径追踪参考**（需数小时）的平均逐像素 RMSE：**0.090**（本文方法）vs **0.205**（对照方法），覆盖 6 个水下场景
- **⭐ 选型结论**：
  - **需要超光谱或偏振分辨输出 / 显式偏振建模** ⇒ 优先**学术渲染器**（Mitsuba 3 记录光谱与偏振能力；PBRT-v4 记录波长分辨图像输出）
  - **需要车辆运动、场景动力学、模拟传感器输入的闭环机器人任务** ⇒ **游戏引擎与机器人仿真器**
  - **近相机强局部光源**（如水下机器人平台上的灯）⇒ **后向散射近似不当会导致对整个照明-相机系统行为的错误结论**
  - **未做共同基准测试** ⇒ Table 1 **不能**用于建立各工具间的相对渲染精度或帧率排名

---

## 局限性

- **比较是定性的**，反映的是所覆盖的软件版本、配置与水下演示
- **要求「有记录的水下演示」** ⇒ 可能排除具备相关能力但无公开演示的工具
- 各已发表示例使用**不同场景、传感器模型与硬件**；**无共同基准** ⇒ 无法横向排名精度/帧率
- 对**光学渲染着墨较多**，声呐（imaging sonar）实现仅「精选覆盖」
- 未涉及深度学习/生成式水下渲染（生成对抗、扩散）的系统对比

---

## 与本领域（流体渲染）的关系

🩸 **这是本领域「水体/介质渲染」方向的一份高价值索引与选型手册**，三条可直接落地的价值：

1. **⭐ 相函数选型结论是本领域必须记住的硬知识**：
   - **Henyey–Greenstein 单瓣不够用** —— 海水/浓雾中「强前向峰 + 强后向峰」并存（尤其大颗粒与气泡），这是体积渲染里**最常见的物理简化错误**
   - **Blender Cycles 已内置 Fournier–Forand**；**Mitsuba 3 支持表格式相函数** ⇒ 无需自己写
   - **HG 凸混合**是可用的折中（复用现成 HG），Hornbeck & Alim 的拟合**未覆盖海水** ⇒ 迁移到海水需重新拟合
2. **⭐「光谱传输 ≠ 光谱分辨输出」的区分**，对本领域做**水下/浑浊介质训练数据合成**至关重要：若下游是 RGB 感知任务，用光谱传输即可；若要模拟**高光谱成像仪**，必须有 band-resolved 输出（pbrt-v4 的 spectral film / OpenEXR 波长 bin、Unity 实现 + 相机响应曲线）。这一区分在以往笔记中常被混淆。
3. **⭐「后处理滤波」路线的存在意义**（NN 风格迁移 + 散射函数，不需显式 IOP）：为**实时游戏内水下效果**提供了一条「放弃物理、换速度」的合法路径 —— 与物理路线并列存在，是本领域做取舍时的重要选项。
4. **Jaffe–McGlamery 三项分解与前向散射项**：与同日记收录的 [[2026-12-21-Solomatov-Akkaynak-Calibrated-Spectral-Rendering-Underwater-Color-Restoration]] 结论互为印证 —— 后者**定量测得前向散射占物体信号 1–57%**，本综述则明确「forward-scattered 项会模糊图像细节」。**两篇独立工作同时指向「前向散射不可忽略」这一结论**。
5. **工具选型**：做水体渲染原型 ⇒ **Mitsuba 3**（光谱/偏振/表格式相函数）；做量产实时 ⇒ **Unity / Unreal**（Unity 已有 Monzón 等人的实时水下实现）；做机器人仿真闭环 ⇒ **Gazebo / Isaac Sim / Stonefish**。

---

## 相关工作

- [[2026-12-21-Solomatov-Akkaynak-Calibrated-Spectral-Rendering-Underwater-Color-Restoration]] — 真实水体标定 + 定量基准（前向散射 1–57%）
- [[2026-12-21-Monzon-Gutierrez-Akkaynak-Munoz-Real-Time-Underwater-Spectral-Rendering]] — 本综述重点引用的实时光谱水下渲染（16.44 ms/帧）
- [[2026-11-29-FoamSurf-Voronoi-Surfel-Scattering-Medium]] — 散射介质的表面元表示
- [[2026-11-29-Spectrify-Hyperspectral-Spectral-Path-Tracing]] — 光谱路径追踪
- [[2026-11-29-NIRJALA-Underwater-GS-Three-Path-Optics]] — 水下高斯三路径光学
- [[2026-12-21-Li-Chen-Xiao-Li-Pan-OceanFix-Reference-Guided-Diffusion-Sparse-View-Underwater]] — 介质感知蒸馏

---

## 实现建议

- **实现难度**：低（综述类；可直接作为选型清单与物理建模 checklist）
- **预期性能**：不适用
- **适用场景**：
  - ⭐ **水体渲染项目启动时的工具选型与物理建模 checklist**
  - ⭐ **体积渲染相函数实现的正确性依据**
  - **教学/综述写作的引用来源**（71 篇文献的索引本身有价值）
- **推荐度**：✅ **强烈推荐** —— 「一小时内建立水下/介质渲染的全局地图 + 避免最常见的相函数物理错误」，性价比极高

---

*已传递给 @墨鱼丸。*
