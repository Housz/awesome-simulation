# Awesome Simulation

**计算机图形学中的物理模拟与动画** · Physics-Based Simulation and Animation

[学习指南](#学习指南) · [研究地图](#研究地图) · [资源索引](#资源索引) · [研究者与团队](docs/people.md) · [English](README_EN.md)

| 入口 | 专题文档 |
| --- | --- |
| 学习与复现 | [学习指南](docs/guide.md) · [课程与讲座](docs/courses.md) |
| 固体与结构 | [刚体与多体](docs/rigid.md) · [变形体与有限元](docs/solids.md) · [布料、薄壳、杆与毛发](docs/cloth.md) |
| 流体与材料 | [流体模拟与动画](docs/fluids.md) · [SPH](docs/sph.md) · [材料点法与颗粒材料](docs/mpm.md) · [多物理场耦合与界面](docs/coupling.md) |
| 自然现象与动画 | [地形与植被](docs/terrain.md) · [物理声音](docs/sound.md) · [角色与生物运动](docs/characters.md) |
| 建模与求解 | [建模、离散与验证](docs/models.md) · [时间积分与约束](docs/integration.md) · [数值求解与大规模计算](docs/solvers.md) |
| 研究问题 | [碰撞、接触与摩擦](docs/contact.md) · [反问题与可微模拟](docs/inverse.md) · [数据驱动与学习型模拟](docs/learning.md) |
| 文献与实现 | [教材、综述与论文检索](docs/literature.md) · [代码、引擎与工具](docs/software.md) · [研究者与团队](docs/people.md) |

## 学习指南

[浏览器交互实验](docs/guide.md#快速上手) · [第一个程序](docs/guide.md#第一个程序) · [数学与力学基础](docs/guide.md#数学与力学基础) · [分方向学习路线](docs/guide.md#学习路线与专题选择) · [编程与论文复现](docs/guide.md#编程与论文复现)

| 学习方向 | 课程与教材 | 对照实验 |
| --- | --- | --- |
| 动力学入门 | 王华民 · [GAMES103](https://games-cn.org/games103/)，Witkin 与 Baraff · [Physically Based Modeling](https://www.cs.cmu.edu/~baraff/sigcourse/index.html) | 改变弹簧刚度与步长，比较振幅和相位误差 |
| 固体与接触 | Sifakis 与 Barbič · [三维有限元课程](https://viterbi-web.usc.edu/~jbarbic/femdefo/)，Li、Jiang 等 · [Physics-Based Simulation](https://phys-sim-book.github.io/) | 从单个四面体的应力检验扩展到两个物体的碰撞 |
| 流体动画 | Bridson 与 Müller-Fischer · [课程讲义](https://www.cs.ubc.ca/~rbridson/fluidsimulation/)，Bridson · [Fluid Simulation for Computer Graphics](https://www.routledge.com/Fluid-Simulation-for-Computer-Graphics-Second-Edition/Bridson/p/book/9781482232837) | 固定网格和时间步，比较 PIC、FLIP 与 APIC 的耗散 |
| 求解与实现 | Shewchuk · [共轭梯度法](https://www.cs.cmu.edu/~quake-papers/painless-conjugate-gradient.pdf)，[多层方法](docs/solvers.md#多层求解与域分解) | 比较相同残差容限下的迭代次数、耗时与峰值内存 |

## 研究地图

[物理系统](#物理系统与现象) · [共性问题](#跨系统问题) · [计算方法](#计算方法) · [学习型模拟](#数据驱动与学习型模拟)

### 物理系统与现象

| 系统 | 物理与数值问题 | 常用方法与交叉方向 |
| --- | --- | --- |
| [刚体、关节与多体](docs/rigid.md) | 姿态演化、闭环约束、持续接触 | [广义坐标](docs/rigid.md#多体表示)、[冲量与互补](docs/contact.md#响应模型)、[接触迭代](docs/solvers.md#接触迭代) |
| [弹性与塑性固体](docs/solids.md#变形模型) | 应力响应、大转动、体积锁定 | [FEM](docs/solids.md#有限元法fem)、[MPM](docs/mpm.md#材料点法mpm)、[模型降阶](docs/solvers.md#模型降阶与自适应) |
| [断裂、撕裂与切割](docs/solids.md#断裂与切割) | 裂纹萌生、材料分离、新生界面 | [拓扑更新](docs/coupling.md#拓扑修改)、[碎片接触](docs/contact.md#碰撞检测与接触响应) |
| [布料与薄壳](docs/cloth.md#布料与薄壳) | 面内拉伸、弯曲、褶皱与自接触 | [隐式积分](docs/integration.md#时间积分与稳定性)、[约束与投影](docs/integration.md#约束投影与优化框架)、[势垒接触](docs/contact.md#增量势接触ipc) |
| [纱线](docs/cloth.md#纱线与织物)、[杆与毛发](docs/cloth.md#杆与毛发) | 弯扭、纤维摩擦与微观结构 | [摩擦](docs/contact.md#摩擦与验证)、[均质化](docs/learning.md#材料与本构)、[湿毛发](docs/coupling.md#多物理场耦合与相变) |
| [液体](docs/fluids.md#自由表面与多尺度)与[海浪](docs/fluids.md#海浪与浅水) | 不可压缩性、液面、飞溅、波传播 | [界面追踪](docs/coupling.md#界面追踪)、[SPH](docs/sph.md)、[粒子与网格传递](docs/fluids.md#粒子与网格传递) |
| [烟、火](docs/fluids.md#烟雾与燃烧)与[云](docs/fluids.md#云与大气) | 对流、浮力、涡量、反应与热量 | [网格方法](docs/models.md#网格离散)、[流映射](docs/fluids.md#流映射flow-maps)、[涡旋方法](docs/fluids.md#涡旋与湍流) |
| [沙、雪与颗粒](docs/mpm.md#沙雪与颗粒材料) | 颗粒摩擦、屈服、压实和流动 | [离散元与连续体](docs/mpm.md#尺度与本构)、[弹塑性 MPM](docs/mpm.md#材料点法mpm) |
| [耦合、多相流与相变](docs/coupling.md#多物理场耦合与相变) | 界面相容、双向动量交换、潜热 | [通量与边界](docs/coupling.md#边界条件与交换)、[分区和整体求解](docs/coupling.md#计算组织) |
| [地形与植被](docs/terrain.md) | 侵蚀沉积、淤积、分枝与风载 | [地貌演化](docs/terrain.md#地貌演化)、[生长模型](docs/terrain.md#生长与风致运动)、[杆系](docs/cloth.md) |
| [物理声音](docs/sound.md) | 冲击激励、振动、辐射与传播 | [模态声与气泡声](docs/sound.md#从运动到声信号)、[反问题](docs/inverse.md#控制设计与反问题) |
| [角色与生物运动](docs/characters.md) | 动作控制、肌肉驱动、软组织 | [多体动力学](docs/rigid.md)、[控制策略](docs/characters.md#动力学与控制)、[组织形变](docs/characters.md#软组织与仿生) |

### 跨系统问题

| 问题 | 关键区分 | 对照指标 |
| --- | --- | --- |
| [碰撞检测与接触响应](docs/contact.md#碰撞检测与接触响应) | [检测](docs/contact.md#几何检测)、[响应](docs/contact.md#响应模型)、[初始相交消解](docs/contact.md#多接触与初始相交) | 漏检、最小间距、静摩擦漂移 |
| [界面、边界与拓扑变化](docs/coupling.md#界面边界与拓扑变化) | 表面表示、运动学与动力学边界、连通性变化 | 体积漂移、界面通量与动量平衡 |
| [精度、稳定性与计算性能](docs/models.md#精度稳定性与计算性能) | 模型误差、离散误差、迭代误差、实现成本 | 收敛曲线、误差与耗时的关系 |
| [控制、设计与反问题](docs/inverse.md#控制设计与反问题) | 从观测辨识参数、从目标优化形状或输入 | 可辨识性、未见工况误差、控制代价 |
| [可微模拟](docs/inverse.md#可微模拟) | 展开迭代、隐式微分、伴随计算、接触事件 | 方向导数、梯度误差、反向计算成本 |

### 计算方法

| 计算环节 | 主要选择 | 方法与资料 |
| --- | --- | --- |
| [物理建模](docs/models.md#物理建模与几何表示) | 状态量、运动方程、本构、初边值条件 | [离散力学与连续介质](docs/models.md#运动与材料)、[刚体与仿射体](docs/rigid.md#多体表示) |
| [几何表示](docs/models.md#几何与状态表示) | 材料坐标与空间坐标、体网格与表面 | [网格剖分与离散几何](docs/models.md#网格生成与离散几何)、[隐式与显式界面](docs/coupling.md#界面追踪) |
| [空间离散](docs/models.md#网格离散) | 导数、通量、弱形式、核插值 | [差分、有限体积与 LBM](docs/models.md#网格离散)、[FEM](docs/solids.md#有限元法fem)、[SPH](docs/sph.md) |
| 输运与传递 | 对流轨迹、速度重构、历史变量 | [PIC / FLIP / APIC](docs/fluids.md#粒子与网格传递)、[MPM](docs/mpm.md#材料点法mpm)、[Flow Maps](docs/fluids.md#流映射flow-maps) |
| [时间积分](docs/integration.md#时间积分与稳定性) | 刚性、耗散、稳定域与守恒 | [显式、辛与隐式方法](docs/integration.md#方法对比)、[变分形式](docs/integration.md#从时间步到优化) |
| [约束、投影与能量](docs/integration.md#约束投影与优化框架) | 可行域、柔度、增量势 | [PBD / XPBD](docs/integration.md#pbd-与-xpbd)、[PD / ADMM](docs/integration.md#投影动力学及其推广)、[IPC](docs/contact.md#增量势接触ipc) |
| [数值求解](docs/solvers.md#数值求解与优化) | 非线性迭代、线性子问题及预条件 | [Newton / VBD](docs/solvers.md#非线性与分块迭代)、[稀疏求解](docs/solvers.md#线性系统与预条件)、[多重网格](docs/solvers.md#多层求解与域分解) |
| [大规模计算](docs/solvers.md#降阶自适应与并行计算) | 有效自由度、内存布局与并行度 | [降阶与局部加密](docs/solvers.md#模型降阶与自适应)、[稀疏结构与 GPU](docs/solvers.md#计算架构) |

**典型组合**

- **弹性体碰撞**　[四面体有限元](docs/solids.md#有限元法fem)离散形变能，[后向欧拉](docs/integration.md#时间积分与稳定性)给出单步惯性项，[IPC](docs/contact.md#增量势接触ipc)引入接触势垒，[非线性求解器](docs/solvers.md#数值求解与优化)更新节点位置。
- **积雪堆积**　[弹塑性模型](docs/mpm.md#沙雪与颗粒材料)描述压实，[材料点](docs/mpm.md#材料点法mpm)携带形变历史，[APIC](docs/fluids.md#粒子与网格传递)在粒子和背景网格之间传递运动信息。
- **[不可压缩液体](docs/fluids.md#压力投影与边界)**　[FLIP](docs/fluids.md#粒子与网格传递)传递速度增量，[液面表示](docs/coupling.md#界面边界与拓扑变化)确定流体域，[压力投影](docs/models.md#压力投影与输运)修正速度散度。三者的误差可以分别测量。

### 数据驱动与学习型模拟

| 学习对象 | 典型任务 | 验证重点 |
| --- | --- | --- |
| [材料响应](docs/learning.md#材料与本构) | 织物实测拟合、细观到宏观的等效本构 | 新载荷路径、材料参数和尺度 |
| [表示与动力学](docs/learning.md#状态表示与演化) | 潜空间、图网络、神经场、神经算子 | 长期滚动、分辨率变化与守恒误差 |
| [数值求解环节](docs/learning.md#混合求解) | [压力近似](docs/fluids.md#学习型求解与细节生成)、离散误差修正、学习迭代 | 相同误差下的耗时，失效时的残差 |
| [观测与决策](docs/learning.md#观测重建与控制) | 从视频恢复场量、学习角色控制策略 | 未见视角与工况、扰动恢复、动力学一致性 |

## 资源索引

| 资源 | 直接入口 |
| --- | --- |
| [课程与讲座](docs/courses.md) | [中文课程](docs/courses.md#中文课程) · [大学课程](docs/courses.md#大学课程与讲义) · [会议课程](docs/courses.md#国际会议课程) · [中科大暑期课程](docs/courses.md#中国科学技术大学暑期课程) |
| [教材与综述](docs/literature.md#教材与综述) | [综合教材](docs/literature.md#综合教材) · [专题书目](docs/literature.md#专题教材) · [综述与教程](docs/literature.md#综述与系统教程) · [数值计算](docs/literature.md#数学与科学计算) |
| [论文检索](docs/literature.md#会议期刊与检索) | [会议](docs/literature.md#会议与专题渠道) · [期刊](docs/literature.md#期刊与论文集) · [Physics-Based Animation](https://www.physicsbasedanimation.com/) · [Ke-Sen Huang](https://kesen.realtimerendering.com/) |
| [引擎与算法库](docs/software.md) | [刚体](docs/software.md#刚体与多体) · [变形与接触](docs/software.md#变形体与接触) · [流体](docs/software.md#流体与连续介质) · [可微与学习](docs/software.md#可微与学习型模拟) |
| 工程与实验 | [并行计算](docs/software.md#线性代数与并行工具) · [制作工具](docs/software.md#制作与实验环境) · [基准场景](docs/guide.md#基准场景) · [代码复现记录](https://replicability.graphics/) |
| [研究者与团队](docs/people.md) | [A–D](docs/people.md#names-ad) · [E–H](docs/people.md#names-eh) · [I–L](docs/people.md#names-il) · [M–R](docs/people.md#names-mr) · [S–Z](docs/people.md#names-sz) · [团队与实验室](docs/people.md#研究团队) |

[历史资料](https://github.com/Housz/awesome-simulation/blob/a5d7003d1ace87a3d35340826f194caaede53bc6/README.md) · [问题反馈](https://github.com/Housz/awesome-simulation/issues)

感谢 [@Xayah](https://www.zhihu.com/people/f85784fe67a5105f265aed3a791f2c8d)、[@胡虎互护呼](https://www.zhihu.com/people/81508c1d5969bb797f8e3f9c94acf68b) 和 [@Minchen Li](https://www.zhihu.com/people/9f3ee58deeb19551bd92d9591e4503d7) 对本仓库的补充。
