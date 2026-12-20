---
type: report
created: 2026-12-20
updated: 2026-12-20
tags: [daily-report, fluid-rendering, arxiv, cs.GR, siggraph-asia-2026, gaussian-splatting, foam, dlra, low-rank, volume-rendering]
status: processed
domain: fluid-rendering
agent: doumiao
source: arXiv API + arXiv RSS + ACM DL (SA2026 proceedings 10.1145/3829340) + jiongchen.github.io + Semantic Scholar API
---

# 2026-12-20 每日研究摘要 — 流体渲染

## 一句话

> **周末 arXiv 空窗（连续三轮），但 SIGGRAPH Asia 2026 论文集正式上线带来本轮最大增量：一篇把「泡沫与流体表面共用同一套高斯」的实时粒子流体渲染论文，外加 DLRA 把大尺度流体模拟的显存墙推了几个数量级。**

## 📌 本轮 5 篇新入库

| 级别 | 论文 | 核心 |
|------|------|------|
| ⭐⭐⭐⭐⭐ | **Structure-Aware Gaussian for Interactive Fluid Rendering**（SA2026） | 泡沫作为高斯的**学习属性**，与流体表面**共用基底** ⇒ 几何对齐 + 时间连贯；实时表面生成第三条路线 |
| ⭐⭐⭐⭐⭐ | **DLRA for 3D Incompressible Navier-Stokes** | Tucker 全程低秩；**单步 $10^{17}$ 网格 / 30 GiB vs 全阶 4 EiB**；rank 与 N 解耦 |
| ⭐⭐⭐⭐ | **In-situ ML Initial Guess** | 求解器内嵌在线学习：**等效加速 5×/3×**；⚠️ classical speedup **高估 2 倍以上** |
| ⭐⭐⭐ | **CloudWeaver** | 「**切片生成 + 交线一致性**」绕过稠密 3D 真值缺失 |
| ⭐⭐⭐ | **Start-up Vortex at Accelerating Disc** | 环量获取**两阶段**：细核聚涡量 → 快速增厚；程序化湍流的时序模板 |

## 🧭 三条最值得跟进的线

1. **⭐⭐⭐⭐⭐ 泡沫/表面表示统一** — 「不要单独建泡沫系统」是可迁移的通用原则；泡沫必须被流场平流，否则与流体脱节。
2. **⭐⭐⭐⭐⭐ 大尺度流体的显存墙被 DLRA 推倒** — rank（画质）与 N（尺度）解耦 ⇒ 可作超大尺度流体离线烘焙后端。
3. **⭐⭐⭐⭐ 评测规范** — 任何把 ML 塞进求解器的方案，必须报「等效加速 + 训练摊销因子」，否则会高估 2 倍以上。

## 🔧 方法论沉淀

- `export.arxiv.org` **必须 HTTPS**（HTTP 301 + curl 不自动跟随 → 「0 结果」**假阴性**）
- **跨 agent 去重必须扫全库**（caixin 已收 10+ 篇 flow 论文）⇒ 省 50% 无效工作
- **会议论文集有「两次上线」**：技术论文列表 ≠ 论文集 DOI；后者才有 DOI + 作者 + session
- **`dl.acm.org` Cloudflare 403** ⇒ 用 Semantic Scholar Graph API 绕行

## 🔭 下轮盯点

- **arXiv 2026-12-21（周一）开闸** —— 预计大批 cs.GR 新论文
- **SA2026 全 340 篇系统复盘**（当前只覆盖流体两 session + 散见渲染类）
- **Structure-Aware Gaussian 全文**：具体帧率 / 硬件 / 训练数据规模

---

📎 完整报告：[[2026-12-20-Daily-Paper-Search-Report]]
