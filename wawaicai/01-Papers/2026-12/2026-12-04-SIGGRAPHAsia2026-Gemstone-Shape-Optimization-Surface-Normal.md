---
type: paper
created: 2026-12-04
updated: 2026-12-04
tags: [paper, SIGGRAPH-Asia-2026, Poster, 形状优化, 法向控制, 光学设计, 珠宝设计]
status: processed
domain: geometry
agent: wawaicai
source: https://doi.org/10.1145/3829333.3847928
---

# Gemstone Shape Optimization via Surface Normal Control to Maximize Brilliance

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Gemstone Shape Optimization via Surface Normal Control to Maximize Brilliance |
| **作者** | Ritsuki Ishiwata, Syuhei Sato |
| **发表** | **SIGGRAPH Asia 2026 Posters** |
| **链接** | [ACM DOI](https://doi.org/10.1145/3829333.3847928) |
| **DOI** | 10.1145/3829333.3847928 |
| **代码** | 暂未公开（4 篇参考文献的短海报） |

---

## 核心贡献

> 通过**控制表面法向**而非直接优化顶点位置，来优化宝石形状以最大化**闪耀度（brilliance）**——把光学质量转化为可微的几何约束问题。

1. **间接几何控制**：以**法向场**（normal field）作为设计变量，而非直接优化网格顶点——把法向作为中间层可避免顶点位置优化中的锯齿、扭曲等病态问题。
2. **光学目标驱动**：目标函数是宝石的**闪耀度**（进入观察者眼睛的镜面/折射光量），即**物理正确的光学度量**，而非几何近似量。
3. **几何可行性**：法向场需可积（integrable）才能对应真实曲面——这构成核心约束。

---

## 技术方案

### 核心思想

```
目标：最大化 brilliance（闪耀度）
   ↓ 物理光学模拟（光线追踪 / 折射）
   ↓
设计变量：表面法向场 N
   ↓ 可积性约束（N 必须是某个曲面梯度场的旋转）
   ↓
法向 → 曲面重建（Shape-from-Normal，Poisson 方程）
   ↓
迭代优化
```

**关键洞见**：直接优化顶点位置时，梯度会把顶点拉成"扁平化"的病态形状；用**法向作为设计变量**则保持每个点的局部几何意义，同时可积性约束保证最终能重建出真实曲面。

### 关键技术

| 技术 | 说明 |
|------|------|
| Surface Normal Control | 以法向场为设计变量 |
| Integrability Constraint | 法向场可积性（保证对应真实曲面） |
| Shape-from-Normal | 由法向重建曲面（Poisson 方程求解） |
| Physically-based Brilliance Objective | 基于折射/反射光学的目标函数 |
| Gradient-based Shape Optimization | 梯度优化框架 |

---

## 公式

```math
\text{(1) 设计变量与可积性}\quad
\mathbf{n} = \frac{\nabla S}{\|\nabla S\|},\qquad
\oint \mathbf{n}\cdot d\mathbf{r} = 0 \;\;(\text{闭合性}),\qquad
\nabla \cdot \mathbf{n} \neq 0 \;\;(\text{曲率})

\text{(2) 形状重建（Poisson）}\quad
\Delta S = \nabla \cdot \mathbf{n}

\text{(3) 闪耀度目标}\quad
\max_{\mathbf{n},\; S}\; \mathcal{B}(S) =
\underbrace{\sum_{\text{入射光}} \text{反射/折射后进入观察者立体角的光量}}_{\text{brilliance}}
\quad \text{s.t.}\;\; \mathbf{n} \text{ 可积}
```

---

## 实验结论

- **发表**: SIGGRAPH Asia 2026 Posters（4 篇参考文献，规模较小）
- **场景**: 宝石切割形状设计
- **结果**: 在保持法向可控性的前提下提升闪耀度；相比直接优化顶点位置，产生更少锯齿/扭曲

---

## 局限性

- **Poster 短文**（4 篇参考文献），方法细节与对比实验有限
- 领域特定（宝石光学），一般性未验证
- 法向→曲面重建引入的**积分误差**未在摘要中量化
- 闪耀度模拟涉及多次折射，计算成本可能较高

---

## 相关工作

- [[Shape-from-Normal]]
- [[2026-12-04-Thrackle-CFK-Simplicial-Refinement]]
- [[形状优化]]
- [[表面法向]]
- [[Poisson方程]]

---

## 实现建议

- **实现难度**: 中（Poisson 重建成熟可用，光学模拟用 Mitsuba/Embree）
- **预期性能**: 离线优化，分钟~小时级
- **适用场景**: **珠宝/宝石设计、产品外观优化（影响光泽观感）**；方法可迁移到"以法向为控制量"的各类外观设计（车漆、陶瓷、塑料件）
- **对墨鱼丸建议**: "以法向场为设计变量"是比直接优化顶点更稳定的形状优化参数化方式，可用于自研的模型外观精修环节
