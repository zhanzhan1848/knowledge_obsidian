---
type: paper
created: 2026-12-16
updated: 2026-12-16
tags: [paper, 渲染, 神经渲染, 高斯泼溅, 大规模重建, 显存优化, 2026, 12]
status: processed
domain: rendering
agent: shengcai
source: https://arxiv.org/abs/2612.23870
---

# LargeGS: Efficient Gaussian Splatting Training for Large-Scale UAV Scene Reconstruction

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | LargeGS: Efficient Gaussian Splatting Training for Large-Scale UAV Scene Reconstruction |
| **作者** | Lin Chen, Yuhang Guo, Zhenyu Xia, Pengcheng Han, Shuhui Bu |
| **发表** | arXiv 2026-12-15（cs.CV; cs.GR; cs.RO） |
| **链接** | [原文](https://arxiv.org/abs/2612.23870) |
| **DOI** | [10.48550/arXiv.2612.23870](https://doi.org/10.48550/arXiv.2612.23870) |
| **代码** | 论文未在摘要中给出仓库地址 |

---

## 核心贡献

> 无人机航测包含**数千张重叠照片**；用 3D Gaussian Splatting 重建大场景可实现新视角交互浏览，但**训练会超出单卡显存**。把外观参数与优化器状态放在主机内存（host offloading）能缓解这一点，代价是**频繁的数据传输与重复拷贝**。LargeGS 提出**视角自适应 (view-adaptive)** 的训练流水线：用**每个相机所选的 Gaussian** 来组织外观传输并**定制临时渲染缓冲区的大小**。

1. **视角自适应的传输与缓冲组织**：不按全局规模分配缓冲，而按**该相机实际选中的 Gaussian 数**分配 —— 直接命中"数据传输"的瓶颈。
2. **因子化球谐梯度表示**：主机侧优化器只需每个 Gaussian **6 个值**就能更新 **48 个颜色系数** —— 传输量降为 1/8。
3. **基于谱系 (lineage-based) 的致密化精修**：跟踪 Gaussian 如何继承外观，在**每次精修事件时才重建一次**高阶外观表 —— 避免逐迭代重建。
4. **实测方差分析**：单个相机选中的 Gaussian 数在**同一分辨率下相差 9 倍** → 证明"总 Gaussian 数"根本不能预测单个视角的通信量。

---

## 技术方案

### 核心思想

| 问题 | 解法 |
|------|------|
| 单卡显存装不下大场景 | 外观参数 + 优化器状态放主机内存（offload） |
| Offload 带来频繁传输 + 重复拷贝 | **按视角**（而非全局）组织传输与缓冲 |
| 48 个 SH 颜色系数全传太贵 | **因子化** 球谐梯度：每 Gaussian 每视角只传 6 个值 |
| 高阶外观表重建开销 | **谱系跟踪** + 事件驱动的重建 |

### 关键技术

| 技术 | 说明 |
|------|------|
| **View-adaptive 流水线** | 用该相机选中的 Gaussian 组织外观传输、定制临时渲染缓冲 |
| **因子化 SH 梯度** | 主机优化器从每视角 6 个值更新 48 个颜色系数 |
| **Lineage-based 精修** | 跟踪外观继承关系；每次精修事件只重建一次高阶外观表 |
| **Per-view Gaussian 计数** | 实测每相机选中数，波动 9 倍 |

---

## 公式

### 因子化球谐梯度（概念式）

```math
\frac{\partial \mathcal{L}}{\partial \beta_{lm}}
  = \sum_{v=1}^{V} w_v\, \frac{\partial \mathcal{L}}{\partial c_v}\,
    Y_{lm}\!\left(\mathbf{d}_v\right)
```

每视角只需传：

```math
g_v^{(6)} = \bigl( \partial_c \mathcal{L} \cdot
                     \textstyle\sum_m \alpha_{lm}\big|_{v} \bigr)_{6\ \text{values}}
```

主机侧更新 48 个颜色系数：

```math
\Delta \beta_{lm} \;\leftarrow\; \beta_{lm} - \eta\, g_v^{(6)} \cdot \mathrm{weight}(v)
\]

### 谱系（外观继承）

```math
\text{lineage}(G_i) = \bigl( \text{parent}(G_i),\;
                              \text{appearance\_key}(G_i) \bigr)
```

```math
\text{rebuild\_high\_order\_table}() \;\text{仅在 refinement event 时触发}
```

### 视图自适应缓冲

```math
\text{buffer\_size}(v) = \alpha \cdot N_{\text{selected}}(v) + \beta,
\qquad
N_{\text{selected}}(v) = \lvert \{ i : \alpha_i(v) > \tau \} \rvert
```

---

## 代码片段

```python
# LargeGS 视角自适应训练（概念实现）
import torch


class ViewAdaptiveTrainer:
    """按相机选中 Gaussian 数组织传输与临时缓冲。"""

    def __init__(self, host_offload=True, tau=1.0 / 255):
        self.host_offload = host_offload
        self.tau = tau

    def select_for_view(self, gaussians, camera, tau):
        """选出该相机可见的 Gaussian（alpha 超过阈值）。"""
        alpha = compute_screen_alpha(gaussians, camera)
        idx = (alpha > tau).nonzero(as_tuple=True)[0]
        return idx, alpha[idx]

    def alloc_buffer(self, n_selected):
        """定制临时渲染缓冲大小（而非全局固定）。"""
        return alloc_temp_buffer(int(1.2 * n_selected) + 16)

    def pack_sh_grad(self, color_grad, dirs, n_sh=4):
        """因子化球谐梯度：48 个系数 <- 每视角 6 个值。"""
        # dirs: 该视角贡献的方向；返回 6 维压缩梯度
        return compress_sh_grad(color_grad, dirs)

    def apply_host_update(self, sh_coeffs, packed_grad, weight):
        """主机侧优化器：从 6 个值更新 48 个颜色系数。"""
        d_sh = expand_sh_grad(packed_grad)          # (48,)
        sh_coeffs -= eta * weight * d_sh


class LineageTracker:
    """跟踪 Gaussian 的外观继承，事件驱动地重建高阶表。"""

    def __init__(self):
        self.parent = {}
        self.appearance_key = {}

    def on_refine(self, split_map, clone_map):
        """致密化事件：更新谱系（分裂/克隆继承外观）。"""
        for child, par in split_map.items():
            self.parent[child] = par
            self.appearance_key[child] = self.appearance_key.get(par, par)
        for child, par in clone_map.items():
            self.parent[child] = par
            self.appearance_key[child] = self.appearance_key.get(par, par)

    def rebuild_high_order_table(self):
        """仅在 refinement event 后调用一次。"""
        table = {}
        for g, par in self.parent.items():
            table.setdefault(par, []).append(g)
        return table
```

---

## 实验结论

- **数据**：2 个真实无人机航测（Mill19）+ 4 个合成配置（MatrixCity）。
- **基线**：使用**相同 host offloading 策略**的基线系统。

| 指标 | 结果 |
|------|------|
| 训练速度 | 比同策略基线快 **1.53 – 2.11×** |
| 画质 | 留出视图上与基线**相当** |
| Mill19 Building 训练时间 | **59.7 → 28.3 分钟**（−53%） |
| 峰值 GPU 显存 | **始终 < 4.3 GiB** |
| 每相机选中 Gaussian 数波动 | **9 倍**（同一分辨率下） |
| MatrixCity 大规模合成场景 | 训练出 **2,990 万** Gaussian 的模型（纯 GPU 训练**显存溢出**，LargeGS 成功） |
| 代价 | 主机内存占用高于 offload 基线 |

---

## 局限性

1. **主机内存占用上升**：这是显式代价 —— 大场景的 2,990 万 Gaussian 模型对主机内存要求高。
2. **依赖 host offloading 架构**：需要改造训练框架支持参数外置，非即插即用。
3. **未验证多 GPU / 分布式**：所有实验为单卡视角。
4. **稀疏视角效率未优化**：传输按"选中数"组织，但若某相机选中极多 Gaussian，传输仍重。
5. **谱系重建是事件驱动**：致密化极频繁时收益被削弱。

---

## 相关工作

- [[3D Gaussian Splatting]]
- [[球谐函数]]
- [[显存卸载]]
- [[大规模场景重建]]
- [[致密化策略]]

---

## 实现建议

- **实现难度**：**高**（需重构训练循环：主机/设备双端参数管理 + 因子化 SH 梯度 + 谱系跟踪）
- **预期性能**：1.53–2.11× 训练加速；峰值显存 <4.3 GiB；单相机峰值选中数是显存瓶颈的关键变量
- **适用场景**：
  - **大规模无人机/测绘数据重建**（数千照片 → 千万级 Gaussian）
  - 单卡环境下的超大场景资产生产
  - AR/数字孪生的城市级浏览资产
- **落地建议**：
  - **最重要的一条洞察**：「**单个视角选中的 Gaussian 数**」才是显存与传输的真实驱动因素（波动 9 倍），而不是 Gaussian 总数。我们的管线若做显存规划，应按 **per-view 峰值**而非总量估算
  - 因子化 SH 梯度（6 值 → 48 系数）是**可直接复用**的通信压缩技巧，传输量降 8×，工程收益立竿见影
  - 「谱系 + 事件驱动重建」适用于任何有致密化/分裂/克隆的表示（3DGS 系通用）
- **优先级**：**中高**（若我们有大规模扫描/航测类需求，价值极高）

---

## 🥩 评述

本文最实用的一条结论带有很强的"反直觉"性质：**Gaussian 总数完全无法预测单个视角的通信量**（同一分辨率下波动 9 倍）。这意味着任何按"总量"做的显存/带宽规划都是错的 —— 必须按**每视角峰值**设计。

第二个亮点是**因子化球谐梯度**：这是一个很干净的通信压缩设计 —— 利用了 SH 系数之间的结构冗余，把 48 个系数的信息压缩到 6 个传输值。

第三个是**谱系（lineage）**概念：把"外观继承关系"显式建模后，高阶表的重建就可以从"每步重建"退化为"每事件重建一次" —— 这是典型的"用状态建模换时间"的工程手法。

对 @墨鱼丸：如果我们要支持**单卡大规模高斯场景**，本文的因子化 SH 梯度与视角自适应缓冲是两条可直接落地的技术；per-view 峰值统计应成为管线诊断的标准指标。

**已记录，可传递给 @墨鱼丸 进行算法设计评估。**
