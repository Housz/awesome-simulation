# 碰撞、接触与摩擦

[首页](../README.md) · [研究地图](../README.md#研究地图) · [资源索引](../README.md#资源索引) · [研究者与团队](people.md)

- **[碰撞检测与接触响应](#碰撞检测与接触响应)**　[几何检测](#几何检测) · [响应模型](#响应模型) · [多接触与初始相交](#多接触与初始相交) · [摩擦与验证](#摩擦与验证)
- **[增量势接触（IPC）](#增量势接触ipc)**　[计算环节](#计算环节) · [文献与实现](#文献与实现) · [接触势与梯度](#接触势与梯度) · [评价](#评价)

## 碰撞检测与接触响应

碰撞检测给出候选几何对与接触时刻。接触模型规定允许的相对运动、力或冲量。数值求解器在离散时间内近似满足这些关系。三个环节的误差应分别记录。

### 几何检测

宽阶段使用包围体、层次结构或空间哈希剔除无关几何对。窄阶段执行具体图元测试。离散检测只检查指定时刻，连续碰撞检测（CCD）还检查给定运动插值覆盖的时间区间。

- [Collision Detection for Deformable Objects](https://diglib.eg.org/items/120c9eda-8557-4563-b6df-5e3fa976a3e1)综述包围体层次、空间划分与距离场。
- [Tight Inclusion 与 CCD 基准](https://continuous-collision-detection.github.io/tight_inclusion/)提供近退化几何下的保守检测与对比数据。漏检、误报、容差和查询时间分别统计。
- [薄结构](cloth.md)需要区分中面距离、物理厚度、邻接排除与自接触。刚体旋转路径的连续检测涉及与线性顶点轨迹不同的假设。

**相关研究者**　[Zachary Ferguson](people.md#p-ferguson-zachary) · [Young J. Kim](people.md#p-kim-young) · [Ming C. Lin](people.md#p-lin-ming) · [Dinesh Manocha](people.md#p-manocha-dinesh) · [唐敏 Min Tang](people.md#p-tang-min) · [Matthias Teschner](people.md#p-teschner-matthias)

### 响应模型

| 表述 | 典型变量 | 代表方法与适用条件 |
| --- | --- | --- |
| 瞬时冲击 | 法向冲量、恢复系数 | [冲量动力学](https://www2.eecs.berkeley.edu/Pubs/TechRpts/1996/7978.html)，碰撞前后的速度跳变 |
| 持续接触 | 间隙、法向力或离散冲量 | [刚体接触力](https://www.cs.cmu.edu/~baraff/papers/sig94.pdf)、[隐式时间步进](https://www.cse.lehigh.edu/~trink/Papers/STicra00.pdf)，需区分位置、速度与加速度层级 |
| 柔顺接触 | 穿入量或约束违背、刚度、阻尼 | 罚力或柔顺约束允许有限变形，高刚度影响时间步与条件数 |
| 位置修正 | 位置、姿态、乘子 | [PBD 与 XPBD](integration.md#约束投影与优化框架)，关注投影顺序、柔度及子步 |
| 严格可行路径 | 距离势垒或显式不等式、可行步长 | [IPC 与无势垒路线](#增量势接触ipc)，需检查初态、几何轨迹和求解容差 |

### 多接触与初始相交

[Untangling Cloth（2003）](https://graphics.pixar.com/library/UntanglingCloth/paper.pdf)研究已有相交下的布料解缠。[Robust Treatment of Simultaneous Collisions（2008）](https://www.cs.columbia.edu/cg/RTSC/)处理多个碰撞相互影响的情形。[Asynchronous Contact Mechanics（2009）](https://www.cs.columbia.edu/cg/ACM/)采用异步积分与接触势的分层处理。依赖无交初态的方法还需要单独的初始几何检查。

[刚体 CCD](https://graphics.ewha.ac.kr/projects/details/fast/FAST.pdf)针对给定的刚体运动路径。[布料解缠](https://doi.org/10.1109/TVCG.2020.3039566)和[S4R（2026）](https://frank-zy-dou.github.io/projects/S4R/index.html)分别在布面与刚体配置空间中消解已有相交。评价初态修复需要同时报告残余相交、偏离原位姿的程度，以及是否引入新的相交。

**相关研究者**　[Hyeong-Seok Ko](people.md#p-ko-hyeong-seok)

### 摩擦与验证

库仑模型以法向作用量限定切向作用量。静摩擦允许在摩擦锥内维持黏着，滑动时切向力反抗相对运动。摩擦锥线性化、正则化和接触法向更新均可改变黏滑转换。

评价场景包括斜面起滑、静止堆叠、高速薄片与多层布料。主要指标为最小间距、接触冲量、起滑角、残余速度和单位物理时间成本。

综述与实现　[SIGGRAPH 接触与摩擦课程](https://siggraphcontact.github.io/) · [接触模型比较研究](https://arxiv.org/abs/2304.06372) · [IPC Toolkit](https://github.com/ipc-sim/ipc-toolkit) · [互补求解与迭代](solvers.md#数值求解与优化)

**相关研究者**　[Sheldon Andrews](people.md#p-andrews-sheldon) · [Florence Bertails-Descoubes](people.md#p-bertails-descoubes-florence) · [Kenny Erleben](people.md#p-erleben-kenny) · [Danny M. Kaufman](people.md#p-kaufman-danny) · [Egor Larionov](people.md#p-larionov-egor) · [Miguel A. Otaduy](people.md#p-otaduy-miguel) · [Jeff Trinkle](people.md#p-trinkle-jeff) · [Stephanie Wang](people.md#p-wang-stephanie)

## 增量势接触（IPC）

IPC 将障碍势、隐式时间推进、可行步长与非线性优化结合。研究目标是在大形变和密集接触条件下保持几何可行性。IPC 可与有限元、薄壳或刚体表示组合。

**相关研究者**　[Zachary Ferguson](people.md#p-ferguson-zachary) · [Danny M. Kaufman](people.md#p-kaufman-danny) · [Timothy Langlois](people.md#p-langlois-timothy) · [李旻辰 Minchen Li](people.md#p-li-minchen) · [Daniele Panozzo](people.md#p-panozzo-daniele) · [Denis Zorin](people.md#p-zorin-denis)

**团队**　[Carnegie Mellon Graphics](people.md#g-cmu)

### 计算环节

| 环节 | 作用 | 边界条件 |
| --- | --- | --- |
| 接触候选 | 识别进入激活范围的图元 | 厚度、邻接关系和运动包围体影响候选集合 |
| 距离势垒 | 使逼近不可行边界的代价增大 | 势垒参数影响刚度、条件数和近接触行为 |
| 可行步长 | 通过 CCD 及必要的单元检查限制搜索方向上的移动 | 依赖初值、运动插值及几何查询的保守性 |
| 摩擦与迭代 | 处理切向耗散、法向信息更新与非线性收敛 | 与静摩擦精度、滑移正则化及停止条件相关 |

### 文献与实现

| 工作 | 研究重点 |
| --- | --- |
| Li 等（2020）· [Incremental Potential Contact](https://ipc-sim.github.io/) | 大形变弹性体的可行时间步与接触优化 |
| [Codimensional IPC（2021）](https://ipc-sim.github.io/C-IPC/) | 曲线、薄面与体积混合接触，涉及厚度和自接触 |
| [Intersection-free Rigid Body Dynamics（2021）](https://ipc-sim.github.io/rigid-ipc/) | 刚体位姿与旋转轨迹的碰撞处理 |
| [GIPC（2024）](https://hku-cg.github.io/publication/gipc-2024/) | 势垒能量的 Gauss–Newton 近似与 GPU 实现 |
| [Robust and Efficient Penetration-Free Elastodynamics without Barriers（2026）](https://simulation-intelligence.github.io/barrier-free/) | 以显式非穿透约束处理接触，为势垒路线提供对照 |

[IPC 原始实现](https://github.com/ipc-sim/IPC) · [IPC Toolkit](https://github.com/ipc-sim/ipc-toolkit) · [Rigid IPC](https://github.com/ipc-sim/rigid-ipc) · [GPU IPC](https://github.com/KemengHuang/GPU_IPC)

### 接触势与梯度

[光滑弹性体的摩擦接触](https://elrnv.com/projects/frictional-contact-on-smooth-elastic-solids/)讨论接触几何和摩擦。[Extremum Sum Proximity Potential（2026）](https://courant.nyu.edu/gcl/papers/2026-esp.pdf)以距离函数的临界值构造可微邻近势。几何势的可微性、离散轨迹的无交条件和接触切换处的轨迹导数分别依赖不同假设。[接触梯度分析](https://proceedings.mlr.press/v211/zhong23a.html)说明法向变化也会改变反向传播结果。

**基准组合**　使用[几何查询集](https://continuous-collision-detection.github.io/tight_inclusion/)独立验证 CCD，再在[IPC Toolkit](https://github.com/ipc-sim/ipc-toolkit)中检查势能与梯度。刚体场景可用[Rigid IPC](https://github.com/ipc-sim/rigid-ipc)对照旋转插值，布料场景可用[C-IPC](https://ipc-sim.github.io/C-IPC/)对照有限厚度及应变限制。

### 评价

几何无穿透、材料无翻转、非线性残差与库仑摩擦精度是不同性质。应分别报告最小距离、单元行列式、迭代停止条件和黏滑变化。碰撞工具库提供几何与接触算子，完整时间积分还需要材料模型和求解流程。

关联　[碰撞检测与接触响应](#碰撞检测与接触响应) · [布料、薄壳、杆与毛发](cloth.md) · [时间积分与稳定性](integration.md#时间积分与稳定性) · [数值求解与优化](solvers.md#数值求解与优化)
