# 学习指南

[首页](../../README.md)

[三个交互实验](quick.md) · [基础知识](foundations.md) · [编程与复现](practice.md) · [课程目录](../resources/courses.md)

## 学习路线

| 路线 | 先修内容 | 主要资料 | 阶段成果 |
| --- | --- | --- | --- |
| 基于物理的动画 | 向量、矩阵、基础编程 | [GAMES103](https://games-cn.org/games103/)、[Bargteil 与 Shinar 入门讲义](https://cal.cs.umbc.edu/Courses/PhysicsBasedAnimation/) | 完成含重力、碰撞与阻尼的时间步 |
| 固体与接触 | 能量、梯度、稀疏矩阵 | [Physics-Based Simulation](https://phys-sim-book.github.io/)、[三维有限元课程](https://viterbi-web.usc.edu/~jbarbic/femdefo/) | 从单个单元扩展到带接触的弹性体 |
| 液体与烟雾 | 向量微积分、偏微分方程 | [Bridson 与 Müller-Fischer 讲义](https://www.cs.ubc.ca/~rbridson/fluidsimulation/)、[GAMES201](https://games-cn.org/games201/) | 比较网格投影、粒子输运与自由表面处理 |
| 数值求解与并行 | 迭代法、稀疏代数、并行编程 | [共轭梯度讲义](https://www.cs.cmu.edu/~quake-papers/painless-conjugate-gradient.pdf)、[GAMES401](https://games-cn.org/games401/) | 在给定误差容限下分解组装、求解和数据传输耗时 |
| 研究复现 | 至少一种模拟器的完整实现 | [CMU 15-763](https://www.cs.cmu.edu/~15763-s26/)、[Stanford CS 348C](https://graphics.stanford.edu/courses/cs348c/)、[编程与论文复现](practice.md) | 复现实验、方法比较、失效条件说明 |

## 从课程进入研究

| 已掌握的模型 | 后续专题 | 典型分歧 |
| --- | --- | --- |
| 质点弹簧 | [布料、薄壳、杆与毛发](../map/systems/cloth-and-rods.md)、[约束、投影与优化框架](../map/methods/constraints.md) | 力、能量和位置约束的对应条件 |
| 四面体弹性体 | [有限元法（FEM）](../map/methods/fem.md)、[增量势接触（IPC）](../map/methods/ipc.md) | 本构、单元离散、接触条件和非线性求解 |
| 网格烟雾 | [液体、烟雾与火焰](../map/systems/fluids.md)、[流映射（Flow Maps）](../map/methods/flow-maps.md) | 压力投影误差与输运耗散 |
| 粒子水体 | [光滑粒子流体动力学（SPH）](../map/methods/sph.md)、[粒子与网格传递](../map/methods/particle-grid.md)、[材料点法（MPM）](../map/methods/mpm.md) | 粒子状态、邻域求和、背景网格与传递误差 |

配套资料收录于[教材与综述](../resources/books.md)与[专题课程与讲座](../resources/lectures.md)。
