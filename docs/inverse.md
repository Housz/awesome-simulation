# 反问题与可微模拟

[首页](../README.md) · [研究地图](../README.md#研究地图) · [资源索引](../README.md#资源索引) · [研究者与团队](people.md)

- **[控制、设计与反问题](#控制设计与反问题)**　[参数化与观测](#参数化与观测) · [辨识与验证](#辨识与验证) · [求解路径](#求解路径)
- **[可微模拟](#可微模拟)**　[导数对象](#导数对象) · [代表路线](#代表路线) · [残差、轨迹与事件](#残差轨迹与事件) · [梯度检验](#梯度检验)

## 控制、设计与反问题

给定模型和输入，正向模拟输出状态轨迹。反问题通过观测或设计目标约束未知量。优化变量可以是初始条件、材料、几何、外力或控制序列。

| 任务 | 未知量与目标 | 代表研究 |
| --- | --- | --- |
| 动画控制 | 调整外力或源项，使指定时刻的密度场接近关键帧 | Treuille 等 · [Keyframe Control of Smoke Simulations（2003）](https://grail.cs.washington.edu/projects/smokeControl/) |
| [流体控制](fluids.md#运动控制与编辑) | 从长时间序列的目标误差反推控制输入 | McNamara 等 · [Fluid Control Using the Adjoint Method（2004）](https://grail.cs.washington.edu/wp-content/uploads/2015/08/mcnamara-2004-fcu.pdf) |
| 材料辨识 | 用测量数据标定方向相关的拉伸与弯曲响应 | [织物测量与拟合](learning.md#材料与本构) |
| 逆向设计 | 寻找使裙摆达到目标张角的布料参数 | [DiffCloth（2022）](https://people.csail.mit.edu/liyifei/publication/diffcloth/) |
| 交互创作 | 将混合、输运与用户指定的局部操作结合 | [Mixwell（2026）](https://dougjam.github.io/mixwell-2026/)、[制作流程](https://www.disneyanimation.com/process/simulation/) |

**相关研究者**　[Timothy Langlois](people.md#p-langlois-timothy)

### 参数化与观测

设离散模拟满足 $F(x,p)=0$，观测模型为 $H(x)$，未知量为 $p$。常见目标是最小化观测残差与正则项之和 $\lVert H(x)-y\rVert^2+\lambda R(p)$。状态误差、观测误差及模型不完备性都可能被吸收到材料参数中。

- **几何与材料**　[驱动变形角色的计算设计](https://studios.disneyresearch.com/2013/07/21/computational-design-of-actuated-deformable-characters/)和[磁弹性薄壳](https://binwangbfa.github.io/publication/sig22_magneticthinshell/)联合考虑几何、材料和目标变形。[织物实测](https://wanghmin.github.io/publication/wang-2011-dde/)与[神经本构](https://proceedings.mlr.press/v202/ma23a.html)分别使用有限参数模型和函数近似。
- **交互控制**　[刚体运动编辑](https://grail.cs.washington.edu/wp-content/uploads/2015/08/popovic-2000-imo.pdf)利用碰撞事件对轨迹的影响。[几何势控制](https://onlinelibrary.wiley.com/doi/10.1002/cav.17)与[烟雾引导](https://diglib.eg.org/server/api/core/bitstreams/30ddf509-7ae8-41d4-808e-94a3245d3142/content)通过不同空间尺度施加流体目标。
- **跨模态观测**　[烟雾重建](https://rachelcmy.github.io/pinf_smoke/data/paper.pdf)从图像约束密度和运动。[DiffImpact](https://graphics.stanford.edu/~djames/publication/diffimpact-differentiable-rendering-and-identification-of-impact-sounds/)将声学误差传播到接触与材料参数。比较时需要保留相机、光照或收音模型。

### 辨识与验证

相近的轮廓可能来自不同的刚度、密度、阻尼或边界条件。辨识实验需说明可观测量、参数范围和正则化。用于估计的动作与用于验证的动作应分开。

控制允许外力主动改变运动。材料辨识要求估计结果能在独立条件下预测物理响应。逆向设计则主要评价目标达成、约束满足和对扰动的敏感性。

[Fluid Control with Localized Spacetime Windows（2026）](https://arxiv.org/abs/2511.15189)通过局部时空窗口求解流体控制问题。窗口长度影响远距离影响能否传回控制变量，适合与[全轨迹伴随控制](https://grail.cs.washington.edu/wp-content/uploads/2015/08/mcnamara-2004-fcu.pdf)对照目标残差、优化成本和峰值内存。

**相关研究者**　[Stelian Coros](people.md#p-coros-stelian) · [杜韬 Tao Du](people.md#p-du-tao) · [Christian Hafner](people.md#p-hafner-christian) · [李一飞 Yifei Li](people.md#p-li-yifei) · [Melina Skouras](people.md#p-skouras-melina) · [Bernhard Thomaszewski](people.md#p-thomaszewski-bernhard) · [Nobuyuki Umetani](people.md#p-umetani-nobuyuki) · [Bin Wang](people.md#p-wang-bin)

### 求解路径

[可微模拟](#可微模拟)提供梯度计算手段。接触切换、断裂等离散事件会影响梯度的连续性。可选路线还包括无导数搜索和代理模型。[材料测量](https://wanghmin.github.io/publication/wang-2011-dde/)与[神经本构](https://proceedings.mlr.press/v202/ma23a.html)提供两种不同的参数化。

**相关研究者**　[Chang-Hun Kim](people.md#p-kim-chang-hun) · [C. Karen Liu](people.md#p-liu-karen) · [刘利斌 Libin Liu](people.md#p-liu-libin) · [Zherong Pan](people.md#p-pan-zherong) · [Xue Bin (Jason) Peng](people.md#p-peng-xuebin) · [Zoran Popović](people.md#p-popovic-zoran) · [Michiel van de Panne](people.md#p-van-de-panne-michiel) · [Enhua Wu](people.md#p-wu-enhua)

**团队**　[The Movement Lab · Stanford](people.md#g-movement)

## 可微模拟

可微模拟研究输出或目标量对输入、初态和物理参数的导数。导数可用于材料辨识、运动控制、设计优化和学习。实现可基于解析导数、自动微分或隐式微分。

**相关研究者**　[杜韬 Tao Du](people.md#p-du-tao) · [胡渊鸣 Yuanming Hu](people.md#p-hu-yuanming) · [李一飞 Yifei Li](people.md#p-li-yifei) · [Pingchuan Ma](people.md#p-ma-pingchuan) · [Teseo Schneider](people.md#p-schneider-teseo) · [Shinjiro Sueda](people.md#p-sueda-shinjiro) · [Kiwon Um](people.md#p-um-kiwon) · [王笑琨 Xiaokun Wang](people.md#p-wang-xiaokun) · [Rene Winchenbach](people.md#p-winchenbach-rene)

### 导数对象

设一个时间步满足 $R(x_{n+1},x_n,\theta)=0$。在局部光滑、状态雅可比可逆且当前状态固定时，下一状态对参数的偏导满足

$$
R_{x_{n+1}}\frac{\partial x_{n+1}}{\partial\theta}=-R_\theta .
$$

多步模拟的总导数还包括先前状态的参数依赖。直接对固定次数迭代求导得到具体程序的导数。隐式微分基于离散方程的局部解，前向求解误差会影响二者的一致性。

### 代表路线

| 工作 | 导数与应用 |
| --- | --- |
| [Fluid Control Using the Adjoint Method（2004）](https://grail.cs.washington.edu/wp-content/uploads/2015/08/mcnamara-2004-fcu.pdf) | 沿时间反传控制目标对流体输入的敏感性 |
| [ChainQueen](https://yuanming.taichi.graphics/publication/2019-chainqueenthesis/)、[DiffTaichi（2020）](https://yuanming.taichi.graphics/publication/2020-difftaichi/) | 可微材料点模拟及模拟程序的源代码变换 |
| [DiffPD](https://diffpd.csail.mit.edu/) | 利用投影动力学结构加快隐式弹性模拟的反向计算 |
| [DiffCloth](https://people.csail.mit.edu/liyifei/publication/diffcloth/)、[接触形变的可微求解](https://huangzizhou.github.io/research/diffipc.html) | 处理接触和摩擦下的导数、材料与形状优化 |
| [接触梯度分析（2023）](https://proceedings.mlr.press/v211/zhong23a.html) | 区分碰撞时刻变化与离散碰撞响应对导数的贡献 |
| [SIGGRAPH 2026 专题研讨会](https://dpgai.github.io/SIGGRAPH2026/) | 可微物理在图形学、设计与学习中的研究议题，属于研讨会资料 |

### 残差、轨迹与事件

若单步残差的状态雅可比 $F_x$ 可逆，局部敏感度满足 $F_x x_p=-F_p$。标量目标涉及大量参数时，可先解转置系统，再将伴随量传回参数。多步反向传播还要处理状态存储、重算和时间累积误差。

[Zhong 等（2023）](https://proceedings.mlr.press/v211/zhong23a.html)分析接触法向变化与碰撞时刻对梯度的影响。固定接触集合、平滑摩擦或展开有限次求解得到的导数可能针对不同的离散问题。对比[DiffPD](https://diffpd.csail.mit.edu/)、[DiffCloth](https://people.csail.mit.edu/liyifei/publication/diffcloth/)与[可微接触](https://huangzizhou.github.io/research/diffipc.html)时需报告前向可行性、反向残差和目标下降，而非仅报告迭代次数。

### 梯度检验

方向导数与中心差分应在一组扰动幅度下比较。接触集改变、干摩擦黏滑切换和拓扑变化可能造成不可微点。平滑近似对应修改后的模型，需同时评估正向物理偏差与反向优化效果。

实现　[DiffTaichi](https://github.com/taichi-dev/difftaichi) · [DiffPD](https://github.com/mit-gfx/diff_pd_public) · [PolyFEM](https://github.com/polyfem/polyfem)

关联　[可微流体与优化](fluids.md#可微流体与优化) · [控制、设计与反问题](#控制设计与反问题) · [增量势接触（IPC）](contact.md#增量势接触ipc) · [数据驱动与学习型模拟](learning.md)
