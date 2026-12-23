# 变形体与有限元

[首页](../README.md) · [研究地图](../README.md#研究地图) · [资源索引](../README.md#资源索引) · [研究者与团队](people.md)

- **[可变形固体、断裂与切割](#可变形固体断裂与切割)**　[变形模型](#变形模型) · [材料与表示的选择](#材料与表示的选择) · [断裂与切割](#断裂与切割)
- **[有限元法（FEM）](#有限元法fem)**　[从连续模型到离散计算](#从连续模型到离散计算) · [代表文献](#代表文献) · [单元与数值积分](#单元与数值积分) · [评价与实现](#评价与实现)

## 可变形固体、断裂与切割

体积固体需要描述材料内部的应变与应力。弹性、黏性、塑性和损伤决定材料响应。离散单元、粒子与降阶基决定数值近似的方式。

**相关研究者**　[Adam Bargteil](people.md#p-bargteil-adam) · [Marie-Paule Cani](people.md#p-cani-marie-paule) · [黄劲 Jin Huang](people.md#p-huang-jin) · [Ladislav Kavan](people.md#p-kavan-ladislav) · [Egor Larionov](people.md#p-larionov-egor) · [David I. W. Levin](people.md#p-levin-david) · [Miguel A. Otaduy](people.md#p-otaduy-miguel) · [Demetri Terzopoulos](people.md#p-terzopoulos-demetri)

**团队**　[Toronto Dynamic Graphics Project](people.md#g-toronto)

### 变形模型

| 文献 | 主要贡献 | 比较维度 |
| --- | --- | --- |
| Terzopoulos 等（1987）· [Elastically Deformable Models](https://authors.library.caltech.edu/records/xreq5-2e928) | 将弹性与动力学纳入几何形状演化 | 连续模型与离散控制点 |
| Müller 等（2005）· [Meshless Deformations Based on Shape Matching](https://www.research-collection.ethz.ch/entities/publication/4bef022f-eae6-47e0-9792-1437a64413a7) | 用拟合后的目标构型驱动粒子形变 | 局部聚类、刚性及体积变化 |
| Nealen 等（2006）· [Physically Based Deformable Models in Computer Graphics](https://onlinelibrary.wiley.com/doi/10.1111/j.1467-8659.2006.01000.x) | 综述网格、无网格与交互变形方法 | 模型假设、计算量与稳定性 |
| Kim、Eberle · [Dynamic Deformables](https://www.tkim.graphics/DYNAMIC_DEFORMABLES/) | 大变形材料实现、导数和制作中的数值问题 | 极端压缩、材料参数与求解收敛 |

[有限元法（FEM）](#有限元法fem)讨论可逆单元、超弹性与稳定化。[材料点法（MPM）](mpm.md#材料点法mpm)适于跟踪严重变形下的材料历史。软组织的主动收缩、被动弹性与体积约束分别对应驱动、本构与约束条件。

**相关研究者**　[Marie-Paule Cani](people.md#p-cani-marie-paule) · [Alec Jacobson](people.md#p-jacobson-alec) · [Matthias Müller-Fischer](people.md#p-muller-matthias)

### 材料与表示的选择

| 现象 | 模型与离散 | 容易混淆的误差 |
| --- | --- | --- |
| 软组织与大转动 | [Stable Neo-Hookean Flesh](https://www.tkim.graphics/NEO/StableNeoHookean2018.pdf)、[标架弹性模型](https://www.cs.ubc.ca/paper/frame-based-elastic-models) | 材料体积响应、单元锁定、降阶空间不足 |
| 压痕与永久形变 | [虚拟黏土](https://www.sciencedirect.com/science/article/pii/S1524070304000505)、[弹塑性材料点](mpm.md#材料点法mpm) | 卸载残余应变与积分阻尼 |
| 高刚度区域 | [自适应仿射近似](https://www.alexandremercieraubin.com/Work/papers/Affinification/)、[材料相关基函数](https://jiongchen.github.io/files/rbf-paper.pdf) | 局部自由度丢失、跨区域位移连续性 |
| 耦合薄壁结构 | [磁弹性薄壳](https://binwangbfa.github.io/publication/sig22_magneticthinshell/)、[壳状单胞均质化（2026）](https://sa2026.conference-schedule.org/presentation/?id=papers_1344&sess=sess116) | 厚度近似、等效刚度与实际微结构差异 |

**相关研究者**　[François Faure](people.md#p-faure-francois) · [Paul G. Kry](people.md#p-kry-paul) · [Alexandre Mercier-Aubin](people.md#p-mercier-aubin-alexandre) · [Dinesh K. Pai](people.md#p-pai-dinesh) · [Sören Pirk](people.md#p-pirk-soren) · [Melina Skouras](people.md#p-skouras-melina) · [Weiwei Xu](people.md#p-xu-weiwei)

### 断裂与切割

| 路线 | 基础文献 | 机制 |
| --- | --- | --- |
| 脆性断裂 | O’Brien、Hodgins（1999）· [Graphical Modeling and Animation of Brittle Fracture](https://jamesobrien.com/papers/Obrien-GMA-1999-08/index.html) | 应力驱动裂纹生成，需分离单元与更新表面 |
| 延性断裂 | O’Brien 等（2002）· [Ductile Fracture](https://jamesobrien.com/papers/Obrien-GMA-2002-08/index.html) | 塑性历史影响永久形变和断裂过程 |
| 边界表示 | Hahn、Wojtan（2015）· [High-Resolution Brittle Fracture](https://research-explorer.ista.ac.at/record/1633) | 借助边界元表示裂纹与物体边界 |
| 外部切割 | [可变形体切割综述（2015）](https://doi.org/10.1111/cgf.12528) | 给定刀具路径的几何切分、离散更新和数值稳定性 |

拓扑变化后需同步更新材料状态、边界条件和碰撞几何。判断物理破坏与网格维护的依据见[界面、边界与拓扑变化](coupling.md#界面边界与拓扑变化)。

[Meshless Animation of Fracturing Solids](https://graphics.cs.kuleuven.be/publications/MAOFS2005/index.html)利用局部支撑的无网格近似表达不连续。[Energized Rigid Body Fracture](https://users.cs.utah.edu/~benjones/)以可断连接和分块运动表示脆性破坏。两者与显式追踪裂纹尖端的连续体方法在可观测量上存在差异。比较时需区分裂纹路径、碎片分布、断裂耗能与计算成本。

实现　[Vega FEM](https://viterbi-web.usc.edu/~jbarbic/vega/) · [PolyFEM](https://github.com/polyfem/polyfem) · [Stark](https://github.com/InteractiveComputerGraphics/stark) · [降阶与并行](solvers.md#降阶自适应与并行计算)

**相关研究者**　[Jessica Hodgins](people.md#p-hodgins-jessica) · [Ben Jones](people.md#p-jones-ben) · [Jia-Ming Lu](people.md#p-lu-jia-ming) · [James F. O’Brien](people.md#p-obrien-james) · [Mark Pauly](people.md#p-pauly-mark) · [Chris Wojtan](people.md#p-wojtan-chris)

**团队**　[Berkeley Graphics](people.md#g-berkeley) · [ISTA · Computer Graphics and Physics Simulation](people.md#g-ista-wojtan) · [ISTA Visual Computing](people.md#g-ista)

## 有限元法（FEM）

有限元法在单元上构造有限维近似空间，通过弱形式或能量离散形成系统方程。材料本构、单元类型和时间积分分别影响物理响应、空间误差与时序误差。

**相关研究者**　[Jernej Barbič](people.md#p-barbic-jernej) · [David I. W. Levin](people.md#p-levin-david) · [李旻辰 Minchen Li](people.md#p-li-minchen) · [Daniele Panozzo](people.md#p-panozzo-daniele) · [Teseo Schneider](people.md#p-schneider-teseo) · [Eftychios Sifakis](people.md#p-sifakis-eftychios) · [Joseph Teran](people.md#p-teran-joseph)

### 从连续模型到离散计算

1. 参考构型确定单元几何、基函数和积分权重。线性四面体的单元内部形变梯度为常量。
2. 本构关系将形变和材料历史映射为应力。超弹性模型可由储能密度求导得到应力。
3. 单元贡献汇集为内力与切线矩阵。显式推进需要质量和力，隐式方法通常还需切线或其近似。
4. 边界条件与接触决定额外约束。正定性与零空间决定线性求解器的适用范围。

**相关研究者**　[Theodore Kim](people.md#p-kim-theodore) · [Breannan Smith](people.md#p-smith-breannan) · [Joseph Teran](people.md#p-teran-joseph)

**团队**　[Pixar Research](people.md#g-pixar)

### 代表文献

| 主题 | 文献 | 技术意义 |
| --- | --- | --- |
| 基础 | Sifakis、Barbič · [FEM Simulation of 3D Deformable Solids](https://viterbi-web.usc.edu/~jbarbic/femdefo/) | 三维弹性、有限元实现与模型降阶 |
| 单元翻转 | Irving 等（2004）· [Invertible Finite Elements](https://www.math.ucdavis.edu/~jteran/papers/ITF04.pdf) | 在发生退化或翻转后延拓材料响应，区别于严格阻止翻转 |
| 准静态软组织 | Teran 等（2005）· [Robust Quasistatic Finite Elements and Flesh Simulation](https://diglib.eg.org/items/4298110a-8085-4d14-a925-b683cc125b9e) | 在给定构型和边界条件下求弹性平衡 |
| 大形变本构 | Smith 等（2018）· [Stable Neo-Hookean Flesh Simulation](https://www.tkim.graphics/NEO/StableNeoHookean2018.pdf) | 改进极端变形下的体积响应和导数处理 |
| 制作实践 | Kim、Eberle · [Dynamic Deformables](https://www.tkim.graphics/DYNAMIC_DEFORMABLES/) | 形变梯度、谱分解、材料导数与实现细节 |
| 近不可压缩 | [MiNNIE（2024）](https://asia.siggraph.org/2024/presentation/?id=papers_148&sess=sess141) | 混合离散与多重网格，用于缓解体积锁定和求解开销 |
| 高阶薄壳 | [B-Spline Finite Elements for Cloth（2026）](https://simulation-intelligence.github.io/BS-Cloth/) | 改变空间基函数和连续性，以近似薄壳弯曲 |

### 单元与数值积分

线性四面体在单元内具有常形变梯度，组装简单，近不可压缩时可能发生体积锁定。提高基函数阶次、引入混合变量或改变积分规则会改变系统规模及稳定性。对照实验需同时列出自由度数、积分点数与矩阵非零元数。

[Polytopal Discretizations for Elliptic PDEs](https://courant.nyu.edu/gcl/papers/2026-polytopal.pdf)在扩散和弹动力学算例上比较广义重心坐标有限元、虚单元与离散算子。复杂几何上的网格生成成本、单元质量及求解时间需要分别测量。

**相关研究者**　[Mario Botsch](people.md#p-botsch-mario) · [Jiong Chen](people.md#p-chen-jiong) · [Xifeng Gao](people.md#p-gao-xifeng) · [Christian Hafner](people.md#p-hafner-christian) · [Yin Yang](people.md#p-yang-yin)

### 评价与实现

单元拉伸、刚体旋转、体积压缩和弯曲测试分别检查材料响应、客观性、体积锁定与空间逼近。线性系统收敛只说明当前离散问题的求解状态。

[教学代码](https://github.com/phys-sim-book/solid-sim-tutorial) · [Vega FEM](https://viterbi-web.usc.edu/~jbarbic/vega/) · [PolyFEM](https://github.com/polyfem/polyfem) · [Stark](https://github.com/InteractiveComputerGraphics/stark)

关联　[可变形固体、断裂与切割](#可变形固体断裂与切割) · [时间积分与稳定性](integration.md#时间积分与稳定性) · [增量势接触（IPC）](contact.md#增量势接触ipc) · [降阶、自适应与并行计算](solvers.md#降阶自适应与并行计算)
