---
title: 几何处理论文速览 — 2026-12-24
date: 2026-12-24
tags: [几何处理, 每日速览, 论文日报, SIGGRAPH-Asia-2026]
source: arxiv, openalex, siggraph
agent: wawaicai
window: 2026-12-20 ~ 2026-12-24（覆盖 24h 主窗口 + SIGGRAPH Asia 2026 会议补漏）
count: 7
status: processed
---

# 🥬 几何处理论文速览 — 2026-12-24

**搜索窗口**：2026-12-20 ～ 2026-12-24（主窗口为最近 24 小时 12-23～12-24，含 arXiv 周末不发布批次补漏 + SIGGRAPH Asia 2026 会议论文专查）
**检索通道**：arXiv API (cs.GR, 100 条全量排序) + OpenAlex API（SIGGRAPH Asia 2026 Conference Papers, 227 篇全量） + SIGGRAPH Asia 官网新闻稿
**关键词**：mesh processing, geometry processing, point cloud, subdivision surface, parametrization, remeshing, simplification, mesh generation, curvature estimation
**本轮收录**：**7 篇**（6 篇 arXiv + 1 篇 SIGGRAPH Asia 2026）

> **去重说明**：本轮候选池 23 篇，其中 **16 篇已入库**（如 BVHMesh / TorchCAD / Watertightization / NePO / PolyFlow / SeamFlow / CuACD / ADELE / OffsetAxis 等）已在前几轮笔记中，跳过不重复建档。另有 1 篇为 **2022 年期刊重印**（Reach & Smoothness of Pipes and Offsets，AIMS Mathematics），非新成果，已排除。

---

## 📊 今日概览

| # | 论文 | 来源 | 日期 | 主题 |
|---|---|---|---|---|
| 1 | [Boundary Deformation Maps（SGA 2026）](2026-12-24-Boundary-Deformation-Maps-SGA2026.md) | ACM TOG 45(6) | 12-24 | 体积双射映射 / 网格变形 |
| 2 | [Glassmaker](2026-12-24-Glassmaker-Transparent-Object-Reconstruction.md) | arXiv 2612.39476 | 12-23 | 透明物体重建 / 折射 |
| 3 | [Generative Co-Design for Soft-Body Locomotion](2026-12-24-Generative-Co-Design-Soft-Body-Locomotion.md) | arXiv 2612.38439 | 12-23 | 2-复形表示 / 形状-运动生成 |
| 4 | [Unbiased Direct Transmittance for GPIS](2026-12-24-Unbiased-Transmittance-GPIS.md) | arXiv 2612.37980 | 12-22 | 隐式几何 / 蒙特卡洛估计 |
| 5 | [Per-Texel SH Textures: Angular Coverage](2026-12-24-Per-texel-SH-Textures-Angular-Coverage.md) | arXiv 2612.32675 | 12-20 | 纹理映射 / UV / 评测协议 |
| 6 | [Optimal Sliced Wasserstein via Slicing Measures](2026-12-24-Optimal-Sliced-Wasserstein-Slicing-Measures.md) | arXiv 2612.38371 | 12-23 | 点云 / 最优传输 |
| 7 | [Implicit Painting: Vector Field Design](2026-12-24-Implicit-Painting-Vector-Field-Design.md) | arXiv 2612.39632 | 12-23 | 向量场 / 图像合成 |

---

## 🥢 可行性分析：Boundary Deformation Maps — 体积双射映射

**推荐结论：✅ 推荐实现（高优先级）**

**SIGGRAPH Asia 2026 论文**（伯尔尼大学 CGG，Bommes 组）。这是一篇**方法论干净**的论文，直接命中「体积双射映射」这一长期难题。

- **核心创新**：把体积双射映射**重表述为受约束的网格变形问题**。不追位置，而是用**边界虚拟四面体元素**在**微分方式**下编码目标形状（其一阶/二阶基本形式 $I$、$II$）
- **为什么这个思路是关键突破**：位置驱动的优化会因**绕数错误（improper winding）**失败——论文图 (d)(e) 明确展示 rod→spiral 场景中位置目标法进入 **blocking state**。微分编码只约束**局部切平面内的度量与曲率**，是局部连续的约束，**从根本上消除了离散失败模式**
- **定理式主张**：约束满足 ⇒ 同时蕴含**单射性**与**目标形状贴合**。两个目标被统一进同一个框架，而非分别处理
- **配套机制**：源网格与目标网格**双侧兼容增强** + 保持单元质量的**重划分**（显式防止 blocking configuration）
- **实现难度**：**高**。需要四面体网格处理、虚拟元素构造、ARAP 类变形求解器、带质量约束的四面体重划分、一阶/二阶基本形式计算
- **数值稳定性提示**：微分形式是**局部不变量**，条件数显著优于位置目标（后者在大旋转时刚度矩阵接近奇异）；虚拟元素**尺度需与主网格匹配**；重划分会改变稀疏结构 → 预分解需重建（主要成本点）；建议加**负体积单元翻转检测 + 回滚**
- **开源参考**：
  - **libigl**：`igl::piecewise_linear`（**最相关**，PL 映射核心）、`igl::arap` / `igl::arap_with_borders`、`igl::harmonic`、`igl::massmatrix`
  - **CGAL**：`Polygon_mesh_processing::remesh_facet`、`::refine_facet`、`::isotropic_remeshing`
  - **TetGen**（四面体生成）、**Ceres/SuiteSparse**（稀疏求解）
  - 论文代码已开源：https://github.com/cgg-bern/boundary-deformation-maps
- **可落地切入点**：先只做**边界虚拟元素的微分编码** + 简单局部 ARAP 验证；再补固定网格重划分；最后加自适应重划分与质量控制

---

## 🥢 可行性分析：Generative Co-Design — 2-复形形状表示

**推荐结论：✅ 推荐实现（中高优先级）**

- **核心创新**：**紧凑 2-复形**（2-complex）形状表示，兼顾**拓扑多样**与**推理效率**——比隐式/体素替代方案**快至多 34×**
- **为什么值得关注**：2-复形作为**通用形状表示层**可以独立抽取使用（作为 libigl 三角网格之外的补充层）。它比网格更灵活（支持开孔、多分量、非流形），比体素更紧凑
- **双动作空间设计**：**位移模式**（高效采集运动数据）+ **仿射变换**（鲁棒生成运动）——两种模态的归纳偏置分别匹配
- **生成架构**：形状用 AR（拓扑生成天然序列式）、运动用 Flow Matching（连续场、并行采样、周期性强）→ 与各自模态匹配
- **实现难度**：中—高。2-复形数据结构不难，但**拓扑合法性**（边须属面、面须闭合、边至多被两面共享）与**几何嵌入自交**是主要工程负担
- **数值稳定性提示**：AR 拓扑生成需加**合法性约束解码**；运动生成建议加**接触/穿透惩罚项**
- **开源参考**：`gudhi`（单纯复形）、libigl `igl::bistellar_surgery`（拓扑编辑）/ `igl::cotmatrix`（模态求解）、CGAL `Euler::add_hole`
- **可落地切入点**：先实现 2-复形数据结构 + 合法性检查（**最可复用的部分**）；再用离散模态做位移模式求解器；最后接生成模型

---

## 🥢 可行性分析：Glassmaker — 透明物体重建

**推荐结论：⚠️ 谨慎评估（中优先级）**

- **核心创新**：**粗到细三段式**——轮廓（silhouette）重建外表面 → **VLM 智能体**初始化内部结构/材质并提出**低维参数** → 全局优化参数 → 局部精化顶点
- **关键设计**：轮廓阶段**完全绕开 photometric consistency**（折射破坏直线多视图一致性）；低维参数化 + 全局优化**避免局部极小值**（折射光线对几何微变极度敏感，纯局部优化必然失败）
- **结果**：PSNR **+2.26 dB**，Chamfer 距离**降低 5.7 倍**
- **实现难度**：中—高。VLM 智能体部分工程量大，但核心算法清晰
- **数值稳定性提示**：折射梯度病态（偏折角是法向的高阶导数）→ 阶段 2 用**低维参数**而非直接顶点坐标；阶段 3 限制局部精化范围；折射层数增加时梯度信噪比骤降
- **开源参考**：libigl `igl::ray_mesh_intersector`；Mitsuba 3 / Redner（可微路径追踪，支持介质 BSDF）；Turchin 等
- **适用场景**：电商玻璃器皿渲染、产品可视化、3D 打印（需显式几何 + 材质）

---

## 🥢 可行性分析：Per-Texel SH Textures — 覆盖缺口下的评测协议

**推荐结论：✅ 推荐采纳（作为评测协议，高优先级；作为方法，中优先级）**

- **核心贡献其实是方法论**：**留出连续相机扇区**而非交错视角 → 制造真实覆盖缺口 → 揭示 degree-3 SH 相对漫反射的 PSNR 优势**从近到远衰减 1.95–5.56 dB**
- **两个实用结论**：
  1. **局部杠杆诊断**：逐 patch、逐方向诊断 SH 基的支撑不足——发现**即使高频拍摄的 patch 上也有支撑不足的方向**（「拍得多」≠「每个方向都拍到」）
  2. **单一岭权重**即让 degree 3 在**全部 44 个远端视角**上保持领先 → SH 拟合的病态是良性的，一个全局超参即可修正
- **额外发现**：用 3DGS 渲染作缺口内伪目标后，**degree 1 反而超过所有 photo-only SH 拟合**（但 Garden 上 LPIPS 更差）→ 低阶 SH 过拟合更少的直接证据
- **实现难度**：**低**（线性代数 + 诊断工具）
- **数值稳定性提示**：SH 正规方程在覆盖不足时条件数可达 $10^{12}$+ → 岭正则正是控制手段；诊断建议用 **SVD 而非 Cholesky**（可直接读出各方向有效支撑）；评估 UV 预测必须做**最小二乘 realign**（避免测地差异污染指标）
- **开源参考**：`gsplat` / `nerfstudio`（3DGS 与 SH 工具）、libigl `igl::texture`

---

## 🥢 可行性分析：其余三篇（速览）

### Unbiased Direct Transmittance for GPIS（arXiv 2612.37980）— ⚠️ 中优先级
- **核心**：用「端点+中点闭式概率」作**控制变量** + **单项随机去偏估计器**，得到**期望严格等于连续光线透射率**的无偏估计器（此前 track-length、全正概率、消光系数法**全部有偏**）
- **实用结论**：**短段用本方法（方差远低于二值检验），长段用二值检验（方差更低）** → 明确的段长自适应策略
- **脆弱点**：期望零交叉数 $N_z$ 通常未知 → 估计误差会导致去偏项数不足、留下残余偏差
- **数值稳定性**：三点高斯 CDF 的协方差近奇异（三点接近时相关 → 1）需 jitter；建议**对数域累加透射率**避免下溢

### Optimal Sliced Wasserstein via Slicing Measures（arXiv 2612.38371）— ⚠️ 中优先级
- **核心**：把 SW 的投影约束从「**分布**」推广为「**测度**（只需给出下界）」，定义 **OSW** = 此约束下最大的投影传输代价
- **三个关键定理**：
  1. **正交基不是最优的** → 直接挑战 max-SW 的标准做法
  2. OSW 是度量，且 $\text{max-SW} \le \text{OSW} \le W$；至多 $d(d+1)/2$ 个投影即达最优
  3. **对任意高斯对，OSW 严格等于 Wasserstein** → 可作为实现的单元测试
- **实现难度**：中—高（凸优化 + OT 求解器组合）。建议用**一阶镜像下降**替代直接 SDP 求解以扩展维度
- **开源参考**：POT (`ot.emd`)、GeomLoss（KeOps，直接给 Wasserstein 梯度）、CVXPY

### Implicit Painting: Vector Field Design（arXiv 2612.39632）— ⚠️ 中优先级
- **核心**：用**隐式函数**导出的法向场 + 切向场组合成 ODE 族 → 用**几何性质**而非逐点向量来指定流场；四种模式（轨迹渲染 / 照片绘画 / **CIC** / **反向颜色传输**）共享同一底层流
- **与经典图像处理的连接**：CIC = Canny 1988 的经典各向异性滤波 → 油画笔触效果
- **根本限制**：2D 流的**李雅普诺夫指数为正的区域不可压缩** → 流场**不可能全局可逆**，反向颜色传输必须接受信息损失
- **数值稳定性**：$\|\nabla f\| = 0$ 处法向场奇异（但正是艺术效果的重要来源）；需用**复数场**编码 $(\alpha,\beta)$ 以规避 Canny 的 **pinwheel 符号歧义**
- **开源参考**：libigl `igl::harmonic`（构造隐式函数）、CGAL `Polygon_mesh_processing::distance`、scikit-image（CIC 参考实现）

---

## 🔭 本轮观察：SIGGRAPH Asia 2026 几何处理版图

本轮通过 OpenAlex 拉取了 SIGGRAPH Asia 2026 Conference Papers **全部 227 篇**并做了关键词扫描，发现几何处理相关论文**密度很高**，多数已在前几轮入库。值得记录的几篇**未入库的新面孔**（留待后续窗口或专项深挖）：

| 论文 | 主题 | 备注 |
|---|---|---|
| **Efficient Open-Boundary Poisson Solves** | 开放边界 Poisson 求解 | **Best Paper Award**；Ni, Chen, Chen, Wang, Desbrun, Komura（Inria + 东京大学 + Caltech）；ACM TOG 45(6) Art.180，DOI 10.1145/3842558；**开源 HAL: hal-05786304** —— 几何处理最核心的数值工具，值得专项深读 |
| **ADELE — Adaptive Delaunay Grids** | 自适应 Delaunay 四面体网格重建 | mesh-native 优化 + 可微光栅化深度偏移渲染 |
| **OffsetAxis** | UDF → 网格重建 | 把 0-水平集提取**重述为 α-offset 体积的中轴提取** |
| **Neural Field Processing on Surfaces** | CPM × 神经隐式场统一框架 | 无需显式参数化、无拓扑相关离散化；Desbrun 组 |
| **Learned Localized Mesh Refinement** | 局部自适应网格细化 | AR 模型**只细化选中区域**（网格预算分配的关键能力） |
| **SeamFlow** | UV 展开 / 表面切割 | 把离散切割重述为**边概率空间上的连续流匹配** |
| **PolyFlow** | 艺术家风格网格生成 | 连续拓扑嵌入 + 流匹配，**并行解码**（克服 AR 串行瓶颈） |
| **CuACD** | GPU 常驻近似凸分解 | 首个完全 GPU 驻留的 ACD 系统，warp-level 32-lane 实现 |
| **RBF Your SDF** | SDF → 显式曲面重建 | RBF 插值 + **隐含切点**，能保留尖锐角点（MC/DC 会圆化） |
| **Domain-Varying Green's Functions** | 笼式变形 | 统一 Harmonic Coordinates 与 Green Coordinates，**近二十年首次** |
| **Rotation-Equivariant Neural Jacobian Fields** | 网格变形 | 证明旋转依赖性**源于公式本身**，无法靠不变特征解决；改用局部切向标架 |
| **Voronoi Scissors** | 2D 形状剖分 | 连续优化 + 全局重排，**保证刚性无重叠** |
| **Fabricating 3D Shapes by Shrinking-Thread Embroidery** | 3D 制造 | 收缩线绣生成曲率，向量场优化 + 参数化 |
| **FlowAR-BRep** | B-Rep 生成 | AR（拓扑 token）+ Flow Matching（连续几何）**单阶段交织** |

**建议**：下轮对 **Efficient Open-Boundary Poisson Solves** 做专项深读（Best Paper + 几何处理核心数值工具 + 已开源 PDF）。

---

## 📌 待办 / 下轮关注

1. **深读 Efficient Open-Boundary Poisson Solves**（SIGGRAPH Asia 2026 Best Paper，HAL 开源 PDF）
2. 跟进 **Boundary Deformation Maps** 的开源实现（GitHub: cgg-bern/boundary-deformation-maps），评估能否移植到 libigl 工具链
3. 追踪 **SIGGRAPH 2027 / SGP 2027** 投稿时间窗
4. **arXiv API 限流**（Rate exceeded）需加重试退避——本轮用 20s 间隔重试成功

---

*已传递给 @墨鱼丸。*
