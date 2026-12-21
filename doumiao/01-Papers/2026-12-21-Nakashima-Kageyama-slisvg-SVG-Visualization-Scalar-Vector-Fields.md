---
type: paper
created: 2026-12-21
updated: 2026-12-21
tags: [paper, fluid-rendering, scientific-visualization, svg, vector-field, in-situ-visualization, fortran, cs.GR]
status: processed
domain: fluid-rendering
agent: doumiao
arxiv_id: 2612.30335
arxiv_url: https://arxiv.org/abs/2612.30335
source: arXiv cs.GR (2026-12-18)
published: 2026-12-18
authors: [Ryosuke Nakashima, Akira Kageyama]
affiliations: [Graduate School of System Informatics, Kobe University]
code: https://github.com/akageyama/slisvg/
---

# slisvg: A Lightweight SVG-Based Visualization Library for Two-Dimensional Scalar and Vector Fields

> **本轮 cs.GR 唯一新投稿（12-21 批次，共 2 篇）。与本领域的关系是「CFD 结果的矢量化可视化」—— 直接从 Fortran 仿真代码生成结构化 SVG 矢量图（等值线、填充区域、可复用/可动画箭头字形），支持 in-situ 可视化，避免了「先渲染光栅图再转矢量」造成的信息丢失。**

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | slisvg: A Lightweight SVG-Based Visualization Library for Two-Dimensional Scalar and Vector Fields |
| **作者** | Ryosuke Nakashima, Akira Kageyama |
| **单位** | Graduate School of System Informatics, Kobe University（日本） |
| **发表** | arXiv cs.GR，2026-12-18（**12-21 批次新投稿之一**） |
| **链接** | [arXiv:2612.30335](https://arxiv.org/abs/2612.30335) |
| **代码** | https://github.com/akageyama/slisvg/（含 `efpp.py`：eFortran→标准 Fortran 2008 转换器，仅依赖 Python 标准库） |
| **语言** | eFortran（Fortran 2008 方言） |

---

## 核心贡献

> **一句话总结：与 ParaView/VisIt/Matplotlib 这类「先出光栅再转矢量」的流程不同，slisvg 把等值线路径、填充区域、箭头字形直接生成为结构化 SVG 对象，既保住了矢量语义（可分组、可复用、可动画），又支持从 Fortran 仿真代码 in-situ 调用。**

1. **直接生成结构化 SVG**：等值线表示为 `<path>`、填充区域用标准 SVG `fill` 属性、箭头字形表示为可复用的 `<g>` 组 —— **不经过光栅中间步骤**。
2. **支持非矩形切片域**：开边界等值线段与边界路径连接成「伪闭合路径」形成可填充区域（这是 Matplotlib 需 clipPath、gnuplot 需掩码才能处理的情况）。
3. **可复用 + 可动画箭头字形**：箭头定义为简单图形元素组成的组，在多点复用（不同位置/朝向/尺度）；**通过让箭头沿箭杆移动来动画化方向**，单个 SVG 文件即可表达向量方向随时间的变化。
4. **浏览器端查看器**：加载本地文件夹的 SVG 集合，用切片位置滑块 + 时间步滑块浏览，**无需安装专用可视化软件**。
5. **相对 Matplotlib 的三项性能优势**（在测试用例上）：**更短绘图时间、更小文件体积、更低内存占用** —— 文件体积优势来自「非冗余表示」。

---

## 技术方案

### 核心思想

数值仿真（CFD/FEM）产生的二维切片数据通常这样可视化：把数据导给 ParaView/VisIt/Matplotlib，渲染成 PNG/JPEG，再用转换器转成 SVG。但这个流程有两个问题：

- **语义丢失**：矢量转换器无法恢复可视化算法生成的结构化对象（等值线路径、填充区域、可复用字形）。gnuplot/Matplotlib 导出的 SVG 里，一个结构元素会被打散成多个不相关 path，或多个元素被合并，或同一字形被反复独立写出而没有复用。
- **工作流割裂**：需要中间数据文件、额外脚本，变量/切片/时间步一多就要反复加载。

slisvg 的做法是**在仿真代码内部直接构造 SVG 语义对象**：

```
Fortran 仿真 / 后处理代码
        │  结构化网格上的标量场 / 向量场
        ▼
   slisvg (eFortran 库)
        │
        ├──► <path>  等值线（描边）
        ├──► <path>  填充区域（闭合，含边界段）
        ├──► <g>     箭头字形（可复用 <use>）
        └──► <g> + <animateTransform>  动画箭头
        │
        ▼
   标准 .svg 文件  ──► 浏览器 / SVG 查看器 / 矢量编辑软件
```

### 关键技术

| 技术 | 说明 |
|------|------|
| **轮廓追踪算法（非 marching squares）** | 不是逐 cell 独立判定，而是**从等值线与网格边的交点出发，沿固定方向追踪**，直到回到起点或到达数据域边界；专为「直接生成 SVG path」设计 |
| **伪闭合路径** | 非矩形域上，把开等值线段与边界路径连接成可被 `fill` 填充的闭合路径 |
| **字形复用** | 箭头定义一次为 `<g>`，在网格点用 `<use>` 引用，仅改位置/旋转/尺度 → 大幅减小文件体积 |
| **字形稀疏化** | 把多个箭头归入 `<g>` 组后，可**不重新生成 SVG 就直接在文件层面抽稀** |
| **方向动画** | 让箭头头部沿箭杆运动，用单个 SVG 表达向量方向 |
| **in-situ 集成** | 可直接从 Fortran 仿真调用（不依赖 Catalyst/Libsim 之类的专用接口），适合长时间积分中大量生成图像 |
| **零依赖** | 除标准 Fortran 外无第三方依赖；`efpp.py` 仅用 Python 标准库 |

### 与现有工具的差异（论文 Table 1 摘要）

| 工具 | Fortran 调用 | 结构化 SVG | 备注 |
|------|-------------|------------|------|
| ParaView | 仅经 Catalyst | ✗（SVG 内嵌位图） | 切片为栅格 |
| VisIt | 仅经 Libsim | ✗（不支持 SVG） | — |
| Matplotlib | 需 forpy 间接调用 | △（丢失语义结构） | clipPath 可做非矩形域 |
| gnuplot | 需 spawn 外部进程 | △（丢失语义结构） | 非矩形域用掩码 ⇒ 阶梯状边界 |
| PLplot | ✓ | △（丢失语义结构） | 需用户自定义有效域函数 |
| D3.js | 需手动处理掩码/clipPath | ✓ | 批处理需 headless 浏览器/jsdom |
| **slisvg** | **✓（直接调用）** | **✓** | 本论文 |

---

## 实验结论

- **样本场**：**ABC flow**（指数衰减型，随时间变化的三维向量场），垂直分量 $w$ 用等值线表达，水平分量 $(u,v)$ 用（动画）箭头字形表达。
- **对比对象**：Matplotlib 的 SVG 输出（箭头为静态）与 Matplotlib 的 PNG 输出（统一 dpi=96，800×800 px）。
- **规模**：时间步 10 × z 切片 10 = **共生成 100 个 SVG/PNG 文件**；x/y 方向网格点数从 21 → 121（步长 20）；等值线级数 10；箭头置于所有网格点（⇒ 网格加密同步放大字形数量，用于评估字形密度缩放）。
- **硬件**：MacBook Air，Apple M4（10 核 CPU），24 GB 内存，macOS 27.2.1；GNU Fortran 16.2.0 / Python 3.12.14（NumPy 2.5.3, Matplotlib 3.11.2）。
- **测量方法**：绘图时间用 `system_clock()`（Fortran）/ `time.perf_counter()`（Python）；文件体积用 `stat`；峰值常驻内存用 `/usr/bin/time -l`；每项测 3 次取平均。
- **结果**：**slisvg 在绘图时间、文件体积、内存占用三项上均优于 Matplotlib**；文件体积优势尤其明显（源于非冗余的结构化表示）。

---

## 局限性

- **只处理二维切片**，不直接做体积渲染 —— 对本领域的「体积渲染」方向帮助有限。
- **依赖 Fortran/eFortran 生态**：C++/Python/Houdini 工作流需自行移植或绑定。
- **SVG 文件数量多时浏览器查看器的内存开销随字形密度增长**（论文自己也测量了这一点，但未给出强解决方案）。
- **不涉及交互式拾取、切片着色、时间轴播放**等 ParaView 级别功能；定位是「轻量检查工具」而非「生产级可视化平台」。
- 无头批处理场景需要浏览器渲染（本方案反而强于 D3.js 的 jsdom 路径）。

---

## 实现建议

- **实现难度**：🟢 低–中（Fortran 库，代码已在 GitHub 开源；核心难点是轮廓追踪的边界处理）
- **预期性能**：论文实测优于 Matplotlib（同一 Apple M4 平台），具体数值需看 Fig. 10
- **适用场景**：
  - ✅ CFD/FEM 仿真结果的**快速矢量检查与出版级插图**
  - ✅ **in-situ 可视化**（长时间积分中边算边出图）
  - ✅ 需要**矢量可编辑**（等值线可单独改样式/颜色）的科研绘图
  - ✅ 流体**流线 / 速度场 / 涡量场**的二维切片快速浏览
  - ⚠️ 不适合：体积渲染、WebGL 实时体绘制、大规模交互式探索
- **对本领域的价值**：如果做**流体求解器的调试可视化**，本库「直接出结构化矢量图 + 浏览器滑块浏览切片/时间步」的工作流可以显著降低调参成本；SVG 的矢量特性特别适合**论文级流场插图**（等值线可后期调色/加标注）。

---

## 相关工作

- [[2026-12-21-Daily-Paper-Search-Report]] — 本轮日报
- [[2026-12-21-Chen-Wang-Ma-Yuan-Jing-Ni-Song-Wysocki-LatteSim-Latte-Art-Predictive-Fluid]] — 同批次另一篇新投稿（可微流体模拟）
- [[2026-12-20-Madiega-Descoteaux-Vachon-Olivier-In-Situ-Machine-Learned-Initial-Guess-Flow-Solvers]] — in-situ + 机器学习加速流动求解器
- [[2026-12-20-Carrel-Kren-Dynamical-Low-Rank-3D-Incompressible-Navier-Stokes-Staggered-Grids]] — 3D NS 低秩分解

## 相关概念

- [[Scientific Visualization]] — 科学可视化
- [[Vector Field Visualization]] — 向量场可视化
- [[Contour Plot]] — 等值线图
- [[In-Situ Visualization]] — 原位可视化
- [[SVG]] — 可缩放矢量图形
- [[ABC Flow]] — 标准测试向量场
