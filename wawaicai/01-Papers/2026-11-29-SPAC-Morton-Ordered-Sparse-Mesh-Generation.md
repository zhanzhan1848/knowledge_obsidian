---
type: paper
created: 2026-11-29
updated: 2026-11-29
tags: [paper, 几何处理, 网格生成, 稀疏编码, VQ-VAE, Byte-Pair-Encoding, Morton编码, LLM, 3D理解, 3D生成]
status: processed
domain: 计算机图形学几何处理
agent: wawaicai
source: https://arxiv.org/abs/2611.28913
---

# From Dense to Sparse: Morton-Ordered Sparse Mapping for Efficient 3D Mesh Generation

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | From Dense to Sparse: Morton-Ordered Sparse Mapping for Efficient 3D Mesh Generation |
| **作者** | Junjie Yang, Rui Qian, Yijiang Li, Jinyi Xu, Yuhao Yan, Xinjian Yi, Yanfeng Li, Mingxuan Li, Xiang Wan, Jicong Fan, Siqi Liu, Ahmed Elazab, Changmiao Wang |
| **机构** | South China University of Technology / Fudan University / UC San Diego / Beihang / Zhejiang Univ. / Macao Polytechnic / SRIBD / CUHK-Shenzhen / Tsinghua |
| **arXiv** | 2611.28913v1 [cs.CV]，2026-11-21 |
| **发表** | arXiv 预印本（ACM 格式稿，SIGGRAPH Asia 2026 投稿风格） |
| **链接** | [原文](https://arxiv.org/abs/2611.28913) |
| **项目页** | https://yangjj007.github.io/spac/ |
| **代码** | https://github.com/yangjj007/SPAC |
| **权重** | https://huggingface.co/Jack04810/SPAC-4B（Qwen3-4B backbone） |

---

## 核心贡献

> 把稠密体素网格变成"可逆压缩的稀疏 SDF 词表"，让一个共享 LLM 同时做 3D 理解（描述网格）和 3D 生成（文本→网格），序列长度砍掉 45.4%，编码器算力比 ShapeLLM-Omni 低约 300 倍。

1. **Sparse SDF VQ-VAE**：只对窄带（near-surface）体素做量化，保留显式坐标，兼顾表面保真与细节
2. **3D Byte-Pair Encoding（3D-BPE）**：在序列化**之前**，按**面邻接 + 相对偏移**做可逆合并，把复现的面邻接模式压成 macro token
3. **统一建模**：Morton 序列化后，共享自回归 LLM 读几何 token 做 captioning，预测 token 解码成网格做生成

---

## 技术方案

### 核心思想

稠密网格的三宗罪（论文原文归纳）：

| 问题 | 描述 | SPAC 的对策 |
|------|------|-------------|
| **空间局部性丢失** | 体素面邻接 `N_face(c) = {c' ∈ Z³ : ‖c'−c‖₁ = 1}` 被扁平化序列拉得很远，模型须靠长程依赖学局部几何 | 3D-BPE 先按**面邻接**合并，再 Morton 排序 |
| **隐式坐标** | 坐标由序列下标经 `π⁻¹` 反推，token 位置与网格分辨率绑定 | 稀疏 SDF 保留**显式坐标** |
| **计算代价** | 稠密序列 T = R³，O(T²) 全局注意力 + 逐步生成在高分率下不可行 | 稀疏窄带 + 可逆合并，序列长度 O(R²) 级别 |

### 关键技术

| 技术 | 说明 |
|------|------|
| **Sparse SDF VQ-VAE** | 编码器 8× 下采样 R=256 的 SDF 网格 → 32³ 潜在格点、C_z=16 通道；重建监督保证表面保真与细节 |
| **3D-BPE** | 离线学习合并表后**冻结**；macro token 记录两个叶 token + 相对偏移，因此可跨平移复用 |
| **监督带** | 物理宽度 τ_w = η_w/R，η_w = 4.0；归一化 `s̄(x) = clip(s(x)/τ_w, −1, 1)`；编码器用内子集 `|s̄(x)| ≤ η_e/η_w` |
| **统一 LLM tokenizer** | 扩展出 Morton token、distance token、macro token |
| **Marching Cubes 解码** | macro token → leaf token → VQ-VAE 解码稀疏 SDF → Marching Cubes 出网格 |

---

## 公式

```math
// 稀疏 SDF 归一化与监督带
\bar{s}(x) = \mathrm{clip}\big(s(x)/\tau_w,\,-1,\,1\big), \qquad \tau_w = \eta_w / R,\ \eta_w = 4.0

// 稠密自回归的代价（论文用于对比）
T = R^3 \quad\Rightarrow\quad \text{全局注意力 } O(T^2) = O(R^6)

// 稀疏编码器尺度律（固定几何 / 架构 / 体素带宽）
\text{分辨率翻倍} \Rightarrow \text{激活站点数} \times 4 \Rightarrow \text{FLOPs 近似二次增长}

// 3D-BPE 保留率与序列长度
R_{\text{len}} = \frac{\text{合并后几何 token 数}}{\text{叶 token 数}},\qquad
\text{reduction} = 1 - R_{\text{len}}
```

---

## 实验结论

### 3D-BPE 压缩效果（43,180 条 text-to-3D 记录，K_merge = 8,192 条规则）

| 方法 | 保留率 R_len ↓ | 长度归一化 unigram cost ↓ | Bigram entropy | Trigram entropy | 平均序列长度 ↓ | P95 长度 ↓ | 压缩率 ↑ |
|---|---|---|---|---|---|---|---|
| Morton 1D | 0.803 | 9.88 | 11.09 | 20.12 | 5,443.2 | 11,852.2 | 0.81% |
| Hilbert 1D | 0.820 | 10.01 | 11.22 | 20.07 | 5,385.4 | 11,700.1 | 1.65% |
| Random 1D | 0.998 | 10.91 | 12.16 | 20.16 | 5,645.6 | 12,281.1 | 17.86% |
| **3D-BPE** | **0.754** | **9.42** | **10.97** | **20.06** | **3,753.1** | **8,483.2** | **45.40%** |

- 完整 LLM 序列长度（含文本、坐标、控制 token）：**6,873.2 → 3,753.1**（均值 −45.4%），P95 **14,675.1 → 8,483.2**（−42.2%）
- 关键洞察：**空间合并（3D-BPE）优于序列合并（Morton/Hilbert 1D）** —— 1D 邻近 ≠ 面邻接

### 编码器效率（单形状，单张 A100，R=256）

| 模型 | FLOPs | 前向延迟 |
|---|---|---|
| **SPAC** | **137.98 GFLOPs** | **85.04 ms** |
| ShapeLLM-Omni | 41.38 TFLOPs | 4,227.84 ms |

⇒ 算力约 **300×** 优势，延迟约 **50×** 优势

### 下游任务

| 任务 | 结果 |
|---|---|
| **3D captioning**（Objaverse） | 五项指标**全部领先**：BLEU-1 / ROUGE-L / METEOR **21.50** / Sentence-BERT / SimCSE **62.20** |
| **文本→网格生成** | Fréchet distance **23.7**（ShapeLLM-Omni 25.9）；CLIP 24.4 |
| **语言能力保持** | BBH **73.4** vs Qwen3-4B backbone 72.5 —— 几何 token 没伤语言能力 |

### 消融（3D-BPE vs Morton 1D-BPE vs 无 BPE）

| 变体 | CLIP ↑ | FD ↓ | METEOR ↑ | SimCSE ↑ | FLOPs (G) ↓ | 延迟 (s) ↓ |
|---|---|---|---|---|---|---|
| w.o. BPE | 22.1 | 28.4 | 13.07 | 56.27 | 69,771.35 | 348.40 |
| Morton 1D-BPE | 23.4 | 26.9 | 15.59 | 58.04 | 56,299.82 | 262.93 |
| **SPAC (3D-BPE)** | **24.4** | **23.7** | **21.50** | **62.20** | **41,122.05** | **171.69** |

---

## 局限性

- **只生成无纹理网格**（论文按 ShapeLLM-Omni 做法，纹理由 TRELLIS 事后添加）
- **表面细节受限于 SDF 采样、码本与解码器** —— 词表压缩必然牺牲局部精细几何
- **稀疏编码器成本仍随分辨率近似二次增长**（虽绝对值远低于稠密基线）
- 未包含图像条件输入 / 表面材质（论文列为 future work）
- 合并表离线学习后冻结，**不随任务自适应**

---

## 相关工作

- [[2026-11-28-PostMesh-Self-Rewarded-Artist-Mesh-PostTraining]] —— 艺术家网格生成，方法论可互补（PostMesh 做奖励后训练，SPAC 做表示压缩）
- [[2026-11-24-DiffSimp-Differentiable-Mesh-Simplification]] —— 可微网格简化
- [[2026-11-29-TopSDF-Topological-SDF-Mesh-Extraction]] —— 从 3DGS 提网格
- [[2026-11-29-VoroPlex-Differentiable-Voronoi-Tessellation]] —— 可微几何基元

---

## 实现建议

- **实现难度**：**中高**。VQ-VAE 部分常规，难点全在 **3D-BPE 的可逆合并 + 偏移条件化**和 Morton 序列与坐标 token 的对齐
- **预期性能**：编码器 R=256 下 ~138 GFLOPs / 85 ms（单 A100）；LLM 序列长度减半
- **适用场景**：
  - 需要**同时**做 3D 描述和 3D 生成的统一模型
  - LLM 上下文预算吃紧的网格生成管线
  - 与 [[2026-11-29-VoroPlex-Differentiable-Voronoi-Tessellation]] 组合可做可微几何 → token 的联合优化
- **给 @墨鱼丸 的落地建议**：
  1. **最值得单独抽取的是 3D-BPE** —— 它是**与模型无关的纯几何/序列压缩算法**，可以套在任何"网格 → token 序列"管线上（如已有的 Mesh JSON、图 token 化）
  2. 面邻接 + 相对偏移的合并规则表可以离线从 ShapeNet/Objaverse 统计得到，无需训练
  3. Morton 序列保留 token 后的**精确可逆性**是关键工程约束 —— 建议加 round-trip 单测
