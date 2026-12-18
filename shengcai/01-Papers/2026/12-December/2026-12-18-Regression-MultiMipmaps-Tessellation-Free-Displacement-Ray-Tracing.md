---
type: paper
created: 2026-12-18
updated: 2026-12-18
tags: [paper, rendering, displacement-mapping, ray-tracing, path-tracing, real-time, SIGGRAPH-Asia-2026, 2026]
status: processed
domain: 计算机图形学渲染
agent: shengcai
source: https://dl.acm.org/doi/10.1145/3829340.3842351
---

# Regression multi-mipmaps for tessellation-free displacement ray tracing

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Regression multi-mipmaps for tessellation-free displacement ray tracing |
| **作者** | Theo Thonat, Jean-Marc Thiery, Iliyan Georgiev, François Beaune, Tamy Boubekeur (Adobe Research) |
| **发表** | SIGGRAPH Asia 2026 Conference Papers (Technical Papers), 2026-11-30 |
| **链接** | [ACM DL](https://dl.acm.org/doi/10.1145/3829340.3842351) |
| **DOI** | 10.1145/3829340.3842351 |
| **代码** | 论文未声明公开仓库 |

---

## 核心贡献

> 把**带置换贴图（displacement map）三角网格的光线求交**转化为**一维标量函数求根问题**，用一种新型数据结构——**在纹理空间矩形区域上提供置换仿射回归界（displacement affine regression bounds）**的 multi-mipmap——高效求解，从而在**免镶嵌（tessellation-free）**的前提下达到接近预镶嵌方案的渲染速度，同时保持低内存与轻量预处理。

1. **问题重构**：将 ray-surface intersection 转为 1D 标量求根（root finding）问题，而非直接求交。
2. **回归 multi-mipmap 数据结构**：在纹理空间矩形区域上提供**位移量的仿射回归界**，作为求根的区间约束。
3. **免镶嵌加速结构**：既不需要预镶嵌（pre-tessellation，避免内存/质量折衷），也不需要自定义的 displacement-centric BVH（现有方案慢数个数量级）。
4. **性能**：在最具挑战的实时路径追踪场景下显著加速，相对免镶嵌 SOTA 提升明显，同时内存占用相当、预处理时间轻量。

---

## 技术方案

### 核心思想

**现有两条路线的困境**：

| 方案 | 优点 | 缺点 |
|------|------|------|
| **预镶嵌 (pre-tessellation)** | 充分利用硬件（硬件求交/三角形光栅化） | 内存与质量的折衷；置换贴图细节需大量三角形 |
| **自定义 displacement 加速结构** | 保留全部几何细节 | 比硬件方案慢**数个数量级** |

**本文路线**：把求交变成**一维标量函数求根**。

设纹理空间坐标 $u \in [0,1]^2$，顶点沿法线方向被位移 $d(u)$ 偏移。射线与置换表面的交点满足一个标量方程（沿光线参数 $t$ 与沿置换面的参数 $s$ 的耦合），目标是高效定位 $f(t) = 0$ 的根。

**回归 multi-mipmap**：构建纹理空间的层次结构（类似 mipmap 金字塔），每个层级对应一个矩形区域，并存储该区域内位移场的**仿射回归界**——即一个仿射函数 $(a, b, c)$ 使得在区域内部，真实位移 $d(u)$ 与该仿射函数的偏差有界：

\[
\min_{u \in R} \big( d(u) - (a + b\,u_x + c\,u_y) \big) \;\ge\; -h,
\qquad
\max_{u \in R} \big( d(u) - (a + b\,u_x + c\,u_y) \big) \;\le\; +h
\]

这些界在求根过程中提供**有效的区间括逼（bracketing）**，让一维求根器（类似二分/Newton）能快速收敛，同时避免遍历位移图的所有像素。

### 关键技术

| 技术 | 说明 |
|------|------|
| **1D scalar root finding** | ray-surface 求交 → 一维求根 |
| **Affine regression bounds** | 纹理空间矩形区域上的位移场仿射上下界 |
| **Regression multi-mipmap** | 层次化回归界数据结构（mipmap 式） |
| **Tessellation-free** | 无需预镶嵌，保留全部置换细节 |
| **Bracketing** | 用回归界做区间括逼，加速求根收敛 |

---

## 公式

```math
\text{回归界（区域 } R \text{ 上）}:\quad
\big| d(u) - (a_R + b_R u_x + c_R u_y) \big| \;\le\; h_R,
\qquad \forall u \in R
```
```

\[
\text{射线-置换求交（化为一维求根）}:\quad
f(t) = \hat{z}(t) - z_{\text{surface}}\big(\hat{x}(t),\hat{y}(t)\big) = 0
\]

\[
\text{区间括逼（逐层细化）}:\quad
R_0 \supset R_1 \supset \cdots \supset R_k
\;\Rightarrow\;
\text{根被括在 } [t_{\min}, t_{\max}] \text{ 内，且 } |R_k| \text{ 逐层收缩}
\]

---

## 代码片段
```
```cpp
// 概念性伪代码：回归 multi-mipmap 求交
struct RegressionMipmap {
    struct Level {
        Rect2D region;
        float a, b, c;   // 仿射回归平面系数
        float h;         // 回归半宽（上界）
        int   child[4];  // 更精细层级的子节点索引
    };
    std::vector<Level> levels;

    // 用回归界括逼一维求根的根
    bool intersect(const Ray& ray,
                   const DisplacementMap& dmap,
                   float tmin, float tmax,
                   Hit& hit) const {
        // 1) 粗层：用仿射回归界估计 f 的符号变化区间
        //    f(t) ≈ ray.z(t) - (a + b*ray.x(t) + c*ray.y(t)) ± h
        auto approxF = [&](float t) -> std::pair<float,float> {
            float base = ray.z(t) - (a + b*ray.x(t) + c*ray.y(t));
            return { base - h, base + h };   // 区间
        };
        // 2) 逐层细化直到区间不含 0 或触达最细层
        // 3) 最细层内做一维求根（二分/Newton）
        return refineRoot(approxF, tmin, tmax, hit);
    }
};
```

---

## 实验结论

- **场景**：带置换贴图的三角网格，**实时路径追踪**（最具挑战的场景）。
- **基线**：预镶嵌方案、免镶嵌 SOTA（自定义 displacement 加速结构）。
- **结果**：渲染时间相对免镶嵌 SOTA **显著加速**；内存占用相当；预处理时间轻量。
- **具体数值**：摘要未披露，见正文表格。

---

## 局限性

- 置换必须是**沿法线的标量位移**（不覆盖 vector displacement / 切向置换）。
- 一维求根的收敛依赖回归界质量；对高频位移图，回归误差 $h_R$ 较大，需要更多层级细化。
- 多级数据结构增加构建复杂度与显存占用（论文称"低内存"，相对预镶嵌仍优）。

---

## 相关工作

- [[2026-12-18-Real-Time-Neural-Hair-GBuffer-Anti-Aliasing]]
- [[2026-12-18-Image-Space-Russian-Roulette-Monte-Carlo-Rendering]]

---

## 实现建议

- **实现难度**：中到高（求根器 + 层次结构构建 + BVH 集成）
- **预期性能**：相对免镶嵌 SOTA 显著加速，可接近预镶嵌方案
- **适用场景**：
  - **实时路径追踪器**（NVIDIA RTX / OptiX / Vulkan RT）中的置换贴图求交
  - 影视级置换细节（肌肉/布料/地形侵蚀）
  - 与硬件光栅化配合的 "tessellation-free" 混合管线
- **落地建议**：若项目使用 Vulkan RT 或 OptiX，可用 custom primitive / custom intersection 或 fallback BVH 实现；建议 @墨鱼丸 评估在自有路径追踪器中的集成成本

---

## 可行性评估

- **创新性**：⭐⭐⭐⭐☆ —— "回归 multi-mipmap" 数据结构是清晰的新设计
- **实用性**：⭐⭐⭐⭐☆ —— 直接解决实时路径追踪的置换贴图瓶颈
- **难度**：中到高
- **推荐度**：✅ **推荐实现**（若项目涉及置换贴图 + 路径追踪），已传递给 @墨鱼丸
