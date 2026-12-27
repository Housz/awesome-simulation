# 布料、薄壳、杆与毛发

[English](en/cloth.md) · [首页](../README.md) · [研究地图](../README.md#研究地图) · [问题索引](#问题索引) · [教材与综述](#教材与综述) · [课程与软件](#课程与软件) · [多尺度表示与材料验证](#多尺度表示与材料验证) · [研究者与团队](people.md)

[布料与薄壳](#布料与薄壳) · [积分、限伸与细节](#积分限伸与细节) · [接触、厚度与解缠](#接触厚度与解缠) · [纱线与织物](#纱线与织物) · [杆与毛发](#杆与毛发) · [服装、标定与学习](#服装标定与学习) · [多尺度表示与材料验证](#多尺度表示与材料验证) · [文献、代码与数据](#文献代码与数据)

## 问题索引

| 对象与任务 | 技术路线 |
| --- | --- |
| 垂坠、拉伸、剪切与弯曲 | [颗粒、弹簧与膜](#颗粒弹簧与膜) · [壳能量与曲率](#壳能量与曲率) |
| 硬材料、大步长、细皱纹和撕裂 | [隐式更新与投影](#隐式更新与投影) · [网格自适应与求解规模](#网格自适应与求解规模) · [褶皱、折叠与破坏](#褶皱折叠与破坏) |
| 多层缠结、摩擦、自碰撞与液体 | [防穿透与初始交叉](#防穿透与初始交叉) · [摩擦与并行碰撞](#摩擦与并行碰撞) · [薄片与其他介质](#薄片与其他介质) |
| 针织、机织、线圈拓扑与均质化 | [纱线动力学](#纱线动力学) · [针脚与制造](#针脚与制造) · [均质化与几何重建](#均质化与几何重建) |
| 扭转、卷曲、滑动、成束与湿发 | [中心线、截面与材料标架](#中心线截面与材料标架) · [毛发几何与静止形态](#毛发几何与静止形态) · [发束、摩擦与液体](#发束摩擦与液体) |
| 裁片设计、参数辨识与角色穿衣 | [款式与缝合](#款式与缝合) · [捕获、材料与逆问题](#捕获材料与逆问题) · [降阶、细节迁移与预测](#降阶细节迁移与预测) |
| 观测尺度、基准和误差 | [多尺度表示与材料验证](#多尺度表示与材料验证) |
| 书目、课程、实现与实测 | [教材与综述](#教材与综述) · [课程与软件](#课程与软件) |

## 布料与薄壳

### 颗粒、弹簧与膜

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 几何垂坠 | Weil（1986）· [The Synthesis of Cloth Objects](https://www.cs.drexel.edu/~deb39/Classes/Papers/p49-weil.pdf) | 从悬挂点与悬链线构造布面 |
| 连续弹性 | Terzopoulos 等（1987）· [Elastically deformable models](https://authors.library.caltech.edu/records/xreq5-2e928) | 参数曲面上的拉伸与弯曲变形能 |
| 机织布垂坠 | Breen 等（1994）· [Predicting the drape of woven cloth using interacting particles](https://doi.org/10.1145/192161.192259) | 颗粒相互作用与织物弯曲测量 |
| 弹簧限伸 | Provot（1995）· [Deformation Constraints in a Mass-Spring Model to Describe Rigid Cloth Behaviour](https://www.cs.cornell.edu/courses/cs667/2005sp/readings/provot95.pdf) | 对过度伸长的弹簧施加长度修正 |
| 经纬方向 | Bourguignon、Cani（2000）· [Controlling Anisotropy in Mass-Spring Systems](https://doi.org/10.1007/978-3-7091-6344-3_9) | 在弹簧网络中控制材料的方向刚度 |
| 屈曲 | Choi、Ko（2002）· [Stable but responsive cloth](https://doi.org/10.1145/566654.566624) | 区分受拉与受压响应，处理压缩引起的屈曲 |
| 非线性拉伸 | Volino 等（2009）· [A simple approach to nonlinear tensile stiffness for accurate cloth simulation](https://doi.org/10.1145/1559755.1559762) | 将实测拉伸曲线引入布面内力 |
| 有限元重述 | Kim（2020）· [A Finite Element Formulation of Baraff‐Witkin Cloth](https://doi.org/10.1111/cgf.14111) | 由变形梯度求经纬拉伸与剪切能的导数 |

### 壳能量与曲率

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 离散壳 | Grinspun 等（2003）· [Discrete Shells](https://authors.library.caltech.edu/records/nagsj-q9097) | 三角网格上的静止二面角、弯曲和面内变形 |
| 折痕与皱纹 | Bridson 等（2003）· [Simulation of Clothing with Folds and Wrinkles](https://graphics.stanford.edu/papers/cloth2003/) | 以相邻三角形的相对弯曲塑造服装褶皱 |
| 等距弯曲 | Bergou 等（2006）· [A Quadratic Bending Model for Inextensible Surfaces](https://www.cs.columbia.edu/cg/pdfs/9-9_QuadBend.pdf) | 在近似等距假设下预计算二次弯曲算子 |
| 统一维度 | Martin 等（2010）· [Unified simulation of elastic rods, shells, and solids](https://doi.org/10.1145/1778765.1778776) | 对杆、壳和体使用同一弹性建模框架 |
| 弯曲稳定性 | Wang 等（2023）· [Stable Discrete Bending by Analytic Eigensystem and Adaptive Orthotropic Geometric Stiffness](https://doi.org/10.1145/3618372) | 分析弯曲能的特征系统，修正不定方向 |
| Kirchhoff–Love 壳 | Wen、Barbič（2023）· [Kirchhoff-Love Shells with Arbitrary Hyperelastic Materials](https://doi.org/10.1145/3618405) | 由三维超弹性本构构造薄壳响应 |
| 独立方向场 | Löschner 等（2024）· [Curved Three‐Director Cosserat Shells with Strong Coupling](https://doi.org/10.1111/cgf.15183) | 曲壳上的三向量 Cosserat 表示与强耦合 |
| 高阶连续性 | Meng 等（2026）· [Efficient B-Spline Finite Elements for Cloth Simulation](https://simulation-intelligence.github.io/BS-Cloth/) | 用 B 样条基函数计算面内变形与曲率 |
| 离散弯曲检验 | Chen 等（2026）· [Better Bending: Analysis, Construction and Verification of Discrete Bending Models for Kirchhoff-Love Shells](https://s2026.conference-schedule.org/presentation/?id=papers_1148&sess=sess102) | 比较曲率离散、构造方式和收敛行为 |
| 厚度方向 | Chen 等（2026）· [Beyond Kirchhoff-Love: A Volumetric Approach to Thin-Shell Mechanics](https://doi.org/10.1145/3842535) | 以体模型表示传统 Kirchhoff–Love 假设之外的变形 |

**相关研究者**　[David Baraff](people.md#p-baraff-david) · [Mathieu Desbrun](people.md#p-desbrun-mathieu) · [费昀 Raymond Yun Fei](people.md#p-fei-yun) · [Eitan Grinspun](people.md#p-grinspun-eitan) · [Rahul Narain](people.md#p-narain-rahul) · [Camille Schreck](people.md#p-schreck-camille) · [Tuur Stuyck](people.md#p-stuyck-tuur) · [Bin Wang](people.md#p-wang-bin) · [Andrew Witkin](people.md#p-witkin-andrew) · [Jingyu Zhou](people.md#p-zhou-jingyu)

**团队**　[Pixar Research](people.md#g-pixar)

**关联**　[单元与数值积分](solids.md#单元与数值积分) · [物理建模与几何表示](models.md#物理建模与几何表示)

## 积分、限伸与细节

### 隐式更新与投影

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 隐式积分 | Baraff、Witkin（1998）· [Large steps in cloth simulation](https://www.cs.cmu.edu/~baraff/papers/sig98.pdf) | 线性化内力，修正共轭梯度迭代以保持指定顶点约束 |
| 不可伸长 | Goldenthal 等（2007）· [Efficient simulation of inextensible cloth](https://doi.org/10.1145/1276377.1276438) | 速度更新后施加非线性约束投影 |
| 位置投影 | Müller 等（2007）· [Position Based Dynamics](https://www.sciencedirect.com/science/article/pii/S1047320307000065) | 按距离、弯曲和碰撞约束修正位置 |
| 多分辨率限伸 | Wang 等（2010）· [Multi-resolution isotropic strain limiting](https://doi.org/10.1145/1882261.1866182) | 用奇异值限制面内主伸长，跨层传播修正 |
| 弹簧局部全局法 | Liu 等（2013）· [Fast simulation of mass-spring systems](https://www.tiantianliu.cn/papers/liu13fast/liu13fast.html) | 局部更新弹簧方向，全局求位置 |
| 投影动力学 | Bouaziz 等（2014）· [Projective dynamics: fusing constraint projections for fast simulation](https://tiantianliu.cn/papers/bouaziz14projective/bouaziz14projective.html) | 以约束投影和惯性能量联合更新 |
| 方向限伸 | Ma 等（2015）· [Anisotropic Strain Limiting for Quadrilateral and Triangular Cloth Meshes](https://doi.org/10.1111/cgf.12689) | 三角形和四边形上分别限制经纬应变 |
| 柔顺性 | Macklin 等（2016）· [XPBD: Position-Based Simulation of Compliant Constrained Dynamics](https://mmacklin.com/xpbd.pdf) | 累积乘子并按时间步缩放柔顺性 |

**相关研究者**　[Sofien Bouaziz](people.md#p-bouaziz-sofien) · [刘天添 Tiantian Liu](people.md#p-liu-tiantian) · [Matthias Müller-Fischer](people.md#p-muller-matthias)

### 网格自适应与求解规模

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 方向细化 | Narain 等（2012）· [Adaptive anisotropic remeshing for cloth simulation](https://escholarship.org/uc/item/5s1775xd) | 依据曲率、速度场与接触细化或合并三角形 |
| 多重网格 | Tamstorf 等（2015）· [Smoothed aggregation multigrid for cloth simulation](https://doi.org/10.1145/2816795.2818081) | 聚合细网格自由度并平滑插值，处理布料刚度系统 |
| 移动参数化 | Weidner 等（2018）· [Eulerian-on-lagrangian cloth simulation](https://doi.org/10.1145/3197517.3201281) | 在拉格朗日布面上允许局部坐标相对材料移动 |
| 亚毫米皱纹 | Wang（2021）· [GPU-based simulation of cloth wrinkles at submillimeter levels](https://doi.org/10.1145/3450626.3459787) | GPU 并行求解高分辨率布面 |
| 多层预条件 | Wu 等（2022）· [A GPU-based multilevel additive schwarz preconditioner for cloth and deformable body simulation](https://doi.org/10.1145/3528223.3530085) | 在 GPU 上对局部子域做加性 Schwarz 更新 |
| 渐进静力 | Zhang 等（2022）· [Progressive Simulation for Cloth Quasistatics](https://doi.org/10.1145/3550454.3555510) | 由粗到细求平衡形态 |
| 渐进动力学 | Zhang 等（2024）· [Progressive Dynamics for Cloth and Shell Animation](https://research.adobe.com/publication/progressive-dynamics-for-cloth-and-shell-animation/) | 动态过程中变更分辨率并传递运动状态 |
| CPU 域分解 | Lu 等（2025）· [High-performance CPU Cloth Simulation Using Domain-decomposed Projective Dynamics](https://doi.org/10.1145/3731182) | 分区并行执行投影动力学求解 |

### 褶皱、折叠与破坏

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 细节叠加 | Rohmer 等（2010）· [Animation wrinkling: augmenting coarse cloth simulations with realistic-looking wrinkles](https://doi.org/10.1145/1882261.1866183) | 由粗网格变形生成局部皱纹 |
| 嵌入薄壳 | Rémillard、Kry（2013）· [Embedded thin shells for wrinkle simulation](https://doi.org/10.1145/2461912.2462018) | 把细尺度弯曲变形绑定到低分辨率运动 |
| 折叠与压皱 | Narain 等（2013）· [Folding and crumpling adaptive sheets](https://doi.org/10.1145/2461912.2462010) | 自适应表示集中的曲率与塑性折痕 |
| 撕裂 | Pfaff 等（2014）· [Adaptive tearing and cracking of thin sheets](https://doi.org/10.1145/2601097.2601132) | 在裂尖附近重网格化，沿扩展路径分离薄片 |
| 纸张可展性 | Schreck 等（2015）· [Nonsmooth Developable Geometry for Interactively Animating Paper Crumpling](https://doi.org/10.1145/2829948) | 以非光滑可展几何表示褶皱与折线 |
| 粗壳细皱 | Chen 等（2021）· [Fine Wrinkling on Coarsely Meshed Thin Shells](https://doi.org/10.1145/3462758) | 在基面网格之外表示低于网格尺度的皱纹 |
| 皱纹场 | Chen 等（2023）· [Complex Wrinkle Field Evolution](https://doi.org/10.1145/3592397) | 以场变量跟踪复杂褶皱的空间演化 |
| 持久褶皱 | Gong 等（2025）· [Cloth Animation with Time‐dependent Persistent Wrinkles](https://doi.org/10.1111/cgf.70031) | 用加载历史表达随时间形成和消退的皱纹 |
| 动态皱纹 | Kumar 等（2026）· [Dynamic Wrinkling on Coarsely Meshed Cloth](https://onlinelibrary.wiley.com/doi/10.1111/cgf.70564) | 粗网格基面与动态皱纹分布联合更新 |

**关联**　[约束、投影与优化](integration.md#约束投影与优化框架) · [断裂与切割](solids.md#断裂与切割) · [多层与并行计算](solvers.md#降阶自适应与并行计算)

## 接触、厚度与解缠

### 防穿透与初始交叉

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 自碰撞 | Bridson 等（2002）· [Robust treatment of collisions, contact and friction for cloth animation](https://graphics.stanford.edu/papers/cloth-sig02/) | 近距离排斥、连续碰撞检测与冲击区回退 |
| 相交轮廓 | Baraff 等（2003）· [Untangling cloth](https://graphics.pixar.com/library/UntanglingCloth/paper.pdf) | 以全局交线和区域信息辨认交叉后的内外侧 |
| 离散检测 | Ye 等（2017）· [A Unified Cloth Untangling Framework Through Discrete Collision Detection](https://doi.org/10.1111/cgf.13287) | 用离散碰撞查询组织多类解缠操作 |
| 分层穿衣 | Buffet 等（2019）· [Implicit untangling: a robust solution for modeling layered clothing](https://doi.org/10.1145/3306346.3323010) | 隐式表示各层关系，消解服装层间初始交叉 |
| 显式收敛 | Cha、Ko（2022）· [Tanglement Resolution in Clothing Simulation with Explicit Convergence](https://doi.org/10.1109/TVCG.2020.3039566) | 对既有缠结跟踪消解进度及终止条件 |
| 余维接触 | Li 等（2021）· [Codimensional incremental potential contact](https://ipc-sim.github.io/C-IPC/) | 对薄片、线和点给定最小间距，引入应变限制与加性 CCD |
| 全局交线分析 | He 等（2026）· [Type-Free Global Intersection Analysis with Linear Displacement Fields](https://chengzhuuwu.github.io/publication/siggraph-asia-2026-untangling/) | 用线性位移场筛选交叉支撑点并构造解缠响应 |

### 摩擦与并行碰撞

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 人体与布料 | Chen 等（2013）· [Modeling friction and air effects between cloth and deformable bodies](https://doi.org/10.1145/2461912.2461941) | 服装和可变形人体之间的摩擦与夹层空气 |
| 自适应网格 | Li 等（2018）· [An implicit frictional contact solver for adaptive cloth simulation](https://doi.org/10.1145/3197517.3201308) | 在自适应布面上隐式求解摩擦接触 |
| 增量碰撞 | Tang 等（2018）· [I-cloth: incremental collision handling for GPU-based interactive cloth simulation](https://min-tang.github.io/ICloth/index.html) | 利用相邻迭代之间的运动相干性更新碰撞候选 |
| 多 GPU | Li 等（2020）· [P-cloth: interactive complex cloth simulation on multi-GPU systems using dynamic matrix assembly and pipelined implicit integrators](https://doi.org/10.1145/3414685.3417763) | 分配布料子域的碰撞与数值求解 |
| 干摩擦投影 | Ly 等（2020）· [Projective dynamics with dry frictional contact](https://doi.org/10.1145/3386569.3392396) | 把接触速度与库仑摩擦引入局部全局迭代 |
| 细结构接触 | Daviet（2020）· [Simple and scalable frictional contacts for thin nodal objects](https://doi.org/10.1145/3386569.3392439) | 对细长节点结构处理大量局部摩擦约束 |
| 势垒与子空间 | Lan 等（2024）· [Efficient GPU Cloth Simulation with Non-distance Barriers and Subspace Reuse](https://arxiv.org/abs/2403.19272) | 用非距离势垒和子空间复用减少 GPU 迭代成本 |

### 薄片与其他介质

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 双向压力 | Guendelman 等（2005）· [Coupling water and smoke to thin deformable and rigid shells](https://doi.org/10.1145/1073204.1073299) | 在水和烟的网格上处理可变形薄壁及其反作用 |
| 黏性薄片 | Batty 等（2012）· [Discrete viscous sheets](https://doi.org/10.1145/2185520.2185609) | 把薄片的拉伸和弯曲速率映射到黏性耗散 |
| 材料点接触 | Jiang 等（2017）· [Anisotropic elastoplasticity for cloth, knit and hair frictional contact](https://doi.org/10.1145/3072959.3073623) | 各向异性弹塑性处理布、针织和毛发间的摩擦 |
| 壳材料点 | Guo 等（2018）· [A material point method for thin shells with frictional contact](https://www.disneyanimation.com/publications/a-material-point-method-for-thin-shells-with-frictional-contact/) | 在背景网格上传递薄壳运动和接触作用 |
| 壳体声辐射 | Chadwick 等（2009）· [Harmonic shells: a practical nonlinear sound model for near-rigid thin shells](https://doi.org/10.1145/1618452.1618465) | 以非线性壳体振动描述碰撞后的频率耦合 |
| 布料声音 | An 等（2012）· [Motion-driven concatenative synthesis of cloth sounds](https://doi.org/10.1145/2185520.2185598) | 用运动信号检索和拼接布料声片段 |
| 湿布 | Fei 等（2018）· [A multi-scale model for simulating liquid-fabric interactions](https://doi.org/10.1145/3197517.3201392) | 耦合织物内吸液、表面液体与自由液体 |
| 磁驱动 | Chen 等（2022）· [Simulation and optimization of magnetoelastic thin shells](https://binwangbfa.github.io/publication/sig22_magneticthinshell/) | 磁化分布与外场驱动薄壳变形 |

**相关研究者**　[Rook Bridson](people.md#p-bridson-rook) · [Danny M. Kaufman](people.md#p-kaufman-danny) · [Hyeong-Seok Ko](people.md#p-ko-hyeong-seok) · [Lei Lan](people.md#p-lan-lei) · [Dinesh Manocha](people.md#p-manocha-dinesh) · [唐敏 Min Tang](people.md#p-tang-min)

**关联**　[连续检测](contact.md#几何检测) · [增量势接触](contact.md#增量势接触ipc) · [毛发、织物与多孔介质](fluids.md#毛发织物与多孔介质) · [材料点法](mpm.md#材料点法mpm) · [润湿纤维与多孔介质](coupling.md#润湿纤维与多孔介质) · [薄壳粒子边界](sph.md#壁面与开放边界)

## 纱线与织物

### 纱线动力学

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 针织 | Kaldor 等（2008）· [Simulating knitted cloth at the yarn level](https://www.cs.cornell.edu/~srm/publications/SG08-knit.html) | 沿纱线路径离散弯曲、拉伸、摩擦和自接触 |
| 接触线性化 | Kaldor 等（2010）· [Efficient yarn-based cloth with adaptive contact linearization](https://doi.org/10.1145/1778765.1778842) | 按接触状态调整线性化与更新频率 |
| 机织 | Cirio 等（2014）· [Yarn-level simulation of woven cloth](https://doi.org/10.1145/2661229.2661279) | 在经纬交叉点表示纱线弯曲与相对滑移 |
| 周期单元 | Leaf 等（2018）· [Interactive design of periodic yarn-level cloth patterns](https://doi.org/10.1145/3272127.3275105) | 编辑重复纱线图案并在周期边界内松弛 |
| 节点弯曲 | Pizana 等（2020）· [A Bending Model for Nodal Discretizations of Yarn‐Level Cloth](https://doi.org/10.1111/cgf.14112) | 面向节点式纱线模型构造弯曲力 |
| 混合分辨率 | Casafranca 等（2020）· [Mixing Yarns and Triangles in Cloth Simulation](https://doi.org/10.1111/cgf.13915) | 将局部显式纱线区连接到三角壳 |
| 实物校准 | Sperl 等（2022）· [Estimation of yarn-level simulation models for production fabrics](https://doi.org/10.1145/3528223.3530167) | 从工业织物样品估计纱线模型 |
| 交互针织 | Yuan 等（2026）· [Interactive Yarn-level Knitwear with Nested Douglas-Rachford Splitting](https://doi.org/10.1145/3811277) | 嵌套 Douglas–Rachford 分裂处理耦合的纱线约束 |

### 针脚与制造

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 针脚网格 | Yuksel 等（2012）· [Stitch meshes for modeling knitted clothing with yarn-level detail](https://research.cs.cornell.edu/stitchmeshes/) | 用面片和针脚模板生成线圈连接 |
| 织机编译 | McCann 等（2016）· [A compiler for 3D machine knitting](https://doi.org/10.1145/2897824.2925940) | 将高层针织操作编译为机器指令 |
| 针脚布局 | Wu 等（2018）· [Stitch meshing](https://doi.org/10.1145/3197517.3201360) | 依据目标表面生成对齐的针脚网格 |
| 可编织性 | Wu 等（2019）· [Knittable Stitch Meshes](https://kuiwuchn.github.io/stitchmodeling) | 为换行、接缝和局部短行补全可制造连接 |
| 弹性配置 | Liu 等（2021）· [Knitting 4D garments with elasticity controlled for body motion](https://doi.org/10.1145/3450626.3459868) | 依据人体运动分配局部针织弹性 |
| 非局部编织 | Sperl、Kim（2026）· [Stitch Graphs for Interactive Modeling of Non-Local Knit Topologies](https://doi.org/10.1145/3842556) | 以针脚图编辑跨局部邻域的线圈关系 |

### 均质化与几何重建

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 纱线到壳 | Sperl 等（2020）· [Homogenized yarn-level cloth](https://doi.org/10.1145/3386569.3392412) | 由纱线单元变形响应拟合宏观织物能量 |
| 细观几何 | Sperl 等（2021）· [Mechanics-aware deformation of yarn pattern geometry](https://doi.org/10.1145/3450626.3459816) | 从宏观形变重建满足力学约束的纱线图案 |
| 神经均质化 | Feng 等（2024）· [Neural-Assisted Homogenization of Yarn-Level Cloth](https://wanghmin.github.io/publication/feng-2024-nah/) | 代理模型辅助纱线单元到等效本构的映射 |
| 体均质化 | Yuan 等（2024）· [Volumetric Homogenization for Knitwear Simulation](https://doi.org/10.1145/3687911) | 将厚针织物的细观响应转化为体材料模型 |
| 实时重建 | Huang 等（2025）· [Real-Time Knit Deformation and Rendering](https://kuiwuchn.github.io/rtstitch.html) | 由针脚级变形生成供渲染的纱线几何 |

**相关研究者**　[Kui Wu](people.md#p-wu-kui) · [Cem Yuksel](people.md#p-yuksel-cem)

**关联**　[材料与本构](learning.md#材料与本构) · [材料与表示的选择](solids.md#材料与表示的选择)

## 杆与毛发

### 中心线、截面与材料标架

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 离散弹性杆 | Bergou 等（2008）· [Discrete elastic rods](https://www.cs.columbia.edu/cg/rods/) | 以平行移动标架和材料转角分离弯曲、扭转 |
| 黏性细丝 | Bergou 等（2010）· [Discrete viscous threads](https://www.cs.columbia.edu/cg/threads/) | 随伸长更新截面，离散拉伸、弯曲和扭转耗散 |
| 连续曲率 | Casati、Bertails-Descoubes（2013）· [Super space clothoids](https://doi.org/10.1145/2461912.2461962) | 用空间回旋线表示曲率与扭率沿弧长的变化 |
| Cosserat 投影 | Soler 等（2018）· [Cosserat Rods with Projective Dynamics](https://doi.org/10.1111/cgf.13519) | 中心线位置与截面姿态的伸剪、弯扭约束 |
| 杆振动 | Schweickart 等（2017）· [Animating elastic rods with sound](https://doi.org/10.1145/3072959.3073680) | 由杆的非线性振动生成同步声信号，处理大位移和频散 |
| 高刚度链 | Deul 等（2018）· [Direct Position‐Based Solver for Stiff Rods](https://doi.org/10.1111/cgf.13326) | 利用杆的链状结构直接解位置约束 |
| 滑移接触 | Sánchez-Banderas 等（2020）· [Robust eulerian-on-lagrangian rods](https://doi.org/10.1145/3386569.3392489) | 让离散点沿材料坐标移动以跟踪滑动位置 |
| 不可伸长杆 | Zhao 等（2022）· [Efficient and Stable Simulation of Inextensible Cosserat Rods by a Compact Representation](https://doi.org/10.1111/cgf.14701) | 紧凑离散与长度约束 |
| Kirchhoff 杆 | Hafner、Bickel（2023）· [The Design Space of Kirchhoff Rods](https://doi.org/10.1145/3606033) | 以中心线和材料标架设计平衡杆形 |
| 非线性材料 | Chen 等（2025）· [ANIME-Rod: Adjustable Nonlinear Isotropic Materials for Elastic Rods](https://doi.org/10.1145/3731208) | 可调的非线性各向同性杆本构 |
| 姿态优化 | Hsu 等（2025）· [Stable Cosserat Rods](https://jerryhsu.io/projects/StableCosseratRods/) | 分离位置和四元数更新，处理高刚度与大时间步 |
| 应变分裂 | Zhang、Ren（2026）· [Recovering Projective Dynamics: Strain‐Based ADMM for Cosserat Rod Simulation](https://doi.org/10.1111/cgf.70641) | 以应变为辅助变量构造 Cosserat 杆的 ADMM 求解 |

**相关研究者**　[Basile Audoly](people.md#p-audoly-basile) · [Miklós Bergou](people.md#p-bergou-miklos)

### 毛发几何与静止形态

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 发型曲线 | Bertails 等（2006）· [Super-helices for predicting the dynamics of natural hair](https://www-evasion.imag.fr/Publications/2006/BACQLL06/) | 以分段螺旋线表示自然卷曲和弯扭响应 |
| 发型体积 | Yuksel 等（2009）· [Hair meshes](https://doi.org/10.1145/1618452.1618512) | 用发型网格组织大尺度造型和发丝插值 |
| 逆向造型 | Derouet-Jourdan 等（2013）· [Inverse dynamic hair modeling with frictional contact](https://doi.org/10.1145/2508363.2508398) | 由含重力和摩擦的目标平衡发型反求自然形状 |
| 动态捕获 | Xu 等（2014）· [Dynamic hair capture using spacetime optimization](https://doi.org/10.1145/2661229.2661284) | 通过时空优化重建发丝运动 |
| 无下垂初始化 | Hsu 等（2023）· [Sag-Free Initialization for Strand-Based Hybrid Hair Simulation](https://doi.org/10.1145/3592143) | 补偿初始重力松弛，保持目标发型 |
| 静止杆优化 | Takahashi、Batty（2025）· [Rest Shape Optimization for Sag‐Free Discrete Elastic Rods](https://doi.org/10.1111/cgf.70019) | 反求在外力下保持指定形状的离散杆参考构型 |
| 卷曲发丝 | Shi 等（2026）· [Curvature Space Editing of Highly-Coiled Hair](https://doi.org/10.1145/3799902.3811115) | 在超螺旋的材料曲率空间编辑紧密卷曲的发丝 |

### 发束、摩擦与液体

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 连续体 | Hadap、Magnenat-Thalmann（2001）· [Modeling Dynamic Hair as a Continuum](https://onlinelibrary.wiley.com/doi/pdf/10.1111/1467-8659.00525) | 以连续介质速度与密度场近似密集发丝相互作用 |
| 弹簧发丝 | Selle 等（2008）· [A mass spring model for hair simulation](https://doi.org/10.1145/1360612.1360663) | 拉伸与弯曲弹簧及发丝间碰撞 |
| 混合表示 | McAdams 等（2009）· [Detail preserving continuum simulation of straight hair](https://doi.org/10.1145/1531326.1531368) | 以网格场处理发束整体运动，保留独立发丝细节 |
| 非光滑求解 | Bertails-Descoubes 等（2011）· [A nonsmooth Newton solver for capturing exact Coulomb friction in fiber assemblies](https://doi.org/10.1145/1899404.1899410) | 对纤维集合直接处理库仑锥与黏滑分支 |
| 混合迭代 | Daviet 等（2011）· [A hybrid iterative solver for robustly capturing coulomb friction in hair dynamics](https://doi.org/10.1145/2070781.2024173) | 在大量毛发接触中组合局部与全局迭代 |
| 杆束碰撞 | Kaufman 等（2014）· [Adaptive nonlinearity for collisions in complex rod assemblies](https://doi.org/10.1145/2601097.2601100) | 按碰撞区域调整非线性响应的求解精度 |
| 液体毛发 | Fei 等（2017）· [A multi-scale model for simulating liquid-hair interactions](https://www.cs.columbia.edu/cg/liquidhair/index.html) | 发丝表面液膜、发束间液桥与自由液体交换 |
| 非牛顿液体 | Fei 等（2019）· [A multi-scale model for coupling strands with shear-dependent liquid](https://doi.org/10.1145/3355089.3356532) | 剪切相关流变与多股细丝运动 |
| GPU 迭代 | Daviet（2023）· [Interactive Hair Simulation on the GPU Using ADMM](https://research.nvidia.com/labs/prl/admm_hair/) | 离散弹性杆与干摩擦的局部全局分裂 |
| 导发插值 | Hsu 等（2024）· [Real-time Physically Guided Hair Interpolation](https://doi.org/10.1145/3658176) | 由稀疏导发和局部物理约束驱动稠密发丝 |

**相关研究者**　[Florence Bertails-Descoubes](people.md#p-bertails-descoubes-florence) · [Gilles Daviet](people.md#p-daviet-gilles) · [费昀 Raymond Yun Fei](people.md#p-fei-yun) · [Eitan Grinspun](people.md#p-grinspun-eitan) · [Sunil Hadap](people.md#p-hadap-sunil) · [Tae-Yong Kim](people.md#p-kim-tae-yong) · [Etienne Vouga](people.md#p-vouga-etienne) · [Max Wardetzky](people.md#p-wardetzky-max)

**团队**　[Columbia Computer Graphics Group](people.md#g-columbia) · [NVIDIA High-Fidelity Physics Research](people.md#g-nvidia) · [Utah Graphics Lab](people.md#g-utah) · [ELAN · Inria](people.md#g-inria-elan)

**关联**　[细丝、薄片与液膜](fluids.md#细丝薄片与液膜) · [摩擦与验证](contact.md#摩擦与验证) · [模态与传播](sound.md#模态传播与重建)

## 服装、标定与学习

### 款式与缝合

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 交互裁剪 | Umetani 等（2011）· [Sensitive couture for interactive garment modeling and editing](https://www.cs.columbia.edu/cg/SC/) | 编辑二维纸样时预测三维服装平衡形态 |
| 纸样解析 | Berthouzoz 等（2013）· [Parsing sewing patterns into 3D garments](https://doi.org/10.1145/2461912.2461975) | 从裁片图提取缝合关系并组装服装 |
| 版型调整 | Bartle 等（2016）· [Physics-driven pattern adjustment for direct 3D garment editing](https://doi.org/10.1145/2897824.2925896) | 从三维修改反推满足力学约束的二维裁片 |
| 接缝 | Rodríguez、Cirio（2022）· [True seams: modeling seams in digital garments](https://doi.org/10.1145/3528223.3530128) | 显式离散缝边结构与局部厚度 |
| 展平制版 | Pietroni 等（2022）· [Computational pattern making from 3D garment models](https://doi.org/10.1145/3528223.3530145) | 将三维服装分片并控制材料方向及裁片畸变 |
| 参数纸样 | Korosteleva、Sorkine-Hornung（2023）· [GarmentCode: Programming Parametric Sewing Patterns](https://doi.org/10.1145/3618351) | 以程序表达尺寸、裁片与缝合关系 |
| 初始化 | Liu 等（2024）· [Automatic Digital Garment Initialization from Sewing Patterns](https://doi.org/10.1145/3658128) | 从纸样把待缝合裁片放置到人体周围 |

### 捕获、材料与逆问题

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 动态捕获 | White 等（2007）· [Capturing and animating occluded cloth](https://doi.org/10.1145/1276377.1276420) | 跟踪遮挡条件下的布面，恢复未观测区域 |
| 材料测量 | Wang 等（2011）· [Data-driven elastic models for cloth: modeling and measurement](https://wanghmin.github.io/publication/wang-2011-dde/) | 分别测量布料的非线性、各向异性拉伸和弯曲 |
| 参数拟合 | Miguel 等（2012）· [Data‐Driven Estimation of Cloth Simulation Models](https://doi.org/10.1111/j.1467-8659.2012.03031.x) | 从观测变形估计布料模拟参数 |
| 内部摩擦 | Miguel 等（2013）· [Modeling and estimation of internal friction in cloth](https://doi.org/10.1145/2508363.2508389) | 拟合加载与卸载中依赖变形历史的耗散 |
| 服装分层 | Pons-Moll 等（2017）· [ClothCap: seamless 4D clothing capture and retargeting](https://doi.org/10.1145/3072959.3073711) | 从动态人体扫描分离服装并迁移到其他身体 |
| 可微模拟 | Li 等（2022）· [DiffCloth: Differentiable Cloth Simulation with Dry Frictional Contact](https://people.csail.mit.edu/liyifei/publication/diffcloth/) | 对干摩擦接触和时间步反向求导 |
| 版型反演 | Yu 等（2024）· [Inverse Garment and Pattern Modeling with a Differentiable Simulator](https://doi.org/10.1111/cgf.15249) | 以可微求解联合估计服装与纸样 |
| 弯矩测量 | Xie 等（2026）· [Taking a Moment to Characterize the Bending Response of Thin Sheet Materials](https://doi.org/10.1111/cgf.70513) | 测量薄片的弯矩响应并表征弯曲本构 |

### 降阶、细节迁移与预测

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 低维状态 | de Aguiar 等（2010）· [Stable spaces for real-time clothing](https://doi.org/10.1145/1778765.1778843) | 在学习的服装状态空间中更新运动 |
| 上采样 | Kavan 等（2011）· [Physics-inspired upsampling for cloth simulation in games](https://users.cs.utah.edu/~ladislav/kavan11physics/kavan11physics.pdf) | 由低分辨率仿真恢复细密布面 |
| 预计算 | Kim 等（2013）· [Near-exhaustive precomputation of secondary cloth effects](https://doi.org/10.1145/2461912.2462020) | 采样角色动作与对应的次级布料运动 |
| 自适应基 | Hahn 等（2014）· [Subspace clothing simulation using adaptive bases](https://doi.org/10.1145/2601097.2601160) | 随动作改变服装子空间基 |
| 虚拟试衣 | Santesteban 等（2019）· [Learning‐Based Animation of Clothing for Virtual Try‐On](https://dancasas.github.io/projects/LearningBasedVirtualTryOn/) | 学习体型、姿态与动态衣褶之间的映射 |
| 无监督姿态 | Bertiche 等（2021）· [PBNS: physically based neural simulation for unsupervised garment pose space deformation](https://doi.org/10.1145/3478513.3480479) | 由物理能量训练服装姿态预测 |
| 动态网络 | Bertiche 等（2022）· [Neural Cloth Simulation](https://doi.org/10.1145/3550454.3555491) | 用惯性和布料能量约束动态预测 |
| 层次图 | Grigorev 等（2023）· [HOOD: Hierarchical Graphs for Generalized Modelling of Clothing Dynamics](https://www.research-collection.ethz.ch/entities/publication/c75a9544-767c-48bf-888c-1bd5e7de9412) | 跨尺度传递网格消息，处理不同形状和拓扑 |
| 连续变形场 | Kairanda 等（2024）· [NeuralClothSim: Neural Deformation Fields Meet the Thin Shell Theory](https://4dqv.mpi-inf.mpg.de/NeuralClothSim/) | 对连续神经场求导，计算薄壳应变和曲率 |
| 多种输入 | Gaur 等（2026）· [NeuralGarSim: Geometry-Agnostic Garment Simulation with Neural Fields](https://4dqv.mpi-inf.mpg.de/NeuralGarSim/) | 直接在三维服装表面求准静态变形 |

**相关研究者**　[Dan Casas](people.md#p-casas-dan) · [Navami Kairanda](people.md#p-kairanda-navami) · [Ladislav Kavan](people.md#p-kavan-ladislav) · [李一飞 Yifei Li](people.md#p-li-yifei) · [Nadia Magnenat-Thalmann](people.md#p-magnenat-thalmann-nadia) · [Tobias Pfaff](people.md#p-pfaff-tobias) · [Tuur Stuyck](people.md#p-stuyck-tuur) · [Nobuyuki Umetani](people.md#p-umetani-nobuyuki) · [王华民 Huamin Wang](people.md#p-wang-huamin)

**关联**　[控制、设计与反问题](inverse.md#控制设计与反问题) · [状态表示与演化](learning.md#状态表示与演化) · [角色与生物运动](characters.md#软组织与仿生)

## 多尺度表示与材料验证

| 试验 | 控制量 | 观测量 |
| --- | --- | --- |
| 单轴、偏轴与双轴拉伸 | 试样长宽、经纬方向、夹具滑动、加载速率 | 力与应变曲线、横向收缩、剪切角、循环滞回 |
| 悬臂、圆柱与垂坠盘 | 面密度、厚度、夹持长度、网格方向 | 末端挠度、弯矩曲率、投影面积与褶瓣数 |
| 切向滑动与多层折叠 | 几何厚度、势垒激活距离、摩擦和步长 | 最小层距、静滑切换、交线长度、解缠残差 |
| 纱线与等效壳 | 相同物理尺寸与线圈密度，变更周期单元大小 | 单位面积能量、经纬刚度、纱线接触数、等效参数适用应变 |
| 扭杆与绕卷 | 杆段数、截面、端位姿和端部扭矩 | 扭矩转角、屈曲载荷、绕卷半径、接触滑移 |
| 湿发与湿布 | 供液流率、吸收容量、液体黏度 | 液体质量收支、成束数、饱和度前沿与滴落时刻 |
| 角色运动 | 未见体型、动作、材质与版型，统一观测采样率 | 时序漂移、穿体面积、皱纹幅度与频谱，分列模拟和渲染网格规模 |

## 文献、代码与数据

### 教材与综述

- Choi、Ko（2005）· [Research Problems in Clothing Simulation](https://www.sciencedirect.com/science/article/pii/S0010448504002192)
- Ward 等（2007）· [A Survey on Hair Modeling: Styling, Simulation, and Rendering](https://pubmed.ncbi.nlm.nih.gov/17218740/)
- Stuyck（2018）· [Cloth Simulation for Computer Graphics](https://link.springer.com/book/10.1007/978-3-031-02597-6)
- Hu 等（2024）· [Knitted Fabric Simulation: A Survey](https://doi.org/10.1002/cav.2262)

### 课程与软件

| 方向 | 资源 |
| --- | --- |
| 课程与论文集 | [Yarn-based Cloth Simulation](https://research.cs.cornell.edu/YarnCloth/) · [Real-Time Cloth Simulation on GPUs](https://www.bilibili.com/video/BV1Kf4y157WW?p=10) · [Contact and Friction](https://siggraphcontact.github.io/) |
| 布料与薄壳 | [ARCSim](https://graphics.berkeley.edu/resources/ARCSim/) · [BS-Cloth](https://github.com/Simulation-Intelligence/BS-Cloth) · [OpenCloth](https://github.com/mmmovania/opencloth) · [PositionBasedDynamics](https://github.com/InteractiveComputerGraphics/PositionBasedDynamics) · [Codim-IPC](https://github.com/ipc-sim/Codim-IPC) |
| 杆与液体 | [DisMech](https://github.com/structurescomp/dismech-rods) · [libWetHair](https://github.com/raymondyfei/libWetHair) · [libWetCloth](https://github.com/raymondyfei/libwetcloth) |
| 反演与学习 | [DiffCloth](https://people.csail.mit.edu/liyifei/publication/diffcloth/) · [NeuralClothSim](https://github.com/navamikairanda/neuralclothsim/) · [HOOD](https://www.research-collection.ethz.ch/entities/publication/c75a9544-767c-48bf-888c-1bd5e7de9412) |
| 服装数据与实测基准 | [细杆与摩擦接触验证](https://doi.org/10.1145/3450626.3459931) · [CLOTH3D](https://github.com/hbertiche/CLOTH3D) · [ClothCap](https://doi.org/10.1145/3072959.3073711) · [Benchmarking the Sim-to-Real Gap in Cloth Manipulation](https://arxiv.org/abs/2310.09543) |

**索引**　[变形体与接触](software.md#变形体与接触) · [专题课程与讲座](courses.md#专题课程与讲座)

[问题索引](#问题索引) · [课程与讲座](courses.md#按专题选课) · [论文检索](literature.md#会议期刊与检索) · [软件与工具](software.md) · [研究者与团队](people.md) · [首页](../README.md)
