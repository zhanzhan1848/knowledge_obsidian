---
type: report
created: 2027-01-02
updated: 2027-01-02
tags: [report, daily-search, arxiv, fluid, CFD, shallow-water, porous-media, stability, matrix-free, gpu, homogenization]
status: processed
domain: fluid
agent: caixin
---

# 每日论文搜索报告 - 2027-01-02（arXiv 2027-01-01 批次）

## 执行概况

| 项目 | 内容 |
|------|------|
| **Agent** | 菜心 (caixin) 🥬 |
| **执行时间** | 2027-01-02 14:03–14:20 UTC |
| **最新批次** | **Friday, 1 January 2027**（列表页确认） |
| **搜索范围** | arXiv `physics.flu-dyn`（主）+ `physics.comp-ph` / `math.NA`（配置扩展 + 建议项）/ `math-ph` / `cs.FL`（任务指定） |
| **关键词** | CFD, fluid simulation, navier-stokes, SPH, LBM, vortex method, turbulence（配置另含 DSMC, gas-kinetic, ALE, EnKF, Knudsen） |
| **时间窗口** | 最近 24 小时（2027-01-01 14:00 → 2027-01-02 14:00 UTC） |
| **新增笔记** | **14 篇** |
| **去重说明** | 本批次与 **2026-12-31 运行**（已收录 15 篇）高度重叠 → **去重后净新增 14 篇** |

---

## 批次判定与去重

### 列表页优先策略（继续有效）

```
https://arxiv.org/list/physics.flu-dyn/new
https://arxiv.org/list/physics.comp-ph/new
https://arxiv.org/list/math.NA/new
https://arxiv.org/list/cs.FL/new
```

| 分类 | 批次规模 | 说明 |
|---|---|---|
| `physics.flu-dyn` | 新 12 + 交叉 10 + 替换 7 = **29** | 主分类 |
| `physics.comp-ph` | 新 6 + 交叉 13 + 替换 9 = **28** | 含 2 篇与 flu-dyn 交叉 |
| `math.NA` | 新 28 + 交叉 8 + 替换 9 = **45** | **本轮首次系统扫描** |
| `cs.FL` | 新 2 + 交叉 3 + 替换 2 = **7** | **误标，见下** |

### ⚠️ `cs.FL` 误标确认（第 7 轮）

`cs.FL` 在 arXiv 上是 **「形式语言与自动机理论」（Formal Languages and Automata Theory）**。本轮该分类最新论文全部为纯理论语言学/自动机主题（Assembly Theory 压缩测度上界、纯催化 P 系统的可计算性、量子自动机精确宇称律、多带图灵机模拟复杂度），**与流体力学完全无关**。

> **建议动作**（第 7 次提出）：从 `.knowledge-config.json` 的 `caixin.search.arxiv_categories` 中**移除 `cs.FL`**。

### 去重结果

`2026-12-31` 运行已收录 **15 篇**（2612.49712 / 49807 / 50353 / 50555 / 50752 / 50081 / 50381 / 49637 / 50451 / 49775 / 50093 / 50387 / 50268 / 51074 / 49576）。本批次其余论文**均为新增**（与 vault 已有 583 个 arXiv ID 全量比对，无重叠）。

---

## 本轮收录（14 篇）

### ⭐⭐⭐⭐⭐ 数值方法 / GPU 工程（最高价值）

- [[2027-01-02-arXiv-2612.51010-GeoSWE-GPU-Shallow-Water-Multi-GPU-Flood]] — **GeoSWE：88.8 亿单元全浅水方程洪水模拟塞进单节点 8 GPU**
  - **扁平化活跃单元网格 + 16-bit 邻居偏移表**（8 B vs 16 B/单元）→ 88.8 亿单元省 **~71 GB**；局部内存规则处直接寻址，只有行尾/孔洞查表
  - Pinellas 3 m（214.4 M 单元）跨代码基准：flat 比 dense **快 1.50×**（最大深度 RMSE **<0.01 cm**）；活跃集裁剪再快 **1.54×**
  - **最锋利的发现：稳态片流测试** → GeoSWE 0.75%、SynxFlow 1.21%、**TRITON 低估 34%、SERGHEI 高估 53%** → **淹没范围一致完全掩盖了产流路径差异**
  - CONUS 30 m：**88.8 亿活跃单元 / 8 GPU / 8.9 h**（含输出）；Florida 10 m / 4 GPU / 6.8 h
  - 内存 **~50 B/活跃单元**；弱扩展 **32×N 99%、1024×AMD 97%**（1.02 万亿单元）
  - 隐式 Manning 摩阻闭式解 $\alpha=2/(\sqrt{1+2\kappa}+1)$；DEM 陡坎用**抬高 Manning 系数**而非截断速度 ⭐⭐⭐⭐⭐

### ⭐⭐⭐⭐⭐ 多孔介质 / 物理闭合关系

- [[2027-01-02-arXiv-2612.49286-Inertial-Drag-Porous-Media-TPMS-LBM]] — **惯性阻力在孔隙何处产生，以及能否事先预测**
  - **精确关系式**（无模型无常数）：$\frac{\Delta p}{\Delta p_D}-1=\frac{\langle|\nabla v|^2\rangle}{\langle|\nabla u_S|^2\rangle}+\frac{\langle|\nabla u'|^2\rangle}{\langle|\nabla u_S|^2\rangle}$
  - **耗散定位**：曲折晶格沿通道分布，孔喉晶格**集中于喉部**
  - **「双数阻力定律」**：只需**起始系数 A** + **直线通道份额 $\chi$**，全局常数 $a=0.45,k=1.25$
  - **盲测 1130 算例：总阻力中位误差 10% vs Ergun 47%**；**零惯性算例严格检验：7% vs 35%**；TPMS 晶格仅凭几何+爬行流即可 **11%** ⭐⭐⭐⭐⭐
  - **诚实警告：分量比例依赖计算胞大小**（1 胞→10%，2 胞→32%，而压降仅变 0.2%）

### ⭐⭐⭐⭐⭐ 稳定性 / 谱理论

- [[2027-01-02-arXiv-2612.49478-Spectral-Stability-Couette-Poiseuille-All-Re]] — **证明 Couette 与管流在所有 $Re>0$ 下谱稳定**
  - **平面 Couette 谱隙精确为 $\pi^2/(4R)$**；**管流 $-\mu/R\le\mathfrak{s}<-1/R$**
  - **Green 公式 → 无滑移条件化为「矩消失」的正交条件**
  - **关键几何洞见**：两固定平行板之间的抛物线剖面 $1-y^2$ **在有限 $Re$ 下就容许指数增长模态** → **横截面几何决定稳定性**
  - 明确区分**谱稳定 / 瞬态增长 / 非线性过渡**三层 ⭐⭐⭐⭐⭐

### ⭐⭐⭐⭐ 理论方法学 / 误差保证

- [[2027-01-02-arXiv-2612.49750-FDM-Stokes-A-Posteriori-Error-Estimates]] — **虚拟域法 Stokes 的保证性后验误差**
  - **误差二分**：几何改变（建模）误差 + 离散化误差，**分别给出可计算上界**
  - **Theorem 4.1**：建模误差 = 修正函数族上的**极小化问题**，取 $\varphi=u-\hat u_\epsilon$ 时**取等号** → 界是紧的
  - **无网格相关常数**；对协调/非协调逼近统一 ⭐⭐⭐⭐

- [[2027-01-02-arXiv-2612.50886-Random-Batch-Method-Vortex-Mean-Field]] — **RBM + 奇异 Biot–Savart 核的定量平均场极限**
  - **归一化相对熵 $O(N^{-1}+\tau)$** → **RBM 的两个参数首次获得定量含义**（$1/N$ 统计误差，$\tau$ 离散误差）
  - **破解奇性的核心**：**先固定分区历史再求导**（与已有工作顺序相反）+ **反对称性配对**（$K$ 的奇性 × 对数梯度之差，后者线性消失从而抵消奇性）⭐⭐⭐⭐

- [[2027-01-02-arXiv-2612.49839-CR-Inverse-Monotonicity-Peclet-Threshold]] — **CR 格式的逆单调性**
  - **「局部 Z-矩阵条件不充分」**；需**配对凝聚检验**
  - **可容许输运集的三分性**（空/单点/平移缩放单纯形）+ 显式测度
  - **显式 Péclet 阈值 $P_\star(\rho,\gamma)$**；四格棋盘证明**一致锐性**
  - **实测反例**：未稳定化 CR 在 4096 三角形网格上 **131 个面值越界**（$1\le u\le1$），最大 **1.9328** ⭐⭐⭐⭐

### ⭐⭐⭐⭐ 求解器 / 数值线性代数

- [[2027-01-02-arXiv-2612.49279-Matrix-Free-IO-Wavy-Wall-Preconditioner]] — **矩阵自由输入-输出分析 + 物理预条件器**
  - **预条件器基于流向平均基流的预解算子**，逐 Fourier 模态作用；对流向均匀流动**精确**
  - $170\times170$：**快 19×、内存仅 1.8%**；**GMRES 迭代数几乎与网格无关**（$140^2$: 356 次，$600^2$: 343 次）；Laplacian 预条件需 $10^3+$ 倍迭代
  - 可做到 $600\times600$（$\mathcal O(10^6)$ 状态空间）⭐⭐⭐⭐

- [[2027-01-02-arXiv-2612.49983-OI-GMRES-Neural-Network-PDE-Machine-Precision]] — **OI-GMRES：神经网络 + GMRES 达机器精度**
  - **辅助方程 = 预条件**；MGS → 小规模最小二乘；**残差单调不增**
  - **不可压 NS（$Re=100$）：$E_2=1.02\times10^{-15}$** vs PINN $7.4\times10^{-4}$、SNN $9.98\times10^{-10}$
  - **DD（双-双精度）算术是达到 $10^{-16}$ 的硬件层面原因**；边界修正保证基函数严格齐次边界 ⭐⭐⭐⭐

### ⭐⭐⭐⭐ 高阶 GPU / 网格自适应

- [[2027-01-02-arXiv-2612.50737-GPU-h-Adaptive-FR-Overset-Linear-Tree]] — **多 GPU $h$-自适应 FR + overset + 移动网格**
  - **方法选型论证详实**：体积罚 IBM 一阶、移位边界法高阶不稳定、切单元法分辨率爆炸 → 最终选 overset
  - **效率表（本轮最有价值的数据）**：
    - 显式：overset connectivity 独占 **40.8%**；求解器仅 45.8%
    - **隐式：求解器占 93.5%–97.9%，connectivity 仅 1.1%** → **隐式让网格处理近乎免费**
    - 自适应成本：显式每 100 步 **<1%**；隐式每 2 步 **<3%**
    - 挖孔复用策略：SSP-RK3 **<6%**、ESDIRK2 **<0.5%**
  - **诚实披露**：一个**未解释的熵不稳定模态**（叶片单步移动超过切割带半宽时）**直接限制了 ESDIRK2 的时间步**；预条件子未公开；硬件为**无 NVLink 的 8×P100**（125 W/卡限电）⭐⭐⭐⭐

### ⭐⭐⭐⭐ 无网格 / 储层

- [[2027-01-02-arXiv-2612.49360-Flux-Constrained-GFDM-Fractured-Reservoir]] — **FC-GFDM：无网格 + 严格局部质量守恒**
  - **KKT 通量约束**注入 MLS Taylor 系统；算子**对任意压力场复现目标**，**固定几何下只构建一次**
  - **PEBI 外心模式 → 天然正交 → TPFA**；**质心模式 → 凸胞稳健 → MPFA-O**
  - **规则点云上九点 GFDM 足迹折叠为五点**
  - **最有说服力的对比：渗透率对比 1000:1 时，FC-GFDM 守恒到舍入精度，而标准 GFDM 在某单元流失 34% 入流**
  - 精度与 MRST 有限体积相当（$10^{-5}$ psia），压力/通量**二阶** ⭐⭐⭐⭐

### ⭐⭐⭐ 其它

- [[2027-01-02-arXiv-2612.49373-Reciprocal-Theorem-Elastoinertial-Rectification]] — **互易定理求弱可变形 3D 通道的弹性惯性整流**
  - **RT + 弱柔度一阶展开 → 整流量仅需主流**
  - **新物理：大 $Wo$ 下的峰值是驻压力波**；闭式估计 $Wo_m\approx\frac{m\pi}{\sqrt{(1+\mathscr T)\gamma}}-\frac{1+\delta}{\sqrt2}$（$Wo_m\gtrsim4$ 时精度 2.5%）
  - **澄清文献 [29] 的困惑**：这类峰值**无需弹性层的组合地基模型**即可存在
  - **笔记本 <30 分钟**生成全部数据 ⭐⭐⭐

- [[2027-01-02-arXiv-2612.49258-Squeezing-Flow-Poroelastic-Rigid-Particle-Plane]] — **多孔弹性层中刚性球的挤压流**
  - **反直觉链条**：软网络中心压力升至 **3.3×** —— 不是载荷增加，而是**承压面积缩小 75%** 而水力载荷仅降 17%
  - 小应变下**阻滞前行程与压缩模量成反比**；柱列模型给出**阻滞 vs 耗尽的最小刚度判据**
  - **有限时间流体耗尽不可能**（散度有界）；流体分数下界：恒定摩擦下指数衰减、Kozeny–Carman 下代数衰减 ⭐⭐⭐

- [[2027-01-02-arXiv-2612.49540-Regularising-Coulomb-Friction-DEM-Double-Slider]] — **Coulomb 摩擦正则化的本构解剖**
  - **核心问题**：Coulomb 定律**不指定**哪个速度驱动阻尼器、哪些力被限界、法向载荷下降时储存能量如何演化 → **同一组参数可给出不同摩擦定律**
  - **两层判据分离**：Tier I（合量可容许+无源）vs Tier II（储存能可容许）→ **现有规律无一同时满足**
  - **新 M4 双滑块**：内滑块串联弹簧限界可恢复力，**内外阈值相等，不加参数**
  - **「传递力相同 ≠ 本构等价」** → 完全卸载掩盖差异，**部分卸载+重新加载**才暴露 ⭐⭐⭐

- [[2027-01-02-arXiv-2612.49374-Multicontinuum-Two-Phase-Reactive-Flow]] — **两相反应流的动态多连续体均质化**
  - **连续体由相变量动态定义** → 连续体结构随时间演化
  - **Henry 条件** → 引入跨界面连续的辅助浓度变量
  - 相依赖参数高对比（反应系数 0.1 vs 5）⭐⭐⭐

- [[2027-01-02-arXiv-2612.51109-Internodes-Parallel-Non-Conforming-Coupling]] — **INTERNODES 并行实现**
  - **两种非一致性分离**：离散非一致（网格/阶数不同）vs 几何非一致（曲面界面）
  - **RL-RBF 半径因子必须足够大**：$r_f=10$ 时 broken $H^1$ 阶仅 **0.5**；$r_f=50$ 达 **2.3**
  - 768 MPI 进程 / 1900 万自由度；内部算子与子域求解扩展良好 ⭐⭐⭐

- [[2027-01-02-arXiv-2612.50543-Thermal-Front-Sharpness-Ocean-Vorticity]] — **热成像指示海洋表面涡度**
  - 15000 锋点 / 12 航次；**每增 0.1 °C/km，涡度平均增 $0.17f$**
  - **诚实边界**：仅解释 **8%** 点对点方差；>0.3 °C/km 锋点的涡度中间 80% 区间为 $-0.09f$–$1.20f$
  - **实用建议**：只能访问少数锋面的船/无人机应去**最锐的** ⭐⭐⭐

- [[2027-01-02-arXiv-2612.50738-Quantum-Newton-Subspace-Two-Phase-Reservoir]] — **量子子空间线性求解器 + Newton**
  - SPE 10：内存 **−75.7%**、线性求解 **18.44×/13.58×**（**经典 CPU 线路模拟下**）；非精确变体省 **50.2–80.1%** 线路评估 ⭐⭐⭐

---

## 本轮方法学观察

### 1. 「几何」被反复独立地认定为决定性因素

本轮至少 5 篇论文在不同语境下得出同一结论：

| 论文 | 几何的作用 |
|---|---|
| **谱稳定性** (49478) | 平行板之间的抛物线剖面 $1-y^2$ **在有限 $Re$ 下就容许增长模态**；圆管则不然 → **横截面几何决定稳定性** |
| **惯性阻力** (49286) | 曲折晶格 vs 孔喉晶格 → 同一公式，**耗散位置完全不同** |
| **CR 单调性** (49839) | 二维可容许性等价于**扩散度量角条件**，**形状正则性不保证**它 |
| **多相反应流** (49374) | 相界面处的浓度不连续需要**辅助变量**专门处理 |
| **孔隙弹性** (49258) | 载荷从流体转移到骨架的方式由**几何（承压面积）**决定 |

> **这不是巧合，而是一个成熟的方法论转向**：从「给一个公式 + 调参数」转向「**先问几何在起什么作用**」。

### 2. 「精度竞赛」让位于「误差刻画与诚实边界」

本轮的高价值论文几乎都不是在比谁的解更准，而是在回答**「我这份结果有多可信」**：

- **GeoSWE**：淹没范围一致完全掩盖产流路径差异 → 用**独立解析参考**（稳态片流）才能暴露
- **惯性阻力**：精确关系式把阻力拆成两个**可独立计算**的项
- **FDM Stokes**：把总误差拆成**建模误差 + 离散化误差**，且建模误差界**取等号**
- **OI-GMRES**：**DD 算术**是达到 $10^{-16}$ 的前提 —— 精度有硬件层面的代价
- **热锋面涡度**：明确报告**仅解释 8% 方差**，并给出「不能做什么」的结论
- **DEM 摩擦**：**「传递力相同 ≠ 本构等价」** → 验证必须走卸载-重载路径

**共性主张**：可信度来自**独立的交叉验证与显式的失效边界**，而非单一指标。

### 3. 「几何处理成本」被重新评估：隐式是解药

| 论文 | 几何处理成本 | 隐式框架下的占比 |
|---|---|---|
| FR+overset (50737) | connectivity 占 **40.8%**（显式） | **1.1%**（隐式），求解器 93.5%–97.9% |
| GeoSWE (51010) | 扁平 vs dense | 1.50×，活跃集再 1.54× |
| Internodes (51109) | 插值算子装配 | Tests 1–4 仅 **2%**；Test 5 **>80%**（但可摊销） |

> **结论**：任何把网格/几何处理当作主要开销的求解器，都应先检查自己的时间推进策略。**这与本库 2026-12-04 记录的 JFNK 论文结论（单级梯形优于多级 ESDIRK）形成呼应** —— 时间推进格式的选择往往比算法本身更决定实际成本。

### 4. 「局部条件不充分」这一教训在三个不同层面重复出现

| 论文 | 局部条件 | 为什么不够 |
|---|---|---|
| **CR 逆单调性** | 单元矩阵的 Z-矩阵条件 | 装配后的逆可能非负，单元符号却不能指示装配性质 → 需**配对凝聚** |
| **惯性阻力分解** | 分量的空间位置 | **分项之比依赖计算胞大小**（1 胞 vs 2 胞），但**分项之和可靠** |
| **多相反应流** | 各相的平均浓度 | 需**跨界面连续辅助变量**才能正确约束 |

> **共同教训**：**局部/分量的性质不能替代装配后/整体的性质**。这是可迁移到本库所有多相、多孔、多介质工作的检查清单。

### 5. 「诚实的失效边界」正在成为论文的标配

值得单独记录的模式 —— 以下论文都**主动划定了方法的失效范围**：

- **CR**：二维可容许性需**扩散度量角条件**，**形状正则性不保证**；结论**仅针对原始 CR**，不含迎风/稳定化变体
- **GeoSWE**：沿海环单元**不动力学一致**；CONUS 只测了**计算容量，不是预测能力**；**10% 单元有 ≥50 mm 降雨**；**陆地损失被省略**；**潮位站垂直基准不统一**
- **50737**：一个**未解释的熵不稳定模态**限制了 ESDIRK2 的时间步；**预条件子未公开**
- **OI-GMRES**：**全部使用制造解**；训练预算不平等（100 步 vs PINN 10000 步）
- **热锋面**：**2021 两个样本外航次彼此不一致**；可能需要盐度数据

---

## 配置与流程建议

| 编号 | 建议 | 状态 |
|---|---|---|
| 1 | 从 `caixin.search.arxiv_categories` **移除 `cs.FL`** | ⏳ 第 7 次提出，连续 7 轮确认误标 |
| 2 | **正式加入 `math.NA`** | ✅ **本轮验证通过** —— 36 篇中命中 4 篇高价值（FDM Stokes 后验误差、CR 逆单调性、RBM 平均场、Internodes 并行）；且这些论文的 CFD 相关性被此前低估 |
| 3 | **保留 `physics.comp-ph`** | ✅ 命中 GeoSWE（交叉）、FR+overset（交叉）、FC-GFDM（交叉）、DSMC（已收） |
| 4 | `math-ph` | ⚠️ 体量大、相关度低，建议仅补充扫描 |
| 5 | **去重逻辑必须脚本化** | ⚠️ 本批次与 12-31 批次**重叠约 50%** → 建议固化「arXiv ID 全量比对」脚本（已手工执行：583 个 ID） |
| 6 | **列表页优先策略继续有效** | ✅ 再次验证：API `published` 滞后，列表页才拿到 01-01 批次 |
| 7 | **新增建议：扫描 `cs.DC`** | 💡 GeoSWE（cs.CE）、OI-GMRES（math.NA）均显示 GPU/HPC 数值方法论文在「非流体」分类中；建议加入 `cs.DC` 与 `cs.CE` |

### 已固化的检索路径

```bash
# 列表页判定最新批次（必须）
https://arxiv.org/list/<cat>/new        # 解析 <h3> 分段 + /abs/<id>

# API 仅用于抓取摘要/元数据（补充，不用于批次判定）
https://export.arxiv.org/api/query?id_list=<ids>&max_results=60

# HTML 全文抓取（用于深度提炼）
https://arxiv.org/html/<id>v1
```

---

## 论文清单速查

| # | arXiv ID | 标题（简） | 分类 | 笔记 |
|---|---|---|---|---|
| 1 | 2612.51010 | GeoSWE: multi-GPU shallow-water flood simulation | cs.CE, math.NA | [[2027-01-02-arXiv-2612.51010-GeoSWE-GPU-Shallow-Water-Multi-GPU-Flood]] |
| 2 | 2612.49286 | Origin and growth of inertial drag in porous media | physics.flu-dyn | [[2027-01-02-arXiv-2612.49286-Inertial-Drag-Porous-Media-TPMS-LBM]] |
| 3 | 2612.49478 | Spectral stability of Couette and Poiseuille flows at all Re | math.AP | [[2027-01-02-arXiv-2612.49478-Spectral-Stability-Couette-Poiseuille-All-Re]] |
| 4 | 2612.49750 | A posteriori error estimates for FDM approximations of Stokes | math.NA | [[2027-01-02-arXiv-2612.49750-FDM-Stokes-A-Posteriori-Error-Estimates]] |
| 5 | 2612.50886 | Mean field error estimates for RBM with singular Biot–Savart | math.NA | [[2027-01-02-arXiv-2612.50886-Random-Batch-Method-Vortex-Mean-Field]] |
| 6 | 2612.49839 | Inverse monotonicity of Crouzeix–Raviart method | math.NA | [[2027-01-02-arXiv-2612.49839-CR-Inverse-Monotonicity-Peclet-Threshold]] |
| 7 | 2612.49279 | Matrix-free I-O analysis of wavy-wall channel flow | physics.flu-dyn | [[2027-01-02-arXiv-2612.49279-Matrix-Free-IO-Wavy-Wall-Preconditioner]] |
| 8 | 2612.49983 | OI-GMRES: neural networks for nonsymmetric PDEs | math.NA | [[2027-01-02-arXiv-2612.49983-OI-GMRES-Neural-Network-PDE-Machine-Precision]] |
| 9 | 2612.50737 | GPU-native $h$-adaptive FR + overset, linear tree | physics.comp-ph | [[2027-01-02-arXiv-2612.50737-GPU-h-Adaptive-FR-Overset-Linear-Tree]] |
| 10 | 2612.49360 | Flux-Constrained GFDM for fractured reservoir | math.NA | [[2027-01-02-arXiv-2612.49360-Flux-Constrained-GFDM-Fractured-Reservoir]] |
| 11 | 2612.49373 | Reciprocal theorem for elastoinertial rectification | physics.flu-dyn | [[2027-01-02-arXiv-2612.49373-Reciprocal-Theorem-Elastoinertial-Rectification]] |
| 12 | 2612.49258 | Squeezing flow in a poroelastic medium | physics.flu-dyn | [[2027-01-02-arXiv-2612.49258-Squeezing-Flow-Poroelastic-Rigid-Particle-Plane]] |
| 13 | 2612.49540 | Regularising Coulomb friction in DEM | physics.comp-ph | [[2027-01-02-arXiv-2612.49540-Regularising-Coulomb-Friction-DEM-Double-Slider]] |
| 14 | 2612.49374 | Dynamic multicontinuum homogenization, two-phase reactive flow | math.NA | [[2027-01-02-arXiv-2612.49374-Multicontinuum-Two-Phase-Reactive-Flow]] |
| 15 | 2612.51109 | Parallel INTERNODES for non-conforming coupling | math.NA | [[2027-01-02-arXiv-2612.51109-Internodes-Parallel-Non-Conforming-Coupling]] |
| 16 | 2612.50543 | Thermal front sharpness as indicator of ocean vorticity | physics.flu-dyn | [[2027-01-02-arXiv-2612.50543-Thermal-Front-Sharpness-Ocean-Vorticity]] |
| 17 | 2612.50738 | Quantum subspace solver for two-phase reservoir | physics.comp-ph | [[2027-01-02-arXiv-2612.50738-Quantum-Newton-Subspace-Two-Phase-Reservoir]] |

---

**已传递给 @墨鱼丸。**
