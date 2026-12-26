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

[浏览器交互实验](docs/guide.md#快速上手) · [第一个程序](docs/guide.md#第一个程序) · [数学与力学基础](docs/guide.md#数学与力学基础) · [分方向学习路线](docs/guide.md#学习路线与专题选择) · [分专题实验](docs/guide.md#分专题实验) · [编程与论文复现](docs/guide.md#编程与论文复现)

| 学习方向 | 课程与教材 | 对照实验 |
| --- | --- | --- |
| 动力学入门 | 王华民 · [GAMES103](https://games-cn.org/games103/)，Witkin 与 Baraff · [Physically Based Modeling](https://www.cs.cmu.edu/~baraff/sigcourse/index.html) | 改变弹簧刚度与步长，比较振幅和相位误差 |
| 固体与接触 | Sifakis 与 Barbič · [三维有限元课程](https://viterbi-web.usc.edu/~jbarbic/femdefo/)，Li、Jiang 等 · [Physics-Based Simulation](https://phys-sim-book.github.io/) | 从单个四面体的应力检验扩展到两个物体的碰撞 |
| 流体动画 | Bridson 与 Müller-Fischer · [课程讲义](https://www.cs.ubc.ca/~rbridson/fluidsimulation/)，Bridson · [Fluid Simulation for Computer Graphics](https://www.routledge.com/Fluid-Simulation-for-Computer-Graphics-Second-Edition/Bridson/p/book/9781482232837) | 固定网格和时间步，比较 PIC、FLIP 与 APIC 的耗散 |
| 求解与实现 | Shewchuk · [共轭梯度法](https://www.cs.cmu.edu/~quake-papers/painless-conjugate-gradient.pdf)，[多层方法](docs/solvers.md#多层求解与域分解) | 比较相同残差容限下的迭代次数、耗时与峰值内存 |

## 研究地图

[物理系统](#物理系统与现象) · [共性问题](#跨系统问题) · [计算方法](#计算方法) · [跨专题算例](#跨专题算例) · [学习型模拟](#数据驱动与学习型模拟)

### 物理系统与现象

| 系统 | 物理与数值问题 | 常用方法与交叉方向 |
| --- | --- | --- |
| [刚体、关节与多体](docs/rigid.md) | 姿态演化、闭环约束、持续接触 | [广义坐标](docs/rigid.md#坐标与接头)、[递归动力学](docs/rigid.md#正逆动力学)、[冲量与互补](docs/contact.md#响应模型)、[接触迭代](docs/solvers.md#接触迭代) |
| [弹性与塑性固体](docs/solids.md#变形模型) | 应力响应、大转动、体积锁定 | [FEM](docs/solids.md#有限元法fem)、[MPM](docs/mpm.md#材料点法mpm)、[模型降阶](docs/solvers.md#模型降阶与自适应) |
| [断裂、撕裂与切割](docs/solids.md#断裂与切割) | 裂纹萌生、材料分离、新生界面 | [裂纹与损伤](docs/solids.md#裂纹与损伤)、[拓扑更新](docs/coupling.md#拓扑修改)、[碎片接触](docs/contact.md#碰撞检测与接触响应) |
| [布料与薄壳](docs/cloth.md#布料与薄壳) | 面内拉伸、弯曲、褶皱与自接触 | [隐式积分](docs/integration.md#时间积分与稳定性)、[约束与投影](docs/integration.md#约束投影与优化框架)、[势垒接触](docs/contact.md#增量势接触ipc) |
| [纱线](docs/cloth.md#纱线与织物)、[杆与毛发](docs/cloth.md#杆与毛发) | 弯扭、纤维摩擦与微观结构 | [摩擦](docs/contact.md#摩擦与验证)、[均质化](docs/cloth.md#均质化与几何重建)、[湿毛发](docs/coupling.md#润湿纤维与多孔介质) |
| [液体](docs/fluids.md#自由表面与多尺度)与[海浪](docs/fluids.md#海浪与浅水) | 不可压缩性、液面、飞溅、波传播 | [界面追踪](docs/coupling.md#界面追踪)、[SPH](docs/sph.md)、[粒子与网格传递](docs/fluids.md#粒子与网格传递) |
| [烟、火](docs/fluids.md#烟雾与燃烧)与[云](docs/fluids.md#云与大气) | 对流、浮力、涡量、反应与热量 | [网格方法](docs/models.md#网格离散)、[流映射](docs/fluids.md#流映射flow-maps)、[涡旋方法](docs/fluids.md#涡旋与湍流) |
| [沙、雪与颗粒](docs/mpm.md#沙雪与颗粒材料) | 颗粒摩擦、屈服、压实和流动 | [离散元](docs/mpm.md#离散元与颗粒接触)、[颗粒与连续体](docs/mpm.md#颗粒与连续体转换)、[积雪](docs/mpm.md#雪与雪崩) |
| [耦合、多相流与相变](docs/coupling.md#多物理场耦合与相变) | 界面相容、双向动量交换、潜热 | [界面交换](docs/coupling.md#边界条件与交换)、[压力与接触](docs/coupling.md#压力与接触联立)、[热输运](docs/coupling.md#热输运与相变) |
| [地形与植被](docs/terrain.md) | 河网、侵蚀与沉积、分枝与风载 | [水力侵蚀](docs/terrain.md#水力侵蚀与泥沙)、[枝叶力学](docs/terrain.md#枝叶力学与风动画)、[弹性杆](docs/cloth.md#杆与毛发) |
| [物理声音](docs/sound.md) | 冲击激励、振动、辐射与传播 | [模态声](docs/sound.md#振动模态与降阶)、[气泡声](docs/sound.md#气泡声学)、[波动传播](docs/sound.md#波动传播)、[声音反演](docs/inverse.md#声音与跨模态观测) |
| [角色与生物运动](docs/characters.md) | 动作控制、肌肉驱动、软组织 | [多体动力学](docs/rigid.md)、[模仿控制](docs/characters.md#动作表示与物理模仿)、[肌肉与肌腱](docs/characters.md#肌肉与肌腱)、[群体](docs/characters.md#群体与避碰) |

### 跨系统问题

| 问题 | 关键区分 | 对照指标 |
| --- | --- | --- |
| [碰撞检测与接触响应](docs/contact.md#碰撞检测与接触响应) | [几何检测](docs/contact.md#几何检测)、[连续检测](docs/contact.md#连续碰撞检测)、[响应](docs/contact.md#响应模型)、[初始相交消解](docs/contact.md#多接触与初始相交) | 漏检、最小间距、静摩擦漂移 |
| [界面、边界与拓扑变化](docs/coupling.md#界面边界与拓扑变化) | 表面表示、运动学与动力学边界、连通性变化 | 体积漂移、界面通量与动量平衡 |
| [精度、稳定性与计算性能](docs/models.md#精度稳定性与计算性能) | 模型误差、离散误差、迭代误差、实现成本 | 收敛曲线、误差与耗时的关系 |
| [控制、设计与反问题](docs/inverse.md#控制设计与反问题) | [辨识参数](docs/inverse.md#材料与系统辨识)、[优化形状](docs/inverse.md#静止形状与预变形)或[控制输入](docs/inverse.md#时空控制与轨迹优化) | 可辨识性、未见工况误差、控制代价 |
| [可微模拟](docs/inverse.md#可微模拟) | 展开迭代、隐式微分、伴随计算、接触事件 | 方向导数、梯度误差、反向计算成本 |

### 计算方法

| 计算环节 | 主要选择 | 方法与资料 |
| --- | --- | --- |
| [物理建模](docs/models.md#物理建模与几何表示) | 状态量、运动方程、本构、初边值条件 | [离散力学与连续介质](docs/models.md#运动与材料)、[刚体与仿射体](docs/rigid.md#仿射体与局部变形) |
| [几何表示](docs/models.md#几何与状态表示) | 材料坐标与空间坐标、体网格与表面 | [网格剖分与离散几何](docs/models.md#网格生成与离散几何)、[隐式与显式界面](docs/coupling.md#界面追踪) |
| [空间离散](docs/models.md#网格离散) | 导数、通量、弱形式、核插值 | [差分与有限体积](docs/models.md#网格离散)、[LBM](docs/fluids.md#格子玻尔兹曼法)、[FEM](docs/solids.md#有限元法fem)、[SPH](docs/sph.md) |
| 输运与传递 | 对流轨迹、速度重构、历史变量 | [PIC / FLIP / APIC](docs/fluids.md#粒子与网格传递)、[MPM](docs/mpm.md#材料点法mpm)、[Flow Maps](docs/fluids.md#流映射flow-maps) |
| [时间积分](docs/integration.md#时间积分与稳定性) | 刚性、耗散、稳定域与守恒 | [显式、辛与隐式方法](docs/integration.md#方法对比)、[变分形式](docs/integration.md#从时间步到优化) |
| [约束、投影与能量](docs/integration.md#约束投影与优化框架) | 可行域、柔度、增量势 | [PBD / XPBD](docs/integration.md#pbd-与-xpbd)、[PD / ADMM](docs/integration.md#投影动力学及其推广)、[IPC](docs/contact.md#增量势接触ipc) |
| [数值求解](docs/solvers.md#数值求解与优化) | 非线性迭代、线性子问题及预条件 | [Newton / VBD](docs/solvers.md#非线性与分块迭代)、[稀疏求解](docs/solvers.md#线性系统与预条件)、[多重网格](docs/solvers.md#多层求解与域分解) |
| [大规模计算](docs/solvers.md#降阶自适应与并行计算) | 有效自由度、内存布局与并行度 | [降阶与局部加密](docs/solvers.md#模型降阶与自适应)、[稀疏结构与 GPU](docs/solvers.md#计算架构) |

### 跨专题算例

| 场景 | 模型、离散与求解 | 可观测量 |
| --- | --- | --- |
| 弹性体碰撞 | [四面体有限元](docs/solids.md#有限元法fem) · [后向欧拉](docs/integration.md#时间积分与稳定性) · [IPC](docs/contact.md#增量势接触ipc) · [非线性求解](docs/solvers.md#数值求解与优化) | 形变能、最小间距与残差 |
| 积雪堆积 | [压实与破坏](docs/mpm.md#雪与雪崩) · [材料点法](docs/mpm.md#材料点法mpm) · [APIC](docs/fluids.md#粒子与网格传递) | 堆积密度、塑性体积变化与滑移 |
| 不可压缩液体 | [FLIP](docs/fluids.md#粒子与网格传递) · [液面表示](docs/coupling.md#界面追踪) · [压力投影](docs/fluids.md#压力投影与边界) | 速度散度、体积与动能变化 |
| 湿布与毛发 | [液体与细结构](docs/fluids.md#毛发织物与多孔介质) · [SPH 渗流](docs/sph.md#热输运与多孔介质) · [湿润摩擦](docs/coupling.md#润湿纤维与多孔介质) | 吸液量、挠度与滴落时刻 |
| 河床与泥沙 | [浅水波](docs/fluids.md#海浪与浅水) · [固液颗粒](docs/mpm.md#孔隙流与湿颗粒) · [河道演化](docs/terrain.md#河道与冲积地貌) | 水位、泥沙通量与床面高程 |
| 撞击发声 | [刚体冲击](docs/rigid.md#冲击与恢复) · [接触声源](docs/sound.md#冲击与持续接触) · [声学传播](docs/sound.md#几何声学) | 接触时刻、频率、衰减与方向性 |
| 双足运动 | [多体驱动](docs/rigid.md#闭环关节与驱动) · [步态反馈](docs/characters.md#反馈与步态) · [策略学习](docs/learning.md#角色与机器人控制) | 足滑、跟踪误差与扰动恢复 |
| 材料反演 | [实测形变](docs/solids.md#实测与材料设计) · [梯度检验](docs/inverse.md#梯度检验) · [本构学习](docs/learning.md#测量与本构) | 参数偏差与留出载荷误差 |

### 数据驱动与学习型模拟

| 学习对象 | 典型任务 | 验证重点 |
| --- | --- | --- |
| [材料响应](docs/learning.md#材料与本构) | 织物实测拟合、细观到宏观的等效本构 | 新载荷路径、材料参数和尺度 |
| [表示与动力学](docs/learning.md#状态表示与演化) | [潜空间](docs/learning.md#潜空间与连续表示)、[图网络](docs/learning.md#粒子与图网络)、[神经算子](docs/learning.md#神经算子) | 长期滚动、分辨率变化与守恒误差 |
| [数值求解环节](docs/learning.md#混合求解) | [压力近似](docs/fluids.md#学习型求解与细节生成)、离散误差修正、学习迭代 | 相同误差下的耗时，失效时的残差 |
| [观测与决策](docs/learning.md#观测重建与控制) | 从视频恢复场量、学习角色控制策略 | 未见视角与工况、扰动恢复、动力学一致性 |

## 资源索引

| 资源 | 直接入口 |
| --- | --- |
| [课程与讲座](docs/courses.md) | [按专题选课](docs/courses.md#按专题选课) · [课程作业](docs/courses.md#课程作业) · [中文课程](docs/courses.md#中文课程) · [大学课程](docs/courses.md#大学课程与讲义) · [会议课程](docs/courses.md#国际会议课程) · [中科大暑期课程](docs/courses.md#中国科学技术大学暑期课程) |
| [教材与综述](docs/literature.md#教材与综述) | [综合教材](docs/literature.md#综合教材) · [专题书目](docs/literature.md#专题教材) · [综述与教程](docs/literature.md#综述与系统教程) · [数值计算](docs/literature.md#数学与科学计算) |
| [论文检索](docs/literature.md#会议期刊与检索) | [会议](docs/literature.md#会议与专题渠道) · [期刊](docs/literature.md#期刊与论文集) · [Physics-Based Animation](https://www.physicsbasedanimation.com/) · [Ke-Sen Huang](https://kesen.realtimerendering.com/) |
| [引擎与算法库](docs/software.md) | [刚体](docs/software.md#刚体与多体) · [变形与接触](docs/software.md#变形体与接触) · [流体](docs/software.md#流体与连续介质) · [自然现象与角色](docs/software.md#自然现象与角色) · [可微与学习](docs/software.md#可微与学习型模拟) |
| [数据与基准](docs/software.md#专题实现与实验数据) | [几何、接触与结构](docs/software.md#几何接触与结构) · [流体、材料与界面](docs/software.md#流体材料与界面) · [运动、声音与地貌](docs/software.md#运动声音与地貌) · [误差定位](docs/guide.md#误差定位) |
| 工程与实验 | [并行计算](docs/software.md#线性代数与并行工具) · [制作工具](docs/software.md#制作与实验环境) · [基准场景](docs/guide.md#基准场景) · [代码复现记录](https://github.com/GraphicsReplicability/replicability.graphics) |
| [研究者与团队](docs/people.md) | [A–D](docs/people.md#names-ad) · [E–H](docs/people.md#names-eh) · [I–L](docs/people.md#names-il) · [M–R](docs/people.md#names-mr) · [S–Z](docs/people.md#names-sz) · [团队与实验室](docs/people.md#研究团队) |

[历史资料](https://github.com/Housz/awesome-simulation/blob/a5d7003d1ace87a3d35340826f194caaede53bc6/README.md) · [问题反馈](https://github.com/Housz/awesome-simulation/issues)

感谢 [@Xayah](https://www.zhihu.com/people/f85784fe67a5105f265aed3a791f2c8d)、[@胡虎互护呼](https://www.zhihu.com/people/81508c1d5969bb797f8e3f9c94acf68b) 和 [@Minchen Li](https://www.zhihu.com/people/9f3ee58deeb19551bd92d9591e4503d7) 对本仓库的补充。
