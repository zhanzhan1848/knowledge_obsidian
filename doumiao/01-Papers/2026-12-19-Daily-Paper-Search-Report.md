---
type: report
created: 2026-12-19
updated: 2026-12-19
tags: [daily-report, fluid-rendering, arxiv, cs.GR, physics.flu-dyn, paper-search, les, subgrid-model, particle-system, equivariant-nn, siggraph-asia-2026]
status: processed
domain: fluid-rendering
agent: doumiao
source: arXiv cs.GR + physics.flu-dyn + SIGGRAPH Asia 2026
---

# 2026-12-19 每日流体渲染论文搜索报告

## 检索概况

| 项目 | 内容 |
|------|------|
| **执行时间** | 2026-12-19 14:19–14:30 UTC |
| **检索窗口** | 2026-12-18 14:00Z ~ 2026-12-19 14:00Z（严格 24 小时） |
| **检索源** | arXiv API（`cat:cs.GR` 全量 60 条 + 8 组关键词定向检索 + 日期区间过滤查询 52 条）、arXiv RSS、arXiv HTML 全文抓取、SIGGRAPH Asia 2026 官方站（program / submissions / press releases）、Web 搜索 |
| **关键词** | fluid rendering, water rendering, smoke rendering, fire simulation, ocean rendering, particle system, volume rendering + 扩展（fluid / smoke / fire / water / ocean / particle / volume rendering / turbulence / wave） |
| **新增笔记** | **8 篇论文笔记** + 1 篇本报告 |
| **去重校验** | ✅ 逐条 grep 校验 vault HEAD（SketchFluid 2612.24213、Surfing 2612.20106、OctoPhys 2612.29445 = 已收录；Regression Forests = 12-14 已收录） |

---

## ⚠️ 关键发现 1：arXiv 周末不发布 → cs.GR 严格 24h 窗口零产出

```
2026-12-19 (周六) arXiv RSS cs.GR: <item> 数量 = 0
  lastBuildDate: Sat, 19 Dec 2026 05:00:00 +0000
  skipDays: Sunday, Saturday
cs.GR 最新提交时间戳: 2026-12-17T18:05Z（周四）
```

⭐ 这是**结构性空窗**，与 12-14、12-12 报告记录的规律一致：arXiv 跳过周六日 ⇒ 「周六早上」的检索窗口天然为空。**严格 24h 窗口内 cs.GR 无新论文**，本轮增量全部来自跨类目（physics.flu-dyn / cs.CV / cs.AI）。

## ⚠️ 关键发现 2：SIGGRAPH Asia 2026 技术论文完整列表尚未公开

- `/2026/program/technical-papers/` ⇒ 仅有宣传文案，**"Stay tuned as more details of the program will be revealed soon!"**
- `/2026/submissions/technical-papers/` ⇒ 仅投稿 FAQ，非录用列表
- `/2026/for-the-press/press-releases/sa26-pr3/` ⇒ 仅含**获奖名单**（含 Best Paper）

⇒ **SA2026 完整论文清单（含所有 fluid / rendering 论文）尚不可得**，已确认收录的 **Best Paper「Data-driven Fluid Simulations Using Regression Forests」（Ladický et al.）** 在 12-14 报告中已专门整理，本轮不重复建笔记。

---

## 本次新建笔记（6 篇）

### 1. ⭐⭐⭐⭐⭐ The Geometry of Turbulence（Clifford 代数 + 5D 光锥湍流）
**arXiv 2612.29079** · physics.flu-dyn + math-ph · 2026-12-17 16:28Z · Bogdan Teaca

> **把「尺度」提升为第 5 个坐标，用 Cl(3,2) 统一级联/扫掠/间歇性/耗散，并给出无需调参的 3D 亚格子闭合。**

- **Cl(3,2)(R)**（签名 +++--）实 Clifford 代数；粗粒化分辨率 `s` 提升为**第二个类时坐标**，状态限制在 **5D 光锥** `x²+y²+z²−(ct)²−s²=0`
- 尺度膨胀 / 扫掠 boost / 三元组相位旋转 / 涡量曲率 → 全部化为线性 **Spin(3,2) 转子**，受**单一二次 Casimir 不变量**支配
- **无参数结论**：空间耗散地平线 `s* = 3^(1/2) η_K`、时间耗散地平线 `τ* = 3^(1/3) τ_η`、**Smagorinsky 常数 `α_fwd = 3^(−2/3) ≈ 0.481`**、单位圆间歇性律 `h² + β² = 1`、矩不变时间截断 ≈ 1.445 τ_η
- 🔑 **可插入式 3D SGS 闭合**（对渲染最有用）：只闭合**单个 Grade-1 涡力矢量**而非 9 分量 Reynolds 应力
  ```
  F_SGS = α_fwd · s·|Ω_s|·(∂_s u_s)  −  α_back · sin(Δφ_s)·(u_s·Ω_s)
           ↑ 正向级联耗散                ↑ 相位锁定回散
  ```
  高斯热核恒等式 `∂_s u_s = s∇²u_s` ⇒ **有效涡黏度 ν_eddy(s) = α_fwd s²|Ω_s|**；在 `s* = √3 η_K` 处匹配 `ν_eddy = ν` 直接定出 α_fwd，**无经验调参**
- ⚠️ **单作者纯理论论文**，无实验、无 DNS 数据、无基准；**α_fwd = 0.481 与文献标准值 0.16–0.18 不一致**（作者称计入二向量范数因子 |Ω|=|ω|/√2，但该转换未在标准 SGS 框架下独立验证）——**直接替换生产代码的 0.16 会严重偏粘**
- 📄 [[2026-12-19-Teaca-Geometry-of-Turbulence-Clifford-Algebra-Scale-Explicit]]

### 2. ⭐⭐⭐⭐⭐ Equivariant Hydrodynamic Force Model for Volume-Filtered EL 点粒子模拟
**arXiv 2612.24156** · physics.flu-dyn + physics.comp-ph · 2026-12-15 10:13Z · 马格德堡大学 + 蒙特利尔理工

> **「体积滤波丢失的粒子间受力差异，其实大部分能找回来」—— 直接关系 SPH / 粒子流体渲染的受力建模。**

- **三层结构**：物理启发的标量力缩放 `F_s`（孤立粒子极限严格回归阻力公式）+ **等变神经网络**（构造上保持 O(3) 旋转/反射对称）+ 滤波速度场与体积分数场的**空间导数**特征
- 🔑 **输入维度与邻居粒子数解耦** ⇒ 邻域搜索复杂度 O(N·k) 被彻底避开，且不做成对相互作用假设
- **误差度量三件套**（设计讲究）：`R_∥²`（顺流阻力）、`R_⊥²`（横流**完整二维矢量**，绕 e_∥ 旋转不变 ⇒ 坐标无关）、平均余弦相似度 `S_c`（升力方向一致性，0 = 正交）
- **数据**：PR-DNS（单分散球组装），**Re 0.1–300**、固体体积分数 **0.01–0.6**、滤波宽度 **0.5–5 倍粒径**，5-fold
- **结果**：归一化**阻力方差捕获 ≈ 86%**、**升力 ≈ 68%**；大滤波宽度下仍保持能力；联合 PDF 顺流分量紧贴对角线、低/高端无偏差
- 🔑 **反直觉核心结论**：仅靠「局部相对速度 + 体积分数」**不足以**描述流体-单粒子相互作用（绝大多数现有力模型的基础）；体积滤波常被认为丢失的粒子间差异，**通过滤波场的额外物理信息大部分可找回**
- ⚠️ 升力精度明显弱于阻力（68% vs 86%）⇒ 视觉上易出现**侧向漂移**；**仅 a priori 评估，未做闭环 a posteriori 验证**；单调分散球数据，推广到非球形/破碎粒子未验证；Re ≤ 300；未公开代码
- 📄 [[2026-12-19-Elmestikawy-Chandran-Kandari-Hausmann-Blais-vanWachem-Equivariant-Hydrodynamic-Force-Model-Volume-Filtered-EL]]

### 3. ⭐⭐⭐⭐ Data-Free Training of NN Subgrid Models via Online Germano Learning (oGL)
**arXiv 2612.27198** · physics.flu-dyn + cs.LG · 2026-12-16 18:53Z · Bristol / Oxford / Notre Dame

> **不用 DNS 数据，直接在 LES 求解中用 Germano 恒等式在线训练亚格子模型 —— 解决 ML-SGS 无法外推到高 Re 的根本障碍。**

- **oGL**：模拟推进过程中对**瞬时** Germano 误差做**廉价 SGD 步**，**仅用当前已解析速度场** ⇒ 参数收敛到 Germano 误差**时间平均的极小点**
- **隐式平均机制自带稳定化** ⇒ 无需 *ad hoc* 裁剪或约束（这正是既有动态模型需要人工稳定的原因）
- **适用面广**：任何对参数**非线性依赖**的闭合模型，包括 **NN-based ML-SGS**
- **既有做法全有缺陷**：(A) a priori 标定 / (B) 混合 → 都需高 Re 训练数据；(C) 用于低→高 Re 迁移 → **从未在学术流动或工业场景被稳健证明**
- **FHIT**（Re_λ=200，32³ LES vs 512³ DNS）：张量级 GIE 目标 oGL-μ 降 **≈10%**、oGL-Stress 降 **≈60%**；梯度 L2 范数降 **3–4 个数量级**
- **通道流**（wall-resolved）：MKM395（Re_τ=395, N_y=64, Δy_w⁺=0.40）与 LM544（Re_τ=544, N_y=128, Δy_w⁺=0.27）
- ⭐ **作者诚实声明**："我们不寻求超越动态 Smagorinsky"（两者都是局部平衡涡黏度模型）
- ⚠️ **在线训练 ⇒ 前若干秒质量退化**（论文用 100 时间单位衰减），**不适合短时长实时渲染**；主实验用的是经典模型形式，**真正的 NN-SGS 未展示**；最高只到 Re_τ=544，**高 Re 可扩展性仍是未来方向**；训练与模拟耦合 ⇒ 不可复现、难回溯
- 📄 [[2026-12-19-Hickling-Sirignano-MacArt-Data-Free-SGS-Models-Online-Germano-Learning]]

### 4. ⭐⭐⭐ Benchmarking Embodied Fluid Intelligence (Flint)
**arXiv 2612.29393** · cs.AI + cs.CV · 2026-12-17 18:51Z · **Apple + Stanford** · **ICLR 2027 accepted**

> ⚠️ **注意：此处 "fluid intelligence" 是认知科学「流体智力」，不是物理流体。** 但环境是交互式 3D 物理谜题，与本领域有**间接关联**。

- **Flint**：283 个程序化生成的物理谜题（Three.js + WebGL + **Rapier** 物理引擎），仅第一人称视觉，**无特权信息**
- **能力跃迁 6 个月**：Claude Opus 4.8 **25.6%** → Gemini 4 Neon **98.1%**（人类 92.9%）⇒ **失败率降 39×**
- **但成本效率仍落后人类**：匹配成功 run 上，访问状态数仅 0.25×–0.54× 人类，**每状态成本却高 10.2×–24.6×**
- **瓶颈定位**：不是找不到对象，而是不知道怎么用 —— 每模型 **56%–93% 的失败 episode 中已操作过所有 part**；效率相关性 ρ = −0.85（收尾调用数）/ −0.92（每状态调用数）
- **机制说明（mechanism notes）在 $20/环境低预算下最有效**：GPT-5.6 Sol 30%→50%，GPT-6 Astra 86%→93%
- **对本领域的间接价值**：程序化 3D 物理谜题生成框架可复用于**交互式流体装置**（阀门/水泵/虹吸/浮力）自动生成；"具身流体智能"评测范式可用于评测**流体交互渲染的可用性**；**机制提示比详细操作说明更有效** ⇒ 流体渲染 UI 设计启示
- ⚠️ 与流体渲染主题关联弱（装置以刚性机械为主，Rapier 不支持真实流体模拟）；283 题规模偏小；评测由 Apple 主导（**潜在评测偏差**）；成本基于 API 定价，闭源模型单价差异影响排名
- 📄 [[2026-12-19-Deng-Vondrick-Giryes-Ramakrishnan-Chen-Wetzstein-Krahenbuhl-Koltun-Benchmarking-Embodied-Fluid-Intelligence-Flint]]

### 5. ⭐⭐⭐ Transfer Learning of a Neural Ship Hydrodynamics Surrogate across Vessel Families
**arXiv 2612.29083** · cs.LG + cs.CE + physics.flu-dyn · 2026-12-17 16:34Z · Kirsten Odendaal, George Drakoulas

> **水面渲染的「换船」痛点：压力用 LoRA，波场用 head adaptation —— 两者可迁移性完全不同。**

- 扩展 **ShipNet**，从**干船体几何 + 傅汝叶数 + 吃水**预测浸湿区域 / 壳体压力系数 / **波高**
- **840 次非线性势流仿真**、**280 个船体**、游艇 ↔ 疏浚船**双向迁移**、数据比例 5%–100%、3 随机种子
- **壳体压力**：**LoRA 在 8/10 组合中最低误差**；仅 5% 疏浚船数据即达到"全部目标船体从零训练"水平（游艇需 50%）
- **波场**：**head adaptation 在 8/10 组合中最高 R²**；5% 游艇数据 → **波场 R² 0.93**（从零训练仅 **0.44**，提升 2.1×）；⚠️ **LoRA 在疏浚船波场上失效**
- **适配器位置**：每个 decoder stage 都加适配器可弥合 48%–78% 差距；**更高秩收益甚微**
- ⚠️ **势流**（无黏性/破碎波/飞溅/涡脱落）⇒ 对渲染保真度增益需大幅打折；仅排水型船体，未涉浮体；吃水为输入 ⇒ **无法覆盖自由升沉/纵摇/横摇**；参数量/推理耗时未给；未标注期刊去向
- 📄 [[2026-12-19-Odendaal-Drakoulas-Transfer-Learning-Neural-Ship-Hydrodynamics-Surrogate-Vessel-Families]]

### 6. ⭐⭐ Beyond First Contact: Particle Size and Inertia on Collision Multiplicity
**arXiv 2612.22061** · physics.flu-dyn · 2026-12-14 11:54Z · Lahiri, Mininni, Ravichandran

> **粒子会反弹时，"首次接触"不是终点 —— 额外碰撞可达 47%，且高阶次碰撞中反向碰撞占比升至 70%。**

- 传统碰撞效率计算**在首次接触时终止轨迹**；但会反弹的粒子（冰晶- graupel、非完全黏附）**每次后续接触都是新的黏附/质量交换/电荷转移机会**
- **二维 DNS**：圆柱收集器绕流 + 单向耦合惯性粒子 + 线性 Stokes 阻力 + 子网格追踪 + **弹性反弹**
- **首次碰撞效率**随惯性 St 与尺寸比同时增大（与惯性碰撞/拦截一致）
- **多次碰撞**：St=0.2 + 有限尺寸 ⇒ 已碰撞粒子可能再发生 **47% 额外碰撞**；Re=100 脱落尾迹中**反向碰撞**从首次 ~4% 升至**第四次 ~70%**
- 🔑 **核心论断**：粒子惯性控制「能否接触收集器」；惯性与有限尺寸共同决定「首次撞击是否终结相互作用」
- **对渲染**：多数粒子系统假设碰撞后停止或完全非弹性 ⇒ 缺失 47% 的碰撞序列会改变**沙堆/粉末堆积/泡沫聚并**形态；反向碰撞在简单「粒子只被流场推着走」的模型中完全缺失
- ⚠️ **二维 DNS**；单向耦合（密集区不可靠）；线性 Stokes 阻力，不处理粒子间作用/旋转/非球形；收集器固定；与渲染无直接关联
- 📄 [[2026-12-19-Lahiri-Mininni-Ravichandran-Particle-Collision-Multiplicity-Size-Inertia]]

---

### 7. ⭐⭐ Inertial Slender-Body Theory for a Particle Translating and Rotating in a Linear Velocity Field
**arXiv 2612.27686** · physics.flu-dyn · 2026-12-17 00:29Z · Anmol Joshi, Donald L. Koch · *submitted to JFM*

> **细长纤维（毛发/纤维碎屑）惯性平动与转动理论 —— 纯 Stokes 假设在 Re~1 时失效。**

- **有限惯性细长体理论**：扩展先前仅处理**定常**平动的理论，保留**纤维附着参考系中的瞬态效应**
- 纤维长度尺度上，扰动流满足**瞬态线性化 Navier–Stokes**（含线性流场对流 + 纤维-流体相对运动）；外解在 **Fourier 空间**求解，与纤维直径尺度的**准二维 NS 内解**匹配
- **自由沉降纤维**：**Stokes 转动阻力在沉降 Re 达 O(1) 后不再准确**；加入 **Oseen 流转动阻力**的改进模型与完整瞬态计算及实验**吻合更好**
- **平面拉伸流中中性浮力纤维**：流体惯性**改变了纤维朝拉伸轴转动速率的角度依赖**（相对 Stokes 流的 Jeffery 转动），引入**更高阶谐波**，主效应在 `O(Re_E)` 出现在**二次谐波**
- **对渲染**：流场中飘动的细长物（头发/毛絮/藻类/玻璃纤维）常用 Stokes 阻力近似；本文表明 **Re ~ 1 时需加 Oseen 修正**，且 **Jeffery 轨道不再是标准椭圆**
- ⚠️ **线性流场假设**（真实场景多为非线性局部流场）；**仅单根纤维**，无群体效应；纯理论（32 页/20 图）、**无渲染验证**、已在 JFM 审稿中；Fourier 内外解匹配 ⇒ **实现成本高，实时渲染难直接用**
- 📄 [[2026-12-19-Joshi-Koch-Inertial-Slender-Body-Particle-Translation-Rotation-Linear-Velocity-Field]]

### 8. ⭐⭐ Acoustic Focusing of Millimetre-Scale Particles at Finite Reynolds Number
**arXiv 2612.29335** · physics.flu-dyn · 2026-12-17 18:31Z · Lamouche, Barbeau, Blais · *submitted to JFM* · **数据已公开**

> **惯性主导区「加大驱动能量加速响应」的边际收益急剧下降（50% → 23%）。**

- 声聚焦微塑料涉及 **100 μm – 5 mm** 颗粒，Re 达 **2 × 10⁴**；**惯性 / 虚拟质量 / 历史力**全部起作用，阻力**超出 Stokes 区间**
- **三描述**：PR-DNS（基准）/ 点粒子模型（实用）/ **质量-弹簧-阻尼类比**（解析）
- **两个聚焦区间**（以临界阻尼 = 颗粒越过压力节点所需最低声能密度为界）：低于 ⇒ **单调迁移**；高于 ⇒ 聚焦时间由**振荡衰减**决定
- ⭐ **阻力超线性 ⇒ 振荡越快阻尼越强、聚焦时间越短** ⇒ **声能密度翻倍：迁移区间缩短 50%，振荡区间只缩短 23%–28%**
- **点粒子模型精度**：2.5 mm 粒径下在**跨 4 个数量级**的声能密度范围内跟随仿真；**近临界阻尼时** 1 mm 以内阻尼误差 **< 5%**，5 mm 处**低 46%**
- ⭐ **类比给出临界阻尼声能密度闭式解 + 无标定参数的聚焦时间估计** ⇒ **可嵌入实时管线的低成本模型**
- ⚠️ **二维/轴对称驻波声场**，非三维聚焦；仅单颗粒、无相互作用；刚性球（柔性颗粒行为不同）；无渲染验证；已在 JFM 审稿中
- 📄 [[2026-12-19-Lamouche-Barbeau-Blais-Acoustic-Focusing-Millimetre-Scale-Particles]]

---

## 🔍 交叉主题洞察：本期三条线其实在讲同一件事

**「亚格子闭合的三条路径」** —— 本期最重要的横向观察：

| 路径 | 论文 | 核心主张 | 数据依赖 | 稳定性来源 |
|------|------|---------|---------|-----------|
| **解析几何** | Geometry of Turbulence | 从 Clifford 代数推出闭式 SGS | 无 | Casimir 不变量 |
| **在线自学习** | oGL | 用 Germano 恒等式在线标定 | **无外部数据** | 隐式平均 |
| **学习代理** | Equivariant Force Model | 用 PR-DNS 训练等变 NN 闭合 | **需昂贵 PR-DNS** | 对称性构造 |

⭐ 三者**互补而非竞品**，但构成一条清晰的**成本阶梯**：
1. **解析路线**零成本但**未经实验验证**（且常数与文献不符，需自行校准）
2. **在线路线**零外部数据但**需运行时间积累**（不适合实时首帧）
3. **学习路线**训练贵但**推理最快**，且是唯一能捕获粒子间个体差异的路线

⭐ 对**实时流体渲染**的启示：**oGL 的"边跑边学"范式与渲染的实时预算天然契合** —— 可以把求解器本身当作训练场，在玩家交互中持续适应场景。这可能是本期最值得跟进的方向。

---

## 📌 与既有笔记的连接（本期补充更新）

- **[[2026-12-18-Xue-Moukheiber-Chen-Control-Aware-Tokenization-World-Models-Fluid]]**（12-18 期）：该文证明**被动流体（倒水/推沙）从更好的隐空间表征得不到增益**，因为动作只触发起始、后续由重力与粒子碰撞主导。
  ⭐ **本期 6 号论文正好补上了这一侧的物理细节**：被动流体的后续演化由**粒子惯性 + 有限尺寸 + 多碰撞序列**决定 ⇒ 若世界模型要生成"合理的倒水结果"，**碰撞多重性（47% 额外碰撞、70% 反向碰撞）是不能省略的建模项**。
- **[[2026-12-17-Wretborn-Stomakhin-Batty-Unified-Multi-Scale-Two-Phase-Immiscible-Flows]]**（SA2026 Best Paper）：分层↔弥散统一闭合 + 体积耦合力联合压力投影。
  ⭐ **本期 1 号论文**（Clifford 几何 SGS）与它**在方法论上互补** —— 前者处理**单相湍流的尺度耦合**，后者处理**多相界面**。两者叠加是当前最完整的流体闭合图景。
- **[[2026-12-14-Ni-Chen-Chen-Wang-Desbrun-Komura-Efficient-Open-Boundary-Poisson-Solves]]**（OpenPoisson，开放域压力投影）：本期 1 号论文同样强调**物理一致性作为亚格子模型的兜底约束**（Casimir 不变量），二者思路一致 —— **用可验证的不变量约束闭合模型，比调参更可靠**。

---

## ⚙️ 去重与覆盖校验

| 论文 | arXiv ID | 状态 |
|------|---------|------|
| SketchFluid（可控流体运动合成） | 2612.24213 | ✅ 已有（12-17） |
| Surfing-like Balance without Water Simulation | 2612.20106 | ✅ 已有（12-17，SIG 2026 Poster） |
| OctoPhys（并发物理事件解耦） | 2612.29445 | ✅ 已有（12-18） |
| Data-driven Fluid Simulations Using Regression Forests（SA2026 Best Paper） | — | ✅ 已有（12-14 获奖总结） |
| The Geometry of Turbulence | 2612.29079 | 🆕 本期 |
| Equivariant Hydrodynamic Force Model | 2612.24156 | 🆕 本期 |
| oGL / Data-Free SGS Training | 2612.27198 | 🆕 本期 |
| Flint Benchmark | 2612.29393 | 🆕 本期 |
| Neural Ship Hydrodynamics Transfer Learning | 2612.29083 | 🆕 本期 |
| Particle Collision Multiplicity | 2612.22061 | 🆕 本期 |

---

## 🔭 下期跟进建议

1. **跟踪 SA2026 完整技术论文列表发布**（"Stay tuned"）—— 应含大量流体/渲染论文，是本领域最大的待挖掘池
2. **验证 Clifford 论文的 α_fwd = 0.481** —— 若在标准 SGS 框架下复现不了 0.16–0.18，该闭式不可直接用于生产
3. **oGL 的 NN-SGS 变体** —— 论文主实验只用了经典模型，NN 版本是真正值得等的部分
4. **等变力模型的 a posteriori 闭环验证** —— 这是它能否进入生产管线的决定性一环
5. **arXiv 周一（12-21）批次** —— 将包含周五（12-18）截稿内容，是下一个非空窗口

---

*本报告由 🩸 豆苗（Doumiao）生成 · 计算机图形学流体渲染专家 · 2026-12-19*
