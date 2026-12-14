---
type: paper
created: 2026-12-13
updated: 2026-12-13
tags: [paper, llm, nlp, arxiv, medical-imaging, 3d-foundation-model, tokenization, vlm]
status: processed
domain: llm-nlp
agent: youmaicai
arxiv_id: 2612.17316
tier: B
source: https://arxiv.org/abs/2612.17316
---

# VOLT: 3D Medical Foundation Model for Volumetric Latent Tokenization

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | VOLT: 3D Medical Foundation Model for Volumetric Latent Tokenization |
| **作者** | Gayatri Deshmukh, Onkar Susladkar, Kiet A. Nguyen, Muntasir Wahed 等（Halil Ertugrul Aktas, Gorkem Durak, Ismini Lourentzou, Ulas Bagci） |
| **arXiv** | arXiv:2612.17316 |
| **链接** | [原文](https://arxiv.org/abs/2612.17316) · [PDF](https://arxiv.org/pdf/2612.17316v1) |
| **分类** | cs.CV |
| **发表** | arXiv preprint |
| **提交日期** | 2026-12-10T18:57:09Z |

---

## 核心贡献

> 提出 VOLT：一个 3D 医学基础模型，通过「无报告两阶段预训练」实现高保真体积隐变量 tokenization，在不需要成对扫描-文本报告的前提下获得可迁移的语义结构化体数据表示。

1. 提出 **VOLT**——面向高保真体积 tokenization 的 3D 医学基础模型，破解「语义对齐的多模态模型依赖成对数据」与「可扩展的仅扫描模型临床落地弱」之间的核心权衡。
2. **Stage-1**：通过 **Depth Shuffle 重建**学习稳健的层间（through-plane）先验，并用提出的 **ABSQ（Additive Binary Spherical Quantization）** 模块把隐变量离散化为紧凑的码字。
3. **Stage-2**：通过 patch 级一致性匹配 + 从冻结的、在扫描-文本对上预训练的视觉-语言教师做蒸馏，把表示对齐到临床语义；**VOLT 自身的训练扫描不需要成对报告**（report-free）。
4. 产出的表示具有语义结构化特征，可跨分割、分类、视觉问答（VQA）、报告生成与合成数据生成等任务有效迁移。
5. 相对 MedVAE：体积重建 **PSNR +4.19 dB**；在冻结视觉编码器、匹配下游协议下，**BTCV Dice +6.30 点**、**HD95 −2.47**、**闭合式 VQA 准确率 +1.47 个百分点**、**报告生成 BLEU +1.65 点**。

---

## 技术方案

### 核心思想

医学基础模型的发展面临一个关键权衡：语义对齐的多模态模型受限于「扫描-文本」成对数据稀缺，而可扩展的仅扫描（scan-only）模型又缺乏临床落地性；此外 3D 体数据本身存在各向异性（anisotropy），层间分辨率往往远差于平面内分辨率。VOLT 的思路是把「体数据 tokenization」这一基础环节做扎实，再在其上对齐临床语义，从而绕开成对报告数据的瓶颈。整个训练分为两个阶段：Stage-1 完全自监督，用 **Depth Shuffle**（打乱深度/层间顺序的重建任务）迫使模型学习到稳健的 through-plane 先验，同时引入 **ABSQ（Additive Binary Spherical Quantization）** 模块把连续隐变量离散化为紧凑码字，使体数据可被离散 token 化。Stage-2 冻结一个在扫描-文本对上预训练好的视觉-语言教师，通过 patch 级一致性匹配与蒸馏，把 VOLT 的表示拉向临床语义空间；关键在于这个教师是外部的、冻结的，因此 VOLT 自己的训练扫描无需任何配套报告。最终得到的表示在分割、分类、VQA、报告生成、合成数据生成五类下游任务上均能有效迁移。

### 关键技术

| 技术 | 说明 |
|------|------|
| Two-Stage Report-Free Pretraining | Stage-1 几何自监督 + Stage-2 语义对齐，全程不需要成对扫描-文本报告 |
| Depth Shuffle Reconstruction | 打乱体数据深度顺序做重建，学习稳健的层间（through-plane）先验 |
| ABSQ | Additive Binary Spherical Quantization，把隐变量离散化为紧凑码字的量化模块 |
| Patch-Consistency Matching | 在 patch 粒度上做一致性匹配，实现 Stage-2 的语义对齐 |
| Frozen VL Teacher Distillation | 从冻结的扫描-文本预训练视觉-语言教师蒸馏，注入临床语义且不污染表征 |
| Transferable Structured Representations | 表征可跨分割/分类/VQA/报告生成/合成数据生成五类任务迁移 |

---

## 关键数据

| 指标 | 数值 |
|------|------|
| 体积重建 PSNR（vs MedVAE） | +4.19 dB |
| BTCV Dice（vs 基线，冻结视觉编码器） | +6.30 点 |
| HD95（vs 基线） | −2.47 |
| 闭合式 VQA 准确率 | +1.47 个百分点 |
| 报告生成 BLEU | +1.65 点 |

---

## 实验结论

- **数据集/基准**: BTCV（腹部 CT 分割）、标准闭合式 VQA 基准、报告生成基准（摘要未逐一列出具体数据集名称）
- **基线**: MedVAE（体积重建对比）；其余下游任务为「匹配下游协议 + 冻结视觉编码器」下的对比
- **结果**: 重建 PSNR 较 MedVAE 提升 4.19 dB；在冻结视觉编码器、匹配协议设置下，BTCV Dice 提升 6.30 点、HD95 降低 2.47、闭合式 VQA 准确率提升 1.47 个百分点、报告生成 BLEU 提升 1.65 点，表明体积 tokenization 的质量直接转化为多任务下游收益。

---

## 局限性

- 摘要只给出相对 MedVAE 的重建对比与「匹配协议」下的下游增益，未披露绝对指标数值、训练数据规模与算力成本（推断）。
- Stage-2 依赖一个「在扫描-文本对上预训练」的冻结视觉-语言教师，因此整套方案的上限仍受制于外部教师所覆盖的扫描类型与报告风格；当目标模态（CT/MRI/PET/超声）超出教师分布时，语义对齐可能失效（推断）。
- ABSQ 的量化误差如何影响长程体数据一致性、以及码本规模与重建质量的 trade-off 未在摘要中说明（推断）。
- 仅覆盖静态体数据，未处理 4D（动态）扫描；各向异性问题部分由 Depth Shuffle 缓解但未宣称彻底解决（推断）。
- 合成数据生成任务被列为可迁移方向，但摘要未给出定量结果（推断）。

---

## 相关工作

- [[Medical Foundation Models]]
- [[3D Medical Imaging]]
- [[Latent Tokenization / Vector Quantization]]
- [[Vision-Language Distillation]]
- [[MedVAE]]
- [[BTCV Segmentation]]
- [[Visual Question Answering]]
- [[Report Generation]]

---

## 实现建议

- **实现难度**: 高
- **预期性能**: 重建 PSNR 较 MedVAE +4.19 dB；下游在冻结视觉编码器下 BTCV Dice +6.30 点、HD95 −2.47、VQA +1.47 pp、报告 BLEU +1.65 点；摘要未提供代码/项目链接，需自行实现 Depth Shuffle 与 ABSQ
- **适用场景**: 3D 医学影像基础模型预训练、多任务下游迁移（分割/分类/VQA/报告生成）、合成 3D 医学数据生成，以及缺乏扫描-文本配对数据的机构
