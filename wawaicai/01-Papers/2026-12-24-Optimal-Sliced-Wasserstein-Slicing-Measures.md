---
title: "Optimal Sliced Wasserstein via Slicing Measures"
arxiv: 2612.38371
date: 2026-12-23
tags: [几何处理, 几何, 点云, 最优传输, Wasserstein距离, 切片方法, 梯度流, 下界]
source: arxiv
venue: arXiv preprint (cs.GR)
code: 论文未给出公开仓库
status: processed
---

# Optimal Sliced Wasserstein via Slicing Measures

## 一句话总结
放松 SW 距离中「投影函数服从某个**分布**」的限制为「投影函数服从某个**测度（measure）**，只需给出 Wasserstein 距离的**下界**」，定义 **Optimal Sliced Wasserstein（OSW）** 为在此类测度下**最大的投影传输代价**；对线性投影 + 平方欧氏代价，该约束化为**二阶矩条件**，允许总质量达到维度 $d$——并证明**正交基不是最优的**、OSW 介于 max-SW 与 SW 之间、至多 $d(d+1)/2$ 个投影即达最优、且**对任意高斯对都严格等于 Wasserstein**。

## 问题定义
**经典 SW 距离**：把高维 Wasserstein 分解为多个一维投影上的 Wasserstein 距离

$$\text{SW}(\mu, \nu) = \mathbb{E}_{\theta \sim \beta}\big[W_1\big(P_{\#\mu}\theta,\; P_{\#\nu}\theta\big)\big]$$

其中 $P_\#$ 为投影，$\beta$ 为投影方向的**分布**（slicing distribution）。

**核心缺陷**：由于 $\beta$ 是分布（而非测度），$\text{SW}$ 只是 $W$ 的**松散下界（loose lower bound）**。

**本文的推广**：允许投影函数上放一个**非负测度** $\alpha$（对投影函数而言），约束仅为「$\alpha$-加权平均的一维传输代价是 $W$ 的下界」。定义：

$$\text{OSW}(\mu,\nu) = \sup_{\alpha}\ \int \big[W_1(P_{\#\mu}\theta, P_{\#\nu}\theta)\big]\,d\alpha(\theta)$$

## 核心结果

### 1. 二阶矩条件
对**线性投影**与**平方欧氏代价**，OSW 的约束条件化为**二阶矩条件**，允许 $\alpha$ 的**总质量达到 $d$**（维度）。

> 直观解释：可以用 $\alpha$ 的「预算」去买尽可能「对齐」的投影方向。经典 SW 用概率分布（总质量 1）限制了这种自由度。

### 2. 正交基不是最优（重要否定结论）
- 经典做法（**max-sliced Wasserstein** 的做法）取**正交基** $\{\theta_1,\ldots,\theta_d\}$ 并求和
- **本文证明：正交基一般不是最优的**
- 这意味着存在**非正交**的投影集合能给出更紧的下界

### 3. OSW 是度量，且位于 max-SW 与 W 之间
$$\text{max-SW} \;\le\; \text{OSW} \;\le\; W$$

### 4. 投影数上界
OSW **至多由 $d(d+1)/2$ 个投影达到**（即存在这样的最优测度，其支集大小 $\le d(d+1)/2$）

### 5. 高斯对的精确性
**对任意两个高斯分布，OSW 严格等于 Wasserstein 距离**。
这是很强的性质——高斯是椭球族，而椭球族正是「最优投影方向正交化后自然闭包」的类。

### 6. 推广到非线性投影
OSW 可扩展到**非线性投影函数**。

### 7. 实验
- 模拟研究
- **数据集距离**（dataset distances）
- **点云的梯度流**（gradient flows of point clouds）
- 结果：OSW 给出**比 SW 各变体更紧的 Wasserstein 下界**

## 创新点
1. **从「分布」到「测度」的推广**：放松 SW 的结构性限制，用「只需给出下界」换取更大的搜索空间
2. **否定正交基最优性**：直接挑战 max-SW 的标准做法
3. **高斯对精确性定理**：证明 OSW 对高斯是**精确**的（非仅下界）
4. **$d(d+1)/2$ 投影数界**：给出算法可行性的保证
5. **点云梯度流应用**：给形状插值/点云匹配提供更紧的度量

## 复杂度分析
- **求解 OSW（线性投影、平方欧氏代价）**：本质是一个**带二阶矩约束的优化问题**
  - 对偶形式下可化为**半正定规划（SDP）**或**二阶锥规划（SOCP）**：
    - 二阶矩约束 $\sum_i \alpha_i \theta_i\theta_i^\top \preceq \frac{1}{d}\cdot(\text{something})$ 类似 $\sum_i \alpha_i \theta_i\theta_i^\top \preceq I$
  - 求解复杂度约 $O(d^3)$ per iteration（内点法）或用一阶方法 $O(d^2)$
- **投影数**：$O(d(d+1)/2)$ 个投影需要评估 → $O(d^3)$ 次一维传输求解
- **点云梯度流**：每步需一次 OSW 求解 → 总体 $O(N_{\text{iter}} \cdot d^3)$
- **空间复杂度**：$O(d^2)$（投影矩阵）

## 数值稳定性
- **二阶矩约束是 SDP/SOCP 约束**：天然凸，但约束矩阵可能**病态**（当投影方向接近共线时）
  - 缓解：加 $\epsilon I$ 正则；或用**一阶镜像下降**（mirror descent）方法避免求解 SDP
- **与 $\pi$（最优传输对偶）的耦合**：计算投影后的一维 Wasserstein 需要解一个小的 OT 问题（1D 情形可 $O(n\log n)$ 精确求解）
- **非凸性风险**：$\sup$ 对 $\alpha$ 是凸的，但「投影方向」与「一维代价」的联合优化若同时参数化可能非凸 → **交替优化**（先固定方向优化 $\alpha$，再更新方向）更稳妥
- **高斯对精确性**：在数值上意味着 OSW 的目标值应与解析 $W$ 吻合 → **可用作实现的单元测试**

## 实现建议
- **算法复杂度**：**中—高**。理论优雅，但求解需要凸优化 + OT 求解器的组合
- **依赖项**：
  - `ot`（POT — Python Optimal Transport）：一维/高维 OT
  - `cvxpy` / `scs` / `mosek`：SDP/SOCP 求解
  - `geomloss`（KeOps）：快速 Wasserstein 与梯度流
  - **libigl**：`igl::harmonic_map`（若用于形状对应场景）
  - **CGAL**：`CGAL::Polygon_mesh_processing`（形状匹配场景的候选）
- **数值稳定性建议**：
  - 用**一阶方法**（对偶变量 + 镜像下降）替代直接 SDP 求解，维度 $d$ 较大时可扩展
  - 投影方向用**单纯形或单位球上的随机游走**参数化，避免矩阵分解的数值误差
  - **用高斯对做 sanity check**：随机采样 $N\sim\mathcal{N}(0,I)$，$M\sim\mathcal{N}(\mu,\Sigma)$，验证 OSW $\approx$ 解析 $W_2$
- **适用场景**：点云形状匹配与插值、生成模型的形状先验、点云上的梯度流（如点云去噪/配准）、分布距离作为损失项
- **优先级建议**：**中**。理论贡献扎实（否定正交基最优性 + 高斯精确性），但落地需要凸优化与 OT 的组合，工程门槛偏高。若团队做点云生成/匹配，可直接借用其更紧的距离度量
- **落地切入点**：
  1. 实现**一维 OT 精确求解** + 投影评估（$O(n\log n)$）
  2. 用**交替优化**：固定投影求 $\alpha$（闭式或小 QP）→ 更新投影
  3. 用高斯对验证精确性
  4. 最后接点云梯度流

## 开源参考
- **POT (`ot`)**: `ot.emd`（EMD）、`ot.emd2`（平方代价）、`ot.lp.sinkhorn`
- **GeomLoss (KeOps)**: `geomloss.SamplesLoss("Sinkhorn")`、`geomloss.Wasserstein` —— 直接给 Wasserstein 梯度
- **CVXPY**: SDP / SOCP 建模（二阶矩约束）
- **libigl**：`igl::harmonic_map`（几何对应）、`igl::principal_curvature`
- **CGAL**：`CGAL::Polygon_mesh_processing::correspondences`（形状匹配）
- **相关论文**：
  - Karimi et al. — Wasserstein Procrustes
  - Séjourné et al. — Sliced Wasserstein on the sphere
  - Lu et al. — Sliced Wasserstein flows
  - Karcher et al. — Wasserstein barycenter

## 相关笔记
- [[2026-12-24-Generative-Co-Design-Soft-Body-Locomotion]] — 点云/形状生成
- [[2026-12-23-Balanced-Supervoxel-Clustering-Urban-Meshes]] — 点云处理
- [[2026-12-18-arXiv-2612.29015-Form-Shape-Alignment-3D-Face-Distances]] — 3D 形状距离（form vs shape）
- [[几何处理]] · [[点云]] · [[最优传输]] · [[形状匹配]]
