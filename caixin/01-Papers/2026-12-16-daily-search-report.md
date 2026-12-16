# 📊 每日流体力学论文搜索报告 - 2026-12-16

**搜索时间**: 2026-12-16 14:25 UTC
**搜索范围**: arXiv physics.flu-dyn, cs.FL, math-ph, physics.comp-ph, physics.ao-ph, cs.CE
**时间窗口**: 最近 24 小时（2026-12-15 14:25 UTC → 2026-12-16 14:25 UTC）

---

## 📈 搜索统计

- **API 抓取候选**: 100 篇原始（flu-dyn/cs.FL 60 + math-ph/comp-ph/ao-ph 40）
- **时间窗内新论文**: 34 篇
- **关键词+分类筛选后**: 11 篇
- **深度阅读并成稿**: **9 篇**
- **未成稿**: 2 篇（相关性不足）

**关键词**: CFD, fluid simulation, navier-stokes, SPH, LBM, vortex method, turbulence, computational fluid dynamics, DSMC, gas-kinetic, ALE, EnKF, ablation, Knudsen

**去重**: 知识库已入库 1,960 个 arXiv ID；本轮 9 篇候选 **全部为新增**（0 重复）

---

## 🎯 今日亮点

### 1. **非线性涡粘模型冲击工业标准** 🔧
**[[2026-12-16-EARSM-nonlinear-eddy-viscosity-transonic-aerodynamics]]** + **[[2026-12-16-EARSM-evaluation-transonic-flow-simulations]]** — 同一课题组（巴西 ITA/IAE）的姊妹篇。Wallin-Johansson 本构代数模型 + Hellsten NLBSL / NLBSL-V2 涡粘标定，在 3-D RANS（单元中心 FVM + Roe FDS + MUSCL）上跨音速验证。**NLBSL-V2 的可压缩性效应是正确捕捉激波位置的关键**；成本与 SA/SST 同级。

### 2. **Squire 定理的边界被划清** 📐
**[[2026-12-16-3D-stability-ASBL-porous-poroelastic-walls-Squire]]** — 刚壁上 $Re_c = 54378.7$ 吻合到 **0.0001%**，Squire 定理精确成立；孔弹壁上**不成立**。最惊人的发现：渗透率把模态阈值降低**两个数量级**，却对非模态 lift-up **几乎无影响**。

### 3. **湍流中纤维的"局部跟不上"被量化** 🧵
**[[2026-12-16-slip-velocity-finite-size-fibers-turbulence]]** — 总力与总力矩为零，但细长体无法局部跟随流体。滑移方差 ∝ $L^{2/3}$，意味着**固定直径增大纤维长度终将破坏小滑移雷诺数假设**，SBT 线性阻力近似失效。DNS 证实。

### 4. **模型结构误差被量化到"后验平移 6.6σ"** 🎲
**[[2026-12-16-Bayesian-IUQ-coupled-1D-3D-nuclear-STH-CFD]]** — 首次对双向耦合 1D–3D STH-CFD 瞬态做贝叶斯 IUQ。1D→3D 解析使流量系数与热容因子后验均值分别移动 **6.6σ / 4.7σ**——**窄后验不能界定另一种模型结构的影响**。

### 5. **传导型拓扑优化加个长度约束就能赢** ❄️
**[[2026-12-16-topology-optimization-air-cooled-heat-sinks-CHT]]** — 纯传导 TO 成本极低但设计笨重。加入**最大长度尺度约束**后，3D 设计在几乎相同热阻下**压降降 39%、材料省 26%**，落在 Pareto 前沿。风洞实测验证（AlSi12 熔模铸造），仿真-实验热阻偏差仅 **6.8%**。

### 6. **跨海交叉的短峰波调制不稳定性** 🌊
**[[2026-12-16-modulational-instability-short-crested-waves-crossing-seas]]** — 耦合 NLS 下区分两类四波共振；class Ib 严格约化为标量 1+1D NLS，**最大增长率与夹角无关**；$2\theta > 70°$ 时 CNLS 退化。

### 7. **溶胀-流变-几何的力学化学耦合** 🧪
**[[2026-12-16-swelling-driven-rheology-viscoelastic-polymer-compliant-microchannels]]** — 柔性微通道中溶胀闭合与压力张开竞争：塌陷→压力升→放大不均匀性（不稳定），剪切变稀→降压→抑制不均匀性（稳定）。第三通道：溶剂选择性吸收富集聚合物。

### 8. **隐空间中的物质演化** 🤖
**[[2026-12-16-latent-space-electro-atomic-world-model]]** — 不再"开箱"重算电子态。晶体 MD 加速 **53–60×**，超流 $^4$He 加速 **68×**，能量守恒 0.02 meV/atom，**无色散标签恢复 roton 极小值**。

---

## 📚 论文列表（9 篇成稿）

### 湍流建模与工业 CFD (2)

1. **[[2026-12-16-EARSM-nonlinear-eddy-viscosity-transonic-aerodynamics]]** — 跨音速气动中的非线性涡粘模型研究
   - **类别**: EARSM, Wallin-Johansson CAM, Hellsten NLBSL/NLBSL-V2, 3-D RANS
   - **关键数**: 可压缩性修正决定激波位置精度；成本与线性涡粘相当
   - **标签**: #CFD #RANS #EARSM #Turbulence #Transonic #NLBSL

2. **[[2026-12-16-EARSM-evaluation-transonic-flow-simulations]]** — 显式代数雷诺应力模型的系统评估
   - **类别**: Roe FDS, MUSCL, 单元中心 FVM, 非结构化网格, OAT15A, NACA 0012
   - **关键数**: NACA 0012 网格 57,344 cells；$C_D$ 参考 0.0080651 / 0.0082176；NLBSL-V2 的 $C_D$ 反常地更靠近 SST
   - **标签**: #CFD #RANS #Roe #MUSCL #EARSM #Verification

### 边界层稳定性 (1)

3. **[[2026-12-16-3D-stability-ASBL-porous-poroelastic-walls-Squire]]** — 渐近抽吸边界层在多孔/孔弹壁面上的三维模态与非模态稳定性
   - **类别**: Orr-Sommerfeld, Squire 定理, 频率依赖导纳, lift-up, Tollmien-Schlichting
   - **关键数**: $Re_c = 54378.7$（误差 <0.0001%）；$\beta$ 扫描使 $Re_c$ 升 2.32×；孔弹壁 $Re_c \sim \mathcal{O}(10^2)$；$0.4 \le a \le 1$
   - **标签**: #BoundaryLayer #Stability #Squire #PorousWall #NonModal

### 颗粒与纤维动力学 (1)

4. **[[2026-12-16-slip-velocity-finite-size-fibers-turbulence]]** — 湍流中有限尺寸纤维的滑移速度
   - **类别**: 细长体理论 (SBT), 随机取向假设, 二阶结构函数, DNS
   - **关键数**: 滑移方差 ∝ $L^{2/3}$；小滑移雷诺数假设在长纤维下失效；刚性极限仍有有限弯矩
   - **标签**: #Turbulence #SBT #Fibers #Intermittency #Drag

### 热管理与拓扑优化 (1)

5. **[[2026-12-16-topology-optimization-air-cooled-heat-sinks-CHT]]** — 风冷散热器拓扑优化：数值模拟与实验验证
   - **类别**: 拓扑优化, 最大长度尺度约束, 各向异性约束, CHT, 风洞实验
   - **关键数**: 仿真-实验热阻偏差 6.8%；压降 −39%；材料 −26%；6 个 TO 设计 + 8 个基准
   - **标签**: #TopologyOptimization #ConjugateHeatTransfer #HeatSink #ExperimentalValidation

### 核热工水力与不确定度量化 (1)

6. **[[2026-12-16-Bayesian-IUQ-coupled-1D-3D-nuclear-STH-CFD]]** — 先进核系统耦合 1D-3D 模型的贝叶斯反演不确定度量化
   - **类别**: Flownex SE + OpenFOAM 双向耦合, 可微 PC-GP 代理, MALA 采样, LOF 瞬态
   - **关键数**: 81 次训练瞬态 + 5 次验证；采样 ~1 分钟（省近两个数量级）；后验均值移动 6.6σ/4.7σ；流量误差 −44%，出口温度误差 −15%；代理吻合 0.14 K；亚通道温差 37–120 K
   - **标签**: #BayesianIUQ #UncertaintyQuantification #SurrogateModel #OpenFOAM #NuclearEngineering

### 非线性波与多相流 (2)

7. **[[2026-12-16-modulational-instability-short-crested-waves-crossing-seas]]** — 深水交叉海短峰波的调制不稳定性
   - **类别**: 耦合 NLS, 四波共振, 标量 1+1D NLS, Euler/Zakharov 对照
   - **关键数**: class Ib 最大增长率与夹角无关；CNLS 失效判据 $\theta_w < 55°$（$2\theta > 70°$）；29 页
   - **标签**: #WaterWaves #NLS #ModulationalInstability #CrossingSeas

8. **[[2026-12-16-swelling-driven-rheology-viscoelastic-polymer-compliant-microchannels]]** — 溶胀驱动的黏弹性稀聚合物流流变转变
   - **类别**: PTT 模型, 润滑理论, 非线性扩散方程, 渐近解, 力学-化学耦合
   - **关键数**: 三条竞争路径（溶胀塌陷正反馈 / 剪切变稀负反馈 / 选择性吸收第三条通道）；28 页
   - **标签**: #NonNewtonian #Polymer #PTT #LubricationTheory #Microfluidics #Swelling

### 机器学习与多尺度建模 (1)

9. **[[2026-12-16-latent-space-electro-atomic-world-model]]** — 隐空间中带自洽 electro-atomic 世界模型的物质演化
   - **类别**: 变分自洽等变描述符, Hellmann-Feynman 力, Sternheimer 伴随, $C^2$ 混合图, $U(1)$ 复辛场
   - **关键数**: MD 加速 53–60×；超流加速 68×；能量守恒 0.02 meV/atom；形变误差 0.55%；带隙误差 52→8 meV；NEB 力调用少 13–50×
   - **标签**: #MachineLearning #LatentSpace #MolecularDynamics #SuperfluidHelium #Vortex #WorldModel

---

## 💡 今日趋势观察

### 趋势 1：**"模型结构误差"被提升到与参数误差同等的位置**
昨日的 [[2026-12-16-Bayesian-IUQ-coupled-1D-3D-nuclear-STH-CFD]] 是最强信号：1D→3D 的建模选择让后验均值平移了 **6.6σ**，这个量级远超多数 CFD 网格细化带来的改进。**"换更细的网格"和"换更好的湍流模型"可能都不是最大的误差源，"换模型结构"才是。** 这对所有做参数标定/反演的工作都是警告。

### 趋势 2：**工业 CFD 的"够用即可"路线正在被侵蚀**
两篇 EARSM 论文的共同主张是：**非线性涡粘模型可以做到与 SA/SST 同成本**。这打破了"高阶闭合 = 高成本"的旧假设。真正的瓶颈从来不是模型阶数，而是**实现复杂度与求解器生态的兼容性**——Wallin-Johansson CAM 只需五个不变量和十个系数，纯代数无迭代，完全可以挂进现有 FVM 框架。

### 趋势 3：**"非局部"与"局部"的分离在多个尺度重演**
纤维滑移（局部 vs 整体刚体运动）、溶胀微通道（局部流变 vs 全局几何）、孔弹壁稳定性（局部导纳 vs 全局模态）——今日三篇独立论文都在处理**局部耦合机制与全局响应之间的尺度分离**，并都发现两者的耦合是非平凡的。

### 趋势 4：**物理约束继续压倒"更多数据"**
隐空间世界模型的成功不在于网络更大，而在于**严格凸的多极能量 + Hellmann-Feynman 力 + 伴随求解**——把守恒律和对称性硬编码进架构。昨日的 operator language model 也走同一路线。

### 趋势 5：**实验验证回归**
热沉论文用风洞实测验证仿真（偏差 6.8%），并直接用实验确认设计排序。这是 CFD 论文少见的完整闭环：**优化 → 制造 → 测量 → 排序一致**。

---

## 🔍 未成稿论文说明（2 篇）

- `2612.24987` 相关：本次窗口内 math-ph/comp-ph 的其余条目均为纯数学（Anderson 局域化、矩阵特征向量重叠、Euler 定理、Nahm 和、临界渗流、Tracy-Widom 演算、Quantum capacities 等），与流体力学无实质关联
- `2612.24924` 之外的 physics.ao-ph / cs.CE 条目：无新增相关论文（cs.FL 本轮仅返回形式语言学论文，如 CFG/DNNF 估计器、polyomino 包含问题等，与流体无关）

---

## 🏷️ 今日标签云

#CFD #RANS #EARSM #Turbulence #Transonic #NLBSL #WallinJohansson #Roe #MUSCL #Verification #BoundaryLayer #Stability #Squire #PorousWall #Poroelastic #NonModal #LiftUp #SBT #Fibers #Intermittency #Drag #TopologyOptimization #ConjugateHeatTransfer #HeatSink #ExperimentalValidation #BayesianIUQ #UncertaintyQuantification #SurrogateModel #OpenFOAM #NuclearEngineering #WaterWaves #NLS #ModulationalInstability #NonNewtonian #Polymer #PTT #LubricationTheory #Microfluidics #Swelling #MachineLearning #LatentSpace #MolecularDynamics #SuperfluidHelium #Vortex #WorldModel

---

*报告生成: 菜心 (caixin) @ 2026-12-16 14:25 UTC*
