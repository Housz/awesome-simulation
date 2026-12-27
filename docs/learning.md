# 数据驱动与学习型模拟

[English](en/learning.md) · [首页](../README.md) · [研究地图](../README.md#研究地图) · [问题索引](#问题索引) · [方法索引](#方法索引) · [教材与综述](#教材与综述) · [课程与讲义](#课程与讲义) · [实现与工具](#实现与工具) · [数据与基准](#数据与基准) · [研究者与团队](people.md)

## 问题索引

| 对象与任务 | 学习目标 | 物理量与检验 |
| --- | --- | --- |
| 材料、织物与软体 | [测量与本构](#测量与本构) · [均质化与多尺度](#均质化与多尺度) · [布料与衣物](#布料与衣物) | 应力、切线刚度、滞回、褶皱和接触 |
| 流体、颗粒与混合介质 | [粒子与图网络](#粒子与图网络) · [网格与流体场](#网格与流体场) · [流动细节与界面](#流动细节与界面) | 质量、动量、能谱、密度误差和体积漂移 |
| 求解参数化 PDE | [神经算子](#神经算子) · [物理信息网络与变分学习](#物理信息网络与变分学习) | 网格收敛、边界通量、场误差和跨分辨率泛化 |
| 降阶、加速与长程预测 | [潜空间与连续表示](#潜空间与连续表示) · [多步训练与滚动预测](#多步训练与滚动预测) · [学习型迭代器](#学习型迭代器) | 投影误差、求解残差、稳定时域和端到端成本 |
| 实拍重建与控制 | [视频、声音与参数反演](#视频声音与参数反演) · [角色与机器人控制](#角色与机器人控制) | 留出视角、新载荷、动作跟踪、任务成功率 |

## 方法索引

| 计算任务 | 专题 |
| --- | --- |
| [材料与本构](#材料与本构) | [测量与本构](#测量与本构) · [均质化与多尺度](#均质化与多尺度) |
| [状态表示与演化](#状态表示与演化) | [状态与预测量](#状态与预测量) · [结构先验与动力学发现](#结构先验与动力学发现) · [粒子与图网络](#粒子与图网络) · [网格与流体场](#网格与流体场) · [布料与衣物](#布料与衣物) · [流动细节与界面](#流动细节与界面) |
| [表示、降阶与滚动预测](#表示降阶与滚动预测) | [潜空间与连续表示](#潜空间与连续表示) · [神经算子](#神经算子) · [多步训练与滚动预测](#多步训练与滚动预测) |
| [混合求解](#混合求解) | [物理信息网络与变分学习](#物理信息网络与变分学习) · [离散算子、闭合与校正](#离散算子闭合与校正) · [学习型迭代器](#学习型迭代器) |
| [观测重建与控制](#观测重建与控制) | [视频、声音与参数反演](#视频声音与参数反演) · [角色与机器人控制](#角色与机器人控制) · [流体与软体控制](#流体与软体控制) |
| [模型评估](#模型评估) | [数据划分与外推](#数据划分与外推) · [误差与物理约束](#误差与物理约束) · [基线与成本](#基线与成本) |
| [数据、实现与基准](#数据实现与基准) | [数据与基准](#数据与基准) · [教材与综述](#教材与综述) · [课程与讲义](#课程与讲义) · [实现与工具](#实现与工具) |

## 材料与本构

**相关研究者**　[Pingchuan Ma](people.md#p-ma-pingchuan) · [王华民 Huamin Wang](people.md#p-wang-huamin)

### 测量与本构

| 建模对象 | 输入与监督 | 检查 |
| --- | --- | --- |
| 应力或力 | 形变梯度、应变率、历史变量、载荷与位移对 | 客观性、材料对称性与反力 |
| 势能密度 | 应变、应力、能量或力的间接监督 | 参考态应力、能量导数、一致切线和稳定域 |
| 黏弹性、塑性 | 加载路径、温度、内部状态与循环实验 | 松弛、滞回、屈服及循环耗散 |
| 有效材料 | 细观单胞、纱线或颗粒模拟的宏观平均量 | 不同载荷方向、边界条件与尺度分离 |

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 软组织 | Park、Hodgins（2008）· [Data-driven modeling of skin and muscle deformation](https://doi.org/10.1145/1360612.1360695) | 根据观测数据建模皮肤和肌肉变形 |
| 样例弹性 | Martin 等（2011）· [Example-based elastic materials](https://doi.org/10.1145/2010324.1964967) | 把示例形状编码为材料的偏好形变 |
| 织物实测 | Wang 等（2011）· [Data-driven elastic models for cloth: modeling and measurement](https://wanghmin.github.io/publication/wang-2011-dde/) | 由非线性拉伸和弯曲实验拟合方向相关参数 |
| 布料辨识 | Miguel 等（2012）· [Data-Driven Estimation of Cloth Simulation Models](https://doi.org/10.1111/j.1467-8659.2012.03031.x) | 从实验样本估计布料模型与参数 |
| 内部摩擦 | Miguel 等（2013）· [Modeling and estimation of internal friction in cloth](https://doi.org/10.1145/2508363.2508389) | 从布料加载和卸载响应估计滞回 |
| 材料数据集 | Kirchdoerfer、Ortiz（2016）· [Data-Driven Computational Mechanics](https://doi.org/10.1016/j.cma.2016.02.001) | 在满足相容和平衡的状态与实测材料集合之间寻找近邻 |
| 黏弹性 | Hahn 等（2019）· [Real2Sim](https://doi.org/10.1145/3355089.3356548 "Real2Sim: visco-elastic parameter estimation from dynamic motion") | 用动态形变估计黏性与弹性参数 |
| 神经材料 | Wang 等（2020）· [Learning Elastic Constitutive Material and Damping Models](https://doi.org/10.1111/cgf.14128) | 学习弹性本构与阻尼响应 |
| 悬垂 | Feng 等（2022）· [Learning-Based Bending Stiffness Parameter Estimation by a Drape Tester](https://doi.org/10.1145/3550454.3555464) | 从悬垂试验反推织物弯曲刚度 |
| 压入 | Chen 等（2023）· [Capturing Animation-Ready Isotropic Materials Using Systematic Poking](https://doi.org/10.1145/3618406) | 由系统化压入测量重建可用于动画的材料 |
| 神经本构 | Ma 等（2023）· [Learning Neural Constitutive Laws from Motion Observations for Generalizable PDE Dynamics](https://proceedings.mlr.press/v202/ma23a.html) | 从运动观测学习可嵌入 PDE 求解器的材料关系 |

**关联**　[应变与本构](models.md#应变与本构) · [材料与系统辨识](inverse.md#材料与系统辨识) · [变形体与有限元](solids.md)

### 均质化与多尺度

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 材料组合 | Bickel 等（2010）· [Design and fabrication of materials with desired deformation behavior](https://doi.org/10.1145/1778765.1778800) | 采样可制造材料的形变响应并组合目标材料 |
| 双尺度 | Wu 等（2013）· [Inverse bi-scale material design](https://doi.org/10.1145/2508363.2508394) | 由目标宏观特性求解微观材料设计 |
| 有限元 | Chen 等（2015）· [Data-driven finite elements for geometry and material design](https://doi.org/10.1145/2766889) | 从高分辨率样本拟合低分辨率单元响应 |
| 微结构库 | Schumacher 等（2015）· [Microstructures to control elasticity in 3D printing](https://doi.org/10.1145/2766926) | 以单胞几何控制打印物体的等效弹性 |
| 多孔材料 | Zhu 等（2017）· [Two-Scale Topology Optimization with Microstructures](https://doi.org/10.1145/3095815) | 组合可行微结构库与双尺度拓扑优化 |
| 纱线到布片 | Feng 等（2024）· [Neural-Assisted Homogenization of Yarn-Level Cloth](https://wanghmin.github.io/publication/feng-2024-nah/) | 利用神经网络辅助纱线级织物的均质化 |
| 高阶插值 | Chan‐Lock 等（2022）· [High-Order Elasticity Interpolants for Microstructure Simulation](https://doi.org/10.1111/cgf.14624) | 从微结构响应构造高阶弹性插值 |

**关联**　[体积离散与锁定](models.md#体积离散与锁定) · [拓扑与材料设计](inverse.md#拓扑与材料设计)

## 状态表示与演化

**相关研究者**　[Dan Casas](people.md#p-casas-dan) · [Peter Yichen Chen](people.md#p-chen-peter) · [Mengyu Chu](people.md#p-chu-mengyu) · [Yitong Deng](people.md#p-deng-yitong) · [Markus Gross](people.md#p-gross-markus) · [Navami Kairanda](people.md#p-kairanda-navami) · [Tobias Pfaff](people.md#p-pfaff-tobias) · [Barbara Solenthaler](people.md#p-solenthaler-barbara)

**团队**　[ETH Zürich · Simulation and Animation](people.md#g-eth)

### 状态与预测量

| 状态 | 典型输入 | 预测目标 | 更新与约束 |
| --- | --- | --- | --- |
| 规则网格 | 速度、密度、边界掩码 | 压力、通量、场增量 | 投影、边界条件、守恒通量 |
| 粒子 | 位置、速度、材料、邻域 | 加速度、位移、粒子间作用力 | 时间积分、邻域重建、反作用力 |
| 非结构网格 | 节点状态、材料坐标、网格边与空间近邻 | 节点更新、应力或接触力 | 单元装配、连接关系与边界自由度 |
| 潜空间 | 编码后的低维状态 | 隐变量、速度、降阶残差 | 解码、物理投影与重编码 |
| 连续场 | 时空坐标、参数、几何 | 位移、速度、密度或势函数 | 自动微分、采样、数值积分 |
| 控制与观测 | 参考动作、图像、传感信号 | 驱动力、策略、初值、材料 | 独立物理模拟、校准与回放 |

### 结构先验与动力学发现

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 动态模态分解 | Schmid（2010）· [Dynamic Mode Decomposition of Numerical and Experimental Data](https://doi.org/10.1017/S0022112010001217) | 从相邻快照拟合线性演化算子及模态 |
| 稀疏辨识 | Brunton 等（2016）· [Discovering Governing Equations from Data by Sparse Identification of Nonlinear Dynamical Systems](https://doi.org/10.1073/pnas.1517384113) | 在候选函数库中筛选演化方程项 |
| 神经 ODE | Chen 等（2018）· [Neural Ordinary Differential Equations](https://arxiv.org/abs/1806.07366) | 将连续时间向量场参数化，调用数值积分器 |
| 哈密顿网络 | Greydanus 等（2019）· [Hamiltonian Neural Networks](https://arxiv.org/abs/1906.01563) | 学习标量哈密顿量，通过正则方程得到相空间向量场 |
| 拉格朗日网络 | Cranmer 等（2020）· [Lagrangian Neural Networks](https://arxiv.org/abs/2003.04630) | 从学习到的拉格朗日量推导加速度 |
| 等变图网络 | Satorras 等（2021）· [E(n) Equivariant Graph Neural Networks](https://proceedings.mlr.press/v139/satorras21a.html) | 用相对位置与不变量构造欧氏变换等变更新 |
| Koopman 模型 | Chang 等（2026）· [Low-Rank Koopman Deformables with Log-Linear Time Integration](https://doi.org/10.1145/3811273) | 以低秩提升表示组织可变形体的时间推进 |
| 周期动画 | Huang 等（2026）· [Closing Trajectories: Equation-Free Cyclic Animation via Koopman Surrogates](https://arxiv.org/abs/2605.23462) | 以 Koopman 代理模型修正模拟轨迹，使首尾状态衔接 |

**结构检验**　平移、旋转与粒子重排 · 力矩平衡 · 哈密顿量漂移 · [几何积分](integration.md#几何与变分积分)

### 粒子与图网络

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 相互作用网络 | Battaglia 等（2016）· [Interaction Networks for Learning about Objects, Relations and Physics](https://arxiv.org/abs/1612.00222) | 分开建模对象和关系，聚合成对作用 |
| 动态粒子图 | Li 等（2019）· [Learning Particle Dynamics for Manipulating Rigid Bodies, Deformable Objects, and Fluids](https://arxiv.org/abs/1810.01566) | 用分层邻接表示刚体、变形体和流体 |
| GNS | Sanchez-Gonzalez 等（2020）· [Learning to Simulate Complex Physics with Graph Networks](https://proceedings.mlr.press/v119/sanchez-gonzalez20a) | 空间近邻消息传递、加速度预测与加噪训练 |
| 连续卷积 | Ummenhofer 等（2020）· [Lagrangian Fluid Simulation with Continuous Convolutions](https://github.com/isl-org/DeepLagrangianFluids) | 直接在随体粒子坐标上计算连续卷积 |
| MeshGraphNets | Pfaff 等（2021）· [Learning Mesh-Based Simulation with Graph Networks](https://openreview.net/forum?id=roNqYL0_XP) | 用拓扑边与空间边处理网格物理和接触 |
| 层次图 | Chentanez 等（2022）· [Learning Physics with a Hierarchical Graph Network](https://doi.org/10.1111/cgf.14643) | 在不同尺度的图上交换动力学特征 |
| 统一粒子 | Wang 等（2026）· [WorldParticle](https://worldparticle.github.io/WorldParticle_Web/) | 外力显式预测，学习粒子交互引起的位置和速度修正 |

**相关研究者**　[Peter W. Battaglia](people.md#p-battaglia-peter) · [Alvaro Sanchez-Gonzalez](people.md#p-sanchez-gonzalez-alvaro) · [Benjamin Ummenhofer](people.md#p-ummenhofer-benjamin)

**关联**　[光滑粒子流体动力学](sph.md) · [粒子与背景网格](models.md#粒子与背景网格) · [材料点法](mpm.md)

### 网格与流体场

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 空气动力 | Martin 等（2015）· [OmniAD](https://doi.org/10.1145/2766919 "OmniAD: data-driven omni-directional aerodynamics") | 由预计算数据估计物体方向相关的气动力 |
| 回归森林 | Ladický 等（2015）· [Data-driven fluid simulations using regression forests](https://cgl.ethz.ch/publications/papers/paperJeo15a.php) | 从局部流体特征回归模拟更新 |
| 参数化流体 | Kim 等（2019）· [Deep Fluids](https://ge.in.tum.de/2018/06/07/new-paper-online-deep-fluids-a-generative-network-for-parameterized-fluid-simulations/ "Deep Fluids: A Generative Network for Parameterized Fluid Simulations") | 由参数生成流场，以势函数构造无散速度 |
| 压缩演化 | Wiewel 等（2019）· [Latent Space Physics](https://doi.org/10.1111/cgf.13620 "Latent Space Physics: Towards Learning the Temporal Evolution of Fluid Flow") | 在低维编码中预测流体场的时间变化 |
| 可控潜变量 | Wiewel 等（2020）· [Latent Space Subdivision](https://doi.org/10.1111/cgf.14097) | 划分潜空间以控制不同物理量的预测 |
| 神经流映射 | Deng 等（2023）· [Fluid Simulation on Neural Flow Maps](https://yitongdeng-projects.github.io/neural_flow_maps_webpage/) | 用网络存储时空速度，通过轨迹积分重建流映射 |
| 蒙特卡洛 | Jain 等（2024）· [Neural Monte Carlo Fluid Simulation](https://pranav-jain.github.io/projects/nmcfs/index.html) | 将神经速度场、几何边界和随机投影结合 |

**关联**　[流体与动画](fluids.md#学习型求解与细节生成) · [压力投影](fluids.md#压力投影与边界) · [输运与压力](fluids.md#输运压力与涡量) · [数据驱动地形](terrain.md#反演与数据驱动地形)

### 布料与衣物

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 样例库 | Cordier、Magnenat‐Thalmann（2005）· [A Data-Driven Approach for Real-Time Clothes Simulation](https://doi.org/10.1111/j.1467-8659.2005.00841.x) | 以模拟数据驱动实时服装响应 |
| 布料上采样 | Kavan 等（2011）· [Physics-inspired upsampling for cloth simulation in games](https://doi.org/10.1145/2010324.1964988) | 从低分辨率网格运动恢复高分辨率褶皱 |
| 褶皱 | Wang 等（2010）· [Example-based wrinkle synthesis for clothing animation](https://doi.org/10.1145/1778765.1778844) | 从样例合成细尺度衣物皱褶 |
| 虚拟试穿 | Santesteban 等（2019）· [Learning-Based Animation of Clothing for Virtual Try-On](https://doi.org/10.1111/cgf.13643) | 由身体形状与姿态预测衣物形变 |
| 像素表示 | Jin 等（2020）· [A Pixel-Based Framework for Data-Driven Clothing](https://doi.org/10.1111/cgf.14108) | 在参数域中学习衣物位移 |
| 姿态空间 | Bertiche 等（2021）· [PBNS](https://doi.org/10.1145/3478513.3480479 "PBNS: physically based neural simulation for unsupervised garment pose space deformation") | 以弹性、重力与碰撞能量监督衣物形变 |
| 动态衣物 | Bertiche 等（2022）· [Neural Cloth Simulation](https://doi.org/10.1145/3550454.3555491) | 从动作历史预测布料动态响应 |
| 运动条件 | Zhang 等（2022）· [Motion Guided Deep Dynamic 3D Garments](https://doi.org/10.1145/3550454.3555485) | 利用身体运动驱动三维衣物变形 |
| 多层图 | Grigorev 等（2023）· [HOOD: Hierarchical Graphs for Generalized Modelling of Clothing Dynamics](https://www.research-collection.ethz.ch/entities/publication/c75a9544-767c-48bf-888c-1bd5e7de9412) | 用层次图和物理目标训练服装动力学 |
| 多层相交 | Grigorev 等（2024）· [ContourCraft](https://arxiv.org/abs/2405.09522) | 联合控制交线与接近碰撞时的排斥 |
| 流形注意力 | Li 等（2024）· [Neural Garment Dynamics via Manifold-Aware Transformers](https://doi.org/10.1111/cgf.15028) | 在衣物曲面关系上聚合时空信息 |
| 薄壳神经场 | Kairanda 等（2024）· [NeuralClothSim](https://4dqv.mpi-inf.mpg.de/NeuralClothSim/) | 优化连续变形场使薄壳达到准静态平衡 |
| 三维服装曲面 | Gaur 等（2026）· [NeuralGarSim](https://4dqv.mpi-inf.mpg.de/NeuralGarSim/) | 直接在三维衣物表面优化准静态变形场 |

**关联**　[布料、薄壳与杆](cloth.md) · [增量势接触](contact.md#增量势接触ipc) · [离散材料约束](integration.md#离散材料约束)

### 流动细节与界面

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 视频超分辨率 | Xie 等（2018）· [tempoGAN](https://doi.org/10.1145/3197517.3201304 "tempoGAN: a temporally coherent, volumetric GAN for super-resolution fluid flow") | 用空间与时间判别器生成时序一致的高分辨率烟雾 |
| 风格迁移 | Kim 等（2019）· [Transport-based neural style transfer for smoke simulations](https://doi.org/10.1145/3355089.3356560) | 按运动输运风格化烟雾细节 |
| 粒子上采样 | Roy 等（2021）· [Neural UpFlow](https://doi.org/10.1145/3480147 "Neural UpFlow: A Scene Flow Learning Approach to Increase the Apparent Resolution of Particle-Based Liquids") | 用场景流关联时间相邻的液体粒子 |
| 界面跟踪 | Chen 等（2025）· [A Neural Particle Level Set Method for Dynamic Interface Tracking](https://doi.org/10.1145/3730399) | 用神经粒子水平集表示运动界面 |
| 视频细节合成 | Chen 等（2026）· [Fluid Composer: Fluid Detail Composition and Rendering Using Video Diffusion Models](https://doi.org/10.1111/cgf.70300) | 以粗流动生成控制视频，条件扩散模型合成流体细节与外观 |

| 输出 | 几何或视觉指标 | 物理指标 |
| --- | --- | --- |
| 超分辨率烟雾 | 时序闪烁、对流后帧差与轮廓 | 密度积分、速度散度、能谱与高频衰减 |
| 粒子液体 | 表面距离、液滴数量和跟踪连续性 | 体积、粒子分布、动量和壁面泄漏 |
| 布料褶皱 | 法线、曲率和时序一致性 | 应变、接触间隙和弯曲能 |

## 表示、降阶与滚动预测

### 潜空间与连续表示

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 线性降阶 | Barbič、James（2005）· [Real-Time subspace integration for St. Venant-Kirchhoff deformable models](https://doi.org/10.1145/1073204.1073300) | 在模态基与模态导数构成的子空间内积分 |
| 稀疏求积 | An 等（2008）· [Optimizing cubature for efficient integration of subspace deformations](https://doi.org/10.1145/1409060.1409118) | 由训练快照选择少量带权力样本 |
| 非线性降阶 | Fulton 等（2019）· [Latent-space Dynamics for Reduced Deformable Simulation](https://www.dgp.toronto.edu/projects/latent-space-dynamics/) | 用自编码器学习形变流形，在潜空间推进 |
| 解码器求导 | Shen 等（2021）· [High-order differentiable autoencoder for nonlinear model reduction](https://doi.org/10.1145/3450626.3459754) | 为非线性降阶构造可高阶微分的自编码器 |
| 驱动软体 | Yang 等（2022）· [Implicit neural representation for physics-driven actuated soft bodies](https://doi.org/10.1145/3528223.3530156) | 用隐式神经表示刻画有驱动的软体形变 |
| 连续降阶 | Chen 等（2023）· [CROM: Continuous Reduced-Order Modeling of PDEs Using Implicit Neural Representations](https://arxiv.org/abs/2206.02607) | 将连续场映射到低维流形，按需采样与投影 |
| 无网格弹性 | Modi 等（2024）· [Simplicits](https://research.nvidia.com/publication/2024-07_simplicits-mesh-free-geometry-agnostic-elastic-simulation "Simplicits: Mesh-Free, Geometry-Agnostic Elastic Simulation") | 通过几何采样学习低维形变基，保留弹性积分 |
| 神经子空间 | Lyu 等（2024）· [Accelerate Neural Subspace-Based Reduced-Order Solver of Deformable Simulation by Lipschitz Optimization](https://doi.org/10.1145/3687961) | 加速在线低维物体求解 |
| 边界条件与降阶 | Liao 等（2026）· [Boundary-aware Neural Model Reduction for PDEs](https://doi.org/10.1145/3799902.3811153) | 将边界配置作为输入，跨形状学习 Dirichlet、Robin 与混合边界下的特征基 |

**相关研究者**　[Karen E. Willcox](people.md#p-willcox-karen)

**关联**　[模型降阶与自适应](solvers.md#模型降阶与自适应) · [几何与状态表示](models.md#几何与状态表示)

### 神经算子

| 表示 | 输入到输出 | 离散相关问题 |
| --- | --- | --- |
| 分支与主干网络 | 传感器处的输入函数值和待查询坐标 | 输入采样、输出插值和传感器位置 |
| 谱算子 | 在频域混合截断模态，叠加局部非线性 | 模态截断、边界延拓、混叠与分辨率 |
| 图积分算子 | 以邻域核聚合不规则采样点的贡献 | 邻域半径、积分权重与非均匀密度 |
| 多任务预训练 | 以初边值、时间和方程条件生成解场 | 方程族外推、归一化和数据重叠 |

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| DeepONet | Lu 等（2021）· [Learning Nonlinear Operators via DeepONet](https://doi.org/10.1038/s42256-021-00302-5) | 用分支网络编码输入，用主干网络编码查询点 |
| FNO | Li 等（2021）· [Fourier Neural Operator](https://openreview.net/forum?id=c8P9NQVtmnO) | 在 Fourier 空间参数化积分核 |
| 算子学习 | Kovachki 等（2023）· [Neural Operator: Learning Maps Between Function Spaces With Applications to PDEs](https://jmlr.org/papers/v24/21-1524.html) | 以函数空间映射组织积分算子与离散近似 |
| 多方程迁移 | Herde 等（2024）· [Poseidon: Efficient Foundation Models for PDEs](https://arxiv.org/abs/2405.19101) | 以多尺度注意力预训练 PDE 演化算子 |

**相关研究者**　[Anima Anandkumar](people.md#p-anandkumar-anima) · [Zongyi Li](people.md#p-li-zongyi)

**团队**　[AI4Science · Caltech](people.md#g-caltech-ai)

### 多步训练与滚动预测

| 训练或推理方式 | 反馈路径 | 需要区分的误差 |
| --- | --- | --- |
| 单步监督 | 训练时读真实状态，推理时读预测状态 | 教师强制误差与自由滚动误差 |
| 加噪训练 | 给输入状态施加可控扰动 | 扰动尺度、校正目标、对物理约束的影响 |
| 多步展开 | 损失覆盖连续预测及每步物理更新 | 截断长度、梯度稳定性和显存 |
| 直接时间查询 | 以初值和时间为条件独立预测多个状态 | 时间一致性、未见预测时长和半群性质 |
| 随机生成 | 同一输入多次采样 | 条件均值、集合离散度、极端事件和校准 |

**多步训练**　[图网络中的输入噪声](https://proceedings.mlr.press/v119/sanchez-gonzalez20a) · [求解器在环训练](https://arxiv.org/abs/2007.00016) · [混合校正](#离散算子闭合与校正)

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 长时域误差 | Lippe 等（2023）· [PDE-Refiner](https://arxiv.org/abs/2308.05732) | 逐级去噪细化预测，恢复易丢失的频率成分 |

**时间尺度**　单步 $h$ · 展开长度 $K$ · 物理时域 $Kh$ · 初始扰动与边界变化 · [时间步与迭代误差](integration.md#时间步与迭代误差)

## 混合求解

**相关研究者**　[Anka He Chen](people.md#p-chen-anka) · [Nils Thuerey](people.md#p-thuerey-nils) · [Kiwon Um](people.md#p-um-kiwon) · [Jingyu Zhou](people.md#p-zhou-jingyu)

**团队**　[TUM Physics-Based Simulation](people.md#g-tum)

### 物理信息网络与变分学习

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| Deep Ritz | E、Yu（2018）· [The Deep Ritz Method](https://doi.org/10.1007/s40304-018-0127-z) | 以变分泛函和随机采样训练试探函数 |
| PINN | Raissi 等（2019）· [Physics-Informed Neural Networks](https://doi.org/10.1016/j.jcp.2018.10.045) | 以方程残差、初边值和观测构成训练目标 |
| PINO | Li 等（2021）· [Physics-Informed Neural Operator for Learning Partial Differential Equations（预印本）](https://arxiv.org/abs/2111.03794) | 将算子学习与高分辨率方程约束结合 |

**物理目标实例**　[PBNS 的衣物能量](https://doi.org/10.1145/3478513.3480479) · [NeuralClothSim 的薄壳平衡](https://4dqv.mpi-inf.mpg.de/NeuralClothSim/) · [PINF 的流体约束](https://rachelcmy.github.io/pinf_smoke/data/paper.pdf)

| 目标 | 损失与边界 | 独立检验 |
| --- | --- | --- |
| 强形式 | 域内导数残差、初值与边界罚项 | 未参与训练的时空点与边界误差 |
| 弱形式 | 检验函数、积分点与边界通量 | 不同检验空间、不同积分精度的残差 |
| 变分能量 | 弹性能、外力势与约束 | 一阶平衡、可行性、局部极小与稳定性 |
| 硬约束 | 固定自由度、散度自由参数化、投影层 | 离散算子与边界条件下的实际约束违背 |

### 离散算子、闭合与校正

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 离散模板 | Bar-Sinai 等（2019）· [Learning Data-Driven Discretizations for Partial Differential Equations](https://doi.org/10.1073/pnas.1814058116) | 由局部状态预测粗网格导数或通量系数 |
| 误差反馈 | Um 等（2020）· [Solver-in-the-Loop](https://arxiv.org/abs/2007.00016) | 把网络校正接入时间步并反传多步误差 |
| 粗网格 CFD | Kochkov 等（2021）· [Machine Learning–Accelerated Computational Fluid Dynamics](https://doi.org/10.1073/pnas.2101784118) | 在保留物理解算过程的同时学习未解析尺度的影响 |
| 子空间接触 | Romero 等（2021）· [Learning contact corrections for handle-based subspace dynamics](https://doi.org/10.1145/3450626.3459875) | 学习低维形变中缺少的局部接触修正 |
| 流动控制 | Tang 等（2023）· [Physics-Informed Neural Corrector for Deformation-based Fluid Control](https://doi.org/10.1111/cgf.14751) | 用物理约束的神经校正器修正形变引导 |
| 有限元积分 | Daviet 等（2025）· [Neurally Integrated Finite Elements for Differentiable Elasticity on Evolving Domains](https://doi.org/10.1145/3727874) | 对演化区域学习积分规则，计算弹性与导数 |
| 粒子算子 | Winchenbach、Thuerey（2026）· [diffSPH](https://www.sciencedirect.com/science/article/abs/pii/S0021999126001191 "diffSPH: Differentiable smoothed particle hydrodynamics for hybrid machine learning solutions in fluid mechanics") | 在可微 SPH 离散中插入学习模块 |
| 稀疏与不规则域 | Lee、Sifakis（2026）· [Machine Learning Operator Lexicon for Partial Differential Equation Solvers on Irregular and Sparse Domains](https://research.nvidia.com/labs/prl/publication/lee2026lexicon/) | 将 PDE 计算映射到机器学习框架的张量与邻接操作 |

### 学习型迭代器

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 压力近似 | Tompson 等（2017）· [Accelerating Eulerian Fluid Simulation with Convolutional Networks](https://proceedings.mlr.press/v70/tompson17a.html) | 由预测速度和障碍信息估计压力 |
| 预条件 | Li 等（2023）· [Learning Preconditioners for Conjugate Gradient PDE Solvers](https://proceedings.mlr.press/v202/li23e.html) | 为 PDE 离散系统的共轭梯度迭代学习预条件器 |
| 多层求解 | Xing 等（2026）· [GMT](https://doi.org/10.1145/3811333 "GMT: A Geometric Multigrid Transformer Solver for Microstructure Homogenization") | 以粗细尺度上的 Transformer 近似均质化解算过程 |
| 布料优化 | Zhou 等（2026）· [Neural Deformable Optimizer（NeDO，预印本）](https://zhoujingyu.com/nedo/) | 以增量势为损失，由梯度历史与上步更新预测顶点增量 |

| 插入位置 | 保留的数值步骤 | 检验 |
| --- | --- | --- |
| 初值预测 | 原求解器继续迭代 | 总迭代数、额外推理开销和残差 |
| 预条件 | Krylov 或多层迭代 | 对称正定要求、条件数、网格加密后的迭代数 |
| 搜索方向 | 线搜索、可行性与状态更新 | 下降性、回溯次数、碰撞和失败回退 |
| 直接预测 | 输出可直接用于下一时间步 | 对照收敛参考解、约束漂移和长期失稳 |

**关联**　[数值求解与优化](solvers.md#数值求解与优化) · [投影动力学](integration.md#投影动力学及其推广) · [NeDO 预印本](https://arxiv.org/abs/2612.31513)

## 观测重建与控制

### 视频、声音与参数反演

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 单图像流体 | Eckert 等（2018）· [Coupled Fluid Density and Motion from Single Views](https://doi.org/10.1111/cgf.13511) | 以运动与输运一致性约束烟雾重建 |
| 全局输运 | Franz 等（2021）· [Global Transport for Fluid Reconstruction](https://ge.in.tum.de/publications/2021-franz-globtrans/) | 跨多个时间步恢复流体密度与速度 |
| 系统辨识 | Murthy 等（2021）· [GradSim](https://arxiv.org/abs/2104.02646) | 结合可微渲染、模拟和图像观测 |
| 神经场 | Chu 等（2022）· [PINF](https://rachelcmy.github.io/pinf_smoke/data/paper.pdf "Physics Informed Neural Fields for Smoke Reconstruction with Sparse Data") | 利用稀疏视角和流体方程重建烟雾 |
| 声音监督 | Clarke 等（2022）· [DiffImpact](https://graphics.stanford.edu/~djames/publication/diffimpact-differentiable-rendering-and-identification-of-impact-sounds/) | 根据碰撞声谱估计接触与材料参数 |
| 场景辨识 | Li 等（2023）· [PAC-NeRF](https://arxiv.org/abs/2303.05512) | 将连续介质动力学与辐射场结合 |
| 动态高斯 | Xie 等（2024）· [PhysGaussian](https://xpandora.github.io/PhysGaussian/) | 将三维高斯几何与材料点的运动和形变相连 |
| 光弹性 | Dave 等（2025）· [NeST](https://doi.org/10.1145/3723873 "NeST: Neural Stress Tensor Tomography by leveraging 3D Photoelasticity") | 以偏振成像观测恢复应力场 |

**相关研究者**　[Jiajun Wu](people.md#p-wu-jiajun)

**关联**　[可微模拟](inverse.md#可微模拟) · [流体观测](fluids.md#观测重建与参数辨识) · [声音](sound.md)

### 角色与机器人控制

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 逆优化 | Liu 等（2005）· [Learning physics-based motion style with nonlinear inverse optimization](https://doi.org/10.1145/1073204.1073314) | 从示例动作学习角色运动风格的目标函数 |
| 分层控制 | Peng 等（2017）· [DeepLoco](https://doi.org/10.1145/3072959.3073602 "DeepLoco: dynamic locomotion skills using hierarchical deep reinforcement learning") | 分离高层落足规划和低层动力学控制 |
| 动作模仿 | Peng 等（2018）· [DeepMimic](https://www.cs.ubc.ca/~van/papers/2018-TOG-deepMimic/index.html) | 以参考动作与任务奖励训练物理角色 |
| 动作响应 | Bergamin 等（2019）· [DReCon](https://doi.org/10.1145/3355089.3356536 "DReCon: data-driven responsive control of physics-based characters") | 将数据驱动运动与动力学反馈控制结合 |
| 对抗先验 | Peng 等（2021）· [AMP](https://xbpeng.github.io/projects/AMP/ "AMP: adversarial motion priors for stylized physics-based character control") | 由判别器提供动作风格奖励 |
| 动作跟踪 | Fussell 等（2021）· [SuperTrack](https://doi.org/10.1145/3478513.3480527 "SuperTrack: motion tracking for physically simulated characters using supervised learning") | 学习模拟角色的参考运动跟踪策略 |
| 生成式控制 | Yao 等（2022）· [ControlVAE](https://doi.org/10.1145/3550454.3555434 "ControlVAE: Model-Based Learning of Generative Controllers for Physics-Based Characters") | 用学习到的动力学与变分模型训练控制器 |
| 技能表示 | Peng 等（2022）· [ASE](https://doi.org/10.1145/3528223.3530110 "ASE: large-scale reusable adversarial skill embeddings for physically simulated characters") | 以对抗学习构建可复用的低层技能 |
| 类别先验 | Zhu 等（2023）· [Neural Categorical Priors for Physics-Based Character Control](https://doi.org/10.1145/3618397) | 学习离散运动表示并用于物理控制 |
| 分数匹配 | Mu 等（2026）· [SMP](https://doi.org/10.1145/3811282 "SMP: Reusable Score-Matching Motion Priors for Physics-Based Character Control") | 将可复用的动作先验用于角色控制 |
| 灵巧操作 | Xu 等（2026）· [MUSIC](https://doi.org/10.1145/3811402 "MUSIC: Learning Muscle-Driven Dexterous Hand Control") | 以肌肉驱动学习手部控制 |

**相关研究者**　[Pieter Abbeel](people.md#p-abbeel-pieter) · [Sehoon Ha](people.md#p-ha-sehoon) · [Jehee Lee](people.md#p-lee-jehee) · [Sergey Levine](people.md#p-levine-sergey) · [Xue Bin (Jason) Peng](people.md#p-peng-xuebin)

**团队**　[Seoul National University · Movement Research Lab](people.md#g-snu-mrl)

**关联**　[角色与生物运动](characters.md) · [刚体与角色控制](inverse.md#刚体与角色控制) · [多体动力学](rigid.md)

### 流体与软体控制

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 软体动物 | Min 等（2019）· [SoftCon](https://doi.org/10.1145/3355089.3356497 "SoftCon: simulation and control of soft-bodied animals with biomimetic actuators") | 结合软体模拟与学习控制策略 |
| 控制参数 | Chu 等（2021）· [Learning meaningful controls for fluids](https://doi.org/10.1145/3450626.3459845) | 从示例中学习可解释的流体控制变量 |
| 水下机器人 | Ma 等（2021）· [DiffAqua](https://doi.org/10.1145/3450626.3459832 "DiffAqua: a differentiable computational design pipeline for soft underwater swimmers with shape interpolation") | 联合调整游动机器人的形态与控制 |
| 复杂操作 | Xian 等（2023）· [FluidLab](https://fluidlab2023.github.io/) | 在可微模拟环境比较优化和学习策略 |
| 流固相互作用 | Li 等（2023）· [DiffFR](https://doi.org/10.1145/3618318 "DiffFR: Differentiable SPH-Based Fluid-Rigid Coupling for Rigid Body Control") | 通过可微 SPH 求解流体驱动下的刚体控制 |
| 虚拟角色 | Song 等（2025）· [Creating Fluid-Interactive Virtual Agents by an Efficient Simulator with Local-domain Control](https://doi.org/10.1145/3730848) | 在流体交互场景中训练角色运动策略 |

**相关研究者**　[胡渊鸣 Yuanming Hu](people.md#p-hu-yuanming)

**关联**　[流体控制](fluids.md#运动控制与编辑) · [流固与多物理场](coupling.md)

## 模型评估

### 数据划分与外推

| 维度 | 划分方式 | 需要隔离的相关样本 |
| --- | --- | --- |
| 时间 | 按完整轨迹、不同初始条件和预测时域划分 | 相邻帧、重叠时间窗、未来帧统计量 |
| 几何 | 留出物体、拓扑、人体或服装版型 | 同一网格的重采样、刚体变换与数据增强副本 |
| 材料 | 参数插值、范围外参数与新本构分开统计 | 同一材料试样、相同加载路径 |
| 离散 | 分别改变网格、粒子数、步长和积分格式 | 训练用高精度解与同源低分辨率变体 |
| 物理情景 | 新边界、接触模式、驱动力与耦合对象 | 同一初始场、动作片段和重复随机种子 |
| 真实实验 | 按相机、试样、设备或实验批次留出 | 标定与测试共用的观测数据 |

### 误差与物理约束

| 问题 | 逐步或局部指标 | 全局或长时指标 |
| --- | --- | --- |
| 材料与固体 | 应力误差、切线与力平衡 | 应力应变回线、塑性功、单元翻转 |
| 流体 | 速度、压力、密度、散度和边界通量 | 体积与动量收支、能谱、涡量和统计稳定性 |
| 布料与颗粒 | 位置、法线、应变、最小间隙 | 穿透时长、接触事件、悬垂和堆积角 |
| 轨迹预测 | 单步误差、方向误差、局部残差 | 时间积分误差、失稳时间、有效预测长度 |
| 控制 | 跟踪误差、控制力和关节限位 | 成功率、跌倒率、能耗和扰动恢复 |
| 生成与重建 | 观测误差、几何距离、跨视图一致性 | 未观测状态、独立模拟回放、分布覆盖与校准 |

### 基线与成本

| 对照 | 记录 |
| --- | --- |
| 物理解算器 | 同离散同预算、同误差不同分辨率、收敛参考解三类基线 |
| 消融 | 移除物理损失、图层级、约束投影、历史输入和训练时噪声 |
| 训练 | 生成样本的物理时间与计算成本、训练步数、随机种子、模型大小 |
| 推理 | 编码、构图与邻域查询、推理、投影、解码、设备传输和峰值显存 |
| 重复使用 | 单场景适配、离线预训练和新增场景的摊销成本 |

**关联**　[误差分解](models.md#误差分解) · [收敛与停止准则](solvers.md#收敛与停止准则) · [梯度检验](inverse.md#梯度检验)

## 数据、实现与基准

### 数据与基准

| 入口 | 对象 | 任务 |
| --- | --- | --- |
| Takamoto 等（2022）· [PDEBench](https://arxiv.org/abs/2210.07182) · [代码](https://github.com/pdebench/PDEBench) | 多类时变与稳态 PDE | 正向预测、反演与多尺度误差 |
| Toshev 等（2023）· [LagrangeBench](https://arxiv.org/abs/2309.16342) · [代码](https://github.com/tumaer/lagrangebench) | 二维与三维粒子流体 | 长程滚动、粒子分布和能量 |
| Ohana 等（2024）· [The Well](https://arxiv.org/abs/2412.00568) · [代码](https://github.com/PolymathicAI/the_well) | 多种物理场模拟轨迹 | 跨系统预测、多变量与分辨率迁移 |
| [GNS](https://proceedings.mlr.press/v119/sanchez-gonzalez20a.html) · [MeshGraphNets](https://github.com/google-deepmind/deepmind-research/tree/master/meshgraphnets) | 颗粒、液体、布料和非结构网格 | 图构建、状态推进和长时稳定性 |
| [HOOD](https://www.research-collection.ethz.ch/entities/publication/c75a9544-767c-48bf-888c-1bd5e7de9412) · [ContourCraft](https://github.com/Dolorousrtur/ContourCraft) | 人和多层服装 | 动作泛化、碰撞与穿透 |
| [FluidLab](https://fluidlab2023.github.io/) · [流体实验](fluids.md#数据与基准) | 流体与可变形材料操作 | 控制、优化与实验对照 |
| [DeepMimic](https://github.com/xbpeng/DeepMimic) · [AMASS](https://amass.is.tue.mpg.de/) | 动作片段和人体运动 | 模仿、跟踪与物理策略 |

### 教材与综述

| 主题 | 资料 |
| --- | --- |
| 物理学习 | Thuerey 等 · [Physics-Based Deep Learning](https://physicsbaseddeeplearning.org/) · Karniadakis 等 · [Physics-Informed Machine Learning](https://doi.org/10.1038/s42254-021-00314-5) |
| 材料 | [Neural Networks for Constitutive Modeling](https://doi.org/10.1007/s11831-023-10009-y) |
| 流体 | Brunton 等 · [Machine Learning for Fluid Mechanics](https://doi.org/10.1146/annurev-fluid-010719-060214) · [Data-Driven Simulation in Fluids Animation: A Survey](https://doi.org/10.1016/j.vrih.2021.02.002) |
| 降阶与算子 | [A Survey of Projection-Based Model Reduction Methods](https://doi.org/10.1137/130932715) · [Neural Operator](https://jmlr.org/papers/v24/21-1524.html) |
| 可微与反演 | [A Review of Differentiable Simulators](https://doi.org/10.1109/ACCESS.2024.3425448) · [Differentiable Visual Computing](https://doi.org/10.1038/s42256-023-00743-0) |
| 算子综述 | [Neural Operators: Is Data All You Need to Model the World?](https://hrishikeshvish.github.io/nosurvey/index.html) |

### 课程与讲义

| 方向 | 资料 |
| --- | --- |
| 求解器与学习 | [Physics-Based Deep Learning 在线示例](https://physicsbaseddeeplearning.org/) · [SIGGRAPH 2026 专题研讨会](https://dpgai.github.io/SIGGRAPH2026/) |
| 降阶与连续介质 | [Barbič 降阶讲义](https://viterbi-web.usc.edu/~jbarbic/femdefo/barbic-courseNotes-modelReduction.pdf) · [有限元课程](https://viterbi-web.usc.edu/~jbarbic/femdefo/) · [网格流体](https://www.cs.ubc.ca/~rbridson/fluidsimulation/) |
| 粒子与耦合 | [SPH 教程](https://sph-tutorial.physics-simulation.org/) · [MPM](https://alexey.stomakhin.com/research/siggraph2016_mpm.pdf) · [多物理场课程](https://multi.physics-simulation.org/) |

### 实现与工具

| 方向 | 实现 |
| --- | --- |
| 可微物理 | [ΦFlow](https://github.com/tum-pbs/PhiFlow) · [DiffTaichi](https://github.com/taichi-dev/difftaichi) · [diffSPH](https://github.com/tum-pbs/diffSPH) · [Warp](https://nvidia.github.io/warp/) |
| 图网络与粒子 | [MeshGraphNets](https://github.com/google-deepmind/deepmind-research/tree/master/meshgraphnets) · [GNS](https://github.com/google-deepmind/deepmind-research/tree/master/learning_to_simulate) · [Deep Lagrangian Fluids](https://github.com/isl-org/DeepLagrangianFluids) |
| 神经算子 | [NeuralOperator](https://github.com/neuraloperator/neuraloperator) · [DeepXDE](https://github.com/lululxvi/deepxde) · [Poseidon](https://github.com/camlab-ethz/poseidon) |
| 衣物与优化 | [NeuralClothSim](https://github.com/navamikairanda/neuralclothsim/) · [ContourCraft](https://github.com/Dolorousrtur/ContourCraft) · [NeDO](https://github.com/zhojyu/nedo) |
| 流体与控制 | [Neural Flow Maps](https://github.com/yitongdeng-projects/neural_flow_maps_code) · [FluidLab](https://github.com/zhouxian/FluidLab) · [DeepMimic](https://github.com/xbpeng/DeepMimic) |

[问题索引](#问题索引) · [方法索引](#方法索引) · [课程与讲座](courses.md) · [教材与综述](literature.md) · [软件与工具](software.md) · [研究者与团队](people.md) · [首页](../README.md)
