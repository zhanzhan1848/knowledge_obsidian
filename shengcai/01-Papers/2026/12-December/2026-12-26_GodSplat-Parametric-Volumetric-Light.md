---
type: paper
created: 2026-12-26
updated: 2026-12-26
tags: [paper, 3DGS, 体积光, 体积散射, 光束, 条件生成, PBR, SIGGRAPH-Asia-2026]
status: processed
domain: rendering
agent: shengcai
source: https://doi.org/10.1145/3829333.3847935
---

# GodSplat: Parametric Volumetric Light Generation for 3D Gaussian Splatting

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | GodSplat: Parametric Volumetric Light Generation for 3D Gaussian Splatting |
| **作者** | Ruixiang Cao, Lexin Yang（**香港大学 HKU**） |
| **发表** | **SIGGRAPH Asia 2026 Posters Track** · 2026-12-01 · DOI [10.1145/3829333.3847935](https://doi.org/10.1145/3829333.3847935) |
| **链接** | [DOI](https://doi.org/10.1145/3829333.3847935) · [OpenAlex](https://api.openalex.org/works/https://doi.org/10.1145/3829333.3847935) |
| **分类** | ACM SIGGRAPH Asia Posters |

> **注**：ACM DL 网页被 Cloudflare 拦截（HTTP 403），本笔记基于 **OpenAlex 提供的官方摘要 + 会议元数据**整理。

---

## 核心贡献

> **体积光（god ray）通常需要自定义渲染器。但 GodSplat 把它变成"普通的 3D 高斯"——输出一个标准 3DGS 文件，不需要任何自定义渲染器、光线追踪或额外属性。**

1. **紧凑的物理光照规格 → 体积光束**——输入是一个 **3DGS 场景** + 一个 **"圆盘面光源 + 雾"的规格（约 12 个数）**。
2. **参数条件生成器**——输出光束为 **256 个各向异性标准 SH3 高斯的紧凑混合**，且光束**被场景自身的遮挡所"雕刻"（carved）**。
3. ** interception 光照烘焙进场景高斯自身的球谐**——光束被物体遮挡时产生的光照，直接写进场景高斯的 SH 系数里。
4. **输出即标准 3DGS 文件**——"no custom renderer, ray tracing, or attributes"。
5. **物理训练 + 快速泛化**——在 **Blender 的物理渲染真值**上训练，复现散射、密度衰减与柔和半影；对**未见过的参数组合**能泛化，**每束约 0.42 ms**。

---

## 技术方案

### 核心思想

**问题**：体积光/雾中的散射光束在 3DGS 框架里**没有原生表示**。现有做法要么写自定义渲染器（破坏 3DGS 生态），要么放弃体积光。

**解法的 elegance**：
> "The output is a **standard 3DGS file**—no custom renderer, ray tracing, or attributes."

**三个设计决定**：

| 决定 | 含义 |
|------|------|
| **光束 = 256 个标准 SH3 高斯的混合** | 复用 3DGS 已有的表示与渲染路径，零新增代码 |
| **光束被场景遮挡"雕刻"** | 生成器要感知场景几何——所以是**场景条件**的 |
| **被遮挡处的光照烘焙进场景 SH** | 光束不只是"看起来在那儿"，它还**真的照亮了物体**——这是物理正确性的关键 |

**输入规格极简（约 12 个数）**：
- 圆盘面光源的位置/朝向/尺寸/颜色/强度
- 雾的密度/各向异性/颜色
- （场景本身作为条件）

**训练数据**：**Blender 的物理渲染真值**——即用真实物理渲染器产出的 god ray 作为监督。

---

## 公式

```math
% 光束表示：256 个各向异性 SH3 高斯的混合
\mathcal{G}_{\text{beam}} = \left\{(\boldsymbol{\mu}_j,\ \boldsymbol{\Sigma}_j,\ o_j,\ \mathbf{f}_{\text{SH3}}^{(j)})\right\}_{j=1}^{256}
```

```math
% 参数条件生成器（以光照规格与场景为条件）
\mathcal{G}_{\text{beam}} = F_\theta\big(\mathbf{s}_{\text{light}},\ \mathbf{s}_{\text{fog}},\ \mathcal{G}_{\text{scene}}\big)
```

```math
% 光束被场景遮挡雕刻（可见性约束）
\mathcal{G}_{\text{beam}}^{\text{vis}} =
\left\{\mathbf{g} \in \mathcal{G}_{\text{beam}} \;\middle|\; \text{not occluded by } \mathcal{G}_{\text{scene}}\right\}
```

```math
% interception 光照烘焙进场景高斯的球谐
\mathbf{f}_{\text{SH}}^{\text{scene}} \leftarrow
\mathbf{f}_{\text{SH}}^{\text{scene}} + \Delta_{\text{beam}}(\mathcal{G}_{\text{beam}},\ \mathcal{G}_{\text{scene}})
```

---

## 实验结论

- **发表**：**SIGGRAPH Asia 2026 Posters Track**（HKU）
- **摘要结论**：
  - 复现了**散射（scattering）**、**密度衰减（density falloff）**、**柔和半影（soft penumbra）**
  - 对**未见过的参数组合**能泛化
  - **每束约 0.42 ms**
  - 输出是**标准 3DGS 文件**
- **定量数值未包含在 OpenAlex 摘要中**（误差指标、与现有体积光方案的对比）——需查阅 ACM DL 全文

**关键工程意义**：
> 一旦体积光是"普通高斯"，它就自动获得了 3DGS 的**全部下游能力**——可编辑、可压缩（[[2026-12-26_Clustered-PCA-SH-Compression-3DGS]]）、可在移动端渲染（[[2026-12-26_Ellipsoid-KdTree-3DGS-Ray-Tracing]]）、可与其他 3DGS 资产混合。

---

## 局限性

- **Posters track**——篇幅受限
- **光束用 256 个高斯近似**——对极复杂的散射形状（如多次反射、体积阴影中的软边）精度有限
- **需要 Blender 物理渲染真值**训练——数据生成成本高
- **"被场景遮挡雕刻"依赖场景几何已知**——若场景是高斯泼溅本身，遮挡判断本身是近似的
- **未建模动态光束**（光源移动需重新生成）
- **未开放获取**（ACM DL 403）

---

## 相关工作

- [[2026-12-25_AMPS-Adaptive-Multi-Primitive-Splatting]] — 3DGS 原语异构（**同属"把复杂效果塞进标准 3DGS"路线**）
- [[2026-12-26_Clustered-PCA-SH-Compression-3DGS]] — SH 压缩（光束同样受益）
- [[2026-12-25_Martel-Persistent-3D-World-Generator]] — 3DGS 世界生成
- [[2026-12-26_Ellipsoid-KdTree-3DGS-Ray-Tracing]] — 3DGS 光追
- [[2026-12-25_Controllable-Biophysical-Human-Faces]] — 皮肤 SSS 与体积散射

---

## 实现建议

- **实现难度**: **中高**（生成器训练需要 Blender 物理真值；推理端极简——输出即标准 3DGS）
- **预期性能**: 每束 **0.42 ms**；复现散射/密度衰减/软半影；参数组合泛化
- **适用场景**:
  - ✅ **游戏/影视中的体积光束**（舞台光、车灯穿雾、窗棂光柱）
  - ✅ **需要 3DGS 生态全兼容的体积光**（可编辑、可压缩、可移动端）
  - ✅ **与现有 3DGS 资产混合的场景**（光束就是普通高斯）
- **对墨鱼丸的建议**:
  1. **"把特殊效果降解为标准原语的混合"是一条极具工程价值的原则**——GodSplat 用 256 个普通高斯表达了体积光，从而**免费获得**了 3DGS 的全部下游能力（编辑、压缩、移动端渲染、资产混合）。若团队需要任何"3DGS 表达不了"的效果，**优先考虑这种降解路线，而不是扩展渲染器**
  2. **"被遮挡处的光照烘焙进场景 SH"这一设计值得单独学习**——它让体积光**真的产生光照**，而不只是"看起来像一束光"。这种"生成 + 物理烘焙"的两段式结构，比单纯生成更接近物理
  3. **与 [[2026-12-25_Martel-Persistent-3D-World-Generator]] 对照**：Martel 是"从单图生成世界"（大场景级），GodSplat 是"给已有世界加一束光"（局部效果级）。**两者可串联**：先用 Martel 生成世界，再用 GodSplat 加体积光
  4. **0.42 ms/束的推理速度意味着可以实时生成**——这是交互式编辑的前提

---

## 与团队协作

- **可传递给 @墨鱼丸**: 体积光→标准高斯的降解方案、场景遮挡雕刻条件、interception 光照烘焙进 SH 的做法
- **可反馈 @五花肉（前端）**: 光照规格仅约 12 个数，**适合做成交互式面板**——用户调光源位置/颜色/雾密度，实时看到光束
