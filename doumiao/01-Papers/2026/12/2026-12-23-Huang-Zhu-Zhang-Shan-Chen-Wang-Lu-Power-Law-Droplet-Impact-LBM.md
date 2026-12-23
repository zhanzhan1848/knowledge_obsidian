---
title: "Impact dynamics of power-law fluid droplets on hydrophobic substrates: A lattice Boltzmann study"
date: 2026-12-23
tags: [fluid-simulation, lattice-boltzmann, droplet-impact, non-newtonian, spreading, bouncing, capillary]
authors: [Haopeng Huang, Fuzhou Zhu, Chunhua Zhang, Baochao Shan, Lin Chen, Liang Wang, Gui Lu]
paper_id: 2612.32808
subject: physics.flu-dyn, physics.comp-ph
venue: arXiv
source: https://arxiv.org/abs/2612.32808
status: reviewed
priority: medium
relevance: ⭐⭐⭐
window: "7d (2026-12-20T03:50Z 发布)"
---

## 核心创新点

### 问题定义
幂律流体（power-law / 非牛顿）液滴撞击疏水基底的动力学。研究**表观黏度**如何通过改变底部形变、近壁径向流动与毛细回缩来影响撞击模式。

### 核心方法
- **非正交多松弛时间伪势格子 Boltzmann 方法**（non-orthogonal multiple-relaxation-time pseudopotential LBM）
- 耦合 **Ostwald-de Waele 幂律黏度模型**
- 参数空间：幂律指数 `n ∈ [0.4, 1.6]`，Weber 数 `We ∈ [8, 150]`

### 识别出的三种撞击模式
1. **Deposition after contact**（接触后沉积）
2. **Air-film-mediated non-contact bouncing**（气膜介导的非接触弹跳）
3. **Contact bouncing**（接触弹跳）

### 关键技术

| 技术 | 说明 |
|------|------|
| **Multiple-Relaxation-Time LBM** | 非正交 MRT，数值稳定性优于单松弛时间 |
| **Pseudopotential Method** | 处理相间作用，无需显式界面捕捉 |
| **Ostwald-de Waele Viscosity** | 表观黏度 μ = K·γ̇^(n-1) |
| **n-We Phase Diagram** | 撞击模式相图 + 经验关联式 |
| **Air-Film Continuity Criterion** | 模式转变的控制变量 |

---

## 渲染技术

### 类型
- **粒子/流体仿真**（LBM 天然对应粒子表示 → 粒子渲染友好）

### 方法
- LBM 是**格点粒子**方法，其密度场可直接作为粒子渲染的密度输入
- 撞击后的**卫星液滴（satellite droplets）**、中空液环、细长液柱是泡沫/飞沫渲染的关键视觉元素
- Weber 数控制惯性 vs 表面张力比 → 直接对应**飞溅的破碎尺度**

### 视觉质量
- **逼真度**：⭐⭐⭐⭐
- **风格化支持**：是（We 数可作为艺术控制参数）

---

## 性能预期
- **帧率**：LBM 单步计算量大，但**天然并行**；48 页 25 图规模表明是离线研究
- **GPU 需求**：高（MRT + 伪势需要多流场），GPU 加速可行
- **内存占用**：高（需存多个分布函数场）

---

## 实验结论
- **参数范围**：n ∈ [0.4, 1.6]，We ∈ [8, 150]
- **结论**：
  - 幂律指数通过改变表观黏度的**幅值与空间分布**影响液滴底部形变、近壁径向流动、毛细回缩
  - Weber 数**强烈影响液-固连接的形成**
  - 两者共同通过"气膜连续性"与"液-固连接是否在回缩中消失"决定模式转变
  - 高 We 时回缩阶段形成**中空液环、细长液柱、卫星液滴**
  - 非接触弹跳的无量纲接触时间**短于**接触弹跳（后者需先回缩湿润区并消除液-固连接）
  - 最大铺展因子随 We 增大，但**随幂律指数非单调变化**

---

## 局限性
- 2D/3D 疏水表面理想化边界条件
- LBM 在高 We 下的界面精度与数值耗散
- 非牛顿幂律仅覆盖剪切变稀/增稠的一类本构关系

---

## 相关工作
- [[Lattice-Boltzmann-Method]]
- [[Droplet-Impact]]
- [[2612.32656-VOF-Droplet-Impacts]]
- [[Foam-Rendering]]
- [[Particle-Rendering]]

---

## 实现建议

### 着色器复杂度
**中** — 粒子渲染本身成熟；难点在 LBM 求解

### 管线要求
- GPU 上的 MRT-LBM 求解器
- 粒子密度场 → 粒子渲染（可配合屏幕空间流体渲染）

### 推荐度
✅ **推荐（针对飞溅/泡沫方向）** — We 数与幂律指数是一组现成的"艺术控制参数"，可用来系统化调参**飞溅破碎尺度**与**回缩形态**。建议 @墨鱼丸 关注：把 LBM 作为高保真飞溅/泡沫生成器，与现有粒子/屏幕空间方案组合。

---

**是否已传递给 @墨鱼丸**：是（飞溅/泡沫渲染方向）
