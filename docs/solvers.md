# 数值求解与大规模计算

[English](en/solvers.md) · [首页](../README.md) · [研究地图](../README.md#研究地图) · [问题索引](#问题索引) · [方法索引](#方法索引) · [教材与综述](#教材与综述) · [课程与讲义](#课程与讲义) · [实现与工具](#实现与工具) · [数据与基准](#数据与基准) · [研究者与团队](people.md)

## 问题索引

| 系统或场景 | 主要问题 | 计算路径 |
| --- | --- | --- |
| 不可压缩流、黏性扩散 | [压力与扩散](#压力与扩散) · [线性系统与预条件](#线性系统与预条件) | [多层求解与域分解](#多层求解与域分解) · [流体与谱降阶](#流体与谱降阶) |
| 软体、肌肉、薄壳 | [非线性与分块迭代](#非线性与分块迭代) · [曲率与牛顿方向](#曲率与牛顿方向) | [稀疏直接法](#稀疏直接法) · [几何与代数多重网格](#几何与代数多重网格) |
| 颗粒堆积、机器人、关节 | [鞍点与约束系统](#鞍点与约束系统) · [接触迭代](#接触迭代) | [加速与分裂](#加速与分裂) · [并行与负载均衡](#并行与负载均衡) |
| 实时变形与交互 | [模型降阶与自适应](#模型降阶与自适应) · [基空间与采样](#基空间与采样) | [接触与非线性降阶](#接触与非线性降阶) · [自适应离散](#自适应离散) |
| 高分辨率与大场景 | [计算架构](#计算架构) · [稀疏存储与装配](#稀疏存储与装配) | [收敛与停止准则](#收敛与停止准则) · [数据与基准](#数据与基准) |

## 方法索引

| 计算任务 | 专题 |
| --- | --- |
| [数值求解与优化](#数值求解与优化) | [线性系统与预条件](#线性系统与预条件) · [稀疏直接法](#稀疏直接法) · [Krylov 子空间法](#krylov-子空间法) · [预条件与平滑](#预条件与平滑) · [压力与扩散](#压力与扩散) · [鞍点与约束系统](#鞍点与约束系统) · [非线性与分块迭代](#非线性与分块迭代) · [曲率与牛顿方向](#曲率与牛顿方向) · [加速与分裂](#加速与分裂) · [接触迭代](#接触迭代) · [收敛与停止准则](#收敛与停止准则) |
| [降阶、自适应与并行计算](#降阶自适应与并行计算) | [模型降阶与自适应](#模型降阶与自适应) · [基空间与采样](#基空间与采样) · [接触与非线性降阶](#接触与非线性降阶) · [流体与谱降阶](#流体与谱降阶) · [自适应离散](#自适应离散) · [多层求解与域分解](#多层求解与域分解) · [几何与代数多重网格](#几何与代数多重网格) · [计算架构](#计算架构) · [无矩阵算子与部分装配](#无矩阵算子与部分装配) · [多核、向量化与 GPU](#多核向量化与-gpu) · [稀疏存储与装配](#稀疏存储与装配) · [并行与负载均衡](#并行与负载均衡) |
| [资料与实验](#资料与实验) | [教材与综述](#教材与综述) · [课程与讲义](#课程与讲义) · [实现与工具](#实现与工具) · [数据与基准](#数据与基准) |

## 数值求解与优化

**相关研究者**　[Erin Catto](people.md#p-catto-erin) · [Marco Fratarcangeli](people.md#p-fratarcangeli-marco) · [李旻辰 Minchen Li](people.md#p-li-minchen) · [刘天添 Tiantian Liu](people.md#p-liu-tiantian) · [Yin Yang](people.md#p-yang-yin) · [Denis Zorin](people.md#p-zorin-denis)

### 线性系统与预条件

| 系统 | 典型来源 | 解法与限制 |
| --- | --- | --- |
| 对称正定（SPD） | 有适当边界的扩散算子、正定切线矩阵 | Cholesky、PCG；标准 PCG 要求预条件器对称正定 |
| 对称半正定 | 纯 Neumann 压力、自由弹性体 | 投影掉相容零空间，或施加规范条件后求解 |
| 对称不定 | 混合有限元、KKT、非凸弹性 Hessian | 带主元的 LDLᵀ、MINRES、块预条件 |
| 非对称 | 上风对流、非对称耦合、部分摩擦线性化 | LU、GMRES、BiCGStab；重启长度影响存储和收敛 |
| 矩形最小二乘 | 几何拟合、测量反演、降阶投影 | QR、SVD、LSQR；显式正规方程可能放大病态性 |
| 随迭代变化的预条件 | 可变内层容差、自适应多层校正 | 柔性 Krylov 法，分开统计外迭代与预条件耗时 |

### 稀疏直接法

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 分解更新 | Hecht 等（2012）· [Updated sparse cholesky factors for corotational elastodynamics](https://doi.org/10.1145/2231816.2231821) | 在共旋弹性步进中更新稀疏 Cholesky 因子 |
| 固定结构 | Liu 等（2013）· [Fast simulation of mass-spring systems](https://doi.org/10.1145/2508363.2508406) | 分离弹簧方向与位置，复用全局系统分解 |
| 投影动力学 | Bouaziz 等（2014）· [Projective Dynamics](https://tiantianliu.cn/papers/bouaziz14projective/bouaziz14projective.html "Projective dynamics: fusing constraint projections for fast simulation") | 固定离散、权重和时间步时预分解全局矩阵 |
| 增广系统 | Yeung 等（2016）· [Interactively Cutting and Constraining Vertices in Meshes Using Augmented Matrices](https://doi.org/10.1145/2856317) | 切割与新增几何约束触发低维矩阵修正 |
| 拓扑变化 | Li 等（2021）· [Interactive cutting and tearing in projective dynamics with progressive cholesky updates](https://doi.org/10.1145/3478513.3480505) | 对切割、撕裂后的局部变化更新求解结构 |
| 多尺度分解 | Chen 等（2021）· [Multiscale Cholesky preconditioning for ill-conditioned problems](https://doi.org/10.1145/3450626.3459851) | 用分层 Cholesky 构造病态系统的预条件 |
| 网格矩阵置换 | Zarebavani 等（2026）· [Fast Sparse Matrix Permutation for Mesh-Based Direct Solvers](https://doi.org/10.1145/3799902.3811189) | 利用网格连接结构计算稀疏直接求解所需的矩阵置换 |

| 阶段 | 选择与代价 |
| --- | --- |
| 重排 | 近似最小度、嵌套剖分，比较填充与消元树深度 |
| 符号分析 | 固定非零结构、消元次序和主元策略时复用分析结果 |
| 数值分解 | 系数变化时重新分解或局部更新，统计因子内存与工作区 |
| 回代 | 固定系数、多右端或伴随求解中复用因子 |

**相关研究者**　[Timothy A. Davis](people.md#p-davis-timothy)

### Krylov 子空间法

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| CG | Hestenes、Stiefel（1952）· [Methods of Conjugate Gradients for Solving Linear Systems](https://doi.org/10.6028/jres.049.044) | 在 SPD 系统的 Krylov 子空间中最小化能量范数误差 |
| MINRES | Paige、Saunders（1975）· [Solution of Sparse Indefinite Systems of Linear Equations](https://doi.org/10.1137/0712047) | 用 Lanczos 递推处理对称不定系统 |
| LSQR | Paige、Saunders（1982）· [LSQR: An Algorithm for Sparse Linear Equations and Sparse Least Squares](https://doi.org/10.1145/355984.355989) | 双对角化，只需矩阵及转置的向量乘积 |
| GMRES | Saad、Schultz（1986）· [GMRES: A Generalized Minimal Residual Algorithm for Solving Nonsymmetric Linear Systems](https://doi.org/10.1137/0907058) | Arnoldi 正交化和残差最小化，可定期重启 |
| BiCGStab | van der Vorst（1992）· [Bi-CGSTAB](https://doi.org/10.1137/0913035) | 以稳定化多项式改善双共轭梯度的残差变化 |
| FGMRES | Saad（1993）· [A Flexible Inner-Outer Preconditioned GMRES Algorithm](https://doi.org/10.1137/0914028) | 分别保存正交基与经过可变预条件的搜索方向 |

**资料**　[Shewchuk 讲义](https://www.cs.cmu.edu/~quake-papers/painless-conjugate-gradient.pdf) · [Saad 教材](https://epubs.siam.org/doi/book/10.1137/1.9780898718003) · [线性系统讲义](https://phys-sim-book.github.io/special-topics/linear-system/linear_sys.html)

**相关研究者**　[Yousef Saad](people.md#p-saad-yousef)

### 预条件与平滑

| 方法 | 主要操作 | 成本与适用条件 |
| --- | --- | --- |
| Jacobi、块 Jacobi | 对角缩放或节点局部小块求逆 | 并行粒度细，长波误差衰减较慢 |
| Gauss–Seidel、SSOR | 按次序或分色访问最新邻接值 | 前后扫掠可构造对称预条件 |
| 不完全分解 | IC、MIC、ILU，限制填充或设丢弃阈值 | 零主元、正定性、三角求解并行度 |
| 多重网格 | 细层平滑、残差限制、粗层校正与延拓 | 层级构建、近零空间和粗层复杂度 |
| Schwarz | 重叠或不重叠子域局部求解 | 块大小、重叠宽度、全局粗空间 |
| 消去与低秩修正 | 剔除少量困难模态，或为强耦合子块增加直接解 | 子空间构造、更新与投影费用 |

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| Chebyshev | Wang（2015）· [A chebyshev semi-iterative approach for accelerating projective and position-based dynamics](https://doi.org/10.1145/2816795.2818063) | 以谱区间估计调节固定点更新 |
| 多色 Gauss–Seidel | Fratarcangeli 等（2016）· [Vivace](https://mfratarcangeli.github.io/publication/sigasia2016/ "Vivace: a practical gauss-seidel method for stable soft body dynamics") | 并行执行无写冲突的局部更新 |
| 多层加性 Schwarz | Wu 等（2022）· [A GPU-based multilevel additive schwarz preconditioner for cloth and deformable body simulation](https://wanghmin.github.io/publication/wu-2022-gbm/) | 在 GPU 上并行装配并求解局部块 |
| 局部高刚度 | Paik 等（2026）· [A Purely Algebraic Solver for Locally Stiff Linear Systems](https://courant.nyu.edu/gcl/papers/2026-stiff-solver.pdf) | 自动选出病态子空间，对局部直接分解与全局预条件做组合 |

### 压力与扩散

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 变分压力 | Batty 等（2007）· [A fast variational framework for accurate solid-fluid coupling](https://www.cs.ubc.ca/labs/imager/tr/2007/Batty_VariationalFluids/) | 用速度质量矩阵和边界几何构造压力系统 |
| 切割单元 | Weber 等（2015）· [A Cut‐Cell Geometric Multigrid Poisson Solver for Fluid Simulation](https://doi.org/10.1111/cgf.12577) | 在不规则边界上构造几何多重网格 |
| 黏性自由面 | Larionov 等（2017）· [Variational stokes](https://doi.org/10.1145/3072959.3073628) | 在统一 Stokes 系统中处理速度、压力与黏性 |
| 黏性流 | Aanjaneya 等（2019）· [An Efficient Geometric Multigrid Solver for Viscous Liquids](https://cs.uwaterloo.ca/~c2batty/papers/Aanjaneya2019/Aanjaneya2019.pdf) | 面与边上的黏性耦合和几何多层平滑 |
| 分离边界 | Lai 等（2020）· [Fast and Scalable Solvers for the Fluid Pressure Equations with Separating Solid Boundary Conditions](https://doi.org/10.1111/cgf.13909) | 处理液体离开固体边界时的单侧约束 |
| 大规模压力 | Shao 等（2022）· [A Fast Unsmoothed Aggregation Algebraic Multigrid Framework](https://doi.org/10.1145/3528223.3530109 "A fast unsmoothed aggregation algebraic multigrid framework for the large-scale simulation of incompressible flow") | 用非平滑聚合建立不可压缩流的代数多重网格 |
| 开放边界 | Ni 等（2026）· [Efficient Open-Boundary Poisson Solves](https://doi.org/10.1145/3842558) | 处理非封闭计算域的压力边界 |

**相关研究者**　[Christopher Batty](people.md#p-batty-christopher)

**关联**　[压力投影与边界](fluids.md#压力投影与边界) · [光滑粒子流体动力学](sph.md) · [空间离散](models.md#网格离散)

### 鞍点与约束系统

| 环节 | 分块方程 |
| --- | --- |
| 原始变量 | $A x+B^\mathsf{T}\lambda=f$，$A$ 可为质量或切线矩阵 |
| 约束变量 | $Bx-C\lambda=g$，$C$ 可表示柔度或稳定化 |
| 消元 | $A$ 可逆时，$(BA^{-1}B^\mathsf{T}+C)\lambda=BA^{-1}f-g$ |
| 矩阵自由应用 | 依次施加 $B^\mathsf{T}$、近似或精确的 $A^{-1}$ 和 $B$，加上 $C$ 项 |
| 秩与零空间 | 冗余关节、压力常量模态、自由刚体模态、混合有限元稳定性 |

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 关节树 | Featherstone（2008）· [Rigid Body Dynamics Algorithms](https://link.springer.com/book/10.1007/978-1-4899-7560-7) | 铰接体递推与广义质量矩阵的隐式消元 |
| 柔性约束 | Tournier 等（2015）· [Stable constrained dynamics](https://doi.org/10.1145/2766969) | 在统一系统中处理刚性和柔性约束 |
| 刚性多体 | Peiret 等（2019）· [Schur Complement-based Substructuring of Stiff Multibody Systems with Contact](https://doi.org/10.1145/3355621) | 对子结构内部变量消元，保留接口耦合 |
| 混合坐标 | Wang 等（2019）· [RedMax](https://doi.org/10.1145/3306346.3322952 "RedMax: efficient & flexible approach for articulated dynamics") | 在约化与最大坐标表示之间传递运动及约束 |
| 混合有限元 | Ruan 等（2024）· [MiNNIE](https://doi.org/10.1145/3687758 "MiNNIE: a Mixed Multigrid Method for Real-time Simulation of Nonlinear Near-Incompressible Elastics") | 位移和辅助场的联合多重网格 |

**关联**　[刚体与多体](rigid.md) · [约束形式](integration.md#约束形式) · [多物理场耦合](coupling.md)

### 非线性与分块迭代

| 方法 | 方向或子问题 | 控制量 |
| --- | --- | --- |
| 梯度下降、非线性 CG | 梯度或共轭方向 | 缩放、重启、线搜索 |
| 牛顿与非精确牛顿 | 求解 $H p=-g$ 或满足给定相对线性残差 | 下降性、内层容差、线搜索或信赖域 |
| Gauss–Newton、LM | 最小二乘雅可比的正规矩阵，可加阻尼 | 局部线性拟合、残差和正则化 |
| 拟牛顿、L-BFGS | 利用位移与梯度差更新曲率近似 | 曲率条件、历史长度与初始缩放 |
| 分块下降 | 固定其他块，在局部变量上最小化能量 | 分块、更新次序和跨块传播 |
| SQP、内点与增广拉格朗日 | 线性化约束、障碍或罚项与乘子更新 | 可行性、互补性、对偶残差 |

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 非精确牛顿 | Dembo 等（1982）· [Inexact Newton Methods](https://doi.org/10.1137/0719025) | 控制每轮线性系统的相对求解误差 |
| L-BFGS | Liu、Nocedal（1989）· [On the Limited Memory BFGS Method for Large Scale Optimization](https://doi.org/10.1007/BF01589116) | 以有限历史构造低存储拟牛顿方向 |
| 拟牛顿弹性 | Liu 等（2017）· [Quasi-Newton Methods for Real-Time Simulation of Hyperelastic Materials](https://tiantianliu.cn/papers/liu17quasi/liu17quasi.pdf) | 用投影动力学矩阵近似 Hessian |
| 局部模板 | Lan 等（2023）· [Second-order Stencil Descent for Interior-point Hyperelasticity](https://doi.org/10.1145/3592104) | 在内点超弹性问题中使用局部二阶方向 |
| VBD | Chen 等（2024）· [Vertex Block Descent](https://ankachan.github.io/Projects/VertexBlockDescent/index.html) | 按顶点最小化局部增量势，分色并行 |
| AVBD | Giles 等（2025）· [Augmented Vertex Block Descent](https://graphics.cs.utah.edu/research/projects/avbd/) | 把约束乘子和罚参数加入顶点更新 |
| 混合迭代 | Lan 等（2025）· [JGS2](https://doi.org/10.1145/3731183 "JGS2: Near Second-order Converging Jacobi/Gauss-Seidel for GPU Elastodynamics") | 结合 Jacobi、Gauss–Seidel 与曲率近似 |
| 伪刚度 | Qin 等（2026）· [SchurVBD](https://doi.org/10.1145/3872759 "SchurVBD: Accelerating Vertex Block Descent by Mitigating Pseudo-Stiffness via Local Schur Relaxation") | 用局部 Schur 补改进顶点下降方向 |
| 单元分块 | Mohammadian 等（2026）· [MeshFEM](https://doi.org/10.1145/3811386 "MeshFEM: A Block-accelerated Solver for Nonlinear Finite Elements") | 以块更新加速非线性有限元求解 |

**相关研究者**　[Anka He Chen](people.md#p-chen-anka) · [Marco Fratarcangeli](people.md#p-fratarcangeli-marco) · [Miles Macklin](people.md#p-macklin-miles) · [Sofien Bouaziz](people.md#p-bouaziz-sofien) · [Fabian Löschner](people.md#p-loeschner-fabian)

**团队**　[Utah Graphics Lab](people.md#g-utah)

### 曲率与牛顿方向

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 准静态 | Teran 等（2005）· [Robust Quasistatic Finite Elements and Flesh Simulation](https://graphics.cs.wisc.edu/Papers/2005/TSIF05/) | 修正局部切线矩阵的不定方向 |
| 材料谱 | Smith 等（2018）· [Stable Neo-Hookean Flesh Simulation](https://doi.org/10.1145/3180491) | 稳定 Neo-Hookean 储能和局部 Hessian 处理 |
| 解析特征系 | Smith 等（2019）· [Analytic Eigensystems for Isotropic Distortion Energies](https://doi.org/10.1145/3241041) | 分离各向同性畸变能的特征方向与曲率 |
| 薄壳弯曲 | Wang 等（2023）· [Stable Discrete Bending by Analytic Eigensystem and Adaptive Orthotropic Geometric Stiffness](https://doi.org/10.1145/3618372) | 用解析谱分解和自适应处理稳定离散弯曲 |
| 特征值混合 | Cheng 等（2025）· [Eigenvalue Blending for Projected Newton](https://doi.org/10.1111/cgf.70027) | 在投影牛顿法中组合不同曲率修正规则 |
| 渐进投影 | Fernández‐Fernández 等（2026）· [Progressively Projected Newton's Method](https://diglib.eg.org/items/a05f8dfd-4f78-4be0-b1d5-f63bf11cd307) | 按求解进展调整局部曲率投影 |
| 增量势 | Longva 等（2026）· [Pitfalls of Projection](https://doi.org/10.1145/3829351 "Pitfalls of Projection: A study of Newton-type solvers for incremental potentials") | 比较牛顿类方法中的 Hessian 投影与收敛行为 |

**可行性**　单元翻转界限 · 连续碰撞检测 · 下降方向与 Armijo 回溯 · [投影牛顿](https://phys-sim-book.github.io/simulation-with-optimization/projected-newton/summary.html) · [增量势接触](contact.md#增量势接触ipc)

**相关研究者**　[Jorge Nocedal](people.md#p-nocedal-jorge)

### 加速与分裂

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| ADMM | Boyd 等（2011）· [Distributed Optimization and Statistical Learning via the Alternating Direction Method of Multipliers](https://doi.org/10.1561/2200000016) | 交替求解局部变量、共识变量并更新对偶量 |
| 弹性分裂 | Overby 等（2017）· [ADMM ⊇ Projective Dynamics](https://mattoverby.net/pages/admmpd_abstract.html) | 将一般超弹性材料和动态约束引入局部全局框架 |
| 固定点加速 | Zhang 等（2019）· [Accelerating ADMM for efficient simulation and optimization](https://doi.org/10.1145/3355089.3356491) | 根据历史残差外推 ADMM 迭代 |
| Anderson 加速 | Ouyang 等（2020）· [Anderson Acceleration for Nonconvex ADMM Based on Douglas-Rachford Splitting](https://doi.org/10.1111/cgf.14081) | 在 Douglas–Rachford 分裂变量上加速非凸 ADMM |
| 权重与旋转 | Brown、Narain（2021）· [WRAPD](https://doi.org/10.1145/3450626.3459942 "WRAPD: weighted rotation-aware ADMM for parameterization and deformation") | 在形变和参数化问题中使用加权旋转感知分裂 |
| 障碍增广 | Guo 等（2024）· [Barrier-Augmented Lagrangian for GPU-based Elastodynamic Contact](https://doi.org/10.1145/3687988) | 分离接触约束局部处理与全局弹性求解 |
| 域分解 PD | Lu 等（2025）· [High-performance CPU Cloth Simulation Using Domain-decomposed Projective Dynamics](https://doi.org/10.1145/3731182) | 划分布料子域并协调跨域投影 |
| 多层求积 | Guo 等（2026）· [Multi-level Quadrature for Projective Dynamics](https://sa2026.conference-schedule.org/presentation/?id=papers_1081&sess=sess124) | 在投影动力学中按层级组织求积与全局更新 |

**相关研究者**　[Stephen Boyd](people.md#p-boyd-stephen)

**关联**　[投影动力学及其推广](integration.md#投影动力学及其推广) · [可微模拟](inverse.md#可微模拟)

### 接触迭代

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 主动集 | Baraff（1994）· [Fast Contact Force Computation for Nonpenetrating Rigid Bodies](https://www.cs.cmu.edu/~baraff/papers/sig94.pdf) | 切换分离与接触状态，处理非负接触力 |
| 投影 Gauss–Seidel | Catto（2006）· [Sequential Impulses](https://box2d.org/files/ErinCatto_SequentialImpulses_GDC2006.pdf) | 逐接触施加冲量，裁剪累计冲量并热启动 |
| 交替投影 | Kaufman 等（2008）· [Staggered projections for frictional contact in multibody systems](https://doi.org/10.1145/1409060.1409117) | 分别处理法向和切向接触 |
| 纤维摩擦 | Bertails-Descoubes 等（2011）· [A nonsmooth Newton solver for capturing exact Coulomb friction in fiber assemblies](https://doi.org/10.1145/1899404.1899410) | 以非光滑牛顿法求解库仑摩擦方程 |
| 并行刚体 | Tonge 等（2012）· [Mass splitting for jitter-free parallel rigid body simulation](https://doi.org/10.1145/2185520.2185601) | 按接触分配有效质量，减少并行更新的抖动 |
| 加速梯度 | Mazhar 等（2015）· [Using Nesterov's Method to Accelerate Multibody Dynamics with Friction and Contact](https://doi.org/10.1145/2735627) | 在接触和摩擦迭代中使用 Nesterov 加速 |
| 非光滑牛顿 | Macklin 等（2019）· [Non-smooth Newton Methods for Deformable Multi-body Dynamics](https://doi.org/10.1145/3338695) | 对互补函数和多体形变系统联合线性化 |
| 薄结构 | Daviet（2020）· [Simple and scalable frictional contacts for thin nodal objects](https://doi.org/10.1145/3386569.3392439) | 按节点组织可扩展的摩擦接触更新 |
| 内点法 | Li 等（2020）· [Incremental Potential Contact](https://doi.org/10.1145/3386569.3392425 "Incremental potential contact: intersection-and inversion-free, large-deformation dynamics") | 对间隙构造障碍，保持迭代轨迹可行 |
| Gauss–Newton | Huang 等（2024）· [GIPC](https://doi.org/10.1145/3643028 "GIPC: Fast and Stable Gauss-Newton Optimization of IPC Barrier Energy") | 近似接触曲率并在 GPU 上求解 |
| 摩擦分裂 | Song 等（2026）· [A Splitting Architecture for Exact Reduced Coulomb Friction](https://www.cs.ubc.ca/research/fbf-friction/) | 在约化变量中求解精确库仑摩擦 |

**关联**　[碰撞与接触](contact.md) · [碰撞与时步推进](integration.md#碰撞与时步推进) · [接触求导](inverse.md#残差轨迹与事件)

### 收敛与停止准则

| 系统 | 同时报告的量 |
| --- | --- |
| 线性系统 | 真实残差 $r=b-Ax$ 的范数、绝对与相对阈值、预条件残差、迭代数 |
| 最小二乘 | 拟合残差与 $A^\mathsf{T}r$，秩或条件数估计 |
| 无约束非线性 | 缩放梯度、增量、目标值变化、回溯数与停止原因 |
| 等式与不等式 | 原始可行性、对偶驻值误差、互补间隙 |
| 接触 | 最小间隙、穿透、摩擦锥违背、粘滑状态与约束冲量 |
| 固定帧预算 | 误差随墙钟时间的曲线，统计超时帧与失败例 |

## 降阶、自适应与并行计算

### 模型降阶与自适应

| 层次 | 构造 | 误差来源 |
| --- | --- | --- |
| 模态 | 广义特征问题 $K\phi_i=\omega_i^2M\phi_i$，去除刚体模态 | 线性化点和截断频率 |
| 快照与 POD | 用带质量内积的 SVD 得到 $x\approx x_0+Uq$ | 训练轨迹与基空间外分量 |
| 投影 | Galerkin 残差 $U^\mathsf{T}r=0$，Petrov–Galerkin 采用独立检验空间 | 投影、离散与时间推进误差 |
| 超降阶 | 用少量单元或样本近似非线性力与切线 | 采样误差、稳定性和外推 |
| 在线自适应 | 更新局部基、升回全空间或改变网格 | 转移误差和更新成本 |

**相关研究者**　[Ryoichi Ando](people.md#p-ando-ryoichi) · [Jernej Barbič](people.md#p-barbic-jernej) · [Jiong Chen](people.md#p-chen-jiong) · [Peter Yichen Chen](people.md#p-chen-peter) · [François Faure](people.md#p-faure-francois) · [黄劲 Jin Huang](people.md#p-huang-jin) · [Doug L. James](people.md#p-james-doug) · [Takashi Kanai](people.md#p-kanai-takashi) · [John Keyser](people.md#p-keyser-john) · [Paul G. Kry](people.md#p-kry-paul) · [Alexandre Mercier-Aubin](people.md#p-mercier-aubin-alexandre) · [Rahul Narain](people.md#p-narain-rahul) · [Derek Nowrouzezahrai](people.md#p-nowrouzezahrai-derek) · [Yiying Tong](people.md#p-tong-yiying) · [Ye Zhao](people.md#p-zhao-ye)

### 基空间与采样

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 模态动画 | Pentland、Williams（1989）· [Good Vibrations: Modal Dynamics for Graphics and Animation](https://www.cs.toronto.edu/~jacobson/seminar/pentland-and-williams-1989.pdf) | 以低维振型表示物体变形 |
| 子空间积分 | Barbič、James（2005）· [Real-Time subspace integration for St. Venant-Kirchhoff deformable models](https://publications.ri.cmu.edu/real-time-subspace-integration-for-st-venant-kirchhoff-deformable-models) | 预计算 St. Venant–Kirchhoff 内力多项式 |
| 最优求积 | An 等（2008）· [Optimizing cubature for efficient integration of subspace deformations](https://graphics.stanford.edu/~djames/publication/optimizing-cubature-for-efficient-integration-of-subspace-deformations/) | 由训练样本选取带权积分点，近似子空间内力 |
| 在线更新 | Kim、James（2009）· [Skipping steps in deformable simulation with online model reduction](https://doi.org/10.1145/1618452.1618469) | 交替使用完整模拟和在线更新的低维模型 |
| DEIM | Chaturantabut、Sorensen（2010）· [Nonlinear Model Reduction via Discrete Empirical Interpolation](https://doi.org/10.1137/090766498) | 插值少量非线性分量，重建投影残差 |
| 预计算 | von Tycowicz 等（2013）· [An efficient construction of reduced deformable objects](https://doi.org/10.1145/2508363.2508392) | 加快可变形体低维模型的构建 |
| 布料 | Hahn 等（2014）· [Subspace clothing simulation using adaptive bases](https://doi.org/10.1145/2601097.2601160) | 随姿态和局部形变改变子空间基 |
| 旋转与应变 | Pan 等（2015）· [Subspace dynamic simulation using rotation-strain coordinates](https://doi.org/10.1145/2816795.2818090) | 用非线性形变坐标表征大旋转 |
| 局部线性模型 | Tao 等（2026）· [Interpolated Adaptive Linear Reduced Order Modeling for Deformation Dynamics](https://doi.org/10.1111/cgf.70371) | 插值自适应低维空间与动力学 |
| 边界条件与降阶 | Liao 等（2026）· [Boundary-aware Neural Model Reduction for PDEs](https://doi.org/10.1145/3799902.3811153) | 将边界配置作为输入，跨形状学习 Dirichlet、Robin 与混合边界下的特征基 |

**相关研究者**　[Karen E. Willcox](people.md#p-willcox-karen)

### 接触与非线性降阶

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 碰撞查询 | James、Pai（2004）· [BD-Tree](https://doi.org/10.1145/1015706.1015735 "BD-tree: output-sensitive collision detection for reduced deformable models") | 用形变基的界更新层次包围结构 |
| 局部细节 | Harmon、Zorin（2013）· [Subspace integration with local deformations](https://doi.org/10.1145/2461912.2461922) | 在整体低维运动上叠加局部变形 |
| 自接触 | Teng 等（2014）· [Simulating articulated subspace self-contact](https://doi.org/10.1145/2601097.2601181) | 处理关节子空间中的身体自接触 |
| 局部全空间 | Teng 等（2015）· [Subspace condensation: full space adaptivity for subspace deformations](https://doi.org/10.1145/2766904) | 通过子空间凝聚引入完整自由度 |
| 潜空间 | Fulton 等（2019）· [Latent-space Dynamics for Reduced Deformable Simulation](https://doi.org/10.1111/cgf.13645) | 用自编码器表示非线性形变流形 |
| 高阶导数 | Shen 等（2021）· [High-order differentiable autoencoder for nonlinear model reduction](https://doi.org/10.1145/3450626.3459754) | 为非线性模型降阶构造可高阶微分的解码器 |
| 动态接触区 | Trusty 等（2024）· [Trading Spaces: Adaptive Subspace Time Integration for Contacting Elastodynamics](https://doi.org/10.1145/3687946) | 在不同子空间间切换时间积分 |
| 神经子空间 | Lyu 等（2024）· [Accelerate Neural Subspace-Based Reduced-Order Solver of Deformable Simulation by Lipschitz Optimization](https://doi.org/10.1145/3687961) | 加速神经降阶模型的在线求解 |
| GPU 代数粗化 | Wang 等（2026）· [AGIPC: Adaptive In-Solve Algebraic Coarsening for GPU IPC](https://doi.org/10.1145/3799902.3811199) | 根据 Green 应变增量调整粗化区域，以仿射嵌入构建低维线性系统 |

**关联**　[表示与降阶](learning.md#表示降阶与滚动预测) · [弹性与有限元](solids.md)

### 流体与谱降阶

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 快照投影 | Treuille 等（2006）· [Model reduction for real-time fluids](https://doi.org/10.1145/1141911.1141962) | 将流体演化限制在预计算速度基上 |
| Laplace 特征场 | De Witt 等（2012）· [Fluid simulation using Laplacian eigenfunctions](https://doi.org/10.1145/2077341.2077351) | 无散特征基和模态间相互作用 |
| 重复模拟 | Kim、Delaney（2013）· [Subspace fluid re-simulation](https://doi.org/10.1145/2461912.2461987) | 在已有流体轨迹附近快速重算修改结果 |
| 变分模型 | Liu 等（2015）· [Model-reduced variational fluid simulation](https://doi.org/10.1145/2816795.2818130) | 构造降阶后的变分流体系统 |
| 谱加速 | Cui 等（2018）· [Scalable laplacian eigenfluids](https://doi.org/10.1145/3197517.3201352) | 利用模态相互作用的稀疏性扩展分辨率 |
| 局部基 | Mercier、Nowrouzezahrai（2020）· [Local Bases for Model-reduced Smoke Simulations](https://doi.org/10.1111/cgf.13908) | 在局部区域构造烟雾速度基 |
| 局部谱 | Cui 等（2021）· [Spiral-spectral fluid simulation](https://doi.org/10.1145/3478513.3480536) | 以螺旋谱基表示涡旋运动 |
| 黏性流 | Panuelos 等（2023）· [PolyStokes](https://doi.org/10.1145/3592146 "PolyStokes: A Polynomial Model Reduction Method for Viscous Fluid Simulation") | 在平滑区域用多项式模型近似 Stokes 流 |
| 时变子空间 | Chen 等（2025）· [Fast Subspace Fluid Simulation with a Temporally-Aware Basis](https://doi.org/10.1145/3730826) | 利用时间相关性更新流体基 |

### 自适应离散

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 层级基 | Grinspun 等（2002）· [CHARMS](https://doi.org/10.1145/566654.566578 "CHARMS: a simple framework for adaptive simulation") | 按局部需求细化基函数 |
| 粒子 | Adams 等（2007）· [Adaptively sampled particle fluids](https://doi.org/10.1145/1276377.1276437) | 依据局部流体状态改变粒子分辨率 |
| 体网格 | Wicke 等（2010）· [Dynamic local remeshing for elastoplastic simulation](https://doi.org/10.1145/1833351.1778786) | 对弹塑性变形进行局部重网格 |
| 各向异性 | Narain 等（2012）· [Adaptive anisotropic remeshing for cloth simulation](https://escholarship.org/uc/item/5s1775xd) | 按弯曲、速度和接触调整布料三角形 |
| 连续分辨率 | Winchenbach 等（2017）· [Infinite continuous adaptivity for incompressible SPH](https://doi.org/10.1145/3072959.3073713) | 调整 SPH 粒子尺寸与邻域 |
| 刚性化 | Mercier-Aubin 等（2022）· [Adaptive rigidification of elastic solids](https://doi.org/10.1145/3528223.3530124) | 把近刚性运动区域临时合并 |
| 步内重网格 | Ferguson 等（2023）· [In-Timestep Remeshing for Contacting Elastodynamics](https://zferg.us/research/in-timestep-remeshing/) | 在同一弹性时间步内调整接触区网格 |
| 渐进动力学 | Zhang 等（2024）· [Progressive Dynamics for Cloth and Shell Animation](https://research.adobe.com/publication/progressive-dynamics-for-cloth-and-shell-animation/) | 随运动需求逐步细化布料和薄壳 |
| 顶点移动 | Wen 等（2025）· [Optimal r-Adaptive In-Timestep Remeshing for Elastodynamics](https://doi.org/10.1145/3731204) | 在固定连通关系下优化步内网格顶点 |

**关联**　[网格生成](models.md#网格生成与离散几何) · [材料点法](mpm.md) · [布料与薄结构](cloth.md)

### 多层求解与域分解

| 过程 | 对象 | 主要选择 |
| --- | --- | --- |
| 限制与延拓 | $r_c=R(b-Ax)$，$x\leftarrow x+Pe_c$ | 几何插值、聚合基、近零空间拟合 |
| 粗层算子 | Galerkin 乘积 $A_c=RAP$ 或在粗层重离散 | 稀疏度、系数跳跃与边界一致性 |
| 循环 | V、W、全多重网格 | 预平滑、后平滑、递归次数与粗解法 |
| 域分解 | 局部子域、交界面与全局粗问题 | 同步方式、重叠宽度、Schur 补或 Schwarz |

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 大范围流动 | Golas 等（2012）· [Large-scale fluid simulation using velocity-vorticity domain decomposition](https://doi.org/10.1145/2366145.2366167) | 以速度和涡量组织局部子域 |
| 异构平台 | Liu 等（2016）· [A scalable schur-complement fluids solver for heterogeneous compute platforms](https://doi.org/10.1145/2980179.2982430) | 在子域内部和接口之间分配流体求解工作 |
| 并行流体 | Chu 等（2017）· [A Schur Complement Preconditioner for Scalable Parallel Fluid Simulation](https://doi.org/10.1145/3092818) | 对接口 Schur 补进行预条件 |
| 异构校正 | Guo 等（2026）· [Heterogeneous Subspace Corrections for GPU Deformable Multibody Dynamics](https://wanghmin.github.io/publication/guo-2026-hsc/) | 组合不同子空间校正 GPU 多体系统 |

**相关研究者**　[Mridul Aanjaneya](people.md#p-aanjaneya-mridul) · [Jonathan Richard Shewchuk](people.md#p-shewchuk-jonathan) · [王华民 Huamin Wang](people.md#p-wang-huamin) · [张心欣 Xinxin Zhang](people.md#p-zhang-xinxin) · [Denis Zorin](people.md#p-zorin-denis)

### 几何与代数多重网格

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 弹性体 | Zhu 等（2010）· [An efficient multigrid method for the simulation of high-resolution elastic solids](https://doi.org/10.1145/1731047.1731054) | 构造高分辨率弹性模拟的多重网格 |
| 布料约束 | Jeon 等（2013）· [Constrainable Multigrid for Cloth](https://doi.org/10.1111/cgf.12209) | 在不同网格层维护布料约束 |
| 平滑聚合 | Tamstorf 等（2015）· [Smoothed aggregation multigrid for cloth simulation](https://doi.org/10.1145/2816795.2818081) | 用聚合与延拓平滑构造布料粗空间 |
| 非线性布料 | Wang 等（2018）· [Parallel Multigrid for Nonlinear Cloth Simulation](https://doi.org/10.1111/cgf.13554) | 并行执行布料层级上的非线性校正 |
| Galerkin | Xian 等（2019）· [A scalable galerkin multigrid method for real-time simulation of deformable objects](https://doi.org/10.1145/3355089.3356486) | 构造适用于实时模拟的 Galerkin 层级 |
| 曲面 | Liu 等（2021）· [Surface multigrid via intrinsic prolongation](https://doi.org/10.1145/3450626.3459768) | 依据内蕴几何延拓曲面上的解 |
| 非结构网格 | Lu 等（2025）· [Fast Galerkin Multigrid Method for Unstructured Meshes](https://cg.cs.tsinghua.edu.cn/papers/TOG-2025-Fast-Galerkin.pdf) | 加速粗层 Galerkin 算子的构建 |

**资料**　[A Multigrid Tutorial](https://epubs.siam.org/doi/10.1137/1.9780898719505) · [域分解](https://doi.org/10.1007/b137868)

**相关研究者**　[许进超 Jinchao Xu](people.md#p-xu-jinchao)

### 计算架构

| 计算核 | 并行与访存 | 性能记录 |
| --- | --- | --- |
| 稀疏矩阵乘 | CSR、块 CSR、结构化模板或无矩阵算子 | 有效带宽、索引开销、块利用率 |
| 单元力与切线 | 单元并行后散射累加，或按节点收集 | 原子冲突、着色、局部寄存器和重计算 |
| 粒子与网格传递 | 空间排序、邻域分块、局部归约 | 活跃格点、空块比例与粒子负载分布 |
| 迭代求解 | 点积归约、稀疏三角求解、层间同步 | 同步次数、内核启动、通信和粗层瓶颈 |
| 多设备 | 子域边界交换、重分区、通信计算重叠 | 强扩展固定总规模，弱扩展固定每设备规模 |

**相关研究者**　[Anka He Chen](people.md#p-chen-anka) · [Jonathan M. Cohen](people.md#p-cohen-jonathan) · [Erwin Coumans](people.md#p-coumans-erwin) · [高明 Ming Gao](people.md#p-gao-ming) · [Takahiro Harada](people.md#p-harada-takahiro) · [何小伟 Xiaowei He](people.md#p-he-xiaowei) · [胡渊鸣 Yuanming Hu](people.md#p-hu-yuanming) · [Andreas Kolb](people.md#p-kolb-andreas) · [Lei Lan](people.md#p-lan-lei) · [刘晓培 Xiaopei Liu](people.md#p-liu-xiaopei) · [Ken Museth](people.md#p-museth-ken) · [唐敏 Min Tang](people.md#p-tang-min)

### 无矩阵算子与部分装配

| 实现 | 保存的量 | 一次算子作用 |
| --- | --- | --- |
| 完整装配 | 全局稀疏矩阵、行列索引 | 稀疏矩阵向量乘，直接访问非零系数 |
| 单元装配 | 单元矩阵、局部到全局编号 | 收集节点数据，逐单元稠密乘法，散射累加 |
| 部分装配 | 积分点几何、材料与权重，参考元形函数 | 单元插值、积分点评价、转置插值与累加 |
| 无矩阵 Newton–Krylov | 残差程序、当前状态和材料常量 | 以方向导数、自动微分或残差差商近似雅可比向量积 |
| 张量积求和分解 | 各坐标方向的一维基和导数表 | 逐轴收缩，避免构造高阶单元的完整稠密算子 |
| 混合预条件 | 高阶无矩阵作用与低阶装配矩阵 | 在低阶子问题上求解或施加多层近似逆 |

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 单元算子 | Kronbichler、Kormann（2012）· [A Generic Interface for Parallel Cell-Based Finite Element Operator Application](https://doi.org/10.1016/j.compfluid.2012.04.012) | 并行处理单元批次，利用向量化与张量积结构 |
| 高阶有限元 | Brown 等（2021）· [LibCEED: Fast Algebra for High-Order Element-Based Discretizations](https://doi.org/10.21105/joss.02945) | 将自由度限制、基变换和积分点函数组合为后端无关算子 |
| GPU 高阶离散 | Abdelfattah 等（2021）· [GPU Algorithms for Efficient Exascale Discretizations](https://doi.org/10.1016/j.parco.2021.102841) | 比较张量积计算、部分装配和加速器内存访问 |

**关联**　[体积离散](models.md#体积离散与锁定) · [微分与伴随](inverse.md#导数对象) · [学习型迭代器](learning.md#学习型迭代器)

### 多核、向量化与 GPU

| 技术 | 组织方式 | 瓶颈与对照 |
| --- | --- | --- |
| CPU 多核 | 按单元或空间块分派任务，线程私有缓冲区归约，分区内优先访问本地内存 | 线程负载差异、缓存失效、伪共享和 NUMA 跨节点流量 |
| SIMD | 将相同类型单元或粒子的同一分量排成一组，按向量宽度处理 | 结构数组与数组结构布局、对齐、非连续访存、尾批利用率 |
| 冲突图着色 | 共享写入自由度的约束或单元相连，同色并行、异色顺序处理 | 颜色数、各色工作量和接触变化后的重着色成本 |
| CUDA 线程映射 | 按粒子、单元或节点组织线程，线程束协作归约，块内缓存邻域数据 | 合并访存、分支分歧、寄存器压力、共享内存与占用率 |
| 粒子散射 | 粒子按网格块排序，分块共享累积后写回全局网格 | 原子竞争、块边界重复计算与浮点归约次序 |
| 矩阵求解 | 融合向量更新、点积与残差计算，重叠边界交换和内部计算 | 同步延迟、全局规约次数、传输和计算时间 |
| 混合精度 | 低精度求近似修正，高精度重算残差并迭代改进 | 条件数、可达精度、停滞和高精度回退 |

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 约束图 | Fratarcangeli、Pellacini（2015）· [Scalable Partitioning for Parallel Position Based Dynamics](https://doi.org/10.1111/cgf.12570) | 分区并行处理位置约束 |
| 关联数据 | Bernstein 等（2016）· [Ebb](https://doi.org/10.1145/2892632 "Ebb: A DSL for Physical Simulation on CPUs and GPUs") | 为 CPU 与 GPU 上的物理关系和场操作提供统一表示 |
| 图与张量 | Kjolstad 等（2016）· [Simit](https://doi.org/10.1145/2866569 "Simit: A Language for Physical Simulation") | 将拓扑邻接和局部张量运算编译成物理仿真程序 |
| 单纯形有限元 | Mueller‐Roemer、Stork（2018）· [GPU-based Polynomial Finite Element Matrix Assembly for Simplex Meshes](https://doi.org/10.1111/cgf.13581) | 在 GPU 上组织多项式有限元矩阵装配 |
| 并行迭代 | Cetinaslan（2019）· [Position-Based Simulation of Elastic Models on the GPU with Energy Aware Gauss-Seidel Algorithm](https://doi.org/10.1111/cgf.13759) | 在 GPU 上按能量处理弹性模型的 Gauss–Seidel 更新 |
| 高密度布料 | Wang（2021）· [GPU-based simulation of cloth wrinkles at submillimeter levels](https://doi.org/10.1145/3450626.3459787) | 利用 GPU 处理亚毫米尺度的衣物褶皱 |
| GPU 布料接触 | Lan 等（2024）· [Efficient GPU Cloth Simulation with Non-distance Barriers and Subspace Reuse](https://doi.org/10.1145/3687760) | 结合非距离障碍和子空间复用减少接触求解成本 |

### 稀疏存储与装配

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| GPU 迭代 | Bolz 等（2003）· [Sparse matrix solvers on the GPU: conjugate gradients and multigrid](https://doi.org/10.1145/882262.882364) | 在图形硬件上实现共轭梯度和多重网格 |
| GPU 稀疏系统 | Weber 等（2012）· [Efficient GPU Data Structures and Methods to Solve Sparse Linear Systems in Dynamics Applications](https://doi.org/10.1111/j.1467-8659.2012.03227.x) | 按稀疏结构安排数据与求解核 |
| 稀疏体素 | Museth（2013）· [VDB](https://ken.museth.org/Publications_files/Museth_TOG13.pdf "VDB: High-resolution sparse volumes with dynamic topology") | 树形索引和动态拓扑 |
| 分页网格 | Setaluri 等（2014）· [SPGrid](https://graphics.cs.wisc.edu/Papers/2014/SABS14/ "SPGrid: a sparse paged grid structure applied to adaptive smoke simulation") | 用虚拟地址组织稀疏规则网格 |
| 接触装配 | Tang 等（2016）· [CAMA](https://wanghmin.github.io/publication/tang-2016-cam/ "CAMA: Contact-Aware Matrix Assembly with Unified Collision Handling for GPU-based Cloth Simulation") | 动态接触的矩阵装配与 GPU 碰撞处理 |
| 稀疏计算语言 | Hu 等（2019）· [Taichi](https://doi.org/10.1145/3355089.3356506 "Taichi: a language for high-performance computation on spatially sparse data structures") | 将空间数据结构与仿真核分离 |
| 粒子邻域 | Winchenbach、Kolb（2020）· [Multi‐Level Memory Structures for Simulating and Rendering Smoothed Particle Hydrodynamics](https://doi.org/10.1111/cgf.14090) | 按尺度组织 SPH 邻域与内存 |
| 量化 | Hu 等（2021）· [QuanTaichi](https://doi.org/10.1145/3450626.3459671 "QuanTaichi: a compiler for quantized simulations") | 以定制数据类型压缩模拟状态 |
| 网格编译 | Yu 等（2022）· [MeshTaichi](https://doi.org/10.1145/3550454.3555430 "MeshTaichi: A Compiler for Efficient Mesh-Based Operations") | 按网格分区安排邻接访问与并行核 |
| 符号计算 | Fernández-Fernández 等（2025）· [SymX](https://vci.rwth-aachen.de/publication/0596/ "SymX: Energy-based Simulation from Symbolic Expressions") | 从能量表达式生成梯度与 Hessian 计算 |
| 动态体素 | Sifakis 等（2026）· [Dynamic GPU Voxel Grids and Voxel-sequential Processing in NanoVDB](https://research.nvidia.com/labs/prl/publication/sifakis2026dynamic/) | 在 GPU 上更新 NanoVDB 并逐体素访问 |
| 机器学习算子 | Lee、Sifakis（2026）· [Machine Learning Operator Lexicon for Partial Differential Equation Solvers on Irregular and Sparse Domains](https://research.nvidia.com/labs/prl/publication/lee2026lexicon/) | 用机器学习计算原语表达不规则域和稀疏域的 PDE 求解 |
| 接触能量编译 | Tang 等（2026）· [YASPS: A Symbolic Framework for Extensible, High-Performance IPC Simulation](https://doi.org/10.1145/3811327) | 由符号能量定义生成接触项的导数与计算代码 |

### 并行与负载均衡

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 流式计算 | Tang 等（2013）· [A GPU-based Streaming Algorithm for High-Resolution Cloth Simulation](https://doi.org/10.1111/cgf.12208) | 将高分辨率布料模拟分解为 GPU 数据流 |
| 时间并行 | Liang、Lin（2018）· [Time-Domain Parallelization for Accelerating Cloth Simulation](https://doi.org/10.1111/cgf.13509) | 并行处理不同时间区间的布料更新 |
| 材料点 | Gao 等（2018）· [GPU Optimization of Material Point Methods](https://mingg13.github.io/papers/2018_GPU_MPM.pdf) | 在粒子与网格传递中优化分块和写冲突 |
| 分布式欧拉网格 | Mashayekhi 等（2018）· [Automatically Distributing Eulerian and Hybrid Fluid Simulations in the Cloud](https://doi.org/10.1145/3173551) | 自动划分流体任务，组织跨区数据交换 |
| 稀疏流体 | Shah 等（2018）· [Distributing and Load Balancing Sparse Fluid Simulations](https://doi.org/10.1111/cgf.13510) | 对活跃计算域动态分配工作量 |
| 多 GPU 材料点 | Wang 等（2020）· [A massively parallel and scalable multi-GPU material point method](https://doi.org/10.1145/3386569.3392442) | 跨设备分配粒子和稀疏背景网格 |
| 多 GPU 布料 | Li 等（2020）· [P-Cloth](https://doi.org/10.1145/3414685.3417763 "P-cloth: interactive complex cloth simulation on multi-GPU systems using dynamic matrix assembly and pipelined implicit integrators") | 动态划分布料与碰撞任务 |
| 动态稀疏域 | Wretborn 等（2026）· [A practical partitioner for distributed simulations on sparse dynamic domains using optimal transport](https://doi.org/10.1145/3787521) | 以最优传输构造分布式模拟的空间分区 |
| 分布式仿射体 | Liu 等（2026）· [Distributed Affine Body Dynamics with Adaptive Consensus](https://doi.org/10.1145/3799902.3811106) | 分区模拟仿射体，以自适应一致性约束协调分区间状态 |

**相关研究者**　[Martin Berzins](people.md#p-berzins-martin)

**关联**　[混合求解](learning.md#混合求解) · [稀疏流体](fluids.md#自适应与并行计算) · [线性代数与并行工具](software.md#线性代数与并行工具)

## 资料与实验

### 教材与综述

| 方向 | 资料 |
| --- | --- |
| 直接法 | Davis 等 · [A Survey of Direct Methods for Sparse Linear Systems](https://doi.org/10.1017/S0962492916000076) |
| 迭代与预条件 | Saad · [Iterative Methods for Sparse Linear Systems](https://epubs.siam.org/doi/book/10.1137/1.9780898718003) · Benzi · [Preconditioning Techniques for Large Linear Systems: A Survey](https://doi.org/10.1006/jcph.2002.7176) |
| 鞍点与接触 | Benzi 等 · [Numerical Solution of Saddle Point Problems](https://doi.org/10.1017/S0962492904000212) · Erleben · [Numerical Methods for Linear Complementarity Problems in Physics-Based Animation](https://doi.org/10.1007/978-3-031-79564-0) |
| 多重网格 | [A Multigrid Tutorial](https://epubs.siam.org/doi/10.1137/1.9780898719505) · Xu、Zikatanov · [Algebraic Multigrid Methods](https://doi.org/10.1017/S0962492917000083) |
| 优化 | Nocedal、Wright · [Numerical Optimization](https://doi.org/10.1007/978-0-387-40065-5) · [Convex Optimization](https://web.stanford.edu/~boyd/cvxbook/) |
| 降阶 | Benner 等 · [A Survey of Projection-Based Model Reduction Methods for Parametric Dynamical Systems](https://doi.org/10.1137/130932715) · [Barbič 讲义](https://viterbi-web.usc.edu/~jbarbic/femdefo/barbic-courseNotes-modelReduction.pdf) |

### 课程与讲义

| 方向 | 资料 |
| --- | --- |
| 线性系统 | [An Introduction to the Conjugate Gradient Method Without the Agonizing Pain](https://www.cs.cmu.edu/~quake-papers/painless-conjugate-gradient.pdf) · [线性系统讲义](https://phys-sim-book.github.io/special-topics/linear-system/linear_sys.html) |
| 图形学求解器 | [Parallel Iterative Solvers](https://sa2018.siggraph.org/jp/attendees/courses/session/142/details.htm) · [接触与摩擦课程](https://siggraphcontact.github.io/) · [弹性模拟降阶](https://www.bilibili.com/video/BV1m44y1k7L4?p=10) |
| 并行计算 | [GAMES401](https://games-cn.org/games401/) · [GPU 上的实时布料](https://www.bilibili.com/video/BV1Kf4y157WW?p=10) |

### 实现与工具

| 方向 | 实现 |
| --- | --- |
| 稀疏线性代数 | [Eigen](https://libeigen.gitlab.io/) · [SuiteSparse](https://github.com/DrTimothyAldenDavis/SuiteSparse) · [PARDISO](https://www.pardiso-project.org/) · [SuperLU](https://portal.nersc.gov/project/sparse/superlu/) |
| 迭代与多层方法 | [PETSc](https://petsc.org/) · [hypre](https://hypre.readthedocs.io/) · [AMGCL](https://github.com/ddemidov/amgcl) · [AmgX](https://github.com/NVIDIA/AMGX) · [Bridson PCG 求解器](https://www.cs.ubc.ca/~rbridson/fluidsimulation/pcgsolver.tar.gz) |
| 优化与接触 | [Ipopt](https://github.com/coin-or/Ipopt) · [Ceres](https://ceres-solver.org/) · [num4lcp](https://github.com/erleben/num4lcp) · [SymX](https://github.com/InteractiveComputerGraphics/SymX) |
| 降阶与物理离散 | [Vega FEM](https://viterbi-web.usc.edu/~jbarbic/vega/) · [libROM](https://github.com/LLNL/libROM) · [MFEM](https://mfem.org/) |
| 并行与稀疏体素 | [Taichi](https://www.taichi-lang.org/) · [Warp](https://nvidia.github.io/warp/) · [Kokkos](https://github.com/kokkos/kokkos) · [OpenVDB](https://www.openvdb.org/) |
| 算子与并行后端 | [libCEED](https://github.com/CEED/libCEED) · [deal.II](https://www.dealii.org/) · [OpenMP](https://www.openmp.org/) · [CUDA C++](https://docs.nvidia.com/cuda/cuda-programming-guide/) · [cuSPARSE](https://docs.nvidia.com/cuda/cusparse/) |

### 数据与基准

| 基准 | 场景 | 指标 |
| --- | --- | --- |
| [SuiteSparse Matrix Collection](https://sparse.tamu.edu/) | 不同维数、对称性与稀疏模式 | 残差、填充、迭代数、峰值内存 |
| [HPCG](https://www.hpcg-benchmark.org/) | 稀疏乘法、预条件共轭梯度与全局归约 | 并行效率、带宽与同步成本 |
| [IPC](https://github.com/ipc-sim/IPC) · [弹性体示例](https://github.com/phys-sim-book/solid-sim-tutorial) | 大变形、接触切换与刚度跨度 | 外迭代、线搜索、接触耗时和可行性 |
| [流体数据](fluids.md#数据与基准) · [材料点](https://github.com/yuanming-hu/taichi_mpm) | 动态活跃域、粒子传递和压力求解 | 固定误差下单位模拟时间成本、分区和通信占比 |
| [模型降阶示例](https://viterbi-web.usc.edu/~jbarbic/vega/) | 训练外载荷、碰撞与局部形变 | 投影误差、轨迹误差、离线成本和在线加速比 |

[问题索引](#问题索引) · [方法索引](#方法索引) · [课程与讲座](courses.md) · [教材与综述](literature.md) · [软件与工具](software.md) · [研究者与团队](people.md) · [首页](../README.md)
