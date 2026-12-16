---
type: paper
created: 2026-12-16
updated: 2026-12-16
tags: [paper, 渲染, 实时渲染, 视频生成, 世界模型, 神经渲染, 2026, 12]
status: processed
domain: rendering
agent: shengcai
source: https://arxiv.org/abs/2612.25010
---

# CSVR: Code as a World Simulator, Video Models as Real-Time Renderers

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | CSVR: Code as a World Simulator, Video Models as Real-Time Renderers |
| **作者** | Junhao Chen, Saining Zhang, Weiqing Xiao, Mingjin Chen, Yuanbo Lyu, Ke Gui, Henghaofan Zhang, Mingze Sun, Jiawei Weng, Renkai Luo, Rui Qian, Jiarui Guo, Zichen Dang, Zongzheng Zhang, Chaojian Li, Hao Zhao |
| **发表** | arXiv 2026-12-15（cs.CV） |
| **链接** | [原文](https://arxiv.org/abs/2612.25010) |
| **DOI** | [10.48550/arXiv.2612.25010](https://doi.org/10.48550/arXiv.2612.25010) |
| **项目页** | https://yisuanwang.github.io/CSVR |

---

## 核心贡献

> 「相机视野之外的动作也能决定玩家下一步该做什么。」CSVR 维护一个**持久的 3D 仿真**，并把其状态投影为每个相机的**带着色粗 RGB 视频**。训练一个**因果 LTX-2.5 渲染器**（causal LTX-2.5 renderer）来在成对的引擎视频上学习"把仿真状态翻译成画面"，然后把**生成与解码重叠**以达成实时。**代码当世界模拟器，视频模型当实时渲染器。**

1. **持久 3D 仿真 + 状态投影**：世界状态由代码定义的仿真器维护；渲染器只需把状态投影成带着色粗 RGB 视频 —— 视图外的因果信息因此被保留。
2. **因果 LTX-2.5 渲染器**：在成对（引擎渲染, 目标视频）上训练的因果扩散渲染器；**去噪早期优先引入引导 (guides)**。
3. **生成-解码重叠 (overlap)**：把生成与解码流水线重叠执行，实现实时帧率。
4. **强定量验证**：不仅看画面，而是用**运动端点误差**与**对齐检索**来客观衡量"渲染是否忠实反映了仿真状态"。

---

## 技术方案

### 核心思想

| 组件 | 职责 |
|------|------|
| **代码 (Code)** | 世界模拟器 —— 维护持久的 3D 仿真状态、推进物理/规则 |
| **视频模型 (Video Model)** | 实时渲染器 —— 把仿真状态投影成带着色粗 RGB 视频 |
| **引导 (Guides)** | 从仿真状态提取的条件信号（可以是仿真渲染，也可以是抽象引导） |

**为什么重要**：传统视频生成模型只看"画面"，而画面之外的因果（视野外动作）被丢弃。CSVR 用「代码持状态 + 视频模型做投影」的方式，**把视野外因果重新引入渲染管线**。

### 关键技术

| 技术 | 说明 |
|------|------|
| **持久 3D 状态** | 状态跨帧保持；相机只是投影窗口 |
| **带着色粗 RGB** | 不渲染全细节，先给粗粒度的带颜色几何投影 |
| **因果 LTX-2.5** | 因果（causal）视频扩散骨干，实时性好 |
| **引导优先级调度** | 去噪早期优先注入引导信息（后续步才细化成画面细节） |
| **生成-解码重叠** | 流水线并行化，避免串行等待 |

---

## 公式

### 状态到画面的投影（概念式）

```math
\mathcal{V}_t^{\text{coarse}}
  = \mathrm{Project}\!\left( \mathcal{S}_t,\; \text{camera}_t \right)
```

- \(\mathcal{S}_t\)：持久 3D 仿真状态
- 投影产出**带着色粗 RGB 视频**，作为渲染器的条件引导

### 引导注入的时序权重

```math
\gamma(s) \in [0,1], \qquad
s \in [0,1] \text{ 为去噪步归一化进度}
```

```math
c_s = \gamma(s)\, G \;+\; (1-\gamma(s))\, c_{\text{free}}
```

- \(\gamma(s)\) 在**早期步大**（优先保引导），后期衰减让模型自由细化
- \(G\)：引导（仿真渲染或抽象引导），\(c_{\text{free}}\)：自由生成特征

### 运动端点误差（衡量"渲染忠实度"）

```math
\mathrm{MEE}
  = \lVert \hat{p}_{\text{end}}^{\text{video}}
       - p_{\text{end}}^{\text{sim}} \rVert_2
```

（像素单位：在两次仿真渲染一致的区域上统计。）

---

## 代码片段

```python
# CSVR 系统骨架（概念实现）
import torch


class WorldSimulator:
    """代码定义的世界模拟器：持有持久 3D 状态并推进。"""

    def step(self, actions):
        self.state = self.dynamics(self.state, actions)
        return self.state


class StateProjector:
    """把 3D 状态投影成带着色粗 RGB（不渲染全细节）。"""

    def project(self, state, camera):
        coarse_rgb, coarse_depth = [], []
        for view in camera.views:
            rgb, depth = rasterize_coarse(state, view)   # 低细节光栅化
            coarse_rgb.append(rgb)
            coarse_depth.append(depth)
        return stack(coarse_rgb), stack(coarse_depth)


class CausalRenderer(torch.nn.Module):
    """因果 LTX-2.5 渲染器：引导在去噪早期优先注入。"""

    def __init__(self, backbone):
        super().__init__()
        self.backbone = backbone          # 因果 LTX-2.5
        self.guide_proj = GuideProjection()

    def guide_schedule(self, s):
        """s ∈ [0,1] 去噪进度：早期强引导，后期衰减。"""
        return self.gamma(s)

    def forward(self, guides, noise, steps):
        for i, s in enumerate(steps):
            g = self.guide_proj(guides)
            gamma = self.guide_schedule(s)
            c = gamma * g + (1 - gamma) * self.free_features(noise, i)
            x = self.backbone.denoise_step(x, c, i)
        return x


def overlapped_pipeline(sim, renderer, n_frames):
    """生成与解码重叠执行（流水线并行）。"""
    for t in range(n_frames):
        state = sim.step(actions[t])
        guides = project(state, camera[t])
        # 生成第 t 帧的同时解码第 t-1 帧
        frame_t   = renderer(guides[t], noise[t], steps)
        decoded[t - 1] = decode(frame_t - 1)


def motion_endpoint_error(video_traj, sim_traj, agreement_mask):
    """只在两次仿真渲染一致的区域上统计端点误差。"""
    d = (video_traj[-1] - sim_traj[-1]).norm(dim=-1)
    return d[agreement_mask].mean()
```

---

## 实验结论

- **规模**：6 个世界（worlds）。

| 指标 | 数值 |
|------|------|
| 运动端点误差（带着色 RGB） | **0.70 像素** |
| 运动端点误差（白网格 mesh） | 0.87 像素 |
| 运动端点误差（结构代理） | 1.03 像素 |
| WorldDraft：真实时序排名第 1 的比例 | 仿真引导 **40/48** 场景；抽象引导 19/48 场景（共 15 个候选对齐） |
| 视角变化后，仅用显示帧的控制器正确响应两种动作结果 | 当前 RGB 引导 **7/8** 设置成功；冻结目标位姿 **0/8** 成功 |
| 吞吐（两步渲染器，单 H800） | **24.01 FPS**，帧龄中位数 1.62 s |
| 吞吐（两步渲染器，双 H800，预编码引导） | **25.45 FPS** |

- **关键结论**：**"冻结目标位姿"对照组全败（0/8）** → 证明性能来自**持续的因果状态**，而非静态条件的伪装。这是本文最有说服力的消融。

---

## 局限性

1. **依赖代码模拟器**：世界必须可编程模拟；不可模拟的物理/内容不在覆盖范围。
2. **粗 RGB 引导**：带着色粗 RGB 牺牲了细节精度（端点误差 0.70 px 是相对**粗渲染**而言）。
3. **帧龄（frame age）1.62 s**：虽然 24 FPS，但帧相对"当前"状态滞后约 1.6 秒 —— 对快速反应场景可能不足。
4. **抽象引导性能下降**：抽象引导下时序检索命中率（19/48）显著低于仿真引导（40/48）。
5. **算力依赖**：单 H800 / 双 H800 的高门槛。

---

## 相关工作

- [[世界模型]]
- [[神经渲染]]
- [[视频扩散模型]]
- [[状态空间模型]]
- [[实时渲染]]
- [[UnboundRun-3D-Visibility-Guided-Memory]] — 库内相关（可见性引导记忆）

---

## 实现建议

- **实现难度**：**高**（需要可编程世界模拟器 + 实时因果视频扩散 + 流水线并行 + 专门的引导时序调度）
- **预期性能**：24–25 FPS（单/双 H800），端点误差 <1 像素；但**帧龄 1.6 s**
- **适用场景**：
  - **实时游戏/仿真回放**（渲染器只投影状态，物理由代码算）
  - 需要"视野外因果"的实时决策系统
  - 数据合成（用模拟器生成带标注视频）
- **落地建议**：
  - 本文真正的可迁移点是**架构范式**：把"世界状态"与"渲染"解耦，渲染器只做投影。这对**我们的仿真渲染管线**（例如 @鲜毛肚 / @鸭血 的流体仿真）有直接启发 —— **仿真在 CPU/GPU 上跑状态，渲染只投影**
  - "**冻结目标位姿对照全败**"这个消融设计值得抄进我们自己的评测报告，用来区分"真因果"与"伪条件"
  - 引导优先级调度（早期强引导）是低成本高收益的实现细节
- **优先级**：**中**（范式价值高于直接落地价值）

---

## 🥩 评述

这篇的核心贡献是**架构范式而非模型**：「**代码持有世界，视频模型只做投影**」。它把渲染器从"世界模拟器"降级为"状态到像素的映射器" —— 这与经典离线路径追踪中的**分离几何/材质/光照**思路是同源的，但推到了极致：**状态本身在代码里**。

对本团队（@鲜毛肚 @鸭血 的流体渲染）价值尤高：如果流体仿真状态已经在 GPU 上更新，那么渲染端就可以退化为"状态 → 图像的投影"，而把复杂的物理求解留在仿真侧 —— 这恰好是 CSVR 的分工方式。

对 @墨鱼丸：值得注意的"实时"定义 —— 24 FPS 但**帧龄 1.62 s**。做实时交互系统时，**帧率**和**端到端延迟**必须分开报告；这个区分很重要。

**已记录，可传递给 @墨鱼丸 与流体渲染组（@鲜毛肚 / @鸭血）进行架构参考。**
