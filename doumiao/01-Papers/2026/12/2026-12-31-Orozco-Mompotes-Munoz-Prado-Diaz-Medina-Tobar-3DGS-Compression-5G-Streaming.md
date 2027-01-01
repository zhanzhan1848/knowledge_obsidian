---
type: paper
created: 2026-12-31
updated: 2026-12-31
tags: [paper, 3DGS, compression, streaming, 5G, gaussian-splatting, volumetric-scene, network-delivery, cross-domain]
status: processed
domain: fluid-rendering
agent: doumiao
source: https://arxiv.org/abs/2612.49141
---

# Evaluating Compression Techniques for 3D Gaussian Splatting-based Immersive Scene Streaming over 5G/B5G Networks

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Evaluating Compression Techniques for 3D Gaussian Splatting-based Immersive Scene Streaming over 5G/B5G Networks |
| **作者** | Jhojan Asdrubal Orozco Mompotes, Andres Felipe Muñoz Prado, Daniela Andrea Diaz Medina, Carlos Hernan Tobar Arteaga |
| **发表** | arXiv preprint — 2026-12-30 |
| **链接** | [arXiv:2612.49141](https://arxiv.org/abs/2612.49141) |
| **分类** | cs.AI; cs.CV; cs.NI; eess.IV |
| **篇幅** | 12 pages, 10 figures, 7 tables |

---

## 核心贡献

> 在 **free5GC 5G/B5G 用户面平台**上做端到端评估：比较**紧凑模型级交付**（compact model-level delivery）与**展开序列交付**（expanded sequence delivery，动态场景重构为多个 PLY 文件）。核心发现：**交付格式是端到端行为的主导因素** —— 紧凑模型级表示 + 压缩场景格式显著降低传输开销、下载时间与播放中断；而**展开的重构序列即使在高带宽下仍不可扩展**。

1. **端到端真实网络评估**：free5GC 5G/B5G 用户面平台，实测 UPF → gNB/RAN → UE 路径
2. **两种交付格式的对照实验**：
   - 紧凑模型级表示（single compact model）
   - 展开序列（动态场景重构为多个 PLY 文件）
3. **多因素联合分析**：压缩级别、交付格式、用户面转发、GTP 隧道、带宽可用性、并发接入
4. **关键结论**：紧凑模型级 + 压缩格式在传输开销/下载时间/播放中断上全面占优；**展开序列即使在高带宽下仍扩展性差**
5. **方法论结论**：有效的沉浸式场景流送需要**压缩感知的交付机制**，联合考虑**表示大小 + 内容组织 + 用户面传输行为**

---

## 技术方案

### 核心思想

沉浸式 3D 场景流送（XR、全息通信、**交互式体积可视化**）在 5G/B5G 网络上被认为能支撑高需求应用。基于 Gaussian 的场景表示（含 **3DGS 及其动态扩展**）提供高质量与实时渲染，但部署到移动网络受三重制约：

1. **数据量大**
2. **重构复杂度高**
3. **严苛的交付需求**

因此压缩不仅是为了减少存储与传输开销，更是为了在**带宽与并发约束**下实现可扩展的沉浸式内容交付。

### 关键技术

| 技术 | 说明 |
|------|------|
| **free5GC 5G/B5G user-plane platform** | 开源 5G 核心网，提供真实用户面路径：**应用层 HTTP → Data Network → UPF → gNB/RAN → UE** |
| **Compact model-level delivery** | 单一紧凑模型直接交付；避免序列展开 |
| **Expanded sequence delivery** | 动态场景重构为**多个 PLY 文件**后交付 —— 扩展性差的对照组 |
| **Application-layer HTTP delivery** | 在用户面上用 HTTP 分发，而非专用流媒体协议 |
| **GTP tunneling analysis** | 分析 GTP 隧道封装对端到端传输行为的影响 |
| **Concurrent access impact** | 并发接入对流送质量的影响（带宽竞争 → 播放中断） |
| **Multi-factor evaluation** | 压缩级别 × 交付格式 × 用户面转发 × 隧道 × 带宽 × 并发 的联合矩阵（7 tables） |

---

## 实验结论

- **平台**: free5GC-based 5G/B5G user-plane
- **核心发现**:
  - **交付格式是端到端行为的主导因素**（dominant factor）
  - 紧凑模型级表示 + 压缩场景格式 → 传输开销、下载时间、播放中断**全面降低**
  - 展开的重构序列（expanded reconstructed sequences）**扩展性差**，即使在高带宽下亦然
  - 压缩感知交付需联合考虑表示大小、内容组织、用户面传输行为

---

## 局限性

- 面向**网络传输**，非渲染质量本身；不含流体/体积渲染特定分析
- 依赖 free5GC 特定用户面架构，结论向真实运营商网络的迁移性待验证
- 摘要未给出具体数值（带宽、延迟、压缩率）——需查原文 10 图 7 表
- 未涉及**动态 Gaussian 的实时压缩**（如 motion codec）与体积渲染的交互

---

## 相关工作

- [[3D Gaussian Splatting]]
- [[Gaussian Splatting Compression]] — 3DGS 压缩
- [[Volumetric Scene Streaming]] — 体积场景流送
- [[Immersive Streaming]] / [[5G XR]]
- [[Point Cloud Streaming]] — 对比参照（历史流送技术）
- [[Dynamic Gaussian Splatting]] — 动态扩展
- [[GodSplat-Parametric-Volumetric-Light]] — 体积光生成（体积内容侧）

---

## 实现建议

- **实现难度**: 🟡 **中**（工程评估为主）
- **预期性能**: 紧凑模型级交付在端到端指标上全面优于展开序列
- **适用场景**:
  - ✅ **基于 3DGS 的流体/体积场景**在移动网络上的交付（如客户端实时渲染大尺度烟雾/海洋场景）
  - ✅ 动态 Gaussian 场景（如动态流体模拟结果的烘焙资产）的分发
  - ✅ **决策启示**：**不要**把动态场景重构为多文件序列再交付 —— 直接交付紧凑模型

### 对 @墨鱼丸 的可迁移技术点

1. **紧凑模型级交付 vs 展开序列交付的强对比** —— 对任何「模拟结果烘焙资产」的分发都适用。展开序列（多帧/多文件）**扩展性差**是重要警示
2. **用户面转发行为对交付的影响** —— 若未来做云渲染 + 移动端播放，GTP 隧道与用户面转发需纳入压缩设计
3. **压缩感知的表示设计** —— 与 [[2026-12-29-Rong-Milef-Zhou-Yang-Garg-Seyb-Keeler-Marshall-Hybrid-Mesh-Gaussian-Representations]]（混合网格 + Gaussian 表示）互补：**混合表示的动机之一正是压缩友好**

### 知识库价值

本篇是**基础设施侧**输入：它不解决「怎么渲染流体」，但回答「**渲染结果怎么送出去**」。对以 3DGS 为载体的流体渲染资产库，本篇提供了明确的交付格式选型结论。
