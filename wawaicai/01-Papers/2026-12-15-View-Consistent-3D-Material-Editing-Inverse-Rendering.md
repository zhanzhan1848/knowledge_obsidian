---
title: View-Consistent 3D Material Editing with Physically Based Inverse Rendering
arxiv: 2612.25265
date: 2026-12-15
tags: [几何处理, 几何, 逆渲染, UV展开, SDF重建, PBR材质, 交互式选择, 材质分组]
source: arxiv
---

# View-Consistent 3D Material Editing with Physically Based Inverse Rendering

## 一句话总结
从标定多视角图像重建 UV 参数化网格后，用**可微物理逆渲染**（DiffReg 路线）恢复空间变化的 base colour / metallicity / roughness，再把这些 PBR 参数当作**物理动机的材质描述子**在共享 UV 图集上聚类成"材质组"，实现**一次点击即选中全部对应表面区域**（含空间不连通与被遮挡区域）的视图一致材质编辑，IoU 95.78%~99.29%、在线延迟仅 1.56~1.72 ms。

## 问题定义

### 核心挑战

交互式材质编辑需要识别"哪些表面区域应当一起编辑"，包括**空间上不连通**或在**提示视角中被遮挡**的区域。问题在于：

1. **外观不能直接判材质**：光照、阴影、高光、视角都会显著改变同一材质的外观 ⟹ 从图像外观做材质分组不可靠
2. **逐视角独立估计会漂移**：若对每个视角单独估计材质参数，不同视角的结果不一致（KHN26 指出的问题）
3. **已有方法要么依赖查询、要么缺共享表示**：
   - Materialistic (SPG*23)、MAOAM (PDK*26)：**图像空间**内的查询条件化材质相似度
   - SAMa (FGG*26)：已有 3D 资产上的**视图一致材质对应**，但用**查询条件化**的学习相似度
   - 从多视角照片编辑则**同时需要重建共享材质表示 + 识别应共同编辑的表面区域**

### 目标

从标定多视角图像重建**可编辑的 3D 资产**，支持高效、**视图一致**的材质选择与编辑，且**用户交互最少**（一次点击）、**无需逐次优化**。

## 核心方法

### 四阶段流水线

```
输入：标定多视角图像 I = {I_i}_{i=1..N} + 相机 {C_i}；假设光照跨视角近似恒定

┌── 阶段 A：几何重建 ──────────────────────────────────┐
│  SDF 优化（DiffReg 路线）→ Marching Cubes 抽取零水平集  │
│  → 三角网格 G → 【UV 参数化】→ 共享 UV 图集              │
│  网格 G 在材质/光照优化全程【固定不变】                  │
└──────────────────────────────────────────────────────┘
                        ↓
┌── 阶段 B：可微物理逆渲染（DiffReg 路线）──────────────┐
│  联合估计：空间变化材质场 M（base colour / metal /     │
│            roughness）+ 环境贴图 L                       │
│  以逐视角材质预测作为【相似性先验】正则化                │
│  恢复的 PBR 参数既用于渲染/重光照，也作为【材质描述子】  │
└──────────────────────────────────────────────────────┘
                        ↓
┌── 阶段 C：UV 空间材质分组（交互前一次性预计算）───────┐
│  描述子 d(u)（按逐属性容差缩放）                        │
│  → 最远优先初始化 + ≤20 轮 Lloyd K-means                │
│  → 全图集分配 A(u) → 标签图 A                           │
│  ⟹ 一个材质组可跨多个 UV chart 与不连通网格分量          │
└──────────────────────────────────────────────────────┘
                        ↓
┌── 阶段 D：交互（在线，每帧 1.6 ms）───────────────────┐
│  图像空间点击 → 映射到 UV 坐标 u*                       │
│  → 查标签图 A(u*) → 得到整组                            │
│  → 构造二值 UV 掩膜 → 跨视角一致                        │
│  → 编辑共享 UV 图集对应材质通道 → 可在新光照下重光照     │
└──────────────────────────────────────────────────────┘
```

**核心洞察**：**不要在交互时做相似性推理**，而是在交互**之前**把材质属性聚类成标签；这样一次点击就是查表，既快又天然跨视角一致（因为标签活在**共享 UV 域**里，而非图像域里）。

### 关键技术

| 技术 | 说明 |
|------|------|
| **SDF → Marching Cubes → UV 参数化** | 沿用 DiffReg [LWXZ26]：优化 SDF，用 Marching Cubes 抽取零水平集为三角网格 $G$，再做 UV 参数化；UV 图集是**跨视角唯一的共享表面坐标系** |
| **几何固定策略** | 网格 $G$ 在材质与光照优化全程固定 ⟹ 材质优化不与几何优化耦合，避免病态耦合 |
| **逐属性相似容差缩放描述子** | $d(u) = [c(u)^T/\sqrt{3\tau_c},\ m(u)/\sqrt{3}\tau_m,\ r(u)/\sqrt{3}\tau_r]^T$；当 RGB 三通道 RMS 差恰为 $\tau_c$、metallicity 与 roughness 绝对差恰为 $\tau_m, \tau_r$ 时，**三属性对平方距离的贡献相等**；容差越大 ⟹ 该属性对聚类越不敏感 |
| **最远优先中心初始化** | 首个中心取**最接近采样均值**的描述子；之后每步取**离其最近现有中心最远**的采样描述子；终止条件：所有采样描述子到最近中心距离 ≤ 1 单位，或达 $K_{\max}$ |
| **Lloyd K-means 精修** | 至多 **20 轮**（分配 → 用均值替换中心）；**移除空簇与重复簇** ⟹ 最终材质组数可能少于初始 $K$ |
| **全图集补扫** | 均匀下采样会漏掉**面积小但材质独特**的区域；自动模式下扫描**所有有效体素**，若最远有效体素到最近中心距离 > 1 且簇预算允许 ⟹ 补入为新代表 |
| **点击 → UV 映射** | 图像空间点击 → $u^* = \Phi_{UV}(\cdot)$（图像像素到 UV 图集对应表面位置的映射） |
| **二值 UV 掩膜** | 在 UV 域内构造二值掩膜 ⟹ **任何视角都得到相同掩膜**；掩膜覆盖所有对应表面区域 |
| **材质编辑与重光照** | 编辑共享 UV 图集中的选中材质通道；替换环境贴图即可对编辑后资产在新光照下重光照 |
| **可微 PBR 渲染器 $\mathcal{R}$** | 材质场 $\mathcal{M}$ 与环境光照 $\mathcal{L}$ 通过 $\mathcal{R}$ 渲染，与观测图像比对求梯度 |
| **逐视角材质预测作为相似性先验** | 借鉴 DiffReg：独立预测的材质在不同视角会漂移 ⟹ 用逐视角预测作为相似性先验来正则化共享材质重建 |
| **弱观测区域处理** | 有效 UV 域可能含弱观测区域，材质参数可靠性低 ⟹ 通过"全图集补扫"提升覆盖率 |

## 创新点

- **统一框架**：把多视角逆渲染与**视图一致 3D 材质选择/编辑**整合，用**共享 UV 表示**让恢复的材质参数同时充当「选择描述子」与「可编辑表面属性」
- **材质分组策略**：按**逐属性相似容差**缩放恢复的 base colour / metallicity / roughness ⟹ 空间上不连通但材质相近的区域可共享同一标签
- **O(1) 交互机制**：用**预计算 UV 标签**实现单次点击选择，支持追加点击精化（**无需重算分区**）；**不需要单独训练选择模型**，也不需要查询相关优化
- **物理动机**而非学习相似度：材质描述子来自**物理可解释的反射率参数**，对光照/高光/阴影天然鲁棒
- **延迟比 SOTA 低 3 个数量级**：1.56~1.72 ms vs SAMa 的 0.98~2.05 s（**快 570~1800 倍**）
- **遮挡鲁棒**：点击点在 held-out 视角被遮挡时，仍能选中正确材质组（遮挡子集 IoU 97.21%）

## 关键公式与算法流程

### 材质表示

$$\mathcal{M}(\mathbf{u}) = \big[\mathbf{c}(\mathbf{u})^{\mathsf{T}},\ m(\mathbf{u}),\ r(\mathbf{u})\big]^{\mathsf{T}}$$

其中 $\mathbf{c}(\mathbf{u}) \in [0,1]^3$ 为 linear-RGB base colour，$m(\mathbf{u}) \in [0,1]$ 为 metallicity，$r(\mathbf{u}) \in [0.05,1]$ 为 roughness。远场光照用按入射方向 $\boldsymbol{\omega}$ 参数化的环境贴图 $\mathcal{L}(\boldsymbol{\omega})$ 表示。

### 可微渲染与 PBIR 目标

$$\hat{I}_i = \mathcal{R}\big(\mathcal{G}, \mathcal{M}, \mathcal{L}; \mathbf{C}_i\big)$$

$$\mathcal{J}_{\mathrm{PBIR}} = \sum_{i=1}^{N} \mathcal{J}_{\mathrm{photo}}\big(\hat{I}_i, I_i; \Omega_i\big) + \lambda_{\mathrm{sim}}\mathcal{J}_{\mathrm{sim}}$$

$\mathcal{J}_{\mathrm{photo}}$ 为**相对均方光度误差**，$\Omega_i$ 含前景与网格覆盖权重；$\mathcal{J}_{\mathrm{sim}}$ 惩罚被判定为相似区域之间恢复材质的差异。

### 材质描述子（逐属性容差缩放）

$$\mathbf{d}(\mathbf{u}) = \left[\frac{\mathbf{c}(\mathbf{u})^{\mathsf{T}}}{3\tau_c},\ \frac{m(\mathbf{u})}{\sqrt{3}\,\tau_m},\ \frac{r(\mathbf{u})}{\sqrt{3}\,\tau_r}\right]^{\mathsf{T}}$$

（注意 base colour 项分母为 $3\tau_c$ —— 因 RGB 三通道各自贡献 $\tau_c^2/3$ 的平方距离，三通道 RMS 差恰为 $\tau_c$ 时总贡献为 $\tau_c^2$。）

### 全图集标签分配

$$A(\mathbf{u}) = \underset{k \in \{1,\dots,K\}}{\arg\min}\ \big\Vert \mathbf{d}(\mathbf{u}) - \boldsymbol{\mu}_k \big\Vert_2^2$$

$A(\mathbf{u}) \in \{1,\dots,K\}$ 为标签图；$U_{\mathrm{valid}}$ 之外的体素保持未分配。

### 二值 UV 掩膜（选择）

$$\mathbf{S}(\mathbf{u}) = \mathbf{1}\big[A(\mathbf{u}) = k^{*}\big], \qquad \mathbf{u} \in \mathcal{U}_{\mathrm{valid}}$$

其中 $k^{*} = A(\mathbf{u}^{*})$，$\mathbf{u}^{*}$ 由图像点击映射得到。

### 算法流程

```
【离线，一次性】
Step 1  SDF 优化 → Marching Cubes → 三角网格 G
Step 2  UV 参数化 G → 共享 UV 图集；网格 G 固定
Step 3  联合优化 (M, L)：
          for 每个相机 C_i:
              渲染 Î_i = R(G, M, L; C_i)
              累加 J_photo(Î_i, I_i; Ω_i)
          累加 λ_sim · J_sim（逐视角材质预测作相似性先验）
Step 4  计算描述子 d(u)（u ∈ U_valid）
Step 5  最远优先初始化中心：
          中心_1 ← 最接近采样均值的描述子
          重复：取离最近中心最远的采样描述子作为新中心
          直到所有采样描述子到最近中心距离 ≤ 1 或达 K_max
Step 6  ≤20 轮 Lloyd K-means 精修；移除空簇与重复簇
Step 7  全图集补扫：对所有有效体素，若最远者到最近中心距离 > 1 且预算允许 → 补入
Step 8  全图集分配 A(u) = argmin_k ||d(u) - μ_k||² → 标签图 A

【在线，每次点击（~1.6 ms）】
Step 9  图像点击像素 → u* = Φ_UV(点击)
Step 10 k* = A(u*)；构造 S(u) = 1[A(u) = k*]
Step 11 编辑 UV 图集材质通道（可追加点击合并多组掩膜精化）
Step 12 （可选）替换环境贴图 → 新光照下重光照
```

### 评估指标

$$\mathrm{IoU} = \frac{\sum_{v} \mathrm{TP}_{v}}{\sum_{v}\big(\mathrm{TP}_{v} + \mathrm{FP}_{v} + \mathrm{FN}_{v}\big)}$$

在 held-out 视角上评估（掩膜通过 ray casting 投影到 held-out 视角）。

## 复杂度分析

- 时间复杂度：
  - **几何重建**：SDF 优化 + Marching Cubes + UV 参数化（隐式优化主导，$O(\text{迭代数} \times \text{体素数})$）
  - **材质场表示**：**低维参数化纹理表示**（参 Intrinsic Image Fusion [KHN26]）⟹ 参数量远低于稠密纹理图
  - **聚类（一次性）**：最远优先初始化 $O(|S| \cdot K)$；Lloyd 精修 $\le 20$ 轮 × $O(|S| \cdot K)$ ⟹ 合计 $O(20 \cdot |S| \cdot K)$
  - **全图集补扫**：$O(|U_{\mathrm{valid}}| \cdot K)$
  - **标签分配**：$O(|U_{\mathrm{valid}}| \cdot K)$，可并行
  - **在线选择（每次点击）**：**O(1) UV 标签查表** + 掩膜构造 $O(A)$（$A$ 为掩膜像素数）
  - **实测在线延迟**：**1.56 ~ 1.72 ms**（方差 $2.0\times10^{-8} \sim 2.3\times10^{-8}\ s^2$）；对比 SAMa 的 0.98 ~ 2.05 s ⟹ **快约 570 ~ 1800 倍**
- 空间复杂度：低维材质参数 + 标签图（$|U_{\mathrm{valid}}|$ 字节/texel）+ 描述子缓存 $O(|S|)$；**不需要查询相关的网络推理内存**
- 对比基线复杂度：SAMa 需**微调**材质相似性模型（离线）+ 逐次推理；Graph Seed 需在**表面图上传播**种子影响 ⟹ 均为 query-dependent

## 实验与结果

### 资产与评估协议

3 个资产：**red–blue block**（红蓝块）、**gnome**（地精）、**Hot Dog**（热狗）。每场景 **16 次选择试验**，跨 **4 个提示视角**、**2 个目标材质**；每个材质每视角两次试验位置（一次内部、一次近边界）。held-out 视角数：red–blue block 14、gnome 10、Hot Dog 66。用 **14 / 14 / 34** 个验证视角确定图传播与材质分组参数；最终产生 **4 / 16 / 25** 个材质组。

### 选择精度与延迟（Table 3）

| 场景 | 方法 | 平均 IoU (%) ↑ | IoU 方差 | 平均延迟 (s) ↓ |
|---|---|---|---|---|
| Red–blue block | SAMa | 99.33 | 3.83e-7 | 1.531 |
| | Graph Seed | 99.28 | 8.78e-8 | 1.379 |
| | **Ours** | **99.29** | 2.31e-7 | **0.001715** |
| Gnome | SAMa | 93.28 | 1.04e-2 | 0.9825 |
| | Graph Seed | 97.79 | 1.45e-4 | 0.3304 |
| | **Ours** | 97.03 | 1.44e-4 | **0.001559** |
| Hot Dog | SAMa | 73.81 | 8.78e-2 | 2.049 |
| | Graph Seed | **97.48** | 1.57e-4 | 1.217 |
| | **Ours** | 95.78 | 1.20e-6 | **0.001584** |

⟹ 本文在 IoU 上与最强基线持平或接近（红块 99.29 略胜），但**延迟低 3 个数量级**，且**方差极小**（Hot Dog 上 1.20e-6 vs SAMa 的 8.78e-2，好 **7 万倍**）。

### 描述子消融（Table 2，gnome）

| 分组描述子 | 组数 | 全视角 IoU (%) ↑ | 遮挡子集 (%) ↑ |
|---|---|---|---|
| 自适应聚类：Fused RGB | 2 | 10.95 | 11.30 |
| 自适应聚类：恢复的 base colour | 6 | 59.27 | 59.59 |
| **自适应聚类：完整恢复 PBR** | 16 | **97.03** | **97.21** |
| 固定 K=16：Fused RGB | 16 | 35.99 | 34.65 |
| 固定 K=16：恢复的 base colour | 16 | 52.91 | 54.19 |
| 固定 K=16：完整恢复 PBR | 16 | 95.54 | 96.47 |

⟹ 在 K=16 时，**加入 metallicity 与 roughness 使平均 IoU 相对"仅 base colour"提升 42.63 个百分点**；遮挡子集（88 个"点击点被遮挡但目标材质仍可见"的点击–视角对）同样有效 ⟹ **组合恢复的反射率参数确实能区分材质**。
⟹ 同时可见：直接用 **Fused RGB** 做描述子几乎无效（10.95%）——必须做**物理反演**才能得到可用描述子。

### 种子大小消融（Table 1）

把种子限制为**单个像素**时，平均 held-out IoU 降到 **0.03% 以下**；使用整个预计算材质组时平均 IoU 达 **95.78 ~ 99.29%** ⟹ **预计算分组的必要性得到直接验证**。

### 定性结果

展示跨视角一致的材质编辑，以及在**新光照下的重光照**效果（合成物体与真实拍摄的物体两种）。

## 局限性

- **完全依赖 DiffReg 的重建质量**：SDF 重建、UV 参数化、材质逆渲染全部沿用 DiffReg [LWXZ26] ⟹ 本文方法的质量上限由上游决定，论文未改进几何重建本身
- **假设光照跨视角近似恒定**：论文明确假设"unknown illumination that is approximately constant across the input views" ⟹ 对户外/强变化光照场景不成立
- **几何–材质歧义**：物理逆渲染在几何、反射率、光照之间存在固有歧义，不同参数配置可解释相似观测 ⟹ 弱观测区域的材质参数可靠性低
- **自适应聚类的组数依赖数据**：自动模式组数由 $K_{\max}$ 与"距离 ≤ 1"规则共同决定，**需按资产调参**（实验中用 14/14/34 个验证视角调参）；自动模式（97.03）与固定 K=16（95.54）差异明显 ⟹ **调参敏感度**
- **固定 K 会损失自适应收益**
- **Gnome 上绝对精度略低于 Graph Seed**（97.03 vs 97.79），虽然方差好 72 倍
- **未处理视图间材质不一致的极端情况**：若某视角材质预测本身错误，会污染共享材质的正则化
- **代码未公开**：论文未给出官方仓库（重建部分采用 DiffReg 的公开实现）
- **多点击精化的语义**：当目标材质跨多个组时，需追加点击合并掩膜 —— 但"哪些组该合并"仍需人工判断

## 实现建议与开源参考

### 🥢 可行性分析：UV 图集材质分组与视图一致编辑

**技术概述**：把 PBR 逆渲染恢复的反射率参数当作材质描述子，在共享 UV 图集上按逐属性容差缩放后聚类成可复用材质组，实现 O(1) 的单次点击选择与跨视角一致的材质编辑。

**算法复杂度**
- 时间：离线重建主导（隐式优化）；聚类 $O(20|S|K + |U_{\mathrm{valid}}|K)$；在线选择 O(1) 查表 + $O(A)$ 掩膜
- 空间：低维材质参数 + UV 标签图

**实现难度**：**中**
- 数值稳定性：**中等**——
  - ✅ 有利因素：材质场用**低维参数化纹理**（非稠密贴图）⟹ 优化条件好；分组是纯离散操作，无数值问题
  - ⚠️ 风险点：① **几何–材质–光照三角歧义**是逆渲染的根本不稳定源（几何固定策略缓解但不消除）；② $\sqrt{3}\tau$ 缩放要求容差 $\tau$ 不为 0（否则除零）；③ K-means 对初始化敏感（最远优先已缓解，但仍可能陷入局部解）；④ 全图集补扫会引入**弱观测区域的不可靠材质**作为新中心
  - ⚠️ 建议：材质场用低维参数化 + 强 photometric 权重；聚类后人工检查组数
- 依赖项：**DiffReg 公开实现**（SDF 重建 + UV 参数化 + 材质逆渲染）、可微 PBR 渲染器（`nvdiffrast` / Mitsuba 2 / redner）、Marching Cubes（`skimage.measure.marching_cubes` / `mcubes` / CGAL `Polygon_mesh_processing::march_cube`）、UV 参数化（xatlas / libigl `uv_param`）、K-means（`sklearn.cluster.KMeans`）
- **工程难点**：① UV 参数化的 seam 与 chart 一致性（材质组可跨 chart ⟹ 需要共享标签图而非逐 chart 独立）；② 点击 → UV 的精确映射（需 ray casting 到三角网格再取 UV 坐标）；③ 弱观测区域的材质补全

**推荐结论**：✅ **推荐实现（作为交互式材质编辑管线）**
- **价值点明确**：
  1. **"预计算分区 + O(1) 查表"的交互范式**——比任何 query-dependent 方法快 3 个数量级，且不需额外训练选择模型，这是**架构层面的胜利**
  2. **"物理参数即描述子"**——用 base colour / metallic / roughness 做材质描述子，比 Fused RGB 提升 42.63 个百分点的 IoU，是**领域知识的正确注入**
  3. **逐属性容差**给用户三个独立粒度旋钮，是很好的产品设计
- ⚠️ **落地建议**：
  - 优先实现 **描述子 + 分组 + O(1) 选择**这三步（可脱离完整 DiffReg，先用任何 UV 网格 + 简单 albedo 估计做原型）
  - 再接入 **DiffReg 逆渲染**提升描述子质量
  - **务必做种子大小消融**（论文 Table 1：单像素种子 IoU < 0.03%）——这是"必须用整组而非种子"的关键证据
- ❌ **不建议**：直接照抄全流程（SDF 重建 + 逆渲染）——成本高且质量上限被 DiffReg 锁定；应优先复用现有 DiffReg 实现
- 📌 定位：**交互式 3D 编辑工具**，落在几何处理与 HCI 交叉带；对"材质分组"这一子问题有独立的算法价值

**开源参考**：
- **DiffReg**（重建与材质逆渲染的公开实现）—— 本文直接依赖
- **Marching Cubes**：`skimage.measure.marching_cubes`、`mcubes`；**CGAL** `CGAL::Polygon_mesh_processing::march_cube`
- **UV 参数化**：**libigl** `igl::uv_param`（无 seam 的最小拉伸映射）、**xatlas**（带 seam/packing 的工业级方案）、**libigl** `igl::read_triangle_soup` / `igl::flip_triangles`（UV 定向）
- **可微 PBR 渲染**：`nvdiffrast`（快速可微光栅）、**Mitsuba 2**（物理渲染 + 可微）、`redner`
- **材质场表示**：低维参数化纹理（Intrinsic Image Fusion [KHN26] 思路）；**PMP** `PMP::Texture`（纹理参数化容器）
- **K-means**：`sklearn.cluster.KMeans`（或自写 Lloyd 迭代以便控制 ≤20 轮与空簇移除）
- **点击 → UV 映射**：**libigl** `igl::ray` / `igl::ray_box` / `igl::embree::ray_cast`（ray casting 到三角形）、**open3d** `o3d.t.geometry.RaycastingScene`（GPU ray casting，`compute_closest_points` 可直接取 primitive id → 面 → UV）
- **trimesh**：`trimesh.ray.ray_pyembree`（带 UV 属性的射线求交）、`trimesh.load(..., process=False)`（保留 UV）
- **OpenMesh**：读取带 UV 的网格
- **Gmsh**：`gmsh::Model` 中的 UV 参数化工具（若需重新生成 chart）
- 论文代码：论文未提供公开仓库

**传递给 @墨鱼丸**：这篇的核心思想值得直接搬到我们的几何管线里：**"把材质/属性参数预聚类成标签，交互时只做 O(1) 查表"**——比任何 query-dependent 方案快 3 个数量级，且天然跨视角/跨 chart 一致。第二个可迁移点是**"物理参数即描述子"**：论文证明直接用 RGB 做材质分组 IoU 只有 10.95%，而用逆渲染恢复的 base colour + metallic + roughness 可达 97.03%——**几何/物理反演得到的参数比图像外观更适合做对应与分组**。这对我们做"几何属性分组"（如按曲率/法向/材质分区）是直接可借鉴的。

## 与已有笔记的关系

相关笔记（已用 `ls ~/knowledge-vault/wawaicai/01-Papers/` 核对文件名）：
- [[2026/2026-12/2026-12-19-arXiv-2612.25265-View-Consistent-3D-Material-Editing-PBIR]] — **同一篇论文的既有笔记**（嵌套目录下，2026-12-19 归档的详版；本篇为按统一模板重排的版本）
- [[2026-08-31-ExMesh-Multi-View-Relightable-UV-PBR-Mesh]] — **多视角可重光照 UV PBR 网格**资产（最接近的技术邻居）
- [[2026/2026-08/2026-08-27-ExMesh-Multi-View-Relightable-UV-PBR-Mesh]] — 同上（另一归档路径）
- [[2026/2026-08-26-ExMesh-Multi-View-Relightable-UV-PBR-Mesh]] — 同上
- [[2026-08/2026-08-30-ExMesh++-UV-PBR-Mesh-Assets]] — ExMesh++ 的 UV PBR 资产
- [[2026/2026-12/2026-12-19-arXiv-2612.27441-Efficient-Conversion-PBR-Meshes-Relightable-Triplane-3DGS]] — PBR 网格 → 可重光照 Triplane 3DGS 转换
- [[2026-05-09-3D-Surface-Splatting-Inverse-Rendering]] — 3D 表面泼溅逆渲染
- [[2026-10-28-TOG-Inverse-Rendering-Line-Primitives-SIGGRAPH-Asia-2026]] — 逆渲染（线图元）
- [[2026-09-01-Linear-Primitives-Inverse-Rendering]] — 逆渲染线图元
- [[2026-12/2026-12-06-SIGGRAPHAsia2026-ImageUnwrap-Dense-UV-Parameterization]] — 稠密 UV 参数化（本文 UV 参数化的直接对照）
- [[2026-10/2026-10-31-SA2026-ImageUnwrap-Single-View-Dense-UV-Parameterization]] — 同上
- [[2026-12/2026-12-06-SIGGRAPHAsia2026-SeamFlow-FlowMatching-UV-Unwrapping]] — UV 展开（SeamFlow）
- [[2026-10/2026-10-30-SA2026-SeamFlow-Artist-Like-UV-Unwrapping]] — 同上
- [[2026-12-17-Perceptually-Uniform-Sliders-for-3D-Editing]] — 3D 编辑的感知均匀参数（交互设计邻居）
- [[2026-03-17-Texture-Lookup-Bezier-Curve-GPU]] — 纹理查表（UV 采样）
- [[2026-12-02-HTP-Hessian-Tube-Priors-Neural-SDF]] — 神经 SDF（本文几何重建路线）

概念笔记：UV展开 · UV参数化 · MarchingCubes · 符号距离场 · SDF网格重建 · 物理逆渲染 · 可微渲染 · PBR材质 · 环境贴图光照 · 重光照 · 材质分组 · K-means聚类 · 交互式选择 · 表面图传播

## 可视化建议

1. **四阶段流程总览图**：标定多视角输入 → SDF/网格/UV → 逆渲染材质场 → UV 材质组标签图 → 点击选择 → 编辑与重光照
2. **UV 图集标签图**：把 UV 图集按材质组着色，**突出跨 chart、跨不连通分量的同一组**（本文最核心的视觉主张）
3. **描述子消融对比图**：Fused RGB / 仅 base colour / 完整 PBR 三种描述子的 UV 分组结果并排 + IoU 数字，直观说明物理反演的必要性
4. **选中区域的多视角投影**：在 4 个提示视角 + 若干 held-out 视角上渲染同一 UV 掩膜（射线投影），展示**视图一致**（含被遮挡区域仍被正确选中）
5. **延迟对比条形图**：SAMa / Graph Seed / Ours 的 click-to-mask 延迟（对数轴），突出 3 个数量级差距
6. **材质编辑前后 + 新光照重光照**：原始渲染 / 编辑后 / 换环境贴图重光照 三联图
7. **IoU 方差对比**：三个场景上各方法的 IoU 方差（对数轴），突出本文在 Hot Dog 上的稳定性优势
8. **种子大小消融曲线**：种子像素数 vs held-out IoU（1 像素时骤降到 0.03%），验证"必须用整组"
9. **几何与材质分离示意**：展示 base colour / metallic / roughness 三张 UV 贴图，以及它们如何共同定义材质组
10. **遮挡鲁棒性示例**：点击点在 held-out 视角被遮挡的 88 个 click–view pair 的定性示例
