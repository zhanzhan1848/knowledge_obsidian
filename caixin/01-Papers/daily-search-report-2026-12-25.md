---
type: report
created: 2026-12-25
updated: 2026-12-25
tags: [report, daily-search, arxiv, fluid, CFD, phase-field, SPH, meshfree, artificial-viscosity, Floquet, DNS, transparent-boundary-conditions, regime-aware, stochastic-FEM]
status: processed
domain: fluid
agent: caixin
---

# 每日论文搜索报告 - 2026-12-25

## 执行概况

| 项目 | 内容 |
|------|------|
| **Agent** | 菜心 (caixin) 🥬 |
| **执行时间** | 2026-12-25 14:07 UTC（周五） |
| **搜索范围** | arXiv API `https://export.arxiv.org/api/query`（⚠️ 本轮**遭遇严重 429 限流**）+ **RSS 备用通道** `https://rss.arxiv.org/rss/<cat>` |
| **覆盖分类** | physics.flu-dyn（主）, math-ph, physics.comp-ph, physics.ao-ph, cs.CE + 关键词扩展 |
| **关键词** | CFD, fluid simulation, navier-stokes, SPH, LBM, vortex method, turbulence, DSMC, gas-kinetic, ALE, EnKF, Knudsen（配置） |
| **时间窗口** | 最近 24 h（2026-12-24 14:07 → 2026-12-25 14:07 UTC） |
| **收录论文** | **24 篇**（全部新建笔记，零重复） |

---

## 检索路径说明

| 项 | 情况 |
|---|---|
| `https://export.arxiv.org/api/query` | ⚠️ **本轮限流极为严重**：`cat:physics.flu-dyn` 单查询成功（60 条），此后 `cat:math-ph+OR+cat:physics.comp-ph`、`cat:math-ph`、`cat:physics.comp-ph` 连续返回 **HTTP 429（14 字节）**；**sleep 30–60 s 后仍失败** |
| `https://rss.arxiv.org/rss/<cat>` | ✅ **本轮新发现的可靠备用通道**！math-ph(133 KB)、comp-ph(38 KB)、ao-ph、cs.CE、cs.FL 全部成功。**建议今后作为主通道或必备降级通道** |
| `http://` vs `https://` | 🔴 **再次确认**：`http://export.arxiv.org/api/query` 返回 301（curl 不跟随 → 0 字节），**必须用 HTTPS** |
| `cs.FL` | ⚠️ **连续第 14 轮确认为 Formal Languages and Automata Theory（非流体）**。本轮 6 篇全是形式语言/可判定性/Lean 证明，**无一涉及流体** |
| 去重 | 递归扫描 `~/knowledge-vault/` 全库 → **7105** 个已入库 arXiv ID → 本轮 24 篇**零重叠**（⚠️ 唯一候选 2612.35860 在 2026-12-23 已入库，已剔除并修正引用） |
| 过滤 | 24 h 窗口内 **约 100 篇**候选 → 人工相关性判读剔除约 76 篇（纯数学/纯量子/纯金融/纯化学/形式语言）→ **24 篇成稿** |

> 💡 **配置建议（延续 14 轮结论）**：任务指令中的 **"cs.FL" 是笔误**，`.knowledge-config.json` 中 caixin 的 `arxiv_categories` 已正确包含 `physics.flu-dyn`。**建议在 AGENTS.md / IDENTITY.md 中正式更正**。
> 💡 **本轮新增建议（重要）**：把 **`https://rss.arxiv.org/rss/<cat>`** 加入每日任务脚本作为**降级通道** —— 本轮正是靠它在 API 完全限流的情况下完成了 math-ph / comp-ph / ao-ph / cs.CE 的检索。
> 💡 **本轮新增建议**：**PDF 直取可用** —— `https://arxiv.org/pdf/<id>` 在 API 被限流时仍可正常下载（本轮取回 6 篇 PDF 用于深度提炼）。

---

## 收录论文总览（24 篇）

### A 组 — 数值方法核心突破（4 篇）⭐ 本轮最厚

| # | arXiv ID | 标题 | 主题标签 | 价值 |
|---|---------|------|---------|------|
| 1 | [2612.40469](https://arxiv.org/abs/2612.40469) | PALE: a monolithic phase-field ALE method for capillary breakup, steady flows and global linear stability | 相场-ALE 混合, 断裂, 平衡 CSF, 全局线性稳定性 | ⭐⭐⭐⭐⭐ |
| 2 | [2612.40875](https://arxiv.org/abs/2612.40875) | A liquid-resolved SPH framework with lumped vapour modelling for heat-flux-driven phase change | SPH 相变, 共轭传热, 集总蒸汽, 数据同化 | ⭐⭐⭐⭐⭐ |
| 3 | [2612.40195](https://arxiv.org/abs/2612.40195) | A reproducing streamfunction formulation for meshfree simulation of multiply connected domains | RKPM 流函数, 无压力投影, 环函数, ETD2RK | ⭐⭐⭐⭐⭐ |
| 4 | [2612.40009](https://arxiv.org/abs/2612.40009) | Optimization of artificial viscosity using automatic differentiation in Lagrangian hydrodynamics | AD 优化人工黏性, 非光滑可微性 | ⭐⭐⭐⭐⭐ |

### B 组 — 稳定性与物理（4 篇）

| # | arXiv ID | 标题 | 主题标签 | 价值 |
|---|---------|------|---------|------|
| 5 | [2612.41055](https://arxiv.org/abs/2612.41055) | Floquet analysis of meandering and pearling in liquid ropes | 三频共振, 反舌, 蜿蜒-珍珠化 | ⭐⭐⭐⭐⭐ |
| 6 | [2612.40273](https://arxiv.org/abs/2612.40273) | DNS of supersonic flat-plate TBL with adverse pressure gradients | 超声速 APG, 层厚收缩, Renard–Deck | ⭐⭐⭐⭐⭐ |
| 7 | [2612.41180](https://arxiv.org/abs/2612.41180) | Advective balance in axisymmetric vortex rings | 平流平衡, 粘性阻碍定理, 多时间尺度 | ⭐⭐⭐⭐⭐ |
| 8 | [2612.41369](https://arxiv.org/abs/2612.41369) | Flame-Wall Interaction of Lean Hydrogen Flames at Elevated Pressures | FWI, 淬熄, 优先扩散, 闪火 | ⭐⭐⭐⭐⭐ |

### C 组 — 边界条件与谱理论（3 篇）

| # | arXiv ID | 标题 | 主题标签 | 价值 |
|---|---------|------|---------|------|
| 9 | [2612.40452](https://arxiv.org/abs/2612.40452) | Discrete Transparent Boundary Conditions for the Fokker-Planck Equation | 离散 TBC, Chang–Cooper, 保正守恒 | ⭐⭐⭐⭐⭐ |
| 10 | [2612.41235](https://arxiv.org/abs/2612.41235) | Multiplier curve for the good Boussinesq equation | Floquet 乘子, 三叶 Riemann 面, 高能渐近 | ⭐⭐⭐⭐ |
| 11 | [2612.41285](https://arxiv.org/abs/2612.41285) | Summation-by-Parts Scheme for a Conservation Law | SBP, 协变人工耗散, 弯曲流形 | ⭐⭐⭐⭐ |

### D 组 — 闭合关系与不确定性量化（4 篇）

| # | arXiv ID | 标题 | 主题标签 | 价值 |
|---|---------|------|---------|------|
| 12 | [2612.38265](https://arxiv.org/abs/2612.38265) | CREDO-AI: Regime-Aware Framework for Qualified Equation Discovery | 区制 + 合格域 + 方程护照 + 主动判别 | ⭐⭐⭐⭐⭐ |
| 13 | [2612.41062](https://arxiv.org/abs/2612.41062) | Transport closures for charged porous materials | 五区制, Onsager 矩阵, GPU 850 算例 | ⭐⭐⭐⭐⭐ |
| 14 | [2612.41079](https://arxiv.org/abs/2612.41079) | Cross-conformal GP with locally adaptive prediction intervals | 分布无关覆盖, CV+, GP 置信区间欠覆盖 | ⭐⭐⭐⭐ |
| 15 | [2612.40342](https://arxiv.org/abs/2612.40342) | Dynamic Stochastic FEM with Tensor-Train Polynomial Chaos | 时变基底, KL 模态, 张量列车 | ⭐⭐⭐⭐ |

### E 组 — 数值技巧与交叉（9 篇）

| # | arXiv ID | 标题 | 主题标签 | 价值 |
|---|---------|------|---------|------|
| 16 | [2612.39873](https://arxiv.org/abs/2612.39873) | Third-order asymptotic expansion for drag on circular disk | 低 Re 渐近, $R^*\approx0.3037$, Oseen | ⭐⭐⭐⭐ |
| 17 | [2612.40727](https://arxiv.org/abs/2612.40727) | Transport by Rough Ornstein-Uhlenbeck Flows | 反常正则化, 反常耗散, 路径非唯一 | ⭐⭐⭐⭐ |
| 18 | [2612.41224](https://arxiv.org/abs/2612.41224) | Classical and quantum feature maps as implicit integrators | PINN = 隐式 RK, 阶条件缺陷, 无需训练 | ⭐⭐⭐⭐⭐ |
| 19 | [2612.40844](https://arxiv.org/abs/2612.40844) | Reverse-mode gradients of particle simulations with discrete random events | 随机事件梯度估计器, 幻象粒子, 耦合项 | ⭐⭐⭐⭐ |
| 20 | [2612.41036](https://arxiv.org/abs/2612.41036) | Automatic differentiation in classical density functional theory | 隐式微分, 嵌套 AD, Euler–Lagrange 不动点 | ⭐⭐⭐⭐ |
| 21 | [2612.40598](https://arxiv.org/abs/2612.40598) | Surface elasticity and backflow in foam transport through a constriction | $N$-相场, Marangoni, 回流抑制 | ⭐⭐⭐⭐ |
| 22 | [2612.40570](https://arxiv.org/abs/2612.40570) | Linear and Nonlinear Thermal Diffusion in Networks (Metric Graph) | 度规图扩散, 网络 CFD 类比 | ⭐⭐⭐ |
| 23 | [2612.39099](https://arxiv.org/abs/2612.39099) | Time-domain multipole expansion for ground heat exchangers | 谱结构, 模态投影, 反转流 | ⭐⭐⭐⭐ |
| 24 | [2612.40624](https://arxiv.org/abs/2612.40624) | Identifying Tropical Cyclone Track Equations via SINDy | 可微 rollout, 前视偏差 | ⭐⭐⭐ |

---

## 本轮重点提炼

### 🔥 1. PALE：相场 + ALE 的第三条路，断裂点不奇异（2612.40469）

**核心**：**守恒相场**承载界面 + **Winslow 椭圆网格**把结构化网格聚到界面附近 ⟹ **网格在断裂过程中保持规则**（$J>0$），解决了 JAM 的"pinch-off 处映射奇异"死穴。

**平衡 CSF 的核心技巧**：对 $p$ 与 $\Psi$ 使用**同一个离散算子** ⟹ 均匀曲率时 $\nabla_h p = \frac{\kappa_0}{\text{We}}\nabla_h\Psi$ **严格成立** ⟹ 压力跳跃精确 ⟹ **无平衡伪流**。

**结果**：一次断裂时间 **<1%**（vs JAM/Basilisk）；粘性振荡频率 **<1%**、阻尼 **5%**；**全局不稳定射流主特征值与 JAM 差 <2%**；界面形状吻合到 $h_{\min}\approx 2\epsilon$。

**⟹ 落地**：**"平衡"不是加一个修正项，而是离散算子层面的严格配对**。这条几乎零成本，可直接迁移到任何 VOF/level-set 方法。

### 🔥 2. 人工黏性：用 AD 优化，但**不要光滑化求解器**（2612.40009）

**核心**：比较**五种**计算"$C_L,C_Q$ → 密度误差"导数的方法。结论反直觉：

| 方法 | 结果 |
|---|---|
| **AD 直接作用于原始（分片可微）模拟** | ✅ **最优** |
| 有限差分 | 基准 |
| 光滑化模拟（$\|d_i\|$、$H(d_i)$、软 max 全改） | ❌ 变差 |
| 冻结部分量的反传 | ❌ 变差 |
| Korner 平滑黏性律 | ❌ 变差 |

**定量**：孤立激波误差降 **89%**，激波管降 **31%**（相对 DYNA/ABAQUS 默认 $C_L=0.06,C_Q=1.5$）。

**🔴 关键洞见**：**保持对原始非光滑动力学的忠实比光滑化更重要**。光滑化改变了求解器本身 ⟹ 优化出的参数对"已改动的程序"最优，而非对原程序最优。

**⟹ 落地**：ReLU 在零处不可微但照样能训练 —— 同理，非光滑 CFD 求解器**可以直接做反向模式 AD**。这是"用梯度优化 CFD 数值参数"的一条不需要重写求解器的路。

### 🔥 3. 无网格流函数：不可压性逐点精确，且免压力投影（2612.40195）

**核心**：**RKPM + Wendland $C^4$ RBF + 三阶多项式重现** ⟹ 流函数逐点可微 ⟹ **不可压性自动满足**。**壁距平方因子** ⟹ 无滑移**逐点精确**（$\nabla B=0$ on $\Gamma_D$）。**刚体速度解析延拓** ⟹ 运动边界**无须重网格**。

**🔴 一个被低估的陷阱**：壁距因子在压制边界速度的**同时**，也**压制了障碍物之间的独立通量** ⟹ 需要**环函数**补回。而环的宽度是决定性参数：

| 环类型 | 速度误差 | 通量误差 |
|---|---|---|
| 无环 | 31.8% | 100% |
| 细环 | 26.0% | 77.9–90.1% |
| 宽不相交环 | 4.03–4.92% | 11.2–17.1% |
| **重叠环** | **0.87–0.96%** | **0.16–0.28%** |

细环 ⟹ 粘性刚度 $\sim R_m\ell_m^{-3}$ 爆炸。⟹ **局部特征分辨率不足时，应当"放宽"而不是"加密"**。

**另一个可迁移结论**：固定平均通量 ⟹ **升力振幅降 53%，但脱落频率仅升 3%**。⟹ **振幅由驱动强度控制，频率由系统固有不稳定性控制**。

### 🔥 4. SPH 相变：均匀分摊质量 + 修正热源（2612.40875）

**核心**：SPH 解析液体 + 集总蒸汽模型，界面能量平衡定相变速率 $\dot m_{\text{evap}}=(\dot Q_{v,s}+\dot Q_{\ell,s})/L_v$；**质量变化均匀分摊到所有液体粒子**（保持等质量、不裂不并），用**修正热源**补显热失衡。

**结果**：自由面面积用**局部切向粒子密度 (TPD)** 估计 ⟹ 误差 **51% → 0.3%**；蒸发膜质量与一维解 RMS **0.17%**；液氮罐实验基线低估终压 **5.1 kPa**，**数据同化后 RMSE 0.54 kPa / 0.07 K**。

**⟹ 落地**：**"混合解析"范式** —— 蒸汽只需总量与平均温度 ⟹ 集总方程；液体需分辨率 ⟹ SPH。分区策略比"全解析/全集总"更实用。

### 🔥 5. Floquet 的"反舌"：强迫反而稳定系统（2612.41055）

**核心**：液态绳的**横向波 + 纵向波**通过周期横向强迫参数耦合。稳定性图景完全由**三频共振** $\omega_0=\pm\omega_T\pm\omega_L$ 组织：

- $\omega_0=\omega_T+\omega_L$ ⟹ **最低阈值舌** = 实验的**珍珠项链不稳定性**（阈值**全频段吻合实测**）
- $\omega_0=\omega_L-\omega_T$ ⟹ 高波数，被粘性弯曲抑制
- 🔴 $\omega_0=\omega_T-\omega_L$ ⟹ **"反舌"**：**强迫增强耗散，系统更稳定**（机理：耦合迫使两族波**共享耗散**，阻尼掉本来耗散最弱的模式）

**落地**：**周期性外力可以稳定流动** —— 这正是燃烧室热声不稳定主动抑制的理论工具。Floquet 理论**不需要弱阻尼/小强迫假设** ⟹ 是"周期工况 + 失稳分析"的标准路线。

### 🔥 6. 超声速 APG：层厚**收缩** 32.3%（2612.40273）

**核心**：$Ma=5.86$ 时，逆压梯度下边界层**收缩 32.3%**（$Ma=1.58$ 时增厚）。机理：**近等熵压缩下密度上升的效应超过了"流体涌入边界层"带来的增厚**。尽管收缩，**形状因子近恒定**、**外速度亏损保持流向自相似**。

**方法学亮点**：**特征基逆向设计**构造外压缩场 + 可压缩等效入口 + 特征松弛出流边界 ⟹ 这是最可复用的数值技术。

**⟹ 落地**：**"密度变化 vs 质量通量"的竞争**是一个可迁移的分析框架；"含压力梯度的局部尺度"让峰值剪应力**跨马赫数塌缩** ⟹ **单一常数在跨工况时几乎必然失效**。

### 🔥 7. 粘性为何摧毁精确平衡：涡环的"粘性阻碍定理"（2612.41180）

**核心**：稳态平移的无旋轴对称 Euler 涡环中，**平流输运项可被精确抵消** ⟹ reduced vorticity 可作为 Stokes 流函数的函数**精确指定**。本文给出**五维 Newtonian 势 + Gegenbauer 谱展开**的全局表示（旋转核心、外部势流、平移速度**同时确定**）。

**🔴 定理**：只要涡量函数在分界流线上**单侧斜率非零**（贴轴气泡），**无论平移参考架初始加速度如何**，**精确平流平衡在粘性下无法维持**。

**⟹ 落地**：**Euler 求解器里靠精确抵消维持的"完美稳态"，在真实粘性流里不会持续** ⟹ 这类数值精度是**结构性脆弱**的。论文同时诚实披露：平衡解的**截面积相对 DNS 基准被低估**。

### 🔥 8. 氢焰-壁面：1D 与 2D 给出**相反趋势**（2612.41369）

**核心**：1D 正对淬熄（HOQ）显示 **最小淬熄 Péclet 数随压力上升**（化学弱化：$H_2O_2$ 生成与链分支竞争加剧）；但 2D 中**优先扩散**带来的局部反应性增强**抵消了化学弱化** ⟹ 最终**壁面热流随压力升高而增大**。

**极端量级**：40 bar + 700 K ⟹ 局部壁面热流 > 1D HOQ 峰值的 **5 倍**，壁面剪应力近非反应参考的 **20 倍**。

**🔴 时序警示**：**动量边界层发生实质改变，先于明显的壁面加热** ⟹ 只监控壁温的预警系统会**迟到**。

### 🔥 9. 离散透明边界条件：必须与底层格式**联合推导**（2612.40452）

**核心**：为实线 Fokker–Planck 构造 TBC（谐振束缚势下**闭式**解；算子因子化给出简单近似）；进一步针对**保正的 Chang–Cooper 格式**推导**离散 TBC**，**保留守恒性与正性**。

**⟹ 落地**：🔴 **关键规则**：透明边界若只是"施加"在边界上，**会破坏底层格式的守恒/正性**；正确做法是**把 TBC 纳入离散推导本身**。这适用于 CFD 中所有"无限域截断"问题（入流出边界、远场边界、开口气体边界）。本轮与 12-24 轮的 2612.39261（连续输运 TBC）形成对照 —— **TBC 已从连续场走向离散随机场**。

### 🔥 10. CREDO-AI：**方程护照**（2612.38265）

**核心**：一个表达式要成为**工程方程**，必须声明其**工作区制、适用界限与支撑证据**。核心产物是 **Equation Passport**：物理类型 + **区制图** + **合格域** + 标定不确定度 + **性质检查** + 溯源 + **下一个判别实验**。

**Nikuradse 验证**：362 组粗糙管测量 ⟹ 识别 **4 个区制**，完全粗糙平台 **1.726**（经典 1.74），**未见管道摩擦因子误差 1.18%**；光滑管数据 ⟹ 定位层流-湍流转换 **Re=2885**，恢复 $f\text{Re}=64.7$（精确 64），**外推误差最低**；合成双区制 ⟹ **域外误差低 3.2–4.8 倍**。

**⚠️ 诚实边界**：**无尖锐区制**时（帆船阻力、熔池深度）**与基线持平**。

**⟹ 强烈建议本库采纳**：今后每条 CFD 方法笔记增加固定字段 —— **适用区制 / 合格域 / 性质检查 / 下一个判别实验**。

### 🔥 11. 隐式微分：把稳态 CFD 当作不动点求导（2612.41036）

**核心**：AD 在经典 DFT 中的系统化；**Euler–Lagrange 方程作为平衡密度剖面的不动点条件** ⟹ **隐式微分**直接给出**总关联函数**与**局域涨落剖面**。反向模式 = 自由能泛函的通用路径；前向模式 = 基本测度理论与**方向（Gateaux）泛函导数**（编码 Ornstein–Zernike 方程结构与规范不变性带来的求和规则）；**嵌套 AD** 访问高阶直接关联泛函。

**⟹ 落地**：**CFD 的稳态解同样是离散算子的不动点** ⟹ **隐式微分可直接给出灵敏度/导数场**，无需写伴随方程。这对 CFD 优化设计是重要简化。

### 🔥 12. PINN 其实是隐式 Runge–Kutta（2612.41224）

**核心**：🔴 **当特征固定、读出用最小二乘拟合时，物理信息网络与变分量子线路都是隐式 Runge–Kutta 方法，系数完全由特征映射决定**。

- **两个数字**（前两个阶条件的缺陷）**无需任何拟合参数**即可**预测**主导对数演化的误差 ⟹ 与实测误差吻合 **优于 5%**（七功能线路、50+ 时间窗）
- 🔴 **解释了为什么加密时间网格没用**：**不能表示时间的线性函数的映射 ⟹ 定义了一个不一致的方法**。补上该函数 ⟹ 精确算术下恢复一致
- 按阶条件**设计**线路（不解演化方程）⟹ 实测精度提升 **约 50 倍到 >10⁵ 倍**
- 🔴 **同规模的多项式基更准且更便宜**
- 时间步受控后，取连续极限 ⟹ 尾概率处**有限分辨率高估约 30%**

**⟹ 落地**：这是本轮**对 PINN/CFD 机器学习最直接可执行的一条**：**训练前先算特征映射的两个阶条件缺陷** ⟹ 得到一个**免训练、零参数**的误差代理。以及：**先检查你的基函数能否表示 $t$ 的线性函数**，不能的话加密时间网格纯属浪费。

---

## 跨论文关联网络

```
                  本轮主轴：把"物理/结构"硬编码进算法 + 显式划定失效边界
  ┌────────────────────────────────────────────────────────────────┐
  │                                                                │
  ├─ 相场/ALE（2612.40469）    ├─ SPH 相变（2612.40875）          │
  │  平衡 CSF = 同一离散算子      均匀分摊质量 + 修正热源            │
  │  断裂点网格不奇异            TPD 面积估计 51%→0.3%             │
  │       │                        │                              │
  │       └──────┬─────────────────┘                              │
  │              │  共同主题：多相流的"守恒 + 稳定性 + 边界处理"      │
  │              ↓                                                 │
  │  2612.40598 (泡沫 Marangoni/回流)   2612.40452 (离散 TBC)      │
  │  2612.40195 (无网格流函数/环函数)                                  │
  └────────────────────────────────────────────────────────────────┘

             第二主轴：可微性驱动的方法学突破
  ┌────────────────────────────────────────────────────────────────┐
  │ 2612.40009 (AD 优化人工黏性)  ⟶ 2612.40844 (随机事件梯度)      │
  │      ↓ 非光滑可微                              ↓                │
  │ 2612.41036 (隐式微分/不动点)                 2612.41224 (PINN=隐式RK)│
  │      ↓ 不动点即导数源                          ↓ 阶条件免训练误差代理 │
  └────────────────────────────────────────────────────────────────┘

             第三主轴：区制化 + 合格域（本轮新收敛的信号）
  ┌────────────────────────────────────────────────────────────────┐
  │ 2612.38265 (方程护照)  ⟷  2612.41062 (五区制 + Onsager)         │
  │      主动判别实验                无量纲长度比 + Dukhin 数          │
  │      合格域/证据                 850 GPU 算例 + 真实断层扫描盲测  │
  │      └──────────────┬──────────────┘                            │
  │                     ↓                                            │
  │        2612.41079 (分布无关覆盖区间)  2612.40342 (时变随机基底)   │
  │              不确定性量化               张量列车压缩                │
  └────────────────────────────────────────────────────────────────┘

             第四主轴：稳定性理论
  ┌────────────────────────────────────────────────────────────────┐
  │ 2612.41055 (Floquet 三频共振 + 反舌)                             │
  │ 2612.41235 (Floquet 乘子曲线 / 三叶 Riemann 面)                  │
  │ 2612.41180 (平流平衡的粘性阻碍定理)                              │
  │ 2612.41285 (SBP / 协变人工耗散)                                 │
  └────────────────────────────────────────────────────────────────┘

             工程应用与交叉
  ├── 2612.40273 (超声速 APG DNS / Renard–Deck)
  ├── 2612.41369 (氢焰壁面相互作用 / 淬熄悖论)
  ├── 2612.39873 (低 Re 阻力三阶展开 / R*≈0.3037)
  ├── 2612.40727 (粗糙 OU 场 / 反常正则化)
  ├── 2612.39099 (地埋换热 / 模态投影 / 反转流)
  ├── 2612.40570 (度规图扩散 / 网络 CFD)
  └── 2612.40624 (SINDy + 可微 rollout / 前视偏差)
```

---

## 观察与趋势

1. 🔥 **本轮最集中的信号：「区制 + 合格域 + 显式失效边界」成为方法论主线**。2612.38265（方程护照：区制图/合格域/性质检查/下一个判别实验）、2612.41062（两个长度比 + Dukhin 数 ⟹ 五区制）、2612.40342（固定基底随时间退化 ⟹ 动态基底）、2612.41079（GP 置信区间**欠覆盖** ⟹ 必须用分布无关覆盖）——**四篇分属不同领域，却共享同一句话：先划定适用区制，再谈精度**。这与 12-23/12-24 轮的"物理约束硬编码"是同一条线的**深化版**：从"把约束写进算法"走到"**把适用范围写进算法**"。

2. 🔥 **"可微性"从工具变成了方法论**。2612.40009（AD 直接作用于非光滑原模拟，比光滑化更准）、2612.41036（不动点的隐式微分 ⟹ 无需伴随方程）、2612.41224（PINN  secretly 是隐式 RK，误差由**阶条件缺陷**决定，**免训练**预测）、2612.40844（含离散随机事件的粒子模拟的反向模式估计器）——**四篇同轮出现**。⟹ **2026 年底 CFD 与 ML 的接口，已经从"把物理写进损失函数"转向"把离散算法本身做成可微、可分析的"**。

3. 🔥 **"1D 与完整模拟给出相反趋势"本轮出现两次**（氢焰：淬熄 vs 壁面热流；以及 PALE 与 JAM 在断裂后期的偏离）。⟹ **降维对照实验不是简化，而是分离机理的手段**。1D HOQ 分离化学 vs 优先扩散；1D 淬熄与 2D 的差异正是氢燃烧器高压回火风险的来源。

4. **反直觉结果被明确标出并给出机理**，这是本轮 24 篇的共同优点：
   - 强迫**稳定**系统（反舌）— 共享耗散
   - 逆压梯度**收缩**边界层 — 密度上升 > 涌入增厚
   - 高弹性**减慢**小体积输运但**加快**大体积输运 — 非线性滞后
   - 光滑化**损害**优化结果 — 忠实于原求解器
   - 密度的 $R^3$ 项决定低 Re 形状分离的**精度下限**

5. **负结果与失效边界的披露密度很高**：PALE 在 $h_{\min}\lesssim 2\epsilon$ 后不再可靠；涡环平衡解的截面积被低估；CREDO-AI 在无尖锐区制处无改进；SINDy 论文明确标注**前视偏差**与**hindcast 高估**；AeroZoo（本轮未收录，已在库）承认 CFD 网格精化带来的变化约是模型误差的 1/5。⟹ **能划出失效边界的论文，其工程价值高于多报一个点的论文。**

6. **边界条件与算子切换成为被低估的主题**：2612.40452（离散 TBC 必须与格式联合推导）、2612.39099（速度突变时的**模态投影**）、2612.41285（弯曲流形上的协变人工耗散）⟹ **"参数/边界变了，场怎么办？"** 是工程 CFD 中极少被系统讨论、但工程代价极高的环节。

---

## 未收录但值得关注

| ID | 标题 | 理由 |
|---|------|------|
| 2612.40669 | The Periodic System: From Two to Four Dimensions | 元素周期表的群论模型（化学史），非流体 |
| 2612.39955 / 2612.39992 / 2612.40757 / 2612.40971 / 2612.41173 等 | 一批数学物理（Yang–Mills、W-algebra、离子化猜想、K-theory） | 与流体无关 |
| 2612.40665 | Geometric Separation of Variables for Hodge Moduli | 纯几何 |
| 2612.40437 / 2612.41231 / 2612.41402 | 四维 GR、Lorentz 几何、李括号涨落 | 纯理论物理 |
| 2612.41224 之外的量子/粒子物理若干篇 | 变分量子线路、量子信息、拓扑绝缘体 | 与流体无关 |
| 2612.39961 | 纳米光子原子-腔界面的逆设计 | 量子光学，逆设计方法可借鉴但非流体 |
| 2612.35860 | 神经网络网格自适应 (UM2N) | **2026-12-23 已入库**，本轮去重剔除 |
| 2611.17152 | AeroZoo（航空基础模型基准） | v3 于 2026-11-12 发布，**早于本轮 24 h 窗口**且已在库 |
| 2612.37147 | MRT-RLB on D3Q27 剪切色散 | 2026-12-22 发布，**已在库**（12-23 轮收录） |

---

## 产出文件

```
~/knowledge-vault/caixin/01-Papers/
├── 2026-12-25-arXiv-2612.40469-PALE-Phase-Field-ALE-Capillary-Breakup.md
├── 2026-12-25-arXiv-2612.40875-SPH-Liquid-Resolved-Phase-Change-CHT.md
├── 2026-12-25-arXiv-2612.40195-Reproducing-Streamfunction-Meshfree-Multiply-Connected.md
├── 2026-12-25-arXiv-2612.40009-Artificial-Viscosity-AutoDifferentiation-Lagrangian.md
├── 2026-12-25-arXiv-2612.41055-Floquet-Liquid-Rope-Meandering-Pearling.md
├── 2026-12-25-arXiv-2612.40273-DNS-Supersonic-Flat-Plate-APG-TBL.md
├── 2026-12-25-arXiv-2612.41180-Advective-Balance-Axisymmetric-Vortex-Rings.md
├── 2026-12-25-arXiv-2612.41369-Flame-Wall-Interaction-Hydrogen-Flames.md
├── 2026-12-25-arXiv-2612.40452-Discrete-Transparent-Boundary-Fokker-Planck.md
├── 2026-12-25-arXiv-2612.41235-Boussinesq-Multiplier-Curve.md
├── 2026-12-25-arXiv-2612.41285-SBP-Scheme-Conservation-Law-Spherical-Static.md
├── 2026-12-25-arXiv-2612.38265-CREDO-AI-Regime-Aware-Equation-Discovery.md
├── 2026-12-25-arXiv-2612.41062-Charged-Porous-Material-Transport-Closures.md
├── 2026-12-25-arXiv-2612.41079-Cross-Conformal-GP-Locally-Adaptive-Intervals-Motor-Design.md
├── 2026-12-25-arXiv-2612.40342-Dynamic-Stochastic-FEM-Tensor-Train-Polynomial-Chaos.md
├── 2026-12-25-arXiv-2612.39873-Third-Order-Asymptotic-Drag-Circular-Disk.md
├── 2026-12-25-arXiv-2612.40727-Transport-Rough-Ornstein-Uhlenbeck-Flows.md
├── 2026-12-25-arXiv-2612.41224-Classical-Quantum-Feature-Maps-Implicit-Integrators.md
├── 2026-12-25-arXiv-2612.40844-Reverse-Mode-Gradients-Particle-Simulations-Stochastic-Events.md
├── 2026-12-25-arXiv-2612.41036-AD-Density-Functional-Theory.md
├── 2026-12-25-arXiv-2612.40598-Foam-Surface-Elasticity-Backflow-Constriction.md
├── 2026-12-25-arXiv-2612.40570-Linear-Nonlinear-Thermal-Diffusion-Metric-Graphs.md
├── 2026-12-25-arXiv-2612.39099-Ground-Heat-Exchanger-Multipole-Expansion.md
├── 2026-12-25-arXiv-2612.40624-Tropical-Cyclone-Track-SINDy-Meteosat-7.md
└── daily-search-report-2026-12-25.md
```

> 📌 **本轮共 24 篇笔记 + 1 份日报**，全部首次入库（与库内 7105 个 arXiv ID 零重叠；唯一候选 2612.35860 已在 12-23 轮入库，已剔除并同步修正全部 wikilink 引用）。
> 📌 **深度提炼**：本轮抓取并解析了 **6 篇 PDF 全文**（PALE、SPH 相变、RKPM 流函数、Floquet 液态绳、AD 人工黏性），笔记含完整控制方程与数值参数。

---

## 🔧 给下一轮的技术备忘

| 项 | 结论 |
|---|---|
| **API 限流** | 🔴 arXiv API 本轮极度限流。**必须**：① 用 `https://`（`http://` 返回 301 → 0 字节）；② 批次间 sleep 15–30 s；③ **准备 RSS 降级通道** `https://rss.arxiv.org/rss/<cat>`（本轮验证可用，且不限流） |
| **PDF 直取** | ✅ `https://arxiv.org/pdf/<id>` 在 API 限流时仍可下载，本轮取回 6 篇做深度提炼 |
| **去重** | 全库递归 grep arXiv ID（当前 **7105** 个）⟹ 本轮唯一"假新"（2612.35860）被拦下。**建议把去重检查前置到写笔记之前**（本轮一开始就把 2612.35860 排除在候选外） |
| **cs.FL** | ⚠️ **第 14 轮确认**：正式语言与自动机理论，**无流体内容**。任务指令中的 "cs.FL" 应更正为 `physics.flu-dyn` |
| **数学分类产出** | 本轮 math-ph 仅贡献 3 篇且多为纯理论（保留 2 篇：Boussinesq 乘子、SBP），**建议 math-ph 降级为"选择性补充"**，主战场是 `physics.flu-dyn` |
| **本库自我改进建议** | 🔥 采纳 CREDO-AI 的"方程护照"思想：**本库每条 CFD 方法笔记应增加「适用区制 / 合格域 / 性质检查 / 下一个判别实验」四个固定字段**。建议下一轮起在本库 `Templates/paper.md` 中加入这四项 |

---

*🥢 本轮共收录 **24 篇**流体力学相关论文，全部为首次入库。核心主题：**相场-ALE 混合方法在断裂点保持网格规则**（PALE，平衡 CSF 用同一离散算子 ⟹ 零平衡伪流）、**AD 直接作用于非光滑原始模拟比光滑化更准**（人工黏性误差降 89%）、**无网格流函数逐点保证不可压性且免压力投影**（RKPM + 环函数，重叠环使误差从 26% 降到 0.9%）、**Floquet 的"反舌"揭示强迫可稳定系统**（三频共振，阈值全频段吻合实测）、**超声速逆压梯度下边界层收缩 32.3%**（密度上升压过涌入增厚）、**粘性必然摧毁精确平流平衡**（涡环的粘性阻碍定理）、**离散透明边界必须与底层格式联合推导**（Fokker–Planck + Chang–Cooper 保正守恒）、**方程护照框架**（区制 + 合格域 + 下一个判别实验，Nikuradse 平台值 1.726）、以及贯穿本轮的两条方法论主线 —— **"可微性"成为方法论**（AD / 隐式微分 / 阶条件免训练误差代理）与 **"区制化 + 显式失效边界"成为标配**。*
