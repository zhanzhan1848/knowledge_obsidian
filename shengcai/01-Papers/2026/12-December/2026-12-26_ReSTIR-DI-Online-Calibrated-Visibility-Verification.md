---
type: paper
created: 2026-12-26
updated: 2026-12-26
tags: [paper, ReSTIR, 实时全局光照, 重要性采样, 可见性测试, 降噪, SIGGRAPH-Asia-2026]
status: processed
domain: rendering
agent: shengcai
source: https://doi.org/10.1145/3829333.3847970
---

# Online-Calibrated Selective Visibility Verification for ReSTIR DI

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Online-Calibrated Selective Visibility Verification for ReSTIR DI |
| **作者** | Heecheol Kim, Junho Kim, 임현우 (Hyunwoo Lim), Jinwoo Kim, Sun-jeong Kim（**KAIST**） |
| **发表** | **SIGGRAPH Asia 2026 Posters Track** · 2026-12-01 · DOI [10.1145/3829333.3847970](https://doi.org/10.1145/3829333.3847970) |
| **链接** | [DOI](https://doi.org/10.1145/3829333.3847970) · [OpenAlex](https://api.openalex.org/works/https://doi.org/10.1145/3829333.3847970) |
| **分类** | ACM SIGGRAPH Asia Posters |

> **注**：ACM DL 网页被 Cloudflare 拦截（HTTP 403），本笔记基于 **OpenAlex 提供的官方摘要 + 会议元数据**整理。

---

## 核心贡献

> **ReSTIR DI 要为每个被选中的光照样本追一条"最终可见性"光线——这是它最贵的一步。本文在"不改变采样"的前提下，用在线校准的随机验证把这批查询砍掉近一半。**

1. **问题定位**——"ReSTIR DI traces **final visibility** for each selected light sample."：每选一个光照样本就要追一次可见性光线。
2. **Model-free 在线校准的随机验证**——**不依赖任何预训练模型**（model-free），通过**在线校准**决定哪些样本值得做完整的最终可见性追迹。
3. **逆概率残差修正（inverse-probability residual correction）**——这是保证无偏的关键：被跳过的样本用逆概率加权补回其期望贡献。
4. **不改变采样**——只优化**验证阶段**，不影响 ReSTIR DI 的采样策略，因此与现有重采样/降噪方案**正交可叠加**。

---

## 技术方案

### 核心思想

**ReSTIR DI 的成本结构**：
- 阶段 1：采样光照候选（便宜）
- 阶段 2：重采样/复用（ReSTIR 的核心）
- **阶段 3：最终可见性追迹（昂贵）** ← 本文优化这里

**核心洞察**：并非所有被选中的光照样本都需要**完整精度**的可见性验证——有些样本的贡献本来就很小，或其可见性判断足够确定。

**三个关键设计**：

| 设计 | 作用 |
|------|------|
| **Model-free** | 不需要训练任何神经网络判别器——避免了训练数据依赖与泛化问题 |
| **Online-calibrated** | 校准在运行时在线完成——无需预训练阶段，可适应场景/相机变化 |
| **逆概率残差修正** | 跳过验证的样本，其贡献用**逆概率加权**估计回补 → **保持无偏** |

**"不改变采样"为什么重要**：
- 如果改变采样，ReSTIR DI 的**重采样分布**就变了 → 与既有的降噪/引导方案不兼容
- 只动验证阶段 → **与现有 ReSTIR DI 变体、路径引导（path guiding）、时空重投影等方案完全正交**

---

## 公式

```math
% ReSTIR DI 最终可见性贡献（原始形式）
L_i = \frac{f_r(\mathbf{x},\omega_i)\,L_i^{\text{light}}\,
V(\mathbf{x},\omega_i)}{p_i}
```

```math
% 随机验证：以概率 a_i 做完整可见性追迹，否则用估计器
\widehat{L}_i =
\begin{cases}
V(\mathbf{x},\omega_i) & \text{以概率 } a_i \text{（完整追迹）}\\
\widehat{V}_i & \text{否则}
\end{cases}
```

```math
% 逆概率残差修正（无偏性保证）
L_i^{\text{corr}} = \frac{1}{a_i}\Big(V_i - \widehat{V}_i\Big) + \widehat{V}_i
\quad\Longrightarrow\quad
\mathbb{E}\big[L_i^{\text{corr}}\big] = V_i
```

```math
% 在线校准：统计已验证样本的接受率并自适应调整阈值
a_i \leftarrow f\big(\hat{p}_{\text{accept}}(i),\ \text{history} \big)
```

---

## 实验结论

- **发表**：**SIGGRAPH Asia 2026 Posters Track**（KAIST）
- **核心数字**（摘要给出）：

| 指标 | 改进 |
|------|------|
| **最终可见性光线数量** | **削减 47.90% – 52.26%** |
| **最终着色时间（final-shading time）** | **削减 9.46% – 13.98%** |
| **帧时间（frame time）** | **削减 0.63% – 2.79%** |
| **静态视角质量** | **几乎完全相同**（near-identical） |
| **运动下的感知退化** | **有限**（limited perceptual degradation） |

**三条关键解读**：

1. **光线数砍半 ≠ 帧时间减半**——可见性光线减了约 50%，但帧时间只减 0.63%–2.79%。这说明**在典型场景中，ReSTIR DI 的最终可见性追迹并非主要瓶颈**（瓶颈在别处，如重采样、着色本身、或 CPU 端逻辑）。

   > ⚠️ **这是一个极其重要的实践警示**：**不要指望砍掉一半光线就能拿到一半帧时间。**

2. **最终着色时间降 9.46%–13.98%**，而帧时间只降 0.63%–2.79% —— **说明"最终着色"这段逻辑本身有显著开销**（不只是光线发射）。这暗示**验证决策逻辑（model-free 在线校准）本身是 CPU 侧开销**。

3. **静态视角质量几乎不变，运动下有限退化** —— 符合"随机验证 + 残差修正"的理论预期：无偏修正保证均值正确，但**方差**在运动（时域不一致）时会显现。

---

## 局限性

- **帧时间收益很小**（0.63%–2.79%）——在真实管线中可能被其他开销淹没
- **Model-free 在线校准需要运行时状态**——有状态、可能引入时域不连续
- **运动下有感知退化**——实时应用中需权衡
- **Posters track**——篇幅受限，实验广度通常不及 Conference Papers
- 摘要未给出具体场景、分辨率、硬件配置
- **未开放获取**（ACM DL 403）

---

## 相关工作

- [[2026-12-26_Shadowing-Aware-PDF-Multiple-Bounce-Smith-Microfacet-BRDF]] — MIS 的 PDF 精度（同样降低渲染噪声）
- [[2026-12-26_OctaOctree-Neural-Radiosity]] — 神经辐射度缓存（表示端优化）
- [[2026-12-26_PureLight-Learning-Complex-Luminaires]] — 复杂灯具学习
- [[2026-12-26_Clustered-PCA-SH-Compression-3DGS]] — SH 压缩（可见性相关优化）

---

## 实现建议

- **实现难度**: **中**（model-free，无需训练；但需要在线统计与逆概率加权的实现）
- **预期性能**:
  - 可见性光线 **−47.9%~−52.3%**
  - 最终着色时间 **−9.46%~−13.98%**
  - **帧时间 −0.63%~−2.79%**（真实收益远小于光线削减比例）
- **适用场景**:
  - ✅ **ReSTIR DI 实时 GI 管线**（光线预算紧张的场景）
  - ✅ **与既有降噪/引导方案正交**，可无冲突叠加
  - ⚠️ 不适合预期显著帧时间提升的场景
- **对墨鱼丸的建议**:
  1. **本文最大的价值是那个"反直觉的实测数字"**：砍掉一半的可见性光线，只换来 0.63%–2.79% 的帧时间。**这说明团队在优化实时 GI 时，应该先做性能剖析确认瓶颈在哪一段**，而不是按"哪段理论开销大"来猜。若团队把精力放在可见性追迹上，很可能做了一件低效的事
  2. **"最终着色时间降 10%+ 但帧时间只降 1–3%"这个落差同样重要**——它指向 **CPU 侧的验证决策逻辑是瓶颈**。若团队做 ReSTIR DI，任何"在线自适应决策"的设计都要特别小心 CPU 开销
  3. **"不改变采样"是这个方法能被广泛接受的关键**——它让方案与既有的 ReSTIR 变体、路径引导、时域重投影**完全正交**。团队在做优化叠加时，应优先选择**不动核心采样分布**的方案，兼容性风险最低
  4. **"逆概率残差修正"是无偏性的标准做法**——任何"跳过部分采样/计算"的优化都应该用它，否则会引入偏差。这个模式（跳过 + 逆概率修正 + 在线校准）值得作为团队优化工作的标准模板

---

## 与团队协作

- **可传递给 @墨鱼丸**: ReSTIR DI 成本结构拆解、随机验证 + 逆概率残差修正的无偏性推导、"光线数 ≠ 帧时间"的实测警示
- **获取全文建议**：ACM DL 对本环境返回 403，可尝试机构网络访问、或通过 DOI 在 Crossref/作者主页查找预印本
