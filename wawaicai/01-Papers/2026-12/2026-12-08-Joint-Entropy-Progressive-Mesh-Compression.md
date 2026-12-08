---
type: paper
created: 2026-12-08
updated: 2026-12-08
tags: [paper, 网格压缩, 渐进式编码, 八叉树, 联合熵模型, Transformer]
status: processed
domain: geometry
agent: wawaicai
source: https://arxiv.org/abs/2612.09555
---

# Transformer-Based Joint Entropy Modeling for Progressive Lossless Triangle-Mesh Compression

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Transformer-Based Joint Entropy Modeling for Progressive Lossless Triangle-Mesh Compression |
| **作者** | -（PDF 未在前 14 页给出完整作者列表） |
| **发表** | arXiv:2612.09555v1 2026-12-06 |
| **链接** | [原文](https://arxiv.org/abs/2612.09555) |
| **DOI** | - |
| **代码** | -（论文未给出仓库链接） |

---

## 核心贡献

> 保留 Peng–Kuo 八叉树渐进编码器的**比特级一致性**，仅替换其手设计的伪概率模型：用两个 Transformer 预测器 + 联合熵模型，把渐进式无损网格压缩的码率从 22.89 bits/vertex 降到 **9.36 bits/vertex**（原八叉树编码器），比 Draco 省 43.9%、比 AOMedia PMC 省 28.9%。

1. **两个 Transformer 预测器**（几何 / 连接性），输入**只来自解码器可重建的顶点邻接图**，保证编码器/解码器概率表完全一致 → 无损、可比特级复现。
2. **联合熵模型**：一个 cell 的所有符号**一起编码**，而非独立编码。
   - 几何：255 种非空子节点组合的**类别分布**（非独立边缘分布的乘积）
   - 连接性：每个邻居的三类符号 {pivot, v1, v2} 的**自回归**模型
3. **量化算术编码表**：整数频率构造，总频率 ≤ 16383，码长与理想码长误差 < 0.01%。

---

## 技术方案

### 核心思想

Peng–Kuo 编码器是一个几何驱动的渐进八叉树编码器，其缺陷不在结构而在**概率模型**：符号用手动设计的伪概率编码，且同一 cell 内相关的符号被当作独立处理。

本文的关键洞察：
- 逐符号独立预测无法建模「非空子节点个数」「pivot 个数」这类**计数型依赖**（边缘分布乘积 ≠ 真实联合分布）；
- 联合建模相对最好的独立编码模式可再省 **18.0%**，而把独立模型用同样步数微调只能省 **< 1%** → 收益来自**建模方式**而非更多训练。

### 关键技术

| 技术 | 说明 |
|------|------|
| **Peng–Kuo 八叉树编码器** | 保留不变：细分结构与重建逐比特一致 |
| **优先级遍历** | cell 重要度 = 顶点数(valence) × 空间尺寸 × 到邻域平均距离的乘积 |
| **几何符号** | $T$（非空子节点数）、`Tuple`（哪 8 个非空） |
| **连接性符号** | $P$（pivot 邻居数）、`PivotTuple`、`NonPivot`（v1/v2 归属）、`Adjacent`（v1v2 是否相邻） |
| **面片重建** | 不直接传面，由最终邻接图 $G$ 按 Peng–Kuo 规则重建（伪 3-clique 需 side info） |
| **Transformer 骨干** | d_model=256, 8 heads, 6 layers, FFN=1024；几何 32 邻居、连接性 28 邻居；补齐槽位从 attention 屏蔽 |
| **上下文 token** | 几何 5 维（cell 中心、level、邻居数）；连接性 10 维（v1/v2 坐标、边长） |
| **邻居 token** | 几何 7 维 / 连接性 11 维（含三角形正则度、顶点 valence 上限 55） |
| **联合几何头** | MLP 2×512 修正项，零初始化 |
| **联合连接性头** | 因果 Transformer 2 层 / width 128 / 4 heads，零初始化输出层 |

---

## 公式

```math
# 联合几何：255 种非空子节点模式
z(p) = \sum_{k=1}^{8} \mathrm{bit}_k(p)\, \ell_k + g(h)[p], \quad p \in \{1,\dots,255\}
P(p) = \mathrm{softmax}_p z(p)
P(T) = \sum_p P(p)\, \mathbb{1}[\mathrm{popcount}(p) = T]
P(\mathrm{Tuple} \mid T) = P(p \mid \mathrm{popcount}(p) = T)

# 联合连接性：三路自回归
\mathrm{base}_i = \begin{bmatrix}
\log \sigma(a_i) \\
\log \sigma(-a_i) + \log \sigma(-b_i) \\
\log \sigma(-a_i) + \log \sigma(b_i)
\end{bmatrix}
P(s_i \mid s_{<i}) = \mathrm{softmax}\big(\mathrm{base}_i + c_i\big), \quad s_i \in \{\mathrm{pivot}, v_1, v_2\}

# 码长与损失
c(s) = -\log_2 p(s)
\mathcal{L}_{\mathrm{geom}} = -\sum_r \log_2 P_r(p_r)
\mathcal{L}_{\mathrm{split}} = -\sum_{r,i} \log_2 P_r(s_{r,i} \mid s_{r,<i})

# 整数算术编码频率表
f_s = 1 + \left\lfloor \frac{(16383 - n)\, q_s}{\sum_t q_t} \right\rfloor
```

**符号流表示**：每邻居先编码一个 pivot bit（概率 $P(s_i=\mathrm{pivot})$），非 pivot 再编码 v1/v2 bit（用对应条件概率）。这一分解**保持三路分布的精确码长**。

---

## 代码片段

```python
# 联合几何分布（255 模式）
class JointGeometryHead(nn.Module):
    def __init__(self, d=256):
        self.correction = nn.Sequential(
            nn.Linear(d, 512), nn.GELU(),
            nn.Linear(512, 512), nn.GELU(),
            nn.Linear(512, 255), nn.Zeroinit())   # 零初始化 => 从独立模型起步

    def forward(self, h, child_logits):          # child_logits: (B, 8)
        B = h.size(0)
        bits = torch.arange(1, 256).unsqueeze(0)  # (1,255)
        bitmat = ((bits >> torch.arange(8)) & 1).float()   # (255,8)
        z = bitmat @ child_logits + self.correction(h)
        P = torch.softmax(z, dim=-1)
        return P

# 三路符号的自回归修正（因果 Transformer）
class CausalJointHead(nn.Module):
    def __init__(self, d=256, width=128):
        self.tr = nn.TransformerEncoderLayer(width, 4, batch_first=True)
        self.out = nn.Linear(width, 3)
        nn.init.zeros_(self.out.weight); nn.init.zeros_(self.out.bias)

    def forward(self, h, s_prev):                 # s_prev: (B, N, 3) one-hot
        x = torch.cat([h.unsqueeze(1).expand(-1, s_prev.size(1), -1), s_prev], -1)
        c = self.out(self.tr(x))                 # (B, N, 3)
        base = torch.stack([torch.log(torch.sigmoid(a)),
                            torch.log(torch.sigmoid(-a)) + torch.log(torch.sigmoid(-b)),
                            torch.log(torch.sigmoid(-a)) + torch.log(torch.sigmoid(b))], -1)
        return torch.softmax(base + c, dim=-1)
```

---

## 实验结论

- **数据集**: ModelNet / 3D ShapeNets、Thingi10K 共 **10,000 个网格**（7,000 训练 / 2,000 验证 / 1,000 测试）
- **基线**: Peng–Kuo 八叉树编码器、Draco、AOMedia PMC
- **结果**（1,000 测试网格，12 bit 量化）:
  - **9.36 bits/vertex**（M3，不含 side info）vs 原八叉树编码器 **22.89** → **2.45× 压缩**
  - 含 side information：**9.98** vs Draco **17.26**、PMC **12.96**
  - 比 PMC 小于 82% 的测试网格；>20,000 顶点时两者持平
  - bit 深度 6→12（三者重建同一量化网格）：中位数比 PMC 少 **28.9%** bit、比 Draco 少 **43.9%**（Bjøntegaard delta rate）
  - **联合编码比最佳独立模式总码量再省 18.0%**；独立模型同步数微调仅省 <1%
- **训练**: PyTorch, 8× RTX A5000, bf16, batch 2048；Stage1 独立预测器 lr=1e-4 ≤80 epoch（几何选 epoch 14，连接性 epoch 57）；Stage2 联合头 2 epoch 微调
- **训练规模**: 每 epoch 约 154.7M 几何记录 / 36.5M 连接性记录，打包内存映射约 **65 GB**

---

## 局限性

- **GPU-bound 的逐节点推理**：论文明确说明适合**归档与渐进流式传输**，不适合实时场景
- 无正式渐近复杂度定理给出（隐含：节点推理次数 $O(V)$，固定上下文长度下每节点为常数）
- 训练数据需 65 GB 预处理记录，门槛较高
- 需 8 张 A5000 级别 GPU 复现
- 未给出开源代码

---

## 相关工作

- [[Peng-Kuo-渐进八叉树网格编码]] — 本文改进的基线
- [[2026-12-08-Adaptive-Octree-Contouring-AOC]] — 同样是八叉树网格表示方向
- [[Draco-网格压缩]]
- [[AOMedia-PMC-点云压缩]]
- [[2026-12-08-LE-Filter-点云去噪]]

---

## 实现建议

- **实现难度**: **高**。需要完整实现 Peng–Kuo 八叉树编码器/解码器（含面片由邻接图重建的规则、伪 3-clique side info）、两个 Transformer 预测器、联合头、以及整数算术编码器。
- **预期性能**: 编码/解码每节点为 Transformer 前向（常数上下文长度 32/28），总体 $O(V)$；但 GPU 批量推理是瓶颈，作者定位为归档/流式场景。
- **适用场景**:
  1. 数字资产**归档**（几何无损 + 渐进 LOD 交付）
  2. **渐进式流传输**（单一码流逐级细化）
  3. 与 Progressive Octree / Mesh 优化级联
  4. 高顶点数模型（>20K 顶点时与 PMC 持平，更小模型优势显著）
- **数值稳定性**: **刻意不用** class weighting / focal loss / label smoothing——这些会改变校准从而改变码长；这是本方法的关键工程细节，迁移时必须保留
- **开源参考**:
  - Draco: `draco_encoder` / `draco_decoder`（对比基线，MIT 许可）
  - AOMedia PMC: `point_cloud_compression`（对比基线）
  - Peng–Kuo octree codec: 论文引用原始实现
  - libigl 无直接对应；算术编码可用 `range-coder` / `constriction` 库
