---
type: paper
created: 2026-12-17
updated: 2026-12-17
tags: [paper, CFD, thermal-hydraulics, porous-media, HTGR, nuclear, validation, digital-twin, conjugate-heat-transfer]
status: processed
domain: fluid
agent: caixin
source: https://arxiv.org/abs/2612.26588
---

# A transient thermal-hydraulics module for pebble-bed HTGR cores

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | A transient thermal-hydraulics module for pebble-bed HTGR cores |
| **作者** | Seow Chun Yong, Tan Zhe Chuan, Xiao Sicong, Ricky Ang（Singapore University of Technology and Design + National University of Singapore / Nuclear Research and Safety Institute） |
| **发表** | arXiv:2612.26588 [physics.comp-ph]，投稿 **Annals of Nuclear Energy**；36 页 |
| **链接** | [原文](https://arxiv.org/abs/2612.26588) |
| **DOI** | https://doi.org/10.48550/arXiv.2612.26588 |
| **许可** | CC BY-NC-ND 4.0 |

---

## 核心贡献

> **二维轴对称多孔介质热-水力求解器：固体与氦冷却剂**各自独立的能量方程**，含热非平衡、相间传热、径向弥散与温度相关材料属性；床层有效导热系数**无拟合参数**；燃料球内瞬态导热用**特征函数展开**。三组基准验证：SANA-1 实验 RMS 误差 23.7/36.9 K，HTR-MODUL-200 与 HTR Code Package 差 8.3 K RMS。**

**定位：为数字孪生提供物理基模型 + 生成瞬态数据集（训练代理模型）。**

---

## 技术方案

### 核心思想

**关键建模选择：**
1. **固体与冷却剂分离的能量方程** → 显式处理**热非平衡 (thermal non-equilibrium)**
2. **床层有效导热系数**：同时包含**接触导热、气体导热、辐射**，**无拟合参数**
3. **燃料球内瞬态导热用特征函数展开** → 直接给出**燃料温度、慢化剂温度、球心温度**三个量

### 关键技术

| 技术 | 说明 |
|------|------|
| **二维轴对称多孔介质表述** | 堆芯 |
| **固体/冷却剂双能量方程** | 热非平衡 |
| **相间传热 (interphase heat transfer)** | 两相之间的换热 |
| **径向弥散 (radial dispersion)** | 冷却剂速度非均匀引起的有效扩散 |
| **温度相关材料属性** | 真实物性 |
| **有效床层导热系数** | 接触导热 + 气体导热 + 辐射，**无拟合参数** |
| **特征函数展开** | 球内瞬态导热 → 燃料/慢化剂/球心温度 |
| **侧反射体通道冷却剂流动模型** | 侧反射体中的流道 |
| **侧反射体核发热模型** | 核热源 |
| **向反应堆腔的传热** | 边界条件 |

---

## 公式

### 双能量方程（多孔介质，热非平衡）

$$
\rho_s c_s \frac{\partial T_s}{\partial t} + \nabla\cdot(\rho_s c_s \mathbf{v}_s T_s)
= \nabla\cdot(k_{\text{eff}}\nabla T_s) + h(T_f - T_s) + q_s
$$

$$
\rho_f c_f \frac{\partial T_f}{\partial t} + \nabla\cdot(\rho_f c_f \mathbf{v}_f T_f)
= \nabla\cdot(k_{\text{eff}}\nabla T_f) + h(T_s - T_f) + q_f
$$

### 有效床层导热系数（三项相加）

$$
k_{\text{eff}} = k_{\text{contact}} + k_{\text{gas}} + k_{\text{rad}}
$$

（**无拟合参数**）

### 径向弥散

$$
\mathbf{j}_{\text{disp}} = -\rho_f c_f\, D_{\text{eff}} \nabla T_f, \qquad
D_{\text{eff}} = D_{\text{molecular}} + \alpha_T \|\mathbf{v}_f\|
$$

### 球内瞬态导热的特征函数展开

$$
T(r,t) = \sum_{n=1}^{\infty} A_n\, \frac{\sin(\lambda_n r)}{\lambda_n r}\, e^{-\lambda_n^2 \alpha t}
$$

由此给出**燃料温度、慢化剂温度、球心温度**。

---

## 代码片段

```python
# 概念伪代码：瞬态求解循环
def solve_transient(mesh, params, t_end):
    Ts, Tf = init_temperatures(mesh)          # 固体 / 冷却剂
    while t < t_end:
        # 1) 冷却剂流动 (侧反射体通道 + 多孔区达西流)
        v_f = solve_coolant_flow(mesh, params)

        # 2) 有效导热系数 (无拟合参数)
        k_eff = contact_cond + gas_cond + radiation   # 三项相加

        # 3) 双能量方程 (热非平衡 + 相间传热 + 径向弥散)
        dTs, dTf = energy_equations(Ts, Tf, v_f, k_eff, h_interphase,
                                    q_nuclear, D_eff)

        # 4) 球内瞬态导热: 特征函数展开 -> 燃料/慢化剂/球心温度
        T_fuel, T_moderator, T_center = eigenfunction_expansion(
            T_s, alpha=params.fuel_conductivity)

        # 5) 显式推进
        Ts += dt * dTs; Tf += dt * dTf
    return Ts, Tf
```

---

## 实验结论

### 三组基准验证

| 基准 | 对照 | 误差 |
|------|------|------|
| **SANA-1 实验（30 kW 工况）** | 实验测量 | **RMS 23.7 K** |
| **SANA-1 实验（10 kW 工况）** | 实验测量 | **RMS 36.9 K** |
| **HTR-MODUL-200** | HTR Code Package | **全床 8.3 K RMS** |
| **HTR-10（满功率，11 个热电偶）** | 本模型 | **RMS 30.2 K** |
| **HTR-10（同点）** | **PANTHERMIX** | **RMS 23.6 K** |

> **重要对比：本文求解器在 HTR-10 的 11 个热电偶点上误差 30.2 K，而 PANTHERMIX 在同点为 23.6 K** → **本文模型在这组基准上略逊于 PANTHERMIX**（作者如实报告）。

### 误差量级解读

- SANA-1 的 23.7–36.9 K RMS 相当于典型固体温度的**约 1–3%**
- HTR-MODUL-200 的 8.3 K RMS（全床平均）优于 SANA-1 → HTR-MODUL-200 的基准（代码对代码）本身更一致
- **整体水平：与现有工具（HTR Code Package、PANTHERMIX）相当**

### 交付价值

1. **为耦合中子学代码提供基础**（可作为多物理耦合的 TH 模块）
2. **为数字孪生代理模型生成瞬态数据集**（这是本文的主要动机）

---

## 局限性

1. **仅二维轴对称** → 无法表示三维流动效应、通道化冷却剂分布的各向异性
2. **基准误差不低于现有工具**（HTR-10 上 30.2 K vs PANTHERMIX 的 23.6 K）
3. **正常工况**：不涵盖事故、失控、反应性瞬态等
4. **固定几何与堆芯设计**：不含燃料循环换料、停堆换热等瞬态
5. **CC BY-NC-ND 4.0**：禁商用、禁改编
6. **投稿 Annals of Nuclear Energy**，尚未见期刊评审完成

---

## 相关工作

- SANA-1 实验装置（ pebble-bed HTGR 全尺寸试验）
- HTR Code Package (Technical University of Munich / KAIST)
- **PANTHERMIX**（CEA 法国）—— 同类 TH 计算代码
- HTR-MODUL-200, HTR-10 —— 韩国 HTR 基准
- 数字孪生在先进反应堆中的应用

---

## 实现建议

- **实现难度**: ✅ **中** — 二维轴对称多孔介质 + 双能量方程 + 特征函数展开；无复杂湍流模型，无非线性迭代
- **预期性能**: 二维轴对称 → 极快（秒级到分钟级），适合做参数扫描与大规模数据集生成
- **适用场景**:
  - ✅ **反应堆数字孪生的物理基模型**
  - ✅ **生成训练代理模型的瞬态数据集**（本文的主要用途）
  - ✅ **多孔介质热非平衡问题**（堆芯、填充床、颗粒床）
  - ✅ **耦合中子学代码的 TH 模块**
  - ⚠️ 需要三维精度或事故瞬态的场合
  - ❌ 湍流主导的强非平衡流动
- **落地要点**:
  1. **有效导热系数无拟合参数**是本模型的关键优势——做参数研究时不会被拟合掩盖
  2. **热非平衡（双能量方程）必须保留**：颗粒床中固/流体温度差可达数十 K
  3. **特征函数展开**给出三个温度量（燃料/慢化剂/球心）→ 比单点温度更有用
  4. **径向弥散**在高流速通道区不可忽略
  5. **验证顺序建议**：先 SANA-1（实验，检验物理）→ 再 HTR-MODUL-200（代码对代码，检验实现）
  6. 与 PANTHERMIX 对比时**用相同热电偶点位**
  7. 若要做代理模型数据集：**优先输出瞬态时序**（而非稳态扫描），因为数字孪生关注瞬态
