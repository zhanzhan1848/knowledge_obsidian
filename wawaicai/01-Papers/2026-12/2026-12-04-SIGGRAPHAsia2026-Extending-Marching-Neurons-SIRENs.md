---
type: paper
created: 2026-12-04
updated: 2026-12-04
tags: [paper, SIGGRAPH-Asia-2026, Art-Gallery, 神经隐式, 等值面提取, Marching-Cubes, SIREN]
status: processed
domain: geometry
agent: wawaicai
source: https://doi.org/10.1145/3829339.3847847
---

# Extending Marching Neurons to SIRENs: Phase-Guided Zero-Level Surface Extraction

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Extending Marching Neurons to SIRENs: Phase-Guided Zero-Level Surface Extraction |
| **作者** | Yutong Zhang, Yutaka Ohtake, Yuki Koyama（东京大学） |
| **发表** | **SIGGRAPH Asia 2026 Art Gallery**（4 页, pp. 1-4） |
| **链接** | [ACM DOI](https://doi.org/10.1145/3829339.3847847) |
| **DOI** | 10.1145/3829339.3847847 |
| **代码** | 暂未公开（CC BY-NC-ND 4.0） |

---

## 核心贡献

> 将 **Marching Neurons**（2025，基于神经元分析解析提取神经隐式曲面）扩展到 **SIREN**（正弦表示网络），提出**相位引导（phase-guided）**的零水平集提取方法。

1. **Marching Neurons 思想的延伸**：Marching Neurons 利用"每个神经元划分定义域"这一性质，用**深度优先遍历**追踪编码的曲面，从而**解析地**（无需空间离散化）从神经隐式函数中提取曲面，天然原生并行、可穿越大型网络架构。
2. **SIREN 适配**：SIREN 使用正弦激活，其等值集在单个神经元内部即出现**多次振荡**，零水平面不再是单值的——需要**相位（phase）信息**来消歧。
3. **相位引导提取**：利用 SIREN 的相位信息确定零水平集的分支，解决多次振荡导致的歧义。

---

## 技术方案

### 核心思想

```
Marching Neurons (2025)：
  每个神经元把定义域划分为一个子域
  ↓ 深度优先遍历追踪编码曲面
  ↓ 解析提取，无 ad-hoc 空间离散化
  ↓ 原生并行

SIREN 扩展的挑战：
  sin(ωx + b) 在神经元内部多次振荡
  ↓ 零水平集多解
  ↓ 需要相位 (phase = ωx + b) 引导
  ↓ phase-guided 零水平集提取
```

### 关键技术

| 技术 | 说明 |
|------|------|
| Marching Neurons | 基于神经元划分 + DFS 的解析曲面提取 |
| Phase Guidance | 用 SIREN 的相位参数消解多次振荡歧义 |
| Native Parallelism | 原生并行，可穿越大网络 |
| No Spatial Discretization | 无需空间采样/离散化（对比 Marching Cubes） |
| Zero-Level Set Extraction | 直接提取零水平集 |

---

## 公式

```math
\text{(1) SIREN 定义}\quad
f_{\mathbf{w}}(\mathbf{x}) = \sin(\omega \mathbf{w}^\top \mathbf{x} + \mathbf{b})

\text{(2) 神经元划分}\quad
\mathcal{R}_i = \{\, \mathbf{x} : \omega \mathbf{w}_i^\top \mathbf{x} + b_i \in [k\pi, (k+1)\pi) \,\}

\text{(3) 相位引导的零水平集}\quad
f_{\mathbf{w}}(\mathbf{x}) = 0
\;\Longleftrightarrow\;
\omega \mathbf{w}^\top \mathbf{x} + b_i = n\pi \;\text{（选定分支 } n \text{）}
\quad\text{且}\quad
\text{相邻神经元分支一致}
```

---

## 实验结论

- **发表**: SIGGRAPH Asia 2026 Art Gallery（4 页短文）
- **结果**: 相比 Marching Cubes 更高的几何精度（无固定分辨率限制），保持竞争力速度
- **前身**: Marching Neurons, arXiv 2509.21007（Stippel et al., 2025）

---

## 局限性

- **Art Gallery 4 页短文**，篇幅限制下细节（分支选择策略、误差分析）需查原文
- 仅针对 SIREN 类正弦激活网络，推广到其他神经隐式需重新设计相位定义
- CC BY-NC-ND 许可（不可改作），复用受限

---

## 相关工作

- [[Marching-Cubes]]
- [[神经隐式表示]]
- [[Dual-Contouring]]
- [[2026-12-03-Same-Mesh-Fewer-Queries-Dual-Contouring]]
- [[2026-12-04-ISSES-Real-Time-Solvent-Excluded-Surface]]

---

## 实现建议

- **实现难度**: 中高（需理解 Marching Neurons 的 DFS 追踪 + SIREN 相位分析）
- **预期性能**: 原生并行，精度不受网格分辨率限制
- **适用场景**: **神经隐式 → 网格转换的高精度路径**、SIREN 类模型（NeRF/几何 SDF）的网格化导出
- **对墨鱼丸建议**: 若管线中有 SIREN 训练的隐式模型（很多几何生成工作用 SIREN 作解码器），Marching Neurons + 相位引导是比 Marching Cubes **显著更精细**的网格化方案，建议对比验证
