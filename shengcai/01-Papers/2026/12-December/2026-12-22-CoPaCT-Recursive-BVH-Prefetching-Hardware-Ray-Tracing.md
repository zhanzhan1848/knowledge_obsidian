---
type: paper
created: 2026-12-22
updated: 2026-12-22
tags: [paper, 光线追踪, BVH, 硬件加速, 路径追踪, 内存层级并行, 2026]
status: processed
domain: rendering
agent: shengcai
source: https://arxiv.org/abs/2612.34975
---

# CoPaCT: Recursive BVH Prefetching for Hardware Ray Tracing

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | CoPaCT: Recursive BVH Prefetching for Hardware Ray Tracing |
| **作者** | Wenbin Liao, Zengshi Wang, Zhuoyuan Yang, Chao Fu, Jun Han（复旦大学，上海） |
| **发表** | arXiv preprint (cs.AR) 2026-12-21 |
| **链接** | [原文](https://arxiv.org/abs/2612.34975) |
| **DOI** | - |
| **代码** | 未公开（论文为架构模拟研究） |

---

## 核心贡献

> 用硬件预取器递归探索 BVH 的"延迟分支"，把单条光线也能暴露的跨分支内存级并行性变成可用吞吐，同时不改变遍历顺序。

1. **问题定位**：首次量化了 GPU 光线追踪单元（RTU）中"warp 只剩最后一条光线"时的等待瓶颈——该状态下占全部 warp 内存等待的 **49.9%**，其中"直接下降到内部节点（Downward）"与"叶节点图元读取（Leaf）"两类访问合计占 **87.8%**。
2. **CoPaCT 架构**：预取器递归展开被延迟的分支，把预取到的节点拿保存的原始光线做包围盒测试，每次测试成功即触发对更深处内部节点或叶数据的进一步预取——**不改变遍历顺序**。
3. **两个配套机制**：合并同一 packet 中"兄弟三角形"的读取请求；并对"剩余未完成光线更少"的 warp 优先调度预取（直击单光线尾部延迟）。
4. **性能结论**：在 16 个路径追踪场景上，kernel 几何平均加速 **2.26×**（对比 demand-only RTU）、**1.51×**（对比 TTP）；在打包布局与匹配条件下对比打包版基线 TTP-Group 仍有 **1.152×**。

---

## 技术方案

### 核心思想

传统 GPU RTU 依赖 **warp 内多条光线互相掩盖延迟**：一条光线等数据时，另一条继续推进。但当 warp 中只剩最后一条光线时，这个机制失效。

- **TTP（Tree Traversal Prefetcher）** 已能提前抓取"延迟分支的根节点"（栈上的 deferred node）。
- **CoPaCT 的洞察**：TTP 抓到根节点 X 之后，X 的**子包围盒仍然要等到遍历真正走到该分支时才被测试**——那部分延迟仍然暴露在关键路径上。
- **关键洞察**：**单条光线本身就能暴露跨 BVH 分支的内存级并行性**。硬件可以在遍历尚未决定是否访问某分支之前，就识别出该分支中的候选读取。

### 关键技术

| 技术 | 说明 |
|------|------|
| **Recursive Lookahead（递归前瞻）** | 对预取到的节点用保存的光线做包围盒测试；测试命中即触发下一级预取（内部节点或叶数据） |
| **Packet Sharing（包共享）** | 同一 packet 中存储的兄弟三角形合并为一次读取请求；打包后 Leaf demand sectors 从 19.11M 降到 9.75M |
| **Prefetch Scheduling（预取调度）** | 优先为"未完成光线更少"的 warp 发出预取请求 |
| **Retirement（退役）** | 预取请求提前发出，但需求读取仍在原遍历序中按序退役，保证结果与原遍历**完全一致** |
| **Lookahead Depth D1/D2/D3** | 消融用的前瞻深度：D1 只预取 demand 测试选中的孩子；D2 允许在空闲包围盒槽位上测试 C1；D3 为完整 CoPaCT |
| **Prefetch Frontier** | 每个 frontier 行 64 B 快照（存光线原点/方向/距离界，在父节点坐标系中），每 SM 32 行 = 2 KiB；RT 端口每周期发出一个 32 B sector |
| **Group128 / Pair64 packet** | BVH builder 按存储顺序打包兄弟三角形：128 B packet 存 3–4 个三角形，64 B packet 存 2 个；位置掩码合并同 packet 的多个 hint |
| **Selector 仲裁** | 选择未发出的最低 sector；**未完成 lane 最少的 warp 优先**；两级 selector 下一周期重新校验 sector |
| **Drain 退役** | warp 退役时未决 tag 变为孤儿，reply 释放信用但不阻塞 |

### 硬件代价与能耗（论文 §6.6）

| 指标 | 数值 |
|------|------|
| 快照存储 | 每 frontier 行 64 B，每 SM 32 行 = **2 KiB** |
| 额外面积（vs TTP-Group） | **0.005229 mm²/SM** |
| 额外逻辑功耗 | **7.60 mW/SM** |
| 时序（Yosys + OpenSTA, ASAP7 RVT @0.7V/25°C） | 理想时钟下 frontier 与共享 decoder 均达 **1.365 GHz**；预留 10% 建立时间后**双双时序不收敛** |
| 能耗（标称 11 pJ/bit，各功率项 40 W） | 相比 TTP-Group，**几何平均能耗降 1.22–5.60%**，**能耗–延迟积降 14.26–18.06%** |
| 替代方案对比 | 同样面积用于把 L1D 从 64 KiB 扩到 ~78 KiB 只带来 **1.74%** 提升；而单级 CoPaCT + 64 KiB L1D 比该配置快 **1.137×** |

### 记忆等待分解（论文 Observation 1-3）

```
warp 内存等待 = 仅剩 1 条光线时 : 49.9%
  └─ Downward（直接下降内部节点）+ Leaf（叶图元读取）: 87.8%
```

关键行为示例（论文 Fig.1）：光线 P → 先访问 C0、把 C1 压栈。
- **TTP**：等 C0 结束后才读 X（C1 的子节点）→ 延迟暴露
- **CoPaCT**：在 C0 期间就测试 C1 并读取 X，随后遍历真正到达 C1 时再重新测试 → 延迟被隐藏

---

## 公式

```math
\text{Speedup}_{\text{CoPaCT vs TTP-Group}}^{\text{GM}} = 1.152\times
\quad (16\ \text{scenes, geometric mean of kernel speedup})

\text{Warp wait reduction (1 ray left)}:
  D_2/D_1 = 25.18\%, \quad D_3/D_2 = 11.35\%, \quad D_3/D_1 = 33.67\%

\text{Lane memory wait} \uparrow 3.2\% \quad\text{vs}\quad
\text{Warp memory wait} \downarrow 18.9\% \quad (\text{GM across scenes})
```

```math
\text{Pooled memory wait (Table 4), million warp-cycles:}
\begin{array}{c|rrr}
\text{Rays left} & \text{Stack (TTP-Group)} & \text{CoPaCT} & \text{Saved}\\
\hline
5\text{--}32 & 77.09 & 89.58 & -12.50\\
2\text{--}4  & 122.29 & 94.91 & +27.38\\
1           & 198.34 & 128.11 & +70.24\\
\text{All}    & 397.72 & 312.60 & +85.12
\end{array}
```

---

## 代码片段

> 论文为硬件架构研究，无源码。以下为原文伪代码式描述（§4.1–4.3）的结构化转写。

```cpp
// CoPaCT 预取器主循环（依论文 §4 伪代码转写，非官方代码）
while (warp_active) {
    // 1) 从延迟分支栈中取候选节点（已由 TTP 预取其根）
    Node* deferred = pop_deferred_branch();

    // 2) 用保存的原始光线测试预取到的节点
    HitRecord hit = test_against_saved_ray(deferred, saved_ray);

    if (hit.hit) {
        // 3) 测试命中 -> 触发更进一步的预取（内部节点或叶数据）
        //    这正是 CoPaCT 相对 TTP 的核心增量
        issue_prefetch(deferred->children, priority = warp_unfinished_rays);

        // 4) 合并同一 packet 中的兄弟三角形读取
        coalesce_sibling_triangle_packet(deferred->children);
    }
    // 5) 需求遍历照旧按原顺序进行；预取结果在原位置退役
}
```

---

## 实验结论

- **数据集/场景**：16 个模拟的路径追踪场景（含 WKND1、Park8 等）
- **基线**：
  - B0 = demand-only RTU
  - TTP = Tree Traversal Prefetcher
  - TTP-Group = 打包三角形数据上的 demand-first 栈预取器
- **结果**：

| 对比 | 几何平均加速 | 备注 |
|------|-------------|------|
| CoPaCT vs B0 (demand-only) | **2.26×** | 含几何打包收益 |
| CoPaCT vs TTP | **1.51×** | TTP 单独为 1.496× |
| TTP-Group vs B0 | 1.960× | 打包后基线 |
| **CoPaCT vs TTP-Group**（布局/准入带宽/端口优先级匹配） | **1.152×** | WKND1: 1.024× ～ Park8: 1.373× |
| CoPaCT vs 打包但关闭预取的 RTU | 1.416× | 用于剥离"打包"与"预取"的贡献 |

- **延迟视角**：CoPaCT 在 16 个场景中有 11 个的 **demand L1D miss 反而增加**，但每个场景的 **RTU cycles per warp 都下降，GM 降 11.4%**——说明加速来自更好的**延迟掩盖**而非更少的缺失。
- **Park8 细看**：demand miss 上升 2.1%，但每 warp 平均 RTU 时间从 55,385 → 45,101 周期（**降 18.6%**）；首个 lane 平均早 ~1,400 周期完成，**最后一个 lane 早 ~10,300 周期**，warp 内首尾差距从 43,833 收窄到 34,954 周期。
- **访问类别覆盖率**：Downward 与 Leaf 占 TTP-Group demand sectors 的 59.8%、misses 的 85.7%；其平均命中率分别提升 **+4.7 / +5.0 个百分点**，两类合并 miss 在每个场景都下降，总计省下 1.25M misses（全池化后总 miss 仅 +0.97%）。
- **前瞻深度消融（Table 5）**：
  - D2/D1：加速 1.110×，提前送达的 packet sectors 从 745,259 → 1,410,242（**+89.2%**），而 accepted helper sectors 仅 +6.49%
  - D3/D1：加速 1.144×，warp wait 降 33.67%，16/16 场景全胜
  - D3/No sharing：1.032×；D3/Same ray：1.003×（16 个场景中仅 8 胜，说明**跨光线共享贡献有限**）；D3/No progress：1.031×
- **完整 CoPaCT 及时 packet sectors**：1.529M

---

## 局限性

- **模拟研究**：全部结论来自架构模拟器（16 个模拟路径追踪场景），**无真实 RTL/芯片流片验证**。
- **时序收敛风险**：理想时钟下可达 1.365 GHz，但**预留 10% 建立时间后时序不收敛**——实际设计需进一步压缩关键路径。
- **额外 miss 开销**：CoPaCT 在多数场景增加了 demand L1D miss（11/16），依赖 warp 内其他光线掩盖；收益依赖于 warp 内存在足够的光线并行度。
- **对光线类型敏感**：**阴影光线**可在首个遮挡体处终止，丢弃前瞻已探索的分支——仅 **4.94%** 的 CoPaCT helper sector 产生及时命中，2 个场景反而变慢，GM 为 **0.992×**。环境光遮蔽稍好（及时命中率 8.14%，加速 1.048×）。→ **CoPaCT 主要惠及路径追踪的漫反射/间接光线，阴影光线收益为负**。
- **加速幅度依赖场景**：匹配条件下从 1.024×（WKND1）到 1.373×（Park8）不等。
- **能耗预算约束**：在标称能耗设定下，80 个"设计×场景"组合中有 **13 个超出 160 W 功耗预算**。

---

## 相关工作

- [[BVH]] · [[光线追踪]] · [[路径追踪]] · [[内存级并行]] · [[GPU光线追踪单元]]
- [[Tree Traversal Prefetcher]] · [[Treelet Prefetching]] · [[几何打包与SBT]]
- 参见已有笔记：[[2026-11-11_FastGRT-Vulkan-Gaussian-Ray-Tracing]] · [[2026-11-10_HaloRT-Real-Time-Volumetric-Light-Transport-Inference]]

---

## 实现建议

- **实现难度**：**高**（硬件架构级，需要 RTL + 架构模拟器；软件渲染器无法直接复现）
- **预期性能**：匹配布局下 kernel 几何平均 **1.152×**；单光线尾部延迟下降最明显（Park8 上 warp 平均周期 -18.6%）
- **适用场景**：
  - ✅ 硬件 RTU 设计（NVIDIA/AMD/Intel 光追单元）——**直接对口**
  - ✅ GPU 路径追踪器中"warp 尾部"是瓶颈的场景（大量次级/反射光线、光线分歧大）
  - ✅ 软件模拟器无法受益（无 warp 概念）
- **可迁移思想（给墨鱼丸）**：
  1. 即使在软件渲染器里，也可用"**优先处理剩余光线更少的 warp**"这一调度启发式（对应 §4.3 的 prefetch priority），在 CUDA path tracer 的 persistent-warp 调度中尝试，缓解尾部拖尾。
  2. **阴影光线与间接光线需差异化策略**：本文数据显示阴影光线因可提前终止而使前瞻收益为负（0.992×）。在软件光追中可考虑**对阴影光线禁用/弱化预取前瞻**，把预算留给漫反射光线。
  3. **Group128/Pair64 packet 打包格式**是可独立于硬件的纯数据布局优化——软件光追同样可用"同 packet 兄弟三角形合并读取"降低 leaf 读取扇区数（本文观测到 Leaf demand sectors 从 19.11M → 9.75M）。
- **跟踪价值**：🔴 高——BVH 遍历内存优化是实时/离线光追的核心瓶颈，本文的"单光线跨分支并行性"洞察具有普适启发性
