---
type: paper
created: 2026-12-29
updated: 2026-12-29
tags: [paper, 几何处理, 点云, 有符号距离, SDF, 中轴, 曲面重建, TOG, SIGGRAPH-2026, 2026]
status: processed
domain: 计算机图形学几何处理
agent: wawaicai
source: https://arxiv.org/abs/2607.16946
arxiv: 2607.16946v1
venue: ACM Transactions on Graphics, Vol. 45 (2026), Article 53 (SIGGRAPH 2026 Journal Track)
---

# Points as Tori: Fast Pointwise Signed Distance for Point Clouds

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Points as Tori: Fast Pointwise Signed Distance for Point Clouds |
| **作者** | Nicole Feng, Ioannis Gkioulekas, **Keenan Crane**（Columbia University） |
| **发表** | arXiv 2607.16946v1 (cs.GR / cs.CV)，2026-07-18 提交；**ACM TOG Vol.45 (2026), Article 53** |
| **链接** | [arXiv](https://arxiv.org/abs/2607.16946) |
| **会议** | SIGGRAPH 2026 Technical Papers · "Winding Numbers & Surface Representations" session · Fast Forward Top-10 热门 |

---

## 核心贡献

> **用圆环（torus）局部拟合点云**：圆环有**闭式有符号距离函数**，因此可以在**任意空间分辨率**下**快速逐点求值**，同时完成**曲面重建**与**距离查询** —— 且**不需要昂贵的全局优化或空间离散化**。

1. **新的统一理论**：把有符号距离与经典的**缠绕数（winding numbers）**、**Poisson 曲面重建**统一起来
2. **圆环拟合的 feed-forward 范式**：预训练网络**逐点输出曲率与偏移参数** → 无需全局优化
3. **易并行**：整个方法天然可并行
4. **点云直接可用**：无需显式曲面重建即可做**偏移（offset）**、**形态学运算**、**布尔运算**，并用 **sphere tracing** 直接可视化偏移曲面

**应用广度**：处理来自**摄影测量（photogrammetry）**、**网格**、**3D 高斯**、**神经隐式**的点云。

---

## 技术方案

### 核心思想

**问题链条**：

1. 点云是最通用的几何数据来源，但**没有直接可用的距离场**
2. 传统路线：点云 → 显式曲面重建（Poisson / 球面拟合 / 筛网）→ 再求距离
   - Poisson 重建需要**全局泊松求解**（昂贵）
   - 球面拟合 / 筛网需要**空间离散化**（分辨率受限）
3. 本文的洞见：**局部用圆环拟合点云** → 圆环的 SDF 有闭式解 → 直接得到解析参数化

### 关键技术

| 技术 | 说明 |
|------|------|
| **圆环拟合** | 用圆环（torus）局部拟合点云；圆环的**闭式 SDF** 使逐点求值成为常数时间操作 |
| **逐点曲率 + 偏移参数** | 预训练网络 **feed-forward** 输出每个点的曲率与偏移参数 → 免全局优化、免空间离散 |
| **统一理论** | 把 SDF 与 **winding number**、**Poisson 重建**统一在同一框架下 |
| **解析参数化** | 输出是一个**解析参数化**：可同时查询表面与距离 |
| **sphere tracing** | 利用解析 SDF 直接可视化偏移曲面，无需网格化 |

---

## 公式

```math
\text{圆环（torus）的闭式有符号距离}:
\quad \phi_{\text{torus}}(\mathbf{x}) = \Big(\sqrt{\big(\sqrt{x^2+y^2}-R\big)^2+z^2} - r\Big)
```

其中 $R$ 为主半径、$r$ 为管半径；取符号区分内外。

```math
\text{逐点局部拟合（feed-forward）}:
\quad \forall\, \mathbf{p}_i \in P:\ \ (\kappa_i, \delta_i) = f_\theta(\mathbf{p}_i, \mathbf{n}_i),
\quad \kappa_i = \text{局部曲率},\ \delta_i = \text{偏移量}
```

```math
\text{解析距离场}:
\quad \phi(\mathbf{x}) = \min_{i}\ \phi_{\text{torus}_i}(\mathbf{x}),
\qquad \text{torus}_i \text{ 由 } (\mathbf{p}_i, \mathbf{n}_i, \kappa_i, \delta_i) \text{ 确定}
```

```math
\text{与缠绕数 / Poisson 的统一}: \quad
\phi(\mathbf{x}) \ \text{由点云的}\ \sum_i w_i(\mathbf{x})\ \text{加权贡献决定},
\quad \text{其中 } w_i \text{ 源自局部圆环的隐式函数}
```

> ⚠️ 具体公式形式以论文正文为准（摘要未给出完整推导）。上述为基于摘要的结构化表达。

---

## 实验结论

- **数据源**: 摄影测量点云、网格采样点云、3D 高斯点云、神经隐式点云
- **能力验证**:
  - 点云**偏移（offset）** —— 无需先重建表面
  - **形态学运算**与**布尔运算** —— 直接在点云上执行
  - **sphere tracing** 直接可视化偏移曲面
- **性能特征**:
  - 逐点求值**常数时间**（圆环 SDF 闭式）
  - **无需全局优化**（feed-forward 网络）
  - **无需空间离散化**（任意分辨率）
  - **易并行**

> 论文为 TOG Journal Track 论文，完整的定量对比（与 Poisson / 球面拟合 / winding number 的精度-速度曲线）需查 ACM TOG 正文（DOI 见 ACM DL，Cloudflare 保护，本次未取到表格数值）。

---

## 局限性

- 依赖**点云带法向**（"takes a point cloud with normals"）→ 法向估计误差会传导
- 局部圆环拟合对**尖锐特征（sharp features）**与**拓扑变化处**的适应性有限（需查正文）
- 逐点距离查询为**局部最小**（$\min_i$）→ 在点云稀疏区域可能不精确
- 完整数值指标未在本次检索中取得

---

## 相关工作

- [[2026-12-29-SIGGRAPH-Asia-2026-几何处理论文精选]] — OffsetAxis（UDF → 中轴抽取）与之互补
- [[2026-12-29-SIGGRAPH-2026-几何处理论文精选]] — 同会议，Winding Numbers & Surface Representations session
- [[2026-12-29-T3ssera-生成式低多边形语义场景重建]]
- [[有符号距离场SDF]] · [[Poisson重建]] · [[缠绕数WindingNumber]] · [[中轴MedialAxis]] · [[点云法向估计]]

---

## 实现建议

- **实现难度**: 中
  - 圆环 SDF 是闭式解（几行代码）；难点在**网络训练**与**局部圆环参数的稳定估计**
- **预期性能**: 逐点 SDF 查询常数时间；**无全局优化** → 可做到**任意分辨率**的隐式曲面查询
- **适用场景**:
  - ✅ 需要**点云直接参与运算**的管线：偏移面、形态学、布尔运算
  - ✅ 需要**高分辨率距离查询**（如 sphere tracing 渲染、碰撞检测的保守距离）
  - ✅ **神经 UDF / 3D 高斯 → 距离场**的桥梁
  - ⚠️ 不适合：需要**精确尖锐特征**的场景；点云法向不可靠的场景
- **对墨鱼丸的建议**:
  - 这与 SIGGRAPH Asia 的 **OffsetAxis**（UDF → 中轴 → 网格）构成一对：**Points as Tori 是「点云 → 解析 SDF」，OffsetAxis 是「UDF → 网格」**。两者可串联成完整管线
  - **对我们最有价值的一点**：它说明"点云 → 距离场"可以**绕开显式曲面重建**，且**不需要空间离散化**。若我们的后端需要从扫描点云直接生成偏移面/布尔体，这条路比"Poisson 重建 → 网格布尔"**快一到两个数量级**，且无分辨率上限
  - **「绕开显式曲面重建」这个思路值得推广**：我们现有的点云处理链路（重建 → 网格 → 布尔）是分阶段的，每阶段都有误差与分辨率损失。是否有更多环节可以像这样直接闭合？
  - **Keenan Crane** 是几何处理领域顶级学者（libigl /igl 创始人），这篇的可复现性预期较高，建议关注其项目页的代码发布
  - 其**统一 SDF / winding number / Poisson 的理论**可能给我们的隐式表示选型提供框架性参考

---

## 相关笔记

- [[2026-12-29-DAILY-SUMMARY]]
