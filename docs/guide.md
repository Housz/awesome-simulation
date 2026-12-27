# 学习指南

[English](en/guide.md) · [首页](../README.md) · [研究地图](../README.md#研究地图) · [资源索引](../README.md#资源索引) · [研究者与团队](people.md)

[快速上手](#快速上手) · [学习路线与专题选择](#学习路线与专题选择) · [分专题实验](#分专题实验) · [数学与力学基础](#数学与力学基础) · [编程与论文复现](#编程与论文复现) · [误差定位](#误差定位)

## 快速上手

以下演示来自 Matthias Müller 的 [Ten Minute Physics](https://matthias-research.github.io/pages/tenMinutePhysics/index.html)，可直接在浏览器运行。每次只改一个参数，先记录预期，再对照运动结果。

| 实验 | 操作 | 观察与解释 |
| --- | --- | --- |
| [刚体运动](https://matthias-research.github.io/pages/tenMinutePhysics/22-rigidBodies.html) | 固定场景，调整 Time step size，重新开始 | 比较相同模拟时刻的姿态。步长会改变积分误差，画面刷新率是另一个量。 |
| [布料折叠](https://matthias-research.github.io/pages/tenMinutePhysics/15-selfCollision.html) | 切换 Handle collisions，保持弯曲柔度不变 | 观察多层布的穿越与堆叠。弯曲刚度和非穿透条件作用在不同的自由度关系上。 |
| [水体晃动](https://matthias-research.github.io/pages/tenMinutePhysics/18-flip.html) | 打开 Particles 和 Grid，在 PIC 与 FLIP 两端分别运行 | 比较波动衰减和粒子噪声。两种传递规则从同一网格提取不同信息。 |

### 第一个程序

**一维弹簧**　质量 $m=1$，刚度 $k=4$，位移从平衡位置量起。初值 $x(0)=1$、$v(0)=0$，无重力、无阻尼。解析解 $x(t)=\cos(2t)$，周期 $\pi$，总机械能 $E=2$。

```python
from math import cos

for steps in (50, 100, 200, 400):
    h = 1.0 / steps
    x, v = 1.0, 0.0
    for _ in range(steps):
        v -= h * 4.0 * x
        x += h * v
    print(steps, abs(x - cos(2.0)), 0.5 * v**2 + 2.0 * x**2)
```

| 辛欧拉法，先更新速度 | 50 步 | 100 步 | 200 步 | 400 步 |
| --- | ---: | ---: | ---: | ---: |
| $t=1$ 时的位移绝对误差 | 0.018310 | 0.009124 | 0.004554 | 0.002275 |
| $t=1$ 时的机械能 | 2.031608 | 2.015468 | 2.007651 | 2.003805 |

1. **步长**　比较相邻两列的位移误差比。再延长到十个周期，比较相位偏移和能量波动。
2. **更新顺序**　保存旧速度，用旧速度更新位置，得到显式欧拉。对同一初值比较两种方法的相图。
3. **弹簧网格**　按 [GAMES103](https://games-cn.org/games103/) 的质点弹簧练习连接布面，固定两角，加入重力与球形障碍。记录最大相对伸长与最小间距。
4. **网格流体**　在 [二维欧拉网格实验](https://matthias-research.github.io/pages/tenMinutePhysics/17-fluidSim.html) 中分别记录对流前后的速度峰值和压力投影前后的散度。

**延伸**　[时间积分与稳定性](integration.md#时间积分与稳定性) · [碰撞检测与接触响应](contact.md#碰撞检测与接触响应) · [粒子与网格传递](fluids.md#粒子与网格传递)

## 学习路线与专题选择

| 路线 | 先修内容 | 主要资料 | 阶段成果 |
| --- | --- | --- | --- |
| 基于物理的动画 | 向量、矩阵、基础编程 | [GAMES103](https://games-cn.org/games103/)、[Bargteil 与 Shinar 入门讲义](https://cal.cs.umbc.edu/Courses/PhysicsBasedAnimation/) | 完成含重力、碰撞与阻尼的时间步 |
| 固体与接触 | 能量、梯度、稀疏矩阵 | [Physics-Based Simulation](https://phys-sim-book.github.io/)、[三维有限元课程](https://viterbi-web.usc.edu/~jbarbic/femdefo/) | 从单个单元扩展到带接触的弹性体 |
| 液体与烟雾 | 向量微积分、偏微分方程 | [Bridson 与 Müller-Fischer 讲义](https://www.cs.ubc.ca/~rbridson/fluidsimulation/)、[流体动画教材](https://www.routledge.com/Fluid-Simulation-for-Computer-Graphics-Second-Edition/Bridson/p/book/9781482232837)、[GAMES201](https://games-cn.org/games201/) | 比较网格投影、粒子输运与自由表面处理 |
| 数值求解与并行 | 迭代法、稀疏代数、并行编程 | [共轭梯度讲义](https://www.cs.cmu.edu/~quake-papers/painless-conjugate-gradient.pdf)、[GAMES401](https://games-cn.org/games401/) | 在给定误差容限下分解组装、求解和数据传输耗时 |
| 研究复现 | 至少一种模拟器的完整实现 | [CMU 15-763](https://www.cs.cmu.edu/~15763-s26/)、[Stanford CS 348C](https://graphics.stanford.edu/courses/cs348c/)、[编程与论文复现](#编程与论文复现) | 复现实验、方法比较、失效条件说明 |

### 从课程进入研究

| 已掌握的模型 | 后续专题 | 比较问题 |
| --- | --- | --- |
| 质点弹簧 | [布料、薄壳、杆与毛发](cloth.md)、[约束、投影与优化框架](integration.md#约束投影与优化框架) | 力、能量和位置约束的对应条件 |
| 四面体弹性体 | [有限元法（FEM）](solids.md#有限元法fem)、[增量势接触（IPC）](contact.md#增量势接触ipc) | 本构、单元离散、接触条件和非线性求解 |
| 网格烟雾 | [烟雾与燃烧](fluids.md#烟雾与燃烧)、[对流与数值耗散](fluids.md#对流与数值耗散)、[流映射（Flow Maps）](fluids.md#流映射flow-maps) | 压力投影误差与输运耗散 |
| 粒子水体 | [光滑粒子流体动力学（SPH）](sph.md)、[粒子与网格传递](fluids.md#粒子与网格传递)、[材料点法（MPM）](mpm.md#材料点法mpm) | 粒子状态、邻域求和、背景网格与传递误差 |

配套阅读　[教材与综述](literature.md#教材与综述) · [专题课程与讲座](courses.md#专题课程与讲座)

### 分专题实验

| 系统 | 起点与资料 | 只改变一项 | 记录量 |
| --- | --- | --- | --- |
| [刚体与多体](rigid.md) | [MuJoCo](https://mujoco.org/) 的单摆、双摆 | 改变初始摆角 | 关节误差、支点反力、机械能 |
| [变形体](solids.md) | [Solid Simulation Tutorial](https://github.com/phys-sim-book/solid-sim-tutorial) 的三角形、四面体 | 叠加整体刚体转动 | 客观材料的应变能变化、内力方向 |
| [布料与杆](cloth.md) | [PositionBasedDynamics](https://github.com/InteractiveComputerGraphics/PositionBasedDynamics) 悬布、[DisMech](https://github.com/structurescomp/dismech-rods) 悬臂杆 | 加密离散，保持物理尺寸与材料 | 自重挠度、折痕宽度、扭角 |
| [流体](fluids.md) | [Bridson 与 Müller-Fischer 讲义](https://www.cs.ubc.ca/~rbridson/fluidsimulation/)、[Fluid Engine Dev / Jet](https://github.com/doyubkim/fluid-engine-dev) | 更换速度输运格式 | 涡量、动能、液体体积 |
| [SPH](sph.md) | [SPlisHSPlasH](https://github.com/InteractiveComputerGraphics/SPlisHSPlasH) 的静水柱 | 逐步收紧压力求解容限 | 密度误差、压力剖面、迭代数 |
| [MPM 与颗粒](mpm.md) | [Taichi MPM](https://github.com/yuanming-hu/taichi_mpm) 平移块、沙堆 | 改变每格粒子数 | 跨格应力波动、堆积角 |
| [多物理场](coupling.md) | [libWetHair](https://github.com/raymondyfei/libWetHair)、[libWetCloth](https://github.com/raymondyfei/libwetcloth) | 开关液体向结构的反馈 | 吸液质量、挠度、滴落时刻 |
| [地形与植被](terrain.md) | [Fastscape](https://github.com/fastscape-lem/fastscape) 河床、[L-Py](https://github.com/openalea/lpy) 枝条 | 分别改变抬升率或分枝角 | 纵剖面、汇水面积、冠幅 |
| [物理声音](sound.md) | [BubbleGym](https://github.com/stanford-gfxsim/BubbleGym) 单气泡 | 改变等效半径 | 基频、频谱峰值与半径的关系 |
| [角色运动](characters.md) | [DeepMimic](https://github.com/xbpeng/DeepMimic)、[ProtoMotions 实验文档](https://nvlabs.github.io/ProtoMotions/user_guide/experiments.html) | 改变外力扰动幅值 | 跟踪误差、跌倒率、恢复时间 |

| 研究问题 | 计算任务与资料 | 对照方式 |
| --- | --- | --- |
| [物理建模与离散](models.md) | [Physics-Based Simulation](https://phys-sim-book.github.io/) 的弹性势能与应力 | 施加常应变，比较单元解析值与积分值 |
| [时间积分与约束](integration.md) | [PBD 教程](https://www.animation.rwth-aachen.de/publication/0553/)、[PositionBasedDynamics](https://github.com/InteractiveComputerGraphics/PositionBasedDynamics) 的约束链 | 分开扫描时间步、子步数和每步迭代数，记录末端位置与约束残差 |
| [数值求解](solvers.md) | [共轭梯度讲义](https://www.cs.cmu.edu/~quake-papers/painless-conjugate-gradient.pdf)、[SuiteSparse 矩阵集](https://sparse.tamu.edu/) | 选对称正定系统与固定右端项，比较预条件前后的相对残差、构建和迭代时间 |
| [碰撞与接触](contact.md) | [Tight Inclusion](https://continuous-collision-detection.github.io/tight_inclusion/)、[IPC Toolkit](https://github.com/ipc-sim/ipc-toolkit) | 点面、边边掠过与退化输入，比较最早碰撞时间、漏检和保守提前量 |
| [反问题](inverse.md) | [DiffPD](https://github.com/mit-gfx/diff_pd_public) 的轨迹拟合 | 用已知刚度产生数据，加噪后反演，比较参数偏差与留出轨迹误差 |
| [学习型模拟](learning.md) | [MeshGraphNets](https://github.com/google-deepmind/deepmind-research/tree/master/meshgraphnets) 的布料或流场 | 用真实状态启动与递归预测两种方式测试，按预测时长绘制误差 |

## 数学与力学基础

| 知识 | 对应计算 | 核心资料 |
| --- | --- | --- |
| 向量、矩阵与分解 | 旋转、局部坐标、奇异值分解、极分解 | [线性代数的本质](https://www.bilibili.com/video/BV1ys411472E?spm_id_from=333.999.0.0)、[Kavan 科学计算](https://www.youtube.com/watch?v=Ikl1wnwIOmM&list=PL_a9tY9IhJuPDEDq97tq0uKXpsTZYBIXe) |
| 微分与优化 | 力与能量梯度、切线刚度、约束雅可比 | [Boyd 与 Vandenberghe](https://web.stanford.edu/~boyd/cvxbook/)、[矩阵求导笔记](https://zhuanlan.zhihu.com/p/24709748) |
| 常微分方程 | 初值问题、稳定域、局部与全局误差 | [微分方程和粒子系统讲义](https://www.cs.cmu.edu/~baraff/sigcourse/index.html)、[数值分析](https://www.bilibili.com/video/BV18741177td) |
| 刚体力学 | 位姿、惯性张量、广义坐标、关节约束 | [图形学刚体综述](https://animation.rwth-aachen.de/publication/0525/)、[Featherstone](https://link.springer.com/book/10.1007/978-1-4899-7560-7) |
| 连续介质 | 形变梯度、应力、守恒律与本构 | [有限元教程](https://viterbi-web.usc.edu/~jbarbic/femdefo/)、[材料点法课程](https://alexey.stomakhin.com/research/siggraph2016_mpm.pdf) |
| 场与偏微分方程 | 梯度、散度、通量、压力泊松方程 | [流体讲义](https://www.cs.ubc.ca/~rbridson/fluidsimulation/)、[数值分析进阶](https://www.bilibili.com/video/BV1T4411D7x5) |
| 数值线性代数 | 正定性、条件数、预条件、迭代停止准则 | [Shewchuk](https://www.cs.cmu.edu/~quake-papers/painless-conjugate-gradient.pdf)、[Saad](https://epubs.siam.org/doi/book/10.1137/1.9780898718003)、[多重网格教程](https://epubs.siam.org/doi/10.1137/1.9780898719505) |
| 几何与曲面 | 离散微分算子、曲率、切向量场 | [Crane · Discrete Differential Geometry](https://www.cs.cmu.edu/~kmcrane/Projects/DDG/) |
| 控制与动力学 | 状态空间、反馈、轨迹优化 | [Tedrake · Underactuated Robotics](https://underactuated.mit.edu/) |
| 概率与学习 | 训练分布、损失、抽样与推广 | [Physics-Based Deep Learning](https://physicsbaseddeeplearning.org/)、[ADL4P](https://tum-pbs.github.io/ADL4P/) |

### 离散化后的共同结构

| 计算 | 变量与条件 | 可单独核对的关系 |
| --- | --- | --- |
| 保守内力 | 构型 $q$，势能 $E$ | $f=-\nabla E$，力与势能方向导数符号相反 |
| 隐式欧拉 | 常质量矩阵 $M$，仅有势力，预测位置 $y=q_n+h v_n$ | $M(q_{n+1}-y)/h^2+\nabla E(q_{n+1})=0$ |
| 等式约束 | $C(q)=0$，雅可比 $J$，无显式时间依赖 | 连续时间的切向速度满足 $Jv=0$ |
| 单边接触 | 间隙 $g$，压缩方向法向力 $\lambda$，理想硬接触 | $g\geq 0$，$\lambda\geq 0$，$g\lambda=0$ |
| 压力投影 | 预测速度、压力、壁面法向速度 | 投影后流场散度与边界通量，纯 Neumann 系统的相容性与常数零空间 |
| 隐式微分 | 残差 $R(u,p)=0$，解分支光滑，$R_u$ 可逆 | $R_u \,\mathrm{d}u/\mathrm{d}p=-R_p$，与收敛解的扰动比较 |

关联专题　[物理建模与几何表示](models.md#物理建模与几何表示) · [时间积分与稳定性](integration.md#时间积分与稳定性) · [数值求解与优化](solvers.md#数值求解与优化) · [参考书目](literature.md#数学与科学计算)

## 编程与论文复现

### 基准场景

| 场景 | 受控变量 | 主要检验量 | 参考实现或资料 |
| --- | --- | --- | --- |
| 单自由度弹簧 | 质量、刚度、步长、阻尼 | 周期误差、振幅衰减、能量漂移 | [离散时空](https://phys-sim-book.github.io/simulation-with-optimization/discrete-space-and-time/summary.html) |
| 四面体拉伸 | 材料参数、边界、单元质量 | 应变能、受力、梯度差分误差 | [Solid Simulation Tutorial](https://github.com/phys-sim-book/solid-sim-tutorial) |
| 布料堆叠 | 厚度、摩擦、时间步、初始间距 | 最小间距、穿透、拉伸误差、耗时 | [IPC](https://github.com/ipc-sim/IPC)、[PositionBasedDynamics](https://github.com/InteractiveComputerGraphics/PositionBasedDynamics) |
| 水柱坍塌 | 分辨率、重力、边界条件 | 前沿位置、密度误差、体积变化 | [SPlisHSPlasH](https://github.com/InteractiveComputerGraphics/SPlisHSPlasH)、[Fluid Engine Dev](https://github.com/doyubkim/fluid-engine-dev) |
| 涡旋输运 | 速度场、网格、时间步 | 轮廓误差、涡量与动能衰减 | [BiMocq²](https://github.com/ziyinq/Bimocq)、[Particle Flow Maps](https://github.com/pfm-gatech/particle-flow-maps) |
| 刚体滑块 | 斜面角、静摩擦系数、初速 | 静止临界角、切向漂移 | [Box2D 求解示例](https://box2d.org/posts/2024/02/solver2d/)、[MuJoCo](https://mujoco.org/) |
| 单液滴 | 三维半径、表面张力系数 | 静止球滴内外压差、寄生流速 | [表面张力与润湿](fluids.md#表面张力与润湿) |
| 流固作用 | 入口条件、固体参数、界面时间步 | 尖端位移与升阻力曲线 | [Turek–Hron 基准](https://doi.org/10.1007/3-540-34596-5_15) |
| 参考动作 | 帧率、骨架比例、坐标约定 | 关节角、足端速度、接触时段 | [AMASS](https://amass.is.tue.mpg.de/) |
| 长期流场预测 | 网格、边界、训练和测试轨迹 | 各频段误差、质量漂移 | [PDEBench](https://github.com/pdebench/PDEBench) |

### 误差定位

| 现象 | 隔离试验 | 检查量 |
| --- | --- | --- |
| 自由落体轨迹偏移 | 关闭接触与内力，固定物理终止时间 | 单位、重力方向、帧间隔与子步长 |
| 网格加密后材料变硬 | 固定几何尺寸、厚度、密度与连续材料参数 | 总质量、单元积分权重、近不可压缩锁定 |
| 减小时间步后结果不变 | 固定离散并收紧求解容限，再分别细化时间和空间 | 残差平台、误差阶、参考解精度 |
| 接触抖动或穿透 | 单独重放碰撞对和相对轨迹 | 初始可行性、厚度约定、接触法线、步长截断 |
| 梯度偏差 | 选单位方向 $d$，扫描扰动 $\epsilon$ | 比较 $\nabla L^\top d$ 与 $[L(p+\epsilon d)-L(p-\epsilon d)]/(2\epsilon)$，标记接触集切换 |
| 预测误差骤增 | 按完整场景划分训练与测试集，固定初始状态 | 数据泄漏、滚动漂移、越界材料参数 |

**收敛阶**　有参考解且同一误差范数下，步长从 $h$ 减半时的观测阶为 $\log_2(e_h/e_{h/2})$。固定其他误差源，至少用三档分辨率比较相邻估计。

### 复现记录

- **来源**　论文、代码版本、数据来源、许可、依赖和构建选项。
- **离散设置**　单位、物理参数、初边值、自由度、时间步、收敛容限与随机种子。
- **结果**　参考数据、定义明确的误差、轨迹或统计量、失效案例。数值收敛、实验一致性与视觉效果分别报告。
- **性能**　同一段模拟时间内的总耗时、峰值内存、预处理与逐步开销。GPU 计时包含必要同步，并区分数据传输和内核执行。
- **可比性**　更换求解器时尽量固定离散系统。更换物理模型时使用共同的可观测量。学习方法额外报告数据、训练及分布外误差。

[Code Replicability in Computer Graphics](https://github.com/GraphicsReplicability/replicability.graphics)  · [论文附录与复查数据](https://github.com/GraphicsReplicability/sig20-paper-supplementary-materials) · [实验数据与算例](software.md#专题实现与实验数据)

相关目录　[精度、稳定性与计算性能](models.md#精度稳定性与计算性能) · [代码、引擎与工具](software.md) · [数据驱动与学习型模拟](learning.md)
