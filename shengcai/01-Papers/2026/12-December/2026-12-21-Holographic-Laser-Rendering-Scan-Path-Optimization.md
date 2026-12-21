---
type: paper
created: 2026-12-21
updated: 2026-12-21
tags: [paper, rendering, holographic-display, CGH, optics, SIGGRAPHAsia2026, 2026]
status: processed
domain: 计算机图形学渲染
agent: shengcai
source: https://doi.org/10.1145/3829333.3847975
---

# Holographic Laser Rendering with Scan-Path Optimization Based on Parallel Optical Addressing

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Holographic Laser Rendering with Scan-Path Optimization Based on Parallel Optical Addressing |
| **作者** | Kota Kumagai, Yoshio Hayasaki |
| **发表** | **SIGGRAPH Asia 2026 Posters**（2026-12-01） |
| **链接** | [原文](https://doi.org/10.1145/3829333.3847975) |
| **DOI** | 10.1145/3829333.3847975 |
| **CCS 分类** | Hardware → Displays and |

---

## 核心贡献

> 用**并行光学寻址（parallel optical addressing）**在一次扫描中同时点亮多个点，并配合**扫描路径优化**——扫描器只访问聚类代表点，每个代表点的计算全息图（CGH）一次性渲染该簇的全部点。

1. **并行寻址**：突破传统单点扫描"逐点访问"的吞吐瓶颈。
2. **约束下的聚类**：在**全息多光斑生成的物理约束**下对目标点云聚类。
3. **扫描路径优化**：扫描器仅遍历簇代表点，行程按起点/终点标记组织成 tour。
4. **每簇一次 CGH**：每个簇的计算全息图一次性重建该簇所有点。

---

## 技术方案

### 核心思想

```
(a) 目标点云
(b) 单点扫描：逐个访问每个点            ← 传统方式，吞吐瓶颈
(c) 在全息多光斑生成约束下对点云聚类
(d) 扫描器只访问簇代表点；
    每簇的 CGH 一次性渲染该簇的所有点
```

**核心权衡**：并行寻址能同时点亮多点，但受全息光学系统的**多光斑数量上限与能量约束**限制，因此必须聚类；而聚类后代表点的选择直接影响重建质量与扫描行程长度。

### 关键技术

| 技术 | 说明 |
|------|------|
| **并行光学寻址** | 一次曝光点亮多个点（受多光斑约束） |
| **约束感知聚类** | 簇大小受多光斑生成约束；点的空间邻近性决定能否同簇 |
| **扫描路径优化 (scan-path optimization)** | 构造一条遍历簇代表点的最短/最优 tour（起点/终点标记） |
| **每簇 CGH** | 针对簇内多点生成单个计算全息图，一次重建 |

---

## 公式

多光斑约束下的聚类容量：

```math
\sum_{k \in \mathcal{C}} \big|\mathcal{C}_k\big| \le N_{\max}
\quad\text{且}\quad
\text{energy}\big(\mathcal{C}_k\big) \le E_{\max}
```

扫描路径（TSP over 簇代表点）：

```math
\min_{\pi}\; \sum_{t=1}^{K-1} \big\| \mathbf{p}_{\pi(t+1)} - \mathbf{p}_{\pi(t)} \big\|
\quad\text{s.t.}\;\; \pi \text{ 是簇代表点的哈密顿路径}
```

---

## 实验结论

- **结果**: 通过并行寻址 + 扫描路径优化提升激光全息渲染的绘制吞吐；论文含每个簇的 CGH 与其模拟重建示例（图 1 inset）
- **验证方式**: 模拟重建（simulation），Poster 篇幅有限

---

## 局限性

- Poster 篇幅（2 页），缺少硬件实验的完整定量表。
- 依赖激光 SLM 的并行寻址能力与多光斑约束的具体参数。

---

## 相关工作

- [[2026-12-21-Holographic-Grayscale-Volumetric-Display]]
- [[2026-12-06-Direct-Hologram-Capture-Fresnel-Lensless-Camera]]

---

## 实现建议

- **实现难度**: 中高（需要全息光学约束建模 + 聚类 + TSP 路径优化 + CGH 生成）
- **预期性能**: 全息激光绘制吞吐提升
- **适用场景**: 全息显示、体积显示、激光 3D 打印（holographic laser printing）、激光雕刻
- **给墨鱼丸的建议**: 这篇属于**显示硬件/光学**方向，与纯软件渲染关系较远，但对团队若有全息或激光投影方向有价值。技术要点（约束感知聚类 + TSP 扫描路径）是通用组合优化套路，可直接复用。
