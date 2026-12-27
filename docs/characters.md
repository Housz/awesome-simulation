# 角色与生物运动

[English](en/characters.md) · [首页](../README.md) · [研究地图](../README.md#研究地图) · [问题索引](#问题索引) · [综述](#综述) · [课程与实现](#课程与实现) · [运动数据与基准](#运动数据与基准) · [研究者与团队](people.md)

[动力学与策略的分工](#动力学与策略的分工) · [动力学与控制](#动力学与控制) · [动作表示与物理模仿](#动作表示与物理模仿) · [操作与交互](#操作与交互) · [软组织与仿生](#软组织与仿生) · [动物、软体与群体](#动物软体与群体) · [控制与运动评估](#控制与运动评估) · [实现与对照实验](#实现与对照实验)

## 问题索引

| 对象与任务 | 技术路线 |
| --- | --- |
| 骨架、驱动、接触、目标与反馈 | [状态与控制量](#状态与控制量) · [骨架、驱动与反力](#骨架驱动与反力) |
| 步态、平衡、冲击恢复与接触规划 | [反馈与步态](#反馈与步态) · [轨迹优化与逆向控制](#轨迹优化与逆向控制) · [任务空间与在线规划](#任务空间与在线规划) |
| 数据来源、模仿策略、技能库与泛化 | [运动数据与参考生成](#运动数据与参考生成) · [强化学习与示例跟踪](#强化学习与示例跟踪) · [运动先验与技能组合](#运动先验与技能组合) |
| 攀爬、手物交互、双人运动与实机 | [末端接触与操作](#末端接触与操作) · [人际交互与重定向](#人际交互与重定向) |
| 肌腱、肌肉、皮肤、面部与运动辨识 | [肌肉与肌腱](#肌肉与肌腱) · [运动控制与肌骨反演](#运动控制与肌骨反演) · [体积组织与皮肤](#体积组织与皮肤) · [面部、眼球与手](#面部眼球与手) |
| 非人形机构、流体推进与群体行为 | [形态与多足运动](#形态与多足运动) · [游动、飞行与被动运动](#游动飞行与被动运动) · [群体与避碰](#群体与避碰) |
| 跟踪、稳定性、生理量与感知 | [运动与感知研究](#运动与感知研究) · [对照实验](#对照实验) |
| 综述、课程、代码与数据 | [综述](#综述) · [课程与实现](#课程与实现) · [运动数据与基准](#运动数据与基准) |

## 动力学与策略的分工

### 状态与控制量

| 环节 | 常用表示 | 观测或限制 |
| --- | --- | --- |
| 身体 | 浮动基、关节树、刚体惯量、体节长度、碰撞代理 | 根状态、关节限位、质量分布与环境几何 |
| 动力学 | 重力、惯性与速度项、地面反力、关节驱动力 | 无外部支撑时的质心轨迹与角动量 |
| 驱动 | 关节力矩、目标姿态及增益、末端目标、肌肉兴奋 | 力矩与功率上限、控制周期、执行器状态和延迟 |
| 接触 | 足底与手掌接触、摩擦锥、柔顺性或冲量 | 支撑区域、足底滑移、冲击和力矩平衡 |
| 任务 | 路径、速度、落脚点、物体状态与交互目标 | 任务成功率、响应时间与轨迹偏差 |
| 反馈 | 离散状态机、最优反馈、模型预测控制或神经策略 | 可观测状态、预测时域、传感噪声和恢复域 |
| 动作来源 | 手工关键帧、动捕、视频、物理优化或生成先验 | 目标动作与实际模拟轨迹分别记录 |

### 骨架、驱动与反力

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 运动捕获与动力学 | Popović、Witkin（1999）· [Physically Based Motion Transformation](https://homes.cs.washington.edu/~zoran/sigg99/preprint.pdf) | 简化动力学模型，修改动作并回到原骨架 |
| 支撑与平衡 | [足底与刚体接触](contact.md#法向与切向条件) | 区分质心投影、压力中心与零力矩点，逐支撑相位检测足底接触和滑动 |
| 全身动量 | Macchietto 等（2009）· [Momentum control for balance](https://doi.org/10.1145/1531326.1531386) | 控制质心线动量与角动量以恢复平衡 |
| 稳定 PD | Tan 等（2011）· [Stable Proportional-Derivative Controllers](https://faculty.cc.gatech.edu/~turk/my_papers/stable_pd.pdf) | 由下一步近似状态计算反馈力矩 |
| 柔顺接触 | Jain、Liu（2011）· [Controlling physics-based characters using soft contacts](https://doi.org/10.1145/2070781.2024197) | 联合处理局部接触变形与角色控制 |
| 足部结构 | Park 等（2019）· [Multi‐Segment Foot for Human Modelling and Simulation](https://doi.org/10.1111/cgf.13896) | 多段足底表示滚动、脚跟着地与脚趾离地 |
| 扭矩执行器 | Jiang 等（2019）· [Synthesis of biologically realistic human motion using joint torque actuation](https://doi.org/10.1145/3306346.3322966) | 在关节力矩模型中纳入生物力学驱动限制 |
| 线性复杂度 | Yin、Yin（2020）· [Linear Time Stable PD Controllers for Physics‐based Character Animation](https://doi.org/10.1111/cgf.14113) | 用关节递推计算稳定 PD 反馈 |

**相关研究者**　[Stelian Coros](people.md#p-coros-stelian) · [Jessica Hodgins](people.md#p-hodgins-jessica) · [C. Karen Liu](people.md#p-liu-karen) · [刘利斌 Libin Liu](people.md#p-liu-libin) · [Nadia Magnenat-Thalmann](people.md#p-magnenat-thalmann-nadia) · [Xue Bin (Jason) Peng](people.md#p-peng-xuebin) · [Bernhard Thomaszewski](people.md#p-thomaszewski-bernhard) · [Michiel van de Panne](people.md#p-van-de-panne-michiel) · [Emanuel Todorov](people.md#p-todorov-emanuel)

**团队**　[The Movement Lab · Stanford](people.md#g-movement)

**关联**　[正逆动力学](rigid.md#正逆动力学) · [关节动力学与接触求解](rigid.md#关节动力学与接触求解) · [响应模型](contact.md#响应模型)

## 动力学与控制

### 反馈与步态

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 足端落点 | Raibert、Hodgins（1991）· [Animation of Dynamic Legged Locomotion](https://publications.ri.cmu.edu/animation-of-dynamic-legged-locomotion) | 按支撑与腾空阶段调节触地位置、推进和姿态 |
| 感觉与驱动 | van de Panne、Fiume（1993）· [Sensor-Actuator Networks](https://www.cs.ubc.ca/~van/papers/1993-siggraph-sans.pdf) | 搜索传感输入到致动输出的反馈网络 |
| 运动技能 | Hodgins 等（1995）· [Animating Human Athletics](https://publications.ri.cmu.edu/animating-human-athletics) | 分阶段协调跑步、骑行和跳马等技能 |
| 极限环 | Laszlo 等（1996）· [Limit Cycle Control and Its Application to the Animation of Balancing and Walking](https://www.cs.ubc.ca/~van/papers/1996-siggraph-limitcycle.pdf) | 围绕参考周期修正偏离的身体状态 |
| 双足状态机 | Yin 等（2007）· [SIMBICON: simple biped locomotion control](https://www.cs.ubc.ca/~van/papers/simbicon.htm) | 按步态相位切换姿态目标，依据质心位置与速度调整摆动腿 |
| 动捕跟踪 | Sok 等（2007）· [Simulating biped behaviors from human motion data](https://doi.org/10.1145/1276377.1276511) | 从参考动作生成可执行的双足控制 |
| 约束步行 | Coros 等（2008）· [Synthesis of constrained walking skills](https://doi.org/10.1145/1409060.1409066) | 在指定落脚和步态条件下组合行走技能 |
| 泛化步行 | Coros 等（2010）· [Generalized biped walking control](https://doi.org/10.1145/1778765.1781156) | 同一控制结构应对速度、方向和步幅变化 |
| 运动恢复 | Ha 等（2012）· [Falling and landing motion control for character animation](https://doi.org/10.1145/2366145.2366174) | 通过调整身体姿态与接触顺序控制跌倒和落地 |
| 抗推能力 | Lee 等（2015）· [Push-recovery stability of biped locomotion](https://doi.org/10.1145/2816795.2818124) | 衡量受扰后的恢复范围和跨步响应 |
| 起身 | Frezzato 等（2022）· [Synthesizing Get‐Up Motions for Physics‐based Characters](https://doi.org/10.1111/cgf.14636) | 从不同倒地姿态生成重新站立的动作 |

**相关研究者**　[Russ Tedrake](people.md#p-tedrake-russ) · [KangKang Yin](people.md#p-yin-kangkang)

### 轨迹优化与逆向控制

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 时空约束 | Witkin、Kass（1988）· [Spacetime Constraints](https://publications.ri.cmu.edu/spacetime-constraints) | 联合优化整段轨迹、动力学约束与任务代价 |
| 身体整体量 | Fang、Pollard（2003）· [Efficient synthesis of physically valid human motion](https://doi.org/10.1145/882262.882286) | 利用质心与动量约束生成符合动力学的动作 |
| 逆优化 | Liu 等（2005）· [Learning physics-based motion style with nonlinear inverse optimization](https://doi.org/10.1145/1073204.1073314) | 由示例动作反求风格相关的目标函数 |
| 步态参数 | Wang 等（2009）· [Optimizing walking controllers](https://doi.org/10.1145/1618452.1618514) | 搜索反馈控制器的步行参数 |
| 接触感知 | Muico 等（2009）· [Contact-aware nonlinear control of dynamic characters](https://doi.org/10.1145/1531326.1531387) | 将接触约束纳入非线性角色跟踪控制 |
| 鲁棒优化 | Wang 等（2010）· [Optimizing walking controllers for uncertain inputs and environments](https://doi.org/10.1145/1778765.1778810) | 在输入与环境存在不确定性时优化控制器 |
| 无固定接触序列 | Mordatch 等（2012）· [Discovery of complex behaviors through contact-invariant optimization](https://doi.org/10.1145/2185520.2185539) | 联合调整候选接触、作用力和身体轨迹 |
| 下肢驱动 | Mordatch 等（2013）· [Animating human lower limbs using contact-invariant optimization](https://doi.org/10.1145/2508363.2508365) | 将接触不变优化应用于下肢运动 |
| 多接触图 | Kang、Lee（2017）· [Multi-contact locomotion using a contact graph with feasibility predictors](https://doi.org/10.1145/3072959.3126849) | 通过可行性预测筛选接触状态图 |
| 跳跃策略 | Yin 等（2021）· [Discovering diverse athletic jumping strategies](https://doi.org/10.1145/3450626.3459817) | 在动力学约束下搜索不同起跳和落地方式 |
| 可微重定向 | Grandia 等（2023）· [DOC: Differentiable Optimal Control for Retargeting Motions onto Legged Robots](https://doi.org/10.1145/3592454) | 将机构约束和可微最优控制用于动作迁移 |

### 任务空间与在线规划

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 任务策略 | Coros 等（2009）· [Robust task-based control policies for physics-based characters](https://publications.ri.cmu.edu/robust-task-based-control-policies-for-physics-based-characters) | 按外部任务和角色状态选择控制动作 |
| 低维规划 | Mordatch 等（2010）· [Robust physics-based locomotion using low-dimensional planning](https://doi.org/10.1145/1778765.1778808) | 在简化模型中规划运动，再由全身跟踪器实现 |
| 特征控制 | de Lasa 等（2010）· [Feature-based locomotion controllers](https://doi.org/10.1145/1778765.1781157) | 以足端、质心和姿态特征构造任务控制 |
| 采样控制 | Liu 等（2010）· [Sampling-based contact-rich motion control](https://doi.org/10.1145/1778765.1778865) | 在多接触动力学中采样并筛选短时轨迹 |
| 地形适应 | Wu、Popović（2010）· [Terrain-adaptive bipedal locomotion control](https://doi.org/10.1145/1778765.1778809) | 根据地面高度与支撑条件调整双足运动 |
| 跑酷规划 | Liu 等（2012）· [Terrain runner: control, parameterization, composition, and planning for highly dynamic motions](https://doi.org/10.1145/2366145.2366173) | 参数化动态技能，按地形约束拼接与搜索 |
| 序贯蒙特卡洛 | Hämäläinen 等（2014）· [Online motion synthesis using sequential Monte Carlo](https://doi.org/10.1145/2601097.2601218) | 并行滚动采样并重采样可行路径 |
| 粒子置信传播 | Hämäläinen 等（2015）· [Online control of simulated humanoids using particle belief propagation](https://doi.org/10.1145/2767002) | 在短时规划窗口内更新动作分布 |
| 倒立摆 | Kwon、Hodgins（2017）· [Momentum-Mapped Inverted Pendulum Models for Controlling Dynamic Human Motions](https://doi.org/10.1145/2983616) | 以动量映射连接简化摆模型与全身运动 |
| 视觉预测控制 | Eom 等（2019）· [Model Predictive Control with a Visuomotor System for Physics-based Character Animation](https://doi.org/10.1145/3360905) | 用视觉输入与动力学预测协调角色运动 |
| 分部 MPC | Khoshsiyar 等（2024）· [PartwiseMPC: Interactive Control of Contact‐Guided Motions](https://doi.org/10.1111/cgf.15174) | 按身体区域和接触目标组织滚动优化 |

**相关研究者**　[Jessica Hodgins](people.md#p-hodgins-jessica)

**团队**　[Carnegie Mellon Graphics](people.md#g-cmu)

**关联**　[控制、设计与反问题](inverse.md#控制设计与反问题) · [约束与优化](integration.md#约束投影与优化框架)

## 动作表示与物理模仿

### 运动数据与参考生成

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 动作图 | Kovar 等（2002）· [Motion graphs](https://doi.org/10.1145/566654.566605) | 在相似帧之间建立转移，按图路径拼接捕获片段 |
| 动作检索 | Lee 等（2002）· [Interactive control of avatars animated with human motion data](https://doi.org/10.1145/566654.566607) | 由控制目标选择捕获动作并生成转移 |
| 动作场 | Lee 等（2010）· [Motion fields for interactive character locomotion](https://doi.org/10.1145/1882261.1866160) | 在姿态邻域内连续混合动作和控制 |
| 相位网络 | Holden 等（2017）· [Phase-functioned neural networks for character control](https://doi.org/10.1145/3072959.3073663) | 由步态相位改变网络参数，结合路径和地形预测姿态 |
| 多模式网络 | Zhang 等（2018）· [Mode-adaptive neural networks for quadruped motion control](https://doi.org/10.1145/3197517.3201366) | 按目标与运动状态混合四足运动模式 |
| 场景状态机 | Starke 等（2019）· [Neural state machine for character-scene interactions](https://doi.org/10.1145/3355089.3356505) | 根据几何环境和交互目标选择与物体接触的动作 |
| 运动匹配 | Holden 等（2020）· [Learned motion matching](https://doi.org/10.1145/3386569.3392440) | 以学习到的特征与解码器近似检索和下一帧更新 |
| 动态捕获 | Shimada 等（2020）· [PhysCap: physically plausible monocular 3D motion capture in real time](https://doi.org/10.1145/3414685.3417877) | 用动力学与地面约束修正单目三维姿态 |
| 环境匹配 | Ponton 等（2025）· [Environment-aware Motion Matching](https://doi.org/10.1145/3763334) | 把周围几何纳入参考姿态检索 |

### 强化学习与示例跟踪

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 地形策略 | Peng 等（2015）· [Dynamic terrain traversal skills using reinforcement learning](https://doi.org/10.1145/2766910) | 学习控制参数以跨越不平地面 |
| 深度策略 | Peng 等（2016）· [Terrain-adaptive locomotion skills using deep reinforcement learning](https://doi.org/10.1145/2897824.2925881) | 根据局部地形图和身体状态选择动作 |
| 技能分层 | Peng 等（2017）· [DeepLoco: dynamic locomotion skills using hierarchical deep reinforcement learning](https://doi.org/10.1145/3072959.3073602) | 高层规划落脚，低层反馈执行 |
| 控制片段 | Liu、Hodgins（2017）· [Learning to schedule control fragments for physics-based characters using deep Q-learning](https://doi.org/10.1145/3072959.3126784) | 按动力学状态选择下一个局部控制片段 |
| 吸引域 | Borno 等（2017）· [Domain of Attraction Expansion for Physics-Based Character Control](https://doi.org/10.1145/3072959.3009907) | 扩大控制策略能够跟踪和恢复的初始状态范围 |
| DeepMimic | Peng 等（2018）· [DeepMimic: example-guided deep reinforcement learning of physics-based character skills](https://www.cs.ubc.ca/~van/papers/2018-TOG-deepMimic/index.html) | 参考状态初始化、模仿奖励、任务奖励和提前终止 |
| 视频技能 | Peng 等（2018）· [SFV: reinforcement learning of physical skills from videos](https://doi.org/10.1145/3272127.3275014) | 由视频姿态恢复参考动作，再学习物理跟踪 |
| 交互控制 | Bergamin 等（2019）· [DReCon: data-driven responsive control of physics-based characters](https://doi.org/10.1145/3355089.3356536) | 运动匹配参考和模拟角色的响应式跟踪 |
| 课程学习 | Xie 等（2020）· [ALLSTEPS: Curriculum‐driven Learning of Stepping Stone Skills](https://doi.org/10.1111/cgf.14115) | 逐步提高离散踏脚石任务的难度 |
| 多技能扩展 | Lee 等（2021）· [Learning a family of motor skills from a single motion clip](https://doi.org/10.1145/3450626.3459774) | 从单个参考片段学习一族相关技能 |
| 持续跟踪 | Luo 等（2023）· [Perpetual Humanoid Control for Real-Time Simulated Avatars](https://arxiv.org/abs/2305.06456) | 分阶段扩充可跟踪动作并处理跌倒恢复 |
| 策略适应 | Xu 等（2023）· [AdaptNet: Policy Adaptation for Physics-Based Character Control](https://doi.org/10.1145/3618375) | 保留基础策略并适应新任务与环境 |
| 参考修正 | Jeong、Kim（2026）· [Adaptive Reference Refinement for Physics‐based Motion Retargeting](https://doi.org/10.1111/cgf.70610) | 按物理跟踪表现调整参考动作 |
| 混合模仿 | Wang 等（2026）· [HIL: Hybrid Imitation Learning for Dynamic Athletic Control](https://doi.org/10.1145/3829364) | 面向动态竞技动作组合不同模仿信号 |

**相关研究者**　[Sehoon Ha](people.md#p-ha-sehoon) · [Jehee Lee](people.md#p-lee-jehee) · [Sergey Levine](people.md#p-levine-sergey)

**团队**　[Seoul National University · Movement Research Lab](people.md#g-snu-mrl)

### 运动先验与技能组合

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 对抗动作先验 | Peng 等（2021）· [AMP: adversarial motion priors for stylized physics-based character control](https://xbpeng.github.io/projects/AMP/) | 判别示例与模拟状态转移，独立指定任务奖励 |
| 技能嵌入 | Peng 等（2022）· [ASE: large-scale reusable adversarial skill embeddings for physically simulated characters](https://doi.org/10.1145/3528223.3530110) | 对抗模仿与潜变量识别联合训练可复用技能 |
| 条件变分模型 | Won 等（2022）· [Physics-based character controllers using conditional VAEs](https://doi.org/10.1145/3528223.3530067) | 条件潜变量覆盖多种可执行控制 |
| 模型式学习 | Yao 等（2022）· [ControlVAE: Model-Based Learning of Generative Controllers for Physics-Based Characters](https://doi.org/10.1145/3550454.3555434) | 学习动力学预测模型和潜空间控制器 |
| 语义控制 | Tessler 等（2023）· [CALM: Conditional Adversarial Latent Models for Directable Virtual Characters](https://xbpeng.github.io/projects/CALM/) | 将条件动作编码与对抗训练结合 |
| 离散先验 | Zhu 等（2023）· [Neural Categorical Priors for Physics-Based Character Control](https://doi.org/10.1145/3618397) | 以类别潜变量组织可组合的物理动作 |
| 离散控制 | Yao 等（2024）· [MoConVQ: Unified Physics-Based Motion Control via Scalable Discrete Representations](https://doi.org/10.1145/3658137) | 通过向量量化构建多技能控制表示 |
| 部分约束 | Tessler 等（2024）· [MaskedMimic: Unified Physics-Based Character Control Through Masked Motion Inpainting](https://doi.org/10.1145/3687951) | 在关节目标、时间和观测缺失的条件下补全运动 |
| 混合表示 | Bae 等（2025）· [Versatile Physics‐based Character Control with Hybrid Latent Representation](https://onlinelibrary.wiley.com/doi/10.1111/cgf.70018) | 融合不同潜表示以切换与组合技能 |
| 引导扩散 | Huang 等（2025）· [Diffuse-CLoC: Guided Diffusion for Physics-based Character Look-ahead Control](https://doi.org/10.1145/3731206) | 按任务条件引导物理角色的控制生成 |
| 策略扩散 | Rocca 等（2025）· [Policy-Space Diffusion for Physics-Based Character Animation](https://doi.org/10.1145/3732285) | 在策略空间表示动作生成分布 |
| 分数匹配 | Mu 等（2026）· [SMP: Reusable Score-Matching Motion Priors for Physics-Based Character Control](https://doi.org/10.1145/3811282) | 学习可跨任务复用的动作先验 |

**关联**　[状态表示与演化](learning.md#状态表示与演化) · [观测重建与控制](learning.md#观测重建与控制) · [可微模拟](inverse.md#可微模拟)

## 操作与交互

### 末端接触与操作

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 手部接触 | Ye、Liu（2012）· [Synthesis of detailed hand manipulations using contact sampling](https://doi.org/10.1145/2185520.2185537) | 从候选手指接触中采样精细操纵动作 |
| 穿衣 | Clegg 等（2018）· [Learning to dress: synthesizing human dressing motion via deep reinforcement learning](https://doi.org/10.1145/3272127.3275048) | 在刚体角色与柔性服装交互中学习穿衣技能 |
| 手部肌肉 | Lee 等（2018）· [Dexterous manipulation and control with volumetric muscles](https://doi.org/10.1145/3197517.3201330) | 用体肌肉和手部关节执行精细操纵 |
| 运球 | Liu、Hodgins（2018）· [Learning basketball dribbling skills using trajectory optimization and deep reinforcement learning](https://doi.org/10.1145/3197517.3201315) | 结合轨迹优化和强化学习协调手与球的碰撞 |
| 接触编辑 | Lakshmipathy 等（2023）· [Contact Edit: Artist Tools for Intuitive Modeling of Hand-Object Interactions](https://doi.org/10.1145/3592117) | 用可编辑约束规定手与物体间的接触关系 |
| 人–物模仿 | Wang 等（2023）· [PhysHOI: Physics-Based Imitation of Dynamic Human-Object Interaction](https://arxiv.org/abs/2312.04393) | 联合跟踪人体、物体运动及接触关系 |
| 攀爬 | Kang 等（2025）· [Learning Climbing Controllers for Physics‐Based Characters](https://doi.org/10.1111/cgf.15284) | 根据抓点位置和支撑状态控制肢体转移 |
| 肌肉手 | Xu 等（2026）· [MUSIC: Learning Muscle-Driven Dexterous Hand Control](https://doi.org/10.1145/3811402) | 在肌肉驱动模型上学习手部灵巧控制 |

### 人际交互与重定向

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 竞争控制 | Won 等（2021）· [Control strategies for physically simulated characters performing two-player competitive sports](https://doi.org/10.1145/3450626.3459761) | 模拟双人竞技时的策略、接触和对手响应 |
| 交互跟踪 | Zhang 等（2026）· [Physics‐Based Motion Tracking of Contact‐Rich Interacting Characters](https://doi.org/10.1111/cgf.70336) | 共同跟踪多个频繁接触角色的动作 |
| 体型变化 | Won、Lee（2019）· [Learning body shape variation in physics-based characters](https://doi.org/10.1145/3355089.3356499) | 在不同肢段尺度和惯量下学习角色运动 |
| 跨形体迁移 | Müller 等（2026）· [ReActor: Reinforcement Learning for Physics-Aware Motion Retargeting](https://doi.org/10.1145/3811378) | 利用物理反馈学习面向不同角色的动作重定向 |
| 动物到机器人 | Peng 等（2020）· [Learning Agile Robotic Locomotion Skills by Imitating Animals](https://www.roboticsproceedings.org/rss16/p064.html) | 将动物参考动作迁移到四足机构并训练实机控制 |
| 人形机器人 | Truong 等（2025）· [BeyondMimic: From Motion Tracking to Versatile Humanoid Control via Guided Diffusion](https://arxiv.org/abs/2508.08241) | 结合参考跟踪与条件扩散生成控制 |

**关联**　[多接触与初始相交](contact.md#多接触与初始相交) · [角色穿衣与标定](cloth.md#服装标定与学习) · [闭环、关节与驱动](rigid.md#闭环关节与驱动)

## 软组织与仿生

### 肌肉与肌腱

| 尺度 | 结构与状态 | 输出与对照 |
| --- | --- | --- |
| 关节 | 肌腱路径、包绕几何与力臂 | 由肌肉张力映射到关节力矩，检查路径长度对关节角的导数 |
| 肌肉肌腱单元 | 兴奋到激活的动态、力长和力速曲线、被动弹性与串联肌腱 | 等长、等速收缩，肌纤维长度、张力和延迟 |
| 体肌肉 | 纤维方向、各向异性主动应力、被动基质和体积约束 | 表面位移、附着反力、局部应变与体积变化 |
| 全身系统 | 浮动骨架、冗余驱动、环境反力 | 轨迹与反力约束下的激活分布、共同收缩和代谢代理量 |

**相关研究者**　[Scott L. Delp](people.md#p-delp-scott) · [Joseph Teran](people.md#p-teran-joseph)

**团队**　[Stanford Neuromuscular Biomechanics Lab](people.md#g-nmbl)

### 运动控制与肌骨反演

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 颈部 | Lee、Terzopoulos（2006）· [Heads up!: biomechanical modeling and neuromuscular control of the neck](https://doi.org/10.1145/1141911.1142013) | 颈椎肌肉与神经反馈驱动头部运动 |
| 手部肌腱 | Sueda 等（2008）· [Musculotendon simulation for hand animation](https://doi.org/10.1145/1360612.1360682) | 腱路径、张力和关节运动耦合 |
| 生物代价 | Wang 等（2012）· [Optimizing locomotion controllers using biologically-based actuators and objectives](https://doi.org/10.1145/2185520.2185521) | 以生物力学目标优化步态控制器 |
| 双足肌肉 | Geijtenbeek 等（2013）· [Flexible muscle-based locomotion for bipedal creatures](https://doi.org/10.1145/2508363.2508399) | 联合搜索肌肉配置与反馈控制 |
| 多肌肉全身 | Lee 等（2014）· [Locomotion control for many-muscle humanoids](https://doi.org/10.1145/2661229.2661233) | 协调大量肌肉致动器以实现行走 |
| 神经运动控制 | Nakada 等（2018）· [Deep learning of biomimetic sensorimotor control for biomechanical human animation](https://doi.org/10.1145/3197517.3201305) | 学习感知输入到肌肉驱动的映射 |
| 分层肌肉策略 | Lee 等（2019）· [Scalable muscle-actuated human simulation and control](https://mrl.snu.ac.kr/research/ProjectScalable/Page.htm) | 高层目标与低层肌肉激活分解 |
| 肌骨最优控制 | Dembia 等（2020）· [OpenSim Moco: Musculoskeletal Optimal Control](https://doi.org/10.1371/journal.pcbi.1008493) | 直接配点求解肌骨跟踪和预测问题 |
| 肌肉迁移 | Ryu 等（2021）· [Functionality‐Driven Musculature Retargeting](https://doi.org/10.1111/cgf.14191) | 跨体型调整肌肉路径并保留功能 |
| 肌腱惯性 | Wang 等（2022）· [Differentiable Simulation of Inertial Musculotendons](https://people.engr.tamu.edu/sueda/projects/muscle-jacobians/index.html) | 对含质量与包绕几何的肌腱路径和力传递求导 |
| 运动辨识 | Werling 等（2023）· [AddBiomechanics: Automating Model Scaling, Inverse Kinematics, and Inverse Dynamics from Human Motion Data Through Sequential Optimization](https://doi.org/10.1371/journal.pone.0295152) | 依次估计骨架尺度、关节运动和逆动力学量 |
| 肌肉潜变量 | Feng 等（2023）· [MuscleVAE: Model-Based Controllers of Muscle-Actuated Characters](https://arxiv.org/abs/2312.07340) | 用肌肉骨架动力学代理模型训练潜空间控制器 |

**关联**　[参数辨识](inverse.md#材料与系统辨识) · [非线性优化](solvers.md#非线性与分块迭代) · [肌骨数据](software.md#运动声音与地貌)

### 体积组织与皮肤

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 骨骼蒙皮 | Kavan 等（2008）· [Geometric skinning with approximate dual quaternion blending](https://doi.org/10.1145/1409625.1409627) | 双四元数混合关节刚性变换 |
| 组织辨识 | Bickel 等（2009）· [Capture and modeling of non-linear heterogeneous soft tissue](https://doi.org/10.1145/1531326.1531395) | 用加载观测标定非均匀非线性软组织 |
| 接触蒙皮 | McAdams 等（2011）· [Efficient elasticity for character skinning with contact and collisions](https://doi.org/10.1145/2010324.1964932) | 弹性网格同时处理骨骼运动和皮肤碰撞 |
| 薄层皮肤 | Li 等（2013）· [Thin skin elastodynamics](https://www.cs.ubc.ca/paper/thin-skin-elastodynamics) | 在骨架或内层表面上模拟皮肤的次级运动 |
| 隐式蒙皮 | Vaillant 等（2013）· [Implicit skinning: real-time skin deformation with contact modeling](https://doi.org/10.1145/2461912.2461960) | 用隐式表面处理关节附近的接触和膨胀 |
| 主动体组织 | Fan 等（2014）· [Active volumetric musculoskeletal systems](https://doi.org/10.1145/2601097.2601215) | 体肌肉、骨骼附着与主动收缩 |
| 动态形体 | Pons-Moll 等（2015）· [Dyna: a model of dynamic human shape in motion](https://doi.org/10.1145/2766993) | 由动态扫描拟合软组织随运动产生的偏移 |
| 参数人体 | Loper 等（2015）· [SMPL: a skinned multi-person linear model](https://doi.org/10.1145/2816795.2818013) | 体型与姿态相关的蒙皮修正 |
| 被动组织 | Smith 等（2018）· [Stable Neo-Hookean Flesh Simulation](https://www.tkim.graphics/NEO/StableNeoHookean2018.pdf) | 大形变和近不可压的组织本构及其导数 |
| 筋膜 | Romeo 等（2019）· [Muscle and Fascia Simulation with Extended Position Based Dynamics](https://doi.org/10.1111/cgf.13734) | 用 XPBD 约束肌肉及包覆结构 |
| 形变空间 | Modi 等（2020）· [EMU: Efficient Muscle Simulation in Deformation Space](https://doi.org/10.1111/cgf.14185) | 在变形变量空间更新体肌肉 |
| 学习软组织 | Santesteban 等（2020）· [SoftSMPL: Data‐driven Modeling of Nonlinear Soft‐tissue Dynamics for Parametric Humans](https://doi.org/10.1111/cgf.13912) | 从运动和体型预测非线性软组织动态 |
| 解剖建模 | Abdrashitov 等（2021）· [Interactive modelling of volumetric musculoskeletal anatomy](https://doi.org/10.1145/3450626.3459769) | 交互构造体积肌肉和骨骼附件 |
| 骨骼拟合 | Keller 等（2023）· [From Skin to Skeleton: Towards Biomechanically Accurate 3D Digital Humans](https://doi.org/10.1145/3618381) | 建立表面体型和生物力学骨架的对应 |
| 神经肌骨形变 | Han 等（2024）· [A Neural Network Model for Efficient Musculoskeletal-Driven Skin Deformation](https://doi.org/10.1145/3658135) | 用肌骨状态快速预测皮肤位移 |
| 形变梯度预测 | Nolte 等（2026）· [Skeletal‐Driven Animation of Anatomical Humans via Neural Deformation Gradients](https://doi.org/10.1111/cgf.70388) | 依据骨架运动生成解剖结构的局部形变梯度 |

**相关研究者**　[Ladislav Kavan](people.md#p-kavan-ladislav)

### 面部、眼球与手

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 表情肌 | Waters（1987）· [A Muscle Model for Animating Three-Dimensional Facial Expression](https://doi.org/10.1145/37401.37405) | 用肌肉作用范围和方向驱动局部表面 |
| 面部反演 | Sifakis 等（2005）· [Automatic determination of facial muscle activations from sparse motion capture marker data](https://doi.org/10.1145/1073204.1073208) | 从稀疏运动数据估计表情肌激活 |
| 物理面部模型 | Ichim 等（2017）· [Phace: physics-based face modeling and animation](https://doi.org/10.1145/3072959.3073664) | 将物理组织动力学与表情捕获结合 |
| 眼动控制 | Nakada 等（2019）· [Biomimetic eye modeling & deep neuromuscular oculomotor control](https://doi.org/10.1145/3355089.3356558) | 眼球、眼外肌与眼动反馈控制 |
| 手部组织 | Li 等（2022）· [NIMBLE: a non-rigid hand model with bones and muscles](https://doi.org/10.1145/3528223.3530079) | 参数化骨骼、肌肉与外表面的联合形状 |
| 接触皱纹 | Maestre 等（2026）· [Physics‐Based Simulation of Contact‐Induced Facial Wrinkling](https://thomaszewski.com/projects/face-wrinkling/index.html) | 局部皮肤受压与自接触驱动面部褶皱 |

**相关研究者**　[Dinesh K. Pai](people.md#p-pai-dinesh) · [Breannan Smith](people.md#p-smith-breannan) · [Shinjiro Sueda](people.md#p-sueda-shinjiro) · [Bernhard Thomaszewski](people.md#p-thomaszewski-bernhard)

**关联**　[有限元法](solids.md#有限元法fem) · [柔顺性与接触斑](contact.md#柔顺性与接触斑) · [控制与反演](inverse.md#控制设计与反问题)

## 动物、软体与群体

### 形态与多足运动

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 形态进化 | Sims（1994）· [Evolving Virtual Creatures](https://www.karlsims.com/evolved-virtual-creatures.html) | 联合演化身体连接、传感和驱动网络 |
| 步态与结构 | Wampler、Popović（2009）· [Optimal gait and form for animal locomotion](https://doi.org/10.1145/1531326.1531366) | 联合优化动物体节形状与运动 |
| 四足技能 | Coros 等（2011）· [Locomotion skills for simulated quadrupeds](https://doi.org/10.1145/2010324.1964954) | 组合步态、跳跃与环境适应控制器 |
| 柔性推进 | Tan 等（2012）· [Soft body locomotion](https://doi.org/10.1145/2185520.2185522) | 体形变、内驱动和地面相互作用 |
| 跨物种风格 | Wampler 等（2014）· [Generalizing locomotion style to new animals with inverse optimal regression](https://doi.org/10.1145/2601097.2601192) | 在不同肢体比例与拓扑间迁移动作特征 |
| 多足协同 | Guo 等（2014）· [Locomotion Skills for Insects with Sample‐based Controller](https://doi.org/10.1111/cgf.12471) | 用采样控制组织昆虫步足运动 |
| 四足强化学习 | Luo 等（2020）· [CARL: controllable agent with reinforcement learning for quadruped locomotion](https://doi.org/10.1145/3386569.3392433) | 由目标运动调节四足角色步态 |

### 游动、飞行与被动运动

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 人工鱼 | Tu、Terzopoulos（1994）· [Artificial fishes: physics, locomotion, perception, behavior](https://doi.org/10.1145/192161.192170) | 身体动力学、泳动驱动、感知与行为选择 |
| 关节游动 | Tan 等（2011）· [Articulated swimming creatures](https://doi.org/10.1145/2010324.1964953) | 联合优化多体形态、动作和流体推进 |
| 拍翼 | Ju 等（2013）· [Data-driven control of flapping flight](https://doi.org/10.1145/2516971.2516976) | 由参考数据控制扑翼飞行 |
| 人体游泳 | Si 等（2014）· [Realistic Biomechanical Simulation and Control of Human Swimming](https://doi.org/10.1145/2626346) | 结合人体生物力学、控制和水动力 |
| 示例飞行 | Won 等（2017）· [How to train your dragon: example-guided control of flapping flight](https://doi.org/10.1145/3130800.3130833) | 由目标动作引导拍翼与姿态变化 |
| 特技飞行 | Won 等（2018）· [Aerobatics control of flying creatures via self-regulated learning](https://doi.org/10.1145/3272127.3275023) | 学习在飞行中跟踪高动态姿态 |
| 翼果 | Le 等（2024）· [Computational Biomimetics of Winged Seeds](https://people.iiis.tsinghua.edu.cn/~taodu/seed/index.html) | 研究翅面几何、空气动力和被动旋转下降 |

### 群体与避碰

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 局部行为 | Reynolds（1987）· [Flocks, Herds and Schools: A Distributed Behavioral Model](https://red3d.com/cwr/papers/1987/boids.html) | 邻域分离、速度对齐与聚集 |
| 连续体 | Treuille 等（2006）· [Continuum crowds](https://doi.org/10.1145/1141911.1142008) | 由密度和旅行代价场引导行人流动 |
| 高密度群体 | Narain 等（2009）· [Aggregate dynamics for dense crowd simulation](https://doi.org/10.1145/1618452.1618468) | 将个体运动与群体密度约束结合 |
| 视觉导航 | Ondřej 等（2010）· [A synthetic-vision based steering approach for crowd simulation](https://doi.org/10.1145/1778765.1778860) | 依据模拟视觉场中的碰撞线索避让 |
| 互惠避碰 | van den Berg 等（2011）· [Reciprocal n-Body Collision Avoidance](https://gamma-web.iacs.umd.edu/ORCA/) | 在相对速度空间分配双方避让责任 |
| 参数估计 | Wolinski 等（2014）· [Parameter estimation and comparative evaluation of crowd simulations](https://doi.org/10.1111/cgf.12328) | 用观测轨迹标定并比较群体模拟模型 |
| 隐式更新 | Karamouzas 等（2017）· [Implicit crowds: optimization integrator for robust crowd simulation](https://doi.org/10.1145/3072959.3073705) | 通过优化积分处理拥挤中的避碰约束 |
| 鱼群模仿 | Wu 等（2024）· [CBIL: Collective Behavior Imitation Learning for Fish from Real Videos](https://doi.org/10.1145/3687904) | 从真实视频学习群体行为 |

**关联**　[流固耦合](fluids.md#流固耦合) · [多物理场耦合](coupling.md#多物理场耦合与相变) · [生长与风致运动](terrain.md#生长与风致运动)

## 控制与运动评估

### 运动与感知研究

| 问题与方法 | 代表工作 | 关键技术 |
| --- | --- | --- |
| 几何表示 | Hodgins 等（1998）· [Perception of human motion with different geometric models](https://doi.org/10.1109/2945.765325) | 考察不同模型几何对动作感知的影响 |
| 动作扰动 | Reitsma、Pollard（2003）· [Perceptual metrics for character animation: sensitivity to errors in ballistic motion](https://doi.org/10.1145/882262.882304) | 测量观众对运动误差的敏感度 |
| 自然度 | Ren 等（2005）· [A data-driven approach to quantifying natural human motion](https://doi.org/10.1145/1073204.1073316) | 从运动数据估计自然程度 |
| 物理合理性 | Geijtenbeek 等（2010）· [Evaluating the Physical Realism of Character Animations Using Musculoskeletal Models](https://doi.org/10.1007/978-3-642-16958-8_2) | 量化角色动作与动力学条件的一致性 |
| 人体肌骨 | Delp 等（2007）· [OpenSim: Open-Source Software to Create and Analyze Dynamic Simulations of Movement](https://pubmed.ncbi.nlm.nih.gov/18018689/) | 由相同运动和载荷数据复现实验模型与分析 |

### 对照实验

| 任务 | 变化量 | 报告指标 |
| --- | --- | --- |
| 动作跟踪 | 相同参考序列，区分根对齐与全局坐标 | 关节位置与转角、质心、根漂移、失跟时间 |
| 足部接触 | 统一鞋底厚度、测量坐标系与地面摩擦 | 支撑期滑移距离、压力中心轨迹、地面反力峰值与冲量 |
| 步态与平衡 | 推力方向、冲量、施加相位、摩擦和坡度 | 恢复成功率、跨步数、摔倒时间和足底滑移 |
| 技能组合 | 未见动作、环境、角色形体和指令切换 | 任务完成率、转移延迟、动作覆盖与多样性 |
| 操作 | 物体质量、初始位姿、接触点和抓取顺序 | 物体轨迹、掉落、穿透、持续接触比例 |
| 肌骨控制 | 肌肉参数、增益、控制周期和最大驱动力 | 地面反力、关节力矩、激活、机械功和共同收缩 |
| 皮肤与面部 | 相同骨架动作和组织厚度 | 标志点与表面误差、局部应变、体积与振动频率 |
| 仿生游动与飞行 | 速度、流体参数、形态和驱动频率 | 推进速度、单位距离能耗、转向半径、稳定域 |
| 学习与实时性 | 随机种子、数据划分、仿真子步、观测延迟和训练样本量 | 均值与离散度、单次控制延迟、模拟吞吐量与失效类别 |

## 实现与对照实验

### 综述

- Lee 等（2011）· [Modeling and Simulation of Skeletal Muscle for Computer Graphics: A Survey](https://www.cs.toronto.edu/pub/reports/na/MuscleSimulationSurvey.pdf)
- Geijtenbeek、Pronost（2012）· [Interactive Character Animation Using Simulated Physics: A State‐of‐the‐Art Review](https://onlinelibrary.wiley.com/doi/abs/10.1111/j.1467-8659.2012.03189.x)
- Cruz Ruiz 等（2016）· [Muscle‐Based Control for Character Animation](https://doi.org/10.1111/cgf.12863)
- van Toll、Pettré（2021）· [Algorithms for Microscopic Crowd Simulation: Advancements in the 2010s](https://doi.org/10.1111/cgf.142664)
- Kwiatkowski 等（2022）· [A Survey on Reinforcement Learning Methods in Character Animation](https://doi.org/10.1111/cgf.14504)
- Rekik 等（2024）· [A Survey on Realistic Virtual Human Animations: Definitions, Features and Evaluations](https://doi.org/10.1111/cgf.15064)

### 课程与实现

| 方向 | 资源 |
| --- | --- |
| 课程与制作 | [GAMES105](https://games-105.github.io/) · [Physics-Based Animation](https://wangjingbo1219.github.io/physics_animation_lecture/) · [Disney Animation · Simulation](https://www.disneyanimation.com/process/simulation/) |
| 动力学 | [DART](https://dartsim.github.io/index.html) · [MuJoCo](https://mujoco.org/) · [Simbody](https://github.com/simbody/simbody) · [Pinocchio](https://github.com/stack-of-tasks/pinocchio) |
| 角色控制 | [DeepMimic](https://github.com/xbpeng/DeepMimic) · [PHC](https://github.com/ZhengyiLuo/PHC) · [MaskedMimic](https://research.nvidia.com/labs/par/maskedmimic/) · [ProtoMotions](https://nvlabs.github.io/ProtoMotions/user_guide/experiments.html) |
| 肌肉与生物力学 | [OpenSim](https://opensim.stanford.edu/) · [MASS](https://github.com/lsw9021/MASS) · [MyoSuite](https://github.com/MyoHub/myosuite) |

### 运动数据与基准

| 任务 | 数据与测试条件 |
| --- | --- |
| 动作检索与跟踪 | [CMU Motion Capture](http://mocap.cs.cmu.edu/) · [AMASS](https://amass.is.tue.mpg.de/index.html)，按表演者和源数据集划分 |
| 模仿学习 | [LocoMuJoCo](https://arxiv.org/abs/2311.02496)，区分人体与机器人的动力学模型和示范来源 |
| 肌骨负载 | [AddBiomechanics](https://addbiomechanics.org/)，对齐标记点、地面反力和逆动力学时间序列 |
| 肌肉精细控制 | [MyoSuite 基准](https://arxiv.org/abs/2205.13600)，分别测试姿势、操纵、扰动与疲劳 |

**索引**　[多体系统软件](software.md#刚体与多体) · [数据、实现与基准](learning.md#数据实现与基准)

[问题索引](#问题索引) · [课程与讲座](courses.md#按专题选课) · [论文检索](literature.md#会议期刊与检索) · [软件与工具](software.md) · [研究者与团队](people.md) · [首页](../README.md)
