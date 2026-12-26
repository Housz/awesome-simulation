# Awesome Simulation

**计算机图形学中的物理模拟与动画** · Physics-Based Simulation and Animation

[学习指南](#学习指南) · [研究地图](#研究地图) · [跨专题算例](#跨专题算例) · [资源索引](#资源索引) · [研究者与团队](docs/people.md) · [English](README_EN.md)

| 本页 | 专题文档 |
| --- | --- |
| [入门与复现](#学习指南) | [学习指南](docs/guide.md) · [课程与讲座](docs/courses.md) |
| [刚体](#刚体与多体) · [固体](#变形与断裂) · [薄结构](#布料与细结构) | [刚体与多体](docs/rigid.md) · [变形体与有限元](docs/solids.md) · [布料、薄壳、杆与毛发](docs/cloth.md) |
| [流体](#液体与气体) · [颗粒](#沙雪与颗粒) · [粒子方法](#粒子与网格) | [流体模拟与动画](docs/fluids.md) · [光滑粒子流体动力学（SPH）](docs/sph.md) · [材料点法（MPM）与颗粒材料](docs/mpm.md) |
| [地形](#地形与植被) · [声音](#声源与传播) · [角色](#角色与生物运动) | [地形与植被](docs/terrain.md) · [物理声音](docs/sound.md) · [角色与生物运动](docs/characters.md) |
| [接触](#碰撞与摩擦) · [耦合](#多物理场与界面) · [反问题](#反演设计与控制) | [碰撞、接触与摩擦](docs/contact.md) · [多物理场耦合与界面](docs/coupling.md) · [反问题与可微模拟](docs/inverse.md) |
| [离散](#建模与空间离散) · [积分](#时间积分与约束) · [求解](#线性与非线性求解) | [建模、离散与验证](docs/models.md) · [时间积分与约束](docs/integration.md) · [数值求解与大规模计算](docs/solvers.md) |
| [学习型模拟](#数据驱动与学习型模拟) · [验证](#验证与性能) | [数据驱动与学习型模拟](docs/learning.md) |
| [文献](#课程与文献) · [工具](#软件与数据) · [分专题](#分专题资源) | [教材、综述与论文检索](docs/literature.md) · [代码、引擎与工具](docs/software.md) · [研究者与团队](docs/people.md) |

## 学习指南

[浏览器交互实验](docs/guide.md#快速上手) · [第一个程序](docs/guide.md#第一个程序) · [数学与力学基础](docs/guide.md#数学与力学基础) · [离散方程](docs/guide.md#离散化后的共同结构) · [分方向学习路线](docs/guide.md#学习路线与专题选择) · [从课程进入研究](docs/guide.md#从课程进入研究)

| 方向 | 课程与教材 | 对照实验 |
| --- | --- | --- |
| 动力学 | 王华民 · [GAMES103](https://games-cn.org/games103/)，Witkin 与 Baraff · [Physically Based Modeling](https://www.cs.cmu.edu/~baraff/sigcourse/index.html) | 改变弹簧刚度与[步长](docs/integration.md#刚性与数值耗散)，比较振幅和相位误差 |
| 固体 | Sifakis 与 Barbič · [三维有限元课程](https://viterbi-web.usc.edu/~jbarbic/femdefo/)，Li、Jiang 等 · [Physics-Based Simulation](https://phys-sim-book.github.io/) | 从[单元应力检验](docs/solids.md#从连续模型到离散计算)到[弹性体碰撞](docs/contact.md#增量势接触ipc) |
| 流体 | Bridson 与 Müller-Fischer · [课程讲义](https://www.cs.ubc.ca/~rbridson/fluidsimulation/)，Bridson · [Fluid Simulation for Computer Graphics](https://www.routledge.com/Fluid-Simulation-for-Computer-Graphics-Second-Edition/Bridson/p/book/9781482232837) | 固定网格和时间步，比较 [PIC、FLIP 与 APIC](docs/fluids.md#粒子与网格传递) 的耗散 |
| 求解 | Shewchuk · [共轭梯度法](https://www.cs.cmu.edu/~quake-papers/painless-conjugate-gradient.pdf)，[多层方法](docs/solvers.md#多层求解与域分解) | 比较相同[残差容限](docs/solvers.md#收敛与停止准则)下的迭代次数、耗时与峰值内存 |

[分专题实验](docs/guide.md#分专题实验) · [编程与论文复现](docs/guide.md#编程与论文复现) · [基准场景](docs/guide.md#基准场景) · [误差定位](docs/guide.md#误差定位) · [复现记录](docs/guide.md#复现记录)

## 研究地图

| 查找角度 | 直接入口 |
| --- | --- |
| [物理系统与现象](#物理系统与现象) | [刚体](#刚体与多体) · [变形与断裂](#变形与断裂) · [布料与细结构](#布料与细结构) · [液体与气体](#液体与气体) · [沙、雪与颗粒](#沙雪与颗粒) · [地形与植被](#地形与植被) · [声音](#声源与传播) · [角色与生物](#角色与生物运动) |
| [跨系统问题](#跨系统问题) | [碰撞与摩擦](#碰撞与摩擦) · [多物理场与界面](#多物理场与界面) · [反演、设计与控制](#反演设计与控制) · [可微模拟](#可微模拟) · [动画制作与细节](#动画制作与细节) |
| [计算方法](#计算方法) | [建模与空间离散](#建模与空间离散) · [输运与压力](#输运与压力) · [粒子与网格](#粒子与网格) · [时间积分与约束](#时间积分与约束) · [线性与非线性求解](#线性与非线性求解) · [降阶与并行](#降阶自适应与并行) |
| [数据驱动与学习型模拟](#数据驱动与学习型模拟) | [本构与动力学](#本构与动力学) · [混合求解与控制](#混合求解与控制) · [学习模型评估](docs/learning.md#模型评估) |
| [跨专题算例](#跨专题算例) | [验证与性能](#验证与性能) · [分专题资源](#分专题资源) · [实现与实验数据](docs/software.md#专题实现与实验数据) |

### 物理系统与现象

#### 刚体与多体

| [系统与任务](docs/rigid.md#问题索引) | 表示与动力学 | 接触与控制 |
| --- | --- | --- |
| [自由刚体](docs/rigid.md#模型与算法) | [质心与惯量](docs/rigid.md#质量惯量与转动) · [姿态更新](docs/rigid.md#旋转与积分) · [四元数与李群积分](docs/rigid.md#几何积分与约束姿态) | [冲量与恢复](docs/rigid.md#冲击与恢复) · [旋转轨迹检测](docs/contact.md#刚体与非线性轨迹) |
| [关节系统](docs/rigid.md#多体表示) | [广义坐标与接头](docs/rigid.md#坐标与接头) · [正逆动力学 RNEA、CRBA 与 ABA](docs/rigid.md#正逆动力学) | [闭环约束与驱动](docs/rigid.md#闭环关节与驱动) · [骨架与关节力矩](docs/characters.md#骨架驱动与反力) |
| [多体接触](docs/rigid.md#关节动力学与接触求解) | [接触力与互补步进](docs/rigid.md#接触力与互补步进) · [堆叠、序列冲量与支撑传播](docs/rigid.md#堆叠与迭代求解) | [同时碰撞](docs/contact.md#同时碰撞与密集接触) · [接触迭代](docs/solvers.md#接触迭代) |
| [近刚性物体](docs/rigid.md#刚性近似与耦合) | [仿射体动力学（ABD）](docs/rigid.md#仿射体与局部变形) · [刚体 IPC](docs/rigid.md#旋转轨迹与无穿透) | [流体、磁力与破裂](docs/rigid.md#流体场与破坏) · [局部刚化](docs/solids.md#刚化粗化与均质化) |
| [运动编辑](docs/rigid.md#运动编辑与可微动力学) | [轨迹编辑与逆向搜索](docs/rigid.md#轨迹编辑与逆向搜索) · [递归动力学求导](docs/rigid.md#动力学导数) | [接触规划与控制](docs/inverse.md#刚体与角色控制) · [在线规划](docs/characters.md#任务空间与在线规划) |

#### 变形与断裂

| [固体问题](docs/solids.md#问题索引) | 模型与算法 | 相关方法 |
| --- | --- | --- |
| [可变形固体](docs/solids.md#可变形固体断裂与切割) | [质点弹簧与形状匹配（Shape Matching）](docs/solids.md#变形模型) · [材料与表示](docs/solids.md#材料与表示的选择) | [无网格、欧拉固体与边界元](docs/solids.md#无网格欧拉与边界方法) · [固体 SPH](docs/sph.md#弹性体与颗粒) |
| [有限元（FEM）](docs/solids.md#有限元法fem) | [形变梯度与内力](docs/solids.md#从连续模型到离散计算) · [单元与求积](docs/solids.md#单元与数值积分) · [体网格与嵌入](docs/solids.md#体网格与复杂边界) | [体积离散](docs/models.md#体积离散与锁定) · [近不可压缩与锁死](docs/solids.md#近不可压缩与锁死) |
| 大变形弹性 | [应变与应力](docs/models.md#应变与本构) · [共旋、StVK 与稳定 Neo-Hookean](docs/solids.md#代表文献) · [单元翻转](docs/solids.md#从连续模型到离散计算) | [能量曲率与牛顿方向](docs/solvers.md#曲率与牛顿方向) |
| [非弹性与驱动](docs/solids.md#历史相关材料与耦合) | [黏弹性与塑性流动](docs/solids.md#黏弹塑性与流动) · [主动材料与流固作用](docs/solids.md#主动材料与流固作用) | [屈服与硬化](docs/mpm.md#弹塑性与屈服条件) · [肌肉与肌腱](docs/characters.md#肌肉与肌腱) |
| [大规模变形](docs/solids.md#模拟规模与求解) | [隐式弹性求解](docs/solids.md#弹性时间步与非线性迭代) · [模态、子空间与超降阶](docs/solids.md#模态子空间与超降阶) | [粗化与均质化](docs/solids.md#刚化粗化与均质化) · [接触降阶](docs/solvers.md#接触与非线性降阶) |
| [断裂与切割](docs/solids.md#断裂与切割) | [脆性与延性断裂、近场动力学与相场](docs/solids.md#裂纹与损伤) · [碎块与断裂控制](docs/solids.md#碎块与断裂控制) | [虚节点与 XFEM](docs/solids.md#工具切割与拓扑更新) · [材料点裂纹](docs/mpm.md#裂纹与损伤) · [拓扑更新](docs/coupling.md#拓扑修改) |
| [材料反演与设计](docs/solids.md#反演设计与验证) | [实测形变与微结构](docs/solids.md#实测与材料设计) · [逆弹性与可微接触](docs/solids.md#可微形变与自接触) | [静止形状](docs/inverse.md#静止形状与预变形) · [本构学习](docs/learning.md#测量与本构) |

#### 布料与细结构

| [结构与任务](docs/cloth.md#问题索引) | 几何与力学 | 求解与细节 |
| --- | --- | --- |
| [布料与薄壳](docs/cloth.md#布料与薄壳) | [经纬拉伸与膜](docs/cloth.md#颗粒弹簧与膜) · [离散壳与 Kirchhoff–Love 壳](docs/cloth.md#壳能量与曲率) | [隐式积分与限伸](docs/cloth.md#隐式更新与投影) · [应变约束](docs/integration.md#离散材料约束) |
| [褶皱与折叠](docs/cloth.md#积分限伸与细节) | [折痕、压皱与撕裂](docs/cloth.md#褶皱折叠与破坏) · [各向异性细化](docs/cloth.md#网格自适应与求解规模) | [降阶与细节迁移](docs/cloth.md#降阶细节迁移与预测) · [衣物预测](docs/learning.md#布料与衣物) |
| [多层接触](docs/cloth.md#接触厚度与解缠) | [厚度与初始相交](docs/cloth.md#防穿透与初始交叉) · [干摩擦与并行碰撞](docs/cloth.md#摩擦与并行碰撞) | [交线与解缠](docs/contact.md#交线侧别与解缠) · [余维接触 C-IPC](docs/contact.md#文献与实现) |
| [纱线与织物](docs/cloth.md#纱线与织物) | [针织与机织](docs/cloth.md#纱线动力学) · [针脚布局与制造](docs/cloth.md#针脚与制造) | [纱线均质化与几何重建](docs/cloth.md#均质化与几何重建) · [跨尺度验证](docs/cloth.md#多尺度表示与材料验证) |
| [杆与毛发](docs/cloth.md#杆与毛发) | [离散弹性杆（DER）与 Cosserat 杆](docs/cloth.md#中心线截面与材料标架) · [发型与静止形态](docs/cloth.md#毛发几何与静止形态) | [发束摩擦与液体](docs/cloth.md#发束摩擦与液体) · [毛细吸液](docs/coupling.md#润湿纤维与多孔介质) |
| [服装与制版](docs/cloth.md#服装标定与学习) | [纸样与缝合](docs/cloth.md#款式与缝合) · [动态捕获与材料标定](docs/cloth.md#捕获材料与逆问题) | [实验辨识](docs/inverse.md#材料与系统辨识) · [虚拟试衣](docs/learning.md#布料与衣物) |

#### 液体与气体

| [流体现象](docs/fluids.md#现象索引) | [界面与流动方法](docs/fluids.md#方法索引) | 相邻问题 |
| --- | --- | --- |
| [自由表面液体](docs/fluids.md#液体海洋与气液界面) | [VOF、水平集与动态网格](docs/fluids.md#自由表面与多尺度) · [粒子液面重建](docs/fluids.md#液面重建) | [薄层与各向异性核](docs/sph.md#薄层与液面重建) · [多材料界面](docs/coupling.md#界面追踪) |
| 液滴与薄膜 | [表面张力与润湿](docs/fluids.md#表面张力与润湿) · [黏性细丝、液片与肥皂膜](docs/fluids.md#细丝薄片与液膜) · [曲面流](docs/fluids.md#曲面流) | [接触角与毛细力](docs/coupling.md#毛细作用与接触线) · [粒子表面力](docs/sph.md#表面张力与润湿) |
| 气泡与飞溅 | [卷气、泡沫与白水](docs/fluids.md#气泡泡沫与白水) · [气腔与泡膜](docs/coupling.md#气泡与泡膜) | [气泡振动](docs/sound.md#气泡声学) · [降雨与海浪声](docs/sound.md#液体与降水) |
| 海洋与河流 | [海浪频谱、色散与浅水波](docs/fluids.md#海浪与浅水) · [破碎波、尾流与局部三维水体](docs/fluids.md#破碎波与跨尺度水体) | [河道演化](docs/terrain.md#河道与冲积地貌) · [泥沙输运](docs/coupling.md#泥沙与多相颗粒) |
| [烟、火与大气](docs/fluids.md#烟火与大气) | [烟雾、燃烧与爆炸](docs/fluids.md#烟雾与燃烧) · [云与地表风场](docs/fluids.md#云与大气) · [涡旋与湍流](docs/fluids.md#涡旋与湍流) | [反应输运](docs/coupling.md#反应与燃烧) · [林火蔓延](docs/terrain.md#植被燃烧与火场) · [气动声](docs/sound.md#气动声与燃烧) |
| [多相与复杂流体](docs/fluids.md#多相流与复杂流体) | [分层与混溶](docs/fluids.md#多相流与混溶) · [沸腾与凝结](docs/fluids.md#相变与热输运) · [黏性与非牛顿流体](docs/fluids.md#黏性与非牛顿流体) | [磁流体](docs/fluids.md#磁流体) · [混合物 SPH](docs/sph.md#多相与非牛顿流体) · [黏弹性与相变](docs/mpm.md#黏弹性与多场材料) |
| [流体与其他介质](docs/fluids.md#流体与其他介质) | [流固耦合](docs/fluids.md#流固耦合) · [湿毛发、织物与多孔介质](docs/fluids.md#毛发织物与多孔介质) | [压力与接触联立](docs/coupling.md#压力与接触联立) · [孔隙流](docs/mpm.md#孔隙流与湿颗粒) |
| [流场重建与编辑](docs/fluids.md#控制观测与数据驱动方法) | [视频与层析重建](docs/fluids.md#观测重建与参数辨识) · [关键帧、引导与笔刷](docs/fluids.md#运动控制与编辑) · [稀疏体数据 OpenVDB](docs/fluids.md#体数据与图像) | [可微流体](docs/fluids.md#可微流体与优化) · [学习型求解与细节生成](docs/fluids.md#学习型求解与细节生成) |

#### 沙、雪与颗粒

| 材料与尺度 | 本构与演化 | 离散与耦合 |
| --- | --- | --- |
| [颗粒堆积](docs/mpm.md#沙雪与颗粒材料) | [颗粒尺度与连续介质](docs/mpm.md#尺度与本构) · [离散元（DEM）、摩擦与黏聚](docs/mpm.md#离散元与颗粒接触) | [颗粒与连续体转换](docs/mpm.md#颗粒与连续体转换) · [柔顺接触](docs/contact.md#柔顺性与接触斑) |
| 干砂与土体 | [μ(I) 流变与 Drucker–Prager 塑性](docs/mpm.md#干砂与连续流变) · [Mohr–Coulomb 与 Cam-Clay](docs/mpm.md#弹塑性与屈服条件) | [材料点法](docs/mpm.md#材料点法mpm) · [多材料接触](docs/mpm.md#接触与材料分离) |
| 雪崩与粉雪 | [压实、弱层破坏与悬浮](docs/mpm.md#雪与雪崩) · [损伤与裂纹](docs/mpm.md#裂纹与损伤) | [坡面积雪与冰川](docs/terrain.md#风沙与冰雪) · [自适应材料点](docs/mpm.md#并行与自适应) |
| 湿砂与泥浆 | [饱和土、毛细桥与滑坡](docs/mpm.md#孔隙流与湿颗粒) · [气液固颗粒](docs/coupling.md#泥沙与多相颗粒) | [多孔介质 SPH](docs/sph.md#热输运与多孔介质) · [侵蚀与沉积](docs/terrain.md#水力侵蚀与泥沙) |

#### 地形与植被

| 对象 | 生成与演化 | 观测与交互 |
| --- | --- | --- |
| [地貌演化](docs/terrain.md#地貌演化) | [高程场、多层与体积地形](docs/terrain.md#地表表示与几何) · [构造抬升与河流下切](docs/terrain.md#地质构造与河流下切) | [草图与特征线编辑](docs/terrain.md#地形生成与编辑) · [逆侵蚀与地形生成](docs/terrain.md#反演与数据驱动地形) |
| 流域与河床 | [流向 D8、D∞ 与 Priority-Flood](docs/terrain.md#水系提取与地形度量) · [曲流与冲积](docs/terrain.md#河道与冲积地貌) | [水力侵蚀](docs/terrain.md#水力侵蚀与泥沙) · [浅水方程](docs/fluids.md#海浪与浅水) |
| 坡面与风沙 | [风化、渗流破坏与坡面松弛](docs/terrain.md#坡面与风化) · [沙丘与冰川侵蚀](docs/terrain.md#风沙与冰雪) | [干砂流动](docs/mpm.md#干砂与连续流变) · [雪崩](docs/mpm.md#雪与雪崩) |
| [植物生长](docs/terrain.md#生长与风致运动) | [L 系统、空间占据与分枝](docs/terrain.md#植物形态与发育) · [向性、光照与资源分配](docs/terrain.md#环境响应与资源分配) | [点云重建与可模拟植物](docs/terrain.md#植物重建与编辑) · [群落竞争](docs/terrain.md#群落与地表反馈) |
| 风场与林火 | [枝叶力学与风动画](docs/terrain.md#枝叶力学与风动画) · [植被燃烧](docs/terrain.md#植被燃烧与火场) | [弹性杆](docs/cloth.md#中心线截面与材料标架) · [大气流动](docs/fluids.md#云与大气) · [热与反应](docs/coupling.md#反应与燃烧) |

#### 声源与传播

| 环节 | 物理模型与算法 | 关联现象与任务 |
| --- | --- | --- |
| [接触声源](docs/sound.md#从运动到声信号) | [冲击、滚动与滑动声](docs/sound.md#冲击与持续接触) · [薄壳、织物与断裂声](docs/sound.md#薄结构与断裂) | [碰撞冲量](docs/rigid.md#冲击与恢复) · [碎裂](docs/solids.md#碎块与断裂控制) · [压皱](docs/cloth.md#褶皱折叠与破坏) |
| 流动声源 | [气泡共振](docs/sound.md#气泡声学) · [液体与降水](docs/sound.md#液体与降水) · [绕流与燃烧噪声](docs/sound.md#气动声与燃烧) | [卷气与气泡群](docs/fluids.md#气泡泡沫与白水) · [火焰](docs/fluids.md#烟雾与燃烧) |
| [振动与辐射](docs/sound.md#模态传播与重建) | [模态声与振型压缩](docs/sound.md#振动模态与降阶) · [FEM、BEM 与预计算声传递（PAT）](docs/sound.md#声辐射与传递) | [运动边界](docs/sound.md#运动边界与波动声源) · [弹性模态](docs/solids.md#模态子空间与超降阶) |
| 环境传播 | [声线、镜像声源与绕射](docs/sound.md#几何声学) · [时域有限差分（FDTD）](docs/sound.md#波动传播) · [混合求解与混响](docs/sound.md#混合求解与混响) | [动态场景预计算](docs/sound.md#传播预计算与动态场景) · [HRTF 与 Ambisonics](docs/sound.md#双耳与空间声音) |
| 拟音与设计 | [物体辨识与反向拟音](docs/sound.md#物体辨识与反向拟音) · [视听声源学习](docs/sound.md#数据驱动声源) · [材料与几何设计](docs/sound.md#材料与几何设计) | [声场重建与可微声学](docs/sound.md#声场重建与可微声学) · [视听评价](docs/sound.md#听觉与视听评价) |

#### 角色与生物运动

| [对象与任务](docs/characters.md#问题索引) | 表示与控制 | 运动与交互 |
| --- | --- | --- |
| [骨架与驱动](docs/characters.md#动力学与策略的分工) | [状态与控制量](docs/characters.md#状态与控制量) · [关节力矩、稳定 PD 与反力](docs/characters.md#骨架驱动与反力) | [递归动力学](docs/rigid.md#正逆动力学) · [摩擦锥](docs/contact.md#摩擦锥与非光滑求解) |
| [平衡与步态](docs/characters.md#动力学与控制) | [SIMBICON 与抗扰反馈](docs/characters.md#反馈与步态) · [轨迹优化与逆向控制](docs/characters.md#轨迹优化与逆向控制) | [任务空间与模型预测控制（MPC）](docs/characters.md#任务空间与在线规划) |
| [物理模仿](docs/characters.md#动作表示与物理模仿) | [动作图与运动匹配](docs/characters.md#运动数据与参考生成) · [强化学习与 DeepMimic](docs/characters.md#强化学习与示例跟踪) | [动作先验 AMP、技能组合与扩散策略](docs/characters.md#运动先验与技能组合) |
| [操作与交互](docs/characters.md#操作与交互) | [手部操作与人–物接触](docs/characters.md#末端接触与操作) · [双人交互与动作重定向](docs/characters.md#人际交互与重定向) | [接触规划](docs/inverse.md#刚体与角色控制) · [机器人控制](docs/learning.md#角色与机器人控制) |
| [肌骨与软组织](docs/characters.md#软组织与仿生) | [肌肉与肌腱](docs/characters.md#肌肉与肌腱) · [肌骨反演与最优控制](docs/characters.md#运动控制与肌骨反演) | [蒙皮与体积组织](docs/characters.md#体积组织与皮肤) · [面部、眼球与手](docs/characters.md#面部眼球与手) |
| [动物、软体与群体](docs/characters.md#动物软体与群体) | [形态演化与多足运动](docs/characters.md#形态与多足运动) · [游动、飞行与被动推进](docs/characters.md#游动飞行与被动运动) | [Boids、连续人群模型与互惠避碰 ORCA](docs/characters.md#群体与避碰) · [流固相互作用](docs/coupling.md#不可压缩流与运动固体) |

[返回研究地图](#研究地图) · [跨专题算例](#跨专题算例) · [分专题资源](#分专题资源)

### 跨系统问题

#### 碰撞与摩擦

| [碰撞与接触](docs/contact.md#碰撞检测与接触响应) | [条件与算法](docs/contact.md#问题索引) | 跨系统应用 |
| --- | --- | --- |
| [几何检测](docs/contact.md#几何检测) | [宽相 SAP、BVH 与 SAT](docs/contact.md#宽相与层次包围) · [窄相 GJK、EPA 与距离场](docs/contact.md#窄相距离与穿透深度) | [自碰撞与接触流形](docs/contact.md#自碰撞与接触流形) · [并行布料碰撞](docs/cloth.md#摩擦与并行碰撞) |
| [连续碰撞检测（CCD）](docs/contact.md#连续碰撞检测) | [点面、边边与有限间距](docs/contact.md#轨迹与图元) · [区间包含与精确谓词](docs/contact.md#可变形网格与精确谓词) | [保守推进与 SDF](docs/contact.md#刚体与非线性轨迹) · [关节轨迹](docs/rigid.md#旋转轨迹与无穿透) |
| [法向响应](docs/contact.md#响应模型) | [Signorini 条件与恢复系数](docs/contact.md#法向与切向条件) · [冲量与线性互补（LCP）](docs/contact.md#刚体冲击与约束力) | [Hertz 接触与接触斑](docs/contact.md#柔顺性与接触斑) · [颗粒碰撞](docs/mpm.md#离散元与颗粒接触) |
| [摩擦与滑动](docs/contact.md#摩擦与验证) | [库仑摩擦与滚动阻力](docs/contact.md#法向与切向条件) · [摩擦锥与非光滑牛顿法](docs/contact.md#摩擦锥与非光滑求解) | [摩擦时间步](docs/integration.md#摩擦与接触) · [发束摩擦](docs/cloth.md#发束摩擦与液体) |
| [多接触与初始相交](docs/contact.md#多接触与初始相交) | [冲击区与密集接触](docs/contact.md#同时碰撞与密集接触) · [交线分析与解缠](docs/contact.md#交线侧别与解缠) | [堆叠](docs/rigid.md#堆叠与迭代求解) · [分层穿衣](docs/cloth.md#防穿透与初始交叉) |
| [增量势接触（IPC）](docs/contact.md#增量势接触ipc) | [势垒与安全步长](docs/contact.md#计算环节) · [C-IPC 与刚体 IPC](docs/contact.md#文献与实现) · [并行优化与无势垒方法](docs/contact.md#并行优化与无势垒方法) | [几何可行性](docs/integration.md#增量势与几何可行性) · [接触势与梯度](docs/contact.md#接触势与梯度) |
| [跨介质接触](docs/contact.md#跨介质接触) | [刚柔、杆壳与异质固体](docs/coupling.md#异质固体与摩擦) · [压力、黏性与接触](docs/coupling.md#压力与接触联立) | [材料分离](docs/mpm.md#接触与材料分离) · [粒子与刚体](docs/sph.md#双向动量交换) |

#### 多物理场与界面

| [耦合系统](docs/coupling.md#多物理场耦合与相变) | 交换量与边界条件 | 表示与求解 |
| --- | --- | --- |
| [界面交换](docs/coupling.md#典型问题) | [材料间的力与通量](docs/models.md#材料间的交换) · [无滑移、跳跃与开放边界](docs/coupling.md#边界条件与交换) | [分区、整体与附加质量](docs/coupling.md#计算组织) · [耦合时间推进](docs/integration.md#耦合推进) |
| [界面与拓扑变化](docs/coupling.md#界面边界与拓扑变化) | [VOF、水平集与前沿追踪](docs/coupling.md#界面追踪) · [运动边界](docs/models.md#运动边界与界面) | [分裂、合并与重网格](docs/coupling.md#拓扑修改) · [固体切割](docs/solids.md#工具切割与拓扑更新) |
| 流固耦合（FSI） | [运动固体与双向压力](docs/coupling.md#不可压缩流与运动固体) · [大形变固体](docs/fluids.md#流固耦合) · [薄壳与湿布](docs/cloth.md#薄片与其他介质) | [SPH、FEM 与 MPM 耦合](docs/coupling.md#粒子与异构离散) · [双向动量交换](docs/sph.md#双向动量交换) |
| 多相与混合物 | [压力跳跃与表面张力](docs/coupling.md#多相流与表面张力) · [组分输运与自由能](docs/coupling.md#混合物与组分输运) | [分散相与分层相](docs/fluids.md#多相流与混溶) · [多相粒子](docs/sph.md#多相与非牛顿流体) |
| 润湿与渗流 | [三相接触线与黏附](docs/coupling.md#毛细作用与接触线) · [表面活性剂与泡膜](docs/coupling.md#气泡与泡膜) | [多孔体与湿纤维](docs/coupling.md#润湿纤维与多孔介质) · [毛细桥与沉积物](docs/coupling.md#泥沙与多相颗粒) |
| 热与反应 | [潜热、凝固与蒸发](docs/coupling.md#热输运与相变) · [火焰传播与表面燃烧](docs/coupling.md#反应与燃烧) | [粒子热输运](docs/sph.md#热输运与多孔介质) · [热力耦合](docs/mpm.md#黏弹性与多场材料) · [林火](docs/terrain.md#植被燃烧与火场) |
| 电磁与力学 | [电场击穿、磁化与磁力](docs/coupling.md#电磁场与力学) · [磁性自由表面](docs/fluids.md#磁流体) | [磁弹性壳](docs/solids.md#主动材料与流固作用) · [刚体磁相互作用](docs/rigid.md#流体场与破坏) |
| 跨尺度与跨区域 | [远近场、离散与连续介质的耦合](docs/coupling.md#跨尺度与分布式耦合) · [粒子与背景网格](docs/models.md#粒子与背景网格) | [高度场与破碎波](docs/fluids.md#破碎波与跨尺度水体) · [跨区数据交换](docs/solvers.md#并行与负载均衡) |

#### 反演、设计与控制

| [反问题](docs/inverse.md#控制设计与反问题) | [未知量与求解方法](docs/inverse.md#方法索引) | [观测与应用](docs/inverse.md#问题索引) |
| --- | --- | --- |
| [参数辨识](docs/inverse.md#实验观测与重建) | [参数化、观测与先验](docs/inverse.md#参数化与观测) · [可辨识性](docs/inverse.md#辨识与验证) · [集合滤波与 CMA-ES](docs/inverse.md#求解路径) | [材料与系统辨识](docs/inverse.md#材料与系统辨识) · [校准与不确定性](docs/models.md#校准与不确定性) |
| 从观测到模拟 | [图像、深度与体数据](docs/inverse.md#图像与体数据) · [声音与跨模态观测](docs/inverse.md#声音与跨模态观测) | [烟雾重建](docs/fluids.md#观测重建与参数辨识) · [植物重建](docs/terrain.md#植物重建与编辑) · [声音反演](docs/sound.md#物体辨识与反向拟音) |
| [运动控制](docs/inverse.md#运动与控制) | [时空约束与轨迹优化](docs/inverse.md#时空控制与轨迹优化) · [刚体与角色控制](docs/inverse.md#刚体与角色控制) | [运动编辑](docs/rigid.md#轨迹编辑与逆向搜索) · [逆向控制](docs/characters.md#轨迹优化与逆向控制) · [灵巧操作](docs/characters.md#末端接触与操作) |
| 动画引导与编辑 | [目标形变、密度与控制力](docs/inverse.md#变形与流体控制) · [流场引导与细节保留](docs/fluids.md#运动控制与编辑) | [断裂方向设计](docs/solids.md#碎块与断裂控制) · [地形编辑](docs/terrain.md#地形生成与编辑) · [音色设计](docs/sound.md#材料与几何设计) |
| [形状与制造](docs/inverse.md#几何材料与制造) | [逆弹性与预变形](docs/inverse.md#静止形状与预变形) · [拓扑优化与微结构设计](docs/inverse.md#拓扑与材料设计) | [无下垂初始化](docs/cloth.md#毛发几何与静止形态) · [纸样](docs/cloth.md#款式与缝合) · [材料设计](docs/solids.md#实测与材料设计) |
| 机构与软体机器人 | [形态搜索、柔顺机构与充气驱动](docs/inverse.md#机构与软体机器人) · [形态与步态协同](docs/characters.md#形态与多足运动) | [软体控制](docs/learning.md#流体与软体控制) · [可微材料点](docs/mpm.md#可微模拟与材料辨识) |

#### 可微模拟

| [求导对象](docs/inverse.md#可微模拟) | 导数与算法 | 应用与检验 |
| --- | --- | --- |
| 状态与残差 | [JVP、VJP、展开迭代与隐式微分](docs/inverse.md#导数对象) · [线性系统与轨迹伴随](docs/inverse.md#残差轨迹与事件) | [自动微分与检查点](docs/inverse.md#代表路线) · [梯度检验](docs/inverse.md#梯度检验) |
| 接触与事件 | [摩擦、互补与事件时刻](docs/inverse.md#刚体摩擦与接触求导) · [接触梯度](docs/contact.md#接触势与梯度) | [多体导数](docs/rigid.md#动力学导数) · [可微形变](docs/solids.md#可微形变与自接触) · [织物参数拟合](docs/cloth.md#捕获材料与逆问题) |
| 连续场与粒子 | [流体与粒子求导](docs/inverse.md#流体与粒子求导) · [流映射与伴随控制](docs/fluids.md#可微流体与优化) | [可微 SPH](docs/sph.md#控制与可微模拟) · [材料辨识](docs/mpm.md#可微模拟与材料辨识) · [可微声学](docs/sound.md#声场重建与可微声学) |

#### 动画制作与细节

| 输入 | 模拟表示与驱动 | 几何与外观 |
| --- | --- | --- |
| 表面模型 | [体网格生成](docs/solids.md#体网格与复杂边界) · [非贴体嵌入](docs/models.md#嵌入与非贴体离散) | [变形图、控制权重与显示面](docs/models.md#几何与状态表示) |
| 角色与服饰 | [动捕与参考动作](docs/characters.md#运动数据与参考生成) · [纸样与缝合](docs/cloth.md#款式与缝合) | [双四元数蒙皮与皮肤形变](docs/characters.md#体积组织与皮肤) · [褶皱迁移](docs/cloth.md#降阶细节迁移与预测) |
| 发型与植被 | [发丝静止形态](docs/cloth.md#毛发几何与静止形态) · [点云与可模拟植物](docs/terrain.md#植物重建与编辑) | [导发插值](docs/cloth.md#发束摩擦与液体) · [风致运动](docs/terrain.md#枝叶力学与风动画) |
| 流体粒子与体场 | [等值面与屏幕空间重建](docs/fluids.md#液面重建) · [体数据与参与介质](docs/fluids.md#体数据与图像) | [上采样与风格迁移](docs/learning.md#流动细节与界面) · [喷雾与白水](docs/fluids.md#气泡泡沫与白水) |
| 场景与缓存 | [Alembic、OpenUSD 与 UsdPhysics](docs/software.md#制作与实验环境) · [单位与尺度](docs/models.md#量纲与相似性) | [稀疏体素](docs/solvers.md#稀疏存储与装配) · [OpenVDB 与 NanoVDB](docs/fluids.md#体数据与图像) |

[返回研究地图](#研究地图) · [跨专题算例](#跨专题算例) · [分专题资源](#分专题资源)

### 计算方法

#### 建模与空间离散

| [建模与几何](docs/models.md#物理建模与几何表示) | [状态与离散](docs/models.md#方法索引) | [对应系统](docs/models.md#问题索引) |
| --- | --- | --- |
| 运动方程与尺度 | [离散力学与连续介质](docs/models.md#运动与材料) · [量纲分析、Reynolds 数与 Froude 数](docs/models.md#量纲与相似性) | [转动惯量](docs/rigid.md#质量惯量与转动) · [Euler、Navier–Stokes 与可压缩流](docs/fluids.md#方程与表示) |
| 本构与降维 | [应变能与材料历史](docs/models.md#应变与本构) · [曲线、膜与薄壳](docs/models.md#曲线与薄壳) | [三维超弹性](docs/solids.md#代表文献) · [曲率能](docs/cloth.md#壳能量与曲率) · [杆的弯扭](docs/cloth.md#中心线截面与材料标架) |
| 几何与运动描述 | [拉格朗日、欧拉、ALE 与嵌入表面](docs/models.md#几何与状态表示) · [Delaunay 剖分与体网格](docs/models.md#网格生成与离散几何) | [复杂边界](docs/solids.md#体网格与复杂边界) · [地表几何](docs/terrain.md#地表表示与几何) |
| [网格与空间算子](docs/models.md#网格与空间算子) | [离散 Laplace 算子与外微分](docs/models.md#离散几何算子) · [有限差分 FDM、有限体积 FVM 与谱方法](docs/models.md#网格离散) | [交错网格 MAC、DG 与虚单元 VEM](docs/fluids.md#网格与几何离散) · [曲面流动](docs/fluids.md#曲面流) |
| 弱式与边界 | [混合有限元与体积锁定](docs/models.md#体积离散与锁定) · [非贴体离散、BEM 与 XFEM](docs/models.md#嵌入与非贴体离散) | [单元求积](docs/solids.md#单元与数值积分) · [切割](docs/solids.md#工具切割与拓扑更新) · [声辐射](docs/sound.md#声辐射与传递) |
| [粒子、场与界面](docs/models.md#粒子场与界面) | [核近似与无网格法](docs/models.md#核近似与无网格法) · [粒子与网格传递](docs/models.md#粒子与背景网格) · [显式与隐式界面](docs/models.md#运动边界与界面) | [SPH 与 MPS](docs/fluids.md#粒子流体与不可压缩性) · [点采样固体](docs/solids.md#无网格欧拉与边界方法) |

#### 输运与压力

| [流体离散](docs/fluids.md#物理模型与空间离散) | 算法 | 交叉方法 |
| --- | --- | --- |
| [对流与耗散](docs/fluids.md#输运压力与涡量) | [半拉格朗日法、Stable Fluids、BFECC 与 MacCormack](docs/fluids.md#对流与数值耗散) | [守恒输运](docs/models.md#压力投影与输运) · [算子分裂](docs/integration.md#算子分裂) |
| 长时间输运 | [流映射（Flow Maps）、BiMocq² 与协向量](docs/fluids.md#流映射flow-maps) | [神经与粒子流映射 NFM、PFM](docs/fluids.md#开源实现) · [流映射求导](docs/fluids.md#可微流体与优化) |
| 不可压缩性 | [压力投影、GFM 与切割单元](docs/fluids.md#压力投影与边界) · [无散与密度约束](docs/integration.md#压力与密度约束) | [压力与黏性系统](docs/solvers.md#压力与扩散) · [边界条件](docs/coupling.md#边界条件与交换) |
| 涡量与湍流 | [涡量约束、涡粒子、涡丝与涡片](docs/fluids.md#涡旋与湍流) · [粒子黏性与涡量细化](docs/sph.md#黏性与涡量) | [流体谱降阶](docs/fluids.md#降阶与谱方法) · [粗网格误差校正](docs/learning.md#离散算子闭合与校正) |
| 动理学方法 | [格子玻尔兹曼法（LBM）](docs/fluids.md#格子玻尔兹曼法) · [动理学通量重构](docs/fluids.md#网格与几何离散) | [多相动理学](docs/coupling.md#多相流与表面张力) · [固体边界耦合](docs/coupling.md#粒子与异构离散) |

#### 粒子与网格

| 方法 | 离散与更新 | 边界、误差与应用 |
| --- | --- | --- |
| [光滑粒子法（SPH）](docs/sph.md#粒子离散的适用范围) | [核函数、一致性、δ-SPH 与粒子位移](docs/sph.md#核函数与粒子分布) · [邻域搜索与自适应](docs/sph.md#邻域搜索与自适应) | [弹性体与颗粒](docs/sph.md#弹性体与颗粒) · [液面重建](docs/sph.md#薄层与液面重建) |
| SPH 压力求解 | [WCSPH、PCISPH、PBF、IISPH 与 DFSPH](docs/sph.md#压力与不可压缩性) | [密度与散度投影](docs/integration.md#压力与密度约束) · [溃坝与静水验证](docs/sph.md#数据与基准) |
| [SPH 边界与耦合](docs/sph.md#黏性边界与耦合) | [虚粒子、密度图、体积图与开放边界](docs/sph.md#壁面与开放边界) · [双向作用力](docs/sph.md#双向动量交换) | [润湿](docs/sph.md#表面张力与润湿) · [非牛顿流体](docs/sph.md#多相与非牛顿流体) · [热与渗流](docs/sph.md#热输运与多孔介质) |
| 粒子与网格传递 | [PIC、FLIP、APIC 与高阶传递](docs/fluids.md#粒子与网格传递) · [PolyPIC、角动量与耗散](docs/mpm.md#传递与材料误差) | [时空传递](docs/models.md#粒子与背景网格) · [流体材料点](docs/fluids.md#材料点法与流体) |
| [材料点法（MPM）](docs/mpm.md#材料点法mpm) | [P2G、网格更新与 G2P](docs/mpm.md#基本结构) · [GIMP、CPDI、MLS-MPM 与 CPIC](docs/mpm.md#代表文献) | [求积、网格穿越与锁定](docs/mpm.md#求积与网格穿越) · [应力更新 USF、USL 与 MUSL](docs/mpm.md#时间积分与稳定性) |
| 材料历史与分离 | [弹塑性与屈服条件](docs/mpm.md#弹塑性与屈服条件) · [多材料摩擦](docs/mpm.md#接触与材料分离) · [显式裂纹与相场](docs/mpm.md#裂纹与损伤) | [多场材料](docs/mpm.md#黏弹性与多场材料) · [FEM 与 MPM 耦合](docs/coupling.md#异质固体与摩擦) |

#### 时间积分与约束

| [时间推进](docs/integration.md#时间积分与稳定性) | [形式与算法](docs/integration.md#方法索引) | [系统与约束](docs/integration.md#问题索引) |
| --- | --- | --- |
| 单步与多步 | [欧拉法、Verlet 与 Newmark](docs/integration.md#方法对比) · [Runge–Kutta、BDF 与稳定域](docs/integration.md#单步法多步法与稳定域) | [CFL 条件与数值耗散](docs/integration.md#刚性与数值耗散) · [步长与迭代误差](docs/integration.md#时间步与迭代误差) |
| 几何与变分 | [离散作用量、辛结构与动量](docs/integration.md#几何与变分积分) · [后向欧拉与增量势](docs/integration.md#从时间步到优化) | [李群积分](docs/rigid.md#几何积分与约束姿态) · [非线性弹性步](docs/solids.md#弹性时间步与非线性迭代) |
| 刚性与稳定性 | [显式、辛与隐式欧拉](docs/integration.md#方法对比) · [广义 α 法与指数积分](docs/integration.md#刚性与数值耗散) | [隐式布料](docs/cloth.md#隐式更新与投影) · [材料点稳定性](docs/mpm.md#时间积分与稳定性) |
| [分裂与多速率](docs/integration.md#分裂投影与多尺度时间步) | [Strang 分裂与 IMEX](docs/integration.md#算子分裂) · [子步、局部步长与异步更新](docs/integration.md#多速率与异步更新) | [耦合推进](docs/integration.md#耦合推进) · [异步接触](docs/contact.md#同时碰撞与密集接触) |
| [约束与投影](docs/integration.md#约束投影与优化框架) | [完整、非完整与柔顺约束](docs/integration.md#约束形式) · [Baumgarte、SHAKE 与 RATTLE](docs/integration.md#漂移与一致初始化) | [关节漂移](docs/rigid.md#闭环关节与驱动) · [乘子与鞍点系统](docs/solvers.md#鞍点与约束系统) |
| 位置与应变 | [基于位置的动力学（PBD、XPBD）](docs/integration.md#pbd-与-xpbd) · [离散材料约束](docs/integration.md#离散材料约束) | [布料限伸](docs/cloth.md#隐式更新与投影) · [位置流体 PBF](docs/sph.md#压力与不可压缩性) |
| 局部与全局迭代 | [投影动力学（PD）与 ADMM](docs/integration.md#投影动力学及其推广) · [局部投影与全局矩阵](docs/integration.md#局部与全局更新) | [分块与原始对偶更新](docs/integration.md#分块与原始对偶更新) · [固定点加速](docs/solvers.md#加速与分裂) |
| [非光滑事件](docs/integration.md#非光滑事件与接触) | [事件驱动与固定时步](docs/integration.md#碰撞与时步推进) · [冲量与摩擦](docs/integration.md#摩擦与接触) | [增量势与几何可行性](docs/integration.md#增量势与几何可行性) · [连续检测](docs/contact.md#连续碰撞检测) |

#### 线性与非线性求解

| [系统与问题](docs/solvers.md#数值求解与优化) | [主要算法](docs/solvers.md#方法索引) | [结构与应用](docs/solvers.md#问题索引) |
| --- | --- | --- |
| 稀疏直接法 | [Cholesky、LDLᵀ、LU 与 QR 分解](docs/solvers.md#线性系统与预条件) · [稀疏分解的更新与复用](docs/solvers.md#稀疏直接法) | [投影动力学全局步](docs/integration.md#局部与全局更新) |
| 线性迭代 | [Krylov 方法、CG、MINRES、GMRES 与 LSQR](docs/solvers.md#krylov-子空间法) | [正定性与 PCG](docs/solvers.md#线性系统与预条件) · [预条件、Jacobi 与不完全分解](docs/solvers.md#预条件与平滑) |
| 椭圆方程 | [压力与扩散](docs/solvers.md#压力与扩散) · [多层求解与域分解](docs/solvers.md#多层求解与域分解) · [几何多重网格与代数多重网格（AMG）](docs/solvers.md#几何与代数多重网格) | [压力边界](docs/fluids.md#压力投影与边界) · [混合弹性](docs/solids.md#近不可压缩与锁死) |
| KKT 与约束系统 | [鞍点与 Schur 补](docs/solvers.md#鞍点与约束系统) · [原始对偶迭代](docs/integration.md#分块与原始对偶更新) | [关节树](docs/rigid.md#正逆动力学) · [混合离散](docs/models.md#体积离散与锁定) |
| 非线性优化 | [非精确牛顿法、L-BFGS、Gauss–Newton 与 SQP](docs/solvers.md#非线性与分块迭代) | [投影牛顿法与 Hessian 修正](docs/solvers.md#曲率与牛顿方向) · [弹性求解](docs/solids.md#弹性时间步与非线性迭代) |
| 分裂与分块迭代 | [ADMM 与 Anderson 加速](docs/solvers.md#加速与分裂) · [顶点块下降 VBD 与 AVBD](docs/solvers.md#非线性与分块迭代) | [多色迭代与原始对偶更新](docs/integration.md#分块与原始对偶更新) |
| 单侧接触与摩擦 | [主动集、投影 Gauss–Seidel（PGS）与内点法](docs/solvers.md#接触迭代) · [非光滑牛顿法](docs/contact.md#摩擦锥与非光滑求解) | [互补问题](docs/rigid.md#接触力与互补步进) · [可行性与停止准则](docs/solvers.md#收敛与停止准则) |

#### 降阶、自适应与并行

| [规模与计算成本](docs/solvers.md#降阶自适应与并行计算) | 算法与数据结构 | 应用 |
| --- | --- | --- |
| [模型降阶与 POD](docs/solvers.md#模型降阶与自适应) | [基空间、稀疏求积与 DEIM](docs/solvers.md#基空间与采样) · [接触与局部全空间](docs/solvers.md#接触与非线性降阶) | [模态与子空间](docs/solids.md#模态子空间与超降阶) · [非线性降阶](docs/learning.md#潜空间与连续表示) |
| 流体降阶 | [快照投影、特征场与局部谱基](docs/solvers.md#流体与谱降阶) · [谱方法与降阶模拟](docs/fluids.md#降阶与谱方法) | [降阶控制](docs/fluids.md#可微流体与优化) · [潜空间流体](docs/learning.md#网格与流体场) |
| 自适应离散 | [局部加密、重网格与刚化](docs/solvers.md#自适应离散) · [薄壳细化](docs/cloth.md#网格自适应与求解规模) | [粒子分裂与合并](docs/sph.md#邻域搜索与自适应) · [稀疏网格与区域细化](docs/fluids.md#自适应与并行计算) |
| [计算架构](docs/solvers.md#计算架构) | [无矩阵算子与部分装配](docs/solvers.md#无矩阵算子与部分装配) · [稀疏存储、SPGrid 与 Taichi](docs/solvers.md#稀疏存储与装配) | [多核、SIMD 与 GPU](docs/solvers.md#多核向量化与-gpu) · [并行计算库](docs/software.md#线性代数与并行工具) |
| 分布式计算 | [负载均衡、时间并行与多 GPU](docs/solvers.md#并行与负载均衡) · [跨域耦合](docs/coupling.md#跨尺度与分布式耦合) | [稀疏材料点网格](docs/mpm.md#并行与自适应) · [多 GPU 碰撞](docs/cloth.md#摩擦与并行碰撞) |

[返回研究地图](#研究地图) · [跨专题算例](#跨专题算例) · [分专题资源](#分专题资源)

### 数据驱动与学习型模拟

#### 本构与动力学

| [学习对象](docs/learning.md#问题索引) | [表示与方法](docs/learning.md#方法索引) | 物理系统 |
| --- | --- | --- |
| [材料与本构](docs/learning.md#材料与本构) | [实测响应与神经本构](docs/learning.md#测量与本构) · [数据驱动均质化](docs/learning.md#均质化与多尺度) | [超弹性标定](docs/solids.md#实测与材料设计) · [纱线到布片](docs/cloth.md#均质化与几何重建) · [应力辨识](docs/mpm.md#可微模拟与材料辨识) |
| [状态与演化](docs/learning.md#状态表示与演化) | [状态与预测量](docs/learning.md#状态与预测量) · [稀疏辨识、神经 ODE 与哈密顿网络](docs/learning.md#结构先验与动力学发现) | [网格与流体场](docs/learning.md#网格与流体场) · [运动序列](docs/characters.md#运动数据与参考生成) |
| 图神经网络与粒子 | [连续卷积、GNS 与 MeshGraphNets](docs/learning.md#粒子与图网络) · [多层衣物](docs/learning.md#布料与衣物) | [粒子预测与控制](docs/sph.md#控制与可微模拟) · [服装形变预测](docs/cloth.md#降阶细节迁移与预测) |
| [降阶与长时预测](docs/learning.md#表示降阶与滚动预测) | [潜空间与连续表示](docs/learning.md#潜空间与连续表示) · [神经算子、DeepONet 与 FNO](docs/learning.md#神经算子) | [多步训练与滚动误差](docs/learning.md#多步训练与滚动预测) · [神经子空间](docs/solvers.md#接触与非线性降阶) |

#### 混合求解与控制

| 任务 | 模型与求解 | 交叉方向 |
| --- | --- | --- |
| [混合求解](docs/learning.md#混合求解) | [Deep Ritz、PINN 与 PINO](docs/learning.md#物理信息网络与变分学习) · [离散算子与误差校正](docs/learning.md#离散算子闭合与校正) | [学习型迭代器与预条件](docs/learning.md#学习型迭代器) · [压力近似](docs/fluids.md#学习型求解与细节生成) |
| 细节与外观 | [超分辨率、风格迁移与界面跟踪](docs/learning.md#流动细节与界面) · [服装褶皱与虚拟试穿](docs/learning.md#布料与衣物) | [烟雾细节合成](docs/fluids.md#烟雾与燃烧) · [学习型地形](docs/terrain.md#反演与数据驱动地形) |
| [观测重建与控制](docs/learning.md#观测重建与控制) | [视频、声音与神经场反演](docs/learning.md#视频声音与参数反演) · [多视图与物理约束](docs/inverse.md#图像与体数据) | [视听合成](docs/sound.md#数据驱动声源) · [流场重建](docs/fluids.md#观测重建与参数辨识) |
| 策略与技能 | [模仿学习与生成式控制](docs/learning.md#角色与机器人控制) · [流体与软体控制](docs/learning.md#流体与软体控制) | [动作跟踪](docs/characters.md#强化学习与示例跟踪) · [技能组合](docs/characters.md#运动先验与技能组合) · [机器人设计](docs/inverse.md#机构与软体机器人) |

### 跨专题算例

| 场景 | 物理问题 | 离散与求解 | 观测量 |
| --- | --- | --- | --- |
| 多层堆叠 | [持续接触](docs/rigid.md#接触力与互补步进) · [干摩擦](docs/contact.md#摩擦锥与非光滑求解) | [序列冲量](docs/rigid.md#堆叠与迭代求解) · [投影迭代](docs/solvers.md#接触迭代) | [互补残差、抖动与穿透](docs/contact.md#评价) |
| 弹性体碰撞 | [四面体弹性](docs/solids.md#从连续模型到离散计算) · [IPC](docs/contact.md#增量势接触ipc) | [后向欧拉](docs/integration.md#从时间步到优化) · [投影牛顿法](docs/solvers.md#曲率与牛顿方向) | [最小间距](docs/contact.md#计算环节) · [能量变化与残差](docs/solvers.md#收敛与停止准则) |
| 薄片折叠 | [弯曲能](docs/cloth.md#壳能量与曲率) · [厚度与自接触](docs/cloth.md#接触厚度与解缠) | [C-IPC](docs/contact.md#文献与实现) · [初始解缠](docs/contact.md#交线侧别与解缠) | [层间距、交线长度与静滑切换](docs/cloth.md#多尺度表示与材料验证) |
| 雪层堆积与破坏 | [压实与破坏](docs/mpm.md#雪与雪崩) · [塑性历史](docs/mpm.md#弹塑性与屈服条件) | [材料点法](docs/mpm.md#基本结构) · [APIC 传递](docs/models.md#粒子与背景网格) | [弱层塌陷位移与传播速度](docs/mpm.md#数据与基准) |
| 不可压缩液体 | [自由表面](docs/fluids.md#自由表面与多尺度) · [壁面通量](docs/coupling.md#边界条件与交换) | [FLIP](docs/fluids.md#粒子与网格传递) · [压力求解](docs/solvers.md#压力与扩散) | [速度散度、体积与动能](docs/fluids.md#数值检验) |
| 水槽溃坝 | [溃坝实验](docs/fluids.md#数据与基准) · [固壁边界](docs/sph.md#壁面与开放边界) | [DFSPH](docs/sph.md#压力与不可压缩性) · [邻域搜索](docs/sph.md#邻域搜索与自适应) | [前沿位置、水位与压力](docs/sph.md#数据与基准) |
| 水流绕弹性板 | [流固界面](docs/coupling.md#不可压缩流与运动固体) · [弹性体](docs/solids.md#主动材料与流固作用) | [分区迭代](docs/coupling.md#计算组织) · [耦合推进](docs/integration.md#耦合推进) | [板端位移、升阻力与振幅](docs/coupling.md#数据与基准) |
| 湿布与毛发 | [毛细渗流](docs/coupling.md#润湿纤维与多孔介质) · [发束摩擦](docs/cloth.md#发束摩擦与液体) | [粒子吸液](docs/sph.md#热输运与多孔介质) · [液体与纤维耦合](docs/fluids.md#毛发织物与多孔介质) | [织物储液、附着液膜与流出量](docs/coupling.md#数据与基准) |
| 河床与泥沙 | [浅水波](docs/fluids.md#海浪与浅水) · [固液颗粒](docs/coupling.md#泥沙与多相颗粒) | [汇流](docs/terrain.md#水系提取与地形度量) · [侵蚀与沉积](docs/terrain.md#水力侵蚀与泥沙) | [高程变化、水量与泥沙收支](docs/terrain.md#数据与基准) |
| 风吹树枝 | [分枝形态](docs/terrain.md#植物形态与发育) · [地表风场](docs/fluids.md#云与大气) | [弹性杆](docs/cloth.md#中心线截面与材料标架) · [风载与枝叶运动](docs/terrain.md#枝叶力学与风动画) | [静挠度、固有频率与相位](docs/terrain.md#数据与基准) |
| 撞击发声 | [冲击](docs/rigid.md#冲击与恢复) · [接触激励](docs/sound.md#冲击与持续接触) | [振动模态](docs/sound.md#振动模态与降阶) · [声辐射](docs/sound.md#声辐射与传递) · [声线追踪](docs/sound.md#几何声学) | [频谱峰、衰减与到达时刻](docs/sound.md#实现与可重复实验) |
| 双足抗扰 | [关节驱动](docs/rigid.md#闭环关节与驱动) · [步态反馈](docs/characters.md#反馈与步态) | [示例跟踪](docs/characters.md#强化学习与示例跟踪) · [策略学习](docs/learning.md#角色与机器人控制) | [足滑、恢复步数与成功率](docs/characters.md#对照实验) |
| 织物材料反演 | [动态捕获](docs/cloth.md#捕获材料与逆问题) · [参数辨识](docs/inverse.md#材料与系统辨识) | [本构学习](docs/learning.md#测量与本构) · [梯度检验](docs/inverse.md#梯度检验) | [留出载荷下的形状与力](docs/inverse.md#数据与基准) |
| 烟羽重建与预测 | [烟羽多视图数据](docs/fluids.md#数据与基准) · [多视图观测](docs/inverse.md#图像与体数据) | [密度与速度重建](docs/fluids.md#观测重建与参数辨识) · [多步预测](docs/learning.md#多步训练与滚动预测) | [留出视角误差](docs/software.md#流体材料与界面) · [散度与长期漂移](docs/learning.md#误差与物理约束) |

### 验证与性能

| [检验对象](docs/models.md#精度稳定性与计算性能) | 对照与指标 | 基准与实验 |
| --- | --- | --- |
| 模型与离散 | [分离模型、空间、时间与迭代误差](docs/models.md#误差分解) · [测量误差与不确定性](docs/models.md#校准与不确定性) | [制造解与解析流](docs/models.md#数据与基准) · [补片试验与 Cook 膜](docs/solids.md#评价与实现) · [振子与双摆](docs/integration.md#数据与基准) |
| [刚体与接触](docs/rigid.md#基准场景与计算成本) | [动量漂移与关节误差](docs/rigid.md#守恒与代价) · [漏检、起滑阈值与穿透](docs/contact.md#评价) | [跨引擎比较](docs/rigid.md#跨引擎比较) · [CCD 与接触基准](docs/contact.md#实现与数据集) |
| [流体与材料](docs/fluids.md#计算规模与验证) | [通量、体积与耗散](docs/fluids.md#数值检验) · [密度与核一致性](docs/sph.md#数据与基准) | [跨网格弹性波](docs/mpm.md#数据与基准) · [静滴、浮体与上升气泡](docs/coupling.md#数据与基准) |
| [控制与运动](docs/characters.md#控制与运动评估) | [跟踪误差、足滑与扰动恢复](docs/characters.md#对照实验) · [运动感知与自然度](docs/characters.md#运动与感知研究) | [动捕、肌骨与模仿测试](docs/characters.md#运动数据与基准) |
| [声音与感知](docs/sound.md#评价与资料) | [视听同步、定位与材料辨认](docs/sound.md#听觉与视听评价) · [数值正确性与感知](docs/models.md#数值正确性与感知) | [薄板敲击、气泡与房间脉冲](docs/sound.md#实现与可重复实验) |
| 反演与梯度 | [参数相关性与留出工况](docs/inverse.md#辨识与验证) · [方向导数与差分步长](docs/inverse.md#梯度检验) | [载荷、视角与接触事件](docs/inverse.md#数据与基准) |
| [学习模型](docs/learning.md#模型评估) | [数据划分与外推](docs/learning.md#数据划分与外推) · [滚动误差与物理约束](docs/learning.md#误差与物理约束) · [基线与训练成本](docs/learning.md#基线与成本) | [分辨率迁移与长程预测](docs/learning.md#数据与基准) |
| 计算成本与复现 | [残差与停止条件](docs/solvers.md#收敛与停止准则) · [精度、耗时与内存](docs/models.md#典型权衡) · [可复现实验](docs/models.md#可复现实验) | [稀疏矩阵与 HPCG](docs/solvers.md#数据与基准) · [误差定位](docs/guide.md#误差定位) · [复现记录](docs/guide.md#复现记录) |

[返回研究地图](#研究地图) · [学习指南](#学习指南) · [资源索引](#资源索引)

## 资源索引

[课程与文献](#课程与文献) · [软件与数据](#软件与数据) · [分专题资源](#分专题资源) · [研究者与团队](#研究者与团队)

### 课程与文献

| 资源 | 入口 |
| --- | --- |
| [按专题选课](docs/courses.md#按专题选课) | [物理系统](docs/courses.md#物理系统) · [计算方法](docs/courses.md#计算方法) · [数值计算与先修课](docs/courses.md#数值计算与先修课程) · [课程作业](docs/courses.md#课程作业) · [入门论文](docs/courses.md#入门论文对应表) |
| [课程与公开课](docs/courses.md#课程与公开课) | [中文课程](docs/courses.md#中文课程) · [大学课程与讲义](docs/courses.md#大学课程与讲义) · [中科大暑期课程](docs/courses.md#中国科学技术大学暑期课程) |
| [讲座与研讨会](docs/courses.md#专题课程与讲座) | [国际会议课程](docs/courses.md#国际会议课程) · [专题讲义与研讨会](docs/courses.md#专题讲义与研讨会) |
| [教材与综述](docs/literature.md#教材与综述) | [综合教材](docs/literature.md#综合教材) · [专题教材](docs/literature.md#专题教材) · [数学与科学计算](docs/literature.md#数学与科学计算) · [综述与系统教程](docs/literature.md#综述与系统教程) |
| 专题综述 | [刚体与接触](docs/literature.md#刚体与接触) · [变形与细结构](docs/literature.md#变形与细结构) · [流体与多物理场](docs/literature.md#流体与多物理场) |
| [自然现象与计算专题](docs/literature.md#自然现象声音与计算专题) | [地形、声音与角色](docs/literature.md#自然现象与角色) · [建模与求解](docs/literature.md#建模与求解) · [反问题与学习](docs/literature.md#反问题与学习) |
| [论文与代码检索](docs/literature.md#会议期刊与检索) | [会议与专题渠道](docs/literature.md#会议与专题渠道) · [期刊与论文集](docs/literature.md#期刊与论文集) · [文献库与引文](docs/literature.md#文献与代码检索) · [中文社区与历史资料](docs/literature.md#中文社区与历史资料) |
| 论文目录与复现 | [Physics-Based Animation](https://www.physicsbasedanimation.com/) · [Ke-Sen Huang](https://kesen.realtimerendering.com/) · [Graphics Replicability](https://github.com/GraphicsReplicability/replicability.graphics) |

### 软件与数据

| 类别 | 入口 |
| --- | --- |
| 引擎与算法库 | [刚体与多体](docs/software.md#刚体与多体) · [变形体与接触](docs/software.md#变形体与接触) · [自然现象与角色](docs/software.md#自然现象与角色) · [可微与学习型模拟](docs/software.md#可微与学习型模拟) |
| 固体与几何 | [几何与空间离散](docs/software.md#几何与空间离散) · [弹性、布料与杆](docs/software.md#弹性布料与杆) · [几何检测与接触求解](docs/software.md#几何检测与接触求解) |
| [流体与连续介质](docs/software.md#流体与连续介质) | [网格、传递与输运](docs/software.md#网格传递与输运) · [SPH、MPM 与多场耦合](docs/software.md#光滑粒子材料点与耦合) |
| 工程与制作 | [线性代数与并行工具](docs/software.md#线性代数与并行工具) · [动画制作、场景格式与实验环境](docs/software.md#制作与实验环境) |
| [实验数据与基准](docs/software.md#专题实现与实验数据) | [几何、接触与结构](docs/software.md#几何接触与结构) · [流体与界面实验（SPHERIC、ScalarFlow、Turek–Hron）](docs/software.md#流体材料与界面) · [运动、声音与地貌](docs/software.md#运动声音与地貌) |

### 分专题资源

| 专题 | 参考资料 | 实现 | 数据与验证 |
| --- | --- | --- | --- |
| [刚体与多体](docs/rigid.md#刚体综述与实现) | [综述](docs/rigid.md#教材与综述) · [讲义](docs/rigid.md#课程与实现) | [MuJoCo 与 RBDL](docs/rigid.md#多体算法库与引擎) | [跨引擎比较](docs/rigid.md#跨引擎比较) · [守恒与代价](docs/rigid.md#守恒与代价) |
| [变形体与有限元](docs/solids.md#文献课程与实现) | [弹性与断裂](docs/solids.md#基础与综述) · [课程](docs/courses.md#物理系统) | [Vega FEM 与 PolyFEM](docs/solids.md#课程代码与基准) | [补片、锁死与翻转](docs/solids.md#评价与实现) |
| [布料与细结构](docs/cloth.md#文献代码与数据) | [针织与毛发综述](docs/cloth.md#教材与综述) | [ARCSim 与 DisMech](docs/cloth.md#课程与软件) | [拉伸、垂坠与摩擦](docs/cloth.md#多尺度表示与材料验证) |
| [流体动画](docs/fluids.md#文献与实现) | [教材与综述](docs/fluids.md#教材与综述) · [讲义](docs/fluids.md#课程与讲义) | [Mantaflow 与 Jet](docs/fluids.md#开源实现) | [烟羽与溃坝](docs/fluids.md#数据与基准) · [数值检验](docs/fluids.md#数值检验) |
| [SPH](docs/sph.md#专题索引) | [综述](docs/sph.md#教材与综述) · [教程](docs/sph.md#课程与讲义) | [SPlisHSPlasH 与 PySPH](docs/sph.md#开源实现) | [静水与溃坝](docs/sph.md#数据与基准) |
| [MPM 与颗粒](docs/mpm.md#专题索引) | [材料点综述](docs/mpm.md#教材与综述) · [MPM 讲义](docs/mpm.md#课程与讲义) | [Taichi MPM、Ziran 与 Chrono](docs/mpm.md#开源实现) | [颗粒柱、雪层与塑性体](docs/mpm.md#数据与基准) |
| [多物理场](docs/coupling.md#专题索引) | [耦合综述](docs/coupling.md#教材与综述) · [课程](docs/coupling.md#课程与讲义) | [preCICE、STARK 与 El Topo](docs/coupling.md#开源实现) | [流固与上升气泡](docs/coupling.md#数据与基准) |
| [地形与植被](docs/terrain.md#专题索引) | [教材](docs/terrain.md#教材与综述) · [专题讲义](docs/terrain.md#课程与讲义) | [Landlab 与 L-Py](docs/terrain.md#开源实现) | [高程数据与 ICTree](docs/terrain.md#数据与基准) |
| [物理声音](docs/sound.md#专题索引) | [声学综述](docs/sound.md#教材与综述) · [讲义](docs/sound.md#课程与讲义) | [ModalSound 与 Steam Audio](docs/sound.md#开源实现) | [声源、房间与双耳数据](docs/sound.md#数据与基准) · [声学实验](docs/sound.md#实现与可重复实验) |
| [角色与生物运动](docs/characters.md#实现与对照实验) | [综述](docs/characters.md#综述) · [课程](docs/courses.md#物理系统) | [DeepMimic 与 OpenSim](docs/characters.md#课程与实现) | [AMASS 与肌骨数据](docs/characters.md#运动数据与基准) |
| [碰撞与接触](docs/contact.md#综述实现与基准) | [检测与接触力学](docs/contact.md#教材课程与综述) | [FCL 与 IPC Toolkit](docs/contact.md#实现与数据集) | [连续检测与摩擦试验](docs/contact.md#评价) |
| [反演与求导](docs/inverse.md#资料与实验) | [综述](docs/inverse.md#教材与综述) · [优化与求导](docs/inverse.md#课程与讲义) | [JAX、DiffPD 与 ΦFlow](docs/inverse.md#实现与工具) | [织物、影像与声音](docs/inverse.md#数据与基准) |
| [建模与离散](docs/models.md#学习与实现) | [教材](docs/models.md#教材与综述) · [几何讲义](docs/models.md#课程与讲义) | [TetGen、libigl 与 MFEM](docs/models.md#实现与工具) | [解析解与实验](docs/models.md#数据与基准) · [复现条件](docs/models.md#可复现实验) |
| [时间积分与约束](docs/integration.md#资料与实验) | [书目](docs/integration.md#教材与综述) · [初值](docs/integration.md#基础与延伸) · [约束](docs/integration.md#课程与讲义) | [SUNDIALS 与 DiffPD](docs/integration.md#实现与工具) | [振子、双摆与投影](docs/integration.md#数据与基准) |
| [数值求解与并行](docs/solvers.md#资料与实验) | [数值优化](docs/solvers.md#教材与综述) · [迭代法讲义](docs/solvers.md#课程与讲义) | [PETSc 与 hypre](docs/solvers.md#实现与工具) | [矩阵集、HPCG 与应用算例](docs/solvers.md#数据与基准) |
| [学习型模拟](docs/learning.md#数据实现与基准) | [综述](docs/learning.md#教材与综述) · [课程与示例](docs/learning.md#课程与讲义) | [GNS 与 DeepXDE](docs/learning.md#实现与工具) | [PDEBench 与 The Well](docs/learning.md#数据与基准) |

### 研究者与团队

[研究者名录](docs/people.md) · [A–D](docs/people.md#names-ad) · [E–H](docs/people.md#names-eh) · [I–L](docs/people.md#names-il) · [M–R](docs/people.md#names-mr) · [S–Z](docs/people.md#names-sz) · [研究团队与实验室](docs/people.md#研究团队)

[返回页首](#awesome-simulation) · [研究地图](#研究地图) · [资源索引](#资源索引)

[历史资料](https://github.com/Housz/awesome-simulation/blob/a5d7003d1ace87a3d35340826f194caaede53bc6/README.md) · [问题反馈](https://github.com/Housz/awesome-simulation/issues)

感谢 [@Xayah](https://www.zhihu.com/people/f85784fe67a5105f265aed3a791f2c8d)、[@胡虎互护呼](https://www.zhihu.com/people/81508c1d5969bb797f8e3f9c94acf68b) 和 [@Minchen Li](https://www.zhihu.com/people/9f3ee58deeb19551bd92d9591e4503d7) 对本仓库的补充。
