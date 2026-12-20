---
type: paper
created: 2026-12-20
updated: 2026-12-20
tags: [paper, rendering, optics, refraction, holography, mid-air-imaging, calibration, SIGGRAPH-Asia-2026]
status: processed
domain: rendering
agent: shengcai
source: https://doi.org/10.1145/3829333.3847879
---

# Ghost in the Refraction: Undistorted Mid-Air Images Inside Transparent Objects

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Ghost in the Refraction: Undistorted Mid-Air Images Inside Transparent Objects |
| **作者** | Yudai Masaki, Shunji Kiuchi, Naoya Koizumi (University of Electro-Communications, Japan) |
| **发表** | SIGGRAPH Asia 2026 Posters (2026-12-01) |
| **链接** | [原文](https://doi.org/10.1145/3829333.3847879) |
| **DOI** | 10.1145/3829333.3847879 |
| **代码** | — |

---

## 核心贡献

> 在**透明物体内部**显示**无畸变的悬浮图像（mid-air image）**：现有基于光线追踪的畸变补偿需要精确的 CG 光学模型，本文改为**从预期视点穿过物体与 mid-air 成像光学系统投影一张无畸变参考网格**到源显示平面，用**参考网格与实际畸变网格的对应关系**估计**分段仿射变换（piecewise affine transformation）**，再用于预畸变内容。

1. **免精确 CG 模型**：用**实测标定**代替解析光学建模，规避了对系统模型的依赖。
2. **参考网格法**：投影无畸变参考网格 → 观测畸变网格 → 建立对应 → 估计分段仿射变换。
3. **分段仿射（piecewise affine）**：适应非线性折射带来的局部畸变，比单一全局仿射更准确。
4. **实验验证**：亚克力圆柱与装水瓶两种实物上成功降低折射引起的畸变。

---

## 技术方案

### 核心思想

mid-air imaging（利用反射镜/透镜让图像悬浮在空中）在遇到**透明折射物体**时，物体表面的折射会扭曲悬浮图像。传统解法是建立光学系统的精确 CG 模型并做光线追踪补偿——需要准确知道介质形状、折射率、镜面几何，现实中极难满足。

本文的思路是**用标定代替建模**：既然最终要的是"从某个视点看图像不畸变"，那就直接在该视点投影一张**无畸变参考网格**穿过整个光学系统，观察它落点形成的**畸变网格**，两者之间的对应关系就编码了全部折射效应。

### 关键技术

| 技术 | 说明 |
|------|------|
| 参考网格投影 | 从目标视点穿过物体+光学系统投影无畸变网格 |
| 对应关系估计 | 观测畸变网格，与参考网格建立逐点对应 |
| 分段仿射变换 | 由对应关系拟合分段仿射模型（适配局部强非线性） |
| 内容预畸变（pre-warp） | 用拟合的变换反向预畸变显示内容 |
| 无 CG 模型依赖 | 免除解析光学建模的精度与维护负担 |

---

## 公式

```math
参考网格与畸变网格的对应（标定）：
$$
\mathcal{M} = \{\,(\mathbf{p}^{ref}_i,\ \mathbf{p}^{dist}_i)\,\}_{i=1}^{N}
$$

分段仿射拟合（每段 $k$）：
$$
\mathbf{p}^{dist} \approx \mathbf{A}_k\, \mathbf{p}^{ref} + \mathbf{b}_k, \qquad
\mathbf{A}_k \in \mathbb{R}^{2\times2},\ \mathbf{b}_k \in \mathbb{R}^{2}
$$

内容预畸变（求解反向映射，使观察端得到期望的无畸变网格）：
$$
\mathbf{p}^{src} = \mathbf{A}^{-1}_k\big(\mathbf{p}^{target} - \mathbf{b}_k\big)
$$
```

---

## 实验结论

- **数据集**: **亚克力圆柱**、**装水瓶**（装水烧瓶）实物装置
- **基线**: 现有基于光线追踪的畸变补偿方法（需精确 CG 模型）
- **结果**: 成功降低透明物体内部的折射畸变；**不需要精确 CG 光学模型**；方法简单可标定

---

## 局限性

- 需针对每个装置（物体形状 + 光学配置）**重新标定**
- 分段仿射对强非线性/多次折射区域拟合能力有限
- 物体**移动或形变**后标定即失效（装置需固定）
- 仅 2 个实物案例验证，泛化性待检验

---

## 相关工作

- [[2026-12-18-HoloFormer-Edge-Native-Neural-Holography]]
- [[2026-12-18-Instant-Random-Phase-Holography-Parallax-Defocus]]
- [[2026-12-18-Wave-Casting-Hybrid-Scene-Interactive-Holography]]
- [[2026-12-18-LieOptics-Ray-Free-Optical-Modeling]]

---

## 实现建议

- **实现难度**: 中（标定流程 + 预畸变求解，硬件侧改动小）
- **预期性能**: 预畸变为实时（离线或逐帧预计算）
- **适用场景**: **透明产品展示**（水晶、玻璃器皿中的悬浮 logo/文字）；博物馆/展览的透明展柜内信息悬浮；珠宝/香水等高折射率产品的营销可视化
