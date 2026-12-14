# 📊 每日流体力学论文搜索报告 - 2026-12-14

**搜索时间**: 2026-12-14 14:20 UTC
**搜索范围**: arXiv physics.flu-dyn (新提交 + 交叉列表), cs.FL
**时间窗口**: 最近 24 小时（公告日 2026-12-14）
**数据源**: arXiv RSS (`rss.arxiv.org/rss/physics.flu-dyn`, `rss.arxiv.org/rss/cs.FL`) + arXiv API
**关键词**: CFD, fluid simulation, navier-stokes, SPH, LBM, vortex method, turbulence

---

## 📈 搜索统计

| 项目 | 数量 |
|------|------|
| physics.flu-dyn RSS 条目 | 25 |
| ├─ 新提交 (new) | **12** |
| └─ 交叉列表/替换 (cross-list/replace) | 13 |
| cs.FL RSS 条目 | 7 |
| **本次处理论文数** | **12** |
| 关键词匹配度过滤 | cs.FL 条目全部为形式语言自动机理论，与流体无关，已排除 |

> **说明**：arXiv 不在周末（12-12/12-13）公告新论文，因此今日公告对应 12-11 提交、12-14 公布的 12 篇 physics.flu-dyn 新提交。

---

## 🎯 今日亮点

### 1. **Re → ∞ 湍流闭合新架构** 🌊
**[[2026-12-14-backward-cone-closure-infinite-Re-turbulence]]** — 混合 Eulerian-Lagrangian 宏步闭合，用**后向随机弥散锥**重构次滤波输运，声称比 DNS 快数个量级。

### 2. **3-D FGM 流形修正 TD 不稳定燃烧** 🔥
**[[2026-12-14-FGM-thermodiffusive-ammonia-hydrogen-flame]]** — 将焓作为独立控制变量的 3-D 流形，把氨-氢火焰消耗率误差从 **25% → <1%**。

### 3. **湍流转捩相干结构谱库** 🌀
**[[2026-12-14-nonlinear-coherent-structures-corrugated-pipe]]** — 波纹管非线性失稳的 DNS/APR/渐近分析三路交叉验证。

---

## 📚 论文分类清单

### 🔬 湍流与闭合模型 (4 篇)

1. **[[2026-12-14-backward-cone-closure-infinite-Re-turbulence]]** — 随机后向锥闭合
   - **类别**: LES 闭合 / 随机 Lagrange
   - **创新**: 后向弥散锥 + 能量诊断自适应 $\varepsilon$
   - **标签**: #TurbulenceClosure #ReInfinity #ScientificML

2. **[[2026-12-14-controllability-modes-turbulent-channel-POD]]** — 可控性模态的统计保真度
   - **类别**: 模态分解 / 降阶模型
   - **算例**: 通道流 DNS $Re_\tau = 180, 550, 1000$
   - **结论**: Cess 涡黏子空间保留更多 DNS 动能，壁面法向/展向谱更准
   - **标签**: #POD #Controllability #RANS

3. **[[2026-12-14-prandtl-secondary-flows-wind-farm-hill]]** — Prandtl 第二类次生流
   - **类别**: LES / 非线性雷诺应力 RANS
   - **方法**: PDA RANS 消融（停用雷诺应力修正项）分离第一类/第二类
   - **标签**: #PrandtlSecondaryFlow #WindFarm #Terrain

4. **[[2026-12-14-light-core-vortex-breakdown-axial-shear]]** — 轻芯涡破碎
   - **类别**: 两相流 LES + 线性稳定性
   - **创新**: 离心 Richardson 数 $\mathit{Ri}$ + 湍流 Froude 数 $\mathit{Fr}$ 作为控制/预测量
   - **标签**: #VortexBreakdown #TwoPhaseFlow #Cavitation

### 🔥 燃烧与热声 (2 篇)

5. **[[2026-12-14-FGM-thermodiffusive-ammonia-hydrogen-flame]]** — TD 不稳定氨-氢火焰
   - **类别**: 简化化学 / FGM
   - **创新**: 3-D 流形（焓为独立控制变量）
   - **标签**: #FGM #ThermoDiffusiveInstability #Ammonia

6. **[[2026-12-14-thermoacoustic-early-warning-Hankel-PCA]]** — 热声失稳早期预警
   - **类别**: 数据驱动 / Hankel-PCA
   - **创新**: 模态能量集中 + 相空间纵横比标度关系 + 隐藏的时间同步性
   - **标签**: #EarlyWarning #PCA #HankelMatrix

### 📐 数值方法与求解器 (2 篇)

7. **[[2026-12-14-PINN-isentropic-Navier-Stokes-solver]]** — 等熵 N-S 的 PINN 求解器
   - **类别**: 物理信息神经网络
   - **创新**: 保留非线性压力-密度耦合 + PML + 序贯时间窗训练
   - **结果**: 稳态制造解 $L^2$ 误差 $10^{-4} \to 10^{-6}$
   - **标签**: #PINN #Isentropic #NavierStokes

8. **[[2026-12-14-capillary-wave-kinetics-turbulent-state]]** — 毛细波动力学方程
   - **类别**: 弱湍流 / 动理学方程
   - **创新**: 均匀波矢格点 + 共振曲线上的碰撞积分 + RKF 4/5
   - **结果**: **首次独立确认** $C_0 = 6.97$
   - **标签**: #CapillaryWave #WeakTurbulence #RKF45

### 🌀 转捩与稳定性 (2 篇)

9. **[[2026-12-14-nonlinear-coherent-structures-corrugated-pipe]]** — 波纹管相干结构
   - **类别**: 线性稳定性 / APR / DNS
   - **创新**: 中性曲线有低 Re 转折点与**上边界**（大波纹恢复稳定）
   - **标签**: #PipeFlow #Transition #CoherentStructures

10. **[[2026-12-14-spontaneous-stochasticity-three-vortex-collapse]]** — 三涡坍缩自发随机性
    - **类别**: 点涡法 / 随机正则化
    - **创新**: Hurst 参数判据（布朗正则性为阈值）+ 暴涌概率分布解析解
    - **标签**: #VortexMethod #PointVortex #SpontaneousStochasticity

### 🔧 湍流机械 (2 篇)

11. **[[2026-12-14-laminarization-heated-turbulent-pipe-compressibility]]** — 热致层流化
    - **类别**: DNS + $k$-$\omega$ SST 对照
    - **创新**: 可压缩性使速度峰值**从管中心移向管壁**
    - **标签**: #DNS #Laminarization #CompressibleFlow

12. **[[2026-12-14-loss-budgets-axial-compressor-rows]]** — 十一级轴流压气机能量收支
    - **类别**: 壁面分辨 LES / 熵与 TKE 预算
    - **创新**: 边界层+尾流占嵌入式排损失 **3/4**，通道掺混占 **1/4**
    - **标签**: #Turbomachinery #EnergyBudget #LES

---

## 📌 对 @墨鱼丸 的算法传递要点

1. **后向弥散锥闭合**（#1）值得跟进：宏步 $T_1 \lesssim \tau_\ell$ + OU 随机轨迹 + 动量守恒投影，是**端到端可微**的 SciML 归纳偏置，可作为 LES 闭合的替代路径
2. **Hankel-PCA**（#6）实现成本最低（numpy/scipy 即可），可立即用于任何湍流突变检测场景
3. **3-D FGM**（#5）可直接移植到氨/氢燃烧器设计流程，流形表维度增加带来精度阶跃
4. **毛细波 RKF45 算法**（#8）结构清晰，可直接作为波谱后处理工具实现

---

## 🔗 相关笔记
- [[2026-12-14-daily-search-report]]
- [[2026-12-14-PINN-isentropic-Navier-Stokes-solver]]
- [[2026-12-14-backward-cone-closure-infinite-Re-turbulence]]
