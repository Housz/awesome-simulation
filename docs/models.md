# 物理建模、空间离散与验证

[首页](../README.md) · [研究地图](../README.md#研究地图) · [资源索引](../README.md#资源索引) · [研究者与团队](people.md)

- **[物理建模与几何表示](#物理建模与几何表示)**　[运动与材料](#运动与材料) · [几何与状态表示](#几何与状态表示) · [网格生成与离散几何](#网格生成与离散几何) · [网格离散](#网格离散) · [压力投影与输运](#压力投影与输运)
- **[精度、稳定性与计算性能](#精度稳定性与计算性能)**　[误差分解](#误差分解) · [典型权衡](#典型权衡) · [数值正确性与感知](#数值正确性与感知) · [可复现实验](#可复现实验)

## 物理建模与几何表示

初始条件、边界条件、运动方程和材料关系共同确定正向问题。离散化指定计算机能够表示的有限维状态。

**相关研究者**　[Wojtek Palubicki](people.md#p-palubicki-wojtek) · [Przemysław Prusinkiewicz](people.md#p-prusinkiewicz-przemysaw) · [Demetri Terzopoulos](people.md#p-terzopoulos-demetri) · [Andrew Witkin](people.md#p-witkin-andrew)

### 运动与材料

| 层次 | 主要内容 | 代表资料 |
| --- | --- | --- |
| 离散力学 | 质点、弹簧、约束与广义坐标 | [Witkin 与 Baraff](https://www.cs.cmu.edu/~baraff/sigcourse/index.html)、[约束讲义](https://www.cs.cmu.edu/~baraff/pbm/constraints.pdf) |
| 刚体与关节 | 牛顿–欧拉方程、惯性和关节运动子空间 | [刚体与多体](rigid.md) |
| 连续固体 | 形变梯度、守恒律、应力与储能函数 | [三维固体教程](https://viterbi-web.usc.edu/~jbarbic/femdefo/)、[可变形固体](solids.md#可变形固体断裂与切割) |
| 薄结构 | 从体积材料约化到中面、中线和截面方向 | [布料、薄壳、杆与毛发](cloth.md) |
| 连续流体 | 质量守恒、动量输运、黏性、压力约束 | [网格流体教程](https://www.cs.ubc.ca/~rbridson/fluidsimulation/)、[流体方程与表示](fluids.md#方程与表示) |

弹性响应由当前形变决定。塑性需要记录不可恢复的历史状态。黏性与变形速率相关。准静态近似忽略惯性项，适用性取决于加载时标与系统固有时标。

### 几何与状态表示

欧拉描述固定空间位置上的场。拉格朗日描述追踪同一材料点。网格和粒子是数据表示，均可以参与混合算法。材料坐标中的有限元网格可随物体运动，MPM 的背景网格则可在每步重建。

实体内部、材料边界和碰撞几何可以采用不同表示。例如四面体网格负责体积变形，边界三角形参与接触测试，细化后的表面仅用于显示。三者之间需要位置、速度与力的一致映射。

**相关研究者**　[Fernando de Goes](people.md#p-de-goes-fernando) · [Alec Jacobson](people.md#p-jacobson-alec) · [Tae-Yong Kim](people.md#p-kim-tae-yong) · [Jarek Rossignac](people.md#p-rossignac-jarek) · [Camille Schreck](people.md#p-schreck-camille)

### 网格生成与离散几何

| 环节 | 代表工作 | 模拟中的影响 |
| --- | --- | --- |
| 体网格生成 | [Isosurface Stuffing](https://people.eecs.berkeley.edu/~sequin/CS285/PAPERS/SIGGRAPH_07/057-labelle_IsoSurfStuffing.pdf)、[Tetrahedral Meshing in the Wild](https://www.cs.toronto.edu/~jacobson/images/tetrahedral-meshing-in-the-wild-siggraph-2018-compressed-hu-et-al.pdf) | 边界逼近、单元畸变、最小角与条件数 |
| 离散算子 | [离散微分几何](https://www.cs.cmu.edu/~kmcrane/Projects/DGPDEC/index.html)、[多面体离散比较](https://courant.nyu.edu/gcl/papers/2026-polytopal.pdf) | 面积与体积权重、离散梯度和散度、曲面流与扩散 |
| 嵌入和变形 | [有界双调和权重](https://www.research-collection.ethz.ch/entities/publication/dca89378-4fa3-40ff-9e58-5b9dd3c240a0)、[基于标架的弹性模型](https://www.cs.ubc.ca/paper/frame-based-elastic-models) | 控制自由度、形状表达能力和力的回传 |
| 运动边界 | [薄障碍和窄间隙](https://cs.uwaterloo.ca/~c2batty/papers/Azevedo2016.pdf)、[显式界面跟踪](https://profs.etsmtl.ca/epaquette/research/Papers/Dagenais.2017/) | 流体通道的连通性、无穿透条件和体积漂移 |

**相关研究者**　[Mirela Ben-Chen](people.md#p-ben-chen-mirela) · [Mario Botsch](people.md#p-botsch-mario) · [Nuttapong Chentanez](people.md#p-chentanez-nuttapong) · [Keenan Crane](people.md#p-crane-keenan) · [Mathieu Desbrun](people.md#p-desbrun-mathieu) · [Xifeng Gao](people.md#p-gao-xifeng) · [Eitan Grinspun](people.md#p-grinspun-eitan) · [刘利刚 Ligang Liu](people.md#p-liu-ligang) · [Éric Paquette](people.md#p-paquette-eric) · [Mark Pauly](people.md#p-pauly-mark) · [Ulrich Pinkall](people.md#p-pinkall-ulrich) · [Peter Schröder](people.md#p-schroder-peter) · [Jonathan Richard Shewchuk](people.md#p-shewchuk-jonathan)

**团队**　[Columbia Computer Graphics Group](people.md#g-columbia) · [Toronto Dynamic Graphics Project](people.md#g-toronto)

### 网格离散

- **有限差分**　直接近似空间导数。MAC 交错网格将压力置于单元中心，将速度法向分量置于面上。
- **有限体积**　由控制体的积分守恒式构造面通量。相邻单元共用的内部通量应抵消。
- **有限元**　通过弱形式或离散能量和基函数构造残差。规则网格与非结构网格均可使用。
- **格子玻尔兹曼方法**　更新离散速度方向的分布函数，通过碰撞和迁移恢复宏观量。[气液沙混合模拟](https://s2026.conference-schedule.org/presentation/?id=papers_297&sess=sess108)展示与 MPM 的耦合。

**相关研究者**　[Jonathan M. Cohen](people.md#p-cohen-jonathan) · [Takashi Kanai](people.md#p-kanai-takashi) · [Doyub Kim](people.md#p-kim-doyub) · [Chenfeng Li](people.md#p-li-chenfeng) · [Wei Li](people.md#p-li-wei) · [刘晓培 Xiaopei Liu](people.md#p-liu-xiaopei) · [Ken Museth](people.md#p-museth-ken) · [Eftychios Sifakis](people.md#p-sifakis-eftychios) · [Ye Zhao](people.md#p-zhao-ye)

### 压力投影与输运

对常密度不可压缩流，设 $D$、$G$ 分别为离散散度和梯度，预测速度为 $u^*$。投影满足 $u^{n+1}=u^*-\Delta t\,Gp/\rho$ 和 $Du^{n+1}=0$，因此压力方程为 $DGp=(\rho/\Delta t)Du^*$。在纯 Neumann 边界下需处理压力常数零空间与净通量相容性。

[Stable Fluids](https://graphics.stanford.edu/courses/cs448-01-spring/papers/stam.pdf)分开处理回溯输运和投影，[FlowFixer](https://diglib.eg.org/items/e446fc6e-73e7-4808-b5da-918c049dacc0)对输运误差进行补偿。[Monte Carlo Fluid Simulation](https://cs.uwaterloo.ca/~thachisu/mcfluid.pdf)通过随机采样处理流体数值问题，评测需报告估计方差。[LBM 课程（2026）](https://s2026.conference-schedule.org/presentation/?id=gensub_311&sess=sess192)从离散速度分布与碰撞算子出发，[局部加密 LBM](https://researchconnect.stonybrook.edu/en/publications/flow-simulation-with-locally-refined-lbm/)涉及跨分辨率传递。

**实现**　[libigl](https://libigl.github.io/)提供网格与几何算子，[PolyFEM](https://github.com/polyfem/polyfem)提供有限元离散，[Jet](https://github.com/doyubkim/fluid-engine-dev)和[Mantaflow](https://github.com/thunil/mantaflow)可对照压力与输运流程。

关联　[压力投影与边界](fluids.md#压力投影与边界) · [界面、边界与拓扑变化](coupling.md#界面边界与拓扑变化) · [有限元法（FEM）](solids.md#有限元法fem) · [光滑粒子流体动力学（SPH）](sph.md) · [材料点法（MPM）](mpm.md#材料点法mpm)

**相关研究者**　[Toshiya Hachisuka](people.md#p-hachisuka-toshiya) · [Byungmoon Kim](people.md#p-kim-byungmoon) · [Jarek Rossignac](people.md#p-rossignac-jarek) · [Andrew Selle](people.md#p-selle-andrew)

## 精度、稳定性与计算性能

模拟质量包含模型与观测的符合程度、数值解与所选模型的接近程度、几何可行性以及特定任务的视觉效果。各项结论依赖不同证据。

**相关研究者**　[Mario Botsch](people.md#p-botsch-mario) · [Teseo Schneider](people.md#p-schneider-teseo)

### 误差分解

| 来源 | 控制变量 | 检查指标 |
| --- | --- | --- |
| 模型与本构 | 保持离散精度，改变材料或边界模型 | 独立实验下的力、位移、衰减率 |
| 空间近似 | 固定模型，依次加密网格或增加采样 | 收敛趋势、体积、弯曲形态、锁定 |
| 时间离散 | 固定空间离散，减小时间步 | 相位、振幅、能量和长期漂移 |
| 迭代求解 | 固定离散系统，收紧容差 | 残差、约束违背及解的变化 |
| 几何查询 | 对照高精度或已知答案的几何算例 | 漏检、误报、最小距离 |
| 视觉与交互 | 固定相机、渲染和交互任务 | 可见细节、首帧延迟、稳定帧时间 |

### 典型权衡

[隐式积分](integration.md#时间积分与稳定性)可缓解部分刚度带来的稳定性限制，同时增加每步求解成本和时间耗散。[长程输运](fluids.md#流映射flow-maps)减少重复插值，但需要维护轨迹或映射。[模型降阶](solvers.md#降阶自适应与并行计算)减少自由度，同时限制可表示的形变范围。

性能比较以相同物理时间、相近误差和同类硬件为基础。固定帧预算的交互任务还需对比误差随时间预算的变化。迭代次数、单次迭代时间与端到端耗时须分别列出。

### 数值正确性与感知

[多面体离散基准](https://courant.nyu.edu/gcl/papers/2026-polytopal.pdf)侧重误差、网格质量与成本。[碰撞感知实验](https://www.cs.cmu.edu/~psar/info/apgv08_scenario.pdf)考察场景对观察者判断的影响。前者需要参考解和收敛指标，后者需要控制呈现条件、观察任务与样本差异。动画主观可信度无法替代守恒、穿透或材料标定检查。

### 可复现实验

[CCD 基准](https://continuous-collision-detection.github.io/tight_inclusion/)适合验证几何查询。[Better Bending](https://s2026.conference-schedule.org/presentation/?id=papers_1148&sess=sess102)包含离散弯曲模型分析与验证。[图形学代码复现记录](https://replicability.graphics/)用于核对软件构建环境。算例与记录要素见[编程与论文复现](guide.md#编程与论文复现)。
