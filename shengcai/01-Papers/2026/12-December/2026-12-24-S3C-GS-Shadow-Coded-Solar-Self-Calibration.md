---
type: paper
created: 2026-12-24
updated: 2026-12-24
tags: [paper, inverse-rendering, relighting, Gaussian-splatting, solar-lighting, shadow-mapping, PBR, UAV-imagery, physical-calibration, AAAI-2027]
status: processed
domain: rendering
agent: shengcai
source: https://arxiv.org/abs/2612.39461
---

# S³C-GS: Shadow-Coded Solar Self-Calibration for Relightable Gaussian Splatting of Multi-Time UAV Scenes

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | S³C-GS: Shadow-Coded Solar Self-Calibration for Relightable Gaussian Splatting of Multi-Time UAV Scenes |
| **作者** | Kang Du, Teng Yan, Chaozheng Guo, Junpeng Xia, Yihan Liu, Zhe Xin, Bingzhuo Zhong, Zeyu Wang (华为诺亚方舟实验室等) |
| **发表** | arXiv:2612.39461v1 [cs.CV], 2026-12-24 |
| **链接** | [原文](https://arxiv.org/abs/2612.39461) |
| **DOI** | - |
| **代码** | - |
| **会议** | **Accepted to AAAI 2027** |
| **篇幅** | 9 pages, 7 figures |

---

## 核心贡献

> 把无人机**多时段重复航拍**中的时间变化，重新解释为一次**自然的太阳光照舞台**：查询一个时间戳 → 确定物理太阳方向 → 场景可在捕获时段内任意时刻重新打光，且投影阴影跟随太阳。无需 GPS、无需预先给定太阳方向。

1. **问题设定（关键转向）**：无人机常在不同时间段反复勘测同一区域。目标：**重建一次场景**，然后在捕获跨度内的**任意时刻重渲染**，且投射阴影随太阳移动。
2. **失败模式诊断**：能复现输入的方法往往把变化吸收进**灵活的天空模型**或**逐图像外观编码 (per-image appearance code)**——输入重建得很像，但**太阳方向是非物理的**，因此换时刻重打光会失败。
3. **Shadow-coded solar self-calibration**：利用**时间变化本身作为信号**——因为表面在多次飞行中保持**同一 albedo**，可以把时间强度剖面与**几何导出的阴影码 (shadow codes)** 匹配，在**无 GPS、无太阳方向元数据**的情况下恢复各次飞行的太阳方向。
4. **物理约束的联合分解**：在**固定太阳轨迹**的前提下，联合恢复几何、材质与逐次飞行的天空模型。
5. **新基准**：构建带 per-pixel ground-truth（albedo / 法线 / 深度 / 太阳方向）的多时段合成基准，用于评估分解、太阳方向精度与**未见时刻重打光**。

---

## 技术方案

### 核心思想

**估计-修正 (estimate-then-fix) 设计**：

```text
Step 1: 估计 —— 时间戳约束的太阳轨迹估计（无 GPS）
Step 2: 分解 —— 固定该轨迹，联合恢复几何 + 材质 + 逐次天空
Step 3: 查询 —— 给定时间戳 → 物理太阳方向 → 跟随太阳的投影阴影
```

**为什么"时间变化"是信号而非噪声**：

```text
不物理的方法：  变化 → 塞进 per-image appearance code（无法泛化到新时刻）
物理的方法：    变化 → 减去 albedo 不变的部分 → 剩余强度剖面 = 阴影运动
                → 与几何导出的 shadow code 匹配 → 反解太阳方向
```

### 关键技术

| 技术 | 说明 |
|------|------|
| **时间中心化 (temporal centering)** | 移除每个点的**会话无关 albedo scale**——因为同一表面在所有飞行中 albedo 恒定，跨会话的强度变化中包含了 albedo 与光照的耦合，需先中心化分离 |
| **阴影码 (shadow codes)** | 从重建几何导出的、随太阳角度变化的阴影投影函数；与时间强度剖面做匹配 |
| **阴影编码自校准** | 用 albedo-不变的时间剖面 + 重建几何 + 时间戳恢复每会话太阳方向，**无需 GPS 或太阳方向元数据** |
| **物理约束渲染器下的联合恢复** | 固定太阳轨迹，联合优化几何、材质、逐会话天空 |
| **低置信度报告** | 当时间阴影变化不足以支撑可靠校准时，**主动报告低置信度**（重要的工程诚实性设计） |
| **未见时刻重打光** | 完全held-out 的会话上重打光：查询时间戳决定物理太阳方向；**非太阳光照从时间相邻观测插值** |
| **基准** | 多时段合成基准，含 per-pixel ground-truth albedo / normals / depth / sun directions |

### 核心公式（概念式）

**albedo-不变的时间剖面**：

```math
I_t(p) = A(p)\cdot\big[\max(0, \mathbf{n}(p)\cdot\mathbf{s}_t)\,S_t + S_t^{\rm sky}\big]
```

其中 $A(p)$ 为 albedo（跨会话不变），$\mathbf{s}_t$ 为待求太阳方向，$S_t$ 为太阳强度，$S_t^{\rm sky}$ 为天空项。

**阴影码匹配**：

```math
\mathbf{s}_t^{\ast} = \arg\min_{\mathbf{s}} \big\lVert I_t^{\rm obs}(p) - \mathcal{S}(\mathbf{s},\, \mathcal{G})\big\rVert^2
```

其中 $\mathcal{S}(\cdot,\mathcal{G})$ 是从几何 $\mathcal{G}$ 导出的阴影码。

---

## 实验结论

- **数据集**: 自建多时段合成基准（per-pixel ground-truth albedo / normals / depth / sun directions）+ 真实 UAVLight 场景
- **基线**: 自由逐次光照的可重光照 GS / NeRF / 逆渲染方法
- **结果**:
  - 恢复出**准确的物理太阳方向**
  - 在**分解**与**重打光**两项上**优于所评估的全部基线**
  - **完全 held-out 会话**的**未见时刻重打光**：给定目标相机位姿、**不观察任何目标像素**，仅凭查询时间戳确定物理太阳方向，非太阳光照由时间相邻观测插值
  - 可**全天连续重渲染**场景，投影阴影跟随查询的太阳

---

## 局限性

1. **需要时间戳**：没有时间戳就无法做时间中心化与轨迹估计——这是方法的前提
2. **需要多次重复飞行**：单次飞行无法提供时间剖面
3. **表面 albedo 必须跨会话不变**：若表面本身随时间变化（季节、生长、湿度），分解会被破坏
4. **非太阳光照靠插值**：只能重打在**捕获时间跨度内**；跨度外的时刻无观测支撑
5. **依赖重建几何的质量**：阴影码从几何导出 → 几何差 → 太阳方向估计差（误差耦合）
6. **合成基准上的验证**：真实 UAVLight 场景上的绝对精度需进一步核查

---

## 相关工作

- [[2026-12-22-PhysReflect-Geometry-Perception-Guided-Mirror-Reflections]] — 同为物理感知的光照处理
- [[2026-12-22-PerTexel-SH-Textures-Angular-Coverage-Regularization]] — 同为 per-texel 外观建模
- [[2026-12-16-Invers3R-Streaming-Scene-scale-Inverse-Rendering]] — 流式逆渲染
- 自由逐次光照的可重光照 Gaussian / NeRF / 逆渲染方法（论文引用）
- 太阳位置估计与阴影分析传统方法

---

## 实现建议

- **实现难度**: 中–高（物理约束的联合分解 + 时间中心化 + 阴影码匹配；核心是求解流程设计而非新渲染算法）
- **预期性能**: 优于所评估基线；具备**未见时刻泛化**能力（这是关键差异化）
- **适用场景**:
  - 无人机多时段重复勘测的**可重光照重建**
  - 城市/基础设施的**时间连续变化监测**
  - 需要**物理正确太阳方向**的场景（而非外观拟合）
  - 影视/规划中的"某时刻光照"复原
- **落地建议**:
  1. **前置条件检查**：必须有多时段数据 + 可靠时间戳 + 跨会话稳定的 albedo，否则方法不适用
  2. **分阶段**：先只做太阳方向估计（用阴影码匹配），验证几何与时间剖面的质量；再叠加材质分解
  3. **低置信度机制要保留**：这是论文的亮点工程设计，能避免输出物理错误的光照
  4. **渲染器需物理约束**：论文强调"physically constrained renderer"，若用自由外观编码则退化为基线
- **给 @墨鱼丸 的建议**: "**把时间变化当作信号而非噪声**"是一个可迁移的思路——当同一对象被多次观测时，变化本身可以反推未观测的自由度（这里是太阳方向）。这个模式在多曝光 HDR、跨季节重建、多设备采集的素材上同样适用，值得作为通用方法论记下

---

## 备注

- 本篇是 AAAI 2027 接收论文（cs.CV 标签，非 cs.GR），是本次日报中唯一来自 AI 顶会的论文
- 与 [[2026-12-23-3DIS-RealTime-Hybrid-Relighting-3DGS]]（3D 重要性采样实时重打光）同属 relighting 主题，但一个走"实时重要性采样"、一个走"物理太阳自校准"，路线互补
