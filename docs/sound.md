# 物理声音合成

[English](en/sound.md) · [首页](../README.md) · [研究地图](../README.md#研究地图) · [专题索引](#专题索引) · [教材与综述](#教材与综述) · [课程与讲义](#课程与讲义) · [开源实现](#开源实现) · [数据与基准](#数据与基准) · [研究者与团队](people.md)

## 专题索引

| 声源与任务 | 源模型 | 传递与反演 |
| --- | --- | --- |
| 敲击、碰撞、滚动、摩擦 | [从运动到声信号](#从运动到声信号) · [冲击与持续接触](#冲击与持续接触) | [振动模态与降阶](#振动模态与降阶) · [声辐射与传递](#声辐射与传递) |
| 壳、杆、布料与破碎 | [薄结构与断裂](#薄结构与断裂) | [运动边界与波动声源](#运动边界与波动声源) · [杆与毛发](cloth.md#杆与毛发) |
| 水滴、雨、海浪、气泡 | [气泡声学](#气泡声学) · [液体与降水](#液体与降水) | [气泡、泡沫与白水](fluids.md#气泡泡沫与白水) · [界面追踪](coupling.md#界面追踪) |
| 气流、火焰与环境 | [气动声与燃烧](#气动声与燃烧) | [几何声学](#几何声学) · [波动传播](#波动传播) · [混合求解与混响](#混合求解与混响) |
| 交互场景与听者 | [传播预计算与动态场景](#传播预计算与动态场景) | [双耳与空间声音](#双耳与空间声音) · [听觉与视听评价](#听觉与视听评价) |
| 材料、形状与空间恢复 | [物体辨识与反向拟音](#物体辨识与反向拟音) · [数据驱动声源](#数据驱动声源) | [材料与几何设计](#材料与几何设计) · [声场重建与可微声学](#声场重建与可微声学) |

**相关研究者**　[Doug L. James](people.md#p-james-doug) · [Timothy Langlois](people.md#p-langlois-timothy) · [Wei Li](people.md#p-li-wei) · [Zhehao Li](people.md#p-li-zhehao) · [Ming C. Lin](people.md#p-lin-ming) · [James F. O’Brien](people.md#p-obrien-james) · [Kui Wu](people.md#p-wu-kui) · [Changxi Zheng](people.md#p-zheng-changxi)

**团队**　[Berkeley Graphics](people.md#g-berkeley) · [Stanford Computer Graphics Laboratory](people.md#g-stanford)

## 从运动到声信号

| 环节 | 输入与自由度 | 输出与检查量 |
| --- | --- | --- |
| 动画与接触 | 物体位置、碰撞时刻、滑动速度、冲量、接触法线 | 按事件定位激励，有限时长力脉冲的积分应与冲量一致 |
| 弹性振动 | 质量、刚度、阻尼、约束与外力时程 | 位移、法向速度或加速度，固有频率与衰减率 |
| 气泡与流体源 | 气泡体积、形状、压力、相邻气泡与自由面 | 体积振荡、耦合频率与声压 |
| 声源辐射 | 振动边界、体积通量、媒质密度与声速 | 随频率、距离和方向变化的辐射场 |
| 场景传播 | 声源与听者轨迹、障碍几何、吸声与散射 | 直达声、早期反射、绕射与晚期混响 |
| 听者渲染 | 到达方向、头部姿态与个体头相关传递函数 | 左右耳信号、到达时差、声级差与频谱线索 |
| 时钟同步 | 物理步、接触子步、声学步、音频采样与视频帧 | 统一时间原点，区分事件延迟、传播时间和处理延迟 |

### 冲击与持续接触

| 激励 | 代表工作 | 建模对象 |
| --- | --- | --- |
| 形状与声音 | van den Doel、Pai（1998）· [The Sounds of Physical Shapes](https://doi.org/10.1162/105474698565794) | 形状、材料、接触位置与声音响应 |
| 物理运动 | O'Brien 等（2001）· [Synthesizing sounds from physically based motion](https://jamesobrien.com/papers/Obrien-SSF-2001-08/index.html) | 变形运动、表面振动与声辐射 |
| 实时拟音 | van den Doel 等（2001）· [FoleyAutomatic: physically-based sound effects for interactive simulation and animation](https://doi.org/10.1145/383259.383322) | 碰撞、滑动与滚动的连续激励 |
| 刚体动画 | O'Brien 等（2002）· [Synthesizing sounds from rigid-body simulations](https://doi.org/10.1145/545261.545290) | 用刚体接触事件激励可听振动 |
| 粗糙表面 | Ren 等（2010）· [Synthesizing contact sounds between textured models](https://doi.org/10.1109/vr.2010.5444799) | 在几何、表面纹理和微观粗糙度之间分配接触激励 |
| 模态接触 | Zheng、James（2011）· [Toward high-quality modal contact sound](https://doi.org/10.1145/1964921.1964933) | 接触力和物体高频振动的相互作用 |
| 加速度噪声 | Chadwick 等（2012）· [Precomputed acceleration noise for improved rigid-body sound](https://doi.org/10.1145/2185520.2185599) | 刚体快速加速产生的短时声辐射 |
| 地面声 | Qu、James（2019）· [On the Impact of Ground Sound](https://graphics.stanford.edu/papers/ground/) | 把被撞击的地面纳入发声物体集合 |

**相关研究者**　[Kees van den Doel](people.md#p-van-den-doel-kees)

**关联**　[碰撞与接触响应](contact.md#碰撞检测与接触响应) · [固体与有限元](solids.md#有限元法fem)

### 薄结构与断裂

| 声源 | 代表工作 | 激励与响应 |
| --- | --- | --- |
| 薄壳 | Chadwick 等（2009）· [Harmonic shells: a practical nonlinear sound model for near-rigid thin shells](https://doi.org/10.1145/1661412.1618465) | 近刚性薄壳的非线性谐波 |
| 碎片 | Zheng、James（2010）· [Rigid-body fracture sound with precomputed soundbanks](https://doi.org/10.1145/1833349.1778806) | 预计算声库与断裂后碎片的接触事件 |
| 布料 | An 等（2012）· [Motion-driven concatenative synthesis of cloth sounds](https://doi.org/10.1145/2185520.2185598) | 以布料运动特征检索、拼接对应录音 |
| 褶皱 | Cirio 等（2016）· [Crumpling sound synthesis](https://doi.org/10.1145/2980179.2982400) | 薄片屈曲、褶皱等短时事件的发声 |
| 弹性杆 | Schweickart 等（2017）· [Animating elastic rods with sound](https://doi.org/10.1145/3072959.3073680) | 将杆的可见运动与可听振动联系起来 |

### 气泡声学

| 尺度 | 代表工作 | 频率与激励 |
| --- | --- | --- |
| 孤立球泡 | Minnaert（1933）· [XVI. On musical air-bubbles and the sounds of running water](https://doi.org/10.1080/14786443309462277) | 液体中气泡半径、环境压力与径向脉动频率 |
| 非球形气泡 | Strasberg（1953）· [The Pulsation Frequency of Nonspherical Gas Bubbles in Liquids](https://doi.org/10.1121/1.1907076) | 气泡形状对固有频率的影响 |
| 相互作用 | Feuillade（2001）· [Acoustically coupled gas bubbles in fluids: Time-domain phenomena](https://doi.org/10.1121/1.1369102) | 时域中的气泡声耦合 |
| 气泡云 | Leroy 等（2005）· [The bubble cloud as an N-degree of freedom harmonic oscillator](https://doi.org/10.1140/epje/i2004-10139-4) | 多自由度振子系统的集体响应 |
| 脱离 | Deane、Czerski（2008）· [The acoustic excitation mechanism of bubbles released from a nozzle](https://doi.org/10.1121/1.2934587) | 气泡从喷口脱离时的声激励 |
| 破碎 | Czerski、Deane（2011）· [The effect of coupling on bubble fragmentation acoustics](https://doi.org/10.1121/1.3514416) | 气泡分裂事件及相互作用产生的声辐射 |
| 合并 | Czerski（2011）· [A candidate mechanism for exciting sound during bubble coalescence](https://doi.org/10.1121/1.3553175) | 两泡合并时的激励机制 |
| 泡阵列 | Leroy 等（2018）· [Acoustics of Bubble Arrays: Role Played by the Dipole Response of Bubbles](https://doi.org/10.3390/fluids3040095) | 集体声响应中的偶极项 |
| 形状到频率 | Li 等（2026）· [BubbleGym: A Practical Shape-to-Frequency Model for Acoustic Bubbles](https://li-zhehao.github.io/BubbleGym-OpenSource/) | 从非球形气泡几何估计谐振频率 |

**关联**　[表面张力](fluids.md#表面张力与润湿) · [气泡、泡沫与白水](fluids.md#气泡泡沫与白水) · [气泡与泡膜](coupling.md#气泡与泡膜)

### 液体与降水

| 现象 | 代表工作 | 模拟变量 |
| --- | --- | --- |
| 程序水声 | van den Doel（2005）· [Physically Based Models for Liquid Sounds](https://doi.org/10.1145/1101530.1101554) | 气泡群尺寸和激励事件的统计模型 |
| 流体动画 | Zheng、James（2009）· [Harmonic Fluids](https://www.cs.cornell.edu/projects/HarmonicFluids/) | 从模拟提取气泡事件并计算脉动声 |
| 自动水声 | Moss 等（2010）· [Sounding liquids: Automatic sound synthesis from fluid simulation](https://doi.org/10.1145/1805964.1805965) | 从流体运动产生时变液体声 |
| 复杂气泡 | Langlois 等（2016）· [Toward animating water with complex acoustic bubbles](https://doi.org/10.1145/2897824.2925904) | 考虑周边环境和气泡几何的声学响应 |
| 耦合气泡 | Xue 等（2023）· [Improved Water Sound Synthesis using Coupled Bubbles](https://graphics.stanford.edu/~djames/publication/improved-water-sound-synthesis-using-coupled-bubbles/) | 联立多个气泡振动并更新声源强度 |
| 水滴 | Bolsée、Bolsée（2018）· [A Fast Water Droplet Sound Simulation](https://doi.org/10.1109/ic3d.2018.8657882) | 水滴入水时的短时声响 |
| 降雨 | Liu 等（2019）· [Physically-based statistical simulation of rain sound](https://doi.org/10.1145/3306346.3323045) | 雨滴群的统计分布和撞击声 |
| 破碎波 | Deane、Stokes（2002）· [Scale dependence of bubble creation mechanisms in breaking waves](https://doi.org/10.1038/nature00967) | 卷气过程与生成气泡的尺度分布 |
| 波浪水下声 | Deane、Stokes（2010）· [Model calculations of the underwater noise of breaking waves and comparison with experiment](https://doi.org/10.1121/1.3419774) | 破碎波气泡群所产生的水下噪声 |
| 海浪空气声 | Bolin、Åbom（2010）· [Air-borne sound generated by sea waves](https://doi.org/10.1121/1.3327815) | 岸边海浪产生的空气声 |
| 示例海浪声 | Wang、Liu（2018）· [Example‐based synthesis for sound of ocean waves caused by bubble dynamics](https://doi.org/10.1002/cav.1835) | 由气泡动力学匹配波浪声样本 |
| 声音检索 | Saito 等（2021）· [A Liquid Sound Retrieval using History of Velocities in Physically-based Simulation](https://doi.org/10.1145/3476124.3488643) | 依据水流速度历史匹配声音片段 |

### 气动声与燃烧

| 现象 | 代表工作 | 时空表示 |
| --- | --- | --- |
| 气流绕物 | Dobashi 等（2003）· [Real-time rendering of aerodynamic sound using sound textures based on computational fluid dynamics](https://doi.org/10.1145/882262.882339) | 由计算流体动力学生成可重用的气动声纹理 |
| 湍流 | Dobashi 等（2004）· [Synthesizing Sound from Turbulent Field using Sound Textures for Interactive Fluid Simulation](https://doi.org/10.1111/j.1467-8659.2004.00785.x) | 以湍流场参数控制声音纹理 |
| 火焰 | Chadwick、James（2011）· [Animating fire with sound](https://doi.org/10.1145/2010324.1964979) | 火焰运动、燃烧膨胀与同步火声 |
| 环境声 | Verron 等（2010）· [A 3-D Immersive Synthesizer for Environmental Sounds](https://doi.org/10.1109/tasl.2009.2037402) | 空间分布的程序化环境声源 |
| 扩展声源 | Zhang 等（2019）· [Acoustic texture rendering for extended sources in complex scenes](https://doi.org/10.1145/3355089.3356566) | 由场景几何和声源空间范围构造声纹理 |
| 声景 | Zheng 等（2020）· [Real-time rendering of decorative sound textures for soundscapes](https://doi.org/10.1145/3414685.3417875) | 实时调度环境声纹理 |

**关联**　[烟雾与燃烧](fluids.md#烟雾与燃烧) · [涡旋与湍流](fluids.md#涡旋与湍流) · [植被燃烧](terrain.md#植被燃烧与火场)

## 模态、传播与重建

### 振动模态与降阶

| 计算 | 变量与操作 | 检验 |
| --- | --- | --- |
| 特征问题 | 在线性小变形下求 $K\phi_i=\omega_i^2 M\phi_i$，约束和支承决定振型 | 剔除自由刚体的零频模态，检查质量正交性和特征残差 |
| 模态投影 | 质量归一化后以 $\phi_i^\mathsf{T} f(t)$ 构造广义力 | 改变敲击位置和方向，检查节点附近的模态激励 |
| 模态响应 | 在经典阻尼假设下逐模态积分二阶振子 | 固有频率、阻尼比、衰减和采样带宽 |
| 模态截断 | 按频带、辐射效率和激励幅度筛选 | 比较频带能量、频谱峰与听觉差异 |
| 接触重采样 | 将有限时长脉冲映射到音频时钟 | 保留冲量和起始时刻，控制混叠及数值抖动 |

| 任务 | 代表工作 | 算法 |
| --- | --- | --- |
| 大规模特征问题 | Arbenz 等（2005）· [A comparison of eigensolvers for large-scale 3D modal analysis using AMG-preconditioned iterative methods](https://doi.org/10.1002/nme.1365) | 比较稀疏模态分析的预条件特征求解器 |
| 实时调度 | Raghuvanshi、Lin（2006）· [Interactive sound synthesis for large scale environments](https://doi.org/10.1145/1111411.1111429) | 在大场景中分配活动声源和振动计算 |
| 频域合成 | Bonneel 等（2008）· [Fast modal sounds with scalable frequency-domain synthesis](https://doi.org/10.1145/1399504.1360623) | 选择频率分量并在频域组合模态声 |
| 振型压缩 | Langlois 等（2014）· [Eigenmode compression for modal sound models](https://doi.org/10.1145/2601097.2601177) | 压缩空间振型数据，降低接触查询代价 |
| 分块特征求解 | Duersch 等（2018）· [A Robust and Efficient Implementation of LOBPCG](https://doi.org/10.1137/17m1129830) | 大规模稀疏问题的 LOBPCG 实现 |

**关联**　[降阶与并行计算](solvers.md#降阶自适应与并行计算) · [弹性体模态](solids.md#模态子空间与超降阶) · [降阶与采样](solvers.md#基空间与采样) · [时间离散与稳定性](integration.md#时间积分与稳定性)

### 声辐射与传递

| 方案 | 代表工作 | 表面到声场 |
| --- | --- | --- |
| FEM 与 BEM | Kopuz、Lalor（1995）· [Analysis of interior acoustic fields using the finite element method and the boundary element method](https://doi.org/10.1016/0003-682x%2894%2900045-w) | 区域有限元和边界元在封闭声场中的比较 |
| 预计算传递 PAT | James 等（2006）· [Precomputed acoustic transfer: output-sensitive, accurate sound generation for geometrically complex vibration sources](https://graphics.stanford.edu/~djames/publication/precomputed-acoustic-transfer-output-sensitive-accurate-sound-generation-for-geometrically-complex-vibration-sources/) | 对各振型预计算空间辐射函数 |
| 紧凑传递算子 | Antani 等（2012）· [Interactive sound propagation using compact acoustic transfer operators](https://doi.org/10.1145/2077341.2077348) | 用压缩算子表达声学传递 |
| 交互近似 | Li 等（2015）· [Interactive Acoustic Transfer Approximation for Modal Sound](https://doi.org/10.1145/2820612) | 近似计算模态声音的听者响应 |
| 时域预计算 | Wang、James（2019）· [KleinPAT: optimal mode conflation for time-domain precomputation of acoustic transfer](https://doi.org/10.1145/3306346.3322976) | KleinPAT 合并模态激励以减少波动求解 |
| 方向性 | Lemke 等（2025）· [Physics-Informed Identification and Interpolation of the Directivity of Sound Sources](https://doi.org/10.1109/taslp.2024.3519872) | 从有限测量估计声源的方向响应 |

### 运动边界与波动声源

| 边界或介质 | 代表工作 | 处理 |
| --- | --- | --- |
| 运动界面 | Wang 等（2018）· [Toward wave-based sound synthesis for computer animation](https://doi.org/10.1145/3197517.3201318) | 将动画中的表面加速度等条件输入时域波动求解器 |
| 混合离散 | Xue 等（2024）· [WaveBlender: Practical Sound-Source Animation in Blended Domains](https://graphics.stanford.edu/papers/waveblender/) | 在相邻时刻的离散之间过渡，处理运动或变形边界 |
| 动态介质 | Wang 等（2026）· [Robust Volumetric Wave Rendering for Aerial Spatial Audio in Dynamic Media via Cumulant LBM](https://doi.org/10.1111/cgf.70547) | 用累积量格子玻尔兹曼法模拟空气中的空间声 |

### 几何声学

| 传播路径 | 代表工作 | 场景表示 |
| --- | --- | --- |
| 声线追踪 | Krokstad 等（1968）· [Calculating the acoustical room response by the use of a ray tracing technique](https://doi.org/10.1016/0022-460x%2868%2990198-3) | 统计声线经反射后到达接收区的时间和能量 |
| 镜像声源 | Allen、Berkley（1979）· [Image method for efficiently simulating small-room acoustics](https://doi.org/10.1121/1.382599) | 平面镜面反射的等效声源与路径长度 |
| 声束追踪 | Funkhouser 等（1998）· [A beam tracing approach to acoustic modeling for interactive virtual environments](https://doi.org/10.1145/280814.280818) | 以声束穿过可见区域并递归反射 |
| 边缘绕射 | Tsingos 等（2001）· [Modeling acoustics in virtual environments using the uniform theory of diffraction](https://doi.org/10.1145/383259.383323) | 以一致性绕射理论近似几何阴影区的传播 |
| 声学渲染方程 | Siltanen 等（2007）· [The room acoustic rendering equation](https://doi.org/10.1121/1.2766781) | 将表面反射和传播写成积分方程 |
| 视锥追踪 | Lauterbach 等（2007）· [Interactive sound rendering in complex and dynamic scenes using frustum tracing](https://doi.org/10.1109/tvcg.2007.70567) | 成组处理动态场景的传播路径 |
| 高阶路径 | Schissler 等（2014）· [High-order diffraction and diffuse reflections for interactive sound propagation in large environments](https://doi.org/10.1145/2601097.2601216) | 高阶绕射及漫反射 |
| 双向追踪 | Cao 等（2016）· [Interactive sound propagation with bidirectional path tracing](https://doi.org/10.1145/2980179.2982431) | 连接源端与接收端生成的路径 |
| 动态图形 | Schissler 等（2021）· [Fast diffraction pathfinding for dynamic sound propagation](https://doi.org/10.1145/3450626.3459751) | 加速动态场景的绕射路径搜索 |
| 绕射滤波 | Kirsch、Ewert（2023）· [A Universal Filter Approximation of Edge Diffraction for Geometrical Acoustics](https://doi.org/10.1109/taslp.2023.3264737) | 把边缘绕射编码为滤波器 |

**相关研究者**　[Nicolas Tsingos](people.md#p-tsingos-nicolas)

### 波动传播

| 求解路线 | 代表工作 | 数值计算 |
| --- | --- | --- |
| 时域差分 | Botteldooren（1995）· [Finite-difference time-domain simulation of low-frequency room acoustic problems](https://doi.org/10.1121/1.413817) | 直接求解低频房间声场 |
| 吸收边界 | Liu、Tao（1997）· [Perfectly matched layers for acoustic waves in viscous media: Applications to underwater acoustics](https://doi.org/10.1121/1.419314) | 在波动域边界加入完全匹配层 |
| 数字波导网格 | Murphy 等（2007）· [Acoustic Modeling Using the Digital Waveguide Mesh](https://doi.org/10.1109/msp.2007.323264) | 以离散波传播网络模拟声场 |
| 矩形分解 | Raghuvanshi 等（2009）· [Efficient and Accurate Sound Propagation Using Adaptive Rectangular Decomposition](https://doi.org/10.1109/tvcg.2009.28) | 将波动域划分为自适应矩形区域 |
| 并行时域 | Mehra 等（2012）· [An efficient GPU-based time domain solver for the acoustic wave equation](https://doi.org/10.1016/j.apacoust.2011.05.012) | GPU 加速声学波动方程 |
| 等效声源 | Mehra 等（2013）· [Wave-based sound propagation in large open scenes using an equivalent source formulation](https://doi.org/10.1145/2451236.2451245) | 在大型开放场景中近似物体散射场 |
| 高阶差分 | Hamilton、Bilbao（2017）· [FDTD Methods for 3-D Room Acoustics Simulation With High-Order Accuracy in Space and Time](https://doi.org/10.1109/taslp.2017.2744799) | 提高时空离散精度并控制频散 |
| 二维近似 | Rosen 等（2020）· [Interactive sound propagation for dynamic scenes using 2D wave simulation](https://doi.org/10.1111/cgf.14099) | 以二维波动模拟支持动态场景交互 |

**相关研究者**　[Stefan Bilbao](people.md#p-bilbao-stefan)

**团队**　[NESS · University of Edinburgh](people.md#g-edinburgh)

### 混合求解与混响

| 分解 | 代表工作 | 组合与近似 |
| --- | --- | --- |
| 人工混响 | Schroeder（1962）· [Natural Sounding Artificial Reverberation](https://aes.org/publications/elibrary-page/?id=849) | 利用延迟、梳状滤波与全通结构近似衰减 |
| 房间声学 | Naylor（1993）· [ODEON—Another hybrid room acoustical model](https://doi.org/10.1016/0003-682x%2893%2990047-a) | 镜像源与射线追踪组合 |
| 频带分解 | Southern 等（2013）· [Room Impulse Response Synthesis and Validation Using a Hybrid Acoustic Model](https://doi.org/10.1109/tasl.2013.2263139) | 组合房间声学模型生成并验证冲激响应 |
| 波与声线 | Yeh 等（2013）· [Wave-ray coupling for interactive sound propagation in large complex scenes](https://doi.org/10.1145/2508363.2508420) | 在局部波动域与大场景声线路径之间传递声场 |

### 传播预计算与动态场景

| 场景 | 代表工作 | 存储与调度 |
| --- | --- | --- |
| 动态源与听者 | Taylor 等（2009）· [RESound: interactive sound rendering for dynamic virtual environments](https://doi.org/10.1145/1631272.1631311) | 动态几何中的交互式传播与渲染 |
| 波动预计算 | Raghuvanshi 等（2010）· [Precomputed wave simulation for real-time sound propagation of dynamic sources in complex scenes](https://doi.org/10.1145/1778765.1778805) | 预计算不同源点、接收点组合的传播响应 |
| 参数压缩 | Raghuvanshi、Snyder（2014）· [Parametric wave field coding for precomputed sound propagation](https://doi.org/10.1145/2601097.2601184) | 对传播时延、声级与混响等参数编码 |
| 虚拟环境 | Mehra 等（2015）· [WAVE: Interactive Wave-based Sound Propagation for Virtual Environments](https://doi.org/10.1109/tvcg.2015.2391858) | 面向交互应用的波动传播 |
| 多声源 | Schissler、Manocha（2016）· [Interactive Sound Propagation and Rendering for Large Multi-Source Scenes](https://doi.org/10.1145/2943779) | 大场景中的路径计算和声音渲染 |
| 方向压缩 | Raghuvanshi、Snyder（2018）· [Parametric directional coding for precomputed sound propagation](https://doi.org/10.1145/3197517.3201339) | 存储到达方向随位置变化的声场 |
| 互易性 | Chaitanya 等（2020）· [Directional sources and listeners in interactive sound propagation using reciprocal wave field coding](https://doi.org/10.1145/3386569.3392459) | 联合处理有指向性的发声体与听者 |

**相关研究者**　[Nikunj Raghuvanshi](people.md#p-raghuvanshi-nikunj)

### 双耳与空间声音

| 表示 | 代表工作 | 听者端信息 |
| --- | --- | --- |
| 双耳重放 | Møller（1992）· [Fundamentals of binaural technology](https://doi.org/10.1016/0003-682x%2892%2990046-u) | 头部、耳廓与声源方向相关的传递 |
| 声场合成 | Berkhout 等（1993）· [Acoustic control by wave field synthesis](https://doi.org/10.1121/1.405852) | 通过扬声器阵列重建区域声场 |
| Ambisonics | Malham、Myatt（1995）· [3-D Sound Spatialization using Ambisonic Techniques](https://doi.org/10.2307/3680991) | 球谐声场编码、旋转与解码 |
| 双耳线索 | Baumgarte、Faller（2003）· [Binaural cue coding-part I: psychoacoustic fundamentals and design principles](https://doi.org/10.1109/tsa.2003.818109) | 声级差、时间差和相干性等空间参数 |
| 声源定位 | Faller、Merimaa（2004）· [Source localization in complex listening situations: Selection of binaural cues based on interaural coherence](https://doi.org/10.1121/1.1791872) | 混响环境下的双耳线索选择 |
| 个体 HRTF | Ziegelwanger 等（2015）· [Numerical calculation of listener-specific head-related transfer functions and sound localization: Microphone model and mesh discretization](https://doi.org/10.1121/1.4922518) | 个体头部几何、测点模型与网格误差 |
| 听觉拟合 | Yamamoto、Igarashi（2017）· [Fully perceptual-based 3D spatial sound individualization with an adaptive variational autoencoder](https://doi.org/10.1145/3130800.3130838) | 依据听者反馈个性化空间声音 |

### 物体辨识与反向拟音

| 观测 | 代表工作 | 反演目标 |
| --- | --- | --- |
| 受控交互 | Pai 等（2001）· [Scanning Physical Interaction Behavior of 3D Objects](https://www.cs.ubc.ca/labs/lci/papers/docs2001/pai-acmesiggraph2001.pdf) | 从测量获得物体的多模态交互响应 |
| 样本录音 | Ren 等（2013）· [Example-guided physically based modal sound synthesis](https://gamma-web.iacs.umd.edu/AUDIO_MATERIAL/examplebasedsoundsynthesis.pdf) | 从声音样本匹配模态参数 |
| 目标声轨 | Langlois、James（2014）· [Inverse-Foley animation: synchronizing rigid-body motions to sound](https://www.cs.cornell.edu/Projects/Sound/ifa/) | 求解与声音事件同步的刚体运动 |
| 微小振动 | Davis 等（2014）· [The visual microphone: passive recovery of sound from video](https://doi.org/10.1145/2601097.2601119) | 从高速视频中的表面振动恢复声音 |
| 材料录音 | Sterling 等（2019）· [Audio-Material Reconstruction for Virtualized Reality Using a Probabilistic Damping Model](https://doi.org/10.1109/tvcg.2019.2898822) | 用概率阻尼模型恢复材料声学属性 |
| 冲击声 | Clarke 等（2022）· [DiffImpact: Differentiable Rendering and Identification of Impact Sounds](https://graphics.stanford.edu/~djames/publication/diffimpact-differentiable-rendering-and-identification-of-impact-sounds/) · [PMLR](https://proceedings.mlr.press/v164/clarke22a.html) | 对接触、振动和辐射过程求导以拟合物体属性 |

**相关研究者**　[Jiajun Wu](people.md#p-wu-jiajun)

### 数据驱动声源

| 表征 | 代表工作 | 预测对象 |
| --- | --- | --- |
| 视频到声音 | Owens 等（2016）· [Visually Indicated Sounds](https://arxiv.org/abs/1512.08512) | 从可见击打动作与材料外观估计声音 |
| 模态参数 | Jin 等（2020）· [Deep-Modal: Real-Time Impact Sound Synthesis for Arbitrary Shapes](https://doi.org/10.1145/3394171.3413572) | 从任意物体形状预测冲击声 |
| 模态与辐射 | Jin 等（2022）· [NeuralSound: learning-based modal sound synthesis with acoustic transfer](https://doi.org/10.1145/3528223.3530184) | 从物体几何学习模态振动及声学传递 |
| 视听模态场 | Shao 等（2026）· [Objects as Audio-Visual Modal Sound Fields](https://arxiv.org/abs/2608.05145) | 由多视图观测和声学样本重建物体级模态声场 |
| 交互合成 | Zhao 等（2026）· [NeuroSonic: Instant Neural Impact Sound Synthesis With Learned Acoustic Transfer](https://doi.org/10.1002/cav.70162) | 用学习到的振型与辐射近似降低在线计算量 |

### 材料与几何设计

| 目标 | 代表工作 | 设计变量 |
| --- | --- | --- |
| 声场控制 | Dühring 等（2008）· [Acoustic design by topology optimization](https://doi.org/10.1016/j.jsv.2008.03.042) | 用材料拓扑改变声学响应 |
| 接触音色 | Bharaj 等（2015）· [Computational design of metallophone contact sounds](https://doi.org/10.1145/2816795.2818108) | 调整被击打结构的几何和特征频率 |
| 模块化滤波 | Li 等（2016）· [Acoustic voxels: computational optimization of modular acoustic filters](https://doi.org/10.1145/2897824.2925960) | 组织体素构件以获得目标声学滤波 |
| 表面响应 | Chew 等（2025）· [Acoustic Reliefs](https://doi.org/10.1145/3763287) | 联合优化扩散器的方向散射均匀度与目标图像外观 |

### 声场重建与可微声学

| 观测或目标 | 代表工作 | 估计量 |
| --- | --- | --- |
| 声学测量 | Pelzer、Vorländer（2013）· [Inversion of a room acoustics model for the determination of acoustical surface properties in enclosed spaces](https://doi.org/10.1121/1.4800297) | 反演房间边界的声学性质 |
| 实测混响 | Pilch（2020）· [Optimization-based method for the calibration of geometrical acoustic models](https://doi.org/10.1016/j.apacoust.2020.107495) | 校准几何声学场景 |
| 空间采样 | Luo 等（2022）· [Learning Neural Acoustic Fields](https://arxiv.org/abs/2204.00628) | 从稀疏测量预测位置相关的声学响应 |
| 早期反射 | Zhi 等（2023）· [A Differentiable Image Source Model for Room Acoustics Optimization](https://doi.org/10.1109/waspaa58266.2023.10248140) | 可微镜像声源模型与房间参数 |
| 方向声场 | Ick 等（2025）· [Direction-Aware Neural Acoustic Fields for Few-Shot Interpolation of Ambisonic Impulse Responses](https://arxiv.org/abs/2505.13617) | 方向相关的多通道冲激响应插值 |
| 几何声学梯度 | Finnendahl 等（2025）· [Differentiable Geometric Acoustic Path Tracing using Time-Resolved Path Replay Backpropagation](https://doi.org/10.1145/3730900) | 重放传播路径并对时变响应反向求导 |

**关联**　[控制、设计与反问题](inverse.md#控制设计与反问题) · [可微模拟](inverse.md#可微模拟) · [跨模态观测](inverse.md#声音与跨模态观测) · [视频、声音与参数反演](learning.md#视频声音与参数反演)

## 评价与资料

### 听觉与视听评价

| 问题 | 代表工作 | 观测量 |
| --- | --- | --- |
| 事件归因 | Sekuler 等（1997）· [Sound alters visual motion perception](https://doi.org/10.1038/385308a0) | 声响如何改变对视觉运动的判断 |
| 时间同步 | Morein-Zamir 等（2003）· [Auditory capture of vision: examining temporal ventriloquism](https://doi.org/10.1016/s0926-6410%2803%2900089-2) | 声音对视觉事件时间的影响 |
| 空间定位 | Alais、Burr（2004）· [The Ventriloquist Effect Results from Near-Optimal Bimodal Integration](https://doi.org/10.1016/j.cub.2004.01.029) | 视觉与听觉位置线索的可靠度 |
| 材料辨认 | Bonneel 等（2010）· [Bimodal perception of audio-visual material properties for virtual environments](https://doi.org/10.1145/1658349.1658350) | 视觉外观与接触声音共同影响材料判断 |
| 感知优先级 | Tsingos 等（2004）· [Perceptual audio rendering of complex virtual environments](https://doi.org/10.1145/1015706.1015710) | 按可听性筛选复杂环境中的声音 |
| 渐进计算 | Moeck 等（2007）· [Progressive perceptual audio rendering of complex scenes](https://doi.org/10.1145/1230100.1230133) | 改变声源计算预算时的感知误差 |
| 跨模态资源 | Doukakis 等（2017）· [Audiovisual Resource Allocation for Bimodal Virtual Environments](https://doi.org/10.1111/cgf.13258) | 在声音和图像之间分配交互渲染资源 |

## 数据与基准

| 数据或平台 | 来源 | 可控制或观测的量 |
| --- | --- | --- |
| 声源传递 | Clarke 等（2023）· [RealImpact: A Dataset of Impact Sound Fields for Real Objects](https://arxiv.org/abs/2306.09944) | 敲击位置、力时程、物体与麦克风位姿 |
| 多感官对象 | Gao 等（2022）· [ObjectFolder 2.0: A Multisensory Object Dataset for Sim2Real Transfer](https://arxiv.org/abs/2204.02389) | 物体几何、触觉和冲击响应 |
| 房间声学 BRAS | Brinkmann 等（2021）· [A benchmark for room acoustical simulation. Concept and database](https://doi.org/10.1016/j.apacoust.2020.107867) | 几何、边界条件与测量的冲激响应 |
| 声场学习 | Chen 等（2022）· [SoundSpaces 2.0: A Simulation Platform for Visual-Acoustic Learning](https://arxiv.org/abs/2206.08312) | 室内场景、声源与听者的空间关系 |
| 个体传递函数 | Algazi 等（2001）· [The CIPIC HRTF Database](https://www.ece.ucdavis.edu/cipic/wp-content/uploads/sites/12/2015/04/cipic_WASSAP_2001_143.pdf) | 测量方向、人体尺寸与双耳响应 |
| 移动声源 | [WaveSolver Dataset](https://graphics.stanford.edu/projects/wavesolver/dataset/dataset_table.html) | 物体运动、边界激励及声场结果 |
| 空间声数据 | [SOFA 数据与文件约定](https://www.sofaconventions.org/mediawiki/index.php/Files) | 方向坐标、采样率、距离和通道顺序 |

## 实现与可重复实验

| 算例 | 控制变量 | 比较量 |
| --- | --- | --- |
| 悬挂薄板敲击 | 固定几何、支承、材料与听者距离，改变敲击位置和持续时间 | 频谱峰、相对模态幅度、衰减时间和起声误差 |
| 滑动与滚动 | 表面粗糙度、载荷与相对速度 | 频带能量、速度相关性与周期性 |
| 孤立振动球源 | 源半径、频率、介质、测点与外边界距离 | 传播时延、近远场幅度、相位和反射误差 |
| 单泡与泡群 | 固定环境压力和液体密度，依次改变半径、形状、泡间距 | 球泡频率与半径反比关系、耦合频率分裂和衰减 |
| 空房脉冲 | 长宽高、反射条件、源点和接收点 | 镜像路径时延、早期衰减时间 EDT、混响时间与清晰度 |
| 绕射与移动源 | 固定边缘几何和相对轨迹，调节时空步长 | 阴影区频响、Doppler 频移、边界穿越时的非物理脉冲 |
| 头部转动 | 固定声源，校准头部坐标与姿态时间戳 | 耳间时差、耳间声级差、前后混淆和角度误差 |
| 视听对照 | 隔离单一线索，匹配响度并随机化呈现次序 | 同步判断阈值、材料辨认率、定位误差与置信区间 |

## 教材与综述

| 类别 | 文献 |
| --- | --- |
| 图形学 | Liu、Manocha（2020）· [Sound Synthesis, Propagation, and Rendering: A Survey](https://arxiv.org/abs/2011.05538) |
| 视听感知 | Hulusic 等（2012）· [Acoustic Rendering and Auditory–Visual Cross‐Modal Perception and Interaction](https://doi.org/10.1111/j.1467-8659.2011.02086.x) |
| 声源建模 | Avanzini（2023）· [Procedural Modeling of Interactive Sound Sources in Virtual Reality](https://doi.org/10.1007/978-3-031-04021-4_2) |
| 混响 | Välimäki 等（2012）· [Fifty Years of Artificial Reverberation](https://doi.org/10.1109/TASL.2012.2189567) |
| 声学边界元 | Kirkup（2019）· [The Boundary Element Method in Acoustics: A Survey](https://doi.org/10.3390/app9081642) |
| 可听化 | Vorländer（2020）· [Auralization: Fundamentals of Acoustics, Modelling, Simulation, Algorithms and Acoustic Virtual Reality](https://doi.org/10.1007/978-3-030-51202-6) |
| 听觉场景 | Bregman（1990）· [Auditory Scene Analysis: The Perceptual Organization of Sound](https://doi.org/10.7551/mitpress/1486.001.0001) |

## 课程与讲义

- James、Langlois、Mehra、Zheng · [Physically Based Sound for Computer Animation and Virtual Environments，SIGGRAPH 2016](https://graphics.stanford.edu/courses/sound/)
- Stanford CS 448Z · [Physically Based Animation and Sound](https://graphics.stanford.edu/courses/cs448z/) · [刚体与模态作业](https://graphics.stanford.edu/courses/cs448z-15-fall/HW2/CS448Z_2015fa_HW2_RBD_Modal.pdf)
- Doug L. James · [Physics-Based Sound Synthesis](https://graphics.stanford.edu/~djames/research/physics-based-sound/)

## 开源实现

| 项目 | 组件 |
| --- | --- |
| [ModalSound](https://github.com/cxzheng/ModalSound) · [TDW PyImpact](https://github.com/threedworld-mit/tdw/blob/master/Documentation/lessons/py_impact/py_impact.md) | 模态声课程代码与刚体碰撞事件 |
| [NeuralSound](https://github.com/hellojxt/NeuralSound) | Deep-Modal 与 NeuralSound |
| [BubbleGym](https://github.com/stanford-gfxsim/BubbleGym) | 气泡几何、声源频率与测试 |
| [Bempp-cl](https://github.com/bempp/bempp-cl) | 声学边界积分算子 |
| [Pyroomacoustics](https://github.com/LCAV/pyroomacoustics) | 镜像源、房间冲激响应和麦克风阵列 |
| [Steam Audio](https://github.com/ValveSoftware/steam-audio) | 交互传播、反射及空间声音 |
| [SoundSpaces](https://github.com/facebookresearch/sound-spaces) | 视觉与声学联合模拟 |

[专题索引](#专题索引) · [课程与讲座](courses.md#按专题选课) · [论文检索](literature.md#会议期刊与检索) · [软件与工具](software.md) · [研究者与团队](people.md) · [首页](../README.md)
