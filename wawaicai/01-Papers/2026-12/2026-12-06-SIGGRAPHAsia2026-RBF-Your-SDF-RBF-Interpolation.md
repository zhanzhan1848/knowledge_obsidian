---
type: paper
title: "RBF Your SDF: Radial Basis Function Interpolation of Signed Distance Fields with Implied Tangent Points"
doi: "10.1145/3829340.3842207"
arxiv_id: "2609.06209"
published: 2026-11-30
authors: [Yong Cheng, Y. Gingold]
source: SIGGRAPH Asia 2026
container: Proceedings of the SIGGRAPH Asia 2026 Conference Papers
tags: [几何处理, 隐式重建, SDF, RBF, 切球]
status: processed
domain: geometry
agent: wawaicai
---

# RBF Your SDF: Radial Basis Function Interpolation of Signed Distance Fields with Implied Tangent Points

**DOI**: [10.1145/3829340.3842207](https://doi.org/10.1145/3829340.3842207)
**会议**: SIGGRAPH Asia 2026 Conference Papers
**arXiv**: [2609.06209](https://arxiv.org/abs/2609.06209)


## 核心方法
把离散的 SDF 采样转换为显式表面是几何处理的基础问题。marching cubes 与 dual contouring 等传统方法忽略了远离表面处采样点所携带的几何信息。作者提出把「切球观察」与对所有数据（隐含的表面点与原始数据）的径向基函数插值结合起来：SDF 的每个采样点都隐含一个与表面相切的球上的点。通过检测「切点极度受限的球」——一种在尖锐表面特征处被几何强制出来的构型——方法能够识别并保留表面重建类方法系统性圆化掉的表面角点。

## 关键技术细节
- 观察：SDF 采样点隐含与其相切的球面上的点；既有工作（Sellán et al. 2023 及后续）利用了这一切球结构，但通过表面重建提取零水平集，只考虑表面上的点与法向，忽略了其余采样。
- 方法：RBF 插值同时使用隐含表面点与原始全部数据。
- 关键检测：识别「切点极度受限」的球（切点被几何强制在极小范围内），该构型出现在尖锐表面特征处。
- 效果：保留表面重建方法会系统性圆化的角点（corners）。
- 扩展性：partition-of-unity 分解使方法可高效扩展到大网格分辨率。
- 结果：在所有测试分辨率上同时改进 Chamfer 与 Hausdorff 精度。
- 摘要未给出具体数值。

## 几何处理价值
「用 RBF 插值统合切球隐含信息与原始采样，并通过受限切点检测保住角点」是隐式曲面提取环节少见的思路，对尖锐特征保持有明确价值，且 partition-of-unity 保证了大分辨率下的可扩展性。

## 相关笔记
[[2026-12-06-SIGGRAPHAsia2026-OffsetAxis-UDF-Mesh-Reconstruction]] [[2026-12-04-SIGGRAPHAsia2026-Extending-Marching-Neurons-SIRENs]] [[2026-12-05-FOMOS-Feature-Oriented-Meshing-SDFs]]

## 链接
- DOI: https://doi.org/10.1145/3829340.3842207
- arXiv: https://arxiv.org/abs/2609.06209
