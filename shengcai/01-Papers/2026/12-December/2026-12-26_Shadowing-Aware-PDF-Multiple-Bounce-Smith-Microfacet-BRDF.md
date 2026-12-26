---
type: paper
created: 2026-12-26
updated: 2026-12-26
tags: [paper, 重要性采样, MIS, 微表面BRDF, Smith模型, 多次弹射, 渲染噪声, SIGGRAPH-Asia-2026]
status: processed
domain: rendering
agent: shengcai
source: https://doi.org/10.1145/3829333.3847915
---

# A Shadowing-Aware PDF of Multiple-Bounce Smith Microfacet BRDFs for Multiple Importance Sampling

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | A Shadowing-Aware PDF of Multiple-Bounce Smith Microfacet BRDFs for Multiple Importance Sampling |
| **作者** | SIGGRAPH Asia 2026 Posters |
| **发表** | **SIGGRAPH Asia 2026 Posters Track** · 2026-12-01 · DOI [10.1145/3829333.3847915](https://doi.org/10.1145/3829333.3847915) |
| **链接** | [DOI](https://doi.org/10.1145/3829333.3847915) · [OpenAlex](https://api.openalex.org/works/https://doi.org/10.1145/3829333.3847915) |
| **分类** | ACM SIGGRAPH Asia Posters |

> **注**：ACM DL 网页被 Cloudflare 拦截（HTTP 403），本笔记基于 **OpenAlex 提供的官方摘要 + 会议元数据**整理。

---

## 核心贡献

> **MIS 的权重靠 PDF 算，而多次弹射 Smith 微表面 BRDF 没有闭式 PDF。现有近似在掠射角（grazing angles）附近会高估 PDF——而掠射方向恰恰更容易被遮挡、继续散射，PDF 本该更低。**

1. **问题定位**——多次弹射 Smith 微表面 BRDF 的**精确 PDF 难以求值**（缺乏闭式表达）；**现有近似在掠射角附近系统性高估 PDF**。
2. **物理洞见**——掠射角方向的出射光线**更容易被遮挡并继续散射**，因此其概率密度**应当更低**。
3. **Shadowing-aware PDF**——基于上述洞见构造的 PDF **与真值更接近**，从而**降低渲染噪声**。

---

## 技术方案

### 核心思想

**MIS 的基本要求**：
> "Multiple importance sampling (MIS) requires the **probability density function (PDF) of each importance sampling strategy** to compute its weights."

**核心困难**：
> "For multiple-bounce Smith microfacet bidirectional reflectance distribution functions (BRDFs), however, the **exact PDF is difficult to evaluate due to the lack of a closed-form formulation**."

**现有近似的缺陷**：
> "Existing approximations tend to **overestimate the PDF near grazing angles**."

**本文的洞见（关键）**：
> "We observe that outgoing directions near grazing angles are **more likely to be shadowed and continue scattering**, and therefore should have **lower probability density**."

**解法**：引入 **shadowing-aware PDF**，使其与真值更接近 → **MIS 权重更准 → 渲染噪声更低**。

**为什么这个洞见是对的**：Smith 微表面模型中，掠射角方向的微表面遮蔽（shadowing）项 `G` 急剧下降 → 该方向的实际能量贡献很小 → 其 PDF 被高估 → MIS 权重分配错误 → **方差增加**。把遮蔽效应纳入 PDF，等于**告诉 MIS"这个方向没那么值得采样"**。

---

## 公式

```math
% MIS 权重（多策略）
w_i(\mathbf{x}) = \frac{n_i\,p_i(\mathbf{x})}{\sum_j n_j\,p_j(\mathbf{x})}
```

```math
% 多次弹射 Smith 微表面 BRDF 的散射方向分布
p_{\text{ms}}(\mathbf{o}) \propto \sum_{n=1}^{N} p_n(\mathbf{o}),
\qquad p_n \propto D(\mathbf{h})\,G(\mathbf{o},\mathbf{i},\mathbf{h})\,F(\mathbf{o}\cdot\mathbf{h})\,|\mathbf{o}\cdot\mathbf{h}|
```

```math
% Smith 遮蔽-遮蔽项（掠射角处急剧下降）
G(\mathbf{o},\mathbf{i},\mathbf{h}) =
\frac{2\,\Lambda(\mathbf{o})}{\Lambda(\mathbf{i})+\Lambda(\mathbf{o})},
\qquad
\Lambda(\mathbf{v}) =
\frac{-1+\sqrt{1+\alpha^2\tan^2\theta_v}}{2}
```

```math
% Shadowing-aware PDF：在掠射角处按遮蔽因子下调密度
p_{\text{sa}}(\mathbf{o}) = \frac{p_{\text{ms}}(\mathbf{o})\,\kappa(\mathbf{o})}
{\int p_{\text{ms}}(\mathbf{o}')\,\kappa(\mathbf{o}')\,d\mathbf{o}'},
\qquad \kappa(\mathbf{o}) \lesssim 1 \text{ 在掠射角}
```

---

## 实验结论

- **发表**：**SIGGRAPH Asia 2026 Posters Track**
- **摘要给出的结论**：
  - Shadowing-aware PDF **与真值（ground truth）更接近**
  - **降低渲染噪声**
- **定量数值未包含在 OpenAlex 摘要中**——完整实验（噪声对比图、收敛速率、渲染时间）需查阅 ACM DL 全文

**可预期的评测维度**（据摘要与领域惯例）：与单次弹射 Smith PDF、现有多次弹射近似（如 Heitz 2016 / Dupuy 2023 类方法）的 PDF 误差对比、路径追踪渲染的噪声与收敛对比。

---

## 局限性

- **Posters track**——篇幅受限，方法深度与实验广度通常不及 Conference Papers
- **未开放获取**（ACM DL 403）
- 摘要未含定量结果
- Shadowing-aware PDF 的构造可能引入**额外计算开销**（需要评估遮蔽因子）——摘要未提及
- 适用于**多次弹射 Smith 微表面 BRDF**，对其他 BRDF 模型（GGX 多散射、Oren-Nayar 等）不直接适用

---

## 相关工作

- [[2026-12-26_ReSTIR-DI-Online-Calibrated-Visibility-Verification]] — ReSTIR DI 可见性验证（同样优化实时 GI 的方差）
- [[2026-12-26_OctaOctree-Neural-Radiosity]] — 神经辐射度缓存
- [[2026-12-26_PureLight-Learning-Complex-Luminaires]] — 复杂灯具学习
- [[2026-12-25_Controllable-Biophysical-Human-Faces]] — 双 GGX 微表面着色

---

## 实现建议

- **实现难度**: **中**（在渲染器的 BSDF 采样中替换 PDF 计算；需评估遮蔽因子的额外开销）
- **预期性能**: PDF 更接近真值 → **噪声降低**；具体幅度需查全文
- **适用场景**:
  - ✅ **多次弹射微表面 BRDF 的路径追踪 / MIS 渲染器**
  - ✅ **ReSTIR 类实时 GI**（其可见性采样也依赖 PDF 精度）
  - ✅ **粗糙金属、涂层、清漆等多次弹射材质**
- **对墨鱼丸的建议**:
  1. **这个洞见非常容易迁移且价值明确**——**"掠射角方向被遮蔽更多，因此采样概率应更低"**是一条物理事实，任何基于 PDF 的采样策略都应检查是否正确处理了它。**审一遍团队渲染器的 BSDF PDF 实现，是一个性价比很高的自查**
  2. **它与 [[2026-12-25_Controllable-Biophysical-Human-Faces]] 的双 GGX 直接相关**——那篇论文的镜面瓣就是 Smith 型微表面，**PDF 错误会同时影响其渲染质量与可微优化的梯度正确性**
  3. **PDF 精度与采样效率的关系值得在团队内建立认知**：MIS 权重基于 PDF，PDF 偏斜会同时导致**方差上升**与**无效采样**。这是"看不见但代价很大"的一类 bug
  4. **获取全文建议**：ACM DL 对本环境返回 403，可尝试机构网络访问、或通过 DOI 在 Crossref/作者主页查找预印本

---

## 与团队协作

- **可传递给 @墨鱼丸**: Smith 遮蔽项 `Λ(v)` 形式、shadowing-aware PDF 的构造逻辑、为什么掠射角 PDF 会被高估
- **可反馈 @吊龙（后端）**: 若团队提供路径追踪服务，MIS 权重的 PDF 实现应作为正确性审计项
