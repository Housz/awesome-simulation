# Awesome Simulation

**计算机图形学中的物理模拟与动画** · Physics-Based Simulation & Animation

一份面向学习者、研究者和开发者的中文指南，收集图形学物理模拟的课程、教材、综述、论文与开源实现。

**[学习指南](#学习指南)** · **[研究地图](#研究地图)** · **[资源索引](#资源索引)** · [参与贡献](#参与贡献)

> 新版中文草稿 · [原版中文资料汇编](https://github.com/Housz/awesome-simulation/blob/a5d7003d1ace87a3d35340826f194caaede53bc6/README.md) · [English · previous edition](./README_EN.md)

| 我想…… | 从这里开始 |
| --- | --- |
| 写出第一个模拟器 | [运行三个小实验](#三个互动实验) · [选择学习路线](#学习路线) |
| 研究一种物体或现象 | [刚体、布料、流体、沙雪、火焰等](#a-物理系统与现象) |
| 弄清模拟为什么穿透、丢失细节或算得太慢 | [按研究问题查找](#b-研究问题与挑战) |
| 理解 FEM、MPM、IPC 和各种求解器之间的关系 | [按模型与计算方法查找](#c-物理模型与计算方法) |
| 了解机器学习在模拟中做了什么 | [数据驱动与学习型模拟](#d-数据驱动与学习型模拟) |
| 跟进近年的研究 | [近期研究进展](#近期研究进展) · [学术社区](#学术社区) |
| 读论文、找代码或跟踪研究团队 | [课程与综述](#课程与综述) · [代码与工具](#代码与工具) · [研究者与团队](#研究者与团队) |

## 学习指南

### 三个互动实验

打开 [Matthias Müller 的 Ten Minute Physics](https://matthias-research.github.io/pages/tenMinutePhysics/index.html)，可以找到下列演示的讲解和源码。每次只改一个条件，先猜测结果，再运行比较。

| 浏览器演示 | 试一试 | 继续探索 |
| --- | --- | --- |
| [刚体运动](https://matthias-research.github.io/pages/tenMinutePhysics/22-rigidBodies.html) | 在同一场景里改变时间步长，比较相同时刻物体的姿态 | [时间积分与稳定性](#时间积分与稳定性) |
| [布料折叠](https://matthias-research.github.io/pages/tenMinutePhysics/15-selfCollision.html) | 切换自碰撞开关，观察两层布贴在一起时会发生什么 | [碰撞、接触与摩擦](#碰撞接触与摩擦) |
| [水体晃动](https://matthias-research.github.io/pages/tenMinutePhysics/18-flip.html) | 显示粒子和网格，分别把滑块移到 PIC 和 FLIP 两端，观察水面平静下来的速度 | [粒子与网格传递](#空间离散与数值框架) |

### 学习路线

- **第一次写物理动画**　跟随王华民的 [GAMES103](https://games-cn.org/games103/) 实现质点弹簧系统。固定两个角，让一块布在重力下垂落，再加一个球形障碍物。
- **从力学推到代码**　读 Witkin 与 Baraff 的 [Physically Based Modeling](https://www.cs.cmu.edu/~baraff/sigcourse/index.html)，再用 [Physics-Based Simulation](https://phys-sim-book.github.io/) 对照能量、梯度和隐式时间步的实现。
- **做一个流体模拟器**　从[二维网格流体](https://matthias-research.github.io/pages/tenMinutePhysics/17-fluidSim.html)入手，结合 [Bridson 的流体讲义](https://www.cs.ubc.ca/~rbridson/fluidsimulation/) 理解输运和压力投影，再用 [GAMES201](https://games-cn.org/games201/) 比较欧拉、拉格朗日和混合方法。
- **开始做研究**　从 [CMU 15-763](https://www.cs.cmu.edu/~15763-s26/) 选一个有 Python 和 CUDA 示例的主题。复现一个算例，再改变网格分辨率或时间步长，同时记录误差与耗时。

## 研究地图

[物理系统与现象](#a-物理系统与现象) · [研究问题与挑战](#b-研究问题与挑战) · [物理模型与计算方法](#c-物理模型与计算方法) · [数据驱动与学习型模拟](#d-数据驱动与学习型模拟) · [近期研究进展](#近期研究进展)

可以从**对象**、**问题**或**方法**进入同一条研究路线。以一脚踩进雪地为例，脚印能否保留下来取决于材料如何发生塑性变形，雪与鞋底的相互作用涉及接触，雪被挤开时的大变形则会影响离散方法的选择。

| 按对象看 | 按问题看 | 按方法看 |
| --- | --- | --- |
| [积雪](https://alexey.stomakhin.com/research/snow.html) | [卸载后为何留下脚印？](#材料边界与耦合) | [弹塑性本构](#物理与数学模型) · [材料点法](#空间离散与数值框架) |
| [衣物](https://www.cs.cmu.edu/~baraff/papers/sig98.pdf) | [布料怎样贴身滑动又不穿透？](#碰撞接触与摩擦) | [接触约束](#数学形式与模拟框架) · [迭代求解](#数值求解与优化) |
| [烟雾](https://graphics.stanford.edu/papers/smoke/) | [烟气中的小涡旋为何迅速消失？](#输运精度与视觉细节) | [流映射](#空间离散与数值框架) · [多分辨率计算](#降阶自适应与可扩展计算) |

### A 物理系统与现象

同一种材料可以有不同的模型。拍沙漏的特写，可能要逐粒计算碰撞。拍整片沙丘滑落，则可以把沙子视为连续介质。

| 方向 | 典型问题 | 推荐阅读 |
| --- | --- | --- |
| 刚体与多体系统 | 大量部件通过关节相连，如何求出它们的运动？ | [刚体动力学综述](https://animation.rwth-aachen.de/publication/0525/) · [M-ABD](https://minsuglly.github.io/mabd/) |
| 可变形固体 | 如何描述橡胶、肌肉等材料受压后的形变与回弹？ | [三维固体有限元](https://viterbi-web.usc.edu/~jbarbic/femdefo/) · [Dynamic Deformables](https://www.tkim.graphics/DYNAMIC_DEFORMABLES/) |
| 布料与薄壳 | 如何表现难以拉长却容易弯曲的布面，以及纱线形成的细节？ | [薄壳弯曲模型](https://s2026.conference-schedule.org/presentation/?id=papers_1148&sess=sess102) · [针织物模拟](https://kuiwuchn.github.io/rtstitch.html) |
| 杆、毛发与纤维 | 怎样区分绳子的弯曲和绕自身轴线的扭转？ | [离散弹性杆](https://www.cs.columbia.edu/cg/rods/) · [Cosserat 杆](https://jerryhsu.io/projects/StableCosseratRods/) |
| 液体与自由表面 | 如何追踪自由表面，兼顾大尺度波浪和细小液滴？ | [图形学流体综述](https://link.springer.com/article/10.1007/s41095-023-0368-y) · [多尺度两相流](https://alexey.stomakhin.com/research/unifluids.html) |
| 烟雾、火焰与燃烧 | 如何让火焰随气流卷动，让火势在植被和建筑之间传播？ | [火焰建模](https://graphics.stanford.edu/~henrik/papers/fire/) · [Flamescapes](https://helgewrede.github.io/flamescapes/) |
| 沙、雪与颗粒材料 | 怎样由单颗粒的形状和接触推断整堆沙的力学性质？ | [沙粒数值均质化](https://visualcomputing.ist.ac.at/publications/2025/HomogenizedSand/) |
| 断裂、撕裂与切割 | 裂纹何时出现？分离后如何更新几何和连接关系？ | [脆性断裂](https://jamesobrien.com/papers/Obrien-GMA-1999-08/index.html) · [切割模拟综述](https://doi.org/10.1111/cgf.12528) |
| 传热与相变 | 材料熔化和重新凝固时，温度如何影响运动？ | [相变材料点法](https://disneyanimation.com/publications/augmented-mpm-for-phase-change-and-varied-materials/) |
| 多物理场耦合 | 木块推开水面时，水又如何改变木块的运动？ | [Eurographics 综述与教程](https://multi.physics-simulation.org/) |
| 物理声音合成 | 如何从碰撞和振动中生成与画面同步的声音？ | [Stanford CS 448Z](https://graphics.stanford.edu/courses/cs448z/) |
| 自然与生物现象 | 翅果的几何形状如何影响旋转、下落和传播距离？ | [翅果的仿生设计](https://people.iiis.tsinghua.edu.cn/~taodu/seed/index.html) |

### B 研究问题与挑战

同样是布料穿透，可能是碰撞检测漏掉了接触，也可能是求解器没有充分满足约束。先辨别原因，再比较处理同一问题的不同方法。

#### 碰撞、接触与摩擦

- **高速运动时物体相互穿透**　先查两帧之间是否漏检，再查求解过程能否保持几何可行性。对照[连续碰撞检测（CCD）及其基准](https://continuous-collision-detection.github.io/tight_inclusion/)与[增量势接触（IPC）](https://ipc-sim.github.io/)。
- **接触后应该弹起、贴住还是滑动？**　通过[接触与摩擦课程](https://siggraphcontact.github.io/)比较碰撞恢复、单边约束和摩擦定律。布料、杆件等薄结构还涉及[厚度与自接触](https://ipc-sim.github.io/C-IPC/)。
- **关节链的连接处出现缝隙**　从[关节演示](https://matthias-research.github.io/pages/tenMinutePhysics/25-joints.html)观察误差，再比较自由度表示、约束柔度和[迭代方法](#数值求解与优化)。

#### 材料、边界与耦合

- **压缩后能否恢复原状？**　比较[弹性与塑性](#物理与数学模型)，再看怎样将颗粒或纱线的细观响应转化为宏观材料参数。
- **水面分裂、合并时，哪些连接需要更新？**　区分[多材料界面追踪](https://visualcomputing.ist.ac.at/publications/2024/SDTF/)、材料自身断裂和为改善精度而做的[重网格](https://zferg.us/research/in-timestep-remeshing/)。
- **两种材料适合不同的求解器，如何交换作用力？**　对照[有限元与材料点的显隐式耦合](https://www.physicsbasedanimation.com/2024/07/27/a-dynamic-duo-of-finite-elements-and-material-points/)与[格子玻尔兹曼法（LBM）与 MPM 对空气、水和沙的耦合模拟](https://s2026.conference-schedule.org/presentation/?id=papers_297&sess=sess108)，看界面上交换什么量、何时交换。

#### 输运、精度与视觉细节

- **涡旋消失太快**　先检查速度场的输运误差。比较[流映射对涡旋的保持](https://yuchen-sun-cg.github.io/projects/lfm/)与[小波湍流对细节的补充](https://graphics.stanford.edu/~djames/publication/wavelet-turbulence-for-fluid-simulation/)，区分求解过程中保留的运动和后处理生成的细节。
- **水量越来越少**　分别检查速度场的散度、液面追踪和固壁边界。可从 [SPH 教程](https://sph-tutorial.physics-simulation.org/)的不可压缩性和边界处理两节入手。

#### 刚度、规模与计算效率

- **只有一小块材料很硬，整个求解器却变慢了**　检查线性系统的条件数与迭代次数，阅读[异构子空间校正（HSC）](https://wanghmin.github.io/publication/guo-2026-hsc/)如何处理刚度差异。
- **想更快地预览高分辨率动画**　比较[模型降阶](#降阶自适应与可扩展计算)和[渐进式布料模拟](https://research.adobe.com/publication/progressive-dynamics-for-cloth-and-shell-animation/)，分别考察预览延迟、最终细节和跨分辨率的一致性。
- **怎样验证加速是否成立？**　在相同硬件上跑同一段物理时间，报告误差、步数、每步迭代次数和总耗时。接触问题还要检查穿透与漏检，流体问题可检查体积漂移和涡量衰减。

#### 控制、设计与反问题

- **给定希望出现的形状，怎样反推材料参数？**　[DiffCloth](https://people.csail.mit.edu/liyifei/publication/diffcloth/) 用旋转时裙摆的张角作为设计目标。参见[可微模拟](#可微模拟)中的梯度计算方法。
- **怎样让创作者直接控制模拟？**　[Mixwell](https://dougjam.github.io/mixwell-2026/) 把流体混合做成画笔。[Disney 的模拟制作流程](https://www.disneyanimation.com/process/simulation/)展示了艺术家如何为衣物、毛发和肌肉设定运动效果。

### C 物理模型与计算方法

一块布落到椅背上，可以用**薄壳模型**描述拉伸和弯曲，用**有限元法**离散布面，用**隐式欧拉法**推进时间，在每一步中加入**接触势**，再用**牛顿法**求解。读论文时，可以沿着这条线找出作者改进了哪一环，其他环节能否沿用。

[模型](#物理与数学模型) · [几何表示](#几何与空间表示) · [空间离散](#空间离散与数值框架) · [时间积分](#时间积分与稳定性) · [模拟框架](#数学形式与模拟框架) · [求解器](#数值求解与优化) · [降阶与自适应](#降阶自适应与可扩展计算) · [计算架构](#计算架构与实现) · [可微模拟](#可微模拟)

#### 物理与数学模型

质点弹簧系统直接规定质点之间的作用力。连续介质模型从动量守恒等规律出发，用本构关系描述材料如何响应形变。比较[超弹性材料](https://www.physicsbasedanimation.com/2017/12/14/stable-neo-hookean-flesh-simulation/)与[积雪](#研究地图)时，留意哪些形变会在卸载后恢复，哪些需要作为材料历史保存。

#### 几何与空间表示

欧拉描述在固定位置观察流动，拉格朗日描述跟随材料运动。想追踪水面，可以显式维护一张三角网格，也可以在网格上存储有符号距离，用零等值面表示边界。两种表示在[界面分裂与合并](#材料边界与耦合)时需要的操作很不同。

#### 空间离散与数值框架

- **网格与粒子**　可以用有限差分法或有限体积法在网格上离散流体方程。对照[光滑粒子流体动力学（SPH）](https://sph-tutorial.physics-simulation.org/)，看看没有固定网格时怎样近似密度和压力梯度。
- **有限元与材料点**　有限元法（FEM）用单元内的基函数近似连续场。[材料点法（MPM）](https://alexey.stomakhin.com/research/siggraph2016_mpm.pdf)用粒子携带材料状态，在背景网格上更新运动，适合处理大变形。
- **粒子与网格传递**　回到[水体实验](#三个互动实验)。PIC 用插值后的网格速度更新粒子，FLIP 把网格速度增量加到原粒子速度上。[APIC](https://www.disneyanimation.com/publications/the-affine-particle-in-cell-method/) 还记录局部速度的空间变化。这些传递方案也可以用于 MPM。
- **流体输运**　半拉格朗日法沿速度场回溯，找到流体微团的出发位置。[流映射（Flow Maps）](#输运精度与视觉细节)记录不同时刻的位置对应关系，可用于减少反复插值造成的耗散。

#### 时间积分与稳定性

读[空间与时间离散](https://phys-sim-book.github.io/simulation-with-optimization/discrete-space-and-time/summary.html)时，在同一弹簧系统上逐渐增大步长，比较显式、半隐式和隐式欧拉法得到的振幅和相位。即使计算保持稳定，振动也可能过早消失。多个子系统耦合时，还可以[分别选择显式和隐式更新](#材料边界与耦合)。

#### 数学形式与模拟框架

| 如何表达一步运动 | 读论文时关注什么 |
| --- | --- |
| 位置约束 | 基于位置的动力学（PBD）通过修正位置满足约束。[XPBD](https://mmacklin.com/xpbd.pdf) 如何用柔度描述约束的软硬程度？ |
| 局部投影与全局优化 | [投影动力学（PD）](https://www.physicsbasedanimation.com/2014/06/10/projective-dynamics-fusing-constraint-projections-for-fast-simulation/)如何让局部形变和整体运动协调？哪些量可以预计算？ |
| 单边接触 | 可用互补条件表达间隙与法向接触力的关系。对比 [IPC](#碰撞接触与摩擦)，势垒函数与连续碰撞检测各自解决什么问题？ |

#### 数值求解与优化

- **整体求解**　[投影牛顿法](https://phys-sim-book.github.io/simulation-with-optimization/projected-newton/summary.html)每轮求一个搜索方向。内部的[线性系统](https://phys-sim-book.github.io/special-topics/linear-system/linear_sys.html)若对称正定，可以用预条件共轭梯度法（PCG）求解。两层迭代各有自己的停止条件。
- **分块求解**　[顶点分块下降法（VBD，2024）](https://ankachan.github.io/Projects/VertexBlockDescent/index.html) 每次更新一个顶点的自由度。[AVBD（2025）](https://graphics.cs.utah.edu/research/projects/avbd/) 引入增广拉格朗日方法处理硬约束。

#### 降阶、自适应与可扩展计算

[模型降阶](https://viterbi-web.usc.edu/~jbarbic/femdefo/barbic-courseNotes-modelReduction.pdf)用少量基函数描述主要形变。自适应方法把更多自由度分配给褶皱或接触区。[多层 Schwarz 预条件器](https://www.physicsbasedanimation.com/2022/06/08/a-gpu-based-multilevel-additive-schwarz-preconditioner-for-cloth-and-deformable-body-simulation/)则保留原方程，通过结合局部和粗层求解减少迭代次数。

#### 计算架构与实现

把同一个算法搬到 GPU 上，要考虑哪些单元能同时更新、哪些写入会冲突，以及是否需要显式组装稀疏矩阵。可以从 [GAMES401](https://games-cn.org/games401/) 的并行实现入手，再看 [SymX](https://vci.rwth-aachen.de/publication/0596/) 如何将能量表达式转成计算代码。

#### 可微模拟

在[裙摆设计](#控制设计与反问题)中，优化器需要知道材料参数变化一点，裙摆角度会改变多少。[DiffPD](https://diffpd.csail.mit.edu/) 利用投影动力学的结构计算梯度，[DiffTaichi](https://yuanming.taichi.graphics/publication/2020-difftaichi/) 展示如何对模拟程序自动求导。只用物理模型和梯度优化就可以处理这类反问题。

### D 数据驱动与学习型模拟

**模拟器的哪一步交给了学习算法？** 同样是布料动画，有的工作从纱线的变形中学习面料的力学响应，有的工作保留原有的材料模型，学习怎样更快地求解。

| 学习对象 | 在模拟器里的作用 | 代表工作 |
| --- | --- | --- |
| 材料模型 | 从纱线级模拟提取整块布料的力学响应 | [纱线级布料的神经辅助均质化（2024）](https://wanghmin.github.io/publication/feng-2024-nah/) |
| 运动预测 | 用回归森林预测流体粒子的加速度 | [数据驱动流体模拟（2015）](https://cgl.ethz.ch/publications/papers/paperJeo15a.php) |
| 状态表示与降阶 | 学习一组描述物体变形的基，再在低维空间中做弹性模拟 | [Simplicits（2024）](https://research.nvidia.com/publication/2024-07_simplicits-mesh-free-geometry-agnostic-elastic-simulation) |
| 流场表示与混合求解 | 用神经场表示速度，用蒙特卡洛方法求解压力 | [Neural Monte Carlo Fluid Simulation（2024）](https://pranav-jain.github.io/projects/nmcfs/index.html) |
| 迭代求解 | 学习每次迭代的顶点更新，逐步降低隐式欧拉的增量势 | [NeDO（2026，作者公开稿）](https://zhoujingyu.com/nedo/) |

比较这些方法时，除了看单帧效果，还要看长时间运行的误差、对新材料和新边界条件的适应性，以及计入数据生成和训练后的总成本。

### 近期研究进展

以下选读围绕 2024–2026 年的几组工作展开。每组都可以回到研究地图，看看同一问题还有哪些解法。

| 研究问题 | 对照阅读 |
| --- | --- |
| [布料褶皱](#a-物理系统与现象)需要多少自由度？ | 对照[渐进式布料模拟](#刚度规模与计算效率)与 [B 样条有限元](https://simulation-intelligence.github.io/BS-Cloth/)，比较逐步细化网格和提高单元近似阶数对细节的影响。 |
| [密集接触](#碰撞接触与摩擦)时怎样减少迭代？ | 从 IPC 读到[无势垒接触方法](https://simulation-intelligence.github.io/barrier-free/)，关注非穿透约束的处理方式如何影响每一步的求解难度。 |
| [材料点法](#空间离散与数值框架)的开销来自哪里？ | [Mixed MPM](https://research.nvidia.com/labs/prl/mixed_mpm/) 比较速度与应力的不同离散组合。[MPM Lite](https://mpmlite.github.io/) 在背景网格的固定位置做数值积分，减少求解阶段对粒子数量的依赖。 |
| [流体细节](#输运精度与视觉细节)如何保留？ | 对照流映射与 [Gaussian Fluids](https://xjr01.github.io/GaussianFluids/)。前者追踪流体微团的运动，后者用高斯函数的加权和表示连续速度场。 |

按会议浏览 Christopher Batty 整理的 2026 年物理动画论文选目 · [Eurographics](https://www.physicsbasedanimation.com/2026/05/29/eurographics-2026/) · [SIGGRAPH](https://www.physicsbasedanimation.com/2026/05/29/siggraph-2026/) · [SCA](https://www.physicsbasedanimation.com/2026/07/01/sca-2026/) · [SIGGRAPH Asia](https://www.physicsbasedanimation.com/2026/09/08/siggraph-asia-2026/)

## 资源索引

[课程与综述](#课程与综述) · [代码与工具](#代码与工具) · [学术社区](#学术社区)

### 课程与综述

| 想查的内容 | 推荐入口 |
| --- | --- |
| 中文课程 | [GAMES103 · 基于物理的计算机动画入门](https://games-cn.org/games103/) · [GAMES201 · 高级物理引擎实战指南](https://games-cn.org/games201/) · [GAMES401 · PeriDyno 物理仿真编程与实践](https://games-cn.org/games401/) |
| 系统教材与讲义 | [An Introduction to Physics-Based Animation](https://cal.cs.umbc.edu/Courses/PhysicsBasedAnimation/) · [Physics-Based Simulation](https://phys-sim-book.github.io/) · [共轭梯度法讲义](https://www.cs.cmu.edu/~quake-papers/painless-conjugate-gradient.pdf) |
| 按课次找论文 | [Stanford CS 348C](https://graphics.stanford.edu/courses/cs348c/) · [CMU 15-769](https://www.cs.cmu.edu/~15769-f23/) · [Cornell CS 5643](https://www.cs.cornell.edu/courses/cs5643/2015sp/) |
| 专题综述与教程 | [刚体](https://animation.rwth-aachen.de/publication/0525/) · [有限元](https://viterbi-web.usc.edu/~jbarbic/femdefo/) · [接触与摩擦](https://siggraphcontact.github.io/) · [流体](https://link.springer.com/article/10.1007/s41095-023-0368-y) · [多物理场耦合](https://multi.physics-simulation.org/) |

### 代码与工具

| 用途 | 项目 |
| --- | --- |
| 对照论文阅读模拟器实现 | [PositionBasedDynamics](https://github.com/InteractiveComputerGraphics/PositionBasedDynamics) · [SPlisHSPlasH](https://github.com/InteractiveComputerGraphics/SPlisHSPlasH) · [Stark](https://github.com/InteractiveComputerGraphics/stark) |
| 在应用里接入物理引擎 | [Box2D](https://box2d.org/) · [Bullet](https://github.com/bulletphysics/bullet3) |
| 编写并行计算程序 | [Taichi](https://www.taichi-lang.org/) · [NVIDIA Warp](https://nvidia.github.io/warp/) |
| 处理网格与稀疏体数据 | [libigl](https://libigl.github.io/) · [OpenVDB](https://www.openvdb.org/) |
| 实现矩阵运算与稀疏求解 | [Eigen](https://libeigen.gitlab.io/) · [SuiteSparse](https://github.com/DrTimothyAldenDavis/SuiteSparse) |
| 搭建场景、制作动画与特效 | [Blender](https://www.blender.org/) · [Houdini](https://www.sidefx.com/products/houdini/) |

想了解论文代码能否顺利运行，可以查阅 [Code Replicability in Computer Graphics](https://replicability.graphics/) 对部分 SIGGRAPH 论文的编译与运行记录。

### 学术社区

#### 研究者与团队

- **固体、布料与接触**　[王华民](https://wanghmin.github.io/) · [李旻辰](https://www.cs.cmu.edu/~minchenl/) · [Utah Graphics Lab](https://graphics.cs.utah.edu/)
- **流体、颗粒与连续介质**　[蒋陈凡夫](https://www.math.ucla.edu/~cffjiang/) · [Christopher Batty](https://cs.uwaterloo.ca/~c2batty/) · [ISTA Visual Computing](https://visualcomputing.ist.ac.at/)
- **物理动画与声音**　[Doug James](https://graphics.stanford.edu/~djames/) · [Stanford Computer Graphics Laboratory](https://graphics.stanford.edu/)

#### 跟踪论文、课程与综述

- **按主题浏览**　[Physics-Based Animation](https://www.physicsbasedanimation.com/) 汇集物理动画论文。[GAMES](https://games-cn.org/) 提供中文课程和学术报告。
- **按会议查找**　从 [SIGGRAPH 与 SIGGRAPH Asia](https://www.siggraph.org/siggraph-events/conferences/)、[SCA](https://computeranimation.org/) 和 [Eurographics](https://www.eg.org/wp/eg-events/eurographics-annual-conference/) 入手。查往届论文和项目页可以用 [Ke-Sen Huang 的图形学论文索引](https://kesen.realtimerendering.com/)。
- **按出版物跟进**　关注 ACM Transactions on Graphics（TOG）、[Computer Graphics Forum（CGF）](https://onlinelibrary.wiley.com/journal/14678659) 和 Proceedings of the ACM on Computer Graphics and Interactive Techniques（PACMCGIT）。进入新方向时，优先找 Eurographics 的专题综述（STAR）和 SIGGRAPH 的课程讲义。

## 参与贡献

欢迎通过 [Issue](https://github.com/Housz/awesome-simulation/issues) 或 Pull Request 补充资源、修正链接。推荐论文时，请附上原文或项目页，并用一句话说明它解决了什么模拟问题。有公开代码、数据或演示也欢迎一起附上。

本仓库以图形学社区的物理模拟研究为主。来自计算力学、机器人学和机器学习的工作，优先收录可直接用于图形学模拟的模型、算法和实现。跨主题的论文按主要贡献归类，其他位置可引用对应章节。

感谢 [@Xayah](https://www.zhihu.com/people/f85784fe67a5105f265aed3a791f2c8d)、[@胡虎互护呼](https://www.zhihu.com/people/81508c1d5969bb797f8e3f9c94acf68b) 和 [@Minchen Li](https://www.zhihu.com/people/9f3ee58deeb19551bd92d9591e4503d7) 对本仓库的补充。
