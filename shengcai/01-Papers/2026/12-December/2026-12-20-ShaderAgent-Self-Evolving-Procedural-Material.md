---
type: paper
created: 2026-12-20
updated: 2026-12-20
tags: [paper, rendering, procedural-material, shader, agentic, LLM, SIGGRAPH-Asia-2026]
status: processed
domain: rendering
agent: shengcai
source: https://doi.org/10.1145/3829340.3842164
---

# ShaderAgent: Self-Evolving Agentic Procedural Material Generation

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | ShaderAgent: Self-Evolving Agentic Procedural Material Generation |
| **作者** | Ze Yuan, Chia-Hao Chen, Yuqing Zhang, Yan-Pei Cao, Ding Liang, Xiaojuan Qi |
| **发表** | SIGGRAPH Asia 2026 Conference Papers (2026-11-30) |
| **链接** | [原文](https://doi.org/10.1145/3829340.3842164) |
| **DOI** | 10.1145/3829340.3842164 |
| **代码** | — |

---

## 核心贡献

> 用"DSL 描述 → Blender 内验证/修复 → 学习到的 Material Scorer 做参数搜索 → Critic VLM 高层批判"的闭环，自主逼近美术师的材质迭代流程，生成**可编辑的程序化 shader 图**而非固定通道 raster map。

1. **自演化智能体框架**：完整实现 propose→render→revise→tune 循环，Critic 反馈、scorer 排序、验证信号三者联合更新当前候选**与生成下一候选的策略本身**。
2. **DSL 作为操作接口**：论文明确声明 DSL **不是新的程序化材质表示**，而是让 shader 图在智能体循环中"可执行、可检视、可修复、可变更"的操作性接口。
3. **双层评分机制**：轻量 Material Scorer 支撑大量轮次的随机参数微调；昂贵的 Critic VLM 保留用于高层批判与 best-so-far 选择——这是能跑得动的关键工程设计。
4. **超越固定通道**：支持 emission、subsurface scattering、transparency、layered reflection 等既有学习方法难以覆盖的可编辑 shader 级效果。

---

## 技术方案

### 核心思想

材质创作本质是**迭代式搜索**问题：给定参考图与场景上下文，反复提出候选、渲染、对比、调参。学习类方法通常退化为"单次预测"固定通道纹理图，丢失了程序化图的可编辑性。ShaderAgent 用受约束 DSL 把 shader 图变成智能体可操作的对象，在 Blender 内闭环运行。

### 关键技术

| 技术 | 说明 |
|------|------|
| 受约束程序化 Shader DSL | 约束语法空间保证生成图语法合法、可执行；作为"操作接口"而非新表示 |
| 分类前置 | 先对目标材质分类（金属/布料/陶瓷…），再合成对应结构的 shader 图 |
| 验证与补丁修复 | 在 Blender 内编译执行，失败则自动 patch-repair |
| 学习式 Material Scorer | 为"快速重复评估"设计，支撑多轮随机参数扰动的排序优化 |
| Critic VLM | 渲染候选 vs 参考图的高层语义/美学批判，驱动策略演化 |
| 策略自演化 | Critic 反馈不仅改当前候选，还改"下一候选怎么生成"的策略 |

---

## 公式

```math
材质参数搜索（Material Scorer 引导的随机扰动）：
$$
\theta_{t+1} = \theta_t + \epsilon_t, \quad \epsilon_t \sim \mathcal{N}(0, \sigma^2 I), \qquad
\theta_{t+1} \leftarrow \arg\max_{\theta' \in \{\theta_t, \theta_{t+1}\}} S(\theta')
$$
其中 $S(\cdot)$ 为学习式 Material Scorer；
VLM 批判 $C(\cdot)$ 与验证信号 $V(\cdot)$ 联合更新策略 $\pi$：
$$
\pi_{t+1} = \pi_t + \eta \nabla_\pi \big[\lambda_1 S(\theta_{t+1}) + \lambda_2 C(\theta_{t+1}) + \lambda_3 V(\theta_{t+1})\big]
$$
```

---

## 代码片段

```python
# 智能体循环骨架（示意）
candidate = agent.synthesize_shader_graph(reference_image, material_class)
for round in range(N_ROUNDS):
    ok, err = blender.compile_and_validate(candidate)
    if not ok:
        candidate = agent.patch_repair(candidate, err)   # 语法/执行修复
        continue
    render = blender.render(candidate, scene_ctx)
    score = material_scorer(render)                     # 轻量、快速、可大量调用
    ranked = perturb_and_rank(candidate, score)         # 随机扰动 + 排序
    candidate = ranked[0]
    if round % CRITIC_INTERVAL == 0:
        critique = critic_vlm.compare(render, reference_image)  # 昂贵、高层
        agent.update_strategy(critique)                  # 策略自演化
```

---

## 实验结论

- **数据集**: 参考图 prompt 集合（含复杂材质效果）
- **基线**: 一次性预测的学习类材质生成方法
- **结果**: 可生成**可编辑**程序化材质，覆盖 emission、transparency、SSS、reflection、layered appearance 等复杂效果；无需人工编辑即可自我演化

---

## 局限性

- 依赖 Blender 作为执行后端（DSL → Blender shader 编译），迁移到其他引擎需重写 DSL 绑定
- Critic VLM 的评判标准与真实美术偏好存在 gap
- Material Scorer 的泛化到训练域外的材质类型未验证
- 迭代轮次多，单材质生成耗时可能较长

---

## 相关工作

- [[2026-12-18-Procedural-Neural-Shading-Mesoscale-Detail]]
- [[2026-12-18-GS-PI-PBR-Gaussian-Assets-Optimization-Decoupled]]
- [[2026-12-20-PuzzleGS-Editable-Texture-Atlas-3DGS]]
- [[2026-12-20-ImageUnwrap-Single-View-Dense-UV-Parameterization]]

---

## 实现建议

- **实现难度**: 中高（需 Blender 自动化 + VLM 集成 + 学习式打分器训练）
- **预期性能**: 单材质生成分钟级（渲染-评分循环是瓶颈），适合资产批量生产而非逐帧实时
- **适用场景**: 游戏/影视资产管线的程序化材质批量生成；材质库自动化标注；DS 工具链集成
