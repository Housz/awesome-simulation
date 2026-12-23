# 布料、薄壳、杆与毛发

[首页](../README.md) · [研究地图](../README.md#研究地图) · [资源索引](../README.md#资源索引) · [研究者与团队](people.md)

[布料与薄壳](#布料与薄壳) · [接触、厚度与解缠](#接触厚度与解缠) · [纱线与织物](#纱线与织物) · [杆与毛发](#杆与毛发) · [多尺度表示与材料验证](#多尺度表示与材料验证)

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

[Dynamic Wrinkling on Coarsely Meshed Cloth（2026）](https://onlinelibrary.wiley.com/doi/10.1111/cgf.70564)在粗网格基面之外表示褶皱分布。[NeuralClothSim](https://4dqv.mpi-inf.mpg.de/NeuralClothSim/)使用神经变形场表达薄壳几何。前者需核对细节的演化与反馈，后者需核对训练和查询代价。二者都需要说明自碰撞使用的几何分辨率。

**相关研究者**　[David Baraff](people.md#p-baraff-david) · [Mathieu Desbrun](people.md#p-desbrun-mathieu) · [费昀 Raymond Yun Fei](people.md#p-fei-yun) · [Eitan Grinspun](people.md#p-grinspun-eitan) · [Rahul Narain](people.md#p-narain-rahul) · [Camille Schreck](people.md#p-schreck-camille) · [Tuur Stuyck](people.md#p-stuyck-tuur) · [Bin Wang](people.md#p-wang-bin) · [Andrew Witkin](people.md#p-witkin-andrew) · [Jingyu Zhou](people.md#p-zhou-jingyu)

**团队**　[Pixar Research](people.md#g-pixar)

## 接触、厚度与解缠

[布料碰撞与摩擦](https://graphics.stanford.edu/papers/cloth-sig02/)处理薄片的几何碰撞与响应。[Untangling Cloth](https://graphics.pixar.com/library/UntanglingCloth/paper.pdf)和[显式收敛的解缠方法](https://doi.org/10.1109/TVCG.2020.3039566)针对起始状态已有交叉的情形。[C-IPC](https://ipc-sim.github.io/C-IPC/)把厚度和应变限制纳入余维结构的接触处理。[GPU 布料求解](https://arxiv.org/abs/2403.19272)使用屏障和子空间复用减少迭代成本。

自接触检查应区分中面穿越、厚度重叠与三角形翻转。固定厚度时，增大网格边长会改变最小可解析褶皱及邻接排除范围。多层堆叠还需检查层间滑移和摩擦耗散。

**相关研究者**　[Rook Bridson](people.md#p-bridson-rook) · [Danny M. Kaufman](people.md#p-kaufman-danny) · [Hyeong-Seok Ko](people.md#p-ko-hyeong-seok) · [Lei Lan](people.md#p-lan-lei) · [Dinesh Manocha](people.md#p-manocha-dinesh) · [唐敏 Min Tang](people.md#p-tang-min)

## 纱线与织物

[Simulating Knitted Cloth at the Yarn Level（2008）](https://www.cs.cornell.edu/~srm/publications/SG08-knit.html)在纱线尺度描述织物动力学。[Stitch Meshes（2012）](https://research.cs.cornell.edu/stitchmeshes/)为针织服装提供针脚级建模表示。[Real-Time Knit Deformation and Rendering（2025）](https://kuiwuchn.github.io/rtstitch.html)由针脚网格运动重建纱线几何。纱线外观分辨率与动力学自由度需分别说明。[实测标定](https://wanghmin.github.io/publication/wang-2011-dde/)与[神经均质化](https://wanghmin.github.io/publication/feng-2024-nah/)分别从真实样品和细观计算获得等效本构。

**相关研究者**　[Kui Wu](people.md#p-wu-kui) · [Cem Yuksel](people.md#p-yuksel-cem)

## 杆与毛发

- [Super-Helices（2006）](https://www-evasion.imag.fr/Publications/2006/BACQLL06/)以分段螺旋表示发丝弯扭。[Discrete Elastic Rods（2008）](https://www.cs.columbia.edu/cg/rods/)将材料标架与中线的离散几何联系起来。
- [Discrete Viscous Threads（2010）](https://www.cs.columbia.edu/cg/threads/)将离散杆几何扩展到黏性细丝。[液体与毛发耦合（2017）](https://www.cs.columbia.edu/cg/liquidhair/index.html)处理发丝液膜、毛细作用和液体交换。
- [Interactive Hair Simulation on the GPU（2023）](https://research.nvidia.com/labs/prl/admm_hair/)结合局部与全局求解及库仑摩擦。[Stable Cosserat Rods（2025）](https://jerryhsu.io/projects/StableCosseratRods/)处理杆的弯扭离散与稳定性。

书目与实现　Stuyck · [Cloth Simulation for Computer Graphics](https://link.springer.com/book/10.1007/978-3-031-02597-6) · [ARCSim](https://graphics.berkeley.edu/resources/ARCSim/) · [DisMech](https://github.com/structurescomp/dismech-rods) · [libWetHair](https://github.com/raymondyfei/libWetHair)

**相关研究者**　[Florence Bertails-Descoubes](people.md#p-bertails-descoubes-florence) · [Gilles Daviet](people.md#p-daviet-gilles) · [费昀 Raymond Yun Fei](people.md#p-fei-yun) · [Eitan Grinspun](people.md#p-grinspun-eitan) · [Sunil Hadap](people.md#p-hadap-sunil) · [Tae-Yong Kim](people.md#p-kim-tae-yong) · [Etienne Vouga](people.md#p-vouga-etienne) · [Max Wardetzky](people.md#p-wardetzky-max)

**团队**　[Columbia Computer Graphics Group](people.md#g-columbia) · [NVIDIA High-Fidelity Physics Research](people.md#g-nvidia) · [Utah Graphics Lab](people.md#g-utah)

## 多尺度表示与材料验证

| 尺度 | 主要未知量 | 代表工作与验证 |
| --- | --- | --- |
| 纤维与发束 | 中心线、材料标架、摩擦状态 | [连续体毛发模型](https://onlinelibrary.wiley.com/doi/pdf/10.1111/1467-8659.00525)、[毛发综述](https://pubmed.ncbi.nlm.nih.gov/17218740/)、[黏性细丝](https://www.cs.columbia.edu/cg/threads/)。比较弯扭、缠结与液体细丝盘绕 |
| 纱线与针脚 | 纱线路径、线圈拓扑、接触 | [针织建模](https://kuiwuchn.github.io/stitchmodeling)、[纱线级均质化](https://wanghmin.github.io/publication/feng-2024-nah/)。用相同针法比较经纬拉伸和滞回 |
| 布片与衣物 | 面内应变、曲率、身体碰撞 | [织物实测](https://wanghmin.github.io/publication/wang-2011-dde/)、[Sensitive Couture](https://www.cs.columbia.edu/cg/SC/)、[DiffCloth](https://people.csail.mit.edu/liyifei/publication/diffcloth/)。用未参与标定的悬垂或动态动作验证 |
| 学习与重建 | 姿态条件下的布面或动态演化 | [虚拟试衣](https://dancasas.github.io/projects/LearningBasedVirtualTryOn/)、[HOOD](https://www.research-collection.ethz.ch/entities/publication/c75a9544-767c-48bf-888c-1bd5e7de9412)、[NeuralGarSim](https://4dqv.mpi-inf.mpg.de/NeuralGarSim/)。准静态形状、动态相位及穿透程度分别评测 |

**对照实验**　悬臂条带检验弯曲，对角悬挂检验各向异性，圆柱绕卷检验接触与摩擦。对弹性杆增加自由端扭转，在不同离散段数下测量扭矩与临界屈曲载荷。[BS-Cloth](https://github.com/Simulation-Intelligence/BS-Cloth)、[PositionBasedDynamics](https://github.com/InteractiveComputerGraphics/PositionBasedDynamics)、[libWetHair](https://github.com/raymondyfei/libWetHair)分别提供薄壳离散、约束投影与湿毛发耦合实例。

关联　[碰撞检测与接触响应](contact.md#碰撞检测与接触响应) · [增量势接触（IPC）](contact.md#增量势接触ipc) · [约束、投影与优化框架](integration.md#约束投影与优化框架) · [控制、设计与反问题](inverse.md#控制设计与反问题)

**相关研究者**　[Dan Casas](people.md#p-casas-dan) · [Navami Kairanda](people.md#p-kairanda-navami) · [Ladislav Kavan](people.md#p-kavan-ladislav) · [李一飞 Yifei Li](people.md#p-li-yifei) · [Nadia Magnenat-Thalmann](people.md#p-magnenat-thalmann-nadia) · [Tobias Pfaff](people.md#p-pfaff-tobias) · [Tuur Stuyck](people.md#p-stuyck-tuur) · [Nobuyuki Umetani](people.md#p-umetani-nobuyuki) · [王华民 Huamin Wang](people.md#p-wang-huamin)
