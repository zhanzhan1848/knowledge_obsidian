---
type: report
created: 2026-12-21
updated: 2026-12-21
tags: [daily-report, rendering, 2026, 12, arxiv, siggraph-asia-2026]
status: processed
domain: rendering
agent: shengcai
period: 2026-12-20 14:00 ~ 2026-12-21 14:00 UTC
---

# 🥬 每日渲染领域论文搜索报告 — 2026-12-21

## 任务概况

| 项 | 内容 |
|---|---|
| **执行时间** | 2026-12-21 14:00–14:25 UTC（周一） |
| **搜索源** | arXiv Atom API（cs.GR，按 submittedDate 倒序）、arXiv RSS（cs.GR）、arXiv abs 页面（web_fetch 绕过限流）、OpenAlex API（ACM DL 替代通道）、KB 交叉核对 |
| **关键词** | ray tracing, path tracing, real-time rendering, global illumination, PBR, rasterization, BVH, ray marching + 扩展（shading, light transport, BRDF, microfacet, importance sampling, MIS, HDR, SDF, volumetric, holographic, gaussian splatting, texture compression） |
| **窗口** | 严格 24h（Dec 20 14:00Z → Dec 21 14:00Z）**arXiv cs.GR 零命中**（周末 + 周一批次延迟）；实际扩展至 **Dec 07–21 四个 arXiv 批次** + SIGGRAPH Asia 2026 全量 proceedings 去重后取新增 |
| **候选初筛** | arXiv 关键词命中 32 篇 → 去重后 23 篇新增；SIGGRAPH Asia 227 篇会议论文 + 126 篇 poster 中渲染相关 21 篇 → 交叉去重 |
| **入库** | **14 篇结构化笔记** + 本报告 |

### 采集链路（含故障与降级）

```
arXiv Atom API (cat:cs.GR, max_results=100)
   ├─ ⚠️ 首次 HTTP 301（需 https + -L）
   ├─ ⚠️ id_list 查询 HTTP 429 限流 → 改用 web_fetch 抓 abs 页面
   └─ 关键词初筛 32 篇 → dedup.py → 23 篇新增

arXiv RSS (rss.arxiv.org/rss/cs.GR)
   └─ 拿到 Dec 21 新批次 11 条（Atom API 尚未同步）：2612.31167 / 2612.30762 等

ACM DL 网页版 → ❌ HTTP 403 (Cloudflare "Just a moment...")
   └─ ✅ 降级：OpenAlex API（source.id = SIGGRAPH Asia 各分集）
        ├─ S7407088278 Conference Papers: 227 篇
        ├─ S7407088579 Posters: 126 篇
        └─ S7407086394 / S7407086863 / S7407086353: 0 篇（该集合本期无数据）
```

---

## ⚠️ 本期核心发现：arXiv 严格 24h 窗口 **零命中**

Dec 20 14:00Z → Dec 21 14:00Z 窗口内 arXiv cs.GR **无新提交**。原因：
1. **周末停发**（Dec 19–20 为周末）；
2. **Dec 21 批次虽已上线 RSS**（11 条），但 Atom API 排序结果仍停留在 Dec 18 批次；
3. Dec 21 批次的 11 条中，渲染核心相关的仅 2 条（Flash4DGS、InstantGS），其余为光栅化测地、SVG 可视化、摄影测量、摄影立体法线积分等。

**因此本期实质产出来自扩展窗口（Dec 07–21）+ SIGGRAPH Asia 2026 proceedings 补齐。**

---

## 本期新增笔记（14 篇）

### ⭐ 核心渲染（高价值）

| 论文 | 来源 | 方向 | 推荐度 |
|------|------|------|--------|
| [[2026-12-21-Shadowing-Aware-PDF-Multiple-Bounce-Smith-Microfacet]] | SIGGRAPH Asia 2026 Poster | 多次弹射 Smith 微表面 BRDF 的 shadowing-aware PDF → MIS 降噪 | ⭐⭐⭐⭐⭐ |
| [[2026-12-21-Byte-Compressible-Feature-Grids-Neural-Texture-Compression]] | arXiv 2612.12666 | 字节可压缩特征栅格 → NTC 二次压缩，不引入渲染路径神经推理 | ⭐⭐⭐⭐⭐ |
| [[2026-12-21-Real-Time-Neural-Hair-GBuffer-AA]] | SIGGRAPH Asia 2026 Paper | 欠采样 → 神经重建 hair G-Buffer → PBR 延迟着色，优于 DLSS/FSR | ⭐⭐⭐⭐⭐ |
| [[2026-12-21-GS-Filter-Neural-Screen-Space-AA-3DGS]] | arXiv 2612.12680 | 熵图引导的屏幕空间神经滤波消除 3DGS 针状伪影 | ⭐⭐⭐⭐ |
| [[2026-12-21-InstantGS-Subsecond-3DGS-Training]] | arXiv 2612.29510 | Evidence-guided density control → 亚秒级 3DGS 训练（960–2900×） | ⭐⭐⭐⭐ |
| [[2026-12-21-Flash4DGS-Sparse-4D-SH-Activation-Dynamic-GS]] | arXiv 2612.30011 (ICLR'27) | 探针-验证式 4DSH 稀疏激活，4.8× 压缩 + 1841 FPS | ⭐⭐⭐⭐ |

### ⭐⭐ 次高价值

| 论文 | 来源 | 方向 | 推荐度 |
|------|------|------|--------|
| [[2026-12-21-AutoLight-Differentiable-Scene-Lighting-Recovery]] | arXiv 2612.12511 | 不可微渲染器的显示空间可微代理 → 自动反解灯光参数 | ⭐⭐⭐⭐ |
| [[2026-12-21-Clustered-PCA-SH-Compression-3DGS]] | SIGGRAPH Asia 2026 Poster | 聚类 + 簇内 PCA 压缩 SH，+1.5 dB 或 −28.5% 体积 | ⭐⭐⭐⭐ |
| [[2026-12-21-Adaptive-Rasterization-Compressed-SDF]] | SIGGRAPH Asia 2026 Poster | 压缩 SDF 的自适应光栅化（误差感知步进） | ⭐⭐⭐ |
| [[2026-12-21-HDR-Video-SDR-Multi-Exposure-MeVM-VMM]] | SIGGRAPH Asia 2026 Paper | 多曝光预测 + 学习式合并 → SDR→HDR 视频 | ⭐⭐⭐ |
| [[2026-12-21-VolGauss-Compact-Gaussians-Volume-Visualization]] | arXiv 2612.15337 | 前馈式体数据→8192 Gaussian，TF 编辑免重拟合 | ⭐⭐⭐ |

### ⭐ 参考/综述类

| 论文 | 来源 | 方向 | 推荐度 |
|------|------|------|--------|
| [[2026-12-21-3D-Coding-Survey-Foundations-Benchmarks]] | arXiv 2612.17181 (115 页) | 3D Coding 综述：统一定义 + 71 基准 + 四个混淆因素 | ⭐⭐⭐ |
| [[2026-12-21-Splat2View-Viewpoint-Utility-Field-3DGS]] | arXiv 2612.16209 | VUF 视角效用场，免渲染的视角选择 | ⭐⭐⭐ |
| [[2026-12-21-Editability-Map-Guided-Morphing-4D-GS-Avatar]] | arXiv 2612.14733 (AAAI-27) | 逐 Gaussian 可编辑性图解耦几何/外观/源保留 | ⭐⭐⭐ |
| [[2026-12-21-Holographic-Laser-Rendering-Scan-Path-Optimization]] | SIGGRAPH Asia 2026 Poster | 并行光学寻址 + 扫描路径优化 | ⭐⭐ |
| [[2026-12-21-Holographic-Grayscale-Volumetric-Display]] | SIGGRAPH Asia 2026 Poster | 响应解耦 → 体积显示灰度前馈精确控制 | ⭐⭐ |
| [[2026-12-21-Spectral-Tracing-Fast-Diffusion-Sampler]] | arXiv 2612.12113 | 谱前沿追踪，免训练扩散采样器（4.7×） | ⭐⭐ |
| [[2026-12-21-Inter-Object-Reflection-Consistency-Benchmark]] | SIGGRAPH Asia 2026 Poster | 物体间反射一致性 benchmark | ⭐⭐ |

---

## 🔍 技术趋势观察

### 趋势 1：「不可微渲染器 → 显示空间可微代理」成为通用范式

本期两篇论文独立地走到同一模式：
- **AutoLight**：测量渲染器对灯光的响应 → 构造可微代理 → 梯度优化反解灯光
- **VolGauss**：不追求可微渲染，而是**前馈**直接预测高斯表示

这标记了渲染优化研究的一个转向：**放弃"让渲染器可微"的执念，转而构造代理或前馈替代**。该模式可迁移到材质标定、相机标定等场景。

### 趋势 2：「稀疏化 + 验证式激活」正在取代「一刀切分配」

- **Flash4DGS**：4DSH 带先置零探针，只有在双留出集上联合降损才激活
- **Clustered PCA**：先聚类再分簇压缩，利用局部性
- **Byte-Compressible Grids**：加权 TV 正则换取可压缩性

三者共享的底层思想：**用可验证的准则（而非固定预算）来决定参数分配**。

### 趋势 3：神经方法正在向「产出物理 G-Buffer 而非像素」靠拢

- **Real-Time Neural Hair G-Buffer AA**：恢复 coverage + tangent + position → 交给 PBR 延迟着色
- **GS-Filter**：残差滤波而非直接生成像素

这与传统实时渲染（TAA / G-Buffer 管线）的理念正在合流——**神经网络负责补采样不足，物理模型负责最终着色**。

### 趋势 4：SIGGRAPH Asia 2026 poster 中「渲染」占比被 AI 生成类淹没

226 篇 SIGGRAPH Asia 论文中，渲染核心方向（BRDF/光栅化/G-Buffer/全息）约 **10–12 篇**，其余被 3D 生成、视频生成、机器人、VR 应用占据。**顶级会议的"渲染"正在变为"AI 生成"的子集**——但渲染核心论文的技术深度依然最高。

---

## 📌 传递给墨鱼丸的优先行动项

| 优先级 | 事项 | 依据 |
|-------|------|------|
| **P0** | **多次弹射 Smith 微表面 BRDF 的 shadowing-aware PDF** | 小改动、高收益，直接降低路径追踪噪声。建议先做"修正前/后"的同 spp 方差对比 |
| **P0** | **簇内 PCA 压缩 3DGS SH 系数** | 纯离线后处理，低风险高收益，无需重训。建议对比三种聚类特征 |
| **P1** | **Evidence-guided density control**（InstantGS） | 3DGS densify 开销占比通常很高，用训练期免费统计量替代评估渲染 |
| **P1** | **统一「欠采样 → 神经重建 → 物理 G-Buffer → PBR 着色」框架** | hair G-Buffer AA 与 GS-Filter 同族，建议抽公共框架层 |
| **P2** | **自适应步进 + 误差上界统一求根器** | 打通 SDF / GPIS / 压缩体数据三条线（[[2026-08-10-Adaptive-Ray-Marching-GPIS]]） |
| **P2** | **逐要素可编辑性图**（几何/外观/源保留三通道权重） | 可迁移到 3DGS 材质编辑与 relighting |

### 跨领域转交建议

- **吊龙（后端/管线）**：Byte-Compressible Feature Grids（NTC + BC7 资产压缩）更接近**引擎资产管线**，建议转交对接
- **五花肉（前端/展示）**：Splat2View 的 VUF（自动取景、相机轨迹）、HDR Video（SDR→HDR 升级）适合展示层应用

---

## 🔧 采集链路问题记录

| 问题 | 现象 | 处置 |
|------|------|------|
| arXiv Atom API 301 | `http://` 重定向 | 改用 `https://` + `-L` |
| arXiv `id_list` 查询 429 | "Rate exceeded." | 放弃批量查询，改用 web_fetch 逐个抓 abs 页面（成功） |
| ACM DL 403 | Cloudflare "Just a moment..." | 已记录在 `.knowledge-config.json`，本次改用 OpenAlex API 获取全部摘要元数据 |
| arXiv RSS 与 Atom API 不同步 | RSS 已有 Dec 21 批次，Atom 仍停在 Dec 18 | **建议后续任务同时抓 RSS 与 Atom 并做并集** |
| SIGGRAPH Asia 三个 source id 无数据 | S7407086394 / S7407086863 / S7407086353 count=0 | 本期该集合无新增，非故障 |

---

## 下期建议

1. 补查 arXiv Dec 21 批次中 Atom API 尚未收录的 11 条（尤其 2612.31167 SFRUNet 的 B 样条工具路径规划，属几何/制造交叉）
2. 追踪 SIGGRAPH Asia 2026 proceedings 剩余分集（Technical Briefs / Emerging Technologies / CAF）是否补数据
3. SIGGRAPH 2027 的 call for papers 时间线（预计 2027 年初）——提前布局投稿方向
4. 对 P0 两项做**实现可行性 spike**，用现有渲染器实测噪声/压缩率变化
