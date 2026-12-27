# 地形演化与植被动力学

[English](en/terrain.md) · [首页](../README.md) · [研究地图](../README.md#研究地图) · [专题索引](#专题索引) · [教材与综述](#教材与综述) · [课程与讲义](#课程与讲义) · [开源实现](#开源实现) · [数据与基准](#数据与基准) · [研究者与团队](people.md)

## 专题索引

| 尺度与场景 | 演化过程 | 表示与控制 |
| --- | --- | --- |
| 山脉、分水岭、河谷 | [地质构造与河流下切](#地质构造与河流下切) · [河道与冲积地貌](#河道与冲积地貌) | [地表表示与几何](#地表表示与几何) · [水系提取与地形度量](#水系提取与地形度量) |
| 降雨、冲刷、滑坡 | [水力侵蚀与泥沙](#水力侵蚀与泥沙) · [坡面与风化](#坡面与风化) | [浅水](fluids.md#海浪与浅水) · [渗流与颗粒](mpm.md#孔隙流与湿颗粒) |
| 沙丘、积雪、冰川 | [风沙与冰雪](#风沙与冰雪) | [干砂流变](mpm.md#干砂与连续流变) · [雪崩](mpm.md#雪与雪崩) |
| 地形创作与恢复 | [地形生成与编辑](#地形生成与编辑) · [反演与数据驱动地形](#反演与数据驱动地形) | [数据与基准](#数据与基准) |
| 枝叶、根系、整株发育 | [植物形态与发育](#植物形态与发育) · [环境响应与资源分配](#环境响应与资源分配) | [植物重建与编辑](#植物重建与编辑) |
| 枝条运动与植被群落 | [枝叶力学与风动画](#枝叶力学与风动画) · [群落与地表反馈](#群落与地表反馈) · [植被燃烧与火场](#植被燃烧与火场) | [杆与毛发](cloth.md#杆与毛发) · [烟雾与燃烧](fluids.md#烟雾与燃烧) |

**相关研究者**　[Bedřich Beneš](people.md#p-benes-bedrich) · [Guillaume Cordonnier](people.md#p-cordonnier-guillaume)

## 地貌演化

| 过程 | 状态与驱动 | 输出或收支 |
| --- | --- | --- |
| 构造抬升与侵蚀 | 抬升率、基岩抗蚀性、汇水面积和坡度 | 高程、河网、分水岭迁移与盆地出流 |
| 坡面侵蚀与崩塌 | 岩土厚度、坡度、含水量、内摩擦角 | 滑移距离、剥蚀量与堆积形态 |
| 水力输沙 | 水深、流速、悬沙浓度、可侵蚀层厚度 | 地表固相、悬移质、推移质与边界输出 |
| 风沙 | 近地风速、沙源、起动阈值和植被覆盖 | 搬运通量、沙丘迁移与基岩磨蚀 |
| 雪与冰川 | 积累、消融、冰厚、滑动与基底条件 | 物质平衡、冰舌位置、槽谷横断面 |

**相关研究者**　[Éric Galin](people.md#p-galin-eric)

### 地表表示与几何

| 离散 | 代表工作 | 几何与更新 |
| --- | --- | --- |
| 高程栅格 | Miller（1986）· [The definition and rendering of terrain maps](https://doi.org/10.1145/15886.15890) | 水平位置到单一高程的映射 |
| 不规则网格 | Braun、Sambridge（1997）· [Modelling landscape evolution on geological time scales: a new method based on irregular spatial discretization](https://doi.org/10.1046/j.1365-2117.1997.00030.x) | 以非均匀空间离散推进长期地貌演化 |
| 嵌套网格 | Losasso、Hoppe（2004）· [Geometry clipmaps: terrain rendering using nested regular grids](https://doi.org/10.1145/1015706.1015799) | 随观察位置更新多尺度高程 |
| 复杂地层 | Peytavie 等（2009）· [Arches: a Framework for Modeling Complex Terrains](https://doi.org/10.1111/j.1467-8659.2009.01385.x) | 表达拱洞、悬挑和多层结构 |
| 变形网格 | Tychonievich、Jones（2010）· [Delaunay deformable mesh for the weathering and erosion of 3D terrain](https://doi.org/10.1007/s00371-010-0506-2) | 三维侵蚀与风化过程中的 Delaunay 网格 |
| 体积地形 | Becher 等（2017）· [Feature-based volumetric terrain generation](https://doi.org/10.1145/3023368.3023383) | 通过地形特征构造三维体积 |
| 多层景观 | Argudo 等（2017）· [Coherent multi-layer landscape synthesis](https://doi.org/10.1007/s00371-017-1393-6) | 协调基岩、地表和覆盖层 |
| 隐式局部细节 | Paris 等（2019）· [Terrain Amplification with Implicit 3D Features](https://doi.org/10.1145/3342765) | 在高度场上添加三维特征 |

**相关研究者**　[Adrien Peytavie](people.md#p-peytavie-adrien)

**关联**　[几何与状态表示](models.md#几何与状态表示) · [网格离散](models.md#网格离散)

### 水系提取与地形度量

| 属性 | 代表工作 | 计算 |
| --- | --- | --- |
| 流向 D8 | O'Callaghan、Mark（1984）· [The extraction of drainage networks from digital elevation data](https://doi.org/10.1016/s0734-189x%2884%2980011-0) | 选择八邻域中单位距离下降最大的方向 |
| 多流向 | Quinn 等（1991）· [The prediction of hillslope flow paths for distributed hydrological modelling using digital terrain models](https://doi.org/10.1002/hyp.3360050106) | 用坡度等因素确定权重向多个下游单元分流 |
| 连续流向 D∞ | Tarboton（1997）· [A new method for the determination of flow directions and upslope areas in grid digital elevation models](https://doi.org/10.1029/96wr03137) | 按局部三角面最陡下降方向向邻元分配流量 |
| 平坦区 | Garbrecht、Martz（1997）· [The assignment of drainage direction over flat surfaces in raster digital elevation models](https://doi.org/10.1016/s0022-1694%2896%2903138-1) | 为等高区域确定排水顺序 |
| 切槽与排水 | Soille 等（2003）· [Carving and adaptive drainage enforcement of grid digital elevation models](https://doi.org/10.1029/2002wr001879) | 修改数字高程模型以连通下游出口 |
| Priority-Flood | Barnes 等（2014）· [Priority-flood: An optimal depression-filling and watershed-labeling algorithm for digital elevation models](https://doi.org/10.1016/j.cageo.2013.04.024) | 优先队列填洼与流域标记 |
| GPU 汇流 | Jain 等（2024）· [FastFlow: GPU Acceleration of Flow and Depression Routing for Landscape Simulation](https://doi.org/10.1111/cgf.15243) | 并行处理流向和洼地排水 |
| 相对高程 HAND | Nobre 等（2011）· [Height Above the Nearest Drainage – a hydrologically relevant new terrain model](https://doi.org/10.1016/j.jhydrol.2011.03.051) | 以水文连通的排水单元为局部基准 |
| 分水岭 | Scherler、Schwanghart（2020）· [Drainage divide networks – Part 1: Identification and ordering in digital elevation models](https://doi.org/10.5194/esurf-8-245-2020) | 提取分水岭网络并分级 |
| 山体形态 | Argudo 等（2019）· [Orometry-based terrain analysis and synthesis](https://doi.org/10.1145/3355089.3356535) | 基于峰顶、鞍点及其相对关系分析和合成山地 |
| 地形感知 | Rajasekaran 等（2022）· [PTRM: Perceived Terrain Realism Metric](https://doi.org/10.1145/3514244) | 以感知真实度评价地形外观 |

### 地质构造与河流下切

| 过程 | 代表工作 | 机制 |
| --- | --- | --- |
| 河流侵蚀 | Kelley 等（1988）· [Terrain simulation using a model of stream erosion](https://doi.org/10.1145/378456.378519) | 水系引导谷地成形 |
| 河流功率模型 | Whipple、Tucker（1999）· [Dynamics of the stream‐power river incision model: Implications for height limits of mountain ranges, landscape response timescales, and research needs](https://doi.org/10.1029/1999jb900120) | 流域面积、局部坡度和侵蚀系数决定下切速率 |
| 隐式求解 | Braun、Willett（2013）· [A Very Efficient O(n), Implicit and Parallel Method to Solve the Stream Power Equation Governing Fluvial Incision and Landscape Evolution](https://www.sciencedirect.com/science/article/abs/pii/S0169555X12004618) | 沿流向图的依赖次序更新高程 |
| 抬升与侵蚀 | Cordonnier 等（2016）· [Large Scale Terrain Generation from Tectonic Uplift and Fluvial Erosion](https://doi.org/10.1111/cgf.12820) | 构造抬升场与河流下切共同塑造山系 |
| 地下结构 | Cordonnier 等（2018）· [Sculpting Mountains: Interactive Terrain Modeling Based on Subsurface Geology](https://doi.org/10.1109/tvcg.2017.2689022) | 用地层几何和岩性控制山体形状 |
| 板块演化 | Cortial 等（2019）· [Procedural Tectonic Planets](https://doi.org/10.1111/cgf.13614) | 生成行星尺度的板块与地貌 |

### 河道与冲积地貌

| 对象 | 代表工作 | 算法与现象 |
| --- | --- | --- |
| 分水岭与河谷 | Belhadj、Audibert（2005）· [Modeling landscapes with ridges and rivers: bottom up approach](https://doi.org/10.1145/1101389.1101479) | 联合构造山脊与河道 |
| 河型分类 | Rosgen（1994）· [A classification of natural rivers](https://doi.org/10.1016/0341-8162%2894%2990001-9) | 坡度、弯曲度与断面特征 |
| 冲积河流 | Church（2006）· [BED MATERIAL TRANSPORT AND THE MORPHOLOGY OF ALLUVIAL RIVER CHANNELS](https://doi.org/10.1146/annurev.earth.33.092203.122721) | 河床物质输运和河道形态 |
| 水文生成 | Génevaux 等（2013）· [Terrain generation using procedural models based on hydrology](https://doi.org/10.1145/2461912.2461996) | 由水系图建立河谷和相邻分水岭 |
| 流水动画 | Yu 等（2009）· [Scalable real‐time animation of rivers](https://doi.org/10.1111/j.1467-8659.2009.01363.x) | 河道引导的多尺度水面运动 |
| 瀑布 | Emilien 等（2015）· [Interactive Procedural Modelling of Coherent Waterfall Scenes](https://doi.org/10.1111/cgf.12515) | 协调落差、水路与局部环境几何 |
| 河岸景观 | Peytavie 等（2019）· [Procedural Riverscapes](https://doi.org/10.1111/cgf.13814) | 河槽、滩地与周边地貌 |
| 曲流 | Paris 等（2023）· [Authoring and Simulating Meandering Rivers](https://doi.org/10.1145/3618350) | 编辑河道路径并模拟河曲迁移 |

### 水力侵蚀与泥沙

| 模型 | 代表工作 | 物质交换与计算 |
| --- | --- | --- |
| 侵蚀与沉积 | Roudier 等（1993）· [Landscapes Synthesis Achieved through Erosion and Deposition Process Simulation](https://doi.org/10.1111/1467-8659.1230375) | 地面物质随水流迁移与再沉积 |
| 速度场 | Chiba 等（1998）· [An erosion model based on velocity fields for the visual simulation of mountain scenery](https://doi.org/10.1002/%28sici%291099-1778%281998100%299:4%3C185::aid-vis178%3E3.0.co%3B2-2) | 由水流速度驱动地表冲蚀 |
| 水动力学 | Beneš（2006）· [Physically-Based Hydraulic Erosion](https://www.cs.purdue.edu/cgvlab/www/publications/Benes06SCCG/) | 三维水流、可侵蚀地形及沉积物 |
| GPU 浅水 | Mei 等（2007）· [Fast Hydraulic Erosion Simulation and Visualization on GPU](https://doi.org/10.1109/pg.2007.15) | 按虚拟管道更新相邻单元水通量与携沙量 |
| SPH | Krištof 等（2009）· [Hydraulic Erosion Using Smoothed Particle Hydrodynamics](https://doi.org/10.1111/j.1467-8659.2009.01361.x) | 以流体粒子和近地相互作用搬运泥沙 |
| 分块细化 | Vanek 等（2011）· [Large-Scale Physics-Based Terrain Editing Using Adaptive Tiles on the GPU](https://doi.org/10.1109/mcg.2011.66) | GPU 自适应分块和局部地形编辑 |
| 交互侵蚀 | Schott 等（2023）· [Large-scale Terrain Authoring through Interactive Erosion Simulation](https://doi.org/10.1145/3592787) | 大尺度地形上的侵蚀演化控制 |
| 多尺度增细 | Schott 等（2024）· [Terrain Amplification using Multi Scale Erosion](https://doi.org/10.1145/3658200) | 跨尺度侵蚀生成较细地貌特征 |
| 解析近似 | Tzathas 等（2024）· [Physically‐based analytical erosion for fast terrain generation](https://doi.org/10.1111/cgf.15033) | 近似物理侵蚀过程以快速合成高度 |
| 随机输运 | McDonald、Cordonnier（2026）· [Stochastic geomorphological transport for terrain erosion simulation](https://erosiv.studio/publications/stochastic-geomorphological-transport) | 含动量的随机搬运及沉积路径 |

**关联**　[流体粒子](sph.md#压力与不可压缩性) · [泥沙与多相颗粒](coupling.md#泥沙与多相颗粒) · [多尺度计算](solvers.md#降阶自适应与并行计算) · [浅水波](fluids.md#海浪与浅水) · [湿颗粒](mpm.md#孔隙流与湿颗粒)

### 坡面与风化

| 现象 | 代表工作 | 过程 |
| --- | --- | --- |
| 热风化与坡面松弛 | Musgrave 等（1989）· [The synthesis and rendering of eroded fractal terrains](https://doi.org/10.1145/74334.74337) | 在分形地形上按坡度搬移松散物质 |
| 泥石流下切 | Stock、Dietrich（2003）· [Valley incision by debris flows: Evidence of a topographic signature](https://doi.org/10.1029/2001wr001057) | 由谷地形态识别泥石流的作用 |
| 岩石磨损 | Jones 等（2010）· [Directable Weathering of Concave Rock Using Curvature Estimation](https://doi.org/10.1109/tvcg.2009.39) | 用曲率调节凹部风化 |
| 岩堆 | Peytavie 等（2009）· [Procedural Generation of Rock Piles using Aperiodic Tiling](https://doi.org/10.1111/j.1467-8659.2009.01557.x) | 非周期铺砌与碎石布置 |
| 渗流破坏 | Wang 等（2021）· [Visual Simulation of Soil-Structure Destruction with Seepage Flows](https://doi.org/10.1145/3480141) | 土体结构、饱和度与变形反馈 |
| 陡坡侵蚀 | Jain 等（2024）· [Efficient Debris-flow Simulation for Steep Terrain Erosion](https://doi.org/10.1145/3658213) | 模拟泥石流经过的陡坡与物质搬运 |

### 风沙与冰雪

| 现象 | 代表工作 | 驱动与输出 |
| --- | --- | --- |
| 沙纹与沙丘 | Miao 等（2001）· [Computer simulation of aeolian sand ripples and dunes](https://doi.org/10.1016/s0375-9601%2801%2900525-4) | 风成沙纹和沙丘生成 |
| 风蚀与磨蚀 | Paris 等（2019）· [Desertscape Simulation](https://doi.org/10.1111/cgf.13815) | 由地形调整近地风场，输运沙粒并磨蚀基岩 |
| 积雪覆盖 | Germer 等（2011）· [Lagrangian Coherent Structures with Guaranteed Material Separation](https://doi.org/10.1111/j.1467-8659.2011.01925.x) | 通过扩散近似局部雪层再分布 |
| 积雪与雪崩 | Cordonnier 等（2018）· [Interactive Generation of Time‐evolving, Snow‐Covered Landscapes with Avalanches](https://doi.org/10.1111/cgf.13379) | 地表积雪随时间演变并向坡下转移 |
| 冰体演化 | Argudo 等（2020）· [Simulation, modeling and authoring of glaciers](https://doi.org/10.1145/3414685.3417855) | 冰川积累、流动和形态编辑 |
| 冰川侵蚀 | Cordonnier 等（2023）· [Forming Terrains by Glacial Erosion](https://www.cs.purdue.edu/cgvlab/www/publications/Cordonnier_2023_ToG/) | 以冰川运动塑造槽谷及山地 |
| 粉雪云 | Nascimento 等（2025）· [Digital Animation of Powder-Snow Avalanches](https://doi.org/10.1145/3730862) | 雪崩前沿和悬浮雪粒运动 |

### 地形生成与编辑

| 控制输入 | 代表工作 | 结果 |
| --- | --- | --- |
| 分形约束 | Belhadj（2007）· [Terrain modeling: a constrained fractal model](https://doi.org/10.1145/1294685.1294717) | 受限高程与随机细节 |
| 矢量曲线 | Bruneton、Neyret（2008）· [Real‐Time Rendering and Editing of Vector‐based Terrains](https://doi.org/10.1111/j.1467-8659.2008.01128.x) | 道路、河流等曲线特征与地表衔接 |
| 轮廓草图 | Gain 等（2009）· [Terrain sketching](https://doi.org/10.1145/1507149.1507155) | 从投影视图编辑山脊 |
| 特征线 | Hnaidi 等（2010）· [Feature based terrain generation using diffusion equation](https://doi.org/10.1111/j.1467-8659.2010.01806.x) | 由扩散方程插值地形约束 |
| 特征基元 | Génevaux 等（2015）· [Terrain Modelling from Feature Primitives](https://doi.org/10.1111/cgf.12530) | 组合山峰、山脊和谷地 |
| 梯度 | Guérin 等（2022）· [Gradient Terrain Authoring](https://doi.org/10.1111/cgf.14460) | 编辑局部坡度方向及大小 |
| 矢量图元 | Perche 等（2025）· [Vector‐Based Terrain Modelling](https://doi.org/10.1111/cgf.70160) | 由矢量表示生成可编辑地形 |
| 等高线 | Huftier 等（2026）· [Terrain Synthesis and Authoring based on Iso‐Contours](https://doi.org/10.1111/cgf.70389) | 用高程轮廓控制地形形态 |

**相关研究者**　[Éric Guérin](people.md#p-guerin-eric)

### 反演与数据驱动地形

| 输入 | 代表工作 | 结果 |
| --- | --- | --- |
| 高程样本 | Zhou 等（2007）· [Terrain Synthesis from Digital Elevation Models](https://doi.org/10.1109/tvcg.2007.1027) | 复用地形样块和局部特征 |
| 草图与示例 | Guérin 等（2017）· [Interactive example-based terrain authoring with conditional generative adversarial networks](https://doi.org/10.1145/3130800.3130804) | 条件生成网络合成高度场 |
| 航拍影像 | Argudo 等（2018）· [Terrain Super‐resolution through Aerial Imagery and Fully Convolutional Networks](https://doi.org/10.1111/cgf.13345) | 增强地形空间分辨率 |
| 多类地貌 | Zhao 等（2019）· [Multi-theme generative adversarial terrain amplification](https://doi.org/10.1145/3355089.3356553) | 条件化细节放大 |
| 高程约束 | Scott、Dodgson（2021）· [Example-based terrain synthesis with pit removal](https://doi.org/10.1016/j.cag.2021.06.012) | 示例合成与排水洼地处理 |
| 扩散生成 | Lochner 等（2023）· [Interactive Authoring of Terrain using Diffusion Models](https://doi.org/10.1111/cgf.14941) | 交互式控制生成地形 |
| 逆侵蚀 | Yang 等（2024）· [Unerosion: Simulating Terrain Evolution Back in Time](https://doi.org/10.1111/cgf.15182) | 以现有地形为约束估计早期地貌 |
| 单样本图结构 | Liu、Benes（2025）· [Single‐Shot Example Terrain Sketching by Graph Neural Networks](https://doi.org/10.1111/cgf.15281) | 由草图关系控制地形生成 |
| 地形影像 | Jain 等（2026）· [Pixels2Peaks: Converting Terrain Images to Heightmaps](https://doi.org/10.1145/3811288) | 从图像恢复高程图 |

**关联**　[图像与体数据](inverse.md#图像与体数据) · [神经算子](learning.md#神经算子) · [观测重建](learning.md#视频声音与参数反演)

## 生长与风致运动

| 尺度 | 状态 | 驱动 |
| --- | --- | --- |
| 器官与分枝 | 芽、节间、分枝顺序、花序、叶片及根系 | 发育规则、向性、光照与资源分配 |
| 枝条与树冠 | 截面、刚度、阻尼、遮挡和连接拓扑 | 重力、风阻、局部湍流与接触 |
| 群落与景观 | 个体位置、种类、年龄和冠层覆盖 | 竞争、气候、水分、地形及干扰 |
| 植被与火 | 可燃物含量、含水率、温度与受损几何 | 传热、燃烧、风场和飞火 |

**相关研究者**　[John Keyser](people.md#p-keyser-john) · [Dominik L. Michels](people.md#p-michels-dominik) · [Wojtek Palubicki](people.md#p-palubicki-wojtek) · [Sören Pirk](people.md#p-pirk-soren) · [Przemysław Prusinkiewicz](people.md#p-prusinkiewicz-przemysaw)

### 植物形态与发育

| 表征 | 代表工作 | 结构与规则 |
| --- | --- | --- |
| 参数化分枝 | Honda（1971）· [Description of the form of trees by the parameters of the tree-like body: Effects of the branching angle and the branch length on the shape of the tree-like body](https://doi.org/10.1016/0022-5193%2871%2990191-3) | 枝长和分枝角决定树形 |
| 发育模型 | Prusinkiewicz 等（1988）· [Developmental Models of Herbaceous Plants for Computer Imagery Purposes](https://algorithmicbotany.org/papers/developmental.sig1988.pdf) | 用 L 系统并行重写器官与节间 |
| 植物结构 | de Reffye 等（1988）· [Plant models faithful to botanical structure and development](https://doi.org/10.1145/378456.378505) | 按植物学发育过程组织器官 |
| 交互建模 | Lintermann、Deussen（1999）· [Interactive modeling of plants](https://doi.org/10.1109/38.736469) | 组合生成单元与参数 |
| 花序 | Ijiri 等（2005）· [Floral diagrams and inflorescences: interactive flower modeling using botanical structural constraints](https://doi.org/10.1145/1073204.1073253) | 花式图与植物器官层级 |
| 叶脉 | Runions 等（2005）· [Modeling and Visualization of Leaf Venation Patterns](https://www.algorithmicbotany.org/papers/venation.sig2005.pdf) | 模拟生长素源分布、叶片扩张与叶脉分枝 |
| 图重写 | Kurth 等（2005）· [Relational Growth Grammars – A Graph Rewriting Approach to Dynamical Systems with a Dynamical Structure](https://doi.org/10.1007/11527800_5) | 在显式植物拓扑上应用生长文法 |
| 空间占据 | Runions 等（2007）· [Modeling Trees with a Space Colonization Algorithm](https://www.algorithmicbotany.org/papers/colonization.egwnp2007.pdf) | 按空间吸引点分配枝条生长方向 |
| 自组织 | Palubicki 等（2009）· [Self-organizing tree models for image synthesis](https://wp.faculty.wmi.amu.edu.pl/Self.html) | 局部空间竞争、芽激活与资源分配 |
| 形态发生 | Pirk 等（2012）· [Capturing and animating the morphogenesis of polygonal tree models](https://doi.org/10.1145/2366145.2366188) | 从静态树模型恢复并动画化生长 |
| 攀缘 | Hädrich 等（2017）· [Interactive Modeling and Authoring of Climbing Plants](https://doi.org/10.1111/cgf.13106) | 受支撑几何引导的茎蔓生长 |

**相关研究者**　[Adam Runions](people.md#p-runions-adam)

**团队**　[Algorithmic Botany · University of Calgary](people.md#g-calgary)

### 环境响应与资源分配

| 过程 | 代表工作 | 生长反馈 |
| --- | --- | --- |
| 开放 L 系统 | Měch、Prusinkiewicz（1996）· [Visual Models of Plants Interacting with Their Environment](https://www.algorithmicbotany.org/papers/enviro.sig96.pdf) | 环境查询、器官生长与空间占据的双向更新 |
| 冠层辐射 | Soler 等（2003）· [An efficient instantiation algorithm for simulating radiant energy transfer in plant models](https://doi.org/10.1145/636886.636890) | 枝叶几何与辐照度 |
| 形态可塑性 | Pirk 等（2012）· [Plastic trees: interactive self-adapting botanical tree models](https://doi.org/10.1145/2185520.2185546) | 环境变化后的分枝结构重排 |
| 风与光竞争 | Eloy 等（2017）· [Wind loads and competition for light sculpt trees into self-similar structures](https://doi.org/10.1038/s41467-017-00995-6) | 机械加载、受光竞争和树形自相似性 |
| 向性与弹性 | Moulia 等（2022）· [The shaping of plant axes and crowns through tropisms and elasticity: an example of morphogenetic plasticity beyond the shoot apical meristem](https://doi.org/10.1111/nph.17913) | 生长调节与自重弯曲 |
| 根系重建 | Ying Zheng 等（2011）· [Detailed reconstruction of 3D plant root shape](https://doi.org/10.1109/iccv.2011.6126475) | 以实测三维形状约束根系几何 |
| 根冠协调 | Li 等（2023）· [Rhizomorph: The Coordinated Function of Shoots and Roots](https://doi.org/10.1145/3592145) | 地上和地下器官共享资源 |
| 枝条参数 | Nauber 等（2024）· [Parametrization of biological assumptions to simulate growth of tree branching architectures](https://doi.org/10.1093/treephys/tpae045) | 生长假设的参数化与树枝发育 |
| 冠层光照 | Nauber、Mäder（2025）· [Light Distribution Models for Tree Growth Simulation](https://doi.org/10.1111/cgf.15268) | 不同光照分布模型下的生长响应 |

### 植物重建与编辑

| 输入 | 代表工作 | 输出 |
| --- | --- | --- |
| 三维扫描 | Xu 等（2007）· [Knowledge and heuristic-based modeling of laser-scanned trees](https://doi.org/10.1145/1289603.1289610) | 从扫描点恢复树干与分枝 |
| 草图 | Chen 等（2008）· [Sketch-based tree modeling using Markov random field](https://doi.org/10.1145/1409060.1409062) | 马尔可夫随机场估计树形结构 |
| 点云 | Livny 等（2010）· [Automatic reconstruction of tree skeletal structures from point clouds](https://doi.org/10.1145/1882261.1866177) | 枝干骨架与连接拓扑 |
| 可模拟资产 | Zhao、Barbič（2013）· [Interactive authoring of simulation-ready plants](https://doi.org/10.1145/2461912.2461961) | 组织几何、力学材料与模拟自由度 |
| 地面激光雷达 | Raumonen 等（2013）· [Fast Automatic Precision Tree Models from Terrestrial Laser Scanner Data](https://doi.org/10.3390/rs5020491) | 定量结构模型与木质体积 |
| 枝干图 | Guo 等（2020）· [Inverse Procedural Modeling of Branching Structures by Inferring L-Systems](https://doi.org/10.1145/3394105) | 由已有拓扑反推 L 系统 |
| 多视图 | Guo 等（2020）· [Realistic Procedural Plant Modeling from Multiple View Images](https://doi.org/10.1109/tvcg.2018.2869784) | 参数化程序植物 |
| 单张照片 | Li 等（2021）· [Learning to reconstruct botanical trees from single images](https://doi.org/10.1145/3478513.3480525) | 估计树的分枝与空间结构 |
| 点云分解 | Liu 等（2021）· [TreePartNet: neural decomposition of point clouds for 3D tree reconstruction](https://doi.org/10.1145/3478513.3480486) | 从枝干实例还原拓扑 |
| 符号序列 | Lee 等（2023）· [Latent L-systems: Transformer-based Tree Generator](https://doi.org/10.1145/3627101) | 用 Transformer 生成 L 系统表达 |
| 草图与演化 | Butler 等（2026）· [Sketch2Growth: Generating Stochastic, Evolving Branching Shapes From a Single Sketch](https://doi.org/10.1111/cgf.70593) | 由草图生成随机分枝过程 |
| 三维高斯 | Luo、Umetani（2026）· [LeafFit: Plant Assets Creation from 3D Gaussian Splatting](https://doi.org/10.1111/cgf.70374) | 由重建表示拟合植物资产 |

**相关研究者**　[Oliver Deussen](people.md#p-deussen-oliver)

### 枝叶力学与风动画

| 表示 | 代表工作 | 运动 |
| --- | --- | --- |
| 分层细节 | Beaudoin、Keyser（2004）· [Simulation Levels of Detail for Plant Motion](https://diglib.eg.org/items/dc5c410b-1613-406e-98d3-062f934cf0e1) | 由枝梢向主干合并动力学自由度 |
| 程序风 | Zioma（2007）· [GPU-Generated Procedural Wind Animations for Trees](https://developer.nvidia.com/gpugems/gpugems3/part-i-geometry/chapter-6-gpu-generated-procedural-wind-animations-trees) | 在 GPU 上按枝条层级产生摆动 |
| 物理引导 | Habel 等（2009）· [Physically Guided Animation of Trees](https://doi.org/10.1111/j.1467-8659.2009.01391.x) | 由受力和树木几何确定风致动画 |
| 风投影基 | Diener 等（2009）· [Wind projection basis for real‐time animation of trees](https://doi.org/10.1111/j.1467-8659.2009.01393.x) | 把风载投影到预计算的响应基 |
| 大涡与小涡 | Selino、Jones（2012）· [Large and Small Eddies Matter: Animating Trees in Wind Using Coarse Fluid Simulation and Synthetic Turbulence](https://doi.org/10.1111/j.1467-8659.2012.03232.x) | 粗分辨率风场与合成湍流共同激励树冠 |
| 叶片干燥 | Jeong 等（2013）· [Simulation of Morphology Changes in Drying Leaves](https://doi.org/10.1111/cgf.12009) | 失水收缩和叶片形态变化 |
| 应力与发育 | Pirk 等（2014）· [Windy trees: computing stress response for developmental tree models](https://storage.googleapis.com/pirk.io/papers/Pirk.etal-2014-WindyTrees.pdf) | 枝条应力与树木发育模型 |
| 生物力学材料 | Wang 等（2017）· [Botanical materials based on biomechanics](https://doi.org/10.1145/3072959.3073655) | 由结构和材料性质构造植物力学模型 |
| 交互动画 | Quigley 等（2018）· [Real-Time Interactive Tree Animation](https://doi.org/10.1109/tvcg.2017.2661308) | 树木受力与实时运动 |

**关联**　[弹性杆](cloth.md#中心线截面与材料标架) · [固体降阶](solids.md#模态子空间与超降阶) · [气动力与燃烧声](sound.md#气动声与燃烧)

### 群落与地表反馈

| 尺度 | 代表工作 | 交互与控制 |
| --- | --- | --- |
| 个体竞争 | Deussen 等（1998）· [Realistic Modeling and Rendering of Plant Ecosystems](https://www.graphics.stanford.edu/papers/ecosys/) | 个体之间的空间竞争与植被分布 |
| 景观与侵蚀 | Cordonnier 等（2017）· [Authoring landscapes by combining ecosystem and terrain erosion simulation](https://doi.org/10.1145/3072959.3073667) | 植被分布与地形侵蚀共同演化 |
| 群落绘制 | Gain 等（2017）· [EcoBrush: Interactive Control of Visually Consistent Large-Scale Ecosystems](https://doi.org/10.1111/cgf.13107) | 按局部生境交互指定群落 |
| 经营与生长 | Makowski 等（2019）· [Synthetic silviculture: multi-scale modeling of plant ecosystems](https://doi.org/10.1145/3306346.3323039) | 多尺度树木发育、竞争与群落结构 |
| 大尺度景观 | Kapp 等（2020）· [Data-driven authoring of large-scale ecosystems](https://doi.org/10.1145/3414685.3417848) | 从示例恢复植被空间分布 |
| 动植物 | Ecormier-Nocca 等（2021）· [Authoring consistent landscapes with flora and fauna](https://doi.org/10.1145/3450626.3459952) | 约束植物生境与动物活动 |
| 城市森林 | Niese 等（2022）· [Procedural Urban Forestry](https://doi.org/10.1145/3502220) | 街道和建筑环境中的树木布置 |
| 气候响应 | Pałubicki 等（2022）· [Ecoclimates: climate-response modeling of vegetation](https://doi.org/10.1145/3528223.3530146) | 气候变化与植被形态及分布 |
| 交互调控 | Louis-Itty 等（2026）· [Interactive Control of Large-Scale Ecosystem Simulation](https://doi.org/10.1145/3842499) | 调整大尺度生态模拟中的群落演化 |
| 木材腐朽 | Yang 等（2026）· [Woodstock: Interactive Modeling of Fungal Wood Decay](https://s2026.conference-schedule.org/presentation/?id=papers_1334&sess=sess103) | 耦合腐朽进程、木材状态与束状结构力学，模拟木材分解形态 |

### 植被燃烧与火场

| 尺度 | 代表工作 | 交换过程 |
| --- | --- | --- |
| 单株 | Pirk 等（2017）· [Interactive wood combustion for botanical tree models](https://doi.org/10.1145/3130800.3130814) | 木材燃烧、几何消耗与热量交换 |
| 林地 | Hädrich 等（2021）· [Fire in paradise: mesoscale simulation of wildfires](https://wp.faculty.wmi.amu.edu.pl/papers/Haedrich.etal-2021-Wildfires.pdf) | 中尺度植被燃烧、风场与火势传播 |
| 燃料结构 | Kokosza 等（2024）· [Scintilla: Simulating Combustible Vegetation for Wildfires](https://doi.org/10.1145/3658192) | 可燃植被的结构及模拟 |
| 城乡交界 | Wrede 等（2026）· [Flamescapes: Simulating the Wildlandfire Urban Interface](https://helgewrede.github.io/flamescapes/) | 林火、建筑和周边燃料之间的传播 |

**关联**　[多物理场耦合](coupling.md#多物理场耦合与相变) · [反应与燃烧](coupling.md#反应与燃烧) · [场景声与流体](sound.md#从运动到声信号)

<a name="实现与对照实验"></a>

## 数据与基准

| 场景与数据 | 控制量 | 度量 |
| --- | --- | --- |
| [OpenTopography](https://www.opentopography.org/start) · [可复现高程模型](https://doi.org/10.1080/15230406.2020.1830856) | 统一投影、水平及垂直单位、采样间隔与无数据掩码 | 高程谱、坡度分布、山脊线与局部曲率 |
| 平面、封闭盆地、双出口地形 | 降雨量、边界水头、邻接关系和填洼策略 | 汇水面积、溢流位置、环路与水量守恒 |
| 基岩河床 | 恒定抬升 U、侵蚀系数 K 与指数 m、n | 稳态河段检验 U = K Aᵐ Sⁿ，A 为汇水面积，S 为坡度 |
| 坡面溃水与泥沙输出 | 水量、材料密度、孔隙率、基岩和松散层 | 地面亏损、悬沙增量、沉积和边界净出沙 |
| 冰川与沙丘 | 积累消融带或主导风向、供沙和基底 | 冰舌长度、槽谷剖面、沙丘横移与物料收支 |
| [树木结构重建评测](https://doi.org/10.1093/aob/mcu062) | 固定采样、遮挡和几何尺度 | 骨架连接、枝长与直径分布、漏枝率 |
| [ICTree](https://doi.org/10.1145/3478513.3480519) · 单株生长 | 固定规则、光场与随机种子，改变竞争强度 | 外观感知、分枝级别、树冠投影与受光比例 |
| 单枝悬臂与阵风 | 枝长、截面惯性矩、弹性模量与阻尼 | 静挠度、固有频率、相位和跨层级跳变 |
| 群落与林火 | 相同地形、燃料和风向，多随机种子 | 密度、物种组成、火线到达时间和燃烧面积 |

## 教材与综述

| 类别 | 文献 |
| --- | --- |
| 地貌学 | Anderson、Anderson（2010）· [Geomorphology: The Mechanics and Chemistry of Landscapes](https://doi.org/10.1017/cbo9780511794827) |
| 演化模型 | Tucker、Hancock（2010）· [Modelling landscape evolution](https://doi.org/10.1002/esp.1952) |
| 地形建模 | Galin 等（2019）· [A Review of Digital Terrain Modeling](https://diglib.eg.org/items/47f03175-46e8-44e8-94ef-663bef354d1c) |
| 地形分析 | Argudo 等（2025）· [Terrain descriptors for landscape synthesis, analysis and simulation](https://doi.org/10.1111/cgf.70080) |
| 算法植物学 | Prusinkiewicz、Lindenmayer（1990）· [The Algorithmic Beauty of Plants](https://algorithmicbotany.org/papers/abop/abop.pdf) |
| 植物发育 | Prusinkiewicz（1998）· [Modeling of spatial structure and development of plants: a review](https://doi.org/10.1016/s0304-4238%2898%2900084-3) |
| 形态表示 | Godin（2000）· [Representing and encoding plant architecture: A review](https://doi.org/10.1051/forest:2000132) |
| 功能结构 | Godin、Sinoquet（2005）· [Functional–structural plant modelling](https://doi.org/10.1111/j.1469-8137.2005.01445.x) |
| 植物重建 | Okura（2022）· [3D modeling and reconstruction of plants and trees: A cross-cutting review across computer graphics, vision, and plant phenotyping](https://doi.org/10.1270/jsbbs.21074) |

## 课程与讲义

- Galin · [Erosion Simulation](https://perso.liris.cnrs.fr/eric.galin/M2/Landscapes/3-erosion-simulation.pdf)
- Algorithmic Botany · [L-Systems: From the Theory to Visual Models of Plants](https://algorithmicbotany.org/papers/sigcourse.2003/2-1-lsystems.pdf) · [论文与课程](https://algorithmicbotany.org/papers/)
- [L-studio 用户手册](https://www.algorithmicbotany.org/lstudio/whatis.html) · [PlantGL 教程](https://plantgl.readthedocs.io/en/latest/)

## 开源实现

| 项目 | 模型 |
| --- | --- |
| [Fastscape](https://github.com/fastscape-lem/fastscape) · [Landlab](https://github.com/landlab/landlab) | 流向、河流下切、坡面扩散与长期地貌演化 |
| [TopoToolbox](https://github.com/wschwanghart/topotoolbox) · [RichDEM](https://github.com/r-barnes/richdem) | 流域提取、地形分析与洼地处理 |
| [OpenAlea L-Py](https://github.com/openalea/lpy) · [PlantGL](https://github.com/openalea/plantgl) | L 系统重写、器官几何与可视化 |
| [CPlantBox](https://github.com/Plant-Root-Soil-Interactions-Modelling/CPlantBox) | 根系、生长、水分与碳输运 |
| [DisMech](https://github.com/structurescomp/dismech-rods) | 弹性杆、枝条弯曲和扭转测试 |

[专题索引](#专题索引) · [课程与讲座](courses.md#按专题选课) · [论文检索](literature.md#会议期刊与检索) · [软件与工具](software.md) · [研究者与团队](people.md) · [首页](../README.md)
