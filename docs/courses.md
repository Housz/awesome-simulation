# 课程与讲座

[English](en/courses.md) · [首页](../README.md) · [研究地图](../README.md#研究地图) · [资源索引](../README.md#资源索引) · [研究者与团队](people.md)

- **[按专题选课](#按专题选课)**　[物理系统](#物理系统) · [计算方法](#计算方法) · [课程作业](#课程作业)
- **[课程与公开课](#课程与公开课)**　[中文课程](#中文课程) · [大学课程与讲义](#大学课程与讲义) · [数值计算与先修课程](#数值计算与先修课程)
- **[专题课程与讲座](#专题课程与讲座)**　[国际会议课程](#国际会议课程) · [专题讲义与研讨会](#专题讲义与研讨会) · [中国科学技术大学暑期课程](#中国科学技术大学暑期课程) · [入门论文对应表](#入门论文对应表)

## 按专题选课

### 物理系统

| 专题 | 课件、讲座或录像 | 练习与实例 |
| --- | --- | --- |
| [刚体与多体](rigid.md) | [Physically Based Modeling（SIGGRAPH 1997）](https://www.cs.cmu.edu/~baraff/sigcourse/index.html)、[Underactuated Robotics](https://underactuated.mit.edu/) | [刚体运动](https://github.com/dilevin/CSC417-a5-rigid-bodies)、[接触规划](https://underactuated.mit.edu/contact.html) |
| [变形体与有限元](solids.md) | [FEM Simulation of 3D Deformable Solids（2012）](https://viterbi-web.usc.edu/~jbarbic/femdefo/)、[Dynamic Deformables（2020、2022）](https://www.tkim.graphics/DYNAMIC_DEFORMABLES/) | [Solid Simulation Tutorial](https://github.com/phys-sim-book/solid-sim-tutorial)、[三维有限元作业](https://github.com/dilevin/CSC417-a3-finite-elements-3d) |
| [布料、薄壳与杆](cloth.md) | [Real-Time Cloth Simulation on GPUs](https://www.bilibili.com/video/BV1Kf4y157WW?p=10)、[Baraff 与 Witkin 论文](https://www.cs.cmu.edu/~baraff/papers/sig98.pdf) | [CMU 弹簧布](https://graphics.cs.cmu.edu/nsp/course/15-464/Spring07/assignments/asst3.html)、[DisMech](https://github.com/structurescomp/dismech-rods) |
| [流体与烟雾](fluids.md) | [Fluid Simulation for Computer Animation（2007）](https://www.cs.ubc.ca/~rbridson/fluidsimulation/)、[Toronto 流体手稿](https://github.com/dilevin/CSC417-physics-based-animation/blob/master/lectures/CSC417-Fluids-Annotated.pdf) | [二维欧拉网格实验](https://matthias-research.github.io/pages/tenMinutePhysics/17-fluidSim.html)、[PIC / FLIP 晃水](https://matthias-research.github.io/pages/tenMinutePhysics/18-flip.html) |
| [光滑粒子法](sph.md) | [Eurographics 教程（2019）](https://sph-tutorial.physics-simulation.org/)、[GAMES401](https://games-cn.org/games401/) | [SPH 交互教程](https://interactivecomputergraphics.github.io/SPH-Tutorial/)、[SPlisHSPlasH](https://github.com/InteractiveComputerGraphics/SPlisHSPlasH) |
| [材料点与颗粒](mpm.md) | [The Material Point Method（2016）](https://alexey.stomakhin.com/research/siggraph2016_mpm.pdf)、[GAMES201](https://games-cn.org/games201/) | [MLS-MPM 代码与注释](https://github.com/yuanming-hu/taichi_mpm/blob/master/mls-mpm88.cpp) |
| [多物理场](coupling.md) | [Eurographics 综述与课程](https://multi.physics-simulation.org/)、[使用拉格朗日粒子方法的图形学多流体模拟](https://www.bilibili.com/video/BV1Kf4y157WW?p=8) | [libWetHair](https://github.com/raymondyfei/libWetHair)、[libWetCloth](https://github.com/raymondyfei/libwetcloth) |
| 多介质相互作用 | Löschner 等 · [Simulation Methods for Multiphysics Phenomena in Visual Computing](https://www.animation.rwth-aachen.de/publication/05100/) | Eurographics 2026，耦合方法与不同离散之间的交换 |
| [地形与植被](terrain.md) | [Galin · 地形建模](https://perso.liris.cnrs.fr/egalin/teaching.html) · [侵蚀课件](https://perso.liris.cnrs.fr/eric.galin/M2/Landscapes/3-erosion-simulation.pdf)、[L-systems and Beyond](https://algorithmicbotany.org/papers/sigcourse.2003.html) | [Fastscape](https://github.com/fastscape-lem/fastscape) 的地貌演化、[L-Py](https://github.com/openalea/lpy) 的生长规则 |
| [声音](sound.md) | [Stanford CS 448Z](https://graphics.stanford.edu/courses/cs448z/)、[Physically Based Sound for Computer Animation](https://graphics.stanford.edu/courses/sound/) | [BubbleGym](https://github.com/stanford-gfxsim/BubbleGym)、[PyImpact](https://github.com/threedworld-mit/tdw/blob/master/Documentation/lessons/py_impact/py_impact.md) |
| [角色与生物运动](characters.md) | [GAMES105 课程表](https://games-cn.org/games105/)、[Biomechanics of Movement](https://biomech.stanford.edu/) | [DeepMimic](https://github.com/xbpeng/DeepMimic)、[OpenSim 教程](https://opensimconfluence.atlassian.net/wiki/spaces/OpenSim/pages/53088695/Examples%20and%20Tutorials) |

### 计算方法

| 专题 | 主讲与资料 | 例题 |
| --- | --- | --- |
| [建模与离散](models.md) | Crane · [Discrete Differential Geometry](https://www.cs.cmu.edu/~kmcrane/Projects/DDG/)、Strang · [MIT 18.085](https://ocw.mit.edu/courses/18-085-computational-science-and-engineering-i-fall-2008/) | 离散 Laplace 算子、边界条件与弱形式 |
| [时间积分与约束](integration.md) | Witkin、Baraff · [微分方程与约束](https://www.cs.cmu.edu/~baraff/sigcourse/index.html)、Bender 等 · [A Survey on Position Based Dynamics（2017）](https://www.animation.rwth-aachen.de/publication/0553/) | 比较弹簧系统的显式、隐式更新和约束投影 |
| [求解与并行](solvers.md) | Johnson · [MIT 18.335J](https://ocw.mit.edu/courses/18-335j-introduction-to-numerical-methods-spring-2019/)、[Berkeley CS 267](https://inst.eecs.berkeley.edu/~cs267/) | Krylov 迭代、矩阵分块与通信成本 |
| [碰撞、接触与摩擦](contact.md) | Catto · [Iterative Dynamics](https://box2d.org/files/ErinCatto_IterativeDynamicsSlides_GDC2005.pdf)、Andrews 等 · [Contact and Friction Simulation for Computer Graphics（2022）](https://siggraphcontact.github.io/) | [刚体接触作业](https://github.com/dilevin/CSC417-a6-rigid-body-contact)、[IPC Toolkit](https://github.com/ipc-sim/ipc-toolkit) |
| [反问题与可微模拟](inverse.md) | Thomaszewski · [Differentiable Simulation](https://history.siggraph.org/wp-content/uploads/2025/09/2021-SA_Courses_Thomaszewski_Differentiable-Simulation.pdf)、[太极编程语言与可微物理模拟](https://www.bilibili.com/video/BV1Kf4y157WW?p=21) | [DiffTaichi](https://github.com/taichi-dev/difftaichi)、[DiffPD](https://github.com/mit-gfx/diff_pd_public) 的参数反演和控制 |
| [学习型模拟](learning.md) | TUM · [Advanced Deep Learning for Physics](https://tum-pbs.github.io/ADL4P/)、Berkeley · [CS 185/285](https://rail.eecs.berkeley.edu/deeprlcourse/) | [Physics-Based Deep Learning](https://physicsbaseddeeplearning.org/) 的可微求解器、[MeshGraphNets](https://github.com/google-deepmind/deepmind-research/tree/master/meshgraphnets) 的时序预测 |

## 课程与公开课

课程作业与代码依赖随开课学期变化。部分视频需登录课程平台。

### 中文课程

| 主讲或机构 | 资料 | 范围 |
| --- | --- | --- |
| 闫令琪、刘利刚 | [GAMES101](https://sites.cs.ucsb.edu/~lingqi/teaching/games101.html) · [中国科学技术大学图形学本科课程](https://www.bilibili.com/video/BV1iT4y1o7oM) | 几何、变换、图形管线与动画基础 |
| 王华民 | [GAMES103](https://games-cn.org/games103/) | 刚体、质点弹簧、约束、有限元与流体作业 |
| 胡渊鸣 | [GAMES201](https://games-cn.org/games201/) | 物理引擎、拉格朗日与欧拉方法、混合离散和并行计算 |
| 何小伟 | [GAMES401](https://games-cn.org/games401/) · [课程录像](https://www.bilibili.com/video/BV15M4y1U76M/) | PeriDyno、GPU 编程、刚体、SPH 与近场动力学 |
| 刘天添 | [太极图形课频道](https://space.bilibili.com/1779922645) | Taichi、计算图形、能量求导与数值实现 |
| 王希、刘利斌 | [GAMES104](https://www.bilibili.com/video/BV1oU4y1R7Km) · [GAMES105](https://games-105.github.io/) | 游戏引擎中的物理系统与角色动画 |
| 补充实践 | [高性能并行编程与优化](https://www.bilibili.com/video/BV1fa411r7zp/) · [LearnOpenGL 中文教程](https://learnopengl-cn.github.io/) | C++、访存、并行计算与可视化 |

[中国科学技术大学暑期课程](#中国科学技术大学暑期课程)涵盖弹性、优化、流体、布料及可微物理。

### 大学课程与讲义

| 主讲或机构 | 课程 | 资料特点 |
| --- | --- | --- |
| Ladislav Kavan | CIS 563 · [2014](https://www.youtube.com/watch?v=Q0D3tUViO6Y&list=PL_a9tY9IhJuM2dIVCH_ZC0Pn5871eDY7_) · [2015](https://www.youtube.com/watch?v=Zw81lwV65wk&list=PL_a9tY9IhJuPuw5nu-WU7mG8T8MiX4JnY) · [CS 6660，2017](https://www.youtube.com/watch?v=sSKyQIxdhdA&list=PL_a9tY9IhJuPc7e6r-3DMw_PbYbloKoWM) | 公开视频，涵盖经典力学、布料、FEM 与投影方法。另有[补充视频](https://www.youtube.com/user/ltt1598/videos) |
| David I. W. Levin | [CSC 417 / 2549](https://github.com/dilevin/CSC417-physics-based-animation) · [录像频道](https://www.youtube.com/channel/UCIM0HrQVDcUYdrZvSwuUJgA/videos) · [中文平台入口](https://www.bilibili.com/video/BV1GB4y1u72S) | 算法推导、实践代码与作业 |
| Doug James | [Cornell CS 5643](https://www.cs.cornell.edu/courses/cs5643/2015sp/) · [Stanford CS 348C](https://graphics.stanford.edu/courses/cs348c/) · [CS 448Z](https://graphics.stanford.edu/courses/cs448z/) | 按课次组织经典论文，覆盖固体、流体、碰撞与声音。另见[历年课程](https://graphics.stanford.edu/~djames/teaching/) |
| Minchen Li | [CMU 15-769，2023](https://www.cs.cmu.edu/~15769-f23/) · [CMU 15-763，2026](https://www.cs.cmu.edu/~15763-s26/) | 固体与流体研讨课，包含数值方法、讲义和代码 |
| Jernej Barbič | [USC CSCI 520](https://viterbi-web.usc.edu/~jbarbic/cs520-s26/) | 动画、动态模拟及课程项目 |
| Jan Bender 团队 | [Physics Simulation in Visual Computing](https://interactivecomputergraphics.github.io/physics-simulation/) | 模拟算法、交互示例与数学推导 |
| Eitan Grinspun | [Animation and CGI Motion](https://learning.edx.org/course/course-v1:ColumbiaX+CSMM.104x+1T2017/home) | edX 历史课程，部分材料存在访问限制 |
| Matthias Müller | [Ten Minute Physics](https://matthias-research.github.io/pages/tenMinutePhysics/index.html) | 视频、浏览器演示与源代码，配套[快速上手](guide.md#快速上手) |

**历年资料**　[USC CSCI 520（2022）](https://viterbi-web.usc.edu/~jbarbic/cs520-s22/) · [Toronto CSC 2504 研讨课](https://github.com/dilevin/CSC2504-Physics-Based-Animation) · [ETH Zürich 课程书目](https://cgl.ethz.ch/teaching/simulation16/notes.php)

### 课程作业

| 课程 | 作业或课次 | 可核对的结果 |
| --- | --- | --- |
| Toronto CSC 417 | [一维弹簧](https://github.com/dilevin/CSC417-a1-mass-spring-1d) · [三维有限元](https://github.com/dilevin/CSC417-a3-finite-elements-3d) | 解析振动周期、单元能量梯度与切线矩阵 |
| Toronto CSC 417 | [布料](https://github.com/dilevin/CSC417-a4-cloth-simulation) · [刚体](https://github.com/dilevin/CSC417-a5-rigid-bodies) · [刚体接触](https://github.com/dilevin/CSC417-a6-rigid-body-contact) | 弯曲与拉伸、角动量、接触方向的速度变化 |
| 图形学数值微分 | Schroeder · [Practical Course on Computing Derivatives in Code](https://doi.org/10.1145/3305366.3328073) | 函数导数、有限差分与导数检验 |
| [CMU 15-763，2026](https://www.cs.cmu.edu/~15763-s26/) | 第 3–6 讲，位移边界、法向接触、摩擦、恢复与移动边界 | Python 与 CUDA 算例的边界轨迹和接触间距 |
| [CMU 15-763，2026](https://www.cs.cmu.edu/~15763-s26/) | 第 7–12 讲，应变能、应力、有限元、自接触、降阶 | 应力导数、摩擦自接触与降阶误差 |
| [CMU 15-763，2026](https://www.cs.cmu.edu/~15763-s26/) | 第 15–16 讲，混合离散与 MPM | 对照传递规则、形变梯度和粒子状态 |
| [Ten Minute Physics](https://matthias-research.github.io/pages/tenMinutePhysics/index.html) | [刚体运动](https://matthias-research.github.io/pages/tenMinutePhysics/22-rigidBodies.html)、[布料折叠](https://matthias-research.github.io/pages/tenMinutePhysics/15-selfCollision.html)、[水体晃动](https://matthias-research.github.io/pages/tenMinutePhysics/18-flip.html) | [时间步、碰撞和耗散实验](guide.md#快速上手) |
| OpenSim | [运动学、逆动力学与肌肉估计](https://opensimconfluence.atlassian.net/wiki/spaces/OpenSim/pages/53088695/Examples%20and%20Tutorials) | 标记点残差、关节力矩、激活曲线 |

### 数值计算与先修课程

- **线性代数与科学计算**　[3Blue1Brown](https://www.bilibili.com/video/BV1ys411472E?spm_id_from=333.999.0.0) · [Kavan EAS 205](https://www.youtube.com/watch?v=Ikl1wnwIOmM&list=PL_a9tY9IhJuPDEDq97tq0uKXpsTZYBIXe) · [矩阵求导笔记](https://zhuanlan.zhihu.com/p/24709748) · [符号约定速查](https://en.m.wikipedia.org/wiki/Matrix_calculus)。
- **数值分析**　张亚楠 · [苏州大学课程](https://www.bilibili.com/video/BV18741177td) · 舒其望 · [中国科学技术大学课程录像](https://www.bilibili.com/video/BV1T4411D7x5)。
- **偏微分方程**　[MIT 18.336 · Numerical Methods for Partial Differential Equations](https://ocw.mit.edu/courses/18-336-numerical-methods-for-partial-differential-equations-spring-2009/) · [边界与投影](fluids.md#压力投影与边界)。
- **优化**　[Stanford 凸优化教材与课程资源](https://web.stanford.edu/~boyd/cvxbook/) · [公开视频](https://www.bilibili.com/video/BV1Pg4y187Ed) · [崔雪婷课程频道](https://space.bilibili.com/507629580)。
- **补充书目**　[UBC CPSC 533D 论文表](https://www.cs.ubc.ca/~rbridson/courses/533d-winter-2005/reading.html) · [Stanford CS 248 历史课程](https://gfxcourses.stanford.edu/cs248/winter22) · [游戏编程书单，社区整理](https://github.com/Asuka109/GameProgramBooks)。

相关目录　[数学与力学基础](guide.md#数学与力学基础) · [教材与综述](literature.md#教材与综述) · [编程与论文复现](guide.md#编程与论文复现)

## 专题课程与讲座

### 国际会议课程

| 专题 | 课程与讲义 | 主要内容 |
| --- | --- | --- |
| 综合基础 | Witkin、Baraff · [Physically Based Modeling（SIGGRAPH 1997）](https://www.cs.cmu.edu/~baraff/sigcourse/index.html) | 微分方程、粒子、约束与刚体 |
| 物理动画 | Bargteil、Shinar · [An Introduction to Physics-Based Animation](https://cal.cs.umbc.edu/Courses/PhysicsBasedAnimation/) · [课程视频](https://www.youtube.com/watch?v=b_WJ-HwalwU) | 初始值问题、形变、刚体和碰撞 |
| 流体 | Bridson、Müller-Fischer · [Fluid Simulation for Computer Animation（2007）](https://www.cs.ubc.ca/~rbridson/fluidsimulation/) | 网格流体、液面、压力与边界 |
| 有限元 | Sifakis、Barbič · [FEM Simulation of 3D Deformable Solids（2012）](https://viterbi-web.usc.edu/~jbarbic/femdefo/) | 三维弹性、离散与降阶 |
| 材料点法 | Jiang 等 · [The Material Point Method（2016）](https://alexey.stomakhin.com/research/siggraph2016_mpm.pdf) | 连续材料、粒子与网格、弹塑性 |
| 位置方法 | Bender 等 · [A Survey on Position Based Dynamics（2017）](https://www.animation.rwth-aachen.de/publication/0553/) | 约束投影与位置模拟 |
| 迭代法 | Fratarcangeli、Wang、Yang · [Parallel Iterative Solvers（2018）](https://sa2018.siggraph.org/jp/attendees/courses/session/142/details.htm) | 交互弹性体的并行求解 |
| SPH | Koschier 等 · [Eurographics 教程（2019）](https://sph-tutorial.physics-simulation.org/) | 压力、邻域、边界、多相与实现 |
| 制作实践 | Kim、Eberle · [Dynamic Deformables（2020、2022）](https://www.tkim.graphics/DYNAMIC_DEFORMABLES/) | 材料模型和生产中的数值细节 |
| 摩擦接触 | [Contact and Friction Simulation for Computer Graphics（2022）](https://siggraphcontact.github.io/) | 非光滑动力学、互补与摩擦锥 |
| 多物理场 | [Eurographics 综述与课程](https://multi.physics-simulation.org/) | 流体、变形体、刚体与相互作用 |

补充讲义　[Real Time Physics Class Notes](https://matthias-research.github.io/pages/publications/realtimeCoursenotes.pdf) · [Discrete Differential Geometry](https://geometry.caltech.edu/pubs/GSD06.pdf) · [Video Game Physics Tutorial，工程教程](https://www.toptal.com/game/video-game-physics-part-i-an-introduction-to-rigid-body-dynamics)

[Fluid Simulation with the Lattice Boltzmann Method（SIGGRAPH 2026）](https://s2026.conference-schedule.org/presentation/?id=gensub_311&sess=sess192)讨论离散速度分布、格子上的碰撞与迁移及图形学流体应用。[网格流体讲义](https://www.cs.ubc.ca/~rbridson/fluidsimulation/)可用于对照压力投影和动理学两条路线。

### 专题讲义与研讨会

| 方向 | 课程或活动 | 资料 |
| --- | --- | --- |
| 离散几何 | Grinspun 等 · [Discrete Differential Geometry](https://ddg.cs.columbia.edu/) | 曲线、曲面与几何算子，配套 [SIGGRAPH 讲义](https://geometry.caltech.edu/pubs/GSD06.pdf) |
| 植物 | Prusinkiewicz 等 · [L-systems and Beyond](https://algorithmicbotany.org/papers/sigcourse.2003.html) | 重写系统、植物形态与生长过程 |
| 声音 | [Physically Based Sound for Computer Animation and Virtual Environments](https://graphics.stanford.edu/courses/sound/) | 接触激励、模态声、声学传播与合成 |
| 角色 | [New Techniques in Interactive Character Animation](https://joanllobera.github.io/files/SIGGRAPH_course_outline_v3.pdf) | SIGGRAPH 2021，运动数据、角色控制与强化学习 |
| 动力学 | Tedrake · [Underactuated Robotics](https://underactuated.mit.edu/) | 摆、步行、轨迹优化、反馈与接触 |
| 可微计算 | [Differentiable Physics for Graphics and AI](https://dpgai.github.io/SIGGRAPH2026/) | SIGGRAPH 2026 专题论坛，重建、设计与优化 |
| 游戏物理 | Catto · [Box2D 讲座档案](https://box2d.org/publications/) · [Solver2D](https://box2d.org/posts/2024/02/solver2d/) | 逐次冲量、预热、时间细分与软约束 |

### 中国科学技术大学暑期课程

[历年录像](https://space.bilibili.com/1598639097) · [2026 年课程主页](https://qingfang1208.github.io/SummerSchool2026/index.html)。

| 年份 | 主讲 | 主题 | 相关方向 |
| --- | --- | --- | --- |
| 2014 | 许威威 | [快速弹性形变物理仿真技术](https://www.bilibili.com/video/BV1gf4y1G7CZ?p=5) | [弹性体](solids.md#可变形固体断裂与切割) |
| 2016 | 黄劲 | [弹性模拟中的线性化与降维](https://www.bilibili.com/video/BV1m44y1k7L4?p=10) | [模型降阶](solvers.md#降阶自适应与并行计算) |
| 2017 | Paul Kry | [Physics Based Computer Animation Fundamentals](https://www.bilibili.com/video/BV1364y1v7Rv?p=38) | [力学基础](guide.md#数学与力学基础) |
| 2018 | 张举勇 | [几何优化与物理模拟中的数值优化算法](https://www.bilibili.com/video/BV1DL4y1e7N2?p=7) | [数值优化](solvers.md#数值求解与优化) |
| 2019 | 刘天添 | [Towards Real-time Simulation of Deformable Objects](https://www.bilibili.com/video/BV1hM4y1L7VY?p=5) | [投影与优化](integration.md#约束投影与优化框架) |
| 2021 | 任博 | [使用拉格朗日粒子方法的图形学多流体模拟](https://www.bilibili.com/video/BV1Kf4y157WW?p=8) | [多相粒子流体](sph.md) |
| 2021 | 刘晓培 | [高性能可视流体计算及其应用](https://www.bilibili.com/video/BV1Kf4y157WW?p=9) | [自适应与并行计算](fluids.md#自适应与并行计算) |
| 2021 | 王华民 | [Real-Time Cloth Simulation on GPUs](https://www.bilibili.com/video/BV1Kf4y157WW?p=10) | [布料](cloth.md) |
| 2021 | 匡冶、刘剑成 | [太极编程语言与可微物理模拟](https://www.bilibili.com/video/BV1Kf4y157WW?p=21) | [可微模拟](inverse.md#可微模拟) |

### 入门论文对应表

| 模型与方法 | 延伸阅读 | 比较内容 |
| --- | --- | --- |
| 刚体与几何约束 | [刚体讲义](https://www.cs.cmu.edu/~baraff/sigcourse/index.html)、[Shape Matching](https://www.research-collection.ethz.ch/entities/publication/4bef022f-eae6-47e0-9792-1437a64413a7) | 刚体姿态与局部形状匹配 |
| 薄结构 | [大步长布料](https://www.cs.cmu.edu/~baraff/papers/sig98.pdf)、[褶皱](https://graphics.stanford.edu/papers/cloth2003/)、[二次弯曲模型](https://www.cs.columbia.edu/cg/pdfs/9-9_QuadBend.pdf) | 拉伸刚性与弯曲能 |
| 位置约束 | [层次化 PBD](https://matthias-research.github.io/pages/publications/hpbd.pdf)、[PD](https://tiantianliu.cn/papers/bouaziz14projective/bouaziz14projective.html)、[Stable Constrained Dynamics](https://www.lirmm.fr/~gilles/papers/tournier_TOG15.pdf) | 逐项投影与全局一致性 |
| 体弹性 | Sifakis、Barbič · [FEM 讲义](https://viterbi-web.usc.edu/~jbarbic/femdefo/)、[Stable Neo-Hookean Flesh Simulation](https://graphics.pixar.com/library/StableElasticity/) | 单元离散、近不可压缩性与翻转 |
| 网格与粒子 | Stam · [Stable Fluids](https://graphics.stanford.edu/courses/cs448-01-spring/papers/stam.pdf)、Jiang 等 · [The Affine Particle-In-Cell Method](https://www.disneyanimation.com/publications/the-affine-particle-in-cell-method/) | 速度输运与粒子网格传递 |
| 粒子流体 | Müller 等 · [Particle-Based Fluid Simulation for Interactive Applications](https://matthias-research.github.io/pages/publications/sca03.pdf)、Macklin、Müller · [Position Based Fluids（PBF）](https://blog.mmacklin.com/position-based-fluids/ "Position based fluids") | 状态方程和位置约束 |
| 弹塑性 | Stomakhin 等 · [A Material Point Method for Snow Simulation](https://alexey.stomakhin.com/research/snow.html)、[The Material Point Method（2016）](https://alexey.stomakhin.com/research/siggraph2016_mpm.pdf) | 雪的压实、塑性更新与网格力 |
| 摩擦接触 | Li 等 · [Incremental Potential Contact](https://ipc-sim.github.io/)、[Contact and Friction Simulation for Computer Graphics（2022）](https://siggraphcontact.github.io/) | 非穿透、摩擦势和约束解法 |
| 角色控制 | Peng 等 · [DeepMimic](https://xbpeng.github.io/projects/DeepMimic/)、[代码](https://github.com/xbpeng/DeepMimic) | 参考姿态、奖励与动作跟踪 |
| 学习动力学 | Sanchez-Gonzalez 等 · [Learning to Simulate Complex Physics with Graph Networks](https://arxiv.org/abs/2002.09405)、Pfaff 等 · [MeshGraphNets](https://github.com/google-deepmind/deepmind-research/tree/master/meshgraphnets) | 粒子图、网格连边与多步预测 |

**相关资料**　[教材与综述](literature.md) · [分专题实验](guide.md#分专题实验) · [专题实现与实验数据](software.md#专题实现与实验数据) · [研究团队](people.md#研究团队)
