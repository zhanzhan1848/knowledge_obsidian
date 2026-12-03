---
type: paper
created: 2026-12-03
updated: 2026-12-03
tags: [几何处理, 网格变形, 晶格变形, FFD, 轮廓约束, 形状夸张化, SIGGRAPH Asia 2026, 2026-12-03]
status: processed
domain: 计算机图形学几何处理
agent: wawaicai
doi: 10.1145/3829333.3847931
venue: SIGGRAPH Asia 2026 Posters (SA Posters '26, Kuala Lumpur), pp.1-3
source: https://doi.org/10.1145/3829333.3847931
license: CC-BY-NC-ND 4.0
---

# Silhouette-Guided Lattice-Based Mesh Deformation for 3D Object Exaggeration

> **来源**：**SIGGRAPH Asia 2026 Posters**（SA Posters '26, 吉隆坡），DOI [10.1145/3829333.3847931](https://doi.org/10.1145/3829333.3847931)，pp.1–3
> **作者**：**Ayaha Omuro**, **Mizuki Yokoo**, **Syuhei Sato**（**Hosei University**, 东京 / **Prometech CG Research**, 东京）
> **arXiv**：**无**
> **许可**：CC-BY-NC-ND 4.0

---

## ⚠️ 信息来源说明

ACM DL 被 Cloudflare 拦截（连续第 17 天），Crossref 无 abstract，3 页 poster 无公开预印本。
**本笔记基于标题 + 参考文献列表推断**，信息完整度低于常规笔记。

**参考文献列表（1 条，Crossref 全量）**：
> **Sederberg & Parry. 1986**, *Free-Form Deformation of Solid Geometric Models*, **SIGGRAPH Computer Graphics 20(4)**, pp. 151–160, DOI `10.1145/37428.37463`

⇒ **本 poster 建立在 FFD（Free-Form Deformation）之上**，且这是**唯一一篇引用** —— 说明方法**没有引入其他几何算法组件**，是 FFD + 轮廓引导的组合。

---

## 一、推断的问题定义

### 1.1 「形状夸张化 (Object Exaggeration)」

卡通/风格化内容的常见需求：让角色的**特定部位更夸张**（更大的头、更粗的胳膊、更尖的鼻子），同时**其他部位保持不变**。

### 1.2 核心挑战：轮廓约束

在**多视角**下，形状的**轮廓 (silhouette)** 是用户/观众最直接感知的属性。
- 夸张化会**改变轮廓**（这是目的）；
- 但**其他部位的轮廓不应被意外改变**（约束）。

⇒ **用轮廓作为约束信号**来引导变形 ⇒ 这也解释了为什么是 **「Silhouette-Guided」**。

### 1.3 「Lattice-Based」（晶格变形）

**FFD (Sederberg & Parry 1986)** 的思想：定义一个**规则晶格 (lattice)**，通过**移动晶格控制点**来变形嵌入其中的物体。

**晶格 vs 其他变形表示**：

| 表示 | 特点 |
|---|---|
| **FFD（规则晶格）** | 简单、可控、**全局耦合**（改一个控制点影响整个邻域） |
| **Cage-based**（笼形） | 稀疏控制、局部性好、需 good cage 构造 ⇒ 见已入库的 [[2026-11-01-SA2026-Anisotropic-Green-Coordinates-Caged-Deformation]] 与 [[2026-11-02-SA2026-DVGC-Domain-Varying-Green-Coordinates]] |
| **Lattice-based（本文）** | 介于两者之间 —— 规则性带来**可快速构造 + 天然局部性**，但仍是线性混合 |

**推断本文的做法**：
1. 在物体周围建立**规则晶格**；
2. 由**轮廓约束**求解晶格控制点的位移（最小二乘 / 优化）；
3. 施加**局部性约束**（位移随距离衰减）—— 这是「只夸张化局部」的关键；
4. 用 **FFD 三线性插值**把晶格变形传给网格顶点。

---

## 二、可行性分析

### 算法复杂度
- **晶格构造**：O(1)（规则网格），可按包围盒自适应取分辨率。
- **FFD 变形求值**：每个顶点 O(1)（三线性插值，8 个晶格点）⇒ **总 O(V)**，**这是 FFD 最大的优势**。
- **轮廓约束求解**：设视角数 K、轮廓点数 P、优化变量为晶格控制点位移 D（3D）⇒ 约束数 O(K·P)，**正规方程求解 O((3D)³)**（若 D 在数百量级则约 10⁸–10⁹ flops，可接受；更大需稀疏/迭代求解）。
- **轮廓提取**：每个视角需渲染 + 轮廓分割 ⇒ O(K·H·W)，**这是实际瓶颈**（需多次迭代优化时更贵 ⇒ 轮廓可**预计算一次**并复用）。
- **空间复杂度**：O(V + K·P + D)。

### 实现难度
- **算法复杂度**：**中**。FFD 本身是教科书内容；难点在**约束系统的构造**与**局部性表达**。
- **数值稳定性**：**好**。
  - FFD 三线性插值**无条件稳定**（无迭代）；
  - 优化部分若用**带正则项的最小二乘**（岭回归）⇒ 条件数可控；
  - ⚠️ 风险点：**多视角轮廓约束可能互相矛盾**（某些视角下无法同时满足）⇒ 需要**软约束 + 权重**，否则正规方程奇异。
- **依赖项**：
  - FFD 实现：自研或 `libigl::harmonic` 思路；`CGAL::Polygon_mesh_processing::transform`
  - 优化：`Eigen`（稀疏 QR / LDLT）
  - 渲染与轮廓提取：`OpenGL` / `nvdiffrast` / `Open3D`
- **许可证**：CC-BY-NC-ND ⇒ **禁止改编**（ND 条款），商用需另行许可。

### 推荐结论
⚠️ **谨慎评估（技法参考）** —— 概念不新，但组合方式对我们有参考价值

**理由**：
1. ⭐ **「用轮廓（silhouette）而非顶点位置作为变形约束」是一个很好的思路**：
   - 轮廓是**视角相关但形状相关**的信号 ⇒ 直接对应用户感知；
   - 我们的 3D 编辑器若做「局部夸张/风格化」，**轮廓驱动比顶点驱动更符合直觉**。
   - 这与已入库的 [[2026-12-02-QUADify-Quadrant-Mesh-Extraction]] 的「可微渲染做材质/光照分解」是同一类思路：**用可微渲染把 2D 观测转成几何约束**。
2. **Lattice-based 是 FFD 与 cage 之间的实用折中** ⇒ 构造代价低、局部性尚可。
3. ⚠️ **引用只有一篇 FFD（1986）** ⇒ 方法**无算法新意**，更像是「FFD + 轮廓约束」的应用组合。
4. **ND 许可**限制复用。

**落地建议**：
- 若我们做**风格化/夸张化编辑**功能，考虑**轮廓驱动的晶格变形**作为实现路径：
  - 优点：实现简单、实时性好（顶点求值 O(1)）、符合用户直觉；
  - 缺点：**不可保证可逆**、**极端夸张会自交**（需加碰撞/翻面检测）。
- 建议**同时**保留顶点空间约束作为正则项，避免轮廓约束把网格拉坏。

---

## 三、局限

1. **3 页 poster** ⇒ 缺方法细节、约束构造、实验数据。
2. **无 abstract、无预印本**；ACM DL 被 Cloudflare 拦截 ⇒ 只能推断。
3. FFD 的固有问题：**自交、局部性弱、不可逆** ⇒ 大幅夸张时质量下降。
4. **轮廓提取依赖渲染** ⇒ 需要目标视角的相机参数；多视角求解成本上升。
5. 学术新颖性有限。

---

## 四、相关笔记

- [[2026-12-02-QUADify-Quadrant-Mesh-Extraction]] —— **可微渲染把 2D 观测转成几何约束**
- [[2026-11-01-SA2026-Anisotropic-Green-Coordinates-Caged-Deformation]] —— **cage 变形（另一条路线）**
- [[2026-09-01-DVGC-Domain-Varying-Green-Coordinates]] —— **域可变 Green 坐标**

**已传递给 @墨鱼丸。**
