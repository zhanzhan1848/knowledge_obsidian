---
title: Watertightization of Defective Mesh via Single-Cross Consistency
arxiv: 2612.34364
date: 2026-12-21
tags: [几何处理, 几何, 网格修复, 水密网格, 内外部分类, 图割, 体素嵌入, fTetWild, VolumeMesher, 拓扑修复, 非流形]
source: arxiv
venue: arXiv preprint (cs.GR)
status: processed
---

# Watertightization of Defective Mesh via Single-Cross Consistency

## 一句话总结
提出**单次穿越一致性**（single-cross consistency）这一**方向无关**的几何判据——在候选内外标注下，内侧与外侧偏移面之间的局部投影线段应当**恰好一次**穿越固体边界——把它化为**面积加权的 Defect Evidence Energy**，用「迭代图割提议 + 群组精修」交替优化，再配合基于相容恒星细分的非流形精修，保证输出为闭合、嵌入、流形且无自交的边界。

## 问题定义
**水密性**（watertightness）是物理仿真、增材制造、实体布尔运算的基本要求。但网格可能带：
- **孔洞**（holes）、**缝隙**（gaps）
- **自交**（self-intersections）
- **面朝向不一致**（inconsistent face orientations）
- **非流形**元素

来源：CAD 建模与数据交换、不完整扫描、网格简化、**自回归网格生成器**（生成 token 序列但不保证水密与朝向一致）。

**根本困难（论文的核心诊断）**：
> **外向朝向与内外分类是耦合的**——把一个面片定向朝外，本身就已经蕴含了「哪一侧属于实体」的判断。

现有体素化方法的通病：
- **fTetWild** 的 winding-number 过滤用**广义缠绕数**（累积输入三角形的带符号立体角）→ 朝向不一致会扭曲这个聚合量，**实质性改变重建的实体**
- **VolumeMesher** 用**朝向推导的图割代价**
- **Visual-Preserving Mesh Repair** 先从可见性估计片朝向再做图割——但这些可见性估计**本身并不保证朝向与一致的实体解释相符**

论文的立场：
> 与其先恢复面朝向、再分类实体，不如**把内外标注本身当作主要未知量**，并**直接验证**它。

## 核心方法

### 3.1 问题形式化
设 $\mathcal{S}$ 是嵌入在有界体素胞复形 $\mathcal{T}=(V,E,F,C)$ 中的三角曲面。$\mathcal{S}$ 与 $F$ 的一个子集 $F_{\mathcal{S}}\subset F$ 重合（**input-supported faces**），但两者的镶嵌可能不同。

目标：给每个胞 $c\in C$ 赋二元标签
$$x_c\in\{\texttt{IN},\texttt{OUT}\}\tag{1}$$
标注 $\mathbf{x}$ 定义实体解释 $\Omega_{\text{in}}(\mathbf{x})=\bigcup_{x_c=\texttt{IN}}c$，其在嵌入中的边界为界面
$$\Gamma(\mathbf{x})=\{f\in F:\operatorname{adj}(f)=\{c,c'\},\ x_c\neq x_{c'}\}\tag{3}$$

### 3.2 单次穿越一致性（Single-Cross Consistency）★核心洞察

**几何陈述**：若标注与一个良构实体边界一致，则连接「内侧无穷小偏移」与「外侧无穷小偏移」的**短段**应当**恰好穿越边界一次**。

**为什么这个判据方向无关**：
> 该测试**只依赖**提议的内外标签与由此产生的、与输入几何的交点，**不依赖输入面朝向，也不依赖恢复出的面朝向**。

三种违反情形（Fig. 2）：
- **(a) 零次穿越** → 缺失屏障（孔洞）
- **(b) 多次穿越** → 几何歧义（重叠、自交）
- **(c) 长段** → 当候选标注给某局部输入片**两侧赋同一标签**时，对侧目标在别处，测试线段必须跨出偏移面之间的区域 → 即使只穿越一次，线段也很长

### 3.2.1 偏移与缺陷证据
定义**非输入界面** $\Gamma_{\text{ni}}(\mathbf{x})=\Gamma(\mathbf{x})\setminus F_{\mathcal{S}}$，与输入支撑面共同构成
$$B(\mathbf{x})=F_{\mathcal{S}}\cup\Gamma_{\text{ni}}(\mathbf{x})\tag{5}$$

概念上，把 $B(\mathbf{x})$ 的每一侧朝其关联胞偏移小距离 $a>0$，按胞标签赋为内表面 $W_a^{I}$ 或外表面 $W_a^{O}$。对任一点 $p$，**测试线段**是从 $p$ 到其在对侧表面上**最近点投影**的线段。

**Zero-offset 半面表示**（避免显式构造偏移面——这本身是困难问题）：
观察当 $a\to0$ 时最精确，此时偏移面与输入曲面/内外边界**重合，仅朝向不同**。为此在 $\mathcal{T}$ 中引入**半面（half-face）**：对共享胞 $c,c'$ 的内部面 $f$，半面 $h=(f,c)$ 是 $f$ 关联到 $c$ 的副本，朝外定向于 $c$，继承标签 $x_c$。

$$W(\mathbf{x})=\{(f,c):f\in F_{\mathcal{S}}\cup\Gamma(\mathbf{x}),\ c\in\operatorname{adj}(f)\}\tag{7}$$

**采样测试线段**（数值实现）：
- 用每个半面的**形心** $q_h$ 作为唯一采样点（一点面积求积）
- 几何面 $f$ 的两个半面**形心重合但标签与测试线段独立**
- 对 $h\in W^{I}$，选形心最近的 $t(h)\in W^{O}$，构造 $r_h=[q_h,q_{t(h)}]$（最近形心搜索近似最近点投影）
- 除目标为「重合的对侧半面」外，把起点朝关联胞形心方向位移 $10^{-8}$ 倍距离以消除源面歧义
- 交点数 $k_h=\mathcal{N}(r_h,\mathcal{S})$（与嵌入曲面的交点数）
- 端点仅在 $\bm{d}_h\cdot\bm{n}_{\text{target}}>0$ 时计入——$\bm{n}_{\text{target}}$ 由关联胞诱导，**故端点约定不依赖输入三角形朝向**

**面积加权缺陷证据**：
单次穿越线段的长度权重
$$\lambda_h=1-\exp\!\left(-\frac{\ell_h}{\max(\sqrt{A_h},\epsilon_A)}\right)\tag{10}$$
（$A_h$ 为半面面积，$\epsilon_A$ 为局部长度尺度的数值下界）

$$\phi(h\mid\mathbf{x})=\begin{cases}1,&k_h\neq 1\\ \lambda_h,&k_h=1,\ \ell_h>0\\ 0,&\text{否则}\end{cases}\tag{11}$$

离散能量
$$E_{\text{DE}}(\mathbf{x})=\sum_{h\in W(\mathbf{x})}A_h\phi(h\mid\mathbf{x})\tag{13}$$

**分解为输入项与成对项**（关键结构性洞察）：
$$E_{\text{DE}}(\mathbf{x})=\underbrace{\sum_{h\in H_{\mathcal{S}}}A_h\phi(h\mid\mathbf{x})}_{E_{\text{input}}(\mathbf{x})}+\underbrace{2\!\!\sum_{\substack{f\in F\setminus F_{\mathcal{S}}\\ \operatorname{adj}(f)=\{c,c'\}}}\!\!\operatorname{Area}(f)\,[x_c\neq x_{c'}]}_{E_{\text{pair}}(\mathbf{x})}\tag{15}$$

> **全 OUT 标注不是平凡零解**：只最小化 $\Gamma_{\text{ni}}$ 面积会让全 OUT 得零代价，但本文能量还评估输入支撑面上的标注相关对应关系——全 OUT 时每个输入支撑面的**两侧**都吃到零穿越惩罚，代价为 $2\sum_{f\in F_{\mathcal{S}}}\operatorname{Area}(f)$。

### 3.3 优化（交替策略）
能量高度非凸（最近对侧目标、测试线段、交点数全都依赖标注 $\mathbf{x}$）。采用交替：

**3.3.1 迭代图割提议**
1. 对当前标注 $\mathbf{x}^{(q)}$ 构造半面集、评估测试线段、**冻结**缺陷证据系数
2. 在 $\mathcal{T}$ 的**对偶图**上建二元图，每胞一节点，源/汇代表 IN/OUT
3. 每个非输入面 $f$（共享 $c,c'$）给一条 n-link，容量 $2\operatorname{Area}(f)$（式 16）
4. 计算域边界胞以无限权重固定为 OUT
5. 输入支撑半面提供**一元提议代价**：保留标签代价 $e_h=A_h\phi(h\mid\mathbf{x}^{(q)})$，翻转代价 $A_h-e_h$；对胞 $c$ 的输入支撑半面求和得 $D_c(y_c\mid\mathbf{x}^{(q)})$，用 t-link 编码
6. 提议能量
$$\widetilde{E}_q(\mathbf{y})=\sum_{c\in C}D_c(y_c\mid\mathbf{x}^{(q)})+\sum_{\substack{f\in F\setminus F_{\mathcal{S}}\\\operatorname{adj}(f)=\{c,c'\}}}2\operatorname{Area}(f)\,[y_c\neq y_{c'}]\tag{17}$$
冻结后是**子模**的 → 用 max-flow/min-cut 求**全局最优**

7. 割后重建半面集、评估**真实** $E_{\text{DE}}$；**仅当真实能量严格下降**才接受，否则丢弃提议、保留当前标注、结束图割阶段

**3.3.2 群组精修**
- **群组**：通过非输入面连通的同标签胞的最大集合。群组翻转 = 把所有可动胞翻成对标签。含计算域边界胞的群组固定为 OUT
- **贪心翻转**：接受使真实 $E_{\text{DE}}$ 严格下降最多的单次群组翻转
- **可变深度搜索**（Kernighan–Lin 风格）以跳出局部极小：迭代选择「翻转后（连同已选翻转）能量最低」的可动群组，选中后锁定；贪心选择**允许临时上升**以穿越不利中间态。构造长度 $m$ 的翻转序列后，**评估每个前缀**，保留最低能量前缀；仅当严格低于起始标注才接受整条序列
- **增量评估与交点缓存**：候选评估只更新受翻转影响的半面，其余能量贡献复用。因 $\mathcal{S}$ 固定，交点数按（源半面, 目标半面）对缓存
$$E'=E-\sum_{h\in D}e_h+\sum_{h\in D}e'_h\tag{18}$$

**3.3.3 主迭代与终止**
每次主迭代：保存当前标注与 $E_{\text{old}}$ → 跑图割 + 群组精修 → 全量评估 $E_{\text{new}}$ → 仅当 $E_{\text{new}}<E_{\text{old}}$ 接受，否则回滚终止。收敛判据
$$\frac{E_{\text{old}}-E_{\text{new}}}{\max(|E_{\text{old}}|,\epsilon)}\le\tau,\qquad \tau=10^{-3}\tag{19}$$
**有限终止保证**（每步接受严格下降，标注数有限），但**无全局最优保证**。

### 3.4 边界提取与后处理
提取 $\Gamma(\mathbf{x})$ 并按 IN 胞外向定向。有效嵌入（无翻转/退化胞）下界面**闭合且无自交**。

**非流形精修**（保证定理的关键）：
非流形点/边是 IN 胞边界的奇异性 → 通过**局部雕刻 IN 区域**消除：
1. 若关联胞是多面体，先用共享面的一致三角化**四面体化**
2. 对目标顶点 $v$，定义 $\mathcal{I}_v$（关联 IN 四面体）、$\mathcal{E}_v$（内部边）、$\mathcal{F}_v$（不含 $\mathcal{E}_v$ 中边的内部三角形）、$\mathcal{C}_v$（不含 $\mathcal{E}_v$ 边也不含 $\mathcal{F}_v$ 三角形的四面体）
3. 按序细分 $\mathcal{E}_v,\mathcal{F}_v,\mathcal{C}_v$。每个**相容恒星细分**在单纯形相对内部插点并一致细分所有关联四面体
$$\bm{p}=(1-\eta_{\text{nm}})\bm{v}+\eta_{\text{nm}}\bm{b}_\sigma,\qquad 0<\eta_{\text{nm}}<1\tag{20}$$
（$\bm{b}_\sigma$ 为 $\sigma$ 其他顶点的重心）
4. 细分完成后，把**仍含 $v$ 的 IN 子四面体全部重标为 OUT** → $v$ 从界面移除，其关联边界片被精修嵌入的面替换

**定理 3.1（流形精修）**：设 $\mathcal{T}_0$ 为有限、几何嵌入、相容四面体复形（胞非退化），其实现是三维分段线性流形。每个四面体标 IN 或 OUT，IN 胞之并 $\Omega_0$ 非空且严格位于计算域内部。则**单次遍历** $V_{\text{nm}}$（非流形顶点 + 非流形边端点）应用上述细分-重标规则，产生**闭合、嵌入、无自交**的分段线性二维流形 $\Gamma_N$。

## 创新点
1. **单次穿越一致性**：一个**方向无关**的判据，用测试线段与输入的**交点重数**评估候选实体解释——这是本文最本质的贡献，把「朝向恢复」与「内外分类」的耦合解开
2. **面积加权 Defect Evidence Energy** + **zero-offset 半面表示**：避免显式偏移面构造这一困难子问题
3. **迭代图割提议 + 群组精修**的交替优化，含 Kernighan–Lin 可变深度搜索与交点缓存
4. **相容恒星细分 + 胞重标**的局部非流形精修，**带流形性定理保证**
5. 全流程在 **fTetWild 四面体嵌入**与 **VolumeMesher 多面体嵌入**两种后端上都实现同一个分类器

## 复杂度分析
- **图割单次求解**：最大流/最小割，在对偶图上。节点 = 胞数 $O(|C|)$，n-link 数 = 非输入面数 $O(|F\setminus F_{\mathcal{S}}|)$，t-link 数 = 输入支撑半面数 $O(|F_{\mathcal{S}}|)$
- **测试线段构造**：每半面一次最近形心搜索（可用空间哈希加速），+ 与 $\mathcal{S}$ 的求交（用 BVH/八叉树加速）
- **能量评估**：$O(|W|)$（半面数）
- **增量评估**：单次群组翻转只更新受影响半面集 $D$，复用其余 → 远低于全量评估
- **群组精修可变深度**：序列长度 $m$ 个群组翻转 → $O(m)$ 次候选评估（各带增量更新）
- **主迭代**：每次至少一次图割（$O(\text{max-flow})$）+ 一次群组精修
- **非流形精修**：$O(|V_{\text{nm}}|\cdot\text{局部复杂度})$，局部四面体细分
- **空间复杂度**：$O(|C|+|F|+|E|)$ + 交点缓存

## 实验与结果
**硬件**：AMD Ryzen 9 9900X，64 GB RAM。**OpenCASCADE (OCCT)** 用于 CAD 输入镶嵌化；**cinolib** 与 **libigl** 用于网格处理。

**受控基准**（800 个输入）：100 个水密流形参考实体（50 ABC + 50 Thingi10K）
- **孔洞**：随机删面，删除面积比 $\rho_H\approx1\%,5\%,10\%$
- **自交**（仅 ABC，B-rep 模型）：选相邻面、扩展其参数边界并重新镶嵌化，面面积扩展比 $\rho_{\text{ext}}\approx10\%,15\%,20\%$
- **混合**：level-2 孔洞 + level-2 自交
- **朝向变体**：先造 level-2 孔洞，再把面聚成片随机翻转，反转面积分数 $\alpha\approx10\%,30\%,50\%$

**对比方法**：外侧洪泛填充（FF，阈值 $L/100, L/300, L/1000$，$L$ 为包围盒对角线）、广义缠绕数阈值化（GWN，阈值 0.5）、VolumeMesher（VM，默认设置）

**本文配置**：
- **Ours (Tet)**：fTetWild 四面体嵌入（**允许几何近似**）
- **Ours (Poly)**：VolumeMesher 多面体嵌入（**与原输入几何相容**）

**评价指标**（体积加权采样估计）
$$\mathrm{IoU}_{\text{IN}}=\frac{V_{\text{TP}}}{V_{\text{TP}}+V_{\text{FP}}+V_{\text{FN}}},\qquad e_{\triangle}=\frac{V_{\text{FP}}+V_{\text{FN}}}{\operatorname{Vol}(\Omega^*)}\tag{22,23}$$
采样方式：四面体胞直接采样，多面体胞**仅用于评估**细分四面体；每四面体均匀采样固定点数，权重 = 四面体体积/采样数；用清洁水密网格的 point-in-solid 查询取参考标签

**关键定性结论**（Fig. 5）：
- **Ours (Poly) 在前五个案例中最接近 GT**，但在最后一个混合缺陷案例中**保留了冗余几何**
- 分类器在**朝向不一致加剧时仍保持高分类精度**（这是方向无关判据的核心卖点，直接对比 GWN/VM 的退化）

**水密化结论**（自回归生成网格）：
> 输出**无开放边界、无非流形元素、无自交**，同时保持良好几何保真度。

## 局限性（论文自述，§5.1）
1. **计算可扩展性**：非凸优化 + 迭代图割 + 群组精修，对大网格代价高
2. **大开口与薄几何**：大空洞（超过局部网格尺度）与薄壁结构的处理困难
3. **非凸优化**：无全局最优保证，只能保证有限步内局部收敛
4. **图割阶段的全局性是「冻结系数下」的**——系数随标注变化，故整体只是近似
5. 论文 17 页；实现依赖 fTetWild / VolumeMesher 两个外部嵌入后端

## 开源参考
- **libigl**：`igl::signed_distance`, `igl::point_mesh_squared_distance`, `igl::copy_right`, `igl::orientable_patches`, `igl::marching_cubes`（论文明确使用 libigl + cinolib 做网格处理）
- **CGAL**：`CGAL::Polygon_mesh_processing::orient_polygon_soup`（朝向一致化预处理，可作为可选前处理）, `CGAL::Polygon_mesh_processing::remove_hole`（孔洞修补对照路线）, `CGAL::Polygon_mesh_processing::remove_self_intersections`, `CGAL::Polygon_mesh_processing::stitch_borders`, `CGAL::Surface_mesh_from_triangulation`
- **OpenMesh**：`OM::TriConnectivity`（半面/顶点-面邻接，本文的 half-face 结构与之类似）, `OM::remove_duplicate_faces`
- **外部后端**：
  - **fTetWild**（Ji et al.）— 四面体嵌入 + 广义缠绕数基线
  - **VolumeMesher** — 多面体嵌入 + 图割基线
  - **cinolib** — 论文使用的网格处理库
  - **OpenCASCADE (OCCT)** — CAD 输入镶嵌化
- **相关论文**：
  - Jacobson et al. — 广义缠绕数
  - Levy et al. — 缠绕数
  - Libigl 拓扑修复工具集

## 实现建议
- **实现难度**：**中—高**。数学核心（single-cross 判据 + 能量）清晰且优雅，但工程量不小：需要 (a) 体素嵌入后端（fTetWild / VolumeMesher 二选一），(b) 半面数据结构与最近形心搜索，(c) 测试线段与曲面的求交，(d) 图割（可用 maxflow / PyMaxflow / 自己实现 Boykov-Kolmogorov），(e) 群组连通分量 + Kernighan-Lin 变深度搜索，(f) 四面体/多面体相容 stellar 细分
- **数值稳定性**：
  - **交点数 $k_h$ 是离散量 → 能量对线段端点位置敏感**：线段恰好穿过输入面顶点或边时交点数会跳变，可能导致优化震荡。缓解：可用「穿越数 + 距离退化惩罚」的软化版本，或对退化情形（线段经过输入顶点）单独判定
  - **长度权重用 $\exp$ 形式是饱和的**（$1-e^{-x}$ 渐近 1）→ 长段惩罚有上界，不会过度主导
  - **图割阶段的冻结系数是主要近似来源**——系数陈旧时可能给出错误的割；但因为有「真实能量严格下降才接受」的守门，实际表现稳健
  - **群组翻转可能造成大范围拓扑改变**：贪心 + KL 变深度搜索理论上能穿越中间态，但若初始解很差可能陷入奇怪的局部极小。建议用多随机初始化 + 取最低能量结果
  - **全 OUT 初始化的能量很高但不无穷**（等于 $2\sum\operatorname{Area}$）→ 初始化选择会影响收敛路径
- **适用场景**：自回归/生成式网格产物的后处理（论文的主要验证场景）、扫描数据清洗、CAD 网格导出前的实体化、任何需要「实体解释」的布尔运算/仿真前处理
- **性能预期**：图割部分受 max-flow 主导，实测应以 fTetWild 四面体网格规模（百万级胞）估算；群组精修靠增量评估 + 交点缓存大幅提速
- **优先级建议**：**高**。自回归网格生成（MeshAnything / TRELLIS 类）目前普遍不保证水密，这个方法是生产可用的后处理环节
- **可落地切入点**：先只实现 Ours (Poly) 路线（VolumeMesher 多面体嵌入，与输入几何相容 → 几何保真更好，且多面体嵌入比四面体轻）；把 single-cross 判据与半面表示做扎实后再加图割优化（哪怕只用贪心单胞翻转 + 缓存，也应能work）

## 相关笔记
- [[2026-12-17-Breprevise-Agentic-Mesh-to-Brep-Reconstruction]] — B-rep 重建，涉及实体与拓扑一致性
- [[2026-12-20-BVHMesh-Face-First-Mesh-Generation]] — 生成的网格同样缺乏拓扑保证，本文的修复流程是其天然下游
- [[2026-12-13-VoxWeave-Watertight-Mesh-Reconstruction]] — VoxWeave 从多视图直接重建水密网格（不同路线：结构先验 vs 缺陷后处理）
- [[2026-12-23-TorchCAD-Differentiable-Implicit-Geometry-Kernel]] — 从源头保证实体一致性（隐式 CAD）的另一条路线
- [[几何处理]] · [[网格修复]] · [[水密网格]] · [[图割]] · [[拓扑修复]]
