# 专题课程与讲座

[首页](../../README.md) › [资源索引](README.md)

## 国际会议课程

| 专题 | 课程与讲义 | 主要内容 |
| --- | --- | --- |
| 综合基础 | Witkin、Baraff · [Physically Based Modeling（SIGGRAPH 1997）](https://www.cs.cmu.edu/~baraff/sigcourse/index.html) | 微分方程、粒子、约束与刚体 |
| 物理动画 | Bargteil、Shinar · [An Introduction to Physics-Based Animation](https://cal.cs.umbc.edu/Courses/PhysicsBasedAnimation/) · [课程视频](https://www.youtube.com/watch?v=b_WJ-HwalwU) | 初始值问题、形变、刚体和碰撞 |
| 流体 | Bridson、Müller-Fischer · [Fluid Simulation for Computer Animation（2007）](https://www.cs.ubc.ca/~rbridson/fluidsimulation/) | 网格流体、液面、压力与边界 |
| 有限元 | Sifakis、Barbič · [FEM Simulation of 3D Deformable Solids（2012）](https://viterbi-web.usc.edu/~jbarbic/femdefo/) | 三维弹性、离散与降阶 |
| 材料点法 | Jiang 等 · [The Material Point Method（2016）](https://alexey.stomakhin.com/research/siggraph2016_mpm.pdf) | 连续材料、粒子与网格、弹塑性 |
| 位置方法 | Bender 等 · [A Survey on Position Based Dynamics（2017）](https://www.animation.rwth-aachen.de/publication/0553/) | 约束投影与位置模拟 |
| 迭代法 | Fratarcangeli、Wang、Yang · [Parallel Iterative Solvers（2018）](https://sa2018.siggraph.org/jp/attendees/courses/session/142/details.htm) | 交互弹性体的并行求解 |
| SPH | Koschier 等 · [Eurographics 教程（2019）](https://sph-tutorial.physics-simulation.org/) | 压力、邻域、边界、多相与实现 |
| 制作实践 | Kim、Eberle · [Dynamic Deformables（2020、2022）](https://www.tkim.graphics/DYNAMIC_DEFORMABLES/) | 材料模型和生产中的数值细节 |
| 摩擦接触 | [Contact and Friction Simulation for Computer Graphics（2022）](https://siggraphcontact.github.io/) | 非光滑动力学、互补与摩擦锥 |
| 多物理场 | [Eurographics 综述与课程](https://multi.physics-simulation.org/) | 流体、变形体、刚体与相互作用 |

补充讲义　[Real Time Physics Class Notes](https://matthias-research.github.io/pages/publications/realtimeCoursenotes.pdf) · [Discrete Differential Geometry](https://geometry.caltech.edu/pubs/GSD06.pdf) · [Video Game Physics Tutorial，工程教程](https://www.toptal.com/game/video-game-physics-part-i-an-introduction-to-rigid-body-dynamics)

## 中国科学技术大学暑期课程

[历年录像](https://space.bilibili.com/1598639097) · [2026 年课程主页](https://qingfang1208.github.io/SummerSchool2026/index.html)。以下条目保留原版整理的年份和分集定位，部分链接指向同一年度的不同集数。

| 年份 | 主讲 | 主题 | 相关方向 |
| --- | --- | --- | --- |
| 2014 | 许威威 | [快速弹性形变物理仿真技术](https://www.bilibili.com/video/BV1gf4y1G7CZ?p=5) | [弹性体](../map/systems/solids.md) |
| 2016 | 黄劲 | [弹性模拟中的线性化与降维](https://www.bilibili.com/video/BV1m44y1k7L4?p=10) | [模型降阶](../map/methods/scalability.md) |
| 2017 | Paul Kry | [Physics Based Computer Animation Fundamentals](https://www.bilibili.com/video/BV1364y1v7Rv?p=38) | [力学基础](../guide/foundations.md) |
| 2018 | 张举勇 | [几何优化与物理模拟中的数值优化算法](https://www.bilibili.com/video/BV1DL4y1e7N2?p=7) | [数值优化](../map/methods/solvers.md) |
| 2019 | 刘天添 | [Towards Real-time Simulation of Deformable Objects](https://www.bilibili.com/video/BV1hM4y1L7VY?p=5) | [投影与优化](../map/methods/constraints.md) |
| 2021 | 任博 | [使用拉格朗日粒子方法的图形学多流体模拟](https://www.bilibili.com/video/BV1Kf4y157WW?p=8) | [多相粒子流体](../map/methods/sph.md) |
| 2021 | 刘晓培 | [高性能可视流体计算及其应用](https://www.bilibili.com/video/BV1Kf4y157WW?p=9) | [流体计算](../map/systems/fluids.md) |
| 2021 | 王华民 | [Real-Time Cloth Simulation on GPUs](https://www.bilibili.com/video/BV1Kf4y157WW?p=10) | [布料](../map/systems/cloth-and-rods.md) |
| 2021 | 匡冶、刘剑成 | [太极编程语言与可微物理模拟](https://www.bilibili.com/video/BV1Kf4y157WW?p=21) | [可微模拟](../map/methods/differentiable.md) |

## 入门论文对应表

原版 GAMES103 推荐文献按技术主题保留。[刚体讲义](https://www.cs.cmu.edu/~baraff/sigcourse/index.html)、[Shape Matching](https://www.research-collection.ethz.ch/entities/publication/4bef022f-eae6-47e0-9792-1437a64413a7)对应离散与几何模型。[大步长布料](https://www.cs.cmu.edu/~baraff/papers/sig98.pdf)、[褶皱](https://graphics.stanford.edu/papers/cloth2003/)、[二次弯曲模型](https://www.cs.columbia.edu/cg/pdfs/9-9_QuadBend.pdf)对应薄结构。[层次化 PBD](https://matthias-research.github.io/pages/publications/hpbd.pdf)、[PD](https://tiantianliu.cn/papers/bouaziz14projective/bouaziz14projective.html) 和 [Stable Constrained Dynamics](https://www.lirmm.fr/~gilles/papers/tournier_TOG15.pdf) 对应约束与优化框架。
