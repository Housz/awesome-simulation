# Characters and biological motion

[中文](../characters.md) · [Home](../../README_EN.md) · [Research map](../../README_EN.md#research-map) · [Problem index](#problem-index) · [Surveys](#surveys) · [Courses and implementations](#courses-and-implementations) · [Motion data and benchmarks](#motion-data-and-benchmarks) · [Researchers and groups](people.md)

[Dynamics and policy roles](#dynamics-and-policy-roles) · [Dynamics and control](#dynamics-and-control) · [Motion representation and physics-based imitation](#motion-representation-and-physics-based-imitation) · [Manipulation and interaction](#manipulation-and-interaction) · [Soft tissue and biomimetics](#soft-tissue-and-biomimetics) · [Animals, soft bodies and crowds](#animals-soft-bodies-and-crowds) · [Evaluating motion and control](#evaluating-motion-and-control) · [Implementations and controlled experiments](#implementations-and-controlled-experiments)

## Problem index

| Systems and tasks | Methods |
| --- | --- |
| Skeletons, actuation, contact, objectives, and feedback | [States and controls](#states-and-controls) · [Skeletons, actuation and reactions](#skeletons-actuation-and-reactions) |
| Gaits, balance, impact recovery, and contact planning | [Feedback and gait](#feedback-and-gait) · [Trajectory optimization and inverse control](#trajectory-optimization-and-inverse-control) · [Task space and online planning](#task-space-and-online-planning) |
| Data sources, imitation policies, skill libraries, and generalization | [Motion data and reference generation](#motion-data-and-reference-generation) · [Reinforcement learning and motion tracking](#reinforcement-learning-and-motion-tracking) · [Motion priors and skill composition](#motion-priors-and-skill-composition) |
| Climbing, hand–object interaction, two-person motion, and physical robots | [End-effector contact and manipulation](#end-effector-contact-and-manipulation) · [Interpersonal interaction and retargeting](#interpersonal-interaction-and-retargeting) |
| Tendons, muscles, skin, facial tissue, and motion identification | [Muscles and tendons](#muscles-and-tendons) · [Motor control and inverse musculoskeletal modeling](#motor-control-and-inverse-musculoskeletal-modeling) · [Volumetric tissue and skin](#volumetric-tissue-and-skin) · [Faces, eyes and hands](#faces-eyes-and-hands) |
| Nonhumanoid mechanisms, propulsion in fluids, and collective behavior | [Morphology and legged locomotion](#morphology-and-legged-locomotion) · [Swimming, flight and passive motion](#swimming-flight-and-passive-motion) · [Crowds and collision avoidance](#crowds-and-collision-avoidance) |
| Tracking, stability, physiological measures, and perception | [Motion perception studies](#motion-perception-studies) · [Controlled experiments](#controlled-experiments) |
| Surveys, courses, code, and data | [Surveys](#surveys) · [Courses and implementations](#courses-and-implementations) · [Motion data and benchmarks](#motion-data-and-benchmarks) |

## Dynamics and policy roles

### States and controls

| Component | Common representations | Observations or constraints |
| --- | --- | --- |
| Body | Floating base, joint tree, rigid-body inertia, segment lengths, and collision proxies | Root state, joint limits, mass distribution, and environment geometry |
| Dynamics | Gravity, inertial and velocity-dependent terms, ground reaction forces, and joint actuation | Center-of-mass trajectory and angular momentum without external support |
| Actuation | Joint torques, target poses and gains, end-effector targets, and muscle excitation | Torque and power limits, control period, actuator state, and latency |
| Contact | Foot and palm contact, friction cones, compliance, or impulses | Support region, foot slip, impacts, and moment balance |
| Task | Path, speed, foot placements, object state, and interaction goals | Task success rate, response time, and trajectory error |
| Feedback | Discrete state machines, optimal feedback, model predictive control, or neural policies | Observable state, prediction horizon, sensor noise, and region of recovery |
| Motion sources | Hand-authored keyframes, motion capture, video, physics-based optimization, or generative priors | Record target motion and simulated trajectories separately |

### Skeletons, actuation and reactions

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Motion capture and dynamics | Popović, Witkin (1999) · [Physically Based Motion Transformation](https://homes.cs.washington.edu/~zoran/sigg99/preprint.pdf) | Simplify the dynamics model, edit the motion, and map it back to the original skeleton |
| Support and balance | [Foot and rigid-body contact](contact.md#normal-and-tangential-conditions) | Distinguish the projected center of mass, center of pressure, and zero-moment point. Check foot contact and slip in each support phase |
| Whole-body momentum | Macchietto et al. (2009) · [Momentum control for balance](https://doi.org/10.1145/1531326.1531386) | Control linear momentum and angular momentum about the center of mass to regain balance |
| Stable PD | Tan et al. (2011) · [Stable Proportional-Derivative Controllers](https://faculty.cc.gatech.edu/~turk/my_papers/stable_pd.pdf) | Compute feedback torques from an estimate of the next state |
| Compliant contact | Jain, Liu (2011) · [Controlling physics-based characters using soft contacts](https://doi.org/10.1145/2070781.2024197) | Account for local contact deformation in character control |
| Foot structure | Park et al. (2019) · [Multi‐Segment Foot for Human Modelling and Simulation](https://doi.org/10.1111/cgf.13896) | Use a multisegment foot to represent rolling, heel strike, and toe-off |
| Torque actuators | Jiang et al. (2019) · [Synthesis of biologically realistic human motion using joint torque actuation](https://doi.org/10.1145/3306346.3322966) | Include biomechanical actuation limits in joint torque models |
| Linear complexity | Yin, Yin (2020) · [Linear Time Stable PD Controllers for Physics‐based Character Animation](https://doi.org/10.1111/cgf.14113) | Compute stable PD feedback by recursion over the joint tree |

**Researchers**  [Stelian Coros](people.md#p-coros-stelian) · [Jessica Hodgins](people.md#p-hodgins-jessica) · [C. Karen Liu](people.md#p-liu-karen) · [Libin Liu](people.md#p-liu-libin) · [Nadia Magnenat-Thalmann](people.md#p-magnenat-thalmann-nadia) · [Xue Bin (Jason) Peng](people.md#p-peng-xuebin) · [Bernhard Thomaszewski](people.md#p-thomaszewski-bernhard) · [Michiel van de Panne](people.md#p-van-de-panne-michiel) · [Emanuel Todorov](people.md#p-todorov-emanuel)

**Research groups**  [The Movement Lab · Stanford](people.md#g-movement)

**See also**  [Forward and inverse dynamics](rigid.md#forward-and-inverse-dynamics) · [Articulated dynamics and contact solvers](rigid.md#articulated-dynamics-and-contact-solvers) · [Response models](contact.md#response-models)

## Dynamics and control

### Feedback and gait

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Foot placement | Raibert, Hodgins (1991) · [Animation of Dynamic Legged Locomotion](https://publications.ri.cmu.edu/animation-of-dynamic-legged-locomotion) | Adjust touchdown position, propulsion, and orientation across stance and flight phases |
| Sensing and actuation | van de Panne, Fiume (1993) · [Sensor-Actuator Networks](https://www.cs.ubc.ca/~van/papers/1993-siggraph-sans.pdf) | Search for feedback networks that map sensory inputs to actuator outputs |
| Motor skills | Hodgins et al. (1995) · [Animating Human Athletics](https://publications.ri.cmu.edu/animating-human-athletics) | Coordinate running, cycling, and vaulting through phase-specific control |
| Limit cycles | Laszlo et al. (1996) · [Limit Cycle Control and Its Application to the Animation of Balancing and Walking](https://www.cs.ubc.ca/~van/papers/1996-siggraph-limitcycle.pdf) | Correct deviations of the body state from a reference cycle |
| Biped state machines | Yin et al. (2007) · [SIMBICON: simple biped locomotion control](https://www.cs.ubc.ca/~van/papers/simbicon.htm) | Switch target poses by gait phase and adjust the swing leg using center-of-mass position and velocity |
| Motion capture tracking | Sok et al. (2007) · [Simulating biped behaviors from human motion data](https://doi.org/10.1145/1276377.1276511) | Derive executable biped control from reference motion |
| Constrained walking | Coros et al. (2008) · [Synthesis of constrained walking skills](https://doi.org/10.1145/1409060.1409066) | Combine walking skills under prescribed foot placement and gait conditions |
| Generalized walking | Coros et al. (2010) · [Generalized biped walking control](https://doi.org/10.1145/1778765.1781156) | Use a shared controller structure across changes in speed, direction, and stride length |
| Motion recovery | Ha et al. (2012) · [Falling and landing motion control for character animation](https://doi.org/10.1145/2366145.2366174) | Control falls and landings by adjusting posture and contact order |
| Push recovery | Lee et al. (2015) · [Push-recovery stability of biped locomotion](https://doi.org/10.1145/2816795.2818124) | Measure the range of recoverable disturbances and stepping responses |
| Getting up | Frezzato et al. (2022) · [Synthesizing Get‐Up Motions for Physics‐based Characters](https://doi.org/10.1111/cgf.14636) | Generate transitions from different fallen poses to standing |

**Researchers**  [Russ Tedrake](people.md#p-tedrake-russ) · [KangKang Yin](people.md#p-yin-kangkang)

### Trajectory optimization and inverse control

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Spacetime constraints | Witkin, Kass (1988) · [Spacetime Constraints](https://publications.ri.cmu.edu/spacetime-constraints) | Optimize an entire trajectory under dynamics constraints and task costs |
| Whole-body quantities | Fang, Pollard (2003) · [Efficient synthesis of physically valid human motion](https://doi.org/10.1145/882262.882286) | Generate dynamically feasible motion using center-of-mass and momentum constraints |
| Inverse optimization | Liu et al. (2005) · [Learning physics-based motion style with nonlinear inverse optimization](https://doi.org/10.1145/1073204.1073314) | Infer style-dependent objectives from example motions |
| Gait parameters | Wang et al. (2009) · [Optimizing walking controllers](https://doi.org/10.1145/1618452.1618514) | Search for walking parameters of feedback controllers |
| Contact-aware control | Muico et al. (2009) · [Contact-aware nonlinear control of dynamic characters](https://doi.org/10.1145/1531326.1531387) | Include contact constraints in nonlinear character tracking control |
| Robust optimization | Wang et al. (2010) · [Optimizing walking controllers for uncertain inputs and environments](https://doi.org/10.1145/1778765.1778810) | Optimize controllers under input and environment uncertainty |
| Planning without a fixed contact sequence | Mordatch et al. (2012) · [Discovery of complex behaviors through contact-invariant optimization](https://doi.org/10.1145/2185520.2185539) | Optimize candidate contacts, forces, and body trajectories jointly |
| Lower-limb actuation | Mordatch et al. (2013) · [Animating human lower limbs using contact-invariant optimization](https://doi.org/10.1145/2508363.2508365) | Apply contact-invariant optimization to lower-limb motion |
| Multicontact graphs | Kang, Lee (2017) · [Multi-contact locomotion using a contact graph with feasibility predictors](https://doi.org/10.1145/3072959.3126849) | Prune a contact state graph using feasibility predictions |
| Jumping strategies | Yin et al. (2021) · [Discovering diverse athletic jumping strategies](https://doi.org/10.1145/3450626.3459817) | Search for distinct takeoff and landing techniques under dynamics constraints |
| Differentiable retargeting | Grandia et al. (2023) · [DOC: Differentiable Optimal Control for Retargeting Motions onto Legged Robots](https://doi.org/10.1145/3592454) | Transfer motion through mechanism constraints and differentiable optimal control |

### Task space and online planning

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Task policies | Coros et al. (2009) · [Robust task-based control policies for physics-based characters](https://publications.ri.cmu.edu/robust-task-based-control-policies-for-physics-based-characters) | Select control actions from the task and current character state |
| Low-dimensional planning | Mordatch et al. (2010) · [Robust physics-based locomotion using low-dimensional planning](https://doi.org/10.1145/1778765.1778808) | Plan motion in a simplified model and execute it with a whole-body tracking controller |
| Feature-based control | de Lasa et al. (2010) · [Feature-based locomotion controllers](https://doi.org/10.1145/1778765.1781157) | Build task controllers from foot, center-of-mass, and posture features |
| Sampling-based control | Liu et al. (2010) · [Sampling-based contact-rich motion control](https://doi.org/10.1145/1778765.1778865) | Sample and select short trajectories under multicontact dynamics |
| Terrain adaptation | Wu, Popović (2010) · [Terrain-adaptive bipedal locomotion control](https://doi.org/10.1145/1778765.1778809) | Adapt biped motion to ground height and support conditions |
| Parkour planning | Liu et al. (2012) · [Terrain runner: control, parameterization, composition, and planning for highly dynamic motions](https://doi.org/10.1145/2366145.2366173) | Parameterize dynamic skills and search for compatible sequences under terrain constraints |
| Sequential Monte Carlo | Hämäläinen et al. (2014) · [Online motion synthesis using sequential Monte Carlo](https://doi.org/10.1145/2601097.2601218) | Run parallel rollouts and resample feasible paths |
| Particle belief propagation | Hämäläinen et al. (2015) · [Online control of simulated humanoids using particle belief propagation](https://doi.org/10.1145/2767002) | Update the distribution of actions over a short planning horizon |
| Inverted pendulum | Kwon, Hodgins (2017) · [Momentum-Mapped Inverted Pendulum Models for Controlling Dynamic Human Motions](https://doi.org/10.1145/2983616) | Connect a simplified pendulum model to whole-body motion through momentum mapping |
| Visual predictive control | Eom et al. (2019) · [Model Predictive Control with a Visuomotor System for Physics-based Character Animation](https://doi.org/10.1145/3360905) | Coordinate character motion using visual inputs and dynamics predictions |
| Partwise MPC | Khoshsiyar et al. (2024) · [PartwiseMPC: Interactive Control of Contact‐Guided Motions](https://doi.org/10.1111/cgf.15174) | Organize receding-horizon optimization by body region and contact goal |

**Researchers**  [Jessica Hodgins](people.md#p-hodgins-jessica)

**Research groups**  [Carnegie Mellon Graphics](people.md#g-cmu)

**See also**  [Control, design and inverse problems](inverse.md#control-design-and-inverse-problems) · [Constraints and optimization](integration.md#constraints-projection-and-optimization)

## Motion representation and physics-based imitation

### Motion data and reference generation

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Motion graphs | Kovar et al. (2002) · [Motion graphs](https://doi.org/10.1145/566654.566605) | Connect similar frames and concatenate captured clips along paths through the graph |
| Motion retrieval | Lee et al. (2002) · [Interactive control of avatars animated with human motion data](https://doi.org/10.1145/566654.566607) | Select captured motions and generate transitions according to control objectives |
| Motion fields | Lee et al. (2010) · [Motion fields for interactive character locomotion](https://doi.org/10.1145/1882261.1866160) | Blend motions and controls continuously in a neighborhood of poses |
| Phase-functioned networks | Holden et al. (2017) · [Phase-functioned neural networks for character control](https://doi.org/10.1145/3072959.3073663) | Vary network parameters with gait phase and predict poses from path and terrain |
| Mode-adaptive networks | Zhang et al. (2018) · [Mode-adaptive neural networks for quadruped motion control](https://doi.org/10.1145/3197517.3201366) | Blend quadruped locomotion modes according to goals and motion state |
| Scene-aware state machines | Starke et al. (2019) · [Neural state machine for character-scene interactions](https://doi.org/10.1145/3355089.3356505) | Select motions for object contact using scene geometry and interaction goals |
| Motion matching | Holden et al. (2020) · [Learned motion matching](https://doi.org/10.1145/3386569.3392440) | Approximate retrieval and next-frame updates using learned features and a decoder |
| Dynamic capture | Shimada et al. (2020) · [PhysCap: physically plausible monocular 3D motion capture in real time](https://doi.org/10.1145/3414685.3417877) | Refine monocular 3D poses with dynamics and ground constraints |
| Environment-aware matching | Ponton et al. (2025) · [Environment-aware Motion Matching](https://doi.org/10.1145/3763334) | Include surrounding geometry in reference pose retrieval |

### Reinforcement learning and motion tracking

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Terrain policies | Peng et al. (2015) · [Dynamic terrain traversal skills using reinforcement learning](https://doi.org/10.1145/2766910) | Learn control parameters for traversing uneven ground |
| Deep policies | Peng et al. (2016) · [Terrain-adaptive locomotion skills using deep reinforcement learning](https://doi.org/10.1145/2897824.2925881) | Select actions from a local terrain map and body state |
| Hierarchical skills | Peng et al. (2017) · [DeepLoco: dynamic locomotion skills using hierarchical deep reinforcement learning](https://doi.org/10.1145/3072959.3073602) | Plan foot placements at a high level and execute them with low-level feedback |
| Control fragments | Liu, Hodgins (2017) · [Learning to schedule control fragments for physics-based characters using deep Q-learning](https://doi.org/10.1145/3072959.3126784) | Select the next local control fragment from the dynamic state |
| Region of attraction | Borno et al. (2017) · [Domain of Attraction Expansion for Physics-Based Character Control](https://doi.org/10.1145/3072959.3009907) | Expand the range of initial states from which a policy can track and recover |
| DeepMimic | Peng et al. (2018) · [DeepMimic: example-guided deep reinforcement learning of physics-based character skills](https://www.cs.ubc.ca/~van/papers/2018-TOG-deepMimic/index.html) | Reference state initialization, imitation rewards, task rewards, and early termination |
| Skills from video | Peng et al. (2018) · [SFV: reinforcement learning of physical skills from videos](https://doi.org/10.1145/3272127.3275014) | Recover reference motions from video poses, then learn to track them in simulation |
| Interactive control | Bergamin et al. (2019) · [DReCon: data-driven responsive control of physics-based characters](https://doi.org/10.1145/3355089.3356536) | Responsive tracking of motion matching references by a simulated character |
| Curriculum learning | Xie et al. (2020) · [ALLSTEPS: Curriculum‐driven Learning of Stepping Stone Skills](https://doi.org/10.1111/cgf.14115) | Gradually increase the difficulty of traversing discrete stepping stones |
| Skill expansion | Lee et al. (2021) · [Learning a family of motor skills from a single motion clip](https://doi.org/10.1145/3450626.3459774) | Learn a family of related skills from a single reference clip |
| Perpetual tracking | Luo et al. (2023) · [Perpetual Humanoid Control for Real-Time Simulated Avatars](https://arxiv.org/abs/2305.06456) | Expand the range of trackable motions in stages and handle recovery from falls |
| Policy adaptation | Xu et al. (2023) · [AdaptNet: Policy Adaptation for Physics-Based Character Control](https://doi.org/10.1145/3618375) | Preserve a base policy while adapting to new tasks and environments |
| Reference refinement | Jeong, Kim (2026) · [Adaptive Reference Refinement for Physics‐based Motion Retargeting](https://doi.org/10.1111/cgf.70610) | Adjust reference motions based on physical tracking performance |
| Hybrid imitation | Wang et al. (2026) · [HIL: Hybrid Imitation Learning for Dynamic Athletic Control](https://doi.org/10.1145/3829364) | Combine imitation signals for dynamic athletic movements |

**Researchers**  [Sehoon Ha](people.md#p-ha-sehoon) · [Jehee Lee](people.md#p-lee-jehee) · [Sergey Levine](people.md#p-levine-sergey)

**Research groups**  [Seoul National University · Movement Research Lab](people.md#g-snu-mrl)

### Motion priors and skill composition

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Adversarial motion priors | Peng et al. (2021) · [AMP: adversarial motion priors for stylized physics-based character control](https://xbpeng.github.io/projects/AMP/) | Distinguish example state transitions from simulated ones and specify task rewards independently |
| Skill embeddings | Peng et al. (2022) · [ASE: large-scale reusable adversarial skill embeddings for physically simulated characters](https://doi.org/10.1145/3528223.3530110) | Train reusable skills through adversarial imitation and latent variable inference |
| Conditional variational models | Won et al. (2022) · [Physics-based character controllers using conditional VAEs](https://doi.org/10.1145/3528223.3530067) | Represent multiple executable controls using conditional latent variables |
| Model-based learning | Yao et al. (2022) · [ControlVAE: Model-Based Learning of Generative Controllers for Physics-Based Characters](https://doi.org/10.1145/3550454.3555434) | Learn a predictive dynamics model and a latent-space controller |
| Semantic control | Tessler et al. (2023) · [CALM: Conditional Adversarial Latent Models for Directable Virtual Characters](https://xbpeng.github.io/projects/CALM/) | Combine conditional motion encoding with adversarial training |
| Discrete priors | Zhu et al. (2023) · [Neural Categorical Priors for Physics-Based Character Control](https://doi.org/10.1145/3618397) | Organize composable physical motions with categorical latent variables |
| Discrete control | Yao et al. (2024) · [MoConVQ: Unified Physics-Based Motion Control via Scalable Discrete Representations](https://doi.org/10.1145/3658137) | Build a multiskill control representation through vector quantization |
| Partial constraints | Tessler et al. (2024) · [MaskedMimic: Unified Physics-Based Character Control Through Masked Motion Inpainting](https://doi.org/10.1145/3687951) | Complete motion with missing joint targets, timings, or observations |
| Hybrid representation | Bae et al. (2025) · [Versatile Physics‐based Character Control with Hybrid Latent Representation](https://onlinelibrary.wiley.com/doi/10.1111/cgf.70018) | Fuse different latent representations to switch between and combine skills |
| Guided diffusion | Huang et al. (2025) · [Diffuse-CLoC: Guided Diffusion for Physics-based Character Look-ahead Control](https://doi.org/10.1145/3731206) | Guide control generation for simulated characters with task conditions |
| Policy diffusion | Rocca et al. (2025) · [Policy-Space Diffusion for Physics-Based Character Animation](https://doi.org/10.1145/3732285) | Model the distribution of motion generation in policy space |
| Score matching | Mu et al. (2026) · [SMP: Reusable Score-Matching Motion Priors for Physics-Based Character Control](https://doi.org/10.1145/3811282) | Learn reusable motion priors across tasks |

**See also**  [State representation and evolution](learning.md#state-representation-and-evolution) · [Reconstruction and control](learning.md#reconstruction-and-control) · [Differentiable simulation](inverse.md#differentiable-simulation)

## Manipulation and interaction

### End-effector contact and manipulation

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Hand contact | Ye, Liu (2012) · [Synthesis of detailed hand manipulations using contact sampling](https://doi.org/10.1145/2185520.2185537) | Sample dexterous manipulation motions from candidate finger contacts |
| Dressing | Clegg et al. (2018) · [Learning to dress: synthesizing human dressing motion via deep reinforcement learning](https://doi.org/10.1145/3272127.3275048) | Learn dressing skills through interaction between an articulated rigid-body character and deformable clothing |
| Hand muscles | Lee et al. (2018) · [Dexterous manipulation and control with volumetric muscles](https://doi.org/10.1145/3197517.3201330) | Use volumetric muscles and hand joints for dexterous manipulation |
| Dribbling | Liu, Hodgins (2018) · [Learning basketball dribbling skills using trajectory optimization and deep reinforcement learning](https://doi.org/10.1145/3197517.3201315) | Coordinate hand–ball impacts through trajectory optimization and reinforcement learning |
| Contact editing | Lakshmipathy et al. (2023) · [Contact Edit: Artist Tools for Intuitive Modeling of Hand-Object Interactions](https://doi.org/10.1145/3592117) | Use editable constraints to specify hand–object contacts |
| Human–object imitation | Wang et al. (2023) · [PhysHOI: Physics-Based Imitation of Dynamic Human-Object Interaction](https://arxiv.org/abs/2312.04393) | Track human motion, object motion, and contact relationships jointly |
| Climbing | Kang et al. (2025) · [Learning Climbing Controllers for Physics‐Based Characters](https://doi.org/10.1111/cgf.15284) | Control limb transitions based on hold locations and current support |
| Muscle-driven hands | Xu et al. (2026) · [MUSIC: Learning Muscle-Driven Dexterous Hand Control](https://doi.org/10.1145/3811402) | Learn dexterous hand control on a muscle-actuated model |

### Interpersonal interaction and retargeting

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Competitive control | Won et al. (2021) · [Control strategies for physically simulated characters performing two-player competitive sports](https://doi.org/10.1145/3450626.3459761) | Simulate strategies, contacts, and opponent responses in two-player sports |
| Interaction tracking | Zhang et al. (2026) · [Physics‐Based Motion Tracking of Contact‐Rich Interacting Characters](https://doi.org/10.1111/cgf.70336) | Track the motions of multiple characters in frequent contact |
| Body shape variation | Won, Lee (2019) · [Learning body shape variation in physics-based characters](https://doi.org/10.1145/3355089.3356499) | Learn character motion across a range of limb dimensions and inertias |
| Transfer across body types | Müller et al. (2026) · [ReActor: Reinforcement Learning for Physics-Aware Motion Retargeting](https://doi.org/10.1145/3811378) | Learn to retarget motion to different characters using physical feedback |
| From animals to robots | Peng et al. (2020) · [Learning Agile Robotic Locomotion Skills by Imitating Animals](https://www.roboticsproceedings.org/rss16/p064.html) | Transfer animal reference motions to a quadruped mechanism and train a controller for physical deployment |
| Humanoid robots | Truong et al. (2025) · [BeyondMimic: From Motion Tracking to Versatile Humanoid Control via Guided Diffusion](https://arxiv.org/abs/2508.08241) | Combine reference tracking and conditional diffusion to generate controls |

**See also**  [Multiple contacts and initial intersections](contact.md#multiple-contacts-and-initial-intersections) · [Character dressing and calibration](cloth.md#garments-calibration-and-learning) · [Closed loops, joints and actuation](rigid.md#closed-loops-joints-and-actuation)

## Soft tissue and biomimetics

### Muscles and tendons

| Scale | Structure and state | Outputs and comparisons |
| --- | --- | --- |
| Joints | Tendon paths, wrapping geometry, and moment arms | Map muscle tension to joint torque and verify derivatives of path length with respect to joint angles |
| Musculotendon units | Excitation-to-activation dynamics, force–length and force–velocity curves, passive elasticity, and tendons in series | Isometric and isokinetic contractions, muscle fiber length, tension, and delay |
| Volumetric muscles | Fiber orientation, anisotropic active stress, passive matrix, and volume constraints | Surface displacement, attachment reactions, local strain, and volume change |
| Whole-body systems | Floating-base skeletons, redundant actuation, and reaction forces from the environment | Activation patterns, co-contraction, and proxies for metabolic cost under trajectory and reaction force constraints |

**Researchers**  [Scott L. Delp](people.md#p-delp-scott) · [Joseph Teran](people.md#p-teran-joseph)

**Research groups**  [Stanford Neuromuscular Biomechanics Lab](people.md#g-nmbl)

### Motor control and inverse musculoskeletal modeling

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Neck | Lee, Terzopoulos (2006) · [Heads up!: biomechanical modeling and neuromuscular control of the neck](https://doi.org/10.1145/1141911.1142013) | Drive head motion with cervical muscles and neural feedback |
| Hand tendons | Sueda et al. (2008) · [Musculotendon simulation for hand animation](https://doi.org/10.1145/1360612.1360682) | Couple tendon paths, tension, and joint motion |
| Biological costs | Wang et al. (2012) · [Optimizing locomotion controllers using biologically-based actuators and objectives](https://doi.org/10.1145/2185520.2185521) | Optimize gait controllers against biomechanical objectives |
| Biped musculature | Geijtenbeek et al. (2013) · [Flexible muscle-based locomotion for bipedal creatures](https://doi.org/10.1145/2508363.2508399) | Search jointly for muscle configurations and feedback controllers |
| Whole-body muscle coordination | Lee et al. (2014) · [Locomotion control for many-muscle humanoids](https://doi.org/10.1145/2661229.2661233) | Coordinate large numbers of muscle actuators for walking |
| Neuromotor control | Nakada et al. (2018) · [Deep learning of biomimetic sensorimotor control for biomechanical human animation](https://doi.org/10.1145/3197517.3201305) | Learn a mapping from sensory input to muscle actuation |
| Hierarchical muscle policies | Lee et al. (2019) · [Scalable muscle-actuated human simulation and control](https://mrl.snu.ac.kr/research/ProjectScalable/Page.htm) | Separate high-level targets from low-level muscle activations |
| Musculoskeletal optimal control | Dembia et al. (2020) · [OpenSim Moco: Musculoskeletal Optimal Control](https://doi.org/10.1371/journal.pcbi.1008493) | Solve musculoskeletal tracking and prediction problems by direct collocation |
| Musculature retargeting | Ryu et al. (2021) · [Functionality‐Driven Musculature Retargeting](https://doi.org/10.1111/cgf.14191) | Adapt muscle paths to different body shapes while preserving function |
| Tendon inertia | Wang et al. (2022) · [Differentiable Simulation of Inertial Musculotendons](https://people.engr.tamu.edu/sueda/projects/muscle-jacobians/index.html) | Differentiate tendon paths and force transmission while accounting for mass and wrapping geometry |
| Motion identification | Werling et al. (2023) · [AddBiomechanics: Automating Model Scaling, Inverse Kinematics, and Inverse Dynamics from Human Motion Data Through Sequential Optimization](https://doi.org/10.1371/journal.pone.0295152) | Estimate skeletal scale, joint motion, and inverse dynamics quantities in sequence |
| Latent muscle control | Feng et al. (2023) · [MuscleVAE: Model-Based Controllers of Muscle-Actuated Characters](https://arxiv.org/abs/2312.07340) | Train a latent-space controller with a surrogate model of musculoskeletal dynamics |

**See also**  [Parameter identification](inverse.md#material-and-system-identification) · [Nonlinear optimization](solvers.md#nonlinear-and-block-iterations) · [Musculoskeletal data](software.md#motion-sound-and-landforms)

### Volumetric tissue and skin

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Skeletal skinning | Kavan et al. (2008) · [Geometric skinning with approximate dual quaternion blending](https://doi.org/10.1145/1409625.1409627) | Blend rigid joint transformations using dual quaternions |
| Tissue identification | Bickel et al. (2009) · [Capture and modeling of non-linear heterogeneous soft tissue](https://doi.org/10.1145/1531326.1531395) | Calibrate heterogeneous, nonlinear soft tissues from observations under load |
| Skinning with contact | McAdams et al. (2011) · [Efficient elasticity for character skinning with contact and collisions](https://doi.org/10.1145/2010324.1964932) | Use an elastic mesh to handle skeletal motion and skin collisions together |
| Thin skin layers | Li et al. (2013) · [Thin skin elastodynamics](https://www.cs.ubc.ca/paper/thin-skin-elastodynamics) | Simulate secondary skin motion over a skeleton or inner surface |
| Implicit skinning | Vaillant et al. (2013) · [Implicit skinning: real-time skin deformation with contact modeling](https://doi.org/10.1145/2461912.2461960) | Use implicit surfaces to handle contact and bulging near joints |
| Active volumetric tissue | Fan et al. (2014) · [Active volumetric musculoskeletal systems](https://doi.org/10.1145/2601097.2601215) | Volumetric muscles, skeletal attachments, and active contraction |
| Dynamic body shape | Pons-Moll et al. (2015) · [Dyna: a model of dynamic human shape in motion](https://doi.org/10.1145/2766993) | Fit motion-dependent soft tissue offsets from dynamic scans |
| Parametric human bodies | Loper et al. (2015) · [SMPL: a skinned multi-person linear model](https://doi.org/10.1145/2816795.2818013) | Skinning corrections that depend on body shape and pose |
| Passive tissue | Smith et al. (2018) · [Stable Neo-Hookean Flesh Simulation](https://www.tkim.graphics/NEO/StableNeoHookean2018.pdf) | Tissue constitutive laws and their derivatives for large deformations and near-incompressibility |
| Fascia | Romeo et al. (2019) · [Muscle and Fascia Simulation with Extended Position Based Dynamics](https://doi.org/10.1111/cgf.13734) | Constrain muscles and their enclosing structures with XPBD |
| Deformation space | Modi et al. (2020) · [EMU: Efficient Muscle Simulation in Deformation Space](https://doi.org/10.1111/cgf.14185) | Update volumetric muscles in the space of deformation variables |
| Learned soft tissue dynamics | Santesteban et al. (2020) · [SoftSMPL: Data‐driven Modeling of Nonlinear Soft‐tissue Dynamics for Parametric Humans](https://doi.org/10.1111/cgf.13912) | Predict nonlinear soft tissue dynamics from motion and body shape |
| Anatomical modeling | Abdrashitov et al. (2021) · [Interactive modelling of volumetric musculoskeletal anatomy](https://doi.org/10.1145/3450626.3459769) | Construct volumetric muscles and skeletal attachments interactively |
| Skeleton fitting | Keller et al. (2023) · [From Skin to Skeleton: Towards Biomechanically Accurate 3D Digital Humans](https://doi.org/10.1145/3618381) | Establish correspondence between body surface shape and a biomechanical skeleton |
| Neural musculoskeletal deformation | Han et al. (2024) · [A Neural Network Model for Efficient Musculoskeletal-Driven Skin Deformation](https://doi.org/10.1145/3658135) | Predict skin displacement efficiently from musculoskeletal state |
| Deformation gradient prediction | Nolte et al. (2026) · [Skeletal‐Driven Animation of Anatomical Humans via Neural Deformation Gradients](https://doi.org/10.1111/cgf.70388) | Generate local deformation gradients for anatomical structures from skeletal motion |

**Researchers**  [Ladislav Kavan](people.md#p-kavan-ladislav)

### Faces, eyes and hands

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Facial muscles | Waters (1987) · [A Muscle Model for Animating Three-Dimensional Facial Expression](https://doi.org/10.1145/37401.37405) | Drive local surface motion using the extent and direction of muscle action |
| Inverse facial modeling | Sifakis et al. (2005) · [Automatic determination of facial muscle activations from sparse motion capture marker data](https://doi.org/10.1145/1073204.1073208) | Estimate facial muscle activation from sparse motion data |
| Physics-based face models | Ichim et al. (2017) · [Phace: physics-based face modeling and animation](https://doi.org/10.1145/3072959.3073664) | Combine tissue dynamics with facial expression capture |
| Eye movement control | Nakada et al. (2019) · [Biomimetic eye modeling & deep neuromuscular oculomotor control](https://doi.org/10.1145/3355089.3356558) | Eyeballs, extraocular muscles, and feedback control of eye movements |
| Hand anatomy | Li et al. (2022) · [NIMBLE: a non-rigid hand model with bones and muscles](https://doi.org/10.1145/3528223.3530079) | Jointly parameterize the shapes of bones, muscles, and the outer surface |
| Contact-induced wrinkles | Maestre et al. (2026) · [Physics‐Based Simulation of Contact‐Induced Facial Wrinkling](https://thomaszewski.com/projects/face-wrinkling/index.html) | Generate facial folds from local skin compression and self-contact |

**Researchers**  [Dinesh K. Pai](people.md#p-pai-dinesh) · [Breannan Smith](people.md#p-smith-breannan) · [Shinjiro Sueda](people.md#p-sueda-shinjiro) · [Bernhard Thomaszewski](people.md#p-thomaszewski-bernhard)

**See also**  [Finite element method](solids.md#finite-element-method-fem) · [Compliance and contact patches](contact.md#compliance-and-contact-patches) · [Control and inverse problems](inverse.md#control-design-and-inverse-problems)

## Animals, soft bodies and crowds

### Morphology and legged locomotion

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Morphological evolution | Sims (1994) · [Evolving Virtual Creatures](https://www.karlsims.com/evolved-virtual-creatures.html) | Evolve body connectivity, sensing, and actuation networks together |
| Gait and morphology | Wampler, Popović (2009) · [Optimal gait and form for animal locomotion](https://doi.org/10.1145/1531326.1531366) | Jointly optimize animal body segment shapes and motion |
| Quadruped skills | Coros et al. (2011) · [Locomotion skills for simulated quadrupeds](https://doi.org/10.1145/2010324.1964954) | Combine controllers for gaits, jumping, and environmental adaptation |
| Soft-body propulsion | Tan et al. (2012) · [Soft body locomotion](https://doi.org/10.1145/2185520.2185522) | Body deformation, internal actuation, and ground interaction |
| Motion style across species | Wampler et al. (2014) · [Generalizing locomotion style to new animals with inverse optimal regression](https://doi.org/10.1145/2601097.2601192) | Transfer motion features across different limb proportions and body topologies |
| Multilegged coordination | Guo et al. (2014) · [Locomotion Skills for Insects with Sample‐based Controller](https://doi.org/10.1111/cgf.12471) | Coordinate insect leg movements through sampling-based control |
| Reinforcement learning for quadrupeds | Luo et al. (2020) · [CARL: controllable agent with reinforcement learning for quadruped locomotion](https://doi.org/10.1145/3386569.3392433) | Adapt quadruped gaits to target motion |

### Swimming, flight and passive motion

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Artificial fish | Tu, Terzopoulos (1994) · [Artificial fishes: physics, locomotion, perception, behavior](https://doi.org/10.1145/192161.192170) | Body dynamics, swimming actuation, perception, and behavior selection |
| Articulated swimming | Tan et al. (2011) · [Articulated swimming creatures](https://doi.org/10.1145/2010324.1964953) | Jointly optimize multibody morphology, motion, and fluid propulsion |
| Wingbeats | Ju et al. (2013) · [Data-driven control of flapping flight](https://doi.org/10.1145/2516971.2516976) | Control flapping flight from reference data |
| Human swimming | Si et al. (2014) · [Realistic Biomechanical Simulation and Control of Human Swimming](https://doi.org/10.1145/2626346) | Combine human biomechanics, control, and hydrodynamics |
| Example-guided flight | Won et al. (2017) · [How to train your dragon: example-guided control of flapping flight](https://doi.org/10.1145/3130800.3130833) | Guide wingbeats and orientation changes using target motion |
| Aerobatics | Won et al. (2018) · [Aerobatics control of flying creatures via self-regulated learning](https://doi.org/10.1145/3272127.3275023) | Learn to track rapidly changing orientations in flight |
| Winged seeds | Le et al. (2024) · [Computational Biomimetics of Winged Seeds](https://people.iiis.tsinghua.edu.cn/~taodu/seed/index.html) | Study wing geometry, aerodynamics, and passive autorotating descent |

### Crowds and collision avoidance

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Local behavior | Reynolds (1987) · [Flocks, Herds and Schools: A Distributed Behavioral Model](https://red3d.com/cwr/papers/1987/boids.html) | Separation, velocity alignment, and cohesion among neighbors |
| Continuum models | Treuille et al. (2006) · [Continuum crowds](https://doi.org/10.1145/1141911.1142008) | Guide pedestrian flow through density and travel cost fields |
| Dense crowds | Narain et al. (2009) · [Aggregate dynamics for dense crowd simulation](https://doi.org/10.1145/1618452.1618468) | Combine individual motion with crowd density constraints |
| Visual navigation | Ondřej et al. (2010) · [A synthetic-vision based steering approach for crowd simulation](https://doi.org/10.1145/1778765.1778860) | Avoid collisions using cues in a simulated visual field |
| Reciprocal collision avoidance | van den Berg et al. (2011) · [Reciprocal n-Body Collision Avoidance](https://gamma-web.iacs.umd.edu/ORCA/) | Share responsibility for avoidance between agents in relative velocity space |
| Parameter estimation | Wolinski et al. (2014) · [Parameter estimation and comparative evaluation of crowd simulations](https://doi.org/10.1111/cgf.12328) | Calibrate and compare crowd models using observed trajectories |
| Implicit updates | Karamouzas et al. (2017) · [Implicit crowds: optimization integrator for robust crowd simulation](https://doi.org/10.1145/3072959.3073705) | Handle collision avoidance constraints in crowds with optimization-based time integration |
| Schooling imitation | Wu et al. (2024) · [CBIL: Collective Behavior Imitation Learning for Fish from Real Videos](https://doi.org/10.1145/3687904) | Learn collective fish behavior from real video |

**See also**  [Fluid–structure interaction](fluids.md#fluidstructure-interaction) · [Multiphysics coupling](coupling.md#multiphysics-coupling-and-phase-change) · [Growth and wind-driven motion](terrain.md#growth-and-wind-driven-motion)

## Evaluating motion and control

### Motion perception studies

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Geometric representation | Hodgins et al. (1998) · [Perception of human motion with different geometric models](https://doi.org/10.1109/2945.765325) | Assess how model geometry affects motion perception |
| Motion perturbations | Reitsma, Pollard (2003) · [Perceptual metrics for character animation: sensitivity to errors in ballistic motion](https://doi.org/10.1145/882262.882304) | Measure viewer sensitivity to motion errors |
| Naturalness | Ren et al. (2005) · [A data-driven approach to quantifying natural human motion](https://doi.org/10.1145/1073204.1073316) | Estimate naturalness from motion data |
| Physical plausibility | Geijtenbeek et al. (2010) · [Evaluating the Physical Realism of Character Animations Using Musculoskeletal Models](https://doi.org/10.1007/978-3-642-16958-8_2) | Quantify how well character motion satisfies dynamics constraints |
| Human musculoskeletal systems | Delp et al. (2007) · [OpenSim: Open-Source Software to Create and Analyze Dynamic Simulations of Movement](https://pubmed.ncbi.nlm.nih.gov/18018689/) | Reproduce experimental models and analyses from the same motion and load data |

### Controlled experiments

| Task | Parameters to vary | Metrics to report |
| --- | --- | --- |
| Motion tracking | Use identical reference sequences and distinguish root-aligned from global coordinates | Joint positions and angles, center of mass, root drift, and time to tracking failure |
| Foot contact | Match sole thickness, measurement frame, and ground friction | Slip distance during stance, center-of-pressure trajectory, peak ground reaction force, and impulse |
| Gait and balance | Push direction, impulse, timing within the gait cycle, friction, and slope | Recovery success rate, step count, time to fall, and foot slip |
| Skill composition | Unseen motions, environments, body shapes, and command transitions | Task completion rate, transition latency, motion coverage, and diversity |
| Manipulation | Object mass, initial pose, contact points, and grasp sequence | Object trajectory, drops, penetration, and fraction of time in sustained contact |
| Musculoskeletal control | Muscle parameters, gains, control period, and maximum actuation force | Ground reaction forces, joint torques, activation, mechanical work, and co-contraction |
| Skin and face | Identical skeletal motion and tissue thickness | Landmark and surface errors, local strain, volume, and vibration frequency |
| Biomimetic swimming and flight | Speed, fluid parameters, morphology, and actuation frequency | Propulsion speed, energy per unit distance, turning radius, and stability region |
| Learning and real-time performance | Random seeds, data splits, simulation substeps, observation latency, and training sample count | Mean and dispersion, latency per control update, simulation throughput, and failure modes |

## Implementations and controlled experiments

### Surveys

- Lee et al. (2011) · [Modeling and Simulation of Skeletal Muscle for Computer Graphics: A Survey](https://www.cs.toronto.edu/pub/reports/na/MuscleSimulationSurvey.pdf)
- Geijtenbeek, Pronost (2012) · [Interactive Character Animation Using Simulated Physics: A State‐of‐the‐Art Review](https://onlinelibrary.wiley.com/doi/abs/10.1111/j.1467-8659.2012.03189.x)
- Cruz Ruiz et al. (2016) · [Muscle‐Based Control for Character Animation](https://doi.org/10.1111/cgf.12863)
- van Toll, Pettré (2021) · [Algorithms for Microscopic Crowd Simulation: Advancements in the 2010s](https://doi.org/10.1111/cgf.142664)
- Kwiatkowski et al. (2022) · [A Survey on Reinforcement Learning Methods in Character Animation](https://doi.org/10.1111/cgf.14504)
- Rekik et al. (2024) · [A Survey on Realistic Virtual Human Animations: Definitions, Features and Evaluations](https://doi.org/10.1111/cgf.15064)

### Courses and implementations

| Topic | Resources |
| --- | --- |
| Courses and production | [GAMES105](https://games-105.github.io/) · [Physics-Based Animation](https://wangjingbo1219.github.io/physics_animation_lecture/) · [Disney Animation · Simulation](https://www.disneyanimation.com/process/simulation/) |
| Dynamics | [DART](https://dartsim.github.io/index.html) · [MuJoCo](https://mujoco.org/) · [Simbody](https://github.com/simbody/simbody) · [Pinocchio](https://github.com/stack-of-tasks/pinocchio) |
| Character control | [DeepMimic](https://github.com/xbpeng/DeepMimic) · [PHC](https://github.com/ZhengyiLuo/PHC) · [MaskedMimic](https://research.nvidia.com/labs/par/maskedmimic/) · [ProtoMotions](https://nvlabs.github.io/ProtoMotions/user_guide/experiments.html) |
| Muscles and biomechanics | [OpenSim](https://opensim.stanford.edu/) · [MASS](https://github.com/lsw9021/MASS) · [MyoSuite](https://github.com/MyoHub/myosuite) |

### Motion data and benchmarks

| Task | Data and test conditions |
| --- | --- |
| Motion retrieval and tracking | [CMU Motion Capture](http://mocap.cs.cmu.edu/) · [AMASS](https://amass.is.tue.mpg.de/index.html). Split by performer and source dataset |
| Imitation learning | [LocoMuJoCo](https://arxiv.org/abs/2311.02496). Distinguish human and robot dynamics models and sources of demonstrations |
| Musculoskeletal loading | [AddBiomechanics](https://addbiomechanics.org/). Align marker, ground reaction force, and inverse dynamics time series |
| Fine muscle control | [MyoSuite benchmark](https://arxiv.org/abs/2205.13600). Test posture, manipulation, perturbations, and fatigue separately |

**Index**  [Multibody software](software.md#rigid-and-articulated-bodies) · [Data, implementations and benchmarks](learning.md#data-implementations-and-benchmarks)

[Problem index](#problem-index) · [Courses and lectures](courses.md#courses-by-topic) · [Paper search](literature.md#conferences-journals-and-search) · [Software and tools](software.md) · [Researchers and groups](people.md) · [Home](../../README_EN.md)
