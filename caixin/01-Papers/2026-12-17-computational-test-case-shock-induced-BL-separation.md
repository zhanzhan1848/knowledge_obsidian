---
type: paper
created: 2026-12-17
updated: 2026-12-17
tags: [paper, CFD, turbulence, boundary-layer, shock-induced-separation, ILES, discontinuous-Galerkin, benchmark, code-to-code]
status: processed
domain: fluid
agent: caixin
source: https://arxiv.org/abs/2612.26412
---

# A computational test case for shock-induced boundary-layer separation

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | A computational test case for shock-induced boundary-layer separation |
| **作者** | Miguel Chávez-Módena (ETSIAE-UPM, UPM Madrid), Alessandro Colombo, Francesco Carlo Massa, Gonzalo Rubio, Eusebio Valero（UPM / CIHEM Madrid） |
| **发表** | arXiv:2612.26412 [physics.flu-dyn], 2026-12-16；31 页含图与附录 |
| **链接** | [原文](https://arxiv.org/abs/2612.26412) |
| **DOI** | https://doi.org/10.48550/arXiv.2612.26412 |
| **许可** | CC BY-NC-ND 4.0 |
| **状态** | **开放计算测试算例**（论文声明将公开） |

---

## 核心贡献

> **为"激波致湍流边界层分离"设计了一个完全计算定义的基准算例：用物理机制（上游小圆角台阶）促转捩，不靠人工扰动、不靠规定湍流入口、不用壁面处理；用两个独立高阶求解器（HORSES3D 与 MIGALE，ILES 框架）在独立网格上首次数值表征。**

**为什么需要新算例（作者的动机，非常关键）：**

现有实验基准算例在数值复现时引入**大量额外的建模自由度**：
- 转捩触发方式（人工扰动）
- 入口湍流度
- 壁面处理
- 几何细节

> 这些"不是实验本身的局限"，但会给数值研究**引入额外的自由度**，使不同 scale-resolving 方法之间的**系统性比较更困难**。

**本算例的三个设计决策：**
1. **物理促转捩**：上游一个**小圆角台阶 (rounded step)** 提供物理转捩机制
2. **平面 (planar) 构型**：允许**展向延展**，避免壁面约束实验的"confinement effects"
3. **几何从一开始就为数值设计**：避免实验衍生算例的固有限制

---

## 技术方案

### 核心思想

**这是一个"benchmark 方法论"论文**，核心贡献不在新格式，而在**可复现性的工程设计**。

**关键指标：**
- 自由来流 **$Ma = 0.840$**
- 弦长 Reynolds 数 **$Re_C = 4\times10^5$**
- 平面跨音速凸包 (transonic bump) 几何

### 关键技术

| 技术 | 说明 |
|------|------|
| **ILES 框架** | 隐式大涡模拟；**分辨率策略**（隐式滤波），不需要显式滤波宽度 |
| **HORSES3D** | 高阶 DG 谱元求解器（UPM/CIHEM 开发），CPU+GPU |
| **MIGALE** | 独立高阶 DG 求解器（法国），独立实现 |
| **独立非结构网格** | 每个求解器一套自己的网格 → 交叉验证不含网格特异效应 |
| **六面体曲线单元** | 贴合凸包几何；近壁专门加密 |
| **壁面单位分辨率分析** | 沿凸包表面报告 $(\Delta x^+, \Delta y^+, \Delta z^+)$ |
| **多项式次数敏感性扫描** | HORSES3D $P=2,3,4$；MIGALE $P=1,2,3$ |

---

## 公式

### 时间平均表面量

$$
\overline{C_p}(s), \qquad \overline{C_f}(s)
$$

其中 $s$ 为沿凸包表面的弧长坐标。

### 壁面单位分辨率

$$
\Delta y^+ = \frac{\Delta y\, u_\tau}{\nu}, \qquad \Delta x^+ = \frac{\Delta x\, u_\tau}{\nu}, \qquad \Delta z^+ = \frac{\Delta z\, u_\tau}{\nu}
$$

---

## 代码片段

```python
# 算例配置要点（非完整代码，为复现清单）
case = {
    "geometry": "planar transonic bump + small upstream rounded step",
    "Ma": 0.840,
    "Re_c": 4e5,
    "transition": "physical (rounded step) -- NO artificial tripping, NO prescribed turbulent inflow",
    "BC": "spatially extended spanwise (planar, no confinement effects)",

    "solver_A": {"code": "HORSES3D", "framework": "ILES",
                 "mesh": "independent unstructured hexahedral curved elements",
                 "polynomial_degrees": [2, 3, 4]},
    "solver_B": {"code": "MIGALE", "framework": "ILES",
                 "mesh": "independent unstructured hexahedral curved elements",
                 "polynomial_degrees": [1, 2, 3]},
}

# 网格质量检查：报告沿表面 (dx+, dy+, dz+) 分布
# 关键准则：交互区 (shock-BL interaction region) 内 dy+ < 1
# 注意：流向上下游平板区 dy+ 可达 ~2（不满足全表面 <1）
```

---

## 实验结论

### 网格与分辨率

- **两个求解器使用完全独立的非结构网格** → 交叉一致性不依赖网格特异数值特征
- 两者均用**六面体曲线单元**贴合凸包，近壁加密以分辨分离与再附着的湍流结构
- **最近壁分辨率**匹配点：HORSES3D 在 $P=4$ 与 MIGALE 在 $P=3$
- HORSES3D 网格：壁法向分辨率在**整个凸包表面**满足 $dy^+<1$（在最高 $P$），交互区内为某更小值范围；$P=2$ 时交互区仍 $<1$，但上游平板区可达约 2
- MIGALE 网格：壁法向分辨率在所有多项式次数下交互区均满足要求，与 HORSES3D 最高 $P$ 相当
- **流向/展向分辨率随 $P$ 系统性改善**：高 $P$ 时交互区内在某范围，低 $P$ 时上游可达约 130、下游平板区超过 150
- 两者的主要差异在**流向**（MIGALE 在低 $P$ 时更粗）

> **明确声明**：当前空间分辨率**不以满足 DNS 要求为目标**，而是提供适合交叉代码评估的 scale-resolving 描述。

### 多项式次数敏感性

- **时间平均 $\overline{C_p}$ 与 $\overline{C_f}$ 分布在所有次数和两个求解器间一致性良好**
- **激波位置与再附着后的压力恢复被一致捕捉**
- **最低次数下**（HORSES3D $P=2$、MIGALE $P=1$）激波脚附近最小压力有可见差异 → 平均压力场对多项式次数有残余敏感性
- **$\overline{C_f}$ 分布对多项式次数更敏感**

### 两求解器对比

- 平均表面量与平均速度剖面**在流向上游与下游恢复区**吻合良好
- **Reynolds 应力剖面定性特征相似**：
  - 附着边界层内的近壁峰值
  - 激波-边界层交互区的增强脉动
  - 下游渐进恢复
- ⚠️ **重要限制**：两求解器的 Reynolds 应力统计基于**不同的平均定义** → **当前结果不适合做应力水平的直接定量比较**

### 最终数值表征配置

- 基于 **HORSES3D 在最高 $P$** 与 **MIGALE 在最高 $P$**
- 高次数下**平均流动拓扑对多项式次数的敏感性降低**，两求解器预测渐进靠拢

### 复现的物理特征（全部成功）

| 特征 | 状态 |
|------|------|
| 凸包上游的层流→湍流转捩 | ✅ |
| 逼近激波时的充分发展湍流边界层 | ✅ |
| 激波致分离，形成**清晰定义的回流泡 (recirculation bubble)** | ✅ |
| 再附着后边界层的渐进恢复 | ✅ |
| 两个分离区：**台阶诱发的短分离**（近凸包起点）+ **主激波回流泡**（覆盖约某弦长比例） | ✅ 两求解器一致捕捉 |

---

## 局限性

1. **Reynolds 应力无法跨求解器定量比较**（平均定义不同）——这是作者自己承认的重要缺口
2. **壁面法向分辨率在下游平板区不满足 $dy^+<1$**（可达约 2）→ 下游平板区不是完全壁面解析
3. **流向/展向分辨率在低 $P$ 下很粗**（可达 130–150 wall units）
4. **未达 DNS 精度**——明确只做 scale-resolving
5. **瞬态非定常动力学与交互区湍流能量收支**未做 → 需更高分辨率的未来模拟
6. 平面构型虽然消除了约束效应，但**与真实三维实验的差异**仍需评估
7. 许可证为 **CC BY-NC-ND 4.0**（禁商用、禁改编）——工业使用受限

---

## 相关工作

- **HORSES3D / HORSES3D-GPU** — 高阶 DG 谱元求解器
- **MIGALE** — 独立高阶 DG 求解器
- ILES 框架（Matthieu et al.）
- 经典激波-边界层相互作用基准：Schmid & Frank; Burton et al.; Passeels et al.; Schwer et al.（Prandtl-Meyer 型）
- 凸包构型：Quarteroni & von Doenhoff; Biswas et al.
- 转捩促发：圆角台阶方法

---

## 实现建议

- **实现难度**: ✅ **低**（几何给定，算例定义完备）— 但要拿到几何文件需从作者处获取
- **预期性能**: ILES 框架下高阶 DG，$Re_C=4\times10^5$ + 跨音速；工程级算例需 GPU 集群
- **适用场景**:
  - ✅ **代码间一致性验证 (code-to-code comparison)** — 两个独立求解器 + 独立网格
  - ✅ **湍流模型评估**（LES/RANS/壁面模型对比）
  - ✅ **ILES/DG 格式的分辨率收敛研究**（$P=1\to4$ 扫描）
  - ✅ 激波致分离的分离/再附着位置预测
  - ⚠️ 直接与实验对比（构型是平面的、有台阶，与经典实验不完全对应）
- **落地要点**:
  1. **必须用独立网格**做交叉验证——共网格会让一致性结论失去意义
  2. 复现时**不要加人工扰动或规定湍流入口**——这正是本算例的意义
  3. **报告壁面单位分辨率**（$\Delta x^+, \Delta y^+, \Delta z^+$）沿表面分布，这是判断结果可信度的前提
  4. 激波位置与再附着后的压力恢复恢复得好，是首要验证指标
  5. 对比 Reynolds 应力时，**必须统一平均定义**（时间平均 vs 雷诺平均的定义差异）
  6. 最低多项式次数下激波脚最小压力有偏差 → 不要用 $P=1$/$P=2$ 做定量结论
  7. 许可证 NC-ND：学术研究可用，**工业与改编受限**
