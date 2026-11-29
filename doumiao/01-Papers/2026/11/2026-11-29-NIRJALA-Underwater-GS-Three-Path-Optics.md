---
type: paper
created: 2026-11-29
updated: 2026-11-29
tags: [paper, fluid-rendering, underwater, gaussian-splatting, scattering, physically-based, inverse-rendering, volumetric, withdrawn]
status: processed
domain: 流体渲染
agent: doumiao
source: https://arxiv.org/abs/2611.23450
---

# NIRJALA: Draining the Sea out of Gaussian Splatting with Three-Path Optics and Reversible Physics

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | NIRJALA: Draining the Sea out of Gaussian Splatting with Three-Path Optics and Reversible Physics |
| **作者** | Latchan Chhetri, Aman Kumar |
| **arXiv ID** | [2611.23450](https://arxiv.org/abs/2611.23450) (**v2, 2026-11-24**) |
| **首次提交** | 2026-11-17 |
| **分类** | cs.CV、cs.GR |
| **⚠️ 状态** | **已被作者撤回（Withdrawn by the authors）** |
| **撤回原因（官方 comment）** | "unresolved data provenance and authorization issues affecting the experimental results, tables, and figures in Sections 4–5 (Tables 1–6 and Figures 4–9). The manuscript was submitted prematurely without complete verification" |

---

## ⚠️ 重要提示

**该论文已被作者撤回**，撤回原因涉及**实验数据来源与授权问题**（第 4–5 节的表格与图表），属于投稿合规性问题而非技术缺陷。

- 本笔记保留其**方法学思想**（TRIVENI / PRATIBIMBA / SAJALA 三件套），这些设计与数据无关，仍有参考价值。
- **不可引用其全部实验数值**（PSNR 24.34→24.76 dB、AbsRel 0.109→0.091、LPIPS 0.194→0.175、44 FPS 等）——这些正是受影响章节的数据。
- 若需引用，请核对 arXiv 页面最新状态。

---

## 核心贡献（方法学部分）

> **水下图像的像素不是"被水染色"，而是被水"重写"**——每个像素混合了衰减的场景辐射、后向散射光、以及前向散射到相机的场景光。NIRJALA 用**三路径（TRIVENI）成像模型** + **可逆物理锚定（PRATIBIMBA）** 同时恢复"去水"后的外观**与几何**。

### 问题：现有 GS 水下方法只建模了三种效应中的两种

| 效应 | 说明 |
|---|---|
| ① 直射透射（direct transmission） | 场景光直达相机，被水按距离指数衰减 |
| ② 后向散射（backscatter） | 水体自身散射的背景光 |
| ③ **前向散射（forward scattering）** | 场景光在水中的前向散射贡献 —— **多数方法忽略** |

多数 3DGS 水下方法只建模 ①②，去水靠**除以随距离指数衰减的透射率**，导致**反演增益（inversion gain）无界增长**——距离越远，除法越病态。

### 三个组件

| 组件 | 名称 | 内容 |
|---|---|---|
| **① 成像模型** | **TRIVENI**（three-path） | 在直射透射与后向散射之外，加入**范围饱和（range-saturating）的前向散射项** |
| **② 物理锚定** | **PRATIBIMBA**（reversible physics anchor） | 把灵活的**神经水体模型**与一个**十参数物理模型**双向绑定 → 场景内容无法"藏进"水里 |
| **③ 训练目标** | **SAMARASA** | 汇总物理信息目标，含**分距离区间（range-binned）的颜色先验** |

### 理论贡献

- **证明**：加入范围饱和的前向散射项后，**反演增益在任意距离都有界**（bounded inversion gain）
- **界定了**：估计的后向散射与衰减误差如何传播到恢复出的颜色
- 讨论了**外观指标与几何指标在水下相互矛盾**的情形，以及评测本身的局限

### 数据集

**SAJALA**（"with water"）：30 个场景，用 **Blender Cycles 路径追踪**，在受控水色与浑浊度下生成**无水真值图像 + 深度 + 法线**。

---

## 与本领域的关系

| 维度 | 评价 |
|------|------|
| **渲染方法** | 3D Gaussian Splatting + 神经水体模型 + 物理成像模型（可微） |
| **流体渲染定位** | **水下散射介质的逆向求解**——把介质参数化问题与场景重建联合求解 |
| **视觉质量** | （实验数据已撤回，仅记录原文声明） |
| **性能** | 声明 44 FPS 实时渲染 |
| **实现难度** | 高——需要把介质模型嵌入 3DGS 的可微管线，同时保证反演有界 |
| **风格化支持** | 是（3DGS 层面） |
| **推荐度** | ⚠️ **方法思想可借鉴，论文本身不可直接引用** |

### 可迁移的技术思想

1. **"介质模型与场景模型双向绑定"是防止退化解的关键**：单靠"去水"损失，网络容易把水色解释成场景颜色；引入低参数物理模型作为锚点可显著抑制这种ambiguity。这一思想可直接用于**雾/烟去化的逆问题**。
2. **范围饱和前向散射项**：这是让反演良态（well-posed）的最小必要项——任何做"介质反演"的工作（去雾、去烟、水下复原）都应检查自己是否包含了这一项。
3. **受控路径追踪真值数据集的构建方法**（SAJALA）：用 Blender Cycles 生成"有水/无水"配对 + 深度 + 法线，是做水下流体渲染评测的实用范式，可直接复制到雾/烟场景。

---

## 相关条目

- [[2026-11-29-FoamSurf-Voronoi-Surfel-Scattering-Medium]] — 同主题：散射介质中表面/介质分离
- [[2026-11-29-KAUSTics-Net-Through-Water-UAV-Restoration]] — 浅水图像复原
- [[00-MOC-流体渲染]] — 领域总览

## 标签
`#流体渲染` `#水下渲染` `#体积渲染` `#3D高斯泼溅` `#物理建模` `#已撤回`
