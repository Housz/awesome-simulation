# 角色与生物运动

[首页](../README.md) · [研究地图](../README.md#研究地图) · [资源索引](../README.md#资源索引) · [研究者与团队](people.md)

[动力学与控制](#动力学与控制) · [动力学与策略的分工](#动力学与策略的分工) · [软组织与仿生](#软组织与仿生) · [实现与对照实验](#实现与对照实验) · [控制与运动评估](#控制与运动评估)

物理角色动画研究形体、驱动与环境反力共同决定的运动。被动软组织、主动肌肉、关节驱动与参考动作跟踪涉及不同的物理假设。

**相关研究者**　[Stelian Coros](people.md#p-coros-stelian) · [Jessica Hodgins](people.md#p-hodgins-jessica) · [C. Karen Liu](people.md#p-liu-karen) · [刘利斌 Libin Liu](people.md#p-liu-libin) · [Nadia Magnenat-Thalmann](people.md#p-magnenat-thalmann-nadia) · [Xue Bin (Jason) Peng](people.md#p-peng-xuebin) · [Bernhard Thomaszewski](people.md#p-thomaszewski-bernhard) · [Michiel van de Panne](people.md#p-van-de-panne-michiel)

**团队**　[The Movement Lab · Stanford](people.md#g-movement)

## 动力学与控制

| 方向 | 代表资料 | 模拟器的作用 |
| --- | --- | --- |
| 行走与平衡 | [SIMBICON（2007）](https://www.cs.ubc.ca/~van/papers/simbicon.htm) | 受控多体系统中的反馈、摆动腿和地面接触 |
| 物理角色控制 | Geijtenbeek、Pronost · [交互角色动画综述（2012）](https://onlinelibrary.wiley.com/doi/abs/10.1111/j.1467-8659.2012.03189.x) | 比较轨迹、控制和物理反馈的组织方式 |
| 参考动作 | Peng 等 · [DeepMimic（2018）](https://www.cs.ubc.ca/~van/papers/2018-TOG-deepMimic/index.html) | 控制策略模仿参考动作，状态由接触动力学推进 |
| 肌肉驱动 | Lee 等 · [Scalable Muscle-Actuated Human Simulation and Control（2019）](https://mrl.snu.ac.kr/research/ProjectScalable/Page.htm) | 从肌肉激活与肌腱作用推导关节响应 |

[Animating Human Athletics](https://publications.ri.cmu.edu/animating-human-athletics)由运动控制器协调身体与环境交互。[任务反馈控制](https://publications.ri.cmu.edu/robust-task-based-control-policies-for-physics-based-characters)以外部目标驱动动作。[AMP（2021）](https://xbpeng.github.io/projects/AMP/)从示范分布学习动作先验，[混合潜表示的角色控制](https://onlinelibrary.wiley.com/doi/10.1111/cgf.70018)关注不同技能的组合。目标跟踪、参考模仿与动作风格的评价单位不同。

**相关研究者**　[Jessica Hodgins](people.md#p-hodgins-jessica)

**团队**　[Carnegie Mellon Graphics](people.md#g-cmu)

## 动力学与策略的分工

| 层次 | 描述 | 典型误差 |
| --- | --- | --- |
| 身体模型 | 质量、惯量、关节限位、足部碰撞几何 | 关节可达范围和质心位置偏差 |
| 驱动器 | 力矩、伺服目标、肌肉激活及力臂 | 饱和、延迟、非生理峰值 |
| 控制策略 | 由状态、任务和参考动作产生输入 | 对未见速度、地形和外力的泛化 |
| 环境与接触 | 支撑切换、摩擦、碰撞冲量 | 足滑、冲量尖峰、接触顺序变化 |

## 软组织与仿生

[超弹性模型](solids.md#有限元法fem)描述被动组织的形变。骨骼附着、肌肉驱动和皮肤碰撞需要额外约束或力。[Disney 制作流程](https://www.disneyanimation.com/process/simulation/)展示这些模型在角色动画中的位置。

[Computational Biomimetics of Winged Seeds](https://people.iiis.tsinghua.edu.cn/~taodu/seed/index.html)以翅果为例，联系几何、空气动力与运动轨迹。飞行轨迹取决于翅果与空气的[相互作用](coupling.md#多物理场耦合与相变)，目标轨迹也可用于[几何设计](inverse.md#控制设计与反问题)。

[皮肤弹性动力学](https://www.cs.ubc.ca/paper/thin-skin-elastodynamics)与[软组织超弹性](https://www.tkim.graphics/NEO/StableNeoHookean2018.pdf)描述骨骼运动之外的形变。[可微肌腱系统](https://people.engr.tamu.edu/sueda/projects/muscle-jacobians/index.html)关注力传递及参数敏感性。骨骼轨迹拟合良好时，局部肌肉力和软组织应变仍有可能不准确。

[接触引起的面部褶皱（2026）](https://thomaszewski.com/projects/face-wrinkling/index.html)研究皮肤与深层组织之间的连接如何影响褶皱幅度、波长和分布。局部验证需要同时观察接触位置、表面应变和褶皱几何。

**相关研究者**　[Dinesh K. Pai](people.md#p-pai-dinesh) · [Breannan Smith](people.md#p-smith-breannan) · [Shinjiro Sueda](people.md#p-sueda-shinjiro) · [Bernhard Thomaszewski](people.md#p-thomaszewski-bernhard)

## 实现与对照实验

[DeepMimic 实现](https://github.com/xbpeng/DeepMimic)提供参考动作模仿。[DART](https://dartsim.github.io/index.html)、[MuJoCo](https://mujoco.org/)和[Simbody](https://github.com/simbody/simbody)支持多体动力学。保持骨架、动作和控制周期不变，分别改变物理子步数、接触参数和外部扰动。训练步数、评估回合和随机种子应与单次模拟耗时分开记录。

## 控制与运动评估

运动跟踪精度、足部滑移、接触冲量、驱动成本及扰动后的恢复分别刻画不同性质。

[ProtoMotions](https://nvlabs.github.io/ProtoMotions/user_guide/experiments.html) 提供控制实验配置，[AMP](https://xbpeng.github.io/projects/AMP/) 提供动作先验的研究基线。

课程与实现　[GAMES105](https://games-105.github.io/) · [多体系统软件](software.md#刚体与多体) · [学习型模拟](learning.md)
