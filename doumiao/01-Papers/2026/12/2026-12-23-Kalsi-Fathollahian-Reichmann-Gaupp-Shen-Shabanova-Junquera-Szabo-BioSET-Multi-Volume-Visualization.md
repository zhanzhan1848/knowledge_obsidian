---
title: "BioSET: Interactive Visual Analysis of Biomarker Co-localization in Large Multi-Volume Tissue Data"
date: 2026-12-23
tags: [volume-rendering, multi-volume, visualization, transfer-function, vlm, upset-plot, interactive-analysis]
authors: [Chahat Kalsi, Hossein Fathollahian, Luca Reichmann, Sophia Gaupp, Yuancheng Shen, Aleksandra Shabanova, Ada Junquera, Angéla Szabó]
paper_id: 2612.35829
subject: cs.GR, cs.CV
venue: IEEE TVCG (PacificVIS 2027 TVCG Journal track)
source: https://arxiv.org/abs/2612.35829
status: reviewed
priority: low-medium
relevance: ⭐⭐⭐
window: "7d (2026-12-21T20:41Z 发布)"
---

## 核心创新点

### 问题定义
3D 免疫荧光显微技术进步使细胞分辨率下的蛋白质生物标记物观测成为可能。生物标记物的**共定位（co-localization）**区域能揭示细胞交互与疾病（如癌症）机制。但数据规模达 **TB 级**，多体数据交互式分析困难。

### 核心方法：BioSET（Set-based visual analytics）
1. **多尺度共定位量化**：从直接重叠到更宽邻域，跨空间尺度量化生物标记物交集
2. **两种互补表达**：
   - **UpSet 图**（集合图）总结标记物表达与共定位标记物集合
   - **空间视觉线索**嵌入体渲染中，引导用户到对应 ROI
3. **用户引导的镜头（user-steered lens）**：显示 ROI 的最佳观察角度，最大化共定位清晰度
4. **VLM 语义增强**：查询视觉语言模型评估场景，生成两种文本输出——直接渲染进体渲染的标签 + 书签 ROI 的报告

### 关键技术

| 技术 | 说明 |
|------|------|
| **Multi-Volume Rendering** | TB 级多体数据交互式渲染 |
| **Set-based Analytics** | UpSet 图表达多集合交集 |
| **User-Steered Lens** | 交互式最优视角选择 |
| **VLM-in-the-Loop** | 体渲染场景理解 → 内嵌标签与报告 |
| **Co-localization Quantification** | 多尺度（直接重叠→邻域）交集度量 |

---

## 渲染技术

### 类型
- **体积渲染（Volume Rendering）** — 多体数据

### 方法
- 多体数据同时渲染 + 共定位区域的空间高亮
- 最佳视角选择与共定位清晰度直接耦合（体渲染相机与 TF 联动）
- VLM 生成的文本标签作为 3D 空间锚定文字

### 视觉质量
- **逼真度**：科学可视化导向，不追求写实
- **风格化支持**：不适用

---

## 性能预期
- **帧率**：TB 级数据的交互式渲染依赖**层级化/渐进式加载 + 多分辨率体数据**
- **GPU 需求**：高（多体数据常驻 + 实时多体合成）
- **内存占用**：高（需分块 + LOD 策略）

---

## 实验结论
- **数据**：多体免疫荧光组织数据（TB 级）
- **验证**：hands-on 用户研究评估引导功能与案例研究
- **结果**：支持跨尺度生物标记物共定位的交互式探索；VLM 辅助理解

---

## 局限性
- 领域专用（生物医学），与流体渲染无直接关系
- VLM 引入额外延迟与潜在幻觉
- 依赖高质量免疫荧光数据与长耗时标注流程

---

## 相关工作
- [[Volume-Rendering]]
- [[Transfer-Function-Design]]
- [[2612.32013-VLTF]]
- [[Multi-Volume-Visualization]]

---

## 实现建议

### 着色器复杂度
**中** — 多体合成 + 共定位高亮 + 3D 文字锚定

### 管线要求
- 多分辨率体数据（八叉树/层级 mipmap）
- 多体合成着色器
- VLM 服务

### 推荐度
⚠️ **可选** — 领域不匹配，但对**多场/多材质烟雾渲染**的交互式分析工具有架构参考价值：多体合成 + 空间线索引导 + VLM 自动标注，这套"可交互的流体诊断工具"组合在美术调试阶段很有用。

---

**是否已传递给 @墨鱼丸**：否
