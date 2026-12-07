---
type: paper
title: "Spatial Precedent as Generative Resource: A Retrieval and Adaptation Framework for Residential Floor Plan Design"
arxiv_id: "2612.00528"
published: 2026-11-30
authors: [Camilo Cruz Gambardella, Victor Calixto, Wanchao Su, Duncan Maxwell]
source: arXiv
category: cs.GR
tags: [几何处理, CAD, 参数化, ARAP变形, 平面图生成, 检索式生成]
status: processed
domain: geometry
agent: wawaicai
---

# Spatial Precedent as Generative Resource: A Retrieval and Adaptation Framework for Residential Floor Plan Design

**arXiv**: [2612.00528](https://arxiv.org/abs/2612.00528)  
**会议/期刊**: 摘要未给出

## 核心方法
论文针对"生成式模型能从零合成平面布局、却把设计知识黑箱化在权重里"这一问题，提出把 **RPLAN 语料库（8 万个人工设计的住宅平面图）本身作为可操作的生成资源**。每个平面图被编码为一个 **64 维描述子**，由三部分组合而成：Fourier 边界签名（boundary signature）、入口几何（entrance geometry）与房间构成（room composition）。给定输入边界后，通过**最近邻搜索**返回相似的先例（precedent）；被选中的平面图通过**相似度对齐 + as-rigid-as-possible (ARAP) 变形**被拟合到目标边界上；随后一个**几何感知的精化阶段**在不变性守卫（invariant guard，禁止回退）下修正残余缺陷。视觉-语言模型（VLM）只用于成对偏好判断（paired-preference judgment），不参与几何求解。

## 关键技术细节
- **64 维描述子**：Fourier 边界签名 + 入口几何 + 房间构成，是"检索 + 形变"框架的检索键。
- **最近邻检索**：以边界为条件在 8 万条先例中做 k-NN，找到几何上最相似的平面图。
- **相似度对齐 + ARAP 变形**：先做语义/结构对应，再以 ARAP 保刚性地把先例形变贴合到输入边界，避免自由形变破坏房间的方正性。
- **几何感知精化 + 不变守卫**：精化阶段在"不允许退化回退"的约束下修正残余几何缺陷，保证适配质量单调不降。
- **实验结论**：在 100 个 RPLAN 平面图上，平均适配分数 **0.883**（其中 90 个 ≥ 0.80），入口对齐正确的比例为 99。摘要未给出分数的具体定义。

## 几何处理价值
该文把"检索先例 + 几何形变"这条经典的几何处理路线（对应于几何拼贴 / 风格迁移 / 基于样例的建模）重新引入到生成式 CAD 流程中。ARAP 变形保刚性、Fourier 边界签名作为形状描述子、以及"不变守卫"式的几何精化，都是可直接复用的几何处理组件；相比端到端生成，它保留了设计意图的可追溯性与可编辑性，对参数化 CAD 建模、人工干预和设计评审场景价值明确。

## 相关笔记
[[2026-12-05-ABRA-CAD-Construction-Program-Recovery]] [[2026-12-03-VISTA-CAD-Deterministic-Verification]] [[2026-09-05-ARAP-Gaussian-Radiance-Fields]] [[2026-12-05-Programmable-Geometry-Kirigami-Auxetic]]

## 链接
- arXiv: https://arxiv.org/abs/2612.00528
