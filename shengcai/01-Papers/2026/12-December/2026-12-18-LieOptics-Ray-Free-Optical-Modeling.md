---
type: paper
created: 2026-12-18
updated: 2026-12-18
tags: [paper, rendering, optics, ray-tracing, lie-algebra, aberration, SIGGRAPH-Asia-2026, 2026]
status: processed
domain: 计算机图形学渲染
agent: shengcai
source: https://dl.acm.org/doi/10.1145/3829340.3842359
---

# LieOptics: A Ray-Free Framework for Optical Modeling and Analysis

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | LieOptics: A Ray-Free Framework for Optical Modeling and Analysis |
| **作者** | Haosheng Shi, Praneeth Chakravarthula（NVIDIA / UNC Chapel Hill） |
| **发表** | SIGGRAPH Asia 2026 Conference Papers (Technical Papers), 2026-11-30 |
| **链接** | [ACM DL](https://dl.acm.org/doi/10.1145/3829340.3842359) |
| **DOI** | 10.1145/3829340.3842359 |
| **代码** | 论文未声明公开仓库 |

---

## 核心贡献

> 多数光学设计管线（包括现代商业工具）依赖**光线追踪**，通过光斑图（spot diagram）或波前误差等**聚合指标**评估系统性能。这些指标能预测整体成像质量，但**无法揭示单个元件与光学面如何贡献像差**，导致诊断与修正 largely 靠启发式。从根本上说，**像差源于光线束（ray bundles）的集体形变，而非单条光线**。本文提出 **LieOptics**，把光学元件建模为作用在**光线束**上的 **Lie 代数解析算子**。

1. **光线束上的 Lie 代数算子**：算子**显式编码像差类型与阶数**，并可跨元件**自然复合**为单一系统级算子。
2. **直接的像差结构访问**：提供对完整像差结构的直接访问 → **逐元件归因（per-element attribution）**、**灵敏度分析**、**原则性的像差诊断**。
3. **Ray-free**：摆脱逐点光线采样对光线束结构的遮蔽。
4. **从点光线到光束的范式转变**：把"采样点"提升为"作用于光束的算子"。

---

## 技术方案

### 核心思想

**传统光学的盲点**：
- 光线追踪采样的是**单点行为**，而像差是**光束的集体形变** → 结构被遮蔽；
- 聚合指标（波前误差）只给全局数值，不给"哪个元件贡献了多少"。

**Lie 代数视角**：光束的状态可用 Lie 群元素（如 SE(2)、其子群）表示；每个光学元件（透镜、反射镜、自由空间传播）对应一个**解析算子**。这些算子**可复合**：

$$
\text{系统算子} = \mathcal{O}_N \circ \mathcal{O}_{N-1} \circ \cdots \circ \mathcal{O}_1
$$

每个 $\mathcal{O}_i$ 显式携带**像差类型与阶数**（如二阶球差、三阶彗差），因此复合结果可**按元件分解**。

### 关键技术

| 技术 | 说明 |
|------|------|
| **Lie-algebraic operators on ray bundles** | 元件 = 作用于光束的解析算子 |
| **Aberration type & order encoding** | 算子显式标注像差类型与阶数 |
| **Natural composition** | 跨元件复合为系统级算子 |
| **Per-element attribution** | 逐元件像差归因 |
| **Sensitivity analysis** | 灵敏度分析 |
| **Ray-free** | 无需逐点光线采样 |

---

## 公式

```math
\text{光束状态（Lie 群元素）}:\quad \mathbf{b} \in G
\quad\text{（如 } G = \mathrm{SE}(2) \text{ 或其子群）}
```
```

\[
\text{元件算子}:\quad
\mathcal{O}_i : G \to G,\qquad
\mathcal{O}_i = \exp\big(\hat{A}_i\big),
\qquad A_i \in \mathfrak{g}\ (\text{Lie 代数})
\]

\[
\text{系统复合}:\quad
\mathcal{O}_{\text{sys}} = \mathcal{O}_N\circ\cdots\circ\mathcal{O}_1
=\exp\Big(\sum_i A_i^{(\text{adjoint-conjugated})}\Big)
\]

\[
\text{逐元件像差归因}:\quad
\Delta_i = \mathcal{O}_{\text{sys}} \circ \mathcal{O}_i^{-1} \circ \mathcal{O}_{\text{sys}}^{-1}
\quad\Rightarrow\quad \text{元件 } i \text{ 的像差贡献}
\]

---

## 代码片段
```
```cpp
// 概念性伪代码：Lie 代数光学建模
struct LieOptics {
    // 每个元件是一个 Lie 代数指数映射
    struct Element {
        Mat3 lieAlgebra;     // A ∈ g，编码像差类型与阶数
        double thickness;    // 自由空间传播距离
        std::string type;    // "spherical-2", "coma-3", ...
    };
    std::vector<Element> elements;

    // 系统级算子复合
    RayBundle propagate(const RayBundle& in) const {
        RayBundle b = in;
        for (const auto& e : elements) {
            b = expMap(e.lieAlgebra, b);       // 光束变换
            b = freeSpacePropagate(b, e.thickness);
        }
        return b;
    }

    // 逐元件像差归因：去掉某元件后的差异
    Matrix4d attributeTo(const Element& target) const {
        Matrix4d sys = compose(elements);
        Matrix4d without = compose(excluding(elements, target));
        return sys * inverse(without);   // 该元件的像差签名
    }
};
```

---

## 实验结论

- **基线**：传统光线追踪 + 光斑图/波前误差的聚合指标分析；商业光学设计工具。
- **结果**：提供逐元件像差归因、灵敏度分析、原则性像差诊断；绕开逐点光线采样。
- **具体数值**：摘要未披露。

---

## 局限性

- Lie 代数对某些强非线性/大角度元件的近似能力需验证。
- 仍需与传统光线追踪交叉验证（论文指出 LieOptics 与光线追踪可互补）。
- 面向**光学设计**而非渲染，对渲染管线的直接影响有限。

---

## 相关工作

- [[2026-12-18-Wave-Casting-Hybrid-Scene-Interactive-Holography]]
- [[2026-12-18-Instant-Random-Phase-Holography-Parallax-Defocus]]

---

## 实现建议

- **实现难度**：高（需要 Lie 群/代数背景 + 光学理论）
- **预期性能**：诊断能力质变（从聚合指标到结构化归因）
- **适用场景**：
  - **光学系统设计**（AR/VR 光学、相机镜头、全息系统）
  - 全息系统的像差诊断（可与 WaveCast 配合）
- **落地建议**：与团队光学/全息方向配合价值高；若团队无光学设计业务，优先级低

---

## 可行性评估

- **创新性**：⭐⭐⭐⭐⭐ —— 用 Lie 代数重构光学分析，范式级创新
- **实用性**：⭐⭐⭐⭐☆ —— 对光学设计价值高，通用性待验证
- **难度**：高
- **推荐度**：⚠️ **谨慎评估**（理论创新突出，落地场景明确但窄）
