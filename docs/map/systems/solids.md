# 可变形固体、断裂与切割

[首页](../../../README.md) › [研究地图](../README.md) › [物理系统与现象](README.md)

体积固体需要描述材料内部的应变与应力。弹性、黏性、塑性和损伤决定材料响应。离散单元、粒子与降阶基决定数值近似的方式。

## 变形模型

| 文献 | 主要贡献 | 比较维度 |
| --- | --- | --- |
| Terzopoulos 等（1987）· [Elastically Deformable Models](https://authors.library.caltech.edu/records/xreq5-2e928) | 将弹性与动力学纳入几何形状演化 | 连续模型与离散控制点 |
| Müller 等（2005）· [Meshless Deformations Based on Shape Matching](https://www.research-collection.ethz.ch/entities/publication/4bef022f-eae6-47e0-9792-1437a64413a7) | 用拟合后的目标构型驱动粒子形变 | 局部聚类、刚性及体积变化 |
| Nealen 等（2006）· [Physically Based Deformable Models in Computer Graphics](https://onlinelibrary.wiley.com/doi/10.1111/j.1467-8659.2006.01000.x) | 综述网格、无网格与交互变形方法 | 模型假设、计算量与稳定性 |
| Kim、Eberle · [Dynamic Deformables](https://www.tkim.graphics/DYNAMIC_DEFORMABLES/) | 大变形材料实现、导数和制作中的数值问题 | 极端压缩、材料参数与求解收敛 |

[有限元法（FEM）](../methods/fem.md)讨论可逆单元、超弹性与稳定化。[材料点法（MPM）](../methods/mpm.md)适于跟踪严重变形下的材料历史。软组织的主动收缩、被动弹性与体积约束分别对应驱动、本构与约束条件。

## 断裂与切割

| 路线 | 基础文献 | 机制 |
| --- | --- | --- |
| 脆性断裂 | O’Brien、Hodgins（1999）· [Graphical Modeling and Animation of Brittle Fracture](https://jamesobrien.com/papers/Obrien-GMA-1999-08/index.html) | 应力驱动裂纹生成，需分离单元与更新表面 |
| 延性断裂 | O’Brien 等（2002）· [Ductile Fracture](https://jamesobrien.com/papers/Obrien-GMA-2002-08/index.html) | 塑性历史影响永久形变和断裂过程 |
| 边界表示 | Hahn、Wojtan（2015）· [High-Resolution Brittle Fracture](https://research-explorer.ista.ac.at/record/1633) | 借助边界元表示裂纹与物体边界 |
| 外部切割 | [可变形体切割综述（2015）](https://doi.org/10.1111/cgf.12528) | 给定刀具路径的几何切分、离散更新和数值稳定性 |

拓扑变化后需同步更新材料状态、边界条件和碰撞几何。判断物理破坏与网格维护的依据见[界面、边界与拓扑变化](../problems/interfaces.md)。

实现　[Vega FEM](https://viterbi-web.usc.edu/~jbarbic/vega/) · [PolyFEM](https://github.com/polyfem/polyfem) · [Stark](https://github.com/InteractiveComputerGraphics/stark) · [降阶与并行](../methods/scalability.md)
