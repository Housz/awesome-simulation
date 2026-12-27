# 碰撞、接触与摩擦

[English](en/contact.md) · [首页](../README.md) · [研究地图](../README.md#研究地图) · [问题索引](#问题索引) · [教材、课程与综述](#教材课程与综述) · [实现与数据集](#实现与数据集) · [评价](#评价) · [研究者与团队](people.md)

[碰撞检测与接触响应](#碰撞检测与接触响应) · [连续碰撞检测](#连续碰撞检测) · [响应模型](#响应模型) · [多接触与初始相交](#多接触与初始相交) · [增量势接触（IPC）](#增量势接触ipc) · [跨介质接触](#跨介质接触) · [摩擦与验证](#摩擦与验证) · [综述、实现与基准](#综述实现与基准)

## 问题索引

| 对象与任务 | 技术路线 |
| --- | --- |
| 相交、邻近、穿透与碰撞时刻 | [几何检测](#几何检测) · [宽相与层次包围](#宽相与层次包围) · [窄相、距离与穿透深度](#窄相距离与穿透深度) · [自碰撞与接触流形](#自碰撞与接触流形) |
| 高速穿越、旋转、退化与有限精度 | [轨迹与图元](#轨迹与图元) · [刚体与非线性轨迹](#刚体与非线性轨迹) · [可变形网格与精确谓词](#可变形网格与精确谓词) |
| 冲击、持续接触、柔顺性与摩擦 | [法向与切向条件](#法向与切向条件) · [刚体冲击与约束力](#刚体冲击与约束力) · [柔顺性与接触斑](#柔顺性与接触斑) · [摩擦锥与非光滑求解](#摩擦锥与非光滑求解) |
| 撞击链、堆叠、嵌入与解缠 | [同时碰撞与密集接触](#同时碰撞与密集接触) · [交线、侧别与解缠](#交线侧别与解缠) |
| 可行轨迹、摩擦势、优化与导数 | [计算环节](#计算环节) · [文献与实现](#文献与实现) · [并行优化与无势垒方法](#并行优化与无势垒方法) · [接触势与梯度](#接触势与梯度) |
| 材料点、网格、流固与声音 | [跨介质接触](#跨介质接触) |
| 几何查询、动力学与梯度误差 | [评价](#评价) |
| 书目、可运行算法与数据 | [教材、课程与综述](#教材课程与综述) · [实现与数据集](#实现与数据集) |

## 碰撞检测与接触响应

### 几何检测

| 输入 | 查询与输出 | 在模拟中的用途 |
| --- | --- | --- |
| 分离的凸体 | 支撑映射、分离轴、最近点对与距离 | 宽相剔除、保守推进、接触法向 |
| 相交的凸体 | 平移穿透深度、分离方向、见证点 | 构造流形、位置修正与恢复 |
| 非凸网格 | 层次包围体、三角形相交与局部距离 | 变形表面接触、自碰撞、全局交线 |
| 隐式场 | 采样距离、梯度与零水平集 | 刚体代理、点到体接触与嵌入表面 |
| 具有厚度的薄片与曲线 | 中面或中心线距离减去双方偏移距离 | 布料分层、毛发和杆束的接触 |
| 连续轨迹 | 首次接触时刻、保守无碰撞步长或相交判定 | 事件驱动冲量、线搜索、运动规划 |

### 宽相与层次包围

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 轴向扫描 SAP | Cohen 等（1995）· [I-COLLIDE: An Interactive and Exact Collision Detection System for Large-Scale Environments](https://www.cs.princeton.edu/courses/archive/spring2001/cs598b/papers/cohen95.pdf) | 沿坐标轴维护包围盒端点次序，利用帧间相干性 |
| 球层次 | Hubbard（1996）· [Approximating polyhedra with spheres for time-critical collision detection](https://doi.org/10.1145/231731.231732) | 逐层细化球近似，按可用时间分配检测精度 |
| 定向盒 OBB 与 SAT | Gottschalk 等（1996）· [OBBTree: a hierarchical structure for rapid interference detection](https://doi.org/10.1145/237170.237244) | 分离轴定理用于定向盒相交测试，三维盒检查面法线和非平行边的叉积方向 |
| 轴对齐盒 AABB | van den Bergen（1997）· [Efficient Collision Detection of Complex Deformable Models Using AABB Trees](https://doi.org/10.1080/10867651.1997.10487480) | 沿世界坐标轴包围变形三角形，自底向上更新盒层次 |
| 离散方向多面体 | Klosowski 等（1998）· [Efficient collision detection using bounding volume hierarchies of k-DOPs](https://doi.org/10.1109/2945.675649) | 用固定投影方向构造 k-DOP 层次 |
| 空间散列 | Teschner 等（2003）· [Optimized Spatial Hashing for Collision Detection of Deformable Objects](https://cgl.ethz.ch/Downloads/Publications/Papers/2003/Tes03/Tes03.pdf) | 将变形网格顶点与四面体映射到散列表，生成局部候选 |
| 降阶变形 | James、Pai（2004）· [BD-tree: output-sensitive collision detection for reduced deformable models](https://doi.org/10.1145/1015706.1015735) | 按模态坐标更新层次包围体 |
| 并行剔除 | Liu 等（2010）· [Real-time collision culling of a million bodies on graphics processing units](https://doi.org/10.1145/1882261.1866180) | 在图形处理器上批量过滤刚体包围盒 |
| 树重排 | Wang 等（2018）· [Efficient BVH‐based Collision Detection Scheme with Ordering and Restructuring](https://doi.org/10.1111/cgf.13356) | 根据查询次序和层次重构降低候选遍历成本 |
| 隐式存储 | Chitalu 等（2020）· [Binary Ostensibly‐Implicit Trees for Fast Collision Detection](https://doi.org/10.1111/cgf.13948) | 组织二叉树的节点布局与并行查询 |

### 窄相、距离与穿透深度

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 凸体距离 GJK | Gilbert 等（1988）· [A Fast Procedure for Computing the Distance Between Complex Objects in Three-Dimensional Space](https://graphics.stanford.edu/courses/cs164-09-spring/Handouts/paper_GJKoriginal.pdf) | 在 Minkowski 差上迭代更新离原点最近的单纯形特征 |
| 特征跟踪 | Lin、Canny（1991）· [A Fast Algorithm for Incremental Distance Calculation](https://doi.org/10.1109/ROBOT.1991.131723) | 从上一帧最近特征开始局部搜索 |
| 面片求交 | Möller（1997）· [A Fast Triangle-Triangle Intersection Test](https://doi.org/10.1080/10867651.1997.10487472) | 平面侧判定与交线区间重叠 |
| Voronoi 区域 | Mirtich（1997）· [V-Clip: Fast and Robust Polyhedral Collision Detection](https://www.merl.com/publications/TR97-05) | 按顶点、边、面的 Voronoi 区域切换最近特征 |
| 距离场 | Fisher、Lin（2001）· [Deformed Distance Fields for Simulation of Non-Penetrating Flexible Bodies](https://doi.org/10.1007/978-3-7091-6240-8_10) | 在变形场中表示非穿透对象的邻近关系 |
| 穿透深度 | Kim 等（2002）· [Fast penetration depth computation for physically-based animation](https://doi.org/10.1145/545261.545266) | 估计相交多面体的最小分离平移 |
| 扩张多面体 EPA | van den Bergen（2003）· [Collision Detection in Interactive 3D Environments](https://www.sciencedirect.com/book/9781558608016/collision-detection-in-interactive-3d-environments) | 从包围原点的多面体向外扩张，逼近穿透方向与深度 |
| 点云 | Klein、Zachmann（2004）· [Point Cloud Collision Detection](https://doi.org/10.1111/j.1467-8659.2004.00788.x) | 无需显式重建三角网格的接触查询 |
| 局部优化 | Je 等（2012）· [PolyDepth: Real-time penetration depth computation using iterative contact-space projection](https://doi.org/10.1145/2077341.2077346) | 由无交状态到接触空间反复投影，估计非凸穿透深度 |
| 广义深度 | Tang、Kim（2014）· [Interactive generalized penetration depth computation for rigid and articulated models using object norm](https://doi.org/10.1145/2517108) | 将转动与关节自由度纳入分离运动 |
| 穿透体积 | Nirel、Lischinski（2018）· [Fast Penetration Volume for Rigid Bodies](https://doi.org/10.1111/cgf.13357) | 由相交区域体积构造刚体重叠量 |
| 凸分解 | Wei 等（2022）· [Approximate convex decomposition for 3D meshes with collision-aware concavity and tree search](https://doi.org/10.1145/3528223.3530103) | 以碰撞查询误差约束非凸几何的凸分块 |

**相关研究者**　[Gino van den Bergen](people.md#p-van-den-bergen-gino)

### 自碰撞与接触流形

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 法向一致性 | Volino、Magnenat-Thalmann（1994）· [Efficient Self-Collision Detection on Smoothly Discretized Surface Animations Using Geometrical Shape Regularity](https://doi.org/10.1111/1467-8659.1330155) | 剔除局部几何规则的曲面片 |
| 网格分组 | Govindaraju 等（2005）· [Interactive collision detection between deformable models using chromatic decomposition](https://doi.org/10.1145/1073204.1073301) | 用着色分解组织可变形模型内部碰撞检测 |
| 轮廓检验 | Schvartzman 等（2010）· [Star-contours for efficient hierarchical self-collision detection](https://doi.org/10.1145/1778765.1778817) | 以层次轮廓条件裁减自碰撞候选 |
| 能量界 | Zheng、James（2012）· [Energy-based self-collision culling for arbitrary mesh deformations](https://doi.org/10.1145/2185520.2185594) | 根据允许变形范围预先排除不可能相交的区域 |
| 视向剔除 | Wong 等（2013）· [Radial view based culling for continuous self-collision detection of skeletal models](https://doi.org/10.1145/2461912.2461951) | 用径向视图缩减连续自碰撞候选 |
| 法向锥 | Wang 等（2017）· [Efficient and Reliable Self‐Collision Culling Using Unprojected Normal Cones](https://doi.org/10.1111/cgf.13095) | 在原空间组织法向锥剔除与可靠性检验 |
| 接触点质量 | Erleben（2018）· [Methodology for Assessing Mesh-Based Contact Point Methods](https://doi.org/10.1145/3096239) | 比较网格接触点、法向与运动过程中接触集合的稳定性 |
| 三角形图元 | Kikuchi、Kanai（2025）· [A Unified Discrete Collision Framework for Triangle Primitives](https://doi.org/10.1111/cgf.70029) | 统一离散三角形接触的图元分类与处理 |

**相关研究者**　[Zachary Ferguson](people.md#p-ferguson-zachary) · [Young J. Kim](people.md#p-kim-young) · [Ming C. Lin](people.md#p-lin-ming) · [Dinesh Manocha](people.md#p-manocha-dinesh) · [唐敏 Min Tang](people.md#p-tang-min) · [Matthias Teschner](people.md#p-teschner-matthias)

## 连续碰撞检测

### 轨迹与图元

| 运动模型 | 窄相处理 | 退化与边界 |
| --- | --- | --- |
| 线性三角形 | 顶点–面、边–边共面时刻及重心或线段区间检验 | 全程共面、平行边、重复根、端点恰好接触 |
| 有限间距 | 在时间和图元参数域上检验距离阈值，或按闭合速度界推进 | 初始距离已小于阈值、阈值与安全裕量重复计算 |
| 刚体与关节 | 旋转轨迹包围、保守推进或时间区间细分 | 顶点连线与真实弧线偏差、角速度上界 |
| 曲线与参数面 | 对时间和曲面参数同时求界 | 参数域退化、曲率和浮点舍入误差 |

### 刚体与非线性轨迹

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 刚体 CCD | Redon 等（2002）· [Fast Continuous Collision Detection between Rigid Bodies](https://doi.org/10.1111/1467-8659.t01-1-00587) | 利用连续刚体运动的区间界剔除分离时间段 |
| 螺旋运动 | Kim、Rossignac（2003）· [Collision prediction for polyhedra under screw motions](https://doi.org/10.1145/781606.781612) | 预测多面体沿螺旋轨迹的碰撞 |
| 保守推进 | Zhang 等（2006）· [Interactive Continuous Collision Detection for Non-Convex Polyhedra](https://graphics.ewha.ac.kr/projects/details/fast/FAST.pdf) | 用几何距离及运动界估计安全前进时间 |
| 关节模型 | Zhang 等（2007）· [Continuous collision detection for articulated models using Taylor models and temporal culling](https://doi.org/10.1145/1239451.1239466) | Taylor 模型和时间剔除覆盖关节变换的复合 |
| 转动刚体 | [刚体 IPC](#文献与实现) | 非线性 CCD 与刚体位姿优化的可行路径 |
| 扫掠体 | Wang 等（2024）· [Implicit Swept Volume SDF: Enabling Continuous Collision-Free Trajectory Generation for Arbitrary Shapes](https://doi.org/10.1145/3658181) | 用隐式扫掠距离场约束连续无碰撞轨迹 |
| 连续凸体 | Yuan 等（2025）· [C⁵D: Sequential Continuous Convex Collision Detection Using Cone Casting](https://doi.org/10.1145/3731151) | 用锥投射组织凸体间的连续查询 |
| 有符号距离场 | Nielsen、Erleben（2026）· [Alternating Spatial-Temporal Optimization for Continuous Collision Detection of Signed Distance Fields](https://doi.org/10.1111/cgf.70570) | 交替优化空间接触位置与碰撞时刻，处理两个运动距离场 |

### 可变形网格与精确谓词

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 体层次 | Tang 等（2011）· [VolCCD: Fast continuous collision culling between deforming volume meshes](https://doi.org/10.1145/2019627.2019630) | 对运动包围体进行连续剔除 |
| 根奇偶性 | Brochu 等（2012）· [Efficient geometrically exact continuous collision detection](https://doi.org/10.1145/2185520.2185592) | 在时空域用几何谓词判断相交根的奇偶性 |
| 舍入误差 | Wang（2014）· [Defending continuous collision detection against errors](https://doi.org/10.1145/2601097.2601114) | 分析多项式根和几何判定中的浮点误差 |
| Bernstein 符号 | Tang 等（2014）· [Fast and exact continuous collision detection with Bernstein sign classification](https://doi.org/10.1145/2661229.2661237) | 由 Bernstein 系数符号分类连续碰撞条件 |
| 最小间距 | [余维 C-IPC](#文献与实现) | 加性 CCD 逐步累积保守位移，保留余维厚度 |
| 区间包含 | Wang 等（2021）· [A Large-scale Benchmark and an Inclusion-based Algorithm for Continuous Collision Detection](https://continuous-collision-detection.github.io/tight_inclusion/) | Tight Inclusion 在时间与重心参数域细分，配套查询真值集 |
| 精确奇偶判定 | Wang 等（2022）· [Fast and Exact Root Parity for Continuous Collision Detection](https://doi.org/10.1111/cgf.14479) | 以精确谓词加速根奇偶性检验 |
| 并行流水线 | Belgrod 等（2023）· [Time of Impact Dataset for Continuous Collision Detection and a Scalable Conservative Algorithm](https://continuous-collision-detection.github.io/scalable_ccd/) | 连接宽相、窄相和首次碰撞时刻基准 |
| 曲面包含 | Chen 等（2024）· [A Time-Dependent Inclusion-Based Method for Continuous Collision Detection between Parametric Surfaces](https://doi.org/10.1145/3687960) | 参数曲面上随时间收紧的包含界 |
| 曲线纤维 | Crespel 等（2024）· [Contact detection between curved fibres: high order makes a difference](https://doi.org/10.1145/3658191) | 高阶几何近似对纤维接触点的影响 |
| 浮点鲁棒性 | Chen 等（2026）· [Floating-Point Robustness in Parametric Surface Continuous Collision Detection: From Algorithm to Benchmarking](https://doi.org/10.1145/3811310) | 对参数曲面 CCD 构造保守误差界与测试集 |

**关联**　[旋转轨迹与无穿透](rigid.md#旋转轨迹与无穿透) · [薄结构厚度](cloth.md#接触厚度与解缠) · [网格与离散几何](models.md#网格生成与离散几何) · [碰撞与时间步](integration.md#碰撞与时步推进) · [几何检测工具](software.md#几何检测与接触求解)

## 响应模型

### 法向与切向条件

| 模型 | 条件 | 离散选择 |
| --- | --- | --- |
| Signorini 单侧接触 | 法向间隙和法向压力非负，二者乘积为零 | 位置级非穿透、速度级互补或持续接触下的加速度条件 |
| 冲击 | 短时作用通过冲量改变速度 | 恢复系数、冲击排序、耦合冲量或分步压缩与恢复 |
| 柔顺性 | 接触形变产生法向力与耗散 | 点式力律、体积重叠、分布压力、单元接触 |
| 库仑摩擦 | 切向力模长不超过摩擦系数与法向压力之积，滑动时取反滑动方向的边界值 | 圆锥、多面锥或正则化耗散势 |
| 滚动与扭转 | 接触斑上的切向作用可产生阻力矩 | 接触斑积分、多点流形或显式力矩约束 |

### 刚体冲击与约束力

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 时变接触 | Lötstedt（1984）· [Numerical Simulation of Time-Dependent Contact and Friction Problems in Rigid Body Mechanics](https://doi.org/10.1137/0905028) | 动态互补条件的步进与摩擦处理 |
| 静止支撑 | Baraff（1989）· [Analytical methods for dynamic simulation of non-penetrating rigid bodies](https://doi.org/10.1145/74333.74356) | 用加速度条件区分持续支撑和即将分离的接触 |
| 接触力 | Baraff（1994）· [Fast Contact Force Computation for Nonpenetrating Rigid Bodies](https://www.cs.cmu.edu/~baraff/papers/sig94.pdf) | 主元更新接触集合和法向约束力 |
| 事件冲量 | Mirtich（1996）· [Impulse-Based Dynamic Simulation of Rigid Body Systems](https://www2.eecs.berkeley.edu/Pubs/TechRpts/1996/7978.html) | 碰撞时刻调度与局部冲量 |
| 线性互补 | Anitescu、Potra（1997）· [Formulating Dynamic Multi-Rigid-Body Contact Problems with Friction as Solvable Linear Complementarity Problems](https://doi.org/10.1023/a:1008292328909) | 离散摩擦锥与刚体接触的 LCP 构造 |
| 代数冲击 | Chatterjee、Ruina（1998）· [A New Algebraic Rigid-Body Collision Law Based on Impulse Space Considerations](https://doi.org/10.1115/1.2791938) | 在冲量空间约束碰撞前后速度与能量 |
| 非光滑接触动力学 | Jean（1999）· [The non-smooth contact dynamics method](https://doi.org/10.1016/s0045-7825%2898%2900383-1) | 在时间区间上处理单侧约束和接触冲量 |
| 隐式时间步 | Stewart、Trinkle（2000）· [An Implicit Time-Stepping Scheme for Rigid Body Dynamics with Coulomb Friction](https://www.cse.lehigh.edu/~trink/Papers/STicra00.pdf) | 通过单步互补系统处理同时接触 |

**相关研究者**　[Brian Mirtich](people.md#p-mirtich-brian)

### 柔顺性与接触斑

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| Hertz 接触 | Hertz（1882）· [Ueber die Berührung fester elastischer Körper](https://doi.org/10.1515/9783112342404-004) | 小变形、无黏附的光滑弹性球，法向力正比于压入量的 3/2 次方 |
| 切向历史 | Cundall、Strack（1979）· [A Discrete Numerical Model for Granular Assemblies](https://doi.org/10.1680/geot.1979.29.1.47) | 累积接触切向位移，以摩擦限值截断切向弹簧力 |
| 变分不等式 | Kikuchi、Oden（1988）· [Contact Problems in Elasticity](https://doi.org/10.1137/1.9781611970845) | 无摩擦 Signorini 问题的可行位移集合、弱形式与有限元近似 |
| 非线性阻尼 | Hunt、Crossley（1975）· [Coefficient of Restitution Interpreted as Damping in Vibroimpact](https://doi.org/10.1115/1.3423596) | 把弹性压入与依赖压入量的速度阻尼耦合 |
| 光滑曲面 | Kry、Pai（2003）· [Continuous contact simulation for smooth surfaces](https://doi.org/10.1145/588272.588280) | 跟踪光滑表面的接触位置和相对运动 |
| 局部形变 | Pauly 等（2004）· [Quasi-rigid objects in contact](https://doi.org/10.1145/1028523.1028539) | 在准刚体整体运动上叠加接触区弹性形变 |
| 体积约束 | Allard 等（2010）· [Volume contact constraints at arbitrary resolution](https://doi.org/10.1145/1778765.1778819) | 对重叠体积及其变化构造约束 |
| 实物接触 | Pai 等（2018）· [The human touch: measuring contact with real human soft tissues](https://doi.org/10.1145/3197517.3201296) | 测量软组织在局部法向与切向作用下的响应 |
| 压力场 | Elandt 等（2019）· [A Pressure Field Model for Fast, Robust Approximation of Net Contact Force and Moment Between Nominally Rigid Objects](https://arxiv.org/abs/1904.11433) | 由交界接触斑上的压力分布积分合力与力矩 |
| 光滑弹性体 | Larionov 等（2021）· [Frictional Contact on Smooth Elastic Solids](https://elrnv.com/projects/frictional-contact-on-smooth-elastic-solids/) | 处理连续表面上的法向与摩擦响应 |
| 光滑表面离散 | Du 等（2024）· [Robust and Artefact‐Free Deformable Contact with Smooth Surface Representations](https://doi.org/10.1111/cgf.15187) | 减少分片几何和法向不连续导致的接触伪影 |

**相关研究者**　[Emanuel Todorov](people.md#p-todorov-emanuel)

### 摩擦锥与非光滑求解

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 序列冲量 | Catto（2005）· [Iterative Dynamics with Temporal Coherence](https://box2d.org/files/ErinCatto_IterativeDynamicsSlides_GDC2005.pdf) | 逐接触更新，投影累积冲量并热启动 |
| 交替投影 | Kaufman 等（2008）· [Staggered projections for frictional contact in multibody systems](https://doi.org/10.1145/1409060.1409117) | 交替求法向碰撞和切向摩擦 |
| 非光滑牛顿 | Bertails-Descoubes 等（2011）· [A nonsmooth Newton solver for capturing exact Coulomb friction in fiber assemblies](https://doi.org/10.1145/1899404.1899410) | 直接处理纤维接触的精确库仑锥 |
| 混合迭代 | Daviet 等（2011）· [A hybrid iterative solver for robustly capturing coulomb friction in hair dynamics](https://doi.org/10.1145/2070781.2024173) | 在高密度毛发接触中切换局部与整体迭代 |
| 加速梯度 | Mazhar 等（2015）· [Using Nesterov's Method to Accelerate Multibody Dynamics with Friction and Contact](https://doi.org/10.1145/2735627) | 加速摩擦多体动力学的投影迭代 |
| 隐式摩擦 | Li 等（2018）· [An implicit frictional contact solver for adaptive cloth simulation](https://doi.org/10.1145/3197517.3201308) | 处理自适应布料网格的摩擦与碰撞 |
| 方向性 | Erleben 等（2019）· [The Matchstick Model for Anisotropic Friction Cones](https://doi.org/10.1111/cgf.13885) | 由微观接触的方向分布构造各向异性摩擦锥 |
| 多体非光滑系统 | Macklin 等（2019）· [Non-smooth Newton Methods for Deformable Multi-body Dynamics](https://doi.org/10.1145/3338695) | 以广义导数处理刚性、柔性、单侧和摩擦约束 |
| 干摩擦投影 | Ly 等（2020）· [Projective dynamics with dry frictional contact](https://doi.org/10.1145/3386569.3392396) | 在投影动力学中引入黏滑切换 |
| 凸柔顺接触 | Castro 等（2021）· [An Unconstrained Convex Formulation of Compliant Contact](https://arxiv.org/abs/2110.10107) | 解析消去局部接触量，构造速度上的无约束凸问题 |
| 刚柔统一 | Le Lidec 等（2024）· [From Compliant to Rigid Contact Simulation: A Unified and Efficient Approach](https://arxiv.org/abs/2405.17020) | 以近端迭代处理刚性和柔顺接触 |
| 降阶摩擦 | Song 等（2026）· [A Splitting Architecture for Exact Reduced Coulomb Friction](https://doi.org/10.1111/cgf.70576) | 分裂处理低维动力学和局部库仑条件 |

**相关研究者**　[Sheldon Andrews](people.md#p-andrews-sheldon) · [Florence Bertails-Descoubes](people.md#p-bertails-descoubes-florence) · [Kenny Erleben](people.md#p-erleben-kenny) · [Danny M. Kaufman](people.md#p-kaufman-danny) · [Egor Larionov](people.md#p-larionov-egor) · [Miguel A. Otaduy](people.md#p-otaduy-miguel) · [Jeff Trinkle](people.md#p-trinkle-jeff) · [Stephanie Wang](people.md#p-wang-stephanie) · [Jan Bender](people.md#p-bender-jan) · [Erin Catto](people.md#p-catto-erin) · [Miles Macklin](people.md#p-macklin-miles) · [David E. Stewart](people.md#p-stewart-david)

**团队**　[ELAN · Inria](people.md#g-inria-elan)

**关联**　[堆叠与迭代求解](rigid.md#堆叠与迭代求解) · [约束、投影与优化](integration.md#约束投影与优化框架) · [数值求解与优化](solvers.md#数值求解与优化)

## 多接触与初始相交

### 同时碰撞与密集接触

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 冲击区 | Bridson 等（2002）· [Robust treatment of collisions, contact and friction for cloth animation](https://graphics.stanford.edu/papers/cloth-sig02/) | 结合近场排斥、连续碰撞处理和冲击区回退 |
| 堆叠 | Guendelman 等（2003）· [Nonconvex rigid bodies with stacking](https://www-graphics.stanford.edu/papers/rigid_bodies-sig03/) | 按支撑顺序传播刚体碰撞响应 |
| 多点冲击 | Harmon 等（2008）· [Robust treatment of simultaneous collisions](https://www.cs.columbia.edu/cg/RTSC/) | 处理耦合碰撞中的重复冲击与速度约束 |
| 异步更新 | Harmon 等（2009）· [Asynchronous contact mechanics](https://www.cs.columbia.edu/cg/ACM/) | 按接触势的时间尺度调度事件 |
| 并行异步 | Ainsley 等（2012）· [Speculative parallel asynchronous contact mechanics](https://doi.org/10.1145/2366145.2366170) | 投机并行处理局部接触事件 |
| 空气网格 | Müller 等（2015）· [Air meshes for robust collision handling](https://doi.org/10.1145/2766907) | 在物体间空隙构造可压缩的辅助单元 |
| 刚体冲击终止 | Vouga 等（2017）· [All's well that ends well: guaranteed resolution of simultaneous rigid body impact](https://doi.org/10.1145/3072959.3073689) | 保证多刚体同时冲击的消解过程终止 |
| GPU 增量 | Tang 等（2018）· [I-cloth: incremental collision handling for GPU-based interactive cloth simulation](https://min-tang.github.io/ICloth/index.html) | 复用相邻迭代的局部接触信息 |
| 节点结构 | Daviet（2020）· [Simple and scalable frictional contacts for thin nodal objects](https://doi.org/10.1145/3386569.3392439) | 处理大批绳索、杆和布料间的摩擦约束 |
| 双向连续响应 | Wang 等（2023）· [Fast GPU-based Two-way Continuous Collision Handling](https://doi.org/10.1145/3604551) | 在 GPU 上联合更新相互碰撞双方 |

**相关研究者**　[Rook Bridson](people.md#p-bridson-rook) · [Eitan Grinspun](people.md#p-grinspun-eitan)

### 交线、侧别与解缠

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 全局交叉 | Baraff 等（2003）· [Untangling cloth](https://graphics.pixar.com/library/UntanglingCloth/paper.pdf) | 以交线和布面内部区域决定分离方向 |
| 轮廓分析 | Volino、Magnenat-Thalmann（2006）· [Resolving surface collisions through intersection contour minimization](https://doi.org/10.1145/1141911.1142007) | 追踪相交轮廓并缩小相交区域 |
| 离散解缠 | Ye 等（2017）· [A Unified Cloth Untangling Framework Through Discrete Collision Detection](https://doi.org/10.1111/cgf.13287) | 由离散查询统一处理不同布料缠结 |
| 隐式分层 | Buffet 等（2019）· [Implicit untangling: a robust solution for modeling layered clothing](https://doi.org/10.1145/3306346.3323010) | 恢复多层服装的内外次序 |
| 收敛准则 | Cha、Ko（2022）· [Tanglement Resolution in Clothing Simulation with Explicit Convergence](https://doi.org/10.1109/TVCG.2020.3039566) | 以明确的消解进度处理残余交叉 |
| 内部路径 | Chen 等（2023）· [Shortest Path to Boundary for Self-Intersecting Meshes](https://doi.org/10.1145/3592136) | 在自交体内计算到边界的最短路径 |
| 网格修复 | Jang 等（2025）· [Instant Self-Intersection Repair for 3D Meshes](https://doi.org/10.1145/3731427) | 在三维网格上修复已有自交 |
| 曲面排斥 | Minarčík 等（2026）· [Untangling Surfaces via Shape and Mesh Repulsion](https://doi.org/10.1145/3811382) | 结合形状与网格排斥消解相交 |
| 刚体布局 | Dou 等（2026）· [S4R: Scaling for Rigid-Body Interpenetration Resolution](https://frank-zy-dou.github.io/projects/S4R/index.html) | 从缩小后的可行尺度逐步恢复刚体尺寸 |
| 全局交线分析 | He 等（2026）· [Type-Free Global Intersection Analysis with Linear Displacement Fields](https://chengzhuuwu.github.io/publication/siggraph-asia-2026-untangling/) | 用线性位移场筛选交叉支撑点并构造解缠响应 |

**相关研究者**　[Hyeong-Seok Ko](people.md#p-ko-hyeong-seok)

**关联**　[接触、厚度与解缠](cloth.md#接触厚度与解缠) · [关节系统](rigid.md#关节动力学与接触求解)

## 增量势接触（IPC）

### 计算环节

| 阶段 | 关键量 | 检查项 |
| --- | --- | --- |
| 初始化 | 物体间距、壳厚度、单元有向体积 | 经典对数势垒从严格可行配置出发，已有交叉先做[配置修复](#交线侧别与解缠) |
| 增量势 | 惯性预测、内能、外力、法向势垒及摩擦耗散 | 时间离散对应的缩放，激活距离与最小可行距离 |
| 候选与导数 | 点面、边边及退化后的点边与点点 | 特征切换、近平行边平滑和重复计数 |
| 搜索方向 | 牛顿或近似二阶系统 | 区分原势能的导数和用于求方向的正定近似 |
| 安全步长 | 轨迹 CCD、单元体积界与能量线搜索 | 分别检查表面相交、体翻转、可行步长与充分下降 |
| 摩擦更新 | 法向载荷、切平面基、相对位移 | 滞后量的刷新频率、正则化速度和静止爬移 |

**团队**　[NYU Geometric Computing Lab](people.md#g-nyu-gcl)

### 文献与实现

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| IPC | Li 等（2020）· [Incremental potential contact: intersection-and inversion-free, large-deformation dynamics](https://ipc-sim.github.io/) | 将接触势垒和可行线搜索纳入大形变时间步 |
| 余维 C-IPC | Li 等（2021）· [Codimensional incremental potential contact](https://ipc-sim.github.io/C-IPC/) | 厚度、应变限制、线与薄片的混合接触 |
| 刚体 IPC | Ferguson 等（2021）· [Intersection-free rigid body dynamics](https://ipc-sim.github.io/rigid-ipc/) | 处理非线性转动与接触可行性 |
| 中轴代理 | Lan 等（2021）· [Medial IPC: accelerated incremental potential contact with medial elastics](https://doi.org/10.1145/3450626.3459753) | 以中轴近似减少接触图元数量 |
| 仿射体 | Lan 等（2022）· [Affine body dynamics: fast, stable and intersection-free simulation of stiff materials](https://research.adobe.com/publication/affine-body-dynamics-fast-stable-and-intersection-free-simulation-of-stiff-materials/) | 以低维仿射参数保持顶点轨迹与状态的线性关系 |
| 重网格 | Ferguson 等（2023）· [In-Timestep Remeshing for Contacting Elastodynamics](https://zferg.us/research/in-timestep-remeshing/) | 在非线性求解过程中调整离散与接触表示 |
| 收敛离散 | Li 等（2023）· [Convergent Incremental Potential Contact](https://arxiv.org/abs/2307.15908) | 将连续接触势及其求积与网格细化联系起来 |
| 几何势 | Huang 等（2025）· [Geometric Contact Potential](https://doi.org/10.1145/3731142) | 按局部几何与接触方向构造接触势 |
| 偏移曲面 | Chen 等（2025）· [Offset Geometric Contact](https://doi.org/10.1145/3731205) | 在几何接触中引入偏移表面 |
| 极值求和 | Sichetti 等（2026）· [Extremum Sum Proximity Potential](https://courant.nyu.edu/gcl/papers/2026-esp.pdf) | 由距离函数临界值构造邻近势并处理特征转换 |

### 并行优化与无势垒方法

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 投影动力学 | Lan 等（2022）· [Penetration-free projective dynamics on the GPU](https://doi.org/10.1145/3528223.3530069) | GPU 局部全局更新与无穿透约束 |
| 局部二阶 | Lan 等（2023）· [Second-order Stencil Descent for Interior-point Hyperelasticity](https://doi.org/10.1145/3592104) | 在顶点邻域上更新超弹性与接触 |
| Gauss–Newton | Huang 等（2024）· [GIPC: Fast and Stable Gauss-Newton Optimization of IPC Barrier Energy](https://hku-cg.github.io/publication/gipc-2024/) | 近似势垒二阶项，减少 GPU 上的局部矩阵计算 |
| 非距离势垒 | Lan 等（2024）· [Efficient GPU Cloth Simulation with Non-distance Barriers and Subspace Reuse](https://arxiv.org/abs/2403.19272) | 布料接触的屏障函数和子空间复用 |
| 增广拉格朗日 | Guo 等（2024）· [Barrier-Augmented Lagrangian for GPU-based Elastodynamic Contact](https://doi.org/10.1145/3687988) | 在 GPU 上协调乘子与势垒更新 |
| 三次势垒 | Ando（2024）· [A Cubic Barrier with Elasticity-Inclusive Dynamic Stiffness](https://doi.org/10.1145/3687908) | 把局部弹性贡献纳入接触刚度调节 |
| 刚柔接触 | Huang 等（2025）· [StiffGIPC: Advancing GPU IPC for Stiff Affine-Deformable Simulation](https://doi.org/10.1145/3735126) | 面向高刚度仿射体与变形体的 GPU 接触求解 |
| 投影误差 | Longva 等（2026）· [Pitfalls of Projection: A study of Newton-type solvers for incremental potentials](https://doi.org/10.1145/3829351) | 比较增量势牛顿迭代中不同曲率修正的影响 |
| 无势垒 | Zheng 等（2026）· [Robust and Efficient Penetration-Free Elastodynamics without Barriers](https://simulation-intelligence.github.io/barrier-free/) | 自适应更新乘子处理非穿透条件，附[勘误](https://doi.org/10.1145/3839111) |
| 分区与位移截断 | Chen 等（2026）· [Divide and Truncate: A Penetration and Inversion Free Framework for Coupled Multi-physics System](https://doi.org/10.1145/3799902.3811143) | 按互斥区域截断位移，同时限制穿透和单元翻转 |
| GPU 代数粗化 | Wang 等（2026）· [AGIPC: Adaptive In-Solve Algebraic Coarsening for GPU IPC](https://doi.org/10.1145/3799902.3811199) | 根据 Green 应变增量调整粗化区域，以仿射嵌入构建低维线性系统 |
| 接触能量编译 | Tang 等（2026）· [YASPS: A Symbolic Framework for Extensible, High-Performance IPC Simulation](https://doi.org/10.1145/3811327) | 由符号能量定义生成接触项的导数与计算代码 |

**相关研究者**　[Anka He Chen](people.md#p-chen-anka)

### 接触势与梯度

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 多体反演 | Geilinger 等（2020）· [ADD: analytically differentiable dynamics for multi-body systems with frictional contact](https://doi.org/10.1145/3414685.3417766) | 解析微分多体、变形与摩擦接触动力学 |
| 布料干摩擦 | Li 等（2022）· [DiffCloth: Differentiable Cloth Simulation with Dry Frictional Contact](https://people.csail.mit.edu/liyifei/publication/diffcloth/) | 沿黏着、滑动与分离分支反传 |
| 碰撞时刻 | Zhong 等（2023）· [Improving Gradient Computation for Differentiable Physics Simulation with Contacts](https://proceedings.mlr.press/v211/zhong23a.html) | 分析首次碰撞时刻和法向变化造成的梯度误差 |
| 时变接触 | Huang 等（2024）· [Differentiable solver for time-dependent deformation problems with contact](https://huangzizhou.github.io/research/diffipc.html) | 沿时间步对含接触的变形问题做伴随微分 |

**相关研究者**　[Zachary Ferguson](people.md#p-ferguson-zachary) · [Danny M. Kaufman](people.md#p-kaufman-danny) · [Timothy Langlois](people.md#p-langlois-timothy) · [李旻辰 Minchen Li](people.md#p-li-minchen) · [Daniele Panozzo](people.md#p-panozzo-daniele) · [Denis Zorin](people.md#p-zorin-denis)

**团队**　[Carnegie Mellon Graphics](people.md#g-cmu)

**关联**　[可微模拟](inverse.md#可微模拟) · [有限元](solids.md#有限元法fem) · [时间积分与稳定性](integration.md#时间积分与稳定性)

## 跨介质接触

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 欧拉固体 | Levin 等（2011）· [Eulerian solid simulation with contact](https://doi.org/10.1145/2010324.1964931) | 背景网格上的固体速度、参考映射与接触 |
| 薄结构材料点 | Jiang 等（2017）· [Anisotropic elastoplasticity for cloth, knit and hair frictional contact](https://doi.org/10.1145/3072959.3073623) | 用各向异性弹塑性表示布、针织与毛发间的摩擦 |
| 壳材料点 | Guo 等（2018）· [A material point method for thin shells with frictional contact](https://www.disneyanimation.com/publications/a-material-point-method-for-thin-shells-with-frictional-contact/) | 壳运动传递到背景网格并处理摩擦 |
| 混合材料点 | Han 等（2019）· [A Hybrid Material Point Method for Frictional Contact with Diverse Materials](https://stephaniewang.page/files/hybrid_mpm_paper.pdf) | 用拉格朗日网格计算内力，欧拉网格处理自接触和跨材料作用 |
| 单体流固 | Takahashi、Batty（2020）· [Monolith: a monolithic pressure-viscosity-contact solver for strong two-way rigid-rigid rigid-fluid coupling](https://doi.org/10.1145/3414685.3417798) | 整体求解压力、黏度与接触 |
| 颗粒摩擦 | Takahashi、Batty（2021）· [FrictionalMonolith: a monolithic optimization-based approach for granular flow with contact-aware rigid-body coupling](https://doi.org/10.1145/3478513.3480539) | 将颗粒介质与其他材料之间的摩擦纳入联合优化 |
| 固液接触代理 | Xie 等（2023）· [A Contact Proxy Splitting Method for Lagrangian Solid-Fluid Coupling](https://doi.org/10.1145/3592115) | 用代理变量分开固液内部求解和界面作用 |
| SPH 刚体 | Probst、Teschner（2023）· [Monolithic Friction and Contact Handling for Rigid Bodies and Fluids Using SPH](https://doi.org/10.1111/cgf.14727) | 联立流体、刚体、接触和摩擦 |
| 碰撞声音 | Zheng、James（2011）· [Toward high-quality modal contact sound](https://doi.org/10.1145/2010324.1964933) | 由接触激励驱动结构模态，重建冲击响应 |

**相关研究者**　[Doug L. James](people.md#p-james-doug)

**关联**　[材料点法](mpm.md#材料点法mpm) · [边界与耦合](sph.md#黏性边界与耦合) · [界面与拓扑变化](coupling.md#界面边界与拓扑变化) · [从运动到声信号](sound.md#从运动到声信号)

## 摩擦与验证

### 评价

| 算例 | 控制变量 | 观测量 |
| --- | --- | --- |
| 宽相压力测试 | 尺寸分布、运动相干性、物体密度与更新方式 | 漏掉的真实对数、候选对数、建树和遍历时间、峰值内存 |
| 连续检测 | 共面、近切、平行边、高速和非零厚度 | 漏检、保守误报、首次时刻偏差、最短可行步长 |
| 单球反弹与斜碰 | 入射角、恢复系数、步长和质量比 | 法向恢复、角动量、冲量及能量变化 |
| 斜面与绕柱 | 静摩擦、动摩擦、坡角、包角、网格方向 | 起滑阈值、黏着漂移、切向力与滑动耗散 |
| 撞击链与多层堆叠 | 接触次序、物体数、热启动与迭代上限 | 互补残差、速度抖动、冲量分布与穿透 |
| 弹性压头 | 曲率、网格、载荷和接触参数 | 接触斑面积、压力分布、合力误差与网格收敛 |
| 薄片折叠 | 物理厚度、激活间距、步长、障碍刚度 | 最小间距、交线长度、摩擦耗散、CCD 和求解耗时 |
| 导数 | 固定接触分支及跨分支扰动分别测试 | 方向差分、单侧差分、首次接触时刻偏差、伴随残差 |

## 综述、实现与基准

### 教材、课程与综述

- Johnson（1985）· [Contact Mechanics](https://www.cambridge.org/core/books/contact-mechanics/E3707F77C2EBCE727C3911AFBD2E4AC2)
- Jiménez 等（2001）· [3D Collision Detection: A Survey](https://www.sciencedirect.com/science/article/pii/S0097849300001308)
- Ericson（2005）· [Real-Time Collision Detection](https://realtimecollisiondetection.net/)
- Teschner 等（2005）· [Collision Detection for Deformable Objects](https://diglib.eg.org/items/120c9eda-8557-4563-b6df-5e3fa976a3e1)
- Andrews 等（2022）· [Contact and Friction Simulation for Computer Graphics](https://siggraphcontact.github.io/)
- Le Lidec 等（2024）· [Contact Models in Robotics: A Comparative Analysis](https://arxiv.org/abs/2304.06372)

### 实现与数据集

| 方向 | 资源 |
| --- | --- |
| 距离与图元 | [OpenGJK](https://www.mattiamontanari.com/opengjk/) · [FCL](https://github.com/flexible-collision-library/fcl) · [libccd](https://github.com/danfis/libccd) |
| 宽相与 CCD | [Broadmark](https://github.com/ppgia-unifor/Broadmark) · [论文](https://doi.org/10.1111/cgf.13884) · [Tight Inclusion 与查询数据](https://continuous-collision-detection.github.io/tight_inclusion/) · [Scalable CCD 与 TOI 数据](https://continuous-collision-detection.github.io/scalable_ccd/) |
| 响应模型 | [ContactBench](https://github.com/Simple-Robotics/contactbench) · [Solver2D](https://box2d.org/posts/2024/02/solver2d/) · [Drake Hydroelastic Contact](https://drake.mit.edu/doxygen_cxx/group__hydroelastic__user__guide.html) · [MuJoCo](https://mujoco.org/) · [Bullet](https://github.com/bulletphysics/bullet3) |
| 可行接触 | [IPC](https://github.com/ipc-sim/IPC) · [IPC Toolkit](https://github.com/ipc-sim/ipc-toolkit) · [Rigid IPC](https://github.com/ipc-sim/rigid-ipc) · [C-IPC](https://github.com/ipc-sim/Codim-IPC) · [GPU IPC](https://github.com/KemengHuang/GPU_IPC) · [GCP Toolkit](https://github.com/geometryprocessing/GCP-toolkit) |
| 实测与感知 | [细结构与摩擦接触实验](https://doi.org/10.1145/3450626.3459931) · [碰撞感知实验](https://www.cs.cmu.edu/~psar/info/apgv08_scenario.pdf) |

**索引**　[变形体与接触软件](software.md#变形体与接触) · [专题课程](courses.md#专题课程与讲座)

[问题索引](#问题索引) · [课程与讲座](courses.md#按专题选课) · [论文检索](literature.md#会议期刊与检索) · [软件与工具](software.md) · [研究者与团队](people.md) · [首页](../README.md)
