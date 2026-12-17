---
type: paper
created: 2026-12-17
updated: 2026-12-17
tags: [paper, CFD, hypersonic, heat-pipe, FSI, thermoelastic, POD, reduced-order, multi-fidelity, leading-edge]
status: processed
domain: fluid
agent: caixin
source: https://arxiv.org/abs/2612.25412
---

# Multi-Fidelity Fluid-Thermal-Structural Assessment of Heat-Pipe-Cooled Hypersonic Leading Edges

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Multi-Fidelity Fluid-Thermal-Structural Assessment of Heat-Pipe-Cooled Hypersonic Leading Edges |
| **作者** | Nishchal Poudel, Kourosh Shoele（FAMU-FSU College of Engineering, Florida State University） |
| **发表** | arXiv:2612.25412 [physics.flu-dyn; physics.app-ph], 2026-12-15；53 页，30 图 |
| **链接** | [原文](https://arxiv.org/abs/2612.25412) |
| **DOI** | https://doi.org/10.48550/arXiv.2612.25412 |

---

## 核心贡献

> **两阶段多保真方法：一维解析楔形热管模型做快速筛选 → 选型后用"可压缩流求解器 + 有限元热弹性求解器 + POD 降阶热管模型"做分区式流-热-固耦合。关键区别：热管响应由壁温分布驱动，是空间分布的，而非规定内冷温度或热流。**

**核心量（Mach 7 标称配置）：**

| 结果 | 数值 |
|------|------|
| 前缘峰值温度降低 | **约 185 K** |
| 下游壁温升高 | **约 140 K**（产生**显著更平坦**的温度剖面） |
| 峰值壁面摩擦系数降低 | **约 3.2%** |
| 积分湿壁阻力降低 | **仅 0.16%**（因为**压力阻力占总阻力约 90%**） |

**最重要的工程警示（论文明确强调）：**
> **热管冷却可以降低前缘应力，但会增加固定支撑附近的应力。更低的前缘温度并不意味着整个结构的应力更低。**

---

## 技术方案

### 核心思想

**多保真工作流：**

```
阶段 1：一维解析楔形热管模型
  ├─ 扫描：Ma × 高度 × 热管长度 × 壁厚 × (壁/芯/工质)组合
  ├─ 输出：可行性图 (design map)
  └─ 筛选：满足热学与内部运行准则的配置
                    ↓
阶段 2：分区式 FTSI 耦合
  ├─ 可压缩流求解器（CFD）
  ├─ 有限元热弹性求解器（FEM）
  └─ POD 降阶热管模型（ROM）
       ↑ 壁温分布 → 热流重分布 + 毛细压力/蒸气速度指标
       ↓ 热流 → 固体
       （结构位移不回传网格）
```

**关键区别（作者的定位）：**
- 已有工作（Gopinath et al. 主动冷却燃烧室面板；Horing et al. 冲压发动机进气道）**规定内部冷却温度或热流**
- 本文**纳入温度驱动的空间分布热管响应**，含**液体回流与蒸气流动的运行指标**

**热管模型（Kasen et al. 楔形解析公式）** 包含：
- 通过壁与芯的导热
- 蒸发与凝结
- **可压缩蒸气输运**
- 毛细液体回流

### 关键技术

| 技术 | 说明 |
|------|------|
| **解析楔形热管模型** | 一维，Kasen et al. 公式；快速筛选 |
| **POD 降阶热管模型 (ROM)** | 用**壁温分布的 Legendre 系数**预测空间分布热流 + 标量运行指标 |
| **多项式回归** | 归一化 Legendre 系数 → POD 幅值 + 标量输出 |
| **分区式 FTSI** | CFD ↔ 热弹性 FEM 通过气动载荷、壁面运动、热条件耦合 |
| **不动网格的位移评估** | 结构位移在固体上评估，**不更新流动网格**（单向结构→流的耦合） |
| **薄 SVD** | 构造 POD 模态 |
| **方差准则选模态数** | 用保留奇异值代表的中心化快照方差比例 |
| **可行性图** | Ma-高度平面上的接受区域 |

---

## 公式

### 降阶热管模型

**Legendre 系数 → POD 幅值：**
$$
\mathbf{c}(T_w) \in \mathbb{R}^{n_c} \ \xrightarrow{\ \text{polynomial regression}\ }\ \mathbf{a} \in \mathbb{R}^{n_m}
$$

**热流重构：**
$$
\mathbf{q} = \bar{\mathbf{q}} + \sum_{m=1}^{n_m} a_m\,\boldsymbol{\phi}_m
$$

**POD 模态数选择：**
$$
\frac{\sum_{i=1}^{n_m}\sigma_i^2}{\sum_{i=1}^{N}\sigma_i^2} \ge \text{阈值}
$$

**本文：$n_m = 6$（degree-6 投影），对应中心化训练快照矩阵平方奇异值的某一比例**

### 闭合管道的热平衡

$$
\int \mathbf{q}\, ds = 0
$$

（梯形积分严格为零，与闭合管平衡一致。）

---

## 代码片段

```python
# 概念伪代码：耦合 FTSI 中的热管 ROM
class HeatPipeROM:
    def __init__(self, geometry, n_modes=6, n_coeffs=7):
        # 每个几何构型单独训练一个数据集与 POD 基
        self.legendre_basis = build_legendre(n_coeffs)
        self.pod_modes = None; self.mean_flux = None
        self.poly_map_pod = None
        self.poly_map_scalars = None   # 蒸气温度/毛细压力/蒸气 Mach

    def train(self, wall_temp_samples, solver):
        # 1) 对每个采样壁温廓线，解一维热管方程
        snaps = []
        for T in wall_temp_samples:
            q, scalars = solver.solve_1d_heatpipe(T, self.geometry)
            snaps.append(q)
        # 2) 薄 SVD -> POD 模态
        U, S, V = thin_svd(center(snaps))
        self.pod_modes = U[:, :self.n_modes]
        self.mean_flux = mean(snaps)
        # 3) 多项式回归: Legendre 系数 -> POD 幅值 & 标量输出
        self.poly_map_pod = fit_polynomial(legendre_feats, pod_amplitudes)
        self.poly_map_scalars = fit_polynomial(legendre_feats, scalar_targets)

    def evaluate(self, wall_temperature):
        # 壁温 -> Legendre 系数（归一化）
        c = project_legendre(wall_temperature, self.legendre_basis)
        # 注意: 平均系数可能落在训练盒下界之外 -> 外推
        a = self.poly_map_pod(c)
        q = self.mean_flux + sum(a[m]*self.pod_modes[:,m] for m in range(len(a)))
        scalars = self.poly_map_scalars(c)   # 蒸气温度, 毛细压力, 蒸气 Mach
        return q, scalars

# 耦合循环
for outer in range(n_outer):
    cfd.solve()                       # 可压缩流 -> 壁面热流 + 压力 + 壁温
    q_hp, hp_scalars = hp_rom.evaluate(cfd.wall_temperature)   # ROM
    fem.solve(cfd.loads, cfd.wall_motion, q_hp)  # 热弹性
    # 注意: 结构位移不回传 CFD 网格
```

---

## 实验结论

### 阶段 1：解析筛选

**四种壁-工质组合：**

| 组合 | Mach 范围 | 特点 |
|------|----------|------|
| **IN718 / 钠** | 低 Mach 段 | 占据采样域的低 Mach 部分 |
| **IN718 / 锂** | 中 Mach 段 | **锂把计算运行域扩展到更高温度与 Mach** |
| **TZM / 锂** | 高 Mach 段 | |
| **C-103 / 锂** | 高 Mach 段 | 锂结果还展示了**壁材如何改变基于温度的边界** |

- 共同几何：鼻半径、楔形半角、宽度、芯厚固定
- 规定的芯渗透率、孔隙率、孔半径固定
- 扫描：壁厚若干档 × 平直长度若干档 × Mach 增量 × 高度增量（从海平面起）
- 输出：Ma-高度平面上的**接受区域**（含 IN718/钠、IN718/锂的填充区域、其重叠、以及追加的 TZM/锂、C-103/锂）
- **毛细与蒸气流准则限制了采样域的特定部分**

### 阶段 2：耦合 FTSI 结果（Mach 5 与 Mach 7）

**5.2.1 基线 vs 热管**

- 热管把热量**从前缘尖端移开**
- **峰值壁温降低约 185 K**，**下游壁温升高约 140 K** → 轴向温度剖面**显著更平坦**
- ⚠️ **Mach 7 的更高运行温度表明：峰值温度的降低必须与"到材料温度极限的剩余裕度"一并考虑**

**5.2.2 几何修改 → 冷却与变形的权衡**

| 修改 | 热学效果 | 结构效果 |
|------|---------|---------|
| **加长机体与热管** | 最大壁温降低；输运热量增加 | **最大位移增大**（最长机体比标称情形大约某倍数） |
| **增大尖端悬伸 (tip standoff)** | 输运热量**减少**，鼻部温度**升高** | — |
| **最小毛细压力指标** | **保持为正**，且随机体长度**增加** | — |

→ **在允许的变形余量与连接约束内，更长构型提供更好冷却。**

**5.2.3 迎角 (AoA) 效应**

- **迎角增大 → 迎风面与背风面温差增大 → 横向变形增大**
- 但在所研究的范围内，**峰值壁温与最大位移变化不大**

**5.2.4 热管运行极限指标**

- **准定常热管历史在"规定激活阈值刚被越过之后不久"给出最大的蒸气-Mach 指标**，随后在更高的固体温度状态下反而变小
- 毛细压力与输运热量的历史在后期**变化更慢**
- → **"刚激活后"的时段被标记为需要进一步瞬态评估的条件**

**5.2.5 热管冷却对外部气动的影响**

- 标称 Mach 7 配置：壁温重分布使**峰值上壁摩擦系数降低约 3.2%**
- **粘性阻力降低约某值**
- ⚠️ **总阻力仅降低 0.16%**，因为**压力阻力约占总阻力的 90%**
- 结论：在**层流假设下**气动力变化很小；**但边界层稳定性与转捩的影响尚未评估**

### 降阶模型精度（Figure 7，Mach 7 上壁温度廓线）

- 节点温度从鼻部降到下游某值；**degree-6 投影**跟随该下降
- 壁面节点上：**RMS 误差与最大逐点误差**均在可接受范围
- **50 点热管网格上，热流剖面以相对离散范数一致**（高度吻合）
- 标量极限：定常模型与 ROM 的值**均为正**（毛细压力），且**均超过筛选阈值**
- ⚠️ **稳态模型的值超过 1，而 ROM 的值没有** → ROM 在该点**低估了蒸气 Mach**
- **该测试包含外推**：平均 Legendre 系数 **0.xx，低于 ROM 训练盒的下界**（更高次系数在界内）
- 梯形积分的热流为零，与闭合管平衡一致；**蒸发器峰值主导线性尺度图**

### 工程设计含义

> 这些结果支持**基于"热-结构-运行"的综合响应来做设计选择**，而非仅依据峰值温度降低。

---

## 局限性

1. **准定常热管模型**：无法确定启动与机动响应的工作包线；**未模拟启动或快速加热变化**
2. **结构位移不回传流动网格** → 非完全双向耦合
3. **ROM 需要外推**（平均 Legendre 系数可能落到训练盒外）；**ROM 低估了蒸气 Mach**（未超过 1 而稳态模型超过）
4. **每个几何构型需单独训练 ROM**（壁厚/芯/蒸气通道几何在训练中固定，非独立输入）
5. **层流假设**下的气动结论；**边界层稳定性与转捩完全未评估**
6. **4–6 次 Legendre 系数**可能不足以描述强非均匀壁温
7. **53 页**，方法复杂，工程实现门槛不低

---

## 相关工作

- **Kasen et al.** — 解析楔形热管模型（本文的基础）
- **Chen et al.** — 圆柱前缘的时间自适应耦合框架
- **Gopinath et al.** — 主动冷却冲压燃烧室面板的三维流-热-固分析
- **Horing et al.** — 冲压进气道的双向耦合 CFD/FEM（规定内冷温度）
- 烧蚀材料（Apollo, Orion, Mars Science Laboratory）、RCC（Columbia 事故）、X-43A
- Hori, Budd, et al. — POD/降阶热管模型

---

## 实现建议

- **实现难度**: ⚠️ **高** — 需要：可压缩 CFD 求解器 + 有限元热弹性 + 一维两相热管模型 + POD 降阶 + Legendre 投影 + 分区式耦合
- **预期性能**: ROM 加速 FTSI 内重复的热管评估；degree-6 投影在 50 点网格上热流高度吻合
- **适用场景**:
  - ✅ **高超声速前缘/鼻锥的热防护设计**
  - ✅ **需要多保真筛选流程的工程设计**（解析筛选 → 高保真评估）
  - ✅ **热管/两相传热的空间分布效应**
  - ⚠️ 需要完整双向耦合的场合
  - ❌ 快速变工况（启动/机动）
- **落地要点**:
  1. **两阶段流程能省大量算力**：先用解析模型把设计空间缩小 1–2 个数量级
  2. **监控 ROM 的外推**：若平均 Legendre 系数落到训练盒外，该结果不可信
  3. **必须同时看峰值温度和剩余材料裕度**——降温 185 K 不代表安全
  4. **必须同时看应力分布，不能只看前缘**——支撑处应力可能上升
  5. **气动收益有限**（总阻力仅降 0.16%，压力阻力占 90%）→ **不要指望热管带来显著气动收益**
  6. **刚激活后的时段需专门做瞬态分析**——蒸气 Mach 峰值在那里
  7. 每个几何构型单独训练 ROM → 设计迭代时要重训
  8. 长度设计要同时满足**变形余量**约束
