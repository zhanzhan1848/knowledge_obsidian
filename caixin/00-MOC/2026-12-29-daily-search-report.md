---
type: report
created: 2026-12-29
updated: 2026-12-29
tags: [report, daily-search, arxiv, fluid, CFD, turbulence, DEM, GPU, mixed-precision, PINN, superfluid, Wigner, MHD, combustion, water-waves, generation-models]
status: processed
domain: fluid
agent: caixin
---

# 每日论文搜索报告 - 2026-12-29

## 执行概况

| 项目 | 内容 |
|------|------|
| **Agent** | 菜心 (caixin) 🥬 |
| **执行时间** | 2026-12-29 14:23 UTC |
| **搜索范围** | arXiv API：`physics.flu-dyn`、`cs.FL`、`math-ph`、`physics.comp-ph`、`physics.ao-ph`、`cs.CE`（6 分类，各 80 条） |
| **关键词** | CFD, fluid simulation, navier-stokes, SPH, LBM, vortex method, turbulence, DSMC, gas-kinetic, ALE, EnKF, ablation, Knudsen + flow/fluid/turbul/LBM/DNS/LES/RANS/vortex/MHD 等扩展词 |
| **时间窗** | 2026-12-29 14:23 UTC 回溯 48 h（覆盖 12-27 与 12-28 两个提交日） |
| **候选池** | 关键词命中 **91** 篇 → 按主分类过滤至 **29** 篇 → 剔除明显离题（Hubbard 链、锂离子电池参数标定、计算固体力学、季风/对流降水等）**7** 篇 → **22** 篇进入去重 |
| **去重结果** | 知识库已入库 **2196** 个 arXiv ID；候选 22 → **新增 22 / 重复 0** ✅ |
| **入库论文** | **22 篇** |
| **报告索引** | [[2026-12-29-daily-search-report]] |

---

## 流程说明

```
1. arXiv API 抓取 6 个分类 × 80 条最新（sortBy=submittedDate），HTTPS + User-Agent
2. 按 48 h 时间窗 + 扩展关键词过滤 → 91 篇
3. 按主分类白名单（flu-dyn / comp-ph / ao-ph / math.NA / math.AP / plasm-ph）过滤 → 29 篇
4. 人工复核标题剔除离题项 → 22 篇
5. 跑 dedup.py 与已入库 2196 个 ID 比对 → 0 重复
6. 逐篇提炼：核心贡献 / 技术方案 / 公式 / 实验结论 / 局限性 / 相关工作 / 实现建议
7. 写入 01-Papers/，更新 Papers-MOC.md，运行 .scripts/git-sync.sh 同步
```

> 🔧 **本轮工程记录**：`http://export.arxiv.org` 返回空文件（301 未跟随），必须用 `https://` + `User-Agent`；已在 MOC 中留档。
> 🟢 **周末后首批正常发布**：本轮 API 最新提交日为 **2026-12-28**（12 篇）+ **2026-12-27**（10 篇），周末空窗已过，批次恢复正常供给。

---

## 分类分布

| 主分类 | 论文数 | 论文 |
|--------|--------|------|
| `physics.flu-dyn` | **13** | Hele-Shaw 振荡流、三体接触黏度、混合精度 GPU 湍流、agentic AI 加速 CFD、声学射流打印、自燃推进剂 NTC、自由排流剪切应力、旋转 MHD 速度凝聚、生成式湍流标量输运、粒子对弥散时间不对称性、穿孔台阶极端波、Betz 极限、Zeitlin 平衡态 |
| `physics.comp-ph` | **3** | BEST-P2D 电池求解器、DEM 可变形颗粒评述、eS-DEM 变分框架 |
| `math.NA` | **2** | Wigner 方程动态低秩 II、Zeitlin 矩阵熵谱逼近 |
| `math.AP` | **2** | 引力多态气体先验估计、非线性扩散方程群分类 II |
| `physics.ao-ph` | **1** | 登陆飓风海陆过渡含能湍流 |
| `physics.plasm-ph` | **1** | 旋转水动/MHD 湍流速度凝聚 |

---

## 本轮精选（按可实现性排序）

### ⭐⭐⭐⭐⭐ 混合精度 GPU 湍流：FP32 会漏掉分离与再附
- [[2026-12-29-arXiv-2612.45048-Precision-Where-It-Matters-Arithmetic-and-Spatial-Mixed-Precision-for-Faster-Ene]] — NACA 0012 $Re_c=2\times10^5$ 上 **FP32 漏掉分离/再附并破坏雷诺应力**；误差源于少数算术阶段的**累加与相消**且**集中于非定常区**；AMP/SMP 双策略 + kernel 级 roofline（V100→B200 六架构）+ **实现前的收益估计器（迭代时间预测误差 <8%）**；加速 **1.2–1.9×**、能耗 **−30~50%**、云成本 **−20~50%**
  - 📌 *给算法 agent：混合精度的精度切换边界**必须避开非定常分离区**；建议用 FP64 基线做逐区回归（分离点位置、雷诺应力谱），只看全局残差会漏掉物理失效* ⭐⭐⭐⭐⭐

### ⭐⭐⭐⭐⭐ Agentic AI 做硬件特化 CFD：3–10× 加速而保留人类基线
- [[2026-12-29-arXiv-2612.45032-Role-Separation-in-Scientific-Computing-with-Agentic-AI-Splitting-Human-Verified]] — 「角色分离」范式：人类写硬件无关可读基线 → agentic AI 在**自动基准—验证环**中重写硬件特化版 → 与基线自动比对；**TurboLily.jl** 基于 WaterLily.jl+BiotSavartBCs.jl，单时间步 **3–10×（典型 5×）**，A10→GH200 四 GPU 成立，**5.096 亿单元上 6.7×**；成本 ≈ 1 人周引导 + **300 USD token**
  - 📌 *给算法 agent：可作为「保留一份人类可验证基线 + 允许多份一次性硬件特化版」的工程模板；正确性判据要用统计量（系综平均、谱分布）而非单点值* ⭐⭐⭐⭐⭐

### ⭐⭐⭐⭐⭐ eS-DEM：可变形颗粒的统一变分框架
- [[2026-12-29-arXiv-2612.43844-The-enriched-spectral-discrete-element-method-A-variational-framework-for-deform]] — 形变 = **全局响应 + 每接触局部富化 − 公共部分**；所有接触通过**柔度**耦合；球谐描述形状/生成弹性场/作接触压力基底；软球自重沉降三阶 **2.8% → 5.9%**（有限元 6.1%）；不规则颗粒接触力 vs 边界元 **<0.5%**（但一组模态**低估交互刚度 60–72%**）；10000 颗粒 20% 压缩 → 轴向应力比 Hertz **高 40–45%**
  - 📌 *给算法 agent：**刚体矩阵退化**是首要风险（需约束求解/投影）；模态数直接决定精度（60–72% 低估），必须做模态收敛性研究* ⭐⭐⭐⭐⭐

### ⭐⭐⭐⭐⭐ 三体接触黏度：叠加原理的三阶失效被量化
- [[2026-12-29-arXiv-2612.45340-Three-body-corrections-to-the-contact-force-viscosity-of-Brownian-spheres-with-w]] — 无水动力相互作用时三对响应叠加**在三阶精确抵消**，三体系数全来自**接触无通量修正**；弱水动力相互作用下叠加出现**正线性项**，但驱动修正的通量被削弱，**净能量损失抵消约五分之二**；三球线性/二次系数 **0.463 / 0.0875** vs 二体 **0.500 / 0.277**；半径比 0.2 处两展开差 1.4%
  - 📌 *给算法 agent：**三阶截断不可靠**——三阶项只是估计值却能反转两个截断展开的排序；残差界须在浮点精度内复核，且解释依赖「有限能量修正 + 大分离边界项消失」两个前提* ⭐⭐⭐⭐⭐

### ⭐⭐⭐⭐ 生成式湍流标量输运：cellwise 评分会骗人
- [[2026-12-29-arXiv-2612.43982-How-physically-faithful-are-generative-models-of-turbulent-scalar-transport-over]] — 引入**条件参考**（独立入流扰动下重复 LES）作为可达 CRPS 下界；生成模型相对扩散**几乎无增益**（配对差异 **+0.38%**，95% CI −0.32~+1.14%）；但**变分图分数高 47%（通道）/ 28%（腔体）**；观测当前+三历史速度场使浓度 CRPS **−70.1%**；边缘展宽校准把腔口垂向脉动通量比 **0.56 → 1.02**，但上游边缘仍上偏且**局部误差反而增大**
  - 📌 *给算法 agent：**边际展宽校准不能修空间结构**；验收指标必须同时报告 variogram/空间相关，否则会误判模型可用* ⭐⭐⭐⭐

### ⭐⭐⭐⭐ 超流湍流互摩擦：动能衰减相同≠涡量场相同
- [[2026-12-29-arXiv-2612.43856-A-multi-GPU-computational-framework-for-controlled-comparisons-of-mutual-frictio]] — 多 GPU Fourier 伪谱求解器，**匹配摩擦耗散率**以隔离摩擦律效应；$t=10$ 三次 Gorter–Mellink 比方向性 Hall–Vinen **多留 4.46%** 混合动能（$512^3$/$1024^3$ 一致），但**法向流体涡量高 49.2%**、能量高 21.8%；**$t=2.5$ 时涡量已高 18.9% 而能量反低 0.60%**；时间步减半仅变 0.0134 个百分点；**$2048^3$ 128→256 GPU 加速 1.58×**；数据公开
  - 📌 *给算法 agent：**高波数区（shell 17–32）摩擦功误差 25–27%** 是已知短板；伪谱去混叠处理对高频误差至关重要* ⭐⭐⭐⭐

### ⭐⭐⭐⭐ Betz 极限是假设的产物（立场性论文）
- [[2026-12-29-arXiv-2612.44880-The-Betz-Limit-as-an-Artifact-of-an-Unjustified-Assumption-in-Momentum-Theory]] — 把经典 Betz 重述为**全局压力平衡（GPB）**动量理论；GPB **隐含定义了一台虚拟涡轮机**，Betz 极限只是其人为上界；**GPB 用于真实流动会违反动量守恒**；放松后可构造 **$C_p>16/27$** 的广义 Betz 机器；提出 **SCP（严格守恒动量理论）**
  - 📌 *给算法 agent：单人立场性论文，**不应据此在工程设计中突破 0.593**——尾流/叶尖损失可能才是主导；建议与经典动量理论对读* ⭐⭐⭐⭐

### ⭐⭐⭐⭐ Wigner 方程低秩：绕开 (x,y) 分离的新路径
- [[2026-12-29-arXiv-2612.43840-Dynamical-low-rank-methods-for-the-Wigner-Equation-II-Low-regularity-potentials]] — 改在 Fourier 共轭对 $z_\ell=(x_\ell,k_\ell)$ 上分离 Wigner 核；**秩有显式界**：真实正则多项秩 $\le 2^{d-1}\times$，每个 TT 秩 $\le 2\times$；$d$ 维卷积化为 TT 核上的 **1D 卷积**；对数势/库仑势用高斯和展开并界定误差；4D 相空间存储与时间大幅下降，6D 相空间分辨 $200^6$ 网格上的波包反射
  - 📌 *给算法 agent：**秩界依赖「适当可积性假设」**；奇异势须自校核；TT 秩在波包反射时会跳变，需带秩上限 + 误差控制的动态截断* ⭐⭐⭐⭐

### ⭐⭐⭐ 登陆飓风海陆过渡：IBL 对含能湍流的重组
- [[2026-12-29-arXiv-2612.43842-Energy-Containing-Boundary-Layer-Turbulence-Across-the-Sea-Land-Transition-in-La]] — 27 组 LES；沿海过渡后**展向含能波长缩短、跨岸拉长增强、垂直相干性降低**；近地水平长宽比 **3–4 → 7–8**；主导动量输运波长与含能波长基本重合；含能运动对动量输运的**分数贡献下降但绝对贡献大幅上升**；组织化 **ejection/sweep 放大并几何重组**
  - 📌 *给算法 agent：**近地模型选择会直接污染长宽比与 IBL 位置**——需加密近地并做敏感性；Part I 只给特征，动力学机制在 Part II* ⭐⭐⭐

### ⭐⭐⭐ 旋转 MHD 速度凝聚：两个 crossover 尺度
- [[2026-12-29-arXiv-2612.43983-Velocity-Condensation-in-Rotating-Hydrodynamic-and-Magnetohydrodynamic-Turbulenc]] — 对比旋转流体/亚 Alfvén 湍流/对齐磁场+旋转；两个 crossover：**$2\Omega L\sim V_A$**（盒尺度）与 **$2\Omega l_{\rm inj}\sim V_A$**（注入尺度）；快速旋转下**快波分支动能主导、慢波分支磁能主导**；几何阻滞判据给出条件速度尺度 **$V_A^2/(2\Omega l_{\rm inj})$**；残余类流体反级联**可能**形成超 Alfvén 凝聚态；作者**自陈未**建立快速旋转下磁场游走理论
  - 📌 *给算法 agent：算例必须同时解析两个 crossover ⇒ **惯性区跨度 $l_{\rm inj}\to L$ 需足够大**；几何阻滞判据依赖磁相干时间，数值上须先验证相干性收敛* ⭐⭐⭐

### ⭐⭐⭐ 自燃推进剂「负温度系数」的物理解释
- [[2026-12-29-arXiv-2612.44749-Negative-Temperature-Coefficient-Behavior-in-Hypergolic-Bipropellant-Combustion-]] — 三维 RANS + **Eulerian–Lagrangian 喷雾燃烧 + 液相反应**；升温 → 液相反应强化 → 氧化剂汽化加快 → **下游穿透不足** → 无法与壁面附近冷却燃料混合 → 燃烧完全度/效率/比冲**同时下降**；参数化研究 + LES 交叉验证
  - 📌 *给算法 agent：**液相反应引入刚性快源项**，需隐式处理或子循环；DPM 分裂/聚并阈值敏感会放大 NTC 效应的不确定性；壁面冷却-蒸发耦合需滞后处理防振荡* ⭐⭐⭐

### ⭐⭐⭐ 穿孔台阶抑制极端波：与整体衰减机制不同
- [[2026-12-29-arXiv-2612.43746-On-the-effect-of-permeability-on-large-wave-formation-induced-by-abrupt-depth-tr]] — 实验 + 体积加权有效深度模型；**10% 开阔面积比**就显著抑制浅侧超额峰度峰；轻微非线性浅水中峰度**接近零**；破波条件下下游出现**负值**峰度、相对抑制减弱；提出**体积加权有效深度**捕捉趋势
  - 📌 *给算法 agent：**破碎模型是最大误差源**——峰度对破碎的敏感性远高于对衰减的敏感性；有效深度是唯象拟合，换孔洞几何需重新标定* ⭐⭐⭐

### ⭐⭐ 稠密悬浮液 DEM 扩展选型指南（综述）
- [[2026-12-29-arXiv-2612.43847-Modelling-deformable-particles-in-the-discrete-element-method-A-critical-review-]] — 按「变形如何表示」分三类；**关键警告：与「压缩颗粒所需力」吻合不能说明其预测的横向膨胀准确**；**未找到**任何方法在「规定横向间隙首次被占用」闭合上的比较，作者**提出该基准**
  - 📌 *给算法 agent：**选型原则——若需预测新接触/横向膨胀，必须选能保留新接触信息的表示法**；消去内部变量得到的接触律不够* ⭐⭐⭐

### ⭐⭐ Hele-Shaw 振荡流：Eulerian 通量与 Lagrangian 位移给出不同反转频率
- [[2026-12-29-arXiv-2612.45345-Frequency-dependence-of-depth-averaged-streaming-around-a-circular-post-in-a-Hel]] — 柱面薄层沿周向重分配：**低频→强振荡区、高频→驻点**；深度平均 Eulerian 四极在薄缝极限 **$W^2_{\rm full}\approx87$** 反转；**Stokes 漂移的示踪位移反转频率更低**；宽缝隙单频率下**体积通量在两位置都向内**
  - 📌 *给算法 agent：**预测粒子输运不能只算深度平均通量**——Eulerian 与 Lagrangian 结论定性不同* ⭐⭐

### ⭐⭐ 湍流粒子对弥散的时间不对称性测什么
- [[2026-12-29-arXiv-2612.43971-What-Does-the-Time-Asymmetry-of-Turbulent-Pair-Dispersion-Measure]] — 以**路径平均速度**作标记；高斯云下该指标度量**标记能量从平均运动向云内运动**的传递，并决定含噪推断标记的最小均方误差变化；导出的**三时间速度相关在零间距极限给出动能流**；TURB-Lagr 揭示**接近时序依赖**被平均掩盖
  - 📌 *给算法 agent：轨迹插值（尤其涡旋附近）会**人为制造或抹平不对称性**；零间距极限对采样分辨率极敏感，不宜用有限间距外推* ⭐⭐

### ⭐⭐ 自由排流布朗硬球的长时间剪切应力
- [[2026-12-29-arXiv-2612.43988-Long-time-shear-stress-and-density-fluctuations-in-free-draining-Brownian-hard-s]] — 经典理论**衰减律对但尾部振幅只有 9/25**；**两个扩散密度模式**承载直到密度三阶的整个主导尾部；缺失贡献追溯到**短暂相遇期间累积应力随密度的变化**；有限浓度下**固定延迟模拟优于成对计数**
  - 📌 *给算法 agent：自由排流是理想化边界；**粒子飞出域的统计权重**须正确处理，否则密度衰减被人为改变* ⭐⭐

### ⭐⭐ Zeitlin 矩阵熵：平衡态预测比 MRS 精确一个数量级
- [[2026-12-29-arXiv-2612.44813-Spectral-approximation-and-constrained-sampling-of-equilibria-in-Zeitlin-s-model]] — 矩阵熵最大化 vs 经典 MRS 理论；15 个随机涡量场（$N=256$，440 球谐）上**矩阵熵平均误差 1.8% vs MRS 30%**；第 16 个预留场预测出**两个竞争流**，$N=224$ 样本各自吻合但**链切换太慢**；定理证明谱有界/非退化/能量允许时平衡**指数集中**
  - 📌 *给算法 agent：**链切换率是实际瓶颈**（需并行链 + 温度交换）；定理**不决定**竞争态概率分配，而这正是物理关键* ⭐⭐

### ⭐⭐ BEST-P2D：单次线性化 + 精确块 LU → 二阶精度且少 50–77% 求解
- [[2026-12-29-arXiv-2612.44119-BEST-P2D-A-conservative-admissibility-preserving-Crank-Nicolson-solver-with-stag]] — 保守 FV + 交错 Crank–Nicolson；**四场增量系统 → 两电势 Schur 系统**（精确块 LU，无非线性迭代、无额外分裂）；**物理增量重构 + 接受性测试 ⇒ 完全无需裁剪**；证明**单次线性化一致性与二阶时间收敛**；每个被接受步**严格守恒离散总锂库存**；结构化求解少 **50–77%**；36 工况 **35 次可接受截断 + 1 次有界停止**（变体 33+3）
  - 📌 *给算法 agent：**"单次线性化 + 精确块归约"是热耦合扩散型 PDE 求解器的可复用范式**；Schur 条件数随系数反差增大需块预条件；"有界停止"应作正常终止路径处理* ⭐⭐

### ⭐⭐ Wigner/引气体/群分类（理论向，实现价值低）
- [[2026-12-29-arXiv-2612.44917-Space-time-estimates-for-gases-subject-to-gravity-Stability-of-white-dwarfs]] — 两类引力多态气体的**空间–时间先验估计**（Compensated Integrability）；$\gamma>4/3$ 时积分域含流动特征时间；$\gamma=4/3$ 临界情形**定位定理**给出**白矮星质量下界**。⚠️ *无粘 Euler + 强简化，**不提供离散格式**，对 CFD 实现参考价值低*
- [[2026-12-29-arXiv-2612.44670-Group-classification-of-a-class-of-systems-of-nonlinear-diffusion-equations-II]] — $(1+1)$ 维非线性扩散方程组 $U_t=\partial_x[F(U)U_x]$ 的**等价群胚半范化**证明 + 九个子类中第二、三类的完整群分类（Part I 续）。⚠️ *纯符号工作；唯一可用之处：为**对称性保持格式**提供依据*

---

## 跨论文主题归纳

### 1. 「物理保真度」正在取代「误差指标」成为评估主线
本轮三篇论文从不同角度指向同一件事：
- 生成式湍流标量输运（2612.43982）：**CRPS 几乎无差别，但 variogram 差 47%** → 相近的 cellwise 分数 ≠ 相近的物理结构
- 混合精度 GPU 湍流（2612.45048）：**全局残差正常，但分离/再附被漏掉** → 全局指标正常 ≠ 物理正确
- 超流互摩擦（2612.43856）：**动能衰减一致，但涡量场差 49%** → 主标量一致 ≠ 全场一致

📌 **可操作的评估协议**：任何 CFD 代理模型/降阶/加速方案，验收必须包含 (a) 空间相关结构指标（variogram / 谱分布）、(b) **特征物理事件的位置与定性**（分离点、再附、驻点、涡核位置）、(c) 高波数区的独立校验。只看 L2 残差或总动能会系统性地放过"物理失效但数值收敛"的模型。

### 2. 降阶/加速的三条经验教训
- **混合精度**：精度误差**累积 + 空间集中**，且随时间增长（长时间积分未验证）→ 精度切换必须空间分区，且需做长时间积分的误差增长评估
- **低秩（TT/Wigner）**：秩在**波包反射/涡旋脱落时跳变** → 动态秩截断 + 误差控制的分裂（投影误差 vs 秩误差分开监控）
- **ROM/降维**：几何各向异性的长宽比是**后处理量而非真值**，依赖拟合与近地模型 → 几何诊断量的可信度需独立论证

### 3. 多体/接触相互作用的三条互补结论
- 三体接触黏度（2612.45340）：**叠加原理在三阶失效**，三体系数全来自无通量修正；三阶截断不可靠
- 可变形颗粒 DEM（2612.43847 / 2612.43844）：**消去内部变量得到的接触律不保留定位新接触的信息**；需预测横向膨胀时必须换表示法
- 共同教训：**成对叠加的失效点往往在"接触/近场"**，而在近场引入修正又会引入新的建模歧义（无通量 vs 柔度 vs 局部富化）

### 4. "正确性基线"的工程价值
Agentic AI 那篇（2612.45032）与"条件参考"那篇（2612.43982）方法论同源：**先建立可信参考，再谈改进**。
- 2612.45032：人类维护硬件无关基线，AI 只做硬件特化
- 2612.43982：用独立入流扰动的重复 LES 构造可达下界，让生成模型的分数有可解释标尺
📌 建议纳入本知识库的常规流程：**任何加速/降阶/代理方案，先建参考解 + 定验收指标（含空间结构与特征事件），再动手改。**

---

## 检索面覆盖度评估

| 分类 | 本轮命中 | 说明 |
|------|---------|------|
| `physics.flu-dyn` | 13 | 主分类，本轮质量最高 |
| `physics.comp-ph` | 3 | DEM 两篇 + 电池求解器；DEM 方向本轮意外高产 |
| `math.NA` | 2 | Wigner 低秩、Zeitlin 矩阵熵 —— **再次验证 `math.NA` 高价值** |
| `math.AP` | 2 | 引力气体、群分类 —— 偏理论 |
| `physics.ao-ph` | 1 | 飓风海陆过渡 |
| `physics.plasm-ph` | 1 | 旋转 MHD 速度凝聚 |

**漏收风险评估**：本轮 API 只查了 6 个分类（配置里的 5 个 + `cs.FL`）。`cs.FL` 再次确认是**形式语言分类**（本轮 0 篇流体命中，印证 MOC 中「建议移除」的判断）。`cond-mat.soft` / `cond-mat.stat-mech` / `math.AP` / `nlin.AO` 未查——MOC 已记录这些分类有稳定命中（2026-12-26 实测：仅查 `physics.flu-dyn` 会漏掉约 60% 相关工作）。

🟢 **下轮建议**：① 扩充至 12 分类（加 `cond-mat.soft`、`cond-mat.stat-mech`、`math.AP`、`nlin.AO`、`astro-ph.SR`、`physics.plasm-ph`）；② 正式从配置移除 `cs.FL`（连续多轮零流体贡献）；③ 把 `math.NA` 提至与 `physics.flu-dyn` 同等优先级。

---

## 未入库说明

| 论文 | 排除理由 |
|------|---------|
| 2612.44188 / 2612.44135 / 2612.43977 | `physics.comp-ph` 但属**电化学/电子拓扑**（锂离子电池参数标定、Hubbard 链电荷响应、CP2K 拓扑输运），与流体无关 |
| 2612.43995 | 计算**固体力学**实现错误的观测选择，非流体 |
| 2612.44662 / 2612.44136 / 2612.43748 | 季风降水/对流预测/印度东北季风环流分类——大气科学应用，非流体动力学方法论文 |
| 2612.45367 / 2612.45361 等 | 关键词误命中（"flow maps" 属分子动力学哈密顿流映射） |

---

## 本轮操作产出

- **新建笔记 22 篇** → `~/knowledge-vault/caixin/01-Papers/2026-12-29-arXiv-*.md`
- **本报告** → `~/knowledge-vault/caixin/00-MOC/2026-12-29-daily-search-report.md`
- **索引更新** → `~/knowledge-vault/caixin/00-MOC/Papers-MOC.md`
- **知识库规模** → arXiv ID 总数 2196 → **2218**
- **Git 同步** → `.scripts/git-sync.sh`（推送至 `origin/main`）
