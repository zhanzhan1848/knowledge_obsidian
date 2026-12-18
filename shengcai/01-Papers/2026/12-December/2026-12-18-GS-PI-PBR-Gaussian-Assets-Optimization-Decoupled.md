---
type: paper
created: 2026-12-18
updated: 2026-12-18
tags: [paper, rendering, PBR, gaussian-splatting, inverse-rendering, material-decomposition, SIGGRAPH-Asia-2026, 2026]
status: processed
domain: 计算机图形学渲染
agent: shengcai
source: https://dl.acm.org/doi/10.1145/3829340.3842264
---

# GS-PI: An Optimization-Decoupled Appearance Decomposition Approach for Generating PBR Gaussian Assets

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | GS-PI: An Optimization-Decoupled Appearance Decomposition Approach for Generating PBR Gaussian Assets |
| **作者** | Jieting Xu, Rengan Xie, Zijian Huang, Zehui Jin, Rui Wang, Yuchi Huo (阿里通义 / 南大 / ZTE) |
| **发表** | SIGGRAPH Asia 2026 Conference Papers (Technical Papers), 2026-11-30 |
| **链接** | [ACM DL](https://dl.acm.org/doi/10.1145/3829340.3842264) |
| **DOI** | 10.1145/3829340.3842264 |
| **代码** | 论文未声明公开仓库 |

---

## 核心贡献

> 3DGS 擅长新视角合成，但把**烘焙进去的辐射（baked-in radiance）**编码进表示，与几何**紧密纠缠**，无法无缝集成进 PBR 管线。现有逆渲染方法试图通过**联合优化**解耦材质，但竞争目标导致严重**歧义**与**残余光照伪影**。本文提出 **GS-PI**：一个**优化解耦（optimization-decoupled）**框架，把 PBR 材质生成重铸为**几何条件下的 3D 点云上的扩散过程**。

1. **优化解耦**：不做"几何 + 材质 + 光照"的联合优化，改为两阶段解耦：先重建几何，再在几何条件下用扩散生成 PBR 材质。
2. **3D 域扩散**：直接在 **3D 点云**上做扩散生成，**天然保证多视角一致性**，绕开 2D 扩散方法难以解决的严重像素对应问题。
3. **多尺度跨视角条件**：整合三个互补组件——**全局语义先验**、**源锚定的光度线索（source-anchored photometric cues）**、**绝对空间的学得视角方向条件（absolute spatial learned view-direction conditioning）**。
4. **PBR Gaussian 资产输出**：生成可直接进入 PBR 渲染管线的 GS 资产（而非烘焙辐射）。

### 关键技术

| 技术 | 说明 |
|------|------|
| **Optimization decoupling** | 几何重建与材质生成分离，消除竞争目标 |
| **3D domain diffusion** | 点云上的扩散 → 天然多视角一致 |
| **Global semantic prior** | 全局语义信息（类别/结构） |
| **Source-anchored photometric cues** | 源图像的光度证据锚定 |
| **Learned view-direction conditioning** | 绝对空间的学得视角方向条件（解决视角依赖外观） |
| **Multi-scale cross-view conditioning** | 三组件高效压缩复杂跨视角证据 |

---

## 技术方案

### 核心思想

**问题**：3DGS 把烘焙辐射编码进表示，照明与几何纠缠，无法进入 PBR 管线；联合优化的逆渲染方法因**竞争目标**产生严重歧义与残余光照伪影。

**解法（两阶段优化解耦）**：
1. **阶段 1 —— 几何重建**：与材质无关，单独恢复 3D 几何；
2. **阶段 2 —— 材质生成**：以阶段 1 的几何为条件，在 **3D 点云域**做扩散生成 PBR 材质。

在 3D 域操作**天然保证多视角一致性**，绕开 2D 扩散方法难以解决的像素对应问题。条件化机制把复杂的多视角证据压缩为三个互补信号。

---

## 公式

```math
\text{视角相关外观分解}:\quad
\underbrace{\mathcal{L}_{\text{view}}}_{\text{视角相关（SH 等）}}
\;+\;
\underbrace{\mathcal{L}_{\text{albedo}}}_{\text{视角无关反照率}}
\;+\;
\underbrace{\mathcal{L}_{\text{material}}}_{\text{PBR 材质参数}}
```
```

\[
\text{几何条件扩散}:\quad
p_\theta(\mathbf{M}\mid \mathbf{G}) \quad \text{where } \mathbf{G} = \text{3D point cloud (geometry)}
\]

\[
\text{多尺度跨视角条件}:\quad
c = \big[\, c_{\text{sem}} \;\Vert\; c_{\text{photo}} \;\Vert\; c_{\text{vdir}} \,\big],
\qquad
c_{\text{vdir}} = \gamma\!\big(\text{learned}(\mathbf{p}, \mathbf{v})\big)
\]

---

## 代码片段
```
```cpp
// 概念性伪代码：GS-PI 优化解耦流程
struct GSPI {
    // 阶段 1：几何重建（与材质无关，避免竞争目标）
    PointCloud reconstructGeometry(const std::vector<Image>& views) {
        // 标准 3DGS / COLMAP 初始化 + 几何优化
        return gs.splatGeometryOnly(views);
    }

    // 阶段 2：几何条件下的 PBR 材质扩散（3D 域）
    PBRMaterial diffuseMaterial(const PointCloud& G,
                                 const std::vector<Image>& views) {
        // 2a) 构造多尺度跨视角条件
        Condition cond;
        cond.semantic  = semanticEncoder(G, views);   // 全局语义先验
        cond.photo     = photometricAnchor(G, views);  // 源锚定光度线索
        cond.viewDir  = learnedViewDirection(G);       // 学得视角方向

        // 2b) 3D 点云上的扩散去噪（天然多视角一致）
        PBRMaterial mat;
        for (int t = diffusionSteps; t >= 0; --t)
            mat = denoiser.step(mat, G, cond, t);

        return mat;
    }
};
```

---

## 实验结论

- **基线**：现有 3DGS 逆渲染方法（联合优化类）、2D 扩散纹理生成方法。
- **结果**：消除竞争目标导致的歧义与残余光照伪影；多视角一致性天然保证；产出可直接用于 PBR 管线的 GS 资产。
- **具体数值**：摘要未披露。

---

## 局限性

- 需要高质量多视角输入与准确的相机位姿。
- 扩散推理成本较高（离线资产生产可接受，实时不行）。
- 几何误差会被继承到材质生成阶段。

---

## 相关工作

- [[2026-12-18-ControlGS-Downstream-Processing-Aware-XR-Rendering]]
- [[2026-12-18-Relightable-GS-Virtual-Production-Image-Based-Illumination]]
- [[2026-12-17-ViewConsistent-Material-Editing-PBIR]]
- [[2026-08-14_Hybrid-Neural-Microfacet-BRDF-Real-Time-Rendering]]

---

## 实现建议

- **实现难度**：中到高
- **预期性能**：离线资产生产；PBR 可用性显著提升
- **适用场景**：
  - **游戏/影视资产生产**（把 3DGS 扫描/重建结果转为可光照的 PBR 资产）
  - 虚拟制作（VP）管线
  - 需要重打光/换材质的 3DGS 内容
- **落地建议**：与团队已有的 3DGS 内容管线集成价值高；建议 @墨鱼丸 评估"几何解耦 + 材质生成"两阶段架构对现有管线的影响

---

## 可行性评估

- **创新性**：⭐⭐⭐⭐☆ —— "优化解耦 + 3D 域扩散"的组合切中逆渲染的核心痛点
- **实用性**：⭐⭐⭐⭐⭐ —— 直接打通 3DGS 与 PBR 管线，是产业刚需
- **难度**：中到高
- **推荐度**：✅ **推荐实现**，已传递给 @墨鱼丸
