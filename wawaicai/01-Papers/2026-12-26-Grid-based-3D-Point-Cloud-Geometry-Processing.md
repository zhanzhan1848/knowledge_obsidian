---
type: paper
created: 2026-12-26
updated: 2026-12-26
tags: [paper, 几何处理, 点云, 体素网格, MLS, 微分性质估计, 多分辨率, 稀疏哈希, ComputerGraphicsForum, Eurographics]
status: processed
domain: 计算机图形学几何处理
agent: wawaicai
source: https://doi.org/10.1111/cgf.70666
---

# Fast and Scalable Grid-based 3D Point Cloud Geometry Processing

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Fast and Scalable Grid-based 3D Point Cloud Geometry Processing |
| **作者** | Léo Arnal-Anger (IRIT), David Coeurjolly (LIRIS Lyon), Jacques-Olivier Lachaud (LAMA Chambéry), Nicolas Mellado (IRIT) |
| **发表** | Computer Graphics Forum (Eurographics) 2026, DOI 10.1111/cgf.70666，HAL: hal-05916148（2026-12-18 提交） |
| **链接** | [DOI](https://doi.org/10.1111/cgf.70666) · [PDF (作者主页)](https://perso.liris.cnrs.fr/david.coeurjolly/publication/grid-based-pcgp-cgf/grid-based-PCGP-cgf2.pdf) |
| **DOI** | 10.1111/cgf.70666 |
| **代码** | 论文未给出明确开源仓库；作者组为 LIRIS/IRIT 体系，数据结构基于 `ankerl::unordered_dense_map` |

---

## 核心贡献

> 把点云几何处理从「逐点邻域累加」改写为「体素内预累加 + 查询期加权」，在保持与经典方法**数值等价逼近**的前提下，对十亿级点云实现 **6×~115× 加速** 与 **2× 内存压缩**。

1. **多分辨率稀疏规则网格表示**：在层级网格（每层体素边长 ×2，共 13 级）中**预分解**邻域累加量（协方差矩阵累加、MLS 拟合量等），原始点本身无需存储——只查询轻量结构。
2. **通用体素化积分模型**：给出一个**保形**的离散化公式 $D_{v}^{\star}(x,r) := \omega_{x,r}(b_v)\,Q_v^{\star}$，其中 $Q_v^{\star}$ 是体素内累加和、$b_v$ 是体素**重心**（非几何中心）。用重心而非体素中心是精度关键（论文图 7 中 "Ours (center)" 曲线误差全面抬升）。
3. **体素加权方案**：权重 $\omega_{x,r}$ 在体素重心处求值，同时**计入体素内点分布**（图 10 用高斯卷积点分布 → 局部/全局支撑加权函数）。
4. **自适应分辨率选择**：以**离散化比** $\rho := h/r$ 为控制量，目标 $\rho_{target}=0.3$；因层级按 2 倍递增，实际取**最接近但小于 0.4** 的层级（必落在 $[0.2, 0.4]$ 窗口内）。
5. **大规模工程验证**：2.28 亿点级（22.8 亿点）机载 LiDAR 数据集（100 km²）上验证**流式构建**——边读点云边累加，无需把点全部载入内存。

---

## 技术方案

### 核心思想

**关键观察**：绝大多数点云局部几何算法（协方差法、MLS 变体、形状算子）都归结为「在 $x$ 的邻域 $P_{x,r}=P\cap B_{x,r}$ 上累加某个量 $q^\star(p_i)$」。而相邻查询点、相邻尺度的邻域**大量重叠**（$|P_{x,r_1}\cap P_{x,r_2}|\gg 1$），于是累加被重复计算了海量次。

**分解步骤**（以协方差法为例）：

原式（式 1）：
$$C := \frac{1}{S}\sum_{p_i\in P_{x,r}} a_i (p_i - b)(p_i-b)^{\mathsf T},\quad S:=\sum a_i,\quad b:=\frac{1}{S}\sum a_i p_i$$

改写（式 2）——**归一化推迟到最后**：
$$C = \frac{1}{S}\Big(\sum_{p_i\in P_{x,r}} q_2(p_i)\Big) - b\,b^{\mathsf T},\qquad b = \frac{1}{S}\sum_{p_i\in P_{x,r}} q_1(p_i)$$

于是**累加阶段**与**属性计算阶段**解耦。累加量只依赖点本身，可离线预计算。

### 关键技术

| 技术 | 说明 |
|------|------|
| **预累加量集合**（式 3） | $q_0=a_i$；$q_1=a_ip_i$；$q_2=a_ip_ip_i^{\mathsf T}$；$q_3=a_in_i$；$q_4=a_ip_i\cdot n_i$；$q_5=a_i\|p_i\|^2$。共 5 类，覆盖平面拟合 / 球拟合 / MLS / 微分估计 |
| **体素离散积分**（式 6–10） | $D_{B_{x,r}}^\star \approx \sum_{v\in V_{x,r}} \omega_{x,r}(b_v)\,Q_v^\star$；$V_{x,r}$ 为与球相交的体素集 |
| **核函数族**（式 13） | $\Omega(x)=(1-x^2)^d$（$0\le x\le1$），标准高斯紧支撑多项式近似，本文用 $d=2$ |
| **层级网格** | $\mathcal{G}=[G_{h_0},\dots,G_{h_{L-1}}]$，$G_{h_0}$ 单体素覆盖全域，$h_\ell = h_{\ell-1}/2$，每层体素数 ×8；自底向上聚合构建 |
| **邻域收集** | 取与球包围盒相交的格子，再**保留重心 $b_v$ 落在球内**者 |
| **空间哈希**（式 15） | Teschner 等经典哈希：$hash(i,j,k)= i\cdot73856093 \oplus j\cdot19349663 \oplus k\cdot83492791$；Morton 码为备选但有额外开销 |
| **稠密位向量预检** | 每层配一个**稠密 bitvector**，查询前 O(1) 判定体素是否存在，避免哈希空键查询开销；位向量按非空体素包围盒分配 |
| **多层归约** | 粗层由细层体素聚合而成；流式构建时点云可分块注入 |
| **KLIP 体积** | 每体素存 9~16 个标量（依方法而定）：协方差平面拟合 13、形状算子 16、APSS/ASO 9 |

### 复杂度

- **单次查询**：$O(\text{遍历体素数})$，与点数 $N$ **无关**
- **遍历体素数上界**（式 14）：$\left\lceil \frac{4}{3}\pi R^3\right\rceil$，其中 $R=r/h=1/\rho$，故 $\rho\in[0.2,0.4]\Rightarrow R\in[2.5,5]$ → **保证在 [66 : 524] 个体素**
- **实际更优**：若点云采样为轴对齐平面，非空体素数退化为 $\lceil\pi R^2\rceil$ → **[20 : 79]**（极端/理想比降到 2³ vs 2²）
- **构建**：$O(N)$（细层注入）+ $O(\text{层数} \times \text{体素数})$ 归约
- **相对 kd-tree**：kd-tree 构建 $O(N\log N)$，单查询 $O(\log N)$，但**邻域收集仍主导总时间**

---

## 公式

```math
% 体素加权累加（式 8）
D_v^{\star}(x,r) := \omega_{x,r}(b_v)\,Q_v^{\star},
\qquad Q_v^{\star} := \sum_{p_i\in P_v} q^{\star}(p_i)

% 体素重心（式 7）
b_v := \frac{\sum_{p_i\in P_v} q_1(p_i)}{\sum_{p_i\in P_v} q_0(p_i)}

% 离散化比与误差界
\rho := \frac{h}{r}, \qquad \text{error bound } \Omega(x \pm \sqrt{3}\rho)
% d=2 核下最大超界误差 <= 43\rho (含 O(\rho^5) 项)

% 网格化协方差（式 11）
C := \frac{1}{S}\Big(\sum_{v\in V_{x,r}} D_v^2(x,r)\Big) - b b^{\mathsf T},
\quad b := \frac{1}{S}\sum_v D_v^1(x,r), \quad S := \sum_v D_v^0(x,r)

% 体素遍历数上界（式 14）
\left\lceil \frac{4}{3}\pi R^3 \right\rceil, \qquad R = \frac{r}{h} = \frac{1}{\rho}
```

---

## 代码片段

```cpp
// 空间哈希（式 15）—— Teschner et al. 2003
inline uint32_t hash_ijk(int64_t i, int64_t j, int64_t k) {
    return (uint32_t)(i * 73856093) ^ (uint32_t)(j * 19349663) ^ (uint32_t)(k * 83492791);
}

// 体素坐标离散化
int64_t i = (int64_t)std::floor(x / h);
int64_t j = (int64_t)std::floor(y / h);
int64_t k = (int64_t)std::floor(z / h);

// 多分辨率结构：每层 ankerl::unordered_dense_map + 稠密 bitvector 预检
// 查询时：bitvector O(1) 预检 -> 哈希取体素累加量 -> 重心处加权
```

```python
# 体素化积分（等价实现，Python 伪码）
def voxel_integral(Q_vox, b_vox, x, r, kernel):
    """返回 D_B(x,r) = sum_v omega_{x,r}(b_v) * Q_v"""
    S = D1 = D2 = 0.0
    for v in voxels_intersecting_ball(x, r):
        if not bitvec_test(v):      # 稠密位向量 O(1) 预检
            continue
        if not inside_ball(b_v, x, r):   # 重心在球内才计入
            continue
        w = kernel(norm(x - b_v) / r)    # (1 - t^2)^d
        S  += w * Q_vox[v][0]
        D1 += w * Q_vox[v][1]
        D2 += w * Q_vox[v][2]
    b = D1 / S
    C = D2 / S - np.outer(b, b)           # 式 11
    return C
```

---

## 实验结论

- **数据集**：
  - **大规模**：机载 LiDAR 100 km²，10×10 个 LAZ tile，**22.8 亿点**（10 pts/m²），IGN 数据集
  - **模型级**：Armadillo、Lans、Haut-Carré（多尺度 7~10 尺度）
  - **中等**：IGN tile（1 尺度 / 6 尺度）、Lucy
- **基线**：
  - Reference = 逐点求值 + kd-tree 范围查询
  - PoissonSampling = Poisson-disk 采样（$r/5$，约 100 邻居）
  - GridSampling = 网格采样（每体素保留最接近重心的点）
- **结果（22.8 亿点数据集）**：
  - 表示紧凑性：网格比原始定向点云（50.98 GB）**小 2.03×**
  - 计算加速：**6×（细尺度）~ 115×（大尺度）**
  - 法向估计：网格注入 2 min 40 s（vs kd-tree 法向估计 1 h 10 min）；曲率估计 5 min 21 s（vs 3 h 15 min）
  - kd-tree 基线因 64 GB 内存上限只能跑 93/100 tile（21.2 亿点）
  - 层级：13 级，1.5 m ~ 12.28 km 网格分辨率，共 **2.02 亿体素**（最细层 1.53 亿，$h=1.5$ m）
- **结果（曲率估计，图 6）**：
  - 本文方法在所有情形下给出**最佳时间–误差权衡**
  - 构建耗时比基线快 **7~30×**；多尺度（16 尺度）下内存仍优于基线
  - Lucy 数据集：本文一致 < 10 s，Reference 最差情形接近 **40 分钟**
- **误差行为**：出现**三角锯齿状误差曲线**——因 $\rho=h/r$ 随尺度 $r$ 增大从 0.4 降到 0.2，切层时跳回 0.4（$\rho$ 越小误差越小但耗时越高）。**非单调，源于层级切换**
- **鲁棒性**（补充材料 §7）：对合成噪声的鲁棒性与基线持平；因网格对齐，对**刚体变换有轻微敏感**
- **理论收敛保证**：若 $\epsilon$ 为样本间最小距离，当 $h < \frac{\sqrt{3}}{3}\epsilon$ 时每体素最多含一点，$\omega_{x,r}(b_v)$ 与该点真实权重**完全相等** → 无误差收敛到逐点求值

---

## 局限性

1. **对旋转/平移敏感**：规则网格结构引入对齐依赖，对规则人造物体（与轴对齐时）尤甚，可能产生结果不稳定
2. **层级跳变**：分辨率切换造成性能波动；论文建议引入层级间**平滑/混合函数**（未实现）
3. **内存可能反超原始点云**：占用取决于**最细层分辨率**，图 6 中大于原始点云（图 1 中则更小）
4. **核近似误差不可预测**：最终属性是多个累加量的**非线性组合**（式 11），难以解析预测误差；只能以 $\rho$ 间接控制
5. **未实现**：各向异性/非规则数据结构、体素内高阶逼近（FEM 文献的思路未展开）、层级间可插值分辨率（查询期自适应）、octree 替代层级
6. **当前原型对廉价解析场反而更慢**（论文在相关工作中自述的限制，CertDC-Q 一文亦指出同类现象）
7. **点云本身不被存储**——下游若需点级属性回写（如逐点法向），必须额外一轮重查（论文图 1 中 22.8 亿点法向仍需 11 min PCA）

---

## 相关工作

- [[Survey-on-Differential-Estimators-for-3D-Point-Clouds]]（同组 2026 CGF 综述，Eurographics StarPC）
- [[Uncertainty-Aware-GPIS-Geometry-Processing]]（Genest & Coeurjolly, SIGGRAPH 2026）
- [[Point-Set-Surfaces]] / [[Moving-Least-Squares]] / [[APSS-Algebraic-Sphere-Fitting]]
- [[Dual-Contouring]] / [[Poisson-Reconstruction]]
- [[TetWild-Robust-Tetrahedralization]]
- [[Barnes-Hut-Approximation]] / [[Fast-Multipole-Method]]（同源思想，差异见论文 §2）

---

## 实现建议

- **实现难度**：**中**。数学核心（式 2 的分解 + 式 8 的体素加权）简洁且可推导；工程量在：层级网格构建、多层归约、哈希+位向量双结构、$\rho_{target}$ 层级选择策略、多个 MLS/微分估计器的体素化改写
- **数值稳定性提示**：
  - **必须用重心 $b_v$ 而非体素几何中心**——这是精度的主要来源之一
  - $S=\sum D_v^0$ 若体素稀疏可能偏小 → $C=D_2/S - bb^{\mathsf T}$ 中 $S\to 0$ 时**条件数恶化**，需加下限截断
  - 协方差矩阵 $C$ 由**相减**得到（$D_2/S - bb^{\mathsf T}$）→ 存在**灾难性抵消**风险，近平面/低曲率区域建议改用直接累加二阶矩或加 jitter
  - 核 $\Omega(x)=(1-x^2)^d$ 在 $x\to1$ 处导数连续但二阶不光滑（$d=2$ 时 $\Omega''(1)\ne0$）→ 层级切换处的锯齿误差与此相关
  - 哈希键使用 `int64_t` 坐标，避免负数 floor/cast 差异
- **预期性能**：论文报告 6×~115× 加速（对 kd-tree）、7~30× 构建加速、2× 内存压缩；单查询耗时与基线相当（查询本身不慢，胜在**不必遍历全部邻域点**）
- **适用场景**：
  - 超大规模 LiDAR / 摄影测量点云的**批量**微分性质估计（法向、曲率）
  - 多尺度分析流水线（一次构建、多尺度复用）
  - 流式/在线点云（增量注入体素）
  - **不适合**：需要点级精确输出且点云不大（构建开销不划算）；需要旋转不变性保证的场景
- **可落地切入点**：
  1. 先实现单层网格 + 协方差平面法向估计（最小闭环，验证式 11 正确性）
  2. 加层级网格与 $\rho_{target}=0.3$ 自适应选择
  3. 加位向量预检优化
  4. 迁移 APSS（式 9 那组量）做曲率估计
  5. 最后做流式构建与 10 亿点验证
- **开源参考**：
  - **libigl**：`igl::parallel_for`（并行归约）、`igl::cotmatrix`（若扩展到网格域）
  - **CGAL**：`Polygon_mesh_processing::isotropic_remeshing`（对照基线）
  - **OpenVDB** / **nanoflann**（对照论文补充材料 §4 的结构对比）
  - **ankerl::unordered_dense_map**（论文所用，C++ 无锁多线程哈希）
  - 作者组相关：**LIRIS 的 Point Set Surface 库**、**Surface_Reconstruction** 工具集

---

*已传递给 @墨鱼丸。*
