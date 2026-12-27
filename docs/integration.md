# 时间积分与约束动力学

[English](en/integration.md) · [首页](../README.md) · [研究地图](../README.md#研究地图) · [问题索引](#问题索引) · [方法索引](#方法索引) · [教材与综述](#教材与综述) · [课程与讲义](#课程与讲义) · [实现与工具](#实现与工具) · [数据与基准](#数据与基准) · [研究者与团队](people.md)

## 问题索引

| 现象或任务 | 积分与稳定性 | 约束与求解 |
| --- | --- | --- |
| 振子、双摆、陀螺 | [方法对比](#方法对比) · [几何与变分积分](#几何与变分积分) | [约束形式](#约束形式) · [漂移与一致初始化](#漂移与一致初始化) |
| 刚体堆叠、关节、反弹 | [碰撞与时步推进](#碰撞与时步推进) · [多速率与异步更新](#多速率与异步更新) | [摩擦与接触](#摩擦与接触) · [PBD 与 XPBD](#pbd-与-xpbd) |
| 橡胶、肌肉、软体 | [刚性与数值耗散](#刚性与数值耗散) · [从时间步到优化](#从时间步到优化) | [增量势与几何可行性](#增量势与几何可行性) · [分块与原始对偶更新](#分块与原始对偶更新) |
| 布料、毛发与薄壳 | [时间步与迭代误差](#时间步与迭代误差) · [离散材料约束](#离散材料约束) | [投影动力学及其推广](#投影动力学及其推广) · [局部与全局更新](#局部与全局更新) |
| 烟、液体与颗粒 | [算子分裂](#算子分裂) · [压力与密度约束](#压力与密度约束) | [多速率与异步更新](#多速率与异步更新) · [耦合推进](#耦合推进) |

## 方法索引

| 计算任务 | 专题 |
| --- | --- |
| [时间积分与稳定性](#时间积分与稳定性) | [方法对比](#方法对比) · [单步法、多步法与稳定域](#单步法多步法与稳定域) · [刚性与数值耗散](#刚性与数值耗散) · [几何与变分积分](#几何与变分积分) · [从时间步到优化](#从时间步到优化) · [时间步与迭代误差](#时间步与迭代误差) · [基础与延伸](#基础与延伸) |
| [分裂、投影与多尺度时间步](#分裂投影与多尺度时间步) | [算子分裂](#算子分裂) · [压力与密度约束](#压力与密度约束) · [多速率与异步更新](#多速率与异步更新) · [耦合推进](#耦合推进) |
| [约束、投影与优化框架](#约束投影与优化框架) | [约束形式](#约束形式) · [漂移与一致初始化](#漂移与一致初始化) · [PBD 与 XPBD](#pbd-与-xpbd) · [离散材料约束](#离散材料约束) · [投影动力学及其推广](#投影动力学及其推广) · [局部与全局更新](#局部与全局更新) · [分块与原始对偶更新](#分块与原始对偶更新) |
| [非光滑事件与接触](#非光滑事件与接触) | [碰撞与时步推进](#碰撞与时步推进) · [摩擦与接触](#摩擦与接触) · [增量势与几何可行性](#增量势与几何可行性) |
| [资料与实验](#资料与实验) | [教材与综述](#教材与综述) · [课程与讲义](#课程与讲义) · [实现与工具](#实现与工具) · [数据与基准](#数据与基准) |

## 时间积分与稳定性

**相关研究者**　[David Baraff](people.md#p-baraff-david) · [Zherong Pan](people.md#p-pan-zherong) · [Jos Stam](people.md#p-stam-jos) · [Andrew Witkin](people.md#p-witkin-andrew) · [Stefan Bilbao](people.md#p-bilbao-stefan)

### 方法对比

| 方法 | 一步更新或离散条件 | 精度与稳定性 |
| --- | --- | --- |
| 前向欧拉 | $x_{n+1}=x_n+h v_n$，$v_{n+1}=v_n+h a_n$ | 一阶，无阻尼谐振子任意正步长下放大振幅 |
| 辛欧拉 | 先按旧位置更新速度，再用新速度更新位置 | 可分离哈密顿系统上一阶辛格式，振子稳定区间 $0<h\omega<2$ |
| 中心差分、Verlet | $x_{n+1}=2x_n-x_{n-1}+h^2a_n$ | 位置力、等步长下二阶，最高频率限制步长 |
| 显式 Runge–Kutta | 多级试算并加权组合导数 | 经典 RK4 四阶，嵌入对可估计局部误差 |
| 后向欧拉 | $v_{n+1}=v_n+h a_{n+1}$，$x_{n+1}=x_n+h v_{n+1}$ | 一阶、L 稳定，高频阻尼 |
| 隐式中点 | 在新旧状态的算术平均处取导数 | 二阶、对称、辛，保持二次不变量 |
| 梯形法 | 新旧时刻导数取平均 | 二阶、A 稳定，刚性高频分量衰减弱 |
| BDF2 | $3y_{n+1}-4y_n+y_{n-1}=2h f_{n+1}$ | 等步长二阶、A 稳定，需启动步 |
| Newmark 家族 | 以 $\beta,\gamma$ 加权新旧加速度 | 平均加速度取 $\beta=1/4,\gamma=1/2$，线性系统无条件稳定 |

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 结构动力学 | Newmark（1959）· [A Method of Computation for Structural Dynamics](https://doi.org/10.1061/JMCEA3.0000098) | 统一位移、速度、加速度更新 |
| 分子动力学 | Verlet（1967）· [Computer “Experiments” on Classical Fluids I](https://doi.org/10.1103/PhysRev.159.98) | 由相邻时刻位置和当前力推进 |
| 步长控制 | Dormand、Prince（1980）· [A Family of Embedded Runge-Kutta Formulae](https://doi.org/10.1016/0771-050X(80)90013-3) | 共享阶段的嵌入式 Runge–Kutta 公式 |
| 固体动画 | Löschner 等（2020）· [Higher-Order Time Integration for Deformable Solids](https://doi.org/10.1111/cgf.14110) | 比较高阶格式的精度、阻尼与求解成本 |
| 材料点 | Su 等（2021）· [A Unified Second-Order Accurate in Time MPM Formulation](https://doi.org/10.1145/3450626.3459820 "A unified second-order accurate in time MPM formulation for simulating viscoelastic liquids with phase change") | 将二阶时间离散用于黏弹性液体与相变 |

### 单步法、多步法与稳定域

| 方法或条件 | 系数与测试方程 | 计算含义 |
| --- | --- | --- |
| Butcher 表 | 阶段系数 $A=(a_{ij})$、权重 $b$、节点 $c$，通常 $c=A\mathbf 1$ | 严格下三角为显式，对角隐式逐阶段求解，全隐式耦合所有阶段 |
| Runge–Kutta 阶段 | $k_i=f(t_n+c_i h,y_n+h\sum_j a_{ij}k_j)$ | 步末状态 $y_{n+1}=y_n+h\sum_i b_i k_i$ |
| 稳定函数 | 对 $y'=\lambda y$，$z=h\lambda$，$R(z)=1+zb^\mathsf{T}(I-zA)^{-1}\mathbf 1$ | 绝对稳定域满足 $\lvert R(z)\rvert\le1$ |
| 显式 RK4 | $R(z)=1+z+z^2/2+z^3/6+z^4/24$ | 负实轴和虚轴上的稳定区间均有限 |
| A 稳定与 L 稳定 | A 稳定的稳定域包含左半平面，L 稳定另要求无穷远处 $R(z)\to0$ | 梯形法与后向欧拉均 A 稳定，后向欧拉亦 L 稳定 |
| Adams–Bashforth | 等步长二阶预测 $y_{n+1}=y_n+h(3f_n-f_{n-1})/2$ | 显式、复用历史导数，需要启动步 |
| Adams–Moulton | 三阶校正 $y_{n+1}=y_n+h(5f_{n+1}+8f_n-f_{n-1})/12$ | 步末导数依赖未知状态，有限次校正改变稳定性 |
| BDF 与变步长 | 对历史解插值，在最新时间层匹配导数 | 变步长时重算系数，碰撞重置或模型切换后重建历史 |
| 零稳定性 | 第一特征多项式的根在闭单位圆内，单位圆上的根均为单根 | 固定步长线性多步法的收敛性还需相容性 |

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 多步稳定性 | Dahlquist（1963）· [A Special Stability Problem for Linear Multistep Methods](https://doi.org/10.1007/BF01963532) | A 稳定线性多步法的阶数上界与误差常数 |
| 高阶 RK | Butcher（1964）· [On Runge-Kutta Processes of High Order](https://doi.org/10.1017/S1446788700023387) | 分析阶段数、系数和高阶条件 |
| 自适应积分器 | Hindmarsh 等（2005）· [SUNDIALS](https://doi.org/10.1145/1089014.1089020) | CVODE 的 Adams 与 BDF 变阶积分，IDA 的微分代数系统求解 |

### 刚性与数值耗散

| 限制因素 | 尺度或判据 | 处理 |
| --- | --- | --- |
| 显式波传播 | 步长随最小单元尺寸与波速之比缩小 | 局部细分、隐式弹性或刚性约束 |
| 显式对流与扩散 | 典型尺度 $\Delta x/u_{\max}$、$\Delta x^2/\nu$ | 半拉格朗日输运、隐式黏性 |
| 高刚度接触罚项 | 法向特征频率随 $\sqrt{k/m_{\mathrm{eff}}}$ 增大 | 接触子步、柔度、乘子或隐式接触 |
| 欠收敛非线性迭代 | 离散方程残差与局部截断误差并存 | 分别改变步长和残差容差 |

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 广义 α 法 | Chung、Hulbert（1993）· [A Time Integration Algorithm for Structural Dynamics with Improved Numerical Dissipation](https://doi.org/10.1115/1.2900803) | 通过高频谱半径调节算法耗散 |
| 隐式布料 | Baraff、Witkin（1998）· [Large Steps in Cloth Simulation](https://www.cs.cmu.edu/~baraff/papers/sig98.pdf) | 对步末力线性化，在受约束子空间求解速度增量 |
| 指数积分 | Michels 等（2014）· [Exponential integrators for stiff elastodynamic problems](https://doi.org/10.1145/2508462) | 应用矩阵指数传播线性刚性分量 |
| 刚性精度 | Michels 等（2017）· [A stiffly accurate integrator for elastodynamic problems](https://doi.org/10.1145/3072959.3073706) | 处理弹性动力学中跨度较大的时间尺度 |
| 混合指数法 | Chen 等（2020）· [SIERE](https://doi.org/10.1145/3410527 "SIERE: A Hybrid Semi-Implicit Exponential Integrator for Efficiently Simulating Stiff Deformable Objects") | 分离子空间内外的指数与半隐式更新 |
| 显式 MPM | Sun 等（2020）· [Effective time step restrictions for explicit MPM simulation](https://doi.org/10.1111/cgf.14101) | 分析网格、材料波速与粒子运动引起的时间步限制 |
| 弹性接触 | You 等（2026）· [Energy-Controllable Time Integration for Elastodynamic Contact](https://doi.org/10.1145/3840297) | 将目标能量变化纳入时间积分 |

**关联**　[空间离散与材料](models.md#运动与材料) · [布料与薄壳](cloth.md) · [声音与振动](sound.md)

### 几何与变分积分

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 能量与动量 | Simo 等（1992）· [Exact Energy-Momentum Conserving Algorithms and Symplectic Schemes for Nonlinear Dynamics](https://doi.org/10.1016/0045-7825(92)90115-Z) | 构造保持能量、动量的离散更新，比较辛格式 |
| 离散作用量 | Marsden、West（2001）· [Discrete Mechanics and Variational Integrators](https://doi.org/10.1017/S096249290100006X) | 由离散变分原理导出离散 Euler–Lagrange 方程与动量映射 |
| 异步变分法 | Lew 等（2003）· [Asynchronous Variational Integrators](https://doi.org/10.1007/s00205-002-0212-y) | 按单元独立时间序列累积局部冲量 |
| 几何积分 | Kharevych 等（2006）· [Geometric, Variational Integrators for Computer Animation](https://doi.org/10.2312/SCA/SCA06/043-051) | 以离散拉格朗日量组织动画中的保结构时间步 |
| 李群积分 | Kobilarov 等（2009）· [Lie group integrators for animation and control of vehicles](https://doi.org/10.1145/1516522.1516527) | 直接在车辆的位姿群上离散运动 |
| 离散流体 | Mullen 等（2009）· [Energy-Preserving Integrators for Fluid Animation](https://geometry.caltech.edu/pubs/MCPTD09.pdf) | 用离散场与能量一致的时间更新减少动能漂移 |
| 受约束 PD | Kee 等（2021）· [Constrained Projective Dynamics](https://doi.org/10.1145/3450626.3459878 "Constrained projective dynamics: real-time simulation of deformable objects with energy-momentum conservation") | 加入能量与动量守恒条件 |

### 从时间步到优化

| 对象 | 常质量矩阵 $M$、位置势能 $E$、无其他力的后向欧拉 |
| --- | --- |
| 惯性预测 | $\hat x=x_n+h v_n$ |
| 增量势 | $\Phi(x)=(x-\hat x)^\mathsf{T}M(x-\hat x)/(2h^2)+E(x)$ |
| 离散残差 | $\nabla\Phi=M(x-\hat x)/h^2+\nabla E(x)$，驻值点满足离散方程 |
| 切线矩阵 | $\nabla^2\Phi=M/h^2+\nabla^2 E(x)$，非凸能量下可能不定 |
| 速度恢复 | $v_{n+1}=(x_{n+1}-x_n)/h$ |
| 适用条件 | 非保守力、速度相关力和时变约束另行离散，变分积分的驻值对象为离散路径作用量 |

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 质点弹簧 | Liu 等（2013）· [Fast simulation of mass-spring systems](https://www.tiantianliu.cn/papers/liu13fast/liu13fast.html) | 将弹簧方向与全局位置分离，交替最小化 |
| 分解积分 | Li 等（2019）· [Decomposed optimization time integrator for large-step elastodynamics](https://doi.org/10.1145/3306346.3322951) | 把大步长弹性优化分解成局部子问题 |
| 多层积分 | Wang 等（2020）· [Hierarchical Optimization Time Integration for CFL-Rate MPM Stepping](https://doi.org/10.1145/3386760) | 在 MPM 时间步内分层求解非线性增量势 |
| 非弹性 | Li 等（2022）· [Energetically consistent inelasticity for optimization time integration](https://doi.org/10.1145/3528223.3530072) | 使历史变量和塑性耗散参与时间步优化 |
| 接触子空间 | Trusty 等（2024）· [Trading Spaces: Adaptive Subspace Time Integration for Contacting Elastodynamics](https://doi.org/10.1145/3687946) | 依据接触变化改变积分所用的形变空间 |

**关联**　[数值求解与优化](solvers.md#数值求解与优化) · [隐式微分](inverse.md#残差轨迹与事件)

### 时间步与迭代误差

| 对照 | 固定项 | 检验量 |
| --- | --- | --- |
| 步长减半 | 模型、空间离散和充分收敛的迭代 | 终点误差、相位、振幅、能量、碰撞时刻 |
| 增加迭代 | 步长、预测状态与接触集 | 原始和对偶残差、最大约束误差、最终位移 |
| 一次大步与多个小步 | 模拟时长与总求解预算 | 载荷和几何更新频次、接触候选刷新规则、抖动与耗散 |
| 不同阻尼模型 | 质量与刚度、初始条件 | 材料阻尼、Rayleigh 阻尼和时间离散分别造成的模态衰减 |

**实验**　[Small Steps in Physics Simulation（2019）](https://mmacklin.com/smallsteps.pdf) · [稳定约束动力学](https://www.lirmm.fr/~gilles/papers/tournier_TOG15.pdf) · [显式与隐式示例](https://matthias-research.github.io/pages/tenMinutePhysics/index.html) · [误差分解](models.md#误差分解)

### 基础与延伸

| 问题 | 资料 |
| --- | --- |
| 初值问题 | [Physically Based Modeling](https://www.cs.cmu.edu/~baraff/sigcourse/index.html) · [空间与时间离散](https://phys-sim-book.github.io/simulation-with-optimization/discrete-space-and-time/summary.html) · [稳定性与误差](models.md#精度稳定性与计算性能) |
| 作用量与增量势 | [SIGGRAPH 离散微分几何课程](https://geometry.caltech.edu/pubs/GSD06.pdf) · [优化式时间积分](https://phys-sim-book.github.io/simulation-with-optimization/optimization-framework/opt_time_integration.html) · [投影牛顿法](https://phys-sim-book.github.io/simulation-with-optimization/projected-newton/summary.html) |
| 约束与冲量 | [约束讲义](https://www.cs.cmu.edu/~baraff/pbm/constraints.pdf) · [接触与摩擦课程](https://siggraphcontact.github.io/) · [碰撞检测与接触响应](contact.md#碰撞检测与接触响应) |

## 分裂、投影与多尺度时间步

### 算子分裂

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 对称分裂 | Strang（1968）· [On the Construction and Comparison of Difference Schemes](https://doi.org/10.1137/0705041) | 以半步、整步、半步复合不同演化算子 |
| IMEX | Ascher 等（1995）· [Implicit-Explicit Methods for Time-Dependent Partial Differential Equations](https://doi.org/10.1137/0732037) | 分开处理刚性与非刚性项，共享时间层 |
| 烟雾 | Stam（1999）· [Stable Fluids](https://graphics.stanford.edu/courses/cs448-01-spring/papers/stam.pdf) | 回溯输运、隐式扩散与无散投影 |
| 输运校正 | Selle 等（2008）· [An Unconditionally Stable MacCormack Method](https://doi.org/10.1007/s10915-007-9166-4) | 以反向输运估计一阶输运误差 |
| 共旋有限元 | Kugelstadt 等（2018）· [Fast Corotated FEM using Operator Splitting](https://doi.org/10.1111/cgf.13520) | 拆分旋转与弹性更新 |
| 对流与反射 | Zehnder 等（2018）· [An advection-reflection solver for detail-preserving fluid simulation](https://doi.org/10.1145/3197517.3201324) | 组合对流和压力反射以减少动能损失 |
| 流映射 | Sun 等（2025）· [Leapfrog Flow Maps for Real-Time Fluid Simulation](https://yuchen-sun-cg.github.io/projects/lfm/) | 交错更新流映射与粒子状态 |

### 压力与密度约束

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 无散投影 | Chorin（1968）· [Numerical solution of the Navier-Stokes equations](https://doi.org/10.1090/s0025-5718-1968-0242392-2) | 解压力方程，去除速度中违反不可压缩约束的分量 |
| PCISPH | Solenthaler、Pajarola（2009）· [Predictive-corrective incompressible SPH](https://doi.org/10.1145/1531326.1531346) | 预测密度后多次校正压力 |
| PBF | Macklin、Müller（2013）· [Position based fluids](https://blog.mmacklin.com/position-based-fluids/) | 直接修正粒子位置以满足密度约束 |
| IISPH | Ihmsen 等（2014）· [Implicit Incompressible SPH](https://cg.informatik.uni-freiburg.de/publications/2013_TVCG_IISPH.pdf) | 根据压力对预测密度的响应构造隐式系统 |
| DFSPH | Bender、Koschier（2015）· [Divergence-Free SPH（DFSPH）](https://animation.rwth-aachen.de/publication/054/) | 分别控制体积密度偏差和速度散度 |
| Stokes | Larionov 等（2017）· [Variational stokes](https://doi.org/10.1145/3072959.3073628) | 联合求解压力、黏性与边界条件 |
| 速度投影 | Kee 等（2026）· [Implicit Velocity Projection Method for Incompressible SPH Fluids](https://sa2026.conference-schedule.org/presentation/?id=papers_1432&sess=sess127) | 用隐式速度校正满足 SPH 不可压缩性 |

**关联**　[压力投影与边界](fluids.md#压力投影与边界) · [光滑粒子流体动力学](sph.md)

### 多速率与异步更新

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 异步接触 | Harmon 等（2009）· [Asynchronous contact mechanics](https://www.cs.columbia.edu/cg/ACM/) | 按局部时钟更新弹性和不同层级的接触势 |
| 隐式异步更新 | Schroeder 等（2011）· [Asynchronous Evolution for Fully-Implicit and Semi-Implicit Time Integration](https://doi.org/10.1111/j.1467-8659.2011.02046.x) | 在局部时间层上使用全隐式或半隐式推进 |
| 并行异步接触 | Ainsley 等（2012）· [Speculative parallel asynchronous contact mechanics](https://doi.org/10.1145/2366145.2366170) | 并行试算可独立处理的局部事件 |
| 区域时间步 | Fang 等（2018）· [A Temporally Adaptive Material Point Method with Regional Time Stepping](https://doi.org/10.1111/cgf.13524) | 为不同区域的材料点分配不同更新频率 |
| 子步与迭代 | Macklin 等（2019）· [Small Steps in Physics Simulation](https://mmacklin.com/smallsteps.pdf) | 比较等约束遍历预算下的子步数和迭代次数 |
| 欧拉液体 | Koike 等（2020）· [Asynchronous Eulerian Liquid Simulation](https://doi.org/10.1111/cgf.13907) | 分区推进并同步局部速度与自由表面 |

**相关研究者**　[Eitan Grinspun](people.md#p-grinspun-eitan)

### 耦合推进

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 流固 | Batty 等（2007）· [A fast variational framework for accurate solid-fluid coupling](https://www.cs.ubc.ca/labs/imager/tr/2007/Batty_VariationalFluids/) | 从统一变分目标求解压力和固体运动 |
| 双向交换 | Robinson-Mosher 等（2008）· [Two-way coupling of fluids to rigid and deformable solids and shells](https://physbam.stanford.edu/papers/stanford2008-01.pdf) | 同时更新流体与刚体、变形体的速度 |
| 统一压力 | Takahashi、Batty（2020）· [Monolith](https://doi.org/10.1145/3414685.3417798 "Monolith: a monolithic pressure-viscosity-contact solver for strong two-way rigid-rigid rigid-fluid coupling") | 联合处理流体压力、黏性与固体响应 |
| 摩擦 | Takahashi、Batty（2021）· [FrictionalMonolith](https://doi.org/10.1145/3478513.3480539 "FrictionalMonolith: a monolithic optimization-based approach for granular flow with contact-aware rigid-body coupling") | 在流固耦合优化中加入接触摩擦 |
| 弹性 | Takahashi、Batty（2022）· [ElastoMonolith](https://doi.org/10.1145/3550454.3555474 "ElastoMonolith: A Monolithic Optimization-Based Liquid Solver for Contact-Aware Elastic-Solid Coupling") | 联合求解液体与可变形体的动力学 |
| 混合空间 | Li 等（2024）· [A Dynamic Duo of Finite Elements and Material Points](https://www.physicsbasedanimation.com/2024/07/27/a-dynamic-duo-of-finite-elements-and-material-points/) | 组合有限元和材料点离散的时间步 |

**同步量**　界面速度 · 作用与反作用冲量 · 界面功 · 分区迭代残差 · [多物理场耦合](coupling.md) · [材料点法](mpm.md)

## 约束、投影与优化框架

### 约束形式

| 类型 | 离散条件 | 求解变量 |
| --- | --- | --- |
| 完整约束 | $C(q,t)=0$，速度层 $Jv+\partial_t C=0$ | 广义位置、速度和乘子 |
| 非完整约束 | $A(q,t)v=b(q,t)$，未必能积分为位置关系 | 速度和约束冲量 |
| 柔顺约束 | 柔度矩阵与乘子共同决定允许的约束偏差 | 位置修正、累计乘子 |
| 单侧接触 | 位置层间隙 $g\ge0$、法向力 $\lambda_n\ge0$、$g\lambda_n=0$ | 接触状态、法向力或离散冲量 |
| 库仑摩擦 | 切向力范数不超过 $\mu\lambda_n$，滑动时与滑动方向相反 | 粘着、滑动与切向冲量 |
| 罚项与障碍 | 有限刚度罚能或在可行域边界发散的势能 | 原始变量、最小间距和可行步长 |

### 漂移与一致初始化

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 反馈稳定 | Baumgarte（1972）· [Stabilization of Constraints and Integrals of Motion in Dynamical Systems](https://doi.org/10.1016/0045-7825(72)90018-7) | 在加速度约束中加入位置和速度偏差反馈 |
| SHAKE | Ryckaert 等（1977）· [Numerical Integration of the Cartesian Equations of Motion of a System with Constraints](https://doi.org/10.1016/0021-9991(77)90098-5) | 用乘子迭代修正 Verlet 的位置约束 |
| RATTLE | Andersen（1983）· [RATTLE: A “Velocity” Version of the SHAKE Algorithm](https://doi.org/10.1016/0021-9991(83)90014-1) | 同步满足步末位置约束和切空间速度约束 |
| 刚性与柔度 | Tournier 等（2015）· [Stable Constrained Dynamics](https://www.lirmm.fr/~gilles/papers/tournier_TOG15.pdf) | 在统一约束框架中处理几何非线性与柔顺性 |
| 四元数 | Maloisel 等（2025）· [A Versatile Quaternion-Based Constrained Rigid Body Dynamics](https://doi.org/10.1145/3730872) | 在四元数参数化下处理刚体动力学与约束 |

**初值检验**　位置位于约束流形 · 速度满足切空间条件 · 冗余约束的秩与相容性 · [关节与多体](rigid.md)

### PBD 与 XPBD

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| PBD | Müller 等（2007）· [Position Based Dynamics](https://www.sciencedirect.com/science/article/pii/S1047320307000065) | 预测位置、逐约束投影、由位移恢复速度 |
| 层次 PBD | Müller（2008）· [Hierarchical Position Based Dynamics](https://matthias-research.github.io/pages/publications/hpbd.pdf) | 利用粗层约束传播长程修正 |
| 统一粒子 | Macklin 等（2014）· [Unified particle physics for real-time applications](https://doi.org/10.1145/2601097.2601152) | 以位置约束组合流体、刚体与可变形物体 |
| XPBD | Macklin 等（2016）· [XPBD: Position-Based Simulation of Compliant Constrained Dynamics](https://mmacklin.com/xpbd.pdf) | 通过步长缩放柔度和累计乘子控制约束响应 |
| 刚体 XPBD | Müller 等（2020）· [Detailed Rigid Body Simulation with Extended Position Based Dynamics](https://matthias-research.github.io/pages/publications/PBDBodies.pdf) | 处理旋转、铰链、碰撞及摩擦 |
| 多层 XPBD | Mercier‐Aubin、Kry（2024）· [A Multi-layer Solver for XPBD](https://doi.org/10.1111/cgf.15186) | 在多个分辨率上更新柔顺约束 |

| 标量 XPBD 约束 | 单次更新，无阻尼，$J=\partial C/\partial x$ |
| --- | --- |
| 缩放柔度 | $\tilde\alpha=\alpha/h^2$，本时间步累计乘子为 $\lambda$ |
| 乘子增量 | $\Delta\lambda=(-C-\tilde\alpha\lambda)/(JM^{-1}J^\mathsf{T}+\tilde\alpha)$ |
| 状态更新 | $\Delta x=M^{-1}J^\mathsf{T}\Delta\lambda$，$\lambda\leftarrow\lambda+\Delta\lambda$ |
| 有限迭代 | 逐项更新后的其他约束可能重新偏离目标，误差依赖次序、步长与迭代预算 |

**相关研究者**　[Jan Bender](people.md#p-bender-jan) · [Miles Macklin](people.md#p-macklin-miles) · [Matthias Müller-Fischer](people.md#p-muller-matthias)

**团队**　[Interactive Computer Graphics](people.md#g-icg)

### 离散材料约束

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 伸长限制 | Provot（1995）· [Deformation Constraints in a Mass-Spring Model](https://www.cs.cornell.edu/courses/cs667/2005sp/readings/provot95.pdf) | 限制弹簧网络过度拉伸 |
| 连续应变 | Thomaszewski 等（2009）· [Continuum-based Strain Limiting](https://doi.org/10.1111/j.1467-8659.2009.01397.x) | 按材料应变限制局部变形 |
| 多层应变 | Wang 等（2010）· [Multi-resolution isotropic strain limiting](https://doi.org/10.1145/1882261.1866182) | 在多个尺度上传递应变约束 |
| 应变分量 | Müller 等（2014）· [Strain Based Dynamics](https://diglib.eg.org/items/cc63570f-a032-410b-9d71-cebca83a936c) | 分解形变梯度对应的拉伸与剪切约束 |
| 连续材料 | Bender 等（2014）· [Position-Based Simulation of Continuous Materials](https://doi.org/10.1016/j.cag.2014.07.004) | 将连续应变能转换为位置约束 |
| Cosserat 杆 | Kugelstadt、Schömer（2016）· [Position and Orientation Based Cosserat Rods](https://diglib.eg.org/items/eb5dd4ac-529c-4d6b-86ab-454cec714272) | 同时投影位置和截面方向 |
| 刚性杆 | Deul 等（2018）· [Direct Position-Based Solver for Stiff Rods](https://doi.org/10.1111/cgf.13326) | 利用树形约束结构直接求解 |
| 肌肉组织 | Romeo 等（2019）· [Muscle and Fascia Simulation with Extended Position Based Dynamics](https://doi.org/10.1111/cgf.13734) | 以 XPBD 处理肌肉与筋膜 |
| 准静态 | Chen 等（2024）· [Position-Based Nonlinear Gauss-Seidel for Quasistatic Hyperelasticity](https://doi.org/10.1145/3658154) | 将非线性 Gauss–Seidel 位置更新用于超弹性 |

### 投影动力学及其推广

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 投影动力学（PD） | Bouaziz 等（2014）· [Projective Dynamics](https://tiantianliu.cn/papers/bouaziz14projective/bouaziz14projective.html "Projective dynamics: fusing constraint projections for fast simulation") | 局部约束集投影和全局位置最小化 |
| 半迭代加速 | Wang（2015）· [A chebyshev semi-iterative approach for accelerating projective and position-based dynamics](https://doi.org/10.1145/2816795.2818063) | 用 Chebyshev 递推加速投影与位置方法 |
| 拟牛顿 | Liu 等（2017）· [Quasi-Newton Methods for Real-Time Simulation of Hyperelastic Materials](https://tiantianliu.cn/papers/liu17quasi/liu17quasi.pdf) | 把 PD 的固定矩阵解释为能量 Hessian 的近似 |
| ADMM | Overby 等（2017）· [ADMM ⊇ Projective Dynamics](https://mattoverby.net/pages/admmpd_abstract.html) | 引入对偶变量以处理一般超弹性和动态约束 |
| 杆 | Soler 等（2018）· [Cosserat Rods with Projective Dynamics](https://doi.org/10.1111/cgf.13519) | 投影步骤同时处理位置与标架 |
| 迭代加速 | Zhang 等（2019）· [Accelerating ADMM for efficient simulation and optimization](https://doi.org/10.1145/3355089.3356491) | 对 ADMM 固定点使用历史迭代信息 |
| 干摩擦 | Ly 等（2020）· [Projective dynamics with dry frictional contact](https://doi.org/10.1145/3386569.3392396) | 把接触冲量与局部全局迭代结合 |
| 切割与撕裂 | Li 等（2021）· [Interactive cutting and tearing in projective dynamics with progressive cholesky updates](https://doi.org/10.1145/3478513.3480505) | 在拓扑变化时更新全局求解结构 |
| 旋转 | Brown、Narain（2021）· [WRAPD](https://doi.org/10.1145/3450626.3459942 "WRAPD: weighted rotation-aware ADMM for parameterization and deformation") | 加权、旋转感知的交替方向乘子更新 |
| 无穿透 | Lan 等（2022）· [Penetration-free projective dynamics on the GPU](https://doi.org/10.1145/3528223.3530069) | GPU 上结合投影动力学和可行性约束 |
| 应变与姿态 | Zhang、Ren（2026）· [Recovering Projective Dynamics: Strain-Based ADMM for Cosserat Rod Simulation](https://doi.org/10.1111/cgf.70641) | 在杆的应变变量上联系 ADMM 与 PD |
| 多层求积 | Guo 等（2026）· [Multi-level Quadrature for Projective Dynamics](https://sa2026.conference-schedule.org/presentation/?id=papers_1081&sess=sess124) | 在多个尺度组织投影动力学求积 |

**相关研究者**　[刘天添 Tiantian Liu](people.md#p-liu-tiantian) · [Weiwei Xu](people.md#p-xu-weiwei) · [Sofien Bouaziz](people.md#p-bouaziz-sofien) · [杜韬 Tao Du](people.md#p-du-tao) · [Rahul Narain](people.md#p-narain-rahul)

### 局部与全局更新

| 步骤 | PD 的二次距离形式，$A_i$ 为固定线性映射 |
| --- | --- |
| 局部投影 | 将 $A_i x$ 投影至约束集，取目标 $p_i$ |
| 全局矩阵 | $H=M/h^2+\sum_i w_i A_i^\mathsf{T}A_i$ |
| 全局右端 | $b=M\hat x/h^2+\sum_i w_i A_i^\mathsf{T}p_i$，求解 $Hx=b$ |
| 分解复用 | 步长、质量、权重、拓扑和约束算子固定时复用矩阵，投影目标逐轮更新 |
| 并行方式 | Jacobi 读取同一轮旧值，Gauss–Seidel 即时使用修正，图着色并行处理互不冲突的块 |

### 分块与原始对偶更新

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 约束分区 | Fratarcangeli、Pellacini（2015）· [Scalable Partitioning for Parallel Position Based Dynamics](https://doi.org/10.1111/cgf.12570) | 按约束依赖关系组织并行位置更新 |
| 多色迭代 | Fratarcangeli 等（2016）· [Vivace](https://mfratarcangeli.github.io/publication/sigasia2016/) | 用图着色在 GPU 上并行 Gauss–Seidel |
| 原始与对偶 | Macklin 等（2020）· [Primal/Dual Descent Methods for Dynamics](https://doi.org/10.1111/cgf.14104) | 比较位置空间与乘子空间的下降方向 |
| 顶点块下降 | Chen 等（2024）· [Vertex Block Descent](https://ankachan.github.io/Projects/VertexBlockDescent/index.html) | 对单个顶点的增量势做局部更新 |
| 增广约束 | Giles 等（2025）· [Augmented Vertex Block Descent](https://graphics.cs.utah.edu/research/projects/avbd/) | 在顶点块更新中加入乘子和自适应罚项 |
| Schur 补 | Qin 等（2026）· [SchurVBD](https://doi.org/10.1145/3872759 "SchurVBD: Accelerating Vertex Block Descent by Mitigating Pseudo-Stiffness via Local Schur Relaxation") | 消去局部耦合以缓解顶点更新的伪刚度 |

**相关研究者**　[Stephen Boyd](people.md#p-boyd-stephen)

**关联**　[非线性与分块迭代](solvers.md#非线性与分块迭代) · [可微模拟](inverse.md#可微模拟)

## 非光滑事件与接触

### 碰撞与时步推进

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 持续接触 | Baraff（1994）· [Fast Contact Force Computation for Nonpenetrating Rigid Bodies](https://www.cs.cmu.edu/~baraff/papers/sig94.pdf) | 求解同时满足不穿透与非负法向力的接触力 |
| 事件驱动 | Mirtich（1996）· [Impulse-Based Dynamic Simulation of Rigid Body Systems](https://www2.eecs.berkeley.edu/Pubs/TechRpts/1996/7978.html) | 追踪碰撞时刻并施加局部冲量 |
| 固定时步 | Stewart、Trinkle（2000）· [An Implicit Time-Stepping Scheme for Rigid Body Dynamics with Coulomb Friction](https://www.cse.lehigh.edu/~trink/Papers/STicra00.pdf) | 以步内冲量处理碰撞、接触与库仑摩擦 |
| 布料 | Bridson 等（2002）· [Robust Treatment of Collisions, Contact and Friction for Cloth Animation](https://graphics.stanford.edu/papers/cloth-sig02/) | 结合近场排斥和几何碰撞处理 |
| 同时碰撞 | Harmon 等（2008）· [Robust Treatment of Simultaneous Collisions](https://www.cs.columbia.edu/cg/RTSC/) | 区分撞击与持续接触，处理多点冲量传播 |
| 恢复系数 | Wang 等（2017）· [Bounce Maps](https://doi.org/10.1145/3072959.3073634 "Bounce maps: an improved restitution model for real-time rigid-body impact") | 用反弹映射描述接触后的速度变化 |

**相关研究者**　[David E. Stewart](people.md#p-stewart-david)

### 摩擦与接触

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 顺序冲量 | Catto（2006）· [Sequential Impulses](https://box2d.org/files/ErinCatto_SequentialImpulses_GDC2006.pdf) | 迭代累计法向与切向冲量，跨步热启动 |
| 交替投影 | Kaufman 等（2008）· [Staggered projections for frictional contact in multibody systems](https://doi.org/10.1145/1409060.1409117) | 交替处理法向接触和切向摩擦 |
| 隐式接触 | Otaduy 等（2009）· [Implicit Contact Handling for Deformable Objects](https://doi.org/10.1111/j.1467-8659.2009.01396.x) | 将接触响应与可变形体动力学耦合 |
| 非光滑方程 | Bertails-Descoubes 等（2011）· [A nonsmooth Newton solver for capturing exact Coulomb friction in fiber assemblies](https://doi.org/10.1145/1899404.1899410) | 用非光滑牛顿法处理库仑摩擦 |
| 多体变形 | Macklin 等（2019）· [Non-smooth Newton Methods for Deformable Multi-body Dynamics](https://doi.org/10.1145/3338695) | 用互补函数统一接触、摩擦和柔性约束 |
| 分裂法 | Song 等（2026）· [A Splitting Architecture for Exact Reduced Coulomb Friction](https://doi.org/10.1111/cgf.70576) | 求解约化库仑摩擦问题 |

**相关研究者**　[Erin Catto](people.md#p-catto-erin) · [Stephanie Wang](people.md#p-wang-stephanie)

### 增量势与几何可行性

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| IPC | Li 等（2020）· [Incremental Potential Contact](https://ipc-sim.github.io/ "Incremental potential contact: intersection-and inversion-free, large-deformation dynamics") | 以距离障碍、连续碰撞检测与可行线搜索限制穿透 |
| 混合维度 | Li 等（2021）· [Codimensional incremental potential contact](https://doi.org/10.1145/3450626.3459767) | 处理点、线、面、体及厚度、应变限制 |
| 刚柔多体 | Chen 等（2022）· [A unified newton barrier method for multibody dynamics](https://doi.org/10.1145/3528223.3530076) | 用统一牛顿障碍方法处理多体接触 |
| 增广拉格朗日 | Guo 等（2024）· [Barrier-Augmented Lagrangian for GPU-based Elastodynamic Contact](https://doi.org/10.1145/3687988) | 分离局部障碍与全局弹性更新 |
| 势垒刚度 | Ando（2024）· [A Cubic Barrier with Elasticity-Inclusive Dynamic Stiffness](https://doi.org/10.1145/3687908) | 结合弹性尺度调整三次障碍 |
| GPU 接触 | Huang 等（2024）· [GIPC](https://doi.org/10.1145/3643028 "GIPC: Fast and Stable Gauss-Newton Optimization of IPC Barrier Energy") | 利用 Gauss–Newton 结构加速障碍求解 |

**相关研究者**　[Danny M. Kaufman](people.md#p-kaufman-danny) · [李旻辰 Minchen Li](people.md#p-li-minchen)

**关联**　[增量势接触（IPC）](contact.md#增量势接触ipc) · [接触迭代](solvers.md#接触迭代) · [事件梯度](inverse.md#残差轨迹与事件)

## 资料与实验

### 教材与综述

| 方向 | 资料 |
| --- | --- |
| 常微分方程与 DAE | Hairer、Nørsett、Wanner · [Solving Ordinary Differential Equations I](https://doi.org/10.1007/978-3-540-78862-1) · Hairer、Wanner · [II](https://doi.org/10.1007/978-3-642-05221-7) |
| 几何积分 | Hairer、Lubich、Wanner · [Geometric Numerical Integration](https://doi.org/10.1007/3-540-30666-8) · [Discrete Mechanics and Variational Integrators](https://doi.org/10.1017/S096249290100006X) |
| 结构动力学 | [A Survey of Direct Time-Integration Methods in Computational Structural Dynamics I](https://www.sciencedirect.com/science/article/pii/0045794989903143) · [II](https://www.sciencedirect.com/science/article/pii/0045794989903155) |
| 位置方法 | [A Survey on Position-Based Simulation Methods in Computer Graphics](https://www.animation.rwth-aachen.de/publication/0512/) · [A Survey on Position Based Dynamics](https://matthias-research.github.io/pages/publications/PBDTutorial2017-CourseNotes.pdf) |
| 多体与耦合 | [Rigid Body Dynamics Algorithms](https://link.springer.com/book/10.1007/978-1-4899-7560-7) · [Interactive Simulation of Rigid Body Dynamics in Computer Graphics](https://animation.rwth-aachen.de/publication/0525/) · [Multiphysics Simulation Methods in Computer Graphics](https://doi.org/10.1111/cgf.70082) |

### 课程与讲义

| 方向 | 课程 |
| --- | --- |
| 积分与约束 | [Physically Based Modeling](https://www.cs.cmu.edu/~baraff/sigcourse/index.html) · [PBD 教程](https://www.animation.rwth-aachen.de/publication/0553/) · [Contact and Friction Simulation for Computer Graphics](https://siggraphcontact.github.io/) |
| 弹性与优化 | [有限元教程](https://viterbi-web.usc.edu/~jbarbic/femdefo/) · [Physics-Based Simulation](https://phys-sim-book.github.io/) · [交互实验](https://matthias-research.github.io/pages/tenMinutePhysics/index.html) |

### 实现与工具

| 方向 | 实现 |
| --- | --- |
| 通用积分 | [SUNDIALS](https://sundials.readthedocs.io/) · [PETSc TS](https://petsc.org/release/manual/ts/) · [OrdinaryDiffEq.jl](https://github.com/SciML/OrdinaryDiffEq.jl) |
| 位置约束与投影 | [PositionBasedDynamics](https://github.com/InteractiveComputerGraphics/PositionBasedDynamics) · [DiffPD](https://github.com/mit-gfx/diff_pd_public) · [SPlisHSPlasH](https://github.com/InteractiveComputerGraphics/SPlisHSPlasH) |
| 增量势与碰撞 | [固体模拟教程](https://github.com/phys-sim-book/solid-sim-tutorial) · [IPC](https://github.com/ipc-sim/IPC) · [IPC Toolkit](https://github.com/ipc-sim/ipc-toolkit) |

### 数据与基准

| 场景 | 参考 | 指标 |
| --- | --- | --- |
| 无阻尼振子 | 解析周期 $2\pi\sqrt{m/k}$ | 相位、振幅、长期能量变化、收敛阶 |
| 双摆、刚体自由转动 | 约束相容的高精度短时解，守恒量 | 杆长误差、角动量、四元数范数 |
| 布料与硬杆 | [位置约束场景](https://github.com/InteractiveComputerGraphics/PositionBasedDynamics) · [细结构物理实验](https://doi.org/10.1145/3450626.3459931) | 伸长、下垂、弯曲响应和每帧投影预算 |
| 碰撞与堆叠 | [CCD 基准](https://continuous-collision-detection.github.io/tight_inclusion/) · [接触模型对照](https://arxiv.org/abs/2304.06372) | 碰撞时刻、最小间隙、回弹高度、静止漂移 |
| 不可压缩流 | Taylor–Green 涡 · [流体基准](fluids.md#数据与基准) | 速度散度、压力残差、体积与动能变化 |

[问题索引](#问题索引) · [方法索引](#方法索引) · [课程与讲座](courses.md) · [教材与综述](literature.md) · [软件与工具](software.md) · [研究者与团队](people.md) · [首页](../README.md)
