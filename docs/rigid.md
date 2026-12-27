# 刚体与多体动力学

[English](en/rigid.md) · [首页](../README.md) · [研究地图](../README.md#研究地图) · [问题索引](#问题索引) · [教材与综述](#教材与综述) · [课程与实现](#课程与实现) · [跨引擎比较](#跨引擎比较) · [研究者与团队](people.md)

[模型与算法](#模型与算法) · [多体表示](#多体表示) · [关节动力学与接触求解](#关节动力学与接触求解) · [刚性近似与耦合](#刚性近似与耦合) · [运动编辑与可微动力学](#运动编辑与可微动力学) · [基准场景与计算成本](#基准场景与计算成本) · [刚体综述与实现](#刚体综述与实现)

## 问题索引

| 对象与任务 | 技术路线 |
| --- | --- |
| 自由运动、质量属性与姿态更新 | [质量、惯量与转动](#质量惯量与转动) · [旋转与积分](#旋转与积分) · [几何积分与约束姿态](#几何积分与约束姿态) |
| 关节链、闭环与机构 | [坐标与接头](#坐标与接头) · [正逆动力学](#正逆动力学) · [闭环、关节与驱动](#闭环关节与驱动) |
| 碰撞、摩擦、堆叠与实时迭代 | [冲击与恢复](#冲击与恢复) · [接触力与互补步进](#接触力与互补步进) · [堆叠与迭代求解](#堆叠与迭代求解) |
| 无穿透、准刚体与流固相互作用 | [旋转轨迹与无穿透](#旋转轨迹与无穿透) · [仿射体与局部变形](#仿射体与局部变形) · [流体、场与破坏](#流体场与破坏) |
| 目标轨迹、参数优化与逆向推断 | [轨迹编辑与逆向搜索](#轨迹编辑与逆向搜索) · [动力学导数](#动力学导数) |
| 守恒、约束、实验与性能 | [多体算法库与引擎](#多体算法库与引擎) · [跨引擎比较](#跨引擎比较) · [守恒与代价](#守恒与代价) |
| 书目、课程与软件 | [教材与综述](#教材与综述) · [课程与实现](#课程与实现) |

## 模型与算法

### 质量、惯量与转动

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 质心与主轴 | Baraff（1997）· [Rigid Body Dynamics](https://www.cs.cmu.edu/~baraff/sigcourse/index.html) | 质心平移与绕质心转动，体坐标惯量与世界坐标角动量 |
| 多面体积分 | Mirtich（1996）· [Fast and Accurate Computation of Polyhedral Mass Properties](https://doi.org/10.1080/10867651.1996.10487458) | 由封闭多面体边界积分求体积、质心和惯性张量 |
| 惯量设计 | Bächer 等（2014）· [Spin-it: optimizing moment of inertia for spinnable objects](https://doi.org/10.1145/2601097.2601157) | 固定外形，优化内部质量分布和旋转轴 |
| 稳定支撑 | Baktash 等（2025）· [Putting Rigid Bodies to Rest](https://doi.org/10.1145/3731203) | 凸体平衡姿态、支撑面和落稳姿态的吸引域 |
| 静力平衡重建 | Ma 等（2026）· [REST3D: Reconstructing Physically Stable 3D Scenes from a Single Image](https://arxiv.org/abs/2605.30338) | 由单幅图像重建具有稳定支撑关系的三维物体布局 |

**相关研究者**　[Moritz Bächer](people.md#p-baecher-moritz) · [Brian Mirtich](people.md#p-mirtich-brian)

### 旋转与积分

| 状态量 | 演化与离散 | 需区分的误差 |
| --- | --- | --- |
| 质心与线动量 | 合外力改变线动量，速度由动量除以质量得到 | 力的积分、冲量施加时刻、质心偏置 |
| 姿态与角动量 | 世界系惯量随姿态旋转，角速度由当前惯量与角动量恢复 | 四元数范数、旋转正交性、角动量和动能分别测量 |
| 刚体上的点 | 点速度为质心速度加角速度与力臂的叉积 | 局部坐标、世界坐标及力矩参考点 |
| 位姿增量 | 左乘世界系增量或右乘机体系增量 | 有限转动的次序、旋转向量在大角度处的分支 |

### 几何积分与约束姿态

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 离散自由陀螺 | Moser、Veselov（1991）· [Discrete Versions of Some Classical Integrable Systems and Factorization of Matrix Polynomials](https://projecteuclid.org/journals/communications-in-mathematical-physics/volume-139/issue-2/Discrete-versions-of-some-classical-integrable-systems-and-factorization-of/cmp/1104203302.pdf) | 旋转群上的离散刚体方程 |
| 李群变分积分 | Lee 等（2007）· [Lie Group Variational Integrators for the Full Body Problem](https://www.sciencedirect.com/science/article/pii/S0045782507000758) | 离散作用量与刚体平移、旋转的耦合更新 |
| 四元数约束 | Maloisel 等（2025）· [A Versatile Quaternion-Based Constrained Rigid Body Dynamics](https://doi.org/10.1145/3730872) | 用四元数表示旋转，联合处理位姿与连接约束 |
| 高维转动 | ten Bosch（2020）· [N-Dimensional Rigid Body Dynamics](https://doi.org/10.1145/3386569.3392483) | 以反对称矩阵表示角速度，推广转动惯量映射 |

**相关研究者**　[Jan Bender](people.md#p-bender-jan) · [Kenny Erleben](people.md#p-erleben-kenny) · [Takahiro Harada](people.md#p-harada-takahiro) · [Ben Jones](people.md#p-jones-ben) · [Young J. Kim](people.md#p-kim-young) · [Zoran Popović](people.md#p-popovic-zoran) · [Tamar Shinar](people.md#p-shinar-tamar) · [Kui Wu](people.md#p-wu-kui)

**关联**　[时间积分与稳定性](integration.md#时间积分与稳定性) · [物理建模与几何表示](models.md#物理建模与几何表示)

## 多体表示

### 坐标与接头

| 表示 | 独立变量 | 关节与接触 |
| --- | --- | --- |
| 最大坐标 | 每个刚体独立平移与旋转 | 铰链限制三维相对平移和两个转动自由度，另加限位、马达或摩擦 |
| 约化坐标 | 固定基或浮动基、各关节的独立坐标 | 树内连接由运动学满足，闭链切开后补回闭合条件 |
| 混合表示 | 约化坐标树与独立刚体分块 | 跨树连接、附加接触和耦合通过约束雅可比连接各块 |
| 仿射近似 | 三维平移和九个线性变换分量 | 刚性由正交约束或能量近似，单独监测剪切、尺度与翻转 |

### 正逆动力学

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 逆动力学 RNEA | Luh 等（1980）· [On-Line Computational Scheme for Mechanical Manipulators](https://doi.org/10.1115/1.3149599) | 向叶节点传递速度和加速度，向根节点累积力与力矩 |
| 复合刚体 CRBA | Walker、Orin（1982）· [Efficient Dynamic Computer Simulation of Robotic Mechanisms](https://doi.org/10.1115/1.3139699) | 合并子树惯量构造广义质量矩阵，再求给定驱动力下的加速度 |
| 关节体 ABA | Featherstone（1983）· [The Calculation of Robot Dynamics Using Articulated-Body Inertias](https://doi.org/10.1177/027836498300200102) | 自叶向根消去关节加速度，再向外回代 |
| 角色动力学 | Armstrong、Green（1985）· [The dynamics of articulated rigid bodies for purposes of animation](https://doi.org/10.1007/bf02021812) | 关节树的递推与动画控制 |
| 分治递推 | Featherstone（1999）· [A Divide-and-Conquer Articulated-Body Algorithm for Parallel O(log(n)) Calculation of Rigid-Body Dynamics. Part 1](https://doi.org/10.1177/02783649922066619) | 二分装配与拆解，缩短并行计算的依赖链 |
| 自适应关节 | Redon 等（2005）· [Adaptive dynamics of articulated bodies](https://doi.org/10.1145/1073204.1073294) | 按运动影响选择参与递推的活动子树 |

**相关研究者**　[Scott L. Delp](people.md#p-delp-scott)

### 闭环、关节与驱动

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 漂移校正 | Baumgarte（1972）· [Stabilization of constraints and integrals of motion in dynamical systems](https://doi.org/10.1016/0045-7825%2872%2990018-7) | 用位置和速度残差反馈修正加速度级约束 |
| 无环等式 | Baraff（1996）· [Linear-Time Dynamics Using Lagrange Multipliers](https://publications.ri.cmu.edu/linear-time-dynamics-using-lagrange-multipliers) | 利用无环连接图消去乘子，另行处理闭合约束 |
| 样条关节 | Lee、Terzopoulos（2008）· [Spline joints for multibody dynamics](https://doi.org/10.1145/1360612.1360621) | 用曲线参数表达耦合平移与转动 |
| 几何刚度 | Tournier 等（2015）· [Stable Constrained Dynamics](https://www.lirmm.fr/~gilles/papers/tournier_TOG15.pdf) | 在受拉系统中保留约束方向变化对应的刚度项 |
| 混合坐标 | Wang 等（2019）· [RedMax: efficient & flexible approach for articulated dynamics](https://doi.org/10.1145/3306346.3322952) | 在最大坐标组装力与导数，映射到约化坐标求解 |
| 刚性子结构 | Peiret 等（2019）· [Schur Complement-based Substructuring of Stiff Multibody Systems with Contact](https://doi.org/10.1145/3355621) | 按子结构分块，利用 Schur 补处理跨块作用 |
| 隐式接触 | Pan、Hauser（2020）· [Implicit Integration for Articulated Bodies with Contact via the Nonconvex Maximal Dissipation Principle](https://arxiv.org/abs/2010.14691) | 后向积分与非线性动力学、最大耗散条件联立 |

**相关研究者**　[Roy Featherstone](people.md#p-featherstone-roy) · [Zherong Pan](people.md#p-pan-zherong) · [Russ Tedrake](people.md#p-tedrake-russ)

**团队**　[MIT Robot Locomotion Group](people.md#g-mit-rlg)

**关联**　[角色动力学与控制](characters.md#动力学与控制) · [约束、投影与优化框架](integration.md#约束投影与优化框架)

## 关节动力学与接触求解

### 冲击与恢复

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 事件与冲量 | Mirtich（1996）· [Impulse-Based Dynamic Simulation of Rigid Body Systems](https://www2.eecs.berkeley.edu/Pubs/TechRpts/1996/7978.html) | 按碰撞时刻调度冲量，近似持续接触 |
| 冲量空间 | Chatterjee、Ruina（1998）· [A New Algebraic Rigid-Body Collision Law Based on Impulse Space Considerations](https://doi.org/10.1115/1.2791938) | 在冲量空间表达可行冲击和能量限制 |
| 恢复映射 | Wang 等（2017）· [Bounce maps: an improved restitution model for real-time rigid-body impact](https://doi.org/10.1145/3072959.3073634) | 用入射状态到出射状态的映射描述刚体反弹 |
| 同时冲击 | Vouga 等（2017）· [All's well that ends well: guaranteed resolution of simultaneous rigid body impact](https://doi.org/10.1145/3072959.3073689) | 多刚体冲击的迭代终止与最终分离速度 |

### 接触力与互补步进

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 静止接触 | Baraff（1989）· [Analytical Methods for Dynamic Simulation of Non-Penetrating Rigid Bodies](https://publications.ri.cmu.edu/analytical-methods-for-dynamic-simulation-of-non-penetrating-rigid-bodies) | 由加速度非穿透条件求接触力 |
| 摩擦可解性 | Baraff（1991）· [Coping with Friction for Non-penetrating Rigid Body Simulation](https://www.cs.cmu.edu/~baraff/papers/sig91.pdf) | 库仑摩擦下接触力解的存在与选择 |
| 主元法 | Baraff（1994）· [Fast Contact Force Computation for Nonpenetrating Rigid Bodies](https://www.cs.cmu.edu/~baraff/papers/sig94.pdf) | 在接触与分离集合间切换，更新约束力 |
| 摩擦锥离散 | Anitescu、Potra（1997）· [Formulating Dynamic Multi-Rigid-Body Contact Problems with Friction as Solvable Linear Complementarity Problems](https://doi.org/10.1023/a:1008292328909) | 多面锥摩擦与线性互补问题 |
| 隐式时间步 | Stewart、Trinkle（2000）· [An Implicit Time-Stepping Scheme for Rigid Body Dynamics with Coulomb Friction](https://www.cse.lehigh.edu/~trink/Papers/STicra00.pdf) | 步内累积冲量，同时纳入碰撞与持续接触 |
| 凸接触模型 | Todorov（2014）· [Convex and Analytically-Invertible Dynamics with Contacts and Constraints](https://homes.cs.washington.edu/~todorov/papers/TodorovICRA14.pdf) | 正逆动力学共用带柔顺性的接触模型 |

**相关研究者**　[David E. Stewart](people.md#p-stewart-david) · [Emanuel Todorov](people.md#p-todorov-emanuel)

### 堆叠与迭代求解

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 支撑传播 | Guendelman 等（2003）· [Nonconvex rigid bodies with stacking](https://www-graphics.stanford.edu/papers/rigid_bodies-sig03/) | 非凸物体的距离场采样、碰撞与分层堆叠 |
| 近似迭代 PGS | [Solver2D](https://box2d.org/posts/2024/02/solver2d/) | 投影 Gauss–Seidel 逐行修正速度，将乘子投影到当前允许区间 |
| 序列冲量 | Catto（2005）· [Iterative Dynamics with Temporal Coherence](https://box2d.org/files/ErinCatto_IterativeDynamicsSlides_GDC2005.pdf) | 约束逐行迭代、累积冲量截断与跨帧热启动 |
| 摩擦投影 | Kaufman 等（2005）· [Fast frictional dynamics for rigid bodies](https://doi.org/10.1145/1073204.1073295) | 接触冲量与受摩擦限制的切向运动 |
| 速度级传播 | Erleben（2007）· [Velocity-based shock propagation for multibody dynamics animation](https://doi.org/10.1145/1243980.1243986) | 沿支撑图传播速度约束，处理大规模堆叠 |
| 交替投影 | Kaufman 等（2008）· [Staggered projections for frictional contact in multibody systems](https://doi.org/10.1145/1409060.1409117) | 交替更新法向接触与切向摩擦可行集 |
| 并行质量分裂 | Tonge 等（2012）· [Mass splitting for jitter-free parallel rigid body simulation](https://doi.org/10.1145/2185520.2185601) | 按并发接触分摊质量，修正并行冲量 |
| 加速一阶法 | Mazhar 等（2015）· [Using Nesterov's Method to Accelerate Multibody Dynamics with Friction and Contact](https://doi.org/10.1145/2735627) | Nesterov 加速与摩擦接触优化 |
| 非光滑牛顿 | Macklin 等（2019）· [Non-smooth Newton Methods for Deformable Multi-body Dynamics](https://doi.org/10.1145/3338695) | 以互补函数统一关节、接触和摩擦残差 |
| 位置级刚体 | Müller 等（2020）· [Detailed Rigid Body Simulation with Extended Position Based Dynamics](https://matthias-research.github.io/pages/publications/PBDBodies.pdf) | 在位置和姿态更新中处理柔顺性、限位与碰撞 |
| 自适应合并 | Coevoet 等（2020）· [Adaptive merging for rigid body simulation](https://doi.org/10.1145/3386569.3392417) | 按相对运动合并近静止刚体，按作用变化拆分 |

**相关研究者**　[Sheldon Andrews](people.md#p-andrews-sheldon) · [David Baraff](people.md#p-baraff-david) · [Erin Catto](people.md#p-catto-erin) · [Erwin Coumans](people.md#p-coumans-erwin) · [Jeff Trinkle](people.md#p-trinkle-jeff) · [Miles Macklin](people.md#p-macklin-miles) · [Matthias Müller-Fischer](people.md#p-muller-matthias)

**关联**　[几何检测](contact.md#几何检测) · [响应模型](contact.md#响应模型) · [数值求解与优化](solvers.md#数值求解与优化)

## 刚性近似与耦合

### 旋转轨迹与无穿透

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 刚体连续检测 | Redon 等（2002）· [Fast Continuous Collision Detection between Rigid Bodies](https://doi.org/10.1111/1467-8659.t01-1-00587) | 刚体运动插值与首次接触时刻 |
| 关节轨迹 | Zhang 等（2007）· [Continuous collision detection for articulated models using Taylor models and temporal culling](https://doi.org/10.1145/1276377.1276396) | 用 Taylor 模型包围关节运动下的空间轨迹 |
| 刚体 IPC | Ferguson 等（2021）· [Intersection-free rigid body dynamics](https://ipc-sim.github.io/rigid-ipc/) | 对旋转产生的弯曲轨迹进行保守检测，约束迭代路径 |
| 多体势垒 | Chen 等（2022）· [A unified newton barrier method for multibody dynamics](https://doi.org/10.1145/3528223.3530076) | 把连接、刚体和接触纳入牛顿求解 |
| 初始穿透 | Dou 等（2026）· [S4R: Scaling for Rigid-Body Interpenetration Resolution](https://frank-zy-dou.github.io/projects/S4R/index.html) | 从缩小后的无交配置逐步恢复尺度，修正静态布局 |

**相关研究者**　[Danny M. Kaufman](people.md#p-kaufman-danny) · [李旻辰 Minchen Li](people.md#p-li-minchen)

### 仿射体与局部变形

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 接触柔性 | Pauly 等（2004）· [Quasi-rigid objects in contact](https://doi.org/10.1145/1028523.1028539) | 在整体刚体运动外求局部接触变形 |
| 仿射体 ABD | Lan 等（2022）· [Affine body dynamics: fast, stable and intersection-free simulation of stiff materials](https://research.adobe.com/publication/affine-body-dynamics-fast-stable-and-intersection-free-simulation-of-stiff-materials/) | 仿射参数与顶点线性相关，能量限制偏离刚性 |
| 多体投影 | Ye 等（2026）· [Projective Affine Body Dynamics for Multibody Systems](https://doi.org/10.1111/cgf.70648) | 将仿射体约束写成局部投影与全局更新 |
| 大规模关节 | He 等（2026）· [M-ABD: Scalable, Efficient, and Robust Multi-Affine-Body Dynamics](https://minsuglly.github.io/mabd/) | 对多仿射体关节系统组织稀疏求解 |
| 振动 | Shi 等（2026）· [Vibrational Affine Body Dynamics](https://sa2026.conference-schedule.org/presentation/?id=papers_1178&sess=sess124) | 以附加振动自由度表达刚体近似遗漏的弹性响应 |
| 分布式仿射体 | Liu 等（2026）· [Distributed Affine Body Dynamics with Adaptive Consensus](https://doi.org/10.1145/3799902.3811106) | 分区模拟仿射体，以自适应一致性约束协调分区间状态 |

**相关研究者**　[王华民 Huamin Wang](people.md#p-wang-huamin)

### 流体、场与破坏

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 统一速度场 | Carlson 等（2004）· [Rigid fluid: animating the interplay between rigid bodies and fluid](https://doi.org/10.1145/1015706.1015733) | 以刚体区域的运动投影连接液体与固体 |
| 压力投影 | Batty 等（2007）· [A Fast Variational Framework for Accurate Solid-Fluid Coupling](https://www.cs.ubc.ca/labs/imager/tr/2007/Batty_VariationalFluids/) | 变分压力求解同时更新流速和刚体速度 |
| 水下运动 | Weißmann、Pinkall（2012）· [Underwater rigid body dynamics](https://doi.org/10.1145/2185520.2185600) | 流体附加惯量与水下刚体运动 |
| 粒子边界 | Akinci 等（2012）· [Versatile Rigid-Fluid Coupling for Incompressible SPH](https://doi.org/10.1145/2185520.2185558) | 边界粒子采样与双向力传递 |
| 刚体破裂 | Zhu 等（2015）· [Simulating rigid body fracture with surface meshes](https://doi.org/10.1145/2766942) | 用表面网格表示裂纹扩展和碎块 |
| 双向压力 | Aanjaneya（2018）· [An Efficient Solver for Two‐way Coupling Rigid Bodies with Incompressible Flow](https://doi.org/10.1111/cgf.13512) | 利用刚体自由度与不可压压力未知量的块结构 |
| 固液摩擦 | Probst、Teschner（2023）· [Monolithic Friction and Contact Handling for Rigid Bodies and Fluids Using SPH](https://doi.org/10.1111/cgf.14727) | 流体、刚体、接触与摩擦联立 |
| 磁相互作用 | Westhofen 等（2024）· [Strongly Coupled Simulation of Magnetic Rigid Bodies](https://doi.org/10.1111/cgf.15185) | 磁力、力矩和刚体状态强耦合 |

**关联**　[流固耦合](fluids.md#流固耦合) · [SPH 边界](sph.md#黏性边界与耦合) · [断裂与切割](solids.md#断裂与切割) · [界面与拓扑变化](coupling.md#界面边界与拓扑变化)

## 运动编辑与可微动力学

### 轨迹编辑与逆向搜索

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 接触隐式规划 | Posa 等（2014）· [A Direct Method for Trajectory Optimization of Rigid Bodies Through Contact](https://groups.csail.mit.edu/robotics-center/public_papers/Posa13.pdf) | 用互补约束联合规划接触时序、状态与驱动力 |
| 交互编辑 | Popović 等（2000）· [Interactive Manipulation of Rigid Body Simulations](https://grail.cs.washington.edu/wp-content/uploads/2015/08/popovic-2000-imo.pdf) | 以用户指定的状态约束反求初始条件 |
| 多路径浏览 | Twigg、James（2007）· [Many-worlds browsing for control of multibody dynamics](https://doi.org/10.1145/1239451.1239465) | 采样碰撞分支，按目标筛选运动 |
| 逆向步进 | Twigg、James（2008）· [Backward steps in rigid body simulation](https://doi.org/10.1145/1360612.1360624) | 从指定结果构造可能的前序碰撞与状态 |
| 流体控制 | Ma 等（2018）· [Fluid directed rigid body control using deep reinforcement learning](https://doi.org/10.1145/3197517.3201334) | 学习施加作用以引导流体中的刚体 |

**相关研究者**　[Jovan Popović](people.md#p-popovic-jovan)

### 动力学导数

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 递归解析导数 | Carpentier、Mansard（2018）· [Analytical Derivatives of Rigid Body Dynamics Algorithms](https://www.roboticsproceedings.org/rss14/p38.html) | 沿运动学树传播空间量的导数 |
| 接触梯度 | Werling 等（2021）· [Fast and Feature-Complete Differentiable Physics for Articulated Rigid Bodies with Contact Constraints](https://www.roboticsproceedings.org/rss17/p034.html) | 对活跃接触约束与冲量求导 |
| 最大坐标 | Howell 等（2022）· [Dojo: A Differentiable Physics Engine for Robotics](https://arxiv.org/abs/2203.00806) | 变分积分、接触内点解与隐式微分 |
| 粒子与刚体 | Li 等（2023）· [DiffFR: Differentiable SPH-Based Fluid-Rigid Coupling for Rigid Body Control](https://doi.org/10.1145/3618318) | 对流体作用与刚体边界的双向传递求导 |

**关联**　[控制与反问题](inverse.md#控制设计与反问题) · [可微模拟](inverse.md#可微模拟) · [接触势与梯度](contact.md#接触势与梯度) · [接触求导](inverse.md#刚体摩擦与接触求导) · [角色与机器人控制](learning.md#角色与机器人控制)

## 基准场景与计算成本

### 多体算法库与引擎

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 生物力学 | Sherman 等（2011）· [Simbody: Multibody Dynamics for Biomedical Research](https://doi.org/10.1016/j.piutam.2011.04.023) | 约束、多体关节、力元与生物力学模型集成 |
| 模型控制 | Todorov 等（2012）· [MuJoCo: A Physics Engine for Model-Based Control](https://doi.org/10.1109/IROS.2012.6386109) | 关节坐标、驱动器、接触与面向控制的正逆动力学 |
| 递归实现 | Felis（2017）· [RBDL: An Efficient Rigid-Body Dynamics Library Using Recursive Algorithms](https://doi.org/10.1007/s10514-016-9574-0) | RNEA、CRBA 与 ABA 的实现和计算代价 |
| 解析导数 | Carpentier 等（2019）· [The Pinocchio C++ Library: A Fast and Flexible Implementation of Rigid Body Dynamics Algorithms and Their Analytical Derivatives](https://doi.org/10.1109/SII.2019.8700380) | 共享空间代数与树遍历计算状态及动力学导数 |

### 跨引擎比较

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 刚体引擎 | Erez 等（2015）· [Simulation Tools for Model-Based Robotics: Comparison of Bullet, Havok, MuJoCo, ODE and PhysX](https://doi.org/10.1109/ICRA.2015.7139807) | 按运动类型、误差和运行时间比较物理引擎 |
| 接触模型 | Le Lidec 等（2024）· [Contact Models in Robotics: A Comparative Analysis](https://doi.org/10.1109/TRO.2024.3434208) | 对比互补条件、摩擦与柔顺性假设造成的系统误差 |

**对照数据**　[SimBenchmark](https://leggedrobotics.github.io/SimBenchmark/) · [场景与脚本](https://github.com/leggedrobotics/SimBenchmark) · [ContactBench](https://github.com/Simple-Robotics/contactbench) · [接触模型预印本](https://arxiv.org/abs/2304.06372)

### 守恒与代价

| 场景 | 控制变量 | 记录量 |
| --- | --- | --- |
| 非对称陀螺 | 主惯量、初始角速度、时间步 | 角动量漂移、旋转动能、正交残差、中间轴翻转时刻 |
| 开链与浮动基 | 链长、分支度、质量比、基座边界 | 逆动力学结果送回正动力学的加速度误差，分别计组装与回代 |
| 四连杆与马达 | 闭环初值、驱动力上限、关节间隙 | 闭合误差、轨迹相差、驱动功和约束功 |
| 碰撞与堆叠 | 统一碰撞代理、惯量、恢复、摩擦、子步与迭代预算 | 首次撞击时间、反弹高度、滑移、静止残余速度、穿透深度 |
| 仿射链 | 刚性系数、连接刚度与收敛阈值 | 线性部分奇异值偏离 1 的幅度、体积比、关节误差 |
| 真实落体 | [Validating Robotics Simulators on Real-World Impacts](https://arxiv.org/abs/2110.00541) 中的落体和落地数据 | 冲击前后速度、落点及多次重复的离散度 |
| 并行求解 | 独立场景数、岛大小、接触图度数、设备与精度 | 单步延迟、吞吐量、最慢帧、内存、固定误差下的耗时 |

## 刚体综述与实现

### 教材与综述

- Featherstone（2008）· [Rigid Body Dynamics Algorithms](https://link.springer.com/book/10.1007/978-1-4899-7560-7)
- Featherstone、Orin（2000）· [Robot Dynamics: Equations and Algorithms](https://royfeatherstone.org/papers/icra00.pdf)
- Bender、Erleben、Trinkle、Coumans（2012）· [Interactive Simulation of Rigid Body Dynamics in Computer Graphics](https://animation.rwth-aachen.de/publication/0525/) · Eurographics STAR
- Bender、Erleben、Trinkle（2014）· [Interactive Simulation of Rigid Body Dynamics in Computer Graphics](https://animation.rwth-aachen.de/publication/0513/) · Computer Graphics Forum
- Bender 等（2017）· [A Survey on Position Based Dynamics](https://www.animation.rwth-aachen.de/publication/0553/)

### 课程与实现

| 方向 | 资源 |
| --- | --- |
| 推导与示例 | [Physically Based Modeling](https://www.cs.cmu.edu/~baraff/sigcourse/index.html) · [Constrained Dynamics](https://www.cs.cmu.edu/~baraff/pbm/constraints.pdf) · [关节交互实验](https://matthias-research.github.io/pages/tenMinutePhysics/25-joints.html) · [Contact and Friction Simulation for Computer Graphics](https://siggraphcontact.github.io/) |
| 多体算法 | [Pinocchio](https://github.com/stack-of-tasks/pinocchio) · [RBDL](https://github.com/rbdl/rbdl) · [RigidBodyDynamics.jl](https://github.com/JuliaRobotics/RigidBodyDynamics.jl) · [Simbody](https://github.com/simbody/simbody) · [DART](https://dartsim.github.io/index.html) |
| 碰撞与动力学 | [Box2D](https://box2d.org/) · [Bullet](https://github.com/bulletphysics/bullet3) · [ODE](https://ode.org/) · [ReactPhysics3D](https://www.reactphysics3d.com/) · [MuJoCo](https://mujoco.org/) · [Project Chrono](https://projectchrono.org/) |
| 并行实现 | [Harada · GPU Gems 3](https://developer.nvidia.com/gpugems/gpugems3/part-v-physics-simulation/chapter-29-real-time-rigid-body-simulation-gpus) · [Coumans · GDC](https://storage.googleapis.com/google-code-archive-downloads/v2/code.google.com/bullet/GDC2013_ErwinCoumans_GPU_rigid_body_simulation.pdf) · [PhysX](https://github.com/NVIDIA-Omniverse/PhysX) · [Newton](https://github.com/newton-physics/newton) |
| 约束与势垒 | [PositionBasedDynamics](https://github.com/InteractiveComputerGraphics/PositionBasedDynamics) · [Rigid IPC](https://github.com/ipc-sim/rigid-ipc) · [libuipc](https://github.com/spiriMirror/libuipc) |

**团队**　[Interactive Computer Graphics](people.md#g-icg) · [NVIDIA High-Fidelity Physics Research](people.md#g-nvidia) · [Utah Graphics Lab](people.md#g-utah)

**索引**　[刚体与多体软件](software.md#刚体与多体) · [专题课程与讲座](courses.md#专题课程与讲座)

[问题索引](#问题索引) · [课程与讲座](courses.md#按专题选课) · [论文检索](literature.md#会议期刊与检索) · [软件与工具](software.md) · [研究者与团队](people.md) · [首页](../README.md)
