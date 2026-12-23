# Awesome Simulation

**计算机图形学中的物理模拟与动画** · Physics-Based Simulation and Animation

收录计算机图形学中基于物理的建模、数值方法与动画实现，涵盖固体、流体、多物理场以及物理声音和角色运动。

[学习指南](docs/guide/README.md) · [研究地图](docs/map/README.md) · [资源索引](docs/resources/README.md) · [收录与贡献](CONTRIBUTING.md) · [English · 旧版](README_EN.md)

## 学习指南

[快速上手](docs/guide/quick.md) · [数学与力学基础](docs/guide/foundations.md) · [实现与复现](docs/guide/practice.md)

| 基础资料 | 覆盖内容 |
| --- | --- |
| 王华民 · [GAMES103 基于物理的计算机动画入门](https://games-cn.org/games103/) | 刚体、弹簧系统、有限元、流体与编程作业 |
| Witkin、Baraff · [Physically Based Modeling](https://www.cs.cmu.edu/~baraff/sigcourse/index.html) | 微分方程、粒子系统、约束与刚体动力学 |
| Li、Jiang 等 · [Physics-Based Simulation](https://phys-sim-book.github.io/) | 能量、离散化、接触、材料点法与代码实现 |
| Bridson、Müller-Fischer · [Fluid Simulation for Computer Animation](https://www.cs.ubc.ca/~rbridson/fluidsimulation/) | 不可压缩流体、输运、压力投影与自由表面 |

## 研究地图

[交叉索引](docs/map/README.md)关联物理系统、研究问题和计算方法。数据驱动与学习型模拟单列为交叉专题。

| 视角 | 收录范围 |
| --- | --- |
| [物理系统与现象](docs/map/systems/README.md) | [刚体](docs/map/systems/rigid.md) · [固体与断裂](docs/map/systems/solids.md) · [布料与毛发](docs/map/systems/cloth-and-rods.md) · [流体与燃烧](docs/map/systems/fluids.md) · [颗粒](docs/map/systems/grains.md) · [多物理场](docs/map/systems/coupled.md) · [声音](docs/map/systems/sound.md) · [角色](docs/map/systems/characters.md) |
| [研究问题与挑战](docs/map/problems/README.md) | [碰撞与摩擦](docs/map/problems/contact.md) · [界面与拓扑](docs/map/problems/interfaces.md) · [精度与性能](docs/map/problems/quality.md) · [控制与反问题](docs/map/problems/inverse.md) |
| [物理模型与计算方法](docs/map/methods/README.md) | [建模与表示](docs/map/methods/models.md) · [离散与输运](docs/map/methods/README.md#空间离散与输运) · [时间积分](docs/map/methods/time-integration.md) · [约束与优化](docs/map/methods/constraints.md) · [求解器](docs/map/methods/solvers.md) · [降阶与并行](docs/map/methods/scalability.md) |
| [数据驱动与学习型模拟](docs/map/learning.md) | 材料识别、状态表示、演化预测与混合求解 |

**专题直达**　[FEM](docs/map/methods/fem.md) · [SPH](docs/map/methods/sph.md) · [PIC / FLIP / APIC](docs/map/methods/particle-grid.md) · [MPM](docs/map/methods/mpm.md) · [Flow Maps](docs/map/methods/flow-maps.md) · [PBD / XPBD / PD](docs/map/methods/constraints.md) · [IPC](docs/map/methods/ipc.md) · [可微模拟](docs/map/methods/differentiable.md)

## 资源索引

| 类别 | 目录 |
| --- | --- |
| 教学与文献 | [课程与公开课](docs/resources/courses.md) · [教材与综述](docs/resources/books.md) · [专题课程与讲座](docs/resources/lectures.md) |
| 软件与复现 | [代码、引擎与工具](docs/resources/software.md) · [复现记录规范](docs/guide/practice.md#复现记录) |
| 学术社区 | [研究者与团队](docs/resources/people.md) · [会议、期刊与检索](docs/resources/venues.md) |

[原版中文资料汇编](https://github.com/Housz/awesome-simulation/blob/a5d7003d1ace87a3d35340826f194caaede53bc6/README.md) · [问题反馈](https://github.com/Housz/awesome-simulation/issues)

感谢 [@Xayah](https://www.zhihu.com/people/f85784fe67a5105f265aed3a791f2c8d)、[@胡虎互护呼](https://www.zhihu.com/people/81508c1d5969bb797f8e3f9c94acf68b) 和 [@Minchen Li](https://www.zhihu.com/people/9f3ee58deeb19551bd92d9591e4503d7) 对本仓库的补充。
