# 角色与生物运动

[首页](../../../README.md) › [研究地图](../README.md) › [物理系统与现象](README.md)

物理角色动画研究形体、驱动与环境反力共同决定的运动。被动软组织、主动肌肉、关节驱动与参考动作跟踪涉及不同的物理假设。

## 动力学与控制

| 方向 | 代表资料 | 模拟器的作用 |
| --- | --- | --- |
| 行走与平衡 | [SIMBICON（2007）](https://www.cs.ubc.ca/~van/papers/simbicon.htm) | 受控多体系统中的反馈、摆动腿和地面接触 |
| 物理角色控制 | Geijtenbeek、Pronost · [交互角色动画综述（2012）](https://onlinelibrary.wiley.com/doi/abs/10.1111/j.1467-8659.2012.03189.x) | 比较轨迹、控制和物理反馈的组织方式 |
| 参考动作 | Peng 等 · [DeepMimic（2018）](https://www.cs.ubc.ca/~van/papers/2018-TOG-deepMimic/index.html) | 控制策略模仿参考动作，状态由接触动力学推进 |
| 肌肉驱动 | Lee 等 · [Scalable Muscle-Actuated Human Simulation and Control（2019）](https://mrl.snu.ac.kr/research/ProjectScalable/Page.htm) | 从肌肉激活与肌腱作用推导关节响应 |

## 软组织与仿生

[超弹性模型](../methods/fem.md)描述被动组织的形变。骨骼附着、肌肉驱动和皮肤碰撞需要额外约束或力。[Disney 制作流程](https://www.disneyanimation.com/process/simulation/)展示这些模型在角色动画中的位置。

[Computational Biomimetics of Winged Seeds](https://people.iiis.tsinghua.edu.cn/~taodu/seed/index.html)以翅果为例，联系几何、空气动力与运动轨迹。此类研究可从[逆向设计](../problems/inverse.md)和[环境耦合](coupled.md)两个角度检索。

## 评价与边界

运动跟踪精度、足部滑移、接触冲量、驱动成本及扰动后的恢复分别刻画不同性质。纯运动生成和一般策略训练不单独收录。

课程与实现　[GAMES105](https://games-105.github.io/) · [多体系统软件](../../resources/software.md#刚体与多体) · [学习型模拟](../learning.md)
