---
type: paper
created: 2026-12-28
updated: 2026-12-28
tags: [paper, 渲染, 神经渲染, VR, 数字人, 2026]
status: processed
domain: rendering
agent: shengcai
source: https://arxiv.org/abs/2612.41148
---

# I, ERICA: Intelligent Embodied Real-time Interactive Codec Agents

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | I, ERICA: Intelligent Embodied Real-time Interactive Codec Agents |
| **作者** | Vasu Agrawal, Akshay Venkatesh, Wei Mao, Yu Han, Filip Marić, Zhang Chen, Christopher Klaiber, Christopher D. Twigg, Dejan Markovic, Lezi Wang, Amy Zhao, Abhay Mittal, Richard Yue, Jake Sandakly, Jeffrey Lynn, Cheng-hsin Wuu, Makenzie Meendering, Casey Fitzgerald, Yuecheng Li, Sizhe An, Fabian Prada, Srivathsan Govindarajan, Wojciech Zielonka, Chris Konstad, Peter Knowles, Linguang Zhang, Kishore Venkateshan, Alexander Richard, Michael Zollhoefer (Meta Reality Labs；投稿邮箱均为 @meta.com) |
| **发表** | arXiv 预印本（Journal: TOG 格式），v1 于 2026-12-10 提交；26 pages, 12 figures, 15 tables |
| **链接** | [原文](https://arxiv.org/abs/2612.41148) |
| **DOI** | 10.48550/arXiv.2612.41148（arXiv-issued DOI via DataCite，pending registration） |
| **代码** | 项目主页 https://vasuagrawal.com/p/ierica（代码未公开） |

**arXiv ID**: 2612.41148v1
**Categories**: cs.GR (主), cs.AI, cs.CV, cs.SD

---

## 核心贡献

> 首个把「LLM 写代码 + 确定性渲染引擎」式对话代理与 256k-Gaussian Codec Avatar 结合，并以 120 Hz 立体双眼流式送到独立 VR 头显的端到端全身体 Codec Agent 系统——关键在于让 12.5 Hz 音频、25/30 Hz 人脸/身体运动与 120 Hz 渲染三段速率跨模态严格同步。

1. **Live 120 Hz stereo VR pipeline**：从用户麦克风 + 头部/位置输入到光栅化像素与语音，全链路云端实时运行，30 Hz 运动 + 120 Hz 渲染，OpenXR + Quest 3 独立头显。
2. **Co-designed 多模态模型栈**：continuous-latent diffusion head 的 TTS（RTF 减半 0.23 vs 0.46 on H200）、single-step GAN 五帧块人脸合成（对齐 25 Hz → 30 Hz）、autoregressive flow-matching 身体模型（proxemics 感知）、1% 权重合成肖像增强的 256k-Gaussian avatar decoder。
3. **系统级评测**：组件基准 + 分阶段延迟拆解（总中位 1626.9 ms）+ 六条件 20 人 VR 用户研究（IRV 投票，完整系统获多数第一）。

---

## 技术方案

### 核心思想

整个系统被设计为一条**多速率同步流水线**：LLM 生成的语音以 80 ms 帧 / 12.5 Hz chunk 输出，面部表情码以 25 Hz 合成但以 5 帧（= 30 Hz）块输出，身体码以 25 Hz 采样、每块 15 帧由 DiT 一次前向生成，最终 avatar decoder 在渲染端以 120 Hz 输出 256k 个 3D Gaussian。每一级的「块粒度」都是被刻意选成与上下游速率整数对齐的（5 帧块 = 6 个 30 Hz 输出采样），从而避免重采样歧义。渲染侧再叠加一层 frontal-cone inverse kinematics（IK）修正，把 12 个 spine/neck/head DOF 实时指向用户头部，从而在不重跑身体模型的前提下获得低延迟的注视行为。

### 关键技术

| 技术 | 说明 |
|------|------|
| **TTS 架构** | CSM-1B 起点：1B Llama backbone 自回归预测 Mimi 语义码 + 30 Hz / 633M 参数 conditional diffusion head 生成声学 latent；velocity-prediction + DDPM 采样，训练 1000 diffusion timesteps，每目标帧采 4 组 (noise, timestep)，condition drop 概率 0.1 支持 CFG |
| **Self-training（拒绝采样）** | 不用 DPO，仅用「好样本」后训练：每条 transcript 采 10 个候选，按 UTMOS / WER / speaker similarity 选 top-10% 再微调 250k steps；一对多监督让模型隐式学习高质量输出分布 |
| **Full-duplex 工程化** | VAD(Silero) + ASR(Whisper) + LLM + turn-based TTS 级联；server 端 turn-taking；暴露 OpenAI Realtime API 兼容接口；无 LLM 回复时返回 silence 帧，用户打断时 in-flight 截断 + 清空未播缓冲 |
| **Face motion（single-step GAN）** | 条件 GAN；generator = windowed transformer，输入 Gaussian noise 序列 + 512 维连续 Mimi encoder 特征；先过 **acausal** 层（双向注意力塑造时序连贯的运动先验，radius 30 帧，无输入延迟因噪声由模型自行采样），再过 **causal** 层（lookahead 仅 1 帧，保证 streamable）；双 multi-scale discriminator，一个以驱动音频为条件，一个只判运动真实度 |
| **Block attention** | 5 帧一组的 block-causal：块内 token 双向注意、块间因果；单次前向产出整块 5 帧。输入侧延迟 = 5 帧 + 1 lookahead 帧的音频（240 ms） |
| **Body motion（autoregressive flow matching）** | DiT backbone；每步消费最近 5 帧历史、预测后续 15 帧 chunk；chunk 末 5 帧成为下一步 history → 无界时长；adaLN 注入语音/空间条件；teacher forcing 训练 + 历史窗口加轻微高斯噪声以缓解 train-test mismatch |
| **Body code 表示** | Momentum Human Rig (MHR) 参数，直接驱动渲染 avatar |
| **Proxemics 条件** | 训练时自监督：从 motion window 未来 lookahead pose 提取 floor-projected body heading（绿）+ head direction（蓝）作为目标；推理时换成指向用户的 live 目标。两者都在当前 floor-projected root frame 表示。对超出前向锥的用户，heading 变化被 clamp（默认 180°），目标增量推进，从而跨多 chunk 完成转身 |
| **Silence embedding** | 全零 CFG condition ≠ 静默倾听。用学到的 64 维 silence embedding 替换幅度低于阈值的帧的音频特征，使 agent 能表现「安静倾听」而不与无条件生成混淆 |
| **Avatar decoder** | 反卷积网络 + face/body 双分支，输出 256k 个 3D Gaussian primitive 铺在 body template 的 UV map 上；body 分支编码骨架姿态并与 appearance latent 拼接上采样，产生 per-Gaussian corrective（position/scale/rotation deltas + SH 系数）；face 分支解码 face code → position displacement，在 soft face mask 下 alpha-blend 进 face 区域；opacity 是唯一没有 corrective 的参数 |
| **Synthetic augmentation** | 用 2D portrait 生成模型 + imitator 模型渲染同 identity 的大语料表情视频（仅取逐帧 face code，头部旋转/平移固定为目标 identity 自身），以 **1% 采样权重**混入真实 dome capture；合成帧配固定骨架姿态 + 一个虚拟面部专用相机 |
| **渲染架构** | 多 Vulkan renderer 输出 RGBA framebuffer 后 alpha-blend 合成；environment renderer 用自定义二次核 + SH3 + 7M primitive；avatar 用标准 Gaussian Splatting + SH0 + 额外 Gaussian 模拟统一光照下的阴影 |
| **IK Pose Adjustment** | 渲染时逐帧 IK 修正 12 个 spine/neck/head DOF，使头部视线指向用户头部；仅在 agent 正前方 180° 锥内生效，锥外淡出；含 regularizer 与 joint-limit clamp 保证与流式姿态接近 |
| **Cloud streaming** | 服务端渲染立体双眼；OpenXR API layer 提供远端视点并截取提交图像；in-process Monado-derived runtime 管理 session frame loop；Vulkan–CUDA external-memory 互操作避免整帧 CPU 回读；AADT（axis-aligned distortion transmission）把更多编码采样预算分配给中央 FOV；MV-HEVC 双眼作为独立 view 编码为一个 stereo access unit，经 QUIC（mvfst）传输；Quest 3 侧解码 + AADT rectification + timewarp reprojection |
| **延迟拆解** | 总 1626.9 ms 中位：audio-to-audio 928.0 ms (57.0%)、motion synthesis 450.4 ms (27.7%)、downlink+playback 158.6 ms (9.7%)、uplink 51.1 ms (3.1%)、display→server 49.1 ms (3.0%) |

---

## 公式

```math
// --- TTS diffusion head ---
\mathbf{z}_{i}^{a}=\mathbf{z}_{i}^{a,\mathrm{sem}}+\mathbf{z}_{i}^{a,\mathrm{ac}}

\mathbf{c}_{i}=[\mathbf{h}_{i-1};\mathbf{z}_{i}^{a,\mathrm{sem}}]

\mathbf{z}_{i,t}^{a,\mathrm{ac}}=\alpha_{t}\mathbf{z}_{i}^{a,\mathrm{ac}}+\sigma_{t}\boldsymbol{\epsilon},
\qquad \boldsymbol{\epsilon}\sim\mathcal{N}(\mathbf{0},\mathbf{I})

\mathbf{v}_{i,t}^{*}=\alpha_{t}\boldsymbol{\epsilon}-\sigma_{t}\mathbf{z}_{i}^{a,\mathrm{ac}}

\hat{\mathbf{v}}_{i,t}=D_{\phi}(\mathbf{z}_{i,t}^{a,\mathrm{ac}},t,\mathbf{c}_{i}),
\qquad
\mathcal{L}_{\mathrm{diff}}=\mathbb{E}_{i,t,\boldsymbol{\epsilon}}\left[\left\lVert\hat{\mathbf{v}}_{i,t}-\mathbf{v}_{i,t}^{*}\right\rVert_{2}^{2}\right]

\mathcal{L}=\mathcal{L}_{\mathrm{diff}}+\lambda_{\mathrm{sem}}\mathcal{L}_{\mathrm{sem}}+\lambda_{\mathrm{eos}}\mathcal{L}_{\mathrm{eos}}

// 早期训练的 latent alignment loss（后被 phased out）
\mathcal{L}_{\mathrm{align}}=\left\lVert P(\mathbf{z}_{i}^{a})-\operatorname{sg}\left(\sum_{k}E_{k}[q_{i,k}]\right)\right\rVert_{2}^{2}
```

```math
// --- Body motion：conditional flow matching 采样 ---
\mathbf{x}=\boldsymbol{\epsilon}
+\int_0^1 v_t\!\left(
\boldsymbol{\epsilon}+(1-\sigma_{t-1})\mathbf{x}_t
\,|\,\mathbf{h},\mathbf{a},\mathbf{p}
\right)\mathrm{d}t
```

---

## 代码片段

```text
ALGORITHM 1  Full-Duplex Conversation API.
  Input:  user_audio_24k — asynchronous stream of user audio in chunks
  Output: one DyadicAudioFrame per boundary

  barge_in_active ← false
  spawn send worker:  drain received user audio to cascaded ASR-LLM-TTS service
  spawn drain worker: move ASR-LLM-TTS responses to caller output queue as chunks

  foreach chunk in user_audio_24k do
      append to user history; enqueue for send to send worker
      foreach VAD event do
          if event is speech_stopped then
              record end-of-utterance anchor        // start of round-trip measurement
          else if event is speech_started and not barge_in_active then
              await truncate ASR-LLM-TTS response
              if response in flight or unplayed audio then
                  barge_in_active ← true
                  zero out unplayed agent audio
              end if
          end if
      end foreach
      drain agent speech deltas                   // discarded while barge_in_active
      release barge_in_active on response completion or buffered-tail release
      foreach frame in emit_audio_frames() do
          read the agent window at the frame's sample offset
          zero-fill it wherever the agent buffer does not reach   // listening mode
          yield DyadicAudioFrame(agent, user, transcripts)
      end foreach
  end foreach
```

```text
// --- Pipeline 速率对齐（Figure 5 / Section 3.5.2）---
User Audio 48 kHz @100 Hz  ──┐
User Position @120 Hz     ──┤
                             ├─> Agent Server (RTX PRO 6000 Blackwell)
Audio Server (H200): VAD / ASR / LLM / TTS  ── QUIC ──>
Agent Audio 24 kHz @12.5 Hz
FaceCodes @25 Hz (5-frame block)  |  BodyCodes @25 Hz (15-frame chunk)
AgentStateMessage @30 Hz  ──> Display Client (RTX PRO 6000 Blackwell)
Face Code @120 Hz | Body Code @120 Hz | Gaussians @120 Hz | Framebuffer @120 Hz
                 ──> Cloud Streaming Server: MV-HEVC encode + AADT ──> Quest 3
```

---

## 实验结论

- **数据集**:
  - TTS：从 Llama 生成文本 + Project Gutenberg + Fisher transcripts 合成约 **100k 小时**音频；评测用每档 2000 条 LLM 生成 transcript（短 ≤25 词 / 中 ≤30 词 / 长 ≤100 词）。
  - Face motion：内部合成语料（文本转语音后由 video diffusion model 渲染 avatar，**8 小时 / 25 个音色**）；对比语料为 Chu et al. 2026 整理的 **64 clips / 25 identities**。
  - Body motion：Embody 3D 数据集的 AI-agent 子集（McLean et al. 2025）。
  - Avatar decoder：dome capture（多视角）+ 内部合成肖像；评测用 **25 条 held-out 真实对话序列**，每个受试者既不在 dome 也不在合成训练集内。
  - 用户研究：**20 名参与者**，六条件 VR 消融。

- **基线**:
  - TTS：CSM (Sesame)、Kyutai TTS、Voxtral TTS。
  - Face motion：ARTalk、DiffPoseTalk、Fallingwater、FaceGAN (Han et al. 2026)。
  - Avatar decoder：nRFGCA（RFGCA 的非可重光照卷积版）；消融 w/o synth、w/o latent。
  - 用户研究：Audio-only、2D panel、Head、Head+Body、H+B+P、H+B+P+IK。

- **结果**:
  - **TTS（Table 3）**：base model（仅用 Kyutai 合成数据微调）已超过 CSM/Kyutai 的 UTMOS（4.04–4.30 vs 3.72–3.89），但 WER 较差（4.53%）；self-training 后 WER 降至 1.14%、UTMOS 4.09；reference audio mining（Ours‡）WER 1.09%、UTMOS 4.30、SpSim 0.953，与用大量真实+合成数据训练的 Voxtral 相当。RTF 从 0.46 降到 **0.23**（H200）。
  - **Face motion（Table 5）**：Sync Score **0.906**（最高，FaceGAN 0.877 / Fallingwater 0.696 / DiffPoseTalk 0.577 / ARTalk 0.234）；LSE-C 4.297、Expr. Var 1.084。合成语料版模型 LSE-C 4.752 / LSE-D 6.880。
  - **Body motion（Table 6）**：A100 上 15 帧 chunk 优化推理 **25 ms**（eager 模式 40 ms）。proxemic lookahead 消融：0 帧 FID 1.077 / jerk 2.47；10 帧（默认）FID 0.975 / jerk 2.05；20 帧 FID 0.931 但 wrist jerk 回升到 2.39。所有生成变体的 jerk 均高于真实动捕。
  - **Avatar decoder（Table 7）**：LSE-C 6.15、LSE-D 8.15、corr 0.955、**Closure F1 0.771**（nRFGCA 0.697）。消融显示 synthetic augmentation 贡献了大部分 lip-sync 增益（w/o synth 各项指标一致下降）；appearance latent 主要管身体外观，对 lip-sync 指标影响很小。参数量：nRFGCA 与 w/o latent 为 **32M**，Ours 与 w/o synth 为 **40M**（差在 appearance latent 拼接层的额外输入通道 8M + appearance encoder 8M）。
  - **用户研究（Table 1 / Table 2）**：完整系统 H+B+P+IK 在 Co-Presence (4.30)、Face-to-Face Similarity (3.45)、Naturalness (2.90)、Excitement (3.20) 上均值最高，Comfort 第三（2.90）。IRV 投票：H+B+P+IK 独占第一（第一轮 11 票、终轮 20 票），H+B+P 第二（4→7）。Friedman 检验显著（p=0.013）；Nemenyi (CD=1.69) 显示两个 proxemics 条件（H+B+P mean rank 2.70、H+B+P+IK 2.15）显著优于 audio-only 与 face-motion 条件；H+B+P+IK vs 2D（2.15 vs 3.45）不显著。
  - **延迟（Table 8/9）**：端到端中位 **1626.9 ms**（p50），min 1397.9 / mean 1622.0 / p90 1724.7 / max 1841.4（31 轮 looped 输入）。硬件：面部与身体各 1× A100；VAD/ASR、LLM、TTS 各 1× H200；display client 1× RTX PRO 6000 Blackwell。

---

## 局限性

论文第 5 节「Limitations and Future Work」明确列出：

1. **延迟远高于人类对话轮间隙**：到 display-client audio callback 的中位延迟 **1.6 s**，是人类 turn gap（Stivers et al. 2009）的 **8 倍**，且这还没算头显播放。
2. **级联系统不支持真正的全双工**：ASR–LLM–TTS 是轮流对话，无法产生 backchannel、重叠说话或语音情感表达（笑声、唱歌）。虽然 Realtime 兼容接口允许日后换成学习型全双工模型（Chen and Yu 2025），当前实现受限。
3. **身体运动有标称偏移**（约 90 ms）且没有头显同步检查；每个 agent 需要一次 dome capture 和 **6 张 GPU**。
4. **自然度低于中点**：Naturalness 评分 2.90（7 分制中点 3.5 以下的量表口径），body motion jerk 高于真实动捕，被部分参与者评价为 "uncanny"。
5. **缺少 eye gaze**：agent 只能转头部和躯干；渲染时 IK 提供了低延迟跟踪，但把头锁向用户被反馈 "a bit too much"，comfort 反而低于 proxemics 版本。作者认为理想方案是把 IK 速度的头部与眼睛控制，与能回避/重新接合视线的生成式策略结合，再加上头发与布料动力学。
6. **评测不足**：TTS 用自动指标（含 voice mining）、人脸用独立模型、身体用内部消融、20 人用户研究（30 人上限、Audio-only 排第一顺序），对 2D 或 animated-3D 之间的差距统计效力不足。
7. **级联是「视觉盲」的、仅 speech-to-motion**：看不到手势、不能摇头代替说话、不能响应「举手」类指令、不能保留记忆与工具。作者呼吁做 user audio + video + 3D pose → speech + motion 的联合模型。
8. 作者提出以 **Embodied Turing Test** 作为进展度量：VR 用户能否把 Codec Agent 与驱动同一 Codec Avatar 的人区分开；同时强调在测试之外 agent 必须披露自己是 AI 并获得同意。

---

## 相关工作

- [[Moshi]]（Défossez et al. 2024）、[[CSM / Sesame Speech Model]] — 全双工语音与离散 codec TTS 基线
- [[Voxtral TTS]]（Liu et al. 2026）、[[DiTAR]]（Jia et al. 2025）、[[MELLE]]（Meng et al. 2025）、[[KALL-E]]（Xia et al. 2026）— 连续 latent TTS 骨干
- [[Kyutai TTS]]（Zeghidour et al. 2025）— 本论文 TTS 训练数据来源
- [[Fallingwater]]（Chu et al. 2026）、[[FaceGAN]]（Han et al. 2026）、[[ARTalk]]（Chu et al. 2025）、[[DiffPoseTalk]]（Sun et al. 2024）— 人脸运动基线
- [[PRIMAL]]（Zhang et al. 2025a）— 自回归 DiT 短时域动作生成，本论文 body model 直接借鉴其 formulation
- [[MHR / Momentum Human Rig]]（Ferguson et al. 2025）— body code 表示
- [[Codec Avatars]]（Lombardi et al. 2021）、[[RFGCA]]（Wang et al. 2025）— 全身 Gaussian avatar 解码器
- [[Embody 3D]]（McLean et al. 2025）— body motion 训练数据
- [[MoshiRAG]]、[[PersonaPlex]] — 全双工对话模型
- [[OpenXR]]、[[Monado]]、[[MV-HEVC]]、[[AADT]]、[[TeaCache/时间重投影]] — 流式交付栈
- [[SARAH]]（Ng et al. 2026）、[[MIBURI]]（Mughal et al. 2026）— 最接近的空间感知 / 2D 实时对话代理

---

## 实现建议

- **实现难度**: **高**。需要横跨语音（TTS + diffusion head 训练）、多模态生成（GAN 人脸、flow-matching 身体）、3D Gaussian 渲染、IK 求解、以及跨 GPU 的实时流式系统编排（6 GPU 级）。
- **预期性能**:
  - 语音：RTF ≈ 0.23（H200，50 DDPM steps，CUDA-graph denoising + 预分配 KV cache + 编译 backbone）。
  - 人脸：5 帧块一次前向 ≈ 每 200 ms 出一块；单步 GAN 无迭代采样。
  - 身体：15 帧 chunk 25 ms（A100，optimized inference）。
  - 端到端：中位 1.63 s，主要瓶颈在 ASR-LLM-TTS 往返（57%）。
- **适用场景**:
  - VR / MR 中的具身对话代理（陪伴、教学、远程专家）。
  - 需要「视空间可感知」（proxemics）与人机共处（co-presence）的社交型 AI。
  - **不适合**要求亚 500 ms 交互延迟的场景；也不适合需要 backchannel / 语音情感的场景。
- **落地建议**：若只需「agent 会看向用户」，用渲染时 frontal-cone IK 即可拿到绝大部分感知收益，成本远低于训练 proxemic-conditioned 身体模型（IK 版本在 IRV 中也拿到第一）。
