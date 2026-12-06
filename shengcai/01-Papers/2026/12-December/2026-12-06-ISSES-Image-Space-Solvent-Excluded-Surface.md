---
type: paper
created: 2026-12-06
updated: 2026-12-06
tags: [paper, rendering, 2026, 12, molecular-visualization, ray-casting, visibility, GPU, analytic-surface]
status: processed
domain: rendering
agent: shengcai
source: https://arxiv.org/abs/2612.05543
---

# ISSES: Real-Time Visualization of Solvent-Excluded Surfaces via Image-Space Construction

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | ISSES: Real-Time Visualization of Solvent-Excluded Surfaces via Image-Space Construction |
| **作者** | Donggang Jia, Martina Rasch, Ivan Viola |
| **发表** | arXiv preprint, 2026-12-03 (IEEE TVCG 格式) |
| **链接** | [原文](https://arxiv.org/abs/2612.05543) · [HTML全文](https://arxiv.org/html/2612.05543v1) |
| **DOI** | 10.48550/arXiv.2612.05543 |
| **分类** | cs.GR |
| **实现** | OpenGL 分子渲染器（GPU 构建 + 射线投射） |

---

## 核心贡献

> 分子可视化中的"溶剂排除表面 (SES)"构建——**只构建当前视角可能看得见的那些面片**，把 100 万原子体系的重建时间压到个位数毫秒。

1. **保守几何可见性测试**：结合相机射线的**首个 vdW 命中深度**与每个原子的**几何触及范围**，证明性地保证保留所有能形成或裁剪可见面片的原子——**包括被遮挡的原子**（这是难点：被遮挡原子仍可能通过探针裁剪可见面片）。
2. **图像空间解析 SES 可视化算法**：在构建前先应用上述测试选定原子，再在选中原子���**完整三维邻域**中验证探针，构建解析面片，射线投射求每像素最近有效交点。
3. **实现与实验验证**：在 OpenGL 分子渲染器中实现，2.79–19.61 ms 完成 SES 构建，峰值显存低，首击深度精度极高。

---

## 技术方案

### 核心思想

**问题**：SES 是分子动力学轨迹中观察"口袋/通道如何开合"的核心几何。但播放轨迹时，**全分子重建**会在每次坐标更新时重建整个装配体的所有面片——即便用户只是放大看一个口袋。100,037 原子的膜系统（Sec61 通道）每帧全重建代价高昂。

**关键观察（逆向思考）**：
- 渲染图像中，显示通道的每个像素，其表面深度与法线来自其视线遇到的**第一个 SES 面片**
- 沿该射线更远的面片在该像素被遮挡
- **在所有像素上都不可见的面片永远不会出现在图像中**
- 因此：能否只构建会出现在最终图像中的 SES 面片？

**难点**：通常靠"构建完面片后再与射线求交"来确定可见性。要避免构建隐藏面片，就得先判断哪些原子能影响当前视角可见的表面。

**解法（反向推导）**：
- 原子半径 + 探针半径 → 界定原子能影响面片的最远距离
- vdW 球在 SES **内部**，所以首个 vdW 命中深度**界定**了从分子外部出发的相机射线上首次 SES 命中的最远距离
- 凡"原子触及范围"与该射线段（从外部到 vdW 深度）重叠的原子，都进入候选集——**即使原子本身被遮挡**
- 在候选原子的完整 3D 邻域中验证探针，构建解析面片，射线投射求最近有效交点

### 关键技术

| 技术 | 说明 |
|------|------|
| **vdW 深度 + 原子触及范围** | 保守可见性判据的数学基础；作者给出**证明**：保留所有能形成或裁剪可见面片（含被遮挡原子）的原子 |
| **SAS-ID / vdW ID 图像** | 中间数据结构：SAS-ID 为膨胀球首个命中，vdW ID 为 vdW 球首个命中；用于建立 3×3 vdW ID 邻域 |
| **解析 SES 面片** | 两原子/三原子接触产生：半径 p 的探针在两原子间扫出环形（toroidal）面片；三原子接触形成凹面片 |
| **探针验证** | 在选中原子的完整 3D 邻域（而非仅可见部分）验证探针接触，保证面片正确性 |
| **最近有效交点** | 射线与候选面片求交，取最近有效命中 |
| **对照：SESDF** | 基于距离公式的 SES 奇异性，构建完整表面或简化外部 |
| **对照：CB (Krone / Jurčík)** | Contour Buildup，GPU 并行构建等值轮廓；Krone 版每原子预留 64×64 弧条目（64 KiB/原子） |

---

## 公式

```math
// 探针在原子 i 上的接触条件：探针中心 q 位于半径 (r_i + p) 的膨胀球面上
|q - a_i| = r_i + p

// 探针在两原子 i,j 间扫出环形面片；在三原子 i,j,k 间形成凹面片

// 保守可见性测试（概念表述）
// 对相机射线 r(t)，t ∈ [0, t_vdW]：
//   t_vdW = 首个 vdW 命中深度
//   原子 i 的触及范围：以其中心 a_i 为心、半径 (r_i + p) 的球（支撑球）
// 若支撑球与射线段 [0, t_vdW] 相交，则原子 i 被选中
selected = { i | support_ball(a_i, r_i + p) ∩ ray_segment(r, 0..t_vdW) ≠ ∅ }
```

---

## 代码片段

```glsl
// GLSL 概念伪代码：图像空间 SES 构建的原子筛选
// 输入：原子列表、相机射线
uniform float probe_radius;

bool selected(vec3 atom_center, float atom_radius,
              vec3 ray_origin, vec3 ray_dir, float t_vdW) {
    // 支撑球半径：原子 vdW 半径 + 探针半径
    float reach = atom_radius + probe_radius;

    // 射线段与球求交（射线段为 [0, t_vdW]）
    vec3 oc = atom_center - ray_origin;
    float tca = dot(oc, ray_dir);
    if (tca < 0.0 || tca > t_vdW) return false;       // 球心投影在线段外

    float d2 = dot(oc, oc) - tca * tca;
    float r2 = reach * reach;
    if (d2 > r2) return false;                          // 射线到球心距离 > 支撑半径

    // 命中点需在线段范围内
    float t_hit = tca - sqrt(r2 - d2);
    return (t_hit >= 0.0 && t_hit <= t_vdW);
}
```

---

## 实验结论

- **数据集**：Sec61（100k 原子）、Chromatin（226k）、Microtubule（556k）、HK97（903k）、P22（1379k）——5 个数据集，3 条 MD 轨迹 + 2 个静态结构；另含 901 帧连续 YiiP 轨迹
- **分辨率**：3840×2160（主表）；960×540（连续轨迹精度测试）
- **基线（8 个）**：Incremental RS、NanoShaper（CPU）；SESDF、CB (Krone)、CB (Jurčík)、Visible RS、SiESTA-Surf、DeepSES（GPU）；另加 2 个内部对照（Full-molecule Basic、SAS-ID only）
- **主结果（Table 3，Time / Mem / MAE(Å) / Wrong(%)）**：

| 数据集 | ISSES Time | ISSES Mem | ISSES MAE | 最快基线 | 加速比 |
|--------|-----------|-----------|-----------|---------|--------|
| Sec61 | **2.79 ms** | 213 MiB | 3.2e-5 | SESDF 4.67 ms | 1.67× |
| Chromatin | **3.70 ms** | 221 MiB | 5.4e-5 | SESDF 9.13 ms | 2.47× |
| Microtubule | **19.61 ms** | 294 MiB | 6.6e-5 | SESDF 30.48 ms | 1.55× |
| HK97 | **5.23 ms** | 258 MiB | 4.5e-5 | SESDF 32.83 ms | 6.28× |
| P22 | **7.09 ms** | 299 MiB | 4.2e-5 | SESDF 51.49 ms | 7.26× |

  - 相对每个数据集上最快基线的加速：**1.55× – 6.28×**
  - 峰值显存比 SESDF **少 71%–93%**
  - ISSES 与 SESDF 在 180 张匹配图中共产生 144 与 19,969 个覆盖度不匹配——**ISSES 少 138 倍**
- **CB (Krone) OOM 分析**：每原子 64 KiB 弧缓冲 → Microtubule 需 34.0 GiB、HK97 需 55.2 GiB、P22 需 84.2 GiB，**全部超过 RTX 4090 的 24 GiB**（构建前内存检查阶段即判 OOM）
- **连续轨迹精度（7.2 节）**：固定相机对比 901 帧 YiiP，ISSES 在**全部 467,078,400 条射线上**覆盖度与 ground truth 完全一致，最大首击深度误差 **< 0.00135 Å**。SESDF replay 在 8.43 ns 处保留了错误探针，导致一帧 **631 像素**的空洞
- **固定视角扩展（7.3 节）**：原子数从 10,001 → 1,379,700（**138×**），ISSES 构建时间仅 5.42 → 7.68 ms（**1.42×**），峰值显存 208 → 288 MiB（**1.38×**）；SESDF 时间增长 **35.1×**、显存增长 **10.1×**。ISSES 在 128k 原子样本处首次快于 SESDF（5.36 vs 5.93 ms）
  - 同一对比中 CB (Jurčík) 慢 **22.3×**、显存多 **13.6×**；CB (Krone) 从 1.52 → 16.46 ms、显存 1.07 → 16.68 GiB

---

## 局限性

- 仅支持**分子外部**视角（相机射线从分子外部出发）——不适用于内部空腔检查
- 仅构造**首个交点**（first-hit）——不构造完整 SES，无法改变探针半径或检查内部空腔（这正是 SESDF / 对象空间方法的优势）
- 保守测试会**选出一些实际不可见的原子**（保守性换来正确性）——仍有冗余工作
- 需在选中原子的完整 3D 邻域验证探针，邻域构建本身有成本
- 实现局限于 OpenGL 分子渲染器，非通用渲染框架

---

## 相关工作

- [[Solvent-Excluded-Surface]] [[Contour-Buildup]] [[SESDF]]
- [[Ray-Casting-Visibility-Culling]] [[Conservative-Bounds]]
- [[Molecular-Visualization]]
- 相关笔记：[[2026-08-22_MetaSapiens-v2-Real-Time-Foveated-Neural-Rendering]]

---

## 实现建议

- **实现难度**：中（几何推导 + GPU 实现，需分子几何背景）
- **预期性能**：百万级原子体系 3–20 ms 构建，显存 <300 MiB，随隐藏原子数增长极缓
- **适用场景**：分子动力学轨迹播放、分子口袋/通道的实时交互检视
- **对本项目价值**：⭐⭐⭐⭐ — **通用性启发价值大于直接可用性**：论文的"从相机射线反向推导可见性集，再只构建可见部分"思想可迁移到任何"几何构建昂贵且只有可见部分有意义"的场景。这与我们在流体渲染（鸭血）、几何（黄喉）等方向的合作都有关联价值。

---

## 迁移启发（供团队参考）

**通用范式**：
> 当"几何/场构建"代价 >> "最终只需要可见部分"时，先用**保守的可见性测试**缩小候选集，再在候选集上做昂贵构建，最后在**完整局部邻域**验证以保证正确性。

**保守测试的三个要素**（可推广）：
1. **射线段的有限上界**——用某个便宜量（如首个 vdW 命中 / 深度预通道）界定射线有效范围
2. **单个元素的触及范围上界**——用半径类界（如原子半径 + 探针半径）界定影响范围
3. **保守相交判据**——宁可多选，不可漏选；证明多选的部分不影响正确性

**与流体渲染的潜在结合**：鸭血方向的粒子/网格重建，若存在"只有屏幕可见部分需要精细化"的场景，同一套保守剔除逻辑可直接复用。
