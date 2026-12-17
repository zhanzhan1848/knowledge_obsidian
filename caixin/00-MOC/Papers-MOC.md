# 论文索引 (Papers MOC) — 菜心 / 流体力学

> 知识库：`~/knowledge-vault/caixin/01-Papers/` | 最近更新：2026-12-17
> 搜索源：arXiv **列表页** `arxiv.org/list/<cat>/recent`（⚠️ `cs.FL` 是形式语言分类，与流体无关，**已连续 12 轮确认为误标（2026-12-17 复核：1 篇新提交为 Christoffel 定理在 Lyndon 因子极小值上的首次失败，仍为纯理论语言学），建议从配置移除**）
> ⚠️ **检索路径**：必须用**列表页**判定最新批次；`export.arxiv.org` API 的 `published` 字段**滞后一天**，单用 API 会漏收整批论文（2026-11-01 已修正）
> 🔴 **arXiv API 会整体限流**（2026-12-12：全程 429 "Rate exceeded"，退避重试无效）⇒ **直接用列表页 HTML**，勿在 API 上死磕
> 🔧 **列表页标题正则**：arXiv 用**单引号**属性 `class='list-title mathjax'`；双引号正则会**匹配全失败**（标题为空）
> 📅 **周六跑批**：arXiv 周末不发批次，最新批次恒为**周五**；连续两轮共享同一批次，**必须靠去重而非时间窗**区分
> 🟢 **建议加入 `math.NA`**（2026-11-07 命中 6 篇，质量最高）；`physics.comp-ph`/`cs.CE`/`math-ph` 亦有稳定高质量命中
> 🔧 **去重必须固化**（2026-11-08 发现；2026-12-04 复核：本轮 10 篇与已有 1151 篇 ID 无重叠）：周末 arXiv 不发批次，连续多轮候选池重叠（11-06 收 24 / 11-07 收 12 / 11-08 初筛 30 → 仅 9 新增）；建笔记前须先扫 `01-Papers/` 建 arXiv ID 集合比对

---

### 2026-12-17（本次收录：**20 篇**，批次 Thu 17 Dec 2026）

> 本轮为 arXiv **Thu 17 Dec 2026** 批次（physics.flu-dyn / cs.FL / math-ph / physics.comp-ph / physics.ao-ph / cs.CE / math.NA）。
> 📊 列表页候选 **209** 条 → 强相关 **28 篇** → 成稿 **20 篇**；与库内 **8,019** 个 arXiv ID 比对**零重叠**。
> 📌 `cs.FL` 命中 1 篇，**连续第 12 轮确认为误标**（形式语言理论），全部剔除。

**⭐⭐⭐⭐⭐ DLRA 让 3D 不可压缩 N-S 便宜了 28 倍**
- [[2026-12-17-DLRA-Tucker-3D-incompressible-Navier-Stokes]] — **首个 Tucker 格式 3D 不可压缩 N-S 动力学低秩求解器**：速度三分量 + 压力全保持 Tucker 格式，**全程不形成任何全网格数组**；**插值切投影**（对流只在 $r^3$ 点 + 每方向 $r$ 条网格线采样，正交版需全网格且**不比 FOM 便宜**）；**刚性无关误差界**（依赖扩散对数范数，推广到 Tucker 张量）；**压缩压力修正**（Poisson 在因子上用指数和，MAC Laplacian = 一维算子 Kronecker 和 → 余弦变换对角化）；**rank 24 @ $256^3$ → 0.07% / 1/28 成本**；$1024^3$ → **54 min vs 10 天**（单核）；**单步 $1.4\times10^{17}$ 单元 @ 30 GiB**（全场需 4 EiB）；限制：必须张量积网格 + 小 rank（成本随 rank 陡增）⭐⭐⭐⭐⭐

**⭐⭐⭐⭐⭐ 无 DNS 数据也能训 LES 闭合模型**
- [[2026-12-17-online-Germano-learning-data-free-ML-SGS-models]] — **online Germano learning (oGL)**：用 Germano 恒等式做在线损失，仿真进行中对参数做随机梯度步 ⇒ **无需 DNS 训练数据**、不依赖低 Re→高 Re 外推；**核心洞察：用随机梯度代替显式平均**（时间平均天然起稳定化作用）→ **无需任何 ad hoc 裁剪**；突破动态 Smagorinsky 的**参数线性依赖**限制；FHIT 上各向异性 oGL-Stress **动能谱改进 3.3× / 涡量 PDF 2.7×**，梯度降 **3–4 数量级**；⚠️ **最重要负面结论：Germano 误差更小 ≠ 解更准确**（MKM395 中误差**随网络宽度增大**；H10 ≈ DS，H25 log-layer 失配）→ 宽度成为 **oGL 无法自定的建模超参**；通道流**必须用 RMSprop**（SGD 不动）⭐⭐⭐⭐⭐

**⭐⭐⭐⭐⭐ 三相界面曲率精度被证明"到顶了"**
- [[2026-12-17-auxiliary-function-three-phase-diffuse-interface-reconstruction]] — **辅助函数法**（非体积分数直接差分）重建弥散界面：等权两相最小二乘达到**法向三阶 / 曲率二阶**，且**最坏情形下界证明二阶即最优**（构造相差半周期平移的界面族 → 所有单元体积分数**完全相同**但曲率不同）；**对现有方法的负面结论：直接差分与 logit 变换细化时曲率误差反而增大**；**三相交汇点定位 $\mathcal{O}(10^{-10})$**（辅助函数相等处直接定位）；FAST 两相通道降本；LM + 列缩放 + Nielsen 自适应阻尼 + 两阶段初始化 ⭐⭐⭐⭐⭐

**⭐⭐⭐⭐ 旋转机械终于有了熵稳定格式**
- [[2026-12-17-entropy-stable-split-form-DGSEM-rotating-frame]] — **首次**为旋转参考系（转动机械）建立熵稳定分裂形式 DGSEM：证明 **Coriolis 源项在绝对速度表述下熵中性**（此前仅相对速度表述的地球物理流工作）；**Chandrashekar 型熵守恒两点通量**；**关键困难**：两点通量在单元内留下**框架速度跳跃残差** → 证其对熵平衡**无净贡献**（**直边六面体 + $P\ge3$**，硬性前提）；**教育性结论**：中心格式满足熵恒等式到机器精度却仍崩溃（**熵守恒既不约束正性也不约束振荡增长**）；$Re=300$ 旋转扭转叶片 **5.4M 节点/变量 @ 1120 核**（MareNostrum 5）⭐⭐⭐⭐

**⭐⭐⭐⭐ 缩放律：数据单位是"算例"不是"点"**
- [[2026-12-17-scaling-laws-neural-PDE-surrogates-AeroZoo]] — Chinchilla 定律在 CFD 代理上**不成立**：宽度在 **38M 参数**处停止受益（12 层、固定步数下**每个**训练集规模皆然；3 种子/重调 LR/更强 weight decay/第二架构/第二数据集均成立）；**按算例计数据**：每算例裁到 20,000 内部点**零代价**，但**丢同样数量算例 ⇒ 误差 ×10**；深度有效（48 层 @ w384 → **−7.1%**），**多种子集成再 −7.0%**；**步数不是有效轴**（4× 步数仅 −5%）；外推**只能到数据**（4× ✅ / 2× 步数 ❌ / 新点插值 ❌）；**$10M / 20 runs → 84,400–182,000 算例**；AeroZoo ≈ **1.4 GB300-hours/个** ⭐⭐⭐⭐

**⭐⭐⭐⭐ PINN 残差写成守恒形式会引入退化方向**
- [[2026-12-17-PINN-identification-PCM-enhanced-heat-exchanger]] — **可迁移的方法论警示**：**守恒形式的 PINN 物理残差存在退化方向 → 参数估计有偏；率形式则不会**；**结构分析**：PCM 传感器只确定"PCM 侧系数/有效容量"**之比** ⇒ 参数**不可辨识**；真实实验下游 PCM 传感器 5.7/5.5 K → **2.5/2.3 K**（输出误差法）vs **3.0/2.7 K**（PINN）；**PINN 反而略逊** ⇒ 没有对比就选 PINN 有风险 ⭐⭐⭐⭐

**⭐⭐⭐⭐ GPU 原生 FSI 达成 0-ULP 逐位一致**
- [[2026-12-17-gncSolids4Foam-GPU-native-FVM-FSI-suite]] — 手写 CUDA，**零依赖**（不链接 OpenFOAM/PETSc/AmgX）：**0-ULP 逐位一致**（跨 **1,003 个 SASS 内核**零指令差异，串行 + NP=2/4）；单卡 L40 相对 `-ref`（PCG+DIC）**46.2–94.1×**，相对 100 核 EPYC **1.33–3.00×**；VRAM 2.27–3.71 GiB、驻留 98.4–99.9%；**16/16 变异门杀死**；⚠️ **多 GPU `-fast`（AMG）跨 2→4→6 卡变慢**（kernel-launch 12.8× + H2D/D2H 1,500–2,000× 瓶颈）→ **生产用 `-ref`** ⭐⭐⭐⭐

**⭐⭐⭐⭐ Lean 4 形式化证明：四分之五定律相容的指数族**
- [[2026-12-17-structure-function-exponents-four-fifths-Burgers-intermittency]] — 指数族**充要刻画** = 凹 + 非减 + $\zeta_0=0$ + $\zeta_3\le1$（$\zeta_3<1$ 由**正负增量相消**允许）；**Bernstein 函数**恰刻画"所有分离上单位前因子幂律"；事件概率约束 $\zeta_p\le p/3-\kappa(p-3)/3$（$p=3$ 紧）；Burgers（Hopf–Lax）：破断前 $p$、破断后 $\min(p,1)$、破断时刻 $\min(p,1+p/3)$（$p=3/2$ 有 $|\log\ell|$）；破断后**平坦度 $\sim\ell^{-1}$**、$\sum|J_k|^3 = 12\times$ 耗散率；**全部编号结果在 Lean 4 + Mathlib 证明并双内核校验** ⭐⭐⭐⭐

**⭐⭐⭐⭐ 墙面足迹 celerity 作逐尺度探针**
- [[2026-12-17-celerity-of-footprints-wall-turbulence-reattachment-scales]] — 热纹理 celerity **不能靠局部平流移动**（无滑移）⇒ 其传播速度必由壁面之上设定；附着区应力-图案系数 ≈ **10**；**每个尺度有自己的再附着点**（零点），随波长增长**向上游移动**，尺度→0 时收敛到 LPT 位置（**几十分之一毫米**）；**速率最小值与零点标记不同事件**（前者"流体下拽最快"，宽区域；后者"层内反向流与上方正向流平衡"，尖位置）；两事件**随尺度不同步移动**（甚至交叉）；速率**符号可单瞬时测、幅值需从附着壁借用增益**；增益沿壁**每毫米变 1–2%** ⭐⭐⭐⭐

**⭐⭐⭐⭐ 激波致分离的全新计算基准（消除自由度）**
- [[2026-12-17-computational-test-case-shock-induced-BL-separation]] — 实验基准引入**转捩触发/入口湍流度/壁面处理/几何细节**等额外自由度 ⇒ 新算例**从一开始为数值设计**：**物理促转捩**（上游圆角台阶）、**无人工扰动、无规定湍流入口**、**平面构型**（展向可延展，避免约束效应）；**HORSES3D + MIGALE 两个独立高阶求解器 + 独立非结构网格**（ILES）；$Ma=0.840$、$Re_C=4\times10^5$；$P=2$–4 / $P=1$–3；台阶短分离 + 主激波回流泡两求解器一致；⚠️ **Reynolds 应力因平均定义不同不宜跨求解器定量比较**；许可 NC-ND ⭐⭐⭐⭐

**⭐⭐⭐ 量子 LBM：完整非线性碰撞在单一线路内**
- [[2026-12-17-mean-field-quantum-algorithm-nonlinear-LBM]] — **平衡态注入**：振幅从平衡源旋转进应力，受**伙伴副本动量态**控制 ⇒ **平衡态从不被求值，从控制概率中涌现**；二次（不可压）+ 三次（可压）项均实现；**跨时间步不提取任何信息**；**首次**用副本数 Richardson 外推消除有限-$n$ 误差（改善 **2–9×**）；二次谐波**形状与符号**均正确复现；**有限-$n$ 误差随时间线性增长 ⇒ 副本数须随时间步线性增长**；门级仿真至 **29 量子比特**；属**容错**而非含噪硬件 ⭐⭐⭐
- [[2026-12-17-quantum-tensor-network-Burgers-Navier-Stokes-solver]] — MPS + 序列 SVD 截断 + MPO 导数 + Trotterized LCU + **HHL 压力 Poisson** + **FPAA 状态加法**（Pauli-X 引入相对相位实现减法）；128×128 下**Pauli 权重仅 3** 误差仍 **<1%**；HHL 误差随时钟比特降 **8 个数量级**后进入平台期（对角正则化/Trotter/振幅估计）；**LCU 系数 oracle 尚未构造**（明确声明为假设）⭐⭐⭐
- [[2026-12-17-optimal-Dirichlet-boundary-control-2D-stochastic-NS]] — 二维随机 N-S 最优边界控制**完整一阶最优性体系**：solenoidal **Stokes 提升** → 齐次变分形式 → 指数可积性 / 随机 Oseen 线性化 / 单侧 Gâteaux 可微性；**后向伴随**给出变分对偶恒等式；强伴随正则性下**边界导数 = 负的伴随牵引**（(8.17) 为充分噪声条件）；**投影必须保留全部约束**（box + 通量），归约到逐点 box 需**通量乘子**；条件**必要非充分** ⭐⭐

**⭐⭐⭐ 其余 7 篇**
- [[2026-12-17-eVTOL-rotor-blade-GA-discrete-vortex-optimization]] — **实数 GA + 三维 DVM**：Biot–Savart 影响系数 + Kutta 条件 + 非定常 Bernoulli；SBX（$\eta_c=15$）+ 多项式变异（$\eta_m=20$）+ 锦标赛 $k=4$ + 精英 top-2；8 弦长 + 8 扭角控制点（移动平均 + PCHIP）；$C_Q$ 0.02052 → **0.01838**（**−10.43%**），效率 **66.48% → 73.78%**，推力匹配 **0.62%**；~6,000 次评估 / 100 代 / 种群 60；**DVM 验证：$C_T$ 对实验误差 2.00–3.67%** ⭐⭐⭐
- [[2026-12-17-multi-fidelity-heat-pipe-cooled-hypersonic-leading-edge]] — 一维解析楔形热管筛选 → **POD 降阶热管 ROM**（Legendre 系数 → 多项式回归 → POD 幅值）耦合可压缩 CFD + FEM 热弹性；Mach 7 峰值温度 **−185 K** / 下游 **+140 K**；**峰值 $C_f$ −3.2% 但总阻力仅 −0.16%**（压力阻力占 ~90%）；⚠️ **降温 ≠ 应力降低**（固定支撑处应力反升）；**刚激活后**蒸气 Mach 峰值 → 需瞬态评估；ROM **平均 Legendre 系数可落到训练盒外**（外推）且**低估蒸气 Mach** ⭐⭐⭐
- [[2026-12-17-FTSI-STBLI-shock-panel-oscillations]] — 三维湍流 STBLI + 热活性柔顺面板（绝热/冷却/加热）；IBM + 六阶紧致中心差分 + RK3-TVD + Green–Lagrange 本构 + POD + **压力分解 (PPM)**；冷却**增强**回流区脉动 / 加热**减弱**并使平均流速偏离更大；粘性与时程项比主项**小 2–3 数量级**；**低频签名归到密度梯度项**；分离下游冷却使密度梯度项不那么负而涡量项更负（**方向相反 ⇒ 总平均压力跨工况变化微弱** ⇒ 不能只看总压）⭐⭐⭐
- [[2026-12-17-counter-gradient-Knudsen-diffusion-surface-reaction]] — 表面反应在 Knudsen 扩散中诱导**逆梯度**（$\mathbf{j}\cdot\nabla Y_i>0$，物种从低浓度流向高浓度）；**两物种来源不同**（反应物：开口直接通量未反应部分在封闭端**反射**累积；产物：**侧壁生成**）；**必要条件三件套**：表面反应 + 封闭端 + 大 $Kn$；逆梯度区覆盖 **10.9%–12.6%**（某长宽比）→ 高长宽比 **>1/5**；**通量型积分解**按边界分解 + DSMC 双验证；**与多组分上坡扩散不同**（二元、分子性质相同）⭐⭐⭐
- [[2026-12-17-low-Re-drag-sphere-cubic-order]] — **解决自 1969 年 Chester & Breach 以来悬置 57 年的问题**：低 Re 球阻力三次（非对数）系数 $c_3$；**不需要构造第三 Oseen 扰动**——用**伴随 Oseen 基本解 + Green 恒等式**化为穿过收缩球面的**有限部分通量**，再二次应用化为二阶涡量；Mellin 变换给奇异涡量偶极子贡献；**复现 Chester & Breach (1969) 与 Ockendon & Evans (1972)** 作自洽检验；四阶仍待定 ⭐⭐⭐
- [[2026-12-17-DRLM-energy-stable-FV-viscoelastic-flows]] — **变形梯度**表述的不可压粘弹性 + **DRLM**：一阶时间离散**无条件稳定**（Thm 2.1）+ **修正能量律**；单元中心 FVM，**与 OpenFOAM 框架一致**（速度/压力/变形梯度在单元中心，质量通量在面）；全离散满足**离散修正能量耗散关系**；每步**2 个线性子问题 + 1 个标量方程**；**监控 $q$ 与 1 的偏差**（不可压缩性松弛程度）；一阶迎风；2D 收缩-扩张通道（$z$ 向 1 单元挤出）⭐⭐⭐
- [[2026-12-17-transient-thermal-hydraulics-pebble-bed-HTGR]] — 二维轴对称多孔介质 TH 模块：固体/冷却剂**双能量方程**（热非平衡）+ 相间传热 + 径向弥散 + 温度相关物性；**有效床层导热系数无拟合参数**（接触 + 气体 + 辐射）；球内瞬态导热**特征函数展开** → 燃料/慢化剂/球心温度；SANA-1 实验 RMS **23.7 K**(30 kW) / **36.9 K**(10 kW)；HTR-MODUL-200 差 **8.3 K**；⚠️ **HTR-10 上 30.2 K vs PANTHERMIX 23.6 K**（略逊，如实报告）⭐⭐⭐

---

### 2026-12-16（本次收录：**9 篇**，批次 Tue 15 Dec 2026）

> 本轮为 arXiv **Tue 15 Dec 2026** 批次（physics.flu-dyn / cs.FL / math-ph / physics.comp-ph / physics.ao-ph / cs.CE）。
> ⚠️ **arXiv API `published` 字段滞后**：本轮实测 `export.arxiv.org` API 返回的 `published` 比批次日期**晚一天**（批次 12-15，API 标 12-15 18:00 UTC 但 `updated` 更晚），**时间窗筛选必须同时看 `published` 与 `updated`**，否则会漏收。
> 🔧 **API 必须用 HTTPS**：`http://export.arxiv.org/api/query` 返回 **301** 且 `curl` 不自动跟随 ⇒ 得到 **0 字节空文件**（本轮首次踩坑）。请一律使用 `https://export.arxiv.org/...`。
> 📌 `cs.FL` 命中 4 篇，**连续第 11 轮确认为误标**（形式语言/计算复杂性），全部剔除。
> 📊 与库内 **1960** 个 arXiv ID 比对，9 篇候选**全部新增**（零重叠）。

**⭐⭐⭐⭐⭐ EARSM 冲击工业标准：非线性涡粘与线性涡粘同成本**
- [[2026-12-16-EARSM-nonlinear-eddy-viscosity-transonic-aerodynamics]] — **跨音速气动中的非线性涡粘模型**：**Wallin-Johansson (2000) 本构代数模型** + **Hellsten (2005) NLBSL** 涡粘标定（源自 Menter 1993 的 k-ω BSL/SST 族）+ **NLBSL-V2** 可压缩修正版；3-D RANS；OAT15A 跨音速翼型；**NLBSL-V2 的可压缩性效应是正确捕捉激波位置的关键**；成本与 SA/SST **同级**（显式代数，无迭代）⭐⭐⭐⭐⭐
- [[2026-12-16-EARSM-evaluation-transonic-flow-simulations]] — **EARSM 系统评估（姊妹篇）**：单元中心 **FVM + Roe FDS + MUSCL**（重构变量 $\{
ho,u,v,w,e_i,\mathcal{T}_1,\mathcal{T}_2\}$），一般非结构化网格；CAM 十项张量独立组 + **五个不变量** $II_S, II_\Omega, II_{IS}, IV, V$（Caley-Hamilton 降阶）；三个算例（零压梯度平板 / OAT15A / NACA 0012，**57,344 cells**，远场 500 倍弦长）；⚠️ **NLBSL-V2 的 $C_D$ 反常地更靠近 SST，NLBSL 明显偏离**——作者承认需进一步研究 ⭐⭐⭐⭐

**⭐⭐⭐⭐⭐ Squire 定理的适用边界被划清**
- [[2026-12-16-3D-stability-ASBL-porous-poroelastic-walls-Squire]] — **多孔/孔弹壁面上的 ASBL 三维模态与非模态稳定性**：刚壁基准 $Re_c = 54378.7,\ \alphac = 0.1555$（与 Yalcin 超几何解吻合 **0.0001%**），$\beta 扫描使 $Re_c$ 升 **2.32×** = 二维中性曲线的**精确重最小化镜像**（Squire 定理）；**孔弹壁用频率依赖导纳**表征 ⇒ 斜模映射到**更硬的二维壁面** ⇒ **Squire 定理失效**；但直接展向扫描仍显示**二维扰动最危险**（TS 分支与不稳定多孔核心分支皆是）；**关键悖论**：渗透率把模态阈值降**两个数量级**（$Re_c = \mathcal{O}(10^2)$，仅由渗透性决定）却对**非模态 lift-up 几乎无影响**；$0.4 \le a \le 1$ ⭐⭐⭐⭐⭐

**⭐⭐⭐⭐ 湍流中纤维"局部跟不上"的量化**
- [[2026-12-16-slip-velocity-finite-size-fibers-turbulence]] — **细长体理论 (SBT) 的局部滑移速度**：总水动力与力矩**为零**，但刚体运动无法复现沿轴线的非线性速度梯度 ⇒ 纤维**局部**跟不上流体；随机取向假设下导出纵向/横向**滑移方差解析式**（二阶速度结构函数）；惯性区标度 $\langle(\Delta u)^2
angle \propto L^{2/3}$ ⇒ **固定直径增大长度终将破坏小滑移雷诺数假设**，SBT 局部线性阻力近似失效；**刚性极限下分布式横向载荷仍产生有限内部弯矩**（给出均方剖面与惯性区标度）；DNS 证实全部标度与空间剖面 ⭐⭐⭐⭐

**⭐⭐⭐⭐ 模型结构误差被量化到"后验平移 6.6σ"**
- [[2026-12-16-Bayesian-IUQ-coupled-1D-3D-nuclear-STH-CFD]] — **首次对双向耦合 1D–3D STH-CFD 瞬态做贝叶斯 IUQ**：Flownex SE + OpenFOAM，NACIE-UP 回路 FPS 的**保护性失流 (LOF) 瞬态**；**可微 PC-GP 代理** + MALA ⇒ 采样 **~1 分钟**（直接采样需数周×数周），**81 次训练瞬态 + 5 次验证重放**（省近两个数量级）；**核心结论**：1D→3D 解析使流量系数/热容因子后验均值移动 **6.6σ / 4.7σ** ⇒ **窄后验不能界定另一种模型结构的影响**；耦合模型质量流量误差 **−44%**（主要在 flow coast-down），留出 FPS 出口温度误差 **−15%**；代理吻合 **0.14 K**；亚通道温差 **37–120 K**（>10× 分位态间温差）⭐⭐⭐⭐

**⭐⭐⭐⭐ 传导型拓扑优化加个长度约束就能赢**
- [[2026-12-16-topology-optimization-air-cooled-heat-sinks-CHT]] — **风冷散热器拓扑优化 + 风洞实测**：三种 TO 公式（纯传导 / 传导+最大长度尺度约束 / 传导+均匀对流汇），6 个 2D-3D 设计 vs 8 个同固相体积分数的板翅/针翅基准，**CHT** 评估 + **AlSi12 熔模铸造** + 风洞实测；仿真-实验热阻偏差 **6.8%**（同量级于实验不确定度），实验**复现设计排序**；**无长度尺度约束 ⇒ TO 被基准全面超越**；**有约束 ⇒ 2D/3D 均落在热阻-压降 Pareto 前沿**，3D 设计压降 **−39%**、材料 **−26%** 而热阻几乎不变；新提出 **3D 各向异性长度尺度约束** ⭐⭐⭐⭐

**⭐⭐⭐ 非线性波 / 溶胀流变 / 隐空间世界模型**
- [[2026-12-16-modulational-instability-short-crested-waves-crossing-seas]] — **交叉海短峰波的调制不稳定性**：**耦合 NLS (CNLS)** + 两类四波共振（class Ia 耦合两基频与两边带 / class Ib 各波列的简并四波相互作用）；**class Ib 严格约化为标量 1+1D NLS**，其**最大增长率与夹角无关**（第二包络退化为可去的相位移动）；与 Euler/Zakharov 对照：弱陡度吻合好、陡度增大偏差上升；**失效判据 $\theta_w < 55°$（$2\theta > 70°$）**（逼近聚焦-去聚焦过渡）；29 页 ⭐⭐⭐
- [[2026-12-16-swelling-driven-rheology-viscoelastic-polymer-compliant-microchannels]] — **溶胀驱动的黏弹性流变转变**：**PTT 模型**（$\mu(c)$, $\lambda(c)$ 随局部浓度）+ 润滑理论 ⇒ 耦合"溶剂吸收—浓度依赖流变—溶胀—压力变形"的**非线性扩散方程**；弱压力柔顺 + 弱非线性流变的**渐近解**与数值解高度吻合；**三条竞争路径**：溶胀塌陷→压力升→放大高度差（**正反馈**）/ 剪切变稀→降压→抑制不均匀性（**负反馈**）/ 选择性溶剂吸收→聚合物富集→时空变流变（第三条）；识别"初始微弱非线性响应在塌陷过程中被放大为动力学显著"的参数区间 ⭐⭐⭐
- [[2026-12-16-latent-space-electro-atomic-world-model]] — **不"开箱"的物质演化**：在保持对称性与守恒律的**隐空间流形**上连续演化，实空间按需解码；变分自洽 **$O(3)$ 等变多极能量**（严格凸）⇒ **Hellmann-Feynman 力** + **Sternheimer 伴随** + 声子软化 Hessian；**供需损失**防极化秩坍缩；**$C^2$ 混合图**消除切换跳变 ⇒ 晶体 MD **加速 53–60×**；迈巴哈密顿能量守恒 **0.02 meV/atom**，复现激光加热 fcc Al 超快电子衍射平台；超流 $^4$He（$U(1)$ 复辛场）粒子数守恒至机器精度、**无色散标签恢复 roton 极小值**、3D **加速 68×**、Ag 掺杂物进量子化涡核；一步双向推断替代 climbing-image NEB（**力调用少 13–50×**）；兆巴水合物形变-密度误差 **0.55%**、近费米能带误差 52→**8 meV** ⭐⭐⭐

---

### 2026-12-12（本次收录：**21 篇**，批次 Fri 11 Dec 2026）

> 本轮为**周六**，arXiv 周末不发新批次，最新批次为 **2026-12-11（Fri）**；该批次的 cs.CE / math-ph / physics.comp-ph / physics.ao-ph 已由 **2026-12-10 轮**收录，本轮去重后仅 **physics.flu-dyn 尚余 21 篇**，全部收录（与库内 **1857** 个 arXiv ID **零重叠**）。
> 📌 `cs.FL` 命中 4 篇，**连续第 10 轮确认为误标**，全部剔除。

**⭐⭐⭐⭐⭐ RANS 闭合的两条相反路线（本轮最重主题）**
- [[2026-12-12-arXiv-2612.16670-On-the-dynamical-information-proper-to-an-eddy-viscosity-formulation-and-its-representational-r]] — **涡粘的"表示能力天花板"**：**粘性-应变框架**以雷诺应力张量→湍流强迫→**强迫旋度**为三级反演目标，逐步滤掉与驱动平均流无关的信息；**不可达驱动分量** $\mathbf{f}_t^{\perp}$ ⇒ **不可消除的误差下限**（形式上限，非调参问题）；周期山丘流上**旋度匹配**给出最准速度恢复；反算子变弱处**降低涡粘涨落** ⭐⭐⭐⭐⭐
- [[2026-12-12-arXiv-2612.16855-Unified-Second-Order-Differential-Closure-for-Mean-Velocity-Reynolds-Stresses-and-Wall-Shear-in]] — **外缘驱动的二阶微分闭合**（Qi Gao）：**32 参数**、仅 4 个输入（$u_e,\delta,dp_e/dx,\nu$）**同时**输出平均速度/雷诺应力/壁面剪应力；438 剖面 / 25 档案；留出仿真**摩擦速度误差 5.91%**（九模型最低，中位 3.17%）；壁面应力误差比动能涡粘适配器**低 1.8–3.7×**；风洞误差源于 **overlap-slope flattening** + 压力梯度历史；带符号摩擦误差 vs **积分形状因子滞后**相关 **0.95**（209 平面附着算例）⭐⭐⭐⭐⭐

**⭐⭐⭐⭐⭐ 扩散模型用于湍流的两篇姊妹篇**
- [[2026-12-12-arXiv-2612.16505-Spectral-Bias-in-Diffusion-Models-for-2-D-Turbulence-Signal-to-Noise-Analysis-of-High-Wavenumbe]] — **谱偏置的 SNR 理论**：DDPM 噪声谱 = 信号 + 噪声分解 ⇒ 波数-时间分辨 **SNR**；定义 **$k$-交叉波数 $k_c(\tau)$**（SNR=1）；模型按 $k_c$ 穿越顺序重建；**反直觉预测：$k_c$ 越快扫过某波数 ⇒ 重建误差越大**（涡量级联区）；**28 DDPM × 7 强迫 × 4 幂律调度器**，经验 $k_c$ 追踪解析**在几个波数内** ⭐⭐⭐⭐⭐
- [[2026-12-12-arXiv-2612.17101-Non-unique-interpretations-of-turbulence-measurements-using-dynamics-guided-diffusion]] — **不可观测性的物理刻画**：**NS 引导的条件扩散模型**采样流态集合；不可观测结构与**涡量梯度产生强区域**、**慢的应变主导区域**相关；二维 Kolmogorov 流 $Re=400$ 粗粒化观测；把 DA 不唯一性从算法问题变为**传感器布点诊断工具** ⭐⭐⭐⭐⭐

**⭐⭐⭐⭐⭐ LBM 电动力学：强离子分配的可落地处方**
- [[2026-12-12-arXiv-2612.17116-Strong-ion-partitioning-at-diffuse-liquid-liquid-interfaces-in-lattice-Boltzmann-electrokinetic]] — **Scharfetter–Gummel 通量**（vs 谐平均）：Gibbs 转移能**高达 $30\,k_BT$**、界面约 4 格宽时仍**复现平衡**；**每流体步仅一次离子更新**；**均匀力下精确漂移**；最大稳定时间步由 **link 系数解析给出**；**落地仅换通量公式**；稳态离子输运 + 电渗流与参考解一致；投稿 J. Chem. Phys. ⭐ **工程可用性最高** ⭐⭐⭐⭐⭐

**⭐⭐⭐⭐ PINN 零成本改进 / 交错 FSI 阻尼误差**
- [[2026-12-12-arXiv-2612.16617-Improving-physics-informed-reconstruction-of-unsteady-flows-with-time-varying-normalization]] — **TVN 时变归一化**：稀疏观测估 $\mu(t),\sigma(t)$ 归一化，**$\dot\mu,\dot\sigma$ 显式代入变换方程**（漏掉 ⇒ 物理约束错）；Beltrami/Lamb–Oseen/圆柱绕流**所有变量** $L_2$ 误差低于未归一化与全局归一化；**训练成本与基线相同** ⭐⭐⭐⭐
- [[2026-12-12-arXiv-2612.16105-Predicting-the-aerodynamic-damping-error-of-staggered-fluid-structure-coupling-in-turbomachiner]] — **交错 FSI 阻尼误差闭式**：扩展 Piperno–Farhat 能量分析到叶排；$\Delta\zeta/\zeta = -(2\pi/N)\cot\varphi$；**载荷预测器**（降二阶）+ **模态修正器**（消滞后）；SC10/SC11/Rotor 67：**0.8%**（阻尼）/ **0.5%**（近颤振带符号偏移）；⚠️ **无结构阻尼时交错耦合会反转稳定性结论** ⭐⭐⭐⭐

**⭐⭐⭐⭐ 粘弹性壁滑移 / HB 射流 / 颗粒沉降**
- [[2026-12-12-arXiv-2612.16063-Slip-induced-instability-and-transition-in-viscoelastic-channel-flow]] — **slip-PDI** 新壁面局域模态：**临界滑移长度**以上失稳，$Wi$ 与 $Re$ 区间**均变宽**；**关键对比**：常规 PDI 被惯性增强，而滑移诱导区 **$Re$ 有上界**；滑移使 Gorodtsov–Leonov 与中心模态**更不稳**；$Re\to0$ 下 **二维行波** → **展向失稳** ⭐⭐⭐⭐
- [[2026-12-12-arXiv-2612.16284-Capillary-instability-of-incompressible-Herschel-Bulkley-free-cylindrical-jets-dynamic-shieldin]] — **$n=2$ 为临界边界**：$n>2$ ⇒ **有限最大穿透深度** + **绝对动态屏蔽屏障** + **撞击率流变反演**；共动单模能量模型 + 二维多模**变分不等式**；截断准则 $M\gg\lfloor1/\kappa\rfloor$、$O(M^{-2})$ 收敛至细长静态阈值 ⭐⭐⭐⭐
- [[2026-12-12-arXiv-2612.16709-Inertial-particle-turbulent-settling-under-mean-flow-geometry-effects]] — von Kármán 实验 + Taylor–Green DNS；沉降随 **Stokes–Rouse 数由"增强"转"阻碍"**；两流差异 = **大尺度几何**（轨迹**取向统计**）；基于平均漂移 + **涨落各向异性**的统计模型**定量复现**两套数据取向分布 ⭐⭐⭐⭐

**⭐⭐⭐ 降阶 / 传感器 / 量子 CFD / 理论**
- [[2026-12-12-arXiv-2612.16643-Influence-of-polymers-on-coherent-vortices-in-2d-turbulence]] — **聚合物 × 二维湍流相干涡**：解析给出**卷绕-伸展过渡以下**聚合物应力张量在相干涡内的**第一项贡献** ⇒ **额外涡阻尼**；**底部摩擦**与**粘性**两种主导下**阻尼向涡中心增长** ⇒ **抑制涡中心相干速度**；二维逆级联框架 ⭐⭐⭐
- [[2026-12-12-arXiv-2612.16871-Vorticity-of-Magnetohydrodynamic-Waves-in-a-Straight-Magnetic-Flux-Tube-with-a-Field-Aligned-Eq]] — **MHD 波涡度解析**：任意场/流剖面下的**涡度**、**位移旋度**与二阶方程；数值验证**日冕环类平衡**；**两个特征半径**——多普勒频移零点（仅依赖 $\omega$ 与流剖面）＋ 由**密度梯度与流梯度**共同决定者；两者处**场向涡度均非零**；多普勒频移零点是**规则点**（非经典临界层），仅对**相速低于流速**的波存在；另给**流广义化细管 kink 色散关系**与负能量波阈值 ⭐⭐⭐
- [[2026-12-12-arXiv-2612.16124-Sensor-Aware-Proper-Orthogonal-Decomposition-for-Sparse-Linear-Reconstruction-of-High-Dimension]] — **SAPOD**：**传感器诱导度量**（逆噪声加权）构造 POD 基；系数误差界导出**三敏感度来源**（条件数/传感器不可见动力学/噪声）；广义特征值 + 快照实现；线性高斯下**同秩线性投影中最大化与测量的互信息**；PIV + 摆动翼 DNS + KS 方程验证 ⭐⭐⭐
- [[2026-12-12-arXiv-2612.16714-Benchmarking-of-Quantum-Linear-System-Algorithms-for-Computational-Fluid-Dynamics-in-Aerospace]] — **QLSA 基准**：Newton × QLSA 混合流程（隐式 Euler 线性系统）；**HHL vs LuGo**（优化 QPE 构造）；1D 收缩喷管超声速流；态向量 + 有限 shots 双模拟器；**当前无实用加速**，价值在**可复现基准**；投稿 AIAA SciTech 2027 ⭐⭐⭐
- [[2026-12-12-arXiv-2612.16047-Benchmarking-Quantum-Algorithms-for-the-Burgers-Equation-based-on-the-Lattice-Boltzmann-Method]] — Burgers 方程双路线：**QLBM 变体**（处理固有非线性）vs **Cole–Hopf 线性化 + 量子扩散步**（$\phi$ 热方程）；报告误差/资源/墙钟；强调**环境元数据规范**供长期比较 ⭐⭐⭐
- [[2026-12-12-arXiv-2612.16623-A-Geometric-Approach-to-Eulerian-Vortex-Dynamics-from-Aristotelian-Material-Identity-to-Vortex]] — 从**亚里士多德物质同一性**出发：对称性 $\mathrm{Diff}(B)$ + 变分原理 ⇒ 材料动量方程；**Raychaudhuti 关系**给独立兼容方程定 $\Pi$；二者 Euler 化**独立地**分别导出**不可压 Euler 动量方程**与**压力 Poisson 方程**；降维到**涡丝**的 Hamiltonian–预辛方程 + **Rasetti–Regge** 项；79 页理论长文 ⭐⭐⭐
- [[2026-12-12-arXiv-2612.16132-Theoretical-Analysis-of-Slender-Channel-Flows-with-Transverse-Injection]] — **SC-LAD** 横向注入：等截面 ⇒ 纵向动量增 ⇒ 多孔屏压差**逼近毛细泡点压力**（失效模式）；**变截面**调节"质量加入 vs 面积变化"竞争；两阶段闭合（细长**局部相似 ODE** → 多孔通道模型）；审查直通道标定经验剖面适用性 ⭐⭐⭐
- [[2026-12-12-arXiv-2612.16470-On-the-instability-of-rotating-jets-and-the-stability-of-rotating-drops-for-incompressible-flui]] — **Delaunay 几何**构造旋转射流不稳定方向；**一个空间周期内 Morse 指数恰为 1**；证明旋转液滴在**体积 + 质心约束**下稳定；53 页理论 ⭐⭐⭐
- [[2026-12-12-arXiv-2612.17251-Active-thermofluidic-transport-driven-by-living-microswimmers]] — **生物对流 + 传热**：FPE **一阶矩闭合** + 有限体积；识别**利于稳定生物对流流的游动条件**；**空间平均传热提升最高 31%**；局部 Nusselt 相应改变 ⭐⭐⭐
- [[2026-12-12-arXiv-2612.16235-Numerical-investigation-of-concentration-and-finite-extensibility-effects-on-filament-thinning]] — **VOF + FENE-P** 压电拉伸流变（PEO 极稀溶液）；7 浓度 × 8 个 $L^2$；$L^2=3720$ 时复现实验的**"低浓度近似浓度无关 → 高浓度幂律增长"**转变 ⭐⭐⭐
- [[2026-12-12-arXiv-2612.15970-When-can-the-evolution-of-a-finite-temperature-Lieb-Liniger-gas-be-approximated-by-Euler-hydrod]] — **CHD vs GHD**：**CHD 静止熵波在 GHD 无对应物**（等压扰动 CHD 静止、GHD 演化）；定义**熵波占比 $R$**，均匀温度密度脉冲下 **$R=1-c_L/c_P$** 闭式 ⭐⭐⭐

---

### 2026-12-09（本次收录：**35 篇**，批次 Wed 9 Dec 2026）

> 本轮 arXiv 批次为 **2026-12-09**（6 个分类公告页确认：physics.flu-dyn / cs.FL / math.NA / math-ph / physics.comp-ph / cs.CE）。候选池 **119** 个唯一 ID，与库内 **1801** 篇比对，**无重叠**。
> ⚠️ 公告页 ID 在 `id="XXXX.XXXXX"` 属性中（**不是** `/abs/` 链接形式），用错正则会漏掉全部条目 —— 本轮首次尝试只抓到 1 篇，已修正。
> 📌 `cs.FL` 命中 2 篇（实数约束循环可判定性、分离单词状态复杂度），**连续第 9 轮确认为误标**，全部剔除。

**⭐⭐⭐⭐⭐ LBM 谱结构（本轮最重主题：4 篇）**
- [[2026-12-09-arXiv-2612.11195-STRT-Darcy-Spectral-Limitations-Pressure-Consistent]] — **刚性 Darcy 的谱障碍定理**：均匀动量因子 → $-1$ 而**交错 Nyquist 模态 → $+1$**（完全无阻尼）；对波数无关一步残差修正证明 $\mathrm{Res}_{
m Nyq}=\frac{2D_p}{\eta}\mathrm{Res}_{
m unif}$ ⇒ **调参修不好**；补救 = 精确指数弛豫 $e^{-z}$ + 压力相容平衡 $\eta=c_s^2\frac{2\taunh(z/2)}{z}$（精确恢复 Darcy 迁移率，阻尼两刚性分支）；渗透率跳跃用守恒链接传递；bounce-back 壁面层定常**冻结** + 闭式通量亏损；Guo 方案 $z{=}200$ 突然启动面通量误差 **$+94\%\sim-88\%$ 振荡**，指数方案 **2 步内**达定常偏差；压力驱动启动首步超 Darcy 通量 $z/2$ → $\taunh(z/2)$；**代码公开**（zenodo 24861866）；投稿 JCP ⭐⭐⭐⭐⭐
- [[2026-12-09-arXiv-2612.12953-CoSR-LBM-Inverse-Designed-Collision-Operator]] — **逆向设计 CoSR-LBM**：证明**局域单群 D2Q9 + 精确 Darcy 迁移率 ⇒ 谱半径被迫趋 1**（含辅助变量族的互补界）；解法 = **共流**应力 + **奇矩**双松弛块，刚性分支极限算子**两步幂零** ⇒ 一致阻尼界 $\mathcal{O}(z^{-1})$、谱半径 $\mathcal{O}(z^{-1/2})$；形式上恢复 NS–Brinkman；半无限壁匹配给弱/强刚性的**局部唯一**参数分支；ghost-filtered 单群对照证明**只滤该模态无用**；diffusive 加密二阶收敛 ⭐⭐⭐⭐⭐
- [[2026-12-09-arXiv-2612.13466-Comparative-LBM-Elastodynamics]] — **四种弹性 LBM 首次统一并列对比**（矩链/多群 × 线性/非线性）：统一记号 + 相同算例 + 制造解（平面应变小应变极限）、周期/Dirichlet/Neumann/混合边界；**发现体格式误差与边界处理错误**；矩链方案在 $\tau{=}0.5$ 达二阶一致（条件：不稳定性 < 离散误差）；矩链在 $
u
eq0.25$ 有**体不稳定性**；**非线性方案 Neumann 边界本质不稳定**（切向变形梯度线性外推）；只要稳定所有方案精度相当；**边界处理是限制矩链用于非线性弹性的主因**；四方案统一开源框架 ⭐⭐⭐⭐
- [[2026-12-09-arXiv-2612.13594-LeaRes-Agentic-Airway-Flow-Simulation]] — **体素 LBM 气道流平台**：自然语言发起，CT→分割→重建→仿真→报告全流程 + **每阶段自动检查**；笛卡尔体素网格 LBM **免手工网格**；SimInhale 基准与已发表 URANS 在 3 路径 + 6 平面吻合；**46 例真实临床 CT**（接受 45 例），远端树正则化到 30–120 出口，15/30 L/min；管径沿 Weibel 铸型递减至第 5 代、第 7 代起平缓（**与活体 CT 一致**）；流量翻倍 → 压降 **3.8×**；**网格减半压降降 38% ⇒ 绝对值为上界**；摩擦因子 $Re$ 幂律（$Re{=}100$ 时 Poiseuille 的 2–3 倍，斜率符 Pedley）；30 L/min 中间代湍动能患者间差**一个数量级** ⭐⭐⭐⭐

**⭐⭐⭐⭐⭐ 湍流统计 / 不变流形 / 壁湍理论**
- [[2026-12-09-arXiv-2612.12465-RPO-Momentum-Transport-Pipe-Flow-Re2500]] — **RPO 重构管道湍流动量输运**：Re=2500 + shift-and-reflect 对称子空间；扩展 **52 条**相对周期轨道加权平均 ⇒ 雷诺应力剖面综合相对误差 **4.1%**、壁面摩擦 **1.6%**（均匀权重可比）；**仅 39.9%** 湍流状态邻近 RPO 库 ⇒ **40% 覆盖率足以统计闭合**；识别瞬态轨迹**影子化单条 RPO 的有限时间区间** ⭐⭐⭐⭐⭐
- [[2026-12-09-arXiv-2612.13535-Wall-Bounded-Flows-First-Passage-Residence-Time]] — **壁湍 = 首达问题**：平均动量平衡是**年龄方程**，平均速度 ∝ **动量驻留时间**；首达时间给出对**任意横向运动**成立的**精确恒等式**（连接驻留时间/剪应力/体速度/摩擦系数）；**跳扩散**模型解析复现层流剖面、**表面更新**、**涡扩散**；**壁附着跳层级 ⇒ 精确对数律** + 光滑壁摩擦定律；粗糙壁：边界吸收 → 体积吸收 ⇒ **全粗糙区** ⭐⭐⭐⭐⭐

**⭐⭐⭐⭐⭐ 熵稳定 / 通量设计判据（数值可靠性主题）**
- [[2026-12-09-arXiv-2612.13344-Kruzhkov-Entropy-Neural-Finite-Volume-Solver]] — **弱形式一致性不足以选出物理解**：激波后无穷多弱解，且弱形式训练**存在精确的非熵极小元**；用 **Kružkov 熵不等式**构造弱熵损失 ⇒ 证明 rollout **收敛到熵解**；固定网格上深度 $\sim\log\frac1\varepsilon\log N$ 的 **ReLU 通量**在弱熵损失上**任意接近 Lax–Friedrichs**；有限支撑初值下经验极小元**以高概率近似最优** ⭐⭐⭐⭐⭐
- [[2026-12-09-arXiv-2612.13441-Acoustic-Energy-Flux-Differencing-Euler-Density-Wave]] — **声学能量守恒 = 两点通量无持续扰动增长的充分条件**（定理级）；但多个流行**熵守恒**与**动理学能保持**通量**不保持**声学能量 ⇒ 非物理扰动增长；补救有**不可回避代价**（质量通量引入压力依赖）；近真空下比较**扰动增长** vs **对数平均不精确性**谁是鲁棒性主因 ⭐⭐⭐⭐⭐

**⭐⭐⭐⭐⭐ 高阶格式 / 结构保持**
- [[2026-12-09-arXiv-2612.12354-ADER-Active-Flux-Unstructured-Triangles]] — **ADER active flux 于非结构三角网格**：任意高阶全离散一步法；**共享边点值**维持跨单元连续离散解；点值与单元平均 + 高阶内矩**同步时间演化**；局部**空时 ADER 预测器**给单步高阶时间精度；**迎风只施加于点值演化 ⇒ 更新平均/内矩无需 Riemann 求解器**；两种多维迎风（边/角法向 Jacobian 分裂、**输运-声学分离**）；扩展到**曲线等参单元**；凸的**消振荡保界亚单元限制器** + 激波传感器，三层次正性；低马赫 / **Sedov** / **Noh** / NACA 0012 验证 ⭐⭐⭐⭐
- [[2026-12-09-arXiv-2612.12545-Parametric-FEM-Solid-State-Dewetting-3D]] — **共形局部拉回参数化 FEM**：把锐界面 SSD 重述到固定参考面；对**圆盘拓扑**光滑界面，拉回**强制共形性**并**导出原锐界面模型**（严格等价）；等参 FEM + RK 配点；**平均法向** ⇒ 薄膜**体积守恒** + 界面**能量耗散**；预测-校正（有限步 Picard + 一次线性校正）线性系统适定但**精确体积守恒一般丢失**；Gauss–Legendre / Radau IIA 达预期阶 ⭐⭐⭐⭐
- [[2026-12-09-arXiv-2612.13020-Angular-Momentum-Constraint-Data-Driven-Finite-Elasticity]] — **角动量作为非线性约束**：局部状态 $(\mathbf{F},\mathbf{P})$；相容/力平衡**线性**，角动量 $\mathbf{P}\mathbf{F}^T-\mathbf{F}\mathbf{P}^T=0$ **逐点非线性**；$L^p$–$L^q$ + div–curl + 客观性 + 强制性建立受约束/惩罚/离散三层的紧性与收敛；**两场 $O(h)$ 的 $L^2$ 误差 ⇒ 角动量残差 $O(h)$ 的 $L^1$ 界**（**不需精确相容/平衡**）；离散乘子逐单元强制达求解器容差，超阈值时**精确 $L^1$ 惩罚**；制造解扭柱 ⭐⭐⭐
- [[2026-12-09-arXiv-2612.13600-FFT-Woodbury-Shifted-Interface-Robin-Unfitted-Grids]] — **FFT-Woodbury 移位界面法**：标量传导 + **非贴合笛卡尔网格** + **Robin 界面**；**两阶段单侧二次 patch 恢复** ⇒ 独立场迹 + 真实法向通量（保二阶）；加权共享 Robin 通量耦合两晶粒 + 通量约束拟合传给笛卡尔代理面；**结构化笛卡尔 Laplacian + 仅界面邻近支撑的修正** ⇒ FDST 反演基算子 + **GMRES 解降阶电容系统**（规模 ∝ 界面邻近未知量）；**无需边界拟合网格与变分间隙积分**；斜双晶 / Voronoi 三重结点 / 3D 界面 / **15 晶粒多晶** vs IFM 参考，约二阶；串行装配+求解成本低于 IFM ⭐⭐⭐⭐

**⭐⭐⭐⭐ 两相渗流 / 多孔介质**
- [[2026-12-09-arXiv-2612.11752-Conservative-Random-Feature-Flux-Reduction-Porous-TwoPhase]] — **IMPES 通量缩减**：固定随机特征生成面通量候选 → 零空间投影 + SVD 构建**压缩无散度基底** → **源兼容提升**补齐仿射空间守总体积平衡 → 饱和度相关变分问题定系数 → **投影残差**触发刷新/复用；**能量恒等式**关联系数残差与通量差；SSP-RK2 推进；四分之一五点最大饱和度相对 $L^1$ 误差 $1.19\!	imes\!10^{-3}$/$1.56\!	imes\!10^{-3}$，**墙钟加速 5.66×/18.36×**（$64^2$/$128^2$）⭐⭐⭐⭐
- [[2026-12-09-arXiv-2612.11753-Adaptive-Conservative-Randomized-DeepONet-Porous-TwoPhase]] — **学通量而非学压力**（守恒性构造性保证）；**参数感知分区**按渗透率划子域；守恒投影 + 基底压缩 + **逐压力级线性最小二乘**；**本构缺陷**驱动 split/reallocate/augment（初始 1024 候选）；**SPE10 第 31–35 层**：PVI=0.3 时终端压力误差 **0.026%–0.139%**、面通量 **1.26%–1.82%**、饱和度 RMSE $1.75\!	imes\!10^{-3}$–$3.07\!	imes\!10^{-3}$ ⭐⭐⭐⭐
- [[2026-12-09-arXiv-2612.12695-Pore-Scale-Precipitation-Flow-Image-Analysis-EICP]] — **图像-仿真孔隙尺度耦合工作流**：分割图像几何 + **深度平均 pseudo-3D Stokes** 随沉淀重复；区域按**到固体表面距离**与**局部流速**划分；**改进的 Jacobs 选择性指数**（生态学移植，$[-1,+1]$）；EICP 实验：初期强偏好**近表面 + 低流速区**，随填充指数趋近 0；连通团簇下至 **27% 填充率**仍偏好近表面；速度区更新后仍偏好低流速区；增量分析显示**新沉淀主要在已有沉淀上生长**；**结论取决于区域定义 ⇒ 必须显式可复现** ⭐⭐⭐
- [[2026-12-09-arXiv-2612.13186-Scaling-Bounds-Stochastic-Porous-Media-Convection]] — **随机多孔对流标度界**：水平周期多孔层 + **无限 Prandtl–Darcy 极限**；温度涨落参数化（气象/海洋启发：预设水平相关剖面 + 边界层调制）；需正半空间 Green 函数与诱导速度协方差结构；**复现经典 $Nu\lesssim Ra$**；为 arXiv:2611.41078/41098 新策略的简化检验 ⭐⭐⭐

**⭐⭐⭐⭐ 降阶 / 代理模型 / 算子学习**
- [[2026-12-09-arXiv-2612.12222-Divide-Conquer-Complex-Flows-Part2-Compound-Local]] — **复合局部建模**：divide = 按**局部动力学**划**重叠子域**；网络 = 显式**子域相互作用图**；conquer = **序贯模型辨识**；三级验证：流控圆柱（$Re{=}30$，周期强迫）、过渡射流 PIV（$Re{=}3300$）、湍流空腔流 PIV（$Re{=}3.3	imes10^5$）；模型简约可解释、复现主导特征；**可容纳非周期驱动** → 控制导向建模 ⭐⭐⭐
- [[2026-12-09-arXiv-2612.12282-CAE-Surrogate-OOD-UQ-Transfer-Learning-Jet-Engine]] — **代理模型全流水线**：同 **GeoTransolver** + **SDF 模板**隔离数据影响；**SimJEB**（381 未筛选）→ 测试应力场误差 **29.5%**（**漏应力峰值**）vs **DeepJEB**（2138 精选）→ **6.6%**；两数据集差异**不能单独归因于策展**（网格/界面位置亦不同）；OOD 检测：**隐空间距离能排序误差**，**全局形状描述子不能**；**MC dropout 在 OOD 上过窄**（含 4 个被接受的验证/测试设计）；**LoRA 适配 DeepJEB 优于在 SimJEB 从零训练**；建议：1740 个精选设计预训练 + 隐空间筛查 + 适配 ⭐⭐⭐⭐
- [[2026-12-09-arXiv-2612.11789-APPv2-Adaptive-Patch-Tokenization-Ship-Flow]] — **双域联合算子学习**：**广义四叉树**同时划分自由面域与**参数化湿船体表面**；**求积加权积分聚合**压缩稠密采样为统一 token 序列；**船体扰动空间先验**引导加密（水线/首尾涡区）；显式工况编码 + 连续坐标查询，联合预测**五通道自由面场 + 湿表面 $C_p$**；**ShipBenchv2** 匹配计算预算下 **625 token** → Flow NRMSE **59.79%**、Hull $C_p$ RMSE **0.0372**；代码与数据集开源 ⭐⭐⭐

**⭐⭐⭐⭐ 流体动力学基础 / 多相流 / 界面**
- [[2026-12-09-arXiv-2612.11988-Magnetostrophic-Limit-Rotating-Magnetoconvection]] — **磁致旋转奇异极限**：外部垂直磁场下 Coriolis∼浮力∼Lorentz、惯性粘性小；渐近约化模型**必须保留粘性与惯性的涡量方程**（否则深度平均流错误）；$Ek=10^{-4}\sim10^{-10}$ **DNS 收敛到约化模型**；**粘性份额 $	o0$ 却仍决定深度平均流** ⇒ **奇异极限**；$Ra$ 增大时动能被**深度不变 2D 流**主导；逐尺度分析磁致旋转/地转分量间的动能与温度方差输运 ⭐⭐⭐⭐
- [[2026-12-09-arXiv-2612.13252-Electric-Pulse-Conducting-Drop-OpenFOAM-GP-Surrogate]] — **导电滴电脉冲峰值变形**：自研 OpenFOAM **interDielectricFoam**（渗流 VOF + 电耦合）；**发现 interFoam 曲率导致轻微变形滴不恢复球形** ⇒ 改用**水平集曲率 + 足够再分配步数**消除；**GPR** 代理（55 训练 / 28 测试，**RMSE 0.007**）；峰值通常在**脉冲结束后**；弱脉冲无论多长安全（惯性滴阈值更低）；强脉冲仅足够短时安全；$Oh<0.2$ 且峰值滞后时 $\delta_{\max}/a\approx0.8\,Ca_E\,t_p/\tau_{ic}$；**强脉冲安全条件 $E^2t_p <$ 固定值** ⭐⭐⭐⭐
- [[2026-12-09-arXiv-2612.12800-Transient-Flows-Polymer-Extensibility-Drop-Breakup]] — **瞬态流反转可伸长性规律**：相同**线性粘弹性**下，$b$ 从 256 → 16 使毛细夹断**更快**但临界 **$We_c$ 提高一倍以上**；机制 = **有限应变链锁定**（颈部仍粗时链已锁定）；早期锁定开启 **arrested beads-on-a-string** 区制（细丝回缩返还弹性能）⇒ **瞬态破碎不能由线性粘弹性预测** ⭐⭐⭐
- [[2026-12-09-arXiv-2612.11750-Solitary-Wave-Momentum-Energy]] — **孤立波动量/能量的造波做功框架**：孤立波视作**长度由造波时间决定的有限长物体**；用**稳定平衡时能量最小**识别**能量局域化区域** ⇒ 在经典孤立波实验中该区域占据**从扰动自由液面到槽底的整个流体体积**；能量流 = **波元序列**；与 Longuet-Higgins (1974) 建立联系；势能有两重等价表示（对应不同体积）⭐⭐⭐
- [[2026-12-09-arXiv-2612.12547-Stabilization-Rayleigh-Plateau-Liquid-Jets-Bridges]] — **Rayleigh–Plateau 稳定化**：射流遵循**符号相反的 Saint-Venant 方程**（周向曲率压力项失稳）+ 轴向曲率三阶导数 ⇒ **非双曲型**；较 KS 方程多出时间/平均流/粘性阻尼中的**第二物质导数** ⇒ 特征值**振荡**且无粘时**无穷多个**；无粘用 **Fredholm 逆推**（归约为带阻尼的轴向运动 Euler–Bernoulli 梁），有粘用**有限模态反馈**；任意长度与平均速度下任意指定衰减率；输入 = 喷嘴开闭速度 + 喷嘴轴向速度（射流）/ 半径变化率 + 一侧轴向速度（液桥）；非线性仿真中仅速度反馈致夹断、**双输入反馈后恢复** ⭐⭐⭐
- [[2026-12-09-arXiv-2612.12366-Pair-Consistent-Differential-Scheme-Rigid-Sphere-Composites]] — **双球一致差分方案**：常规 differential scheme 只在体积分数一阶精确；最小修改同时计入**直接双球相互作用**与**增量添加中泊松比变化** ⇒ 复现 **Chen–Acrivos 完整双球系数**；不可压基体二阶剪切系数：常规 **$35/8$** vs 双球 **5.01**，本文方案**精确恢复 5.01**；另引入**从三阶开始的 packing factor**（不破坏低浓度精确系数）；数值区分中等浓度双球一致性与近堆积分数的共同发散；*Transport Phenomena* (2026) ⭐⭐⭐
- [[2026-12-09-arXiv-2612.12394-Graph-Laplacian-Ring-Polymer-Dynamics]] — **图 Laplacian ↔ 环聚合物动力学**：珠-弹簧网络的连接性用图 Laplacian 描述 ⇒ 对角化得模态动力学，建立**拓扑–谱–本构**对应；**三聚体环对称情形**内部变形子空间**各向同性** ⇒ 内部模态**简并**、**单一松弛时间**（尽管多弹簧）；**对称性破缺**（不等刚度或不等 Stokes 摩擦）⇒ 简并解除、**多模态**；任意珠数环导出总应力闭合本构 ⇒ **高阶上对流 Maxwell 层级**；推广到**加权图 Laplacian 广义特征值问题**；*Transport Phenomena* (2026) ⭐⭐⭐

**⭐⭐⭐ 工程 CFD / 多物理耦合 / 颗粒（可落地资产）**
- [[2026-12-09-arXiv-2612.11781-Open-Source-SU2-Turbofan-Engine-Model]] — **开源 SU2 涡扇模型**：高涵道比发动机（对下一代飞机如 Boeing **TTBW**）；N+3 标准日巡航 **M=0.8**（**对 OVERFLOW 验证成功**）、**M=0.745** 变体、海平面静态；**推力-阻力记账**文档化；**模型 + 结果 + 非结构网格 + CAD 全公开** ⭐⭐⭐⭐
- [[2026-12-09-arXiv-2612.12145-OpenWAAM-Melt-Pool-Robot-Motion-WAAM]] — **WAAM 三尺度统一**：自由表面熔池 + 零件尺度瞬态热/本征应变 + 柔性关节机器人规划**共享过程/材料/路径/时间**；对照解析解验证 + **8 项已发表研究**实测对比；四层钢板首层峰值板温 **14 K** 内；熔丝关系留出段弧电流 **MAE 5.9 A** 但**低估快速高度变化响应一个数量级**；32 层墙：**夹具热损失影响板温 57 K**，机器人时序重放仅 **≤2 K**；缺陷指标**未能识别**孔隙拒收墙；变形需**逐几何标定**；3 合金叶轮：同路径→不同层间等待 ⭐⭐⭐
- [[2026-12-09-arXiv-2612.12719-Adaptive-Coupling-Flow-Material-Interaction-Hypersonic]] — **烧蚀 FSI 高阶自适应耦合**：Uranus Orbiter and Probe 再入轨迹为案例；以**求解器调用次数**度量计算量；**一阶耦合精度受限**、**二阶显式在宽松误差目标下有竞争力**、**更高阶显式在峰值加热附近步长骤降严重**、**隐式对应方案在中等到严格容限下非常有效** ⭐⭐⭐
- [[2026-12-09-arXiv-2612.13311-DEM-Multibody-Ballasted-Bridge-Track]] — **全尺度道砟轨道 DEM-多体**：钢轨用**共转梁链**，道砟 DEM 颗粒，轨枕多体；扩展到 **81 轨枕 / ~130 万颗粒**（此前仅实验室尺度数根）；复现轨枕-道砟**侧向位移**；应用于桥梁尺度组合振动 + 热致侧向载荷；揭示道床底层颗粒行为 ⭐⭐⭐
- [[2026-12-09-arXiv-2612.11758-Non-Additive-Pressure-Load-Bridge-Deck-Edge-Cavity]] — **边缘整形 × 空腔封闭的交互（非加性）**：二维非定常 RANS + **$k$-$\omega$ SST**，深度 $Re=1.6	imes10^7$；两套完整 **$2	imes2$ 析因设计**分离主效应与交互；流线型截面减阻 **54%**（数值容差 ±1.1 个百分点）；闭合+倾斜边缘时弯一条仅省 **~5%**、弯两条省 **53%** 且 **81% 来自交互**；交互几乎全在**尾流外侧面**；空腔开启对两边缘形状的升力**方向相反**；**数值容差与模型误差分别报告** ⭐⭐⭐
- [[2026-12-09-arXiv-2612.11967-Surface-Mesh-Deformation-MDO-Aircraft]] — **可微表面网格变形**：**SDF + 一维二分法**求离散交点顶点 → **稀疏正则化最小二乘**传播交点运动 → 投影回参数几何；四个大变形网格中位**缩放雅可比最多降 1.8%**；耦合面元法 + Euler CFD 解 **44 设计变量**燃油最小化，**最优性降低两个数量级**且**全部约束满足**；使高保真气动进入伴随驱动的概念设计流程 ⭐⭐⭐
- [[2026-12-09-arXiv-2612.11782-Physics-Based-World-Model-Geotechnical-Consolidation]] — **基于物理的可执行世界模型**：持久表示维护物理状态/潜在环境/观测/动作；历史观测估计 $c_v$ + **物理一致回放**重建孔压场；**快照分支**从同初态评估多排水方案；**10% 噪声**下 $c_v$ 估计误差 **4.84%**、500 天预测 **5.04%**；闭环后环境估计 **13.22%→1.73%**、状态重建 **7.37%→1.03%**；双排水优化降广义成本 **22.2%**；**点估计重规划在隐藏世界仍略不可行**，纳入**残余参数不确定性**后 **21/21** 环境终端约束可行 ⭐⭐⭐

**⭐⭐ 量子交叉方向（探索性）**
- [[2026-12-09-arXiv-2612.13489-Variational-Quantum-CFD-Unstructured-Operators-Upwind]] — **VQA 做 CFD**：Hadamard 检验处理稠密非酉算子；**算子学习**得浅门序列；**单 ancilla 块编码**避免后选择与中途测量；翼型**面元法** + **Burgers 半隐式**；高 $Pe$ 伪振荡用**迎风偏差**抑制，流向由**前沿追踪 + 选择性读出**获得（免态层析与经典 min/max）；无噪声态矢量相对误差 **~$10^{-4}\%$** ⭐⭐⭐
- [[2026-12-09-arXiv-2612.13537-Quantum-Convection-Couette-Flow]] — **经典流场中的量子粒子**：非相对论 Schrödinger 方程**含对流项**（动量算符形式）耦合给定经典速度场；把对流-扩散视为**量子行为支撑的偏离经典描述**；平面 Couette 流详细算例 ⭐⭐

### 2026-12-08（本次收录：**63 篇**，批次 Tue 8 Dec 2026）

> 本轮 arXiv 最新批次为 **2026-12-08**（10 个分类的 new + cross 公告页确认，候选池 **400** 个唯一 ID）。与已有 **1736** 篇比对，**arXiv ID 无重叠**。
> 📌 本轮 `cs.FL` 命中 4 篇，**全部为形式语言理论**（Petri 网、3-VASS 可达性、一维元胞自动机时间对称性、Post 对应问题），**连续第 7 轮确认为误标** —— 本轮已全部剔除，`cs.FL` 建议正式从配置移除。

**⭐⭐⭐⭐⭐ LBM / 格子玻尔兹曼（谱结构问题被正面攻克）**
- [[2026-12-08-arXiv-2612.11195-Spectral-limitations-of-stiff-Darcy-forcing-in-TRT]] — **刚性 Darcy 拖曳的谱限制**：证明标准压力平衡 + 精确 Darcy 迁移率在同类修正下**与**均匀几何阻尼刚性模态**互斥**（定理级）；均匀动量因子 → $-1$ 而交错 Nyquist 模态 → $+1$；Nyquist 残差 = 均匀残差的 $2D_p/\eta$ 倍；补救 = **精确指数弛豫**（$e^{-z}$）+ **压力相容平衡** $\eta=c_s^2\,2\tanh(z/2)/z$（精确恢复迁移率，阻尼两刚性分支）；Guo 方案 $z=200$ 突然启动面通量误差 **$+94\%$ ~ $-88\%$ 振荡**；渗透率跳跃需守恒链接传递；**代码已公开**（zenodo 10.5281/zenodo.24861866）；投稿 JCP ⭐⭐⭐⭐⭐
- [[2026-12-08-arXiv-2612.10877-Curvilinear-Lattice-Boltzmann-Method-on-Uniform-and-Wall]] — **曲线坐标 + 壁面聚集 LBM**：度量高斯 D3Q27 累积量格式，**无插值精确流式**；两速率混合应力修正（度量各向同性 → 二阶矩源项 / 偏量 → 剪切松弛时间），**壁面净法向缺陷通量为零**；**冻结基底特征值分析**给出 $(a,\tau_b)$ 稳定性图：均匀网格 $\tau_{b,c}=0.74670$、聚集网格 $\tau_{b,c}=0.95362$，固定 $\tau_b=0.6$ 时 $a>0.04096$ 即失稳 —— **降低 $\tau_b$ 反而可能更不稳定**；失稳模态 **98.24%** 能量集中于内壁前两格（波长 2.069 方位格，近 Nyquist）= 数值模态非物理；同等分辨率下误差低于 Filippova-Hänel / Mei-Luo-Shyy / Bouzidi（**2.08~2.21×** 差距）；**无需质量修复**；$Re=4000$ 三维 Taylor-Couette 转捩 ⭐⭐⭐⭐⭐

**⭐⭐⭐⭐⭐ 高阶有限元 / DG（结构保持）**
- [[2026-12-08-arXiv-2612.09917-A-pressure-equilibrium-preserving-discontinuous-Galerkin]]]] — **跨临界实流体保压力平衡 DG**：扩展 Klein 定理 → 两状态**平行但不同的等压线切向 ⇒ 排除任意阶局部守恒节点 DG 的精确压力平衡**（定理级「不可能」）；解法 = **独立推进压力与总能量**（放松「压力由守恒量恢复」）；单值通量保质量/动量/总能量；**节点级双通量残差**保均匀压力与均匀速度；实流体 Grüneisen 系数耦合粘性加热与热传导到压力；单元内重分布保能量积分（仅留单一能量密度偏移）；Peng-Robinson 氮气保压力平衡到**舍入精度**，光滑剖面高阶空间收敛 + 无粘压力子系统**三阶时间精度**；密度比 **20** 的低温射流在 **>13 个流通时间**后维持剪切层卷起 ⭐⭐⭐⭐⭐
- [[2026-12-08-arXiv-2612.09711-A-comparison-of-four-variants-of-staggered-semi-implicit]]]] — **四种交错半隐式 CG-DG 变体统一代码对比**（V1/V2 交错在 Ansatz 空间，V3/V4 交错在网格上；非结构三角网格；任意空间阶）：**全离散层面**推导压力系统 → 速度离散精确无散 + 弱可压**渐近保持**（固定网格步长亦然）；相容离散 nabla → 磁场精确无散、固体极限畸变场精确无旋；**动能守恒只有 V2 在周期网格上成立**，V1/V3/V4 需 **EMAC 形式**（V3 强制要求）⭐⭐⭐⭐⭐
- [[2026-12-08-arXiv-2612.09886-Optimization-based-invariant-preservation-in-high-order]]]] — **基于优化的不变量保持**（隐-显式 LDG，gKdV）：把质量/能量/Hamilton 量守恒写成约束最小化；**闭式质量-能量修正保空间逼近阶**（不降阶）；Davis-Yin 分裂（DYS）保质量-Hamilton 量；ADMM 保三不变量；**长时积分显著减缓波幅衰减**；闭式修正仅 **+5% CPU**；**每隔若干步修正一次**即可恢复守恒（成本旋钮）⭐⭐⭐⭐
- [[2026-12-08-arXiv-2612.08743-A-polynomial-corrected-shifted-boundary-method-for-fully]]]] — **非贴合高阶势流 WSI**：多项式修正移位边界 + 谱元，**自由面/海床/全浸或部分浸没结构嵌入笛卡尔背景网格、随运动无重网格**；Nitsche-mortaring 非共形局部细化；体积分数准则单元选择 + 高阶基最优搭配；**Lagrangian 加速度势平滑力**（消除单元启停的虚假力振荡）；波浪-结构相互作用全套验证（含浅化与穿浪驳船）⭐⭐⭐⭐

**⭐⭐⭐⭐⭐ NS 正则性 / 奇异性（路线已转向「物理定位 + 构造性修正」）**
- [[2026-12-08-arXiv-2612.08050-Where-Navier-Stokes-singularities-live-and-a-minimal]] — **从物质尺度定位 NS 奇异性**：无外力奇异性把局部 Weissenberg 数 $\mathrm{Wi}=\tau_M\dot\gamma$ 推到无界，**最后一个松弛时间内速度达等温声速、粘性长度达平均自由程**；构造性修正唯一新参数 $\tau_M$；**动理学只在 $\mathrm{Wi}<0.47$ 收敛** ⇒ $\mathrm{Wi}\gtrsim1$ 无修正由分子物理固定；最简为 Ladyzhenskaya 型 $\nu(1+\tau_M^2\dot\gamma^2)$（全局正则性经典），另有动理学符号变体；分形 Burgers 与二进级联中饱和在 $\mathrm{Wi}\sim1\sim10$（峰值与分辨率无关）；Taylor-Green 涡差异 $\approx 11\tau^2$ ⭐⭐⭐⭐⭐
- [[2026-12-08-arXiv-2612.09131-Recent-AI-Constructions-of-Navier-Stokes-Singularities]]]] — **经典涡动力学视角解读 AI 奇异性构造**：Burgers 涡 → 动力学拉伸涡 → 奇异应变的演进路径；**在全局有限能量流中嵌入奇异动力学的根本困难**；三个特征（轴对称核各向异性集中 / 速度无界但空间快速收缩 / 非轴对称振荡输运动量）；**「速度与外力被同时设计」的逆问题视角**；对照 Alpöge–Buckmaster 无外力构造（计算机辅助 + 离散自相似性）⭐⭐⭐⭐⭐
- [[2026-12-08-arXiv-2612.09214-The-Navier-Stokes-equations-are-chaotic]] — **NS 确实混沌（计算机辅助证明）**：Poincaré 同伦场景；验证双曲周期轨 + 不稳定 Floquet 特征对 + 局部不稳定流形参数化 + **横截同伦连接**；**稳定化强制方法**（近似伴随 Floquet 函数 + 严格有界残差 → 逆估计 → Newton-Kantorovich）；逆估计被**重用于**不稳定丛/流形/连接轨；**无需严格积分**（高效）；二维 Kolmogorov 强迫（波数 4，$\nu=0.038$）证明存在横截花丛（敏感依赖 + 无穷多周期/非周期轨 + 正熵）；对每个 $d\ge3$ 证明一族显式光滑定常强迫的混沌 ⭐⭐⭐⭐⭐

**⭐⭐⭐⭐ 湍流建模 / 机器学习（符号支 vs 黑箱支）**
- [[2026-12-08-arXiv-2612.10832-Kolmogorov-Arnold-networks-for-RANS-turbulence-modeling-A]]]] — **KAN 后验训练 → 闭式修正**：三阶段（后验伴随训练 / 模型压缩 / 符号提取）；作用于 $k$-$\omega$ SST 的 **TKE 生成项**，**仅两个流动不变量**作输入；一个参数化周期地形训练 + 四个未见陡度地形评估，$Re=5600$；最终符号模型 = **三个单变量函数 + 11 个系数**，在未见几何给出与原 KAN 几乎相同预测；与同流程 NN 相当；**最陡地形精度下降** ⭐⭐⭐⭐
- [[2026-12-08-arXiv-2612.09393-An-elliptic-blending-Reynolds-stress-model-with-a-regular]]]] — **$\omega_0$-EBRSM**：用正则尺度变量 $\omega_0$ 取代 $\varepsilon$ → **所有湍流变量在固壁归零**（去掉 TKE 近壁耦合刚度与二次缓冲层源项）；单参数指数截止壁距映射 + 局部运动粘度 → 精确恢复粘性底层耗散极限；相对 SSG/LRR-$\omega$ **消除近壁网格敏感性**；相对 $\varepsilon$-EBRSM 细网格迭代稳定性提升、冷却超音速壁壁面摩擦漂移更小；八个标准/分离/高马赫算例 ⭐⭐⭐⭐
- [[2026-12-08-arXiv-2612.09591-Improving-an-Explicit-Algebraic-Reynolds-Stress-Model]]]] — **EARSM-PINN-NN**：底层为 $k$-$\omega$-PINN-NN；NN 仅两个输入（总剪切应力 $\tau_{tot}$、湍流粘度 $\nu_t$，按 $u_\tau$ 与壁距归一化）；$Re_\tau=10\,000$ 通道流训练 → 预测 $Re_\tau=550/5200/10000$、平板 $Re_\theta\in[2500,4500]$、二维 hill；**显著优于 Low-Re EARSM**；Python CFD + PINN/NN 脚本**全开源** ⭐⭐⭐⭐
- [[2026-12-08-arXiv-2612.08344-Accelerating-adjoint-based-sensitivity-analysis-of]]]] — **混沌流伴随敏感度加速**：稳定化推进法需先算伴随不稳定子空间；本文混合稳定化推进 + NILSS（少数模态走最小二乘、其余走推进）；**缩小 KKT 系统**同时保精度；成本：推进 $\mathcal{O}(Kn_u^2)$ vs NILSS $\mathcal{O}(4N_{iter}Kn_u^2)$；一维混沌 PDE + 三维圆柱湍流算例 ⭐⭐⭐⭐
- [[2026-12-08-arXiv-2612.09377-Geometry-Conditioned-Anchored-Branched-Transformers-for]]]] — **管道流 AB-UPT 多场代理**：632 算例（631 支持多场，527/52/52 划分，20 通道）；冻结压力-速度双专家 + 锚点 Transolver 切片注意力 + GNOT 几何专家；**作者明确声明非 CFD 替代方案**：15 个附加场仅 **6 优于**组成模型、2 持平、7 更差；融合 $R^2$ 密度 0.974 / 壁距 0.867 / 湍流粘度 0.698，**Y 速度仅 0.254**；壁面剪切 Z 与摩擦系数**负分**；需分组留出与模块消融 ⭐⭐⭐⭐
- [[2026-12-08-arXiv-2612.08616-SuspensionNet-Inferring-Hidden-Concentration-and-Stress]]]] — **SuspensionNet（PINN）**：双网络（速度 + 浓度）+ 修正悬浮液平衡模型联合约束；血液流应用（红细胞比容 = 颗粒体积分数）；局部浓度被隐去时浓度重建误差 **0.30%~5.28%**；壁面提升指数误差 **0.027%~0.524%**；60 次噪声实验（达信号标准差 10%）仍亚百分之一；瞬态（压力斜坡/脉动）浓度误差 2.34% / 1.89% ⭐⭐⭐⭐
- [[2026-12-08-arXiv-2612.09171-Quantum-inspired-symbolic-regression-of-flapping-foil]]]] — **三段式通用定律发现**：SR 只提候选 → **量子启发进化算法（QIEA）**在跨实验室评分 + 物理约束下选项 → **QUBO 精确固定常数**；1776 个推力值 / 11 个实验室 / $Re=500\sim4\times10^4$；设计数据上**精确复现** Garrick 与 Gordillo 公式（纯 SR 不能）；20/20 次运行落在穷举最优一个标准误内，**只评估 0.27% 候选**；$C_T=s\,C_T^G-C_{D0}-2\langle\sin^2\theta\rangle$（$s=0.75$ 最鲁棒）；Nektar++ 2D 验证 $s=0.72\pm0.03$，**$s$ 随 Re 从 0.44 ($Re{=}500$) 升到 0.83 ($Re{=}32\,000$)**；3D 展向差 <0.4% ⭐⭐⭐⭐

**⭐⭐⭐⭐ 降阶模型 / 能量收支**
- [[2026-12-08-arXiv-2612.10711-Operator-inference-reduced-order-model-for-two-phase-free]]]] — **VOF 双相自由面流算子推断 ROM**：密度/粘度对体积分数**仿射** ⇒ 连续方程在体积分数与速度上是**至多三次多项式** ⇒ ROM 结构可由原方程直接导出（线性+二次+三次项耦合）；三次项致未知系数远超样本数 → **对偶形式**求解（规模只依赖快照数）；olaFlow 快照训练，参数化二维波浪水槽 + 含桩三维波浪池；插值误差小，**加速 2~4 个数量级** ⭐⭐⭐⭐
- [[2026-12-08-arXiv-2612.09523-Energy-conservation-and-wave-decay-transfers-in-an]]]] — **Eulerian-Doppler 波流模型精确局地能量守恒**：能量密度 = 流能 + 本征波能 + **相互作用能 $I_E=\mathbf{u}\cdot\mathbf{p}$**；波衰减损失的能量按 **$\sigma-\mathbf{k}\cdot\mathbf{s}$**（非完整 $\sigma$）分给未解析运动；相互作用能还使力做功 = **Lagrangian 流 $\mathbf{v}=\mathbf{u}+\mathbf{s}$** 形式 ⇒ **可作波流模型能量收支审计工具** ⭐⭐⭐⭐

**⭐⭐⭐⭐ 浅水 / 形态动力学 / 波浪**
- [[2026-12-08-arXiv-2612.11443-A-hierarchical-linearised-Riemann-solver-for-the-shallow]]]] — **分层线性化 Riemann 求解器**：按水动力学/形态动力学**波速层级**组织；界面先解固定床浅水 Riemann 问题选状态 → 线性化全耦合系统 → 仅用线性化特征值解线性问题 → 路径守恒涨落 + **通量形式精确求值** ⇒ **水与泥沙守恒到机器精度**；静水重构 ⇒ **保静湖**；容纳一般底载闭合（含阈值）；泥沙输运消失时退化为固定床浅水；二维光滑基准 **二阶同等床面精度、算时少约 40%**（对比最快的 DOT 实现）⭐⭐⭐⭐

**⭐⭐⭐⭐ 燃烧 / 爆轰**
- [[2026-12-08-arXiv-2612.08497-Morphology-of-Three-Dimensional-Wedge-and-Cone-induced]]]] — **3D 氢-空气斜激爆轰形态**：AMReX-Combustion **PeleC** + AMR + **9 组分 21 反应**；楔形与锥形均呈**五区**（贴附斜激波 OSW / 平滑 ZN-D 型 ODW / 拟胞区 / 不规则胞区 / 规则胞区）；右行横波区分三边拟胞与四边以上不规则胞；$t=3.5\ \mu$s 时楔形 OSW 短约 4 倍（0.08 vs 0.32 cm）、ODW 角更陡（$25.12^\circ$ vs $10.0^\circ$）、爆轰后温度高约 200 K、峰值体积热释放率高 3 倍 ⭐⭐⭐⭐
- [[2026-12-08-arXiv-2612.08830-Speed-selection-of-Chapman-Jouguet-and-overdriven]]]] — **CJ / 弱过驱动爆轰速度选择**：Rayleigh 线在 CJ 点与 Hugoniot **相切** ⇒ 激波面**只在二阶过驱动**、声速点二阶丢失；两时间尺度 + 两尾流区（内区 $\varepsilon\lambda$ 受迫 Burgers，外区 $\lambda$ 延迟线平均化 + 互相关源 Burgers，Hamilton 特征线）；长期 CJ 态 = 通过势能全局极大点的**分界轨**；临界过驱动 $\sim\varepsilon^2$ 以下速度严格 = CJ 速度；燃料涨落**先减速后加速**（$\tfrac{3}{32}\mu^3\varepsilon^2R(0)$）⭐⭐⭐⭐
- [[2026-12-08-arXiv-2612.08950-Impulse-response-of-a-laminar-conical-flame-with-fully]]]] — **层流锥形火焰冲激响应**：单/双频 20~160 Hz（$St=0.66\sim5.25$）；**塞流对流模型在所有频率失效**，充分发展 **Poiseuille** 运动学模型到 $St\approx1.5$ 可用；冲激响应含**两个时滞 + 早期负瓣**（平坦火焰底部）；带物理约束 DDE 拟合单频至 45 Hz → 预测双频误差 10% 内；**实验只定出三角部分形心 9.0 ms，两时滞不可分离**（须固定为运动学值）；留出频率误差 3.1% (35 Hz) / 6.4% (45 Hz) / 15% (20 Hz)；$St>2.8$ 全部模型失效 ⭐⭐⭐⭐

**⭐⭐⭐⭐ 多相流 / 界面 / 微流控**
- [[2026-12-08-arXiv-2612.11544-A-matrix-free-differentiable-framework-for-soft]]]] — **柔体 EHL 可微框架**：FFT 边界元（弹性）+ 有限体积（润滑）耦合，统一 3D 瞬态撞击 / 载荷控制滑移 / **弹性 Leidenfrost**；**带压力分裂的隐式运动学格式保证正能量耗散**；自适应几何多重网格 + **Haar 细节分裂**；GPU + 自动微分 ⇒ **单块 NVIDIA B200 上 2.68 亿自由度**；支持梯度优化与形状优化 ⭐⭐⭐⭐
- [[2026-12-08-arXiv-2612.10033-Imbibition-driven-ring-formation-colloidal-droplets-on-a]]]] — **渗吸驱动的环状沉积**（区别于 coffee-ring）：薄膜理论 + 二维 Richards 方程力学耦合；**流动只从接触线附近窄注入层渗入**，向外流动发生在**液滴内部**把胶体输运到接触线成环；两套匹配渐近（接触线内边界层 + 外自相似剖面）；书法墨水 + 和纸桌面实验验证 ⭐⭐⭐⭐
- [[2026-12-08-arXiv-2612.11189-Beyond-concentration-polarization-in-ultrafiltration]]]] — **超滤相分离与迟滞**：Flory-Huggins + 平方梯度；两族稳态（**极化态** vs **凝聚态**）并存于双值点/旋节线界定的通量窗口 ⇒ **迟滞环且无不可逆性**；恒通量下表现为**跨膜压跳变**，恒压下**通量降至饱和的「封闭通量」**（推广凝胶极化律，常数由溶解度定）；**部分截留率防止凝聚**（低截留时任何通量都不该出污层）；$\gamma$-晶蛋白阈值低于数个 $\mathrm{L\,m^{-2}\,h^{-1}}$、压力跳变约 **0.25 bar** ⭐⭐⭐⭐
- [[2026-12-08-arXiv-2612.09918-Flow-Invariant-Programmable-Concentration-Waveforms-via]]]] — **流不变微流控波形发生器**：十字交叉结水动力门控 + 对称被动混合，共同调节供给/门控流并**保持总流量恒定** ⇒ 独立控制脉冲幅度/时长/间隔；**外部控制器离散时序量化被色散放大** ⇒ 主导下游方差（幅度噪声近基线 4 倍）；无误码 **8-CSK 至 0.59 bit/s**（$0.98$ bit/s 有 ISI）；三参数输运模型（门控方程 + Taylor-Aris 色散）仅用孤立脉冲标定；**免训练单抽头 DFE 使符号错误降近 9 倍**；外推 10 cm 给出闭式时序规则 ⭐⭐⭐⭐
- [[2026-12-08-arXiv-2612.08278-Interfacial-like-instabilities-in-plane-Poiseuille-flow]]]] — **胶束溶液的界面式不稳定**：RRM-R（可逆断裂-融合刚性棒）；**重入构造曲线**（剪切应力对剪切率多值）；**剪切应力的空间依赖性允许解在稳定分支间跳变** ⇒ 形成伸长取向区与近平衡区的**非平衡界面**（形似三层粘度分层流）；粘度失配 + 法向应力跳变驱动 ⇒ **手指状**结构（短波）与**蘑菇状**（长波，类似核心-环隙牛顿流）；初始失稳本质 2D ⭐⭐⭐⭐

**⭐⭐⭐ 动理学 / 多相输运**
- [[2026-12-08-arXiv-2612.11553-Decay-of-pressure-fluctuations-in-the-hard-sphere]]]] — **硬球压力涨落衰减**：非独立同分布硬球中压力矩围绕共同均值涨落；小涨落以**线性速率**（与幅度无关）阻尼，速率 = 常规 Boltzmann 应力阻尼率的 **5/6** ⇒ 解释低马赫下可压缩流的某些行为 ⭐⭐⭐
- [[2026-12-08-arXiv-2612.08057-Effects-of-Solid-Solid-Collisions-on-Alumina-Particle]]]] — **DSMC 固体火箭尾羽流氧化铝弥散**：气-固（Burt + 同步模型混合）+ **固-固硬球碰撞**；**固-固碰撞使弥散角从 $19.4^\circ$ 增至 $48.7^\circ$**（同入口条件）；速度差异促碰撞、尺寸差异放大速度变化；**尺寸类离散数本身是数值参数**（类数越多弥散越大）；大质量中位直径分布 ⇒ $86.2^\circ$ 且**部分颗粒上游运动**（撞击风险）⭐⭐⭐
- [[2026-12-08-arXiv-2612.09293-Mean-Field-Error-Bounds-for-Random-Batch-Particle-Systems]]]] — **随机批次粒子系统误差界**：批大小 $\sim N^{\rho}$、分批间隔 $\sim N^{-\nu}$，$\omega=\min\{1,\rho+\nu\}$；$0<\beta<\omega/d$ 且 $0<\alpha<(\omega-(d-2)\beta)/2$ ⇒ 最大轨迹误差以任意高代数概率 $\le N^{-\alpha}$；覆盖任意 $d\ge2$ 的牛顿/屏蔽牛顿力；有配套 Lean 项目 ⭐⭐⭐
- [[2026-12-08-arXiv-2612.09142-Vanishing-viscosity-rates-via-the-nonlinear-adjoint]]]] — **非局部消失黏性收敛率**：非对称稳定核（阶 $2s\in(1,2)$）下建立**非局部 Bochner 恒等式**（不需核对称）；恢复一致收敛率；**Lebesgue 空间收敛**靠临界可积性阈值处 weak-type 估计 + 对偶论证；速率（含对数修正）最优且**不依赖核的各向异性** ⭐⭐⭐

**⭐⭐⭐ 实验 / 工程诊断**
- [[2026-12-08-arXiv-2612.08391-Intermittency-of-turbulent-inflow-persists-in-short-lived]]]] — **风机载荷的间歇性**：超统计扩展**保持二阶统计量不变**（区别于既有非高斯模型）；10 MW 风机：**损伤等效载荷 +1~2%**，短时极端事件**频繁 20~30%**（塔底前后向弯矩达 +40%）；事件尺寸分布可由**湍流强度高约 2 个百分点**（高一档 IEC 类别）等效匹配；机理为 $\tau\lesssim3$ s 尺度上的持续间歇性（旋转系速度相关函数首个极小值），**转子越大越低估** ⭐⭐⭐
- [[2026-12-08-arXiv-2612.08060-On-the-bi-stable-wake-transitions-of-a-rectangular-base]]]] — **Ahmed body 尾迹双稳态**（壁面解析 LES，$Re=2.1\times10^5$）：P/N 两态对应底面压力梯度正/负垂直分量；**降低底面动量者（支撑尾迹、静止地面边界层）促 P 态**，**移动地面平直流线促 N 态**；偏航下**支撑的存在似为触发双稳态的必要条件**；提出带湍流背景的分岔框架 ⭐⭐⭐
- [[2026-12-08-arXiv-2612.08740-Explicit-Corrections-for-Finite-Viscosity-and-Ambient-Gas]]]] — **振荡液滴法 Lamb/Rayleigh 公式修正**：真空 Lamb 公式对金属**低估粘性 1~2%**、液态氧化铝约 **8%**；常压 Ar/He 使金属阻尼率上升 1.8~4.5%（Si 达 30%）⇒ **两偏差方向相反、必须同时修正**；闭式修正后金属残余误差 $\le0.3\%$，进一步受**有效气体温度**限制 ⭐⭐⭐
- [[2026-12-08-arXiv-2612.11538-Contributions-to-Numerical-Treatment-of-Thermodynamic]]]] — **数据驱动力学的可容许性强制**：逐点不等式约束（Lagrange 乘子）+ 互补条件；扩散问题通量-梯度内积**非正**、线性弹性应力-应变收缩**非负**；inf-sup 稳定混合有限元离散；**Newton-Uzawa vs PDAS** ⇒ PDAS 约束施加**远更准确高效**，能从含噪/部分违约数据集恢复可容许场 ⭐⭐⭐
- [[2026-12-08-arXiv-2612.09058-Torus-bubble-for-three-immiscible-fluids]] — **三种互不相溶流体即可实现环面气泡**（此前高亏格泡团几何都复杂）；给出简洁构型描述 ⭐⭐⭐

**⭐⭐ 理论 / 数学分析（21 篇 `math.AP` 等）**

代表性条目（完整 63 篇见 [[2026-12-08-daily-search-report]]）：

- [[2026-12-08-arXiv-2612.09662-Blow-up-criteria-in-anisotropic-Lebesgue-spaces-for-the]]]] — **NSE–LL–DMI 系统三类压力相关爆破判据**（各向异性 Lebesgue 空间，含对数精化与端点情形）；主类：$\frac{2}{\kappa}+\frac{1}{p}+\frac{1}{q}+\frac{1}{r}=2$（$2\le p,q,r\le\infty$），次类 $=3$，第三类 $\partial_3P$ 型 ⭐⭐⭐
- [[2026-12-08-arXiv-2612.10536-Non-uniqueness-from-the-rest-state-for-the-compressible]]]] — **可压 NS 从静止态的非唯一性**：对每个有限 $T$ 与 $(s,p)$（$0\le s<1$、$1\le p<2/(1+s)$）构造**可数无穷族**分布解 ⭐⭐⭐
- [[2026-12-08-arXiv-2612.10078-The-Stability-and-Uniqueness-of-the-Power-Law-Vortex]] — **幂律涡稳定性与唯一性**：构造显式有界可逆相似变换把线性化化为**常系数导数 + 标量移位**；确定精确谱与增长界、给出显式半群（回答 Vishik 的问题）；唯一性：$0<\alpha<2$ 时重整化弱解的扰动属 $L^\infty(0,T;L^1\cap L^p)$（$\max(2/(3-\alpha),1)<p<\infty$）则必保持幂律涡；**推广到单符号非增径向涡** ⭐⭐⭐
- [[2026-12-08-arXiv-2612.10322-Finite-time-blow-up-for-axisymmetric-Euler-equations-with]]]] — **带旋轴对称 Euler 有限时间爆破**：对任意光滑无旋轴对称初速构造环量 $\Gamma_0$ 使解有限时间爆破 ⭐⭐
- [[2026-12-08-arXiv-2612.10408-Stability-of-the-3D-Boussinesq-equations-with-horizontal]]]] — **三维 Boussinesq 稳定性**：单方向水平热扩散即足以（全空间、水平粘性） ⭐⭐
- [[2026-12-08-arXiv-2612.09324-Low-Mach-number-limit-for-large-data-solutions-of-the]]]] — **旋转可压 NS 低马赫极限**：固定角速度足够大时，不可压部分**无损导数**收敛到旋转不可压 NS（临界空间 $\mathbb{B}^{1/2}_2\cap\mathbb{B}^{3/2}_2$），声学变量 $\to0$；高频用频率包络法保证尾项一致小 ⭐⭐
- [[2026-12-08-arXiv-2612.08108-Nonlinear-concentration-and-optimal-affine-pressure]]]] — **双参数双曲松弛 NS**：加权初能量 $I_\delta\le m_T\sqrt\delta$ 下存在性 + 线性修正能量界；**最优仿射压力恢复判据 $\rho_\delta=o(\delta^{3/4})$**（$O(\delta)$ 处为 $H^{1/2}$）；下界用两个初始不相交螺线包 + 平行四边形恒等式 + 电报波构造 ⭐⭐
- [[2026-12-08-arXiv-2612.08532-On-the-inviscid-limit-for-incompressible-axisymmetric]]]] — **圆柱外无粘极限**：Navier 滑移边界 + 轴对称带旋初值（$\|ru_{0\theta}^\nu\|_{L^\infty}=O(\sqrt\nu)$）⇒ 收敛到**无旋**轴对称 Euler 弱解；难点在归一化涡量壁面值与轴向速度的耦合（De Giorgi + Giaquinta 迭代闭合） ⭐⭐
- [[2026-12-08-arXiv-2612.09465-Exponential-stability-of-three-dimensional-compressible]]]] — **可压向列型液晶流指数稳定**：有界单连通域 + Navier 滑移 + Neumann director；相对能量与 $\|\nabla u\|,\|\nabla^2 d\|$ 以 $\le Ce^{-ct}$ 衰减（**含真空态**）；密度沿粒子轨迹指数趋于均值 ⭐⭐
- [[2026-12-08-arXiv-2612.09845-Stability-of-viscous-shocks-in-planar-non-isentropic]]]] — **非等熵辐射 MHD 粘性激波稳定性**（半直线、大初始扰动、绝热无滑移壁）：弱外向快 Lax 激波附近强解整体存在唯一；线性/二次接触时 $L^2$ 误差时间一致有界；**三次接触时不存在这样的平移** ⭐⭐
- [[2026-12-08-arXiv-2612.10248-Linear-Hadamard-ill-posedness-of-the-3D-free-boundary]]]] — **三维自由边界理想 MHD 线性化的 Hadamard 不适定性**（旋转平衡点） ⭐⭐
- [[2026-12-08-arXiv-2612.10397-Viscous-Asymptotic-Profiles-and-Global-Dynamics-of-Piston]]]] — **活塞驱动球激波**：对每个给定活塞速度与足够大初半径构造 NSF 解的光滑逼近与全局动力学 ⭐⭐
- [[2026-12-08-arXiv-2612.09336-Two-Growing-Modes-and-Intersecting-Spectral-Figure-Eights]]]] — **两层水波的谱 8 字**：表面模与内部模可同 Floquet 指数增长；纯重力 + 等 Bernoulli 偏移时上深度超阈值即开放不稳定带；内部带可为单流体深水带的任意正倍数；**张力中性值附近开不稳定区间** ⭐⭐
- [[2026-12-08-daily-search-report]] — **本轮完整报告**（63 篇全表 + 技术观察 + 落地优先级清单）

**方法论观察**：本轮 3 篇 LBM/DG 论文（`2612.11195`/`2612.10877`/`2612.09917`）的共同点是**先做线性/谱/定理级分析，再谈修正** —— 结论多为「在给定约束下不可能」，因而修正方案的改动量极小（`2612.11195` 仅需改拖曳弛豫与平衡态压力系数两处）。与「用调参掩盖结构问题」的常见做法形成对照。

---

### 2026-12-04（本次收录：**10 篇**，批次 Fri 4 Dec 2026）

> 本轮 arXiv 最新批次为 **2026-12-04**（列表页确认；API `published` 滞后）。`physics.flu-dyn` 19 条 + `physics.comp-ph` 24 条 + `math-ph` 63 条 + `math.NA` 40 条。与已有 1151 篇比对，**arXiv ID 无重叠**。

**⭐⭐⭐⭐⭐ 数值方法 / 高阶 CFD**
- [[2026-12-04-arXiv-2612.04665-JFNK-Flux-Reconstruction-Implicit-GPU]] — GPU 高效**隐式高阶 FR**（PyFR）：JFNK + 右预条件 GMRES + 块 Jacobi；**混合精度 FP16**（预条件子应用时间 ↓~3×）+ **K-Means 聚类单元局部 Jacobian**（唯一块 $N → K$）；相对显式 RK45 **最高提速 2.9×**（SD7003）/ 2.5×（NACA0021 60° 深失速）；**精度零退化**；反直觉：**单级梯形法优于所有多级 ESDIRK**（366 s vs 868 s）；$p=4$ 六面体 → 单元块 **625×625**，$10^5$ 单元 ≈ **2.2 TB** ⭐⭐⭐⭐⭐

**⭐⭐⭐⭐⭐ 基准测试**
- [[2026-12-04-arXiv-2612.04673-Sloshing-Benchmark-VOF-SPH-Codes]] — **7 机构 6 代码晃动基准**（4×FV-VOF + 2×SPH；Star-CCM+/AQUAgpusph/AlphaFlow®/Basilisk/OpenFOAM×2/δ-LES-SPH）；液氢储运背景；远离共振 **nRMSE ≈ 5%**，近一/二阶自然频率最优仅 **~10%**；敏感度排序 **力 < 质心位移 < 自由液面高度**；撞击飞溅中数值界面比实验更完整；网格无关性 <1%（UCT）→ >20%（DLR/UKRI）；已发表于 *Computers and Fluids* 324 (2027) 107351 ⭐⭐⭐⭐⭐

**⭐⭐⭐⭐ 湍流 / 相干结构**
- [[2026-12-04-arXiv-2612.05864-Purely-Elastic-Turbulence-Narwhals-Pipe-Flow]] — **纯弹性湍流的 "narwhal" 相干结构**：sPTT + Dedalus 谱法 + 线性稳定性 + DNS；**Re=10⁻² 极限下 narwhals 在层流严格线性稳定时也会自发出现**（不稳定性非必要条件）；长管局域化且**抗完全三维扰动**；湍流组织 = **结构间相对集体运动**；3D 长管 **32,768 核 × 168 h** ⭐⭐⭐⭐

**⭐⭐⭐⭐ 多孔介质 / 钝体绕流**
- [[2026-12-04-arXiv-2612.05499-Porous-Triangle-Vortex-Shedding-Onset]] — **多孔三角柱涡脱落起始**：单域 Darcy–Brinkman–Forchheimer + QUICK + Heun + 变系数 AMG；**出血流"从哪出"与"出多少"同等重要**；顶点朝下游 30° **多通过 5.4× 流体却延迟更小**（0.7% vs 20.5%）；$\mathrm{Da}^*=K/(LD)$ 在 $\theta\ge60^\circ$ 时两朝向一致（1.4% 内）；全为 **von Kármán 型 Hopf 分岔** ⭐⭐⭐⭐

**⭐⭐⭐⭐ 颗粒流动 / 闭合关系**
- [[2026-12-04-arXiv-2612.05258-Spherocylinder-Drag-Lift-Torque-Closures-IBM]] — **首个自由运动棒状粒子（长径比 4）PR-CFD 闭合**：锐利 IBM（Deen 二阶 ghost-cell + 表面应力积分）+ MINMOD + BiCGSTAB2/MueLu AMG；**阻力 ∝ $\sin^2\theta$**，升力/俯仰力矩 ∝ $\sin\theta,\cos\theta$ 混合；取向呈**随机 + 60° 轻微偏好**；给出涨落**积分时间尺度**以建随机模型 ⭐⭐⭐⭐

**⭐⭐⭐⭐ 孔隙尺度渗流 / LBM**
- [[2026-12-04-arXiv-2612.04790-LBM-Pore-Scale-Infiltration-Polydisperse]] — **三维自由表面 LBM**（D3Q19+BGK+Guo forcing+VOF）：**双指数模型**（$R^2$ 0.916→**0.997**）；**$\tau_1$ 看毛细/界面**（含表面张力时随粒径减小，否则几乎无关）、**$\tau_2$ 看孔隙几何**；DEM 重力沉降生成真实堆积；**时间分辨渗流测量可补充准稳态流量表征** ⭐⭐⭐⭐

**⭐⭐⭐ 活性物质 / 主动湍流**
- [[2026-12-04-arXiv-2612.06001-Active-Turbulence-Chirality-Alignment]] — **手性 vs 对齐产生主动湍流**：二维连续介质极性流体动力学（**无溶剂动量输运**，动量耗散到基底）；机制链 = 集群 → 密度不均匀 → 动态分选 → 界面剪切 → **涡旋成核** → 多尺度重组；相图 4 区；**低 Re 湍流**；$\ell_\Omega=v_0/|\Omega|$ ⭐⭐⭐

**⭐⭐⭐ 界面 / 匹配渐近**
- [[2026-12-04-arXiv-2612.06000-Coalescence-Mean-Curvature-Flow]] — **平均曲率流驱动的液滴并合**：**三尺度匹配渐近**（尖端 $r_c$ / 桥 $r_0$ / 液滴 $R$）给出**完整形状解**与 $r_0=(3\pi t)^{1/3}$；**二维三维指数、前因子、形状渐近等价**；数值跨近四个数量级塌缩；有效范围 $r_0/R<0.1$ ⭐⭐⭐

**⭐⭐ 多相流 / 实验**
- [[2026-12-04-arXiv-2612.04391-Bubble-Coalescence-Asymmetric-Wall]] — **非对称壁面约束下的气泡并合**（实验）：壁面附着泡 + 毛细管固定泡，**初始接触取向可精确控制**；三阶段划分；早期桥增长遵循**惯性-毛细 $t^{1/2}$**；**毛细波抵达壁面驱动接触线运动**；发现**复合振荡** ⭐⭐

**⭐⭐ 量子计算 / LBM**
- [[2026-12-04-arXiv-2612.05814-Quantum-Hardware-LBM-Measurements]] — **量子硬件上的 LBM 测量实验**（QOSSLBM）：D2Q9 线性声学；寄存器宽度 $8+2\log_2 N$（4×4→12 比特，128×128→22 比特）；6 后端（IBM `ibm_boston` / IQM Emerald / Quantinuum H2-1 等）；**无参数方差模型**预测散射误差仅 **0.3%**；退极化噪声"向下偏"方向被全部含噪后端证实 ⭐⭐

**方法学观察**：① **不确定性量化取代精度竞赛**（晃动基准、多孔钝体、JFNK 聚类均以"误差刻画"而非"更准"为核心）；② **可复用基准 > 新方法**；③ **降维/降精度/聚类成为高阶隐式 CFD 标准武器**，三者收益正交且需**总步数**而非单步时间衡量；④ **几何非对称性成为独立控制参数**（顶点朝向 / 接触纬度）；⑤ **显式 vs 隐式成本平衡被量化**（多级高阶隐式收益被每级 Newton–Krylov 成本抵消）。

---

## 2026-11

### 2026-11-08（本次收录：**9 篇**，批次 Fri 6 Nov 2026；周末 arXiv 不发布新批次）

> ⚠️ **跨批次去重发现**：本轮初筛命中 30 篇，其中 **21 篇已在 11-06 / 11-07 入库**（`cs.FL` 0 篇）。已删除全部重复笔记，仅保留 9 篇真正新增。**建议把去重逻辑固化进流程**（见报告内 `dedup.py` 建议代码）。

**⭐⭐⭐⭐⭐ 动力学理论**
- [[2026-11-08-arXiv-2611.07999-Hypocoercivity-for-a-thermostatted-Boltzmann-equation]] — 恒温器 Boltzmann **谱隙上下界**；识别**亚 hypoelliptic** 参数区（谱隙幂律退化至零，宏观流体极限失效）；谱隙 ∝ Kn²；**可用作 kinetic 求解器数值耗散的「安全阈值」** ⭐⭐⭐⭐⭐

**⭐⭐⭐⭐⭐ AI for CFD（可信度范式）**
- [[2026-11-08-arXiv-2611.07387-Projection-based-segregated-iterative-and-multi-stage-physics-informed-neural-ne]] — **投影解耦 + 多阶段课程** PINN 求解不可压 N-S；速度-压力分块迭代；Re=10⁴ 圆柱绕流 L2 误差 **~1%**、卡门涡频误差 **<3%**；训练快 2-5× ⭐⭐⭐⭐⭐
- [[2026-11-08-arXiv-2611.07231-Efficient-Projection-Based-Reduced-Order-Modeling-for-Computational-Fluid-Dynami]] — **多保真基 + Galerkin 投影** ROM；同等高保真样本下气动系数误差低 **2-5 倍**；评估提速 **3-4 个数量级**（3-4 个数量级）⭐⭐⭐⭐
- [[2026-11-08-arXiv-2611.07458-Physics-informed-latent-conditional-flow-matching-for-generative-modeling-of-gra]] — **物理信息潜空间流匹配**生成连续流场；连续性 + 摩擦边界软约束；DEM 真值 L2 误差 5-10%；推理提速 **4-5 个数量级** ⭐⭐⭐⭐

**⭐⭐⭐⭐ 海洋 / 大气观测**
- [[2026-11-08-arXiv-2611.07969-Estimating-Vertical-Ocean-Velocity-from-Horizontal-Currents-Linear-and-Depth-Con]] — **深度条件化**共享网络反演垂向流速；单网络覆盖全剖面；RMSE 显著优于线性模型与 OI；32 页 14 图 6 表 ⭐⭐⭐⭐
- [[2026-11-08-arXiv-2611.08148-Detecting-Weather-Fronts-from-Satellite-Observations-What-Does-Reanalysis-Add]] — 卫星锋面检测；ERA5 作伪标签弱监督；再分析提高完整性但**削弱弱锋面** ⭐⭐⭐⭐
- [[2026-11-08-arXiv-2611.07910-Inertial-sub-range-detection-and-characterization-for-ground-layer-turbulence-at]] — 望远镜台址**地面层湍流惯性子区**分离（scintillometer + 多层超声风速塔）；占视宁度 **30-50%** ⭐⭐⭐⭐

**⭐⭐⭐ 双曲守恒律 / 统计物理**
- [[2026-11-08-arXiv-2611.08292-Overcompressive-shocks-in-a-2times2-hyperbolic-system-of-conservation-laws]] — 2×2 双曲系统**过压缩激波**允许条件（特征场退化）；完整波型相图；标准捕捉格式在此失效 ⭐⭐⭐
- [[2026-11-08-arXiv-2611.08038-The-stochastic-Ginzburg-Landau-equation-with-harmonic-potential-in-the-full-subc]] — 随机 GL（模型 B）**亚临界区完整解析解**；临界点**对数修正**（长期未决）；与 MC 定量一致 ⭐⭐⭐

**方法论观察**：3 篇 AI 论文同属一范式 —— **把物理结构编入求解器/模型本身，而非事后修正**（投影法入 PINN、Galerkin 入 ROM、守恒律入生成模型）。配合谱隙阈值，共同主张「可信度来自结构性保证，而非拟合精度」。

---

### 2026-11-07（本次收录：12 篇，批次 Thu 5 Nov 2026 残余；周末 arXiv 不发布新批次）

**⭐⭐⭐⭐⭐ 湍流建模 / 数据驱动闭合**
- [[2026-11-07-arXiv-2611.07582-BKAN-Bayesian-Reynolds-stress]] — **首次把「可解释性」与「可信不确定度」放进同一个 RANS 闭合**；KAN 边函数=可学习样条（可符号蒸馏）+ 张量基硬约束不变性/对称/无迹 + realisability 仅软正则；局部重参数化使样条输出本身为高斯；Periodic hill RMSE **0.046±0.001**，BKAN ECE **0.06** vs 宽 BNN 0.13（容量↑精度不变但校准变差）；⚠️ **几何外推下过度自信**（epistemic 增大但不足以覆盖误差，under-coverage）⭐⭐⭐⭐⭐

**⭐⭐⭐⭐⭐ 数值方法 —— 预条件与刚性求解**
- [[2026-11-07-arXiv-2611.08402-hybrid-PIC-preconditioned-quasi-Newton]] — **混合 PIC 隐式能量守恒 + Hall-MHD 物理预条件子 + 解析质量矩阵(AMM)**；Krylov 迭代 **357→~6**，前 25 步每步时间 **↓186×**（vs 未预条件 JFNK）；AMM 仅 4 值/节点且**无粒子循环**、**不破坏守恒性**；显式需 **40× 更小步长 + 9× 墙钟**才达同等能量误差；容差 $10^{-13}$ 下能量到舍入、动量到 $10^{-9}$（Alfvén 单位）；WarpX/AMReX 实现 ⭐⭐⭐⭐⭐
- [[2026-11-07-arXiv-2611.08429-Stokes-preconditioning-Radau-IIA-weighted-DG]] — 时间依赖 Stokes 的 **FOV 等价预条件子**，常数**与粘性/步长/网格无关**；**可直接抄的 Radau IIA 权重表**（2 级 0.51216588/0.11995468；3 级 0.29272466/0.29076228/0.04863362）；$C_r$ 的 $\lambda_{\min}$ 表显示 **$s\le7$ 用 $\hat W=W$ 即可，$s\ge8$ 转负需另选**；块对角（每级一块）；NGSolve+NETGEN+ngsxfem ⭐⭐⭐⭐⭐

**⭐⭐⭐⭐ 自由表面 / 多孔介质**
- [[2026-11-07-arXiv-2611.07360-energy-conserving-shallow-water-capillary]] — 浅水+毛细**完全离散能量守恒**：缩放深度梯度增广（二次毛细能→凸熵）+ 能量守恒两点通量 + SBP + CN 型时间离散；**非分裂**双曲/毛细（既有分裂格式尚无严格证明）；二次模型二阶、非线性趋近二阶；能量到机器精度；步长由**双曲 CFL** 决定（不受色散限制）；液态金属包层动机 ⭐⭐⭐⭐
- [[2026-11-07-arXiv-2611.08169-semi-implicit-shallow-water-sphere]] — 球面浅水二阶半隐式投影：DG-upwind SSPRK3 + $H(\text{div})$ 一致隐式 + hybridisation；**三步对称分裂**（显式半步→完整对流步→隐式半步含投影）保二阶；稳定性**仅受对流 CFL 约束**，超限可**子循环且不增隐式求解**；Williamson 5 / Galewsky 斜压不稳定；Courant~1（2 子循环）；Firedrake ⭐⭐⭐⭐
- [[2026-11-07-arXiv-2611.08276-HVEM-Richards-variably-saturated-flow]] — Richards 方程**质量守恒混合 VEM**：仅节点水头为全局自由度，单元内凝聚 Darcy 通量（无散部分+特定线性散度场）→ **逐单元水量平衡恒等成立**（任意迭代/任意步长）；**无需稳定化参数**（无散场取按旋转排序的调和多项式，给出参数个数闭式规则）；**Kirchhoff 平均传导率**→静水平衡与重力排水任意网格精确；单元算子全化边界积分；分层边坡 cut grid 用 **40% 节点**达均匀网格 2 倍加密精度 ⭐⭐⭐⭐

**⭐⭐⭐⭐ 高维动理学 / 低秩**
- [[2026-11-07-arXiv-2611.07107-low-rank-Vlasov-6D]] — **首个以 PDE 物理可观测量（而非纯矩阵量）驱动秩选择**的 HPC 低秩自适应策略；三种判据 `df`/`ef`(电场)/`ee`(电场能量)；升秩则**拒绝当前步并重启**；只存 rank $r$ 对象、GPU 友好；对比自适应 BUG：**内存更省、墙钟 ↓**（GPU 上积分 452→373 s）；线性/非线性 Landau 阻尼、两流、峰尾不稳 ⭐⭐⭐⭐
- [[2026-11-07-arXiv-2611.07364-APTNN-high-field-kinetic]] — 3D3V 高场动理学（VPFP）的**渐近保持张量神经网络**：CP 分解且**残差保持分解形式**→高维损失积分可按维求值（成本**指数→多项式**）；**增强 AP loss 加入一阶矩方程**直接约束极限通量闭合；3D3V 多随机输入**单 GPU 训练 <30 min** ⭐⭐⭐⭐

**⭐⭐⭐ 理论 / 其他**
- [[2026-11-07-arXiv-2611.07981-SSP-bound-RK-AI-assisted-proofs]] — 非负系数 RK 三定理：**二阶隐式 SSP 系数 ≤ 2s（锐）→ 全隐式相对 DIRK 无优势**（解决 Ketcheson-Macdonald-Gottlieb 猜想）；**三阶 + 非负系数 → 不可能代数稳定**（排除性判据）；AI 发现 **SSP Butcher 矩阵 ↔ phase-type 分布**关系 ⭐⭐⭐
- [[2026-11-07-arXiv-2611.06945-dissipative-spin-hydrodynamics]] — 完美自旋流体动力学的耗散扩展；能量-动量张量**反对称部分**两重效应（自旋张量源项→自旋-轨道交换；进入能量/线动量守恒律）；IS 动力学趋向局部平衡**先过 NS 区**；NS 框架因引入**一阶以上导数**而破坏方程结构 ⭐⭐⭐
- [[2026-11-07-arXiv-2611.08084-OPENSC2-winding-pack-quench]] — 开源 **OPENSC²** 扩展：匝间**横向导热**（破 1D 横向绝热）+ 3D 场分辨电流分配温度/感应损耗 + **集总水力网络**（传输线模型 + 场-网络耦合，借鉴电场-电路耦合）；W7-X 2006 试验验证：**出口温度误差 55 K → 12 K**，复现相邻绕组经入口**流量反向**加热 ⭐⭐⭐
- [[2026-11-07-arXiv-2611.07985-boundary-preserving-RNN-Poisson]] — Poisson 的**硬边界**随机神经网络：线性提升精确满足 Dirichlet、**无需平衡边界/内部罚权重**；广义重心坐标+超限插值（多面体）+径向参数化（星形曲线域）⭐⭐⭐
- [[2026-11-07-arXiv-2611.07781-Z-Grammars-credible-grade-semiring]] — ⚠️ **cs.FL 误标，与流体无关**（Z-number 加权文法/自动机）；第 4 轮确认，建议下线该分类 ⛔

---

### 2026-11-05（本次收录：23 篇，批次 Thu 5 Nov 2026 = 18 新提交 + 5 交叉，全部收录）

**⭐⭐⭐⭐⭐ 数值方法 / 精度（本日重头）**
- [[2026-11-05-arXiv-2611.05365-FP32-wider-state-time-integration]] — **FP32 存储状态舍入 = $\propto1/\Delta t$ 强制项，与截断误差反向 → 加密网格反而放大误差**；折返步长 $\Delta t^*=(k_R/pk_\tau)^{1/(p+1)}$，$E_{\min}\propto k_R^{p/(p+1)}$；**双 FP32 未求值和状态**（无需 FP64 算术、不改写格式）→ 恢复设计阶收敛；NASA 求解器 SSPRK(3,3)+CFL≈1，**544M 单元高升力机翼：FP32 升力 +2.1%/+4.5%/+7.7%，双浮点 ≤0.3%**；B200/MI355X FP64 1/2、Rubin 1/4、**Blackwell Ultra 1/64** ⭐⭐⭐⭐⭐
- [[2026-11-05-arXiv-2611.05428-Rosenbrock-regularized-Stokeslet]] — MRS 刚性 ODE 首次用 ROS；**加速 20–2000 倍**；**标度律 $\rho(J)\approx0.35S_C\epsilon^{-4}$**（弯曲刚度线性、细长比四次方反比）；TLJ 只在 $1,k+1,2k+1,\ldots$ 算 Jacobian（ROW1 再快 30/35 倍）；AD(JAX) Jacobian 比 FD 快 2 倍、10 位精度快 40 倍；ERK 需 $2\times10^6$ 步/鞭毛周期 ⭐⭐⭐⭐⭐
- [[2026-11-05-arXiv-2611.06407-LBM-mushy-layer-sea-ice]] — **link-based VOP**（相变速率逐链路求解，解析方向依赖）+ **广义 Robin 边界**（2D→3D D3Q19、适用区间扩到整个单元跨度；一阶~二阶收敛）；Stefan 验证 200×10；$Da=B\Delta TL/D$；应用海冰盐水通道糊状层 ⭐⭐⭐⭐⭐
- [[2026-11-05-arXiv-2611.06239-packed-bed-mixing-LBM]] — **有限时间混合由剪切变形主导、指数拉伸仅次要**（修正经典认知）；$\sigma_c^2\sim\mathrm{Pe}^{-\alpha/(2\alpha+1)}t^{-1/2}$；表面 $\sigma_s^2\propto(\gamma^*\mathrm{Pe})^{-\alpha/[2(\alpha+1)]}$（推广 Aquino 2023 到 $\alpha\approx2$）；D3Q19+`lbdm`、**$7.5\times10^7$/$1.31\times10^8$ 体素、$\Delta x/d\approx1/40$、Pe≈280、Re=0.5、500 轨迹 RK3 + Protean 坐标系** ⭐⭐⭐⭐⭐
- [[2026-11-05-arXiv-2611.06733-poroelastic-FEM-dissipative-interface]] — 混合理论（非 Biot）+ **ALE** + 耗散界面；**FE 空间 P2/P2/P1（+界面 P1）**；COMSOL + **MUMPS** + 变阶 BDF；MMS 验证 5 级均匀加密 $h=2.5$mm；Yeoh 超弹性网格运动；耗散项惩罚**过滤速度跳跃** $\mu_{\mathcal S}$ ⭐⭐⭐⭐

**⭐⭐⭐⭐ 多相流 / 界面力学**
- [[2026-11-05-arXiv-2611.06882-odd-capillarity-CHNS]] — **宇称奇毛细应力** $\Sigma^{\text{odd}}_{ij}=\frac32e\sigma\epsilon[\epsilon_{ik}\partial_k\phi\partial_j\phi+\epsilon_{jk}\partial_k\phi\partial_i\phi]$；$\mathbf{f}^{\text{odd}}=2\chi\hat e_z\times\mathbf{f}^{\text{even}}$；**$P^{\text{odd}}$ 是唯一净能量注入**（$\chi=2$ 粗化停滞、$\chi=4$ 组分超均匀 + 液滴停滞）；1024² 伪谱 + **ETDRK2** + CUDA/H100；$\langle P^{\text{odd}}\rangle\sim\chi^{1.45}$、偶/奇比 $10^{-2}$、Re 仅 0.20–0.28 ⭐⭐⭐⭐⭐
- [[2026-11-05-arXiv-2611.06464-microdroplet-uncertainty-inverse-design]] — Basilisk **VOF + AMR**（小波误差引导，$\alpha$ 阈值 $10^{-3}$、$\mathbf{u}$ $3\times10^{-2}$）；**二维轴对称降维**；committee disagreement 定位流态边界不确定区 + 物理引导富化；PSO 约束逆设计；396 例（96/121/179）；0–3% 误差占比近翻倍 ⭐⭐⭐⭐
- [[2026-11-05-arXiv-2611.05575-mafic-enclaves-magma-mingling]] — 96 例二维 Level-Set；$\mu_r=10^{-6}$–$10^{-3}$、$\mathrm{Ca}=10^6$–$8\times10^9$、Bo $3.5/9.8\times10^6$、Re<0.02；**$\mathrm{Ca}/\mathrm{Bo}\approx1$ 分离下沉 vs 剪切主导**（转变区间随限位移动）；六种结果分类 ⭐⭐⭐

**⭐⭐⭐⭐ 湍流 / 实验**
- [[2026-11-05-arXiv-2611.06825-propeller-HIT-interscale-energy]] — 螺旋桨 HIT 装置；**KHM 框架不假设各向同性** → **纯正向级联贯穿全尺度空间**（其他强迫方式逆/正级联共存）；弱平均流 → Taylor 冻结失效 → **实验验证 Tennekes 欧拉频率谱**；SPIV $\Delta x=0.69$mm、7250 图对、**$2.5\leq\Delta x/\eta\leq6$**（LEPIV 修正）；5 工况 $Re_\lambda$ 225–352 ⭐⭐⭐⭐
- [[2026-11-05-arXiv-2611.06834-Kolmogorov-similarity-shear-thinning]] — **Kolmogorov 第一相似性假设在剪切变稀流体中成立**（实验证实 Rosti JFM 1012 R5 2025 的数值结论）；Carbopol 0.04%/0.05%（$n=0.719/0.584$，$\tau_y=0.055/0.214$ Pa，$K_\mu=0.136/0.468$）；平均粘度 + 平均耗散率归一化 → 二三阶结构函数塌缩 ⭐⭐⭐⭐
- [[2026-11-05-arXiv-2611.06354-porous-high-frequency-boundary-layers]] — 多孔介质高频渐近**逐阶展开**（80 页）；WKB + 非奇异条件 + 位位移流 Neumann 问题；$\Sigma$ 负 ↔ 孔尺寸平行无序、**三阶项大而正 ↔ 流动路径强收缩/扩张**；热参数退化为纯几何（积分平均曲率、Willmore 度量）；锐边 $\varepsilon^w$ 奇异项抵消 → 有限 knife-edge 律 ⭐⭐⭐⭐

**⭐⭐⭐⭐ ML / 数据驱动**
- [[2026-11-05-arXiv-2611.06912-FlowReconBench-sparse-sensor-reconstruction]] — 10 学习 + 5 经典方法 × 3 regime；**OpenFOAM 9 圆柱尾流 12 块 O-grid 23,800 单元、Re 60–250、St 0.143–0.206（差 1–6%）**、Kolmogorov 流、JHTDB $125^3$×4（$Re_\lambda\approx418$）；**经典（线性随机估计/gappy POD/IDW）在低阶+稠密传感强，学习法在稀疏/不可观测时胜**；CRPS 与误差给出**不同排名**；可查询法内存平、全网格法 OOM ⭐⭐⭐⭐
- [[2026-11-05-arXiv-2611.05577-readable-not-steerable]] — **"可读"≠"可操纵"**；预注册三项研究：JEPA **不支持**（非物理 JEPA 与静态模型打平或更好）、AE **部分支持**（enstrophy $|r|$ 0.80–0.86 vs 0.38，但 VICReg 削弱该突出度）、dial **部分支持**（响度旋钮 8/8、形状旋钮 3/5 < 门槛 4）；$\sigma_{\text{shape}}\geq0.7$（形状）$/\leq0.2$（响度）；**70 GPU 小时**，全部预注册/代码公开 ⭐⭐⭐⭐
- [[2026-11-05-arXiv-2611.05780-pi-former-dimensionless-learning]] — π-former 从 **1,288 个已建无量纲群**学关联与指数赋值模式；量纲约束下提出基本群 + 组合优化；7 个物理问题数秒内识别无量纲坐标；接入方程发现表达随工况变化的系数；蒸发驱动润湿实验 → 统一轨迹方程并跨液体泛化 ⭐⭐⭐
- [[2026-11-05-arXiv-2611.05691-PINN-turbine-blade-inverse-design]] — **压力同伦交替 PINN**（3 子步：流场适应 1000 步 $w_p{=}30/w_w{=}1$ → 冻结场几何更新 300 步 $1.5/40$ → 流场重锚 500 步 $7.5/15$）；10 周期 18,000 步 Adam，$\alpha_c=\min(0.2c,1)$；LS89 叶栅 28 目标点 → **PS/SS RMS 误差 1.13%/2.21%**；SharC 黏性独立验证复现实验趋势；网络 3×20 tanh；**Euler 逆 + 黏性验证** ⭐⭐⭐⭐

**⭐⭐⭐ 其他**
- [[2026-11-05-arXiv-2611.06749-Pearson-IV-drift-diffusion]] — Pearson IV = 线性漂移+二次扩散 FPE 的定常解；**重尾 ← 扩散局部非线性曲率；不对称 ← 扩散梯度**；**对称线性恢复漂移也能产生不对称定常涨落**；显式 CDF/矩递推/偏度/峰度/众数 ⭐⭐⭐
- [[2026-11-05-arXiv-2611.05639-hypersonic-grazing-particle-receptivity]] — HIFLIER Mach 6；**掠飞粒子穿入不足半层即产生与撞壁粒子相当的波包**；多尺度渐近 + 临界层解释（伴随模态流向动量最大）；**不需直接撞击即可激发显著稳定性波** ⭐⭐⭐
- [[2026-11-05-arXiv-2611.05610-biofilm-hydrogen-fracture]] — 生物膜使**表观渗透率降 65%**；两类机制（Type I 非单调：粗糙度涡先限制后被生物膜抑制；Type II 单调：输运阻力+微生物消耗）；**$Re_D=u\sqrt{K_0}/\nu$** 判别 ⭐⭐⭐
- [[2026-11-05-arXiv-2611.05732-protoplasmic-streaming-Finsler-Couette]] — Langevin+Navier–Stokes + **Finsler 几何**（IDOF 驱动相互作用强度）；速度剖面线性 + 分布峰值结构与**激光光散射实测一致**；剪切变稀 + 边界区粘度最小 ⭐⭐⭐
- [[2026-11-05-arXiv-2611.06317-Miles-wind-wave-approach]] — Miles 风浪理论简化为可用函数形式；**计入完整波谱后并不低估增长率**（纠正普遍误解）；推广到复杂水动力情形直接 ⭐⭐⭐
- [[2026-11-05-arXiv-2611.06467-IR-imaging-vapor-concentration]] — 红外吸收成像测蒸气摩尔分数；Hele-Shaw 基准，**30.5 μm/pixel**；仅用端点浓度 + 区间长度的 Stefan 预测做盲对比（**不拟合内部数据**）；n-pentane 分辨非线性 Stefan 剖面，n-hexane/heptane 趋线性扩散极限 ⭐⭐⭐
- [[2026-11-05-arXiv-2611.05880-KHI-driven-dynamo-BNS]] — BNS 并合 KHI 驱动发电机；Re→∞ 极限：平均垂直场立即播种、运动学增长率渐近、$\mathcal{O}(0.1$ ms) 脱离运动学阶段达磁星强度；**警示：多数全局 BNS 并合模拟未解析正确发电机机制** ⭐⭐⭐
- [[2026-11-05-arXiv-2611.05554-Stroh-Hamiltonian-poroelastic]] — Stroh 六次式 ↔ 正则 Hamiltonian 结构 → 推广到 Biot 孔弹性；不可压固体 + 无压力梯度 + 完美排水 + **忽略耗散**（作者明确列出四条限制） ⭐⭐⭐

---

### 2026-11-04（本次收录：13 篇，批次 Wed 4 Nov 2026 = 9 新提交 + 4 交叉）

**数值方法 / 高阶格式**
- [[2026-11-04-arXiv-2611.05095-compact-ALE-GKS-unstructured]] — 三维非结构网格紧致高阶 ALE 气体动理学格式；最小二乘二次多项式重构（$a_{12}=(b_2+c_1)/2$，1 个 $3\times3$ 矩阵 + 4 次最小二乘）；GENO + 梯度压缩；**重映射无关的直写 ALE**；两段四阶推进；CUDA+MPI；⚠️ 分布函数更新实际仅三阶 ⭐⭐⭐⭐⭐
- [[2026-11-04-arXiv-2611.04606-history-kernel-finite-Re-sphere]] — 有限 Re 历史核 $K(s,\mathrm{Re})$（**Re 取源时刻**）；Leibniz 项靠加速/减速 ramp 外推消去；高 Re 中等滞后**非单调**（边界层/尾流延迟）；轴对称 FEM $P_1P_1$+BDF2+PARDISO，Re 0.2–200 ⭐⭐⭐⭐⭐
- [[2026-11-04-arXiv-2611.04622-diffuse-interface-kinetic-model]] — 弥散界面动理学模型 DIKM：单网格单方程 + 局部化分子通量算子 + 任意吸收概率 $\beta$；**匹配渐近证明**锐界面极限；运动壁牵引分离吸收质量携带动量；Strang 分裂 DUGKS ⭐⭐⭐⭐⭐
- [[2026-11-04-arXiv-2611.04443-FAI-ablation-DNS-Mach8]] — Mach 8 压缩斜坡烧蚀 DNS；**INCA+CHAMPS 双求解器交叉验证同一 GSI 模型**；Knudsen-Langmuir 升华 + 壁面能量平衡；凹坑加速仅作用于几何；CFL 0.5 五阶 WENO ⭐⭐⭐⭐

**数据同化 / ML / 逆问题**
- [[2026-11-04-arXiv-2611.04795-EnKF-Rayleigh-Benard-reconstruction]] — EnKF 数值验证 Charney 猜想；BO 区谱律 $E_u\sim k^{-11/5}$；卡尔曼增益上半部 $\hat\Sigma_{\omega\theta}$ 是温度→涡量通道；观测够频时温度估计**比观测本身更准**；附录 A 能量论证解释 DR 失败 ⭐⭐⭐⭐⭐
- [[2026-11-04-arXiv-2611.04270-SSH-to-velocity-ML-SWOT]] — U-Net 从 SSH 预测速度（50 m RMSE 0.049 m/s，**-29%**）；**标准 U-Net 与地转近似无异**（负面发现）→ 须靠 4 项策略泛化；涡度相关 0.93 / 辐散度 0.66；**谱能量通量**显示地转近似错误表征级联 ⭐⭐⭐⭐
- [[2026-11-04-arXiv-2611.04007-tensegrity-prestress-PINN-identification]] — PINN 逆问题：约束笛卡尔坐标 → 力密度**线性进入**残差 → 灵敏度闭式 → **Fisher/CRLB 前置可辨识性分析**；softplus 只受拉 vs Fischer-Burmeister；实测 13 预应力水平吻合 2.9% RMS ⭐⭐⭐⭐

**湍流理论 / 统计**
- [[2026-11-04-arXiv-2611.04706-designing-turbulence-hierarchies]] — 摆链层级复现湍流奇异特征（**无需不可压缩/涡拉伸**）；精确通量 $\Pi_k$；耗散异常 $\bar\epsilon\to0.34$（黏性跨 10 数量级）；统计局部 $|\langle Q_{k,k+n}\rangle|\propto2^{-n}$；隐藏尺度对称性；**级联正则性可调** $h_c=(1-\alpha)/3$ ⭐⭐⭐⭐⭐
- [[2026-11-04-arXiv-2611.05282-Lagrangian-irreversibility-stratified]] — 分层湍流 Lagrangian 功率不对称；拓扑条件化：轴向拉伸主导区偏度最负、双轴区**正→负翻转**；方差降但偏度更负；压力贡献由近对称转显著负偏；⚠️ 因果未建立 ⭐⭐⭐⭐

**高超声速 / 稀薄气体**
- [[2026-11-04-arXiv-2611.04684-DSMC-ramp-unsteadiness-SPOD-DMD]] — SUGAR-3D，$200\times10^6$ 粒子、采样格 ≥150；$Kn=3.3\times10^{-4}$；**首次 SPOD 用于 DSMC 流场并与 DMD 对比**；**稳定性对壁温/来流速度的敏感性高于对斜坡角**；三机制 = 再附激波振荡 + 剪切层 K-H + 分离泡 c 形模态 ⭐⭐⭐⭐
- [[2026-11-04-arXiv-2611.03657-shock-transmission-foil-explosion]] — 水下电箔爆炸激波穿固-水界面；500 万 fps 阴影摄影 + 光纤水听器 + 一维 MHD；**传输由阻抗失配 + 支撑材料有限厚度与动态响应共同决定**（静态阻抗公式不足） ⭐⭐⭐
- [[2026-11-04-arXiv-2611.04288-square-spiral-Knudsen-pump]] — 方形螺旋 Knudsen 泵，热渗流 + Poiseuille 闭合成环；**并联 +70.80%**（含稀薄化增强）vs **串联 +3.35%**，但最终流量几乎相同 → 存在最优构型；**弯段是非线性压降与减速损失点** ⭐⭐⭐

**多尺度场论 / 云物理**
- [[2026-11-04-arXiv-2611.04924-twilight-clouds-statistical-field-theory]] — MSR + Gurari 型变分约化消去快速过饱和度浴；鞍结分岔产生边缘态与**禁带区**；Lamperti 势垒景观 → 液滴**长期徘徊**；"云极化子"动态惯性；伪抛物方程 + 空间相关马尔可夫闭合 ⭐⭐⭐⭐

---

### 2026-11-01（周末零新增批次：22 篇覆盖度核验 100%）

最新可用批次仍为 **Fri, 30 Oct 2026**（arXiv 周末不发论文），与 10-30 / 10-31 两轮完全重叠。

- **无新建笔记**；逐篇核验 22 篇 `physics.flu-dyn` 新提交全部已入库且结构完整（模板 9 章节）
- **技术收获**：arXiv API `published` 滞后列表页 1 天 —— 改用 `arxiv.org/list/<cat>/new` 解析「New submissions」分段
- **cs.FL 4 篇全为形式语言与自动机理论**（2610.39678 / 2610.39833 / 2610.39941 / 2610.40012），无一收录，印证配置中 `cs.FL` 应移除
- 报告：[[daily-search-report-2026-11-01]]

---

## 2026-10

### 2026-10-31（本次收录：6 篇深度重写）

**VOF / 界面重构**
- [[2026-10-30-DAVOF-dual-area-volume-of-fluid-interface-normal]] — 面浸润面积分数作为输运状态 → 闭式单元内恢复法向与位置；plicRDF 在非结构网格不收敛，DAVOF 达舍入误差；一圈曲率收敛（参考实现零阶）⭐⭐⭐⭐⭐

**动理学稳定性**
- [[2026-10-30-kinetic-linear-stability-full-Boltzmann-collision]] — 首次用完整 Boltzmann 算子做剪切流稳定性；动能 Reynolds–Orr 方程；Orr–Sommerfeld 吻合 10⁻⁷；不存在能量稳定性 Re ⭐⭐⭐⭐⭐

**科学机器学习 / PINN**
- [[2026-10-30-PINN-buoyancy-nondimensionalization-failure-modes]] — 无量纲化决定成败：自由落体标度 B=1 误差 1.1%，热扩散标度 B=Ra·Pr 误差 650% 且发散；B² 梯度放大机理 ⭐⭐⭐⭐⭐
- [[2026-10-30-PINN-deep-lid-driven-cavity-regional-accuracy]] — 深腔 PINN 分区评估：速度偏差 5–8% 但涡量偏差 41–53%；腔底绝对 RMS 低至 1e-10U；压力 gauge 分解 ⭐⭐⭐⭐

**多相流 / 液滴**
- [[2026-10-30-VOF-drop-breakup-rotating-cylinders-plicRDF]] — 几何曲率 κ_F=d/R_i 改变破碎机制本身；Re_cr 随曲率下降但临界 L*_max 反而增大；伸长速率斜率 0.44→4.8 ⭐⭐⭐⭐

**域分解 / 可微分反演**
- [[2026-10-30-differentiable-Schwarz-solver-agentic-AI-inverse]] — 拉伸坐标 + 双向 Schwarz 耦合薄边界层；离散伴随硬约束反演；agent 扩充函数基库（75 epoch 达 0.152%）⭐⭐⭐⭐

---

### 2026-10-30（25 篇）

**湍流 / 波湍流**
- [[2026-10-30-arXiv-2610.40474-flamlet-closure-non-orthogonal-composition]] — 非正交组合空间中的 2D flamlet 闭包
- [[2026-10-30-arXiv-2610.40217-capillary-wave-turbulence-finite-systems]] — 有限系统中毛细波 Zakharov–Filonenko 谱的动态范围受限
- [[2026-10-30-arXiv-2610.40090-anisotropic-capillary-turbulence-kinetic-equation]] — 动理学方程框架下的各向异性毛细波湍流模拟
- [[2026-10-30-arXiv-2610.39123-supersonic-turbulent-curved-wall-triadic-cascade]] — 曲面壁超音速湍流边界层的三重能量级联
- [[2026-10-30-arXiv-2610.39348-liquid-metal-swirl-chaos-transition]] — 液态金属电池电极旋流的 RTN 混沌转变；Q_m 标度律 Re ~ Q_m^{2/3}
- [[2026-10-30-arXiv-2610.38011-optimal-seed-spontaneous-splitting-turbulent-puffs]] — 湍流团自发起裂的动力学路径

**多相流 / 界面**
- [[2026-10-30-arXiv-2610.39586-taylor-bubble-drop-assembly-rise-vertical-tube]] — Taylor 气泡-液滴组合体以孤立气泡速度上升
- [[2026-10-30-arXiv-2610.38679-broadband-water-waves-NLS-generalizations]] — 广义 NLS 描述宽频带水波实验
- [[2026-10-30-arXiv-2610.38493-inertial-flows-over-koch-leaf]] — Koch 叶型上的惯性流动
- [[2026-10-30-arXiv-2610.39064-dye-tracking-vortex-filament-geometry]] — 从涡几何定量测量流动：涡丝中心线追踪与能量/螺度计算

**流固耦合 / 稳定性**
- [[2026-10-30-arXiv-2610.39809-critical-level-wave-absorption-chaos-control]] — 临界层波吸收控制波-平均流系统的混沌
- [[2026-10-30-arXiv-2610.39000-benjamin-feir-suppression-constant-vorticity]] — 常涡度对 Benjamin–Feir 不稳定性的抑制
- [[2026-10-30-arXiv-2610.38033-detonation-cell-size-quasi-universal-scaling]] — 爆轰胞元尺度的拟普适标度
- [[2026-10-30-arXiv-2610.38107-tayler-instability-saturation-rotating-stars]] — Tayler 不稳定性及其在旋转恒星中的饱和

**降阶 / ROM**
- [[2026-10-30-arXiv-2610.40426-rom-constrained-flapping-wing-shape-optimization]] — ROM 约束的扑翼形状优化：推力 +37%，推进效率 +40%
- [[2026-10-30-arXiv-2610.39522-causality-informed-dynamic-mode-decomposition]] — Granger 因果信息正则化的 DMD（GC-DMD）

**涡分解 / 应力归因**
- [[2026-10-30-arXiv-2610.38743-reynolds-stress-attribution-nonorthogonal-vortex-representations]] — 局部非正交涡表示下雷诺应力归因的可辨识性极限
- [[2026-10-30-arXiv-2610.38612-zonal-flows-imbalanced-point-vortex]] — 非平衡点涡系统中的带状流涌现

**工程应用**
- [[2026-10-30-arXiv-2610.39780-curved-vortex-generator-finned-tube-heat-exchanger]] — 弯曲涡发生器几何优化强化水-空翅片管换热器传热
- [[2026-10-30-arXiv-2610.39003-agentic-ai-task-aware-sparse-view-ct-hemodynamics]] — Agentic AI 任务感知投影选择预测稀疏视图 CT 血流动力学

**实验 / 数据驱动**
- [[2026-10-30-arXiv-2610.37986-coarse-mesh-gnn-sparse-observables-unsteady-flows]] — 粗网格图神经网络预测参数化非定常流的稀疏可观测量
- [[2026-10-30-arXiv-2610.37860-deep-learning-pretraining-vocal-fold-segmentation-PIV]] — 深度学习预训练对声带分割（高速摄影）的影响

---

### 2026-10-29 之前

参见 `01-Papers/` 目录内按日期命名的笔记；代表性主题：
- **动理学稳定性**: [[2026-07-31-kinetic-linear-stability-theory-compressible-flows]]
- **PINN / 可微分**: [[2026-04-11-AegirJAX-differentiable-coastal-hydrodynamics]]、[[2026-04-09-bottom-topography-PINNs-adjoint]]、[[2026-08-21-PINN-granular-flows-inverse-modeling]]
- **LBM**: [[2026-08-06-2608-04191-Artificial-Compressibility-PINN-NS]]
- **多相流 / VOF**: [[2026-08-12-PINN-level-set-eikonal-3D]]、[[2026-04-02-PINNs-nonattracting-flow-oscillating-cylinder]]
- **域分解**: [[2026-10-17_arXiv-2610.20621_XPINN-Domain-Decomposition-Shock-Burgers]]

---

## 主题索引

### 数值方法
- [[2026-11-08-arXiv-2611.07999-Hypocoercivity-for-a-thermostatted-Boltzmann-equation]] — 谱隙上下界 + 亚 hypoelliptic 退化区；数值耗散安全阈值
- [[2026-11-07-arXiv-2611.08429-Stokes-preconditioning-Radau-IIA-weighted-DG]] — FOV 等价预条件；Radau IIA 权重表；$C_r$ 特征值表
- [[2026-11-07-arXiv-2611.08402-hybrid-PIC-preconditioned-quasi-Newton]] — Hall-MHD 预条件子移植 + 解析质量矩阵（4 值/节点）
- [[2026-11-07-arXiv-2611.07360-energy-conserving-shallow-water-capillary]] — 缩放深度梯度增广 + SBP + CN 型时间离散（非分裂）
- [[2026-11-07-arXiv-2611.08169-semi-implicit-shallow-water-sphere]] — 三步对称分裂 + DG-upwind SSPRK3 + $H(\text{div})$ + hybridisation
- [[2026-11-07-arXiv-2611.08276-HVEM-Richards-variably-saturated-flow]] — 质量守恒混合 VEM（无稳定化参数）+ Kirchhoff 平均传导率
- [[2026-11-07-arXiv-2611.07107-low-rank-Vlasov-6D]] — 物理量驱动秩自适应（`df`/`ef`/`ee`）+ projector-splitting
- [[2026-11-07-arXiv-2611.07981-SSP-bound-RK-AI-assisted-proofs]] — SSP 系数上界 $2s$（二阶隐式）+ 三阶代数稳定障碍
- [[2026-11-07-arXiv-2611.07985-boundary-preserving-RNN-Poisson]] — 线性提升硬边界 + 重心坐标/超限插值/径向参数化
- [[2026-11-05-arXiv-2611.05365-FP32-wider-state-time-integration]] — FP32 存储状态舍入 = $\propto1/\Delta t$ 强制项；双 FP32 未求值和状态
- [[2026-11-05-arXiv-2611.05428-Rosenbrock-regularized-Stokeslet]] — ROS 时间积分 + TLJ；Jacobian 成本 $C_J=c_1\epsilon^{-2.5}$
- **精度与舍入**: [[2026-11-05-arXiv-2611.05365-FP32-wider-state-time-integration]]（FP32 存储舍入 $\propto1/\Delta t$、双浮点状态）
- **刚性 ODE / 时间积分**: [[2026-11-05-arXiv-2611.05428-Rosenbrock-regularized-Stokeslet]]（ROS、$\rho(J)\approx0.35S_C\epsilon^{-4}$）
- **LBM / 界面几何**: [[2026-11-05-arXiv-2611.06407-LBM-mushy-layer-sea-ice]]（link-based VOP + 广义 Robin）、[[2026-11-05-arXiv-2611.06239-packed-bed-mixing-LBM]]（D3Q19 + Protean）
- **有限元 / 多物理耦合**: [[2026-11-05-arXiv-2611.06733-poroelastic-FEM-dissipative-interface]]（混合理论 + ALE + 耗散界面）、[[2026-11-05-arXiv-2611.05554-Stroh-Hamiltonian-poroelastic]]（Stroh–Hamiltonian）
- **界面捕捉**: [[2026-10-30-DAVOF-dual-area-volume-of-fluid-interface-normal]]（VOF 闭式法向/位置）
- **域分解**: [[2026-10-30-differentiable-Schwarz-solver-agentic-AI-inverse]]、[[2026-10-17_arXiv-2610.20621_XPINN-Domain-Decomposition-Shock-Burgers]]
- **降阶模型**: [[2026-10-30-arXiv-2610.40426-rom-constrained-flapping-wing-shape-optimization]]、[[2026-10-30-arXiv-2610.39522-causality-informed-dynamic-mode-decomposition]]
- **稳定性理论**: [[2026-10-30-kinetic-linear-stability-full-Boltzmann-collision]]、[[2026-07-31-kinetic-linear-stability-theory-compressible-flows]]

### 科学机器学习
- [[2026-11-08-arXiv-2611.07387-Projection-based-segregated-iterative-and-multi-stage-physics-informed-neural-ne]] — 投影解耦 + 课程学习；Re=10⁴ 误差 ~1%；涡频误差 <3%
- [[2026-11-08-arXiv-2611.07458-Physics-informed-latent-conditional-flow-matching-for-generative-modeling-of-gra]] — 物理约束嵌入潜空间流匹配；推理提速 4-5 数量级
- [[2026-11-07-arXiv-2611.07582-BKAN-Bayesian-Reynolds-stress]] — 贝叶斯 KAN + 张量基 RANS 闭合；epistemic/aleatoric 二分；冻结场 UQ 传播
- [[2026-11-07-arXiv-2611.07364-APTNN-high-field-kinetic]] — CP 残差分解保持 + 增强 AP loss（一阶矩方程）
- [[2026-11-07-arXiv-2611.07985-boundary-preserving-RNN-Poisson]] — 随机神经网络 + 硬边界提升
- **潜空间物理性检验**: [[2026-11-05-arXiv-2611.05577-readable-not-steerable]]（预注册、"可读≠可操纵"）
- **基准与可观测性**: [[2026-11-05-arXiv-2611.06912-FlowReconBench-sparse-sensor-reconstruction]]（学习 vs 经典方法排序）
- **无量纲与知识引导**: [[2026-11-05-arXiv-2611.05780-pi-former-dimensionless-learning]]
- **PINN 逆设计**: [[2026-11-05-arXiv-2611.05691-PINN-turbine-blade-inverse-design]]（压力同伦）、[[2026-11-05-arXiv-2611.06464-microdroplet-uncertainty-inverse-design]]（UQ 引导 + PSO）
- **PINN 失败模式**: [[2026-10-30-PINN-buoyancy-nondimensionalization-failure-modes]]（无量纲化）、[[2026-10-30-PINN-deep-lid-driven-cavity-regional-accuracy]]（分区评估）
- **可微分求解器**: [[2026-04-11-AegirJAX-differentiable-coastal-hydrodynamics]]、[[2026-04-09-bottom-topography-PINNs-adjoint]]、[[2026-08-21-PINN-granuliar-flows-inverse-modeling]]
- **Agentic AI**: [[2026-10-30-differentiable-Schwarz-solver-agentic-AI-inverse]]、[[2026-10-30-arXiv-2610.39003-agentic-ai-task-aware-sparse-view-ct-hemodynamics]]
- **图神经网络**: [[2026-10-30-arXiv-2610.37986-coarse-mesh-gnn-sparse-observables-unsteady-flows]]

### 多相流
- [[2026-11-08-arXiv-2611.07458-Physics-informed-latent-conditional-flow-matching-for-generative-modeling-of-gra]] — 物理约束潜空间流匹配（颗粒流生成模型）
- [[2026-11-07-arXiv-2611.06882-odd-capillarity-CHNS]] — 宇称奇毛细应力、粗化停滞、超均匀
- [[2026-11-05-arXiv-2611.06464-microdroplet-uncertainty-inverse-design]] — VOF + 不确定性引导逆设计
- [[2026-11-05-arXiv-2611.05575-mafic-enclaves-magma-mingling]] — Level-Set 液滴变形
- [[2026-10-30-DAVOF-dual-area-volume-of-fluid-interface-normal]] — 界面重构精度
- [[2026-10-30-VOF-drop-breakup-rotating-cylinders-plicRDF]] — 曲率对破碎机制的影响
- [[2026-10-30-arXiv-2610.39586-taylor-bubble-drop-assembly-rise-vertical-tube]] — 气泡-液滴组合体
- [[2026-10-30-arXiv-2610.38011-optimal-seed-spontaneous-splitting-turbulent-puffs]] — 湍流团裂解

### 湍流
- [[2026-11-08-arXiv-2611.07910-Inertial-sub-range-detection-and-characterization-for-ground-layer-turbulence-at]] — 地面层湍流惯性子区分离（scintillometer + 超声风速塔）
- [[2026-11-07-arXiv-2611.07582-BKAN-Bayesian-Reynolds-stress]] — 可解释 + 可信不确定度的 RANS 闭合（BKAN）
- [[2026-11-05-arXiv-2611.06825-propeller-HIT-interscale-energy]] — KHM 逐尺度分析、纯正向级联、Tennekes 谱
- [[2026-11-05-arXiv-2611.06834-Kolmogorov-similarity-shear-thinning]] — 剪切变稀下第一相似性假设
- [[2026-11-05-arXiv-2611.06354-porous-high-frequency-boundary-layers]] — 逐阶渐近（准静态）
- [[2026-11-05-arXiv-2611.06749-Pearson-IV-drift-diffusion]] — 重尾涨落
- [[2026-10-30-arXiv-2610.39348-liquid-metal-swirl-chaos-transition]] — RTN 路线
- [[2026-10-30-arXiv-2610.39123-supersonic-turbulent-curved-wall-triadic-cascade]] — 三重级联
- [[2026-10-30-arXiv-2610.40474-flamlet-closure-non-orthogonal-composition]] — 燃烧 flamlet 闭包
- [[2026-10-30-arXiv-2610.40217-capillary-wave-turbulence-finite-systems]] — 毛细波湍流
- [[2026-10-30-arXiv-2610.40090-anisotropic-capillary-turbulence-kinetic-equation]] — 各向异性波湍流

---

## 每日报告

- [[2026-12-16-daily-search-report]] — **9 篇**（批次 Tue 15 Dec 2026）；**EARSM 冲击工业标准**（Wallin-Johansson CAM + Hellsten NLBSL/NLBSL-V2，成本与 SA/SST 同级，NLBSL-V2 的可压缩性修正决定激波位置精度）/ **Squire 定理边界**（孔弹壁失效，但二维扰动仍最危险；渗透率降模态阈值两个数量级却几乎不影响非模态 lift-up）/ **纤维滑移 $\propto L^{2/3}$**（终将破坏小滑移 Re 假设）/ **模型结构误差 6.6σ**（1D→3D 使后验均值大移，窄后验≠结论稳健）/ **传导型 TO + 长度约束**（压降 −39%、材料 −26%，风洞实测偏差 6.8%）；**API 需 HTTPS**（HTTP 返回 301 → 空文件）；**API published 滞后，须同看 updated**
- [[daily-search-report-2026-11-08]] — **9 篇**（批次 Fri 6 Nov 2026；周末 arXiv 空窗）；⚠️ **跨批次去重发现**：初筛 30 篇中 21 篇已在 11-06/11-07 入库，已全部删除；真正新增 = 恒温器 Boltzmann 谱隙（亚 hypoelliptic 区间）/ 投影分离多阶段 PINN（Re=10⁴ 误差 ~1%）/ 多保真投影 ROM / 物理信息流匹配颗粒流 / 深度条件化海洋垂向流速反演 / 卫星锋面检测 / 地面层湍流惯性子区 / 过压缩激波相图 / 随机 GL 亚临界区对数修正；**cs.FL 第 5 轮确认误标，建议移除；建议固化 dedup.py 去重逻辑**
- [[daily-search-report-2026-11-07]] — 12 篇（周末批次空窗，处理 Thu 5 Nov 批次残余）；**BKAN 贝叶斯 KAN RANS 闭合** / 混合 PIC 物理预条件（**186×**）/ Stokes FOV 预条件（**Radau IIA 权重表**）/ 浅水毛细能量守恒 / 球面浅水半隐式 / Richards HVEM 质量守恒 / 6D Vlasov 物理量驱动秩自适应 / APTNN / SSP 定理；**cs.FL 第 4 轮确认误标，建议移除；建议加入 math.NA**
- [[daily-search-report-2026-11-06]] — 24 篇（Thu 5 Nov 批次）；MANTRA 低秩张量湍流重建 / ESE 熵变量稀薄输运 / 特征映射法耗散方程 / DSMC 高超声速侧喷 / HemeLB exascale 动脉 LES 等
- [[daily-search-report-2026-11-05]] — 23 篇（Thu 5 Nov 批次：18 新 + 5 交叉，**全收录**）；FP32 双浮点状态 / Rosenbrock 加速 MRS / link-based VOP / 有限时间混合标度律 / 宇称奇毛细 / 混合理论孔弹性 FEM；**cs.FL 分类应从配置移除（确认为形式语言）**
- [[daily-search-report-2026-11-04]] — 13 篇深度笔记（Wed 4 Nov 批次：9 新 + 4 交叉）；紧致 ALE-GKS / 有限 Re 历史核 / 弥散界面动理学 / 双求解器烧蚀交叉验证 / EnKF 验证 Charney 猜想 / 摆链层级设计湍流 / SPOD×DSMC 首对比；**配置建议移除 cs.FL，补 math-ph 等 4 类**
- [[daily-search-report-2026-11-01]] — 周末零新增：22 篇覆盖度核验 + **检索路径修正**（列表页优先，API 滞后一天）
- [[daily-search-report-2026-12-04]] — 10 篇深度笔记：JFNK 高阶隐式 FR（最高价值）、晃动跨方法基准、纯弹性湍流 narwhals、多孔钝体起始、棒状粒子闭合、LBM 渗流双指数、手性主动湍流、MCF 并合渐近、非对称壁面气泡并合、量子 LBM 测量
- [[daily-search-report-2026-10-31-run2]] — 周末批次：9 篇笔记**技术细节补强**（求解器/网格/格式/边界条件）+ cs.FL 分类建议下线
- [[daily-search-report-2026-10-31]] — 6 篇深度重写 + cs.FL 分类误标更正
- [[daily-search-report-2026-10-22]] / [[daily-search-report-2026-10-21]] / [[daily-search-report-2026-10-20]]
- [[daily-search-report-2026-10-17]] / [[daily-search-report-2026-10-14]] / [[daily-search-report-2026-10-12]]

---

## 2026-10-31 补强要点（arXiv HTML/PDF 全文深挖）

| 论文 | 新增可复用内容 |
|---|---|
| [[2026-10-30-arXiv-2610.37376_Target-Omega-Interfacial-Turbulence-Damping]] | CLSVOF + 调和平均面粘度 + 局部壁律 Newton 反演（额外开销仅 **≈2.3%**）；Stäbler 液深 10.24 mm 算例可作回归测试 |
| [[2026-10-30-arXiv-2610.39522-causality-informed-dynamic-mode-decomposition]] | VAR(1) 条件 Granger + F 检验($d_2=T-r-1$) + BH-FDR($q{=}0.05$) + 行归一化权重 $C_{ij}$；**代码已开源** |
| [[2026-10-30-arXiv-2610.40426-rom-constrained-flapping-wing-shape-optimization]] | 全阶 KKT 内存瓶颈($B,C,D$ 尺寸) → 降阶后 $r$ 维块；降阶基用**并集而非 POD**；Algorithm 3 非定常灵敏度采集；**1.5 TB → 4 MB** |
| [[2026-10-30-arXiv-2610.39780-curved-vortex-generator-finned-tube-heat-exchanger]] | Fluent/SIMPLE/SST $k$–$\omega$ 共轭传热工作流；$y^+$ 0.99→0.26；UDF 迭代生成充分发展入口；CCD→回归→GA/NSGA-II 模板 |
| [[2026-10-30-arXiv-2610.39586-taylor-bubble-drop-assembly-rise-vertical-tube]] | `multiphaseInterFoam`/PIMPLE/VOF；**3° 楔形轴对称**（算力省 100×）；速度分布解析式 + TOMS 748 双根分支 |
| [[2026-10-30-arXiv-2610.39123-supersonic-turbulent-curved-wall-triadic-cascade]] | BASIC (2026.10) Python/GPU 求解器；11 点六阶中心差分 + 六阶滤波；显式五阶低存储 RK；网格 $2668{\times}384{\times}324$ |
| [[2026-10-30-arXiv-2610.39348-liquid-metal-swirl-chaos-transition]] | OpenFOAM/PISO 工作流；电势 Laplace 预计算 $\mathbf{J}$ + Bessel 洛伦兹力展开（**解耦技巧**）；**592 组算例** |
| [[2026-10-30-arXiv-2610.39386-helical-vortex-short-wave-nonlinear-dynamics]] | 柱坐标 6 阶紧致 + Fourier 谱；$565{\times}896{\times}256$；Frenet-Serret 局部坐标；基流冻结的动机 |
| [[2026-10-28-arXiv-2610.37577_ATF-Flame-Thickening-TD-Unstable-Hydrogen]] | PeleLMeX AMR 低马赫数反应流；LES 80% 解析度判据（$\Lambda_{\mathrm{f}}^{F}\approx1$）；Peters 褶皱插值 |
