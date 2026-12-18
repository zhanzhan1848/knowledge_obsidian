---
type: paper
created: 2026-12-18
updated: 2026-12-18
tags: [paper, rendering, fluid-rendering, gaussian-splatting, foam, interactive, SIGGRAPH-Asia-2026, 2026]
status: processed
domain: 计算机图形学渲染
agent: shengcai
source: https://dl.acm.org/doi/10.1145/3829340.3842255
---

# Structure-Aware Gaussian Representation for Interactive Fluid Rendering

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Structure-Aware Gaussian Representation for Interactive Fluid Rendering |
| **作者** | Jingzhen Lan, Chuankun Zheng, Qi Wang, JieTing Xu, Rui Wang, Yuchi Huo（浙江大学 / 北京大学） |
| **发表** | SIGGRAPH Asia 2026 Conference Papers (Technical Papers), 2026-11-30 |
| **链接** | [ACM DL](https://dl.acm.org/doi/10.1145/3829340.3842255) |
| **DOI** | 10.1145/3829340.3842255 |
| **代码** | 论文未声明公开仓库 |

---

## 核心贡献

> 交互式高保真流体渲染仍然困难，因为流体具有**高度动态、拓扑演化的表面**，且涉及复杂光交互（反射、折射、吸收）。现有方法能有效模拟流体运动（基于粒子离散化），但**从无结构粒子重建连贯、时间稳定的流体表面**与丰富视觉细节，在交互帧率下仍然困难——需要在几何精度、视觉保真度与计算效率之间仔细权衡。本文提出**结构感知的高斯表示**，将离散流体粒子转化为连续流体表面与可信泡沫效果。

1. **结构感知高斯表示**：从**局部粒子描述子（local particle descriptors）**提取结构特征，生成能刻画底层流体表面的 Gaussian 基元。
2. **Marching Cubes 级别的重建保真度**：几何精度与 Marching Cubes 参考实现相当，但**无需显式提取等值面**。
3. **泡沫效果**：Gaussian 基元进一步增强以产生可信的泡沫（foam）效果。
4. **交互帧率**：在几何精度、视觉保真度、计算效率三者间取得可用平衡。

---

## 技术方案

### 核心思想

**流体渲染的两难**：粒子模拟（SPH）高效但表面不连续；Marching Cubes 提取等值面质量好但计算重（尤其每帧重建 + 每帧光栅化）。

**本文的中间路线**：用 Gaussian 承担两件事——① 作为**连续表面**的表示（各向异性扁椭球贴合局部结构，比 Marching Cubes 更平滑且避免等值面提取）；② 表达**泡沫**等次表面/体积细节。

### 关键技术

| 技术 | 说明 |
|------|------|
| **Local particle descriptors** | 从粒子邻域提取结构特征 |
| **Structure-aware Gaussian generation** | 生成刻画流体表面的 Gaussian 基元 |
| **Marching-Cubes-level fidelity** | 几何精度对标 MC 参考 |
| **Foam augmentation** | 用额外的 Gaussian 表达泡沫 |
| **Interactive performance** | 平衡精度/保真度/效率 |

---

## 公式

```math
\text{结构特征（局部粒子描述子）}:\quad
\mathbf{d}_i = \Big[\,\|\nabla \rho_i\|,\; \rho_i,\;
\text{cov}_i,\; \lambda_{1,2,3}(i)\,\Big]
\quad\text{（密度梯度、密度、协方差、特征值）}
\]

\[
\text{Gaussian 基元生成}:\quad
\mathcal{G}_i = (\boldsymbol{\mu}_i,\ \mathbf{R}_i,\ \boldsymbol{\sigma}_i,\ \mathbf{c}_i),
\quad \boldsymbol{\sigma}_i = f(\mathbf{d}_i)
\]

\[
\text{泡沫建模}:\quad
\mathcal{G}_{\text{foam}} = \{\, g_j \mid \text{位于表面上方薄层},\ \alpha_j \ll 1 \,\}
\]

---

## 代码片段
```
```cpp
// 概念性伪代码：结构感知流体高斯生成
struct FluidGaussianGenerator {
    std::vector<Particle> particles;

    std::vector<Gaussian> generate(const ParticleSet& P) {
        std::vector<Gaussian> out;
        for (int i = 0; i < P.size(); ++i) {
            // 1) 局部粒子描述子：密度梯度 + 协方差
            Descriptor d = localDescriptor(P, i);

            // 2) 结构感知 Gaussian：位置/协方差由描述子决定
            Gaussian g;
            g.mu    = P[i].pos;
            g.scale = anisotropicScale(d);     // 贴合局部流面
            g.rot   = orientationFromCovariance(d);
            g.color = shadingColor(P, d);       // 含折射/吸收近似

            out.push_back(g);
        }

        // 3) 泡沫层：表面上方薄层的大量半透明小 Gaussian
        out.insert(out.end(), generateFoam(P).begin(), generateFoam(P).end());
        return out;
    }
};
```

---

## 实验结论

- **基线**：Marching Cubes 表面重建 + 光栅化、纯粒子渲染、其它交互式流体渲染方法。
- **结果**：重建保真度与 Marching Cubes 参考相当（无需提取等值面），达到交互帧率，泡沫效果可信。
- **具体数值**：摘要未披露。

---

## 局限性

- 依赖粒子模拟质量（SPH 等）作为输入。
- 折射/反射等多重光交互仍是近似。
- 泡沫的物理依据较弱（启发式生成）。

---

## 相关工作

- [[2026-04-29-8D-Neural-Asset-Light-Transport]]
- [[2026-12-16-ScatterFoam-Relightable-Translucent-Reconstruction-SSS-Voronoi]]
- [[2026-06-25_Heterogeneous-Physics-3DGS]]

---

## 实现建议

- **实现难度**：中到高
- **预期性能**：交互帧率；几何精度对标 Marching Cubes
- **适用场景**：
  - **实时流体特效**（游戏、VR）
  - 流体与光照交互（水面反射/折射/焦散）
- **落地建议**：与 @鲜毛肚 / @鸭血（流体力学专家）的粒子模拟对接价值高；建议与团队流体方向 agent 协作评估接口

---

## 可行性评估

- **创新性**：⭐⭐⭐⭐☆ —— 描述子驱动的结构感知高斯生成，实用导向
- **实用性**：⭐⭐⭐⭐⭐ —— 交互式流体渲染是明确需求
- **难度**：中到高
- **推荐度**：✅ **推荐（与流体方向 agent 协作）**
