---
type: paper
created: 2026-12-18
updated: 2026-12-18
tags: [paper, rendering, gaussian-splatting, articulated-objects, forward-kinematics, triplane, compression, 2026]
status: processed
domain: 计算机图形学渲染
agent: shengcai
source: https://arxiv.org/abs/2612.29009
---

# Multi-Part Triplane-based Gaussian Splatting for Efficient Articulable Object Modeling

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Multi-Part Triplane-based Gaussian Splatting for Efficient Articulable Object Modeling |
| **作者** | Pingping Cai, Guan-Ming Su（Dolby Laboratories / 南卡罗来纳大学） |
| **发表** | CVPR Workshops 2026, pp. 5641-5650 / arXiv cs.GR 2026-12-17 |
| **链接** | [原文](https://arxiv.org/abs/2612.29009) |
| **DOI** | 10.48550/arXiv.2612.29009 |
| **代码** | 论文未声明公开仓库 |
| **arXiv ID** | 2612.29009 (2026-12-17) |

---

## 核心贡献

> 现有可关节 3DGS 方法大多依赖**稠密 3D-GS**（参数量大），而基于 **triplane** 的高效 3DGS（TV-GS）虽紧凑，却因几何**嵌入隐式 triplane 特征空间**而无法直接做关节驱动。**MP-TVGS** 提出：**解耦规范表示（canonical representation）与运动**，在规范空间学习 anchors 与 triplane 特征，再用**显式的 part-wise 前向运动学**生成关节状态。

1. **规范表示 + 显式运动学解耦**：在规范空间学习 anchors 与 triplane；用显式 part-wise 前向运动学生成各关节状态——**避免运动过程中的特征不一致（feature inconsistency）**，稳定支持**旋转关节与移动关节（revolute + prismatic）**。
2. **可学习部件连接**：每个部件有 **one-hot 父连接向量** $\phi_i$ 指定其层级父节点，构建**层级连接树**；自指自身则视为根。
3. **三类正则损失**：关节-部件距离损失、关节类型锐化损失、高斯形状（Chamfer）损失 + **warm-up 训练调度（STE 量化）**。
4. **效率**：模型体积比 SOTA ArtGS **缩小近 3×**；再用 MPEG 编解码器（QP=10）压缩后**体积 < 1 MB**。

---

## 技术方案

### 核心思想

**可关节 3DGS 的四大难题**（作者分析）：

1. **跨状态多部件对应关系本质歧义** —— 状态间关联不一致会导致运动学习不稳定；
2. **部分可观测性** —— 状态 A 被遮挡的表面可能在状态 B 可见，需跨状态联合重建几何；
3. **运动歧义** —— 状态监督稀疏时，多个关节配置可拟合同一观测，导致不合理形变；
4. **模型效率** —— 朴素 3DGS 参数开销大，限制实时部署。

**本文的解法**：把"外观/几何"（triplane + anchors，高效）与"运动"（显式运动学，可控）**解耦**，各自优化。

### 关键技术

| 技术 | 说明 |
|------|------|
| **Multi-part triplane representation** | anchors + triplane 特征在规范空间联合建模几何与外观 |
| **Part-wise forward kinematics** | 层级树 + 局部 SE(3) 变换 → 全局变换矩阵 |
| **Anchor articulation** | 对**视角相关**属性施加全局变换并更新视线方向 |
| **Joint type modeling** | sigmoid 打分 $\alpha_i$ 区分 revolute / prismatic，warm-up 后 STE 量化 |
| **Anchor growing / pruning** | 梯度驱动增锚 + 剪枝，继承 TV-GS |
| **Regularization** | joint-to-part 距离、joint-type 锐化、Gaussian 形状 (Chamfer) |

---

## 公式

```math
\text{前向运动学}:\quad
\ddot{T}_i=
\begin{cases}
\mathbf{I}, & \text{if root}\\
\ddot{T}_{\tau_i} T_i, & \text{otherwise}
\end{cases}
\qquad T_i = T_i(t_i,\psi_i)
```
```

\[
\text{Anchor 关节化}:\quad
\begin{bmatrix}\hat{\mathbf{X}}_i\\ \mathbf{1}\end{bmatrix}
= \ddot{T}_i\begin{bmatrix}\mathbf{X}_i\\ \mathbf{1}\end{bmatrix},
\qquad \ddot{T}_i \in SE(3)
\]

\[
\text{总损失}:\quad
\mathcal{L}=\mathcal{L}_{\text{render}}+\mathcal{L}_{\text{reg}},
\qquad
\mathcal{L}_{\text{render}}=\lambda_{L1}\mathcal{L}_{L1}+(1-\lambda_{L1})\mathcal{L}_{SSIM}
\]

\[
\mathcal{L}_{\text{reg}}=
\lambda_{\text{joint}}\mathcal{L}_{\text{joint}}
+\lambda_{\text{sharp}}\mathcal{L}_{\text{sharp}}
+\lambda_{CD}\mathcal{L}_{CD}
\]

\[
\mathcal{L}_{\text{joint}}=\frac{1}{L}\sum_{i=0}^{L-1}\min_{\mathbf{x}\in\mathbf{X}_i}\|\mathbf{m}_i-\mathbf{x}\|_2^2,
\qquad
\mathcal{L}_{\text{sharp}}=\frac{1}{L}\sum_{i=0}^{L-1}\alpha_i(1-\alpha_i),
\qquad
\mathcal{L}_{CD}=\frac{1}{L}\sum_{i=0}^{L-1}\mathrm{CD}(\mu_v^i,\mathbf{P}_i)
\]

\[
\text{STE 量化（5000 iter 后）}:\quad
\hat{\alpha}_i=\mathbb{1}[\alpha_i>0.5]+\alpha_i-\alpha_i^{\text{detach}}
\]

---

## 代码片段
```
```cpp
// 概念性伪代码：MP-TVGS 前向运动学
struct PartHierarchy {
    std::vector<int>  parent;    // one-hot 父连接（自指 = 根）
    std::vector<Mat4> local;     // 局部 SE(3) 变换
    std::vector<int>  partLabel; // 每个 anchor / Gaussian 的部件标签

    // 层级遍历：根 -> 其它节点，递归计算全局变换
    std::vector<Mat4> forwardKinematics() const {
        std::vector<Mat4> global(nParts, Mat4::identity());
        // 拓扑序遍历（父在子之前）
        for (int i : topoOrder) {
            if (isRoot(i)) global[i] = Mat4::identity();
            else global[i] = global[parent[i]] * local[i];
        }
        return global;
    }

    // 对视角相关属性：变换 anchors 并更新视线方向
    void articulateAnchors(std::vector<Mat4>& global,
                           std::vector<Anchor>& anchors) {
        for (auto& a : anchors) {
            int p = partLabel[a.id];
            a.pos  = transform(global[p], a.pos);
            a.dir  = rotate(global[p], a.dir);   // 视线方向同步旋转
        }
    }
};
```

---

## 实验结论

- **数据集**：PARIS-synthetic、ArtGS-Multi、PARIS-real。
- **基线**：Ditto、PARIS、DTA、ArticulatedGS、ArtGS。

**PARIS-real（Table 4）**：

| 方法 | Fridge: 轴角度误差 ↓ | Storage: 轴角度误差 ↓ |
|------|------|------|
| Ditto | 1.71 | 5.88 |
| PARIS | 1.90 | 30.10 |
| DTA | 2.08 | 13.64 |
| ArticulatedGS | 5.41 | 41.52 |
| ArtGS | 2.09 | 3.47 |
| **Ours (MP-TVGS)** | **1.85** | 10.48 |

- **效率**：模型体积比 ArtGS **缩小近 3×**；经 MPEG 编解码器（QP=10）压缩后 **< 1 MB**，性能保持可比。
- **ArtGS-Multi**：部件数增加时 MP-TVGS 优势更明显（部件建模泛化性好）。
- **消融（Table 5）**：
  - 移除 **warm-up** → 关节类型学习**失败**（STE 输出单一类型导致切换不连续，优化难以转向另一类型）；
  - 移除 **Gaussian 形状损失** → 关节参数精度显著下降；
  - 移除 **joint-to-part 距离损失** → 轻微下降，但训练更稳定、几何更合理。

---

## 局限性

- 需要多状态、多视角图像（数据采集成本高）。
- 部件划分与层级结构需可学习但初始化敏感。
- 未考虑真实场景的动态光照。

---

## 相关工作

- [[2026-12-18-SceneRoll-Unbounded-3DGS-Diffusion-Forcing]]
- [[2026-10-13_H2-Ray-Hierarchical-Ray-Tracing-3D-Gaussian]]
- [[2026-05-28_GRTX_Gaussian_Ray_Tracing]]

---

## 实现建议

- **实现难度**：中到高
- **预期性能**：模型缩小 3×，压缩后 < 1 MB；关节精度与渲染质量 SOTA
- **适用场景**：
  - **VR/AR 交互式数字孪生**（可关节物体：机械臂、工具、玩具）
  - **机器人仿真**（铰链/滑动关节的物体建模）
  - **游戏资产**（紧凑的可动画 3DGS 资产）
- **落地建议**：
  1. 三个组件可**分阶段落地**：先做 triplane 紧凑表示（最易），再加前向运动学，最后加正则；
  2. warm-up + STE 是**关节类型学习的必要条件**，务必保留；
  3. MPEG 压缩（QP=10）是现成的资产压缩路径，可直接接入现有资产管线

---

## 可行性评估

- **创新性**：⭐⭐⭐⭐☆ —— 规范/运动解耦思路清晰，组合创新
- **实用性**：⭐⭐⭐⭐☆ —— 紧凑可动画 GS 资产，数字孪生价值明确
- **难度**：中到高
- **推荐度**：✅ **推荐实现**，已传递给 @墨鱼丸
