# Awesome Simulation

**Physics-based simulation and animation in computer graphics**

[Learning guide](#learning-guide) · [Research map](#research-map) · [Case studies](#case-studies) · [Resources](#resources) · [Researchers and groups](people.md) · [简体中文](../README.md)

| On this page | Topic guides |
| --- | --- |
| [Getting started](#learning-guide) | [Learning guide](guide.md) · [Courses and lectures](courses.md) |
| [Rigid bodies](#rigid-and-articulated-bodies) · [Solids](#deformation-and-fracture) · [Thin structures](#cloth-and-slender-structures) | [Rigid and articulated bodies](rigid.md) · [Deformable bodies and finite elements](solids.md) · [Cloth, shells, rods and hair](cloth.md) |
| [Fluids](#liquids-and-gases) · [Grains](#sand-snow-and-grains) · [Particle methods](#particles-and-grids) | [Fluid simulation and animation](fluids.md) · [Smoothed particle hydrodynamics (SPH)](sph.md) · [Material point method (MPM) and granular media](mpm.md) |
| [Terrain](#terrain-and-vegetation) · [Sound](#sound-sources-and-propagation) · [Characters](#characters-and-biological-motion) | [Terrain and vegetation](terrain.md) · [Physics-based sound](sound.md) · [Characters and biological motion](characters.md) |
| [Contact](#collisions-and-friction) · [Coupling](#multiphysics-and-interfaces) · [Inverse problems](#inverse-problems-design-and-control) | [Collision, contact and friction](contact.md) · [Multiphysics coupling and interfaces](coupling.md) · [Inverse problems and differentiable simulation](inverse.md) |
| [Discretization](#modeling-and-spatial-discretization) · [Integration](#time-integration-and-constraints) · [Solvers](#linear-and-nonlinear-solvers) | [Modeling, discretization and validation](models.md) · [Time integration and constraints](integration.md) · [Numerical solvers and large-scale computing](solvers.md) |
| [Learned simulation](#data-driven-and-learned-simulation) · [Validation](#validation-and-performance) | [Data-driven and learned simulation](learning.md) |
| [Literature](#courses-and-literature) · [Tools](#software-and-data) · [By topic](#resources-by-topic) | [Books, surveys and literature search](literature.md) · [Code, engines and tools](software.md) · [Researchers and groups](people.md) |

## Learning guide

[Browser demos](guide.md#quick-start) · [First program](guide.md#first-program) · [Mathematics and mechanics](guide.md#mathematics-and-mechanics) · [Discrete equations](guide.md#common-structure-after-discretization) · [Learning paths](guide.md#learning-paths-and-topics) · [From coursework to research](guide.md#from-coursework-to-research)

| Area | Courses and books | Controlled experiments |
| --- | --- | --- |
| Dynamics | Huamin Wang · [GAMES103](https://games-cn.org/games103/), Witkin and Baraff · [Physically Based Modeling](https://www.cs.cmu.edu/~baraff/sigcourse/index.html) | Vary spring stiffness and the [time step](integration.md#stiffness-and-numerical-dissipation), then compare amplitude and phase errors |
| Solids | Sifakis and Barbič · [3D FEM course](https://viterbi-web.usc.edu/~jbarbic/femdefo/), Li, Jiang et al. · [Physics-Based Simulation](https://phys-sim-book.github.io/) | Extend [element stress tests](solids.md#from-continuum-models-to-discrete-computation) to [colliding elastic bodies](contact.md#incremental-potential-contact-ipc) |
| Fluids | Bridson and Müller-Fischer · [Lecture notes](https://www.cs.ubc.ca/~rbridson/fluidsimulation/), Bridson · [Fluid Simulation for Computer Graphics](https://www.routledge.com/Fluid-Simulation-for-Computer-Graphics-Second-Edition/Bridson/p/book/9781482232837) | Fix the grid and time step to compare dissipation in [PIC, FLIP and APIC](fluids.md#particlegrid-transfers) methods |
| Solvers | Shewchuk · [Conjugate gradients](https://www.cs.cmu.edu/~quake-papers/painless-conjugate-gradient.pdf), [Multilevel methods](solvers.md#multilevel-solvers-and-domain-decomposition) | Use the same [residual tolerance](solvers.md#convergence-and-stopping-criteria) to compare iteration counts, runtime and peak memory |

[Experiments by topic](guide.md#experiments-by-topic) · [Programming and reproducing papers](guide.md#programming-and-reproducing-papers) · [Benchmark scenes](guide.md#benchmark-scenes) · [Diagnosing errors](guide.md#diagnosing-errors) · [Reproduction log](guide.md#reproduction-log)

## Research map

| Browse by | Sections |
| --- | --- |
| [Physical systems and phenomena](#physical-systems-and-phenomena) | [Rigid bodies](#rigid-and-articulated-bodies) · [Deformation and fracture](#deformation-and-fracture) · [Cloth and slender structures](#cloth-and-slender-structures) · [Liquids and gases](#liquids-and-gases) · [Sand, snow and grains](#sand-snow-and-grains) · [Terrain and vegetation](#terrain-and-vegetation) · [Sound](#sound-sources-and-propagation) · [Characters and animals](#characters-and-biological-motion) |
| [Cross-cutting problems](#cross-cutting-problems) | [Collisions and friction](#collisions-and-friction) · [Multiphysics and interfaces](#multiphysics-and-interfaces) · [Inverse problems, design and control](#inverse-problems-design-and-control) · [Differentiable simulation](#differentiable-simulation) · [Animation production and detail](#animation-production-and-detail) |
| [Computational methods](#computational-methods) | [Modeling and spatial discretization](#modeling-and-spatial-discretization) · [Transport and pressure](#transport-and-pressure) · [Particles and grids](#particles-and-grids) · [Time integration and constraints](#time-integration-and-constraints) · [Linear and nonlinear solvers](#linear-and-nonlinear-solvers) · [Reduction and parallelism](#reduction-adaptivity-and-parallelism) |
| [Data-driven and learned simulation](#data-driven-and-learned-simulation) | [Constitutive models and dynamics](#constitutive-models-and-dynamics) · [Hybrid solvers and control](#hybrid-solvers-and-control) · [Evaluating learned models](learning.md#model-evaluation) |
| [Case studies](#case-studies) | [Validation and performance](#validation-and-performance) · [Resources by topic](#resources-by-topic) · [Implementations and datasets](software.md#implementations-and-experimental-data) |

### Physical systems and phenomena

#### Rigid and articulated bodies

| [System and task](rigid.md#problem-index) | Dynamics | Contact and control |
| --- | --- | --- |
| [Free rigid bodies](rigid.md#models-and-algorithms) | [Center of mass and inertia](rigid.md#mass-inertia-and-rotation) · [Orientation updates](rigid.md#rotation-and-integration) · [Quaternions and Lie group integration](rigid.md#geometric-integration-and-orientation-constraints) | [Impulse and restitution](rigid.md#impact-and-restitution) · [Rotational collision detection](contact.md#rigid-bodies-and-nonlinear-trajectories) |
| [Joint dynamics](rigid.md#multibody-representations) | [Generalized coordinates and joints](rigid.md#coordinates-and-joints) · [RNEA, CRBA and ABA](rigid.md#forward-and-inverse-dynamics) | [Loop closure and actuation](rigid.md#closed-loops-joints-and-actuation) · [Skeletons and joint torques](characters.md#skeletons-actuation-and-reactions) |
| [Multibody contact](rigid.md#articulated-dynamics-and-contact-solvers) | [Contact forces and time stepping](rigid.md#contact-forces-and-complementarity-time-stepping) · [Stacking, sequential impulses and shock propagation](rigid.md#stacking-and-iterative-solvers) | [Simultaneous impacts](contact.md#simultaneous-impacts-and-dense-contact) · [Contact iterations](solvers.md#contact-iterations) |
| [Near-rigid bodies](rigid.md#approximating-rigidity-and-coupling) | [Affine body dynamics (ABD)](rigid.md#affine-bodies-and-local-deformation) · [Rigid IPC](rigid.md#rotational-trajectories-and-nonpenetration) | [Fluids, magnetism and fracture](rigid.md#fluids-fields-and-fracture) · [Local rigidification](solids.md#rigidification-coarsening-and-homogenization) |
| [Motion editing](rigid.md#motion-editing-and-differentiable-dynamics) | [Trajectory editing and inverse search](rigid.md#trajectory-editing-and-inverse-search) · [Recursive dynamics derivatives](rigid.md#derivatives-of-dynamics) | [Contact planning and control](inverse.md#rigid-body-and-character-control) · [Online planning](characters.md#task-space-and-online-planning) |

#### Deformation and fracture

| [Problem](solids.md#problem-index) | Models and algorithms | Related methods |
| --- | --- | --- |
| [Elastic bodies](solids.md#deformable-solids-fracture-and-cutting) | [Mass–spring models and shape matching](solids.md#deformation-models) · [Material models](solids.md#choosing-materials-and-representations) | [Meshfree, Eulerian and boundary methods](solids.md#meshfree-eulerian-and-boundary-methods) · [Solid SPH](sph.md#elastic-solids-and-grains) |
| [Finite elements (FEM)](solids.md#finite-element-method-fem) | [Deformation gradients and internal forces](solids.md#from-continuum-models-to-discrete-computation) · [Elements and quadrature](solids.md#elements-and-numerical-integration) · [Volume meshes and embedding](solids.md#volume-meshes-and-complex-boundaries) | [Volume elements](models.md#volume-discretization-and-locking) · [Volume locking](solids.md#near-incompressibility-and-locking) |
| Large-strain elasticity | [Strain and stress](models.md#strain-and-constitutive-laws) · [Corotation, StVK and stable Neo-Hookean models](solids.md#selected-papers) · [Element inversion](solids.md#from-continuum-models-to-discrete-computation) | [Energy curvature and Newton directions](solvers.md#curvature-and-newton-directions) |
| [Plasticity and actuation](solids.md#history-dependent-materials-and-coupling) | [Viscoelasticity and plastic flow](solids.md#viscoelasticity-plasticity-and-flow) · [Active materials and fluid–structure interaction](solids.md#active-materials-and-fluidstructure-interaction) | [Yielding and hardening](mpm.md#elastoplasticity-and-yield-criteria) · [Muscles and tendons](characters.md#muscles-and-tendons) |
| [Large systems](solids.md#simulation-scale-and-solvers) | [Implicit elasticity](solids.md#elastic-time-steps-and-nonlinear-iterations) · [Modes, subspaces and hyper-reduction](solids.md#modes-subspaces-and-hyper-reduction) | [Coarse material models](solids.md#rigidification-coarsening-and-homogenization) · [Reduced contact](solvers.md#contact-and-nonlinear-reduction) |
| [Fracture and cutting](solids.md#fracture-and-cutting) | [Brittle and ductile fracture, peridynamics and phase fields](solids.md#cracks-and-damage) · [Fragments and fracture control](solids.md#fragments-and-fracture-control) | [Virtual nodes and XFEM](solids.md#tool-cutting-and-topology-updates) · [Cracks in MPM](mpm.md#cracks-and-damage) · [Topology updates](coupling.md#topology-updates) |
| [Material inference and design](solids.md#inverse-problems-design-and-validation) | [Measured deformation and microstructure](solids.md#measurements-and-material-design) · [Inverse elasticity and differentiable contact](solids.md#differentiable-deformation-and-self-contact) | [Rest shapes](inverse.md#rest-shapes-and-predeformation) · [Learning material laws](learning.md#measurements-and-constitutive-modeling) |

#### Cloth and slender structures

| [Structure and task](cloth.md#problem-index) | Geometry and mechanics | Solvers and detail |
| --- | --- | --- |
| [Cloth and thin shells](cloth.md#cloth-and-thin-shells) | [Warp, weft and membrane strain](cloth.md#particles-springs-and-membranes) · [Discrete and Kirchhoff–Love shells](cloth.md#shell-energies-and-curvature) | [Implicit integration and strain limiting](cloth.md#implicit-updates-and-projection) · [Strain constraints](integration.md#discrete-material-constraints) |
| [Wrinkles and folds](cloth.md#integration-strain-limiting-and-detail) | [Creasing, crumpling and tearing](cloth.md#wrinkles-folds-and-failure) · [Anisotropic refinement](cloth.md#mesh-adaptation-and-solver-scalability) | [Reduction and detail transfer](cloth.md#reduction-detail-transfer-and-prediction) · [Garment prediction](learning.md#cloth-and-garments) |
| [Layered contact](cloth.md#contact-thickness-and-untangling) | [Thickness and initial intersections](cloth.md#preventing-penetration-and-resolving-initial-intersections) · [Dry friction and parallel collisions](cloth.md#friction-and-parallel-collision-handling) | [Intersection curves and untangling](contact.md#intersection-curves-sidedness-and-untangling) · [Codimensional contact (C-IPC)](contact.md#literature-and-implementations) |
| [Yarn and textiles](cloth.md#yarn-and-textiles) | [Knits and weaves](cloth.md#yarn-dynamics) · [Stitch layout and fabrication](cloth.md#stitches-and-fabrication) | [Yarn homogenization and reconstruction](cloth.md#homogenization-and-geometric-reconstruction) · [Multiscale validation](cloth.md#multiscale-representations-and-material-validation) |
| [Rods and hair](cloth.md#rods-and-hair) | [Discrete elastic rods (DER) and Cosserat rods](cloth.md#centerlines-cross-sections-and-material-frames) · [Hairstyles and rest shapes](cloth.md#hair-geometry-and-rest-shapes) | [Bundle friction and liquids](cloth.md#hair-bundles-friction-and-liquids) · [Capillary uptake](coupling.md#wet-fibers-and-porous-media) |
| [Garment design](cloth.md#garments-calibration-and-learning) | [Patterns and seams](cloth.md#patterns-and-seams) · [Motion capture and material calibration](cloth.md#capture-materials-and-inverse-problems) | [Experimental identification](inverse.md#material-and-system-identification) · [Virtual try-on](learning.md#cloth-and-garments) |

#### Liquids and gases

| [Flow](fluids.md#phenomena-index) | [Interfaces and flow methods](fluids.md#method-index) | Related problems |
| --- | --- | --- |
| [Free-surface liquids](fluids.md#liquids-oceans-and-gasliquid-interfaces) | [VOF, level sets and dynamic meshes](fluids.md#free-surfaces-and-multiple-scales) · [Particle surface reconstruction](fluids.md#surface-reconstruction) | [Thin layers and anisotropic kernels](sph.md#thin-layers-and-surface-reconstruction) · [Multimaterial interfaces](coupling.md#interface-tracking) |
| Drops and films | [Surface tension and wetting](fluids.md#surface-tension-and-wetting) · [Viscous threads, sheets and soap films](fluids.md#filaments-sheets-and-liquid-films) · [Surface flows](fluids.md#surface-flows) | [Contact angles and capillarity](coupling.md#capillarity-and-contact-lines) · [Particle surface forces](sph.md#surface-tension-and-wetting) |
| Bubbles and splashes | [Entrainment, foam and whitewater](fluids.md#bubbles-foam-and-whitewater) · [Air pockets and films](coupling.md#bubbles-and-films) | [Bubble oscillations](sound.md#bubble-acoustics) · [Rain and surf sounds](sound.md#liquids-and-precipitation) |
| Oceans and rivers | [Wave spectra, dispersion and shallow water](fluids.md#ocean-waves-and-shallow-water) · [Breaking waves, wakes and local 3D simulation](fluids.md#breaking-waves-and-multiscale-water) | [Channel evolution](terrain.md#channels-and-alluvial-landforms) · [Sediment transport](coupling.md#sediment-and-multiphase-granular-flow) |
| [Smoke and fire](fluids.md#smoke-fire-and-the-atmosphere) | [Smoke, combustion and explosions](fluids.md#smoke-and-combustion) · [Clouds and near-surface winds](fluids.md#clouds-and-the-atmosphere) · [Vortices and turbulence](fluids.md#vortices-and-turbulence) | [Reactive transport](coupling.md#reactions-and-combustion) · [Wildfire spread](terrain.md#vegetation-combustion-and-wildfire) · [Aeroacoustics](sound.md#aeroacoustics-and-combustion) |
| [Mixtures and complex fluids](fluids.md#multiphase-and-complex-fluids) | [Stratification and mixing](fluids.md#multiphase-flow-and-miscibility) · [Boiling and condensation](fluids.md#phase-change-and-heat-transport) · [Viscosity and non-Newtonian fluids](fluids.md#viscosity-and-non-newtonian-fluids) | [Ferrofluids](fluids.md#ferrofluids) · [SPH mixtures](sph.md#multiphase-and-non-newtonian-fluids) · [Viscoelasticity and phase change](mpm.md#viscoelasticity-and-multiphysics-materials) |
| [Fluids coupled to other media](fluids.md#fluids-coupled-to-other-media) | [Fluid–structure interaction](fluids.md#fluidstructure-interaction) · [Wet hair, cloth and porous media](fluids.md#hair-fabric-and-porous-media) | [Coupled pressure and contact solves](coupling.md#coupled-pressure-and-contact-solves) · [Pore flow](mpm.md#pore-flow-and-wet-grains) |
| [Flow capture and editing](fluids.md#control-observations-and-data-driven-methods) | [Video and tomography](fluids.md#reconstruction-and-parameter-identification) · [Keyframes, guidance and brushes](fluids.md#motion-control-and-editing) · [Sparse volumes with OpenVDB](fluids.md#volume-data-and-images) | [Differentiable fluids](fluids.md#differentiable-fluids-and-optimization) · [Learned solvers and detail synthesis](fluids.md#learned-solvers-and-detail-synthesis) |

#### Sand, snow and grains

| Material and scale | Constitutive laws and evolution | Discretization and coupling |
| --- | --- | --- |
| [Granular piles](mpm.md#sand-snow-and-granular-materials) | [Grain and continuum scales](mpm.md#scales-and-constitutive-models) · [Discrete elements (DEM), friction and cohesion](mpm.md#discrete-elements-and-grain-contacts) | [Transitions between grains and continua](mpm.md#transitions-between-grains-and-continua) · [Compliant contact](contact.md#compliance-and-contact-patches) |
| Dry sand and soil | [μ(I) rheology and Drucker–Prager plasticity](mpm.md#dry-sand-and-continuum-rheology) · [Mohr–Coulomb and Cam-Clay](mpm.md#elastoplasticity-and-yield-criteria) | [Material points](mpm.md#material-point-method-mpm) · [Multimaterial contact](mpm.md#contact-and-material-separation) |
| Avalanches and powder snow | [Compaction, weak-layer failure and suspension](mpm.md#snow-and-avalanches) · [Damage and cracks](mpm.md#cracks-and-damage) | [Snow cover and glaciers](terrain.md#windblown-sand-snow-and-ice) · [Adaptive MPM](mpm.md#parallelism-and-adaptivity) |
| Wet sand and mud | [Saturated soils, liquid bridges and landslides](mpm.md#pore-flow-and-wet-grains) · [Air, water and grains](coupling.md#sediment-and-multiphase-granular-flow) | [Porous media in SPH](sph.md#heat-transport-and-porous-media) · [Erosion and deposition](terrain.md#hydraulic-erosion-and-sediment) |

#### Terrain and vegetation

| Subject | Generation and evolution | Observation and interaction |
| --- | --- | --- |
| [Landform evolution](terrain.md#landform-evolution) | [Height fields, layers and volumes](terrain.md#surface-representation-and-geometry) · [Tectonic uplift and river incision](terrain.md#tectonics-and-river-incision) | [Sketches and feature curves](terrain.md#terrain-generation-and-editing) · [Inverse erosion and terrain synthesis](terrain.md#inverse-and-data-driven-terrain-modeling) |
| Watersheds and riverbeds | [D8, D∞ and Priority-Flood](terrain.md#drainage-extraction-and-terrain-metrics) · [Meanders and alluvium](terrain.md#channels-and-alluvial-landforms) | [Hydraulic erosion](terrain.md#hydraulic-erosion-and-sediment) · [Shallow water equations](fluids.md#ocean-waves-and-shallow-water) |
| Slopes and windblown sand | [Weathering, seepage failure and slope relaxation](terrain.md#hillslopes-and-weathering) · [Dunes and glacial erosion](terrain.md#windblown-sand-snow-and-ice) | [Dry sand flow](mpm.md#dry-sand-and-continuum-rheology) · [Avalanches](mpm.md#snow-and-avalanches) |
| [Plant growth](terrain.md#growth-and-wind-driven-motion) | [L-systems, space colonization and branching](terrain.md#plant-morphology-and-development) · [Tropisms, light and resource allocation](terrain.md#environmental-response-and-resource-allocation) | [Point clouds to simulation-ready plants](terrain.md#plant-reconstruction-and-editing) · [Competition in plant communities](terrain.md#plant-communities-and-terrain-feedback) |
| Wind and wildfire | [Branch and leaf mechanics in wind animation](terrain.md#branch-and-leaf-mechanics-in-wind-animation) · [Burning vegetation](terrain.md#vegetation-combustion-and-wildfire) | [Elastic rods](cloth.md#centerlines-cross-sections-and-material-frames) · [Atmospheric flow](fluids.md#clouds-and-the-atmosphere) · [Heat and reactions](coupling.md#reactions-and-combustion) |

#### Sound sources and propagation

| Stage | Models and algorithms | Related phenomena and tasks |
| --- | --- | --- |
| [Contact sound](sound.md#from-motion-to-sound) | [Impacts, rolling and sliding](sound.md#impact-and-sustained-contact) · [Shells, cloth and fracture](sound.md#thin-structures-and-fracture) | [Impact impulses](rigid.md#impact-and-restitution) · [Breakup](solids.md#fragments-and-fracture-control) · [Crumpling](cloth.md#wrinkles-folds-and-failure) |
| Flow noise | [Bubble resonance](sound.md#bubble-acoustics) · [Liquids and precipitation](sound.md#liquids-and-precipitation) · [Flow noise and combustion](sound.md#aeroacoustics-and-combustion) | [Entrainment and bubble clouds](fluids.md#bubbles-foam-and-whitewater) · [Flames](fluids.md#smoke-and-combustion) |
| [Vibration and radiation](sound.md#modes-propagation-and-reconstruction) | [Modal sound and mode compression](sound.md#vibration-modes-and-reduction) · [FEM, BEM and precomputed acoustic transfer (PAT)](sound.md#sound-radiation-and-transfer) | [Moving boundaries](sound.md#moving-boundaries-and-wave-sources) · [Elastic modes](solids.md#modes-subspaces-and-hyper-reduction) |
| Propagation | [Rays, image sources and diffraction](sound.md#geometric-acoustics) · [Finite-difference time-domain methods (FDTD)](sound.md#wave-propagation) · [Hybrid solvers and reverberation](sound.md#hybrid-solvers-and-reverberation) | [Dynamic scenes](sound.md#precomputed-propagation-and-dynamic-scenes) · [HRTFs and Ambisonics](sound.md#binaural-and-spatial-audio) |
| Foley and design | [Object identification and inverse Foley](sound.md#object-identification-and-inverse-foley) · [Learning sound sources from video and audio](sound.md#data-driven-sound-sources) · [Material and geometry design](sound.md#material-and-geometry-design) | [Sound fields and gradients](sound.md#sound-field-reconstruction-and-differentiable-acoustics) · [Audiovisual evaluation](sound.md#auditory-and-audiovisual-evaluation) |

#### Characters and biological motion

| [Subject and task](characters.md#problem-index) | Motion and control | Motion and interaction |
| --- | --- | --- |
| [Skeletons and actuation](characters.md#dynamics-and-policy-roles) | [States and controls](characters.md#states-and-controls) · [Joint torques, stable PD and reaction forces](characters.md#skeletons-actuation-and-reactions) | [Recursive dynamics](rigid.md#forward-and-inverse-dynamics) · [Friction cones](contact.md#friction-cones-and-nonsmooth-solvers) |
| [Balance and gait](characters.md#dynamics-and-control) | [SIMBICON and disturbance rejection](characters.md#feedback-and-gait) · [Trajectory optimization and inverse control](characters.md#trajectory-optimization-and-inverse-control) | [Task space and model predictive control (MPC)](characters.md#task-space-and-online-planning) |
| [Physics-based imitation](characters.md#motion-representation-and-physics-based-imitation) | [Motion graphs and matching](characters.md#motion-data-and-reference-generation) · [Reinforcement learning and DeepMimic](characters.md#reinforcement-learning-and-motion-tracking) | [AMP, skill composition and diffusion policies](characters.md#motion-priors-and-skill-composition) |
| [Hands and interaction](characters.md#manipulation-and-interaction) | [Grasping and human–object contact](characters.md#end-effector-contact-and-manipulation) · [Paired interactions and retargeting](characters.md#interpersonal-interaction-and-retargeting) | [Contact planning](inverse.md#rigid-body-and-character-control) · [Robot control](learning.md#character-and-robot-control) |
| [Muscles and soft tissue](characters.md#soft-tissue-and-biomimetics) | [Muscles and tendons](characters.md#muscles-and-tendons) · [Inverse biomechanics and optimal control](characters.md#motor-control-and-inverse-musculoskeletal-modeling) | [Skinning and volumetric tissue](characters.md#volumetric-tissue-and-skin) · [Faces, eyes and hands](characters.md#faces-eyes-and-hands) |
| [Animals, soft bodies and crowds](characters.md#animals-soft-bodies-and-crowds) | [Evolving morphology and gait](characters.md#morphology-and-legged-locomotion) · [Swimming, flight and passive propulsion](characters.md#swimming-flight-and-passive-motion) | [Boids, continuum crowds and ORCA](characters.md#crowds-and-collision-avoidance) · [Fluid–structure interaction](coupling.md#incompressible-flow-and-moving-solids) |

[Back to research map](#research-map) · [Case studies](#case-studies) · [Resources by topic](#resources-by-topic)

### Cross-cutting problems

#### Collisions and friction

| [Collision and contact](contact.md#collision-detection-and-contact-response) | [Conditions and algorithms](contact.md#problem-index) | Applications |
| --- | --- | --- |
| [Geometric queries](contact.md#geometric-queries) | [Broad phase, SAP, BVH and SAT](contact.md#broad-phase-and-bounding-volume-hierarchies) · [Narrow phase, GJK, EPA and distance fields](contact.md#narrow-phase-distance-and-penetration-depth) | [Self-collision and contact manifolds](contact.md#self-collision-and-contact-manifolds) · [Parallel cloth collisions](cloth.md#friction-and-parallel-collision-handling) |
| [Continuous collision detection (CCD)](contact.md#continuous-collision-detection) | [Vertex–face, edge–edge and finite clearance](contact.md#trajectories-and-primitives) · [Interval inclusion and exact predicates](contact.md#deformable-meshes-and-exact-predicates) | [Conservative advancement and SDFs](contact.md#rigid-bodies-and-nonlinear-trajectories) · [Joint trajectories](rigid.md#rotational-trajectories-and-nonpenetration) |
| [Normal response](contact.md#response-models) | [Signorini conditions and restitution](contact.md#normal-and-tangential-conditions) · [Impulses and LCPs](contact.md#rigid-impacts-and-constraint-forces) | [Hertz contact and patches](contact.md#compliance-and-contact-patches) · [Grain collisions](mpm.md#discrete-elements-and-grain-contacts) |
| [Friction and sliding](contact.md#friction-and-validation) | [Coulomb friction and rolling resistance](contact.md#normal-and-tangential-conditions) · [Friction cones and nonsmooth Newton methods](contact.md#friction-cones-and-nonsmooth-solvers) | [Frictional time stepping](integration.md#friction-and-contact) · [Hair friction](cloth.md#hair-bundles-friction-and-liquids) |
| [Dense contact and overlap](contact.md#multiple-contacts-and-initial-intersections) | [Impact zones and dense contact](contact.md#simultaneous-impacts-and-dense-contact) · [Intersection analysis and untangling](contact.md#intersection-curves-sidedness-and-untangling) | [Stacking](rigid.md#stacking-and-iterative-solvers) · [Layered dressing](cloth.md#preventing-penetration-and-resolving-initial-intersections) |
| [Incremental potential contact (IPC)](contact.md#incremental-potential-contact-ipc) | [Barriers and safe step sizes](contact.md#computational-steps) · [C-IPC and rigid IPC](contact.md#literature-and-implementations) · [Parallel optimization and barrier-free methods](contact.md#parallel-optimization-and-barrier-free-methods) | [Geometric feasibility](integration.md#incremental-potentials-and-geometric-feasibility) · [Contact potentials and gradients](contact.md#contact-potentials-and-gradients) |
| [Mixed media](contact.md#contact-across-media) | [Rigid and deformable bodies, rods and shells](coupling.md#heterogeneous-solids-and-friction) · [Pressure, viscosity and contact](coupling.md#coupled-pressure-and-contact-solves) | [Material separation](mpm.md#contact-and-material-separation) · [Particles and rigid bodies](sph.md#two-way-momentum-exchange) |

#### Multiphysics and interfaces

| [Coupled system](coupling.md#multiphysics-coupling-and-phase-change) | Exchanged quantities and boundary conditions | Methods |
| --- | --- | --- |
| [Interface exchange](coupling.md#representative-problems) | [Forces and fluxes](models.md#exchange-between-materials) · [No-slip, jumps and open boundaries](coupling.md#boundary-conditions-and-exchange) | [Partitioned and monolithic solvers, added mass](coupling.md#coupling-strategies) · [Coupled time stepping](integration.md#coupled-time-stepping) |
| [Interfaces and topology changes](coupling.md#interfaces-boundaries-and-topology-changes) | [VOF, level sets and front tracking](coupling.md#interface-tracking) · [Moving boundaries](models.md#moving-boundaries-and-interfaces) | [Splitting, merging and remeshing](coupling.md#topology-updates) · [Cutting solids](solids.md#tool-cutting-and-topology-updates) |
| Fluid–structure interaction (FSI) | [Moving solids and two-way pressure coupling](coupling.md#incompressible-flow-and-moving-solids) · [Large-deformation solids](fluids.md#fluidstructure-interaction) · [Shells and wet cloth](cloth.md#sheets-coupled-to-other-media) | [Coupling SPH, FEM and MPM](coupling.md#particles-and-mixed-discretizations) · [Two-way momentum exchange](sph.md#two-way-momentum-exchange) |
| Multiphase mixtures | [Pressure jumps and surface tension](coupling.md#multiphase-flow-and-surface-tension) · [Species transport and free energy](coupling.md#mixtures-and-species-transport) | [Dispersed and stratified phases](fluids.md#multiphase-flow-and-miscibility) · [Multiphase particles](sph.md#multiphase-and-non-newtonian-fluids) |
| Wetting and seepage | [Triple lines and adhesion](coupling.md#capillarity-and-contact-lines) · [Surfactants and films](coupling.md#bubbles-and-films) | [Porous bodies and wet fibers](coupling.md#wet-fibers-and-porous-media) · [Capillary bridges and sediment](coupling.md#sediment-and-multiphase-granular-flow) |
| Heat and reactions | [Latent heat, freezing and evaporation](coupling.md#heat-transport-and-phase-change) · [Flame propagation and surface combustion](coupling.md#reactions-and-combustion) | [Particle heat transport](sph.md#heat-transport-and-porous-media) · [Heat and mechanics](mpm.md#viscoelasticity-and-multiphysics-materials) · [Wildfires](terrain.md#vegetation-combustion-and-wildfire) |
| Field forces | [Breakdown and magnetic forces](coupling.md#electromagnetic-fields-and-mechanics) · [Magnetic free surfaces](fluids.md#ferrofluids) | [Magnetic shells](solids.md#active-materials-and-fluidstructure-interaction) · [Magnetic rigid bodies](rigid.md#fluids-fields-and-fracture) |
| Scales and subdomains | [Near and far fields, discrete and continuum coupling](coupling.md#multiscale-and-distributed-coupling) · [Particles and background grids](models.md#particles-and-background-grids) | [Height fields and breaking waves](fluids.md#breaking-waves-and-multiscale-water) · [Interdomain data exchange](solvers.md#parallelism-and-load-balancing) |

#### Inverse problems, design and control

| [Inverse problems](inverse.md#control-design-and-inverse-problems) | [Unknowns and solvers](inverse.md#method-index) | [Observations and applications](inverse.md#problem-index) |
| --- | --- | --- |
| [Parameter fitting](inverse.md#experiments-observations-and-reconstruction) | [Parameters, observations and priors](inverse.md#parameterization-and-observations) · [Identifiability](inverse.md#identification-and-validation) · [Ensemble filtering and CMA-ES](inverse.md#solution-strategies) | [Material and system identification](inverse.md#material-and-system-identification) · [Calibration and uncertainty](models.md#calibration-and-uncertainty) |
| Scene capture | [Images, depth and volumes](inverse.md#images-and-volume-data) · [Sound and cross-modal observations](inverse.md#sound-and-cross-modal-observations) | [Smoke density](fluids.md#reconstruction-and-parameter-identification) · [Plant geometry](terrain.md#plant-reconstruction-and-editing) · [Sound inversion](sound.md#object-identification-and-inverse-foley) |
| [Motion control](inverse.md#motion-and-control) | [Spacetime constraints and trajectory optimization](inverse.md#spacetime-control-and-trajectory-optimization) · [Rigid body and character control](inverse.md#rigid-body-and-character-control) | [Motion editing](rigid.md#trajectory-editing-and-inverse-search) · [Inverse control](characters.md#trajectory-optimization-and-inverse-control) · [Dexterous manipulation](characters.md#end-effector-contact-and-manipulation) |
| Art direction | [Target shapes, densities and control forces](inverse.md#deformation-and-fluid-control) · [Flow guidance and detail preservation](fluids.md#motion-control-and-editing) | [Fracture direction design](solids.md#fragments-and-fracture-control) · [Terrain editing](terrain.md#terrain-generation-and-editing) · [Timbre design](sound.md#material-and-geometry-design) |
| [Shape design](inverse.md#geometry-materials-and-fabrication) | [Inverse elasticity and rest shapes](inverse.md#rest-shapes-and-predeformation) · [Topology and material design](inverse.md#topology-and-material-design) | [Sag-free initialization](cloth.md#hair-geometry-and-rest-shapes) · [Patterns](cloth.md#patterns-and-seams) · [Material design](solids.md#measurements-and-material-design) |
| Soft robotics | [Morphology search, compliant mechanisms and pneumatic actuation](inverse.md#mechanisms-and-soft-robots) · [Morphology and gait co-design](characters.md#morphology-and-legged-locomotion) | [Soft body control](learning.md#fluid-and-soft-body-control) · [Differentiable MPM](mpm.md#differentiable-simulation-and-material-identification) |

#### Differentiable simulation

| [Quantity](inverse.md#differentiable-simulation) | Derivatives and algorithms | Applications and checks |
| --- | --- | --- |
| States and residuals | [JVPs, VJPs, unrolling and implicit differentiation](inverse.md#derivative-quantities) · [Linear systems and trajectory adjoints](inverse.md#residuals-trajectories-and-events) | [Automatic differentiation and checkpointing](inverse.md#representative-approaches) · [Gradient checks](inverse.md#gradient-checks) |
| Contact and events | [Friction and event timing](inverse.md#differentiating-rigid-motion-friction-and-contact) · [Contact gradients](contact.md#contact-potentials-and-gradients) | [Multibody derivatives](rigid.md#derivatives-of-dynamics) · [Differentiable deformation](solids.md#differentiable-deformation-and-self-contact) · [Fabric parameter fitting](cloth.md#capture-materials-and-inverse-problems) |
| Fields and particles | [Differentiating fluids and particles](inverse.md#differentiating-fluids-and-particles) · [Flow maps and adjoint control](fluids.md#differentiable-fluids-and-optimization) | [Differentiable SPH](sph.md#control-and-differentiable-simulation) · [Material identification](mpm.md#differentiable-simulation-and-material-identification) · [Differentiable acoustics](sound.md#sound-field-reconstruction-and-differentiable-acoustics) |

#### Animation production and detail

| Input | Representation and actuation | Geometry and appearance |
| --- | --- | --- |
| Surface models | [Volume meshing](solids.md#volume-meshes-and-complex-boundaries) · [Unfitted embedding](models.md#embedded-and-unfitted-discretizations) | [Deformation graphs, weights and display surfaces](models.md#geometry-and-state-representations) |
| Characters and garments | [Motion capture and references](characters.md#motion-data-and-reference-generation) · [Patterns and seams](cloth.md#patterns-and-seams) | [Dual quaternion skinning and skin deformation](characters.md#volumetric-tissue-and-skin) · [Wrinkle transfer](cloth.md#reduction-detail-transfer-and-prediction) |
| Hair and vegetation | [Hair rest shapes](cloth.md#hair-geometry-and-rest-shapes) · [Point clouds and simulation-ready plants](terrain.md#plant-reconstruction-and-editing) | [Guide hair interpolation](cloth.md#hair-bundles-friction-and-liquids) · [Wind-driven motion](terrain.md#branch-and-leaf-mechanics-in-wind-animation) |
| Fluid particles and volumes | [Isosurfaces and screen-space reconstruction](fluids.md#surface-reconstruction) · [Volumes and participating media](fluids.md#volume-data-and-images) | [Upsampling and style transfer](learning.md#flow-detail-and-interfaces) · [Spray and whitewater](fluids.md#bubbles-foam-and-whitewater) |
| Scenes and caches | [Alembic, OpenUSD and UsdPhysics](software.md#production-and-experimentation) · [Units and scale](models.md#dimensions-and-similarity) | [Sparse voxels](solvers.md#sparse-storage-and-assembly) · [OpenVDB and NanoVDB](fluids.md#volume-data-and-images) |

[Back to research map](#research-map) · [Case studies](#case-studies) · [Resources by topic](#resources-by-topic)

### Computational methods

#### Modeling and spatial discretization

| [Modeling and geometry](models.md#physical-models-and-geometric-representations) | [States and discretization](models.md#method-index) | [Systems](models.md#problem-index) |
| --- | --- | --- |
| Equations and scale | [Discrete and continuum mechanics](models.md#motion-and-materials) · [Dimensional analysis, Reynolds and Froude numbers](models.md#dimensions-and-similarity) | [Rotational inertia](rigid.md#mass-inertia-and-rotation) · [Euler, Navier–Stokes and compressible flow](fluids.md#equations-and-representations) |
| Material laws | [Energy and material history](models.md#strain-and-constitutive-laws) · [Curves, membranes and shells](models.md#curves-and-shells) | [Hyperelastic FEM](solids.md#selected-papers) · [Curvature energy](cloth.md#shell-energies-and-curvature) · [Rod bending and twist](cloth.md#centerlines-cross-sections-and-material-frames) |
| Kinematics | [Lagrangian, Eulerian, ALE and embedded surfaces](models.md#geometry-and-state-representations) · [Delaunay and volume meshing](models.md#mesh-generation-and-discrete-geometry) | [Complex boundaries](solids.md#volume-meshes-and-complex-boundaries) · [Terrain geometry](terrain.md#surface-representation-and-geometry) |
| [Meshes and spatial operators](models.md#meshes-and-spatial-operators) | [Discrete Laplacians and exterior derivatives](models.md#discrete-geometric-operators) · [Finite differences (FDM), finite volumes (FVM) and spectral methods](models.md#grid-and-mesh-discretization) | [MAC grids, DG and virtual elements (VEM)](fluids.md#grids-and-geometric-discretization) · [Surface flow](fluids.md#surface-flows) |
| Weak forms | [Mixed FEM and volumetric locking](models.md#volume-discretization-and-locking) · [Unfitted meshes, BEM and XFEM](models.md#embedded-and-unfitted-discretizations) | [Element quadrature](solids.md#elements-and-numerical-integration) · [Cutting](solids.md#tool-cutting-and-topology-updates) · [Acoustic radiation](sound.md#sound-radiation-and-transfer) |
| [Particles, fields and interfaces](models.md#particles-fields-and-interfaces) | [Kernel methods and meshfree methods](models.md#kernel-approximation-and-meshfree-methods) · [Particle–grid transfers](models.md#particles-and-background-grids) · [Explicit and implicit interfaces](models.md#moving-boundaries-and-interfaces) | [SPH and MPS](fluids.md#particle-fluids-and-incompressibility) · [Point-based solids](solids.md#meshfree-eulerian-and-boundary-methods) |

#### Transport and pressure

| [Flow problem](fluids.md#physical-models-and-spatial-discretization) | Algorithms | Related methods |
| --- | --- | --- |
| [Advection](fluids.md#transport-pressure-and-vorticity) | [Semi-Lagrangian advection, Stable Fluids, BFECC and MacCormack](fluids.md#advection-and-numerical-dissipation) | [Conservative transport](models.md#pressure-projection-and-transport) · [Operator splitting](integration.md#operator-splitting) |
| Long-time transport | [Flow maps, BiMocq² and covectors](fluids.md#flow-maps) | [Neural and particle flow maps (NFM, PFM)](fluids.md#open-source-implementations) · [Flow map derivatives](fluids.md#differentiable-fluids-and-optimization) |
| Pressure solve | [Pressure projection, GFM and cut cells](fluids.md#pressure-projection-and-boundaries) · [Divergence and density constraints](integration.md#pressure-and-density-constraints) | [Pressure and viscosity systems](solvers.md#pressure-and-diffusion) · [Boundary conditions](coupling.md#boundary-conditions-and-exchange) |
| Vortices | [Vorticity confinement, particles, filaments and sheets](fluids.md#vortices-and-turbulence) · [Particle viscosity and vorticity refinement](sph.md#viscosity-and-vorticity) | [Spectral reduction](fluids.md#reduced-and-spectral-models) · [Coarse-grid corrections](learning.md#discrete-operators-closures-and-corrections) |
| Kinetic methods | [Lattice Boltzmann method (LBM)](fluids.md#lattice-boltzmann-methods) · [Kinetic flux reconstruction](fluids.md#grids-and-geometric-discretization) | [Multiphase kinetics](coupling.md#multiphase-flow-and-surface-tension) · [Solid boundary coupling](coupling.md#particles-and-mixed-discretizations) |

#### Particles and grids

| Method | Discretization and updates | Boundaries, errors and applications |
| --- | --- | --- |
| [SPH](sph.md#scope-of-particle-discretization) | [Kernels, consistency, δ-SPH and particle shifting](sph.md#kernels-and-particle-distributions) · [Neighbor search and adaptivity](sph.md#neighborhood-search-and-adaptivity) | [Elastic solids and grains](sph.md#elastic-solids-and-grains) · [Free surfaces](sph.md#thin-layers-and-surface-reconstruction) |
| SPH pressure solvers | [WCSPH, PCISPH, PBF, IISPH and DFSPH](sph.md#pressure-and-incompressibility) | [Density and divergence projections](integration.md#pressure-and-density-constraints) · [Dam breaks and hydrostatics](sph.md#data-and-benchmarks) |
| [SPH walls and coupling](sph.md#viscosity-boundaries-and-coupling) | [Ghost particles, density and volume maps, open boundaries](sph.md#walls-and-open-boundaries) · [Two-way forces](sph.md#two-way-momentum-exchange) | [Wetting](sph.md#surface-tension-and-wetting) · [Non-Newtonian flow](sph.md#multiphase-and-non-newtonian-fluids) · [Heat and seepage](sph.md#heat-transport-and-porous-media) |
| Particle–grid transfers | [PIC, FLIP, APIC and higher-order transfers](fluids.md#particlegrid-transfers) · [PolyPIC, angular momentum and dissipation](mpm.md#transfer-and-material-errors) | [Spacetime transfers](models.md#particles-and-background-grids) · [Fluid MPM](fluids.md#material-points-for-fluids) |
| [Material point method (MPM)](mpm.md#material-point-method-mpm) | [P2G, grid update and G2P](mpm.md#basic-formulation) · [GIMP, CPDI, MLS-MPM and CPIC](mpm.md#selected-papers) | [Quadrature, grid crossing and locking](mpm.md#quadrature-and-grid-crossing) · [USF, USL and MUSL stress updates](mpm.md#time-integration-and-stability) |
| History and splitting | [Yield criteria](mpm.md#elastoplasticity-and-yield-criteria) · [Multimaterial friction](mpm.md#contact-and-material-separation) · [Explicit cracks and phase fields](mpm.md#cracks-and-damage) | [Multiphysics materials](mpm.md#viscoelasticity-and-multiphysics-materials) · [FEM–MPM coupling](coupling.md#heterogeneous-solids-and-friction) |

#### Time integration and constraints

| [Time stepping](integration.md#time-integration-and-stability) | [Formulations and algorithms](integration.md#method-index) | [Systems and constraints](integration.md#problem-index) |
| --- | --- | --- |
| One-step and multistep methods | [Euler, Verlet and Newmark](integration.md#method-comparison) · [Runge–Kutta, BDF and stability regions](integration.md#one-step-and-multistep-methods-and-stability-regions) | [CFL condition and dissipation](integration.md#stiffness-and-numerical-dissipation) · [Step size and iteration error](integration.md#time-step-and-iteration-errors) |
| Geometric and variational methods | [Discrete action, symplectic structure and momentum](integration.md#geometric-and-variational-integration) · [Backward Euler and incremental potentials](integration.md#from-time-stepping-to-optimization) | [Lie group integration](rigid.md#geometric-integration-and-orientation-constraints) · [Nonlinear elasticity](solids.md#elastic-time-steps-and-nonlinear-iterations) |
| Stiffness and stability | [Explicit, symplectic and implicit Euler](integration.md#method-comparison) · [Generalized-α and exponential integrators](integration.md#stiffness-and-numerical-dissipation) | [Implicit cloth](cloth.md#implicit-updates-and-projection) · [MPM stability](mpm.md#time-integration-and-stability) |
| [Splitting and multiple rates](integration.md#splitting-projection-and-multiscale-time-stepping) | [Strang splitting and IMEX](integration.md#operator-splitting) · [Substeps, local time steps and asynchronous updates](integration.md#multirate-and-asynchronous-updates) | [Coupled time stepping](integration.md#coupled-time-stepping) · [Asynchronous contact](contact.md#simultaneous-impacts-and-dense-contact) |
| [Projection](integration.md#constraints-projection-and-optimization) | [Holonomic, nonholonomic and compliant constraints](integration.md#constraint-formulations) · [Baumgarte, SHAKE and RATTLE](integration.md#drift-and-consistent-initialization) | [Joint drift](rigid.md#closed-loops-joints-and-actuation) · [Multipliers and saddle points](solvers.md#saddle-point-and-constrained-systems) |
| Position and strain | [Position-based dynamics (PBD, XPBD)](integration.md#pbd-and-xpbd) · [Discrete material constraints](integration.md#discrete-material-constraints) | [Cloth strain limiting](cloth.md#implicit-updates-and-projection) · [Position-based fluids (PBF)](sph.md#pressure-and-incompressibility) |
| Local–global iterations | [Projective dynamics (PD) and ADMM](integration.md#projective-dynamics-and-extensions) · [Local projection and global system](integration.md#local-and-global-updates) | [Block and primal–dual updates](integration.md#block-and-primaldual-updates) · [Fixed-point acceleration](solvers.md#acceleration-and-splitting) |
| [Impacts](integration.md#nonsmooth-events-and-contact) | [Event-driven and fixed steps](integration.md#collisions-and-time-stepping) · [Impulse and friction](integration.md#friction-and-contact) | [Incremental potentials and geometric feasibility](integration.md#incremental-potentials-and-geometric-feasibility) · [Continuous detection](contact.md#continuous-collision-detection) |

#### Linear and nonlinear solvers

| [System](solvers.md#numerical-solvers-and-optimization) | [Algorithms](solvers.md#method-index) | [Structure and applications](solvers.md#problem-index) |
| --- | --- | --- |
| Sparse direct methods | [Cholesky, LDLᵀ, LU and QR](solvers.md#linear-systems-and-preconditioning) · [Sparse factor updates and reuse](solvers.md#sparse-direct-methods) | [Global PD solve](integration.md#local-and-global-updates) |
| Linear iterations | [Krylov methods, CG, MINRES, GMRES and LSQR](solvers.md#krylov-subspace-methods) | [Positive definiteness and PCG](solvers.md#linear-systems-and-preconditioning) · [Jacobi, IC and ILU](solvers.md#preconditioning-and-smoothing) |
| Elliptic equations | [Pressure and diffusion](solvers.md#pressure-and-diffusion) · [Multilevel solvers and domain decomposition](solvers.md#multilevel-solvers-and-domain-decomposition) · [Geometric and algebraic multigrid (AMG)](solvers.md#geometric-and-algebraic-multigrid) | [Pressure boundaries](fluids.md#pressure-projection-and-boundaries) · [Mixed elasticity](solids.md#near-incompressibility-and-locking) |
| KKT systems | [Saddle points and Schur complements](solvers.md#saddle-point-and-constrained-systems) · [Primal–dual iterations](integration.md#block-and-primaldual-updates) | [Joint trees](rigid.md#forward-and-inverse-dynamics) · [Mixed FEM](models.md#volume-discretization-and-locking) |
| Nonlinear solves | [Inexact Newton, L-BFGS, Gauss–Newton and SQP](solvers.md#nonlinear-and-block-iterations) | [Projected Newton and Hessian modification](solvers.md#curvature-and-newton-directions) · [Elasticity solvers](solids.md#elastic-time-steps-and-nonlinear-iterations) |
| Splitting and block iterations | [ADMM and Anderson acceleration](solvers.md#acceleration-and-splitting) · [Vertex block descent (VBD, AVBD)](solvers.md#nonlinear-and-block-iterations) | [Multicolor and primal–dual updates](integration.md#block-and-primaldual-updates) |
| Unilateral contact and friction | [Active sets, projected Gauss–Seidel (PGS) and interior-point methods](solvers.md#contact-iterations) · [Nonsmooth Newton](contact.md#friction-cones-and-nonsmooth-solvers) | [LCPs and friction](rigid.md#contact-forces-and-complementarity-time-stepping) · [Feasibility and termination](solvers.md#convergence-and-stopping-criteria) |

#### Reduction, adaptivity and parallelism

| [Scale and cost](solvers.md#reduction-adaptivity-and-parallel-computing) | Algorithms and data structures | Applications |
| --- | --- | --- |
| [Reduction and POD](solvers.md#model-reduction-and-adaptivity) | [Bases, sparse quadrature and DEIM](solvers.md#bases-and-sampling) · [Contact and local full-space solves](solvers.md#contact-and-nonlinear-reduction) | [Modes and subspaces](solids.md#modes-subspaces-and-hyper-reduction) · [Nonlinear reduction](learning.md#latent-spaces-and-continuous-representations) |
| Reduced fluids | [Snapshot projection, eigenfields and local spectral bases](solvers.md#fluid-and-spectral-reduction) · [Spectral and reduced simulation](fluids.md#reduced-and-spectral-models) | [Reduced control](fluids.md#differentiable-fluids-and-optimization) · [Latent fluid models](learning.md#grids-and-fluid-fields) |
| Adaptive discretization | [Local refinement, remeshing and rigidification](solvers.md#adaptive-discretization) · [Shell refinement](cloth.md#mesh-adaptation-and-solver-scalability) | [Particle splitting and merging](sph.md#neighborhood-search-and-adaptivity) · [Sparse grids and local refinement](fluids.md#adaptive-and-parallel-computation) |
| [Computer architecture](solvers.md#computer-architecture) | [Matrix-free operators and partial assembly](solvers.md#matrix-free-operators-and-partial-assembly) · [Sparse storage, SPGrid and Taichi](solvers.md#sparse-storage-and-assembly) | [Multicore, SIMD and GPU](solvers.md#multicore-processors-vectorization-and-gpus) · [Parallel libraries](software.md#linear-algebra-and-parallel-tools) |
| Distributed computing | [Load balancing, time parallelism and multiple GPUs](solvers.md#parallelism-and-load-balancing) · [Coupled subdomains](coupling.md#multiscale-and-distributed-coupling) | [Sparse MPM grids](mpm.md#parallelism-and-adaptivity) · [Multi-GPU collisions](cloth.md#friction-and-parallel-collision-handling) |

[Back to research map](#research-map) · [Case studies](#case-studies) · [Resources by topic](#resources-by-topic)

### Data-driven and learned simulation

#### Constitutive models and dynamics

| [Learning target](learning.md#problem-index) | [Representation and methods](learning.md#method-index) | Physical systems |
| --- | --- | --- |
| [Materials](learning.md#materials-and-constitutive-laws) | [Measurements and neural constitutive laws](learning.md#measurements-and-constitutive-modeling) · [Data-driven homogenization](learning.md#homogenization-and-multiscale-modeling) | [Hyperelastic calibration](solids.md#measurements-and-material-design) · [Yarn to cloth](cloth.md#homogenization-and-geometric-reconstruction) · [Stress fitting](mpm.md#differentiable-simulation-and-material-identification) |
| [State evolution](learning.md#state-representation-and-evolution) | [States and prediction targets](learning.md#states-and-prediction-targets) · [Sparse identification, neural ODEs and Hamiltonian networks](learning.md#structural-priors-and-dynamics-discovery) | [Grids and fluid fields](learning.md#grids-and-fluid-fields) · [Motion sequences](characters.md#motion-data-and-reference-generation) |
| Graph networks and particles | [Continuous convolutions, GNS and MeshGraphNets](learning.md#particles-and-graph-networks) · [Layered garments](learning.md#cloth-and-garments) | [Particle prediction and control](sph.md#control-and-differentiable-simulation) · [Predicting garment deformation](cloth.md#reduction-detail-transfer-and-prediction) |
| [Reduced models and rollouts](learning.md#representations-reduction-and-rollouts) | [Latent spaces and continuous representations](learning.md#latent-spaces-and-continuous-representations) · [Neural operators, DeepONet and FNO](learning.md#neural-operators) | [Multistep training and rollout error](learning.md#multistep-training-and-rollouts) · [Neural subspaces](solvers.md#contact-and-nonlinear-reduction) |

#### Hybrid solvers and control

| Task | Models and solvers | Related topics |
| --- | --- | --- |
| [Hybrid solvers](learning.md#hybrid-solvers) | [Deep Ritz, PINN and PINO](learning.md#physics-informed-networks-and-variational-learning) · [Discrete operators and corrections](learning.md#discrete-operators-closures-and-corrections) | [Learned iterations](learning.md#learned-iterative-solvers) · [Pressure approximation](fluids.md#learned-solvers-and-detail-synthesis) |
| Detail and appearance | [Super-resolution, style transfer and interface tracking](learning.md#flow-detail-and-interfaces) · [Wrinkles and virtual try-on](learning.md#cloth-and-garments) | [Smoke detail synthesis](fluids.md#smoke-and-combustion) · [Learned terrain models](terrain.md#inverse-and-data-driven-terrain-modeling) |
| [Inference and control](learning.md#reconstruction-and-control) | [Inference from video, audio and neural fields](learning.md#video-sound-and-parameter-inference) · [Multiple views and physics constraints](inverse.md#images-and-volume-data) | [Audiovisual synthesis](sound.md#data-driven-sound-sources) · [Flow reconstruction](fluids.md#reconstruction-and-parameter-identification) |
| Policies and skills | [Imitation and generative control](learning.md#character-and-robot-control) · [Fluid and soft body control](learning.md#fluid-and-soft-body-control) | [Motion tracking](characters.md#reinforcement-learning-and-motion-tracking) · [Skill composition](characters.md#motion-priors-and-skill-composition) · [Robot design](inverse.md#mechanisms-and-soft-robots) |

### Case studies

| Scene | Model → solver | What to measure |
| --- | --- | --- |
| Stacking | [Sustained contact](rigid.md#contact-forces-and-complementarity-time-stepping) · [Dry friction](contact.md#friction-cones-and-nonsmooth-solvers) → [Sequential impulses](rigid.md#stacking-and-iterative-solvers) · [Projected iterations](solvers.md#contact-iterations) | [LCP residual, jitter and overlap](contact.md#evaluation) |
| Elastic impact | [Tetrahedral elasticity](solids.md#from-continuum-models-to-discrete-computation) · [IPC](contact.md#incremental-potential-contact-ipc) → [Backward Euler](integration.md#from-time-stepping-to-optimization) · [Projected Newton](solvers.md#curvature-and-newton-directions) | [Minimum gap](contact.md#computational-steps) · [Energy change and residual](solvers.md#convergence-and-stopping-criteria) |
| Folding sheets | [Bending energy](cloth.md#shell-energies-and-curvature) · [Thickness and self-contact](cloth.md#contact-thickness-and-untangling) → [C-IPC](contact.md#literature-and-implementations) · [Initial untangling](contact.md#intersection-curves-sidedness-and-untangling) | [Layer spacing, intersection length and stick–slip transitions](cloth.md#multiscale-representations-and-material-validation) |
| Snow buildup and failure | [Compaction and failure](mpm.md#snow-and-avalanches) · [Plastic history](mpm.md#elastoplasticity-and-yield-criteria) → [Material points](mpm.md#basic-formulation) · [APIC transfers](models.md#particles-and-background-grids) | [Weak-layer collapse and propagation speed](mpm.md#data-and-benchmarks) |
| Free-surface flow | [Free surface](fluids.md#free-surfaces-and-multiple-scales) · [Wall flux](coupling.md#boundary-conditions-and-exchange) → [FLIP](fluids.md#particlegrid-transfers) · [Pressure solve](solvers.md#pressure-and-diffusion) | [Divergence, volume and kinetic energy](fluids.md#numerical-checks) |
| Dam break | [Tank experiment](fluids.md#data-and-benchmarks) · [Solid walls](sph.md#walls-and-open-boundaries) → [DFSPH](sph.md#pressure-and-incompressibility) · [Neighbor search](sph.md#neighborhood-search-and-adaptivity) | [Front position, water level and pressure](sph.md#data-and-benchmarks) |
| Flow past an elastic plate | [Fluid–solid interface](coupling.md#incompressible-flow-and-moving-solids) · [Elastic solid](solids.md#active-materials-and-fluidstructure-interaction) → [Partitioned iteration](coupling.md#coupling-strategies) · [Coupled time stepping](integration.md#coupled-time-stepping) | [Tip deflection, lift, drag and amplitude](coupling.md#data-and-benchmarks) |
| Wet cloth and hair | [Capillary flow](coupling.md#wet-fibers-and-porous-media) · [Hair friction](cloth.md#hair-bundles-friction-and-liquids) → [Particle uptake](sph.md#heat-transport-and-porous-media) · [Liquid–fiber coupling](fluids.md#hair-fabric-and-porous-media) | [Retained liquid, surface films and outflow](coupling.md#data-and-benchmarks) |
| Sediment transport | [Shallow water waves](fluids.md#ocean-waves-and-shallow-water) · [Grains in liquid](coupling.md#sediment-and-multiphase-granular-flow) → [Flow accumulation](terrain.md#drainage-extraction-and-terrain-metrics) · [Erosion and deposition](terrain.md#hydraulic-erosion-and-sediment) | [Elevation change, water and sediment budgets](terrain.md#data-and-benchmarks) |
| Wind-driven branches | [Branching](terrain.md#plant-morphology-and-development) · [Surface wind](fluids.md#clouds-and-the-atmosphere) → [Elastic rods](cloth.md#centerlines-cross-sections-and-material-frames) · [Wind loads and branch motion](terrain.md#branch-and-leaf-mechanics-in-wind-animation) | [Static deflection, natural frequency and phase](terrain.md#data-and-benchmarks) |
| Impact sound | [Impact](rigid.md#impact-and-restitution) · [Contact excitation](sound.md#impact-and-sustained-contact) → [Vibration modes](sound.md#vibration-modes-and-reduction) · [Acoustic radiation](sound.md#sound-radiation-and-transfer) · [Ray tracing](sound.md#geometric-acoustics) | [Spectral peaks, decay and arrival time](sound.md#implementations-and-reproducible-experiments) |
| Biped recovery | [Joint drives](rigid.md#closed-loops-joints-and-actuation) · [Gait feedback](characters.md#feedback-and-gait) → [Reference tracking](characters.md#reinforcement-learning-and-motion-tracking) · [Policy learning](learning.md#character-and-robot-control) | [Foot slip, recovery steps and success rate](characters.md#controlled-experiments) |
| Fabric fitting | [Dynamic capture](cloth.md#capture-materials-and-inverse-problems) · [Parameter identification](inverse.md#material-and-system-identification) → [Learning material laws](learning.md#measurements-and-constitutive-modeling) · [Gradient checks](inverse.md#gradient-checks) | [Shape and force under held-out loads](inverse.md#data-and-benchmarks) |
| Smoke capture and prediction | [Multiview plume data](fluids.md#data-and-benchmarks) · [Multiple views](inverse.md#images-and-volume-data) → [Density and velocity recovery](fluids.md#reconstruction-and-parameter-identification) · [Multistep prediction](learning.md#multistep-training-and-rollouts) | [Held-out view error](software.md#fluids-materials-and-interfaces) · [Divergence and long-term drift](learning.md#errors-and-physical-constraints) |

### Validation and performance

| [Target](models.md#accuracy-stability-and-performance) | Comparisons and metrics | Benchmarks and experiments |
| --- | --- | --- |
| Model errors | [Model, spatial, temporal and iteration errors](models.md#error-decomposition) · [Measurement uncertainty](models.md#calibration-and-uncertainty) | [Manufactured solutions and analytic flows](models.md#data-and-benchmarks) · [Patch tests and Cook’s membrane](solids.md#evaluation-and-implementations) · [Oscillators and double pendulums](integration.md#data-and-benchmarks) |
| [Rigid bodies and contact](rigid.md#benchmark-scenes-and-computational-cost) | [Momentum drift and joint errors](rigid.md#conservation-and-cost) · [Misses, slip onset and penetration](contact.md#evaluation) | [Engine comparisons](rigid.md#engine-comparisons) · [CCD and contact benchmarks](contact.md#implementations-and-datasets) |
| [Fluids and materials](fluids.md#scalability-and-validation) | [Flux, volume and dissipation](fluids.md#numerical-checks) · [Density and kernel consistency](sph.md#data-and-benchmarks) | [Elastic waves crossing cells](mpm.md#data-and-benchmarks) · [Static drops, floating bodies and rising bubbles](coupling.md#data-and-benchmarks) |
| [Motion and control](characters.md#evaluating-motion-and-control) | [Tracking, foot slip and recovery](characters.md#controlled-experiments) · [Perception and naturalness](characters.md#motion-perception-studies) | [Motion capture, biomechanics and imitation](characters.md#motion-data-and-benchmarks) |
| [Sound and perception](sound.md#evaluation-and-resources) | [Audiovisual sync, localization and material recognition](sound.md#auditory-and-audiovisual-evaluation) · [Numerical correctness and perception](models.md#numerical-correctness-and-perception) | [Plate impacts, bubbles and room impulses](sound.md#implementations-and-reproducible-experiments) |
| Inference and gradients | [Parameter correlations and held-out conditions](inverse.md#identification-and-validation) · [Directional derivatives and difference steps](inverse.md#gradient-checks) | [Loads, views and contact events](inverse.md#data-and-benchmarks) |
| [Learned models](learning.md#model-evaluation) | [Data splits and extrapolation](learning.md#data-splits-and-extrapolation) · [Rollout errors and physical constraints](learning.md#errors-and-physical-constraints) · [Baselines and training costs](learning.md#baselines-and-cost) | [Resolution transfer and long rollouts](learning.md#data-and-benchmarks) |
| Cost and replication | [Residuals and termination](solvers.md#convergence-and-stopping-criteria) · [Accuracy, runtime and memory](models.md#trade-offs) · [Reproducible experiments](models.md#reproducible-experiments) | [Sparse matrices and HPCG](solvers.md#data-and-benchmarks) · [Diagnosing errors](guide.md#diagnosing-errors) · [Reproduction log](guide.md#reproduction-log) |

[Back to research map](#research-map) · [Learning guide](#learning-guide) · [Resources](#resources)

## Resources

[Courses and literature](#courses-and-literature) · [Software and data](#software-and-data) · [Resources by topic](#resources-by-topic) · [Researchers and groups](#researchers-and-groups)

### Courses and literature

| Resource | Links |
| --- | --- |
| [Courses by topic](courses.md#courses-by-topic) | [Physical systems](courses.md#physical-systems) · [Computational methods](courses.md#computational-methods) · [Numerics and prerequisites](courses.md#numerical-methods-and-prerequisites) · [Assignments](courses.md#assignments) · [Introductory papers](courses.md#introductory-papers-by-topic) |
| [Courses and open courseware](courses.md#courses-and-open-courseware) | [Courses in Chinese](courses.md#courses-in-chinese) · [University courses and notes](courses.md#university-courses-and-notes) · [USTC summer courses](courses.md#ustc-summer-courses) |
| [Talks and workshops](courses.md#specialized-courses-and-talks) | [Conference courses](courses.md#conference-courses) · [Lecture notes and workshops](courses.md#lecture-notes-and-workshops) |
| [Books and surveys](literature.md#books-and-surveys) | [General textbooks](literature.md#general-textbooks) · [Specialized textbooks](literature.md#specialized-textbooks) · [Mathematics and scientific computing](literature.md#mathematics-and-scientific-computing) · [Surveys and tutorials](literature.md#surveys-and-tutorials) |
| Specialized surveys | [Rigid bodies and contact](literature.md#rigid-bodies-and-contact) · [Deformables and slender structures](literature.md#deformables-and-slender-structures) · [Fluids and multiphysics](literature.md#fluids-and-multiphysics) |
| [Natural phenomena and computing](literature.md#natural-phenomena-sound-and-computing) | [Terrain, sound and characters](literature.md#natural-phenomena-and-characters) · [Modeling and solvers](literature.md#modeling-and-solvers) · [Inverse problems and learning](literature.md#inverse-problems-and-learning) |
| [Paper and code search](literature.md#conferences-journals-and-search) | [Conferences and specialist venues](literature.md#conferences-and-specialist-venues) · [Journals and proceedings](literature.md#journals-and-proceedings) · [Databases and citations](literature.md#literature-and-code-search) · [Chinese-language communities and archives](literature.md#chinese-language-communities-and-archives) |
| Paper lists and reproduction | [Physics-Based Animation](https://www.physicsbasedanimation.com/) · [Ke-Sen Huang](https://kesen.realtimerendering.com/) · [Graphics Replicability](https://github.com/GraphicsReplicability/replicability.graphics) |

### Software and data

| Category | Links |
| --- | --- |
| Engines and libraries | [Rigid and articulated bodies](software.md#rigid-and-articulated-bodies) · [Deformables and contact](software.md#deformables-and-contact) · [Natural phenomena and characters](software.md#natural-phenomena-and-characters) · [Differentiable and learned simulation](software.md#differentiable-and-learned-simulation) |
| Solids and geometry | [Geometry and spatial discretization](software.md#geometry-and-spatial-discretization) · [Elasticity, cloth and rods](software.md#elasticity-cloth-and-rods) · [Geometric queries and contact solvers](software.md#geometric-queries-and-contact-solvers) |
| [Fluids and continua](software.md#fluids-and-continua) | [Grids, transfers and transport](software.md#grids-transfers-and-transport) · [SPH, MPM and multiphysics](software.md#sph-material-points-and-coupling) |
| Engineering and production | [Linear algebra and parallel tools](software.md#linear-algebra-and-parallel-tools) · [Animation, scene formats and experiments](software.md#production-and-experimentation) |
| [Data and benchmarks](software.md#implementations-and-experimental-data) | [Geometry, contact and structures](software.md#geometry-contact-and-structures) · [Fluid and interface tests (SPHERIC, ScalarFlow, Turek–Hron)](software.md#fluids-materials-and-interfaces) · [Motion, sound and landforms](software.md#motion-sound-and-landforms) |

### Resources by topic

| Topic and reading | Software | Data and tests |
| --- | --- | --- |
| **[Rigid and articulated bodies](rigid.md#rigid-body-surveys-and-implementations)**<br>[Surveys](rigid.md#books-and-surveys) · [Notes](rigid.md#courses-and-implementations) | [MuJoCo and RBDL](rigid.md#multibody-libraries-and-engines) | [Engine comparisons](rigid.md#engine-comparisons) · [Conservation and cost](rigid.md#conservation-and-cost) |
| **[Deformable bodies and finite elements](solids.md#literature-courses-and-implementations)**<br>[Elasticity and fracture](solids.md#foundations-and-surveys) · [Courses](courses.md#physical-systems) | [Vega FEM and PolyFEM](solids.md#courses-code-and-benchmarks) | [Patch tests, locking and inversion](solids.md#evaluation-and-implementations) |
| **[Cloth and slender structures](cloth.md#literature-code-and-data)**<br>[Knits and hair](cloth.md#books-and-surveys) | [ARCSim and DisMech](cloth.md#courses-and-software) | [Tension, drape and friction](cloth.md#multiscale-representations-and-material-validation) |
| **[Fluid animation](fluids.md#literature-and-implementations)**<br>[Books and surveys](fluids.md#books-and-surveys) · [Notes](fluids.md#courses-and-notes) | [Mantaflow and Jet](fluids.md#open-source-implementations) | [Plumes and dam breaks](fluids.md#data-and-benchmarks) · [Numerical checks](fluids.md#numerical-checks) |
| **[SPH](sph.md#topic-index)**<br>[Surveys](sph.md#books-and-surveys) · [Tutorials](sph.md#courses-and-notes) | [SPlisHSPlasH and PySPH](sph.md#open-source-implementations) | [Hydrostatics and dam breaks](sph.md#data-and-benchmarks) |
| **[MPM and grains](mpm.md#topic-index)**<br>[MPM surveys](mpm.md#books-and-surveys) · [MPM notes](mpm.md#courses-and-notes) | [Taichi MPM, Ziran and Chrono](mpm.md#open-source-implementations) | [Columns, snow and plastic solids](mpm.md#data-and-benchmarks) |
| **[Multiphysics](coupling.md#topic-index)**<br>[Coupling surveys](coupling.md#books-and-surveys) · [Courses](coupling.md#courses-and-notes) | [preCICE, STARK and El Topo](coupling.md#open-source-implementations) | [FSI and rising bubbles](coupling.md#data-and-benchmarks) |
| **[Terrain and vegetation](terrain.md#topic-index)**<br>[Books](terrain.md#books-and-surveys) · [Lecture notes](terrain.md#courses-and-notes) | [Landlab and L-Py](terrain.md#open-source-implementations) | [Elevation data and ICTree](terrain.md#data-and-benchmarks) |
| **[Physics-based sound](sound.md#topic-index)**<br>[Acoustics surveys](sound.md#books-and-surveys) · [Notes](sound.md#courses-and-notes) | [ModalSound and Steam Audio](sound.md#open-source-implementations) | [Source, room and binaural data](sound.md#data-and-benchmarks) · [Experiments](sound.md#implementations-and-reproducible-experiments) |
| **[Characters and biological motion](characters.md#implementations-and-controlled-experiments)**<br>[Surveys](characters.md#surveys) · [Courses](courses.md#physical-systems) | [DeepMimic and OpenSim](characters.md#courses-and-implementations) | [AMASS and gait data](characters.md#motion-data-and-benchmarks) |
| **[Collision and contact](contact.md#surveys-implementations-and-benchmarks)**<br>[Detection and contact mechanics](contact.md#books-courses-and-surveys) | [FCL and IPC Toolkit](contact.md#implementations-and-datasets) | [CCD and friction tests](contact.md#evaluation) |
| **[Inference and derivatives](inverse.md#references-and-experiments)**<br>[Surveys](inverse.md#books-and-surveys) · [Design gradients](inverse.md#courses-and-notes) | [JAX, DiffPD and ΦFlow](inverse.md#implementations-and-tools) | [Fabric, images and sound](inverse.md#data-and-benchmarks) |
| **[Modeling](models.md#learning-resources-and-implementations)**<br>[Books](models.md#books-and-surveys) · [Geometry notes](models.md#courses-and-notes) | [TetGen, libigl and MFEM](models.md#implementations-and-tools) | [Exact solutions and experiments](models.md#data-and-benchmarks) · [Test settings](models.md#reproducible-experiments) |
| **[Time stepping](integration.md#references-and-experiments)**<br>[Books](integration.md#books-and-surveys) · [IVPs](integration.md#foundations-and-further-reading) · [Constraints](integration.md#courses-and-notes) | [SUNDIALS and DiffPD](integration.md#implementations-and-tools) | [Oscillators, pendulums and projection](integration.md#data-and-benchmarks) |
| **[Solvers and parallelism](solvers.md#references-and-experiments)**<br>[Optimization](solvers.md#books-and-surveys) · [Iteration methods](solvers.md#courses-and-notes) | [PETSc and hypre](solvers.md#implementations-and-tools) | [Sparse matrices, HPCG and applications](solvers.md#data-and-benchmarks) |
| **[Learned simulation](learning.md#data-implementations-and-benchmarks)**<br>[Surveys](learning.md#books-and-surveys) · [Courses and examples](learning.md#courses-and-notes) | [GNS and DeepXDE](learning.md#implementations-and-tools) | [PDEBench and The Well](learning.md#data-and-benchmarks) |

### Researchers and groups

[Researcher directory](people.md) · [A–D](people.md#names-ad) · [E–H](people.md#names-eh) · [I–L](people.md#names-il) · [M–R](people.md#names-mr) · [S–Z](people.md#names-sz) · [Labs and groups](people.md#research-groups)

[Back to top](#awesome-simulation) · [Research map](#research-map) · [Resources](#resources)

[Repository](https://github.com/Housz/awesome-simulation) · [English archive](https://github.com/Housz/awesome-simulation/blob/afcf7d52d47fbee177d682768bf54764c92990a3/README_EN.md) · [Chinese archive](https://github.com/Housz/awesome-simulation/blob/a5d7003d1ace87a3d35340826f194caaede53bc6/README.md) · [Report an issue](https://github.com/Housz/awesome-simulation/issues)

Thanks to [@Xayah](https://www.zhihu.com/people/f85784fe67a5105f265aed3a791f2c8d), [@胡虎互护呼](https://www.zhihu.com/people/81508c1d5969bb797f8e3f9c94acf68b) and [@Minchen Li](https://www.zhihu.com/people/9f3ee58deeb19551bd92d9591e4503d7) for their contributions.
