# 变形体与有限元

[English](en/solids.md) · [首页](../README.md) · [研究地图](../README.md#研究地图) · [问题索引](#问题索引) · [基础与综述](#基础与综述) · [课程、代码与基准](#课程代码与基准) · [评价与实现](#评价与实现) · [研究者与团队](people.md)

[可变形固体、断裂与切割](#可变形固体断裂与切割) · [有限元法（FEM）](#有限元法fem) · [历史相关材料与耦合](#历史相关材料与耦合) · [模拟规模与求解](#模拟规模与求解) · [断裂与切割](#断裂与切割) · [反演、设计与验证](#反演设计与验证) · [文献、课程与实现](#文献课程与实现)

## 问题索引

| 对象与任务 | 技术路线 |
| --- | --- |
| 体积变形、形状控制与空间表示 | [变形模型](#变形模型) · [材料与表示的选择](#材料与表示的选择) · [无网格、欧拉与边界方法](#无网格欧拉与边界方法) |
| 连续力学、本构、单元与积分 | [从连续模型到离散计算](#从连续模型到离散计算) · [代表文献](#代表文献) · [单元与数值积分](#单元与数值积分) · [体网格与复杂边界](#体网格与复杂边界) · [近不可压缩与锁死](#近不可压缩与锁死) |
| 永久形变、松弛、驱动与介质交换 | [黏弹、塑性与流动](#黏弹塑性与流动) · [主动材料与流固作用](#主动材料与流固作用) |
| 高刚度、在线更新、降阶与多尺度 | [弹性时间步与非线性迭代](#弹性时间步与非线性迭代) · [模态、子空间与超降阶](#模态子空间与超降阶) · [刚化、粗化与均质化](#刚化粗化与均质化) |
| 起裂、扩展、碎块、工具与拓扑 | [裂纹与损伤](#裂纹与损伤) · [碎块与断裂控制](#碎块与断裂控制) · [工具切割与拓扑更新](#工具切割与拓扑更新) |
| 材料标定、主动设计、接触与基准 | [实测与材料设计](#实测与材料设计) · [可微形变与自接触](#可微形变与自接触) · [评价与实现](#评价与实现) |
| 资料、软件与复现实验 | [基础与综述](#基础与综述) · [课程、代码与基准](#课程代码与基准) |

## 可变形固体、断裂与切割

### 变形模型

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 弹性体 | Terzopoulos 等（1987）· [Elastically deformable models](https://authors.library.caltech.edu/records/xreq5-2e928) | 以度量变化和弯曲能描述曲线、曲面和体的变形 |
| 刚性与弹性分解 | Terzopoulos、Witkin（1988）· [Physically based models with rigid and deformable components](https://doi.org/10.1109/38.20317) | 整体运动与相对变形分开演化 |
| 层次角色 | Chadwick 等（1989）· [Layered construction for deformable animated characters](https://doi.org/10.1145/74333.74358) | 骨骼、可变形体积和外表面分层 |
| 交互式弹性 | James、Pai（1999）· [ArtDefo: accurate real time deformable objects](https://doi.org/10.1145/311535.311542) | 预计算边界响应，更新表面位移与接触力 |
| 多分辨率 | Debunne 等（1999）· [Interactive multiresolution animation of deformable models](https://doi.org/10.1007/978-3-7091-6423-5_13) | 变形区域的局部细化与交互更新 |
| 弹簧方向性 | Bourguignon、Cani（2000）· [Controlling Anisotropy in Mass-Spring Systems](https://doi.org/10.1007/978-3-7091-6344-3_9) | 控制弹簧网络的方向响应与材料各向异性 |
| 形状匹配 | Müller 等（2005）· [Meshless deformations based on shape matching](https://www.research-collection.ethz.ch/entities/publication/4bef022f-eae6-47e0-9792-1437a64413a7) | 拟合粒子簇从静止构型到当前构型的变换，生成目标位置 |
| 格点匹配 | Rivers、James（2007）· [FastLSM: fast lattice shape matching for robust real-time deformation](https://doi.org/10.1145/1276377.1276480) | 在规则格点上复用重叠簇的统计量 |
| 定向粒子 | Müller、Chentanez（2011）· [Solid simulation with oriented particles](https://doi.org/10.1145/2010324.1964987) | 由粒子位置与方向联合描述局部形变 |
| 弹性标架 | Gilles 等（2011）· [Frame-based elastic models](https://www.cs.ubc.ca/paper/frame-based-elastic-models) | 用稀疏标架混合得到连续的空间变换 |
| 形状匹配单元 | Trusty 等（2021）· [The shape matching element method: direct animation of curved surface models](https://doi.org/10.1145/3450626.3459772) | 用局部匹配单元直接驱动曲面网格 |
| 物理参数 | Müller 等（2022）· [Physically Based Shape Matching](https://doi.org/10.1111/cgf.14618) | 将形状匹配与材料、几何和单元能量联系起来 |
| 大形变表面纹理 | Kalinov 等（2026）· [Physics-Inspired Procedural Texturing of Extremely Deformable Surfaces](https://doi.org/10.1145/3811353) | 随表面变形调整程序纹理尺度，保持纹理细节 |

**相关研究者**　[Adam Bargteil](people.md#p-bargteil-adam) · [Marie-Paule Cani](people.md#p-cani-marie-paule) · [黄劲 Jin Huang](people.md#p-huang-jin) · [Ladislav Kavan](people.md#p-kavan-ladislav) · [Egor Larionov](people.md#p-larionov-egor) · [David I. W. Levin](people.md#p-levin-david) · [Miguel A. Otaduy](people.md#p-otaduy-miguel) · [Demetri Terzopoulos](people.md#p-terzopoulos-demetri)

**团队**　[Toronto Dynamic Graphics Project](people.md#g-toronto)

**相关研究者**　[Marie-Paule Cani](people.md#p-cani-marie-paule) · [Alec Jacobson](people.md#p-jacobson-alec) · [Matthias Müller-Fischer](people.md#p-muller-matthias)

### 材料与表示的选择

| 响应 | 材料状态与未知量 | 离散与检验 |
| --- | --- | --- |
| 小应变与大转动 | 局部旋转、共旋坐标中的应变 | 检验纯转动是否产生内力，比较拉伸后的响应 |
| 大弹性与近不可压 | 变形梯度、体积比、偏应变及压力 | 体单元、混合离散，区分单元翻转、锁死和体积漂移 |
| 塑性压痕与黏弹回弹 | 塑性变形、硬化、松弛等历史变量 | 随动单元、材料点或参考映射，比较卸载残余与速率依赖 |
| 肌肉与纤维 | 静止纤维方向、激活量、被动基质 | 各向异性体单元，分别比较平行和垂直纤维拉伸 |
| 薄壳与细杆 | 中面度量和曲率、中心线与截面标架 | 弯曲、扭转、剪切和厚度变化分项验证 |
| 开裂与切割 | 损伤场、裂尖、断键或显式切面 | 区分由载荷驱动的起裂和给定工具轨迹的分割 |

### 无网格、欧拉与边界方法

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 点采样固体 | Müller 等（2004）· [Point Based Animation of Elastic, Plastic and Melting Objects](https://doi.org/10.1145/1028523.1028542) | 从邻域拟合变形梯度，更新弹性、塑性和熔化状态 |
| 稀疏无网格 | Faure 等（2011）· [Sparse meshless models of complex deformable solids](https://doi.org/10.1145/2010324.1964968) | 用稀疏控制量与采样点表示复杂体域 |
| 欧拉固体 | Levin 等（2011）· [Eulerian solid simulation with contact](https://doi.org/10.1145/2010324.1964931) | 在固定网格上输运参考位置并处理固体接触 |
| 点嵌入 | Jones 等（2014）· [Deformation embedding for point-based elastoplastic simulation](https://doi.org/10.1145/2560795) | 从点式弹塑性模拟重建稠密表面变形 |
| 解析弹性核 | De Goes、James（2017）· [Regularized kelvinlets: sculpting brushes based on fundamental solutions of elasticity](https://doi.org/10.1145/3072959.3073595) | 用正则化 Kelvin 基本解构造局部雕刻操作 |
| 动态弹性核 | De Goes、James（2018）· [Dynamic kelvinlets: secondary motions based on fundamental solutions of elastodynamics](https://doi.org/10.1145/3197517.3201280) | 由时变基本解生成次级形变 |
| 固体 SPH | Peer 等（2018）· [An Implicit SPH Formulation for Incompressible Linearly Elastic Solids](https://doi.org/10.1111/cgf.13317) | 粒子邻域上的线弹性与不可压约束隐式更新 |
| 动态边界元 | Sugimoto 等（2022）· [Surface‐Only Dynamic Deformables using a Boundary Element Method](https://doi.org/10.1111/cgf.14625) | 用边界未知量表示体弹性动力学 |
| 超弹性 SPH | Kee 等（2023）· [An Optimization‐based SPH Solver for Simulation of Hyperelastic Solids](https://doi.org/10.1111/cgf.14756) | 将粒子超弹性写成优化时间步 |
| 隐式几何 | Modi 等（2024）· [Simplicits: Mesh-Free, Geometry-Agnostic Elastic Simulation](https://doi.org/10.1145/3658184) | 在多种几何表示上学习形变基，无需先生成体网格 |

**关联**　[布料与薄壳](cloth.md#布料与薄壳) · [材料点法](mpm.md#材料点法mpm) · [SPH 粒子离散](sph.md#粒子离散的适用范围) · [软组织与仿生](characters.md#软组织与仿生)

## 有限元法（FEM）

### 从连续模型到离散计算

| 量 | 离散关系 | 检查项 |
| --- | --- | --- |
| 参考构型与位移 | 参考节点经过位移映射到当前位置，形函数在单元内插值 | 参考体积、节点顺序、雅可比符号和单位 |
| 形变梯度 F | 线性四面体用当前边矩阵乘参考边矩阵的逆，体积比 J = det F | 刚体转动、均匀伸缩、退化与翻转 |
| 储能与应力 | 超弹性单位参考体积能量对 F 的导数为第一类 Piola–Kirchhoff 应力 | 材料客观性、静止构型的应力、主方向 |
| 内力与切线 | 形函数梯度与应力收缩并积分，内力为离散势能负梯度 | 中心差分检验力和切线，单独记录切线投影 |
| 质量与外载 | 一致或集中质量，体力按体积积分，牵引按边界面积积分 | 总质量、重力合力、力矩与单位制 |
| 边界条件 | 固定位移消元或加约束，给定牵引进入外力，单侧接触限制间隙 | 反力、约束功、刚体零模态 |
| 平衡与动力学 | 准静态逐载荷步求平衡，动力学另计惯性、阻尼与外力 | 平衡残差、时序误差、机械能与耗散 |

**相关研究者**　[Jernej Barbič](people.md#p-barbic-jernej) · [David I. W. Levin](people.md#p-levin-david) · [李旻辰 Minchen Li](people.md#p-li-minchen) · [Daniele Panozzo](people.md#p-panozzo-daniele) · [Teseo Schneider](people.md#p-schneider-teseo) · [Eftychios Sifakis](people.md#p-sifakis-eftychios) · [Joseph Teran](people.md#p-teran-joseph) · [Ron Fedkiw](people.md#p-fedkiw-ron) · [Geoffrey Irving](people.md#p-irving-geoffrey)

### 代表文献

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 共旋分解 | Müller 等（2002）· [Stable Deformations Using Stiffness Warping](https://csbio.unc.edu/mcmillan/pubs/SSCA02_muller.pdf) | 以局部旋转修正线性刚度产生的大转动伪力 |
| 有限体积离散 | Teran 等（2003）· [Finite Volume Methods for the Simulation of Skeletal Muscle](https://graphics.stanford.edu/papers/fvm_sig03/) | 将四面体应力映射到节点受力，加入肌纤维贡献 |
| 翻转单元 | Irving 等（2004）· [Invertible finite elements for robust simulation of large deformation](https://www.math.ucdavis.edu/~jteran/papers/ITF04.pdf) | 带符号的奇异值分解把应力计算延拓到翻转状态 |
| 准静态组织 | Teran 等（2005）· [Robust Quasistatic Finite Elements and Flesh Simulation](https://diglib.eg.org/items/4298110a-8085-4d14-a925-b683cc125b9e) | 修正切线刚度的不定方向，迭代求大形变平衡 |
| StVK | Kikuuwe 等（2009）· [An edge-based computationally efficient formulation of Saint Venant-Kirchhoff tetrahedral finite elements](https://doi.org/10.1145/1477926.1477934) | 按边组织 Saint Venant–Kirchhoff 单元的弹性力计算 |
| 距旋转能量 | Chao 等（2010）· [A simple geometric model for elastic deformations](https://doi.org/10.1145/1778765.1778775) | 以变形梯度到旋转群的距离描述弹性 |
| 退化构型 | Civit‐Flores、Susín（2014）· [Robust Treatment of Degenerate Elements in Interactive Corotational FEM Simulations](https://doi.org/10.1111/cgf.12351) | 处理共旋单元塌缩和局部旋转的不连续 |
| 稳定 Neo-Hookean | Smith 等（2018）· [Stable Neo-Hookean Flesh Simulation](https://www.tkim.graphics/NEO/StableNeoHookean2018.pdf) | 用体积项与畸变项构造大压缩下仍可计算的能量 |
| 谱分解 | Smith 等（2019）· [Analytic Eigensystems for Isotropic Distortion Energies](https://doi.org/10.1145/3241041) | 解析求解各向同性能量 Hessian 的特征值与特征方向 |
| 纤维翻转 | Kim 等（2019）· [Anisotropic elasticity for inversion-safety and element rehabilitation](https://doi.org/10.1145/3306346.3323014) | 各向异性纤维能量在单元退化和恢复中的响应 |
| 旋转不变性 | Lin 等（2024）· [Analytic rotation-invariant modelling of anisotropic finite elements](https://doi.org/10.1145/3666086) | 各向异性有限元的旋转不变量及其导数 |

**相关研究者**　[Theodore Kim](people.md#p-kim-theodore) · [Breannan Smith](people.md#p-smith-breannan) · [Joseph Teran](people.md#p-teran-joseph)

**团队**　[Pixar Research](people.md#g-pixar)

### 单元与数值积分

| 近似空间 | 求积与自由度 | 误差来源 |
| --- | --- | --- |
| 线性四面体 | 单元内 F 为常量，均匀超弹性能量可单点积分 | 扁单元条件数、近不可压锁死，质量矩阵另行积分 |
| 三线性六面体 | 等参映射，多点高斯积分，减缩积分可配稳定化 | 畸变、体积锁死及欠积分零能模式 |
| 高阶四面体与样条 | 边面或控制点自由度，提高曲面边界与位移近似阶数 | 几何映射阶次、非线性求积、内部翻转检查 |
| 混合单元 | 位移与压力分别插值，联合求解或局部凝聚 | 离散稳定性、压力振荡和体积误差 |
| 嵌入与切单元 | 背景网格与真实边界分离，按有效域求积 | 细薄连接、微小体积分数、跨界面支撑 |

### 体网格与复杂边界

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 四面体质量 | Alliez 等（2005）· [Variational tetrahedral meshing](https://doi.org/10.1145/1073204.1073238) | 通过变分优化改善网格结点与单元质量 |
| 隐式域 | Labelle、Shewchuk（2007）· [Isosurface stuffing: fast tetrahedral meshes with good dihedral angles](https://doi.org/10.1145/1276377.1276448) | 规则格点模板与等值面切分生成四面体 |
| 多面体 | Wicke 等（2007）· [A Finite Element Method on Convex Polyhedra](https://doi.org/10.1111/j.1467-8659.2007.01058.x) | 在凸多面体上构造有限元离散 |
| 调和基 | Martin 等（2008）· [Polyhedral Finite Elements Using Harmonic Basis Functions](https://doi.org/10.1111/j.1467-8659.2008.01293.x) | 求解局部调和问题生成多面体形函数 |
| 嵌入网格 | Nesme 等（2009）· [Preserving topology and elasticity for embedded deformable models](https://doi.org/10.1145/1531326.1531358) | 粗网格保留分离部件的拓扑和弹性 |
| 二次单元 | Bargteil、Cohen（2014）· [Animation of Deformable Bodies with Quadratic Bézier Finite Elements](https://doi.org/10.1145/2567943) | 以 Bézier 基提高四面体内变形的近似阶数 |
| 复杂输入 | Hu 等（2018）· [Tetrahedral meshing in the wild](https://doi.org/10.1145/3197517.3201353) | 从存在几何缺陷的三角网格构造容差内四面体网格 |
| 快速体网格 | Hu 等（2020）· [Fast tetrahedral meshing in the wild](https://doi.org/10.1145/3386569.3392385) | 以局部插入与优化提高复杂表面四面体化效率 |
| 高阶网格 | Jiang 等（2021）· [Bijective and coarse high-order tetrahedral meshes](https://doi.org/10.1145/3450626.3459840) | 为曲边四面体控制边界误差和映射双射性 |
| 样条薄壳 | Meng 等（2026）· [Efficient B-Spline Finite Elements for Cloth Simulation](https://simulation-intelligence.github.io/BS-Cloth/) | 以连续基函数离散曲率与膜应变 |
| 多胞体离散 | Liu 等（2026）· [Polytopal Discretizations for Elliptic PDEs](https://courant.nyu.edu/gcl/papers/2026-polytopal.pdf) | 比较椭圆问题在一般多边形和多面体网格上的离散 |
| 表面倒角 | Diazzi 等（2026）· [Surface chamfering for robust tetrahedral meshing](https://doi.org/10.1145/3811395) | 以表面倒角处理四面体剖分中的困难几何构型 |

**相关研究者**　[Mario Botsch](people.md#p-botsch-mario) · [Jiong Chen](people.md#p-chen-jiong) · [Xifeng Gao](people.md#p-gao-xifeng) · [Christian Hafner](people.md#p-hafner-christian) · [Yin Yang](people.md#p-yang-yin) · [Hang Si](people.md#p-si-hang)

**团队**　[NYU Geometric Computing Lab](people.md#g-nyu-gcl)

**关联**　[网格生成与离散几何](models.md#网格生成与离散几何) · [嵌入与非贴体离散](models.md#嵌入与非贴体离散)

### 近不可压缩与锁死

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 体积保持 | Irving 等（2007）· [Volume conserving finite element simulations of deformable models](https://doi.org/10.1145/1276377.1276394) | 离散体积变化并处理近不可压缩材料 |
| 六面体多层法 | Dick 等（2011）· [A real-time multigrid finite hexahedra method for elasticity simulation using CUDA](https://doi.org/10.1016/j.simpat.2010.11.005) | 规则六面体层次与并行弹性更新 |
| 位移与压力 | [混合有限元](#单元与数值积分) | 将压力作为独立变量，考察位移与压力空间的 inf-sup 稳定性 |
| 抗锁死四面体 | Frâncu 等（2021）· [Locking-Proof Tetrahedra](https://doi.org/10.1145/3444949) | 调整局部体积约束的离散，缓解体积锁死 |
| 单元比较 | Schneider 等（2022）· [A Large-Scale Comparison of Tetrahedral and Hexahedral Elements for Solving Elliptic PDEs with the Finite Element Method](https://doi.org/10.1145/3508372) | 在同类边界条件下比较四面体和六面体、阶次及代价 |
| 混合多重网格 | Ruan 等（2024）· [MiNNIE: a Mixed Multigrid Method for Real-time Simulation of Nonlinear Near-Incompressible Elastics](https://asia.siggraph.org/2024/presentation/?id=papers_148&sess=sess141) | 联立位移与压力，处理非线性近不可压材料 |

**关联**　[数值求解与优化](solvers.md#数值求解与优化) · [时间积分与稳定性](integration.md#时间积分与稳定性) · [增量势接触](contact.md#增量势接触ipc)

## 历史相关材料与耦合

### 黏弹、塑性与流动

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 非弹性模型 | Terzopoulos、Fleischer（1988）· [Modeling Inelastic Deformation: Viscoelasticity, Plasticity, Fracture](https://doi.org/10.1145/54852.378522) | 用材料历史描述永久形变、延迟响应和破坏 |
| 虚拟黏土 | Dewaele、Cani（2004）· [Interactive Global and Local Deformations for Virtual Clay](https://www.sciencedirect.com/science/article/pii/S1524070304000505) | 在交互雕刻中控制局部变形与整体体积 |
| 大塑性流 | Bargteil 等（2007）· [A finite element method for animating large viscoplastic flow](https://doi.org/10.1145/1276377.1276397) | 大应变下重建四面体并传递塑性状态 |
| 细薄特征 | Wojtan、Turk（2008）· [Fast viscoelastic behavior with thin features](https://doi.org/10.1145/1360612.1360646) | 黏弹流动中分离用于跟踪细节的表面与求解体域 |
| 局部重网格 | Wicke 等（2010）· [Dynamic local remeshing for elastoplastic simulation](https://doi.org/10.1145/1833351.1778786) | 评估畸变并更新受影响区域的弹塑性状态 |
| 沙土屈服 | Klár 等（2016）· [Drucker-prager elastoplasticity for sand animation](https://www.math.ucdavis.edu/~jteran/papers/KGPSJT16.pdf) | 在材料点上使用压力相关的 Drucker–Prager 塑性 |
| 非平衡弹性 | Fang 等（2019）· [Silly rubber: an implicit material point method for simulating non-equilibrated viscoelastic and elastoplastic solids](https://doi.org/10.1145/3306346.3322968) | 材料点的内部状态与随时间变化的弹性松弛 |
| 方向性屈服 | Schreck、Wojtan（2020）· [A Practical Method for Animating Anisotropic Elastoplastic Materials](https://doi.org/10.1111/cgf.13914) | 在材料方向上分别控制弹性与塑性 |
| 能量一致性 | Li 等（2022）· [Energetically consistent inelasticity for optimization time integration](https://doi.org/10.1145/3528223.3530072) | 把历史变量及非弹性耗散纳入优化时间积分 |
| 混合离散 | Daviet（2026）· [Mixed Material Point Methods for Stiff Elastoplasticity](https://doi.org/10.1145/3811345) | 以混合材料点法处理刚性弹塑性材料 |

### 主动材料与流固作用

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 液体与壳体 | Robinson-Mosher 等（2008）· [Two-way coupling of fluids to rigid and deformable solids and shells](https://doi.org/10.1145/1360612.1360645) | 由压力和边界速度同时更新刚体、薄壳与体单元 |
| 无网格耦合 | He 等（2012）· [Staggered meshless solid-fluid coupling](https://doi.org/10.1145/2366145.2366168) | 以交错更新连接固体和流体采样 |
| 自驱软体 | Tan 等（2012）· [Soft body locomotion](https://doi.org/10.1145/2185520.2185522) | 形变致动、地面接触和运动控制 |
| 角色设计 | Skouras 等（2013）· [Computational design of actuated deformable characters](https://studios.disneyresearch.com/2013/07/21/computational-design-of-actuated-deformable-characters/) | 由目标姿态反求软体形状与驱动布置 |
| 磁弹性壳 | Chen 等（2022）· [Simulation and optimization of magnetoelastic thin shells](https://binwangbfa.github.io/publication/sig22_magneticthinshell/) | 磁矩、外场和壳弯曲的联合设计 |
| 接触代理 | Xie 等（2023）· [A Contact Proxy Splitting Method for Lagrangian Solid-Fluid Coupling](https://doi.org/10.1145/3592115) | 在拉格朗日流固系统中分裂界面接触求解 |

**关联**　[沙、雪与颗粒材料](mpm.md#沙雪与颗粒材料) · [流固耦合](fluids.md#流固耦合) · [界面、边界与拓扑变化](coupling.md#界面边界与拓扑变化)

## 模拟规模与求解

### 弹性时间步与非线性迭代

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 多重网格 | Zhu 等（2010）· [An efficient multigrid method for the simulation of high-resolution elastic solids](https://doi.org/10.1145/1731047.1731054) | 在不同空间尺度消除高分辨率弹性系统的误差 |
| 稀疏更新 | Hecht 等（2012）· [Updated sparse cholesky factors for corotational elastodynamics](https://doi.org/10.1145/2231816.2231821) | 复用并局部更新共旋弹性的 Cholesky 分解 |
| 局部全局投影 | Bouaziz 等（2014）· [Projective dynamics: fusing constraint projections for fast simulation](https://tiantianliu.cn/papers/bouaziz14projective/bouaziz14projective.html) | 局部求满足材料约束的变形，全局平衡惯性与弹性 |
| 拟牛顿 | Liu 等（2017）· [Quasi-newton methods for real-time simulation of hyperelastic materials](https://tiantianliu.cn/papers/liu17quasi/liu17quasi.pdf) | 用可复用的近似 Hessian 和历史信息求解超弹性能量 |
| 变量分裂 | Narain 等（2016）· [ADMM ⊇ Projective Dynamics: Fast Simulation of General Constitutive Models](https://www.cse.iitd.ac.in/~narain/admm-pd/) | 分离单元本构与全局运动学一致性 |
| 共旋算子分裂 | Kugelstadt 等（2018）· [Fast Corotated FEM using Operator Splitting](https://doi.org/10.1111/cgf.13520) | 分开更新共旋弹性的不同贡献 |
| 区域分解 | Li 等（2019）· [Decomposed optimization time integrator for large-step elastodynamics](https://doi.org/10.1145/3306346.3322951) | 将大步长弹性增量势分配到局部子域并协调界面 |
| 局部二阶法 | Lan 等（2023）· [Second-order Stencil Descent for Interior-point Hyperelasticity](https://doi.org/10.1145/3592104) | 沿局部自由度块更新弹性与接触势 |
| 顶点块 | Chen 等（2024）· [Vertex Block Descent](https://ankachan.github.io/Projects/VertexBlockDescent/index.html) | 对顶点局部三维位置做块坐标下降，并行更新独立集 |
| 增广约束 | Giles 等（2025）· [Augmented Vertex Block Descent](https://doi.org/10.1145/3731195) | 结合乘子校正和顶点更新处理高刚度约束 |
| 并行迭代 | Lan 等（2025）· [JGS2: Near Second-order Converging Jacobi/Gauss-Seidel for GPU Elastodynamics](https://doi.org/10.1145/3731183) | 以 Jacobi 和 Gauss–Seidel 组合迭代加速 GPU 弹性求解 |
| 局部 Schur 松弛 | Qin 等（2026）· [SchurVBD: Accelerating Vertex Block Descent by Mitigating Pseudo-Stiffness via Local Schur Relaxation](https://doi.org/10.1145/3872759) | 近似邻接自由度的响应，减弱顶点局部更新的伪刚度 |
| 非局部成对下降 | Luo 等（2026）· [Semi-Implicit Pairwise Descent for Nonlocal Continuum Mechanics](https://arxiv.org/abs/2609.09834) | 把有限元内力改写为成对作用，半隐式处理超弹性、接触与摩擦 |

**相关研究者**　[刘天添 Tiantian Liu](people.md#p-liu-tiantian)

### 模态、子空间与超降阶

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 线性模态 | Pentland、Williams（1989）· [Good Vibrations: Modal Dynamics for Graphics and Animation](https://doi.org/10.1145/74333.74355) | 将小振幅动力学投影到质量正交模态 |
| 动态纹理 | James、Pai（2002）· [DyRT: dynamic response textures for real time deformation simulation with graphics hardware](https://doi.org/10.1145/566654.566621) | 预计算模态响应，用于实时表面次级运动 |
| 模态扭曲 | Choi、Ko（2005）· [Modal Warping: Real-Time Simulation of Large Rotational Deformation and Manipulation](https://doi.org/10.1109/TVCG.2005.13) | 以局部旋转场修正线性位移模态的大转动误差 |
| 非线性降阶 | Barbič、James（2005）· [Real-Time subspace integration for St. Venant-Kirchhoff deformable models](https://doi.org/10.1145/1073204.1073300) | 预计算 StVK 子空间内力的多项式系数 |
| 稀疏求积 | An 等（2008）· [Optimizing cubature for efficient integration of subspace deformations](https://doi.org/10.1145/1409060.1409118) | 选择少量代表单元及权重近似降阶内力 |
| 在线学习 | Kim、James（2009）· [Skipping steps in deformable simulation with online model reduction](https://doi.org/10.1145/1618452.1618469) | 由模拟快照增量扩充子空间，按误差切换求解 |
| 局部形变 | Harmon、Zorin（2013）· [Subspace integration with local deformations](https://doi.org/10.1145/2461912.2461922) | 允许全局基之外的局部高频响应 |
| 关节自接触 | Teng 等（2014）· [Simulating articulated subspace self-contact](https://doi.org/10.1145/2601097.2601181) | 在关节化分区中近似接触形变 |
| 局部全空间 | Teng 等（2015）· [Subspace condensation: full space adaptivity for subspace deformations](https://doi.org/10.1145/2766904) | 通过凝聚连接局部全空间与远处降阶自由度 |
| 超降阶投影 | Brandt 等（2018）· [Hyper-reduced projective dynamics](https://doi.org/10.1145/3197517.3201387) | 减少局部投影和全局自由度数量 |
| 潜空间 | Fulton 等（2019）· [Latent‐space Dynamics for Reduced Deformable Simulation](https://doi.org/10.1111/cgf.13645) | 以非线性潜空间表示可变形体运动 |
| 接触自适应 | Trusty 等（2024）· [Trading Spaces: Adaptive Subspace Time Integration for Contacting Elastodynamics](https://doi.org/10.1145/3687946) | 根据接触改变参与时间积分的子空间 |

**相关研究者**　[Doug L. James](people.md#p-james-doug)

### 刚化、粗化与均质化

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 非均匀材料 | Kharevych 等（2009）· [Numerical coarsening of inhomogeneous elastic materials](https://doi.org/10.1145/1531326.1531357) | 由细尺度边界响应拟合粗单元有效弹性 |
| 数据驱动单元 | Chen 等（2015）· [Data-driven finite elements for geometry and material design](https://doi.org/10.1145/2766889) | 以细尺度训练数据拟合粗网格本构 |
| 动态粗化 | Chen 等（2017）· [Dynamics-aware numerical coarsening for fabrication design](https://doi.org/10.1145/3072959.3073669) | 在粗化中加入惯性与动态响应 |
| 不连续形函数 | Chen 等（2018）· [Numerical coarsening using discontinuous shape functions](https://doi.org/10.1145/3197517.3201386) | 保留材料或几何间断对粗单元响应的影响 |
| 材料自适应 | Chen 等（2019）· [Material-adapted refinable basis functions for elasticity simulation](https://jiongchen.github.io/files/rbf-paper.pdf) | 按材料分布构建可逐层细化的弹性基 |
| 局部刚化 | Mercier-Aubin 等（2022）· [Adaptive rigidification of elastic solids](https://doi.org/10.1145/3528223.3530124) | 选择小形变区域临时合并为刚体 |
| 高阶插值 | Chan‐Lock 等（2022）· [High‐Order Elasticity Interpolants for Microstructure Simulation](https://doi.org/10.1111/cgf.14624) | 对重复微结构的弹性响应建立高阶近似 |
| 自适应仿射 | Mercier‐Aubin 等（2026）· [Affinification: A Fine Approximation of Deformations](https://www.alexandremercieraubin.com/Work/papers/Affinification/) | 在局部以仿射运动近似细网格自由度 |
| 壳状单胞 | Cen、Wang（2026）· [GPU-Accelerated Reissner--Mindlin Homogenization for Shellular Unit Cells from Implicit Geometry](https://sa2026.conference-schedule.org/presentation/?id=papers_1344&sess=sess116) | 在 GPU 上对壳状微结构做 Reissner–Mindlin 均质化 |
| 体弹性渐进细化 | Zhang 等（2026）· [Progressing Level-of-Detail Animation for Volumetric Elastodynamics](https://doi.org/10.1145/3811383) | 以粗分辨率预览体有限元动画，在逐步加密中保持运动特征 |

**相关研究者**　[François Faure](people.md#p-faure-francois) · [Paul G. Kry](people.md#p-kry-paul) · [Alexandre Mercier-Aubin](people.md#p-mercier-aubin-alexandre) · [Dinesh K. Pai](people.md#p-pai-dinesh) · [Sören Pirk](people.md#p-pirk-soren) · [Melina Skouras](people.md#p-skouras-melina) · [Weiwei Xu](people.md#p-xu-weiwei)

**关联**　[降阶、自适应与并行计算](solvers.md#降阶自适应与并行计算) · [仿射体与局部变形](rigid.md#仿射体与局部变形) · [模态与声辐射](sound.md#模态传播与重建)

## 断裂与切割

### 裂纹与损伤

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 脆性断裂 | O’Brien、Hodgins（1999）· [Graphical Modeling and Animation of Brittle Fracture](https://jamesobrien.com/papers/Obrien-GMA-1999-08/index.html) | 按节点分离判据判定起裂方向，局部切分四面体 |
| 刚性材料 | Müller 等（2001）· [Real-Time Simulation of Deformation and Fracture of Stiff Materials](https://doi.org/10.1007/978-3-7091-6240-8_11) | 实时模拟小变形固体的应力与断裂 |
| 延性断裂 | O'Brien 等（2002）· [Graphical modeling and animation of ductile fracture](https://jamesobrien.com/papers/Obrien-GMA-2002-08/index.html) | 加入塑性流动，累计不可恢复变形后断裂 |
| 无网格开裂 | Pauly 等（2005）· [Meshless animation of fracturing solids](https://graphics.cs.kuleuven.be/publications/MAOFS2005/index.html) | 随裂纹改变邻域可见性与点集支撑 |
| 多层薄板 | Busaryev 等（2013）· [Adaptive fracture simulation of multi-layered thin plates](https://doi.org/10.1145/2461912.2461920) | 分层材料的自适应裂纹扩展 |
| 隐式裂纹 | Hegemann 等（2013）· [A level set method for ductile fracture](https://doi.org/10.1145/2485895.2485908) | 用水平集表示延性材料中的断裂界面 |
| 薄片撕裂 | Pfaff 等（2014）· [Adaptive tearing and cracking of thin sheets](https://doi.org/10.1145/2601097.2601132) | 沿裂纹路径重构局部三角网格 |
| 边界元 | Hahn、Wojtan（2015）· [High-resolution brittle fracture simulation with boundary elements](https://research-explorer.ista.ac.at/record/1633) | 仅离散外表面与裂纹面，用裂尖场更新扩展方向 |
| 近场动力学 | Chen 等（2017）· [Peridynamics‐Based Fracture Animation for Elastoplastic Solids](https://doi.org/10.1111/cgf.13236) | 以非局部粒子连接及其断裂表示裂纹 |
| 连续损伤 | Wolper 等（2019）· [CD-MPM: continuum damage material point methods for dynamic fracture animation](https://doi.org/10.1145/3306346.3322949) | 把损伤演化与材料点动力学结合 |
| 非局部超弹性 | Xu 等（2018）· [Reformulating Hyperelastic Materials with Peridynamic Modeling](https://doi.org/10.1111/cgf.13553) | 从连续超弹性模型构造近场动力学相互作用 |
| 塑性相场 | Zhao 等（2020）· [A Novel Plastic Phase‐Field Method for Ductile Fracture with GPU Optimization](https://doi.org/10.1111/cgf.14130) | 塑性和连续裂纹相场的 GPU 更新 |
| 扩展有限元 | Chitalu 等（2020）· [Displacement‐Correlated XFEM for Simulating Brittle Fracture](https://doi.org/10.1111/cgf.13953) | 为跨裂面的位移不连续增加近似自由度 |
| 显式材料点裂纹 | Fan 等（2022）· [Simulating Brittle Fracture with Material Points](https://doi.org/10.1145/3522573) | 材料点与裂纹表示协同处理脆性断裂 |
| 图有限元 | Mandal 等（2022）· [Remeshing‐free Graph‐based Finite Element Method for Fracture Simulation](https://doi.org/10.1111/cgf.14725) | 改变离散连接而减少断裂过程中的重网格操作 |
| 壳断裂 | Fan 等（2025）· [A Hybrid Lagrangian–Eulerian Formulation of Thin‐Shell Fracture](https://doi.org/10.1111/cgf.15273) | 混合拉格朗日与欧拉表示追踪薄壳裂纹 |
| 弹塑性粒子 | Probst、Teschner（2026）· [An SPH Method for Elastoplastic Fracture with St. Venant-Kirchhoff Elasticity](https://doi.org/10.1145/3872758) | 在 SPH 中以 StVK 弹性及塑性演化模拟断裂 |

**相关研究者**　[何小伟 Xiaowei He](people.md#p-he-xiaowei)

### 碎块与断裂控制

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 体积近似 | Müller 等（2013）· [Real time dynamic fracture with volumetric approximate convex decompositions](https://doi.org/10.1145/2461912.2461934) | 按冲击动态细分几何并生成刚体碎块 |
| 局部细化 | Chen 等（2014）· [Physics-inspired adaptive fracture refinement](https://doi.org/10.1145/2601097.2601115) | 按断裂需求提高局部几何分辨率 |
| 表面碎裂 | Zhu 等（2015）· [Simulating rigid body fracture with surface meshes](https://doi.org/10.1145/2766942) | 用表面网格更新刚体碎片 |
| 边界元加速 | Hahn、Wojtan（2016）· [Fast approximations for boundary element based brittle fracture simulation](https://doi.org/10.1145/2897824.2925902) | 近似更新边界元裂纹解，降低扩展过程中系统变化的代价 |
| 断裂能释放 | Li 等（2018）· [Energized Rigid Body Fracture](https://cal.cs.umbc.edu/Papers/Li-2018-ERB/) | 补偿可断约束移除时遗漏的储能释放 |
| 方向设计 | Cao 等（2020）· [Fracture Patterns Design for Anisotropic Models with the Material Point Method](https://doi.org/10.1111/cgf.14129) | 用各向异性材料控制材料点裂纹路径 |
| 断裂模态 | Sellán 等（2023）· [Breaking Good: Fracture Modes for Realtime Destruction](https://doi.org/10.1145/3549540) | 预计算易断模式，在线组合受冲击的碎片布局 |

### 工具切割与拓扑更新

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 软体开口 | Bielser 等（1999）· [Interactive Cuts through 3‐Dimensional Soft Tissue](https://doi.org/10.1111/1467-8659.00325) | 沿工具扫掠面切开体网格并更新边界 |
| 局部与整体 | Cotin 等（2000）· [A hybrid elastic model for real-time cutting, deformations, and force feedback for surgery training and simulation: ](https://doi.org/10.1007/pl00007215) | 将局部可切区域与预计算弹性模型结合 |
| 状态机 | Bielser 等（2004）· [A state machine for real-time cutting of tetrahedral meshes](https://doi.org/10.1016/j.gmod.2004.05.009) | 按切割状态选择四面体的局部拓扑更新 |
| 虚节点 | Molino 等（2004）· [A virtual node algorithm for changing mesh topology during simulation](https://doi.org/10.1145/1015706.1015734) | 复制受切单元和节点，以不同材料子域分离位移场 |
| 薄壳细节 | Kaufmann 等（2009）· [Enrichment textures for detailed cutting of shells](https://doi.org/10.1145/1531326.1531356) | 以富集纹理表示小于网格的切口 |
| 六面体 | Dick 等（2011）· [A Hexahedral Multigrid Approach for Simulating Cuts in Deformable Objects](https://doi.org/10.1109/tvcg.2010.268) | 用多重网格传播切割后的弹性响应 |
| 接触联立 | Courtecuisse 等（2014）· [Real-time simulation of contact and cutting of heterogeneous soft-tissues](https://doi.org/10.1016/j.media.2013.11.001) | 同步处理切口、接触与材料不均匀性 |
| XFEM | Koschier 等（2017）· [Robust eXtended finite elements for complex cutting of deformables](https://doi.org/10.1145/3072959.3073666) | 在原单元内加入富集自由度表示复杂切面 |
| 投影动力学 | Li 等（2021）· [Interactive cutting and tearing in projective dynamics with progressive cholesky updates](https://doi.org/10.1145/3478513.3480505) | 拓扑变化后渐进更新稀疏分解 |
| 布尔切割 | Ton‐That 等（2024）· [Generalized eXtended Finite Element Method for Deformable Cutting via Boolean Operations](https://doi.org/10.1111/cgf.15184) | 以布尔运算处理广义扩展有限元中的材料分区 |
| 质量控制 | Zeng、Courtecuisse（2025）· [Dynamic Cutting Simulation Using Elastic Snapping for Mesh Quality Optimization](https://doi.org/10.1111/cgf.70005) | 弹性吸附局部结点以改善切口周围单元质量 |
| 笼形变切割 | Saeed 等（2026）· [Fast Cutting of Cage Based Deformation with Walk on Spheres](https://doi.org/10.1145/3799902.3811051) | 用球面随机游走求调和权重，局部切割后仅更新失效路径 |

**相关研究者**　[Jessica Hodgins](people.md#p-hodgins-jessica) · [Ben Jones](people.md#p-jones-ben) · [Jia-Ming Lu](people.md#p-lu-jia-ming) · [James F. O’Brien](people.md#p-obrien-james) · [Mark Pauly](people.md#p-pauly-mark) · [Chris Wojtan](people.md#p-wojtan-chris)

**团队**　[Berkeley Graphics](people.md#g-berkeley) · [ISTA · Computer Graphics and Physics Simulation](people.md#g-ista-wojtan) · [ISTA Visual Computing](people.md#g-ista)

**延伸**　[断裂与特效项目 · Ben Jones](https://users.cs.utah.edu/~benjones/) · [碎块堆叠](rigid.md#堆叠与迭代求解) · [折叠与破坏](cloth.md#褶皱折叠与破坏)

## 反演、设计与验证

### 实测与材料设计

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 组织捕获 | Bickel 等（2009）· [Capture and modeling of non-linear heterogeneous soft tissue](https://doi.org/10.1145/1531326.1531395) | 由多组载荷与表面观测估计非线性非均质响应 |
| 示例材料 | Martin 等（2011）· [Example-based elastic materials](https://doi.org/10.1145/2010324.1964967) | 将目标形态写入弹性模型 |
| 主伸长设计 | Xu 等（2015）· [Nonlinear material design using principal stretches](https://doi.org/10.1145/2766917) | 按主伸长构造和编辑非线性材料响应 |
| 微结构 | Schumacher 等（2015）· [Microstructures to control elasticity in 3D printing](https://doi.org/10.1145/2766926) | 用可制造单胞实现指定有效刚度 |
| 超弹标定 | Miguel 等（2016）· [Modeling and Estimation of Energy‐Based Hyperelastic Objects](https://doi.org/10.1111/cgf.12840) | 由观测加载过程估计储能函数 |
| 动态辨识 | Hahn 等（2019）· [Real2Sim: visco-elastic parameter estimation from dynamic motion](https://doi.org/10.1145/3355089.3356548) | 从时序运动估计黏弹参数 |
| 无下垂初始化 | Hsu 等（2022）· [A general two-stage initialization for sag-free deformable simulations](https://doi.org/10.1145/3528223.3530165) | 调整参考形状以补偿重力平衡变形 |
| 神经材料 | Li 等（2023）· [Neural Metamaterial Networks for Nonlinear Material Design](https://doi.org/10.1145/3618325) | 学习微结构到非线性力学响应的映射 |

**相关研究者**　[Bernd Bickel](people.md#p-bickel-bernd)

**团队**　[ISTA · Bickel Group](people.md#g-ista-bickel)

### 可微形变与自接触

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 降阶控制 | Barbič 等（2009）· [Deformable object animation using reduced optimal control](https://doi.org/10.1145/1531326.1531359) | 以子空间动力学反求外力轨迹 |
| 逆弹性 | Chen 等（2014）· [An asymptotic numerical method for inverse elastic shape design](https://doi.org/10.1145/2601097.2601189) | 沿载荷路径反演参考构型 |
| 可微投影 | Du 等（2021）· [DiffPD: Differentiable Projective Dynamics](https://github.com/mit-gfx/diff_pd_public) | 复用投影动力学的局部全局结构计算梯度 |
| 光滑接触 | Larionov 等（2021）· [Frictional Contact on Smooth Elastic Solids](https://elrnv.com/projects/frictional-contact-on-smooth-elastic-solids/) | 对光滑弹性表面建立摩擦接触 |
| 接触重网格 | Ferguson 等（2023）· [In-Timestep Remeshing for Contacting Elastodynamics](https://zferg.us/research/in-timestep-remeshing/) | 在同一时间步内调整离散并保持接触条件 |
| 可微求积 | Daviet 等（2025）· [Neurally Integrated Finite Elements for Differentiable Elasticity on Evolving Domains](https://doi.org/10.1145/3727874) | 学习变化域上的有限元积分并传播梯度 |
| 移动网格 | Wen 等（2025）· [Optimal r-Adaptive In-Timestep Remeshing for Elastodynamics](https://doi.org/10.1145/3731204) | 在单步内调整节点位置以适应局部弹性变形 |

**相关研究者**　[杜韬 Tao Du](people.md#p-du-tao)

**团队**　[MIT Computational Design and Fabrication Group](people.md#g-mit-cdfg)

### 评价与实现

| 测试 | 变化量 | 观测 |
| --- | --- | --- |
| 单元补片 | 刚体转动、仿射拉伸与纯剪切 | 应力、内力合力与合力矩、能量方向导数误差 |
| 梁弯曲与 Cook 膜 | 网格尺度、单元阶次、泊松比、积分规则 | 端部挠度、能量范数、压力振荡、锁死趋势 |
| 压缩和扭转 | 逐步提高压缩率和扭角，再卸载 | min J、负体积单元数、反力曲线与恢复能力 |
| 衰减与塑性 | 统一时间步与网格，变更加载速率 | 振动频率、对数衰减率、卸载残余、能量收支 |
| 接触与子空间 | 移动载荷超出训练位置，调整局部精度 | 接触面积、最小间距、峰值应力和离线成本 |
| 缺口试样 | 网格方向、初裂长度、断裂能与相场长度 | 初裂载荷、路径、分叉、裂纹面积与耗散 |
| 工具路径 | 重复切割、穿过旧切口、近顶点经过 | 体积和质量收支、连通分量、切面穿透、最差单元质量 |

**关联**　[控制与反问题](inverse.md#控制设计与反问题) · [学习材料模型](learning.md#材料与本构) · [接触验证](contact.md#摩擦与验证)

## 文献、课程与实现

### 基础与综述

- Nealen 等（2006）· [Physically Based Deformable Models in Computer Graphics](https://onlinelibrary.wiley.com/doi/10.1111/j.1467-8659.2006.01000.x)
- Muguercia 等（2014）· [Fracture modeling in computer graphics](https://doi.org/10.1016/j.cag.2014.08.006)
- Wu 等（2015）· [A Survey of Physically Based Simulation of Cuts in Deformable Bodies](https://doi.org/10.1111/cgf.12528)
- Bender 等（2017）· [A Survey on Position Based Dynamics](https://www.animation.rwth-aachen.de/publication/0553/)
- Romero 等（2021）· [Physical validation of simulators in computer graphics: a new framework dedicated to slender elastic structures and frictional contact](https://doi.org/10.1145/3450626.3459931)

### 课程、代码与基准

| 方向 | 资源 |
| --- | --- |
| 力学与有限元 | [FEM Simulation of 3D Deformable Solids](https://viterbi-web.usc.edu/~jbarbic/femdefo/) · [Dynamic Deformables](https://www.tkim.graphics/DYNAMIC_DEFORMABLES/) · [Physics-Based Simulation](https://phys-sim-book.github.io/) · [教学实现](https://github.com/phys-sim-book/solid-sim-tutorial) |
| 中文讲座 | [快速弹性形变物理仿真技术](https://www.bilibili.com/video/BV1gf4y1G7CZ?p=5) · [弹性模拟中的线性化与降维](https://www.bilibili.com/video/BV1m44y1k7L4?p=10) |
| 降阶与并行 | [Barbič · Model Reduction](https://viterbi-web.usc.edu/~jbarbic/femdefo/barbic-courseNotes-modelReduction.pdf) · [Parallel Iterative Solvers for Real-Time Elastic Deformations](https://mfratarcangeli.github.io/publication/sa2018course/) |
| 弹性求解 | [Vega FEM](https://viterbi-web.usc.edu/~jbarbic/vega/) · [PolyFEM](https://github.com/polyfem/polyfem) · [Stark](https://github.com/InteractiveComputerGraphics/stark) · [SOFA](https://www.sofa-framework.org/) · [PositionBasedDynamics](https://github.com/InteractiveComputerGraphics/PositionBasedDynamics) |
| 接触与梯度 | [IPC Toolkit](https://github.com/ipc-sim/ipc-toolkit) · [DiffPD](https://github.com/mit-gfx/diff_pd_public) · [可微接触形变](https://huangzizhou.github.io/research/diffipc.html) |
| 网格与基准 | [TetWild](https://github.com/Yixin-Hu/TetWild) · [fTetWild](https://github.com/wildmeshing/fTetWild) · [四面体与六面体对照数据及脚本](https://github.com/polyfem/tet-vs-hex) |

**索引**　[变形体与接触软件](software.md#变形体与接触) · [教材与综述](literature.md#教材与综述)

[问题索引](#问题索引) · [课程与讲座](courses.md#按专题选课) · [论文检索](literature.md#会议期刊与检索) · [软件与工具](software.md) · [研究者与团队](people.md) · [首页](../README.md)
