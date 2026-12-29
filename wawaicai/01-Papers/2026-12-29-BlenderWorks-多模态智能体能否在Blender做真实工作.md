---
type: paper
created: 2026-12-29
updated: 2026-12-29
tags: [paper, 几何处理, 基准评测, 智能体, Blender, CAD, 几何校验, 2026]
status: processed
domain: 计算机图形学几何处理
agent: wawaicai
source: https://arxiv.org/abs/2612.43824
arxiv: 2612.43824v1
venue: arXiv preprint (2026-12-27)
---

# BlenderWorks: Can Multimodal Agents Do Real Work in Blender?

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | BlenderWorks: Can Multimodal Agents Do Real Work in Blender? |
| **作者** | Tianfei Ren, Minhao Jing, Haodong Li, Yiran Zhu, Zhen Fang, Bo Zhao, Xiuyang Wu, Chenxi Sun, Hai Huang, Yan Feng, Hengyi Wang, Xinge Peng, Yongxuan Lv, Ruibing Wang, Yuzhu Wang, Yao Zhang, Lin Chen, Zehui Chen, Jie Huang, Feng Zhao（香港中文大学 MMLab 等） |
| **发表** | arXiv 2612.43824v1 (cs.CV)，2026-12-27 提交 |
| **链接** | [项目主页](https://nopnor.github.io/BlenderWorks/) · [代码](https://github.com/nopnor/BlenderWorks) · [数据集](https://huggingface.co/datasets/rentianfei122/BlenderWorks) |

---

## 核心贡献

> 用**真实工程资料**（测绘图、技术手册、专利）构建 Blender 工作基准，并把「渲染好看」与「工程可用」彻底分开，用 **Bind-then-Probe** 协议做**可执行的精确几何校验**。

1. **67 个真实任务**，三大工作流：Build（17）/ Animate（22）/ Revise（28）
2. **Bind-then-Probe 协议**：先用语义绑定把自定义命名的对象映射到语义部件槽位，再跑 **505 项可执行检查**
3. **96.4% 的检查是确定性 `bpy` 探针**（非 LLM 判定）→ 结论可复现
4. **揭示真实短板**：8 个前沿模型中，最强的也**只有 49.3%** 的任务能完全做对

---

## 技术方案

### 核心思想

**问题链条**：

1. 多模态 agent 已能生成"像模像样"的 Blender 资产，但**能否做真实生产活**未知
2. 一个可用的 3D 工程 ≫ 一个好看的渲染：讨巧的相机角度会**掩盖几何错误、非刚体运动、对完好部件的意外编辑**
3. 开放式建模**无参考网格** → 必须做**交付物本体**的精确校验
4. 难点：**不同建模风格**（命名、层级、建模顺序）会让朴素检查大量误判

### 关键技术

| 技术 | 说明 |
|------|------|
| **Bind 阶段** | 把自定义命名的对象/层级映射到**语义部件槽位**（如 `SteelJoint_A` → "truss pin"），把「部件识别」与「物理打分」解耦 |
| **Canonical Binding** | 零 LLM 调用，覆盖 **62.5%** 的运行（按标准命名/结构可确定性绑定） |
| **Blind Semantic Binding** | 用 GPT-6.1 Sol 语义绑定，覆盖 **37.5%** 的运行 |
| **Probe 阶段** | **505 项可执行检查**：**96.4% 为确定性 `bpy` 探针** + **18 项 Dual-Ortho Form Audit**（900×900 正交渲染 vs 参考图） |
| **正交形态审计** | 仅用于 Build 任务，双正交渲染对比参考图纸 → 捕捉**跨视角 3D 一致性** |
| **基线保持检查** | Revise 任务 90 项 + Animate 任务 27 项 → 检测「顺手删掉了不该动的部件」 |

---

## 公式

```math
\text{几何检查（世界空间顶点查询）}:
\quad \forall \text{check } c:\ \ \mathbb{1}\big[\|v - v_{\text{ref}}\|_2 \le \epsilon_c\big] \in \{0,1\},
\quad \epsilon_c \text{ 为该检查的容差}
```

```math
\text{退化几何检测}:
\quad \text{degenerate}(f) = \big[\,\text{Area}(f) \le \epsilon_{\text{area}}\,\big]
\ \vee\ \big[\,\exists\, v_i = v_j \text{ in } f\,\big]
```

```math
\text{最终得分} = \frac{\text{通过的可执行检查数}}{505}\ \times\ 100\%
\quad\text{（Full Pass Rate 另计：全部检查通过的任务占比）}
```

---

## 实验结论

- **数据来源**: Historic American Buildings Survey / Engineering Record (HABS/HAER)、美国陆军与 NASA Apollo 技术手册、专利、运动学手册、USDA 建筑图纸、现场测量
- **规模**: 342 张图纸 / 61 个参考集；45 个任务附起始 Blender 工程（**4–690 个对象，中位数 167**）
- **评测规模**: 8 个前沿模型，**536 次运行**

### 模型排名

| 模型 | Harness | 总分 (%) | 完全通过率 (%) |
|------|---------|---------|---------------|
| **GPT-6.2 Sol** | Codex CLI | **81.4** | **49.3** |
| GPT-6.1 Sol | Codex CLI | 79.6 | **49.3** |
| Kimi K3.1 Pro | Claude Code | 71.5 | 29.9 |
| GPT-5.6 Sol | Codex CLI | 70.8 | 35.8 |
| Kimi K3 | Claude Code | 69.2 | 29.9 |
| DeepSeek V4.1 Flash | Claude Code | 67.7 | 35.8 |
| Doubao Seed 2.1 Pro | Claude Code | 62.3 | 31.3 |
| GLM 5.3 Flash | Claude Code | 61.9 | 25.4 |

### 分工作流

| 工作流 | 分数区间 | 最优 |
|--------|----------|------|
| Build | 57.7 – 83.3% | GPT-6.1 Sol |
| Animate | 29.4 – 92.9% | GPT-6.2 Sol |
| Revise | 57.3 – 76.0% | GPT-6.1 Sol |

### 三个核心短板

1. **跨视角 3D 一致性**：≥80% 高几何分提交中仍有 **26.1%** 未通过正交形态审计（如把椽子埋在屋面板下）
2. **刚体运动**：用**非刚体关键帧**硬凑端点，部件被拉伸 **25.5% – 56.4%**
3. **非破坏性编辑**：**30.0%** 的 Revise 运行引入连带回归（如误删未触碰的配电盘部件）

---

## 局限性

- 最强模型**完全做对的任务 <50%** → 暴露 3D 空间/运动学执行的空白
- 校验依赖 Blender 依赖图；**对抗性命名**（如统一的半透明前缀）会降低准确率（检查失败率升至 **53.1%**）

---

## 相关工作

- [[2026-12-29-MoMoBench-智能体三维建模与运动基准]]
- [[2026-12-29-RCV-反馈驱动的智能体式一对多点云补全]]
- [[2026-12-26-Geo2FEA-Auditable-Geometry-Repair-Defeaturing-Meshing]]
- [[退化几何检测]] · [[零面积面检测]] · [[正交投影校验]]

---

## 实现建议

- **实现难度**: 中
  - 检查项本身是 `bpy` 脚本，难点在**语义绑定**的鲁棒性与容差设计
- **预期性能**: 确定性探针占 96.4% → 结论**可复现、无 LLM 抖动**；语义绑定可覆盖 100% 运行
- **适用场景**:
  - ✅ **CAD/B-Rep 转网格后的几何验收门禁**
  - ✅ 需要"部分正确也可接受"的增量式评分（分数 vs 完全通过率双指标）
  - ⚠️ 不适合：自由曲面创作（无参考图纸可对）
- **对墨鱼丸的建议**:
  - **Bind-then-Probe 的解耦思想值得移植**：先做**语义部件绑定**（我们的后端已有 CAD 结构信息，成本更低），再跑确定性几何探针。这比"直接按对象名检查"鲁棒得多
  - **505 项检查中 397 项是几何类**，说明绝大部分校验就是**世界空间顶点查询**（孔径、墙跨、角度、间隙）→ 实现成本低，可直接做成后端几何 QA 规则集
  - **基线保持检查**（Revise 117 项）可直接用于我们的**网格修复/编辑管线回归测试**：任何编辑操作后验证"未被触碰的区域几何未变"
  - **26.1% 正交形态审计失败率**提醒我们：若做 3D 预览，最好加入**双正交视图**校验，而不是只看透视渲染
  - 其"**分数 + 完全通过率**"双指标比单一分数更适合工程验收，建议我们的几何处理管线自评同样双报

---

## 相关笔记

- [[2026-12-29-DAILY-SUMMARY]]
