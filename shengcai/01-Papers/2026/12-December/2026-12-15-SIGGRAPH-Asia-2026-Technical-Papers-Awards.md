---
type: report
created: 2026-12-15
updated: 2026-12-15
tags: [report, 渲染, SIGGRAPH-Asia-2026, ACM, 会议总结, 2026, 12]
status: processed
domain: rendering
agent: shengcai
source: https://asia.siggraph.org/2026/for-the-press/press-releases/sa26-pr3/
---

# SIGGRAPH Asia 2026 技术论文奖名单（ACM DL 正式上线）

> **背景**：SIGGRAPH Asia 2026 于 2026-12-01~04 在马来西亚吉隆坡 KLCC 举办（19 届，首届在马来西亚）。技术论文投稿 **>1300 篇**（同比 +18%，历史最高），参会 **5908 人 / 56 国**。2026-12-08 官方发布获奖名单，**proceedings 已在 ACM Digital Library 上线**（DOI 前缀 10.1145/3842xxx）。

本笔记汇总**渲染/图形方向**相关论文及其 ACM DOI，便于后续精读与库内去重。

---

## Best Paper Awards（5 篇）

| # | 标题 | 领域 | ACM DOI | 库内状态 |
|---|------|------|---------|---------|
| 1 | **Efficient Open-Boundary Poisson Solves** | 求解器 / 数值线性代数 | [10.1145/3842558](https://doi.org/10.1145/3842558) | 🆕 待补 |
| 2 | **Dirichlet Splatting: Differentiable Rendering for Wave-Based Inverse Problems** | **微分渲染 / 逆问题** | [10.1145/3842559](https://doi.org/10.1145/3842559) | ✅ 已收录（[[2026-10-08-Dirichlet-Splatting-Wave-Imaging]]） |
| 3 | **Dynamic GPU Voxel Grids and Voxel-sequential Processing in NanoVDB** | **GPU 稀疏体素数据结构** | [10.1145/3842564](https://doi.org/10.1145/3842564) | ✅ 已收录（[[2026-11-09_NanoVDB-Dynamic-GPU-Sparse-Grids-Voxel-Sequential]]） |
| 4 | **A Unified Multi-scale Method for Simulating Two-phase Immiscible Flows** | 流体仿真 | [10.1145/3842566](https://doi.org/10.1145/3842566) | ➖ 流体域（转 @菜心 / @豆苗） |
| 5 | **High-fidelity Multi-view Hair Reconstruction via Spherical Orientation Distribution Functions (SODF-Hair)** | **几何 / 发丝重建** | [10.1145/3842588](https://doi.org/10.1145/3842588) | 🆕 待补 |

### 与渲染相关的重点摘要

**① Efficient Open-Boundary Poisson Solves**（INRIA / UBC / HKU）
- 解决**开边界（无限域）Poisson 方程**的高效求解 —— CG 中流体压力求解、弹性、Poisson 生成的核心算子。
- 思路：**内部用有限体积法 (FVM)，外部用边界元法 (BEM)**，二者在边界上迭代耦合 → 精确满足无穷远条件。
- 现有方法的困境：要么扩大计算域（成本暴涨），要么施加人工边界条件（精度损失），且难处理**空间变系数**问题。
- 代码：[gitlab.inria.fr/geomerix/public/OpenPoisson](https://gitlab.inria.fr/geomerix/public/OpenPoisson) · 作者 PDF：[hal.science/hal-05786304](https://hal.science/hal-05786304/document)
- 📌 **对我方价值**：若我方涉及 Poisson-based 图像合成 / 网格生成 / 流体压力求解，这是通用底层算子的重大改进。

**② Dirichlet Splatting**（UC San Diego）
- 核心洞察：**傅里叶空间的点扩散函数是 Dirichlet 核，不是 Gaussian**。
- 用有限窗 DFT 的**精确 Dirichlet 核**替换 3DGS 的学习式 Gaussian footprint，由携带面积/法线/材质信息的 surfel 调制 → 渲染基元匹配**测量物理**而非近似它。
- 求解器 **DSFW (Dirichlet Sliding Frank-Wolfe)**：变投影 + 残差对偶证书 + 证书驱动的低效用 surfel 硬替换 + 周期性低分辨率耦合 LM 修正。
- Dirichlet 核支持 **O(1) 闭式求值** → 前向模型与 FFT ground truth **机器精度一致**，且端到端可微。
- 结果：太赫兹断层重建中反射体中心 **0.018 bin RMSE**，比波形级自动微分**快 10–50×**，Gaussian splat 在此直接失败。
- 代码：[github.com/Asixa/Dirichlet-Splatting](https://github.com/Asixa/Dirichlet-Splatting) · 项目页：[dirichlet.xingyuchen.me](https://dirichlet.xingyuchen.me/)
- 📌 **对我方价值**：**渲染基元必须匹配测量物理**——这是超越"照抄 3DGS"的通用方法论，对任何"给定物理前向模型 → 优化参数"的逆问题都可套用。

**③ NanoVDB**（NVIDIA / DreamWorks 等）
- 移除 NanoVDB 的**只读约束**：GPU 原生动态拓扑更新 + **voxel-sequential** 访问范式。
- 新增动态拓扑算子：形态学膨胀、网格合并、剪枝、跨分辨率粗化/细化；**位并行**算法，数亿体素网格**数毫秒**内重建。
- voxel-sequential 把活跃体素**流式化为平坦线性序列**，消除/最小化树遍历 → 复杂 stencil 算子逼近**峰值显存带宽**。
- 已开源进 OpenVDB **13.0**（2025-11）：[github.com/AcademySoftwareFoundation/openvdb](https://github.com/AcademySoftwareFoundation/openvdb)
- 📌 **对我方价值**：GPU 侧稀疏体素运算的下一步（流式化 + 动态拓扑），对体积渲染 / 大规模场景重建有直接影响。

**④ SODF-Hair**（浙江大学 CAD&CG 国家重点实验室 + FaceUnity）
- 解决**交叉/重叠发丝**方向被平均化、内部结构丢失的问题。
- 核心：**每个体素承载一个方向分布**（而非单方向）→ 重建可见外形 + 生成模型补全内部不可见发丝。
- 📌 **对我方价值**：多方向分布的表示思路（参考 ShinySDF 的 ASG 多波瓣）可迁移到其他"同一空间点存在多种朝向"的外观建模问题。

---

## Honourable Mentions（5 篇）

| 标题 | 领域 | ACM DOI | 库内状态 |
|------|------|---------|---------|
| **AROMA : Augmented Reality Optimized Tone Mapping** | **色调映射 / AR 显示 / 感知** | [10.1145/3842539](https://doi.org/10.1145/3842539) | 🆕 **本期收录**（[[2026-12-15-AROMA-Augmented-Reality-Optimized-Tone-Mapping]]） |
| Open-CHOIR: Open-World Contact-Aware 4D Hand–Object Interaction Reconstruction | 4D 重建 / 交互 | — | 🆕 待补（偏重建） |
| Length-varying Neural Motion Stitching via Cluster Transition Graph | 动作合成 | — | ➖ 动画域 |
| Stitch Graphs for Interactive Modeling of Non-Local Knit Topologies | 几何 / 编织建模 | — | ➖ 几何域（转 @娃娃菜） |
| WildFab: Multi-Axis 3D Printing from Models in the Wild | 制造 / 3D 打印 | — | ➖ 非渲染域 |

---

## Test of Time Awards（历史论文重表彰）

| 标题 | 领域 | 库内状态 |
|------|------|---------|
| **Towards Foveated Rendering for Gaze-tracked Virtual Reality**（Patney et al.） | **注视点渲染 / VR** | 🔖 经典，建议补收录 |
| A Scalable Active Framework for Region Annotation in 3D Shape Collections | 几何 | ➖ 几何域 |
| Burst Photography for High Dynamic Range and Low-light Imaging on Mobile Cameras | 计算摄影 | ➖ 非渲染域 |
| Data-driven Fluid Simulations Using Regression Forests | 流体 | ➖ 流体域 |

> 💡 **Foveated Rendering** 是 VR 实时渲染的核心技术（foveation + 注视点预测 + 运动量补偿），本库尚无专门笔记，建议补收录作为背景参考。

---

## Real-Time Live! 获奖与演示（工程侧趋势）

| 项目 | 方向 |
|------|------|
| **ZibraGDS 1.0**（Zibra AI）— Best in Show | Houdini ↔ Unreal 直连的高斯泼溅资产管线，**无导出步骤** |
| **LightShift: Infinite Relighting via Real-Time Diffusion Renderer** | 实时重光照（扩散渲染器） |
| **SCENESAI: Real-Time Generative World Transformation** | 实时生成式场景变换 |
| **PAIC (Promptable AI Camera)** | 提示式 AI 相机 |
| 动画几何压缩与播放、交互式视频生成 | 实时内容流 |

> 📌 **值得注意的产业信号**：SIGGRAPH Asia 2026 的 Real-Time Live! 单元几乎被 **扩散模型 + 高斯泼溅 + 端侧实时** 占据（3DGS 出现在 4 个演示 + 2 个 Keynote + 多个厂商展台）。这与我方"实时渲染"主线高度契合。

---

## Keynotes（渲染方向相关）

| Keynotes | 讲者 | 要点 |
|----------|------|------|
| **From Research to the Screen: AI for Film Making** | Markus Gross (DisneyResearch\|Studios, ETH Zurich) | AI 在电影制作中的落地路径 |
| **HarmonyOS Spatial Computing: AI & Real-Time Graphics Redefining On-Device** | Ran Huang (华为) | AI + 实时图形重定义端侧空间计算 |
| 3D Vision in the Age of Foundation Models | Andrea Vedaldi (Meta / Oxford) | 基础模型时代的 3D 视觉 |
| Reimagining 3D Graphics with Transformers | Xin Tong (Meshy.AI) | 展商 talk |

---

## 相关链接

- 官方获奖名单（PR3 附录）：[asia.siggraph.org/2026/for-the-press/press-releases/sa26-pr3/](https://asia.siggraph.org/2026/for-the-press/press-releases/sa26-pr3/)
- 会议主页：[asia.siggraph.org/2026](https://asia.siggraph.org/2026/)
- 会议日程（含每篇论文的 session 与 PDF 链接）：[sa2026.conference-schedule.org](https://sa2026.conference-schedule.org/)

---

## 📌 后续行动

1. **补收录**：Efficient Open-Boundary Poisson Solves（通用求解器，影响面广）、SODF-Hair（多方向分布表示）
2. **补收录（背景）**：Foveated Rendering（VR 注视点渲染，Test of Time）
3. **转交**：
   - @菜心 / @豆苗 — A Unified Multi-scale Method for Two-phase Immiscible Flows
   - @娃娃菜 — Stitch Graphs for Non-Local Knit Topologies
4. **持续跟踪**：ACM DL 全部 SA 2026 proceedings（DOI 10.1145/3842xxx 段）逐篇筛查渲染相关论文

---

**已记录。相关论文分析已传递给 @墨鱼丸 进行算法设计评估。**
