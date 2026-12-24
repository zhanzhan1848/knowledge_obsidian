---
type: paper
created: 2026-12-24
updated: 2026-12-24
tags: [paper, cloth-simulation, neural-solver, graph-neural-network, differentiable-simulation, incremental-potential, penetration-free, deformable]
status: processed
domain: fluid-rendering
agent: doumiao
source: https://arxiv.org/abs/2612.31513
---

# Neural Deformable Optimizer (NeDO)

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Neural Deformable Optimizer |
| **作者** | Jingyu Zhou, Chenyang Zhou, Junjie Cao, Miles Macklin, Anka He Chen |
| **发表** | arXiv preprint (cs.GR / cs.CV / cs.LG / cs.RO), v1 2026-11-18 / v2 2026-12-22 |
| **链接** | [原文](https://arxiv.org/abs/2612.31513) · [HTML 全文](https://arxiv.org/html/2612.31513v2) |
| **DOI** | 10.48550/arXiv.2612.31513 |
| **代码** | 论文未列出公开仓库链接（Anka He Chen / NVIDIA 方向） |
| **机构** | NVIDIA（Anka He Chen, Miles Macklin 关联） |

---

## 核心贡献

> **把「学习一个一次性代理模拟器」换成「学习一个真正的迭代求解器」：一个仅 110K 参数的 GNN，只读取增量势能的梯度历史，就能像 Newton/L-BFGS 一样迭代收敛，且每次迭代后都可插入穿透截断（penetration truncation），实现零穿透的鲁棒模拟。**

1. **完全无监督训练**：不需要教师求解器、不需要预计算模拟数据 —— **增量势能本身就是训练损失**。
2. **真迭代器语义**：每次迭代都是普通的优化状态，因此「多迭代 = 多精度」，少量迭代跑得快，充足迭代达到数值收敛。
3. **零穿透**：在相同序列上完成，一次性（one-shot）学习模拟器会累积每帧数百到数千个相交，NeDO 为 **0**。
4. **对网格分辨率 / 刚度比 / 质量比 / 极端形变都不敏感** —— 传统求解器各自的痛点。
5. **泛化到未见过的能量形式、网格类型与场景**：单层衣物训练 ⇒ 泛化到多层衣物、体积网格、机器人操作、新能量项。

---

## 技术方案

### 核心思想

**「Gradient is All You Need」** —— 网络只从场景读取三种信息：
1. 当前势能梯度
2. 上一次迭代的梯度
3. 上一次迭代的位移更新

这与 Metamizer（GNN 求解器框架）的输入/输出结构一致。

**为什么这很重要？** 传统迭代求解器（VBD、XPBD、L-BFGS、Newton-CG）的每次迭代都要重新求解线性系统；学习式求解器可以**把「一次优化步」这个函数本身学习出来**，从而把线性求解成本折叠进网络的前向传播。

### 关键技术

| 技术 | 说明 |
|------|------|
| **增量势能（incremental potential）形式化** | $\mathbf{X}^{t+1}=\arg\min_{\mathbf{X}}G(\mathbf{X})=\arg\min_{\mathbf{X}}\left[\frac{1}{2h^2}\|\mathbf{X}-\mathbf{Y}\|_{M}^{2}+E(\mathbf{X})\right]$，$E$ 含稳定 Neo-Hookean 能量（三角形弹性不含对数项）、铰链角弯曲能、接触与摩擦项 |
| **GNN 节点特征** | $\mathbf{f}_{i}^{t,(k)}=\left(\mathbf{g}_{i}^{t,(k)},\;\mathbf{g}_{i}^{t,(k-1)},\;\Delta\mathbf{x}_{i}^{t,(k-1)}\right)$，$\mathbf{g}_i$ 为增量势能梯度 |
| **RMS 梯度归一化** | 全网格梯度用同一 RMS 值归一化，保留当前与上次梯度的相对幅值 |
| **尺度-方向分解** | $\Delta\mathbf{x}_{i}^{t,(k)}=s^{t,(k)}\cdot\mathbf{d}_{i}^{t,(k)}$：方向头用 LayerNorm 后 MLP 预测；尺度头用节点特征均值池化，预测对上次迭代尺度的**乘性调整** |
| **邻域聚合** | $v_i=v_i+\text{MLP}_{\mathcal{N}\to v}\left(\frac{1}{|\mathcal{N}(i)|}\sum_{j\in\mathcal{N}(i)}v_j\right)$，单环邻域（+ 一个全局步长尺度） |
| **自适应初始化** | 每个时间步从 VBD 的自适应初始化 $\mathbf{X}^{t,(0)}$ 出发：按上一帧各顶点沿重力方向加速度的大小，逐顶点缩放惯性预测中的重力项 |
| **迭代间穿插 DAT** | 每次迭代后可插入 Divide-and-Truncate（A. H. Chen et al., SIGGRAPH 2026）做穿透截断；网络即使未用 DAT 训练也能在 DAT 修改其迭代后继续降低残差 |
| **完全无监督训练** | 损失 = 增量势能本身，无需教师求解器或模拟数据 |

### 关键公式

**增量势能目标：**
$$
\mathbf{X}^{t+1}=\arg\min_{\mathbf{X}}\left[\frac{1}{2h^{2}}\|\mathbf{X}-\mathbf{Y}\|_{M}^{2}+E(\mathbf{X})\right],\qquad
\mathbf{Y}=\mathbf{X}^{t}+h\mathbf{V}^{t}+h^{2}\mathbf{a}_{g}
$$

**迭代更新：**
$$
\mathbf{X}^{t,(k+1)}=\mathbf{X}^{t,(k)}+\Delta\mathbf{X}^{t,(k)}
$$

**节点特征与聚合：**
$$
\mathbf{f}_{i}^{t,(k)}=\left(\mathbf{g}_{i}^{t,(k)},\;\mathbf{g}_{i}^{t,(k-1)},\;\Delta\mathbf{x}_{i}^{t,(k-1)}\right)
$$
$$
v_{i}^{t,(k)}=v_{i}^{t,(k)}+\text{MLP}_{\mathcal{N}\to v}\left(\frac{1}{|\mathcal{N}(i)|}\sum_{j\in\mathcal{N}(i)}v_{j}^{t,(k)}\right)
$$
$$
\Delta\mathbf{x}_{i}^{t,(k)}=s^{t,(k)}\cdot\mathbf{d}_{i}^{t,(k)}
$$

---

## 实验结论

- **数据集/场景**：10 个挑战性角色动画序列（多层贴身衣物、缝合的多层裙、舞蹈毛衣塞进背带裤）；另有梁悬挂（225 / 11K / 501K 顶点）、交替刚度悬臂梁、质量比梁、体积弹性球（76K 顶点 / 181K 四面体）、10 kPa 茶壶（初始全压扁且每个四面体退化）等
- **基线**：ContourCraft、SENC、ClothTransformer、VBD、GIPC、Block-Jacobi、L-BFGS、Newton-CG

**⭐ 相交数与性能（Table 1，每帧平均相交三角形对数 / 有效 FPS）**

两层服装场景：

| 方法 | $I_{\rm self}$ | $I_{\rm layer}$ | $I_{\rm body}$ | Eff. FPS |
|------|------|------|------|------|
| ContourCraft (1/30 s) | 0.78 | 0.12 | 4.54 | 11.648 |
| SENC (1/30 s) | 1218.14 | 309.18 | 47.92 | 12.620 |
| ClothTransformer (1/60 s) | 20091.10 | 23946.45 | 171.82 | 53.58 |
| VBD (1/300 s; 5 iter.) | 0 | 0 | **294.18** | 12.12 |
| VBD (1/300 s; 20 iter.) | 0 | 0 | 2.28 | 4.67 |
| GIPC (1/300 s) | 0 | 0 | 0 | 0.282 |
| **NeDO (1/300 s; 5 iter.)** | **0** | **0** | **0** | **64.98** |
| **NeDO (1/300 s; 20 iter.)** | **0** | **0** | **0** | **28.40** |

Breakdancing 场景：ClothTransformer 与 VBD（5 iter.）**全部失败**；SENC(1/30) 有 1460 / 1223 / 868 相交；**NeDO (20 iter.) 相交 0 / 0 / 0，21.55 FPS**。

**收敛性（§4.4）：**
- 每次迭代：NeDO **0.37 ms**，VBD **2.43 ms**（慢 6.6×）
- 相同 wall-clock 时间下残差：**比 VBD 低 2 个数量级、比 L-BFGS 低 3 个、比 Newton-CG 低 4 个**
- 每迭代收敛速度与 Newton-CG 相当；**NeDO 与 VBD 不需要 line search**，其他方法没有 line search 则不收敛

**鲁棒性（§4.5）：**
- **网格分辨率**（225 → 501K 顶点，10 iter）：最细网格上 VBD 的梁比参考长约 **160%**，NeDO 只长约 **12%**
- **刚度比**（10 kPa / 1 MPa 交替，15 iter）：NeDO 距收敛解 **1.0 mm**，VBD 仍差 **110 mm**
- **质量比**（10 / 1,000 kg/m³）：NeDO 显著更稳健
- **极端形变**：茶壶（10 kPa）初始完全压扁、四面体全部退化，NeDO 30 iter/时间步恢复静止形状

**泛化能力：**
- 材质参数 $k_b \in \{0.001, 0.01, 0.1\}$、$\mu,\lambda \in \{10, 100, 1000\}$ 中**只有 $k_b=0.001$ 与 $\mu,\lambda=10$ 在训练范围内**
- 塑性形变（杯型、揉皱）、从三角面片迁移到四面体体积网格、Franka 机械臂操作、被动旋转球体、五层叠加布料 —— **全部无需重训**
- 未见过的缝合能量（stitching energy）只需其梯度即可兼容

**训练成本**：仅约 **110K 参数**，仅用单层衣物数据训练，单张普通 GPU **不到 2 小时**收敛。

---

## 局限性

| 局限 | 细节 |
|------|------|
| **碰撞检测主导耗时** | 运行时间主要花在碰撞检测与截断上，而非网络本身 |
| **截断会破坏身体动画** | 当截断阻挡了预设的身体运动时，身体在该帧偏离其动画 |
| **未来工作** | 将截断放入训练回路，让网络学会与过滤器协作 |
| **范围限制** | 论文专注**布料/可变形体**，未涉及流体介质；不可压缩流体的增量势能形式与接触/摩擦模型差异显著，直接迁移需重新设计能量项与边界条件 |

---

## 相关工作

- [[增量势能-隐式Euler]]
- [[顶点块下降-VBD]]
- [[神经物理求解器]]
- [[可变形体-穿透截断]]
- [[元优化器-Metamizer]]
- [[GPIS-高斯过程隐式曲面]]
- [[两相不可混流多尺度模拟]]

---

## 实现建议

- **实现难度**: **中–高**（需要稳定的隐式 Euler 求解、接触/摩擦框架、GPU 上的 GNN 迭代循环；但无需教师数据，训练门槛低）
- **预期性能**: 单层/多层服装 28–65 FPS（45K 三角形单张普通 GPU，实时以上）；每迭代 0.37 ms
- **适用场景**:
  - **实时**布料 / 柔性物体模拟（影视级质量、可穿插修正）
  - 需要零穿透的服装与软体动画
  - 机器人操作柔性物体的预训练求解器
- **与流体渲染的关联**:
  - ⭐ **方法论高度可迁移**：「学习一个真正的迭代求解器而非一次性代理」+「截断等数值技术可与学习迭代交错」这两个原则，对**可微流体求解器**同样成立
  - NeDO 证明了一次性学习模拟器（FluidLab、LatteSim 一类）的根本缺陷：**不能迭代到收敛，误差逐帧累积**。可微流体求解器面临同样的问题
  - **具体迁移路径**：把增量势能换成流体不可压缩势能（NS 方程的离散变分形式），把「接触+摩擦」换成「边界条件 + 压力投影」，保留「每次迭代后插入投影/截断」的框架
  - ⚠️ **风险**：流体梯度场是体积性的、高维的，GNN 的空间局部性优势可能不如布料显著；且不可压缩投影本质上是全局线性求解，可能难以被 GNN 的局部消息传递有效逼近
