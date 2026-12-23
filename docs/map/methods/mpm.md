# 材料点法（MPM）

[首页](../../../README.md) › [研究地图](../README.md) › [物理模型与计算方法](README.md)

材料点法以随材料运动的积分点或采样点保留质量、变形与历史状态，借助背景网格计算动量变化和相互作用。粒子随材料运动，背景网格无需持续跟随材料形变。

## 基本结构

| 环节 | 状态与操作 | 典型误差 |
| --- | --- | --- |
| 粒子到网格 | 质量、动量和应力贡献 | 核支撑、网格穿越及边界截断 |
| 网格更新 | 内外力、时间推进、边界或接触 | 显式稳定界、隐式收敛与数值黏性 |
| 网格到粒子 | 更新速度、位置、形变梯度和历史 | 传递耗散、粒子噪声与本构积分误差 |

## 代表文献

| 工作 | 主要贡献 |
| --- | --- |
| Sulsky 等（1994）· [A Particle Method for History-Dependent Materials](https://www.sciencedirect.com/science/article/pii/0045782594901120) | 用材料点保存路径相关状态 |
| Stomakhin 等（2013、2014）· [积雪](https://alexey.stomakhin.com/research/snow.html)、[相变](https://disneyanimation.com/publications/augmented-mpm-for-phase-change-and-varied-materials/) | 弹塑性压实及温度与相态的耦合 |
| Klár 等（2016）· [沙土塑性](https://www.math.ucdavis.edu/~jteran/papers/KGPSJT16.pdf) | 将压力相关屈服纳入颗粒连续体 |
| Hu 等（2018）· [MLS-MPM 与 CPIC](https://yuanming.taichi.graphics/publication/2018-mlsmpm/) | 移动最小二乘离散、不连续位移和双向刚体耦合 |
| Guo 等（2018）· [薄壳与摩擦接触](https://www.disneyanimation.com/publications/a-material-point-method-for-thin-shells-with-frictional-contact/) | 细分有限元与材料点法的组合 |
| Daviet（2026）· [Mixed MPM](https://research.nvidia.com/labs/prl/mixed_mpm/) | 比较速度与应力近似空间，面向高刚度与近不可压缩材料 |
| [MPM Lite，作者项目页](https://mpmlite.github.io/) | 将材料状态重采样到固定积分点，减少隐式求解阶段对每格粒子数的依赖 |

## 课程与实现

Jiang 等 · [The Material Point Method for Simulating Continuum Materials](https://alexey.stomakhin.com/research/siggraph2016_mpm.pdf) 是 SIGGRAPH 2016 的系统课程。[中文短代码讲解](https://zhuanlan.zhihu.com/p/97700605)与[Taichi MPM](https://github.com/yuanming-hu/taichi_mpm)适合核对传递顺序。[Ziran](https://github.com/penn-graphics-research/ziran2019)与[Newton](https://github.com/newton-physics/newton)提供不同计算组织的研究实现。

关联　[沙、雪与颗粒材料](../systems/grains.md) · [多物理场耦合与相变](../systems/coupled.md) · [粒子与网格传递](particle-grid.md) · [降阶、自适应与并行计算](scalability.md)
