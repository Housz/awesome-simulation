# 物理建模、空间离散与验证

[English](en/models.md) · [首页](../README.md) · [研究地图](../README.md#研究地图) · [问题索引](#问题索引) · [方法索引](#方法索引) · [教材与综述](#教材与综述) · [课程与讲义](#课程与讲义) · [实现与工具](#实现与工具) · [数据与基准](#数据与基准) · [研究者与团队](people.md)

## 问题索引

| 对象或现象 | 状态与材料 | 离散与检验 |
| --- | --- | --- |
| 刚体、关节、弹簧 | [运动与材料](#运动与材料) · 质量、惯量、广义坐标 | [约束形式](integration.md#约束形式) · [误差分解](#误差分解) |
| 橡胶、肌肉、塑性与断裂 | [应变与本构](#应变与本构) · [体积离散与锁定](#体积离散与锁定) | [嵌入与非贴体离散](#嵌入与非贴体离散) · [数值正确性与感知](#数值正确性与感知) |
| 布料、壳、毛发 | [曲线与薄壳](#曲线与薄壳) · [几何与状态表示](#几何与状态表示) | [离散几何算子](#离散几何算子) · [数据与基准](#数据与基准) |
| 烟、液面、波与泡沫 | [网格离散](#网格离散) · [压力投影与输运](#压力投影与输运) | [运动边界与界面](#运动边界与界面) · [典型权衡](#典型权衡) |
| 颗粒、雪、湿沙 | [核近似与无网格法](#核近似与无网格法) · [粒子与背景网格](#粒子与背景网格) | [材料间的交换](#材料间的交换) · [可复现实验](#可复现实验) |
| 缩尺模型、实测与仿真偏差 | [量纲与相似性](#量纲与相似性) · [校准与不确定性](#校准与不确定性) | [误差分解](#误差分解) · [数据与基准](#数据与基准) |

## 方法索引

| 计算任务 | 专题 |
| --- | --- |
| [物理建模与几何表示](#物理建模与几何表示) | [运动与材料](#运动与材料) · [量纲与相似性](#量纲与相似性) · [应变与本构](#应变与本构) · [曲线与薄壳](#曲线与薄壳) · [几何与状态表示](#几何与状态表示) |
| [网格与空间算子](#网格与空间算子) | [网格生成与离散几何](#网格生成与离散几何) · [离散几何算子](#离散几何算子) · [网格离散](#网格离散) · [体积离散与锁定](#体积离散与锁定) · [嵌入与非贴体离散](#嵌入与非贴体离散) |
| [粒子、场与界面](#粒子场与界面) | [核近似与无网格法](#核近似与无网格法) · [粒子与背景网格](#粒子与背景网格) · [压力投影与输运](#压力投影与输运) · [运动边界与界面](#运动边界与界面) · [材料间的交换](#材料间的交换) |
| [精度、稳定性与计算性能](#精度稳定性与计算性能) | [误差分解](#误差分解) · [校准与不确定性](#校准与不确定性) · [典型权衡](#典型权衡) · [数值正确性与感知](#数值正确性与感知) · [数据与基准](#数据与基准) · [可复现实验](#可复现实验) |
| [学习与实现](#学习与实现) | [教材与综述](#教材与综述) · [课程与讲义](#课程与讲义) · [实现与工具](#实现与工具) |

## 物理建模与几何表示

**相关研究者**　[Wojtek Palubicki](people.md#p-palubicki-wojtek) · [Przemysław Prusinkiewicz](people.md#p-prusinkiewicz-przemysaw) · [Demetri Terzopoulos](people.md#p-terzopoulos-demetri) · [Andrew Witkin](people.md#p-witkin-andrew)

### 运动与材料

| 模型 | 自由度与方程 | 边界、载荷与约束 |
| --- | --- | --- |
| 质点与弹簧 | 位置、速度，节点质量与弹簧力 | 固定点、阻尼、外力、长度限制 |
| 刚体与多体 | 质心与姿态或关节坐标，牛顿–欧拉方程 | 关节、驱动、冲量与接触 |
| 固体 | 参考点 $X$ 的当前位置 $x$，形变梯度 $F=\partial x/\partial X$ | 给定位移、面力或混合边界 |
| 薄结构 | 中面、中心线、截面标架，伸展、弯曲、扭转 | 夹持、铰接、自由边、接触 |
| 流体 | 密度、速度、压力，质量和动量守恒 | 壁面、自由面、入流与出流 |
| 热与扩散 | 温度、浓度，储量变化与净通量 | 给定场值、通量或换热系数 |

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 连续变形 | Terzopoulos 等（1987）· [Elastically Deformable Models](https://doi.org/10.1145/37402.37427) | 度量和曲率变化产生恢复力 |
| 弹簧网络 | Provot（1995）· [Deformation Constraints in a Mass-Spring Model](https://www.cs.cornell.edu/courses/cs667/2005sp/readings/provot95.pdf) | 限制布料弹簧的过度伸长 |
| 多体递推 | Featherstone（2008）· [Rigid Body Dynamics Algorithms](https://link.springer.com/book/10.1007/978-1-4899-7560-7) | 关节运动子空间、空间惯量与铰接体算法 |
| 不可压缩流 | Chorin（1968）· [Numerical solution of the Navier-Stokes equations](https://doi.org/10.1090/s0025-5718-1968-0242392-2) | 速度推进与无散投影分步计算 |

**关联**　[刚体与多体](rigid.md) · [碰撞与接触](contact.md) · [热输运](fluids.md#相变与热输运) · [物理声音](sound.md)

### 量纲与相似性

| 尺度或无量纲数 | 构造 | 应用 |
| --- | --- | --- |
| 长度 $L$、速度 $U$、密度 $\rho$ | 时间尺度 $L/U$，惯性应力尺度 $\rho U^2$ | 几何单位、帧率、质量与力的换算 |
| Reynolds 数 | $Re=\rho UL/\mu$，$\mu$ 为动力黏度 | 惯性与黏性，管流和边界层 |
| Froude 数 | $Fr=U/\sqrt{gL}$ | 重力波、浅水和缩尺船模 |
| Weber 数 | $We=\rho U^2 L/\sigma$，$\sigma$ 为表面张力系数 | 惯性与毛细力，液滴碰撞和破碎 |
| Bond 数 | $Bo=\Delta\rho\,gL^2/\sigma$ | 重力与毛细力，液滴形状和润湿 |
| Mach 数 | $Ma=U/c$，$c$ 为声速 | 可压缩效应与传播时间 |
| Péclet 数 | $Pe=UL/\kappa$，$\kappa$ 为扩散系数 | 平流与扩散，热量与溶质输运 |
| 弹性与惯性 | $\rho U^2/E$，$E$ 为杨氏模量 | 弹性波速尺度、大形变与冲击 |
| 相对厚度与细长比 | 壳厚与跨度之比、杆长与截面尺度之比 | 剪切变形、弯曲主导极限与锁定 |

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 相似准则 | Buckingham（1914）· [On Physically Similar Systems](https://doi.org/10.1103/PhysRev.4.345) | 从物理量的量纲矩阵构造独立无量纲组 |

| 缩尺对照 | 同一重力、同种流体，所有长度乘 $s$ 并保持 $Fr$ 相同 |
| --- | --- |
| 运动与时间 | 速度和特征时间均乘 $\sqrt{s}$ |
| 黏性与毛细效应 | $Re$ 乘 $s^{3/2}$，$We$ 乘 $s^2$，小尺度飞溅与边界层的相似性需分别检验 |

**关联**　[量纲分析](https://www.mechref.org/fluid/dimensional_analysis/) · [海浪与浅水](fluids.md#海浪与浅水) · [表面张力与润湿](fluids.md#表面张力与润湿)

### 应变与本构

| 材料 | 能量或演化变量 | 数值问题 |
| --- | --- | --- |
| 小变形线弹性 | 对称位移梯度，Lamé 参数 | 刚体转动产生伪应变 |
| 共旋弹性 | 提取局部旋转，旋转坐标系内计算应变 | 分解连续性与切线一致性 |
| 超弹性 | 单位参考体积储能 $\Psi(F)$，一阶 Piola 应力 $P=\partial\Psi/\partial F$ | 客观性、体积比 $J=\det F$、反转与不可压缩极限 |
| 黏弹性 | 弹性储能、应变率、松弛变量 | 加载率、松弛谱和历史更新 |
| 弹塑性 | 乘法分解 $F=F_e F_p$，屈服面和硬化变量 | 返回映射、塑性耗散与网格转移 |
| 损伤与断裂 | 损伤变量、裂面、内聚力或相场 | 不可逆性、断裂能、裂纹路径与尺度 |

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 延性断裂 | O’Brien 等（2002）· [Graphical Modeling and Animation of Ductile Fracture](https://jamesobrien.com/papers/Obrien-GMA-2002-08/index.html) | 塑性流动与裂纹扩展 |
| 单元反转 | Irving 等（2004）· [Invertible Finite Elements for Robust Simulation of Large Deformation](https://www.math.ucdavis.edu/~jteran/papers/ITF04.pdf) | 用带符号奇异值延拓单元应力 |
| 黏塑性 | Bargteil 等（2007）· [A finite element method for animating large viscoplastic flow](https://doi.org/10.1145/1276377.1276397) | 塑性形变、网格质量与重划分 |
| 几何弹性 | Chao 等（2010）· [A simple geometric model for elastic deformations](https://doi.org/10.1145/1778765.1778775) | 以形变梯度到旋转群的距离构造能量 |
| 摩擦塑性 | Klár 等（2016）· [Drucker-Prager Elastoplasticity for Sand Animation](https://www.math.ucdavis.edu/~jteran/papers/KGPSJT16.pdf) | 以 Drucker–Prager 屈服描述沙粒流动 |
| 近不可压缩材料 | Smith 等（2018）· [Stable Neo-Hookean Flesh Simulation](https://doi.org/10.1145/3180491) | 稳定 Neo-Hookean 能量与曲率处理 |
| 连续损伤 | Wolper 等（2019）· [CD-MPM: continuum damage material point methods for dynamic fracture animation](https://doi.org/10.1145/3306346.3322949) | 材料点上的损伤、开裂与分离 |
| 非弹性演化 | Li 等（2022）· [Energetically consistent inelasticity for optimization time integration](https://doi.org/10.1145/3528223.3530072) | 将历史变量更新与增量能量最小化结合 |
| 相场 | Tu 等（2024）· [A Unified MPM Framework Supporting Phase-field Models and Elastic-viscoplastic Phase Transition](https://doi.org/10.1145/3638047) | 在材料点框架中离散相场与力学变量 |

**关联**　[弹性、断裂与切割](solids.md#可变形固体断裂与切割) · [材料辨识](inverse.md#辨识与验证) · [数据驱动本构](learning.md#材料与本构)

### 曲线与薄壳

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 离散壳 | Grinspun 等（2003）· [Discrete Shells](https://multires-1.cms.caltech.edu/pubs/ds.pdf) | 三角形面内应变与跨边二面角变化 |
| 弹性杆 | Bergou 等（2008）· [Discrete elastic rods](https://doi.org/10.1145/1360612.1360662) | 平行移动标架，分离中心线弯曲和截面扭转 |
| 不同维数 | Martin 等（2010）· [Unified simulation of elastic rods, shells, and solids](https://doi.org/10.1145/1778765.1778776) | 在统一离散框架中组合杆、壳和体单元 |
| 织物 | Wang 等（2011）· [Data-driven elastic models for cloth: modeling and measurement](https://doi.org/10.1145/2010324.1964966) | 由拉伸与弯曲测量构建各向异性模型 |
| 黏性细丝 | Bergou 等（2010）· [Discrete Viscous Threads](https://www.cs.columbia.edu/cg/threads/) | 用伸展、扭转与弯曲速率构造黏性耗散 |
| 黏性薄片 | Batty 等（2012）· [Discrete viscous sheets](https://doi.org/10.1145/2185520.2185609) | 曲面网格上的面内流动与弯曲耗散 |
| 薄壳降维 | Wen、Barbič（2023）· [Kirchhoff-Love Shells with Arbitrary Hyperelastic Materials](https://doi.org/10.1145/3618405) | 从体材料推导 Kirchhoff–Love 壳响应 |
| 高连续基函数 | Meng 等（2026）· [Efficient B-Spline Finite Elements for Cloth Simulation](https://doi.org/10.1145/3811278) | 用 B 样条有限元离散织物 |
| 离散弯曲 | Chen 等（2026）· [Better Bending](https://s2026.conference-schedule.org/presentation/?id=papers_1148&sess=sess102 "Better Bending: Analysis, Construction and Verification of Discrete Bending Models for Kirchhoff-Love Shells") | 比较平板、曲壳上的弯曲模型与一致性 |

**相关研究者**　[Miklós Bergou](people.md#p-bergou-miklos)

**关联**　[布料、薄壳与杆](cloth.md) · [液膜与细丝](fluids.md#细丝薄片与液膜)

### 几何与状态表示

| 表示 | 随时间更新的量 | 映射与一致性 |
| --- | --- | --- |
| 拉格朗日 | 携带质量、形变和历史的网格或粒子 | 单元畸变、邻域变化、断裂后的拓扑 |
| 欧拉 | 空间单元上的速度、密度、温度和材料标记 | 对流、界面重建、边界通量 |
| 任意拉格朗日–欧拉（ALE） | 独立的网格速度与材料速度 | 相对对流速度与几何守恒律 |
| 粒子与网格混合 | 粒子保存材料量，辅助网格计算动量或压力 | 权重矩、仿射一致性、动量与能量变化 |
| 嵌入表面 | 体网格或标架驱动独立接触面、显示面 | 局部线性化 $\delta x=J\,\delta q$，虚功一致的力回传 $J^\mathsf{T}f$ |

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 变形图 | Sumner 等（2007）· [Embedded deformation for shape manipulation](https://doi.org/10.1145/1276377.1276478) | 用稀疏节点的局部仿射变换驱动密集表面 |
| 控制权重 | Jacobson 等（2011）· [Bounded Biharmonic Weights for Real-Time Deformation](https://www.research-collection.ethz.ch/entities/publication/dca89378-4fa3-40ff-9e58-5b9dd3c240a0) | 有界双调和优化，点、骨骼和笼形控制器 |
| 标架 | Gilles 等（2011）· [Frame-based elastic models](https://www.cs.ubc.ca/paper/frame-based-elastic-models) | 由少量局部标架插值得到连续形变场 |
| 曲面单元 | Trusty 等（2021）· [The shape matching element method: direct animation of curved surface models](https://doi.org/10.1145/3450626.3459772) | 按形状匹配构建曲边单元的弹性响应 |
| 隐式几何 | Modi 等（2024）· [Simplicits](https://doi.org/10.1145/3658184 "Simplicits: Mesh-Free, Geometry-Agnostic Elastic Simulation") | 从几何采样学习形变基，免体网格积分 |

**相关研究者**　[Fernando de Goes](people.md#p-de-goes-fernando) · [Alec Jacobson](people.md#p-jacobson-alec) · [Tae-Yong Kim](people.md#p-kim-tae-yong) · [Jarek Rossignac](people.md#p-rossignac-jarek) · [Camille Schreck](people.md#p-schreck-camille)

## 网格与空间算子

### 网格生成与离散几何

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 几何谓词 | Shewchuk（1997）· [Adaptive Precision Floating-Point Arithmetic and Fast Robust Geometric Predicates](https://doi.org/10.1007/PL00009321) | 方向和内球测试的自适应精度 |
| 隐式边界 | Labelle、Shewchuk（2007）· [Isosurface Stuffing](https://people.eecs.berkeley.edu/~sequin/CS285/PAPERS/SIGGRAPH_07/057-labelle_IsoSurfStuffing.pdf "Isosurface stuffing: fast tetrahedral meshes with good dihedral angles") | 在背景格上构造具有二面角保证的四面体 |
| Delaunay 优化 | Tournois 等（2009）· [Interleaving Delaunay refinement and optimization for practical isotropic tetrahedron mesh generation](https://doi.org/10.1145/1531326.1531381) | 交替细化与顶点优化 |
| 六面体 | Li 等（2012）· [All-hex meshing using singularity-restricted field](https://doi.org/10.1145/2366145.2366196) | 以奇异结构受限的标架场生成全六面体网格 |
| 约束剖分 | Si（2015）· [TetGen, a Delaunay-Based Quality Tetrahedral Mesh Generator](https://doi.org/10.1145/2629697) | Delaunay 四面体生成与质量控制 |
| 非理想输入 | Hu 等（2018）· [Tetrahedral Meshing in the Wild](https://www.cs.toronto.edu/~jacobson/images/tetrahedral-meshing-in-the-wild-siggraph-2018-compressed-hu-et-al.pdf) | 在几何容差内处理脏三角形网格 |
| 快速剖分 | Hu 等（2020）· [Fast Tetrahedral Meshing in the Wild](https://doi.org/10.1145/3386569.3392385) | 增量插入输入三角形并优化网格 |
| 高阶体网格 | Jiang 等（2021）· [Bijective and coarse high-order tetrahedral meshes](https://doi.org/10.1145/3450626.3459840) | 同时处理曲边拟合与局部可逆性 |
| 约束 Delaunay | Diazzi 等（2023）· [Constrained Delaunay Tetrahedrization: A Robust and Practical Approach](https://doi.org/10.1145/3618352) | 保持指定边界与内部约束 |
| Steiner 点 | Wang 等（2026）· [Robust Constrained Tetrahedralization with Steiner-point-free Boundaries](https://doi.org/10.1145/3829358) | 约束四面体化中的附加顶点与边界恢复 |
| 高阶单元有效性 | Sichetti 等（2025）· [High-Order Continuous Geometrical Validity](https://doi.org/10.1145/3745763) | 检验高阶单元在连续运动期间的几何有效性 |

**相关研究者**　[Mirela Ben-Chen](people.md#p-ben-chen-mirela) · [Mario Botsch](people.md#p-botsch-mario) · [Nuttapong Chentanez](people.md#p-chentanez-nuttapong) · [Keenan Crane](people.md#p-crane-keenan) · [Mathieu Desbrun](people.md#p-desbrun-mathieu) · [Xifeng Gao](people.md#p-gao-xifeng) · [Eitan Grinspun](people.md#p-grinspun-eitan) · [刘利刚 Ligang Liu](people.md#p-liu-ligang) · [Éric Paquette](people.md#p-paquette-eric) · [Mark Pauly](people.md#p-pauly-mark) · [Ulrich Pinkall](people.md#p-pinkall-ulrich) · [Peter Schröder](people.md#p-schroder-peter) · [Jonathan Richard Shewchuk](people.md#p-shewchuk-jonathan) · [Hang Si](people.md#p-si-hang)

**团队**　[Columbia Computer Graphics Group](people.md#g-columbia) · [Toronto Dynamic Graphics Project](people.md#g-toronto) · [NYU Geometric Computing Lab](people.md#g-nyu-gcl)

### 离散几何算子

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 三角曲面 | Meyer 等（2003）· [Discrete Differential-Geometry Operators for Triangulated 2-Manifolds](https://doi.org/10.1007/978-3-662-05105-4_2) | 余切权重、混合面积与曲率 |
| 离散 Laplace 算子 | Wardetzky 等（2007）· [Discrete Laplace Operators: No Free Lunch](https://doi.org/10.2312/SGP/SGP07/033-037) | 局部性、对称性、正权重与线性精确性的相容条件 |
| 有限元外微分 | Arnold 等（2010）· [Finite Element Exterior Calculus: From Hodge Theory to Numerical Stability](https://sites.math.rutgers.edu/~falk/papers/bull1278.pdf) | 离散复形、交换投影与稳定性 |
| 带权剖分 | de Goes 等（2014）· [Weighted Triangulations for Geometry Processing](https://doi.org/10.1145/2602143) | 联合调整顶点与权重，构造原始和对偶网格 |
| 切向量场 | Azencot 等（2014）· [Functional Fluids on Surfaces](https://ddg.num.math.uni-goettingen.de/pdf/ff-surf.pdf) | 用对函数的作用表示曲面上的流动 |
| 对偶体积 | Jacobson（2024）· [Optimized Dual-Volumes for Tetrahedral Meshes](https://doi.org/10.1111/cgf.15133) | 四面体网格上的对偶体积构造与优化 |
| 非平凡拓扑 | Abt 等（2026）· [Adaptive Fluid Cohomology on Surfaces](https://arxiv.org/abs/2607.12001) | 曲面流动的循环自由度与上同调 |

**相关研究者**　[Max Wardetzky](people.md#p-wardetzky-max) · [Albert Chern](people.md#p-chern-albert) · [Yiying Tong](people.md#p-tong-yiying)

**团队**　[Caltech Geometry Group](people.md#g-caltech-geom)

### 网格离散

| 离散 | 基本方程 | 局部结构 |
| --- | --- | --- |
| 有限差分（FDM） | 用模板近似导数 | 节点、单元中心或面采样，边界模板 |
| 有限体积（FVM） | 控制体上的积分守恒 | 面通量、重构与限制器，邻接单元内通量抵消 |
| 连续有限元（FEM） | 弱式或离散能量的一阶变分 | 共享形函数、单元积分、质量和刚度装配 |
| 间断 Galerkin（DG） | 分片弱式与数值通量 | 单元独立多项式、界面迹与罚项 |
| 虚单元（VEM） | 多项式投影与稳定项 | 多边形和多面体上的自由度与矩 |
| 谱方法 | 展开系数与模态方程 | 基函数正交性、截断和混叠 |

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 交错差分 | Harlow、Welch（1965）· [Marker-and-Cell（MAC）](https://doi.org/10.1063/1.1761178 "Numerical Calculation of Time-Dependent Viscous Incompressible Flow of Fluid with Free Surface") | 压力位于单元中心，法向速度位于单元面 |
| 双曲守恒律 | LeVeque（2002）· [Finite Volume Methods for Hyperbolic Problems](https://doi.org/10.1017/CBO9780511791253) | Riemann 问题、通量限制与高分辨率有限体积 |
| 椭圆方程 | Arnold 等（2002）· [Unified Analysis of Discontinuous Galerkin Methods for Elliptic Problems](https://doi.org/10.1137/S0036142901384162) | 统一比较间断 Galerkin 通量和稳定项 |
| 谱展开 | De Witt 等（2012）· [Fluid simulation using Laplacian eigenfunctions](https://doi.org/10.1145/2077341.2077351) | 将速度投影到 Laplace 算子的无散特征场 |
| 高阶输运 | Edwards、Bridson（2014）· [Detailed water with coarse grids](https://doi.org/10.1145/2601097.2601167) | 间断 Galerkin 离散与显式液面网格 |
| 多面体 | Tao 等（2022）· [VEMPIC](https://doi.org/10.1145/3528223.3530138 "VEMPIC: particle-in-polyhedron fluid simulation for intricate solid boundaries") | 用虚单元离散复杂固体边界附近的流体 |
| 多边形与多面体 | Liu 等（2026）· [Polytopal Discretizations for Elliptic PDEs](https://courant.nyu.edu/gcl/papers/2026-polytopal.pdf) | 比较扩散、弹性问题上的误差和计算成本 |
| 动理学通量重构 | Xu、Zhang、Liu（2026）· [Kinetic Predicted-Moment Flux Reconstruction for High-Order High-Performance Fluid Simulation](https://kpm-fr.zike.graphics/) | 以预测矩构造高阶通量，减少动理学流体模拟所需的存储 |

**相关研究者**　[Jonathan M. Cohen](people.md#p-cohen-jonathan) · [Takashi Kanai](people.md#p-kanai-takashi) · [Doyub Kim](people.md#p-kim-doyub) · [Chenfeng Li](people.md#p-li-chenfeng) · [Wei Li](people.md#p-li-wei) · [刘晓培 Xiaopei Liu](people.md#p-liu-xiaopei) · [Ken Museth](people.md#p-museth-ken) · [Eftychios Sifakis](people.md#p-sifakis-eftychios) · [Ye Zhao](people.md#p-zhao-ye)

### 体积离散与锁定

| 病态响应 | 原因与识别 | 离散对照 |
| --- | --- | --- |
| 体积锁定 | 体积模量增大，低阶位移空间难以满足近似等体积约束 | 位移–压力混合元、体积应变投影、选择性减缩积分 |
| 剪切锁定 | 薄板与细梁弯曲时，横向剪切离散无法逼近零剪切极限 | 混合插值、假定剪应变，比较减薄过程中的归一化挠度 |
| 膜锁定 | 薄壳的近等距弯曲诱发虚假面内应变 | 混合应变与高阶插值，记录膜能与弯曲能之比 |
| 沙漏模态 | 欠积分单元中出现非刚体零能变形 | 积分阶数、零空间维数、稳定化能量与网格敏感性 |

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 薄板弯曲 | Bathe、Dvorkin（1985）· [A Four-Node Plate Bending Element Based on Mindlin/Reissner Plate Theory and a Mixed Interpolation](https://doi.org/10.1002/nme.1620210213) | 以混合插值缓解 Mindlin–Reissner 四节点板元的剪切锁定 |
| 体积约束 | Irving 等（2007）· [Volume conserving finite element simulations of deformable models](https://doi.org/10.1145/1276377.1276394) | 混合变量处理近不可压缩材料 |
| 二次单元 | Bargteil、Cohen（2014）· [Animation of Deformable Bodies with Quadratic Bézier Finite Elements](https://doi.org/10.1145/2567943) | 用 Bézier 基表示体形变 |
| 体积锁定 | Frâncu 等（2021）· [Locking-Proof Tetrahedra](https://doi.org/10.1145/3444949) | 改造四面体离散以减轻不可压缩极限下的过硬响应 |
| 单元比较 | Schneider 等（2022）· [A Large-Scale Comparison of Tetrahedral and Hexahedral Elements](https://doi.org/10.1145/3508372 "A Large-Scale Comparison of Tetrahedral and Hexahedral Elements for Solving Elliptic PDEs with the Finite Element Method") | 四面体、六面体与基函数阶数对精度和代价的影响 |
| 混合有限元 | Ruan 等（2024）· [MiNNIE](https://doi.org/10.1145/3687758 "MiNNIE: a Mixed Multigrid Method for Real-time Simulation of Nonlinear Near-Incompressible Elastics") | 耦合位移和辅助变量的多层求解 |
| 数值积分 | Daviet 等（2025）· [Neurally Integrated Finite Elements for Differentiable Elasticity on Evolving Domains](https://doi.org/10.1145/3727874) | 面向可微弹性的神经积分规则 |

**离散检查**　刚体运动与常应变补片 · 一致或集中质量 · 体积锁定 · 欠积分零能模态 · 位移与压力空间的 inf-sup 稳定性

**关联**　[有限元法](solids.md#有限元法fem) · [多层求解](solvers.md#多层求解与域分解)

### 嵌入与非贴体离散

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 拓扑嵌入 | Nesme 等（2009）· [Preserving topology and elasticity for embedded deformable models](https://doi.org/10.1145/1531326.1531358) | 区分同一背景单元内互不相连的材料 |
| 非均匀介质 | Kharevych 等（2009）· [Numerical coarsening of inhomogeneous elastic materials](https://doi.org/10.1145/1531326.1531357) | 将细尺度异质刚度粗化到低分辨率单元 |
| 边界元 | Hahn、Wojtan（2015）· [High-resolution brittle fracture simulation with boundary elements](https://doi.org/10.1145/2766896) | 用边界积分计算脆性材料的断裂 |
| 高阶嵌入 | Longva 等（2020）· [Higher-order finite elements for embedded simulation](https://doi.org/10.1145/3414685.3417853) | 在物体与背景单元的交集上进行高阶积分 |
| 动态边界元 | Sugimoto 等（2022）· [Surface-Only Dynamic Deformables using a Boundary Element Method](https://doi.org/10.1111/cgf.14625) | 以表面自由度表示动态形变 |
| 扩展有限元 | Ton‐That 等（2024）· [Generalized eXtended Finite Element Method for Deformable Cutting via Boolean Operations](https://doi.org/10.1111/cgf.15184) | 用富集空间表示不连续形变 |
| FEM 与 MPM | Li 等（2024）· [A Dynamic Duo of Finite Elements and Material Points](https://www.physicsbasedanimation.com/2024/07/27/a-dynamic-duo-of-finite-elements-and-material-points/) | 联合使用有限元节点和材料点 |

## 粒子、场与界面

### 核近似与无网格法

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 核估计 | Lucy（1977）· [A numerical approach to the testing of the fission hypothesis](https://doi.org/10.1086/112164) | 由随体粒子和光滑核构造场值 |
| SPH | Gingold、Monaghan（1977）· [Smoothed particle hydrodynamics: theory and application to non-spherical stars](https://doi.org/10.1093/mnras/181.3.375) | 由粒子质量、密度与核梯度离散流体方程 |
| MPS | Koshizuka、Oka（1996）· [Moving-Particle Semi-Implicit Method for Fragmentation of Incompressible Fluid](https://doi.org/10.13182/nse96-a24205) | 粒子邻域算子与压力半隐式更新 |
| 图形学 SPH | Müller 等（2003）· [Particle-Based Fluid Simulation for Interactive Applications](https://matthias-research.github.io/pages/publications/sca03.pdf) | 压力、黏性和表面力的粒子离散 |
| 形状匹配 | Müller 等（2005）· [Meshless Deformations Based on Shape Matching](https://doi.org/10.1145/1073204.1073216) | 由点集拟合刚体变换和目标位置 |
| 无网格弹性 | Faure 等（2011）· [Sparse meshless models of complex deformable solids](https://doi.org/10.1145/2010324.1964968) | 用稀疏控制点描述复杂固体 |
| 移动控制体 | de Goes 等（2015）· [Power Particles](https://www.geometry.caltech.edu/pubs/dGWH%2B15.pdf) | 以加权 Voronoi 单元体积约束粒子运动 |
| 随机离散 | Sawhney、Crane（2020）· [Monte Carlo Geometry Processing](https://doi.org/10.1145/3386569.3392374 "Monte Carlo geometry processing: a grid-free approach to PDE-based methods on volumetric domains") | 用随机路径估计几何域上的 PDE 解 |
| 随机流体 | Rioux-Lavoie 等（2022）· [A Monte Carlo Method for Fluid Simulation](https://cs.uwaterloo.ca/~thachisu/mcfluid.pdf) | 以随机采样估计流体场，比较采样误差与方差 |
| 粒子断裂 | Probst、Teschner（2026）· [An SPH Method for Elastoplastic Fracture with St. Venant-Kirchhoff Elasticity](https://doi.org/10.1145/3872758) | 弹塑性应力与粒子间断裂 |

**相关研究者**　[Dan Koschier](people.md#p-koschier-dan)

**关联**　[光滑粒子流体动力学](sph.md) · [颗粒与材料点](mpm.md#材料点法mpm)

### 粒子与背景网格

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| PIC | Harlow（1962）· [The particle-in-cell method for numerical solution of problems in fluid dynamics](https://doi.org/10.2172/4769185) | 粒子向网格累积质量和动量，插值网格速度 |
| FLIP | Brackbill、Ruppel（1986）· [FLIP: A method for adaptively zoned, particle-in-cell calculations of fluid flows in two dimensions](https://doi.org/10.1016/0021-9991%2886%2990211-1) | 回传网格速度增量，保留粒子速度细节 |
| MPM | Sulsky 等（1994）· [A Particle Method for History-Dependent Materials](https://www.sciencedirect.com/science/article/pii/0045782594901120) | 材料点携带历史，背景网格计算动量平衡 |
| 沙粒 | Zhu、Bridson（2005）· [Animating sand as a fluid](https://www.cs.ubc.ca/~rbridson/docs/zhu-siggraph05-sandfluid.pdf) | 用混合粒子网格方法模拟颗粒介质 |
| APIC | Jiang 等（2015）· [The affine particle-in-cell method](https://www.disneyanimation.com/publications/the-affine-particle-in-cell-method/) | 传递局部仿射速度场与角动量 |
| PolyPIC | Fu 等（2017）· [A polynomial particle-in-cell method](https://www.math.ucdavis.edu/~jteran/papers/FGGJT17.pdf) | 用高阶局部多项式提高速度传递精度 |
| MLS-MPM | Hu 等（2018）· [MLS-MPM](https://yuanming.taichi.graphics/publication/2018-mlsmpm/ "A moving least squares material point method with displacement discontinuity and two-way rigid body coupling") | 从移动最小二乘近似推导传递和内力 |
| 界面积分 | Fang 等（2020）· [IQ-MPM](https://doi.org/10.1145/3386569.3392438 "IQ-MPM: an interface quadrature material point method for non-sticky strongly two-way coupled nonlinear solids and fluids") | 对材料界面使用独立积分样本 |
| 时空传递 | Braun 等（2026）· [Spatiotemporal FLIP for Fast Free-Surface and Two-Phase Simulation with Very Large Time Steps](https://ge.in.tum.de/publications/spatiotemporal-flip/) | 在时空中组织 FLIP 速度传递 |

**相关研究者**　[胡渊鸣 Yuanming Hu](people.md#p-hu-yuanming) · [蒋陈凡夫 Chenfanfu Jiang](people.md#p-jiang-chenfanfu) · [Deborah Sulsky](people.md#p-sulsky-deborah)

### 压力投影与输运

| 步骤 | 常密度不可压缩流 | 检验 |
| --- | --- | --- |
| 预测 | 对流、体力和黏性给出预测速度 $u^*$ | 轨迹积分、数值扩散、边界外采样 |
| 压力 | 离散散度 $D$、梯度 $G$，求解 $DGp=(\rho/\Delta t)Du^*$ | 边界通量相容性，纯 Neumann 连通分量的常量零空间 |
| 投影 | $u^{n+1}=u^*-\Delta t\,Gp/\rho$ | 散度、壁面法向速度、动能变化 |

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 半拉格朗日法 | Stam（1999）· [Stable Fluids](https://graphics.stanford.edu/courses/cs448-01-spring/papers/stam.pdf) | 回溯轨迹、插值和压力投影 |
| 输运校正 | Kim 等（2005）· [FlowFixer](https://diglib.eg.org/items/e446fc6e-73e7-4808-b5da-918c049dacc0) | 正反向输运估计并补偿误差 |
| MacCormack | Selle 等（2008）· [An Unconditionally Stable MacCormack Method](https://doi.org/10.1007/s10915-007-9166-4) | 预测校正与极值处理 |
| 守恒输运 | Lentine 等（2011）· [Mass and momentum conservation for fluid simulation](https://doi.org/10.1145/2019406.2019419) | 控制插值造成的质量和动量损失 |
| 压力变分 | Batty 等（2007）· [A fast variational framework for accurate solid-fluid coupling](https://www.cs.ubc.ca/labs/imager/tr/2007/Batty_VariationalFluids/) | 在速度空间最小化动能变化并满足约束 |
| 协向量 | Nabizadeh 等（2022）· [Covector fluids](https://cseweb.ucsd.edu/~viscomp/projects/SIG22CovectorFluids/) | 按流映射的雅可比变换输运协向量 |
| 神经流映射 | Deng 等（2023）· [Fluid Simulation on Neural Flow Maps](https://yitongdeng-projects.github.io/neural_flow_maps_webpage/) | 用时空速度表示重建长轨迹 |
| 流映射组合 | Sun 等（2025）· [Leapfrog Flow Maps for Real-Time Fluid Simulation](https://yuchen-sun-cg.github.io/projects/lfm/) | 交错更新映射以减少长程回溯开销 |

**关联**　[对流与数值耗散](fluids.md#对流与数值耗散) · [压力投影与边界](fluids.md#压力投影与边界) · [流映射](fluids.md#流映射flow-maps)

**相关研究者**　[Toshiya Hachisuka](people.md#p-hachisuka-toshiya) · [Byungmoon Kim](people.md#p-kim-byungmoon) · [Jarek Rossignac](people.md#p-rossignac-jarek) · [Andrew Selle](people.md#p-selle-andrew)

### 运动边界与界面

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 体积分数 | Hirt、Nichols（1981）· [Volume of Fluid（VOF）](https://doi.org/10.1016/0021-9991%2881%2990145-5 "Volume of fluid (VOF) method for the dynamics of free boundaries") | 以单元体积分数表示和输运自由表面 |
| 水平集 | Osher、Sethian（1988）· [Level Set](https://doi.org/10.1016/0021-9991%2888%2990002-2 "Fronts propagating with curvature-dependent speed: Algorithms based on Hamilton-Jacobi formulations") | 以隐式函数零水平集跟踪移动界面 |
| 跳跃条件 | Fedkiw 等（1999）· [Ghost Fluid Method](https://doi.org/10.1006/jcph.1999.6236 "A Non-oscillatory Eulerian Approach to Interfaces in Multimaterial Flows (the Ghost Fluid Method)") | 用虚拟状态处理界面两侧不同的方程数据 |
| 粒子水平集 | Enright 等（2002）· [A Hybrid Particle Level Set Method for Improved Interface Capturing](https://doi.org/10.1006/jcph.2002.7166) | 由逃逸粒子修正数值耗散引起的界面误差 |
| 显式三角网格 | Brochu、Bridson（2009）· [El Topo](https://www.cs.ubc.ca/labs/imager/tr/2009/eltopo/eltopo.html) | 局部拓扑操作和无穿透表面演化 |
| 狭窄通道 | Azevedo 等（2016）· [Preserving geometry and topology for fluid flows with thin obstacles and narrow gaps](https://cs.uwaterloo.ca/~c2batty/papers/Azevedo2016.pdf) | 保留薄障碍与窄缝的局部连通性 |
| 粒子表面 | Dagenais 等（2017）· [Detail-Preserving Explicit Mesh Projection and Topology Matching for Particle-Based Fluids](https://profs.etsmtl.ca/epaquette/research/Papers/Dagenais.2017/) | 显式投影并匹配粒子液体的界面拓扑 |
| 多材料 | Heiss-Synak 等（2024）· [Multi-Material Mesh-Based Surface Tracking with Implicit Topology Changes](https://visualcomputing.ist.ac.at/publications/2024/SDTF/) | 显式维护多相交界和表面拓扑 |

**相关研究者**　[Stanley Osher](people.md#p-osher-stanley) · [James A. Sethian](people.md#p-sethian-james)

### 材料间的交换

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 流固动量 | Robinson-Mosher 等（2008）· [Two-way coupling of fluids to rigid and deformable solids and shells](https://physbam.stanford.edu/papers/stanford2008-01.pdf) | 耦合压力与刚体、变形体速度 |
| 粒子与刚体 | Akinci 等（2012）· [Versatile rigid-fluid coupling for incompressible SPH](https://doi.org/10.1145/2185520.2185558) | 采样边界体积并交换成对作用力 |
| 切割单元 | Zarifi、Batty（2017）· [A positive-definite cut-cell method for strong two-way coupling between fluids and deformable bodies](https://doi.org/10.1145/3099564.3099572) | 在移动边界单元上构造正定双向耦合系统 |
| 湿织物 | Fei 等（2018）· [A multi-scale model for simulating liquid-fabric interactions](https://doi.org/10.1145/3197517.3201392) | 分离纱线间的吸液、表面水和外部水体 |
| 多孔介质 | Tampubolon 等（2017）· [Multi-species simulation of porous sand and water mixtures](https://doi.org/10.1145/3072959.3073651) | 多组分材料点、孔隙与相间作用 |
| 格子玻尔兹曼 | Xiao 等（2026）· [Volume-Preserving LBM-MPM Coupling](https://s2026.conference-schedule.org/presentation/?id=papers_297&sess=sess108) | 离散速度分布的碰撞、迁移与材料点体积耦合 |

**关联**　[界面与拓扑变化](coupling.md#界面边界与拓扑变化) · [格子玻尔兹曼法](fluids.md#格子玻尔兹曼法) · [局部加密 LBM](https://researchconnect.stonybrook.edu/en/publications/flow-simulation-with-locally-refined-lbm/)

## 精度、稳定性与计算性能

**相关研究者**　[Mario Botsch](people.md#p-botsch-mario) · [Teseo Schneider](people.md#p-schneider-teseo)

### 误差分解

| 来源 | 对照实验 | 量化指标 |
| --- | --- | --- |
| 模型与边界 | 用独立载荷、不同试样或不同尺度检验 | 位移、载荷曲线、松弛与屈曲阈值 |
| 空间离散 | 固定时步与充分收敛的求解器，细化网格或增加阶数 | 场的 $L^2$ 误差、能量范数、应力与通量误差 |
| 时间离散 | 固定空间模型，逐次减半时间步 | 相位、幅值、守恒量与观测阶 $\log_2(e_h/e_{h/2})$ |
| 迭代误差 | 对同一离散系统收紧线性与非线性容差 | 残差、约束违背和解的变化 |
| 采样与几何 | 重复独立试验，与解析或高精度几何对照 | 方差、置信区间、体积、法向与最小间隙 |

### 校准与不确定性

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 贝叶斯校准 | Kennedy、O’Hagan（2001）· [Bayesian Calibration of Computer Models](https://doi.org/10.1111/1467-9868.00294) | 联合处理模拟参数、模型偏差和观测误差 |
| 测量误差 | JCGM（2008）· [Evaluation of Measurement Data — Guide to the Expression of Uncertainty in Measurement](https://doi.org/10.59161/JCGM100-2008E) | 区分重复观测与其他信息来源，传播标准不确定度 |

| 环节 | 要素 | 报告量 |
| --- | --- | --- |
| 仪器标定 | 尺度、传感器零点、坐标对齐和时间同步 | 校准系数、分辨率、重复观测的均值与协方差 |
| 材料标定 | 独立拉伸、压缩、弯曲与松弛试验 | 参数区间、加载速度与历史依赖 |
| 传播 | 小扰动下用灵敏度矩阵 $J$ 估算 $\Sigma_y\approx J\Sigma_xJ^\mathsf{T}$，非线性强时比较样本传播 | 预测区间、输出相关性和灵敏度排序 |
| 独立验证 | 更换试样、载荷、几何与边界条件，分开记录离散误差和实验散布 | 预测残差、区间覆盖率、系统偏差与失效条件 |

**关联**　[辨识与验证](inverse.md#辨识与验证) · [数据划分与外推](learning.md#数据划分与外推)

### 典型权衡

| 选择 | 需同时记录的量 |
| --- | --- |
| 细网格与高阶单元 | 几何误差、自由度、积分点、装配与求解耗时 |
| 显式与[隐式时间积分](integration.md#时间积分与稳定性) | 稳定步长、相位与阻尼、单位模拟时间成本 |
| 完整空间与[模型降阶](solvers.md#降阶自适应与并行计算) | 离线训练、投影误差、在线残差评价和接触开销 |
| 全局加密与局部加密 | 误差分布、转移损失、负载不均、峰值内存 |

### 数值正确性与感知

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 验证与确认 | Oberkampf、Trucano（2002）· [Verification and Validation in Computational Fluid Dynamics](https://doi.org/10.1016/S0376-0421(02)00005-2) | 离散误差估计、代码验证和独立物理实验 |
| 碰撞感知 | Reitsma、O’Sullivan（2008）· [Effect of Scenario on Perceptual Sensitivity to Errors in Animation](https://www.cs.cmu.edu/~psar/info/apgv08_scenario.pdf) | 比较场景和任务改变后观察者的误差敏感度 |
| 液体感知 | Um 等（2017）· [Perceptual Evaluation of Liquid Simulation Methods](https://www.cs.cit.tum.de/fileadmin/w00cfj/cg/Research/Publications/2017/um2017sig.pdf) | 在受控渲染条件下比较不同液体模拟结果 |
| 细长结构 | Romero 等（2021）· [Physical Validation of Simulators in Computer Graphics](https://doi.org/10.1145/3450626.3459931 "Physical validation of simulators in computer graphics: a new framework dedicated to slender elastic structures and frictional contact") | 以可复现实验检验大形变和摩擦接触 |

**相关研究者**　[Kiwon Um](people.md#p-um-kiwon)

### 数据与基准

| 问题 | 解析解、实验或测试集 | 观测量 |
| --- | --- | --- |
| 线弹性与扩散 | 常应变补片 · 制造解 · [多面体基准](https://courant.nyu.edu/gcl/papers/2026-polytopal.pdf) | 线性精确度、空间收敛阶和边界通量 |
| 细结构 | [杆与摩擦实验](https://doi.org/10.1145/3450626.3459931) · [壳弯曲](https://s2026.conference-schedule.org/presentation/?id=papers_1148&sess=sess102) | 静态曲线、曲率、临界载荷、网格依赖性 |
| 流体 | Taylor–Green 涡 · Poiseuille 流 · [自由面实验](fluids.md#数据与基准) | 解析衰减、速度剖面、压力降与液面漂移 |
| 接触几何 | [CCD 基准](https://continuous-collision-detection.github.io/tight_inclusion/) · [接触模型](https://arxiv.org/abs/2304.06372) | 漏检、误报、碰撞时间与穿透距离 |

### 可复现实验

| 记录 | 要素 |
| --- | --- |
| 场景 | 几何与网格版本、单位、材料与载荷、初始状态、边界数据 |
| 算法 | 离散阶数、积分规则、步长和终止条件、接触厚度、随机种子 |
| 成本 | 精度类型、硬件与线程数、预处理和每步耗时、峰值内存 |
| 参考与输出 | 制造解或独立测量、误差范数、收敛图、原始轨迹与相机 |

**记录与案例**　[图形学代码复现记录](https://github.com/GraphicsReplicability/replicability.graphics) · [编程与论文复现](guide.md#编程与论文复现)

## 学习与实现

### 教材与综述

| 主题 | 资料 |
| --- | --- |
| 经典力学与动画 | [Foundations of Physically Based Modeling and Animation](https://www.routledge.com/Foundations-of-Physically-Based-Modeling-and-Animation/House-Keyser/p/book/9781315373140) · [Physics-Based Animation](https://iphys.wordpress.com/2020/01/12/free-textbook-physics-based-animation/) · [Physics-Based Simulation](https://phys-sim-book.github.io/) |
| 非线性有限元 | Bonet、Wood · [Nonlinear Continuum Mechanics for Finite Element Analysis](https://doi.org/10.1017/CBO9780511755446) |
| 变形与断裂 | [Physically Based Deformable Models in Computer Graphics](https://onlinelibrary.wiley.com/doi/10.1111/j.1467-8659.2006.01000.x) · [A Survey of Physically Based Simulation of Cuts in Deformable Bodies](https://doi.org/10.1111/cgf.12528) |
| 网格生成 | [Quad-Mesh Generation and Processing: A Survey](https://cgg.unibe.ch/publications/quad-survey/QuadMeshingSurveyCGF.pdf) · [Hex-Mesh Generation and Processing: A Survey](https://arxiv.org/abs/2202.12670) |
| 网格质量 | [A Survey of Indicators for Mesh Quality Assessment](https://doi.org/10.1111/cgf.14779) |
| 流体与粒子 | [Fluid Simulation for Computer Graphics](https://www.routledge.com/Fluid-Simulation-for-Computer-Graphics-Second-Edition/Bridson/p/book/9781482232837) · [Physics-Based Fluid Simulation in Computer Graphics: Survey, Research Trends, and Challenges](https://doi.org/10.1007/s41095-023-0368-y) · [A Survey on SPH Methods in Computer Graphics](https://animation.rwth-aachen.de/publication/0577/) |
| 多物理场 | [Multiphysics Simulation Methods in Computer Graphics](https://doi.org/10.1111/cgf.70082) |

### 课程与讲义

| 课程 | 资料 |
| --- | --- |
| Physically Based Modeling | [Witkin 与 Baraff](https://www.cs.cmu.edu/~baraff/sigcourse/index.html) · [约束讲义](https://www.cs.cmu.edu/~baraff/pbm/constraints.pdf) |
| 离散微分几何 | [离散微分几何](https://www.cs.cmu.edu/~kmcrane/Projects/DGPDEC/index.html) · [SIGGRAPH 离散微分几何课程](https://geometry.caltech.edu/pubs/GSD06.pdf) |
| 连续介质 | [三维固体教程](https://viterbi-web.usc.edu/~jbarbic/femdefo/) · [网格流体教程](https://www.cs.ubc.ca/~rbridson/fluidsimulation/) · [材料点法讲义](https://alexey.stomakhin.com/research/siggraph2016_mpm.pdf) |
| 粒子与动力学 | [SPH 教程](https://sph-tutorial.physics-simulation.org/) · [LBM 课程（2026）](https://s2026.conference-schedule.org/presentation/?id=gensub_311&sess=sess192) · [多物理场课程](https://multi.physics-simulation.org/) |

### 实现与工具

| 方向 | 实现 |
| --- | --- |
| 网格生成 | [Triangle](https://www.cs.cmu.edu/~quake/triangle.html) · [TetGen](https://wias-berlin.de/software/index.jsp?id=TetGen) · [fTetWild](https://github.com/wildmeshing/fTetWild) · [Gmsh](https://gmsh.info/) |
| 离散几何 | [libigl](https://libigl.github.io/) · [geometry-central](https://geometry-central.net/) · [CGAL](https://www.cgal.org/) |
| 有限元 | [PolyFEM](https://github.com/polyfem/polyfem) · [Vega FEM](https://viterbi-web.usc.edu/~jbarbic/vega/) · [MFEM](https://mfem.org/) · [FEniCSx](https://fenicsproject.org/) |
| 粒子和网格流体 | [Jet](https://github.com/doyubkim/fluid-engine-dev) · [Mantaflow](https://github.com/thunil/mantaflow) · [SPlisHSPlasH](https://github.com/InteractiveComputerGraphics/SPlisHSPlasH) · [Taichi MPM](https://github.com/yuanming-hu/taichi_mpm) |

[问题索引](#问题索引) · [方法索引](#方法索引) · [课程与讲座](courses.md) · [教材与综述](literature.md) · [软件与工具](software.md) · [研究者与团队](people.md) · [首页](../README.md)
