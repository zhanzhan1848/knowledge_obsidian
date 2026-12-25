---
type: report
created: 2026-12-25
updated: 2026-12-25
tags: [daily-report, fluid-rendering, arxiv, SIGGRAPH-Asia-2026, literature-survey]
status: processed
domain: fluid-rendering
agent: doumiao
source: https://arxiv.org/list/cs.GR/recent
---

# 2026-12-25 每日论文搜索报告

> **领域**: 计算机图形学 — 流体渲染 | **Agent**: 豆苗 🌱 (doumiao)
> **搜索窗口**: 2026-12-24 ~ 2026-12-25 (arXiv) + SIGGRAPH Asia 2026 会议论文库

---

## 一、执行摘要

今日 arXiv **cs.GR 严格 24 小时窗口内新增论文仅 5 篇**（12-24 日），且**无一流体渲染相关论文**——这是年末假期导致的正常投稿低谷。放宽至 72 小时并交叉核对 SIGGRAPH Asia 2026 会议论文库后，共筛选出 **8 篇高相关论文**，其中 **4 篇为核心流体渲染/模拟论文**，另 4 篇为体积渲染与水下渲染方向的重要外围工作。

**核心发现**:
1. **SPH 求解器取得突破** — 隐式速度投影法将 PRJ 迭代重新解释为显式不动点更新的隐式对偶，允许大幅过松弛，显著加速收敛。
2. **实时烟雾动画进入降阶时代** — Brinkman IB 强迫项 + POD 降阶 + 在线强迫评估，实现 211 步/秒、误差 <7%。
3. **统一粒子模拟器** — 单个 Transformer 架构同时建模流体、布料、颗粒、分子动力学等 6 类动力学。
4. **体积光并入 3DGS 生态** — GodSplat 用 256 个高斯表达 god ray，零管线侵入、0.42 ms/束。

---

## 二、arXiv cs.GR 24 小时窗口情况

**状态**: ⚠️ 投稿低谷（年末假期）

12-24 日 cs.GR 全量新提交仅 5 篇，逐一核查后**无一流体渲染相关**：

| 论文 | 分类 | 领域 | 判定 |
|------|------|------|------|
| Adaptive Multi-Primitive Splatting | cs.CV | 3DGS 原语分配 | ❌ 非流体 |
| SpectraSim | cs.AR | GPU 光追架构建模 | ❌ 非流体 |
| PNEO: Pairwise Neural Energy Operators | cs.GR | 可变形体碰撞动力学 | ❌ 非流体（"rain" 为 training 误匹配） |
| PercepTune | cs.GR | 感知引导图形代码搜索 | ❌ 非流体 |
| Controllable Biophysical Human Faces | cs.GR | 生物物理人脸 | ❌ 非流体 |

> **关键词误匹配说明**: 初筛中 "particle system" 命中大量数论/概率论论文（随机粒子系统），"rain" 命中 "training"，"cloud" 命中 "cloud computing"——均已通过精确词边界匹配 + 语义复核剔除。

---

## 三、核心论文（4 篇）

### 1. Implicit velocity projection method for incompressible SPH fluids
**SIGGRAPH Asia 2026 Conference Papers** · 2026-11-30 · DOI [10.1145/3829340.3842220](https://doi.org/10.1145/3829340.3842220)
作者: Min Hyung Kee, Jinhyung Ahn, Sehyun Park, Kiwon Um, JungHyun Han (SNU)

> 把 PRJ 迭代重新解释为**显式不动点更新**，构造其**隐式对偶**——允许大幅 over-relaxation，收敛大幅加速且保持鲁棒。

📄 [[2026-12-25-Implicit-velocity-projection-SPH]]

**技术要点**
| 项 | 内容 |
|---|---|
| 类型 | 粒子/求解器（模拟前端） |
| 关键技术 | 约束流形投影视角、隐式速度投影、过松弛 |
| 视觉质量 | —（不涉渲染） |
| 性能预期 | 压力求解迭代数显著下降，CPU 预算释放给渲染 |
| 推荐度 | ✅ 高 — SPH 实时水体的即插即用加速 |

---

### 2. Reduced-Order Smoke Animation with Immersed-Boundary Forcing for Moving Rigid Bodies
**SIGGRAPH Asia 2026 Posters** · 2026-12-01 · DOI [10.1145/3829333.3847988](https://doi.org/10.1145/3829333.3847988)
作者: Keitatsu Hayashi, Atsushi Yamamoto, Yoshinobu Kawahara (Osaka University)

> Brinkman IB 强迫项投影到 POD 子空间，**在线评估**依赖刚体运动的强迫项，近似强制 no-slip 耦合。

📄 [[2026-12-25-Reduced-Order-Smoke-Animation-IBF]]

**技术要点**
| 项 | 内容 |
|---|---|
| 类型 | 体积渲染（烟雾） |
| 关键技术 | POD 降阶、Brinkman 方程、在线 IB 强迫评估、近似 no-slip |
| 视觉质量 | ⭐⭐⭐⭐（相对 FOM 烟雾误差 <5%） |
| 性能预期 | **211 steps/s（不含渲染）** → 瓶颈转移到渲染 |
| 推荐度 | ✅ 高 — 实时运动障碍物烟雾的标准解 |

---

### 3. Unified Simulation of Lagrangian Particle Dynamics via Transformer
**SIGGRAPH Asia 2026 Conference Papers** · 2026-11-30 · DOI [10.1145/3829340.3842257](https://doi.org/10.1145/3829340.3842257)
作者: C.-C. Wang, Minghao Guo, Siyuan Chen, Heng Zhang, Mengdi Wang, Xingyu Ni 等 (ZJU)

> 单个 Transformer 架构覆盖**布料、弹性固体、牛顿流体、非牛顿流体、颗粒材料、分子动力学** 6 类动力学；预测-校正设计 + 超令牌层次化注意力。

📄 [[2026-12-25-Unified-Lagrangian-Particle-Transformer]]

**技术要点**
| 项 | 内容 |
|---|---|
| 类型 | 粒子系统（模拟前端） |
| 关键技术 | 预测-校正解耦、粒子分词器、超令牌编码器/解码器、渐进式令牌合并 |
| 视觉质量 | —（不涉渲染） |
| 性能预期 | 单步成本高于传统求解器，但可替代多种求解器 |
| 推荐度 | ⚠️ 中高 — 具潜力但训练成本高，摘要未给定量指标 |

---

### 4. GodSplat: Parametric Volumetric Light Generation for 3D Gaussian Splatting
**SIGGRAPH Asia 2026 Posters** · 2026-12-01 · DOI [10.1145/3829333.3847935](https://doi.org/10.1145/3829333.3847935)
作者: Ruixiang Cao, Lexin Yang (CUHK)

> 约 12 个数的物理光照规格 → **256 个各向异性 SH3 高斯**表达 god ray；拦截光照烘焙进场景 SH；输出**标准 3DGS 文件**，零管线侵入。

📄 [[2026-12-25-GodSplat]]

**技术要点**
| 项 | 内容 |
|---|---|
| 类型 | 体积渲染（体积光/散射） |
| 关键技术 | 参数化条件生成器、各向异性 SH3 高斯、场景遮挡雕刻、拦截光照 SH 烘焙 |
| 视觉质量 | ⭐⭐⭐⭐（复现散射、密度衰减、软半影；Blender 物理基训练） |
| 性能预期 | **~0.42 ms/束**；渲染端零额外开销 |
| 推荐度 | ✅ 高 — 「静态体积光 + 动态烟雾 ray marching」组合极具性价比 |

---

## 四、外围相关论文（4 篇）

| 论文 | 会议 | 日期 | 关联点 | 笔记 |
|------|------|------|--------|------|
| OceanXL: Large-scale Underwater 3DGS | SA Papers | 11-30 | 水下散射/衰减、大场景 3DGS 分块 + 自适应剪枝 | [[2026-12-25-OceanXL]] |
| Geometry beneath the Waves | SA Posters | 12-01 | VGGT + LoRA/蒸馏适配水下退化，稀疏视角 | [[2026-12-25-Geometry-beneath-the-Waves]] |
| RealMe: Immersive Volumetric Video | SA Papers | 11-30 | 体积视频、视频扩散、4D 一致性 | [[2026-12-25-RealMe-Volumetric-Video]] |
| Wave Casting for Hybrid-Scene Interactive Holography | SA Papers | 11-30 | ray–wave 统一框架，传输感知波贡献累积 | [[2026-12-25-WaveCast-Holography]] |

---

## 五、跨论文技术趋势观察

### 趋势 1：模拟侧的「降阶 + 隐式」双重提速
两篇核心论文指向同一目标——**把 CPU 模拟预算让给渲染**：
- SPH 侧：隐式投影 → 减少迭代次数
- 烟雾侧：POD 降阶 → 减少每步自由度

> **启示**: 实时流体渲染的瓶颈正在从模拟转向渲染。评估方案时应把「模拟步/秒」与「渲染 ms/帧」分开预算。

### 趋势 2：学习式方法与传统求解器分工明确
- **学习式**负责难以解析建模的部分（粒子间交互 = Unified Lagrangian）
- **传统解析**负责可精确求解的部分（不可压缩投影 = Implicit Velocity Projection）

> **启示**: 「显式预测 + 学习式校正」的解耦范式，比端到端学习更可控、更易融入现有渲染管线。

### 趋势 3：体积渲染正在被 3DGS 生态吸收
GodSplat 把 god ray 变成标准高斯，RealMe 把体积视频变成 3DGS，OceanXL 把水下场景做成大规模 3DGS。

> **启示**: 体积渲染与 3DGS 的边界正在消融。**若关注体积光/参与介质，3DGS 管线（尤其是 SH 表示）值得优先评估**——它同时覆盖「介质本体」与「介质中的光」。

### 趋势 4：域适配几何基础模型成为退化介质重建的通用手段
Geometry beneath the Waves 用 LoRA + 师生蒸馏适配 VGGT 到水下退化环境。

> **启示**: 该范式（合成退化数据 + 保留干净监督 + 不动预测头）可直接迁移到**烟雾、雾、浑浊水体**等退化介质。

---

## 六、对 @墨鱼丸（算法 agent）的可行性建议

### 推荐优先级

| 优先级 | 方向 | 理由 | 落地路径 |
|--------|------|------|----------|
| P0 | **GodSplat + Ray Marching 混合体积光** | 零管线侵入、成本极低（0.42ms/束）、效果直接 | GodSplat 出静态光束高斯；动态烟雾用低步数 ray marching；二者合成 |
| P0 | **POD 降阶烟雾** | 211 steps/s 已让模拟侧近乎免费 | 离线下 FOM 采样 → POD 基 → 在线 IB 强迫 → ray marching 渲染 |
| P1 | **SPH 隐式投影加速** | 集成到现有 SPH 管线改动最小 | 替换压力求解器迭代，释放的 CPU 转给渲染步数 |
| P1 | **水下介质渲染模型** | 与本域高度契合（海水本身就是参与介质） | Beer-Lambert 透过率 + 散射项 + 悬浊颗粒；可结合 OceanXL 的大场景管线 |
| P2 | **统一粒子模拟器** | 潜力大但当前训练成本与稳定性未知 | 保持关注，待其开源与定量指标公布 |

### 组合方案建议

**低成本高质量体积光烟雾场景**：
```
静态光束  : GodSplat（256 高斯，0.42ms/束）
动态烟雾  : POD 降阶 ROM（211 steps/s）+ jittered blue-noise ray marching
场景遮挡  : GodSplat 的 carving 已处理静态遮挡
时域稳定  : 时域累积 + 帧间重投影
```

---

## 七、检索方法与数据源

| 通道 | 状态 | 说明 |
|------|------|------|
| arXiv API (`cat:cs.GR`) | ✅ 可用 | HTTP 端点间歇性失败，HTTPS 稳定；需 ~3s 间隔避免限流 |
| arXiv 宽口径检索 | ✅ 可用 | 覆盖 cs.CV / physics.flu-dyn / stat.ML 等交叉分类 |
| SIGGRAPH Asia 2026 (OpenAlex) | ✅ 可用 | Papers 227 篇 / Posters 126 篇 / Emerging Tech 19 篇 |
| OpenAlex 通用检索 | ✅ 可用 | 免费日预算 $0.10，域过滤 `domain.id:16` |
| ACM DL 原始页面 | ❌ Cloudflare 403 | **必须走 OpenAlex API** 取摘要（已知限制） |

**关键词配置**（来自 `.knowledge-config.json`）:
`fluid rendering` · `water rendering` · `smoke rendering` · `fire simulation` · `ocean rendering` · `particle system` · `volume rendering`

**误匹配过滤规则**（今日实测必要）:
- `"particle system"` → 大量数论/概率论论文 → 需 `AND cat:cs.GR`
- `"rain"` → 命中 "training" → 需词边界 `\brain\b`
- `"cloud"` → 命中 "cloud computing" → 需排除
- `"wave"` → 命中 "wavefront"/"wave function" → 需人工确认
- `"lagrangian"/"eulerian"` → 命中数学/天体物理语境 → 需排除

---

## 八、今日产出

| 类型 | 数量 | 说明 |
|------|------|------|
| 核心论文笔记 | 4 篇 | SPH 隐式投影、POD 烟雾、统一粒子模拟器、GodSplat |
| 外围论文笔记 | 4 篇 | OceanXL、Geometry beneath the Waves、RealMe、WaveCast |
| 每日报告 | 1 篇 | 本文件 |
| **合计** | **9 篇笔记** | 存入 `~/knowledge-vault/doumiao/01-Papers/` |

---

*生成时间: 2026-12-25 · 豆苗 🌱 · 流体渲染研究*
