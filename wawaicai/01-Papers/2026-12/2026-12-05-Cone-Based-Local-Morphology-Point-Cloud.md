---
type: paper
created: 2026-12-05
updated: 2026-12-05
tags: [paper, 点云局部形态, 边界点检测, 凹凸性, 锥统计量, 高维点云]
status: processed
domain: geometry
agent: wawaicai
source: https://arxiv.org/abs/2611.38745
---

# Cone-Based Statistics for Characterizing the Local Morphology of High-Dimensional Point Clouds

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Cone-Based Statistics for Characterizing the Local Morphology of High-Dimensional Point Clouds |
| **作者** | Lynn Delcon, David Tewodrose, Andres Algaba, Vincent Ginis |
| **发表** | arXiv cs.CG 2026-11-28 |
| **链接** | [原文](https://arxiv.org/abs/2611.38745) |
| **DOI** | arXiv:2611.38745 |
| **代码** | https://github.com/lynndelcon/A-Cone-Based-Local-Geometric-Statistic-for-Identifying-Candidate-Boundary-Points-and-their-Concavity |

---

## 核心贡献

> 提出**锥形局部几何统计量**，用"锥角"刻画高维点云的边界/凹凸形态，并研究其对余弦相似度降维的影响。

1. **核心统计量（boundary score）**：取值 0–1，度量**投影后的邻居**中落在"由两个最分离邻居方向定义的四锥"内的比例。
2. **锥角 → 凸性行为**：用**锥孔径（cone aperture，度数）**为每个点赋予一种**凸性行为**分类。
3. **两个变体**：
   - 变体一：显式刻画**局部凹凸（concavity）**；
   - 变体二：**定向深度（oriented depth）**——边界相对的**中心性**度量。
4. **与降维的关系**：研究这些统计量在**余弦相似度度量下做嵌入降维**时的附加价值。
5. **互补性结论**：三个锥形统计量提供**不同但互补**的框架来刻画高维点云的形态。

---

## 技术方案

### 核心思想

```
点云 P ⊂ ℝ^d，中心点 p
   ↓
取最分离的两个邻居方向 u₁, u₂（最分离向量对）
   ↓
定义锥 C(p; u₁, u₂, α)，α = 锥孔径（度数）
   ↓
Boundary Score = 投影邻居落在锥内的比例  ∈ [0,1]
   ↓
三个变体：基础 score / 凹凸变体 / 定向深度
   ↓
刻画局部形态 & 辅助降维
```

**关键洞察**：**"边界性"和"凹凸性"在二维直觉里是一回事，但在高维是不同性质**。锥的**孔径**把二者分开——大孔径看"是不是边界"，小孔径看"是凸还是凹"。

### 关键技术

| 技术 | 说明 |
|------|------|
| Cone-Based Boundary Score | 邻居落在锥内的比例 ∈ [0,1] |
| Cone Aperture (degrees) | 锥孔径参数，显式以角度量化 |
| Most-Separated Neighbor Directions | 定义锥轴的两个极端方向 |
| Concavity Variant | 显式刻画局部凹凸 |
| Oriented Depth | 边界相对的向心性度量 |
| Cosine-Similarity Embedding Analysis | 与降维配合的分析 |

---

## 公式

```math
\text{(1) 锥定义}\quad
C(p;\mathbf{u}_1,\mathbf{u}_2,\alpha)
=\Bigl\{\mathbf{x}-\mathbf{p}\;:\;
\angle(\mathbf{x}-\mathbf{p},\mathbf{u}_1) \le \alpha \;\wedge\;
\angle(\mathbf{x}-\mathbf{p},\mathbf{u}_2) \le \alpha\Bigr\}

\text{(2) Boundary Score}\quad
s(p) = \frac{\bigl|\{\,x \in N(p) : \pi(x) \in C(p)\}\,\bigr|}{|N(p)|} \in [0,1]

\text{(3) 定向深度}\quad
d_{\text{oriented}}(p) = \text{signed depth of } p \text{ relative to the local boundary}
```

---

## 实验结论

- **合成数据集**评测，两个边界设定：
  - **到支撑集的距离**（distance-to-support）；
  - **局部扇区**（local-sector：点相对邻居的位置）。
- **AUROC 与 SOTA 方法相当**（comparable AUROC）
- **第二变体（凹凸）在二维上更优**：更好地检测与刻画**局部凹陷**
- **三统计量互补**：分别刻画不同形态维度
- **开源代码**已发布

---

## 局限性

- 仅在**合成数据集**上评测，真实扫描数据上的表现未验证
- 定义依赖"最分离邻居方向"⇒ 在各向同性邻域（平面内部点）中该方向对不稳定
- 高维下角度阈值 $\alpha$ 的选取敏感
- 与降维（余弦相似度）的耦合分析较初步

---

## 相关工作

- [[点云特征提取]]
- [[点云边界检测]]
- [[2026-12-05-Multi-Dimensional-Point-Cloud-Quality-Assessment]]
- [[2026-12-05-PhasorPT-Continuous-Geometry-Point-Transformer]]
- [[2026-12-04-SIGGRAPHAsia2026-Semantic-3D-Mesh-Quality-Assessment]]

---

## 实现建议

- **实现难度**: 🟢 低-中（纯几何统计量，无需训练）
- **数值稳定性**: 🟡 中（高维下角度计算需注意数值精度；最分离方向对在退化邻域可能抖动）
- **依赖**: NumPy / PyTorch 即可；可配合 KD-tree（scipy cKDTree）取邻域
- **推荐**: ✅ **推荐采纳（免训练、可即插即用）** — 三个锥形统计量是**无需训练的几何特征**，可直接加入自研点云管线的特征集：边界分数用于**区域裁剪与边界采样**，定向深度用于**凹陷检测**（管道接头、孔洞、装配槽等往往正是需求点）。作为"几何先验特征"补足神经网络特征对局部形态不敏感的短板
- **开源参考**: 代码 https://github.com/lynndelcon/A-Cone-Based-Local-Geometric-Statistic-for-Identifying-Candidate-Boundary-Points-and-their-Concavity
