# Data-driven and learned simulation

[中文](../learning.md) · [Home](../../README_EN.md) · [Research map](../../README_EN.md#research-map) · [Problem index](#problem-index) · [Method index](#method-index) · [Books and surveys](#books-and-surveys) · [Courses and notes](#courses-and-notes) · [Implementations and tools](#implementations-and-tools) · [Data and benchmarks](#data-and-benchmarks) · [Researchers and groups](people.md)

## Problem index

| Objects and tasks | Learning objectives | Physical quantities and checks |
| --- | --- | --- |
| Materials, fabrics, and soft bodies | [Measurements and constitutive modeling](#measurements-and-constitutive-modeling) · [Homogenization and multiscale modeling](#homogenization-and-multiscale-modeling) · [Cloth and garments](#cloth-and-garments) | Stress, tangent stiffness, hysteresis, wrinkles, and contact |
| Fluids, granular media, and mixtures | [Particles and graph networks](#particles-and-graph-networks) · [Grids and fluid fields](#grids-and-fluid-fields) · [Flow detail and interfaces](#flow-detail-and-interfaces) | Mass, momentum, energy spectra, density error, and volume drift |
| Solving parametric PDEs | [Neural operators](#neural-operators) · [Physics-informed networks and variational learning](#physics-informed-networks-and-variational-learning) | Grid convergence, boundary fluxes, field errors, and generalization across resolutions |
| Model reduction, acceleration, and long-range prediction | [Latent spaces and continuous representations](#latent-spaces-and-continuous-representations) · [Multistep training and rollouts](#multistep-training-and-rollouts) · [Learned iterative solvers](#learned-iterative-solvers) | Projection error, solver residual, stable time horizon, and end-to-end cost |
| Reconstruction and control from real-world footage | [Video, sound and parameter inference](#video-sound-and-parameter-inference) · [Character and robot control](#character-and-robot-control) | Held-out views, new loads, motion tracking, and task success rates |

## Method index

| Computational task | Topics |
| --- | --- |
| [Materials and constitutive laws](#materials-and-constitutive-laws) | [Measurements and constitutive modeling](#measurements-and-constitutive-modeling) · [Homogenization and multiscale modeling](#homogenization-and-multiscale-modeling) |
| [State representation and evolution](#state-representation-and-evolution) | [States and prediction targets](#states-and-prediction-targets) · [Structural priors and dynamics discovery](#structural-priors-and-dynamics-discovery) · [Particles and graph networks](#particles-and-graph-networks) · [Grids and fluid fields](#grids-and-fluid-fields) · [Cloth and garments](#cloth-and-garments) · [Flow detail and interfaces](#flow-detail-and-interfaces) |
| [Representations, reduction and rollouts](#representations-reduction-and-rollouts) | [Latent spaces and continuous representations](#latent-spaces-and-continuous-representations) · [Neural operators](#neural-operators) · [Multistep training and rollouts](#multistep-training-and-rollouts) |
| [Hybrid solvers](#hybrid-solvers) | [Physics-informed networks and variational learning](#physics-informed-networks-and-variational-learning) · [Discrete operators, closures and corrections](#discrete-operators-closures-and-corrections) · [Learned iterative solvers](#learned-iterative-solvers) |
| [Reconstruction and control](#reconstruction-and-control) | [Video, sound and parameter inference](#video-sound-and-parameter-inference) · [Character and robot control](#character-and-robot-control) · [Fluid and soft body control](#fluid-and-soft-body-control) |
| [Model evaluation](#model-evaluation) | [Data splits and extrapolation](#data-splits-and-extrapolation) · [Errors and physical constraints](#errors-and-physical-constraints) · [Baselines and cost](#baselines-and-cost) |
| [Data, implementations and benchmarks](#data-implementations-and-benchmarks) | [Data and benchmarks](#data-and-benchmarks) · [Books and surveys](#books-and-surveys) · [Courses and notes](#courses-and-notes) · [Implementations and tools](#implementations-and-tools) |

## Materials and constitutive laws

**Researchers**  [Pingchuan Ma](people.md#p-ma-pingchuan) · [Huamin Wang](people.md#p-wang-huamin)

### Measurements and constitutive modeling

| Modeling target | Inputs and supervision | Checks |
| --- | --- | --- |
| Stress or force | Deformation gradients, strain rates, history variables, and load–displacement pairs | Objectivity, material symmetry, and reaction forces |
| Potential energy density | Indirect supervision from strains, stresses, energies, or forces | Reference-state stress, energy derivatives, consistent tangents, and stability regions |
| Viscoelasticity and plasticity | Loading paths, temperature, internal states, and cyclic tests | Relaxation, hysteresis, yielding, and cyclic dissipation |
| Effective material properties | Macroscopic averages from simulations of microscale unit cells, yarns, or particles | Different loading directions, boundary conditions, and degrees of scale separation |

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Soft tissues | Park, Hodgins (2008) · [Data-driven modeling of skin and muscle deformation](https://doi.org/10.1145/1360612.1360695) | Model skin and muscle deformation from observations |
| Example-based elasticity | Martin et al. (2011) · [Example-based elastic materials](https://doi.org/10.1145/2010324.1964967) | Encode example shapes as preferred material deformations |
| Fabric measurements | Wang et al. (2011) · [Data-driven elastic models for cloth: modeling and measurement](https://wanghmin.github.io/publication/wang-2011-dde/) | Fit direction-dependent parameters from nonlinear tensile and bending tests |
| Cloth identification | Miguel et al. (2012) · [Data-Driven Estimation of Cloth Simulation Models](https://doi.org/10.1111/j.1467-8659.2012.03031.x) | Estimate cloth models and parameters from experimental samples |
| Internal friction | Miguel et al. (2013) · [Modeling and estimation of internal friction in cloth](https://doi.org/10.1145/2508363.2508389) | Estimate hysteresis from cloth loading and unloading responses |
| Material datasets | Kirchdoerfer, Ortiz (2016) · [Data-Driven Computational Mechanics](https://doi.org/10.1016/j.cma.2016.02.001) | Find nearest matches between compatible, equilibrated states and measured material data |
| Viscoelasticity | Hahn et al. (2019) · [Real2Sim](https://doi.org/10.1145/3355089.3356548 "Real2Sim: visco-elastic parameter estimation from dynamic motion") | Estimate viscous and elastic parameters from dynamic deformation |
| Neural material models | Wang et al. (2020) · [Learning Elastic Constitutive Material and Damping Models](https://doi.org/10.1111/cgf.14128) | Learn elastic constitutive laws and damping responses |
| Drape | Feng et al. (2022) · [Learning-Based Bending Stiffness Parameter Estimation by a Drape Tester](https://doi.org/10.1145/3550454.3555464) | Infer fabric bending stiffness from drape tests |
| Indentation | Chen et al. (2023) · [Capturing Animation-Ready Isotropic Materials Using Systematic Poking](https://doi.org/10.1145/3618406) | Recover animation-ready material models from systematic indentation measurements |
| Neural constitutive models | Ma et al. (2023) · [Learning Neural Constitutive Laws from Motion Observations for Generalizable PDE Dynamics](https://proceedings.mlr.press/v202/ma23a.html) | Learn material laws from observed motion for use in PDE solvers |

**See also**  [Strain and constitutive laws](models.md#strain-and-constitutive-laws) · [Material and system identification](inverse.md#material-and-system-identification) · [Deformable bodies and finite elements](solids.md)

### Homogenization and multiscale modeling

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Material combinations | Bickel et al. (2010) · [Design and fabrication of materials with desired deformation behavior](https://doi.org/10.1145/1778765.1778800) | Sample the deformation responses of manufacturable materials and combine them to achieve a target response |
| Two-scale design | Wu et al. (2013) · [Inverse bi-scale material design](https://doi.org/10.1145/2508363.2508394) | Infer microscale material designs from target macroscopic properties |
| Finite elements | Chen et al. (2015) · [Data-driven finite elements for geometry and material design](https://doi.org/10.1145/2766889) | Fit coarse element responses to high-resolution samples |
| Microstructure libraries | Schumacher et al. (2015) · [Microstructures to control elasticity in 3D printing](https://doi.org/10.1145/2766926) | Control the effective elasticity of printed objects through unit cell geometry |
| Porous materials | Zhu et al. (2017) · [Two-Scale Topology Optimization with Microstructures](https://doi.org/10.1145/3095815) | Combine a library of feasible microstructures with two-scale topology optimization |
| From yarns to sheets | Feng et al. (2024) · [Neural-Assisted Homogenization of Yarn-Level Cloth](https://wanghmin.github.io/publication/feng-2024-nah/) | Use neural networks to assist homogenization of yarn-level cloth models |
| High-order interpolation | Chan‐Lock et al. (2022) · [High-Order Elasticity Interpolants for Microstructure Simulation](https://doi.org/10.1111/cgf.14624) | Construct high-order elasticity interpolants from microstructure responses |

**See also**  [Volume discretization and locking](models.md#volume-discretization-and-locking) · [Topology and material design](inverse.md#topology-and-material-design)

## State representation and evolution

**Researchers**  [Dan Casas](people.md#p-casas-dan) · [Peter Yichen Chen](people.md#p-chen-peter) · [Mengyu Chu](people.md#p-chu-mengyu) · [Yitong Deng](people.md#p-deng-yitong) · [Markus Gross](people.md#p-gross-markus) · [Navami Kairanda](people.md#p-kairanda-navami) · [Tobias Pfaff](people.md#p-pfaff-tobias) · [Barbara Solenthaler](people.md#p-solenthaler-barbara)

**Research groups**  [ETH Zürich · Simulation and Animation](people.md#g-eth)

### States and prediction targets

| State | Typical inputs | Prediction target | Updates and constraints |
| --- | --- | --- | --- |
| Regular grids | Velocity, density, and boundary masks | Pressure, fluxes, and field increments | Projection, boundary conditions, and conservative fluxes |
| Particles | Positions, velocities, materials, and neighborhoods | Accelerations, displacements, and interparticle forces | Time integration, neighborhood reconstruction, and reaction forces |
| Unstructured meshes | Nodal states, material coordinates, mesh edges, and spatial neighbors | Nodal updates, stresses, or contact forces | Element assembly, connectivity, and boundary degrees of freedom |
| Latent space | Encoded low-dimensional state | Latent variables, velocities, and reduced residuals | Decoding, projection onto physical constraints, and re-encoding |
| Continuous fields | Spacetime coordinates, parameters, and geometry | Displacement, velocity, density, or potential functions | Automatic differentiation, sampling, and numerical integration |
| Control and observations | Reference motion, images, and sensor signals | Actuation forces, policies, initial conditions, and materials | Independent physical simulation, calibration, and playback |

### Structural priors and dynamics discovery

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Dynamic mode decomposition | Schmid (2010) · [Dynamic Mode Decomposition of Numerical and Experimental Data](https://doi.org/10.1017/S0022112010001217) | Fit a linear evolution operator and its modes from successive snapshots |
| Sparse identification | Brunton et al. (2016) · [Discovering Governing Equations from Data by Sparse Identification of Nonlinear Dynamical Systems](https://doi.org/10.1073/pnas.1517384113) | Select terms of the governing equations from a candidate function library |
| Neural ODEs | Chen et al. (2018) · [Neural Ordinary Differential Equations](https://arxiv.org/abs/1806.07366) | Parameterize a continuous-time vector field and apply a numerical integrator |
| Hamiltonian networks | Greydanus et al. (2019) · [Hamiltonian Neural Networks](https://arxiv.org/abs/1906.01563) | Learn a scalar Hamiltonian and derive the phase-space vector field from Hamilton’s equations |
| Lagrangian networks | Cranmer et al. (2020) · [Lagrangian Neural Networks](https://arxiv.org/abs/2003.04630) | Derive accelerations from a learned Lagrangian |
| Equivariant graph networks | Satorras et al. (2021) · [E(n) Equivariant Graph Neural Networks](https://proceedings.mlr.press/v139/satorras21a.html) | Use relative positions and invariants to construct updates equivariant under Euclidean transformations |
| Koopman models | Chang et al. (2026) · [Low-Rank Koopman Deformables with Log-Linear Time Integration](https://doi.org/10.1145/3811273) | Advance deformable bodies in time using a low-rank lifted representation |
| Looping animation | Huang et al. (2026) · [Closing Trajectories: Equation-Free Cyclic Animation via Koopman Surrogates](https://arxiv.org/abs/2605.23462) | Correct simulated trajectories with a Koopman surrogate to match the initial and final states |

**Structural checks**  Translations, rotations, and particle permutations · Torque balance · Hamiltonian drift · [Geometric integration](integration.md#geometric-and-variational-integration)

### Particles and graph networks

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Interaction networks | Battaglia et al. (2016) · [Interaction Networks for Learning about Objects, Relations and Physics](https://arxiv.org/abs/1612.00222) | Model objects and relations separately and aggregate pairwise interactions |
| Dynamic particle graphs | Li et al. (2019) · [Learning Particle Dynamics for Manipulating Rigid Bodies, Deformable Objects, and Fluids](https://arxiv.org/abs/1810.01566) | Represent rigid bodies, deformable objects, and fluids with hierarchical connectivity |
| GNS | Sanchez-Gonzalez et al. (2020) · [Learning to Simulate Complex Physics with Graph Networks](https://proceedings.mlr.press/v119/sanchez-gonzalez20a) | Pass messages between spatial neighbors, predict accelerations, and train with added noise |
| Continuous convolutions | Ummenhofer et al. (2020) · [Lagrangian Fluid Simulation with Continuous Convolutions](https://github.com/isl-org/DeepLagrangianFluids) | Evaluate continuous convolutions directly at moving particle coordinates |
| MeshGraphNets | Pfaff et al. (2021) · [Learning Mesh-Based Simulation with Graph Networks](https://openreview.net/forum?id=roNqYL0_XP) | Use mesh edges and spatial edges to model mesh physics and contact |
| Hierarchical graphs | Chentanez et al. (2022) · [Learning Physics with a Hierarchical Graph Network](https://doi.org/10.1111/cgf.14643) | Exchange dynamics features across graph scales |
| Unified particles | Wang et al. (2026) · [WorldParticle](https://worldparticle.github.io/WorldParticle_Web/) | Predict motion under external forces explicitly and learn position and velocity corrections from particle interactions |

**Researchers**  [Peter W. Battaglia](people.md#p-battaglia-peter) · [Alvaro Sanchez-Gonzalez](people.md#p-sanchez-gonzalez-alvaro) · [Benjamin Ummenhofer](people.md#p-ummenhofer-benjamin)

**See also**  [Smoothed particle hydrodynamics](sph.md) · [Particles and background grids](models.md#particles-and-background-grids) · [Material point method](mpm.md)

### Grids and fluid fields

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Aerodynamics | Martin et al. (2015) · [OmniAD](https://doi.org/10.1145/2766919 "OmniAD: data-driven omni-directional aerodynamics") | Estimate orientation-dependent aerodynamic forces from precomputed data |
| Regression forests | Ladický et al. (2015) · [Data-driven fluid simulations using regression forests](https://cgl.ethz.ch/publications/papers/paperJeo15a.php) | Regress simulation updates from local flow features |
| Parameterized fluids | Kim et al. (2019) · [Deep Fluids](https://ge.in.tum.de/2018/06/07/new-paper-online-deep-fluids-a-generative-network-for-parameterized-fluid-simulations/ "Deep Fluids: A Generative Network for Parameterized Fluid Simulations") | Generate flow fields from parameters and construct divergence-free velocities from potential functions |
| Compressed dynamics | Wiewel et al. (2019) · [Latent Space Physics](https://doi.org/10.1111/cgf.13620 "Latent Space Physics: Towards Learning the Temporal Evolution of Fluid Flow") | Predict the temporal evolution of flow fields in a low-dimensional encoding |
| Controllable latent variables | Wiewel et al. (2020) · [Latent Space Subdivision](https://doi.org/10.1111/cgf.14097) | Partition the latent space to control predictions of different physical quantities |
| Neural flow maps | Deng et al. (2023) · [Fluid Simulation on Neural Flow Maps](https://yitongdeng-projects.github.io/neural_flow_maps_webpage/) | Store spacetime velocities in a network and reconstruct flow maps by integrating trajectories |
| Monte Carlo methods | Jain et al. (2024) · [Neural Monte Carlo Fluid Simulation](https://pranav-jain.github.io/projects/nmcfs/index.html) | Combine neural velocity fields, geometric boundaries, and stochastic projection |

**See also**  [Fluid simulation and animation](fluids.md#learned-solvers-and-detail-synthesis) · [Pressure projection](fluids.md#pressure-projection-and-boundaries) · [Transport and pressure](fluids.md#transport-pressure-and-vorticity) · [Data-driven terrain modeling](terrain.md#inverse-and-data-driven-terrain-modeling)

### Cloth and garments

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Example libraries | Cordier, Magnenat‐Thalmann (2005) · [A Data-Driven Approach for Real-Time Clothes Simulation](https://doi.org/10.1111/j.1467-8659.2005.00841.x) | Drive real-time garment responses with simulation data |
| Cloth upsampling | Kavan et al. (2011) · [Physics-inspired upsampling for cloth simulation in games](https://doi.org/10.1145/2010324.1964988) | Recover high-resolution wrinkles from coarse mesh motion |
| Wrinkles | Wang et al. (2010) · [Example-based wrinkle synthesis for clothing animation](https://doi.org/10.1145/1778765.1778844) | Synthesize fine-scale garment wrinkles from examples |
| Virtual try-on | Santesteban et al. (2019) · [Learning-Based Animation of Clothing for Virtual Try-On](https://doi.org/10.1111/cgf.13643) | Predict garment deformation from body shape and pose |
| Pixel representations | Jin et al. (2020) · [A Pixel-Based Framework for Data-Driven Clothing](https://doi.org/10.1111/cgf.14108) | Learn garment displacements in a parameter domain |
| Pose space | Bertiche et al. (2021) · [PBNS](https://doi.org/10.1145/3478513.3480479 "PBNS: physically based neural simulation for unsupervised garment pose space deformation") | Supervise garment deformation with elastic, gravitational, and collision energies |
| Dynamic garments | Bertiche et al. (2022) · [Neural Cloth Simulation](https://doi.org/10.1145/3550454.3555491) | Predict the dynamic response of cloth from motion history |
| Motion conditioning | Zhang et al. (2022) · [Motion Guided Deep Dynamic 3D Garments](https://doi.org/10.1145/3550454.3555485) | Use body motion to drive 3D garment deformation |
| Multilevel graphs | Grigorev et al. (2023) · [HOOD: Hierarchical Graphs for Generalized Modelling of Clothing Dynamics](https://www.research-collection.ethz.ch/entities/publication/c75a9544-767c-48bf-888c-1bd5e7de9412) | Train garment dynamics models with hierarchical graphs and physics-based objectives |
| Multilayer intersections | Grigorev et al. (2024) · [ContourCraft](https://arxiv.org/abs/2405.09522) | Jointly control intersection curves and near-collision repulsion |
| Manifold attention | Li et al. (2024) · [Neural Garment Dynamics via Manifold-Aware Transformers](https://doi.org/10.1111/cgf.15028) | Aggregate spatiotemporal information using relationships on the garment surface |
| Neural fields for thin shells | Kairanda et al. (2024) · [NeuralClothSim](https://4dqv.mpi-inf.mpg.de/NeuralClothSim/) | Optimize a continuous deformation field to bring a thin shell into quasistatic equilibrium |
| 3D garment surfaces | Gaur et al. (2026) · [NeuralGarSim](https://4dqv.mpi-inf.mpg.de/NeuralGarSim/) | Optimize quasistatic deformation fields directly on 3D garment surfaces |

**See also**  [Cloth, thin shells, and rods](cloth.md) · [Incremental potential contact](contact.md#incremental-potential-contact-ipc) · [Discrete material constraints](integration.md#discrete-material-constraints)

### Flow detail and interfaces

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Video super-resolution | Xie et al. (2018) · [tempoGAN](https://doi.org/10.1145/3197517.3201304 "tempoGAN: a temporally coherent, volumetric GAN for super-resolution fluid flow") | Generate temporally consistent high-resolution smoke with spatial and temporal discriminators |
| Style transfer | Kim et al. (2019) · [Transport-based neural style transfer for smoke simulations](https://doi.org/10.1145/3355089.3356560) | Advect stylized smoke details with the flow |
| Particle upsampling | Roy et al. (2021) · [Neural UpFlow](https://doi.org/10.1145/3480147 "Neural UpFlow: A Scene Flow Learning Approach to Increase the Apparent Resolution of Particle-Based Liquids") | Use scene flow to associate liquid particles across adjacent frames |
| Interface tracking | Chen et al. (2025) · [A Neural Particle Level Set Method for Dynamic Interface Tracking](https://doi.org/10.1145/3730399) | Represent moving interfaces with neural particle level sets |
| Video detail synthesis | Chen et al. (2026) · [Fluid Composer: Fluid Detail Composition and Rendering Using Video Diffusion Models](https://doi.org/10.1111/cgf.70300) | Generate a conditioning video from a coarse flow and use a conditional diffusion model to synthesize fluid detail and appearance |

| Output | Geometric or visual metrics | Physical metrics |
| --- | --- | --- |
| Super-resolved smoke | Temporal flicker, frame differences after advection, and silhouettes | Integrated density, velocity divergence, energy spectra, and high-frequency decay |
| Particle-based liquids | Surface distances, droplet counts, and tracking continuity | Volume, particle distribution, momentum, and wall leakage |
| Cloth wrinkles | Normals, curvature, and temporal consistency | Strain, contact gap, and bending energy |

## Representations, reduction and rollouts

### Latent spaces and continuous representations

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Linear model reduction | Barbič, James (2005) · [Real-Time subspace integration for St. Venant-Kirchhoff deformable models](https://doi.org/10.1145/1073204.1073300) | Integrate in a subspace spanned by modes and modal derivatives |
| Sparse cubature | An et al. (2008) · [Optimizing cubature for efficient integration of subspace deformations](https://doi.org/10.1145/1409060.1409118) | Select a small set of weighted force samples from training snapshots |
| Nonlinear model reduction | Fulton et al. (2019) · [Latent-space Dynamics for Reduced Deformable Simulation](https://www.dgp.toronto.edu/projects/latent-space-dynamics/) | Learn a deformation manifold with an autoencoder and advance the state in latent space |
| Decoder differentiation | Shen et al. (2021) · [High-order differentiable autoencoder for nonlinear model reduction](https://doi.org/10.1145/3450626.3459754) | Construct autoencoders supporting higher-order differentiation for nonlinear model reduction |
| Actuated soft bodies | Yang et al. (2022) · [Implicit neural representation for physics-driven actuated soft bodies](https://doi.org/10.1145/3528223.3530156) | Represent deformations of actuated soft bodies using implicit neural representations |
| Continuous model reduction | Chen et al. (2023) · [CROM: Continuous Reduced-Order Modeling of PDEs Using Implicit Neural Representations](https://arxiv.org/abs/2206.02607) | Map continuous fields to a low-dimensional manifold and sample and project as needed |
| Meshless elasticity | Modi et al. (2024) · [Simplicits](https://research.nvidia.com/publication/2024-07_simplicits-mesh-free-geometry-agnostic-elastic-simulation "Simplicits: Mesh-Free, Geometry-Agnostic Elastic Simulation") | Learn a low-dimensional deformation basis from geometry samples while retaining elastic energy integration |
| Neural subspaces | Lyu et al. (2024) · [Accelerate Neural Subspace-Based Reduced-Order Solver of Deformable Simulation by Lipschitz Optimization](https://doi.org/10.1145/3687961) | Accelerate online solves for reduced body models |
| Boundary conditions and model reduction | Liao et al. (2026) · [Boundary-aware Neural Model Reduction for PDEs](https://doi.org/10.1145/3799902.3811153) | Use boundary configurations as inputs to learn eigenbases across shapes under Dirichlet, Robin, and mixed conditions |

**Researchers**  [Karen E. Willcox](people.md#p-willcox-karen)

**See also**  [Model reduction and adaptivity](solvers.md#model-reduction-and-adaptivity) · [Geometry and state representations](models.md#geometry-and-state-representations)

### Neural operators

| Representation | Input–output mapping | Discretization issues |
| --- | --- | --- |
| Branch and trunk networks | Input function values at sensors and query coordinates | Input sampling, output interpolation, and sensor locations |
| Spectral operators | Mix truncated modes in the frequency domain and apply local nonlinearities | Mode truncation, boundary extension, aliasing, and resolution |
| Graph integral operators | Aggregate contributions from irregular samples using neighborhood kernels | Neighborhood radius, quadrature weights, and nonuniform density |
| Multitask pretraining | Generate solution fields conditioned on initial and boundary values, time, and the governing equation | Extrapolation across equation families, normalization, and data overlap |

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| DeepONet | Lu et al. (2021) · [Learning Nonlinear Operators via DeepONet](https://doi.org/10.1038/s42256-021-00302-5) | Encode inputs with the branch network and query points with the trunk network |
| FNO | Li et al. (2021) · [Fourier Neural Operator](https://openreview.net/forum?id=c8P9NQVtmnO) | Parameterize integral kernels in Fourier space |
| Operator learning | Kovachki et al. (2023) · [Neural Operator: Learning Maps Between Function Spaces With Applications to PDEs](https://jmlr.org/papers/v24/21-1524.html) | Formulate integral operators and their discrete approximations as maps between function spaces |
| Transfer across equations | Herde et al. (2024) · [Poseidon: Efficient Foundation Models for PDEs](https://arxiv.org/abs/2405.19101) | Pretrain PDE evolution operators with multiscale attention |

**Researchers**  [Anima Anandkumar](people.md#p-anandkumar-anima) · [Zongyi Li](people.md#p-li-zongyi)

**Research groups**  [AI4Science · Caltech](people.md#g-caltech-ai)

### Multistep training and rollouts

| Training or inference mode | Feedback path | Errors and factors to distinguish |
| --- | --- | --- |
| Single-step supervision | Use ground-truth states during training and predicted states at inference | Teacher-forced error and free-running rollout error |
| Training with noise | Apply controlled perturbations to input states | Perturbation scale, correction targets, and effects on physical constraints |
| Multistep unrolling | Include consecutive predictions and the physics update at each step in the loss | Truncation length, gradient stability, and GPU memory |
| Direct time queries | Predict states independently at multiple times given the initial conditions and query time | Temporal consistency, unseen prediction horizons, and the semigroup property |
| Stochastic generation | Draw multiple samples for the same input | Conditional mean, ensemble spread, extreme events, and calibration |

**Multistep training**  [Input noise in graph networks](https://proceedings.mlr.press/v119/sanchez-gonzalez20a) · [Solver-in-the-loop training](https://arxiv.org/abs/2007.00016) · [Hybrid correction](#discrete-operators-closures-and-corrections)

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Long-horizon error | Lippe et al. (2023) · [PDE-Refiner](https://arxiv.org/abs/2308.05732) | Progressively denoise predictions to recover frequency components prone to loss |

**Time scales**  Time step $h$ · Unroll length $K$ · Physical time horizon $Kh$ · Initial perturbations and boundary changes · [Time-step and iteration errors](integration.md#time-step-and-iteration-errors)

## Hybrid solvers

**Researchers**  [Anka He Chen](people.md#p-chen-anka) · [Nils Thuerey](people.md#p-thuerey-nils) · [Kiwon Um](people.md#p-um-kiwon) · [Jingyu Zhou](people.md#p-zhou-jingyu)

**Research groups**  [TUM Physics-Based Simulation](people.md#g-tum)

### Physics-informed networks and variational learning

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Deep Ritz | E, Yu (2018) · [The Deep Ritz Method](https://doi.org/10.1007/s40304-018-0127-z) | Train trial functions using a variational functional and random sampling |
| PINN | Raissi et al. (2019) · [Physics-Informed Neural Networks](https://doi.org/10.1016/j.jcp.2018.10.045) | Combine equation residuals, initial and boundary conditions, and observations in the training objective |
| PINO | Li et al. (2021) · [Physics-Informed Neural Operator for Learning Partial Differential Equations (preprint)](https://arxiv.org/abs/2111.03794) | Combine operator learning with high-resolution equation constraints |

**Examples of physics-based objectives**  [Garment energy in PBNS](https://doi.org/10.1145/3478513.3480479) · [Thin-shell equilibrium in NeuralClothSim](https://4dqv.mpi-inf.mpg.de/NeuralClothSim/) · [Fluid constraints in PINF](https://rachelcmy.github.io/pinf_smoke/data/paper.pdf)

| Objective | Loss and boundary treatment | Independent validation |
| --- | --- | --- |
| Strong form | Interior differential residuals and penalties on initial and boundary conditions | Errors at held-out spacetime points and along boundaries |
| Weak form | Test functions, quadrature points, and boundary fluxes | Residuals under different test spaces and quadrature accuracies |
| Variational energy | Elastic energy, external load potential, and constraints | First-order equilibrium, feasibility, local minimality, and stability |
| Hard constraints | Fixed degrees of freedom, divergence-free parameterizations, and projection layers | Actual constraint violations under the discrete operators and boundary conditions |

### Discrete operators, closures and corrections

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Discrete stencils | Bar-Sinai et al. (2019) · [Learning Data-Driven Discretizations for Partial Differential Equations](https://doi.org/10.1073/pnas.1814058116) | Predict coarse-grid derivative or flux coefficients from local states |
| Error feedback | Um et al. (2020) · [Solver-in-the-Loop](https://arxiv.org/abs/2007.00016) | Insert network corrections into the time step and backpropagate multistep errors |
| Coarse-grid CFD | Kochkov et al. (2021) · [Machine Learning–Accelerated Computational Fluid Dynamics](https://doi.org/10.1073/pnas.2101784118) | Learn the effects of unresolved scales while retaining the physics solver |
| Subspace contact | Romero et al. (2021) · [Learning contact corrections for handle-based subspace dynamics](https://doi.org/10.1145/3450626.3459875) | Learn local contact corrections missing from reduced deformation models |
| Flow control | Tang et al. (2023) · [Physics-Informed Neural Corrector for Deformation-based Fluid Control](https://doi.org/10.1111/cgf.14751) | Correct deformation-based guidance using a physics-informed neural corrector |
| Finite element quadrature | Daviet et al. (2025) · [Neurally Integrated Finite Elements for Differentiable Elasticity on Evolving Domains](https://doi.org/10.1145/3727874) | Learn quadrature rules on evolving domains to evaluate elasticity and its derivatives |
| Particle operators | Winchenbach, Thuerey (2026) · [diffSPH](https://www.sciencedirect.com/science/article/abs/pii/S0021999126001191 "diffSPH: Differentiable smoothed particle hydrodynamics for hybrid machine learning solutions in fluid mechanics") | Insert learned modules into a differentiable SPH discretization |
| Sparse and irregular domains | Lee, Sifakis (2026) · [Machine Learning Operator Lexicon for Partial Differential Equation Solvers on Irregular and Sparse Domains](https://research.nvidia.com/labs/prl/publication/lee2026lexicon/) | Map PDE computations to tensor and adjacency operations in machine learning frameworks |

### Learned iterative solvers

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Pressure approximation | Tompson et al. (2017) · [Accelerating Eulerian Fluid Simulation with Convolutional Networks](https://proceedings.mlr.press/v70/tompson17a.html) | Estimate pressure from predicted velocities and obstacle information |
| Preconditioning | Li et al. (2023) · [Learning Preconditioners for Conjugate Gradient PDE Solvers](https://proceedings.mlr.press/v202/li23e.html) | Learn preconditioners for conjugate gradient iterations on discretized PDE systems |
| Multilevel solvers | Xing et al. (2026) · [GMT](https://doi.org/10.1145/3811333 "GMT: A Geometric Multigrid Transformer Solver for Microstructure Homogenization") | Approximate the homogenization solve with Transformers at coarse and fine scales |
| Cloth optimization | Zhou et al. (2026) · [Neural Deformable Optimizer (NeDO, preprint)](https://zhoujingyu.com/nedo/) | Use the incremental potential as the loss and predict vertex increments from the gradient history and previous update |

| Insertion point | Numerical steps retained | Checks |
| --- | --- | --- |
| Initial guess prediction | Continue iterations with the original solver | Total iterations, inference overhead, and residuals |
| Preconditioning | Krylov or multilevel iterations | Symmetric positive-definiteness requirements, condition number, and iteration counts under mesh refinement |
| Search direction | Line search, feasibility checks, and state updates | Descent, backtracking count, collisions, and fallback on failure |
| Direct prediction | Pass the output directly to the next time step | Compare with a converged reference solution and check for constraint drift and long-term instability |

**See also**  [Numerical solvers and optimization](solvers.md#numerical-solvers-and-optimization) · [Projective dynamics](integration.md#projective-dynamics-and-extensions) · [NeDO preprint](https://arxiv.org/abs/2612.31513)

## Reconstruction and control

### Video, sound and parameter inference

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Single-image fluid reconstruction | Eckert et al. (2018) · [Coupled Fluid Density and Motion from Single Views](https://doi.org/10.1111/cgf.13511) | Constrain smoke reconstruction through motion and transport consistency |
| Global transport | Franz et al. (2021) · [Global Transport for Fluid Reconstruction](https://ge.in.tum.de/publications/2021-franz-globtrans/) | Recover fluid density and velocity over multiple time steps |
| System identification | Murthy et al. (2021) · [GradSim](https://arxiv.org/abs/2104.02646) | Combine differentiable rendering and simulation with image observations |
| Neural fields | Chu et al. (2022) · [PINF](https://rachelcmy.github.io/pinf_smoke/data/paper.pdf "Physics Informed Neural Fields for Smoke Reconstruction with Sparse Data") | Reconstruct smoke from sparse views using the fluid equations |
| Audio supervision | Clarke et al. (2022) · [DiffImpact](https://graphics.stanford.edu/~djames/publication/diffimpact-differentiable-rendering-and-identification-of-impact-sounds/) | Estimate contact and material parameters from impact sound spectra |
| Scene identification | Li et al. (2023) · [PAC-NeRF](https://arxiv.org/abs/2303.05512) | Combine continuum dynamics with radiance fields |
| Dynamic Gaussians | Xie et al. (2024) · [PhysGaussian](https://xpandora.github.io/PhysGaussian/) | Link 3D Gaussian geometry to material point motion and deformation |
| Photoelasticity | Dave et al. (2025) · [NeST](https://doi.org/10.1145/3723873 "NeST: Neural Stress Tensor Tomography by leveraging 3D Photoelasticity") | Recover stress fields from polarization images |

**Researchers**  [Jiajun Wu](people.md#p-wu-jiajun)

**See also**  [Differentiable simulation](inverse.md#differentiable-simulation) · [Fluid observations](fluids.md#reconstruction-and-parameter-identification) · [Sound](sound.md)

### Character and robot control

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Inverse optimization | Liu et al. (2005) · [Learning physics-based motion style with nonlinear inverse optimization](https://doi.org/10.1145/1073204.1073314) | Learn an objective for character motion style from example movements |
| Hierarchical control | Peng et al. (2017) · [DeepLoco](https://doi.org/10.1145/3072959.3073602 "DeepLoco: dynamic locomotion skills using hierarchical deep reinforcement learning") | Separate high-level footstep planning from low-level dynamics control |
| Motion imitation | Peng et al. (2018) · [DeepMimic](https://www.cs.ubc.ca/~van/papers/2018-TOG-deepMimic/index.html) | Train simulated characters with reference motions and task rewards |
| Responsive motion | Bergamin et al. (2019) · [DReCon](https://doi.org/10.1145/3355089.3356536 "DReCon: data-driven responsive control of physics-based characters") | Combine data-driven motion with dynamics-based feedback control |
| Adversarial priors | Peng et al. (2021) · [AMP](https://xbpeng.github.io/projects/AMP/ "AMP: adversarial motion priors for stylized physics-based character control") | Use a discriminator to supply rewards for motion style |
| Motion tracking | Fussell et al. (2021) · [SuperTrack](https://doi.org/10.1145/3478513.3480527 "SuperTrack: motion tracking for physically simulated characters using supervised learning") | Learn policies for simulated characters to track reference motions |
| Generative control | Yao et al. (2022) · [ControlVAE](https://doi.org/10.1145/3550454.3555434 "ControlVAE: Model-Based Learning of Generative Controllers for Physics-Based Characters") | Train controllers with learned dynamics and variational models |
| Skill representations | Peng et al. (2022) · [ASE](https://doi.org/10.1145/3528223.3530110 "ASE: large-scale reusable adversarial skill embeddings for physically simulated characters") | Learn reusable low-level skills through adversarial training |
| Categorical priors | Zhu et al. (2023) · [Neural Categorical Priors for Physics-Based Character Control](https://doi.org/10.1145/3618397) | Learn discrete motion representations for physics-based control |
| Score matching | Mu et al. (2026) · [SMP](https://doi.org/10.1145/3811282 "SMP: Reusable Score-Matching Motion Priors for Physics-Based Character Control") | Apply reusable motion priors to character control |
| Dexterous manipulation | Xu et al. (2026) · [MUSIC](https://doi.org/10.1145/3811402 "MUSIC: Learning Muscle-Driven Dexterous Hand Control") | Learn hand control with muscle actuation |

**Researchers**  [Pieter Abbeel](people.md#p-abbeel-pieter) · [Sehoon Ha](people.md#p-ha-sehoon) · [Jehee Lee](people.md#p-lee-jehee) · [Sergey Levine](people.md#p-levine-sergey) · [Xue Bin (Jason) Peng](people.md#p-peng-xuebin)

**Research groups**  [Seoul National University · Movement Research Lab](people.md#g-snu-mrl)

**See also**  [Characters and biological motion](characters.md) · [Rigid body and character control](inverse.md#rigid-body-and-character-control) · [Multibody dynamics](rigid.md)

### Fluid and soft body control

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Soft-bodied animals | Min et al. (2019) · [SoftCon](https://doi.org/10.1145/3355089.3356497 "SoftCon: simulation and control of soft-bodied animals with biomimetic actuators") | Combine soft-body simulation with learned control policies |
| Control parameters | Chu et al. (2021) · [Learning meaningful controls for fluids](https://doi.org/10.1145/3450626.3459845) | Learn interpretable fluid control variables from examples |
| Underwater robots | Ma et al. (2021) · [DiffAqua](https://doi.org/10.1145/3450626.3459832 "DiffAqua: a differentiable computational design pipeline for soft underwater swimmers with shape interpolation") | Jointly adjust the morphology and control of swimming robots |
| Complex manipulation | Xian et al. (2023) · [FluidLab](https://fluidlab2023.github.io/) | Compare optimization and learned policies in a differentiable simulation environment |
| Fluid–structure interaction | Li et al. (2023) · [DiffFR](https://doi.org/10.1145/3618318 "DiffFR: Differentiable SPH-Based Fluid-Rigid Coupling for Rigid Body Control") | Use differentiable SPH to control rigid bodies driven by fluid flow |
| Virtual characters | Song et al. (2025) · [Creating Fluid-Interactive Virtual Agents by an Efficient Simulator with Local-domain Control](https://doi.org/10.1145/3730848) | Train character motion policies for interactions with fluids |

**Researchers**  [Yuanming Hu](people.md#p-hu-yuanming)

**See also**  [Fluid control](fluids.md#motion-control-and-editing) · [Fluid–structure interaction and multiphysics](coupling.md)

## Model evaluation

### Data splits and extrapolation

| Dimension | Split strategy | Correlated samples to keep from leaking across splits |
| --- | --- | --- |
| Time | Split by complete trajectories, initial conditions, and prediction horizons | Adjacent frames, overlapping windows, and statistics from future frames |
| Geometry | Hold out objects, topologies, body shapes, or garment patterns | Resampled, rigidly transformed, and augmented copies of the same mesh |
| Materials | Report interpolation, out-of-range parameters, and new constitutive laws separately | The same material specimens and identical loading paths |
| Discretization | Vary meshes, particle counts, time steps, and integration schemes independently | High-accuracy training solutions and their coarse-resolution variants |
| Physical scenarios | New boundaries, contact modes, driving forces, and coupled objects | Identical initial fields, motion clips, and reused random seeds |
| Real-world experiments | Hold out cameras, specimens, devices, or experimental batches | Observations shared between calibration and testing |

### Errors and physical constraints

| Problem | Per-step or local metrics | Global or long-term metrics |
| --- | --- | --- |
| Materials and solids | Stress error, tangent stiffness, and force balance | Stress–strain loops, plastic work, and element inversion |
| Fluids | Velocity, pressure, density, divergence, and boundary fluxes | Volume and momentum budgets, energy spectra, vorticity, and statistical stability |
| Cloth and granular media | Positions, normals, strain, and minimum gap | Penetration duration, contact events, drape, and angle of repose |
| Trajectory prediction | Single-step error, directional error, and local residual | Time integration error, time to instability, and useful prediction horizon |
| Control | Tracking error, control forces, and joint limits | Success rate, fall rate, energy consumption, and recovery from perturbations |
| Generation and reconstruction | Observation errors, geometric distances, and cross-view consistency | Unobserved states, independent simulation replay, distribution coverage, and calibration |

### Baselines and cost

| Comparison | What to record |
| --- | --- |
| Physics solvers | Three baselines covering matched discretization and budget, matched error at different resolutions, and a converged reference solution |
| Ablations | Remove physics losses, graph hierarchies, constraint projections, history inputs, and training noise |
| Training | Physical time represented by generated samples, generation cost, training steps, random seeds, and model size |
| Inference | Encoding, graph construction and neighborhood queries, inference, projection, decoding, device transfers, and peak GPU memory |
| Reuse | Single-scene adaptation, offline pretraining, and amortized cost for additional scenes |

**See also**  [Error decomposition](models.md#error-decomposition) · [Convergence and stopping criteria](solvers.md#convergence-and-stopping-criteria) · [Gradient checks](inverse.md#gradient-checks)

## Data, implementations and benchmarks

### Data and benchmarks

| Resource | System | Task |
| --- | --- | --- |
| Takamoto et al. (2022) · [PDEBench](https://arxiv.org/abs/2210.07182) · [Code](https://github.com/pdebench/PDEBench) | A range of time-dependent and steady-state PDEs | Forward prediction, inversion, and multiscale error |
| Toshev et al. (2023) · [LagrangeBench](https://arxiv.org/abs/2309.16342) · [Code](https://github.com/tumaer/lagrangebench) | 2D and 3D particle fluids | Long rollouts, particle distributions, and energy |
| Ohana et al. (2024) · [The Well](https://arxiv.org/abs/2412.00568) · [Code](https://github.com/PolymathicAI/the_well) | Simulation trajectories for diverse physical fields | Cross-system prediction, multivariate modeling, and transfer across resolutions |
| [GNS](https://proceedings.mlr.press/v119/sanchez-gonzalez20a.html) · [MeshGraphNets](https://github.com/google-deepmind/deepmind-research/tree/master/meshgraphnets) | Granular media, liquids, cloth, and unstructured meshes | Graph construction, state updates, and long-term stability |
| [HOOD](https://www.research-collection.ethz.ch/entities/publication/c75a9544-767c-48bf-888c-1bd5e7de9412) · [ContourCraft](https://github.com/Dolorousrtur/ContourCraft) | Humans and layered garments | Generalization across motions, collisions, and penetration |
| [FluidLab](https://fluidlab2023.github.io/) · [Fluid experiments](fluids.md#data-and-benchmarks) | Manipulation of fluids and deformable materials | Control, optimization, and experimental comparisons |
| [DeepMimic](https://github.com/xbpeng/DeepMimic) · [AMASS](https://amass.is.tue.mpg.de/) | Motion clips and human movement | Imitation, tracking, and physics-based policies |

### Books and surveys

| Topic | Resources |
| --- | --- |
| Physics-based learning | Thuerey et al. · [Physics-Based Deep Learning](https://physicsbaseddeeplearning.org/) · Karniadakis et al. · [Physics-Informed Machine Learning](https://doi.org/10.1038/s42254-021-00314-5) |
| Materials | [Neural Networks for Constitutive Modeling](https://doi.org/10.1007/s11831-023-10009-y) |
| Fluids | Brunton et al. · [Machine Learning for Fluid Mechanics](https://doi.org/10.1146/annurev-fluid-010719-060214) · [Data-Driven Simulation in Fluids Animation: A Survey](https://doi.org/10.1016/j.vrih.2021.02.002) |
| Model reduction and operators | [A Survey of Projection-Based Model Reduction Methods](https://doi.org/10.1137/130932715) · [Neural Operator](https://jmlr.org/papers/v24/21-1524.html) |
| Differentiable simulation and inversion | [A Review of Differentiable Simulators](https://doi.org/10.1109/ACCESS.2024.3425448) · [Differentiable Visual Computing](https://doi.org/10.1038/s42256-023-00743-0) |
| Neural operator survey | [Neural Operators: Is Data All You Need to Model the World?](https://hrishikeshvish.github.io/nosurvey/index.html) |

### Courses and notes

| Area | Resources |
| --- | --- |
| Solvers and learning | [Physics-Based Deep Learning online examples](https://physicsbaseddeeplearning.org/) · [SIGGRAPH 2026 workshop](https://dpgai.github.io/SIGGRAPH2026/) |
| Model reduction and continuum mechanics | [Barbič’s model reduction notes](https://viterbi-web.usc.edu/~jbarbic/femdefo/barbic-courseNotes-modelReduction.pdf) · [Finite element course](https://viterbi-web.usc.edu/~jbarbic/femdefo/) · [Grid-based fluids](https://www.cs.ubc.ca/~rbridson/fluidsimulation/) |
| Particles and coupling | [SPH tutorial](https://sph-tutorial.physics-simulation.org/) · [MPM](https://alexey.stomakhin.com/research/siggraph2016_mpm.pdf) · [Multiphysics course](https://multi.physics-simulation.org/) |

### Implementations and tools

| Area | Implementation |
| --- | --- |
| Differentiable physics | [ΦFlow](https://github.com/tum-pbs/PhiFlow) · [DiffTaichi](https://github.com/taichi-dev/difftaichi) · [diffSPH](https://github.com/tum-pbs/diffSPH) · [Warp](https://nvidia.github.io/warp/) |
| Graph networks and particles | [MeshGraphNets](https://github.com/google-deepmind/deepmind-research/tree/master/meshgraphnets) · [GNS](https://github.com/google-deepmind/deepmind-research/tree/master/learning_to_simulate) · [Deep Lagrangian Fluids](https://github.com/isl-org/DeepLagrangianFluids) |
| Neural operators | [NeuralOperator](https://github.com/neuraloperator/neuraloperator) · [DeepXDE](https://github.com/lululxvi/deepxde) · [Poseidon](https://github.com/camlab-ethz/poseidon) |
| Garments and optimization | [NeuralClothSim](https://github.com/navamikairanda/neuralclothsim/) · [ContourCraft](https://github.com/Dolorousrtur/ContourCraft) · [NeDO](https://github.com/zhojyu/nedo) |
| Fluids and control | [Neural Flow Maps](https://github.com/yitongdeng-projects/neural_flow_maps_code) · [FluidLab](https://github.com/zhouxian/FluidLab) · [DeepMimic](https://github.com/xbpeng/DeepMimic) |

[Problem index](#problem-index) · [Method index](#method-index) · [Courses and lectures](courses.md) · [Books and surveys](literature.md) · [Software and tools](software.md) · [Researchers and groups](people.md) · [Home](../../README_EN.md)
