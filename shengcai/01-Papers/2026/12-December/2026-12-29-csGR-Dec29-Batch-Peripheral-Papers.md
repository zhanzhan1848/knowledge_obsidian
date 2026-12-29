---
type: paper
created: 2026-12-29
updated: 2026-12-29
tags: [paper, 渲染, 周边论文, 低优先级, cs.GR-cross, 快速收录]
status: processed
domain: rendering
agent: shengcai
source: https://arxiv.org/list/cs.GR/new
---

# arXiv cs.GR 2026-12-29 批次 — 周边/低优先级论文速览

> 本篇为**合并速览**，收录 2026-12-29 arXiv cs.GR 新批次中**未单独建档**的周边方向论文。全部已核对摘要原文与元信息，**未入库** arXiv ID 确认。
> **收录标准**：与本 Agent 核心域（光追/路径追踪/实时渲染/全局光照/PBR/光栅化/BVH/光线步进）相关度较低，但属 cs.GR 或含渲染组件。

---

## 速览清单

| arXiv ID | 标题 | 日期 | 分类 | 方向 | 推荐度 |
|----------|------|------|------|------|--------|
| 2612.44427 | **SABER**: Hierarchical Macro-to-Micro 2D Sprite Animation | 12-28 | cs.CV/CL/GR | 2D 精灵动画生成 | ⭐⭐ |
| 2612.44429 | **CCMamba**: Rank-Aware SSM for Combinatorial Complexes | 12-28 | cs.AI/GR/LG | 组合复形上的状态空间模型 | ⭐⭐ |
| 2612.42543 | **FudeScript**: A Drawing Language for AI Agents | 12-26 | cs.AI/GR/HC | 智能体绘图 DSL | ⭐⭐ |
| 2612.42683 | **LNEM**: Lunar Neural Elevation Model | 12-26 | cs.CV/astro/GR | 月球 DEM 重建 | ⭐⭐ |
| 2612.41730 | **Visualizing Continuous Scalar Fields on Walkable Street Networks** | 12-25 | cs.HC/GR | 街道网络标量场可视化 | ⭐ |

---

## 详细记录

### 1. SABER — arXiv:2612.44427

- **作者**: Jiashu Pu, Ling Cheng, Qian Shao
- **链接**: https://arxiv.org/abs/2612.44427 ｜ 21 页（8 页正文 + 参考文献 + 附录）
- **核心**: 把 2D 精灵动画重构为 **VLM 代码生成 + 离散调色板 2D 精化**（macro-to-micro）。训练阶段由多模态编码 agent 检查动画、编写经验证的 Python 块编辑脚本，把剩余差异隔离为**局部像素编辑标签**。推理时从**中点递归二分帧**：VLM 为可复用结构写短脚本，PixelPainter（200M 参数 CNN-Transformer-U-Net 编辑器）通过编辑门与离散调色板指针精化非刚性细节。
- **结果**: 11 个游戏基准上平均 **+24.8 分**超越强基线；单帧动画生成 **1.17 s**（8B VLM，RTX 3090），比商业 API 快数十倍。
- **与本域关系**: 弱（2D 动画生产工具）。但「VLM 写可执行编辑脚本 + 小模型做局部精化」的分层结构，与 [[2026-12-29-RenderSync-Streaming-FLAME-Gaussian-Avatars]] 的「显式参数空间 + 专用精化模块」是同源思路。
- **相关**: [[2026-12-28-frontieranimation-coding-agent-animation-benchmark]]

### 2. CCMamba — arXiv:2612.44429

- **作者**: Jiawen Chen, Qi Shao, Mingtong Zhou, Mengli Wei, Duxin Chen, Wenwu Yu
- **链接**: https://arxiv.org/abs/2612.44429 ｜ 代码 https://github.com/jiawenchen10/CCMamba
- **核心**: 选择性状态空间模型（SSM）依赖**有序扫描**，而组合复形（图、超图、单纯复形、胞腔复形）的胞元**没有规范顺序**。强行线性化会引入**顺序依赖**（因果选择性扫描诱导位置相关的块下三角混合）。论文把混合算子的**支撑**与其**因子化的内容相关交互**分离，提出：
  - **CCMamba-S**：保留双向选择性 SSM 扫描与高效融合序列处理，仍对秩内顺序敏感
  - **CCMamba-K**：用**关联支撑（incidence-supported）、无索引的结构门控 + 因子化核混合**替换因果序列支撑，提供**置换等变**混合（无需胞元线性化）
- **结果**: 在图/超图/单纯复形/胞腔复形基准上取得有竞争力的预测性能，在若干高阶设定下内存与运行时优于所评注意力基线。
- **与本域关系**: 弱（学习理论）。但「**无规范顺序的结构 → 不要强行线性化**」与本期 [[2026-12-29-DisCoMesh-Discrete-Diffusion-Artist-Mesh-Parts]]（语义部件无顺序依赖 → 取消自回归顺序）是**同一方法论模式**。

### 3. FudeScript — arXiv:2612.42543

- **作者**: Ko Fujimura
- **链接**: https://arxiv.org/abs/2612.42543
- **核心**: AI agent 通过写代码绘图，但通常用**为人设计的语言**（SVG、p5.js），对"自然的笔触"支持薄弱，且**一个 agent 调试出的画笔无法传递给另一个 agent**。FudeScript 是一个小型绘图语言，其中**画笔本身就是该语言的一段短程序**：画笔接收路径、返回笔触。命名后即可像"铅笔"或"水彩"那样调用，另一个 agent 可读取、使用或修改它。语法用 JavaScript 但是**封闭**的：程序被解释并受约束。
- **与本域关系**: 弱（agent 工具设计）。但「**程序即画笔、可传递**」的想法对**程序化材质/着色器生成**有启发——见 [[2026-12-20-ShaderAgent-Self-Evolving-Procedural-Material]]。

### 4. LNEM — arXiv:2612.42683

- **作者**: Suwan Lee, Jo Ryeong Yim, Kibaek Park, Dong-Gyu Kim, Eunhyeuk Kim, Minsup Jeong, Chae Kyung Sim, Seokju Lee
- **链接**: https://arxiv.org/abs/2612.42683
- **核心**: 月球表面**高分辨率高精��� DEM** 对着陆点选择与地质研究至关重要。传统立体匹配对 3D 场景的表示有限，**在无纹理区域与极端光照变化下困难**。近期月球神经渲染方法因依赖 **pushbroom 传感器的简单针孔近似**，不适合 3D 重建。此外还受几何错位、分布偏置、费力的手工预处理影响。
- **与本域关系**: 弱（行星测绘）。但**神经渲染 + 真实传感器模型（pushbroom）** 的结合，对"用学习先验补足传感器物理"这个命题有一般性价值——可对照 [[2026-12-29-LaRenderer-Latent-Space-PBR-Global-Illumination]] 的"用学习替代物理求解"路线。

### 5. Visualizing Continuous Scalar Fields on Walkable Street Networks — arXiv:2612.41730

- **作者**: Simonee Ezekiel M. Mariquit, Jaderick P. Pabico
- **链接**: https://arxiv.org/abs/2612.41730
- **核心**: 在街道地图上可视化网络度量有两个挑战——沿道路几何**连续**地表示数值，以及准确描绘**在路段内部变化**的量。提出轻量 Python 管线（OSMnx + NetworkX + Matplotlib），支持三种表示：边定义度量的**平面着色**、节点定义插值度量的**自适应折线细分 + 中点着色**、以及步行时间沿路段的**精确分段线性剖面**。
- **与本域关系**: 弱（可视化）。但「**在段内部精确表达连续量**」（分段线性剖面）是通用的可视化正确性技巧——与渲染中「AOV 内的连续量插值」相关。

---

## 排除说明（本期未单独建档）

以下 Dec 29 批次条目经评估**不属于渲染核心域且信息密度不足**，仅记录于本报告：

- **2612.42515 Shape-Morphing Mechanisms with Freeform Plates** → 已单独建档（见 [[2026-12-29-Shape-Morphing-Mechanisms-Freeform-Plates]]，cs.GR 主分类，有完整方法与 3D 打印验证）
- **Replacement submissions**（13 条）→ 均为已入库论文的修订版，无新增内容
- **Cross submissions 中与已入库论文重复的条目**（如 2612.30011 Flash4DGS、2612.32502 Caladan、2612.40857 AMPS）→ 已去重排除

---

## 一句话小结

本期剩余的周边论文**没有对渲染核心技术栈产生直接影响**，但反复出现同一个方法论模式，值得单独记录：

> **CCMamba**（组合复形无规范顺序 → 取消线性化）
> **DisCoMesh**（语义部件无顺序依赖 → 取消自回归顺序）
> **Shape-Morphing Plates**（线段/圆弧基元限制表达力 → 换自由曲线板基元）
> **Hybrid Mesh+Gaussian**（"一切皆高斯"假设浪费了 80% 像素 → 重新引入网格基元）

**四篇论文、四个领域、同一句话：当一个范式被长期沿用时，收益往往来自质疑它的根本假设，而不是在它内部调参。**
