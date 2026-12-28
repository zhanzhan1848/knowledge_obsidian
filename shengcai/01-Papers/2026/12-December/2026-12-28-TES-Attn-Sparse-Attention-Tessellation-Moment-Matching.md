---
type: paper
created: 2026-12-28
updated: 2026-12-28
tags: [paper, 渲染, 扩散模型, 稀疏注意力, 视频生成, 2026]
status: processed
domain: rendering
agent: shengcai
source: https://arxiv.org/abs/2612.39026
---

# TES-Attn: Sparse Attention via Spatial Tessellation and Moment Matching

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | TES-Attn: Sparse Attention via Spatial Tessellation and Moment Matching |
| **作者** | Hanxiao Sun¹², Mingxin Yang², Zebin He¹², Xintong Han², Chunchao Guo²†, Wenhan Luo¹† ¹The Hong Kong University of Science and Technology；²Tencent Hunyuan（†通讯作者；部分工作在腾讯混元实习期间完成） |
| **发表** | arXiv 预印本，v1 于 2026-12-23 提交；18 pages（含 supplementary） |
| **链接** | [原文](https://arxiv.org/abs/2612.39026) |
| **DOI** | 10.48550/arXiv.2612.39026（arXiv-issued DOI via DataCite，pending registration） |
| **代码** | 未公开 |

**arXiv ID**: 2612.39026v1
**Categories**: cs.CV (主), cs.GR

> 注：该论文无 arXiv HTML 版本（`/html/2612.39026v1` 返回空壳页面），内容自 PDF 全文提取。

---

## 核心贡献

> 用「空间镶嵌（spatial tessellation）」把 KV 选择拆成廉价的全局候选检索 + 精确的 token 精修，并用「联合 K-V 矩匹配」为每个 KV cell 构造两个配对节点来恢复未选中 token 的 query-dependent value 响应——在 3D/视频 DiT 上同时优于既有稀疏注意力方法的保真度与速度。

1. **Spatial token tessellation for KV selection**：用 Hilbert 遍历把 token 划成 query group 与更小的 KV cell，使共享一次全局搜索成为可能，同时保留逐 token 选择的精度（coarse-to-fine）。
2. **Joint K-V moment matching**：为每个 cell 推导两个等权配对 KV 节点，匹配 cell 的一阶 K-V 协方差方向二阶矩，恢复超越 cell 均值的**非线性、query-dependent** value 响应。
3. **跨 3D 与视频生成的评估**：在 TRELLIS.2、Wan2.1-1.3B、MiniMax-H3 上验证速度-保真度双赢，并证明与 block caching、8-GPU 并行完全可组合。

---

## 技术方案

### 核心思想

DiT 的长 token 序列让 dense attention 成为推理瓶颈。既有 training-free 稀疏方法陷入两难：block 级选择（Sol-Attn、PISA）选择成本低但粒度粗，一个 block 内高相关与弱相关的 key 混在一起；token 级选择（MC-Sparse）精度高但每次刷新选择都要算全部 query-key 对。同时，对被丢弃 token 的**尾部近似**普遍粗糙：mean KV 补偿丢掉了「query 偏好不同 key → 返回不同 value」的对应关系；PISA 的 global first-order correction 虽引入 query 依赖，但所有 block 共享同一个 K-V 统计量，无法捕捉 cell 间差异。

TES-Attn 的赌注是：**紧凑的空间结构可以同时承担「发现」和「表示」重要交互两件事**。Cell 摘要（mean key + token count）组织搜索；逐 query 的 key 比较解析出真正相关的 key；配对矩节点保住剩余 token 随 query 变化的 value 响应。

### 关键技术

| 技术 | 说明 |
|------|------|
| **Spatial token tessellation** | 从 3D rotary position embedding 使用的空间坐标 (x,y,z) 或时空坐标 (t,h,w) 计算 **Hilbert index**，该遍历保持空间局部性，能在稀疏不均匀的 3D 输入上形成**固定大小**的 group；序列顺序被划分为 query group $G_g$ 与更小的 KV cell $C_c$；group 内 query 共享同一份选中 KV 索引集合 |
| **Candidate retrieval（粗）** | 每个 cell 用 mean key $\bar{k}_c$ 与 token 数 $n_c$ 表征；每个 query **独立**打分并组内归一化，得到 cell 的估计 attention mass $M_{gc}$；$M_{gc}$ 均分到 cell 内 token 上排序，保留 $B' \ge B$ 个候选（$B=\mathrm{round}(\rho N)$，$\rho$ 为精确 token 密度） |
| **Token refinement（细）** | 在候选集内用**每个 key 自己的** $k_j$ 与组内各 query 比较，得 $m_{gj}$，取 top-B 得 $S_g$；复用检索阶段已算出的 log-normalizer $\hat{\ell}_i$，避免全量 query-key 计算 |
| **Low-resolution attention prior** | TRELLIS.2 提供 dense shape-512 阶段最后一步的正向 conditioning 的 Q/K 特征，得到低分辨率 attention 概率 $A_{uv}$；高分辨率 token $j$ 的父节点 $p(j)$ 的 attention 质量均分给其 $d_v$ 个高分辨率子节点；该 prior 每层算一次并跨 CFG 两个分支复用。TRELLIS.2 用 $\lambda=0.5$、$B'=\min(N,3B)$；Wan 与 MiniMax-H3 用 $\lambda=0$ |
| **Joint K-V moment matching** | 每个 cell 用**两个等权** KV 节点表示，位置对称于均值故同时保持两个均值；偏移量沿「key 方差最大方向」$u_c$ 选取，该方向由 power iteration 估计（不显式构造协方差矩阵） |
| **Paired node 的响应形式** | 两节点上的 cell 响应化为 $\bar{v}_c + v^\Delta_c \tanh(q^\top k^\Delta_c)$——在 query 偏好两个方向间**非线性插值**，而 linear 响应只能给出对称线性外推 |
| **Multiplicity as logit bias** | 每个配对节点代表 $r_{gc}/2$ 个未选中 token，该重数以 logit bias $\log(r_{gc}/2)$ 进入 joint attention，随后与精确 token **共享同一个 online softmax**（FlashAttention 风格） |
| **节点共享策略** | 配对节点按 **full cell** 拟合一次并在所有 query group 间共享，只有剩余计数 $r_{gc}$ 随 $S_g$ 变化；这保持矩计算对 token 数线性。附录 C 证明：为每个 group 单独拟合「仅未选中 token」的节点对会让 speedup 从 1.25× 掉到 0.54×，而 attention RMSE 只差 0.163 个百分点 |
| **Temporal reuse** | 相邻去噪步的 attention pattern 相似，因此在**周期性刷新**之间复用 $S_g$（及每个 cell 的 $r_{gc}$），但**每次 attention 调用都用当前特征重新计算 attention 权重与配对节点** |
| **Block caching 组合** | transformer block / block stack 记为 $F_t$；重算步 $s$ 用 TES-Attn 计算 $F_s$ 并缓存残差 $R_s = F_s(X_s) - X_s$；复用步直接返回 $X_t + R_s$（保留当前输入以让原生 sampler 每步仍更新状态） |
| **Power iteration 策略** | TRELLIS.2 上逐 layer / head / CFG branch 单独估计 $u_c$：第 1 个去噪步用固定向量做 3 次迭代（捕获最大投影 key 方差的 92.5%），后续步从上一步的 $u_c$ 出发做 1 次迭代（达 94.7%） |
| **Prefix key 处理** | MiniMax-H3 只选 video keys，text/audio prefix key 永远精确保留；每个 video query 的 joint softmax 包含全部精确 prefix；近似尾部只用 video KV。Sol / PISA 则被强制把 20–21 个宽度 64 的 prefix block 放入精确集合，边界 block 还会额外带来 5–60 个 video token |
| **并行执行** | 8-GPU 并行下两个 video 模型的输出与其单 GPU cached 版本 **bit-identical** |

---

## 公式

```math
// Dense attention（基线）
\mathbf{O} = \mathrm{softmax}(\mathbf{Q}\mathbf{K}^{\top})\mathbf{V},
\qquad
o_i = \frac{\sum_j e^{s_{ij}} v_j}{\sum_j e^{s_{ij}}},
\qquad s_{ij} = q_i^\top k_j

// --- Joint attention：精确项 + 近似项共享同一 softmax ---
\hat{o}_i =
\underbrace{\sum_{j\in S_g} e^{s_{ij}} v_j}_{\text{Exact}}
+
\underbrace{\sum_c \hat{N}_{ic}}_{\text{Approx}}
\Big/
\left(
\underbrace{\sum_{j\in S_g} e^{s_{ij}}}_{\text{Exact}}
+
\underbrace{\sum_c \hat{D}_{ic}}_{\text{Approx}}
\right)
```

```math
// --- Candidate retrieval ---
M_{gc} = \sum_{i\in G_g} \mathrm{softmax}_c\!\left(q_i^\top \bar{k}_c + \log n_c\right)

// --- Token refinement ---
m_{gj} = \sum_{i\in G_g} \exp\!\left(s_{ij} - \hat{\ell}_i\right),
\qquad
S_g = \mathrm{Top}_B\{m_{gj} : j \text{ is a candidate}\}
\quad\text{with}\quad
\hat{\ell}_i = \log \sum_c n_c e^{q_i^\top \bar{k}_c}
```

```math
// --- Cell 的精确响应 ---
f_c(q) = \frac{E_c[e^{q^\top k} v]}{E_c[e^{q^\top k}]} = \frac{N_c(q)}{D_c(q)}

// 一阶展开（q -> 0），均值中心化 delta_k = k_j - \bar{k}_c, delta_v = v_j - \bar{v}_c
f_c(q) = \bar{v}_c + \Sigma^{vk}_c q + O(\lVert q\rVert^2),
\qquad
\Sigma^{vk}_c = E_c[\delta v\, \delta k^\top]

// --- 配对 KV 节点 ---
k^{\pm}_c = \bar{k}_c \pm k^\Delta_c,
\qquad
v^{\pm}_c = \bar{v}_c \pm v^\Delta_c

// --- 方向估计（power iteration，不构造协方差矩阵）---
u_c \leftarrow
\frac{E_c[\delta k\,(\delta k^\top u_c)]}
     {\lVert E_c[\delta k\,(\delta k^\top u_c)]\rVert_2}

// --- 投影权重（符号权重，区分均值两侧）---
\sigma^2_c = E_c[(u_c^\top \delta k)^2],
\qquad
w^{\mathrm{proj}}_j = \frac{u_c^\top \delta k_j}{\sigma_c}

// --- 共享权重的 key/value 偏移 ---
k^\Delta_c = E_c[\delta k\, w^{\mathrm{proj}}],
\qquad
v^\Delta_c = E_c[\delta v\, w^{\mathrm{proj}}]
```

```math
// --- 矩匹配恒等式 ---
(u_c^\top k^\Delta_c)^2 = \sigma^2_c
\qquad
v^\Delta_c (k^\Delta_c)^\top u_c = \Sigma^{vk}_c u_c

// --- 配对节点上的 cell 响应（关键：非线性 tanh）---
\hat{f}_c(q) =
\frac{e^{q^\top k^+_c} v^+_c + e^{q^\top k^-_c} v^-_c}
     {e^{q^\top k^+_c} + e^{q^\top k^-_c}}
= \bar{v}_c + v^\Delta_c \tanh(q^\top k^\Delta_c)

// --- 剩余 token 计数与近似贡献 ---
r_{gc} = n_c - |S_g \cap C_c|

\hat{D}_{ic} = \frac{r_{gc}}{2}\sum_{\nu\in\{+,-\}} e^{q_i^\top k^\nu_c},
\qquad
\hat{N}_{ic} = \frac{r_{gc}}{2}\sum_{\nu\in\{+,-\}} e^{q_i^\top k^\nu_c} v^\nu_c

// 满足 \hat{N}_{ic} = \hat{D}_{ic}\,\hat{f}_c(q_i)
```

```math
// --- 附录 A：低分辨率 attention prior ---
h_{gj} = (1-\lambda)\,\frac{M_{g,c(j)}}{n_{c(j)}} + \lambda P_{gj}
\qquad
P_{gj} = \frac{1}{d_{p(j)}} \sum_{i\in G_g} A_{p(i),p(j)},
\qquad
d_v = \big|\{j : p(j)=v\}\big|

// --- 附录 C：尾部近似误差分解 ---
r E_\pm[\phi] - r E_T[\phi] =
r\left(E_\pm[\phi] - E_C[\phi]\right)
+ \frac{rs}{n}\left(E_R[\phi] - E_T[\phi]\right)

// --- 附录 C：输出误差传播 ---
\hat{o}_i - o_i = \frac{\Delta N_i - o_i \Delta D_i}{D_i} + \frac{\Delta D_i}{D_i}
```

---

## 代码片段

```text
# --- 论文未提供可执行代码；以下为方法核心步骤的等价伪代码（依据 §3 与附录 A 重建）---

# 1) Spatial token tessellation
hilbert_idx = hilbert_index(coords)        # coords: (x,y,z) for 3D, (t,h,w) for video
order       = argsort(hilbert_idx)
query_groups = split(order, group_size)    # G_g : fixed-size groups
kv_cells     = split(order, cell_size)     # C_c : smaller cells

# 2) Candidate retrieval (coarse)
kbar = cell_mean(K)                        # per-cell mean key
ncnt = cell_count(C)                       # per-cell token count
Mgc  = sum_over_group( softmax_c( q_i · kbar_c + log ncnt_c ) )
score_candidate(j) = M[g, cell(j)] / ncnt[cell(j)]   (+ λ * low_res_prior[j])

# 3) Token refinement (fine)
ell_i   = log sum_c ncnt_c * exp(q_i · kbar_c)        # reused log-normalizer
m_gj    = sum_{i in G_g} exp(q_i · k_j - ell_i)
S_g     = topB(m_gj over candidates)                   # B = round(rho * N)

# 4) Joint K-V moment matching (per cell, per layer/head/CFG branch)
sigma2_c = E_c[(u_c · dk)^2]
w_j     = (u_c · dk_j) / sqrt(sigma2_c)                # signed projection weights
kdel_c  = E_c[ dk * w_j ]                             # shared weights -> coupled offsets
vdel_c  = E_c[ dv * w_j ]

# power iteration for u_c:
#   step 1        : u <- normalize(E_c[dk (dk^T u)]), 3 iterations from fixed vector
#   later steps   : u <- normalize(E_c[dk (dk^T u)]), 1 iteration from previous step's u

# 5) Joint attention (single shared online softmax)
rgc     = ncnt_c - |S_g ∩ C_c|                        # unselected tokens per cell
logit   = q_i · k_j          for j in S_g              # exact
logit   = q_i · k_c^{±} + log(rgc/2)  for each cell c  # paired nodes, multiplicity as bias
value   = v_j                for j in S_g
value   = v_c^{±}           for each cell c
output  = online_softmax(logit) @ value
```

---

## 实验结论

- **数据集 / 模型**:
  - 3D：**TRELLIS.2**（shape resolution 1024，12 steps / 21 model calls，CFG 7.5，dense shape-512 上游共享；1×H20）；评测 **50 张收集的图像**（几何细节丰富）。
  - 视频：**Wan2.1-1.3B**（480×832, 81 frames，UniPC，CFG 5，50 steps / 100 model calls，1×H20）；**MiniMax-H3**（768×1344, 345 frames，联合生成 audio 与 24fps video，50 次 joint-model call，**7×H20**，含通信开销）。
  - 视频 prompt：随机采样 **50 条 prompt**，由 VBench team 增强。

- **基线**: Sol-Attn（Sol）、PISA、MC-Sparse（并发工作）。

- **结果**:
  - **3D（Table 1，TRELLIS.2）**：Ours (10% 精确 KV 密度) 用时 18.182 s、**1.423×**，且四项几何指标全部最优：CD **1.050**、HD95 2.091、F1 99.04%、IoU **82.15%**。对比：MC-Sparse 19.383 s / 1.335× / CD 1.209 / IoU 79.70%；PISA 1.292× / CD 1.517；Sol 1.407× / CD 1.688。Ours (15%) 进一步把 CD 降到 **0.861**、HD95 1.729、IoU **85.28%**、F1 99.32%，用时 19.364 s 与 MC-Sparse 持平。
  - **视频（Table 2）**：Wan2.1 上 Ours 161.986 s / **1.446×** / PSNR **32.101** / SSIM 0.9517 / LPIPS **0.0302**（MC-Sparse 1.410× / 30.140 / 0.9323 / 0.0439）。MiniMax-H3 上 Ours 662.035 s / **1.614×** / PSNR **26.398** / SSIM 0.8941 / LPIPS **0.0570**（MC-Sparse 1.573× / 25.746 / 0.8803 / 0.0671）。相对 MC-Sparse，PSNR 分别提升 **1.961 dB** 与 **0.652 dB**，denoising 时间减少 2.49% 与 2.55%。
  - **镶嵌消融（Table 3）**：随机分组使 CD 从 0.859 恶化到 **4.584**（IoU 88.06% → 45.11%）；contiguous（PISA/Sol 式）CD 1.147；PDDP（MC-Sparse 式）CD 1.954。Morton 接近 Hilbert（CD 0.886），但会跨越层级 cell 边界。去掉 candidate retrieval：speedup 1.217×，CD 0.873（更快但几何略差）。去掉 token refinement：CD 恶化到 **1.413**、IoU 掉到 79.14%。
  - **矩匹配消融（Table 4）**：joint K-V 把 attention RMSE 从 mean tail 的 0.04857 降到 **0.03606**（−25.8%），CD 从 0.975 降到 0.859（−11.9%），代价是 4.6% 额外 denoising 时间。仅 key moments（不含 value 变化）：CD 1.041。完全无 tail：CD 1.688、RMSE 0.09426。把 tanh 线性化：CD 1.348、RMSE 0.08304 —— 说明**非线性** tail 响应是必要的。
  - **效率分析（Figure 5）**：候选数从 B 扩到 3B，平均 attention error 从 0.0620 降到 **0.0347**；再扩到 6B 只降到 0.0310 而 speedup 从 1.44× 掉到 1.35× → 默认取 3B。少步数推理（4/8/12 steps，10% KV 密度）：TES-Attn 在三个步数下 CD 都更低；4 步时比 MC-Sparse 快 **1.23×**，平均 CD 低 23.6%，相对 dense 达到 1.45×。
  - **组合加速（Table 5，相对单 GPU dense）**：TRELLIS.2：dense 70.02 s → +TES-Attn 47.94 s (1.46×) → +BC 21.17 s (**3.31×**) → +8-GPU 4.98 s (**14.05×**)。Wan2.1：234.86 → 161.45 (1.45×) → 95.78 (2.45×) → 13.18 s (**17.82×**)。MiniMax-H3：367.17 → 320.36 (1.15×) → 164.06 (2.24×) → 23.85 s (**15.39×**)。
  - **附录数据点**：TRELLIS.2 固定激活下，3B 候选覆盖 dense group-level top-B 集合的 **95.46%** attention mass；精修后 B 个选中 key 携带 dense 总 attention mass 的 **82.08%**。crown 案例（B=1992/13278）：3B=5976 候选覆盖 95.25% mass，直接取 top-B coarse 只覆盖 81.87%，精修后升到 87.63%。方向响应（Fig. S2）：dense 与 paired node 在 α=0 处斜率相同（139.07），在 ασ_c=±1.5 处 dense 变化 −18.15/+22.36，paired node 给 −18.29/+18.29，linear 给 −30.31/+30.31。超参（Table S1）：43 cells / 128 queries 组最优；23 cells 时 RMSE 降到 2.358% 但 attention 时间 2.25×。
  - **精确 KV 预算**：TRELLIS.2 高分辨率序列 8,708–37,148 occupied tokens → 10% 密度下 871–3,715 精确 key / 组，15% 下 1,306–5,572。视频侧 TES-Attn 用 **20%** 精确 video-KV 预算即超过 MC-Sparse 的 25%（Wan 保留 6,552/32,760 video keys，MC-Sparse 的 25% 取整为 8,192；MiniMax-H3 有 102,816 video tokens，选 20,563 个 + 全部 1,261–1,285 个 text/audio prefix key）。

---

## 局限性

论文第 5 节「Limitations and future work」明确列出：

1. **长去噪 schedule 下相对优势收窄**：使用 dense anchor 的方法（如 MC-Sparse）可以把选择开销摊到很多步上，因而限制 TES-Attn 的相对速度优势。短 schedule（4–8 步）时 TES-Attn 优势反而更明显。
2. **未来方向**：探索 fine-tuning 以支持更高稀疏度（sparsity），以及 distillation 以减少去噪步数；两者结合可同时降低单步 attention 成本与总模型评估次数。

补充的论文自身工程约束（非独立「Limitations」节，但在 Supplementary 中明示）：
- 需要模型的**位置编码坐标**（3D RoPE 的 (x,y,z) / 视频的 (t,h,w)）来构造 Hilbert 顺序；对不具备空间坐标的纯序列模型不适用。
- 每个 layer / head / CFG branch 需单独估计 $u_c$（power iteration），带来额外 attention 时间开销（Table S1：node fit 0.90–1.35 ms）。
- 仍需保留全部 text/audio prefix key 的精确注意力。

---

## 相关工作

- [[MC-Sparse]]（Chen et al. 2026, arXiv:2610.06801）— 并发工作，token 级 KV 选择 + dense-sparse 残差缓存；本文最强基线
- [[Sol-Attn]]（Li et al. 2026, arXiv:2607.24027）— pooled score 的 block 选择
- [[PISA]]（Li et al. 2026, arXiv:2602.01077）— covariance-aware block score + global first-order correction
- [[SVG-EAR]]（Zhou et al. 2026, arXiv:2603.08982）— centroid-based compensation + error-aware routing
- [[FlashAttention]]（Dao et al. 2022）— online softmax，joint attention 的实现基础
- [[TEA-Cache]]（Liu et al. 2024）、[[EasyCache]]（Zhou et al. 2025）、[[TaylorSeer]]（Liu et al. 2025）、[[FORA]]（Selvaraju et al. 2024）、[[DiTFastAttn]]、[[AdaSpa]] — 时间复用/缓存
- [[TRELLIS.2]]（Xiang et al. 2026）— 3D 生成 backbone，提供 shape-512 低分辨率 attention prior
- [[Wan2.1]]（Team Wan et al. 2025）、[[MiniMax-H3]] — 视频生成 backbone
- [[VBench]]（Huang et al. 2024）— prompt 增强
- [[SANA]] / [[SANA-Video]] / [[LinFusion]] / [[SLA]] — linear attention 系
- [[XAttention]]、[[SpargeAttention]]、[[Sparse VideoGen2]]、[[Sliding Tile Attention]]、[[VMoBA]] — 其他稀疏注意力
- [[Unscented Transform / sigma-point 方法]]（Julier & Uhlmann 2004）— 矩匹配思想来源
- [[MuSe]]（Mitchell & Kersting 2025）— 语义 cluster 摘要 + 精确检索
- [[Dynamic sparsity in large-scale video DiT training]]（Tan et al. 2026）— 「邻近 query 关注重叠区域」的实证依据
- [[ROAR-3D]]（Sun et al. 2026）— 同作者 3D 视角路由工作

---

## 实现建议

- **实现难度**: **高**（训练-free 但工程量大）。需要：Hilbert index 计算、cell/group 数据结构、per-layer/per-head/per-CFG-branch 的 power iteration、FlashAttention 式 joint online softmax（精确 token + 带 logit bias 的配对节点共存）、以及周期性 selection refresh 调度。
- **预期性能**:
  - 3D (TRELLIS.2)：10% 密度下 1.423× 且几何指标全面优于 MC-Sparse；15% 密度 CD 0.861 / IoU 85.28%。
  - 视频：1.446× (Wan2.1) / 1.614× (MiniMax-H3)，PSNR 分别 +1.96 dB / +0.65 dB 相对 MC-Sparse。
  - 叠加 block caching：单 GPU 2.24×–3.31×；8-GPU：14.05×–17.82×。
  - 选择开销可控：3B 候选覆盖 95%+ dense attention mass；attention RMSE 4.24%（近似精确 $u_c$ 的 4.23%）。
- **适用场景**:
  - 长序列 DiT 的推理加速（3D 资产生成、视频生成），尤其**没有训练预算**的场景。
  - 显存吃紧但保真度要求高的生产管线：20% 精确 video-KV 预算即超越 25% 预算的 MC-Sparse。
  - **不适合**：去噪步数很少（≤4 步）时相对 dense 的收益虽仍有 1.45×，但绝对节省有限；也不适合无空间坐标的纯文本/纯序列模型。
- **落地建议**：
  - 优先复用既有 FlashAttention / online-softmax kernel，只需在其中增加「带 logit bias 的配对节点」一路。
  - `u_c` 的 power iteration 可只在去噪首步做满 3 次、后续步做 1 次 warm-start（94.7% 方差捕获，attention 时间仅 0.90 ms）。
  - 节点务必按 **full cell 共享**（而非 per-group 重拟合），否则 speedup 会从 1.25× 崩到 0.54×。
  - 若模型提供低分辨率 attention（如 TRELLIS.2），启用 $\lambda=0.5$ 的 prior 可进一步提升候选质量。
