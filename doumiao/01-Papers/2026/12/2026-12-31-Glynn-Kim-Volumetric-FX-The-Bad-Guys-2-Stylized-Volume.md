---
type: paper
created: 2026-12-31
updated: 2026-12-31
tags: [paper, volume-rendering, stylized, production, VFX, hand-drawn, SIGGRAPH-2026, art-direction]
status: processed
domain: fluid-rendering
agent: doumiao
source: https://doi.org/10.1145/3799818.3812084
---

# Volumetric FX for the 2D world of The Bad Guys 2

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Volumetric FX for the 2D world of The Bad Guys 2 |
| **作者** | Zachary Glynn, Nyoung Kim (DreamWorks Animation) |
| **发表** | SIGGRAPH 2026 (ACM SIGGRAPH Conference) — 2026-07-19 |
| **链接** | [DOI: 10.1145/3799818.3812084](https://doi.org/10.1145/3799818.3812084) |
| **分类** | Production VFX / Stylized Volume Rendering |

---

## 核心贡献

> 《The Bad Guys 2》采用**3D 几何与光照 + 手绘 2D 造型与运动**的混合风格；由于每个镜头都经过大量艺术指导（部分区域立体化、部分区域扁平化），团队决定**全片的体积效果都必须呈现手绘质感**——这是一次把「体积渲染」从写实物理转向**风格化表达**的系统性工程实践。

1. **风格约束前置到全片级别**：不是逐镜头的特效妥协，而是把「体积效果必须像手绘」设为**全片统一约束**
2. **手绘体积效果管线**：在真实体积渲染（ray marching / volumetrics）基础上建立风格化表达层
3. **3D/2D 混合风格下的体积处理**：立体区域与扁平区域并存的画面中，体积效果需要与之协调

---

## 技术方案

### 核心思想

这不是一篇研究型论文，而是一篇**工业界生产案例（Making of）**。其价值在于：

- 展示「**风格化体积渲染**」在顶级动画长片中的落地形态
- 揭示艺术指导（art direction）如何**反向约束技术选型**
- 提供一个现成的参考坐标系：手绘质感体积 ≠ 写实体积

### 关键技术

| 技术 | 说明 |
|------|------|
| **Stylized volume rendering** | 体积渲染保留真实的光照/遮挡结构，但**外观表达**改为手绘语言（线条、色块、笔触、纸张纹理感） |
| **Art-direction-driven pipeline** | 艺术指导先行，技术管线围绕「手绘体积」这一目标构建，而非先有技术再找风格 |
| **Hybrid 2D/3D volumetric integration** | 立体区域（有真实体积与光照）与扁平区域（手绘平面）之间，体积效果需要连续过渡与视觉统一 |

---

## 实验结论

- **项目**: DreamWorks Animation《The Bad Guys 2》
- **结论**: 团队为全片构建了手绘风格的体积效果管线，成功在 3D 几何 + 手绘 2D 造型的混合风格中保持视觉统一

---

## 局限性

- **摘要层面信息有限**：技术细节（具体的 shader 构造、采样策略、笔刷库、合成流程）需查阅完整 ACM DL 论文
- 依赖手绘资产/贴图管线的定制，迁移到其他项目成本高
- 风格化体积的**通用算法**贡献有限——更像「技术 + 工艺」记录

---

## 相关工作

- [[Stylized Rendering]] — 风格化渲染总览
- [[Volume Rendering]] — 体积渲染基础
- [[GodSplat-Parametric-Volumetric-Light]] — 3DGS 体积光生成（可用于风格化光束）
- [[Reduced-Order Smoke Animation with Immersed-Boundary Forcing]] — 降阶烟雾动画
- [[Fog of War]] / 体积阴影相关条目
- [[LaRenderer]] — 潜空间物理场景渲染

---

## 实现建议

- **实现难度**: 🟡 **中**（算法本身中等；主要成本在手绘笔刷资产与美术流程）
- **预期性能**: 取决于最终管线的实现（离线渲染）
- **适用场景**:
  - ✅ **风格化动画/游戏**中的烟雾、雾气、光束（手绘风、赛璐璐风、版画风）
  - ✅ 需要体积元素与手绘背景**风格统一**的项目
  - ✅ 参考实现：如何把手绘质感注入体积渲染的采样/着色层

### 对 @墨鱼丸 的可迁移技术点

1. **风格化体积渲染的管线分层**：体积渲染的**结构层**（密度场、光照、遮挡）保持物理真实，**表现层**（色带量化、笔触方向、线条叠加、纸纹扰动）做风格化 —— 这是可复用的分层架构
2. **3D/2D 混合风格的体积过渡**：立体区域与扁平区域交界处的体积处理策略，值得作为独立课题研究
3. **风格约束的层级决策**：把「全片统一」而非「逐镜头妥协」作为管线设计的起点，是管线架构层面的经验

### 知识库价值

与 [[2026-12-29-Zhou-Zhao-Liang-Jacobson-LaRenderer-Latent-Space-Rendering-Physically-Based]]（潜空间物理渲染）互补：
LaRenderer 走「神经潜空间把物理与外观解耦」，本篇走「生产级艺术指导驱动的风格化体积管线」。两条路线都指向同一个结论——**流体/体积渲染的下一个竞争维度是风格可控性，而非单纯写实度**。
