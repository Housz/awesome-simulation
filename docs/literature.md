# 教材、综述与论文检索

[首页](../README.md) · [研究地图](../README.md#研究地图) · [资源索引](../README.md#资源索引) · [研究者与团队](people.md)

- **[教材与综述](#教材与综述)**　[综合教材](#综合教材) · [专题教材](#专题教材) · [综述与系统教程](#综述与系统教程) · [自然现象、声音与计算专题](#自然现象声音与计算专题) · [数学与科学计算](#数学与科学计算)
- **[会议、期刊与检索](#会议期刊与检索)**　[会议与专题渠道](#会议与专题渠道) · [期刊与论文集](#期刊与论文集) · [文献与代码检索](#文献与代码检索) · [中文社区与历史资料](#中文社区与历史资料)

## 教材与综述

### 综合教材

| 书目 | 内容与版本 |
| --- | --- |
| Erleben、Sporring、Henriksen、Dohlmann · [Physics-Based Animation](https://iphys.wordpress.com/2020/01/12/free-textbook-physics-based-animation/) | 2005 年教材，作者提供电子版入口。涵盖刚体、碰撞、约束与变形 |
| House、Keyser · [Foundations of Physically Based Modeling and Animation](https://www.routledge.com/Foundations-of-Physically-Based-Modeling-and-Animation/House-Keyser/p/book/9781315373140) | 物理建模、粒子与动画基础。[中文译本目录](https://book.douban.com/subject/35287308/) · [中文书目介绍](https://zhuanlan.zhihu.com/p/342390945) |
| Li、Jiang 等 · [Physics-Based Simulation](https://phys-sim-book.github.io/) | 开放教材，优化式模拟、接触、有限元、材料点法与示例程序 |
| Parent · [Computer Animation，第三版](https://www.sciencedirect.com/book/9780124158429/computer-animation) | 计算机动画的整体背景。[中文译本](https://book.douban.com/subject/30369027/) · Parent、Hogue · [第四版](https://www.sciencedirect.com/book/9780443135125/computer-animation) |

### 专题教材

| 方向 | 书目 | 主要内容 |
| --- | --- | --- |
| 多体系统 | Featherstone · [Rigid Body Dynamics Algorithms](https://link.springer.com/book/10.1007/978-1-4899-7560-7) | 空间向量、递归算法和关节系统 |
| 布料 | Stuyck · [Cloth Simulation for Computer Graphics](https://link.springer.com/book/10.1007/978-3-031-02597-6) | 薄结构的模型、数值计算和实现 |
| 流体 | Bridson · [Fluid Simulation for Computer Graphics，第二版](https://www.routledge.com/Fluid-Simulation-for-Computer-Graphics-Second-Edition/Bridson/p/book/9781482232837) | 不可压缩流体、自由表面及数值方法 |
| 流体 | Stam · [The Art of Fluid Animation](https://www.routledge.com/The-Art-of-Fluid-Animation/Stam/p/book/9781498700207) · [中文译本](https://book.douban.com/subject/30269335/) | 流体动画与交互计算 |
| 流体引擎 | Kim · [Fluid Engine Development 配套文档](https://fluidenginedevelopment.org/documentation/) · [Jet 代码](https://github.com/doyubkim/fluid-engine-dev) · [中文译介](https://zhuanlan.zhihu.com/p/697111404) | 从数据结构到流体模拟器 |
| 物理与学习 | Thuerey 等 · [Physics-Based Deep Learning](https://physicsbaseddeeplearning.org/) | 可微求解、训练与物理约束 |

### 综述与系统教程

| 专题 | 文献入口 | 后续索引 |
| --- | --- | --- |
| 刚体 | [Interactive Simulation of Rigid Body Dynamics in Computer Graphics](https://animation.rwth-aachen.de/publication/0525/) | [刚体与多体系统](rigid.md) |
| 可变形体 | [Physically Based Deformable Models in Computer Graphics](https://onlinelibrary.wiley.com/doi/10.1111/j.1467-8659.2006.01000.x) | [可变形固体、断裂与切割](solids.md#可变形固体断裂与切割) |
| 切割与拓扑 | [A Survey of Physically Based Simulation of Cuts in Deformable Bodies](https://doi.org/10.1111/cgf.12528) | [界面、边界与拓扑变化](coupling.md#界面边界与拓扑变化) |
| 位置模拟 | [A Survey on Position-Based Simulation Methods in Computer Graphics](https://www.animation.rwth-aachen.de/publication/0512/) | [约束、投影与优化框架](integration.md#约束投影与优化框架) |
| 流体 | [Physics-Based Fluid Simulation in Computer Graphics](https://link.springer.com/article/10.1007/s41095-023-0368-y) | [流体模拟与动画](fluids.md) |
| 多流体 | [Visual Simulation of Multiple Fluids in Computer Graphics](https://cg.informatik.uni-freiburg.de/publications/2018_JCST_multipleFluids.pdf) | [多相流与混溶](fluids.md#多相流与混溶) |
| 流体学习 | [Data-Driven Simulation in Fluids Animation](https://doi.org/10.1016/j.vrih.2021.02.002) | [学习型求解与细节生成](fluids.md#学习型求解与细节生成) |
| SPH | [A Survey on SPH Methods in Computer Graphics](https://animation.rwth-aachen.de/publication/0577/) | [光滑粒子流体动力学（SPH）](sph.md) |
| 耦合 | [Multiphysics Simulation Methods in Computer Graphics](https://multi.physics-simulation.org/) | [多物理场耦合与相变](coupling.md#多物理场耦合与相变) |
| 物理角色动画 | [Interactive Character Animation Using Simulated Physics](https://onlinelibrary.wiley.com/doi/abs/10.1111/j.1467-8659.2012.03189.x) | [角色与生物运动](characters.md) |

### 自然现象、声音与计算专题

| 文献 | 主要问题 | 跨专题阅读 |
| --- | --- | --- |
| Ward 等 · [毛发造型、模拟与绘制综述](https://pubmed.ncbi.nlm.nih.gov/17218740/) | 单根纤维、发束、连续体与可见几何 | [杆与毛发](cloth.md#杆与毛发) |
| [海洋模拟与渲染综述](https://diglib.eg.org/items/13496d23-2351-443a-bbc9-f07c1510b574) | 波谱、几何表示与流体近似 | [海浪与浅水](fluids.md#海浪与浅水) |
| [数字地形建模综述](https://diglib.eg.org/items/47f03175-46e8-44e8-94ef-663bef354d1c) | 地貌形成、侵蚀与可控编辑 | [地形与植被](terrain.md) |
| [Physically Based Sound for Computer Animation](https://graphics.stanford.edu/courses/sound/) | 振动、辐射与液体声 | [声音合成](sound.md) |
| [接触与摩擦课程](https://siggraphcontact.github.io/) | 接触模型、求解器与应用 | [接触响应](contact.md#碰撞检测与接触响应) |
| [Parallel Iterative Solvers](https://sa2018.siggraph.org/jp/attendees/courses/session/142/details.htm) | 实时弹性计算与并行迭代 | [数值求解](solvers.md#数值求解与优化) |

### 数学与科学计算

- **数值计算**　Heath · *Scientific Computing: An Introductory Survey*，Golub、Van Loan · *Matrix Computations*，Press 等 · [Numerical Recipes](https://www.numerical.recipes/)。
- **稀疏线性系统**　Shewchuk · [共轭梯度法讲义](https://www.cs.cmu.edu/~quake-papers/painless-conjugate-gradient.pdf)，Saad · [Iterative Methods for Sparse Linear Systems](https://epubs.siam.org/doi/book/10.1137/1.9780898718003)，Briggs、Henson、McCormick · [A Multigrid Tutorial](https://epubs.siam.org/doi/10.1137/1.9780898719505)。
- **优化**　Nocedal、Wright · *Numerical Optimization*，Boyd、Vandenberghe · [Convex Optimization](https://web.stanford.edu/~boyd/cvxbook/)。

## 会议、期刊与检索

### 会议与专题渠道

| 会议 | 主要范围 | 资料类型 |
| --- | --- | --- |
| [SIGGRAPH 与 SIGGRAPH Asia](https://www.siggraph.org/siggraph-events/conferences/) | 计算机图形学、物理模拟、动画和制作 | 技术论文、课程、制作报告 |
| [Eurographics](https://www.eg.org/wp/eg-events/eurographics-annual-conference/) | 图形学方法与系统 | 技术论文、STAR 综述、教程 |
| [Symposium on Computer Animation（SCA）](https://computeranimation.org/) | 计算机动画、模拟与控制 | 论文、专题报告 |
| [Pacific Graphics](https://www.asiagraphics.org/PacificGraphics) | 图形学与交互技术 | 论文与专题报告 |
| [I3D](https://i3dsymposium.org/2026/index.html) | 交互式图形学与游戏 | 实时算法与系统 |
| [MIG](https://mig.siggraph.org/2026/)、[IEEE VR](https://ieeevr.org/) | 运动、交互与虚拟现实 | 物理交互、角色与感知研究 |

### 期刊与论文集

| 方向 | 出版入口 |
| --- | --- |
| 图形学与交互技术 | [ACM Transactions on Graphics](https://dl.acm.org/journal/tog) · [Computer Graphics Forum](https://onlinelibrary.wiley.com/journal/14678659) · [Proceedings of the ACM on Computer Graphics and Interactive Techniques](https://dl.acm.org/journal/pacmcgit) |
| 动画与图形算法 | [Computers & Graphics](https://www.journals.elsevier.com/computers-and-graphics) · [The Visual Computer](https://www.springer.com/journal/371) · [Computer Animation and Virtual Worlds](https://onlinelibrary.wiley.com/journal/1546427x) · [Graphical Models](https://www.sciencedirect.com/science/journal/15240703) |
| 可视化与应用 | [IEEE TVCG](https://www.computer.org/csdl/journal/tg) · [IEEE Computer Graphics and Applications](https://www.computer.org/csdl/magazine/cg) · [Computational Visual Media](https://www.springer.com/journal/41095/) |

会议展示和正式出版可能对应同一项工作。文献记录以题名、作者、年份和 DOI 为准。会议课程、技术报告、预印本与期刊论文分别标识。

### 文献与代码检索

- [Physics-Based Animation](https://www.physicsbasedanimation.com/) · Christopher Batty 按主题与会议整理的物理动画论文目录。
- [Ke-Sen Huang 图形学论文索引](https://kesen.realtimerendering.com/) · 历届会议的论文、视频和项目链接。
- [Computer Graphics and Simulation](https://iphys.wordpress.com/) · Kenny Erleben 的研究和教学资料。
- [Self Shadow](https://blog.selfshadow.com/) · 图形学课程、制作与渲染专题。
- [Code Replicability in Computer Graphics](https://replicability.graphics/) · 论文代码的构建与运行记录。

[Physics-Based Animation 历届会议论文索引](https://www.physicsbasedanimation.com/collections/) · 2026 年会议目录　[Eurographics](https://www.physicsbasedanimation.com/2026/05/29/eurographics-2026/) · [SIGGRAPH](https://www.physicsbasedanimation.com/2026/05/29/siggraph-2026/) · [SCA](https://www.physicsbasedanimation.com/2026/07/01/sca-2026/) · [SIGGRAPH Asia](https://www.physicsbasedanimation.com/2026/09/08/siggraph-asia-2026/)

### 中文社区与历史资料

[GAMES](https://games-cn.org/) · [中国科学技术大学暑期课程录像](https://space.bilibili.com/1598639097) · [GraphiCon 图形控](https://zhuanlan.zhihu.com/graphicon) · [蒋陈凡夫研究回顾](https://zhuanlan.zhihu.com/p/560415998) · [胡渊鸣的材料点法短代码解读](https://zhuanlan.zhihu.com/p/97700605)
