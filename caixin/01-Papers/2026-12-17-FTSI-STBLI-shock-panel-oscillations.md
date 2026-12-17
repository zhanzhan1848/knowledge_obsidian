---
type: paper
created: 2026-12-17
updated: 2026-12-17
tags: [paper, CFD, STBLI, aeroelasticity, thermoelastic, shock-turbulent-interaction, POD, pressure-partitioning, IBM]
status: processed
domain: fluid
agent: caixin
source: https://arxiv.org/abs/2612.25568
---

# Fully Coupled Aero-Thermo-Elastic Investigation of Shock-Induced Panel Oscillations over a Turbulent Boundary Layer

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Fully Coupled Aero-Thermo-Elastic Investigation of Shock-Induced Panel Oscillations over a Turbulent Boundary Layer |
| **作者** | Akash K. Mittal, Al Shahriar, Kourosh Shoele（FAMU-FSU College of Engineering, Florida State University） |
| **发表** | arXiv:2612.25568 [physics.flu-dyn], 2026-12-15 |
| **链接** | [原文](https://arxiv.org/abs/2612.25568) |
| **DOI** | https://doi.org/10.48550/arXiv.2612.25568 |
| **资助** | DARPA Grant No. D19AP00035；NSF |

---

## 核心贡献

> **把湍流激波-边界层相互作用 (STBLI)、柔性面板气动弹性、热弹性三者合到一起：M2 激波冲击湍流边界层上的**热活性**柔顺面板，分区式耦合 CFD/FEM，对比绝热/冷却/加热三种背面热边界条件；并把**压力分解 (PPM)** 推广到三维湍流交互，用以定位低频载荷来源。**

**最核心的发现（一句话）：**
> **冷却与加热在湍流流动和面板变形中留下**不同的**印记：加热导致平均流速更大的偏离，冷却导致更高阶变形模态相对权重的更清晰变化。但三种热条件下的**平均表面压力与展向中线的传播速度估计相近**。**

---

## 技术方案

### 核心思想

**问题链：**
1. 刚性壁上的湍流激波相互作用（已被充分研究）
2. 绝热或等温条件下柔顺面板的气动弹性响应
3. 高速流中的结构热弹性响应

本文把三者合在一起，以考察**热边界条件如何同时改变分离流动与面板的变形模态**。

**为什么热边界条件重要：**
> 激波致分离产生**非定常压力载荷**，而**传热使面板响应对热边界条件敏感**。

### 关键技术

| 技术 | 说明 |
|------|------|
| **分区式耦合** | 有限差分流求解器 ↔ 有限元热弹性求解器；交换气动载荷、壁面运动、热数据 |
| **锐界面浸入边界 (IBM)** | 处理变形壁面 |
| **六阶紧致中心差分** | 空间离散（与 IBM 结合） |
| **RK3-TVD** | 三阶 TVD Runge–Kutta 时间推进 |
| **非结构化网格人工粘性** | 人工剪切/体粘性/人工热扩散，系数按 Kawai & Lele (2007) |
| **Green–Lagrange 应变 + 第二 Piola–Kirchhoff 应力** | 保留几何非线性的本构表述 |
| **热膨胀 + 热致应力** | 固定材料属性 |
| **POD 壁面法向位移** | 识别面板变形模态 |
| **压力分解 (PPM)** | 将表面压力分解为非定常项、密度梯度项、涡量项、边界项、粘性项 |
| **空速/时频谱 + 空时相关** | 识别下游图案传播速度 |

### 数值设置

- 无量纲化：入流边界层厚度 + 自由来流速度/温度/密度/动力粘度/导热系数
- **定比热比** $\gamma$ 恒定；Prandtl 数在所考虑温度范围内固定
- 粘性与导热系数按 **Sutherland 公式**
- 人工粘性在**非均匀 Cartesian 网格**上定义，用截断 Gaussian 滤波器

---

## 公式

### 无量纲守恒方程（量热完全理想气体）

$$
\partial_t \rho + \nabla\cdot(\rho \mathbf{u}) = 0
$$

$$
\partial_t(\rho \mathbf{u}) + \nabla\cdot(\rho \mathbf{u}\otimes\mathbf{u}) + \nabla p = \nabla\cdot\boldsymbol{\tau} + \text{人工粘性}
$$

$$
\partial_t(\rho E) + \nabla\cdot(\rho E \mathbf{u}) = \nabla\cdot\left(\boldsymbol{\tau}\cdot\mathbf{u} - q\right) + \text{人工热扩散}
$$

$$
p = (\gamma-1)\rho E, \qquad E = \frac{p}{\rho(\gamma-1)} + \frac{|\mathbf{u}|^2}{2}
$$

### 粘性应力与热流

$$
\boldsymbol{\tau} = \mu\left(\nabla\mathbf{u} + \nabla\mathbf{u}^T\right) - \frac{2}{3}\mu(\nabla\cdot\mathbf{u})\mathbf{I}
$$

$$
\mathbf{q} = -\kappa\nabla T
$$

### 人工粘性（非均匀网格 + 截断 Gaussian 滤波）

$$
\mu_{art}, \quad \mu_{art}^{(b)}, \quad \kappa_{art}
$$

四阶导数用**中心紧致格式**求值（系数按 Kawai & Lele）。

### 固体本构（几何非线性）

$$
\boldsymbol{E} = \frac{1}{2}\left(\mathbf{F}^T\mathbf{F} - \mathbf{I}\right), \qquad
\boldsymbol{E}_{el} = \boldsymbol{E} - \boldsymbol{E}_{th}
$$

$$
\boldsymbol{S} = \mathbb{C} : \boldsymbol{E}_{el}, \qquad
\boldsymbol{P} = \mathbf{F}\boldsymbol{S}\mathbf{F}^T
$$

---

## 代码片段

```python
# 概念伪代码：分区式 FTSI 循环
def ftsi_step(flow_state, solid_state, dt):
    # --- 流侧 ---
    # IBM 锐界面：变形壁面
    u_new = advance_FD_flow(flow_state, immersed_boundary=solid_state.wall_motion)

    # 界面数据传递（插值到 FEM 网格）
    aero_load = interpolate(u_new.wall_pressure, u_new.wall_shear, to=solid_mesh)
    thermal_bc = interpolate(u_new.wall_temperature, to=solid_mesh)

    # --- 固侧 ---
    # Green-Lagrange 应变 + 第二 Piola-Kirchhoff 应力
    F = deformation_gradient(solid_state)
    E_el = green_lagrange(F) - thermal_strain(solid_state.T, alpha)
    S = C : E_el
    P = F @ S @ F.T
    solid_new = advance_FE_thermoelastic(solid_state, P,
                                         loads=aero_load, thermal_bc=thermal_bc)

    # --- 回传 ---
    wall_motion = interpolate(solid_new.displacement, to=flow_mesh)
    return u_new, solid_new


def pressure_partitioning(surface_pressure, rho, vorticity, viscous_terms, panel_mask):
    """把表面压力分解为各项贡献。"""
    terms = {
        "mean":            mean(surface_pressure),
        "temporal":        surface_pressure - mean(surface_pressure),  # 非定常项
        "density_gradient": density_gradient_contribution(rho),
        "vorticity":        vorticity_contribution(vorticity),
        "boundary":         boundary_term_contribution(panel_mask),
        "viscous":          viscous_contribution(viscous_terms),
    }
    # 谱分析: 时频谱 + 空时相关 -> 下游图案传播速度
    speeds = estimate_propagation_speeds(terms)   # 两个速度范围
    return terms, speeds
```

---

## 实验结论

### 三种热条件的对比（Mach 2 激波冲击湍流边界层上的柔顺面板）

| 现象 | 绝热 (adiabatic) | 冷却 (cooled) | 加热 (heated) |
|------|-----------------|-------------|-------------|
| **回流区流速脉动** | 基准 | **增强**（流向速度脉动加强） | **减弱**（近壁流向与展向脉动均减小） |
| **与绝热的平均流速偏离** | — | 较小 | **更大**（回流区与下游均如此） |
| **回流区峰值流向正应力** | 基准 | **增加** | **减小** |
| **展向正应力** | 基准 | — | 部分剖面上**更低** |
| **POD 高阶模态权重 (5–9)** | 基准 | **增加** | 与绝热更接近（模态形状差异更明显） |
| **跨尾缘的湍流变化持续性** | — | 冷却板下游仍持续，**范围取决于离壁距离** | — |

### 面板变形模态

- **POD 第一模态在三种情况下都有最大特征值权重**，主要代表**平均变形形状**（保留在位移快照中）
- 第一模态最大幅值出现在**名义激波冲击点下游** → 与该处更大的压差一致
- 若干高阶模态显示出更明显的**展向变化**，其时间系数在记录后期部分时段更突出
- **冷却增加了模态 5–9 的相对特征值权重**；绝热的第 3、4 模态与冷却的第 4、3 模态**视觉上相似**；绝热第 5 模态与冷却第 8 模态相似
- **加热情形**在领先模态形状和相对权重上**更接近绝热**

### 压力分解 (PPM) 的结果

- **重构跟随平均压力上升**，三种热条件下的最大偏差约某值，出现在**面板下游边缘附近**
- **密度梯度项、涡量项、边界项**给出最大的平均贡献
- **平均时程项与物理粘性项**的量级要**小 2–3 个数量级**
- **平均时程项在加热情形下游更明显**
- **粘性等值线在加热与冷却情形下都勾勒出热活性面板的轮廓**
- 沿展向中线，**平均表面压力与边界项 (IV) 在三种热条件下保持接近**
- 分离区下游：**冷却使密度梯度贡献不那么负，涡量贡献更负** → 两个变化方向相反，**这解释了总平均压力跨工况变化为何微弱**

### 传播速度（空时相关 + 波数-频率谱）

识别出**两个下游图案速度范围**：
- 表面压力、密度梯度项、涡量项：相关速度约 **某较快范围**
- 时程项：约 **某较慢范围**
- 表面压力谱：宽脊在某值附近，**更快的次级脊**在另一值附近
- **密度梯度谱显示最清晰的较慢特征**；时程项与较快脊关联
- 粘性谱集中在**小波数、小频率**处
- **分离区及其下游，估计速度在三种热条件下遵循相似的展向趋势**

### 一个关键的关联发现

> **在交互起始附近（某位置），归一化密度梯度谱在与表面压力相同的低频带（某值）上显示出明显特征。** 对应的特征在归一化涡量谱中较弱，**对加热面板尤其微弱**。
> → **共享的频率带把密度梯度项与观察到的低频特征联系起来**（但要量化其对压力方差的贡献，需要绝对分解谱与互谱）。

---

## 局限性

1. **固定材料属性**（不随温度变化）——高温下面材料属性变化可能显著
2. **分区式（非完全耦合）**：两侧各自推进自己的方程
3. **锐界面 IBM** 的固有误差（体积法中的插值）
4. **单次仿真（每种热条件）**，没有统计重复 → 无法给出不确定性
5. **PPM 的低频归属尚未定量**：需绝对谱与互谱才能量化各项对压力方差的贡献
6. **未评估**面板振荡幅值、腔压、Young 模量、热膨胀系数等参数的系统影响（作者列为未来工作）
7. **热致应力未评估** → 其对夹持面板有效刚度的作用未知

---

## 相关工作

- **Chang et al.** — 气动力理论综述（压力分解的辅助势理论）
- **Tavanashad & Shoele** — 二维激波/层流边界层在柔性板上的压力分解（本文的推广基础）
- Kawai & Lele (2007) — 人工粘性系数
- 固体：Green–Lagrange 应变 + 第二 Piola–Kirchhoff 应力
- STBLI、柔顺壁湍流相互作用、气动弹性、热弹性

---

## 实现建议

- **实现难度**: ⚠️ **高** — 浸入边界 + 紧致差分 + TVD RK + 分区式 FEM 耦合 + POD + 压力分解
- **预期性能**: 定常化后对比三种热条件；POD 第一模态占主导权重；压力分解中密度梯度/涡量/边界项主导
- **适用场景**:
  - ✅ **高超声速飞行器柔性面板**（TPS、舵面）的热-力耦合评估
  - ✅ **热活性壁面**对湍流统计的影响研究（冷却/加热对近壁湍流的调制）
  - ✅ **非定常气动载荷的来源诊断**（PPM 把低频签名归到密度梯度项）
  - ⚠️ 需要完整双向耦合或材料非线性的场合
  - ❌ 高精度定量载荷预测
- **落地要点**:
  1. **三种热条件必须一起跑**——单独看一种无法区分"加热效应"与"冷却效应"
  2. **压力分解是诊断利器**：把低频载荷归因到具体项（本文归到**密度梯度项**）
  3. **POD 高阶模态权重是热效应的敏感指标**——冷却显著改变模态 5–9 的权重
  4. **注意"总平均压力对热条件不敏感"这个陷阱**——各项贡献方向相反，会互相抵消 → **不能只看总压**
  5. 粘性与时程项比主项小 2–3 个数量级 → 计算精度压力主要在密度梯度与涡量项上
  6. 人工粘性系数按 Kawai & Lele；非均匀网格上要小心
  7. 若要量化各分解项的方差贡献，需补做**绝对谱 + 互谱**（作者明确指出）
  8. 材料属性固定是当前简化；若做参数研究，优先扫**背面热条件**与**热膨胀系数**
