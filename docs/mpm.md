# 材料点法与颗粒材料

[首页](../README.md) · [研究地图](../README.md#研究地图) · [资源索引](../README.md#资源索引) · [研究者与团队](people.md)

- **[材料点法（MPM）](#材料点法mpm)**　[基本结构](#基本结构) · [代表文献](#代表文献) · [传递与材料误差](#传递与材料误差) · [课程与实现](#课程与实现)
- **[沙、雪与颗粒材料](#沙雪与颗粒材料)**　[尺度与本构](#尺度与本构) · [代表算例](#代表算例)

## 材料点法（MPM）

材料点法以随材料运动的积分点或采样点保留质量、变形与历史状态，借助背景网格计算动量变化和相互作用。粒子随材料运动，背景网格无需持续跟随材料形变。

**相关研究者**　[Gilles Daviet](people.md#p-daviet-gilles) · [高明 Ming Gao](people.md#p-gao-ming) · [胡渊鸣 Yuanming Hu](people.md#p-hu-yuanming) · [David Hyde](people.md#p-hyde-david) · [蒋陈凡夫 Chenfanfu Jiang](people.md#p-jiang-chenfanfu) · [Craig Schroeder](people.md#p-schroeder-craig) · [Alexey Stomakhin](people.md#p-stomakhin-alexey) · [Joseph Teran](people.md#p-teran-joseph) · [Stephanie Wang](people.md#p-wang-stephanie) · [Yonghao Yue](people.md#p-yue-yonghao)

**团队**　[NVIDIA High-Fidelity Physics Research](people.md#g-nvidia)

### 基本结构

| 环节 | 状态与操作 | 典型误差 |
| --- | --- | --- |
| 粒子到网格 | 质量、动量和应力贡献 | 核支撑、网格穿越及边界截断 |
| 网格更新 | 内外力、时间推进、边界或接触 | 显式稳定界、隐式收敛与数值黏性 |
| 网格到粒子 | 更新速度、位置、形变梯度和历史 | 传递耗散、粒子噪声与本构积分误差 |

### 代表文献

| 工作 | 主要贡献 |
| --- | --- |
| Sulsky 等（1994）· [A Particle Method for History-Dependent Materials](https://www.sciencedirect.com/science/article/pii/0045782594901120) | 用材料点保存路径相关状态 |
| Stomakhin 等（2013、2014）· [积雪](https://alexey.stomakhin.com/research/snow.html)、[相变](https://disneyanimation.com/publications/augmented-mpm-for-phase-change-and-varied-materials/) | 弹塑性压实及温度与相态的耦合 |
| Klár 等（2016）· [沙土塑性](https://www.math.ucdavis.edu/~jteran/papers/KGPSJT16.pdf) | 将压力相关屈服纳入颗粒连续体 |
| Hu 等（2018）· [MLS-MPM 与 CPIC](https://yuanming.taichi.graphics/publication/2018-mlsmpm/) | 移动最小二乘离散、不连续位移和双向刚体耦合 |
| Guo 等（2018）· [薄壳与摩擦接触](https://www.disneyanimation.com/publications/a-material-point-method-for-thin-shells-with-frictional-contact/) | 细分有限元与材料点法的组合 |
| Daviet（2026）· [Mixed MPM](https://research.nvidia.com/labs/prl/mixed_mpm/) | 比较速度与应力近似空间，面向高刚度与近不可压缩材料 |
| [MPM Lite，作者项目页](https://mpmlite.github.io/) | 将材料状态重采样到固定积分点，减少隐式求解阶段对每格粒子数的依赖 |

### 传递与材料误差

| 环节 | 典型变化 | 分离误差的算例 |
| --- | --- | --- |
| 粒子到网格与回传 | [APIC](https://www.disneyanimation.com/publications/the-affine-particle-in-cell-method/)携带局部仿射速度，[MLS-MPM](https://yuanming.taichi.graphics/publication/2018-mlsmpm/)统一移动最小二乘传递与力离散 | 无外力平移、刚体旋转、反复传递 |
| 网格动量更新 | 显式推进受弹性波速限制，隐式推进增加非线性求解与接触处理 | 固定网格下逐次减半步长 |
| 本构更新 | 弹塑性屈服、硬化、压实或剪胀 | 加卸载循环、斜坡堆积、压缩柱 |
| 物体间耦合 | 多材料共享节点可能引起非物理黏连 | [摩擦接触的混合 MPM](https://stephaniewang.page/files/hybrid_mpm_paper.pdf)、[大表面能液体](https://dabh.io/papers/implicit_mpm_surface_tension.pdf) |

网格穿越时的应力振荡、粒子欠采样造成的积分误差及塑性耗能都可能表现为动能变化。[GPU 上的 MPM](https://mingg13.github.io/papers/2018_GPU_MPM.pdf)还需区分粒子排序、散射冲突、稀疏网格清理与材料核函数的代价。

### 课程与实现

Jiang 等 · [The Material Point Method for Simulating Continuum Materials](https://alexey.stomakhin.com/research/siggraph2016_mpm.pdf) 是 SIGGRAPH 2016 的系统课程。[中文短代码讲解](https://zhuanlan.zhihu.com/p/97700605)与[Taichi MPM](https://github.com/yuanming-hu/taichi_mpm)适合核对传递顺序。[Ziran](https://github.com/penn-graphics-research/ziran2019)与[Newton](https://github.com/newton-physics/newton)提供不同计算组织的研究实现。

关联　[材料点法与流体](fluids.md#材料点法与流体) · [沙、雪与颗粒材料](#沙雪与颗粒材料) · [多物理场耦合与相变](coupling.md#多物理场耦合与相变) · [粒子与网格传递](fluids.md#粒子与网格传递) · [降阶、自适应与并行计算](solvers.md#降阶自适应与并行计算)

## 沙、雪与颗粒材料

颗粒运动的表示取决于目标尺度。离散元保留粒间接触与转动。连续介质以密度、应力和内部变量描述集体运动。材料点法中的计算粒子通常代表一部分材料体积，粒子数量与实际沙粒数量可以不同。

**相关研究者**　[Gilles Daviet](people.md#p-daviet-gilles) · [蒋陈凡夫 Chenfanfu Jiang](people.md#p-jiang-chenfanfu) · [Jia-Ming Lu](people.md#p-lu-jia-ming)

### 尺度与本构

| 表示 | 保留的信息 | 文献与局限 |
| --- | --- | --- |
| 离散颗粒 | 单粒几何、转动、接触和摩擦 | [刚体方法](rigid.md)与[接触模型](contact.md#碰撞检测与接触响应)。颗粒数和接触密度决定开销 |
| 摩擦性流动 | 宏观速度、压力及屈服条件 | Zhu、Bridson（2005）· [Animating Sand as a Fluid](https://www.cs.ubc.ca/~rbridson/docs/zhu-siggraph05-sandfluid.pdf)，采用网格与粒子混合方法 |
| 可压实积雪 | 弹性形变、塑性压实、硬化 | Stomakhin 等（2013）· [A Material Point Method for Snow Simulation](https://alexey.stomakhin.com/research/snow.html) |
| 摩擦塑性 | 压力相关屈服与剪切流动 | Klár 等（2016）· [Drucker–Prager Elastoplasticity for Sand Animation](https://www.math.ucdavis.edu/~jteran/papers/KGPSJT16.pdf) |
| 数值均质化 | 细观几何与宏观应力响应 | [颗粒材料均质化（2025）](https://visualcomputing.ist.ac.at/publications/2025/HomogenizedSand/)从离散尺度提取连续模型所需信息 |

**黏结颗粒与断裂**　[Implicit Bonded Discrete Element Method](https://cg.cs.tsinghua.edu.cn/papers/TOG-2025-discrete-Element.pdf)在离散颗粒间引入可断连接，并用流形优化求解含旋转的隐式步进。干砂的摩擦屈服、黏结材料的断键和弹性体裂纹扩展分别需要不同的材料参数与验证实验。

### 代表算例

堆积角用于表征稳定堆积，柱体坍塌用于比较流动距离和前沿速度，加载与卸载循环用于区分可恢复形变和塑性历史。只比较最终形状很难分离摩擦、数值耗散与材料硬化的影响。

大刚度条件下的速度与应力混合离散见[材料点法（MPM）](#材料点法mpm)。饱和与非饱和混合材料中的多相作用见[多物理场耦合与相变](coupling.md#多物理场耦合与相变)。

实现　[Taichi MPM](https://github.com/yuanming-hu/taichi_mpm) · [Ziran](https://github.com/penn-graphics-research/ziran2019) · [Newton](https://github.com/newton-physics/newton) · [传递规则](fluids.md#粒子与网格传递)

**相关研究者**　[Alexey Stomakhin](people.md#p-stomakhin-alexey)

**团队**　[Disney Animation Research](people.md#g-disney)
