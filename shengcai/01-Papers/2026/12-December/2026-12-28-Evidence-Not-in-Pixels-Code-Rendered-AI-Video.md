---
type: paper
created: 2026-12-28
updated: 2026-12-28
tags: [paper, 渲染, AI视频检测, 内容溯源, C2PA, 2026]
status: processed
domain: rendering
agent: shengcai
source: https://arxiv.org/abs/2612.32296
---

# The Evidence Is Not in the Pixels: Code-Rendered AI Video and the Limits of Artifact-Based Detection and Labeling

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | The Evidence Is Not in the Pixels: Code-Rendered AI Video and the Limits of Artifact-Based Detection and Labeling |
| **作者** | Bo Zou*, Shuwen Yang*（\*同等贡献；通讯 bo@breadmedia.com） |
| **发表** | arXiv 预印本，v1 于 2026-11-26 提交（cs.CV）；文中标注 November 2026 |
| **链接** | [原文](https://arxiv.org/abs/2612.32296) |
| **DOI** | N/A（abs 页未列出） |
| **代码** | https://github.com/boryzoo/code-rendered-video-evidence（代码、渲染输出、哈希全部公开以供复现） |

**arXiv ID**: 2612.32296v1
**Categories**: cs.CV (主)

---

## 核心贡献

> 当 LLM 写代码、确定性引擎（Manim / Remotion / Blender）渲染像素时，AI 参与**不留下任何生成器痕迹**；因此锚定在成品 artifact 上的治理机制（事后检测、像素水印、服务端隐式标签）不只是「能力不足」，而是**瞄错了地方**。

1. **形式化 + 构造性零散度实例（§3–4）**：把 code-rendering 形式化为经过无权重确定性渲染器 $\mathcal{R}$ 的 Markov chain；由数据处理不等式得 $\mathrm{TV}=0$，把任意纯像素分类器的准确率上界钉在 chance（0.5）。给出可复现的一对**结构迥异**程序（字符相似度 0.094、行 Jaccard 0.0556）渲染出 **bit-identical** 的 75 帧与 MP4（SHA-256 相同）。
2. **受控三方对比实验（§5）**：human After Effects vs 单次 LLM 编码渲染 vs 商业 diffusion（Jimeng 2.0），两个 motion-graphics 场景、严格 codec 归一化。**static-background shimmer** 在 human 与 code 两组都恰为 **0.0**，完美分离 diffusion（**AUROC 1.00**）。四个公开检测器中，**8 个 detector-scene 组合里有 7 个**把 code-rendered clip 评为「不比 human 更像 AI」。
3. **按 evidence locus 分类（§6）**：审计 C2PA v2.2–v2.4 所依赖的 IPTC `digitalSourceType` 受控词表，指出其把「是否用了训练模型」与「像素渲染层」绑定，导致两阶段 code rendering **无合法类别**可用；提出 **evidence locus**（artifact-resident vs process-resident）作为与「训练模型是否参与」正交的分类维度。

---

## 技术方案

### 核心思想

论文把 AI 视频生产分成两条**机制上完全不同**的流水线：

- **Diffusion-generated**：训练好的生成器把 prompt + seed 直接映射到像素。像素数组本身就是训练模型的随机输出，采样过程留下的任何统计规律（静态区的 temporal shimmer、特征频谱残留）都由像素承载，因此对 artifact 的观察者可见。
- **Code-rendered**：训练模型（通常是 LLM / coding agent）把 prompt 映射到**程序**，再由**不含任何学习权重**的确定性渲染器把程序映射到像素。人类手写程序走的是同一条第二步。

关键在于：**决定「谁写的这段程序」的信息在渲染之前存在，渲染之后被完全丢弃**。渲染器是多对一的（many-to-one）映射，因此任何纯像素分类器都无法区分两个渲染出相同像素的程序——不是检测器不够好，而是**信号不在输入里**。

### 关键技术

| 技术 | 说明 |
|------|------|
| **Evidence locus 二分** | **artifact-resident evidence**：可仅从分发后的 artifact 计算出的属性（像素统计、生成器指纹、内嵌的像素/潜空间水印、存活于分发后的文件级元数据）。**process-resident evidence**：只存在于生产过程中的证据（程序文本、修订历史、prompt 与 agent 日志、导出时记录的构建元数据）。 |
| **Markov chain 论证（§3.3）** | 由 $\mathrm{AI}\to P\to V$ 的数据处理不等式，$\mathrm{TV}(P,V\mid \mathrm{AI})$ 受限于 $P$ 携带的信息；确定性渲染器多对一 ⇒ 两个不同作者的程序可渲染出同一输出 ⇒ 两个条件分布重合 ⇒ **任何容量的纯像素分类器都无法超过 chance**。作者明确说明这是标准信息论事实，**不作为新定理**，其作用是把「检测失败是信号缺失而非模型能力问题」这一点讲精确 |
| **构造性零散度实例（§4）** | 3 秒动画规格：720×720、25 fps、75 帧；深色背景 RGB(16,22,34)；笛卡尔网格（间距 60 px，线宽 1，RGB(34,46,68)）；参考圆（中心 (360,360)，半径 210，轮廓宽 2，RGB(64,92,132)）；Lissajous 轨迹 $x(\theta)=360+210\sin(3\theta+\pi/2)$，$y(\theta)=360+210\sin(2\theta)$，折线宽 4，RGB(56,212,198)；十字准星引导线宽 2 RGB(240,96,122)；tracer 圆半径 10 实心 RGB(255,196,64) + 2 px 白色轮廓。**Implementation H**（命令式循环）vs **Implementation M**（dataclass + 小函数的声明式实现），同一 Pillow 12.1.1 光栅化 + FFmpeg 8.1.1 / libx264 r3222 bit-exact 编码。两者共享低位约定：ImageDraw primitive 顺序、301 个均匀 trail 采样（含端点）、Python `round()` 整数坐标吸附 |
| **Static-background shimmer** | 最贴近机制的**白盒**物理量：应静止区域的逐帧变化。确定性渲染器（无论 After Effects 还是 Python 脚本）每帧重绘同一静态区域 ⇒ 完全相同；diffusion sampler 则不然 |
| **其他白盒统计量** | 8×8 DCT AC sparsity、二阶时间残差、2D FFT 高频能量比、2D FFT 频谱斜率、DCT Kurtosis、一阶差分——共 5 项主指标 + 附录补充指标 |
| **四个公开检测器** | Ateeqq（SigLIP-based 图像分类器）、Organika（Swin-based、对 SDXL 图像训练）、UnivFD（官方 linear head + CLIP ViT-L/14）、以及**本文对 training-free D3 视频统计量的重实现**（基于 X-CLIP 特征；D3 越低越像 diffusion） |
| **受控实验设计** | Group A：专业动效设计师的既有 After Effects 作品；Group B：Gemini 4 Neon 观看 A 组视频 + 抽取参考帧与 3 fps contact sheet 后**单次生成**的 Pillow+NumPy→FFmpeg 过程式脚本（无 .aep 工程文件、无外部贴图、无迭代视觉调优）；Group C：Jimeng 2.0 (VIP mode) 用中文 prompt + A 组参考帧生成 |
| **Codec 归一化** | 六个 clip 统一重编码：Scene 1 为 720×720，Scene 2 为 1280×720，25 fps，libx264，CRF 18，yuv420p，`-map_metadata -1 -an` 剥离元数据与音轨；评测时丢弃首尾各 5 帧 |
| **Evidence locus 四象限（§6.2）** | 把「训练模型参与 × 证据所在」交叉，得四象限：① 直接生成式媒体（artifact-resident，如 diffusion）；② code-rendered AI 媒体（process-resident，如 LLM 写的 Manim/Remotion/Blender 脚本）；③ 相机/传感器采集（artifact-resident，含物理传感器噪声、PRNU、硬件 C2PA 签名）；④ 人类数字创作与纯程序化媒体（process-resident，如 After Effects、手写 shader）。**现有检测器是沿水平线工作的**（把左上格的 diffusion 采样痕迹与右列分开），却把这条 artifact-locus 边界误当成 AI-involvement 边界 |
| **最小化声明分离（§6.3）** | ① 把 upfront 类别拆开：**direct generative media**（训练模型合成媒体信号）vs **AI-coded programmatic media**（训练模型生成符号代码/场景描述，由无权重确定性引擎渲染）。可实现为独立的 `digitalSourceType` term，或作为 `trainedAlgorithmicData`（作为 ingredient）+ `algorithmicMedia`（作为 rendering action）的结构化配对。② 保持日常披露轻量：**不要求**上传源码仓库、prompt 日志或工程包；一个声明式标签就足以让平台与审阅者知道不应期待像素级检测能flag这类内容 |
| **可选的构建期溯源接口（§6.4）** | C2PA 的 export-time（post-render）签名可记录渲染引擎（`c2pa.actions` 中的 `softwareAgent`）与上游脚本/素材的加密哈希（`ingredients`），结构上对应软件供应链证明 **SLSA / in-toto**（附录 D 给出结构映射表） |

---

## 公式

```math
// --- §3.3 核心命题：数据处理不等式 ---
// AI ( authorship )  ->  P ( program )  ->  V ( rendered video )
// 由于 (AI -> P -> V) 构成 Markov chain：
\mathrm{TV}\!\left(P,V \mid \mathrm{AI}\right) \;\ge\; \mathrm{TV}\!\left(P,V\right)

// 纯像素分类器（等类先验）可达的最佳准确率
\mathrm{Accuracy}_{\max} \;=\; \frac{1}{2}\bigl(1+\mathrm{TV}\bigr)

// 若人类写的程序 p_h 与模型写的程序 p_m 满足 TV = 0，则两个条件分布重合，
// 任何纯像素分类器——无论容量、无论训练多少数据——都无法超过 chance

// --- §4 构造性实例 ---
// 字符级相似度 0.094，行集合 Jaccard 0.0556
// 逐帧最大 L1 / L2 像素误差均为 0.0
// 帧经验分布重合：TV = 0，JSD = 0
// => 该实例上 Bayes 最优准确率恰为 0.5

// --- §5.2 机制级信号：静态背景 shimmer ---
// 确定性渲染器：每帧重绘静态区 => shimmer = 0
// diffusion sampler：静态区仍有微抖 => shimmer > 0
\mathrm{AUROC}(A \text{ vs. } C) = \mathrm{AUROC}(B \text{ vs. } C) = 1.00
\mathrm{AUROC}(A \text{ vs. } B) = 0.50

// --- §5.4 D3 统计量（重实现，基于 X-CLIP 特征）---
// 二阶特征波动率，越低越像 diffusion
\mathrm{volatility}(C) < \mathrm{volatility}(A) \approx \mathrm{volatility}(B)
```

```math
// --- 附录 B.3：低分辨率/高频辅助度量（实验中实际使用的统计量）---
\mathrm{RMSE}_{\%}=100\,\mathrm{RMSE}/I_{\mathrm{sig}},
\qquad
\mathrm{RMSE}=\sqrt{\frac{1}{|\Omega|}\sum_{\vec{x}\in\Omega}|f(\vec{x})-g(\vec{x})|^{2}}

\mathrm{PSNR}=20\log_{10}\!\left(\frac{\max_{\vec{x}\in\Omega}|f(\vec{x})|}{\mathrm{RMSE}}\right)\,\mathrm{dB}
```

---

## 代码片段

```text
论文未在 HTML 正文中给出代码块（无 ltx_listing / pre 元素）。
以下为依据论文 §4 / 附录 A.2 重建的规格与验证流程（论文提供 spec.txt 与 exp1_results.json）：

// --- spec.txt：实验 1 的自然语言场景规格 ---
Canvas & Timing : 720x720 px, 8-bit RGB; 25 fps, 75 frames (0.00-3.00 s);
                  solid background RGB(16, 22, 34)
Cartesian Grid  : spacing 60 px, line width 1 px, RGB(34, 46, 68)
Reference Circle: centered at (360,360), radius 210 px, outline width 2 px, RGB(64, 92, 132)
Lissajous       : x = 360 + 210*sin(3*theta + pi/2)
                  y = 360 + 210*sin(2*theta)
                  polyline width 4 px, RGB(56, 212, 198)
Guides & Tracer : guide lines from (x_k, 360) and (360, y_k), width 2 px, RGB(240, 96, 122)
                  tracer circle radius 10 px filled RGB(255, 196, 64),
                  2 px RGB(255,255,255) outline

Shared low-level conventions (必须一致，否则只能得到近似相同而非 bit-identical):
  - ImageDraw primitive ordering
  - 301 uniform trail samples (inclusive)
  - Python round() integer coordinate snapping

// --- 渲染与验证（Environment 1: Python 3.13.5）---
// pillow==12.1.1, numpy==2.4.4, scipy==1.17.1, matplotlib==3.10.9
// ffmpeg 8.1.1 (Homebrew) linked against libx264 r3222, bit-exact mode
// 验证脚本: verify_zero_divergence.py
//   compare source files (character similarity 0.094, line Jaccard 0.0556)
//   compare raw RGB frames  (75/75 identical SHA-256; max per-frame L1 = L2 = 0.0)
//   compare encoded MP4     (byte-for-byte identical, same SHA-256)

// --- 实验 2 归一化与评估 ---
// 渲染脚本: render_scene1.py, render_scene2.py  (Pillow + NumPy -> FFmpeg)
// 归一化:  ffmpeg -r 25 -c:v libx264 -crf 18 -pix_fmt yuv420p -map_metadata -1 -an
// 评估前丢弃首尾各 5 帧
// 检测器环境 (Environment 2: Python 3.10.20, Apple MPS):
//   torch==2.3.1, transformers==4.51.3, huggingface-hub==0.36.2,
//   safetensors==0.8.0, pillow==11.3.0, numpy==1.26.4, scipy==1.15.3, matplotlib==3.7.5
//   (不需要 open-clip-torch / torchvision / timm)
```

---

## 实验结论

- **数据集 / 素材**:
  - **实验 1**：自建 3 秒 Lissajous 动画规格（720×720、25 fps、75 帧），两个 LLM 编写的实现。
  - **实验 2**：两个无外部素材的 motion-graphics 场景。
    - Scene 1：2D 扁平矢量圣诞礼盒（弹跳 → 开盖 → 喷出丝带/星星/粒子 + 像素风 "MERRY XMAS" 字幕）。Group A 原片 **1250×1250、140 帧**；归一化后 720×720。
    - Scene 2：3D 霓虹玻璃立方体内含白色立体衬线字母 "K" 缓慢旋转一周。Group A 原片 **1920×1080、151 帧**；归一化后 1280×720。
  - Group C 中文 prompt（Jimeng 2.0, VIP mode，2026-11-24 生成）示例 Scene 1：「2D扁平矢量动效，纯深绿背景固定不动。红白条纹圣诞礼盒先轻微弹跳晃动，随后盒盖弹开，盒内喷出红绿色弯曲丝带、黄色小星星与装饰粒子，同时弹出白色像素风'MERRY XMAS'文字，节奏明快流畅。」

- **基线**:
  - Group A：human After Effects（专业动效设计师既有作品）
  - Group B：LLM agent (Gemini 4 Neon, Antigravity) 单次生成的过程式渲染脚本
  - Group C：Jimeng 2.0 (VIP mode) diffusion
  - 四个公开检测器：Ateeqq / Organika / UnivFD / D3（本文重实现）

- **结果**:
  - **实验 1（零散度实例）**：两实现字符相似度 **0.094**、行 Jaccard **0.0556**；**75/75** 原始 RGB 帧 SHA-256 完全相同；逐帧最大 L1 与 L2 像素误差均 **0.0**；两个 MP4 容器 **byte-for-byte 相同**（同一 SHA-256）；TV = **0**、JSD = **0** ⇒ 该对上的 Bayes 最优准确率恰为 **0.5**。容器哈希 `92a3e0078c628846cb93e71f9c1e7d83a282801f25fa04d712385f07fbb33fb9`；抽帧哈希：Frame 0 `7c8e25c1…de1159`、Frame 24 `051e9bd8…3503518`、Frame 49 `5d79fea0…6ef78892`、Frame 74 `f9952667…8af4d500`。
  - **Shimmer（Table 1）**：Group A 与 Group B 在两个场景都恰为 **0.000000**；Group C 为 Scene 1 **0.002954**、Scene 2 **0.000381**。AUROC：A vs C = 1.00、B vs C = 1.00（两场景）；A vs B = **0.50**（两场景）。
  - **其余白盒统计（Table 1）**：Scene 1 中 A vs B 的 AUROC 仅 0.50–0.63（DCT sparsity 0.50、二阶残差 0.52、FFT HF ratio 0.55、FFT slope 0.63），而 C 与其他组部分可分（0.75–0.90）。Scene 2 中 A 与 B 在若干指标上变得可分（DCT sparsity 0.90、二阶残差 0.94、两项 FFT 指标 1.00）——作者明确指出这是**内容差异**而非 model signature（Scene 2 的复刻在玻璃材质渲染上肉眼可见地不同；两个人类设计师的版本同样会被分开）。
  - **检测器输出（Table 2，frame-level 均值 ± 标准差）**：
    - **Ateeqq（SigLIP，越高越像 AI）**：所有 clip 都给 **0.0556–0.0558** 的高分，包括 human 制作的 → 强烈的 style-domain 偏置（图形动画 vs 相机实拍）。
    - **Organika（Swin，越高越像 AI）**：Scene 1 分离出 diffusion（**0.9934±0.0052** vs A **0.8838±0.1463**、B **0.8720±0.0916**）；Scene 2 则 diffusion（**0.2571±0.2210**）落在 A（**0.3053±0.1603**）与 B（**0.1969±0.1315**）之间。
    - **UnivFD（CLIP，越高越像 AI）**：Scene 1 三个 clip 全被判为 human（**0.0121 / 0.0040 / 0.0061**）；Scene 2 中 A（**0.4071±0.3638**）与 C（**0.3785±0.3435**）相近，而 B（**0.0077±0.0096**）明显更像 human。
    - **D3（重实现，X-CLIP；越低越像 AI）**：唯一在两个场景都分离出 diffusion 的检测器。Scene 1：C **0.0979** vs A **0.1301** vs B **0.1696**；Scene 2：C **0.0637** vs B **0.1723** vs A **0.1754**。
  - **总括规律**：**8 个 detector-scene 组合中有 7 个**把 code-rendered clip 评为「与 human 相同或更不像 AI」。唯一例外是 D3 在 Scene 2（0.1723 vs 0.1754，差 **0.003**），而到 diffusion clip 的差距超过 **0.10**（0.0637）。**没有任何检测器在任一场景把 code-rendered clip 实质性地推向 AI 一侧。**
  - **附录 B.2 完整白盒 clip 级统计**（2D FFT HF Ratio / FFT Slope / DCT AC Sparsity / DCT Kurtosis / 1st-Order Diff / 2nd-Order Diff / Static Shimmer）：
    - S1-A：0.3537 / 2.9644 / 0.9152 / 276.35 / 0.01384 / 0.02423 / 0.000000
    - S1-B：0.3506 / 2.9191 / 0.9144 / 270.28 / 0.01235 / 0.02158 / 0.000000
    - S1-C：0.3530 / 2.9342 / 0.8806 / 231.24 / 0.02925 / 0.05361 / 0.002954
    - S2-A：0.3096 / 3.2736 / 0.9753 / 1582.91 / 0.00422 / 0.00470 / 0.000000
    - S2-B：0.3461 / 3.0406 / 0.9803 / 2186.58 / 0.00509 / 0.00634 / 0.000000
    - S2-C：0.3374（其余项见论文附录表）
  - **IPTC / C2PA 词表审计（Table 3）**：
    - `trainedAlgorithmicMedia` → **下游混淆**：平台/审阅流程会读成端到端黑盒像素合成，掩盖了「输出其实是可检查代码确定性渲染出来的」。
    - `compositeWithTrainedAlgorithmicMedia` → **层级错配**：假定生成模型直接作用于视觉媒体层，而非在光栅化之前生成上游源文本。
    - `algorithmicMedia` → **定义自相矛盾**：渲染步确实不用训练数据（符合像素机制），但上游代码由 LLM 生成，违反其显式排除条款。
    - `digitalCreation` → **归属不准**：手写 Manim/After Effects 才属于这里，但用 LLM 写代码违反 "non-generative digital tools"。
    - `trainedAlgorithmicData`（C2PA 命名空间）→ **对媒体验证器不可见**：可准确标注中间的 `.py`/`.tsx` 脚本，但消费端视频平台与媒体校验器检查的是媒体级 source type，而非上游构建脚本。

---

## 局限性

论文第 7 节「Boundaries and Limitations」明确列出 **7 条**：

1. **流程记录不是测谎仪**：渲染出的视频不含作者身份信号，因此对不合作上传者的**事后执法仍未解决**。若创作者本地渲染 LLM 脚本、只发布剥离元数据的 MP4 而不声明、不提供上游文件，**任何纯技术检查都无法证明用过 LLM**。流程证据支持自愿合规与合约审计，而非对抗性检测。
2. **源码与 Git log 不能证明人 vs AI 作者身份**：即使创作者提供可复现源码，代码文本本身也无法可靠揭示哪几行是人写、哪几行是模型写，更无法排除「事后重写成与既有动画一致」。AI 辅助仓库的实证审计显示原生 Git history 与 commit trailer（`Co-authored-by`）不一致、在 rebase/squash 后脆弱、且容易被省略。代码文本的事后 AI 检测器与 N-gram code watermark 在常规格式化、变量重命名、语义保持重构下同样脆弱。
3. **可复现脚本的工程效用有限**：在合作披露或托管下，提供渲染脚本只能让验证者确认构建一致性（声明的代码确实确定性地产生分发帧）并对显式外部依赖（字体、SVG path、图像文件）做静态检查。它验证的是**像素如何被算出**，而非**创作逻辑从何而来**。
4. **没有本地信任根**：SLSA Level 2/3 依赖隔离的云端构建服务签署证明，相机 C2PA 依赖硬件保护密钥。而 code-rendered 视频主要在创作者的开放本机上用标准工具（Python、Manim、Remotion、Blender、FFmpeg）渲染，这些工具既无原生 C2PA 签名，又允许任意预渲染编辑。**没有覆盖编码环境与渲染器二者的可信执行边界，export-time 签名只能证明「某个本地进程导出了该文件」。**
5. **上游代码复用与 license laundering**：把视频追溯到 LLM 生成的脚本，只比完整溯源差一步。LLM 在公开仓库上训练，可能复现开源动画库的 pattern 或片段并剥掉版权声明与宽松/copyleft 条款。恢复原始人类代码归属需要专门的 corpus 级溯源追踪，超出模型识别本身。
6. **实验规模与自然风格分布**：实验 2 只评两个场景、一个商业 diffusion 生成器（Jimeng 2.0）、一个 coding agent（Gemini 4 Neon），且采用**模仿式设计**（B 组复刻 A 组）刻意压低内容差异以隔离渲染机制。在无约束的野外分布中，LLM 会表现**风格先验**（默认 easing 函数、几何布局、配色），可能在群体层面产生高于随机的统计可分性。测量这些风格先验在野外的聚簇强度、以及提示词消除它们的难度，留给更大规模 benchmark。
7. **混合流水线**：真实工作流越来越常组合范式——例如程序式 Remotion / Blender 合成里嵌入 diffusion 生成的纹理、背景或人物抠像。此时 artifact-resident 证据存在于被 diffusing 的子组件，而构图与运动仍属 process-resident。evidence-locus 框架原则上可自然扩展到组件级（ingredients）标注，但在混合视频上做时空定位评估超出本文范围。

另有作者自陈的**方法学简化**：实验 1 的两个实现都由 Gemini 4 Neon 在 Antigravity 环境的**同一 session** 内写出，命名/结构/风格被刻意分开，但**并非互不可见**（非 blind）。作者明确说明这不影响论证——命题只要求两个结构迥异的程序渲染出同一输出，谁写的并不进入推理。

---

## 相关工作

- [[Gao et al. 2026 Rethinking Visual Provenance]]（arXiv:2610.08137）— 最直接的概念先驱，明确区分 direct visual generation 与 LLM-driven code rendering；本文补上其自陈缺失的三块：形式化定理、实证评测、词表失效诊断
- [[D3 Training-Free AI-Generated Video Detection]]（Zheng et al. 2025, ICCV, arXiv:2508.00701）— 本文重实现的二阶特征波动率统计量
- [[UnivFD]]（Ojha et al. 2023, CVPR, arXiv:2302.10174）— 冻结 CLIP 特征上的 universal fake detector
- [[DeMamba / GenVideo]]（Chen et al. 2024, arXiv:2405.19707）— 百万级视频生成检测 benchmark
- [[RobustSora]]（Wang et al. 2025, arXiv:2512.10248）— 证明现有检测器部分依赖平台水印与容器痕迹
- [[Is the Watermarking of LLM-Generated Code Robust]]（Suresh et al. 2024, arXiv:2403.17983）
- [[Disappearing Ink: Obfuscation Breaks N-gram Code Watermarks]]（Zhang et al. 2026, arXiv:2507.05512）
- [[C2PA Technical Specification v2.1–v2.4]] — JUMBF manifest、`c2pa.actions`、`softwareAgent`、`ingredients`、AI disclosure assertions
- [[IPTC Digital Source Type controlled vocabulary]]（2024-09-17 版）— `trainedAlgorithmicMedia` / `compositeWithTrainedAlgorithmicMedia` / `algorithmicMedia` / `digitalCreation`（2024-09 取代已退役的 `digitalArt`）
- [[EU AI Act Article 50]]（Regulation (EU) 2024/1689）— 合成媒体的机器可读标记与可检测性要求
- [[GB 45438-2025]]（中国，2025-09-01 施行；《人工智能生成合成内容标识办法》）— 显式提示 + 隐式文件元数据/水印标识
- [[SLSA Specification v1.2 / in-toto]] — 软件供应链证明；附录 D 给出与 C2PA media credentials 的结构映射
- [[What Git Does Not Record]]（Wu et al. 2026, arXiv:2610.28655）、[[On Automated and Explainable Provenance of AI-Generated Code]]（Velasco et al. 2026, arXiv:2608.02329）— Git provenance 的不可靠性
- [[Permissive-Washing in the Open AI Supply Chain]]（Jewitt et al. 2026, arXiv:2602.08816）、[[Don't Trust the Label: License Laundering in AI Supply Chains]]（Jewitt et al. 2026, arXiv:2607.20300）— license laundering
- 代码渲染生态：[[Manim]] 系（[[TheoremExplainAgent]]、[[Manimator]]、[[Code2Video]] (ICML 2026)、[[LLM2Manim]]、[[ManimAgent]]、[[ManiBench]]）；2D/网页（[[Keyframer]]、[[Reason-SVG]]、[[DesignAsCode]]、[[LiveSVG]]、[[Animation2Code]]、[[Remotion]]）；3D（[[GPT4Motion]]、[[SceneCraft]]、[[BlenderRAG]]）

---

## 实现建议

- **实现难度**: **低**（工程）／**中**（治理与标准推动）。
  - 复现实验只需 Pillow + NumPy + FFmpeg，**不需要 GPU**；检测器评估在 Apple MPS 上跑 SigLIP/Swin/CLIP ViT-L/14/X-CLIP 即可。
  - 真正的难点是**标准与平台侧**：推动 IPTC / C2PA 增加独立 category 或结构化配对，以及让平台 UI 接受「AI-coded programmatic media」这一新声明。
- **预期性能**:
  - 机制层：确定性渲染链路的 shimmer 恒为 **0.0**，diffusion 为 1e-4 ~ 3e-3 量级 → AUROC 1.00 的完美分离。
  - 检测器层：现有检测器对 code-rendered 内容**基本无效**（8 组比较中 7 组不超过 human 基线；唯一例外差异 0.003，而到 diffusion 的差距 >0.10）。
  - 结论强度排序：**信息论上界（§3）> 构造性实例（§4）> 机制级 shimmer（§5.2）> 检测器佐证（§5.4）**——论文自身也强调论证不依赖任何单一检测器的数字。
- **适用场景**:
  - **内容审核 / 平台策略**：把「是否用了 AI」从单维二元拆成二维（是否训练模型参与 × 证据在哪），避免对可检查的确定性程序化图形套用为黑盒像素合成设计的政策。
  - **合规声明**：给诚实的创作者一个准确标签（`AI-coded programmatic media`），并明确告知下游「像素级检测器不应被期待 flag 这类内容」。
  - **高风险场景（商业授权、版权清理）**：应索取**上游工程件**（脚本、prompt、工程包、构建记录）而非重跑视觉取证。
  - **不适合**：把本方法当作「检测 code-rendered AI 视频」的工具——论文明确说明它做不到；也不适合在没有硬件信任根的本地渲染环境追求防篡改保证。
- **落地建议**：
  1. **在 metadata 层加正交维度**：为每个媒体条目记录 `trained_model_involved`（bool）与 `evidence_locus`（artifact / process / mixed）两个字段，而非单一 `is_ai_generated` 布尔。
  2. **保留 lightweight 声明**：日常发布只需一个声明式标签；不强制上传源码，避免把合规负担转嫁给普通创作者。
  3. **按需索取工程件**：仅在商业授权、版权清理、司法取证等高风险流程中，要求提供可复现构建（脚本 + 依赖 + 哈希），用于验证构建一致性与外部依赖静态审查——但要清楚这只能证明「像素如何被算出」。
  4. **检测策略调整**：对声明为 code-rendered 的媒体关闭像素级 AI 检测告警（避免 Ateeqq 那样的 style-domain 误报），把资源投向确属 artifact-resident 的 diffusing 子组件。
  5. **研究机会**：作者留下的开放方向包括——野外 LLM 风格先验的聚簇强度与提示词可消除性度量、混合流水线的组件级 evidence-locus 时空定位、以及在无硬件信任根的开放本地渲染环境中建立可信、隐私保护的构建期溯源。
