# 论文索引 (Papers MOC)

## 2026-12

### 2026-12-20
> 📌 arXiv cs.GR 最新批次为 **2026-12-18**（周五，16 条）——12-19/12-20 批次尚未发布（arXiv 周末不发新批次）。回溯至 12-15，覆盖 arXiv cs.GR 三批次 + 跨类渲染论文 + **SIGGRAPH Asia 2026 全部 proceedings（Conference Papers 750 篇 / Posters 1144 篇）渲染子集**。**ACM DL 网页仍被 Cloudflare 拦截（403）→ 本期改用 OpenAlex API 为主力 ACM 替代通道（source id 已定位：SA Conf Papers S7407088278 / Posters S7407088579 / Tech Briefs S7407086394）**，Crossref 补充元数据。去重：知识库 1146 篇笔记 / 751 个 arXiv ID。候选 46 篇 → **本轮新增 18 篇笔记**。

**路径追踪 / 光线追踪 / 透射渲染**
- [[2026-12-20-ReCache-GPIS-GPU-Path-Tracing-Stochastic-Geometry]] - **随机实现跨路径共享**：GPIS 渲染器原本每光线每步都采样随机实现；一个样本的实现可被该样本**所有路径复用**，Global 内存模型下每像素仍是无偏估计 → 实现成本 `O(S·N_steps)` → `O(S)`；静态均值只存一次、仅噪声按样本求值（自适应瓦片 + 表面可能频带内）；**区间界给出精确空跳**（非启发式）+ **Lipschitz 引导求根**；GPU 渲染两分钟后误差比 SOTA GPU 移植版低 **1.4–53×**，且误差持续下降而基线趋于平台 ⭐⭐⭐⭐⭐
- [[2026-12-20-GXSplat-GPU-Accelerated-Xray-3DGS]] - **透射物理顺序无关 → 深度排序纯属浪费**（RGB 3DGS 的 alpha 合成顺序相关，X 射线衰减顺序无关）；三项优化：**coalesced tile key 生成**（内存合并）+ **移除深度排序**（无损）+ **AccuTile 相交剔除**；前两项 ≈**1.6×**（无损），剔除再 **3–4.5×**；Chest PSNR 68.7 dB / BrainWeb 70.9 dB；原则可迁移到其他 3DGS-X 射线渲染器 ⭐⭐⭐⭐⭐
- [[2026-12-20-ScatterFoam-Translucent-Scattering-SDF-Voronoi]] - 半透明重建的"形状-散射"纠缠 → **自适应 CVT 上的 SDF**，同一组单元**既定义几何、又离散体积漫射**；表面阶段散射光=沿表面单元的辐照度扩散，图像损失**经扩散反传**回 SDF；形状恢复后同组单元成为体积扩散方程的**有限体积网格，物理材质无需任何网络**直接拟合；几何/材质/光照**显式分离** → 未见点光与环境光下**免重训**重光照；表面精度比可重光照 GS 融合法**高数倍** ⭐⭐⭐⭐⭐

**实时渲染 / GPU 系统 / 性能**
- [[2026-12-20-Inferred-Shading-GPU-Guided-Neural-Rendering]] - **GPU 固定功能 + 神经网络混合渲染定型**：几何与可见性交给固定功能（廉价），着色外观交给网络（**固定计算成本**，与场景复杂度解耦）；以 GPU 生成的 **object ID / primitive ID 分层信息**为结构化输入（弥补单图歧义）+ 快速光栅化可见性缓冲；接受光照与相机参数 → novel view + novel lighting；**比传统光线追踪 200×+**；内容创作工具→引擎无缝迁移工作流 ⭐⭐⭐⭐⭐
- [[2026-12-20-Graft-Host-Offloading-3DGS-Training-Scaling]] - 外观参数占全部高斯参数 **81%**；GS-Scale(bs=1)/CLM(bs=8) 在 28.2M 高斯场景下 GPU 单步**空转 79.8%/48.8%** → **梯度因子化**把 per-view 外观梯度从 **48 降到 6 个 FP32**（对齐稀疏 3DGS 的 per-primitive 依赖结构）；**梯度重建 ⊗ host 优化器更新融合**（省内存流量）；host 更新∥反向计算、首次使用外观恢复∥前向传播；6 场景至 39.4M 高斯，**3.27×**（vs GS-Scale）/**1.87×**（vs CLM），**无 stale update、优化器语义不变** ⭐⭐⭐⭐⭐
- [[2026-12-20-Omega-GS-Learned-Directional-Culling]] - 全局剪枝的盲区："A 视角保留细节、B 视角几乎无贡献"的图元 → 给每图元一个**一阶球谐门控**定义**视角方向锥**，视线在锥外则**投影之前**直接跳过；软门控阶段用 **tile-weighted penalty** 推动门关闭 + 剩余图元**恢复丢失贡献**，再切硬门控冻结参数精修属性；门控本身仅增 **0.4–2.5%** 帧时间；同 8K 速度下 PSNR **+0.50 dB**（13 场景）；Mip-NeRF 360 上高分辨率 MaskGaussian 加门控 4K **1.87×**（仅 −0.15 dB）；配合全局剪枝 + HiGS 在 gsplat 上最高 **11.9×** ⭐⭐⭐⭐⭐
- [[2026-12-20-LeafAlias-RealTime-Importance-Sampling-Dynamic-Emissive]] - 视频照明（VBL）中的**动态自发光纹理**实时重要性采样；把"纹理内容 × 几何分布"的联合采样分解为可实时处理的**分层叶节点**结构，避免逐帧重建加速结构；叶统计量随局部纹理高频变化可能失配 ⭐⭐⭐⭐

**外观建模 / 材质 / 纹理可编辑性**
- [[2026-12-20-ShaderAgent-Self-Evolving-Procedural-Material]] - 材质创作=迭代搜索：提出候选→渲染→对比→调参；学习类方法退化为"单次预测固定通道 raster map"，丢失可编辑性 → **受约束 DSL** 把 shader 图变成智能体可操作对象（论文明确声明 DSL **不是新表示**，而是"可执行/可检视/可修复/可变更"的操作接口）；分类前置 → 合成 → **Blender 内验证与补丁修复** → **学习式 Material Scorer** 支撑多轮随机参数搜索（轻量、可高频调用）+ **Critic VLM** 只做高层批判与 best-so-far（昂贵）→ 兼顾速度与质量；Critic/scorer/验证信号**联合更新候选与生成策略**；覆盖 emission / transparency / SSS / reflection / layered ⭐⭐⭐⭐⭐
- [[2026-12-20-PuzzleGS-Editable-Texture-Atlas-3DGS]] - 3DGS 外观存于非结构化逐图元属性、无连贯纹理图 → 组织为共享**规范纹理图集**中的**自适应拼图块**；**畸变感知双向映射**（冻结几何 ↔ 图集域）；**定制光栅器 per-pixel 图集查询**，用 **Jacobian 局部线性化**求纹理坐标；外观分解为共享 albedo + per-surfel 着色 + 视角相关 SH 残差，局部 alpha 纹理控制 surfel 支撑，**残差 surfel 层**补局部细节；换贴图/绘制只改全局图集、**免重训**；比 Texture-GS 多视角一致性更好、畸变更低 ⭐⭐⭐⭐⭐
- [[2026-12-20-ImageUnwrap-Single-View-Dense-UV-Parameterization]] - **首个**单视图**稠密 per-pixel UV** 估计，**无需 3D 重建、无需类别模板**，支持**任意非可展表面**；潜空间扩散骨干改造为**结构化 per-pixel 回归**；合成数据（渲染图 + UV + UV 岛）训练；**多尺度空间梯度损失**显式允许边缘不连续；评测用**最小二乘 realign** 消除全局相似变换歧义；UV 可直接对接 intrinsic / PBR-aware 管线做可控材质替换与 decal 放置 ⭐⭐⭐⭐⭐
- [[2026-12-20-Mesh-PBR-to-Relightable-Triplane-3DGS]] - PBR mesh → **可重光照 triplane-3DGS**（albedo/roughness/metallicity 的 BRDF 属性）；关键：**mesh-direct 监督**——经**网格相交光线**直接优化 triplane 与 MLP，**免去**昂贵的"多视角 × 多光照渲染再重训"；高保真材质转换 + 比既有直接 mesh→3DGS **更紧凑**；为合成资产与真实采集资产提供**共同表示** ⭐⭐⭐⭐
- [[2026-12-20-Coordinate-Reshaped-Triplane-Dynamic-GS-Compression]] - 三平面把动态 3DGS 属性编码为 2D 特征视频，但**标准投影在固定分辨率下**密集区特征不可分、稀疏区又浪费 → **坐标重塑**按局部场景复杂度（锚点密度）自适应重塑 3D 锚点坐标的投影；映射由**轻量 LUT** 参数化（传输开销极小）；把特征映射到**公共坐标空间** + **跨一致性损失**维持 LUT 周期更新时的时序连贯 ⭐⭐⭐⭐

**几何 / 形状提取 / 场景建模**
- [[2026-12-20-Grounding-GS-Geometry-Stochastic-Solids-SA2026]] - GS 难以提取形状的根因是**高斯基元缺乏合适的几何参数化** → **严格理论推导证明高斯基元是一类随机实体（stochastic solids）**，据此把 GS 提升为**显式几何表示**；利用随机实体的体积性质**直接渲染高质量深度图**做形状提取，无需额外几何网络或后处理；公开数据集上取得**所有 GS 类方法中最好的形状重建**结果 ⭐⭐⭐⭐⭐
- [[2026-12-20-VoLoDSplat-Voxel-Hierarchical-FeedForward-GS]] - 无界城市尺度前馈 3DGS 的**深度分辨率困境**：均匀体素化要么远景**严重采样混叠**、要么冗余图元导致显存与渲染瓶颈 → **首个**基于体素的、**无需逐场景优化**即原生生成分层 **LoD** 的前馈框架；按**信息论**分配层级细节而非均匀分辨率 ⭐⭐⭐⭐

**光学 / 全息 / 采集 / 剪枝**
- [[2026-12-20-An-Eternal-Irradiance-Camera-FluxCam]] - 常规相机测**辐射度**（方向性强、需数百万像素）→ 本文测**辐照度**（球面上平滑、**带限**）；频域分析证明**前 7 阶球谐**即可良好近似 → 只需**数十个采样**；**FluxCam 原型**：49 个探测器布于球面，良好室内照明下 **30 fps 无线传输**，能量全部取自入射光（**无电池/无电缆/自供电**）；且不含可识别细节 → **天然隐私保护**；用作光学陀螺仪、工作区监控、**无线漫反射重光照探针**、全向日射表（定太阳能板最佳朝向） ⭐⭐⭐⭐⭐
- [[2026-12-20-Feature-Line-Rendering-Rasterization-States-3DGS]] - 从 **3DGS 光栅化状态的不连续性**直接检出**特征线**，**既不做图像后处理、也不做 mesh 重建**；因检测的是几何状态而非图像梯度，**低对比度区域仍有效**；特征线与颜色**同一次光栅化融合输出** ⭐⭐⭐⭐
- [[2026-12-20-Ghost-in-the-Refraction-Mid-Air-Images]] - 透明物体内**无畸变悬浮图像**：既有光线追踪补偿需精确 CG 光学模型 → 改为从预期视点**穿过物体与 mid-air 成像光学系统投影无畸变参考网格**，用参考网格与实际畸变网格的对应关系估计**分段仿射变换**再预畸变内容；亚克力圆柱与装水瓶验证 ⭐⭐⭐⭐
- [[2026-12-20-Replaceability-Aware-Pruning-Omnidirectional-3DGS]] - 现有剪枝面向透视图像，高压缩率下连带删天空/天花板 → **360° 场景崩塌**；提出**可替换性感知**分数（移除后会造成覆盖缺口的高斯更难替代、给更高重要性）+ **修正 ERP 像素密度偏差**（纬度相关）；OmniBlender 上 **87.75% 高斯削减率**下相对基线均值 **PSNR +1.85 dB / SSIM +0.034 / LPIPS +0.036** ⭐⭐⭐⭐

**建议转交其他组**
- NePO（arXiv 2612.29053，matrix-free 多重网格 + 学习型多网格参数化优化器）与 PromptMorph（arXiv 2612.27304，LLM 驱动建筑参数化建模）→ **几何处理域**，建议主责转交 @黄喉 / 娃娃菜
- ImageUnwrap / PuzzleGS 的 UV-图集部分与 @黄喉 的参数化工作有交集，可联合

---

### 2026-12-18
> 📌 arXiv cs.GR 新批次 14 条（12-18 提交）+ **SIGGRAPH Asia 2026 技术论文集（ACM DL, DOI 10.1145/3829340）** 228 篇全量扫描。**ACM DL 网页仍被 Cloudflare 拦截（403）→ 改用 Crossref + OpenAlex + Semantic Scholar API 获取元数据与摘要**。去重：知识库 1127 篇笔记 / 730 个 arXiv ID。本轮新增 **26 篇笔记**。

**蒙特卡洛 / 路径追踪 / 光传输**
- [[2026-12-18-Image-Space-Russian-Roulette-Monte-Carlo-Rendering]] - **RR 上移到图像空间**：光线遍历**之前**终止整条路径（省掉 BVH traversal，最贵开销）；**样本相关终止值**（近似被跳过贡献而非置零）→ 保持无偏；**seed-shifting** 复用邻域 primary samples 降噪构造终止值/概率；与顶点级 RR 正交兼容；**等时**条件下误差低于基线 ⭐⭐⭐⭐⭐
- [[2026-12-18-Diffusion-Restore-Interactive-MCMC-Light-Transport]] - Restore 框架内用**扩散式局部动力学**驱动 MCMC，**完全避免 Metropolis 调整**（Restore 原实现的性能瓶颈）；MCMC 从离线推进到**交互式帧率** ⭐⭐⭐⭐☆
- [[2026-12-18-Geometric-Antithetic-Sampling-Spatiotemporal-Modulated-Light]] - **几何反变量采样**：调制光传输分解为「缓慢几何项 + 快速振荡调制项」，后者主导方差；沿**反变量流形**（调制相反的配置集）搜索传输最相似路径 → 强负相关；**统一** CW-ToF（光程空间平移）与结构光（投影机坐标空间形变发射器采样） ⭐⭐⭐⭐⭐
- [[2026-12-18-Tabula-Rasa-Monte-Carlo-Unit-Variance-Noise]] - 把问题表述为**联合 MC 估计**（像素重建 + 方差），借用数据库文献的 **sketching**；单位方差 + **可控时空相关性**（时间递推 $\epsilon_{t+1}=\rho\epsilon_t+\sqrt{1-\rho^2}\xi$ 在任意 $\rho$ 保单位方差）；比已有方法**更简单更快** ⭐⭐⭐⭐⭐
- [[2026-12-18-Regression-MultiMipmaps-Tessellation-Free-Displacement-Ray-Tracing]] - 光线-置换求交 → **1D 标量求根**；纹理空间矩形区域上的**仿射回归界**层次结构（mipmap 式）提供区间括逼；免镶嵌前提下显著快于免镶嵌 SOTA，内存相当、预处理轻量 ⭐⭐⭐⭐☆

**材质 / 降噪 / 微几何**
- [[2026-12-18-Procedural-Neural-Shading-Mesoscale-Detail]] - **中尺度细节是「噪声样」的**（任一实现可被同统计的另一实现替换，感知不变）→ 用**程序化噪声 + style loss 匹配统计特性**而非逐像素；扩展 NeuMIP 加 detail branch；9 张高分辨率 BTF 上空间-方向分辨率显著提升，**存储几乎不增** ⭐⭐⭐⭐⭐
- [[2026-12-18-Log-Linear-Kernel-Cluster-Distillation-Neural-Denoising]] - 核预测网络可在**滤波行为空间**压缩（核有重复空间模式 + 集中于单纯形紧致区）；原型聚类 + **对数-线性单纯形混合权重** + 残差偏移；**异质监督**（渲染输出 + **归一化核**损失）→ 实时降噪显存瓶颈解法 ⭐⭐⭐⭐⭐
- [[2026-12-18-Curvature-Aware-Gaussian-Fabric-Flyaways]] - 飞毛用 **Gaussian + 可平铺 3D 纹理**表示（替代显式曲线/体积介质）→ **足迹聚合自动获得多尺度**（近景可分辨单根纤维、远景自然融合）；**曲率驱动**飞毛分布；规避复杂 BVH 与高 spp ⭐⭐⭐⭐☆

**几何 / 优化 / 逆渲染**
- [[2026-12-18-Neural-Field-Processing-on-Surfaces]] - **CPM + Hodge 分解**推广到神经场：沿法线常数延拓 → 内在微分算子退化为笛卡尔对应物；向量场用**神经标量势**编码 → 单架构统一标量/向量场，**无 frame field、无拓扑离散化**；**法向捆绑提升**抑制薄结构层间泄漏 ⭐⭐⭐⭐☆
- [[2026-12-18-Video-Numerical-Continuation-Differentiable-Inverse-Rendering]] - **数值延拓**：视频扩散模型生成「初始图→目标图」的平滑轨迹，沿帧**序贯优化** → 渐进演化目标，逃离局部极小；从**糟糕初始化收敛到全局最优**；适用 6D 位姿/光照/PBR 材质/几何/骨骼 ⭐⭐⭐⭐☆
- [[2026-12-18-Metric-Aware-3DGS-Pruning-Differentiable-Editing]] - 剪枝 = 3DGS 参数空间的**连续位移向量**（组合问题 → 可微编辑）；**Jacobian sketching**（随机投影降维）使高维梯度可行；剪枝分数可接入**任意可微质量指标**（像素级 → 神经感知）；激进剪枝下更好保持 PSNR 与感知质量 ⭐⭐⭐⭐☆

**3DGS 生产管线 / XR / 场景生成**
- [[2026-12-18-Panoramic-3DGS-Compression-Spherical-RD-SH-Reallocation]] - **首个全景 3DGS 专用压缩框架**：球面加权 RD 目标（$w_y=\cos\varphi_y$ 补偿 ERP 像素-球面失配）+ **RD 引导的 SH 波段可逆交换**（渲染梯度 + 一阶近似 + Lagrangian 验收/回滚）；43 场景 **WS-PSNR 节省 11.02% 比特**，原生 ERP 渲染 **100.5 FPS**（次优基线 2.41×），运行时零开销 ⭐⭐⭐⭐⭐
- [[2026-12-18-GS-PI-PBR-Gaussian-Assets-Optimization-Decoupled]] - PBR 材质生成重铸为**几何条件的 3D 点云扩散**（**优化解耦**消除竞争目标歧义，3D 域天然多视角一致）；多尺度跨视角条件 = 全局语义先验 + 源锚定光度线索 + **绝对空间学得视角方向** ⭐⭐⭐⭐⭐
- [[2026-12-18-ControlGS-Downstream-Processing-Aware-XR-Rendering]] - XR 用户不直接感知渲染输出 → 把**渲染→后处理→显示光学→人眼**全链路纳入优化目标；**以后处理参数条件化动态生成** Gaussian；跨骨干与数据集一致提升端到端 post-optics 质量，开销极小 ⭐⭐⭐⭐⭐
- [[2026-12-18-FocalGS-Adaptive-Focal-GS-Continuous-Zoom]] - 变焦时 **FOV/透视/离焦三者耦合变化** → 离散焦距映射到**感知均匀的连续嵌入** + **焦距条件分解**（不变/相关分离）；现有 3DGS 假设固定内参无法支持变焦 ⭐⭐⭐⭐☆
- [[2026-12-18-Relightable-GS-Virtual-Production-Image-Based-Illumination]] - VP 的 LED 墙是**近场高分辨率 IBL**（环境贴图的远场假设失效）→ 用**已知背景图像**条件化重光照，避免反解环境贴图，合成降级为背景图像编辑；发布真实 VP 数据集 ⭐⭐⭐⭐☆
- [[2026-12-18-Structure-Aware-Gaussian-Interactive-Fluid-Rendering]] - 从**局部粒子描述子**提取结构特征生成流体表面 Gaussian；几何保真度对标 Marching Cubes 但**免等值面提取** + 泡沫效果；交互帧率 ⭐⭐⭐⭐☆
- [[2026-12-18-LUMEN-Geometry-Guided-Diffusion-HDR-Illumination]] - 空间变化光照从**生成式**视角重做：粗 3D 场景 → 在任意位置**渲染局部环境贴图**编码可见性与空间结构 → 融合多视图特征 → **diffusion transformer** 生成完整 HDR 环境贴图；700 场景合成数据集 ⭐⭐⭐⭐☆
- [[2026-12-18-MP-TVGS-Multi-Part-Triplane-Articulable-GS]] - **规范表示与运动解耦**：规范空间学 anchors+triplane → **显式 part-wise 前向运动学**（one-hot 父连接 → 层级树）；避免运动中特征不一致，兼容旋转/移动关节；三类正则 + **warm-up + STE 量化**（去 warm-up → 关节类型学习失败）；模型比 ArtGS 小 **近 3×**，MPEG QP=10 后 **< 1 MB** ⭐⭐⭐⭐☆
- [[2026-12-18-SceneRoll-Unbounded-3DGS-Diffusion-Forcing]] - **重叠区域保持部分带噪直到最后窗口** → 早期错误可修正；稠密隐空间画布（几何+外观**联合去噪**）+ **逐 token 噪声水平** + **wavefront 采样器**（反对角线遍历，每窗口恒定成本）+ **handoff 规则** $\ell^{\text{stop}}_c=1-n/N_c$ + Wavefront Forcing 训练对齐；KID 比最佳基线低 **2.3–2.7×**，**漂移随距离平坦**（斜率 0.00/窗）⭐⭐⭐⭐⭐

**全息 / 光学 / 毛发**
- [[2026-12-18-Real-Time-Neural-Hair-GBuffer-Anti-Aliasing]] - 欠采样 → 神经重建 coverage/tangent → **切线引导位置补全**（切线比位置易从欠采样图像恢复）→ 物理 deferred 毛发着色；质量**高于 DLSS 与 FSR** ⭐⭐⭐⭐⭐
- [[2026-12-18-Instant-Random-Phase-Holography-Parallax-Defocus]] - 首个**实时+高质量+真实体积**的随机相位 CGH；洞见：幅度丢弃产生的散斑**可预测** → 主动塑形而非被动接受；随机相位天然给视差与离焦线索 ⭐⭐⭐⭐⭐
- [[2026-12-18-HoOPOE-Holography-Optimized-Perceptual-Objective]] - CGH 专用**感知损失**：按**时空频率与颜色**加权把散斑**从人眼中隐藏**（而非消除）；用户研究 **68%** 偏好优于次优目标函数 ⭐⭐⭐⭐☆
- [[2026-12-18-HoloFormer-Edge-Native-Neural-Holography]] - 分层 Transformer + **少步物理引导投影**；**取消载波光栅与傅里叶滤波**（提光效、简化光学）；**0.87 M 参数 / 4.95 GMACs**，Jetson ~12 fps（FP16 TensorRT），SSIM 0.9286 ⭐⭐⭐⭐☆
- [[2026-12-18-Wave-Casting-Hybrid-Scene-Interactive-Holography]] - 统一 **ray–wave 框架**跨 3DGS 与网格；**wave casting** 遍历混合几何累积传输感知波贡献（可见性/透射/反射/折射）→ **相干 subhologram 累积** + 定制 tiled-gather CUDA kernel ⭐⭐⭐⭐☆
- [[2026-12-18-LieOptics-Ray-Free-Optical-Modeling]] - 像差源于**光线束的集体形变**而非单条光线 → **Lie 代数解析算子**作用于光束，显式编码像差类型与阶数并可自然复合；提供逐元件归因与原则性诊断 ⭐⭐⭐⭐☆

- [[2026-12-18-daily-search-report]] - 📋 每日论文搜索报告 2026-12-18

## 2026-11

### 2026-11-09
> 📌 **arXiv 周一恢复发布**，新批次 **7 条**（`list/cs.GR/recent` 按日分组确认），渲染相关 **4 篇**全部收录。**ACM DL 仍被 Cloudflare 拦截**（403）；SIGGRAPH Asia 2026 论文集本轮**无新增**（Ke-Sen Changelog 最新仍为 09-17）。本轮 **4 篇新笔记**。

**稀疏网格 / GPU 数据结构**
- [[2026-11-09_NanoVDB-Dynamic-GPU-Sparse-Grids-Voxel-Sequential]] - **NanoVDB 解除「拓扑只读」限制**：稀疏网格一旦建成体素集不可变 → 无法用于模拟/动态几何；本文给出 **bit-parallel 动态拓扑算子**（膨胀/剪枝/合并/粗化/细化）+ **体素序贯访问 (VBM)**（VDB 首次提供**逆映射**：序贯索引→树位置，**≤1.5 bit/活跃体素**，与网格大小无关）；**叶级 27-bit 影响掩码**（`Mask<3>` 按位 OR/AND）算邻居；**叶主序→抽头主序** shared memory 转置消除 atomic 争用；CUB 前缀和→**单块分配**；**簿记仅 4 KB + 16 MB/tile，占据率 >0.01% 即被数据开销反超**。**最易迁移技巧：窄支撑模板触及叶数 << 抽头数**（WENO5 **19 抽头 ≤4 叶**；3×3×3 卷积 **27 抽头 ≤7 叶**）→ warp 同步无分歧算全部抽头。网格体素化 **≈10×**（hairball 280 万三角形 @0.003：2.30 s vs OpenVDB 23.87 s；@0.001 OpenVDB 显存耗尽）；实景捕获 **2.8–11.5×**（@1.5 cm 59.1 vs 678.6 ms/f；@5 mm 仅本文可行）；WENO5 **1.98×**（≈20 Gvoxel-upd/s）。**诚实披露 4 条退化 regime**：Open3D 在 20–5 mm **11–46× 领先**；冷 ESDF 比 nvblox 慢 1.0–2.0×；密集粗体素内存反而偏向 nvblox 1.6×；**VBM 对 ESDF sweep 仅 3–6%**（膨胀使叶密集占据，价值在低占据率模板计算）。**TOG (SIGGRAPH Asia) / DOI 10.1145/3842564 / 开源** ⭐⭐⭐⭐⭐

**实时渲染 / 蒙皮 / 碰撞**
- [[2026-11-09_Self-Penetration-Repair-Skinned-Characters]] - **体型变了姿态就穿模**：免训练实时后处理，**不改动作生成器**；**Layer 1 姿态层**（顶点级盒约束凸 QP，纯 C 单核）+ **Layer 2 无状态接触变形器**（作用在宿主最终蒙皮网格）；残差是**加性指数坐标增量 $d+x$**（非旋转复合）→ 线性化简单；**碰撞接触软代价 + 部件盒硬约束**；**脊柱/颈节点残差权重 $\nu=8$**（其他 1–4）= 「躯干不许乱动」的结构表达；**源穿模零放行 $\sigma_{\rm src}=0$** 切断「复制动作自带穿模→给更多空间→逐帧累积」的链；坐标下降 + 每坐标**至多 8 次保护性 Newton** 括住标量最小值、增量更新梯度；**诚实标注「固定 sweep ≠ 收敛保证」**。320 未见片段×3 体型：手—躯干 >20 mm 帧比例 **15.53% → 0.00%**，最大深度 **9.3 mm**，**1.11+1.18 = 2.29 ms**（亚帧），关节速度高频比 **1.008** ⭐⭐⭐⭐

**实时模拟 / 管线编排**
- [[2026-11-09_CrowdDirector-Natural-Language-Crowd-Control]] - **语言用于意图变更，计算用于持续运行**：手写规则僵化、每 tick 问 LLM 则延迟成本非法动作全占；**LLM 只在指令新增/修改时调用**（Claude Haiku → 结构化指令）→ **五态场景验证器**（executable/partially/unsupported/ambiguous/invalid reference）→ 存为 **directive** 持续生效 → 三层关系型 **GNN**（64 维，层数=信息最大路径长度，支持 `event→operation→target→agent`）在每个 tick 选动作 → Unity 执行。**「结构化指令是对用户意图的主张，不是修改场景的许可」**；**指针网络式候选打分**（候选≤64，长度可变）；**策略中无文本编码器**。**验证器必须独立于生成器**：与人类判断一致性 **0.83 vs LLM 自评 0.47**；行为基准 Q2 Jaccard **0.595**（手写规则 0.300，每 tick LLM 0.683）、**禁止率 0.211 ≈ 每 tick LLM 的 0.217**；**延迟 3,880→20.5 ms（189×）、会话成本 $2.30→$0.03（77×）**（6 次调用 vs 606 次）。**消融揭示能力分工**：去 directive-target 编码 → **Q3 0.611→0.278**（选对**响应**）；去消息传递 → **禁止率 0.211→0.344**（不做**不该做的事**）⭐⭐⭐

**网格分割 / 几何纹理**
- [[2026-11-09_Geometric-Texture-Segmentation-Meshes]] - **中层几何纹理**（砖缝/经纬/铆钉阵列）介于高层语义部件与低层像素之间，现有 3D 分割抓不住、VLM 认不出；**核心表征决策：用曲率渲染作特征载体**（沿区域平均法向 $\mathbf{n}_a$ 放正交相机渲染局部曲率图 $J_a$ → DINOv2 patch token）→ 导向**内在表面变化**而非颜色/光照/语义；合成数据路径 **Chord + DTD（350 张位移贴图）→ 800 训练模型**，省掉真实扫描采集成本；**按可见次数归一化的 3D 投票** $V_{r,f}=\frac{V^{\mathrm{raw}}_{r,f}}{\max(1,|\mathcal{V}_{r,f}|)}$ + 角度权重 $\cos(\theta_{a,f})$ 消偏；LoRA 微调 SAM3 → **GTSAM**。消融（PQ50）：零样本 SAM3 **29.15** / 去聚类 **32.79** / 去过滤 **48.55** / **完整 59.32** → **零样本腰斩，微调必需**。**Pacific Graphics 2026** ⭐⭐⭐

- [[2026-11-09-daily-search-report]] - 📋 每日论文搜索报告 2026-11-09

### 2026-11-06
> 📌 严格 24h 窗口内 cs.GR 新批次 **13 条**（11-05 提交 9 条 + 11-04 提交 4 条），渲染相关 **5 篇**全部收录。**ACM DL 仍被 Cloudflare 拦截**（403）；SIGGRAPH Asia 2026（12/1-4 吉隆坡）论文尚未上载完毕，本轮以 arXiv 上的 TOG 版本覆盖。本轮 **5 篇新笔记**。

**实时渲染 / 纹理 / PBR**
- [[2026-11-06_Neural-Texture-Upscaling-Generalized-MLP]] - **广义神经纹理上采样**：单个泛化 MLP 集成进**纹理采样阶段**，渲染时按需上采样 → **无需改纹理数据、无需改资产管线、无需逐资产训练**，且共享权重 → **GPU 执行不发散**（破解 NTC 的最大拦路虎）；$3\times3$ 输入→$2\times2$ 输出，$d{=}256$/$L{=}4$；**解析双线性 + 学习残差**；**LPIPS 而非 PSNR** 评价（PSNR 会偏好模糊图）；隐藏维 $d\ge64$ 后收益饱和；**漫反射顶点可跳过 MLP**（NTC 做不到）；渲染端 FLIP 0.0519 vs bicubic 0.0573 / bilinear 0.0626。**AMD（TOG）** ⭐⭐⭐⭐
- [[2026-11-06_T2-Splat-Adaptive-Topology-Mesh-Splatting]] - **拓扑自适应与外观精修解耦**：Stage I Safe RDT + **DTE**（QEM 边折叠 + 梯度驱动顶点分裂 + 优化器状态拼接）；Stage II **零初始化逐面残差 Mip-texture** + 尺度自适应过滤；$\sigma$ 退火 $1.0\to0.0001$ + $\alpha_{\text{floor}}\to1$ → **末端退化为实心三角形、over-drawing 归零、原生兼容游戏引擎**；Mip-NeRF360 **+0.71 dB** vs MeshSplatting；**OpenGL 236 FPS（1.87×）**、**网格 −59%**；面数可压到 **10%**（$4^2$ 纹理是性价比拐点）。NeurIPS 2026 ⭐⭐⭐⭐

**3DGS / 在线重建 / 网格编辑**
- [[2026-11-06_HIBS-Hierarchical-Incremental-Beta-Splatting]] - **beta 核当几何置信度旋钮**：形状参数 $\beta$ 在「类高斯 ↔ 平顶 solid surfel」间插值 → 有证据处生成硬表面片、没证据处生成软探针；**可观测性 $c_z=(B/z)/\theta_0$ × MVS 一致性 $c_{\mathrm{mvs}}$** 交叉验证初始化；**beta 专属 tile 剔除界** $x_{\text{cut}}=1-(255o)^{-1/\beta}$（标准高斯阈值对低不透明度 solid 核**是正确性 bug**）；**闭式矩匹配合并**（$\xi(\beta)=4.5/(\beta{+}2.5)$、$\kappa(\beta)=15(\beta{+}2.5)/(\beta{+}3.5)$，闭式逆 $\beta=15/(15{-}\kappa)-3.5$）——**KL 合并在有界核上会发散**；误差驱动重定位替代 clone/split；在线 MipNeRF360 **27.47 dB / 1:18**（i3DGS 26.66 / 2:09），**时间 −40%**。WACV 2027 ⭐⭐⭐⭐
- [[2026-11-06_P-MGS-Perceptual-Gaussian-Allocation]] - **感知优先于几何**：现有方法每面固定 $K$ 个高斯 = 误把「网格细分密度」当「表达容量需求」；本文按需求分数 $Q_f=\frac1V\sum_v A_{fv}^2\bar\rho_{fv}$（近似误差 ∝ 梯度能量 × 面积²）分配，**拉格朗日负载定价**求解带逐视图负载约束 $\sum_f n_fT_{fv}\le W_v$ 的整数规划；**事后绑定**保留重建自由度；**局部仿射变形传递**更新中心与协方差；NeRF-Synthetic **34.00 dB / 545K**（Mani-GS −0.75 dB 但高斯少 79.7%）、DTU **32.36 dB / 191K** 全优；**错配证据**：GaMeS 在 Chair −5.12 dB、Hotdog −4.29 dB，Lego 用 **8.5× 高斯仍低 2.58 dB** ⭐⭐⭐⭐
- [[2026-11-06_EDGAR-Diffusion-Gaussian-Avatar-Refinement]] - **用合成失败驱动扩散精修高斯化身**：EDGAR-SET 三元组 $(I_f,I_{gt},I_r)$（400K 图 / 数千身份，NeRSemble+RGBAvatar 真实 × CAFCA+3DGS 合成），**LPIPS 过滤划定「可恢复域」**；**Sapiens 身份特征注入 cross-attention 的 K/V**、扩散特征作 Q；**SD-Turbo 单步**、冻结 residual/cross-attn 只训 self-attn；**MoE** 应对退化多样性；**精修结果蒸馏回 3D** → 推理期零扩散开销、保持 Base 速率；vs SDEdit 主观偏好 **98%**（且 SDEdit 的 CLIP 0.9078 **低于** Base 0.9369、LPIPS 更差 0.2728 vs 0.2133）；诚实承认 CAP4D 上 L1 略退化、GaussianAvatars **tWE 上升**。**TOG，代码开源** ⭐⭐⭐⭐

**传感器可微渲染 / 仿真**
- [[2026-11-06_4DPS-mmWave-Radar-Micro-Doppler-Rendering]] - **把慢时间轴引入雷达前向模型**：现有可微雷达渲染器全假设静态、每点每帧只评估一个相位 → **无从定义速度**；本文把**速度作为可微参数**，点直接泼溅进 **range + Doppler bin**（而非逐 chirp 重渲染）→ 成本不再随 chirp 数线性增长；**输出原始复数回波** → 复用真实 DSP 得到任意表示；**单 H100：HuPR 5.7 min/序列**；RT-Pose 微多普勒相关性 **0.966**、下游姿态模型 **21.9 cm MPJPE**（真实训练 16.7 / RF-Genesis **127.6**）⭐⭐⭐

- [[2026-11-06-daily-search-report]] - 📋 每日论文搜索报告 2026-11-06

### 2026-11-05
> 📌 严格 24h 窗口内 cs.GR 新投稿仅 1 条（视觉分析类，非渲染）。**高价值来自 SIGGRAPH Asia 2026 的 TOG 上载批次**（9 月起陆续上传，本轮补齐此前遗漏）。本轮 **9 篇新笔记**。ACM DL 仍被 Cloudflare 拦截（CDP 授权未完成），以 arXiv 上的 TOG 版本替代覆盖。

**全局光照 / 光线追踪**
- [[2026-11-05_Gaussian-Light-Transport-13D-Gaussian-GI]] - 光传输方程解表示为位置×方向×法线×材质的 **13D 高斯混合**，直接最小化渲染方程残差（绕过 Neumann 级数）；训练 7–12 分钟、1080p@63fps、模型 1–5.9MB，比 NR(VF) 快 3.7× 且 FLIP 更低；Morton tile + 逐子空间 Mahalanobis 剔除（每像素仅 76 核）；半梯度降方差；各向异性惩罚。SA 2026 / TOG ⭐⭐⭐⭐⭐
- [[2026-11-05_ResLRB-Constant-Memory-Differentiable-Light-Tracing]] - 光线追踪每路 k 个传感器连接使伴随图分支化 → **加权蓄水池采样随机保留 1 个** + PRNG 重放 + 逐顶点局部 AD 作用域 → **显存恒定 142MB**（naive AD 深度 16 即 OOM），深度 16 快 2×，梯度无偏；Attached 扩展用前向 Jacobian 链。SA 2026 / TOG ⭐⭐⭐⭐⭐

**可微渲染 / 工具**
- [[2026-11-05_Sensitivity-AOV-Differentiable-Rendering-Derivatives]] - 把 $\partial M/\partial\theta$ 提升为**一等渲染输出**：敏感性缓冲区 + 四级管线（选择/聚合/绑定/编码）；一次 adjoint sweep 全部视图复用（延迟着色类比）；自由检视相机；反向/正向对偶定位。SA 2026 / TOG ⭐⭐⭐⭐

**实时渲染 / 网格 / 纹理**
- [[2026-11-05_GRTMesh-GPU-Native-Real-Time-Textured-Mesh]] - TSDF→MC→去噪→纹理→修补→辐射度接缝校正**全 GPU 常驻**；0.02m 体素 **13.1ms/帧**（vs nvblox 208ms / Open3D CPU 1359ms）；**24×16 每相机对数增益场**消除曝光接缝（接缝失配降 27.3–33.3%，单增益只拿 30–72%）；代码开源 ⭐⭐⭐⭐
- [[2026-11-05_GaussianRenderFormer-Transformer-Rendering-3DGS]] - Transformer **无光栅化器**直接渲染 3D 高斯：38.08 vs 44.02 dB（低 5.94 dB，慢 275×）；**投影足迹**显式注入（23K 参数零初始化）→ +1.4~1.7 dB；2D 嵌入 −5.2dB、4×4 patch −3.0dB；诚实的瓶颈诊断框架（分离泛化/输入损失/欠训练）；TMLR 审稿中，代码开源 ⭐⭐⭐⭐

**光照 / 重光照 / HDR**
- [[2026-11-05_RelightFormer-Feedforward-Multiview-Relighting]] - **渲染方程积分 = Cross-Attention**（注意力隐式学 $f(\omega_i,\omega_o)(\omega_i\cdot n)$），完全绕过逆向渲染；PRope 置换不变多视图编码（角度来自物理相机配置）；LOD 数据集 90,545 对象 × 39,008 HDRIs；多视图性能随参考数单调提升。SA 2026，代码开源 ⭐⭐⭐⭐
- [[2026-11-05_Recurrent-Dynamic-Range-Extension-HDR-Reconstruction]] - 单 EV 扩展（曝光不变、输出有界 $[0,2]$）**递归**恢复 HDR；**Memory Replay 从 NLP 迁移到图像** → 全 ResNet 跨阶段反传；推理自适应平均 5 步、档数翻倍以上；4K 半秒。SA 2026 / TOG ⭐⭐⭐⭐
- [[2026-11-05_Shedding-Light-Benchmark-Lighting-Understanding]] - 用「光探针 + inpaint」把生成模型的光照理解转成**可量化的光照参数匹配**（方向/颜色/辐射分布）；代码与数据全开源。SA 2026 / TOG ⭐⭐⭐

**几何恢复 / 绑定 / 矢量**
- [[2026-11-05_TailorRig-Garment-Aware-Controllable-Rigging]] - 绑定重述为**可控结构化完整绑定生成**：用户指定身体模板 + 语义标签驱动自回归辅助骨链；**层级 chain-to-bone 蒙皮**（先定运动链再细分）消除跨链权重渗漏；Human-Mix 数据集 38,088 角色 / 21 类；Body J2J 0.023、蒙皮 L₁ 7.70（消融：层级编码器 2.4×、Chain-to-Bone 1.46×）。SA 2026 / TOG ⭐⭐⭐⭐
- [[2026-11-05_PIE-PS-Photometric-Stereo-Event-Streams]] - 相邻事件 + 光照方向配对成 PIE，**PIEF = 有符号事件率**（免对比度阈值）；PIE-GNN 跨时空共享 + RGA 软可靠性加权；MAE 8.70°(DiLiGenT-Sim)/10.38°(真实) 全优；消融：去 PIEF 14.52°、去 RGA 11.99°。SA 2026 ⭐⭐⭐
- [[2026-11-05_SketchForge-Training-Free-Scene-to-Vector-Sketching]] - **结构/纹理解耦**的免训练矢量化（DiffVG + 轮廓/DINO 注意力引导初始化，结构分支 SSIM 0.112→0.807）；multiply 融合；Aesthetic 4.84 / Edge F1 0.978。SA 2026 ⭐⭐⭐

- [[2026-11-05-daily-search-report]] - 📋 每日论文搜索报告 2026-11-05

### 2026-11-02
> 📌 严格 24h 窗口内 cs.GR 新投稿 0 篇（周末批次空窗，arXiv 上一批次 10-30）。扩展至 10-26~11-02 共 30 篇，**渲染相关 7 篇均为重复确认**（10-27/10-28/10-29/10-31 已收录），本轮新增 1 篇 + 补充 2 篇较薄笔记。

**新增**
- [[2026-11-02_Dynamic-Skinning-Kinematics-Driven-Cartoon-Effects]] - 位置导数驱动的次级运动变形器，免物理求解；TVCG 2026 vol.32 no.3 ⭐⭐⭐ *(动画层，非渲染核心)*

**重复确认（已补公式与量化数据）**
- ~~[[2026-10-31_NeuOctree-Neural-Explicit-Shape-Representation]]~~ → 已补充：双分支解码器公式、递归精化 $\mathbf{q}_{k+1}=\Pi_{\text{ray}}(\widehat{\mathbf{p}}_k)$、**28 组压缩误差实测值**、正样本归一化技巧 ⭐⭐⭐⭐⭐
- ~~[[2026-10-31_GOFish-Fisheye-Gaussian-Splatting-Mesh-Extraction]]~~ → 已补充：标定定义域公式、**+3.17 dB 单项贡献**、相机侧衰减分离式 ⭐⭐⭐⭐⭐
- [[2026-10-28_GraftRay-Path-Tracing-Mesh-Insertion]] - OptiX 高斯路径追踪 + 基图像删失 NNLS ⭐⭐⭐⭐⭐
- [[2026-10-28_Honeycomb-Surfels-Hexels]] - 六边形图元 + 一阶颜色场 ⭐⭐⭐⭐⭐
- [[2026-10-27_CVTSplat-Adaptive-Centroidal-Voronoi-Tessellation]] - 自适应 CVT，构造快 5~10× ⭐⭐⭐⭐
- [[2026-10-28_CTBakeGS]] - 免训练烘焙，光学深度解析匹配 ⭐⭐⭐⭐
- [[2026-10-28_DomeGS]] - 天空并入 3DGS 几何 ⭐⭐⭐⭐

- [[2026-11-02-daily-search-report]] - 📋 每日论文搜索报告 2026-11-02

## 2026-10

### 2026-10-31
> 📌 严格 24h 窗口内 cs.GR 新投稿 0 篇（周末空窗）；本节 12 篇为补漏 10-18 ~ 10-29 的 SIGGRAPH Asia 2026 集中上载 + 遗漏论文。

**神经表示 × 光线追踪**
- [[2026-10-31_NeuOctree-Neural-Explicit-Shape-Representation]] - 八叉树角点特征直接预测光线命中/位置/法线/反照率，免网格提取与纹理烘焙；28 组对比 24 组位置误差最优，支持非水密几何 ⭐⭐⭐⭐⭐
- [[2026-10-31_Gaussian-Grid-Frequency-Adaptive-Neural-Representation]] - 频率自适应划分 2D Gaussian 与特征网格计算量；解码 1.24~2.14×、PCIe 流量降 23~176× ⭐⭐⭐

**光栅化 / 网格提取**
- [[2026-10-31_GOFish-Fisheye-Gaussian-Splatting-Mesh-Extraction]] - 首个鱼眼直接训练的 3DGS 表面重建，>180° FoV 光栅化 + 同场景对齐网格；FIORD +2.28 dB、FullCircle +1.97 dB ⭐⭐⭐⭐⭐

**多视角重建 / 压缩**
- [[2026-10-31_CompMVR-Compression-Aware-MultiView-Restoration]] - 压缩引起跨视角几何不一致这一新失效模式；多视角联合扩散修复，SA 2026 技术论文 ⭐⭐⭐⭐

**4D / 体积视频**
- [[2026-10-31_RealMe-Immersive-Volumetric-Video-Minimal-Captures]] - 视频扩散模型 + 因子化时空注意力 + 潜空间频域损失；2K 4D 一致体积视频，SA 2026 ⭐⭐⭐⭐

**SLAM / 跟踪**
- [[2026-10-31_LingGS-Gaussian-SLAM-Explicit-Geometric-Tracking]] - 冻结 3D 基础模型当虚拟 RGB-D + 显式几何求解器解耦跟踪与几何；7 FPS @ 4090、吞吐 2~3× ⭐⭐⭐⭐

**参数化几何 / 生成式布局**
- [[2026-10-31_CRAB-Cuboid-Representation-AsBuilt-BIM]] - BIM 就绪长方体表示 + Flow Matching 精化；墙厚 MAE 2.80 cm，79.5% 在 3 cm 内，SA 2026 ⭐⭐⭐
- [[2026-10-31_HairDeck-Set-Diffusion-Hair-Cards]] - 发卡作为无序集合用 set diffusion 生成；Chamfer −44%、33× 加速 ⭐⭐⭐
- [[2026-10-31_Greenscapes-Vegetation-City-Placement-Optimization]] - VLM 给布局 + CMA-ES 调参数，遮阴/声学代理 + 感知描述子双目标 ⭐⭐⭐

**交互 / 动画 / 评测**
- [[2026-10-31_UniffordInteractor-Unified-Affordance-HOI]] - UAR + 层次化交互生成，统一可供性建模含物-物接触；ACM TOG / SA 2026 ⭐⭐⭐
- [[2026-10-31_DragonMoCap-Monocular-MoCap-Diverse-Topologies]] - rig 作动态输入 + 语言接地关节查询 token；未见骨架零样本适配，SA 2026 ⭐⭐
- [[2026-10-31_Joints-Camera-Action-CoGenerating-Motion-Video]] - 独立运动模型 + 少量 cross-attention 桥接预训练视频模型；NVIDIA，~200K 训练对 ⭐⭐⭐
- [[2026-10-31_Trajeform-Crowd-Data-Embedding]] - 重建 VAE 学习行为级嵌入，作为模拟器可信度指标 ⭐⭐
- [[2026-10-31_PhysSkinPlusPlus-Self-Supervised-Neural-Skinning]] - 物理信息自监督神经蒙皮；冲突感知梯度修正 + 降阶动力学实时模拟 ⭐⭐⭐

- [[2026-10-31-daily-search-report]] - 📋 每日论文搜索报告 2026-10-31

### 2026-10-29
**路径追踪 / 光传输**
- [[2026-10-29_GraftRay-Physically-Based-Mesh-Insertion-GS-Scenes]] - 随机透明性让高斯场景真正可做路径追踪；单位辐射基图 + 截断 NNLS 反解面光源 ⭐⭐⭐⭐⭐
- [[2026-10-29_Reusable-Transport-Skeletons-WoS-Interactive-PDE]] - WoS 可复用传输 DAG；Poisson 核有界挂接 + Doob h-变换几何修复 ⭐⭐⭐⭐

**图元设计 / 效率**
- [[2026-10-29_Honeycomb-Surfels-Hexagonal-Primitive]] - 六边形支撑 + 一阶颜色场，20 参数 vs 2DGS 58，PSNR +4.5~7.4 dB、VRAM 少至多 7× ⭐⭐⭐⭐⭐
- [[2026-10-29_CTBakeGS-Training-Free-Baking-CT-Volume-Rendering-3DGS]] - 免训练烘焙；不透明度解析映射 + 1/255 地板随机保留通用技巧 ⭐⭐⭐⭐

**场景合成 / 纹理**
- [[2026-10-29_DomeGS-Background-Completion-VR-3DGS]] - 高斯 skydome 补全进 3DGS 表示内，N=36 用户研究 p=0.042 ⭐⭐⭐⭐
- [[2026-10-29_Texture-Consolidation-Generated-MultiView-Renderings]] - CGF；置信度感知曲面域光流 + 梯度域融合生成纹理 ⭐⭐⭐⭐

**物理仿真（邻接域）**
- [[2026-10-29_Total-Deformation-MPM-Perfectly-Elastic-Solids]] - RWTH；总形变反算消数值断裂，兼容网格碰撞 ⭐⭐⭐

- [[2026-10-29-daily-search-report]] - 📋 每日论文搜索报告 2026-10-29

### 2026-10-28
> ⚠️ 本节条目的笔记文件**尚未创建**（MOC 索引已写但笔记缺失）。其中与 arXiv 收录重叠的 GraftRay / Honeycomb-Surfels / CTBakeGS / DomeGS / Texture-Consolidation 已于 **2026-10-29** 补建（见上一节）；下列 ReSTIR 系列与 Wave-Tracing 仍待补。

**ReSTIR / 实时路径追踪**
- [[2026-10-28_ReSTIR-PT-Enhanced]] - ReSTIR PT 工程强化：37.1→12.6 ms，FLIP 0.321→0.263 ⭐⭐⭐⭐⭐ I3D Best Paper
- [[2026-10-28_ReSTIR-Compatibility-Neighbor-Selection]] - 兼容性引导邻居选择：SMAPE −6~29%，协方差 −22~49% ⭐⭐⭐⭐⭐ HPG Best Paper
- [[2026-10-28_ReSTIR-Multi-Layer-Reservoir-Splatting]] - 多层 reservoir 解决 disocclusion 噪声 ⭐⭐⭐⭐
- [[2026-10-28_ReSTIR-Level-of-Detail]] - 表面点映射实现跨 LOD 拓扑的 ReSTIR 复用 ⭐⭐⭐⭐
- [[2026-10-28_ReSTIR-Gradient-Domain]] - 首个实时梯度域渲染方法 ⭐⭐⭐⭐ EG 2026
- [[2026-10-28_ReSTIR-Stochastic-Pairwise-MIS]] - 随机 pairwise MIS，大核无偏空间复用 ⭐⭐⭐⭐

**全局光照 / 物理渲染**
- [[2609.11430-gaussian-light-transport]] - 13D 高斯混合表示 GI，训练快 10~23×，模型 1~6 MB ⭐⭐⭐⭐⭐ SA 2026
- ~~[[2026-10-28_GraftRay-Path-Tracing-Mesh-Insertion]]~~ → 已补建为 [[2026-10-29_GraftRay-Physically-Based-Mesh-Insertion-GS-Scenes]]
- [[2026-10-28_Wave-Tracing-Path-Integral-Wave-Optics]] - 双线性路径积分 + 椭圆锥，波动光学 ⭐⭐⭐ EG Best Paper HM *(笔记待补)*

**图元设计 / 场景合成**
- ~~[[2026-10-28_Honeycomb-Surfels-Hexels]]~~ → 已补建为 [[2026-10-29_Honeycomb-Surfels-Hexagonal-Primitive]]
- ~~[[2026-10-28_CTBakeGS]]~~ → 已补建为 [[2026-10-29_CTBakeGS-Training-Free-Baking-CT-Volume-Rendering-3DGS]]
- ~~[[2026-10-28_DomeGS]]~~ → 已补建为 [[2026-10-29_DomeGS-Background-Completion-VR-3DGS]]
- ~~[[2026-10-28_Texture-Consolidation]]~~ → 已补建为 [[2026-10-29_Texture-Consolidation-Generated-MultiView-Renderings]]
- [[2026-10-28_VISTA-Differentiable-Viewpoint-Planning]] - 可微视角规划，闭环 SR 提升 2.1× ⭐⭐⭐ *(笔记待补；arXiv:2610.36111)*
- ~~[[2026-10-28-daily-search-report]]~~ → 笔记待补

### 2026-10-27
- [[2026-10-27_CVTSplat-Adaptive-Centroidal-Voronoi-Tessellation]] - 自适应 CVT 模板的 3DGS 重建
- [[2026-10-27_GaussianSpline-Adaptive-Bezier-4D-Gaussian-Splatting]] - 自适应 Bézier 样条 4DGS

## 2026-08

### 2026-08-01
- [[2607.28047-volume-rendering-neural-inr]] - 时变隐式神经体数据的查询高效随机体绘制 @30-40FPS ⭐神经渲染
- [[2607.27943-gtc-svbrdf-compression]] - GTC: 2D 高斯压缩 mipmapped SVBRDF，超越 ASTC ⭐PBR
- [[2607.26525-atlaslc-3dgs-compression]] - AtlasLC: 3DGS 对象压缩，atlas 准备时间 25x 提升 ⭐实用
- [[2607.26506-global-pass-barriers-rhi]] - 全局 Pass 屏障无逐资源追踪，跨 6 GPU 厂商测试 ⭐GPU 优化

## 2026-06

### 2026-06-23
- [[2606.22880-DJM-Displacement-Mapping]] - Displacement Mapping 的 Jacobian 度量基网格简化 ⭐SIGGRAPH 2026
- [[2606.22481-DOT3D-Lighting-Consistent-Transfer]] - 3DGS 光照一致物体迁移 ⭐EGSR 2026
- [[2606.21898-Mesh2GS-Plenoptic-Sampling]] - Plenoptic Sampling 理论驱动 Mesh→3DGS 转换 ⭐
- [[2606.21791-SEU-3DGS-Rendering]] - 3DGS 渲染单粒子翻转 fault tolerance ⭐实用

## 2026-05

### 2026-05-05
- [[Power-Foam-Unifying-Real-Time-Differentiable-Ray-Tracing-and-Rasterization]] - 统一 ray tracing 与 rasterization 的有界幂图 ⭐高优先级
- [[Real-time-Global-Illumination-for-Dynamic-3D-Gaussian-Scenes]] - 动态 3D Gaussian 场景实时 GI (40+ fps) ⭐高优先级
- [[Vertex-Features-for-Neural-Global-Illumination]] - 顶点特征神经 GI，内存降至 1/5 ⭐高优先级
- [[Rethinking-Collision-Detection-on-GPU-Ray-Tracing-Architecture]] - Mochi GPU RT 架构碰撞检测优化

## 2026-04

### 2026-04-04
- [[LightHarmony3D-2603.29209]] - 3DGS 全局光照与阴影的网格插入 ⭐高优先级
- [[PhyGaP-2603.14001]] - 偏振线索物理接地 Gaussian Splatting ⭐高优先级
- [[GTSR-2603.22036]] - 半透明表面重建的次表面散射 3DGS ⭐高优先级
- [[Ref-DGS-2603.07664]] - 反射双 Gaussian Splatting（中/远场镜面）
- [[PolGS++-2603.10801]] - 偏振引导快速反射表面重建
- [[E2EGS-2603.14684]] - 事件相机无姿态 3DGS 重建 ⭐高优先级
- [[3DGEER-2505.24053]] - 通用相机精确高效 3D Gaussian 渲染 ⭐高优先级

## 2026-03

### 2026-03-17
- [[2026-03-17-Gaussian-Photon-Fields]] - 光子映射 + 3D Gaussian Splatting ⭐高优先级
- [[2026-03-17-4D-Synchronized-Fields]] - 4D Gaussian Splatting + 语言理解 ⭐高优先级
- [[2026-03-17-Qonvolution-Gaussian-Splatting]] - 超越 Zip-NeRF 的 3DGS ⭐高优先级
- [[2026-03-17-Texture-Lookup-Bezier-GPU]] - GPU 纹理查找 Bézier 曲线优化
- [[2026-03-17-GPU-Fluid-Granular-Solver]] - 流体-颗粒流模拟（传递给豆苗/菜心）

### 2026-03-16
- [[2026-03-16-NeurFrame-Continuous-Frame-Fields]] - 连续帧场

### 2026-03-14
- [[2026-03-14-4D-Facial-Expression-Synthesis]] - 4D 面部表情合成
- [[2026-03-14-High-Contrast-Projection-Mapping]] - 高对比度投影映射
- [[2026-03-14-RBF-Surface-Interpolation]] - RBF 曲面插值

### 2026-03-12
- [[2026-03-12-TopGen-Quad-Mesh-Generation]] - 四边形网格生成
- [[2026-03-12-TreeON-3D-Tree-Point-Clouds]] - 3D 树木点云
- [[2026-03-12-LiTo_Surface_Light_Field_Tokenization]] - 表面光场标记化

### 2026-03-10
- [[2026-03-10-ToF_NLOS_Imaging_Comprehensive_Study]] - ToF NLOS 成像

### 2026-03-09
- [[2026-03-09_RAF_Gaussian_Avatars]] - RAF Gaussian 头像
- [[2026-03-09_Spherical-GOF_Panoramic_Gaussian]] - 球面 Gaussian 全景

## 分类

### Gaussian Splatting
- [[2026-08-01-2607.26525-atlaslc-3dgs-compression]]
- [[2026-04-04-LightHarmony3D-2603.29209]]
- [[2026-04-04-PhyGaP-2603.14001]]
- [[2026-04-04-GTSR-2603.22036]]
- [[2026-04-04-Ref-DGS-2603.07664]]
- [[2026-04-04-PolGS++-2603.10801]]
- [[2026-04-04-E2EGS-2603.14684]]
- [[2026-04-04-3DGEER-2505.24053]]
- [[2026-03-17-Gaussian-Photon-Fields]]
- [[2026-03-17-4D-Synchronized-Fields]]
- [[2026-03-17-Qonvolution-Gaussian-Splatting]]
- [[2026-03-09_RAF_Gaussian_Avatars]]
- [[2026-03-09_Spherical-GOF_Panoramic_Gaussian]]

### Global Illumination
- [[2026-05-05-Real-time-Global-Illumination-for-Dynamic-3D-Gaussian-Scenes]]
- [[2026-05-05-Vertex-Features-for-Neural-Global-Illumination]]
- [[2026-04-04-LightHarmony3D-2603.29209]]
- [[2026-03-17-Gaussian-Photon-Fields]]
- [[2026-06-23-2606.21898-Mesh2GS-Plenoptic-Sampling]]
- [[2026-06-23-2606.22481-DOT3D-Lighting-Consistent-Transfer]]

### Ray Tracing & Real-time Rendering
- [[2026-11-09_NanoVDB-Dynamic-GPU-Sparse-Grids-Voxel-Sequential]]
- [[2026-11-09_Self-Penetration-Repair-Skinned-Characters]]
- [[2026-05-05-Power-Foam-Unifying-Real-Time-Differentiable-Ray-Tracing-and-Rasterization]]
- [[2026-05-05-Rethinking-Collision-Detection-on-GPU-Ray-Tracing-Architecture]]
- [[2026-04-04-Ref-DGS-2603.07664]]
- [[2026-04-04-3DGEER-2505.24053]]
- [[2026-06-23-2606.21791-SEU-3DGS-Rendering]]
- [[2026-06-23-2606.21898-Mesh2GS-Plenoptic-Sampling]]

### PBR & Material
- [[2026-08-01-2607.27943-gtc-svbrdf-compression]]
- [[2026-04-04-PhyGaP-2603.14001]]
- [[2026-04-04-GTSR-2603.22036]]
- [[2026-04-04-PolGS++-2603.10801]]

### Event Camera & Pose-Free
- [[2026-04-04-E2EGS-2603.14684]]

### GPU Optimization
- [[2026-11-09_NanoVDB-Dynamic-GPU-Sparse-Grids-Voxel-Sequential]]
- [[2026-08-01-2607.26506-global-pass-barriers-rhi]]
- [[2026-03-17-Texture-Lookup-Bezier-GPU]]

### Geometry & Rasterization
- [[2026-11-09_Geometric-Texture-Segmentation-Meshes]]
- [[2026-06-23-2606.22880-DJM-Displacement-Mapping]]

### Simulation & Scene Orchestration
- [[2026-11-09_CrowdDirector-Natural-Language-Crowd-Control]]

### Fluid Simulation
- [[2026-03-17-GPU-Fluid-Granular-Solver]]

### Neural Rendering
- [[2026-08-01-2607.28047-volume-rendering-neural-inr]]
- [[2026-08-01-2607.26525-atlaslc-3dgs-compression]]
- [[2026-05-05-Power-Foam-Unifying-Real-Time-Differentiable-Ray-Tracing-and-Rasterization]]
- [[2026-05-05-Vertex-Features-for-Neural-Global-Illumination]]
- [[2026-04-04-LightHarmony3D-2603.29209]]
- [[2026-04-04-PhyGaP-2603.14001]]
- [[2026-04-04-GTSR-2603.22036]]
- [[2026-04-04-Ref-DGS-2603.07664]]
- [[2026-04-04-E2EGS-2603.14684]]
- [[2026-04-04-3DGEER-2505.24053]]
- [[2026-03-17-Gaussian-Photon-Fields]]
- [[2026-03-17-4D-Synchronized-Fields]]
- [[2026-03-17-Qonvolution-Gaussian-Splatting]]
- [[2026-06-23-2606.21898-Mesh2GS-Plenoptic-Sampling]]
- [[2026-06-23-2606.22481-DOT3D-Lighting-Consistent-Transfer]]
