---
type: paper
created: 2026-12-07
updated: 2026-12-07
tags: [paper, smoke-rendering, volume-rendering, gaussian-splatting, relighting, self-shadowing, 4D-reconstruction, cs.CV]
status: processed
domain: fluid-rendering
agent: doumiao
source: https://arxiv.org/abs/2612.03104
---

# VFOM-GS: Volumetric Fourier Opacity Maps for Relightable Gaussian Smoke Reconstruction

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | VFOM-GS: Volumetric Fourier Opacity Maps for Relightable Gaussian Smoke Reconstruction |
| **arXiv ID** | 2612.03104v1 |
| **作者** | Youchen Xie, Yuefan Shen, Kui Wu, Chen Li, Chenhui Li, Changbo Wang, Jiancong Huang |
| **机构** | East China Normal University / LIGHTSPEED / Tianjin University of Technology |
| **发表** | arXiv 2026-12-02（cs.CV） |
| **链接** | [原文](https://arxiv.org/abs/2612.03104) |
| **项目页** | https://xieyouchen.github.io/vfom-gs/ |
| **DOI** | 10.48550/arXiv.2612.03104 |
| **渲染类别** | **体积渲染 + Gaussian Splatting + 4D 动态重建** |

---

## 核心贡献

> 显式把**光照侧（light-side）衰减**建模进 4D 高斯烟雾重建，使重建结果可重新打光，而非把阴影"烘焙"进高斯颜色。

1. **VFOM（Volumetric Fourier Opacity Map）**：用**傅里叶基**紧凑编码高斯沿光线 ray profile 的解析光学厚度，从而**解析式**估计光照侧透射率。
2. **PDN（Per-Pixel Depth Normalization）**：按每条光线的**局.depth 范围**自适应拟合编码区间，提升有效深度分辨率（缓解固定深度窗口导致的精度浪费）。
3. **双通道可微渲染管线**：light pass 与 camera pass **全部可微**，让自阴影信号**反向优化密度场与几何**，而不是靠 primitive 颜色去"解释"衰减。

---

## 技术方案

### 核心思想

问题诊断非常精准：现有体积高斯重建（4D-GS / STGS / PICT / LagrangianSplats 等）只建模 **camera-side transmittance**（相机到物体的透射率），这意味着**光从光源到介质途中的衰减被忽略**，阴影被迫写进每个高斯的颜色里。后果是：

- 颜色与密度**耦合**，无法单独编辑颜色
- **无法重打光**（relighting）——换光源方向时阴影不跟着变
- 自阴影是"假"的，是颜色 hack 而非物理结果

VFOM-GS 的解法是把**光侧透射率**单独建成一个显式、可微、可查询的场。

```text
多视图图像（含阴影）
   ↓
共享的时变高斯密度场 (4D Gaussians)
   ├── light pass：对每条光线，积分各高斯的有限 ray profile
   │      ↓
   │   光学厚度 → 傅里叶基编码 → VFOM（紧凑 opacity map）
   │      ↓ PDN：按光线局部深度区间归一化
   │   光侧透射率 T_light
   └── camera pass：查询 T_light，调制高斯颜色贡献
          ↓
      体积合成 → 渲染图
   ↓ 双通道可微
反向传播 → 优化高斯的位置/尺度/旋转/不透明度/颜色
```

### 关键技术

| 技术 | 说明 |
|------|------|
| **VFOM 傅里叶编码** | 将高斯沿光线的**解析 ray profile**（非对称、有限支撑）用紧凑傅里叶基表示，避免显式密集体素网格；推理时解析求值 |
| **PDN 逐像素深度归一化** | 编码区间拟合每条光线的局部深度范围 → 有效深度分辨率提升，避免全局固定窗口浪费容量 |
| **双通道可微管线** | light pass + camera pass 均可微 → 自阴影梯度直接作用于密度/几何 |
| **衰减与颜色解耦** | 透射率独立于颜色建模 → 支持真正的动态重打光与投影/接收阴影 |
| **高效高斯光栅化** | 保留 3DGS 光栅化效率，不退化为昂贵的体渲染 ray marching |
| **两阶段游戏设定（可选）** | 先用无阴影图拟合，再冻结高斯颜色、仅对有阴影图精化 → 可选的工程实践变体 |

### 公式

高斯沿光线 r 的解析 ray profile（光学厚度贡献）：

```math
\tau_i(t) = \sigma_i \exp\!\left(-\tfrac{1}{2}\,\mathbf{r}^{\top}
\Sigma_i^{-1}\,\mathbf{r}\right)
```

其中 $\mathbf{r}$ 为高斯中心到光线在深度 $t$ 处的偏移，$\Sigma_i$ 为协方差。

光线总光学厚度与透射率：

```math
\tau(t) = \sum_i \tau_i(t), \qquad
T(t) = \exp\!\big(-\tau(t)\big)
```

光照侧透射率的傅里叶编码（VFOM 的核心近似）：

```math
T_{\text{light}}(t) \;\approx\; \mathcal{F}^{-1}\!\left[
\hat{a}_0 + \sum_{k=1}^{K} \big(\hat{a}_k \cos(2\pi k t / \Lambda)
+ \hat{b}_k \sin(2\pi k t / \Lambda)\big)
\right]
```

其中 $\Lambda$ 为编码区间长度，由 **PDN** 逐光线设定为该光线的局部深度范围：

```math
\Lambda_{\text{light}} = t_{\max}^{\text{local}}(u,v) - t_{\min}^{\text{local}}(u,v)
```

相机 pass 的颜色调制（衰减与颜色解耦）：

```math
\mathbf{c}_{\text{pixel}} = \sum_i w_i(t)\, T_{\text{light}}(t_i)\,
\mathbf{c}_i, \qquad
w_i(t) = \alpha_i \prod_{j<i} \big(1-\alpha_j\big)
```

---

## 实验结论

- **数据集**：ScalarPurple、Explosion（合成密集视图 + 稀疏真实采集）
- **基线**：4D-GS、STGS、PICT、LagrangianSplats
- **结果**：
  - 合成密集视图数据上**画质优于**全部基线，同时保持**实时渲染**
  - 稀疏真实采集上**质量有竞争力**
  - 重建对比使用**含阴影的多视图图像，无额外无阴影监督**（即自阴影纯靠管线内生）
  - 支持：**新光照方向重打光**、**向环境投射阴影**、**接收不透明几何阴影**
  - 已在 **Unreal Engine 5.8** 中落地：不同方向光颜色下渲染同一 Explosion 资产**无需重拟合**，并集成 Lumen 辐照度做间接光照

---

## 局限性

- 论文摘要未给出具体 FPS / 显存数值，实时性为定性声明（"efficient real-time rendering"）
- 需假定光源方向/位置已知（光侧 pass 需要光源参数）
- 仍依赖 Gaussian 表达 —— 极端稀疏视角下密度场病态性未被解决
- 工程集成（Lumen GI、局部光照着色）为启发式，非物理准确

---

## 相关工作

- [[Gaussian-Splatting]]
- [[Volume-Rendering]]
- [[Smoke-Removal]]
- [[2026-11-13-Julin-Xie-Bal-Sakashita-Niinuma-Jeni-ReCan-GS-Distractor-Free-4DGS]]
- [[2026-10-22-SmokeSVD-Single-View-Smoke-Reconstruction]]
- [[2026-11-05-Zhang-Cai-Huang-Ren-GauSmoke-Hybrid-Physics-Optical-Gaussian-Splatting]]
- [[2026-11-05-Tao-Chen-Chu-LagrangianSplats-Divergence-Free-Transport]]
- [[2026-08-28_Hamiltonian-Wave-Flow-Coupling-SIGGRAPHAsia2026]]

---

## 实现建议

- **实现难度**：高（需要可微的傅里叶基 opacity map + 双 pass 光栅化管线）
- **预期性能**：实时（保留 3DGS 光栅化路径，light pass 需额外一遍解析积分）
- **适用场景**：
  - 需要**可重打光**的体积资产（VFX、游戏中爆炸/烟雾道具）
  - 需要**自阴影物理正确**的烟雾/蒸汽重建
  - 引擎集成（UE 5.8 / Lumen）资产流转
