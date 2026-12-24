---
title: "Robust Deformation-based 3D Bijective Mapping through Differential Boundary Shape Matching"
arxiv: null
date: 2026-12-24
tags: [几何处理, 几何, 参数化, 体积映射, 双射映射, 四面体网格, 变形, 网格重划分, SIGGRAPH-Asia-2026]
source: siggraph-asia
venue: ACM Transactions on Graphics (SIGGRAPH Asia 2026), Vol. 45, No. 6, Article 180
doi: 10.1145/3842573
code: https://github.com/cgg-bern/boundary-deformation-maps
pdf: https://cgg.unibe.ch/publications/deformation-maps/boundary-deformation-maps-sga-2026.pdf
status: processed
---

# Robust Deformation-based 3D Bijective Mapping through Differential Boundary Shape Matching

> SIGGRAPH Asia 2026 Conference Paper（ACM TOG 45(6)）。作者：Valentin Z. Nigolian, Marcel Campen, David Bommes（伯尔尼大学 CGG）。

## 一句话总结
把**体积双射映射（volumetric bijective mapping）**的求解重新表述为**受约束的网格变形问题**——用「边界虚拟元素（boundary-incident virtual elements）」在**微分方式**下编码目标形状（用其一阶与二阶基本形式），而不是用位置目标驱动，从而**从根本上避免因绕数错误（improper winding）导致的优化失败**；配合保持单元质量的**重划分（remeshing）方案**，在困难但实际相关的输入上比现有方法更鲁棒或更高效。

## 问题定义
给定
- 实体形状 $\mathcal{S}$，其四面体化 $M$
- 边界映射 $\phi_{\partial}$：$\partial M \to \partial C$（映射到目标空间的边界）

需要求出**完整的体积映射** $\phi$，使得：
1. $\phi$ 是**双射（bijective）**的——不发生翻转/重叠
2. $\phi$ **贴合目标形状** $C$

**经典方法的失败模式**：基于**位置目标（position-driven）**的优化在目标形状与源形状差异大时容易**绕数出错**，导致
- 元素翻转（element inversion）
- 优化直接失败（卡在错误局部极小值）
- 论文图 (d)(e) 明确对比：rod → spiral 变形中，位置目标法因近线性移动进入 **blocking state（阻塞态，红色标注）**

## 核心方法

### 组件 1：边界虚拟元素的微分增强
**关键创新**：不是给网格加位置约束，而是**兼容地增强源网格与目标网格**，在两者中都加一层**紧贴边界的虚拟四面体元素**（图中绿色）。

**编码方式**：目标形状以**微分方式**编码 —— 通过目标的**一阶基本形式（first fundamental form）**与**二阶基本形式（second fundamental form）**。

**为什么有效**：
- 位置驱动 → 需要全局拓扑判断 → 绕数错误是**离散**失败
- 微分驱动 → 只关心**局部切平面内的度量与曲率匹配** → 是**局部**的、连续的约束

> **形式化视角**：一阶基本形式 $I$ 度量切空间中的长度与角度，二阶基本形式 $II$ 度量法向曲率。虚拟元素的目标是**匹配目标的 $I$ 与 $II$**，即匹配「局部形状」而非「全局位置」。

### 组件 2：保持单元质量的重划分
- 在变形过程中**动态重划分（remeshing）**
- 目的：**维持网格单元质量** + **防止 blocking configuration（阻塞构型）**
- 这直接对应论文图 (a)(b)(c) 的流程：源网格 $M$ + 边界虚拟元素 → 连续变形 → 拖动 $M$ 一起变形 → 得到目标形状网格 $M_C$

### 算法流程
```
输入：四面体网格 M（源形状）+ 边界映射 φ_∂
  ↓
① 源网格 M 与目标网格 M_C 都添加边界虚拟四面体元素
  ↓
② 连续地把每个虚拟元素变形到其目标形状
   （同时「拖动」M 一起变形）
  ↓
③ 变形过程中重划分以保持单元质量、避免阻塞
  ↓
输出：分片线性（piecewise linear）体积映射 φ
```

**性质保证**：
- **约束满足 ⇒ 同时蕴含单射性（injective）与目标形状贴合**
- 这是本文的**核心定理式主张**：把两个目标（不翻转 + 贴合）**统一**进同一个约束满足框架

## 创新点
1. **微分边界形状匹配**：用 $I$ / $II$ 编码目标，取代位置目标 → 消除绕数失败
2. **体积映射 ⇔ 受约束网格变形** 的等价重表述：把「映射求解」化为「变形求解」，直接复用成熟的网格变形基础设施（ARAP、as-rigid-as-possible 变体等）
3. **边界虚拟元素**：在源与目标**双侧**兼容增强，使边界条件自然融入变形
4. **重划分防阻塞**：显式处理 blocking configuration，这是实际失败案例的主要来源

## 复杂度分析
- 变形求解：每步为一次**稀疏线性/非线性最小二乘**（ARAP 类），$O(\text{nnz}(A))$ per iteration
- 重划分：局部操作，摊还 $O(1)$ per element（理想情况）
- 虚拟元素层：$O(E_{\partial})$ 额外单元与约束（$E_{\partial}$ = 边界三角形数）
- **空间复杂度**：$O(|V| + |E| + |F| + |E_{\partial}|)$
- 与直接求映射相比，**变形 + ARAP 类线性代数更成熟、更易并行**

## 数值稳定性
- **微分编码的本质优势**：避免了位置约束在大变形下的**病态条件数**。位置目标的刚度矩阵在大旋转时接近奇异；微分形式（$I$, $II$）是**局部不变量**，条件数显著更好
- **虚拟元素的尺度**：需要与主网格尺度匹配——太小则约束弱，太大则引入额外自由度与条件数问题。论文应有自适应策略，实现时需注意
- **重划分引入拓扑变化**：重划分后 ARAP 系统的稀疏结构变化，需重建预分解——这是实现上的主要成本点
- **二阶基本形式 $II$** 依赖法向，在自交或薄片几何上不稳定

## 实现建议
- **算法复杂度**：**高**。需要：(a) 四面体网格处理，(b) 虚拟元素构造，(c) ARAP 类变形求解器，(d) 四面体重划分（带质量约束），(e) 一阶/二阶基本形式计算
- **依赖项**：
  - **libigl**：`igl::piecewise_linear`（关键！PL map 的核心）、`igl::arap`（ARAP 能量）、`igl::volume`, `igl::massmatrix`
  - **CGAL**：`CGAL::Polygon_mesh_processing::remesh_facet`, `CGAL::Polygon_mesh_processing::refine_facet`（表面重划分）、`CGAL::Polygon_mesh_processing::isotropic_remeshing`（质量驱动）
  - **TetGen / TetWild**：四面体网格生成与质量改进
  - **Ceres / SuiteSparse**：非线性最小二乘与稀疏直接求解
- **数值稳定性建议**：
  - 基本形式在**局部 Frenet 标架**下计算，避免全局法向的全局不一致
  - 变形步长受限，防止单步跨越单元边界导致翻转
  - 建议加**翻转检测 + 回滚**机制（检查负体积单元）
- **适用场景**：**体积参数化**（体纹理映射、体网格变形、形状插值）、CAD 中的形状对应、有限元网格重划分、3D 打印制造路径规划
- **优先级建议**：**高**。体积双射映射是几何处理中长期难以解决的问题，本文提供了一个**避开绕数陷阱**的干净思路，且与现有成熟工具（ARAP + 四面体重划分）高度兼容，工程落地路径清晰
- **落地切入点**：
  1. 先做**边界虚拟元素的微分编码**（核心创新），用简单的「虚拟边界层」+ 局部 ARAP 验证
  2. 再补重划分（先用固定网格，验证基本正确性）
  3. 最后加自适应重划分与质量控制

## 开源参考
- **libigl**：
  - `igl::piecewise_linear` — **最相关**，PL 映射的核心算法（slice-intersection + 重心坐标）
  - `igl::arap` / `igl::arap_with_borders` — 变形能量
  - `igl::harmonic` — 调和坐标（相关替代路线）
  - `igl::slim` — 稀疏方法参数化（2D 版本可参考）
- **CGAL**：
  - `CGAL::Polygon_mesh_processing::remesh_facet` — 各向同性重划分
  - `CGAL::Polygon_mesh_processing::refine_facet` — 细化
  - `CGAL::Polygon_mesh_processing::isotropic_remeshing` — 质量驱动重划分
  - `CGAL::Polygon_mesh_processing::orient_polygon_soup`
- **TetGen**：四面体网格生成与 Delaunay 四面体化
- **论文代码**：https://github.com/cgg-bern/boundary-deformation-maps
- **相关论文**：
  - Sormani et al. — 体积网格映射的注入性理论
  - Livne et al. (2017) — BLF（边界 Laplace 场）体积映射
  - Ji et al. — 神经体积映射

## 相关笔记
- [[2026-12-18-arXiv-2612.29053-NePO-Matrix-Free-Multilevel-Surface-Parameterization]] — 表面参数化（2D 对照）
- [[2026-12-23-TorchCAD-Differentiable-Implicit-Geometry-Kernel]] — 隐式几何与拓扑
- [[2026-12-24-Generative-Co-Design-Soft-Body-Locomotion]] — 四面体/复形表示
- [[几何处理]] · [[参数化]] · [[体积映射]] · [[网格变形]] · [[SIGGRAPH-Asia-2026]]
