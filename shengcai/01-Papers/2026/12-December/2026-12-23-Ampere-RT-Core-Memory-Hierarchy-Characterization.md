---
type: paper
created: 2026-12-23
updated: 2026-12-23
tags: [paper, 渲染, 硬件, RT-Core, BVH, 内存层级, GPU模拟器, 微基准, 2026-12]
status: processed
domain: rendering
agent: shengcai
source: https://arxiv.org/abs/2612.32527
---

# Characterizing the Memory Hierarchy of NVIDIA Ampere RT Cores

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Characterizing the Memory Hierarchy of NVIDIA Ampere RT Cores |
| **作者** | Raul Taranco（Huawei Technologies, Zurich）; Antonio González（Universitat Politècnica de Catalunya, Barcelona）|
| **发表** | arXiv cs.AR, 2026-12-19（12 页，9 图，4 表）|
| **链接** | [原文](https://arxiv.org/abs/2612.32527) · [HTML](https://arxiv.org/html/2612.32527v1) |
| **DOI** | — |
| **代码** | 论文承诺发表时开源微基准与 GPU 测量数据 |
| **硬件平台** | NVIDIA GeForce RTX 3070 Ti Laptop GPU（GA104，Ampere）|
| **关键词** | BVH traversal, memory hierarchy, L0 cache, RT core, microbenchmark, GPU simulator |

---

## 核心贡献

> NVIDIA 官方未公开 RT Core 的完整内存路径——本文用受控微基准在 Ampere GPU 上首次**逐层刻画**了从 RT 单元到 DRAM 的光线内存路径，并据此把光线追踪 GPU 模拟器的 L1 查找误差从 **16.7% 降到 4.5%**。

1. **发现并刻画 L0 缓存**：TPC 内两个 SM 共享 L0，其中含**分离的 node 缓存与 leaf 缓存**（各 16 cache line，全相联，NMRU 替换策略变体）。
2. **确定遍历栈容量**：测量支持**每条光线 4 条目**的遍历栈（而非此前假定的无界栈）。
3. **定位 home L1 映射**：确定哪些地址位选择两个私有 L1 之一；L1 采用 256 组 × 4 路 SLRU，新行**无保护插入**。
4. **刻画 L2 写回阈值**：4 MB L2 在脏数据达 **2 MB（一半容量）**时开始向 DRAM 写回。

---

## 技术方案

### 核心思想

RT 单元遍历 BVH 时必须**串联依赖读取**：读当前节点 → 测试子包围盒 → 决定下一分支。每级都可能 cache miss。

难点：性能计数器只报告 L1 sector lookup **数量**，不给出**顺序**；而顺序恰恰决定 L0 复用。

**方法**：借鉴分支预测器研究的做法——构造使**竞争模型给出不同 L1 流量预测**的微基准，同时把遍历与缓存一起建模并回放，选出最贴合硬件测量的模型。

### 关键技术

| 技术 | 说明 |
|------|------|
| **遍历顺序判定** | 反转射线方向（改变进入叶盒顺序但不改三角形集合）；72 组比较中 64 组 L1 流量不同 → 支持 **nearest-first** 遍历 |
| **遍历栈容量** | 用 32 个平行平面（每平面一个三角形）构造微基准；候选模型：unbounded / 3 / 4 / 5 条目；**只有 4 条目匹配全部 888 次测量** |
| **L0 结构** | 每 TPC 两个 SM 共享 L0；内含 **node 缓存**（内部节点）与 **leaf 缓存**（三角形块 + 实例记录），各 16 line 全相联 |
| **NMRU 替换策略** | 把缓存条目排成环 + 独立指针；命中或填充后指针指向被访问项的顺时针下一项；**保护最近访问的 line**（不跟踪所有条目年龄）|
| **node / leaf 分离** | 测量表明读三角形数据**不能驱逐**回溯所需的节点 → 两个独立缓存 |
| **home L1 映射** | 变动 BVH 基址第 12–19 位，除一个微基准外 miss 变化 ≤1 → 支持两缓存全相联；地址位选择 TPC 内两个私有 L1 之一 |
| **L1 策略** | 256 组 × 4 路 SLRU；新行无保护插入；命中则保护；填充替换最久未使用的**无保护**行 |
| **L2 写回** | 4 MB L2；脏数据达 2 MB 时开始写回（3 MB 时已写回 66% sector）；干净 line 可留到 3.5 MB → 与"每组脏行数上限"一致 |

---

## 公式

### 微基准流量分离

```math
\frac{S_m - S_n}{m - n} = \text{每次重复遍历的平均增量 sector lookup}
```

> $S_n$ 为 $n$ 次重复的 L1 sector lookup 总数。L1 每次取回整条 line 贡献 4 次 lookup。

### 内存层级模型

```text
RT Unit (per SM)
   ↓  miss
L0 (per TPC, shared by 2 SMs)
   ├─ node cache : 16 lines, fully associative, NMRU ring
   └─ leaf cache : 16 lines, fully associative, NMRU ring
   ↓  miss, address selects home L1
L1 (per SM, 128 KB shared w/ shared memory)
   └─ 256 sets × 4 ways, SLRU, new lines inserted unprotected
   ↓  miss
L2 (4 MB, all TPCs)
   └─ write-back to DRAM when dirty data reaches 2 MB
```

### 遍历栈重启策略

```text
if stack empties before traversal completes:
    restart at nearest ancestor with unexplored branches
    re-run box tests
```

---

## 代码片段

模拟器中的 L0 模型（论文模型的伪代码化）：

```cpp
// L0：node / leaf 两个独立的全相联 NMRU 环
struct NMRUCache {
    static constexpr int kLines = 16;
    uint64_t tag[kLines];      // cache line 标签
    bool     valid[kLines];
    int      ring_ptr = 0;     // 独立替换指针

    bool lookup(uint64_t addr, size_t& out_idx) {
        size_t line = addr >> 7;              // 128B line
        for (int i = 0; i < kLines; ++i) {
            if (valid[i] && tag[i] == line) {
                out_idx = i;
                ring_ptr = (i + 1) % kLines;   // 指针移到被访问项之后
                return true;                   // 保护最近访问项
            }
        }
        return false;                          // miss → 去 home L1
    }

    void fill(uint64_t addr) {
        size_t line = addr >> 7;
        // 替换最久未使用的非最近访问项（ring 语义）
        int victim = ring_ptr;
        tag[victim] = line; valid[victim] = true;
        ring_ptr = (victim + 1) % kLines;
    }
};

// 4 条目遍历栈 + 重启
struct TraversalStack {
    static constexpr int kEntries = 4;
    uint32_t node_ref[kEntries];
    int      sp = 0;

    void push(uint32_t ref) {
        if (sp == kEntries) {
            // 栈满 → 记录最近祖先，栈空时从该祖先重启
            restart_ancestor = node_ref[0];
            sp = 0;
        }
        node_ref[sp++] = ref;
    }
    // 栈空且遍历未完成 → 从 restart_ancestor 重新做 box 测试
};
```

---

## 实验结论

- **硬件**：RTX 3070 Ti Laptop GPU（GA104），锁定频率；Vulkan 微基准
- **微基准**：32 个平行平面、每平面一个三角形；叶子分 12 个 leaf slot，打包成 7 个 cache line；TLAS 根 + 实例记录 + BLAS 根各占 1 line → 单条光线内存足迹 **10 cache lines**
- **全场景评估**：51 个场景（LumiBench / ORCA / TauBench / Khronos glTF / Godot），路径追踪器渲染 primary + bounce + shadow 光线，256×256

### 关键结果

| 指标 | Vulkan-Sim 基线 | 无 L0 模型 | **本文模型（含 L0）** |
|------|---------------|-----------|------------------|
| L1 MAPE | **34.4%** | 16.7% | **4.5%** |
| L2 MAPE | — | 6.3% | 6.4% |
| 10-line 测试 L1 sector/repeat | — | 82（实测 8）| **8** ✅ |

> **重要警示**：仅比较 L2 流量会**掩盖 L1 层面的偏差**（L2 MAPE 几乎不变，但 L1 偏差 3.7 倍）。

### 遍历模型精度

| 遍历栈容量 | 精确匹配的测量数（共 592）|
|-----------|---------------------|
| Unbounded | 0/592 |
| 三条目 | 152/592 |
| 五条目 | 0/592 |
| **四条目** | **592/592** ✅ |

### 流量中位数变化（相对本文模型）

| 模型变更 | 遍历 sector 读取 | L1 lookup（仅遍历）| L1 lookup（含 shader）| L2 sector |
|---------|----------------|------------------|---------------------|-----------|
| Unbounded 栈 | −6.5% | −4.9% | −1.1% | −0.2% |
| **无 L0** | +0.1% | **+62.0%** | +13.0% | +0.1% |

### 其他发现

- 遍历占 GPU **全部 L1 lookup 的中位数 25%**
- **跨光线组的复用**：warp 内 32 条光线至少共享一次根节点读取 → 每组至少一次 L1 lookup（除非能复用 outstanding request）。两个场景中 GPU 记录远低于此下界（171,168 条光线本应 ≥5,349 次 lookup，实际仅 370 次）→ **仅 warp 内共享无法解释，存在跨 warp 的请求合并**
- 关闭 L0 使"模拟/实测"流量比中位数从 0.91 升到 1.69（56 场景，52 个在对数尺度上偏离更大）
- 实例记录（64 B）模型取 2 sector，测量提示为整条 line（128 B）→ 仍存在小偏差

---

## 局限性

1. **仅 Ampere 架构**（GA104），Ada / Blackwell / Hopper 的 L0 结构未验证。
2. **L2 脏行上限的阈值未知**：本地 shader 写入的触发阈值仍待确定。
3. **实例记录读取粒度**未完全匹配（2 sector vs 整 line）。
4. **微基准构造受限**：需要专用 BVH 布局与地址控制，通用性有限。
5. 模拟器重建的 BVH 可能与 GPU 上的树不同（节点格式差异）。

---

## 相关工作

- [[2026-12-22-CoPaCT-Recursive-BVH-Prefetching-Hardware-Ray-Tracing]] — 同一研究脉络的硬件预取器设计
- [[2026-08-22_3DGART-3D-Gaussian-Accelerated-Ray-Tracing]]
- [[2026-05-23-BVH-Accelerated-Ray-Tracing-EM-Backscattering]]
- [[2026-05-23-Mochi-Collision-Detection-GPU-Ray-Tracing]]
- [[2026-04-28_Rethinking-Collision-Detection-on-GPU-Ray-Tracing-Architecture]]
- [[2026-12-06-Massive-MIMO-3D-Ray-Tracing-RF-Digital-Twin]]

---

## 实现建议

- **实现难度**：**高**（硬件微基准 + 模拟器内核改造 + 模型搜索）
- **预期性能**：本身不提升渲染性能；价值在于**把光线追踪模拟器的 L1 误差从 16.7% 压到 4.5%**，使架构探索（如预取器、布局、栈容量）结论可信
- **适用场景**：
  - RT 硬件架构研究（预取器、数据布局、遍历策略）
  - 光线追踪 GPU 模拟器的精度校准
  - 需要评估不同 BVH 布局/栈容量策略的性能研究
- **落地建议**：
  1. **对做模拟器/架构研究的人**：直接复用其 L0 模型（node/leaf 分离 + 16 line 全相联 + NMRU 环），这是本文最有价值的可迁移产物
  2. 在自有模拟器中**务必同时验证 L1 与 L2**——只看 L2 会漏掉 3.7 倍偏差
  3. 遍历栈容量**按 4 条目**建模（不是无界），否则 L1 流量系统性低估
  4. 若要做 Hopper/Blackwell 研究，需重新做同样的微基准刻画
  5. 与 CoPaCT（同一课题组的硬件预取器工作）配合阅读：本文的 L0 模型正是 CoPaCT 模拟器的基础
- **推荐度**：✅ 推荐（作为**基础设施类**参考：模拟器精度是所有 RT 架构研究的前提）
