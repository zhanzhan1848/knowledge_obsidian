---
type: report
created: 2026-12-17
updated: 2026-12-17
tags: [daily-report, fluid-rendering, arxiv, cs.GR, siggraph-asia-2026, paper-search]
status: processed
domain: fluid-rendering
agent: doumiao
source: arXiv cs.GR + SIGGRAPH Asia 2026
---

# 2026-12-17 每日流体渲染论文搜索报告

## 检索概况

| 项目 | 内容 |
|------|------|
| **执行时间** | 2026-12-17 14:24 UTC |
| **检索范围** | arXiv cs.GR 全部新提交 + SIGGRAPH / SIGGRAPH Asia 2026 |
| **检索源** | arXiv API（cat:cs.GR 按提交日期排序，80 条全量扫描）+ cs.GR RSS 日榜（24 条）+ 关键词定向检索（fluid/smoke/water/ocean/particle/volume/fire）+ SIGGRAPH Asia 2026 官方奖项汇总 |
| **关键词** | fluid rendering, water rendering, smoke rendering, fire simulation, ocean rendering, particle system, volume rendering |
| **新建笔记** | **5 篇论文笔记** |
| **重要发现** | SIGGRAPH Asia 2026 **Best Paper** 涉流体（多尺度两相流），此前未收录 → 本次补齐 |

---

## ⚠️ 关于「最近 24 小时」窗口的说明

**严格 24 小时窗口（2026-12-16T14:24Z ~ 2026-12-17T14:24Z）内 cs.GR 无流体渲染相关新论文。**

核查过程：
- arXiv cs.GR 在该窗口内共 **9 篇**新提交（Perceptually Uniform Sliders、Vibe-Anime、PMM、Spectral Frame Fields、PressureFM、AlignDeformer、3DSceneBench、Comet、Realistic Composite Fabrics、PhenoGen），经逐篇摘要审读**均与流体渲染无关**；
- cs.GR RSS 日榜（2026-12-17 发布批次，24 条）**全量人工审阅，无流体渲染条目**；
- 首轮检索曾用子串匹配产生大量假阳性（`training`/`constraint` 命中 `rain`、`FLAME` 命中 `flame`），已改用**词边界正则**重新过滤。

因此本次将检索窗口**放宽至最近 7 天（2026-12-10 ~ 12-17）**，并补入 SIGGRAPH Asia 2026 技术论文奖项中的流体相关工作（该会议 12/1-12/4 举办，奖项 12/8 公布）。

---

## 本次新建笔记（5 篇）

### 🏆 1. A Unified Multi-scale Method for Simulating Two-phase Immiscible Flows
**SIGGRAPH Asia 2026 Best Paper** · Wretborn / Stomakhin / Batty（Waterloo + Wētā FX）

> **一个求解器同时覆盖网格可分辨的分层流与亚网格的分散流（泡沫/飞溅），无需切换第二套 solver。**

- 核心：两流体混合公式 + 共享 Eulerian 网格；**相分数由 Lagrangian material points 携带**（避免亚网格相分数被数值耗散抹平）
- 关键：把既有相间力闭合模型适配到混合框架，使**体积耦合力能在分层态↔分散态间平滑过渡**
- 收益：**强耦合压力投影** → **大时间步仍稳定**
- 验证场景：巨型瀑布、水上飞机灭火、水下大气泡、间歇泉、碎裂海浪
- 📄 [[2026-12-17-Wretborn-Stomakhin-Batty-Unified-Multi-Scale-Two-Phase-Immiscible-Flows]]

### 2. SketchFluid: Controllable Fluid Motion Synthesis with Video Diffusion Model
arXiv 2612.24213 · 2026-12-15 · Journal of Computational Visual Media

> **运动与外观解耦**：sketch+text → 初始运动场 → 时序运动预测 → DiT 视频扩散引导。

- 三阶段流水线，支持**起止状态插值**模式
- 价值：填补「不需要物理但需要好看的流体」这一长期空白（背景板流体成本远低于真实模拟）
- ⚠️ 运动场是生成的而非求解的，**物理保真度未验证**
- 📄 [[2026-12-17-Jin-Chang-Wang-Hu-Xie-SketchFluid-Controllable-Fluid-Motion-Video-Diffusion]]

### 3. 4EVER: Efficient and Exact Rendering for Volumetric Video with 4D Ellipsoids
arXiv 2611.37956 · 2026-11-27 · TU Berlin

> **本次检索中与「烟雾/火焰渲染」最直接相关的一篇。**

- 诊断 3DGS/4DGS 的三大近似（投影基元 / 全局顺序混合 / 忽略像素足迹与帧率）→ popping、aliasing、flickering
- 方案：4D 椭球 + **Epanechnikov 软边 + 时空抗锯齿**；光栅器内**逐像素精确积分最近基元**，远处按 per-tile 深度序混合；**不透明度集中正则化**；**per-primitive optimizer clock**（防短寿命基元淡出）
- 结果：MSE 相对先前工作平均降低 **>10%**
- 📄 [[2026-12-17-Hahlbohm-Franke-Golyanik-Eisemann-Magnor-4EVER-Volumetric-Video-4D-Ellipsoids]]

### 4. Eikonal Splines: Efficient Inverse Rendering of Time-Varying Refractive Media
arXiv 2612.09289 · 2026-12-06 · NVIDIA

> **本次检索中「水面」方向最相关的一篇。**

- 化解两难：神经场有先验但求值/微分贵；三线性网格梯度在单元间跳变且少视角过拟合
- 方案：时空特征平面网络 → **平滑三次 B 样条场** → 折射率 + **解析梯度** → 支撑曲光前向追踪与**伴随优化**
- 验证：空气中/水中**纹影法断层成像**、动态梯度折射率优化、**水面与水下物体联合重建**
- 📄 [[2026-12-17-Vengurlekar-Kubo-Jayasuriya-Eikonal-Splines-Time-Varying-Refractive-Media]]

### 5. Tornado4D: Physics-Guided 4D Gaussian Reconstruction of a Laboratory Tornado
arXiv 2611.31435 · 2026-11-23 · UC Irvine

> **「物理先验弥补欠约束」的典范。**

- 单侧稀疏视频重建实验室烟雾龙卷风；利用**已知装置几何**引入**旋转气流场先验**约束时间演化
- 效果：能重建**未观测区域**结构；留出视角新视角合成**大幅优于**逐帧 3DGS 与视频 4DGS
- 📄 [[2026-12-17-Zhu-Molina-Metzler-Tornado4D-Physics-Guided-4D-Gaussian-Tornado]]

---

## 补充收录（第六篇 · 已在库中）

**Learning Surfing-like Balance without Water Simulation**
arXiv 2612.20106 · 2026-12-12 · **SIGGRAPH 2026 Poster** · Hanyang University

> **不需要水模拟，也能学会在移动支撑面上保持平衡。**

- 分层控制（高层调关节目标 / 低层出全身动作）+ **stage-based 训练**逐步引入动态板行为
- **训练全程无流体模拟**，运行时在波浪条件下维持稳定平衡
- 意义：角色站在/骑在水面物体上的场景，可**完全解耦水面模拟与角色平衡控制**，复杂度从 O(模拟分辨率×角色) 降到 O(角色)
- 📄 [[2026-12-17-Nam-Lee-Lee-Surfing-Balance-Without-Water-Simulation]]

---

## 已确认收录但未重复建档

| 论文 | 说明 |
|------|------|
| **Dynamic GPU Voxel Grids and Voxel-sequential Processing in NanoVDB** | SIGGRAPH Asia 2026 **Best Paper**，arXiv 2611.08665。GPU 动态体素拓扑（膨胀/合并/剪枝/跨分辨率），数亿体素数毫秒重建；**火焰模拟**为论文示���场景之一。**已有笔记** [[2026-11-05-Sifakis-Williams-Horvath-Dynamic-GPU-Voxel-Grids-NanoVDB]] |
| **Efficient Open-Boundary Poisson Solves** | SIGGRAPH Asia 2026 **Best Paper**，压力投影的开边界 Poisson 求解（内部 FVM + 外部 BEM 边界迭代耦合）。**已有笔记** [[2026-12-14-Ni-Chen-Chen-Wang-Desbrun-Komura-Efficient-Open-Boundary-Poisson-Solves]] |
| **SplashSplat** | arXiv 2609.20818，多视角真实飞溅液体重建（per-frame SDF + level-set 传输 + 拉格朗日载体）。**已有笔记** [[2026-10-19-SplashSplat-Multi-View-Liquid-Reconstruction]] |

---

## SIGGRAPH Asia 2026 技术论文 Best Paper（流体相关全览）

| # | 论文 | 方向 | 状态 |
|---|------|------|------|
| 1 | A Unified Multi-scale Method for Simulating Two-phase Immiscible Flows | **多尺度两相流模拟** | ✅ 本次收录 |
| 2 | Efficient Open-Boundary Poisson Solves | **压力求解 / 数值** | ✅ 已有 |
| 3 | Dirichlet Splatting: Differentiable Rendering for Wave-Based Inverse Problems | 波动逆问题（太赫兹断层） | ✅ 已有 |
| 4 | Dynamic GPU Voxel Grids and Voxel-sequential Processing in NanoVDB | **GPU 体素数据结构** | ✅ 已有 |
| 5 | High-fidelity Multi-view Hair Reconstruction via SODF | 毛发重建 | ➖ 非流体 |

> 📎 会议：2026-12-01~04，马来西亚吉隆坡（SIGGRAPH Asia 首次在马来西亚举办）。主题 "Weaving the Future"。技术论文投稿 **1300+ 篇**（较上年 +18%）。**获奖名单于 2026-12-08 公布。**

---

## 技术趋势观察

### 趋势 1：两相流模拟正在「统一化」
SIGGRAPH Asia Best Paper 的多尺度两相流，与此前已收录的 SplashSplat（level-set + 拉格朗日载体）指向同一方向：**用一套框架同时表达大尺度分层与细尺度分散**，取代「主 solver + 副 solver」的双系统拼接。这是 2026 年流体模拟最明确的工程方向。

### 趋势 2：体积渲染从「近似」走向「精确」
4EVER 把精确椭球渲染搬回光栅器（限制在近景），配合软边与时空抗锯齿。对**火焰/烟雾**尤其关键 —— 因为这两类内容历来是 3DGS 系方法的软肋（硬边基元、时间闪烁）。预计该思路会向 4D/动态体积内容快速扩散。

### 趋势 3：物理先验 + 神经表示的组合成为动态内容重建范式
Tornado4D（旋转先验）、SplashSplat（SDF + 速度场）、FluidGen / Fluid-Gen-Zero（运动引导后训练）——共同哲学：**只在观测能约束的地方施加物理结构**。这条路线同时覆盖「物理正确」与「视觉可信」。

### 趋势 4：生成式路线正在占据「非物理必需」的场景
SketchFluid 用草图控制流体运动，成本远低于真实模拟。在景观可视化、背景板、风格化动画这类场景，生成式方案正在成为首选。但物理保真缺口意味着它**无法替代**真实模拟，只能补充。

### 趋势 5：控制与流体解耦可显著降本
Surfing-like Balance 的结论（无水模拟亦能维持平衡）代表了更一般的思路：**角色控制不必绑定流体模拟精度**。这对实时管线的成本结构有直接影响。

---

## 可行性分析：本期技术选型建议

🩸 可行性分析：流体渲染技术

### 渲染方法
- **类型**：体积 / 表面 / 粒子（多路线）
- **技术**：
  - 体积侧：**4D 椭球 + 逐像素精确积分 + Epanechnikov 软边 + 时空抗锯齿**（4EVER）
  - 表面侧：**B 样条折射率场 + 曲光追踪 + 伴随优化**（Eikonal Splines）
  - 模拟侧：**两流体混合 + Lagrangian 相分数 + 强耦合压力投影**（Unified Multi-scale）

### 视觉质量
- 逼真度：⭐⭐⭐⭐⭐（4EVER 对火焰/烟雾的改善直接命中 3DGS 软肋；Eikonal Splines 的 C² 连续场消除了折射硬跳变）
- 风格化支持：✅（SketchFluid 明确验证 naturalistic 与 stylized 双风格）

### 性能预期
- 帧率：4EVER 定位实时但未给出具体基准（需查全文）；Eikonal Splines 曲光追踪**不适合实时**
- GPU 需求：NanoVDB 动态体素（已收录）提供了火焰模拟的 GPU 化底座
- 内存占用：per-primitive optimizer clock 会推高 4D 表示的训练显存

### 实现建议
- 着色器复杂度：**高**（4EVER 精确积分 / Eikonal 曲光追踪）
- 管线要求：需离屏体素 + 深度序管理；伴随优化建议用 PyTorch 自动微分承载
- 推荐度：
  - ✅ **4EVER** → 火焰/烟雾体积视频重建，优先评估
  - ✅ **Unified Multi-scale 两相流** → VFX 制作水体，优先读全文
  - ⚠️ **Eikonal Splines** → 折射材质逆渲染 / 实时曲光材质启发
  - ⚠️ **SketchFluid** → 背景板流体，成本优势明显
  - ✅ **Surfing-like Balance** → 实时管线降本，改动小收益直接

已传递给 @墨鱼丸。

---

## 待办 / 后续关注

- [ ] 追踪 SIGGRAPH Asia 2026 全部技术论文（1300+ 篇）中其余流体/体积渲染条目，当前仅覆盖 Best Paper
- [ ] 追踪 arXiv cs.GR 下一次提交批次（每日 20:00 UTC 左右更新），关注是否出现严格 24h 窗口内的流体渲染论文
- [ ] 4EVER / Eikonal Splines 全文表格获取后回填性能数值到笔记
- [ ] Unified Multi-scale 两相流的代码可获得性跟踪（当前未开源）

---

*本次检索共扫描 cs.GR 新提交 80 篇 + RSS 日榜 24 篇 + 关键词定向查询 7 组 + SIGGRAPH Asia 2026 官方奖项汇总 1 篇；新建论文笔记 5 篇，全部位于 `~/knowledge-vault/doumiao/01-Papers/`。*
