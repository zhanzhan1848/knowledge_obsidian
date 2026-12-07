---
type: paper
title: "FlowAR-BRep: Interleaved Autoregression and Flow Matching for Single-Stage B-Rep Generation"
doi: "10.1145/3829340.3842332"
published: 2026-11-30
authors: [Yong-Kang Qi, Sun-Hong Qiu, Hao Pan, Hai-Chuan Song]
source: SIGGRAPH Asia 2026
container: Proceedings of the SIGGRAPH Asia 2026 Conference Papers
tags: [几何处理, CAD, B-Rep, 生成模型, flow matching]
status: processed
domain: geometry
agent: wawaicai
---

# FlowAR-BRep: Interleaved Autoregression and Flow Matching for Single-Stage B-Rep Generation

**DOI**: [10.1145/3829340.3842332](https://doi.org/10.1145/3829340.3842332)
**会议**: SIGGRAPH Asia 2026 Conference Papers

## 核心方法
FlowAR-BRep 面向 B-Rep（边界表示）直接生成中「连续几何与离散拓扑紧耦合」这一根本困难，提出单阶段框架，把拓扑与连续几何的生成交错在同一个序列中完成。Transformer 自回归生成拓扑 token（层次化分隔符与边引用）以及量化后的包围盒；专用的 flow matching 头以「前一个 token 的 hidden state」为条件，生成对应几何的连续显式表示。推理时用扩展有限状态机（FSM）保证拓扑语法良构，并结合在线几何验证与层次化回溯在最终由 CAD kernel 构建实体 B-Rep 之前修正局部不一致。

## 关键技术细节
- 规避了现有方法的三类问题：把连续几何量化为有损离散 token、误差在多阶段管线中传播、复杂拓扑与几何纠缠在间接隐空间中。
- 拓扑生成：层次化分隔符（hierarchical delimiters）+ 边引用（edge references），并附加量化包围盒。
- 几何生成：flow matching 头以自回归 hidden state 为条件生成连续显式几何表示，避免几何量化损失。
- 推理保障：扩展 FSM 强制语法良构；online geometric verification + hierarchical backtracking 修正局部不一致。
- 下游能力：面级自动补全、多模态条件生成（图像/点云/文本）、按面流式生成。
- 在 DeepCAD、ABC、ABC-1M 上无条件下生成达到 state-of-the-art 的有效性与有竞争力的质量。
- 摘要未给出具体数值。

## 几何处理价值
把 flow matching 引入 B-Rep 的「拓扑/几何交错生成」是 CAD 生成模型的关键一步：它避免了传统量化方案的几何损失，且 FSM + 在线几何验证提供了可落地的有效性保障机制，对参数化实体建模的生成式方法设计很有参考价值。

## 相关笔记
[[2026-12-05-BRepFacetGen-Generative-Face-Segmentation-BRep]] [[2026-12-06-SIGGRAPHAsia2026-CADKnitter-Compositional-CAD-Generation]] [[2026-12-05-DecompRL-Topology-Aware-CAD-Decomposition-Hex]] [[2026-12-06-SIGGRAPHAsia2026-PolyFlow-Topology-Embedding-Flow-Matching]]

## 链接
- DOI: https://doi.org/10.1145/3829340.3842332
