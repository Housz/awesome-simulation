# 反问题与可微模拟

[English](en/inverse.md) · [首页](../README.md) · [研究地图](../README.md#研究地图) · [问题索引](#问题索引) · [方法索引](#方法索引) · [教材与综述](#教材与综述) · [课程与讲义](#课程与讲义) · [实现与工具](#实现与工具) · [数据与基准](#数据与基准) · [研究者与团队](people.md)

## 问题索引

| 目标或观测 | 待求量 | 方法与实例 |
| --- | --- | --- |
| 由运动、载荷或声音推断材料 | 刚度、阻尼、摩擦、应力与初始状态 | [材料与系统辨识](#材料与系统辨识) · [声音与跨模态观测](#声音与跨模态观测) · [辨识与验证](#辨识与验证) |
| 由图像恢复烟雾、液体与物体 | 密度、速度、边界、几何和本构 | [图像与体数据](#图像与体数据) · [流体与粒子求导](#流体与粒子求导) |
| 调整动作与关键帧 | 控制力、关节驱动、初值、接触事件 | [时空控制与轨迹优化](#时空控制与轨迹优化) · [刚体与角色控制](#刚体与角色控制) · [变形与流体控制](#变形与流体控制) |
| 设计形状与机构 | 静止形状、厚度、驱动与材料分区 | [静止形状与预变形](#静止形状与预变形) · [机构与软体机器人](#机构与软体机器人) · [拓扑与材料设计](#拓扑与材料设计) |
| 对模拟器求导 | 状态灵敏度、参数梯度与 Hessian 作用 | [导数对象](#导数对象) · [残差、轨迹与事件](#残差轨迹与事件) · [梯度检验](#梯度检验) |

## 方法索引

| 计算任务 | 专题 |
| --- | --- |
| [控制、设计与反问题](#控制设计与反问题) | [参数化与观测](#参数化与观测) · [辨识与验证](#辨识与验证) · [求解路径](#求解路径) |
| [实验、观测与重建](#实验观测与重建) | [材料与系统辨识](#材料与系统辨识) · [图像与体数据](#图像与体数据) · [声音与跨模态观测](#声音与跨模态观测) |
| [运动与控制](#运动与控制) | [时空控制与轨迹优化](#时空控制与轨迹优化) · [刚体与角色控制](#刚体与角色控制) · [变形与流体控制](#变形与流体控制) |
| [几何、材料与制造](#几何材料与制造) | [静止形状与预变形](#静止形状与预变形) · [机构与软体机器人](#机构与软体机器人) · [拓扑与材料设计](#拓扑与材料设计) |
| [可微模拟](#可微模拟) | [导数对象](#导数对象) · [代表路线](#代表路线) · [残差、轨迹与事件](#残差轨迹与事件) · [刚体、摩擦与接触求导](#刚体摩擦与接触求导) · [流体与粒子求导](#流体与粒子求导) · [梯度检验](#梯度检验) |
| [资料与实验](#资料与实验) | [教材与综述](#教材与综述) · [课程与讲义](#课程与讲义) · [实现与工具](#实现与工具) · [数据与基准](#数据与基准) |

## 控制、设计与反问题

**相关研究者**　[Timothy Langlois](people.md#p-langlois-timothy)

### 参数化与观测

| 组成 | 定义与例子 |
| --- | --- |
| 设计或未知量 $\theta$ | 材料参数场、初始条件、外载、静止几何、控制序列、接触系数 |
| 状态 $x$ 与正向约束 $R(x,\theta)=0$ | 静力平衡、时间步残差、轨迹约束与边界条件 |
| 观测 $y_i$ 与预测 $H_i(x,\theta)$ | 点位、力、体素、相机投影、深度、振动或声压 |
| 数据项 | 以噪声尺度加权观测残差，异常值可用稳健损失 |
| 先验与代价 | 平滑、稀疏、对称、材料范围、能耗、制造成本 |
| 可行域 | 体积、厚度、应力与行程限制，单元有效性、碰撞与摩擦 |

**问题形式**　$\min_{x,\theta}\ \sum_i \rho_i(H_i(x,\theta)-y_i)+\beta P(\theta)$，满足 $R=0$ 与设计约束。控制问题中的 $y_i$ 可为目标轨迹或关键帧。

### 辨识与验证

| 问题 | 诊断 | 对照 |
| --- | --- | --- |
| 不可辨识 | 观测雅可比的秩、奇异值与参数相关性 | 改变加载方向、测点、驱动频率或试样尺寸 |
| 量纲与尺度 | 质量与刚度的同比缩放、像素与物理长度、时钟偏差 | 独立测量质量、尺度和时标 |
| 噪声与先验 | 重复测量、噪声模型、正则强度 | 留出不同载荷、不同视角或时间段 |
| 模型失配 | 残差随应变率、分辨率或边界位置系统变化 | 替换本构、接触模型和观测模型 |
| 离散偏差 | 细化网格、缩短时步、收紧容差后重估参数 | 用不同网格或独立求解器生成合成观测 |
| 不确定性 | 多初值、参数剖面、后验样本及预测区间 | 留出实验覆盖率与校准曲线 |

**关联**　[应变与本构](models.md#应变与本构) · [精度与稳定性](models.md#精度稳定性与计算性能) · [数据驱动本构](learning.md#材料与本构)

**相关研究者**　[Stelian Coros](people.md#p-coros-stelian) · [杜韬 Tao Du](people.md#p-du-tao) · [Christian Hafner](people.md#p-hafner-christian) · [李一飞 Yifei Li](people.md#p-li-yifei) · [Melina Skouras](people.md#p-skouras-melina) · [Bernhard Thomaszewski](people.md#p-thomaszewski-bernhard) · [Nobuyuki Umetani](people.md#p-umetani-nobuyuki) · [Bin Wang](people.md#p-wang-bin)

### 求解路径

| 方法 | 计算对象 | 适用情形 |
| --- | --- | --- |
| 有限差分、无导数搜索 | 扰动后重复正向模拟 | 黑盒程序、少量变量、离散设计 |
| 直接灵敏度、前向自动微分 | 给定参数方向的状态变化 | 少量输入、多组观测 |
| 离散伴随、反向自动微分 | 标量目标对全部输入的梯度 | 材料场、长控制序列、形状参数 |
| 约化空间优化 | 每轮求解正向问题，再更新参数 | 可稳定求解的平衡或轨迹 |
| 全空间优化 | 把状态、设计量和约束组成稀疏系统 | 直接配点、接触模式与多时刻目标 |
| 贝叶斯反演、数据同化 | 似然、先验与后验，或时序状态分布 | 观测噪声与模型不确定性 |

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 集合滤波 | Evensen（1994）· [Sequential Data Assimilation with a Nonlinear Quasi-Geostrophic Model Using Monte Carlo Methods](https://doi.org/10.1029/94JC00572) | 通过样本集合传播协方差并吸收新观测 |
| 伴随设计 | Giles、Pierce（2000）· [An Introduction to the Adjoint Approach to Design](https://doi.org/10.1023/A:1011430410075) | 对状态约束引入伴随变量，消去显式状态灵敏度 |
| 模型校准 | Kennedy、O’Hagan（2001）· [Bayesian Calibration of Computer Models](https://doi.org/10.1111/1467-9868.00294) | 区分观测噪声与正向模型偏差，估计参数的后验分布 |
| CMA-ES | Hansen（2016）· [The CMA Evolution Strategy: A Tutorial](https://arxiv.org/abs/1604.00772) | 以采样和协方差自适应进行连续无导数搜索 |
| 稀疏 Gauss–Newton | Zehnder 等（2021）· [SGN](https://doi.org/10.1145/3470005 "SGN: Sparse Gauss-Newton for Accelerated Sensitivity Analysis") | 保留稀疏状态约束，避免显式形成稠密灵敏度矩阵 |

**关联**　[校准与不确定性](models.md#校准与不确定性) · [数值求解与优化](solvers.md#数值求解与优化) · [梯度检验](#梯度检验)

**相关研究者**　[Chang-Hun Kim](people.md#p-kim-chang-hun) · [C. Karen Liu](people.md#p-liu-karen) · [刘利斌 Libin Liu](people.md#p-liu-libin) · [Zherong Pan](people.md#p-pan-zherong) · [Xue Bin (Jason) Peng](people.md#p-peng-xuebin) · [Zoran Popović](people.md#p-popovic-zoran) · [Michiel van de Panne](people.md#p-van-de-panne-michiel) · [Enhua Wu](people.md#p-wu-enhua)

**团队**　[The Movement Lab · Stanford](people.md#g-movement)

## 实验、观测与重建

### 材料与系统辨识

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 体形变 | Choi、Szymczak（2009）· [Fitting solid meshes to animated surfaces using linear elasticity](https://doi.org/10.1145/1477926.1477932) | 以线弹性把动画表面运动传入体网格 |
| 织物 | Wang 等（2011）· [Data-driven elastic models for cloth: modeling and measurement](https://wanghmin.github.io/publication/wang-2011-dde/) | 测量拉伸和弯曲，拟合方向相关的非线性响应 |
| 内部摩擦 | Miguel 等（2013）· [Modeling and estimation of internal friction in cloth](https://doi.org/10.1145/2508363.2508389) | 用加载与卸载过程估计布料内部耗散 |
| 阻尼 | Xu、Barbič（2017）· [Example-based damping design](https://doi.org/10.1145/3072959.3073631) | 由目标运动样例设计衰减响应 |
| 黏弹性 | Hahn 等（2019）· [Real2Sim](https://doi.org/10.1145/3355089.3356548 "Real2Sim: visco-elastic parameter estimation from dynamic motion") | 从动态运动同时推断弹性与黏性 |
| 学习型本构 | Wang 等（2020）· [Learning Elastic Constitutive Material and Damping Models](https://doi.org/10.1111/cgf.14128) | 从变形轨迹拟合储能和阻尼 |
| 弯曲刚度 | Feng 等（2022）· [Learning-Based Bending Stiffness Parameter Estimation by a Drape Tester](https://doi.org/10.1145/3550454.3555464) | 根据悬垂实验估计材料弯曲参数 |
| 软体测量 | Chen 等（2023）· [Capturing Animation-Ready Isotropic Materials Using Systematic Poking](https://doi.org/10.1145/3618406) | 用系统化压入实验采集材料响应 |
| 神经本构 | Ma 等（2023）· [Learning Neural Constitutive Laws from Motion Observations for Generalizable PDE Dynamics](https://proceedings.mlr.press/v202/ma23a.html) | 从运动观测学习可嵌入连续介质求解器的材料关系 |
| 非牛顿流体 | Hamamichi 等（2023）· [Non-Newtonian ViRheometry](https://doi.org/10.1145/3618310 "Non-Newtonian ViRheometry via Similarity Analysis") | 从流动外观和运动相似性估计流变参数 |
| 成衣与纸样 | Yu 等（2024）· [Inverse Garment and Pattern Modeling with a Differentiable Simulator](https://doi.org/10.1111/cgf.15249) | 利用可微模拟联合调整服装与版型 |
| 在线辨识 | Cen 等（2026）· [RealSimLoop: Online Real-to-Sim Adaptation via Differentiable Reduced-Order Simulation with Vision Feedback](https://arxiv.org/abs/2609.09828) | 利用视觉反馈和可微降阶模拟，在线更新仿真参数 |

### 图像与体数据

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 遮挡布料 | White 等（2007）· [Capturing and animating occluded cloth](https://doi.org/10.1145/1276377.1276420) | 从观测恢复被遮挡的织物运动 |
| 水面 | Wang 等（2009）· [Physically guided liquid surface modeling from videos](https://faculty.cc.gatech.edu/~turk/my_papers/liquid_from_video.pdf) | 用流体动力学约束液体表面重建 |
| 烟雾层析 | Gregson 等（2012）· [Stochastic Tomography](https://www.cs.ubc.ca/labs/imager/tr/2012/StochasticTomography/) | 以多视图图像约束体密度采样 |
| 捕获与再模拟 | Gregson 等（2014）· [From Capture to Simulation](https://doi.org/10.1145/2601097.2601147 "From capture to simulation: connecting forward and inverse problems in fluids") | 由流体观测建立可继续推进的模拟状态 |
| 单视图 | Eckert 等（2018）· [Coupled Fluid Density and Motion from Single Views](https://doi.org/10.1111/cgf.13511) | 耦合估计密度与流体运动 |
| 视频标定 | Takahashi、Lin（2019）· [Video-guided real-to-virtual parameter transfer for viscous fluids](https://doi.org/10.1145/3355089.3356551) | 把真实黏性流体的视频运动匹配到模拟参数 |
| 长时输运 | Franz 等（2021）· [Global Transport for Fluid Reconstruction](https://ge.in.tum.de/publications/2021-franz-globtrans/) | 用跨帧输运一致性联合重建密度与速度 |
| 图像监督 | Murthy 等（2021）· [GradSim](https://arxiv.org/abs/2104.02646) | 联立可微物理与渲染，优化系统参数和控制 |
| 深度观测 | Arnavaz 等（2022）· [Differentiable Depth for Real2Sim Calibration of Soft Body Simulations](https://doi.org/10.1111/cgf.14720) | 将模拟深度与真实深度之差回传至软体参数 |
| 稀疏视图 | Chu 等（2022）· [Physics Informed Neural Fields for Smoke Reconstruction with Sparse Data](https://rachelcmy.github.io/pinf_smoke/data/paper.pdf) | 用物理约束神经场联合表示烟雾密度和速度 |
| 连续介质 | Li 等（2023）· [PAC-NeRF](https://arxiv.org/abs/2303.05512) | 把神经辐射场和 MPM 结合，估计几何与物理参数 |
| 光弹性 | Dave 等（2025）· [NeST](https://doi.org/10.1145/3723873 "NeST: Neural Stress Tensor Tomography by leveraging 3D Photoelasticity") | 借助偏振观测重建三维应力张量 |
| 静力平衡重建 | Ma 等（2026）· [REST3D: Reconstructing Physically Stable 3D Scenes from a Single Image](https://arxiv.org/abs/2605.30338) | 由单幅图像重建具有稳定支撑关系的三维物体布局 |

**相关研究者**　[Jiajun Wu](people.md#p-wu-jiajun)

**关联**　[流体重建](fluids.md#观测重建与参数辨识) · [观测重建与控制](learning.md#观测重建与控制) · [材料点法](mpm.md)

### 声音与跨模态观测

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 声音引导运动 | Langlois、James（2014）· [Inverse-Foley Animation](https://doi.org/10.1145/2601097.2601178 "Inverse-Foley animation: synchronizing rigid-body motions to sound") | 调整刚体运动使碰撞事件与声音同步 |
| 乐器形状 | Bharaj 等（2015）· [Computational design of metallophone contact sounds](https://doi.org/10.1145/2816795.2818108) | 以敲击音高与振型目标设计金属发声部件 |
| 撞击声辨识 | Clarke 等（2022）· [DiffImpact](https://graphics.stanford.edu/~djames/publication/diffimpact-differentiable-rendering-and-identification-of-impact-sounds/) | 将声音重建误差传播到接触与材料参数 |

**观测条件**　相机与麦克风位姿 · 采样率与时钟对齐 · 光照、曝光、声学传递与环境噪声 · [物理声音](sound.md)

**关联**　[材料与几何设计](sound.md#材料与几何设计) · [声场重建](sound.md#声场重建与可微声学)

## 运动与控制

### 时空控制与轨迹优化

| 表示 | 变量与稀疏结构 |
| --- | --- |
| 单次射击 | 仅优化初值与控制，由正向模拟生成轨迹 |
| 多重射击 | 各窗口独立初值，端点间加入连续性约束 |
| 直接配点 | 每个节点保留状态和控制，约束邻接时段的积分缺陷 |
| DDP、iLQR | 局部线性或二阶动力学近似与反向动态规划 |
| 模型预测控制 | 有限时域内求解并执行首段控制，按观测滚动更新 |

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 时空约束 | Witkin、Kass（1988）· [Spacetime Constraints](https://publications.ri.cmu.edu/spacetime-constraints) | 以动力学、动作目标和代价联合求解整段轨迹 |
| 弱控制力 | Barbič、Popović（2008）· [Real-time control of physically based simulations using gentle forces](https://doi.org/10.1145/1409060.1409116) | 跟踪已知参考运动并限制外力干扰 |
| 约化最优控制 | Barbič 等（2009）· [Deformable object animation using reduced optimal control](https://doi.org/10.1145/1531326.1531359) | 在低维状态空间优化可变形物体运动 |
| 接触不变优化 | Mordatch 等（2012）· [Discovery of complex behaviors through contact-invariant optimization](https://doi.org/10.1145/2185520.2185539) | 在动作合成中联合调整姿态、接触和控制 |
| 接触隐式轨迹 | Posa 等（2014）· [A Direct Method for Trajectory Optimization of Rigid Bodies through Contact](https://doi.org/10.1177/0278364913506757) | 将摩擦接触互补约束纳入刚体轨迹优化 |
| 稀疏关键帧 | Schulz 等（2014）· [Animating deformable objects using sparse spacetime constraints](https://doi.org/10.1145/2601097.2601156) | 由少量时空条件控制变形体 |

**相关研究者**　[Russ Tedrake](people.md#p-tedrake-russ)

**团队**　[MIT Robot Locomotion Group](people.md#g-mit-rlg)

### 刚体与角色控制

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 刚体编辑 | Popović 等（2000）· [Interactive Manipulation of Rigid Body Simulations](https://grail.cs.washington.edu/wp-content/uploads/2015/08/popovic-2000-imo.pdf) | 利用碰撞事件的局部敏感性调整模拟轨迹 |
| 手绘目标 | Popović 等（2003）· [Motion sketching for control of rigid-body simulations](https://doi.org/10.1145/944020.944025) | 将草绘运动映射为刚体动力学约束 |
| 接触反馈 | Muico 等（2009）· [Contact-aware nonlinear control of dynamic characters](https://doi.org/10.1145/1531326.1531387) | 考虑角色动力学中的接触状态变化 |
| 模态控制 | Jain、Liu（2011）· [Modal-space control for articulated characters](https://doi.org/10.1145/2019627.2019637) | 在关节系统的模态空间中控制动作 |
| 手与肌腱 | Sachdeva 等（2015）· [Biomechanical simulation and control of hands and tendinous systems](https://doi.org/10.1145/2766987) | 用生物力学模型求解手指驱动 |
| 肌肉驱动 | Lee 等（2019）· [Scalable muscle-actuated human simulation and control](https://doi.org/10.1145/3306346.3322972) | 面向高维肌肉系统的运动跟踪和控制 |
| 滚动规划 | Eom 等（2019）· [Model Predictive Control with a Visuomotor System for Physics-based Character Animation](https://doi.org/10.1145/3360905) | 结合视觉运动系统和模型预测控制 |
| 运动捕捉 | Fussell 等（2021）· [SuperTrack](https://doi.org/10.1145/3478513.3480527 "SuperTrack: motion tracking for physically simulated characters using supervised learning") | 物理角色跟踪参考动作 |
| 可微肌腱 | Wang 等（2022）· [Differentiable Simulation of Inertial Musculotendons](https://doi.org/10.1145/3550454.3555490) | 把肌肉与肌腱的惯性响应纳入可微模拟 |

**相关研究者**　[Jovan Popović](people.md#p-popovic-jovan)

**团队**　[Stanford Neuromuscular Biomechanics Lab](people.md#g-nmbl)

**关联**　[刚体与多体](rigid.md) · [角色与生物运动](characters.md) · [碰撞与接触](contact.md)

### 变形与流体控制

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 关键帧 | Treuille 等（2003）· [Keyframe Control of Smoke Simulations](https://grail.cs.washington.edu/projects/smokeControl/) | 优化烟雾控制力以逼近多个时间目标 |
| 几何势 | Hong、Kim（2004）· [Controlling Fluid Animation with Geometric Potential](https://onlinelibrary.wiley.com/doi/10.1002/cav.17) | 用目标几何构造势场并引导流体运动 |
| 目标密度 | Fattal、Lischinski（2004）· [Target-driven smoke animation](https://doi.org/10.1145/1015706.1015743) | 以密度差驱动烟雾并调整目标附近的分布 |
| 伴随控制 | McNamara 等（2004）· [Fluid control using the adjoint method](https://grail.cs.washington.edu/wp-content/uploads/2015/08/mcnamara-2004-fcu.pdf) | 对离散流体步骤做逆序灵敏度传播 |
| 细节保持 | Thürey 等（2009）· [Detail-preserving fluid control](https://doi.org/10.1016/j.gmod.2008.12.007) | 分离大尺度引导与细节运动 |
| 交互形变 | Hildebrandt 等（2012）· [Interactive spacetime control of deformable objects](https://doi.org/10.1145/2185520.2185567) | 在时空中施加约束并更新形变轨迹 |
| 局部编辑 | Barbič 等（2012）· [Interactive editing of deformable simulations](https://doi.org/10.1145/2185520.2185566) | 修改完整变形模拟中的时间片或局部运动 |
| 时空求解 | Pan、Manocha（2017）· [Efficient Solver for Spacetime Control of Smoke](https://doi.org/10.1145/3016963) | 利用时间与空间结构处理烟雾控制问题 |
| 原始对偶 | Inglis 等（2017）· [Primal‐Dual Optimization for Fluids](https://doi.org/10.1111/cgf.13084) | 用分裂更新同时满足流动约束与引导目标 |
| 流体编辑 | Sato 等（2018）· [Editing Fluid Animation Using Flow Interpolation](https://doi.org/10.1145/3213771) | 在流体演化中传播编辑约束 |
| 频域引导 | Forootaninia、Narain（2020）· [Frequency-domain smoke guiding](https://doi.org/10.1145/3414685.3417842) | 按频率分离低频运动与高频细节 |
| 小波引导 | Lyu 等（2024）· [Fast Wavelet-Domain Smoke Guiding](https://diglib.eg.org/server/api/core/bitstreams/30ddf509-7ae8-41d4-808e-94a3245d3142/content) | 分尺度控制烟雾运动 |
| 模态控制 | Chen 等（2024）· [Fluid Control with Laplacian Eigenfunctions](https://doi.org/10.1145/3641519.3657468) | 在 Laplace 特征函数空间求解流体控制 |
| 交互混合 | D. James、E. James（2026）· [Mixwell](https://dougjam.github.io/mixwell-2026/) | 以二维解析势流构造可叠加的混合笔刷 |
| 局部时空窗 | Chen 等（2026）· [Fluid Control with Localized Spacetime Windows](https://arxiv.org/abs/2511.15189) | 将流体控制限制在局部空间和时间范围 |

**关联**　[运动控制与编辑](fluids.md#运动控制与编辑) · [降阶方法](solvers.md#模型降阶与自适应) · [动画制作流程](https://www.disneyanimation.com/process/simulation/)

## 几何、材料与制造

### 静止形状与预变形

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 受力曲线 | Derouet-Jourdan 等（2010）· [Stable inverse dynamic curves](https://doi.org/10.1145/1882261.1866159) | 反推给定载荷下维持目标曲线的静止状态 |
| 毛发 | Derouet-Jourdan 等（2013）· [Inverse dynamic hair modeling with frictional contact](https://doi.org/10.1145/2508363.2508398) | 在摩擦接触下求解毛发的无载形状 |
| 逆弹性 | Chen 等（2014）· [An asymptotic numerical method for inverse elastic shape design](https://doi.org/10.1145/2601097.2601189) | 用渐近数值方法求解形状设计问题 |
| 消除初始下垂 | Hsu 等（2022）· [A general two-stage initialization for sag-free deformable simulations](https://doi.org/10.1145/3528223.3530165) | 两阶段初始化变形体的受力平衡 |
| 释放后的形态 | Panetta 等（2022）· [Shape from Release](https://doi.org/10.1145/3550454.3555518 "Shape from Release: Inverse Design and Fabrication of Controlled Release Structures") | 设计释放预应变后形成目标形状的结构 |
| 混合发丝 | Hsu 等（2023）· [Sag-Free Initialization for Strand-Based Hybrid Hair Simulation](https://doi.org/10.1145/3592143) | 为混合毛发模拟构造无下垂初态 |
| 杆 | Takahashi、Batty（2025）· [Rest Shape Optimization for Sag-Free Discrete Elastic Rods](https://doi.org/10.1111/cgf.70019) | 优化离散弹性杆的静止曲率与形态 |
| 应力辅助设计 | Ruan 等（2026）· [STAGED: Stress-Tensor Assisted Global-local-global solver for interactive Elastic shape Design](https://doi.org/10.1111/cgf.70402) | 以 Cauchy 应力为辅助量，分开处理材料非线性和几何优化 |

**关联**　[布料、薄壳与杆](cloth.md) · [连续固体](solids.md)

### 机构与软体机器人

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 柔性角色 | Skouras 等（2013）· [Computational design of actuated deformable characters](https://studios.disneyresearch.com/2013/07/21/computational-design-of-actuated-deformable-characters/) | 优化材料分区与驱动方式，拟合目标形变 |
| 机械角色 | Coros 等（2013）· [Computational design of mechanical characters](https://doi.org/10.1145/2461912.2461953) | 从目标动作设计机构和连接关系 |
| 充气结构 | Skouras 等（2014）· [Designing inflatable structures](https://doi.org/10.1145/2601097.2601166) | 由目标充气形态反推平面构件 |
| 机器人设计 | Megaro 等（2015）· [Interactive design of 3D-printable robotic creatures](https://doi.org/10.1145/2816795.2818137) | 联合考虑运动、机构和制造约束 |
| 柔顺机构 | Megaro 等（2017）· [A computational design tool for compliant mechanisms](https://doi.org/10.1145/3072959.3073636) | 根据输入驱动与输出轨迹调整弹性连接 |
| 气动软体 | Ma 等（2017）· [Computational design and fabrication of soft pneumatic objects with desired deformations](https://doi.org/10.1145/3130800.3130850) | 设计气腔与驱动以产生指定运动 |
| 形态搜索 | Zhao 等（2020）· [RoboGrammar](https://doi.org/10.1145/3414685.3417831 "RoboGrammar: graph grammar for terrain-optimized robot design") | 用图文法生成并评估地形适应的机器人 |
| 流固驱动 | Ma 等（2021）· [DiffAqua](https://doi.org/10.1145/3450626.3459832 "DiffAqua: a differentiable computational design pipeline for soft underwater swimmers with shape interpolation") | 联合优化游动机器人的形态与控制 |
| 曲面充气 | Panetta 等（2021）· [Computational inverse design of surface-based inflatables](https://doi.org/10.1145/3450626.3459789) | 依据目标曲面设计充气结构 |
| 磁弹性薄壳 | Chen 等（2022）· [Simulation and optimization of magnetoelastic thin shells](https://binwangbfa.github.io/publication/sig22_magneticthinshell/) | 以磁场驱动薄壳，联合模拟和优化形态 |
| 机械运动学 | Maloisel 等（2023）· [Optimal Design of Robotic Character Kinematics](https://doi.org/10.1145/3618404) | 优化机械角色的关节与运动匹配 |

**相关研究者**　[Moritz Bächer](people.md#p-baecher-moritz)

**团队**　[MIT Computational Design and Fabrication Group](people.md#g-mit-cdfg)

### 拓扑与材料设计

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 均质化 | Bendsøe、Kikuchi（1988）· [Generating Optimal Topologies in Structural Design Using a Homogenization Method](https://doi.org/10.1016/0045-7825(88)90086-2) | 以微结构参数描述设计域中的材料分布 |
| 密度法 | Sigmund（2001）· [A 99 Line Topology Optimization Code Written in Matlab](https://doi.org/10.1007/s001580050176) | 单元密度参数、灵敏度滤波和体积约束 |
| 可制造材料 | Bickel 等（2010）· [Design and fabrication of materials with desired deformation behavior](https://doi.org/10.1145/1778765.1778800) | 从预定义材料集合组合目标变形响应 |
| 双尺度 | Wu 等（2013）· [Inverse bi-scale material design](https://doi.org/10.1145/2508363.2508394) | 同时考虑目标宏观行为与细尺度材料 |
| 微结构 | Schumacher 等（2015）· [Microstructures to control elasticity in 3D printing](https://doi.org/10.1145/2766926) | 以单胞几何控制打印物体的弹性 |
| 载荷不确定性 | Langlois 等（2016）· [Stochastic structural analysis for context-aware design and fabrication](https://doi.org/10.1145/2980179.2982436) | 在随机使用条件下评估结构 |
| 双尺度拓扑 | Zhu 等（2017）· [Two-Scale Topology Optimization with Microstructures](https://doi.org/10.1145/3095815) | 组合整体材料分布和微观结构设计 |
| 流道与阻力 | Li 等（2022）· [Fluidic Topology Optimization with an Anisotropic Mixture Model](https://doi.org/10.1145/3550454.3555429) | 以各向异性混合物模型优化流体通道 |
| 最坏载荷 | Zhang 等（2022）· [Large-Scale Worst-Case Topology Optimization](https://doi.org/10.1111/cgf.14698) | 大规模拓扑设计中的最坏情形目标 |
| 形状鲁棒性 | Xing 等（2026）· [Worst-Case Non-parametric Shape Optimization](https://doi.org/10.1145/3841629) | 非参数形状优化中的最坏情形 |

**相关研究者**　[Bernd Bickel](people.md#p-bickel-bernd)

**团队**　[ISTA · Bickel Group](people.md#g-ista-bickel)

**关联**　[体积离散](models.md#体积离散与锁定) · [多物理场耦合](coupling.md) · [非线性优化](solvers.md#非线性与分块迭代)

## 可微模拟

**相关研究者**　[杜韬 Tao Du](people.md#p-du-tao) · [胡渊鸣 Yuanming Hu](people.md#p-hu-yuanming) · [李一飞 Yifei Li](people.md#p-li-yifei) · [Pingchuan Ma](people.md#p-ma-pingchuan) · [Teseo Schneider](people.md#p-schneider-teseo) · [Shinjiro Sueda](people.md#p-sueda-shinjiro) · [Kiwon Um](people.md#p-um-kiwon) · [王笑琨 Xiaokun Wang](people.md#p-wang-xiaokun) · [Rene Winchenbach](people.md#p-winchenbach-rene)

### 导数对象

| 对象 | 定义与计算 | 误差来源 |
| --- | --- | --- |
| 方向导数（JVP） | 输入方向 $v$ 给出 $Jv$ | 方向尺度、求解器精度、分支选择 |
| 向量雅可比积（VJP） | 输出余切量 $w$ 给出 $J^\mathsf{T}w$ | 中间量保存与重放、转置算子 |
| 连续伴随 | 对连续方程和边界条件求变分后再离散 | 离散不一致、边界和跳跃条件 |
| 离散伴随 | 对实际时间步残差求导，反向累积 | 时间离散、非线性残差与转置求解误差 |
| 展开迭代 | 微分实际执行的固定步数求解程序 | 迭代截断、停止判据和重启 |
| 隐式微分 | 对收敛根、最优性条件或 KKT 系统求导 | 解的局部唯一性、线性化奇异和活跃集变化 |
| 二阶信息 | Hessian 向量积、Gauss–Newton 近似 | 残差二阶项、约束曲率与阻尼 |

### 代表路线

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 检查点 | Griewank、Walther（2000）· [Algorithm 799: Revolve](https://doi.org/10.1145/347837.347846) | 在可用存储约束下安排反向模式的重算 |
| 优化层 | Amos、Kolter（2017）· [OptNet](https://proceedings.mlr.press/v70/amos17a.html) | 通过二次规划的 KKT 条件回传梯度 |
| 可微 MPM | Hu 等（2019）· [ChainQueen](https://yuanming.taichi.graphics/publication/2019-chainqueenthesis/) | 用材料点反向传播优化软体机器人的设计与控制 |
| 可微程序 | Hu 等（2020）· [DiffTaichi](https://yuanming.taichi.graphics/publication/2020-difftaichi/) | 对并行模拟核做源变换，组织跨核反向传播 |
| 可微 PD | Du 等（2021）· [DiffPD](https://diffpd.csail.mit.edu/ "DiffPD: Differentiable Projective Dynamics") | 利用局部全局结构加速隐式反向求解 |
| 局部能量 | Schmidt 等（2022）· [TinyAD](https://doi.org/10.1111/cgf.14607 "TinyAD: Automatic Differentiation in Geometry Processing Made Simple") | 对小规模单元函数自动求一、二阶导数 |
| 模块化微分 | Blondel 等（2022）· [Efficient and Modular Implicit Differentiation](https://arxiv.org/abs/2105.15183) | 将最优性残差与具体求解过程解耦 |
| 符号能量 | Fernández-Fernández 等（2025）· [SymX](https://doi.org/10.1145/3764928 "SymX: Energy-based Simulation from Symbolic Expressions") | 生成局部能量、梯度和 Hessian 计算 |
| 网格自动微分 | Mahmoud 等（2026）· [Locality-Aware Automatic Differentiation on the GPU for Mesh-Based Computations](https://doi.org/10.1145/3811338) | 利用三角网格的局部依赖与导数稀疏性组织 GPU 计算 |

**相关研究者**　[David I. W. Levin](people.md#p-levin-david)

### 残差、轨迹与事件

| 正向步骤 | 反向或灵敏度计算 |
| --- | --- |
| 平衡 $R(x,\theta)=0$ | 若 $R_x$ 可逆，求 $R_x^\mathsf{T}\lambda=\nabla_x L$，总梯度为 $\nabla_\theta L-R_\theta^\mathsf{T}\lambda$ |
| 线性解 $Ax=b$ | 求 $A^\mathsf{T}\lambda=\bar x$，累积 $\bar b=\lambda$、$\bar A=-\lambda x^\mathsf{T}$，稀疏装配只取有关条目 |
| 轨迹 $x_{k+1}=f_k(x_k,\theta)$ | 逆序执行 $\bar x_k=\nabla_{x_k}\ell_k+(\partial_x f_k)^\mathsf{T}\bar x_{k+1}$，累积各步参数项与初值项 |
| 事件面 $g(x(t),t,\theta)=0$ | 横截穿越时由事件方程求时间灵敏度，计入重置映射及碰撞前后流速差 |
| 接触集切换 | 区分固定活跃集、单侧导数与替代平滑模型，记录事件顺序及发生时刻 |
| 自适应操作 | 重网格、邻域重建、步长选择和采样重放均可能改变计算路径 |

### 刚体、摩擦与接触求导

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 软接触 | Geilinger 等（2020）· [ADD](https://doi.org/10.1145/3414685.3417766 "ADD: analytically differentiable dynamics for multi-body systems with frictional contact") | 解析微分带接触的多体动力学 |
| 互补约束 | Werling 等（2021）· [Fast and Feature-Complete Differentiable Physics for Articulated Rigid Bodies with Contact](https://arxiv.org/abs/2103.16021) | 利用活跃集和 LCP 结构求关节刚体梯度 |
| 批量环境 | Freeman 等（2021）· [Brax](https://arxiv.org/abs/2106.13281) | 以 JAX 实现可微并行刚体模拟 |
| 隐式接触 | Howell 等（2022）· [Dojo](https://arxiv.org/abs/2203.00806) | 通过接触动力学的内点系统求导 |
| 干摩擦布料 | Li 等（2022）· [DiffCloth](https://people.csail.mit.edu/liyifei/publication/diffcloth/ "DiffCloth: Differentiable Cloth Simulation with Dry Frictional Contact") | 微分带粘滑接触的布料时间步 |
| 事件梯度 | Zhong 等（2023）· [Improving Gradient Computation for Differentiable Physics Simulation with Contacts](https://proceedings.mlr.press/v211/zhong23a.html) | 分析步内碰撞时刻对位置、速度和控制梯度的影响 |
| 动态接触 | Huang 等（2024）· [Differentiable solver for time-dependent deformation problems with contact](https://huangzizhou.github.io/research/diffipc.html) | 隐式微分含障碍和摩擦的变形体时间步 |
| 旋转 | Romanyà-Serrasolsas 等（2025）· [Painless Differentiable Rotation Dynamics](https://doi.org/10.1145/3730944) | 在可微动力学中处理旋转更新 |
| 异质材料 | Lai 等（2026）· [DiffPhD](https://doi.org/10.1145/3842497 "DiffPhD: A Unified Differentiable Solver for Projective Heterogeneous Materials in Elastodynamics with Contact-Rich GPU-Acceleration") | 可微投影求解器处理接触丰富的弹性动力学 |

**关联**　[增量势接触](contact.md#增量势接触ipc) · [摩擦与接触](integration.md#摩擦与接触) · [鞍点与约束系统](solvers.md#鞍点与约束系统)

### 流体与粒子求导

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 可微环境 | Xian 等（2023）· [FluidLab](https://fluidlab2023.github.io/) | 流体、刚体与软体操作的多任务环境 |
| SPH 与刚体 | Li 等（2023）· [DiffFR](https://doi.org/10.1145/3618318 "DiffFR: Differentiable SPH-Based Fluid-Rigid Coupling for Rigid Body Control") | 对流固相互作用求导并控制刚体运动 |
| 层次模拟 | Kong 等（2025）· [Hierarchical Differentiable Fluid Simulation](https://doi.org/10.1111/cgf.70226) | 在分层流体计算中传播梯度 |
| 可微 SPH | Winchenbach、Thuerey（2026）· [diffSPH](https://doi.org/10.1016/j.jcp.2026.114769 "diffSPH: Differentiable smoothed particle hydrodynamics for hybrid machine learning solutions in fluid mechanics") | 粒子相互作用的可微算子与学习模块 |
| 梯度稳定 | Cao 等（2026）· [End-to-End Differentiable Smoothed Particle Hydrodynamics](https://doi.org/10.1145/3860999 "End-to-End Differentiable Smoothed Particle Hydrodynamics for Fluid--Rigid Optimization with Gradient Stabilization") | 处理流体与刚体长期耦合的梯度 |
| 代理求导 | Quan 等（2026）· [DiffSurFlow](https://doi.org/10.1145/3811337 "DiffSurFlow: Efficient and Robust Differentiable Fluid Optimization via Surrogate Strategy on Flow Map") | 在流映射上构造可微代理以优化流动 |

**关联**　[可微流体与优化](fluids.md#可微流体与优化) · [SPH](sph.md) · [混合求解](learning.md#混合求解)

### 梯度检验

| 检验 | 计算与判据 |
| --- | --- |
| 中心差分 | 固定参数方向 $v$，扫描 $\epsilon$，比较 $\nabla L^\mathsf{T}v$ 和 $[L(\theta+\epsilon v)-L(\theta-\epsilon v)]/(2\epsilon)$ |
| Taylor 余项 | 局部两次连续可微时，扣除一阶项后的误差应随扰动呈二阶衰减 |
| 伴随一致性 | 独立计算 $w^\mathsf{T}(Jv)$ 与 $(J^\mathsf{T}w)^\mathsf{T}v$ |
| 隐式导数 | 同步记录正向和转置系统的残差；分别收紧容差观察梯度变化 |
| 非光滑事件 | 比较左右差分，记录接触对、粘滑、事件顺序和拓扑是否一致 |
| 长序列 | 逐步增加时域，对比完整反传、截断、检查点重算和独立重放 |

## 资料与实验

### 教材与综述

| 方向 | 资料 |
| --- | --- |
| 反演与统计 | Tarantola · [Inverse Problem Theory and Methods for Model Parameter Estimation](https://doi.org/10.1137/1.9780898717921) · Kaipio、Somersalo · [Statistical and Computational Inverse Problems](https://doi.org/10.1007/b138659) |
| 自动微分 | Baydin 等 · [Automatic Differentiation in Machine Learning: A Survey](https://jmlr.org/papers/v18/17-468.html) |
| 可微模拟 | [A Review of Differentiable Simulators](https://doi.org/10.1109/ACCESS.2024.3425448) · [Differentiable Visual Computing for Inverse Problems and Machine Learning](https://doi.org/10.1038/s42256-023-00743-0) |
| 计算设计 | [State of the Art in Methods and Representations for Fabrication-Aware Design](https://www.cs.princeton.edu/~funk/star17.pdf) |
| 优化 | [Numerical Optimization](https://doi.org/10.1007/978-0-387-40065-5) · [Convex Optimization](https://web.stanford.edu/~boyd/cvxbook/) |

### 课程与讲义

| 方向 | 资料 |
| --- | --- |
| 物理优化 | [Physics-Based Simulation](https://phys-sim-book.github.io/) · [降阶控制背景](https://viterbi-web.usc.edu/~jbarbic/femdefo/barbic-courseNotes-modelReduction.pdf) · [接触与摩擦课程](https://siggraphcontact.github.io/) |
| 微分与学习 | [Physics-Based Deep Learning](https://physicsbaseddeeplearning.org/) · [SIGGRAPH 2026 专题研讨会](https://dpgai.github.io/SIGGRAPH2026/) · [JAX 自动微分](https://docs.jax.dev/en/latest/automatic-differentiation.html) |

### 实现与工具

| 方向 | 实现 |
| --- | --- |
| 自动微分与优化 | [JAX](https://github.com/jax-ml/jax) · [Enzyme](https://enzyme.mit.edu/) · [CasADi](https://web.casadi.org/) · [Ceres](https://ceres-solver.org/) · [dolfin-adjoint](https://www.dolfin-adjoint.org/) |
| 可微模拟框架 | [DiffTaichi](https://github.com/taichi-dev/difftaichi) · [Warp](https://nvidia.github.io/warp/) · [ChainQueen](https://github.com/yuanming-hu/ChainQueen) |
| 刚体与接触 | [Nimble](https://github.com/keenon/nimblephysics) · [Dojo](https://github.com/dojo-sim/Dojo.jl) · [Brax](https://github.com/google/brax) |
| 固体与布料 | [DiffPD](https://github.com/mit-gfx/diff_pd_public) · [DiffCloth](https://github.com/mit-gfx/DiffCloth) · [PolyFEM](https://github.com/polyfem/polyfem) · [DiffPhD](https://github.com/Akinesia112/DiffPhD) |
| 流体与粒子 | [ΦFlow](https://github.com/tum-pbs/PhiFlow) · [diffSPH](https://github.com/tum-pbs/diffSPH) · [FluidLab](https://github.com/zhouxian/FluidLab) · [DiffSurFlow](https://github.com/illusionarydream/DiffSurFlow) |

### 数据与基准

| 场景与入口 | 输入 | 独立检验 |
| --- | --- | --- |
| [织物实测](https://wanghmin.github.io/publication/wang-2011-dde/) · [悬垂实验](https://doi.org/10.1145/3550454.3555464) | 拉伸、弯曲和悬垂轮廓 | 未见载荷下的形状和力 |
| [细杆与摩擦](https://doi.org/10.1145/3450626.3459931) · [DiffCloth](https://people.csail.mit.edu/liyifei/publication/diffcloth/) | 静态轮廓、接触轨迹、抓取动作 | 材料参数、落点、穿透与事件梯度 |
| [PINF](https://rachelcmy.github.io/pinf_smoke/data/paper.pdf) · [PAC-NeRF](https://pac-nerf.github.io/) | 稀疏相机与视频序列 | 留出视角、速度场和未来轨迹 |
| [FluidLab](https://fluidlab2023.github.io/) · [DiffTaichi](https://github.com/taichi-dev/difftaichi) | 控制目标、边界和粒子状态 | 任务成功率、目标下降量、正反向耗时与峰值内存 |
| [DiffImpact](https://graphics.stanford.edu/~djames/publication/diffimpact-differentiable-rendering-and-identification-of-impact-sounds/) | 碰撞时刻、录音与物体模型 | 频谱、衰减和未见敲击位置 |

[问题索引](#问题索引) · [方法索引](#方法索引) · [课程与讲座](courses.md) · [教材与综述](literature.md) · [软件与工具](software.md) · [研究者与团队](people.md) · [首页](../README.md)
