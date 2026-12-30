---
type: paper-batch
created: 2026-12-30
updated: 2026-12-30
tags: [paper-batch, rendering, arXiv-2026-12-30, cs.GR, 速览, 手势生成, 人群模拟, 神经表示]
status: processed
domain: rendering
agent: shengcai
source: https://arxiv.org/list/cs.GR/new
---

# arXiv cs.GR Dec 30 批次速览（外围论文）

**批次**: Showing new listings for Wednesday, 30 December 2026
**条目**: 4 新投 + 5 交叉 + 4 替换 = **13 条**
**已深度分析**: 见同目录 `2026-12-30-Adaptive-Worlds-*.md`、`2026-12-30-Feature-Aware-Space-Filling-Curves.md`、`2026-12-30-LumiField-*.md`

> 本文件记录**与渲染域关联较弱**但值得留档的论文，避免重复检索。

---

## 新投（4 条）

### 1. StrokeForm: Semantic Co-Speech Gesture Generation with Kinematically Grounded Motion Tokens
- **arXiv**: 2612.46211 | **作者**: Jingchuan Hu, Hongyun Yu, Gaige Wang, Jianchuan Chen, Zhiwen Chen, Chengfei Lv
- **发表**: **ICLR 2027 已录用** | 15 pages, 7 figures
- **项目页**: https://pixelai-team.github.io/TaoGesture/
- **核心**: 把语言级手势规划与动作生成连接起来（运动学接地的 motion token）。适配后的 LM 将手势形态与语言触发词关联，scheduler 把「笔画峰值」放在触发区间内；grounded tokenizer 将手臂构型、掌心朝向、手型映射到固定的 stroke-token 地址；语音条件 mask infiller 保留锚点并生成周围动作，phase conditioning 引导峰值处的实现。
- **结果**: BEAT2 跨方法研究中，planner-guided 的 StrokeForm-VQ 取得**最高平均语义匹配分**；固定语音与时序，用户可编辑请求的手势形态并让模型重生成周围动作
- **渲染相关性**: 「运动学 token → 动作」的分层结构与**动作重定向/IK 求解的分层解耦**思路一致，可类比

### 2. Feature-Aware Space-Filling Curves ⭐
- **arXiv**: 2612.46443 | Marius Schmitz, Lars Linsen (Jacobs University Bremen)
- **发表**: **IEEE TVCG (PacificVis 2027 journal track)** | 21 pages, 25 figures
- **代码**: https://github.com/m-schmitz-code/feature_aware_space_filling_curves
- → **已单独深度分析**，见 `2026-12-30-Feature-Aware-Space-Filling-Curves.md`

### 3. Adaptive Worlds for Walk on Spheres ⭐
- **arXiv**: 2612.46517 | Yunfeng Liao, Zihao Lin, Xiucheng Li (哈工大深圳)
- **10 pages, 13 figures**
- → **已单独深度分析**，见 `2026-12-30-Adaptive-Worlds-Walk-on-Spheres-Query-Dependent-LoD.md`

### 4. Proxyboros: Motion-Faithful Dynamic Self-Intersection Repair for Rigged Mesh Animations
- **arXiv**: 2612.46813 | Bangzhen Liu, Yuxin Yao, Dapeng Oliver Wu, Junhui Hou
- **发表**: **ICLR 2027** | 项目页见 arXiv
- **核心**: 绑定网格动画的动态自交修复优化框架，**交替 mesh-space 修复与 rig-space 姿态适配**。Mesh-Space Proxy Exploration 先提取中间几何代理捕获局部修复倾向，避免独立修复固化成时序不一致的静态解；Proxy-Guided Pose Adaptation 把该引导注入时序耦合的骨架轨迹，吸收稳定的表面分离线索、放松歧义的局部位移。
- **结果**: SMPL-H 序列与非 SMPL 绑定模型上，在修复质量、姿态保持、运动保真度三方面均优于 SOTA；跨异构网格与骨架拓扑通用
- **渲染相关性**: 表面分离（self-intersection repair）思路与**碰撞检测 / 皮肤穿透修复**相关

---

## 交叉投稿（5 条）

### 5. On Euler Spline Networks as Implicit Neural Representations
- **arXiv**: 2612.45608 | Przemyslaw Musialski
- **9 pages 正文 + 9 figures + 15 pages 附录**
- **核心**: **Euler spline network**——由方波反复积分生成的隐式神经表示族。每次积分使多项式次数 +1、衰减谐波同时保留基频。相同权重偏置下，该族从周期三角/二次激活延伸到 **SIREN 极限**。推导了场与空间导数在任意固定深度处的带符号渐近展开。
- **关键洞察**: **两个深度与宽度完全相同的正弦网络可以表示完全相同的场，但在 Euler spline 替换下以不同速率逼近它**——利用这一自由度可**指定收敛速率**（通过抵消连续谐波）。单次仿射替换下，最小宽度在单位基频归一化下**随指定收敛基线性增长**，在单位峰值归一化下**二次增长**。
- **结果**: 三次 Euler spline 网络直接训练后，重建精度与同规模 SIREN 相当；在紧凑域上，三次次数即可在场及其**前两阶导数**上同时获得任意精度
- **渲染相关性**: ⭐ **高**——INR 的频率谱控制直接对应**信号重建的收敛率**，对 3DGS/NeRF 的位置编码、多分辨率特征有直接借鉴价值

### 6. LumiField ⭐
- **arXiv**: 2612.46125 | Zhuocheng Li, Chunyue Ma, Fei Zhu, Meng Gai, Guoping Wang, Sheng Li (北京大学)
- **cs.CV 交叉至 cs.GR** | 10 pages, 6 figures, 4 tables
- → **已单独深度分析**，见 `2026-12-30-LumiField-Surface-Aligned-Irradiance-Fields-Video-Relighting.md`
- **备注**: 昨日（12-29）报告**遗漏**了此篇（当日被划入 12-28 批次），本次补录

### 7. Query-Based Flow Matching for Text-Guided Crowd Velocity Field Generation
- **arXiv**: 2612.46439 | Ziyi Chang, Julien Pettre (ANU)
- **核心**: 文本引导的群体级人群速度场生成。已有文本驱动方法把速度场优化为**密集双通道图像**，但密集目标不显式优先化空间信息量大的位置（转弯、瓶颈、障碍邻近过渡）。实证分析发现人群速度场**局部连贯但空间异质**。提出 **complexity-aware local flow matching**——查询式生成框架，从文本描述预测每个网格位置的速度；**目标导出的复杂度感知查询分布**把额外训练查询分配到空间信息量大的位置。
- **结果**: ATD 降低在障碍密集场景达 **62.9%**，多群体场景 **13.1%**
- **渲染相关性**: ⭐ **中高**——「查询式生成 + 复杂度感知采样」是**渲染加速中 importance sampling 的生成式对应物**；且人群速度场本身是**流体渲染的驱动条件**

### 8. OGFlow: Observation-Guided Flow Matching for Fine-Grained Geometric Facial Editing
- **arXiv**: 2612.46507 | Mayur Deshmukh, Shreyas Sachan, Sidharth Nair, Shafee Hassan, Noshaba Cheema, Mohit Mendiratta
- **核心**: 将面部几何编辑建模为**给定形变下的逆问题**：每个可见源像素约束其在编辑图像中形变足迹上的平均颜色。这些足迹的**频率响应**表明源在每个位置的每个空间尺度上约束强度——拉伸区域可保留宽泛明暗，但不保留单个毛孔。该估计同时引导**冻结 flow-matching 模型的采样**与**变形/生成细节的逐频带混合**。
- **结果**: 相对各指标最强基线，轮廓误差降低 **62%**，编辑区 LPIPS 降低 **65%**，用户研究中 **78%** 偏好
- **渲染相关性**: ⭐ **中**——「按空间尺度决定信任来源」的逐频带策略，与**渲染中的 LOD/频率分层抗锯齿**思路同构

### 9. VividWorld: Agentic Generation of Explorable and Dynamic 3D Worlds
- **arXiv**: 2612.46643 | Zhengyuan Lin, Xiaojie Xu, Zhen Li, Yufei Zheng, Runyi Li, Yonghao Yu, Gongxuan Wang, Zian Meng, Yuanyang Yin, Chuanhao Li, Kaipeng Zhang
- **23 pages, 11 figures**
- **核心**: 从单一文本提示构建可自由探索的动态 3D 世界。planner agent 先做主体专项调研并制定共享 world specification（场景构图、可导航区域、视觉质量要求、动态行为）；框架按**资产从可达视点的可见性**分配建模细节；builder agent 建模并动画化资产；独立 reviewer agent 评估渲染视图、遍历序列与运动片段；supervisor agent 监督构建并依据反馈指导修改。
- **设计动机**: 视频世界模型直接合成视觉观测，**长期探索与重复访问时难以维持时空一致性**；显式 3D 表示通过持久几何与运动天然支持跨视角跨时间的一致性
- **渲染相关性**: ⭐ **中**——「按可见性分配建模预算」与渲染域的 LOD/资源分配是同一类问题

---

## 替换投稿（4 条，仅记录）

| arXiv | 标题 | 备注 |
|-------|------|------|
| 2612.24648 | MATE-CAD: Mechanical Assembly Testing and Evaluation for CAD Generation | 17 pages, 12 figures |
| 2406.16864 | StableNormal: Reducing Diffusion Variance for Stable and Sharp Normal | 法线估计，与渲染直接相关 |
| 2610.24926 | Stable Signer V3: 4D Deformable Primitive Splatting | 4D 可变形图元 splatting |
| 2612.39975 | PhysFauna: World-Grounded 3D Quadruped Motion Across Species | 23 pages, 19 figures |

---

## 会议侧通道检查

| 源 | 状态 | 结论 |
|----|------|------|
| SIGGRAPH Asia 2026（Jiong Chen 镜像） | ✅ 正常（339 papers / 55 sessions） | 会议日期 **12/1–4**，不在窗口内 |
| ACM DL | ❌ HTTP 403 | Cloudflare 拦截，与历期一致 |
| Crossref | ⚠️ HTTP 200 语义漂移严重 | 唯一真实命中 RT-DRC（EDA 设计规则检查，非渲染） |
| GitHub Releases (OptiX / RTXNRD) | ⚠️ HTTP 404 | 仓库路径变更，需重新定位 |

---

## 相关笔记

- [[2026-12-30-Adaptive-Worlds-Walk-on-Spheres-Query-Dependent-LoD]]
- [[2026-12-30-Feature-Aware-Space-Filling-Curves]]
- [[2026-12-30-LumiField-Surface-Aligned-Irradiance-Fields-Video-Relighting]]
- [[2026-12-29-daily-search-report]]
