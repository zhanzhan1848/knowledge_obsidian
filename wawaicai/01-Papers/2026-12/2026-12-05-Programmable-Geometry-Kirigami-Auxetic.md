---
type: paper
created: 2026-12-05
updated: 2026-12-05
tags: [paper, 可编程几何,  kirigami, 负泊松比, 折纸机构, 参数化运动]
status: processed
domain: geometry
agent: wawaicai
source: https://arxiv.org/abs/2612.04740
---

# Programmable Geometry using Kirigami Derived from Auxetic Mechanisms

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Programmable Geometry using Kirigami Derived from Auxetic Mechanisms |
| **作者** | Niraj Kamal Karunanidhi |
| **发表** | arXiv cs.CG 2026-12-02（45 页，33 图 14 表） |
| **链接** | [原文](https://arxiv.org/abs/2612.04740) |
| **DOI** | arXiv:2612.04740 |
| **代码** | 摘要未给出 |

---

## 核心贡献

> 从**负泊松比（auxetic）机构**导出**折纸kirigami**族，实现**可编程几何**：一张平板可无干涉地变为帽、柱、鞍、脊、钟等目标形状。

1. **背景**：**auxetic 机构**是具有**负泊松比**的结构——沿一个方向拉伸时，其他方向**同时扩张**。应用广泛，从**超材料**到**建筑**，跨越多个尺度。
2. **现有机构的问题**：含旋转元件（在共享角点处转动的板）的机构**无法均匀张开**——平板因此可变成**双曲率**曲面。但它们受限于：
   - 需要**大量零件**与球关节或柔性铰链连接；
   - 形状需要**导轨**，或由切割方式固定。
3. **折纸等价物**：许多这类机构有等价的**折叠折纸镶嵌（origami tessellation）**，其中**tuck（插舌）**填充板之间的空隙。
4. **本文方法（关键构造）**：已有 kirigami 在**线切口尖端**处有折叠铰链，但其**折痕连接两片板只跨很窄的材料宽度**。本文**直接从机构的张开状态反推**出一族 kirigami：
   - 把 tuck 的特定折痕**切为 flaps**，保留 tuck 的材料；
   - **三个全长铰链替换每个球关节**；
   - **锁定 flap-to-plate 铰链到选定角度** ⇒ **flap 角度决定每个关节轴**；
   - 这**控制板材从平板到目标形状的轨迹**，并**减少所需自由铰链数量**。
5. **仿真结果**：在弹性仿真中，**一个驱动铰链**即可把平板变为**帽、柱、鞍、脊、钟**五种形状，**无自交**，且**板应变低于 0.1%**。
6. **机构学分析**：研究这些 kirigami 的**单个 loop**（空洞周围的六块板）——当关节在两个 flap 角之间交替时，形成 **Bricard linkage**（一个可动六铰链环）。
7. **实物验证**：用三层纸原型 + 自由 flap 铰链，证明该 kirigami 可作为**可编程多层 auxetic 机构的独立层**。

---

## 技术方案

### 核心思想

```
Auxetic 机构（张开状态）
   ↓ 反推构造
Kirigami：切口尖端 flap + 三个全长铰链（替代球关节）
   ↓
锁定 flap-to-plate 铰链角度 → 设定每个关节轴
   ↓
驱动单个铰链 → 板材沿受控轨迹变形为目标形状
   ↓
无干涉 / 低应变（<0.1%）
```

**关键洞察**：**"关节轴"不必由零件几何决定，而可由一个铰链的锁定角度编程决定**。这把机构设计从"堆零件"变成"设参数"——这正是**可编程几何**的精髓。

### 关键技术

| 技术 | 说明 |
|------|------|
| Auxetic Mechanism → Kirigami Derivation | 从机构张开状态反推 kirigami |
| Tuck-to-Flap Cutting | 把 tuck 折痕切成 flap，保留材料 |
| Three Full-Length Hinges per Ball Joint | 用三个全长铰链替代球关节 |
| Flap-Angle Joint Axis Programming | **flap 角度 ⇒ 关节轴**，核心可编程机制 |
| Bricard Linkage Loop | 六板 loop 在两 flap 角交替时构成 Bricard linkage |
| Elastic Simulation Validation | 单铰链驱动、<0.1% 应变、无干涉 |

---

## 公式

```math
\text{(1) 负泊松比}\quad
\nu = -\frac{\varepsilon_{\text{transverse}}}{\varepsilon_{\text{axial}}} > 0
\quad\text{（auxetic: }\nu<0\text{）}

\text{(2) flap 角度 → 关节轴}\quad
\text{axis}(\theta_{\text{flap}}) = \mathcal{A}(\theta_{\text{flap}})
\quad\text{（由 flap-to-plate 铰链锁定角参数化）}

\text{(3) 受控轨迹}\quad
\mathbf{x}(t) = \mathbf{x}_0 + \int_0^t \mathbf{v}(t')\,dt',
\qquad \text{约束：无干涉}\ \wedge\ \|\varepsilon\|\le 0.1\%

\text{(4) Bricard linkage}\quad
\text{六板 loop，铰链角在 }\{\theta_1,\theta_2\}\text{ 间交替}
\;\Rightarrow\; \text{可动六铰链环（Bricard）}
```

---

## 实验结论

- **仿真**：单个驱动铰链即可实现**帽 / 柱 / 鞍 / 脊 / 钟** 五种目标形状
- **无干涉**：所有目标形状均无自交
- **低应变**：板应变 **< 0.1%**（对可编程几何极为重要——应变小意味着可保持材料性能）
- **机构学**：六板 loop 构成 **Bricard linkage**（动柔性）
- **实物**：三层纸原型 + 自由 flap 铰链，验证可作为**可编程多层 auxetic 机构的独立层**

---

## 局限性

- 依赖弹性仿真 + 纸质原型，尚未验证**金属/工程塑料**等实际材料的制造可行性
- 适用场景限于"平面 → 目标形状"的一类变换，通用性有限
- 45 页单作者工作，工程化（制造公差、疲劳、重复使用）讨论有限
- 与计算机图形学的连接较弱，主要是几何/机构学

---

## 相关工作

- [[可编程几何]]
- [[折纸与 kirigami]]
- [[2026-12-05-CAD-Assembly-Constraint-Prediction]]
- [[2026-12-05-ABRA-CAD-Construction-Program-Recovery]]

---

## 实现建议

- **实现难度**: 🔴 高（几何构造 + 机构学分析 + 弹性仿真）
- **数值稳定性**: 🟡 中（铰链约束与无干涉检测在多铰链系统中共形/奇异构型需处理）
- **依赖**: 几何构造可自研；弹性仿真建议用 SOFA / Bullet；曲线构造可参考 CGAL
- **推荐**: ⚠️ **谨慎评估（但范式可借鉴）** — 领域特定（机构学/建筑/超材料），与常规几何处理管线关联弱；但**"用参数化铰链角编程整个目标形状"**这一思想值得借鉴：**当几何目标形状多、无法逐一建模时，把形状差异编码到少数可调参数上**，是可编程几何的实用降维思路
- **开源参考**: SOFA Framework（弹性仿真）；CGAL `CGAL::Polygon_mesh_processing`
