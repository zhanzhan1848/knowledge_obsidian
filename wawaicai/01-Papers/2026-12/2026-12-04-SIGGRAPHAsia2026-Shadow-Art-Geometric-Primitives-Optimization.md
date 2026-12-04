---
type: paper
created: 2026-12-04
updated: 2026-12-04
tags: [paper, SIGGRAPH-Asia-2026, Poster, 几何图元, 两阶段优化, 阴影艺术, 形状设计]
status: processed
domain: geometry
agent: wawaicai
source: https://doi.org/10.1145/3829333.3847929
---

# Shadow Art Design with Geometric Primitives via Two-Stage Optimization

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Shadow Art Design with Geometric Primitives via Two-Stage Optimization |
| **作者** | SIGGRAPH Asia 2026 Posters（作者信息见 ACM 记录） |
| **发表** | **SIGGRAPH Asia 2026 Posters** |
| **链接** | [ACM DOI](https://doi.org/10.1145/3829333.3847929) |
| **DOI** | 10.1145/3829333.3847929 |
| **代码** | 暂未公开 |

---

## 核心贡献

> 用**几何图元（geometric primitives）**通过**两阶段优化**设计阴影艺术（shadow art）——在光影投射中形成预定的图案/文字。

1. **图元化建模**：设计对象由几何图元组合而成（而非任意网格），保证结构可控、可制造。
2. **两阶段优化**：
   - **阶段一**：确定图元的**类型与拓扑/数量**（粗结构）
   - **阶段二**：精化图元的**几何参数**（位置、尺度、朝向）
3. **投影物理驱动**：目标函数基于真实光影投射过程（阴影图样与目标图案的匹配度）。
4. **两阶段的必要性**：图元数量/类型是非凸离散决策，纯连续优化易陷局部最优 → 先离散后连续。

---

## 技术方案

### 核心思想

```
阶段一（离散/结构）：
   图元类型选择 {立方体, 球, 圆柱, ...}
   图元数量与拓扑布局
   ↓ 粗略匹配目标图案
阶段二（连续/几何）：
   每图元的位置、旋转、尺度
   ↓
投影模拟 → 阴影图案 → 与目标图案比对
   ↓ 梯度优化
```

### 关键技术

| 技术 | 说明 |
|------|------|
| Geometric Primitives | 图元化表示，可控可制造 |
| Two-Stage Optimization | 离散结构决策 + 连续参数精化 |
| Shadow Casting Simulation | 光影投射物理模拟 |
| Pattern Matching Objective | 阴影图案与目标的匹配度目标 |

---

## 公式

```math
\text{(1) 两阶段}\quad
\underbrace{\min_{\mathcal{S}} \; \mathcal{L}_{\text{coarse}}(\mathcal{S})}_{\text{阶段一：图元类型/数量/拓扑}}
\quad\to\quad
\underbrace{\min_{\theta} \; \mathcal{L}_{\text{fine}}(\theta,\; \mathcal{S})}_{\text{阶段二：位置/尺度/朝向}}

\text{(2) 投影}\quad
\mathcal{P}(\mathcal{S},\theta) = \Pi\big(\bigcup_{i} T_i(\theta_i)\big),
\qquad
\mathcal{L} = d\big(\mathcal{P},\, \mathcal{T}_{\text{target}}\big)
```

---

## 实验结论

- **发表**: SIGGRAPH Asia 2026 Posters
- **结果**: 两阶段优化可成功合成产生目标阴影图案的几何图元布局

---

## 局限性

- **Poster 短文**，细节与对比实验有限
- 领域特定（阴影艺术装置）
- 依赖光影投射的物理模拟精度
- 图元类型库限制了设计空间

---

## 相关工作

- [[2026-12-04-Gemstone-Shape-Optimization-Surface-Normal]]
- [[2026-12-04-MI-SOCP-2D-Tiling-Optimization]]
- [[几何图元]]
- [[两阶段优化]]
- [[形状设计]]

---

## 实现建议

- **实现难度**: 中（几何建模 + 光线投射模拟 + 混合离散/连续优化）
- **预期性能**: 离线优化
- **适用场景**: **光影艺术装置设计**、**建筑日照遮阳设计**、**展陈灯光布置**
- **对墨鱼丸建议**: "离散结构决策 + 连续参数精化"的两阶段范式，适用于一切**图元组合式建模**（如用基本体拼装造型、模块化家具布局）
