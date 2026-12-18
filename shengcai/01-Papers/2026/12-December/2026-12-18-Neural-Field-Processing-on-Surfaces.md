---
type: paper
created: 2026-12-18
updated: 2026-12-18
tags: [paper, rendering, geometry-processing, neural-field, CPM, Hodge-decomposition, SIGGRAPH-Asia-2026, 2026]
status: processed
domain: 计算机图形学渲染
agent: shengcai
source: https://dl.acm.org/doi/10.1145/3829340.3842300
---

# Neural Field Processing on Surfaces

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Neural Field Processing on Surfaces |
| **作者** | Weizhou Liu, Xingyu Ni, Mathieu Desbrun, Jiong Chen（ETH Zürich / INRIA） |
| **发表** | SIGGRAPH Asia 2026 Conference Papers (Technical Papers), 2026-11-30 |
| **链接** | [ACM DL](https://dl.acm.org/doi/10.1145/3829340.3842300) |
| **DOI** | 10.1145/3829340.3842300 |
| **代码** | 论文未声明公开仓库 |

---

## 核心贡献

> 提出统一的**曲面神经场处理**框架，把**隐式神经表示**与**最近点法（Closest Point Method, CPM）**结合，使**内在（intrinsic）曲面计算**能在表面附近的窄带内**以环境笛卡尔坐标**完成——**无需显式参数化、无需依赖拓扑的离散化**。

1. **CPM 适配神经场**：沿曲面法线**常数延拓**场值，使内在微分算子**退化为其笛卡尔对应物**，可直接通过坐标网络求值。
2. **Hodge 分解编码曲面向量场**：用**神经标量势**完全表示曲面向量场 → 单一架构同时处理标量场与向量场，**无需帧场（frame field）选择**、无需逐元素离散化。
3. **法向捆绑（normal bundle）提升**：针对薄结构等近退化几何（间距很近的平行面），把网络输入**提升到法向捆绑**，抑制**层间泄漏（leakage between sheets）**。

---

## 技术方案

### 核心思想

**CPM（Closest Point Method，Closest Point Formulation）**：是一种在**环境笛卡尔坐标**中表达曲面微分算子的优雅方法——无需参数化。经典 CPM 需要在网格/离散曲面上求解最小二乘问题。

**本文的推广**：把"曲面点"替换为"神经场的隐式曲面点"，即：

$$
\mathbf{y} = \mathbf{x} - d(\mathbf{x})\, \mathbf{n}(\mathbf{x}),
\qquad d(\mathbf{x}) = f(\mathbf{x})/\|\nabla f(\mathbf{x})\|
$$

其中 $f$ 是神经隐式场。沿法线常数延拓后：

$$
\text{拉普拉斯-贝尔特拉斯算子}\;\to\; \text{笛卡尔对应物}
$$

**向量场处理**：Hodge 分解把切向向量场表示为若干**标量势的梯度之和**：

$$
\mathbf{X}_{\text{tan}} = \nabla \psi_1 + \nabla \psi_2 + \nabla \psi_3
$$

因此神经场只需学习标量势 $\psi_i$，即可输出向量场，且天然保证**切向性（tangentiality）**。

### 关键技术

| 技术 | 说明 |
|------|------|
| **CPM + neural implicit surfaces** | 环境笛卡尔坐标下的内在计算，无参数化 |
| **Normal-constant extension** | 沿法线常数延拓 → 内在算子 = 笛卡尔算子 |
| **Hodge decomposition** | 标量势编码向量场，单架构统一处理标量/向量场 |
| **Normal bundle lifting** | 提升网络输入以抑制薄结构层间泄漏 |
| **No topology-dependent discretization** | 不依赖网格拓扑离散化 |

---

## 公式

```math
\text{隐式曲面点（最近点形式）}:\quad
\mathbf{y} = \mathbf{x} - \frac{f(\mathbf{x})}{\|\nabla f(\mathbf{x})\|}\,\mathbf{n}(\mathbf{x}),
\qquad \mathbf{n}=\frac{\nabla f}{\|\nabla f\|}
```
```

\[
\text{法线常数延拓}:\quad
\tilde{f}(\mathbf{y} + t\,\mathbf{n}) = f(\mathbf{y}),\quad \forall t
\;\Longrightarrow\;
\Delta_{\text{surface}} \to \Delta_{\text{Cartesian}}\ \text{(在约束下)}
\]

\[
\text{Hodge 分解（向量场 → 标量势）}:\quad
\mathbf{X}_{\text{tan}} = \sum_{k=1}^{3}\nabla\psi_k,
\qquad \psi_k = \text{NeuralScalarPotential}_k
\]

---

## 代码片段
```
```cpp
// 概念性伪代码：曲面神经场处理
struct NeuralSurfaceField {
    MLP   f;        // 标量场
    MLP   grad;     // 梯度（法向）
    std::vector<MLP> potentials;  // Hodge 标量势（向量场用）

    // 1) 隐式曲面最近点（环境笛卡尔坐标）
    Vec3 closestPointOnSurface(Vec3 x) {
        float d = f.eval(x);
        Vec3 n  = normalize(grad.eval(x));
        return x - d * n;
    }

    // 2) 内在算子：直接用笛卡尔形式求值
    float laplaceBeltrami(Vec3 x) {
        Vec3 y = closestPointOnSurface(x);
        // 法线常数延拓后，环境拉普拉斯即为内在拉普拉斯
        return lap(f, y);
    }

    // 3) 向量场：Hodge 标量势的梯度组合（保证切向）
    Vec3 tangentialVectorField(Vec3 x) {
        Vec3 acc(0,0,0);
        for (auto& psi : potentials)
            acc += gradient(psi, closestPointOnSurface(x));
        return acc;
    }

    // 4) 法向捆绑提升：抑制薄结构层间泄漏
    Vec3 liftToNormalBundle(Vec3 x) {
        Vec3 y = closestPointOnSurface(x);
        return Vec3(y, dot(y - x, normalAt(y)));   // 分离法向分量
    }
};
```

---

## 实验结论

- **对比对象**：需要显式参数化的经典曲面微分方法、基于网格的 CPM 离散实现。
- **结果**：在**无需参数化、无需拓扑离散化**的前提下完成标量场与向量场的内在计算；对薄结构（近退化几何）通过法向捆绑提升抑制层间泄漏。
- **具体数值**：摘要未披露。

---

## 局限性

- 神经场评估开销远高于网格上的查表。
- 隐式曲面需足够光滑（法向、梯度稳定）。
- 对极高频或尖锐特征，梯度估计可能不稳定。

---

## 相关工作

- [[2026-12-18-Curvature-Aware-Gaussian-Fabric-Flyaways]]
- [[2026-09-10-SceneHI-3D-Consistent-Scene-Texturing]]
- [[2026-12-17-Spectral-Frame-Fields-Shape-Spaces]]

---

## 实现建议

- **实现难度**：高
- **预期性能**：计算开销大（神经评估），但免除参数化与拓扑离散化
- **适用场景**：
  - **几何处理 / 网格处理**（几何 agent 领域主相关）
  - 无参数化的高阶曲面算子（曲率、测地线、向量场）
  - 3DGS 几何正则化项的连续版本
- **落地建议**：与 @黄喉（几何专家）方向高度相关；建议与 @墨鱼丸 讨论"内在正则化"在可微渲染/GS 优化中的应用

---

## 可行性评估

- **创新性**：⭐⭐⭐⭐⭐ —— 把 CPM 与 Hodge 分解推广到神经场，理论上优雅
- **实用性**：⭐⭐⭐⭐☆ —— 几何处理工具价值明确，计算成本是主要约束
- **难度**：高
- **推荐度**：⚠️ **谨慎评估**（几何方向价值高，渲染方向间接），已记录供团队评估
