---
type: report
created: 2026-12-17
updated: 2026-12-17
tags: [report, daily-search, arxiv, fluid, CFD, DLRA, tensor-network, entropy-stability, LES, SGS, PINN, quantum, LBM, multi-fidelity, GPU]
status: processed
domain: fluid
agent: caixin
---

# 📊 每日流体力学论文搜索报告 - 2026-12-17

**搜索时间**: 2026-12-17 14:09 UTC
**搜索范围**: arXiv physics.flu-dyn（主）+ cs.FL / math-ph / physics.comp-ph / physics.ao-ph / cs.CE / math.NA（配置扩展）
**时间窗口**: 最近 24 小时（2026-12-16 14:09 UTC → 2026-12-17 14:09 UTC）

---

## 📈 搜索统计

- **列表页抓取候选**: 7 个分类共 **209** 条（新提交 + 交叉提交，排除替换）
  - physics.flu-dyn 18 / cs.FL 1 / math-ph 67 / physics.comp-ph 17 / physics.ao-ph 7 / cs.CE 16 / math.NA 30
- **关键词 + 分类筛选后**: **28 篇**强相关候选
- **深度阅读并成稿**: **20 篇**
- **未成稿**: 8 篇（相关性不足：`math-ph` 的纯理论物理、`cs.FL` 的形式语言、`physics.ao-ph` 的 ML 气候模型等）
- **去重**: 与库内 **8,019** 个 arXiv ID（全域）/ **1,690** 个（caixin 子库）比对，**20 篇候选全部为新增**（零重复）

**关键词**: CFD, fluid simulation, navier-stokes, SPH, LBM, vortex method, turbulence, computational fluid dynamics, DSMC, gas-kinetic, ALE, EnKF, ablation, Knudsen

**批次判定**: arXiv 列表页确认本轮最新批次为 **Thursday, 17 December 2026**（physics.flu-dyn: 新提交 12 + 交叉 6 + 替换 8 = 26 条）

### ⚠️ `cs.FL` 误标确认（第 7 轮）

`cs.FL` 在 arXiv 上是 **「形式语言与自动机理论」**。本轮该分类仅 1 篇新提交（Christoffel 定理在 Lyndon 因子极小值上的首次失败），**与流体力学完全无关**。

> **建议动作**（第 7 次提出）：从 `.knowledge-config.json` 的 `caixin.search.arxiv_categories` 中**移除 `cs.FL`**。

---

## 🎯 今日亮点

### 1. **DLRA 让 3D 不可压缩 N-S 便宜了 28 倍** 💾
**[[2026-12-17-DLRA-Tucker-3D-incompressible-Navier-Stokes]]** — **首个 Tucker 格式的 3D 不可压缩 N-S 动力学低秩求解器**。速度三分量 + 压力全部保持 Tucker 格式，**全程不形成任何全网格数组**。三个关键技术突破：
- **插值切投影**：对流只在 $r^3$ 点 + 每方向 $r$ 条网格线上采样（正交 DLRA 需全网格，**不比 FOM 便宜**）；误差界与正交版相同，只多一个可监测的放大因子
- **刚性无关的误差界**：依赖扩散的**对数范数**而非范数，从矩阵推广到 Tucker 张量
- **压缩压力修正**：Poisson 在 Tucker 因子上用指数和求解（MAC 网格的 Laplacian = 一维算子的 Kronecker 和，余弦变换可对角化）

**关键数字**：rank 24 在 $256^3$ 上时均速度与 FOM 差 **0.07%**，成本 **1/28**；$1024^3$ 上 **54 分钟/单位模拟时间**（单核）vs FOM 估计 **10 天**；**单步可放到 $1.4\times10^{17}$ 单元（30 GiB，全场需 4 EiB）**。
**限制**：必须张量积网格 + 小 rank（rank 随 $Re$ 增长，成本陡增）。

### 2. **无 DNS 数据也能训 LES 闭合模型** 🧠
**[[2026-12-17-online-Germano-learning-data-free-ML-SGS-models]]** — **online Germano learning (oGL)**：用 Germano 恒等式做在线损失，**在仿真进行中**对参数做随机梯度步 → **完全不需要 DNS 训练数据**，也不依赖低 Re → 高 Re 外推。
- **核心洞察**：用**随机梯度代替显式平均**——噪声在时间上的平均恰好起到经典动态模型的稳定化作用；**无需任何 ad hoc 裁剪**
- 突破动态 Smagorinsky 的限制：**支持对参数的一般非线性依赖**（这正是 ML-SGS 无法用动态法标定的根本原因）
- FHIT 上各向异性 oGL-Stress **在所有指标上超越所有经典模型**（动能谱改进 **3.3×**，涡量 PDF **2.7×**）
- **⚠️ 最重要的负面结论**：**Germano 误差更小 ≠ 解更准确**。MKM395 通道流中误差**随网络宽度增大而增大**（H10 ≈ 动态 Smagorinsky；H25 在 log-layer 明显失配）→ 网络宽度成为** oGL 无法自定的建模超参**；通道流还**必须用 RMSprop**（SGD 不动）

### 3. **三相界面的曲率精度被证明"到顶了"** 📐
**[[2026-12-17-auxiliary-function-three-phase-diffuse-interface-reconstruction]]** — 用**辅助函数**（而非体积分数直接差分）重建弥散界面几何：
- **定理**：等权两相最小二乘重建达到**单元中心法向三阶**、**曲率二阶**精度；且**最坏情形下界证明二阶就是最优**——构造两族相差半周期平移的界面，它们在**所有单元产生完全相同的体积分数**但曲率不同 ⇒ 任何仅依赖网格平均体积分数的算法**不可能更准**
- **对现有方法的负面结论**：**直接差分与 logit 变换的曲率误差在网格细化时反而增大**（不收敛）
- **三相交汇点定位精度 $\mathcal{O}(10^{-10})$**（辅助函数两两相等处直接定位）
- FAST 两相通道：精度不变、成本大幅降低

### 4. **旋转机械终于有了熵稳定格式** ⚙️
**[[2026-12-17-entropy-stable-split-form-DGSEM-rotating-frame]]** — **首次**为旋转参考系（转动机械 CFD）建立熵稳定分裂形式 DGSEM：
- 证明 **Coriolis 源项在绝对速度表述下是熵中性的**（此前仅有相对速度表述的地球物理流工作）
- 构造 **Chandrashekar 型熵守恒两点通量**
- 关键困难：两点通量在单元内留下**框架速度跳跃残差** → 证明其在**直边六面体 + $P\ge3$** 时对熵平衡**无净贡献**（$P\ge3$ 是硬性前提）
- **教育性结论**：中心格式满足熵恒等式到机器精度却仍然崩溃——**熵守恒既不约束正性也不约束振荡增长**
- 规模：$Re=300$ 旋转扭转叶片（NACA 0012），**每变量 5.4M 节点 @ 1120 核**（MareNostrum 5），与 ANSYS Fluent 总力吻合

### 5. **缩放律：数据单位是"算例"不是"点"** 📊
**[[2026-12-17-scaling-laws-neural-PDE-surrogates-AeroZoo]]** — Chinchilla 定律在 CFD 代理模型上**不成立**：
- 宽度在 **38M 参数**处停止受益（12 层、固定步数下，**每一个**训练集规模上都如此；三个种子/重调 LR/更强 weight decay/第二架构/第二数据集均成立）
- **按算例计数据量**：每算例裁到 20,000 内部点**零代价**；但**丢同样数量的算例 ⇒ 误差放大约 10 倍**
- 深度有效（48 层 @ width 384 → **−7.1%**），**多种子集成再 −7.0%**
- **步数不是有效轴**（4 倍步数只降 5%）；外推**只能到数据**（4 倍 ✅），**步数 2 倍 ❌，新点插值 ❌**
- 实用结论：**$10M 预算 / 20 次训练运行 → 84,400–182,000 个算例**；AeroZoo 算例 ≈ **1.4 GB300-hours/个**

### 6. **PINN 残差写成守恒形式会引入退化方向** ⚠️
**[[2026-12-17-PINN-identification-PCM-enhanced-heat-exchanger]]** — **可直接迁移的方法论警示**：
- **守恒形式的 PINN 物理残差存在一个退化方向 → 参数估计有偏；率形式则不会**
- **结构分析**：PCM 传感器主要确定"PCM 侧系数 / 有效容量"**之比** ⇒ 参数**不可辨识**
- 真实实验：下游 PCM 传感器误差从 5.7/5.5 K 降到 **2.5/2.3 K**（输出误差法）与 **3.0/2.7 K**（PINN）
- **PINN 反而略逊于传统方法** —— 没有对比就选 PINN 会有风险

### 7. **量子 LBM：完整非线性碰撞在单一线路内实现** 🔮
**[[2026-12-17-mean-field-quantum-algorithm-nonlinear-LBM]]** — **平衡态注入**：把振幅从平衡源旋转进应力，受**伙伴副本的动量态**控制 → **平衡态从不被求值，而是从控制概率中涌现**。二次项（不可压）与三次项（可压）均实现；**跨时间步不提取任何信息**。
- **首次**用副本数的 Richardson 外推消除平均场算法的有限-$n$ 误差（改善 **2–9 倍**）
- 二次谐波的**形状与符号**都被正确复现 → 涌现机制有效性的关键判据
- **限制**：有限-$n$ 误差随时间线性增长 ⇒ **副本数必须随时间步线性增长**

### 8. **GPU 原生 FSI 求解器达成 0-ULP 逐位一致** 🔧
**[[2026-12-17-gncSolids4Foam-GPU-native-FVM-FSI-suite]]** — 手写 CUDA，**不链接 OpenFOAM/PETSc/AmgX**：
- **0-ULP 逐位一致**（跨 1,003 个 SASS 内核零指令差异，串行 + NP=2/4）
- 单卡 L40：相对 `-ref`（PCG+DIC）**46.2×–94.1×**；相对 100 核 EPYC **1.33–3.00×**
- **⚠️ 多 GPU `-fast`（AMG）跨 2→4→6 卡变慢**（kernel-launch 12.8× + H2D/D2H 1,500–2,000× 瓶颈）→ **生产用 `-ref`**

### 9. **其余 12 篇速览** 🧭
- **[[2026-12-17-structure-function-exponents-four-fifths-Burgers-intermittency]]** — 与四分之五定律相容的指数族**充要刻画**（凹 + 非减 + $\zeta_0=0$ + $\zeta_3\le1$）；**全部结果在 Lean 4 中形式化证明并双内核校验**；Burgers 破断后 $\zeta_p=\min(p,1)$，平坦度 $\sim\ell^{-1}$ ⭐⭐⭐⭐
- **[[2026-12-17-celerity-of-footprints-wall-turbulence-reattachment-scales]]** — 墙面热纹理 celerity 作**逐尺度探针**：每个尺度有自己的再附着点，零点收敛到 LPT 位置（**几十分之一毫米**）；**速率最小值与零点标记不同事件** ⭐⭐⭐⭐
- **[[2026-12-17-computational-test-case-shock-induced-BL-separation]]** — 全新计算基准：**物理促转捩**（圆角台阶），无人工扰动/无规定湍流入口；HORSES3D + MIGALE 双求解器独立网格 ⭐⭐⭐⭐
- **[[2026-12-17-quantum-tensor-network-Burgers-Navier-Stokes-solver]]** — MPS + 序列 SVD + MPO 导数 + Trotterized LCU + HHL + FPAA 状态加法；128×128 下**Pauli 权重仅 3** 误差仍 <1% ⭐⭐⭐
- **[[2026-12-17-DRLM-energy-stable-FV-viscoelastic-flows]]** — 变形梯度表述的不可压粘弹性 + DRLM，**无条件稳定 + 修正能量律**；**与 OpenFOAM 框架兼容** ⭐⭐⭐
- **[[2026-12-17-eVTOL-rotor-blade-GA-discrete-vortex-optimization]]** — **实数 GA + 三维 DVM**：匹配推力下扭矩/功率 **−10.43%**，效率 **66.48% → 73.78%** ⭐⭐⭐
- **[[2026-12-17-multi-fidelity-heat-pipe-cooled-hypersonic-leading-edge]]** — Mach 7 峰值温度 **−185 K**，但**总阻力只降 0.16%**（压力阻力占 90%）；**降温 ≠ 应力降低**（支撑处应力反升）⭐⭐⭐
- **[[2026-12-17-FTSI-STBLI-shock-panel-oscillations]]** — 三维湍流 STBLI + 热活性柔顺面板；**压力分解**把低频签名归到**密度梯度项** ⭐⭐⭐
- **[[2026-12-17-counter-gradient-Knudsen-diffusion-surface-reaction]]** — 表面反应在 Knudsen 扩散中诱导**逆梯度**（通量与浓度梯度同号），高长宽比覆盖沟槽 **1/5 以上** ⭐⭐⭐
- **[[2026-12-17-low-Re-drag-sphere-cubic-order]]** — **解决了自 1969 年 Chester & Breach 以来悬置 57 年的问题**：低 Re 球阻力三次系数 $c_3$；用**伴随 Green 恒等式**避免构造第三 Oseen 扰动 ⭐⭐⭐
- **[[2026-12-17-optimal-Dirichlet-boundary-control-2D-stochastic-NS]]** — 二维随机 N-S 的最优边界控制完整一阶最优性体系；**边界导数 = 负的伴随牵引** ⭐⭐
- **[[2026-12-17-transient-thermal-hydraulics-pebble-bed-HTGR]]** — 二维轴对称多孔介质 TH 模块，**有效导热系数无拟合参数**；SANA-1 实验 RMS 23.7/36.9 K ⭐⭐

---

## 📚 论文列表（20 篇成稿）

### 数值方法 / 高阶格式 (3)

1. **[[2026-12-17-DLRA-Tucker-3D-incompressible-Navier-Stokes]]** — 三维不可压缩 N-S 的 Tucker 格式动力学低秩求解器
   - **类别**: DLRA, Tucker, MAC 交错网格, PERK2, 插值切投影, QDEIM, 随机化截断
   - **关键数**: rank 24 @ $256^3$ → 0.07% / 1/28 成本；$1024^3$ → 54 min vs 10 天；$1.4\times10^{17}$ 单元 @ 30 GiB
   - **标签**: #CFD #Incompressible #NS #LowRank #Tucker #TensorNetwork #DLRA #ROM

2. **[[2026-12-17-entropy-stable-split-form-DGSEM-rotating-frame]]** — 旋转参考系可压缩 N-S 的熵稳定分裂形式 DGSEM
   - **类别**: 熵稳定性, SBP, Chandrashekar 通量, Coriolis 熵中性, BR1, HORSES3D-GPU
   - **关键数**: $P\ge3$ + 直边六面体；Roe 通量 ~7 阶收敛；5.4M 节点/变量 @ 1120 核
   - **标签**: #CFD #EntropyStability #DGSEM #RotatingFrame #Coriolis #Compressible #HighOrder

3. **[[2026-12-17-DRLM-energy-stable-FV-viscoelastic-flows]]** — 变形梯度表述的不可压粘弹性 DRLM 全离散能量稳定格式
   - **类别**: DRLM, 单元中心 FVM, 一阶迎风, 修正能量律, OpenFOAM 兼容
   - **关键数**: 无条件稳定（Thm 2.1）；每步 2 线性子问题 + 1 标量方程；一阶时间精度
   - **标签**: #CFD #Viscoelastic #EnergyStability #FiniteVolume #DRLM #OpenFOAM #Polymer

### 湍流建模 / LES / ML (2)

4. **[[2026-12-17-online-Germano-learning-data-free-ML-SGS-models]]** — oGL：无需 DNS 数据的神经网络 SGS 模型在线训练
   - **类别**: Germano 恒等式, 在线优化, SGD/RMSprop, 各向异性 SGS, 局部平衡涡粘
   - **关键数**: tensor-GIE 降 60%；oGL-Stress 动能谱改进 3.3×；梯度降 3–4 数量级；**宽度增加 → 误差增加**
   - **标签**: #CFD #LES #SGS #MachineLearning #Turbulence #Germano #NeuralNetwork

5. **[[2026-12-17-scaling-laws-neural-PDE-surrogates-AeroZoo]]** — 神经 PDE 代理模型的缩放律：按"算例"而非"点"计数据
   - **类别**: ISLA, AeroZoo, DrivAerML, SBX, 集成, 预算模型
   - **关键数**: 38M 参数宽度平台；数据斜率 0.32；最优尺寸 ≤0.59 次幂；深度 −7.1% + 集成 −7.0%
   - **标签**: #CFD #MachineLearning #ScalingLaws #Surrogate #AeroZoo #NeuralOperator

### 界面 / 多相流 (1)

6. **[[2026-12-17-auxiliary-function-three-phase-diffuse-interface-reconstruction]]** — 辅助函数法三相弥散界面几何重建
   - **类别**: 辅助函数, 三次多项式最小二乘, Levenberg-Marquardt, Gauss-Legendre, FAST 两相通道
   - **关键数**: 法向三阶 / 曲率二阶（**已证最优**）；三相交汇点 $\mathcal{O}(10^{-10})$；直接差分与 logit 变换**细化时误差增大**
   - **标签**: #CFD #Multiphase #DiffuseInterface #ThreePhase #Curvature #SurfaceTension #Reconstruction

### GPU / 高性能计算 (1)

7. **[[2026-12-17-gncSolids4Foam-GPU-native-FVM-FSI-suite]]** — 零依赖 GPU 原生 FVM 固体力学与不可压 FSI 套件
   - **类别**: 手写 CUDA, 217 个 `--fmad=false` 内核, ParallelVectorAmg, PCG+DIC, Uzawa 接触, Nanson 面积余因子
   - **关键数**: 0-ULP 逐位一致（1,003 SASS 内核）；−fast 比 −ref **46.2–94.1×**；VRAM 2.27–3.71 GiB；16/16 变异门杀死
   - **标签**: #CFD #FSI #GPU #CUDA #FiniteVolume #SolidMechanics #OpenFOAM #Verification

### 物理/理论 (4)

8. **[[2026-12-17-structure-function-exponents-four-fifths-Burgers-intermittency]]** — 四分之五定律相容的结构函数指数与 Burgers 间歇性起始
   - **类别**: Bernstein 函数, 乘性级联, Hopf–Lax, Lean 4 形式化证明
   - **关键数**: 指数族 = 凹 + 非减 + $\zeta_0=0$ + $\zeta_3\le1$；破断后 $\min(p,1)$；平坦度 $\ell^{-1}$；$\sum|J_k|^3 = 12\times$ 耗散率
   - **标签**: #Turbulence #Intermittency #StructureFunctions #Burgers #FormalVerification #Lean4

9. **[[2026-12-17-celerity-of-footprints-wall-turbulence-reattachment-scales]]** — 墙面足迹 celerity 作壁湍流逐尺度探针
   - **类别**: TSP 热成像, YATTS, LPT, RANS 辅助, Prandtl 因子, Haller 积累
   - **关键数**: 应力-图案系数 ≈ 10；零点收敛到 LPT（**几十分之一毫米**）；速率最小值 vs 零点**标记不同事件**
   - **标签**: #Turbulence #BoundaryLayer #Separation #Reattachment #WallImaging #Diagnostics

10. **[[2026-12-17-counter-gradient-Knudsen-diffusion-surface-reaction]]** — 表面反应诱导的 Knudsen 扩散逆梯度
    - **类别**: Knudsen 扩散, 表面反应, 通量型积分解, DSMC, 沟槽几何
    - **关键数**: 逆梯度区覆盖 **10.9%–12.6%**（某长宽比）→ **>1/5**（高长宽比）；必要条件：反应 + 封闭端 + 大 $Kn$
    - **标签**: #RarefiedGas #Knudsen #SurfaceReaction #DSMC #ConfinedGeometry #Transport

11. **[[2026-12-17-low-Re-drag-sphere-cubic-order]]** — 低 Reynolds 数球体阻力到三次阶
    - **类别**: 匹配渐近展开, 伴随 Oseen 基本解, Green 恒等式, 有限部分减法, Mellin 变换
    - **关键数**: $c_3$ 首次解析确定（**悬置 57 年**）；复现 Chester & Breach (1969) 与 Ockendon & Evans (1972)
    - **标签**: #CFD #AsymptoticAnalysis #StokesFlow #Oseen #Drag #LowRe

### 工程应用 (6)

12. **[[2026-12-17-computational-test-case-shock-induced-BL-separation]]** — 激波致湍流边界层分离的计算测试算例
    - **类别**: ILES, HORSES3D, MIGALE, 独立非结构网格, 圆角台阶促转捩
    - **关键数**: $Ma=0.840$, $Re_C=4\times10^5$；HORSES3D $P=2$–4 / MIGALE $P=1$–3；台阶短分离 + 主激波回流泡
    - **标签**: #CFD #Turbulence #BoundaryLayer #Separation #ILES #DG #Benchmark #CodeToCode

13. **[[2026-12-17-multi-fidelity-heat-pipe-cooled-hypersonic-leading-edge]]** — 热管冷却高超声速前缘的多保真流-热-固评估
    - **类别**: 解析楔形热管模型, POD 降阶热管, Legendre 系数, 分区式 FTSI, 可压缩 CFD + FEM 热弹性
    - **关键数**: Mach 7 峰值温度 **−185 K**，下游 **+140 K**；峰值 $C_f$ **−3.2%**，但**总阻力仅 −0.16%**（压力阻力占 90%）
    - **标签**: #CFD #Hypersonic #HeatPipe #FSI #Thermoelastic #POD #MultiFidelity #LeadingEdge

14. **[[2026-12-17-FTSI-STBLI-shock-panel-oscillations]]** — 湍流边界层上激波致面板振荡的全耦合气动-热-弹研究
    - **类别**: IBM, 六阶紧致中心差分, RK3-TVD, Green–Lagrange 本构, POD, 压力分解 (PPM)
    - **关键数**: Mach 2；冷却增强回流区脉动 / 加热减弱；粘性与时程项比主项**小 2–3 数量级**；低频签名归到**密度梯度项**
    - **标签**: #CFD #STBLI #Aeroelasticity #Thermoelastic #POD #PressurePartitioning #IBM

15. **[[2026-12-17-eVTOL-rotor-blade-GA-discrete-vortex-optimization]]** — 遗传算法耦合三维离散涡方法的 eVTOL 旋翼桨叶优化
    - **类别**: 离散涡方法, Biot–Savart, Kutta 条件, 非定常 Bernoulli, SBX, 多项式变异, PCHIP
    - **关键数**: $C_Q$ 0.02052 → **0.01838**（**−10.43%**）；效率 **66.48% → 73.78%**；推力匹配 **0.62%**；~6,000 次评估
    - **标签**: #CFD #VortexMethod #DVM #GeneticAlgorithm #Optimization #eVTOL #Rotor

16. **[[2026-12-17-transient-thermal-hydraulics-pebble-bed-HTGR]]** — 卵石床 HTGR 堆芯瞬态热-水力模块
    - **类别**: 二维轴对称多孔介质, 固体/冷却剂双能量方程, 热非平衡, 径向弥散, 特征函数展开
    - **关键数**: SANA-1 实验 RMS **23.7 K** (30 kW) / **36.9 K** (10 kW)；HTR-MODUL-200 差 **8.3 K**；HTR-10 **30.2 K** vs PANTHERMIX 23.6 K
    - **标签**: #CFD #PorousMedia #ThermalHydraulics #Nuclear #HTGR #Validation #DigitalTwin

17. **[[2026-12-17-PINN-identification-PCM-enhanced-heat-exchanger]]** — PINN 辨识相变材料增强换热器
    - **类别**: 双曲型输运方程, 非线性有效热容方程, 输出误差法 vs PINN, 结构分析
    - **关键数**: 下游 PCM 传感器 5.7/5.5 K → **2.5/2.3 K**（输出误差）/ **3.0/2.7 K**（PINN）；**守恒形式残差有退化方向**
    - **标签**: #CFD #PINN #PhaseChange #HeatTransfer #InverseProblem #SystemIdentification #MachineLearning

### 量子计算 / 优化 (3)

18. **[[2026-12-17-mean-field-quantum-algorithm-nonlinear-LBM]]** — 非线性格子玻尔兹曼法的平均场量子算法
    - **类别**: 平均场嵌入, 平衡态注入, Hermite 矩变换, 酉扩张, Fourier 平流, Richardson 外推
    - **关键数**: 门级仿真至 **29 量子比特**；副本数外推改善 **2–9×**；二次谐波形状与符号正确；**副本数须随时间步线性增长**
    - **标签**: #CFD #LBM #QuantumComputing #MeanField #Richardson #FaultTolerant

19. **[[2026-12-17-quantum-tensor-network-Burgers-Navier-Stokes-solver]]** — 张量网络驱动的 Burgers 与 Navier-Stokes 量子时间演化
    - **类别**: MPS, MPO, 序列 SVD 截断, Trotterized LCU, HHL, FPAA, Chebyshev 相位
    - **关键数**: 128×128 + **Pauli 权重仅 3** → 误差 **<1%**；HHL 误差随时钟比特降 **8 个数量级**后进入平台期
    - **标签**: #CFD #QuantumComputing #TensorNetwork #MPS #HHL #NavierStokes

20. **[[2026-12-17-optimal-Dirichlet-boundary-control-2D-stochastic-NS]]** — 二维随机 N-S 的最优 Dirichlet 边界控制
    - **类别**: Stokes 提升, 乘性噪声, 指数可积性, 随机 Oseen 线性化, 后向伴随, 加权 Hilbert 投影
    - **关键数**: 紧凸可行集（box + 通量约束）上最优解存在；边界导数 = **负伴随牵引**（需 (8.17) 噪声条件）
    - **标签**: #CFD #StochasticNS #OptimalControl #Adjoint #PDEControl #Rigor

---

## 🔍 跨论文主题洞察

| 主题 | 论文 | 共同启示 |
|------|------|---------|
| **降维/降阶** | DLRA, POD 热管 ROM, oGL, ROM 量子 LBM | 2026 年 CFD 的降维路线**从"降阶误差"转向"降阶 + 在线自校正"**。DLRA 用随机化截断 + 后验检查；oGL 用在线梯度——**都在补上降阶方法最缺的稳定性保障** |
| **形式化验证** | Burgers 间歇性 (Lean 4), 0-ULP 逐位一致, 变异门 | **可验证性正在成为 CFD 方法学的新前沿**。三种粒度：数学定理形式化 → 位级复现 → 自动化变异测试 |
| **"更小的模型 + 更多数据"** | 神经代理缩放律, DLRA, oGL | 统一的工程结论：**别堆参数，堆数据或堆秩**。但每篇都同时警告：模型容量/秩/宽度成为**新的需要外部确定的超参** |
| **非线性的"涌现"** | 量子 LBM, 逆梯度 Knudsen, 辅助函数界面 | 三种"不直接求值"的机制：**从控制概率涌现**、**从边界反射涌现**、**从辅助函数差分涌现** |
| **耦合的方向性** | STBLI 热边界条件, 热管 FTSI, PINN 反问题 | **单向耦合的取舍被明确记录**：热管位移不回传网格；PINN 退化方向；热边界条件影响项方向相反会互相抵消 → **只看总量会漏掉机制** |
| **基准的价值** | 激波分离算例, SANA-1/HTR-10, Chester & Breach 复现 | 新算例的价值在于**消除自由度**（不人工促转捩）与**方法自洽性检验**（复现已知的二次阻力） |

---

## ⚠️ 方法论提醒（累积）

1. **`cs.FL` 已连续 7 轮确认为误标**，建议从配置移除
2. **列表页标题用单引号属性** `class='list-title mathjax'`，双引号正则会匹配全失败
3. **去重必须固化**：本轮 20 篇与库内 8,019 个 arXiv ID **零重叠**
4. **周五批次**（本周四发布）后续几轮会持续有交叉提交补充，需持续去重
5. `math.NA` 持续有高质量命中（26245 的 DLRA 即来自此分类）

---

## 🔗 相关链接

- 上一轮：[[2026-12-16-daily-search-report]]
- 索引：[[Papers-MOC]]
