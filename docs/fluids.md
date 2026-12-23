# 流体动画与输运

[首页](../README.md) · [研究地图](../README.md#研究地图) · [资源索引](../README.md#资源索引) · [研究者与团队](people.md)

- **[液体、烟雾与火焰](#液体烟雾与火焰)**　[主要文献](#主要文献) · [自由表面与多尺度](#自由表面与多尺度) · [黏性与非牛顿流体](#黏性与非牛顿流体) · [涡旋与曲面流](#涡旋与曲面流) · [烟雾与燃烧](#烟雾与燃烧) · [体数据与图像](#体数据与图像) · [路线与资料](#路线与资料)
- **[粒子与网格传递](#粒子与网格传递)**　[速度传递规则](#速度传递规则) · [文献脉络](#文献脉络) · [误差定位](#误差定位)
- **[流映射（Flow Maps）](#流映射flow-maps)**　[长时间输运](#长时间输运) · [对照实验](#对照实验)

## 液体、烟雾与火焰

图形学流体模拟常将速度输运、外力、黏性与压力投影分步处理。液体需要追踪自由表面。烟雾涉及密度、温度等场的输运。燃烧还涉及反应、热释放及可能的体积膨胀。

**相关研究者**　[Rook Bridson](people.md#p-bridson-rook) · [Sunil Hadap](people.md#p-hadap-sunil) · [Stefan Jeschke](people.md#p-jeschke-stefan) · [Doyub Kim](people.md#p-kim-doyub) · [任博 Bo Ren](people.md#p-ren-bo) · [Jos Stam](people.md#p-stam-jos) · [Jerry Tessendorf](people.md#p-tessendorf-jerry) · [Nils Thuerey](people.md#p-thuerey-nils) · [王笑琨 Xiaokun Wang](people.md#p-wang-xiaokun) · [Yizhou Yu](people.md#p-yu-yizhou)

**团队**　[Computational Sciences Group · KAUST](people.md#g-csg) · [ISTA · Computer Graphics and Physics Simulation](people.md#g-ista-wojtan) · [Stanford Computer Graphics Laboratory](people.md#g-stanford) · [TUM Physics-Based Simulation](people.md#g-tum)

### 主要文献

| 方向 | 资料 | 主要内容 |
| --- | --- | --- |
| 网格流体 | Stam（1999）· [Stable Fluids](https://graphics.stanford.edu/courses/cs448-01-spring/papers/stam.pdf) | 半拉格朗日输运、隐式扩散与压力投影。大步长下仍需关注数值耗散 |
| 液体与自由面 | Foster、Fedkiw（2001）· [Practical Animation of Liquids](https://graphics.stanford.edu/papers/water/water.pdf)，Enright 等（2002）· [Animation and Rendering of Complex Water Surfaces](https://www-graphics.stanford.edu/papers/water-sg02/) | 水面表示、粒子辅助追踪及界面细节 |
| 波浪 | [Water Wave Packets（2017）](https://visualcomputing.ist.ac.at/publications/2017/WWP/) | 用波包表示色散与传播，适用范围取决于波浪模型假设 |
| 格子玻尔兹曼方法 | [Kinetic Simulation of Turbulent Multifluid Flows（2024）](https://www.physicsbasedanimation.com/2024/05/11/kinetic-simulation-of-turbulent-multifluid-flows/) | 将多相场与格子速度分布结合，处理不同混溶条件 |
| 多尺度两相流 | [A Unified Multi-Scale Method for Simulating Two-Phase Immiscible Flows（2026）](https://alexey.stomakhin.com/research/unifluids.html) | 统一处理网格可分辨的分层流与亚网格分散相 |
| 连续场表示 | [Gaussian Fluids（2025）](https://xjr01.github.io/GaussianFluids/) | 以高斯函数表示速度场，结合空间微分与优化求解 |

**相关研究者**　[Toshiya Hachisuka](people.md#p-hachisuka-toshiya) · [Shi-Min Hu](people.md#p-hu-shi-min) · [Insung Ihm](people.md#p-ihm-insung) · [Byungmoon Kim](people.md#p-kim-byungmoon) · [Chang-Hun Kim](people.md#p-kim-chang-hun) · [Yiying Tong](people.md#p-tong-yiying)

### 自由表面与多尺度

- [八叉树流体（2004）](https://physbam.stanford.edu/papers/stanford2004-02.pdf)在局部提高空间分辨率。[黏性自由表面（2008）](https://www.cs.ubc.ca/labs/imager/tr/2008/Batty_ViscousFluids/)关注黏性边界离散及卷曲、屈曲等现象。
- [Wave Particles（2007）](https://www.cemyuksel.com/research/waveparticles/)与波包方法以降维方式表示水波。它们的主要用途是自由表面传播，翻卷、卷气和破碎通常需要另行建模。
- [多材料网格追踪](https://www.cs.columbia.edu/cg/multitracker/)处理泡沫、液膜与交汇线。几何重建和界面力离散共同影响小尺度稳定性。

[海洋模拟与绘制综述](https://diglib.eg.org/items/13496d23-2351-443a-bbc9-f07c1510b574)比较频谱、几何和物理方法。[交互式表面波](https://jtessen.people.clemson.edu/reports/papers_files/SimInterSurfWaves.pdf)、[波粒子](https://www.cemyuksel.com/research/waveparticles/)、[波包](https://visualcomputing.ist.ac.at/publications/2017/WWP/)关注表面传播。[自适应粒子采样](https://ryichando.graphics/sheetflip/tvcg.html)和[各向异性核重建](https://faculty.cc.gatech.edu/~turk/my_papers/sph_surfaces.pdf)用于细薄液膜或粒子表面。几何重建能改善液面的连续性，质量守恒仍由输运和体积约束决定。

**相关研究者**　[Nuttapong Chentanez](people.md#p-chentanez-nuttapong) · [Stefan Jeschke](people.md#p-jeschke-stefan) · [Takashi Kanai](people.md#p-kanai-takashi) · [Zhehao Li](people.md#p-li-zhehao) · [Fabrice Neyret](people.md#p-neyret-fabrice) · [Jerry Tessendorf](people.md#p-tessendorf-jerry) · [Cem Yuksel](people.md#p-yuksel-cem)

### 黏性与非牛顿流体

| 模型 | 状态与算子 | 资料 |
| --- | --- | --- |
| 牛顿流体 | 应变率决定黏性应力，液面及固壁条件影响隐式离散 | [自由表面黏性](https://www.cs.ubc.ca/labs/imager/tr/2008/Batty_ViscousFluids/)、[几何多重网格](https://cs.uwaterloo.ca/~c2batty/papers/Aanjaneya2019/Aanjaneya2019.pdf)、[黏性 SPH](https://gamma.cs.unc.edu/ViscousSPH/ViscousSPH.pdf) |
| 黏弹性 | 速度场之外保留弹性或应力历史 | [A Method for Animating Viscoelastic Fluids](https://graphics.berkeley.edu/papers/Goktekin-AMF-2004-08/Goktekin-AMF-2004-08.pdf)、[非牛顿粒子流体](https://sites.google.com/icmc.usp.br/apneto/publications) |
| 细丝 | 一维曲线及截面变量逼近三维细长流动 | [Discrete Viscous Threads](https://www.cs.columbia.edu/cg/threads/) |

低速堆积、细丝盘绕与剪切回弹涉及不同的时间尺度。改变分辨率时，数值耗散可能掩盖真实黏度，应同时比较速度剖面和总动能。

**相关研究者**　[Mridul Aanjaneya](people.md#p-aanjaneya-mridul) · [Adam Bargteil](people.md#p-bargteil-adam) · [Christopher Batty](people.md#p-batty-christopher) · [何小伟 Xiaowei He](people.md#p-he-xiaowei) · [李胜 Sheng Li](people.md#p-li-sheng) · [Afonso Paiva](people.md#p-paiva-afonso) · [Tetsuya Takahashi](people.md#p-takahashi-tetsuya) · [Etienne Vouga](people.md#p-vouga-etienne)

### 涡旋与曲面流

[涡段](https://shiyingxiong.github.io/index.html)与[涡粒子流映射](https://vpfm.sinanw.com/)追踪旋涡结构并重建速度。[Schrödinger’s Smoke](https://cseweb.ucsd.edu/~alchern/projects/SchrodingersSmoke/SchrodingersSmoke.pdf)利用复数波函数表示不可压缩流动。曲面上的速度需位于切空间，跨三角形输运要处理局部坐标变化。[曲面不可压缩流](https://i.cs.hku.hk/~yzyu/publication/fstm.pdf)与[函数式曲面流体](https://ddg.num.math.uni-goettingen.de/pdf/ff-surf.pdf)分别体现参数域与算子表示的取舍。闭合曲面上的环量、散度与拓扑相关流动都是独立的检验量。

[Adaptive Fluid Cohomology on Surfaces（2026）](https://arxiv.org/abs/2607.12001)结合空间和时间自适应处理曲面欧拉流。[Fast VEM Fluid Simulation（2026）](https://arxiv.org/abs/2607.17725)以虚单元近似处理复杂边界。前者关注流形上的演化和拓扑自由度，后者关注裁切单元上的离散与计算效率。

**相关研究者**　[Mirela Ben-Chen](people.md#p-ben-chen-mirela) · [Albert Chern](people.md#p-chern-albert) · [Ulrich Pinkall](people.md#p-pinkall-ulrich) · [Yuchen Sun](people.md#p-sun-yuchen) · [Max Wardetzky](people.md#p-wardetzky-max) · [Shiying Xiong](people.md#p-xiong-shiying) · [Yizhou Yu](people.md#p-yu-yizhou) · [朱博 Bo Zhu](people.md#p-zhu-bo)

### 烟雾与燃烧

- Fedkiw、Stam、Jensen（2001）· [Visual Simulation of Smoke](https://graphics.stanford.edu/papers/smoke/)引入涡量约束力以补偿粗网格烟雾中的细节损失。
- Nguyen 等（2002）· [Physically Based Modeling and Animation of Fire](https://graphics.stanford.edu/~henrik/papers/fire/)以反应界面描述燃料与高温产物。
- [涡粒子法（2005）](https://www.graphics.stanford.edu/papers/vortex_particle-sig05/)以随动粒子传递小尺度旋转信息，结合网格求解烟雾、水体和爆炸效应。
- [Wavelet Turbulence（2008）](https://graphics.stanford.edu/~djames/publication/wavelet-turbulence-for-fluid-simulation/)利用多尺度信号补充细节。[流映射（Flow Maps）](#流映射flow-maps)关注输运过程本身的耗散，两者的评价依据不同。
- [Flamescapes（2026）](https://helgewrede.github.io/flamescapes/)研究野地与城市交界区域的火灾传播，涉及不同燃料和空间尺度。

[化学反应流](https://diglib.eg.org/items/244092d4-3b6e-4a4b-9434-6ac8ff994573)处理反应物与热释放，[高低速气体](https://graphics.eecs.berkeley.edu/papers/Gao-SGF-2009-10/)讨论速度尺度相差显著的区域。[云动画](https://cgl.ethz.ch/Downloads/Seminar_Arbeiten/2002_03/dobashiSiggraph00clouds.pdf)以元胞自动机近似局部演化，[小波域引导](https://diglib.eg.org/server/api/core/bitstreams/30ddf509-7ae8-41d4-808e-94a3245d3142/content)通过控制目标改变烟雾形态，[物理约束神经场](https://rachelcmy.github.io/pinf_smoke/data/paper.pdf)从多视角观测恢复密度和运动。

**相关研究者**　[Albert Chern](people.md#p-chern-albert) · [Mengyu Chu](people.md#p-chu-mengyu) · [Yoshinori Dobashi](people.md#p-dobashi-yoshinori) · [Ron Fedkiw](people.md#p-fedkiw-ron) · [Shi-Min Hu](people.md#p-hu-shi-min) · [Insung Ihm](people.md#p-ihm-insung) · [Theodore Kim](people.md#p-kim-theodore) · [Chenfeng Li](people.md#p-li-chenfeng) · [Dominik L. Michels](people.md#p-michels-dominik) · [Tomoyuki Nishita](people.md#p-nishita-tomoyuki) · [Derek Nowrouzezahrai](people.md#p-nowrouzezahrai-derek) · [Peter Schröder](people.md#p-schroder-peter) · [Enhua Wu](people.md#p-wu-enhua) · [Shiying Xiong](people.md#p-xiong-shiying)

**团队**　[Computational Sciences Group · KAUST](people.md#g-csg)

### 体数据与图像

密度、温度和燃料浓度经传递函数影响消光、发射或散射。相同图像可能对应不同场量。[Ray Tracing: The Next Week](https://raytracing.github.io/books/RayTracingTheNextWeek.html)给出参与介质采样的基础示例。[OpenVDB](https://www.openvdb.org/)与[动态 NanoVDB](https://research.nvidia.com/labs/prl/publication/sifakis2026dynamic/)分别提供稀疏体存储和 GPU 动态拓扑操作。比较模拟时宜固定体渲染参数，并保留速度、密度切片与随时间变化的积分量。

**相关研究者**　[Yoshinori Dobashi](people.md#p-dobashi-yoshinori) · [Tomoyuki Nishita](people.md#p-nishita-tomoyuki) · [Peter Shirley](people.md#p-shirley-pete)

### 路线与资料

网格方法侧重离散散度、压力投影和边界处理。[光滑粒子流体动力学（SPH）](sph.md)通过粒子邻域构造算子。[粒子与网格传递](#粒子与网格传递)结合粒子输运和网格求解。[界面、边界与拓扑变化](coupling.md#界面边界与拓扑变化)比较液面追踪与多相耦合。

**计算与验证**　[半拉格朗日法](https://graphics.stanford.edu/courses/cs448-01-spring/papers/stam.pdf)沿速度场回溯并插值，[FlowFixer](https://diglib.eg.org/items/e446fc6e-73e7-4808-b5da-918c049dacc0)用前后向输运估计误差。不可压缩求解以压力投影校正散度，压力边界与离散梯度需匹配。[Mantaflow](https://github.com/thunil/mantaflow)和[Jet](https://github.com/doyubkim/fluid-engine-dev)可用于对照网格与粒子方法。平移与旋转测试隔离输运，静水与溃坝检验重力和液面，涡环检验耗散及环量。

综述与实现　[图形学流体模拟综述](https://link.springer.com/article/10.1007/s41095-023-0368-y) · [Bridson 教材](https://www.routledge.com/Fluid-Simulation-for-Computer-Graphics-Second-Edition/Bridson/p/book/9781482232837) · [SIGGRAPH 讲义](https://www.cs.ubc.ca/~rbridson/fluidsimulation/) · [软件索引](software.md#流体与连续介质)

## 粒子与网格传递

粒子携带随材料运动的状态，背景网格用于计算压力、力或边界响应。粒子到网格的传递常写作 P2G，反向传递写作 G2P。传递规则与网格上的物理方程可以独立变化。

**相关研究者**　[Jan Bender](people.md#p-bender-jan) · [Bernhard Braun](people.md#p-braun-bernhard) · [Rook Bridson](people.md#p-bridson-rook) · [Fernando de Goes](people.md#p-de-goes-fernando) · [蒋陈凡夫 Chenfanfu Jiang](people.md#p-jiang-chenfanfu) · [Craig Schroeder](people.md#p-schroeder-craig) · [Alexey Stomakhin](people.md#p-stomakhin-alexey) · [Rene Winchenbach](people.md#p-winchenbach-rene)

**团队**　[Disney Animation Research](people.md#g-disney)

### 速度传递规则

| 方案 | 关键操作 | 典型特征 |
| --- | --- | --- |
| PIC | 将更新后的网格速度插值回粒子 | 反复往返产生滤波，速度变化趋于平滑 |
| FLIP | 把网格速度变化量插值后累加到原粒子速度 | 降低传递耗散，网格无法感知的粒子模式可能累积 |
| APIC | 每个粒子携带平移及局部仿射速度信息 | 更好地保留旋转和局部线性速度变化，增加存储与运算 |
| PolyPIC | 将局部表示扩展到更高阶的多项式基 | 提高局部近似能力，增加拟合与稳定性要求 |

### 文献脉络

- Brackbill、Ruppel（1986）· [FLIP](https://www.sciencedirect.com/science/article/pii/0021999186902111)讨论粒子与网格间的增量传递。[Animating Sand as a Fluid（2005）](https://www.cs.ubc.ca/~rbridson/docs/zhu-siggraph05-sandfluid.pdf)将相关传递用于图形学颗粒模拟。
- Jiang 等（2015）· [The Affine Particle-In-Cell Method](https://www.disneyanimation.com/publications/the-affine-particle-in-cell-method/)讨论动量传递、滤波和粒子速度近似。
- Fu 等（2017）· [A Polynomial Particle-In-Cell Method](https://www.math.ucdavis.edu/~jteran/papers/FGGJT17.pdf)扩展局部速度空间。[MLS-MPM（2018）](https://yuanming.taichi.graphics/publication/2018-mlsmpm/)从移动最小二乘角度联系传递与应力离散。

[Spatiotemporal FLIP（2026）](https://ge.in.tum.de/publications/spatiotemporal-flip/)将 FLIP 的状态传递扩展到时空离散，面向自由表面和两相流的大时间步推进。相同粒子数下，需对照单位物理时间的传递次数、压力求解成本及大步长造成的轨迹误差。

### 误差定位

固定粒子分布并关闭外力和压力更新。均匀平移、刚体旋转与局部涡旋的往返传递可分别检查线动量、角动量和小尺度耗散。完整流体场景还叠加压力、输运与边界误差。

演示与实现　[PIC / FLIP 实验](https://matthias-research.github.io/pages/tenMinutePhysics/18-flip.html) · [Fluid Engine Dev](https://github.com/doyubkim/fluid-engine-dev) · [Taichi MPM](https://github.com/yuanming-hu/taichi_mpm)

关联　[材料点法（MPM）](mpm.md#材料点法mpm) · [液体、烟雾与火焰](#液体烟雾与火焰) · [流映射（Flow Maps）](#流映射flow-maps)

## 流映射（Flow Maps）

流映射描述同一流体微团在两个时刻之间的位置对应。前向映射推进材料位置，后向映射给出当前采样点的来源。对向量、协向量或涡量进行输运时，还可能需要映射导数。

**相关研究者**　[Yitong Deng](people.md#p-deng-yitong) · [Yuchen Sun](people.md#p-sun-yuchen) · [朱博 Bo Zhu](people.md#p-zhu-bo)

### 长时间输运

| 文献 | 表示和计算 | 主要权衡 |
| --- | --- | --- |
| [Stable Fluids（1999）](https://graphics.stanford.edu/courses/cs448-01-spring/papers/stam.pdf) | 单步半拉格朗日回溯 | 实现直接，重复重采样会耗散高频信息 |
| [BiMocq²（2019）](https://www.math.ucla.edu/~cffjiang/research/qu2019advection/qu2019advection.pdf) | 双向映射与误差修正 | 长程输运精度与映射畸变、重置频率 |
| [Covector Fluids（2022）](https://cseweb.ucsd.edu/~viscomp/projects/SIG22CovectorFluids/) | 协向量形式与映射导数 | 改变被输运量及其变换方式 |
| [Neural Flow Maps（2023）](https://yitongdeng-projects.github.io/neural_flow_maps_webpage/) | 以神经速度缓存表示时空速度历史 | 长时间轨迹查询与拟合开销 |
| [Particle Flow Maps（2024）](https://pfm-gatech.github.io/pfm-website/index.html) | 由粒子携带流映射相关状态 | 减少历史查询，需处理粒子覆盖与重采样 |
| [Leapfrog Flow Maps（2025）](https://yuchen-sun-cg.github.io/projects/lfm/) | 混合速度与冲量，采用交错时间推进 | 面向实时预算的精度与成本平衡 |
| [Vortex Particle Flow Maps（2025）](https://vpfm.sinanw.com/) | 涡粒子和流映射结合 | 关注涡结构演化与速度场恢复 |

### 对照实验

旋转场可检查回溯误差，涡环相互作用用于观察结构保持与耗散。比较时应固定网格或有效空间分辨率，报告重置、压力投影及速度历史维护的成本。显式添加的湍流细节应单独评估。

代码　[BiMocq²](https://github.com/ziyinq/Bimocq) · [Neural Flow Maps](https://github.com/yitongdeng-projects/neural_flow_maps_code) · [Particle Flow Maps](https://github.com/pfm-gatech/particle-flow-maps)

关联　[液体、烟雾与火焰](#液体烟雾与火焰) · [粒子与网格传递](#粒子与网格传递) · [神经表示](learning.md#状态表示与演化)
