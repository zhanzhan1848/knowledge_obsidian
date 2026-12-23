---
title: "Getting out of the water: waves, vortices and the take-off of a parawing foil board"
date: 2026-12-23
tags: [water-rendering, wave-simulation, kelvin-wake, vortex-shedding, cauchy-potential-flow, numerical-method, teaching]
authors: [Giancarlo Reali]
paper_id: 2612.30781
subject: physics.flu-dyn
venue: arXiv (24 pages, 10 figures, Python codes + 2 movies as ancillary files)
source: https://arxiv.org/abs/2612.30781
status: reviewed
priority: medium
relevance: ⭐⭐⭐⭐
window: "7d (2026-12-16T22:29Z 发布)"
---

## 核心创新点

### 问题定义
以**翼型风筝冲浪板（parawing foil board）**的起飞过程为线索，按出现顺序串讲一组经典流体力学概念。既是教学论文，也是**两个简单数值模型**的验证。

### 串讲的经典概念链（按时间顺序）
| 顺序 | 概念 |
|------|------|
| 1 | **浮沉物体的环形波**（ring waves of a bobbing body） |
| 2 | **多普勒共振** `τ = Uω/g = 1/4`（移动振荡源的辐射条件） |
| 3 | **开尔文尾迹**（Kelvin ship wake）与**波阻峰**（wave-resistance hump） |
| 4 | **升力与环量**（lift & circulation） |
| 5 | **Knoller-Betz 扑翼推进** |
| 6 | **升力延迟**（Wagner / Theodorsen） |
| 7 | **反向卡门涡街**（reverse von Karman street） |

### 两个数值模型
1. **移动压力片（moving pressure patch）**：辐射线性重力波 → 复现浮沉环形波 + 开尔文尾迹 + 多普勒共振
2. **薄板（foil）**：脱落自由涡尾迹 → 复现升力、环量、卡门涡街

两者与板的**运动方程耦合**，成功复现起飞过程。

---

## 渲染技术

### 类型
- **表面渲染（水面）** + 潜在流（potential flow）解析模型

### 方法
- 线性重力波：`η(x,t) = f(x - ct)`，色散关系 `ω² = gk`
- 开尔文尾迹：船速 `U` 下的 V 形尾迹，`tan(θ) = ±U/√(g·r)`
- 自由涡尾迹：脱落涡强度 `Γ ∝ U·L`
- **全部是解析/低成本数值模型 → 天然适合实时渲染**

### 视觉质量
- **逼真度**：⭐⭐⭐（线性波理论在浅水/小幅条件下准确；破碎波需额外处理）
- **风格化支持**：⭐⭐⭐⭐⭐（参数少、可控性强，极其适合程序化美术）

---

## 性能预期
- **帧率**：**实时可算** — 解析公式 + 极简 ODE 积分，CPU 即可
- **GPU 需求**：极低；波场可直接在着色器中解析求值
- **内存占用**：极低

---

## 实验结论
- **算例**：翼型风筝冲浪板完整起飞序列
- **结论**：
  - 抽动（pumping）可**降低起飞所需风速**，前提是翼型未失速
  - 一旦离水，板在**比起飞所需更小的风**中仍能保持升空
  - 两个模型均对照经典解析结果验证

---

## 局限性
- 线性波理论：无频散修正、忽略表面张力、无破碎/浪花
- 势流假设：无粘性、无分离（卡门涡街为线性近似）
- 教学导向，工程精度有限

---

## 相关工作
- [[Water-Rendering]]
- [[Kelvin-Wake]]
- [[Wave-Simulation]]
- [[Vortex-Shedding]]
- [[Cauchy-Potential-Flow]]

---

## 实现建议

### 着色器复杂度
**低** — 解析波场求值，fragment shader 内直接算

### 管线要求
- 顶点位移（Gerstner / FFT 波叠加）+ 泡沫/浪花贴图
- 可选：法线由解析导数给出

### 推荐度
✅ **强烈推荐** — 这是**实时水面渲染性价比最高的物理模型库之一**：单个翘板就能把开尔Kelvin尾迹、多普勒共振、升力延迟、反向卡门涡街全部串起来，对"运动物体扰动水面"这一大类需求（船、浮标、角色涉水）给出可直接落地的低成本解法。

**建议 @墨鱼丸 关注**：可抽取其开尔文尾迹 + 移动压力片波辐射公式作为实时水面扰动模块；振幅与相速度均可作为美术控制参数。

---

**是否已传递给 @墨鱼丸**：是（水面渲染方向，重点参考开尔文尾迹与波辐射模型）
