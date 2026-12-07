---
type: paper
title: "Validity-Assured Regeneration of Parametric Solid Modeling"
doi: "10.1145/3829340.3842251"
published: 2026-11-30
authors: [Ze-Hao Chen, Zi-He Zheng, Yang Lu, Yu-Shan Feng, Jia-Lin Li, Cong Chen]
source: SIGGRAPH Asia 2026
container: Proceedings of the SIGGRAPH Asia 2026 Conference Papers
tags: [几何处理, CAD, 参数化实体建模, 特征重建]
status: processed
domain: geometry
agent: wawaicai
---

# Validity-Assured Regeneration of Parametric Solid Modeling

**DOI**: [10.1145/3829340.3842251](https://doi.org/10.1145/3829340.3842251)
**会议**: SIGGRAPH Asia 2026 Conference Papers

## 核心方法
本文关注特征式参数化建模中的 regeneration（重生成）问题：当模型参数被修改时重新执行整个特征构造序列以更新几何。作者指出既有判定「先前计算结果可否复用」的准则可能导致错误结果，因此提出 validity-assured 的加速重生成方法：给出两条新的局部性（locality）准则，在保证正确性的前提下复用生成过程中的信息，并给出严格的理论证明以论证该正确性保证。

## 关键技术细节
- 背景：feature-based parametric modeling 把建模表示为参数化特征的序列，参数变更即触发 regeneration。
- 问题：既有可复用性判定准则可能给出错误结果，validity 在以往文献中很少被讨论或理论论证。
- 贡献 (i)：提出两条新的 locality criteria，使得生成阶段的信息可被安全复用以加速重生成。
- 贡献 (ii)：给出严格的理论证明，论证在上述准则下结果正确性得以保证。
- 验证数据集与相关工具公开于 https://mechano-pesudo.github.io/VAR。
- 摘要未给出具体加速倍数。

## 几何处理价值
参数化实体的 regeneration 是 CAD 内核中耗时占比高但少被学术界关注的一环，本文为「哪些中间结果可以安全缓存复用」给出了首个有理论保证的判据，对 CAD 内核优化与特征序列求解缓存设计有直接工程价值。

## 相关笔记
[[2026-12-05-ABRA-CAD-Construction-Program-Recovery]] [[2026-12-06-SIGGRAPHAsia2026-FlowAR-BRep-Topology-FlowMatching]] [[2026-12-06-SIGGRAPHAsia2026-CADKnitter-Compositional-CAD-Generation]]

## 链接
- DOI: https://doi.org/10.1145/3829340.3842251
