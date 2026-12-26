---
type: paper
created: 2026-12-26
updated: 2026-12-26
tags: [paper, 光线追踪, 微架构, 缓存层次, BVH, GPU, 性能建模, cs.AR, NVIDIA]
status: processed
domain: rendering
agent: shengcai
source: https://arxiv.org/abs/2612.40742
---

# SpectraSim: Characterizing and Modeling Modern GPU Ray-Tracing Architectures

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | SpectraSim: Characterizing and Modeling Modern GPU Ray-Tracing Architectures |
| **作者** | Wenbin Liao, Zengshi Wang, Zhuoyuan Yang, Chao Fu, Jun Han（**复旦大学 Fudan University**, Shanghai, China） |
| **发表** | 预印本，arXiv v1 2026-12-24（未声明会议/期刊） |
| **链接** | [原文](https://arxiv.org/abs/2612.40742) · [HTML全文](https://arxiv.org/html/2612.40742v1) |
| **分类** | cs.AR（主）· cs.GR（次） |
| **目标硬件** | NVIDIA **L40**（Ada Lovelace 架构，RT 核心 + TPC 结构） |

---

## 核心贡献

> **在 2026 年，GPU 光线追踪的"黑盒"已经可以被系统性拆解。** 本文给出一套方法论 + 一个可执行的周期级模拟器，把 NVIDIA L40 的 RT 缓存层次、候选投递、地址路由等机制**逐条实测出来**并写进模型。

1. **模型引导的反向工程框架（model-guided reverse-engineering）**——不是"先测再拟合"，而是**先用可执行的时序模型 `M₀`（未经测量即运行）**，再由"竞争模型预测行为不同"来设计**成对探针（paired probes）**做区分；每次模型修订必须**同时解释新观测与此前全部观测**，最后冻结模型做独立验证。实验按**控制依赖**排序：先建立对照（BVH 布局复检、空窗口测计时器开销、A–B–B–A 交错配对取中位数差）→ 并发（改变 SM 间竞争负载定位共享组）→ 内存与交互（区分复用 vs 竞争）。
2. **SpectraSim 周期级微架构模拟器**——把**原生 shader 回放（trace-driven）**与**执行驱动遍历（execution-driven traversal）**结合：遍历在 GPU 构建的 BVH 上实时运行并按需生成 shader 调用与访存请求，shader 返回的命中可**实时剪裁**待处理遍历任务，从而在闭环中保持"遍历工作量 ↔ 执行时间"的依赖关系。
3. **L40 微架构刻画结论**——分组候选投递、SM 对内非对称干扰、TPC 共享的 16 项 node/leaf L0 缓存 + **顺时针 Ring-NMRU** 替换策略、**7 位虚拟地址 XOR** 双 L1 路由、与请求者身份相关的 OMM 复用、以及随 live state 呈**非线性增长**的 SER 开销。

---

## 技术方案

### A. 与已有模拟器的建模分歧（Table I）

| 组件 | Vulkan-Sim 2.0 | Arches | **SpectraSim** |
|---|---|---|---|
| 指令路径 | PTX 翻译 | RISC-V | **SASS 回放** |
| 射线源 | Raygen shader | Ray buffer | **Captured rays** |
| BVH 来源 | 软件构建（Embree） | SBVH 构建 | **GPU snapshot** |
| 过程性测试 | Deferred（遍历结束后） | — | **In traversal**（遍历中回调） |
| 查询容量 | Per SM | Per RT core | **Per SM pair** |
| RT L0/L1 路由 | Private / issuer | Private / — | **TPC-shared / VA-XOR** |
| OMM 读取 | — | — | **Configurable** |
| SER 范围 | — | — | **Local / cross-SM** |
| RTL 协同仿真 | — | — | **Optional（Verilator）** |

> **最重要的一行是 "In traversal"**——过程性测试在遍历过程中回调，意味着模型能表达"shader 命中如何反过来改变遍历行为"的闭环，这是纯 trace-driven 模拟器做不到的。

### B. 反向工程四阶段探针链（Fig. 10，L40 RT cache hierarchy）

**Stage 1 — 确定 L0 共享范围**

工作集 N=8 行，分别做 self / partner / cross-TPC 的 warm 与 evict，对比 3 个 TPC（SM 对 0/1、20/21、50/51）：

| 测量 | 数值 | 结论 |
|------|------|------|
| partner 预热归一化复用效应 | 0.783–0.800 | 同 TPC 对内 partner 能复用 |
| partner 抖动驱逐效应 | 0.701–0.741 | 同 TPC 对内 partner 会互相驱逐 |
| cross-TPC SM 驱逐效应 | **0.000–0.001** | 跨 TPC 无驱逐、无正向复用 |

→ **L0 共享范围锁定在一个 TPC 对内**。

**Stage 2–3 — 双 L1 访问 + 盲位发现**

- 故意溢出 L0 但留在 L1 内（64 个 BLAS、256 条唯一 128B line），对 issuer 的 L1 / partner 的 L1 / 两者同时施加 **512 KiB shader-load 冲刷**
- **两个单 L1 的延迟惩罚之和 = 双 L1 惩罚的 1.003–1.018×** → 证明**一个 issuer 的 L0 miss 会分裂到 TPC 内两个 L1**
- 随后构造只触 1 条 TLAS root line 的精确 root-miss 射线（bit 0–6 为 line 内偏移），**逐位翻转 `b ∈ [7, 26]`**：
  - 方向性 L1 极性摆幅：`|D(b)| = |(T_iss − T_part)_A − (T_iss − T_part)_B|`
  - **仅 7 个位 `{7,10,11,12,16,21,26}`** 触发 home-L1 翻转，延迟 **440–548 cycles**；其余 13 位停在 22–89 cycle 噪声底
  - 在 bit 7–28 上做**穷举 XOR-mask 搜索**，64 条训练 root line **唯一恢复出同一 7-bit 掩码**；在所有 TPC 上对 **64/64 held-out line 分类正确**（`r = −0.981` 至 `−0.986`）
  - 用 SM 0/1 训练出的 **467.5 cycle 固定阈值**，在其余 5 组 TPC/repeat 上仍保持 **64/64**
  - **Leave-one-bit-out 消融**：去掉 bit 26 等任一活跃位，held-out 正确率塌到 **29–35/64**（接近随机）

**Stage 4 — 分离的 16 项容量 + victim 矩阵替换**

周期式循环扫描 `u` 个唯一目标（每个触 2 条 node line + 1 条 leaf line），用 **SKIP_TRIANGLES**（仅 node）对比 **OPAQUE**（node+leaf block）：

| 跃升点 | 触发 | 延迟增量 | 含义 |
|--------|------|---------|------|
| `u = 8 → 9`（16→18 node lines） | 两条曲线**同时**跃升 | **+57.32 cycles/ray**（1,007.12 → 1,064.44） | node 缓存满 |
| `u = 16 → 17`（16→17 leaf lines） | 仅 OPAQUE 曲线二次跃升 | **+57.82 cycles/ray**（1,157.06 → 1,214.88），对照组仅 −0.18 | **node 与 leaf 是两个独立的 16 项缓存** |

替换策略探测：填满 slot 0–15，重触 slot `m`，插入 evictor line 16，逐 slot 探测暴露真实 victim；把测得延迟矩阵与候选策略仿真比对（3 个 TPC）：

| 策略 | 命中最大延迟 victim 列（leaf 行） | （node 行） |
|------|---------------------------|-------------|
| **顺时针 Ring-NMRU** | **24/30** | **15/24** |
| LRU | 4/2 | 2/2 |
| FIFO | 1/1 | 1/1 |

### C. 候选投递策略（grouped candidate delivery）

- 第一命中位置为 `j` 时，shader 收到候选数为 **`3⌈j/3⌉`**（组大小 3；组内命中位置决定 shader 多看到 2/1/0 个后续候选）
- 图 6 阶梯的 **9 个位置上全部 512 条实测序列均符合该规律**
- **探针设计**：把射线前两个精确 box 全部 miss 但保留全部 12 次 bounding-box 相交，使首个命中移到 `j = 3` → 命中后固定补 2 个（`H₁`，预测 5）与补满整组（`H₂`，预测 3）被区分；**实测为 3 → 支持 `H₂`**
- **关键约束**：近命中之后 shader 进入时看到 `t_max = 2.5`，但**全部 16 个远处候选仍到达 shader** —— 模型必须允许远端工作在命中距离可见后存活

### D. RT 核心模型与缓存参数（Table VI）

| 模型参数 | C-L0 | P-L0 |
|---------|------|------|
| 共享（base / +RT-Hier） | SM / **TPC** | SM / **TPC** |
| 行数 × 128B（base / +RT-Hier） | 16 / 16 | **32 / 16** |
| 替换（base / +RT-Hier） | LRU / **Ring-NMRU** | LRU / **Ring-NMRU** |
| Tag 条目 | 64 | 64 |
| Pending reqs / line groups | 128 / 64 | 128 / 64 |
| Return credits | 32 | 32 |

> 注意 **P-L0 在基础配置下是 32 行，加上 RT-Hier 后变 16 行**——RT 层级启用后 partner L0 容量被**减半**（32 → 16），这与 Stage 4 测到的"node/leaf 各 16 项独立缓存"一致。

---

## 公式

```math
% 方向性 L1 极性摆幅（盲位发现的核心度量）
|D(b)| = \left| (T_{\mathrm{iss}} - T_{\mathrm{part}})_A - (T_{\mathrm{iss}} - T_{\mathrm{part}})_B \right|
```

```math
% 候选分组投递规则
N_{\text{cand}}(j) = 3\left\lceil \frac{j}{3} \right\rceil
```

```math
% L1 路由：7 位虚拟地址 XOR 掩码
\mathrm{home\_L1}(v) = \mathrm{XOR}\left(v,\; m \right), \qquad
m \in \{7,10,11,12,16,21,26\} \text{ 位}
```

---

## 实验结论

- **平台**: NVIDIA L40 GPU（SASS 级指令回放）
- **方法学实验**:
  - 探针链四阶段每一步都有**独立对照**与**交叉验证**（held-out 64/64 分类正确）
  - Leave-one-bit-out 消融证明**掩码的每一位都必需**（去掉后掉到近随机）
  - 替换策略比较用**实测延迟矩阵 vs 零拟合策略仿真**——不是拟合出来的，是**测量出来的**
- **关键量级**:
  - L1 路由命中翻转延迟 **440–548 cycles**；未命中位在 **22–89 cycles** 噪声底
  - node 缓存满延迟增量 **+57.32 cycles/ray**；leaf 缓存满 **+57.82 cycles/ray**
  - L0 共享范围 = **1 个 TPC 对**（不是整个 SM，不是全 GPU）
  - L1 分裂系数 **1.003–1.018×**（即"分裂到两个 L1"几乎是 1:1 承担）

---

## 局限性

- **仅针对 NVIDIA L40（Ada）单一代号**，未验证 Blackwell 等新架构
- 需要 **SASS 级反汇编与回放**，工具链封闭、可复现性受限
- **SER（Shader Execution Replay）开销**被刻画为随 live state **非线性增长**——但论文未给出闭式模型，只能在模拟器内拟合
- OMM 复用行为被刻画为"与请求者身份相关"，但具体仲裁策略未完全公开
- 未涉及**软件层**（BVH 构建质量、遍历算法）的影响——纯硬件视角

---

## 相关工作

- [[2026-12-22-CoPaCT-Recursive-BVH-Prefetching-Hardware-Ray-Tracing]] — 同一课题组（Liao, Wang, Fudan）的 BVH 预取工作，与本文互为姊妹篇
- [[2026-12-23-Ampere-RT-Core-Memory-Hierarchy-Characterization]] — Ampere RT 核内存层次刻画（同系列早期工作）
- [[2026-12-25_RTA-SMA-Ray-Tracing-Accelerators-Speculative-Memory-Access]] — 同课题组的 RT 加速器用于内存访问预测
- [[2026-12-24-BlueNoise-AO-Reuse-Aware-Sampling-Grouping]] — 蓝噪声 AO 采样
- [[2026-12-06-ANARI-Auto-Splitting-Data-Parallel-Rendering]] — ANARI 并行渲染 API

---

## 实现建议

- **实现难度**: **极高**（需要 SASS 级逆向 + 自建周期级模拟器 + 探针实验平台）
- **预期性能**: 本身不加速任何东西——它是**建模工具**。价值在于：任何针对 RTX 硬件的 BVH/缓存优化工作，都可以用 SpectraSim 在**开发周期内**评估，而不是等真实硬件
- **适用场景**:
  - ✅ **RT 硬件微架构研究**（学术）
  - ✅ **渲染器性能回归分析**——回答"我的 BVH 布局在 L40 上为什么慢"
  - ✅ **探索尚未公开的硬件行为**（如 SER 代价曲线）
  - ⚠️ 不适合直接用于产品代码；它是研究工具
- **对墨鱼丸的建议**:
  1. **几条结论可立即用于 BVH 布局优化**：
     - **L0 只在 TPC 对内共享** → BVH 的**空间局部性**必须在 **SM 对** 粒度上保证；跨 SM 对共享的节点会完全浪费 L0
     - **L0 miss 分裂到两个 L1** → **TLAS 应尽量小**，让一次访问只触一条 root line
     - **Ring-NMRU 替换策略** → 遍历访问模式是"环状"的（父节点反复被多个子节点访问），Ring 比 LRU 更贴合；这解释了为什么某些 BVH 布局在 RTX 上表现异常
  2. **候选投递的 `3⌈j/3⌉` 分组规则** → 说明 **shader 侧的候选处理必须按 3 的倍数做分支**，否则会有 tail effect
  3. **"近命中后 16 个远端候选仍到达 shader"** → 说明**着色器不能假设候选已按距离完全排序**，需要自行处理

---

## 与团队协作

- **可传递给 @墨鱼丸**: L0/L1 容量与共享范围表、7 位 XOR 掩码发现方法、Ring-NMRU 替换结论、分组候选投递规则
- **可反馈 @吊龙（后端）**: 若团队做自定义 BVH 或多 GPU 渲染，**跨 SM 对的空间局部性无效**这一结论直接影响数据划分策略
