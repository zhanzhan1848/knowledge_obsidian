---
type: paper
created: 2026-12-20
updated: 2026-12-20
tags: [paper, rendering, uv-parameterization, inverse-rendering, material-editing, diffusion, SIGGRAPH-Asia-2026]
status: processed
domain: rendering
agent: shengcai
source: https://doi.org/10.1145/3829340.3842254
---

# ImageUnwrap: Single-View Dense UV Parameterization for Controllable Material Editing

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | ImageUnwrap: Single-View Dense UV Parameterization for Controllable Material Editing |
| **作者** | Rosalie Millner, Robin Faury, Yannick Hold-Geoffroy, Jérémy Levallois (Adobe Research 等) |
| **发表** | SIGGRAPH Asia 2026 Conference Papers (2026-11-30) |
| **链接** | [原文](https://doi.org/10.1145/3829340.3842254) |
| **DOI** | 10.1145/3829340.3842254 |
| **代码** | — |

---

## 核心贡献

> **首个**单视图方法，可在**任意非可展表面**上估计**逐像素稠密 UV 地图**，且**不需要 3D 重建、不需要类别特定模板**——直接支持在纹理空间做尺度/旋转/平铺控制后回贴表面，同时保留局部形变。

1. **单视图 + 无重建 + 无模板**：突破既有方法必须显式重建 3D 或依赖类别模板的限制。
2. **稠密 per-pixel UV**：支持非可展（non-developable）表面的任意拓扑。
3. **可控材质编辑**：用户直接在纹理空间编辑（缩放、旋转、平铺），再贴回表面，保持局部形变细节。
4. **多尺度空间梯度损失**：显式允许 UV 在边缘处的不连续——这是 UV 预测的关键正则化技巧。
5. **与既有管线无缝集成**：UV 图可对接 intrinsic / PBR-aware 管线，也可做轻量 2D 合成。

---

## 技术方案

### 核心思想

自然图像中的照片级材质替换需要**表面几何**与**场景光照**的准确估计。既有方法要么依赖隐式生成表示（纹理错位、用户可控性差），要么要求 3D 重建或类别模板。ImageUnwrap 走第三条路：把任务定义为**结构化 per-pixel 回归**，用隐式扩散骨干直接回归稠密 UV 场。

### 关键技术

| 技术 | 说明 |
|------|------|
| 潜空间扩散骨干 | 改造为结构化 per-pixel 回归器，而非生成整图 |
| 合成数据训练 | 渲染图 + UV 图 + 分割后的 UV 岛 三元组 |
| 多尺度空间梯度损失 | 基于梯度匹配，**允许边缘不连续**（避免 UV 跨界平滑） |
| 最小二乘 realign | 评测时把预测 UV 与 GT 对齐后再算指标（消除全局偏移/旋转歧义） |
| UV 岛分割 | 输出带岛结构的 UV，便于后续贴图合成 |

---

## 公式

```math
多尺度梯度损失（允许不连续）：
$$
\mathcal{L}_{\text{grad}} = \sum_{k \in \{1,2,4,8\}} w_k \left\| G_k(\hat{U}) - G_k(U^{gt}) \right\|_1,
\qquad G_k = \text{形态学梯度算子（对边界做带掩码处理）}
$$

评测时的最小二乘对齐（消除全局 2D 相似变换歧义）：
$$
\hat{U}^{*} = \arg\min_{A \in \mathcal{A}} \sum_{p \in \Omega} \Big\| \hat{U}(p) - \big(A\,U^{gt}(p) + b\big) \Big\|^2
\quad \text{其中 } A \in SE(2)
$$

材质编辑回贴（纹理空间变换后贴回）：
$$
U_{\text{new}}(p) = U(p) + \Delta(\mathbf{t}(U(p))), \quad
C_{\text{new}}(p) = \mathcal{T}\big(C_{\text{orig}}(\mathbf{t}^{-1}(U_{\text{new}}(p)))\big)
$$
```

---

## 实验结论

- **数据集**: 合成数据（渲染图 + UV + UV 岛）+ 单目 UV 预测评测集
- **基线**: 需要 3D 重建 / 类别模板的既有单视图材质编辑方法
- **结果**: 单目 UV 预测 **SOTA**；显式稠密 UV 参数化带来比既有方法**更准确、更可控**的材质编辑；可完成可控材质替换与 decal 放置

---

## 局限性

- 依赖合成数据训练，真实域泛化（野外照片的材质分布）未充分验证
- 需要场景光照估计才能完成"照片级"替换，光照误差会传导
- 推理需大模型（潜空间扩散），非实时
- 高频细节区域 UV 精度有限

---

## 相关工作

- [[2026-12-20-PuzzleGS-Editable-Texture-Atlas-3DGS]]
- [[2026-12-20-ShaderAgent-Self-Evolving-Procedural-Material]]
- [[2026-12-20-Grounding-GS-Geometry-Stochastic-Solids-SA2026]]
- [[2026-12-16-Video-Numerical-Continuation-Differentiable-Inverse-Rendering]]

---

## 实现建议

- **实现难度**: 中高（需构建合成数据管线 + 改造扩散骨干）
- **预期性能**: 推理秒级（单图，扩散骨干 ~数秒）
- **适用场景**: 单图商品图的材质替换/贴花放置；无 3D 资产的快速可视化；AR 贴纸与 decal 定位；下游接 PBR 管线做材质估计
