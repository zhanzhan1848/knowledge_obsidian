# Characterization of Mean-Flow-Based Controllability Modes as Basis Functions for Velocity Fluctuations in Turbulent Channel Flow

**arXiv ID**: [2612.17613](https://arxiv.org/abs/2612.17613)
**提交日期**: 2026-12-10 (公告: 2026-12-14)
**作者**: Erick Kracht, André V. G. Cavalieri, Benjamín Herrmann (TU Delft / Uni. Stuttgart)
**分类**: physics.flu-dyn
**标签**: #Turbulence #ModalDecomposition #POD #Controllability #RANS #ChannelFlow

## 摘要
基于平均流的可控性模态 (controllability modes) 定义了湍流脉动的**方程型子空间**，但投影到这些子空间能在多大程度上保留观测到的湍流统计特性仍不充分。本文量化：当把湍流通道流 (turbulent channel flow) 的 DNS 速度脉动投影到由**能量加权 Orr-Sommerfeld/Squire Gramians** 得到的可控性模态上时，所保留的统计内容。比较分子黏性与 **Cess 涡黏公式**（含同等全状态白噪声激励假设）。考察两种模态选择策略：**波数对均匀分配** 与 **全局可控性特征值排序**，以 POD 作为数据驱动参考。

## 核心创新点
1. **可控性模态 vs POD 的统计保真度对照**：首次系统量化方程型模态基的统计表示能力
2. **Cess 涡黏 vs 分子黏性的模态构造对比**：揭示有效黏性建模如何改变所选模态集合
3. **模态分配策略对比**：均匀波数对分配 vs 全局特征值排序
4. **多维度保真度度量**：保留动能、分量空间能量谱、全局模态分配、流向速度波速分布

## 控制方程
通道流 N-S 线性化（Orr-Sommerfeld 特征值问题），Gramian 能量加权：

$$G = \int_0^T e^{\mathcal{L}t} RR^T e^{\mathcal{L}^Tt}\,dt,\quad \mathcal{L} = A + BR^{-1}B^T$$

可控性 Gramian 特征向量定义**最可控制**方向；Cess 涡黏替换分子黏 $\nu \to \nu_t(\ell)$ 进入 Gramian 构造。

## 数值方法
- **算例**: 湍流通道流 DNS，$Re_\tau \approx 180, 550, 1000$
- **离散化**: DNS 脉动场投影到模态基；对照 POD
- **求解器**: Orr-Sommerfeld/Squire 特征值求解 + Gramian 积分
- **稳定性**: 不适用（非线性求解）；线性特征值问题对网格/边界条件收敛性敏感

## 实验结论
- **基线**: POD（数据驱动参考）
- **结果**:
  - 全局排序策略下，**Cess 涡黏子空间通常保留更多 DNS 动能**
  - Cess 更好复现**壁面法向与展向**速度谱
  - 改进**非均匀**：跨速度分量、壁面法向位置、空间尺度均不一致
  - Cess 剖面把选定模态**重分配到与 DNS 能量区重叠的波数对**
  - 波速投影**近壁定位改善**，大尺度波数对一致性相当

## 局限性
- 仅限通道流几何与特定 $Re_\tau$ 序列
- Cess 涡黏为线性化层面构造，与 LES 中的非线性涡黏不同
- 壁面法向/展向改善而流向分量改善有限，机制未完全厘清
- 高 $Re_\tau$ 段（1000）样本量与统计收敛性未详述

## 相关工作
- [[2026-12-14-controllability-modes-turbulent-channel-POD]]
- [[2026-12-14-backward-cone-closure-infinite-Re-turbulence]]
- [[2026-12-14-prandtl-secondary-flows-wind-farm-hill]]

## 实现建议
- **实现难度**: ✅ 推荐实现（Gramian 构造与投影均为标准线性代数）
- **预期性能**: Gramian 积分为 O(T·N²)，可用 Lanczos 近似降为 O(N·T)
- **适用场景**: 湍流降阶模型（ROM）基函数构造；与谱降阶方法结合生成低阶闭合模型
