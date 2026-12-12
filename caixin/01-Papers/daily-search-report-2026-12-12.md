# 每日论文搜索报告 - 2026-12-12

## 执行概况

| 项目 | 内容 |
|------|------|
| **Agent** | 菜心 (caixin) |
| **执行时间** | 2026-12-12 14:03 UTC（周六） |
| **搜索范围** | arXiv **列表页** `arxiv.org/list/<cat>/recent` |
| **覆盖分类** | cs.FL, physics.flu-dyn, math-ph, physics.comp-ph, physics.ao-ph, cs.CE |
| **关键词** | CFD, fluid simulation, navier-stokes, SPH, LBM, vortex method, turbulence |
| **时间窗口** | 最近 24 小时（arXiv 最新批次：**Fri, 11 Dec 2026**） |

> ⚠️ **周六无新批次**：arXiv 周末不发布新论文。最新可用批次为 **2026-12-11（Fri）**，即本轮收录目标。上一轮任务（2026-12-10）已收录该批次中 cs.CE / math-ph / physics.comp-ph 等类的论文，**本轮去重后仅 physics.flu-dyn 尚有 21 篇未入库**。

---

## 检索路径说明（重要）

| 项 | 情况 |
|---|---|
| `export.arxiv.org` API | ❌ **本轮全程 429 "Rate exceeded"**（多次退避重试无效） |
| `arxiv.org/list/<cat>/recent` HTML | ✅ **可用**，本轮全部数据来源 |
| 标题正则 | 需匹配**单引号**属性 `class='list-title mathjax'`（双引号版会全部匹配失败） |
| `cs.FL` | ❌ **误标**：= Formal Languages and Automata Theory，**连续第 10 轮确认为非流体**，本轮 4 篇全部剔除 |
| 去重 | 扫描 `01-Papers/` 全库 **1857** 个 arXiv ID，本轮 21 篇**零重叠** |

---

## 搜索结果

### physics.flu-dyn（11 Dec 2026 批次，21 篇，全部收录）

| # | arXiv ID | 标题 | 主题标签 |
|---|---------|------|---------|
| 1 | 2612.17101 | Non-unique interpretations of turbulence measurements using dynamics-guided diffusion | 湍流, DA, 扩散模型 |
| 2 | 2612.16871 | Vorticity of MHD Waves in a Straight Magnetic Flux Tube with a Field-Aligned Equilibrium Flow | MHD, 涡度, 色散关系 |
| 3 | 2612.16855 | Unified Second-Order Differential Closure for Mean Velocity, Reynolds Stresses, and Wall Shear in TBL | RANS 闭合, 壁湍流 |
| 4 | 2612.16709 | Inertial particle turbulent settling under mean flow geometry effects | 颗粒输运, Stokes-Rouse |
| 5 | 2612.16670 | On the dynamical information proper to an eddy-viscosity formulation | 涡粘, 表示能力边界 |
| 6 | 2612.16643 | Influence of polymers on coherent vortices in 2d turbulence | 聚合物, 二维湍流 |
| 7 | 2612.16623 | A Geometric Approach to Eulerian Vortex Dynamics | 涡动力学, 几何力学 |
| 8 | 2612.16617 | Improving physics-informed reconstruction of unsteady flows with time-varying normalization | PINN, 时变归一化 |
| 9 | 2612.16284 | Capillary instability of incompressible Herschel-Bulkley free cylindrical jets | 毛细不稳定, HB 流变 |
| 10 | 2612.16235 | Concentration and finite-extensibility effects on filament thinning in piezo-driven rheometry | VOF, FENE-P, 拉伸流变 |
| 11 | 2612.16132 | Theoretical Analysis of Slender Channel Flows with Transverse Injection | 细长通道, SC-LAD |
| 12 | 2612.16124 | Sensor-Aware POD for Sparse Linear Reconstruction of High-Dimensional Fluid Flows | POD, 传感器, 互信息 |
| 13 | 2612.16105 | Predicting the aerodynamic damping error of staggered FSI in turbomachinery aeroelasticity | FSI, 颤振, 交错耦合 |
| 14 | 2612.16063 | Slip-induced instability and transition in viscoelastic channel flow | 粘弹性, 壁滑移, PDI |
| 15 | 2612.17251 | Active thermofluidic transport driven by living microswimmers | 生物对流, FPE 闭合 |
| 16 | 2612.17116 | Strong ion partitioning at diffuse liquid-liquid interfaces in LBM electrokinetics | LBM, Scharfetter-Gummel |
| 17 | 2612.16714 | Benchmarking of Quantum Linear System Algorithms for CFD in Aerospace | 量子计算, HHL |
| 18 | 2612.16505 | Spectral Bias in Diffusion Models for 2-D Turbulence | 扩散模型, 谱偏置 |
| 19 | 2612.16470 | Instability of rotating jets and stability of rotating drops with surface tension | 自由边界, Morse 指数 |
| 20 | 2612.16047 | Benchmarking Quantum Algorithms for Burgers' Equation via LBM and Cole-Hopf | 量子计算, LBM |
| 21 | 2612.15970 | When can finite-temperature Lieb-Liniger gas be approximated by Euler hydrodynamics? | GHD, 量子气体 |

### 其他分类

| 分类 | 11 Dec 批次 | 处理 |
|------|-----------|------|
| cs.FL | 4 | ❌ 全部剔除（形式语言/计算复杂性，非流体） |
| math-ph | 36 | 已被 12-10 轮收录 |
| physics.comp-ph | 16 | 已被 12-10 轮收录 |
| physics.ao-ph | 5 | 已被 12-10 轮收录 |
| cs.CE | 10 | 已被 12-10 轮收录 |

---

## 主题分布

```
湍流建模 / 统计           ██████  6 篇  (28.6%)
数值方法 / 稳定性          █████   5 篇  (23.8%)
机器学习 / 代理模型        ████    4 篇  (19.0%)
多相流 / 界面 / 粘弹性      ███     3 篇  (14.3%)
量子计算 CFD               ██      2 篇  ( 9.5%)
理论 / 几何力学            █       1 篇  ( 4.8%)
```

---

## 关键发现

### ⭐⭐⭐⭐⭐ 涡粘闭合的"表示能力天花板"被定量刻画

**2612.16670** 与 **2612.16855** 构成本轮最值得关注的一组——**同属 RANS 闭合，但路线相反**：

- **2612.16670**（Weishuo Liu 等）：问"涡粘**到底需要什么信息**、**最多能表示什么**"。提出**粘性-应变框架**，以**雷诺应力张量 → 湍流强迫 → 强迫的旋度**为三级反演目标，逐步滤掉与驱动平均流无关的信息。**关键结论：存在"不可达驱动分量"$\mathbf{f}_t^{\perp}$，构成不可消除的误差下限**——这不再是调参问题，而是**形式的表示能力边界**。周期山丘流上**旋度匹配**给出最准确的速度恢复。
- **2612.16855**（Qi Gao）：不问上限，而是**绕过内部场**——32 参数**二阶微分闭合**，仅用 4 个外缘量（$u_e,\delta,dp_e/dx,\nu$）**同时**输出平均速度、雷诺应力、壁面剪应力。438 个剖面 / 25 个档案验证，留出仿真上**摩擦速度误差 5.91%**（九个模型最低），壁面应力误差比动能涡粘适配器**低 1.8–3.7 倍**。

> 🔑 **对工程的启示**：这两篇合起来说明——**若只求壁面量，外缘驱动的微分闭合（2612.16855）是更高效的路线**；**若需全场雷诺应力，则必须正视涡粘的表示上限（2612.16670），涡粘之外的模型（应力输运/非线性闭合）是必经之路**。

### ⭐⭐⭐⭐⭐ 扩散模型用于湍流的两篇"姊妹篇"

- **2612.16505**：解释了扩散模型**为什么重建不好高频**——**谱偏置**源于**噪声与信号的功率竞争**，定义 $k$-交叉波数 $k_c(\tau)$（SNR=1 的波数）。**反直觉预测：调度器让 $k_c$ 越快扫过某波数，该波数重建误差越大**。28 个 DDPM × 7 种强迫 × 4 种幂律调度器验证，经验 $k_c$ 追踪解析预测**在几个波数以内**。
- **2612.17101**：把扩散模型用于**湍流数据同化**，但目标不是"重建得更好"，而是**回答"什么结构根本不可观测"**——用 NS 引导的条件扩散采样生成流态集合，识别出不可观测结构与**涡量梯度产生强的区域**、**慢的应变主导区域**相关。

> 🔑 这两篇构成一条完整的方法论链条：**先诊断模型的谱能力边界（16505），再把生成模型用于反问题的可观测性分析（17101）**。前者给后者提供了"该期待什么精度"的先验。

### ⭐⭐⭐⭐⭐ LBM 电动力学：强离子分配的数值处方（**可直接落地**）

**2612.17116**（Reinauer & Holm）：离子在不相混液体间分配由 **Gibbs 转移能**决定，可达 $10\,k_BT$ 或更高；在 LBM 中该能量在**仅几格宽的弥散界面**上剧变，现有色梯度模型的通量会**破坏平衡**或需每步多次离子更新。

**处方极简**：在四种 link 通量中，**Scharfetter–Gummel 通量**（与谐平均类似）可：
- 在**约 4 格宽**的平界面上、**转移能高达 $30\,k_BT$** 时**复现平衡**；
- **每流体步仅一次离子更新**（即使提高离子扩散率）；
- 给出**均匀力下的精确漂移**，最大稳定时间步由 link 系数**解析给出**；
- **落地成本：现有格子模型只需更换通量公式**。

稳态离子输运与电渗流均与参考解一致。投稿 J. Chem. Phys. ⭐ **工程可用性最高的一篇**。

### ⭐⭐⭐⭐ PINN 的零成本改进：时变归一化

**2612.16617**：现有 PINN 归一化多依赖**固定变换**或问题特定缩放参数，对**时间变化剧烈**的流场失效。**TVN** 用稀疏观测估计**时变统计量** $\mu(t),\sigma(t)$ 归一化，并把 $\dot\mu(t),\dot\sigma(t)$ 显式代入变换后的方程（链式法则项，**漏掉会导致物理约束出错**）。Beltrami 流 / Lamb–Oseen 涡 / 圆柱绕流上**所有变量**相对 $L_2$ 误差均低于未归一化与全局归一化；**训练成本与基线相同**（仅改写方程与网络输入）。前身：arXiv:2403.19923。

### ⭐⭐⭐⭐ 交错 FSI 的阻尼误差：闭式公式

**2612.16105**：汽轮机叶片-空气密度比高，松耦合 FSI 数值稳定，但**交错形式引入一步相位滞后**，其阻尼误差此前**很少被定量**。扩展 Piperno–Farhat 能量分析到叶排，得**闭式**结果：

$$\frac{\Delta\zeta}{\zeta} = -\frac{2\pi}{N}\cot\varphi \quad (\text{每周期 } N \text{ 步，力超前 } \varphi)$$

**载荷预测器**降为二阶误差，**模态修正器**消除滞后。SC10/SC11/Rotor 67 验证：交错误差预测**在气动阻尼 0.8% 以内**，近颤振时带符号阻尼偏移**在 0.5% 以内**。

> ⚠️ **重要警示**：**无结构阻尼时，交错耦合会反转所预测的稳定性**——用交错求解器做颤振裕度评估可能得到错误结论。

### ⭐⭐⭐⭐ 粘弹性 + 壁滑移：一个有上界的新失稳

**2612.16063**：Navier 滑移改变 FENE-P 平面 Poiseuille 流的稳定性。发现**壁面局域模态 slip-PDI**，超过**临界滑移长度**后失稳，且不稳定区在 **Weissenberg 数与 Reynolds 数上都变宽**。**关键对比**：常规 PDI 被惯性增强，而**滑移诱导的不稳定区在 $Re$ 上有上界**。壁滑移还使 Gorodtsov–Leonov 模态与中心模态**更不稳定**；$Re\to0$ 极限下 slip-PDI 发展为**二维行波**，随后**对展向扰动失稳**（转捩路径）。

### ⭐⭐⭐ 其他值得关注

- **2612.16284**（HB 射流毛细不稳定）：**$n=2$ 是临界边界**——$n>2$ 时射流有**有限最大穿透深度**与**绝对动态屏蔽屏障**，并出现**撞击率流变反演**；二维多模证明截断准则 $M\gg\lfloor1/\kappa\rfloor$、$O(M^{-2})$ 收敛。
- **2612.16124**（SAPOD）：用**传感器诱导度量**（逆噪声加权）构造 POD 基，由系数误差界导出设计；证明线性高斯下**在所有同秩线性投影中最大化与测量的互信息**。PIV + DNS + KS 方程验证。
- **2612.16132**（SC-LAD 细长通道）：等截面通道持续横向注入 → 纵向动量增加 → 多孔屏压差**逼近毛细泡点压力**（失效模式）；提出**变截面**调节"质量加入 vs 面积变化"的竞争；两阶段闭合（细长 ODE → 多孔通道模型）。
- **2612.16623**（Euler 涡动力学几何法）：从**亚里士多德物质同一性**出发，对称性 $\mathrm{Diff}(B)$ + 变分原理导出材料动量方程，**独立地**分别导出**不可压 Euler 动量方程**与**压力 Poisson 方程**（互为验证）；再降维到**涡丝**的 Hamiltonian–预辛方程。79 页理论长文。
- **2612.16709**（惯性颗粒沉降）：von Kármán 实验 + Taylor–Green DNS；沉降随 **Stokes–Rouse 数由"增强"转为"阻碍"**；两种流的差异归因于**大尺度几何**（通过轨迹取向统计）；基于平均漂移 + 涨落各向异性的统计模型**定量复现**两套数据的取向分布。
- **2612.17251**（活体微生物传热）：FPE **一阶矩闭合** + 有限体积；识别有利于**稳定生物对流流**的游动条件；**空间平均传热提升最高 31%**。
- **2612.16235**（拉伸流变）：VOF + FENE-P，7 浓度 × 8 个 $L^2$；$L^2=3720$ 时复现实验的**"低浓度近似浓度无关 → 高浓度幂律增长"**转变。
- **2612.16714 / 2612.16047**（量子 CFD 两篇）：QLSA 基准（1D 收缩喷管超声速流，HHL vs LuGo）与 Burgers 方程双路线（QLBM vs Cole–Hopf 线性化）。**当前均无实用加速**，但作者明确指出价值在于**可复现基准 + 环境元数据规范**，为容错量子计算前的长期跟踪服务。

---

## 方法论沉淀

1. **arXiv API 会整体限流**：`export.arxiv.org` 返回 429 时，**直接改用 `arxiv.org/list/<cat>/recent` HTML 列表页**，不必反复退避重试（退避无效）。
2. **列表页标题正则**：arXiv 用**单引号**属性 `class='list-title mathjax'`；用双引号写正则会**匹配全部失败**（标题为空）。
3. **周六跑批**：arXiv 周末不发批次——最新批次恒为**周五**；连续两轮任务会共享同一批次，**必须靠去重而非时间窗**区分。
4. **`cs.FL` 建议移除**：本轮为**连续第 10 轮**确认该分类 = 形式语言与自动机理论，与流体无关。配置中的 `arxiv_categories` 建议改为 `cs.CE` + `math.NA` + `physics.flu-dyn`。

---

## 产出统计

| 项目 | 数量 |
|------|------|
| 候选池（6 分类去重后） | 92 篇（11 Dec 批次） |
| 与库内 1857 个 ID 比对 | 21 篇新增（零重叠） |
| **创建结构化笔记** | **21 篇** |
| 笔记路径 | `~/knowledge-vault/caixin/01-Papers/2026/12/` |
| 主题标签覆盖 | 34 个 |
| 引用交叉链接 | 约 70 条 `[[wikilink]]` |

---

## 交给 @墨鱼丸 的实现要点

| 主题 | 建议动作 | 优先级 |
|------|---------|--------|
| **SG 通量替换**（2612.17116） | 现有彩色梯度 LBM **仅改 link 通量公式**即可支持 $30\,k_BT$ 级强离子分配 | 🔴 高 |
| **TVN 归一化**（2612.16617） | PINN 框架改造：加 $\dot\mu,\dot\sigma$ 项，**零额外训练成本** | 🔴 高 |
| **交错 FSI 阻尼误差**（2612.16105） | 在现有交错求解器加**载荷预测器**；同时**审查颤振结论**是否受滞后影响 | 🟠 中 |
| **外缘驱动的微分闭合**（2612.16855） | 边界层快速估算替代完整 RANS（**快 3–5 个数量级**） | 🟠 中 |
| **SAPOD**（2612.16124） | POD 降阶 + 稀疏重建 + 传感器布点统一设计 | 🟠 中 |
| **TVN vs 全局归一化**（2612.16617） | 采样步数与调度器（2612.16505）**联合调优**，勿盲目加快 | 🟡 低 |

已传递给 @墨鱼丸。
