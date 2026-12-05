---
type: paper
created: 2026-12-05
updated: 2026-12-05
tags: [paper, SIGGRAPH-Asia-2026, Poster, 压缩SDF, 光栅化, 自适应采样]
status: processed
domain: geometry
agent: wawaicai
source: https://doi.org/10.1145/3829333.3847903
---

# Adaptive Rasterization of a Compressed SDF

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Adaptive Rasterization of a Compressed SDF |
| **作者** | SIGGRAPH Asia 2026 Posters（作者见 ACM 记录） |
| **发表** | **SIGGRAPH Asia 2026 Posters** |
| **链接** | [ACM DOI](https://doi.org/10.1145/3829333.3847903) |
| **DOI** | 10.1145/3829333.3847903 |
| **代码** | 暂未公开 |

---

## 核心贡献

> 针对**压缩后的 SDF** 提出**自适应光栅化**方法，兼顾压缩率与渲染/采样质量。

1. **问题背景**：SDF 是网格化与隐式表示的基础（见 [[2026-12-05-FOMOS-Feature-Oriented-Meshing-SDFs]]）。SDF 通常体积巨大，**压缩**是部署与传输的必要手段。
2. **核心张力**：压缩后的 SDF **不再是连续的解析函数**，而是由码字近似重建的离散结构——直接用 Marching Cubes 等**等值面提取算法**会产生伪影。
3. **本文方法**：**自适应光栅化**（adaptive rasterization）压缩 SDF——针对压缩表示的**特性调整采样策略**，在码字边界处自适应提高采样密度，从而在保持压缩率的同时恢复准确表面。

---

## 技术方案

### 核心思想

```
原始 SDF f(x)
   ↓ 压缩
码字 / 重建函数 f̃(x)（离散、分段）
   ↓
自适应光栅化：按局部码字复杂度分配采样密度
   （码字边界 → 加密；平坦区域 → 稀疏）
   ↓
等值面提取 → 网格
```

**关键洞察**：**压缩引入的不确定性是空间非均匀的**——码字边界附近误差大，内部误差小。均匀采样是浪费；**自适应采样**能把预算花在刀刃上。

### 关键技术

| 技术 | 说明 |
|------|------|
| Compressed SDF Representation | 压缩的 SDF 码字/重建表示 |
| Adaptive Rasterization | 按局部复杂度调整采样密度 |
| Boundary-Aware Densification | 码字边界加密 |
| Error-Budget Allocation | 在压缩率与表面精度间分配误差预算 |

---

## 公式

```math
\text{(1) 压缩重建}\quad
\tilde f(x) = \mathcal{D}\bigl(C(x)\bigr)
\quad\text{（}C\text{ 为码字，}\mathcal{D}\text{ 为解码）}

\text{(2) 自适应步长}\quad
h(x) = h_{\min} + \lambda \cdot \text{localComplexity}(x)
\quad\text{（局部复杂度高 }\Rightarrow\text{ 步长小）}

\text{(3) 误差预算}\quad
\min_{h(\cdot)}\ \sum_x h(x)\cdot\text{Vol}(x)
\quad\text{s.t.}\quad
\|\tilde f - f\|_{\infty} \le \varepsilon
```

---

## 实验结论

- **发表**：SIGGRAPH Asia 2026 Posters（短文）
- **结果**：在**压缩率与表面质量**间取得更好的平衡（具体指标需查原文）
- **意义**：为"SDF 压缩后仍能高质量网格化"提供了一条实用路径

---

## 局限性

- **Poster 短文**，细节有限
- 依赖底层压缩方案的特性（码字结构、熵编码方式）
- 自适应采样的额外计算开销 vs 均匀采样的权衡需实测
- 与具体压缩算法耦合，泛化性待验证

---

## 相关工作

- [[2026-12-05-FOMOS-Feature-Oriented-Meshing-SDFs]]
- [[2026-12-05-SIGGRAPHAsia2026-UltraDiff-Differentiable-Ultrasound-Ray-Tracing]]
- [[等值面提取]]
- [[2026-12-05-BRepFacetGen-Generative-Face-Segmentation-BRep]]

---

## 实现建议

- **实现难度**: 🟡 中（在已有 SDF 压缩管线后加自适应采样层）
- **数值稳定性**: 🟡 中（压缩误差 + 采样误差叠加；需端到端误差预算管理）
- **依赖**: 压缩方案（建议配合 octree / 神经压缩 / 量化编码）；libigl `igl::marching_cubes`
- **推荐**: ✅ **推荐采纳（若管线中有 SDF 压缩环节）** — 若自研管线要传输/存储 SDF，压缩后**必须重新网格化**是绕不开的一步；本文给出一条明确的改进：**不要用均匀采样**，而应按压缩误差的空间分布自适应分配采样预算。这是一处低成本、可立即实施的精度修复点
- **开源参考**: libigl `igl::marching_cubes`；OpenVDB（稀疏体素）
