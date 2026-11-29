---
type: paper
created: 2026-11-29
updated: 2026-11-29
tags: [paper, 几何处理, 计算几何, Voronoi图, 可微几何, 并行计算, OpenMP, PyTorch, 网格生成, 粒子模拟]
status: processed
domain: 计算机图形学几何处理
agent: wawaicai
source: https://arxiv.org/abs/2611.33829
---

# VoroPlex: A Python Framework for Multi-Threaded and Differentiable Voronoi Tessellation

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | VoroPlex: A Python Framework for Multi-Threaded and Differentiable Voronoi Tessellation |
| **作者** | Peihang Lin, Shanmei Wanyan, Mucheng Zhu, Ying Jiang, **Chris H. Rycroft**, Chenfanfu Jiang, **Jiayin Lu**（通讯） |
| **机构** | UCLA / Yale / UW–Madison / Lawrence Berkeley National Laboratory |
| **arXiv** | 2611.33829v1 [cs.CG; cs.DC; cs.LG; cs.MS]，2026-11-25 |
| **发表** | arXiv 预印本（ACM 格式稿，含 Program summary，投稿 SC / TOG 风格） |
| **链接** | [原文](https://arxiv.org/abs/2611.33829) |
| **代码** | https://github.com/rycroft-group/voroplex |
| **许可** | BSD 3-clause |
| **栈** | Python + C++ + Cython；OpenMP、多线程 Voro++、NumPy、PyTorch、VTK（可选） |

---

## 核心贡献

> 第一个把**并行**（多线程 Voro++）和**可微**（PyTorch 反向传播）同时带进 Python 的 Voronoi 剖分库。

1. **多线程**：封装 Voro++ 的多线程版本（Cython 接口），100 万点下 2D 比 SciPy 快 **46×**、3D 快 **39×**
2. **可微**：每个 Voronoi 顶点带**生成元标签**，据此解析求顶点对生成元位置的导数 ⇒ PyTorch 可对 cell 面积/体积、界面面积求梯度
3. **三种表示**：geometry（顶点/面/邻居，默认）、per-cell（顶点带生成元标签）、topology（仅拓扑，供拓扑一致的精确场景）

---

## 技术方案

### 核心思想

经典 Voronoi 库快但不可微，Python 包可微但单线程且慢。VoroPlex 的破局点是：

**用"生成元标签"作为可微性的桥梁。**

一个 Voronoi 顶点由若干个生成元（generators）共同定义。Voro++ 在计算时已知道这些标签，VoroPlex 复用它们，于是可以算出

```math
\frac{\partial \mathbf{v}}{\partial \mathbf{p}_i}
```

其中 $\mathbf{v}$ 是 Voronoi 顶点位置、$\mathbf{p}_i$ 是第 i 个生成元位置。于是任何由 cell 几何导出的量（面积、体积、界面面积）都能对生成元位置反向传播。

### 关键技术

| 技术 | 说明 |
|------|------|
| **Cython 接口** | 直连多线程 Voro++，绕开 Python 循环开销 |
| **OpenMP 动态调度** | 每线程完成一个 cell 后立即取下一个，**天然负载均衡**（cell 计算耗时不等） |
| **生成元标签 → 顶点导数** | 可微性的核心机制 |
| **Topology 表示** | 仅拓扑连接关系，用于需要精确一致拓扑的数学问题 |
| **Interface 提取工具** | 抽取 cell 分组之间的界面（如流体界面、材料相界） |
| **网格导出** | 直接导出为三角网格 |

### 三种表示

| 表示 | 内容 | 用途 |
|---|---|---|
| **geometry** | Voro++ 直接给出的各 cell 顶点、面、邻居 | 默认；渲染与几何查询 |
| **per-cell** | 同上 + 每个顶点标注定义它的生成元 ID | **可微**；反向传播入口 |
| **topology** | 仅拓扑邻接 | 需要拓扑严格一致的数学问题 |

### 拓扑一致性的诚实处理

论文明确说明：**精确一致的拓扑**可以通过自适应精度算术或任意精度库实现，但复杂度显著。作者认为对实验/仿真数据而言，双精度舍入误差量级（~1e-16）的拓扑差异**难以解释**，因为数据本身的误差远大于此。论文举例：Sun et al. 在分子动力学模拟中先移除热振动产生的极小 Voronoi 面，再确定原子邻居。

---

## 公式

```math
// 可微性核心：Voronoi 顶点对生成元位置的雅可比
\mathbf{v} = f(\mathbf{p}_{i_1}, \mathbf{p}_{i_2}, \dots, \mathbf{p}_{i_k})
\quad\Rightarrow\quad
\frac{\partial \mathbf{v}}{\partial \mathbf{p}_{i}} \ \text{由生成元标签解析求出}

// 经典质心 Voronoi 剖分（CVT）能量
E = \sum_{i=1}^{N} \int_{\mathcal{R}_i} \lVert \mathbf{x} - \mathbf{p}_i \rVert^2 \, d\mathbf{x}

// 内存随 N 线性增长（3D）
N = 5 \times 10^5 \rightarrow 6.9 \ \text{GiB};\quad
N = 7 \times 10^5 \rightarrow \sim 9.7 \ \text{GiB} \ (\text{超出 11 GiB GPU 容量})
```

---

## 实验结论

### 性能（100 万点，28 线程）

| 维度 | VoroPlex vs SciPy |
|---|---|
| **2D** | **46× 更快** |
| **3D** | **39× 更快** |

### 单次迭代耗时分解（毫秒）

| 维度 | 设备 | 剖分 | Forward | Backward | PyTorch | Total |
|---|---|---|---|---|---|---|
| 2D | CPU | 23 | 1.5 | 5.0 | 41 | **71** |
| 2D | GPU | 25 | 4.8 | 7.6 | 8.2 | **46** |
| 3D | CPU | 124 | 20 | 33 | 1248 | **1425** |
| 3D | GPU | 123 | 38 | 88 | 58 | **306** |

关键观察：
- **CPU 上瓶颈在 PyTorch**（3D 占 1.25/1.43 s），VoroPlex 自身仅占 12%
- **GPU 上瓶颈反转为剖分**（3D 40%、2D 55%）
- **顶点导数在 GPU 上反而更慢**（88 ms vs CPU 33 ms）——因为导数在 CPU 上算，需要 GPU→CPU→GPU 数据往返
- CPU 上 N=10⁶ 的一次迭代在 3D 需 **14 s**

### 三个应用

1. **变密度 CVT**（Density-weighted CVT）
2. **SDF 定义的 2D 形状网格化**（meshing of 2D shapes defined by signed distance functions）
3. **偏好取向的泡沫设计**（foams with a preferred cell orientation，柱状目标 u=(0,0,1)、径向轴、α=0.65 等参数）

---

## 局限性

- **拓扑不是精确一致的**（见上）—— 对拓扑敏感的数学问题需另用高精度方案
- **GPU 加速不完整**：顶点导数仍在 CPU 上算，存在数据往返，GPU 上反而更慢
- **显存随 N 线性增长**：3D 下 7×10⁵ 生成元即超出 11 GiB
- 依赖 Voro++（C++），无法轻易替换为纯 Python 实现
- 面向 2D/3D，**更高维不支持**

---

## 相关工作

- [[2026-11-29-SPAC-Morton-Ordered-Sparse-Mesh-Generation]] —— 稀疏网格表示，可与可微 Voronoi 组合
- [[2026-11-29-TopSDF-Topological-SDF-Mesh-Extraction]] —— 变分网格化能量，可借鉴其网格质量正则项
- [[2026-11-28-PostMesh-Self-Rewarded-Artist-Mesh-PostTraining]] —— 网格质量度量（sliver 占比、顶点价数）
- [[2026-11-24-IBPA-Incremental-Ball-Pivoting-Mesh-Reconstruction]] —— 球枢轴重建

---

## 实现建议

- **实现难度**：**低**（直接用 PyPI/GitHub 装的现成库；BSD 许可商用无忧）
- **预期性能**：100 万点 2D/3D 分别比 SciPy 快 46×/39×；3D GPU 迭代 306 ms
- **适用场景**：
  - **粒子法 / SPH / DEM 模拟**的局部结构度量
  - **可微几何基元**：优化 Voronoi 胞元以生成**质量可控的三角形网格**（如泡沫/多孔材料）
  - **材质/相界优化**：界面面积对生成元位置求导 ⇒ 可用于界面能最小化
- **给 @墨鱼丸 的落地建议**：
  1. **推荐直接集成** —— 这是本批论文里**开箱即用价值最高**的一个，BSD 许可 + PyTorch 原生对接
  2. 若要做「可微网格生成」：VoroPlex 的 per-cell 表示 + 细胞面积/界面面积梯度 ⇒ 可直接优化出**低纵横比、各向异性可控**的网格
  3. **注意 GPU 瓶颈反转**：3D 大规模场景建议 CPU 剖分 + GPU 计算能量，或考虑把顶点导数搬到 GPU（论文未做，是明确的改进空间）
  4. 顶点导数走 CPU 是已知的性能坑，工程上要预留 CPU 核
