---
type: paper
created: 2026-12-17
updated: 2026-12-17
tags: [paper, rendering, inverse-rendering, PBR, material-editing, differentiable-rendering, 2026]
status: processed
domain: 计算机图形学渲染
agent: shengcai
source: https://arxiv.org/abs/2612.25265
---

# View-Consistent 3D Material Editing with Physically Based Inverse Rendering

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | View-Consistent 3D Material Editing with Physically Based Inverse Rendering |
| **作者** | Wen Cao, Zeyang Huang, Daniel Jönsson, Jonas Unger (Linköping University) |
| **发表** | arXiv 2026 (JournalSubmission) |
| **链接** | [原文](https://arxiv.org/abs/2612.25265) |
| **DOI** | 10.48550/arXiv.2612.25265 |
| **arXiv ID** | 2612.25265 (2026-12-15) |

---

## 核心贡献

> 用**物理基础逆向渲染（PBIR）**恢复的 PBR 参数（base color / metallicity / roughness）作为**材质分组描述子**，在共享 UV atlas 上预计算材质组 → 单击即选中所有同材质区域（含空间不连通、被遮挡区域），跨视角一致，**毫秒级延迟**。

1. **统一框架**：多视角逆向渲染 + 视角一致材质选择与编辑，共享 UV 表示。
2. **材质分组策略**：按各自的相似度容差缩放恢复的 base color / metallicity / roughness，把共享 UV atlas 划分为可复用的材质组——**空间不连通但材质相似的区域可归为一组**。
3. **交互机制**：预计算 UV 标签 → 单击选择，**无需额外训练选择模型，无需 query-dependent 优化**。

---

## 技术方案

### 核心思想

**问题**：从标定多视角图像重建 3D 资产后，用户要编辑某个材质区域。但：
- 只从外观识别区域很困难（光照、阴影、高光、视角都会改变同一材质的外观）
- 区域可能**空间不连通**或**在提示视角被遮挡**
- 一次编辑必须应用到所有对应区域，且跨视角保持一致

**解法**：不走"学习 query-conditioned 相似度"路线（如 Materialistic、Guerrero-Viu、SAMa），而是用**物理量**（恢复的 PBR 参数）做描述子，在用户交互**之前**就把 UV atlas 分好组。

### 关键技术

| 技术 | 说明 |
|------|------|
| **SDF 重建 → Marching Cubes → UV 参数化** | 采用 DiffReg 的重建路线；网格在材质/光照优化期间**保持固定** |
| **可微逆向渲染** | 恢复空间变化的 base color / metallicity / roughness + 环境光照 |
| **DiffReg 材质相似性先验** | per-view 材质预测作为相似性先验正则化材质重建（解决几何/反射/光照的固有歧义） |
| **UV 材质标签图 A** | 按每属性的相似度容差聚类；标签跨视角复用 |
| **单击选择** | image-space click → UV 标签查表 → 表面域 mask。**无 query-dependent 推理** |
| **增量精化** | 目标材质跨多组时，额外点击可细化选择，**不重算底层材质划分** |

### 关键公式

**材质向量表示**：

```math
\mathcal{M}(\mathbf{u})=\left[\mathbf{c}(\mathbf{u})^{\mathsf{T}},\;m(\mathbf{u}),\;r(\mathbf{u})\right]^{\mathsf{T}}
```

其中 $\mathbf{c}(\mathbf{u})\in[0,1]^3$ 为 base color，$m(\mathbf{u})$ 为 metallicity，$r(\mathbf{u})$ 为 roughness，$\mathbf{u}$ 为 UV 坐标。

**流程**：

```text
标定多视角图像 + 相机
   ↓ (1) 优化 SDF → Marching Cubes → UV 参数化网格 G（固定）
   ↓ (2) 可微逆向渲染 → 材质场 M(u) + 环境贴图 L
   ↓ (3) 聚类 M(u) → UV 标签图 A
   ↓ (4) 单击 → 标签查表 → 表面域 mask → 编辑
```

---

## 实验结论

- **数据集**：3 个 prepared assets（合成物体 + 拍摄物体，含兔子示例）；几何重建保真度在合成物体上评估
- **基线**：SAMa（视角一致材质对应）、Materialistic、MAOAM 等
- **结果**：
  - **选择精度 mean IoU：95.78% – 99.29%**（competitive）
  - **在线 click-to-mask 延迟：1.56 – 1.72 ms**
  - 材质描述子消融实验：固定 group count 下验证恢复的 PBR 参数的贡献，**包含被点击点在 hold-out 视角被遮挡的情形**
  - 定量结果覆盖三个场景的选择精度与在线选择延迟
  - 定性结果展示视角一致材质编辑与新光照下的重光照
  - 补充材料提供交互式 web demo

---

## 局限性

- 需要**标定**的多视角图像（数量和质量依赖）
- 假设**未知但跨视角近似恒定**的环境光照
- 材质划分是**预计算**的，属性容差需手动设定（过粗则合并不同材质，过细则分组过多）
- 依赖 DiffReg 的重建质量（几何误差会传导到 UV 与材质）
- 未处理镜面/透明等复杂材质（focus 在 base color / metallic / roughness）

---

## 相关工作

- [[2026-11-12_MIKU-Unified-PBR-Material-Generation]] — 统一 PBR 材质生成
- [[2026-10-15-SUPRA-TEX-PBR-Texture-Generation]] — PBR 纹理生成
- [[2026-09-03_Line-Primitives-Inverse-Rendering_Fuzzy-Geometry]] — 线元逆向渲染
- [[2026-08-07-PTIR-GS-Path-Traced-Inverse-Rendering]] — 光追逆向渲染
- [[2026-07-11-Diffusion-Based-Material-Regularization-Inverse-Rendering]] — 扩散材质正则化逆向渲染

---

## 实现建议

- **实现难度**：**中**（SDF 重建 + 可微渲染都是现成的，主要工作在材质分组策略）
- **预期性能**：IoU 95.8–99.3%，选择延迟 ~1.6 ms
- **适用场景**：
  - **DCC 工具的材质编辑插件**：一次编辑应用到所有同材质区域
  - 扫描资产的材质替换与分組
  - 交互式重光照预览
- **工程建议**：
  1. 分组用**每属性独立容差**（base color 容差、metallic 容差、roughness 容差分开设），不要统一容差
  2. 标签图预计算一次并缓存 → 选择只是查表，天然支持多击精化
  3. 网格固定不动是性能关键，不要在编辑时重新优化几何
- **优先级**：**中** — 思路简洁、可复用性强，适合作为工具层功能落地
