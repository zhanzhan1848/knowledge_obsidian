---
type: paper
created: 2026-12-05
updated: 2026-12-05
tags: [paper, 3D高斯泼溅, 几何补全, 密度化校准, 风险预测, 浮点伪影]
status: processed
domain: geometry
agent: wawaicai
source: https://arxiv.org/abs/2612.03163
---

# CalibGS: Calibrated Selective Geometric Completion for 3D Gaussian Splatting

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | CalibGS: Calibrated Selective Geometric Completion for 3D Gaussian Splatting |
| **作者** | Yizhao Wang |
| **发表** | arXiv cs.CV 2026-12-02（**WACV 2027**） |
| **链接** | [原文](https://arxiv.org/abs/2612.03163) |
| **DOI** | arXiv:2612.03163 |
| **代码** | https://github.com/zqeslwyz/CalibGS |

---

## 核心贡献

> 把 3DGS 的**密度化**重新表述为**三动作决策**，并用**校准的概率**而非未校准分数来决定是否生成新几何。

1. **问题**：3DGS 依赖稀疏 SfM 初始化，在**纹理缺失或稀疏观测区域**常常失败。加密（densification）虽能降低渲染残差，但**盲目传播新高斯**到**多视图证据不足**的区域，会频繁产生**浮点（floaters）、过厚表面与不一致几何**。
2. **核心重构**：把加密形式化为**三动作决策**（propagate / surface-constrained / reject）。
3. **多视图几何证据**：评估高残差候选时使用**轨迹支持、三角化几何、重投影一致性、梯度一致性、局部平面结构**。
4. **关键方法论（校准）**：**校准"早期留出视图损伤事件"的概率**，而**不是**把一个未校准的分数当作最终几何真值。
5. **决策规则**：
   - **低风险**候选 → 传播（propagate）
   - **中风险且有平面支撑** → 表面约束（surface-constrained）
   - **其余** → 拒绝（reject）
6. **开源**：项目代码与 3DGS 模型均已发布。

---

## 技术方案

### 核心思想

```
标准 3DGS 预热（warm-up）
   ↓
提取高残差候选
   ↓
多视图几何证据评估
   ├─ 轨迹支持 (track support)
   ├─ 三角化几何 (triangulation geometry)
   ├─ 重投影一致性 (reprojection consistency)
   ├─ 梯度一致性 (gradient agreement)
   └─ 局部平面结构 (local planar structure)
   ↓
校准风险预测器  p(早期损伤事件 | 证据)
   ↓
三动作决策
   ├─ 低风险        → propagate
   ├─ 中风险 + 平面 → surface-constrained
   └─ 其余          → reject
```

**关键洞察**：**"未解释的图像残差"不等于"存在新几何的证据"**。这与 12-05 的 Complete3D 三态划分异曲同工——都主张**先分类证据强度，再决定动作**。

### 关键技术

| 技术 | 说明 |
|------|------|
| Three-Action Decision | propagate / surface-constrained / reject |
| Calibrated Risk Predictor | 校准的损伤概率预测（而非未校准分数） |
| Held-Out-View Damage Proxy | 用留出视图损伤作为早期损伤事件定义 |
| Track Support | 轨迹支持度证据 |
| Triangulation Geometry | 三角化几何证据 |
| Reprojection Consistency | 重投影一致性证据 |
| Gradient Agreement | 梯度一致性证据 |
| Local Planar Structure | 局部平面结构证据 |

---

## 公式

```math
\text{(1) 校准风险}\quad
p = \sigma\!\left(f_\theta(\text{tracks},\; \text{triang},\; \text{reproj},\; \text{grad},\; \text{planar})\right)
\quad\text{校准目标：}\;\mathrm{ECE} \downarrow,\ \mathrm{AUROC}\uparrow

\text{(2) 三动作}\quad
a^{\star} =
\begin{cases}
\text{propagate} & p < \tau_{\text{low}}\\
\text{surface-constrained} & \tau_{\text{low}} \le p < \tau_{\text{high}} \wedge \text{planar support}\\
\text{reject} & \text{otherwise}
\end{cases}

\text{(3) 校准判据}\quad
\left| \frac{1}{N}\sum_{i=1}^{N}\mathbb{1}[p_i > t] - \frac{1}{N}\sum_{i=1}^{N}\mathbb{1}[\mathbb{1}[y_i] > t] \right| \to 0
\quad(\mathrm{ECE})
```

---

## 实验结论

- **预算匹配**：相同 **0.20M 高斯**预算下
  - sparse-view DTU：**24.18 dB PSNR**、**0.694 mm Chamfer**
  - 相对 GaussianPro：**Chamfer ↓ 31.4%**、**深度不一致性 ↓ 36.6%**
- **校准质量**：校准风险预测器 **0.836 AUROC**、**0.024 ECE**（DTU 校准划分）
- **更多数据集**：Replica、Tanks and Temples、Mip-NeRF 360 上几何与视角一致性均改善
- **开源**：代码 + 3DGS 模型

---

## 局限性

- 需执行**留出视图损伤事件**的标注/定义，校准依赖该代理指标与真值的对应关系
- 计算开销：需多视图证据评估，密度化不再是纯梯度驱动
- "局部平面结构"证据对非平面（曲面、形体）区域失效 ⇒ 可能误拒绝
- 面向 3DGS，若自研管线用其他表示（mesh / SDF）则需重新设计证据

---

## 相关工作

- [[3D高斯泼溅]]
- [[2026-12-05-Complete3D-Unified-Reconstruction-Completion]]
- [[2026-12-05-CalibGS-Calibrated-Selective-Geometric-Completion]]
- [[2026-12-05-Geometry-Between-Frames-Token-Interpolation]]

---

## 实现建议

- **实现难度**: 中（在 3DGS 框架内增加证据评估 + 校准器 + 三动作分支）
- **数值稳定性**: 🟡 中（残差阈值、平面性判据、多视图一致性阈值都需标定；论文给出 0.836 AUROC / 0.024 ECE 可作标定参考）
- **依赖**: 3DGS 实现（gsplat / 原版）；需追踪支持（COLMAP tracks）；已开源
- **推荐**: ✅ **推荐采纳（方法论迁移价值极高）** — 三个可迁移点：
  1. **"残差大 ≠ 该补几何"** —— 自研的网格/场景重建管线中，同样存在"未解释残差驱动过度生长（浮点/毛刺）"的问题，应引入**多视图几何证据 + 风险分级**再决定是否生成几何；
  2. **校准优于未校准分数** —— 阈值决策前先做概率校准，是工程上避免阈值脆性的标准做法；
  3. **三动作分级（传播/约束/拒绝）** 比二元的"补/不补"更可控，可直接用于自研管线的生长控制
- **开源参考**: https://github.com/zqeslwyz/CalibGS；libigl `igl::point_mesh_sq_face_dist`
