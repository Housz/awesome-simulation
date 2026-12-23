# 布料、薄壳、杆与毛发

[首页](../../../README.md) › [研究地图](../README.md) › [物理系统与现象](README.md)

薄结构的厚度或截面尺度远小于主要几何尺度。中面模型区分面内拉伸、剪切与面外弯曲。杆模型用中线及截面方向描述弯曲、扭转和伸长。

## 布料与薄壳

| 研究线索 | 文献 | 核心变化 |
| --- | --- | --- |
| 抗拉伸 | Provot（1995）· [Deformation Constraints in a Mass-Spring Model](https://www.cs.cornell.edu/courses/cs667/2005sp/readings/provot95.pdf) | 对弹簧过度伸长施加几何限制 |
| 刚性与大步长 | Baraff、Witkin（1998）· [Large Steps in Cloth Simulation](https://www.cs.cmu.edu/~baraff/papers/sig98.pdf) | 对布料内力进行线性化，结合隐式推进和约束求解 |
| 自碰撞 | Bridson 等（2002）· [Robust Treatment of Collisions, Contact and Friction for Cloth Animation](https://graphics.stanford.edu/papers/cloth-sig02/) | 将近距离排斥与几何碰撞处理结合 |
| 弯曲与褶皱 | [Discrete Shells（2003）](https://authors.library.caltech.edu/records/nagsj-q9097)、[Simulation of Clothing with Folds and Wrinkles（2003）](https://graphics.stanford.edu/papers/cloth2003/)、[A Quadratic Bending Model（2006）](https://www.cs.columbia.edu/cg/pdfs/9-9_QuadBend.pdf) | 分别关注壳体曲率、衣物褶皱及近不可伸长假设下的简化弯曲能 |
| 自适应分辨率 | [Adaptive Anisotropic Remeshing（2012）](https://escholarship.org/uc/item/5s1775xd)、[Progressive Dynamics（2024）](https://research.adobe.com/publication/progressive-dynamics-for-cloth-and-shell-animation/) | 空间局部加密与逐步提高预览质量对应不同目标 |
| 高阶与验证 | [B 样条有限元（2026）](https://simulation-intelligence.github.io/BS-Cloth/)、[Better Bending（2026）](https://s2026.conference-schedule.org/presentation/?id=papers_1148&sess=sess102) | 前者改变基函数和离散效率，后者分析并检验薄壳弯曲模型 |

## 纱线与织物

[Simulating Knitted Cloth at the Yarn Level（2008）](https://www.cs.cornell.edu/~srm/publications/SG08-knit.html)在纱线尺度描述织物动力学。[Stitch Meshes（2012）](https://research.cs.cornell.edu/stitchmeshes/)为针织服装提供针脚级建模表示。[Real-Time Knit Deformation and Rendering（2025）](https://kuiwuchn.github.io/rtstitch.html)由针脚网格运动重建纱线几何。纱线外观分辨率与动力学自由度需分别说明。参数标定和神经均质化收录于[材料与本构](../learning.md#材料与本构)。

## 杆与毛发

- [Super-Helices（2006）](https://www-evasion.imag.fr/Publications/2006/BACQLL06/)以分段螺旋表示发丝弯扭。[Discrete Elastic Rods（2008）](https://www.cs.columbia.edu/cg/rods/)将材料标架与中线的离散几何联系起来。
- [Discrete Viscous Threads（2010）](https://www.cs.columbia.edu/cg/threads/)将离散杆几何扩展到黏性细丝。[液体与毛发耦合（2017）](https://www.cs.columbia.edu/cg/liquidhair/index.html)处理发丝液膜、毛细作用和液体交换。
- [Interactive Hair Simulation on the GPU（2023）](https://research.nvidia.com/labs/prl/admm_hair/)结合局部与全局求解及库仑摩擦。[Stable Cosserat Rods（2025）](https://jerryhsu.io/projects/StableCosseratRods/)处理杆的弯扭离散与稳定性。

书目与实现　Stuyck · [Cloth Simulation for Computer Graphics](https://link.springer.com/book/10.1007/978-3-031-02597-6) · [ARCSim](https://graphics.berkeley.edu/resources/ARCSim/) · [DisMech](https://github.com/structurescomp/dismech-rods) · [libWetHair](https://github.com/raymondyfei/libWetHair)

关联　[碰撞、接触与摩擦](../problems/contact.md) · [增量势接触（IPC）](../methods/ipc.md) · [约束、投影与优化框架](../methods/constraints.md) · [控制、设计与反问题](../problems/inverse.md)
