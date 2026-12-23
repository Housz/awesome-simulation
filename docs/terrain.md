# 地形演化与植被动力学

[首页](../README.md) · [研究地图](../README.md#研究地图) · [资源索引](../README.md#资源索引) · [研究者与团队](people.md)

[地貌演化](#地貌演化) · [生长与风致运动](#生长与风致运动) · [实现与对照实验](#实现与对照实验)

地形演化以高度、沉积物、基岩和水系为主要状态。植被模拟还需要枝干拓扑、生长方向及环境载荷。地貌形成、植物发育与阵风响应常覆盖相差数个数量级的时间尺度。

**相关研究者**　[Bedřich Beneš](people.md#p-benes-bedrich) · [Guillaume Cordonnier](people.md#p-cordonnier-guillaume)

## 地貌演化

| 过程 | 主要表示 | 代表文献与适用条件 |
| --- | --- | --- |
| 水力侵蚀 | 高度场、水深、泥沙侵蚀与沉积 | Beneš 等 · [Physically-Based Hydraulic Erosion](https://www.cs.purdue.edu/cgvlab/www/publications/Benes06SCCG/)，局部水流与地形反馈 |
| 冰川塑形 | 地表、冰体与长期物质迁移 | Cordonnier 等 · [Forming Terrains by Glacial Erosion](https://www.cs.purdue.edu/cgvlab/www/publications/Cordonnier_2023_ToG/)，冰川地貌形成 |
| 多尺度地貌 | 排水关系、地形特征、侵蚀过程和艺术控制 | [A Review of Digital Terrain Modeling](https://diglib.eg.org/items/47f03175-46e8-44e8-94ef-663bef354d1c)，比较过程模拟、程序建模与交互编辑 |

降雨和出流给出水量边界，侵蚀与沉积在地面和悬沙之间交换物质。若采用高程变化估算质量，还需注明网格面积、材料密度和孔隙率。单层高度场难以表示洞穴、悬挑和重叠表面。流向图适合长期汇流与地貌演化，暂态积水和惯性效应则需要水动力模型。

[Stochastic Geomorphological Transport（2026）](https://erosiv.studio/publications/stochastic-geomorphological-transport)以随机方式描述侵蚀物的搬运，并考虑运动过程中的动量。与基于局部坡度的更新比较时，除河网形态外，还可比较搬运距离分布、堆积位置和边界流失量。

**相关研究者**　[Bedřich Beneš](people.md#p-benes-bedrich) · [Guillaume Cordonnier](people.md#p-cordonnier-guillaume)

## 生长与风致运动

| 关注点 | 代表方法 | 可验证的输出 |
| --- | --- | --- |
| 拓扑发育 | Prusinkiewicz 等 · [基于发育过程的植物模型](https://algorithmicbotany.org/papers/developmental.sig1988.pdf)，[Algorithmic Botany](https://algorithmicbotany.org/papers/) | 节间、分枝层级与发育顺序 |
| 空间竞争 | Palubicki 等 · [Self-Organizing Tree Models](https://wp.faculty.wmi.amu.edu.pl/Self.html) | 冠层密度、枝条占据与光照响应 |
| 应力与形态 | Pirk 等 · [Windy Trees](https://storage.googleapis.com/pirk.io/papers/Pirk.etal-2014-WindyTrees.pdf) | 风载、弯曲应力与受载树形 |
| 大规模运动 | [Simulation Levels of Detail for Plant Motion](https://diglib.eg.org/items/dc5c410b-1613-406e-98d3-062f934cf0e1)、[GPU 风动画](https://developer.nvidia.com/gpugems/gpugems3/part-i-geometry/chapter-6-gpu-generated-procedural-wind-animations-trees) | 摆动频谱、层次切换、每帧成本 |
| 火与环境 | [Fire in Paradise](https://wp.faculty.wmi.amu.edu.pl/papers/Haedrich.etal-2021-Wildfires.pdf)、[Flamescapes（2026）](https://helgewrede.github.io/flamescapes/) | 火线传播、燃料分布与地表条件 |

分枝骨架可由离散杆或关节系统驱动。杆的弯曲和扭转取决于截面、长度和材料参数，叶片与枝条还承受风阻。程序式风场可控制相位与振幅，预测载荷或破坏时还需计算实际受力。

**相关研究者**　[John Keyser](people.md#p-keyser-john) · [Dominik L. Michels](people.md#p-michels-dominik) · [Wojtek Palubicki](people.md#p-palubicki-wojtek) · [Sören Pirk](people.md#p-pirk-soren) · [Przemysław Prusinkiewicz](people.md#p-prusinkiewicz-przemysaw)

## 实现与对照实验

- [Fastscape](https://github.com/fastscape-lem/fastscape)提供地貌演化模型。固定抬升和边界条件，比较不同分辨率下的河网、坡度分布、总剥蚀量和沉积物输出。
- [OpenAlea L-Py](https://github.com/openalea/lpy)支持 L 系统建模。固定发育规则和随机种子，比较资源竞争与分枝角对冠层的影响。
- [DisMech](https://github.com/structurescomp/dismech-rods)可用于独立测试弹性杆。单枝静载检验挠度，释放后的振动检验固有频率和阻尼，树冠运动还应检查分枝间相位关系。

相关专题　[杆模型](cloth.md#杆与毛发) · [燃烧](fluids.md#烟雾与燃烧) · [多物理场](coupling.md#多物理场耦合与相变) · [多尺度计算](solvers.md#降阶自适应与并行计算)
