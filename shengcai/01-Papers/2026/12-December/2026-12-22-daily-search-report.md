---
type: report
created: 2026-12-22
updated: 2026-12-22
tags: [daily-report, 渲染, 论文搜索, 2026-12-22]
status: processed
domain: rendering
agent: shengcai
source: "arXiv cs.GR + ACM DL (SIGGRAPH Asia 2026)"
---

# 📅 每日渲染论文搜索报告 — 2026-12-22

## 搜索范围

| 项 | 内容 |
|---|---|
| **时间窗** | 2026-12-15 ~ 2026-12-22（近 24h 为核心，兼顾一周内新发布） |
| **源 1** | arXiv `cs.GR`（API + recent listing，共扫描 100+ 条） |
| **源 2** | ACM Digital Library — SIGGRAPH Asia 2026 会议论文集（227 篇全量扫描，DOI 前缀 10.1145/3829340） |
| **源 3** | ACM TOG 期刊 / SIGGRAPH 2026（本次未发现新的渲染条目） |
| **关键词** | ray tracing, path tracing, real-time rendering, global illumination, PBR, rasterization, BVH, ray marching, shading, denoising, SDF, transmission function, neural rendering |
| **去重** | `~/.scripts/dedup.py` 比对 `shengcai/01-Papers/` 已有集合（含 arXiv ID 全文 grep） |

---

## 📊 本次新增（9 篇笔记 + 1 篇更新）

### 🔥 A. 最高优先级 — 光线追踪核心

#### 1. 🟢 CoPaCT: Recursive BVH Prefetching for Hardware Ray Tracing
- **arXiv** [2612.34975](https://arxiv.org/abs/2612.34975) · 2026-12-21 · 复旦大学
- **一句话**：硬件预取器递归展开 BVH 延迟分支，把"warp 只剩最后一条光线"时的尾部延迟吃掉。
- **关键数字**：
  - 单光线状态占 **warp 内存等待 49.9%**，其中 Downward+Leaf 占 **87.8%**
  - 加速：**2.26×**（vs demand-only）、**1.51×**（vs TTP）、**1.152×**（vs 打包基线 TTP-Group）
  - 硬件代价：**+0.005229 mm²/SM、+7.60 mW/SM**，能耗 **-1.22~5.60%**，能耗延迟积 **-14.26~18.06%**
  - ⚠️ **阴影光线收益为负**（及时命中率仅 4.94%，GM 0.992×）；时序预留 10% 后**不收敛**
- **笔记**：`2026-12-22-CoPaCT-Recursive-BVH-Prefetching-Hardware-Ray-Tracing.md`
- **跟踪价值**：🔴 最高

### 🎨 B. 神经 / 生成式渲染

#### 2. 🟢 NeuRender: Photorealistic Generative Rendering from Engine Signals
- **arXiv** [2612.31579](https://arxiv.org/abs/2612.31579) · 2026-12-18 · Qualcomm AI Research
- **一句话**：一个 1.3B 视频扩散模型，把 G-buffer **或**引擎渲染帧转成照片级视频，**4 步因果流式**。
- **关键数字**：
  - 训练：Wan2.1-T2V-1.3B 初始化，50K 对，41 帧 @832×480，4×H100
  - 总体分 **3.59**（引擎渲染模式）；NeuRender-Real **FID 45.6**（vs Kiwi Edit 57.3）
  - G-buffer 模式 withholding shading residual 仍 **3.55 vs 3.25**（GWR/NeuralSRender）
  - 用户偏好 **70.2% vs 2.4%**（对 GWR）；基线排序 Spearman **ρ=0.76**
  - 消融：联合训练 depth MAE **0.0224** vs 分离专家 **0.0372**
  - ⚠️ 分辨率仅 832×480，标牌/logo 文字常不可读
- **笔记**：`2026-12-22-NeuRender-Photorealistic-Generative-Rendering-Engine-Signals.md`

#### 3. 🟡 PhysReflect: Geometry and Perception Guided Diffusion for Mirror Reflections
- **SIGGRAPH Asia 2026** · [10.1145/3829340.3842250](https://doi.org/10.1145/3829340.3842250) · 11-30
- **一句话**：每个训练步把干净潜变量解码到图像空间，直接施加**反射专属的几何 + 感知约束**。
- **关键要点**：修复四类反射像差（位置偏移/方向错位/比例失衡/结构扭曲）；SAM2+TwinTrack 做镜内定位；DINOv2 语义一致性 + 光照一致性
- **笔记**：`2026-12-22-PhysReflect-Geometry-Perception-Guided-Mirror-Reflections.md`

### 🧱 C. 几何 / 重建

#### 4. 🟢 RBF Your SDF: RBF Interpolation of SDFs with Implied Tangent Points
- **SIGGRAPH Asia 2026** · [10.1145/3829340.3842207](https://doi.org/10.1145/3829340.3842207) · 11-30 · Cheng & Gingold
- **一句话**：把 SDF 样本的**切球结构**与 **RBF 插值**结合，用**全部样本**重建，保住被 marching cubes 圆化的**角点**。
- **关键数字**：所有测试分辨率下 **Chamfer 与 Hausdorff 双改善**；partition-of-unity 分解支持大网格
- **笔记**：`2026-12-22-RBF-Your-SDF-Implied-Tangent-Points.md`

#### 5. 🟡 BVHMesh: Face-First Mesh Generation on a BVH
- **arXiv** [2612.33031](https://arxiv.org/abs/2612.33031) · 2026-12-20 · 北大 SIGPKU · **代码开源**
- **一句话**：用**八叉树对齐的 BVH（OctBVH）**承载并行三角形解码，避免"顶点连通性错误被面恢复放大"。
- **关键数字**：非流形边比例 **0%**（MeshFlow 11.50%）；推理 **~15 s/mesh**（>10k 面）
- **笔记**：`2026-12-22-BVHMesh-FaceFirst-Mesh-Generation-BVH.md`

#### 6. 🟡 Fast Normal Integration for Photometric Stereo (Coarse-to-Fine Meshing)
- **arXiv** [2612.30313](https://arxiv.org/abs/2612.30313) · 2026-12-18 · **WACV 2027**
- **一句话**：把光度立体法向积分的网格构造从"自顶向下删"翻转为"自底向上插"。
- **关键数字**：8192×8192 下 **200k 顶点 / 73 s / RMSE 12.70**（pixel-based 1.72M 像素 / 77 s / 12.95；anisotropic 10k / 421 s / 14.96）；顶点数比前景像素少 **90%**
- **笔记**：`2026-12-22-Fast-Normal-Integration-CoarseToFine-Meshing.md`

### 💡 D. 外观 / 材质 / 体渲染

#### 7. 🟡 Beyond the Captured Views: Per-Texel SH Textures
- **arXiv** [2612.32675](https://arxiv.org/abs/2612.32675) · 2026-12-20
- **一句话**：留出**连续相机扇区**评测 SH 纹理，发现 degree-3 相对 diffuse 的 PSNR 优势在远视角**下降 1.95–5.56 dB**。
- **关键数字**：**单一 ridge 权重**即可在 3 条核心弧的**全部 44 个远视角**上让 degree 3 领先 diffuse；借助 3DGS 目标后 **degree 1 即可超过最佳纯照片 SH 拟合**（Garden 上 LPIPS 更差）
- **笔记**：`2026-12-22-PerTexel-SH-Textures-Angular-Coverage-Regularization.md`

#### 8. 🟢 VLTF: Learning Transfer Functions from Volumes and Language
- **arXiv** [2612.32013](https://arxiv.org/abs/2612.32013) · 2026-12-19
- **一句话**：条件扩散模型从**体数据 + 语言意图**生成 B 样条形式的体渲染传递函数。
- **关键数字**：TF 生成 **0.453 s/任务**（单 A100），**无需在线 LLM 调用**；Histogram–Coefficient Alignment 关联系数与直方图统计
- **笔记**：`2026-12-22-VLTF-Learning-Transfer-Functions-Volumes-Language.md`

### 📱 E. 实时 / 移动端

#### 9. 🟡 FreeME: Target-Buffer-Free Mobile Extrapolation for Rendered Frames
- **SIGGRAPH Asia 2026** · [10.1145/3829340.3842195](https://doi.org/10.1145/3829340.3842195) · 11-30
- **一句话**：**零辅助缓冲**（无 G-buffer / motion vector）的移动端帧外推，拆成"神经动态预测 + 相机矩阵静态重投影"再可微融合。
- **笔记**：`2026-12-22-FreeME-TargetBufferFree-Mobile-Extrapolation.md`

### ✏️ E. 已有笔记补充（1 篇）

#### 10. Inferred Shading（arXiv 2612.25612，原 12-20 笔记）
- 补充了论文原文核实到的**完整指标表**：
  - 性能：路径追踪 vs 本方法 **391× / 195× / 171× / 191× / 61×**（Bunny/Bunny-Buddha/Primitive/Cornell Box/Spray can）
  - 质量：PSNR **35.63**（Bunny）vs pix2pixHD 27.99；SSIM **98.20**（Spray can）vs 78.43
  - 训练数据量：简单场景 750–1000 张，复杂多物体 1500 张
  - 作者明确说明**不处理全局光照、不支持多种光源类型**

---

## 🔁 去重命中（未重复建档）

以下论文本轮再次出现在检索结果中，但**知识库已收录**，仅做比对未新建笔记：

| 论文 | 已有笔记 |
|------|---------|
| ReCache-GPIS（GPU 路径追踪随机几何） | `2026-12-17-` / `2026-12-20-` |
| LeafAlias（动态发光纹理实时重要性采样） | `2026-12-17-` / `2026-12-20-` |
| Inferred Shading | `2026-12-17-` / `2026-12-20-`（本次补充） |
| Image-Space Russian Roulette for MC Rendering | `2026-12-18-` |
| Gaussian Light Transport | `2026/09/2609.11430-` |
| OctaOctree Neural Radiosity | `2026/2606.08469_` |
| Diffusion Restore（交互式 MCMC 光传输） | `2026-12-18-` |
| Regression Multi-Mipmaps（无镶嵌位移光追） | `2026-12-18-` |
| Geometric Antithetic Sampling（时空调制光） | `2026-12-18-` |
| LUMEN / Relightable GS Virtual Production / PureLight | `2026-12-18-`, `2026/2026-06-03-` |
| ShaderAgent / VoLoDSplat / FocalGS / Real-Time Neural Hair GBuffer AA / Curvature-Aware Gaussian | `2026-12-18-`, `2026-12-20-` |
| VolGauss / Nlog²N Radiosity / Realistic Composite Fabrics / View-Consistent Material Editing / ShinySDF | `2026-12-17-`, `2026-12-21-` |

---

## 📈 本周期趋势观察（12-15 ~ 12-22）

**1. 光线追踪从"算法"走向"硬件"** 🔴
CoPaCT 是本周期唯一的**硬件架构级**光追论文，且聚焦纯性能工程（warp 尾部延迟），而非画质。同期 SIGGRAPH Asia 2026 的光追类论文（Image-Space Russian Roulette、Regression Multi-Mipmaps、Diffusion Restore）则集中在**蒙特卡洛采样效率**与**位移材质光追**。两条线合流指向同一目标：让光追在既有预算内跑得更快。

**2. "生成式渲染"从画质竞赛转向"物理合规"** 🟡
NeuRender（引擎信号 → 写实）与 PhysReflect（反射几何合规）代表两种诉求：
- NeuRender：**放弃物理求解，换取写实度**（承认间接光照/半透/精细材质"昂贵"）
- PhysReflect：**保留生成范式，但补上物理约束**（每步解码到图像空间硬加几何/感知损失）

值得注意的是 Inferred Shading（12-15）走的是第三条路——**用 GPU 固定功能做几何，神经网络只做着色**，声称 200× 加速。三者共同指向"传统管线 + 学习先验"的混合范式。

**3. 评测协议本身成为研究对象** 🟡
Per-Texel SH 论文的贡献核心是**揭示交错测试视图会系统性高估视角相关外观方法的优势**。这是一个方法论层面的警醒——对整个"视角相关外观"研究方向都适用。

**4. 工程约束驱动设计** 🟢
FreeME（零辅助缓冲）、BVHMesh（并行面解码）、Fast Normal Integration（反转细分方向）——共同点是**从一个具体的工程约束出发重设架构**，而非提出新原语。这类工作对落地的参考价值往往高于纯方法创新。

---

## 🎯 传递给 @墨鱼丸 的优先项

| 优先级 | 方向 | 具体内容 |
|--------|------|---------|
| **P0** | **BVH 遍历尾部延迟** | CoPaCT 的洞察：**单条光线也能暴露跨 BVH 分支的内存级并行性**。软件光追可尝试：(a) 优先调度剩余光线更少的 warp；(b) **阴影光线禁用/弱化预取前瞻**（论文实测其收益为负 0.992×）；(c) 移植 **Group128/Pair64 packet 打包**降低 leaf 读取扇区（论文观测 19.11M → 9.75M） |
| **P1** | **外观评测协议** | 立即改用**留出连续相机扇区**评测任何视角相关表示（SH / GGX 预过滤 / 神经材质）；加入**岭正则化**（一行成本，保住远视角质量） |
| **P1** | **生成式约束迁移** | PhysReflect 的"**每步解码到图像空间**"是极低成本的通用技巧——任何潜空间去噪任务都可套用，把像素/几何约束从"间接"变"直接" |
| **P2** | **SH 阶数压缩** | 有 3DGS 渲染目标可用时，degree 3 → **degree 1** 即可保持质量（存储与显存大幅下降） |
| **P2** | **移动端补帧** | FreeME 的"短期动态 + 长期静态"时间尺度分离 + **相机矩阵重投影缓存**，可作为不改造引擎输出格式的补帧层 |
| **P3** | **SDF → 网格保角点** | RBF Your SDF 的"隐含切点 = 零值约束"可加入现有 SDF 提取流程，避免角点被圆化 |

---

## 📌 下次关注

- **CoPaCT** 是否有 RTL 实现或与厂商合作（关注 arXiv v2 / 会议版本）
- **NeuRender** 是否开源权重与 NeuRender-Unreal 基准
- SIGGRAPH 2027 / HPG 2027 的光追硬件方向
- 12-22 arXiv 批次中尚未入库的条目（VLTF 配套数据集、VolGauss 后续等）

---

*报告生成：2026-12-22 14:32 UTC · 🥬 嫩牛肉 (shengcai) · 渲染研究 agent*
