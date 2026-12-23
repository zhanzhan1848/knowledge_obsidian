---
title: TorchCAD: A Differentiable Implicit Geometry Kernel
arxiv: 2612.37246
date: 2026-12-22
tags: [几何处理, 几何, CAD, 隐式建模, F-Rep, B-Rep, 可微几何, CSG, 网格提取, 特征网格, 干涉检测, 容差链, GPU]
source: arxiv
venue: arXiv preprint (cs.GR, cs.CE)
code: https://github.com/ (论文未直接给出仓库地址，v0.1 版本)
status: processed
---

# TorchCAD: A Differentiable Implicit Geometry Kernel

## 一句话总结
把 CAD 内核从「黑盒求值器」变成**原生可微、GPU 批量、且保留可引用面/边拓扑**的 CSG 隐式几何内核——用 CSG 树上的**连续"胜出余量"（winning margin）**度量实现面/边归属，既能提取带锐边与持久面标签的网格，又能做可微的面-面装配约束与实体-实体干涉检测，让 CAD 首次真正进入自动微分优化流水线。

## 问题定义
CAD 内核在工程中的三大用途：
1. **干涉检测**（interference check）——两实体是否碰撞
2. **面-面装配约束**（face-to-face assembly constraint）
3. **容差链分析**（tolerance stack-up）
4. **导出网格**给仿真工具

**核心痛点**：目前没有任何 CAD 内核**原生**提供可微形式的上述能力。现代 ML / 优化流水线只能把 CAD 当作**黑盒评估器**（black-box evaluator），梯度只能靠有限差分或代理模型，随设计变量数呈病态放大。

根源在**几何表示的内在矛盾**：

| 表示 | 可微性 | 可引用面/边 | 结论 |
|------|--------|-------------|------|
| **B-rep** | 差（面/边是离散拓扑实体，难以自动微分） | ✅ 天然可引用 | 工程友好但**不可微** |
| **F-rep** | ✅ 可微 + 可并行 | ❌ 只有场，没有可引用的面和边 | 优化友好但**缺工程语义** |

论文的核心洞察：**这个二元对立不是本质的**。只要在 CSG 树上设计一个**连续、可微的"面/边归属度量"**，就能同时拿到两者的优点。

## 核心方法

### 3 几何表示：SDF + CSG 树
采用 Hart (1996) / Osher & Fedkiw (2003) 的 **sdf 表示**。每个实体是一个程序 $T$，把空间坐标 $\bm{x}\in\mathbb{R}^3$ 与参数 $\bm{\theta}\in\mathbb{R}^p$ 映射到到表面的带符号距离 $F$。实体集合为 $S=\{F\le 0\}$，曲面为 $\{F=0\}$。

$T$ 等价于一棵 **CSG 树**，节点 $v$ 分为：
- **原子叶场**（atomic leaf field）：$f_v=\phi_v(\bm{x},\bm{\theta})$，严格区分于「box / cylinder / sphere」这类 helper primitive。例：圆柱 = 端盖平面 ∩ 轴对称面 → **3 个原子**。
- **布尔节点**（boolean $\Pi$）：min / max 及其平滑变体（SMin 近似倒圆角）、Inverse、Subtract
$$f_v(\bm{x},\bm{\theta})=\Pi\big(\{f_c(\bm{x},\bm{\theta})\}_{c\in\mathcal{C}_v}\big)$$
- **变换节点**（transform $\psi$，单子节点）：旋转、平移
$$f_v(\bm{x},\bm{\theta})=f_c(\psi^{-1}\bm{x},\bm{\theta})$$

原子分为三类：**flat（平面/半空间）、axisymmetric（轴对称）、freeform（自由曲面）**——这个分类是后续「面-面约束残差」度量所需。

**关键实现细节**：程序 $T$ 不仅返回复合场 $F$，还返回 CSG 树**任意节点集合** $\mathcal{V}$ 上的子场：
$$(\bm{x},\bm{\theta})\longmapsto F,\;\{f_v\}_{v\in\mathcal{V}}$$
通过自动微分可获得 $\nabla_{\bm{x}}F$、$\partial F/\partial\bm{\theta}$，且支持**高阶梯度**。

**批处理**：$T$ 可一次处理 $B$ 个参数集与 $N$ 个查询点，输出 $\mathbb{R}^{B\times N}$。这让**数百个几何**的装配求解、干涉检查可在 GPU 上并行——对蒙特卡洛容差分析是关键。

### 3.1 YAML DSL
```yaml
params: {boss_r: 0.5}
shapes:
  plate: {type: box, size: [2.4, 1.6, 0.4]}
  boss_circle: {type: circle, radius: $boss_r, center: [0.35, 0], plane: xy}
  boss: {type: extrude, shape: boss_circle, axis: z, min: -0.2, max: 0.6}
  bracket: {type: union, shapes: [plate, boss]}
output: bracket
```
- 参数以 `$x` 引用，可用 PyTorch tensor 覆盖
- 支持 `import` 组合为装配体
- 论文明确：**语法本身是次要的**——LLM 给基本文档即可泛化，无需专门调优语法（对 LLM 生成 CAD 流程很关键）

### 3.2 面归属：连续"胜出余量"（Winning Margin）★核心创新

**问题**：锐布尔运算（`max`/`min`）并不修改子节点的场值，只是**选择**哪个子节点「胜出」并向上传递。若只用锐布尔，那么 $F(\bm{x})$ 在局部就是某个叶的场。这个叶称为 **active leaf** $v^*$。

**论文的关键推进**：不是给离散的面打标签，而是给每个空间点 $\bm{x}$ 一个**连续的胜出余量** $m_v(\bm{x},\bm{\theta})\in\mathbb{R}$，度量「叶 $v$ 赢下路径上所有布尔运算的最小幅度」：

$$\boxed{m_v(\bm{x},\bm{\theta})=\min_{\Pi\text{ on path of }v}\Big[\operatorname{sgn}(\Pi)\big(f_{c'}(\bm{x},\bm{\theta})-f_c(\bm{x},\bm{\theta})\big)\Big]}$$

其中 $c$ 是路径上 $\Pi$ 的子节点，$c'$ 是其兄弟；$\operatorname{sgn}(\Pi)=+1$ 对 min（union），$-1$ 对 max（intersection/difference）。

- $m_v>0$ → 叶 $v$ 是 active leaf
- $m_v<0$ → 否

**面与边的归属**由此自然导出：
$$\Gamma_v=\{\bm{x}:\phi_v(\Psi_v^{-1}\bm{x},\bm{\theta})=0,\; m_v(\bm{x},\bm{\theta})\ge 0\}$$
$$\Gamma_{vw}=\{\bm{x}:\phi_v(\Psi_v^{-1}\bm{x},\bm{\theta})=\phi_w(\Psi_w^{-1}\bm{x},\bm{\theta})=0,\; m_v(\bm{x},\bm{\theta})=m_w(\bm{x},\bm{\theta})=0\}$$
（角点 = 三个叶为零且三个余量皆零）

**示例**：对 $F=\min(f_1,f_2)$，$m_1=f_2-f_1$，于是 $\{F=0\}$ 上 $\{f_1=0\}$ 的部分恰为 $\{m_1\ge 0\}$。

**平滑布尔扩展**：SMin 混合（半径 $r_\Pi$）时加上补偿项
$$m_v=\min_{\Pi\text{ on path}}\Big[\operatorname{sgn}(\Pi)(f_{c'}-f_c)-r_\Pi\Big]$$
并额外追踪混合区自身的余量 $m_{\text{blend}}=r_\Pi-|f_c-f_{c'}|$。

**为什么这个度量重要**：
1. **连续 + 可微** → 可用于梯度优化
2. **静态派生自 CSG 结构**（不依赖参数 $\bm{\theta}$）→ 标签**跨拓扑稳定**，参数剧变时不失效
3. **可被 LLM 稳健引用**——面名/边名直接从代码结构导出（如 `bracket/solid/boss/end (flat)`）

### 5 网格提取：Feature Meshing
**与现有方法的根本差异**：marching cubes / dc / extended MC 全部只作用于**单一复合场** $F$，因此网格永远是「单体曲面」——没有可选的面和边。TorchCAD 同时暴露叶场 $\phi_v$ 与余量 $m_v$，据此：

**(i) 带标签的面和边**：每个网格点归给余量为正的叶；边上的点归两个叶，角点归三个。

**(ii) 良态的锐边搜索**（关键工程价值）：在单一场 $F$ 中找锐边要找「折痕」（dc 用法线近似）。而在 TorchCAD 中，**锐边 = 两个光滑面的交线** → 这是**两个光滑曲面的交**，求解条件数远好。

**流程**（Fig. 6）：
1. **八叉树 + dmc 基网格**：八叉树仅在可能含曲面的胞内细分
$$|F(\bm{x}_C)|\le L\cdot r_C,\qquad L=1.1\ \text{（非 eikonal 场自动调高）}$$
避免细分辨率下的立方代价。API：`prog.mesh(surface='dmc')`
2. **Newton 精化**：每个点用 1–3 步 Newton 迭代落到 $F=0$
3. **Label**：按 $m_v(\bm{p}_i)>0$ 归叶
4. **Solve onto Edges**：对歧义单元（三个顶点不同叶），从两条歧义边的中点出发求解
$$\text{find }\bm{p}_{vw}\ \text{s.t.}\ \begin{pmatrix}\phi_v(\Psi_v^{-1}\bm{p}_{vw})\\ m_v(\bm{p}_{vw})-m_w(\bm{p}_{vw})\end{pmatrix}=\bm{0}$$
角点情形再加一行 $m_u$ 约束
$$\begin{pmatrix}\phi_u(\Psi_u^{-1}\bm{p}_{uvw})\\ m_u-m_v\\ m_u-m_w\end{pmatrix}=\bm{0}$$
> 论文特意说明：为何用 $m_v-m_w=0$ 而非第二个叶项——因为它对**混合（blend）**原生可用。
> 所有系统**并行 Gauss–Newton 投影**求解（最小范数步）——可行正是因为胜出余量连续可微。

5. **Split at Edges**：按固定模板拆分。三顶点两叶的三角形 → 1 个三角形 + 2 个三角形；角点三角形 → 围绕 $\bm{p}_{uvw}$ 的六三角形扇
6. **Refine & Relax**：切分超过两个基网格单元（锐边特征 4/3 单元）的边；翻转边去薄三角形；锐边邻域松弛；修复法向翻转单元
7. **Mesh Result**：`prog.feature_mesh(resolution=48)` → 每个三角形单元一个面标签，每条边 1–2 个，每个点 1–3+ 个面标签

### 5 可微性：隐式微分 + 最小二乘
网格提取含离散步骤（单元拆分），因此**先断开梯度计算网格，再单独重接梯度**：在最终网格处重新启用梯度求值一次，用**隐式微分**把 $\partial \bm{p}_i/\partial\bm{\theta}$ 挂到每个顶点。

锐边/角点处的梯度是**病态**的（点同时属于多个面）。解法：每个网格单元 $k$ 落在单一面 $v$ 上，故在单元形心 $\bm{c}_k$ 处安全计算 $\nabla f_v(\bm{c}_k)=\nabla F(\bm{c}_k)$ 与 $\partial f_v(\bm{c}_k)/\partial\bm{\theta}$，再对顶点 $\bm{p}_i$ 的相邻单元集 $\mathcal{N}(i)$ 解超定/欠定最小二乘系统：
$$\nabla F(\bm{c}_k)\cdot\frac{\partial\bm{p}_i}{\partial\bm{\theta}}=-\frac{\partial F}{\partial\bm{\theta}}(\bm{c}_k),\qquad \forall k\in\mathcal{N}(i)$$
系统通常 6 个方程（一个节点约接 6 个三角形单元），**秩**在面上为 1、锐边上为 2、角点上为 3 → 用带最小距离正则项的最小二乘（类似 dc）保证可逆。

**衍生物理量亦可微**：质量、重心、惯量、体积、表面积——因为它们由可微网格导出。

### 4 面-面约束残差 / 6 实体-实体干涉检测
- **面-面约束**：通过比较原子叶在变换后的场来度量两面的配对残差（原子分 flat/axisymmetric/freeform 三类，度量方式不同）
- **实体-实体干涉**：不用零水平集提取（那会引入离散化损失），而是**直接离散化可能干涉的体积区域**，用八叉树避免立方代价，只用复合场 $F_A, F_B$，不用子场与余量

### 7 案例研究
**7.1 可微容差链优化**（LiDAR 光模块）
- 装配 4 组件，3-2-1 定位（face mates + LM 求解器）
- 蒙特卡洛采样偏差 $P_f\approx\frac1N\sum_i \mathbb{1}\{g(\bm{d}_i)\le 0\}$，$g=\min(g^{\text{fit}},g^{\text{ray}})$
- 用 **sigmoid 平滑 + 链式法则**求梯度
$$\frac{\partial P_f}{\partial\sigma_j}\approx-\frac{1}{N\tau}\sum_i\mathcal{S}'\!\left(-\frac{g(\bm{d}_i)}{\tau}\right)\frac{\partial g(\bm{d}_i)}{\partial d_j}u_{ij}$$
其中 $\partial g/\partial d_j$ 经光线路径追踪反传 + 装配解处的隐函数定理得到
- **对比似然比估计器**（Glynn 1990，非可微几何的标准做法）：
$$\frac{\partial P_f}{\partial\sigma_j}\approx\frac1N\sum_i\mathbb{1}\{g(\bm{d}_i)\le0\}\frac{u_{ij}^2-1}{\sigma_j}$$
- **结果**：链式法则梯度在 **30 次 MMA 迭代内**达到目标 $P_f\le10^{-2}$；似然比梯度**噪声大**，优化器卡在大违约处不收敛
- 案例规模：$\bm{\theta}\in\mathbb{R}^{200}$，$\bm{\sigma}\in\mathbb{R}^{79}$

**7.2 可微仿真器的几何生成**（并行通道冷板）
- 自由参数为冷却流道宽度 $w_1,\dots,w_7$
- 2.5D Hele-Shaw 流动 + `prog.volume_mesh()`（isosurface stuffing）+ TorchFEM 稳态热传导
- 目标 $J=\sum_c P_c\bar{T}_c/\sum_c P_c$（功率加权平均芯片温度），约束冷却体积不变
- **自然发生拓扑变化**：远离 SoC 的流道在优化中完全闭合（通道 7、6、2 在第 5→9 次迭代间闭合）
- 面命名**跨拓扑变化保持稳定**

## 创新点
1. **Winning Margin**：CSG 树上连续可微的叶-面归属度量，弥合 B-rep「可引用」与 F-rep「可微」的鸿沟。面/边标签**静态派生自 CSG 结构**，跨拓扑稳定、LLM 可稳健引用
2. **良态锐边搜索**：把「在复合场中找折痕」转为「求两个光滑叶场的交线」→ 条件数大幅改善
3. **面-面可微约束 + 实体-实体干涉检测**，运行在 GPU 上、批处理
4. **带持久面/边标签的锐边网格提取**，配合隐式微分 + 最小二乘重接梯度
5. **端到端可微容差链优化**：用链式法则替代似然比估计器，30 次迭代内收敛（非可微几何通常需要噪声梯度 + 大量迭代）

## 复杂度分析
- **场求值**：$O(N)$ 每点，$O(BN)$ 批量；GPU 并行度高，树的求值高度可并行
- **网格提取**：八叉树自适应，复杂度随表面复杂度而非分辨率立方增长（对比稠密网格 $O(R^3)$）
- **锐边求解**：每歧义单元一次 2×2（或 3×3）非线性最小二乘 Gauss–Newton，**并行**
- **干涉检测**：八叉树只在可能干涉区细分
- **容差优化**：每次 MC 采样需一次装配求解 + 光线追踪；反传相对正向计算**开销可忽略**
- **空间复杂度**：$O(BN)$ 场值 + $O(\text{mesh size})$ 网格

## 实验与结果
- **案例 1（LiDAR 容差链）**：$\bm{\theta}\in\mathbb{R}^{200}$、$\bm{\sigma}\in\mathbb{R}^{79}$。链式法则梯度 30 次 MMA 迭代达 $P_f\le10^{-2}$；似然比梯度（$N=1\mathrm{k}$ 与 $N=4\mathrm{k}$）均**卡住**
- **案例 2（冷板拓扑优化）**：7 个流道宽度参数，优化自然产生流道闭合（拓扑变化），面命名保持稳定
- 论文声明 16 页、17 图、2 表，v0.1 版本

## 局限性（论文自述）
1. **计算开销**：隐式表示因求值点数量多而计算密集；八叉树与 CUDA 部分缓解，但 CSG 结构变更时需数秒编译时间。改进方向：按区域裁剪 CSG 树（Keeter 2020 / Barbier et al. 2025）
2. **尚不支持 fillet / chamfer**（个别边上的倒角），**作者自评为重大限制**（其他隐式内核亦然）。推测其边引用/边查找机制可提供路径（如求解 blend solid 位置），但是否会重现 B-rep 的鲁棒性问题**不确定**
3. **尚无通用多边形与 2D sketching 工具**
4. **边/面查找依赖高质量基网格**：细特征若被基网格欠采样则会漏掉或破碎；低分辨率下会发出警告
5. **仅支持面-面配对**：面-边、边-边约束缺失（实现上只需评估 3/4 个叶的余量与变换，应属直接可加）
6. **神经隐式仅作为单一原子原语**，尚无法识别面和边

## 开源参考
- **libigl**：无直接对应（本文为 CAD 内核，非网格库）；间接相关——`igl::slice`, `igl::copyprimal`, `igl::point_mesh_squared_distance`
- **CGAL**：`CGAL::Polygon_mesh_processing`, `CGAL::Polygon_mesh_processing::measure`, `CGAL::Euler_angles`（若后续要 B-rep ↔ 网格桥接）
- **OpenCASCADE (OCCT)**：B-rep 路线对照实现（论文明确以 OCCT 作为参照）
- **相关论文/项目**：
  - Hart (1996) — SDF 表示基础
  - Osher & Fedkiw (2003) — Level Set Methods
  - Requicha & Voelcker (1985) — B-rep CSG 中的边引用（思想源头）
  - Ju et al. (2002) — Dual Contouring（最小二乘梯度重接）
  - Remelli et al. (2020) — 隐式微分
  - Keeter (2020) — 隐式 CAD 内核，区域化 CSG 树裁剪
  - Pasko et al. (2005) — 区域化 blend solid
  - Du et al. (2022), Ju et al. (2024) — 隐式表面网络
  - GQN / FreeCAD 的 CSG 路线

## 实现建议
- **实现难度**：**中—高**。核心的 winning margin 数学简单（沿 CSG 路径取 min），但工程量不小：需要 (a) 可微 CSG 树解释器（PyTorch / CUDA 两种后端），(b) 八叉树自适应细分，(c) 并行 Gauss–Newton 边缘求解，(d) 隐式微分 + 最小二乘梯度重接，(e) LM 装配求解器
- **数值稳定性**：
  - 胜出余量在叶边界处连续但**导数跳变**（min 算子的固有特性）→ 面归属在边界附近对参数敏感。缓解：用余量做软分配（类似 soft-argmax）而非硬阈值
  - `subtract`/`inverse` 时 active leaf 的场取负，余量符号需相应翻转 —— 论文脚注已指出，实现时容易出错
  - 锐边最小二乘系统**欠定**（秩 1/2/3），必须加最小范数正则，否则解会沿切向任意漂移
  - Gauss–Newton 需要良好的初值：论文用「边中点」+「单元中心」作为初值是合理的
- **适用场景**：几何参数优化（拓扑优化、参数化设计）、CAD + ML 混合流水线、LLM 生成可执行 CAD、容差链分析、机器人装配规划
- **性能预期**：相比有限差分，梯度成本几乎为零（反传 vs 正向 1:1），这是最大的实用价值
- **优先级建议**：**高**。它填补了社区里一个明确的空缺——「可微 + 可引用拓扑」的 CAD 内核目前几乎空白（FreeCAD/OpenCascade 不可微，深度几何库无 CAD 语义）
- **可落地切入点**：先用 PyTorch 后端（不需要 CUDA 编译）复现 winning margin + feature_mesh，再接 PyTorch autograd 做最小案例（容差链优化），最后才上 CUDA

## 相关笔记
- [[2026-12-17-Breprevise-Agentic-Mesh-to-Brep-Reconstruction]] — B-rep ↔ 网格重建，与本文的「可引用拓扑」目标互补
- [[2026-12-17-Rationality-Swung-Surfaces-Parametrization]] — 参数化方向
- [[2026-12-21-Coarse-to-Fine-Meshing-Normal-Integration-Photometric-Stereo]] — 自适应网格生成
- [[2026-12-18-Perceptually-Uniform-Sliders-for-3D-Editing]] — 几何编辑交互
- [[几何处理]] · [[CAD]] · [[隐式几何]] · [[可微几何]]
