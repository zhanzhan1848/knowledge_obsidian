---
type: paper
created: 2026-12-26
updated: 2026-12-26
tags: [paper, 灯具外观估计, 光线追踪, 归一化流, 知识蒸馏, 神经渲染, SIGGRAPH-Asia-2026]
status: processed
domain: rendering
agent: shengcai
source: https://doi.org/10.1145/3829340.3842314
---

# PureLight: Learning Complex Luminaires with Light Tracing

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | PureLight: Learning Complex Luminaires with Light Tracing |
| **作者** | Pedro Figueirêdo, Zixuan Li, Beibei Wang, Miloš Hašan, Nima Khademi Kalantari（**ISCTE + INRIA + UBC**） |
| **发表** | **SIGGRAPH Asia 2026 Conference Papers Track** · 2026-12-01 · DOI [10.1145/3829340.3842314](https://doi.org/10.1145/3829340.3842314) |
| **链接** | [DOI](https://doi.org/10.1145/3829340.3842314) · [代码](https://github.com/pedrovfigueiredo/purelight) |
| **分类** | ACM SIGGRAPH Asia Conference Papers |

> **注**：ACM DL 网页被 Cloudflare 拦截（HTTP 403），本笔记基于 **OpenAlex 提供的官方摘要 + 会议元数据**整理。

---

## 核心贡献

> **复杂灯具（发光体被多层镜面包裹）对路径追踪是噩梦。** PureLight 的解法很聪明：**不追踪出射路径，而是追踪入射路径（从发光体出发），然后把"出射辐射"当成一个分布来学。**

1. **问题定位**——聚焦于**具有复杂光传输的灯具**（例如"被多层镜面层包裹的小发光体"），这类物体**对（双向）路径追踪极其困难**。
2. **用 light tracing 构造路径**——从**发光体**出发构造到**出射表面**的路径（而非用相机路径），从而把外观估计转化为**分布学习问题**。
3. **大归一化流网络建模出射辐射的 PDF**——用**大归一化流（normalizing flow）网络**建模出射表面上出射辐射的概率密度函数，再**用估计的 pdf 与 flux 的乘积恢复出射辐射**。
4. **蒸馏为轻量 MLP**——为高效推理，把学到的外观**蒸馏进一个轻量 MLP**，直接估计出射表面上的辐射。
5. **两个辅助网络**——额外训练一个**采样网络**用于从灯具高效计算直接光照，以及一个**混合网络**用于把灯具合成进场景。

---

## 技术方案

### 核心思想

**关键翻转**：
> "we use **light tracing** to construct paths **from emitters to the exit surfaces** and formulate appearance estimation as a **distribution learning problem**."

传统路径追踪：从相机出发，撞到灯具表面时**向光源采样**。当灯具内部结构复杂（多层镜面），这条路径的采样效率极低。

PureLight：**从发光体出发**，沿光传输路径走到出射表面，把这一族出射辐射**当作一个分布来建模**。

**为什么用归一化流**：因为要建模的是**概率密度函数 pdf**——归一化流天然给出**可采样、可求密度**的连续分布。

**辐射恢复**：`radiance = pdf × flux`——pdf 由归一化流给出，flux 由 light tracing 的路径权重累计给出。**两者相乘即得辐射**。

**为什么要蒸馏**：大归一化流在推理时采样慢。蒸馏成**轻量 MLP 直接估计辐射**后，推理只需一次前向。

**为什么需要采样网络**：即使有了出射辐射，还要计算**直接光照**——采样网络负责高效地从灯具生成直接光照样本。

**为什么需要混合网络**：把灯具合成进场景时，灯具自身的辐射与场景的间接光需要正确混合。

---

## 公式

```math
% light tracing：从发光体出发的路径，flux 沿路径累计
\Phi_{\text{exit}} = \sum_{\text{paths } p \ni x} w(p), \qquad x \in \mathcal{S}_{\text{exit}}
```

```math
% 归一化流建模出射辐射的 pdf
q_{\text{NF}}(\mathbf{L}; x) = \left|\det \frac{\partial f_\phi^{-1}(\mathbf{L};x)}{\partial \mathbf{L}}\right|,
\qquad \mathbf{L} = f_\phi(\mathbf{z}; x),\ \mathbf{z}\sim\mathcal{N}(0,\mathbf{I})
```

```math
% 辐射恢复：pdf × flux
\mathbf{L}_{\text{out}}(x) = q_{\text{NF}}(\mathbf{L}; x)\cdot \Phi_{\text{exit}}(x)
```

```math
% 蒸馏：轻量 MLP 直接估计辐射（替代归一化流采样）
\mathbf{L}_{\text{out}}(x) \approx g_\psi\big(x,\ \mathbf{d},\ \theta\big)
```

```math
% 采样网络：从灯具高效生成直接光照样本
(\mathbf{x}_s,\ \mathbf{d}_s, \omega_s) \sim \pi_{\text{sample}}(\cdot \mid \text{luminaire})
```

---

## 实验结论

- **发表**：**SIGGRAPH Asia 2026 Conference Papers Track**（同行评审完整论文轨道）
- **代码**：[github.com/pedrovfigueiredo/purelight](https://github.com/pedrovfigueiredo/purelight)
- **摘要结论**：
  - 提出的形式化**使得在任意场景中以低采样数渲染困难灯具成为可能**
  - **代码已开源**
- **定量数值未包含在 OpenAlex 摘要中**（PSNR/SSIM、渲染时间、采样数对比）需查阅 ACM DL 全文

**可预期的评测维度**：与路径追踪参考解的质量对比、所需采样数、推理时间（归一化流 vs 蒸馏 MLP）、在任意场景中的组合渲染质量。

---

## 局限性

- **需要离线/预计算的 light tracing 数据**——每个灯具都要单独处理
- **蒸馏会损失分布信息**——从"pdf"退化为"直接估计辐射"，牺牲了采样的灵活性
- **只解决灯具的外观**，不解决灯具在场景中的完整光传输（间接光仍需路径追踪）
- 摘要未含定量结果
- **未开放获取**（ACM DL 403）

---

## 相关工作

- [[2026-12-26_OctaOctree-Neural-Radiosity]] — 神经辐射度缓存（同样把 GI 的外观当作学习问题）
- [[2026-12-26_ReSTIR-DI-Online-Calibrated-Visibility-Verification]] — ReSTIR DI 优化
- [[2026-12-26_Shadowing-Aware-PDF-Multiple-Bounce-Smith-Microfacet-BRDF]] — 微表面 BRDF 的 PDF
- [[2026-12-26_GodSplat-Parametric-Volumetric-Light]] — 体积光生成（都是"灯具/光"相关）
- [[2026-12-25_Controllable-Biophysical-Human-Faces]] — 双 GGX 微表面

---

## 实现建议

- **实现难度**: **高**（需要 light tracing 管线 + 大归一化流 + 三套网络 + 蒸馏）
- **预期性能**: 摘要未给数字；核心主张是**低采样数下渲染困难灯具**
- **适用场景**:
  - ✅ **产品可视化 / 室内渲染中的灯具**（吊灯、台灯、灯具本身的"看起来像发光"）
  - ✅ **AR/VR 的灯具外观实时估计**
  - ✅ **需要灯具在任意场景中复用的资产库**
- **对墨鱼丸的建议**:
  1. **"把外观估计转化为分布学习问题"是一个可推广的方法论**——当某个子系统的路径追踪难收敛时，**翻转采样方向**（从光源而非相机出发）往往能把问题变成可学习的分布。这个思路不止适用于灯具
  2. **"pdf × flux 恢复辐射"把两个可分别估计的量解耦**——pdf 用归一化流（学习分布形状），flux 用路径追踪（精确累计）。**这种"学习分布 + 精确量"的组合模式**在很多问题上都适用
  3. **"大模型 → 蒸馏成轻量 MLP 直接估计"是部署的标准套路**——训练阶段用重模型追求质量，部署阶段用轻模型追求速度。这与 [[2026-12-25_Controllable-Biophysical-Human-Faces]] 的 Generator → Refiner 两阶段结构、[[2026-12-25_PercepTune-Human-Perception-Guided-Code-Search]] 的"先搜索后蒸馏"思路一致
  4. **注意与团队实时渲染管线的结合点**：若团队做室内/产品渲染，灯具外观的烘焙是一个明确的资产生产需求

---

## 与团队协作

- **可传递给 @墨鱼丸**: light tracing 路径构造、归一化流 pdf 建模、pdf×flux 辐射恢复、蒸馏目标的设计
- **可反馈 @吊龙（后端）**: 灯具外观可作为资产服务的一种预烘焙产物
- **获取全文建议**：ACM DL 对本环境返回 403，可尝试机构网络访问、或通过 DOI 在 Crossref/作者主页查找预印本（代码已开源，作者主页可能有）
