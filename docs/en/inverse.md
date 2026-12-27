# Inverse problems and differentiable simulation

[中文](../inverse.md) · [Home](../../README_EN.md) · [Research map](../../README_EN.md#research-map) · [Problem index](#problem-index) · [Method index](#method-index) · [Books and surveys](#books-and-surveys) · [Courses and notes](#courses-and-notes) · [Implementations and tools](#implementations-and-tools) · [Data and benchmarks](#data-and-benchmarks) · [Researchers and groups](people.md)

## Problem index

| Goal or observation | Unknowns | Methods and examples |
| --- | --- | --- |
| Infer material properties from motion, loads, or sound | Stiffness, damping, friction, stress, and initial state | [Material and system identification](#material-and-system-identification) · [Sound and cross-modal observations](#sound-and-cross-modal-observations) · [Identification and validation](#identification-and-validation) |
| Reconstruct smoke, liquids, and objects from images | Density, velocity, boundaries, geometry, and constitutive laws | [Images and volume data](#images-and-volume-data) · [Differentiating fluids and particles](#differentiating-fluids-and-particles) |
| Edit motion and keyframes | Control forces, joint actuation, initial conditions, and contact events | [Spacetime control and trajectory optimization](#spacetime-control-and-trajectory-optimization) · [Rigid body and character control](#rigid-body-and-character-control) · [Deformation and fluid control](#deformation-and-fluid-control) |
| Design shapes and mechanisms | Rest shape, thickness, actuation, and material distribution | [Rest shapes and predeformation](#rest-shapes-and-predeformation) · [Mechanisms and soft robots](#mechanisms-and-soft-robots) · [Topology and material design](#topology-and-material-design) |
| Differentiate a simulator | State sensitivities, parameter gradients, and Hessian–vector products | [Derivative quantities](#derivative-quantities) · [Residuals, trajectories and events](#residuals-trajectories-and-events) · [Gradient checks](#gradient-checks) |

## Method index

| Computational task | Topics |
| --- | --- |
| [Control, design and inverse problems](#control-design-and-inverse-problems) | [Parameterization and observations](#parameterization-and-observations) · [Identification and validation](#identification-and-validation) · [Solution strategies](#solution-strategies) |
| [Experiments, observations and reconstruction](#experiments-observations-and-reconstruction) | [Material and system identification](#material-and-system-identification) · [Images and volume data](#images-and-volume-data) · [Sound and cross-modal observations](#sound-and-cross-modal-observations) |
| [Motion and control](#motion-and-control) | [Spacetime control and trajectory optimization](#spacetime-control-and-trajectory-optimization) · [Rigid body and character control](#rigid-body-and-character-control) · [Deformation and fluid control](#deformation-and-fluid-control) |
| [Geometry, materials and fabrication](#geometry-materials-and-fabrication) | [Rest shapes and predeformation](#rest-shapes-and-predeformation) · [Mechanisms and soft robots](#mechanisms-and-soft-robots) · [Topology and material design](#topology-and-material-design) |
| [Differentiable simulation](#differentiable-simulation) | [Derivative quantities](#derivative-quantities) · [Representative approaches](#representative-approaches) · [Residuals, trajectories and events](#residuals-trajectories-and-events) · [Differentiating rigid motion, friction and contact](#differentiating-rigid-motion-friction-and-contact) · [Differentiating fluids and particles](#differentiating-fluids-and-particles) · [Gradient checks](#gradient-checks) |
| [References and experiments](#references-and-experiments) | [Books and surveys](#books-and-surveys) · [Courses and notes](#courses-and-notes) · [Implementations and tools](#implementations-and-tools) · [Data and benchmarks](#data-and-benchmarks) |

## Control, design and inverse problems

**Researchers**  [Timothy Langlois](people.md#p-langlois-timothy)

### Parameterization and observations

| Component | Definition and examples |
| --- | --- |
| Design variables or unknowns $\theta$ | Material parameter fields, initial conditions, external loads, rest geometry, control sequences, and contact coefficients |
| State $x$ and forward constraints $R(x,\theta)=0$ | Static equilibrium, time-step residuals, trajectory constraints, and boundary conditions |
| Observations $y_i$ and predictions $H_i(x,\theta)$ | Point positions, forces, voxels, camera projections, depth, vibrations, or sound pressure |
| Data term | Weight observation residuals by noise level and use robust losses for outliers |
| Priors and costs | Smoothness, sparsity, symmetry, material parameter bounds, energy consumption, and manufacturing cost |
| Feasible set | Volume, thickness, stress, and travel limits, element validity, collisions, and friction |

**Problem formulation**  $\min_{x,\theta}\ \sum_i \rho_i(H_i(x,\theta)-y_i)+\beta P(\theta)$, subject to $R=0$ and the design constraints. In control problems, $y_i$ can specify a target trajectory or keyframes.

### Identification and validation

| Issue | Diagnostics | Comparison |
| --- | --- | --- |
| Nonidentifiability | Rank and singular values of the observation Jacobian and correlations among parameters | Vary loading directions, measurement locations, actuation frequencies, or specimen dimensions |
| Dimensions and scales | Proportional scaling of mass and stiffness, pixel-to-length conversion, and clock offsets | Measure mass, length scale, and time scale independently |
| Noise and priors | Repeated measurements, noise model, and regularization strength | Hold out different loads, views, or time intervals |
| Model mismatch | Residuals vary systematically with strain rate, resolution, or boundary location | Change the constitutive, contact, and observation models |
| Discretization bias | Re-estimate parameters after refining the mesh, reducing the time step, and tightening tolerances | Generate synthetic observations with a different mesh or an independent solver |
| Uncertainty | Multiple initial guesses, parameter profiles, posterior samples, and prediction intervals | Coverage on held-out experiments and calibration curves |

**See also**  [Strain and constitutive laws](models.md#strain-and-constitutive-laws) · [Accuracy and stability](models.md#accuracy-stability-and-performance) · [Data-driven constitutive modeling](learning.md#materials-and-constitutive-laws)

**Researchers**  [Stelian Coros](people.md#p-coros-stelian) · [Tao Du](people.md#p-du-tao) · [Christian Hafner](people.md#p-hafner-christian) · [Yifei Li](people.md#p-li-yifei) · [Melina Skouras](people.md#p-skouras-melina) · [Bernhard Thomaszewski](people.md#p-thomaszewski-bernhard) · [Nobuyuki Umetani](people.md#p-umetani-nobuyuki) · [Bin Wang](people.md#p-wang-bin)

### Solution strategies

| Method | Quantity computed | Applications |
| --- | --- | --- |
| Finite differences and derivative-free search | Repeat forward simulations with perturbed inputs | Black-box programs, small parameter sets, and discrete designs |
| Direct sensitivities and forward-mode automatic differentiation | State variation along a given parameter direction | Few inputs and many observations |
| Discrete adjoints and reverse-mode automatic differentiation | Gradient of a scalar objective with respect to all inputs | Material fields, long control sequences, and shape parameters |
| Reduced-space optimization | Solve the forward problem before updating parameters at each iteration | Equilibria or trajectories with reliable forward solves |
| Full-space optimization | Assemble states, design variables, and constraints into a sparse system | Direct collocation, contact modes, and objectives at multiple times |
| Bayesian inversion and data assimilation | Likelihood, prior, and posterior, or a time sequence of state distributions | Observation noise and model uncertainty |

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Ensemble filtering | Evensen (1994) · [Sequential Data Assimilation with a Nonlinear Quasi-Geostrophic Model Using Monte Carlo Methods](https://doi.org/10.1029/94JC00572) | Use an ensemble to propagate covariance and assimilate new observations |
| Adjoint-based design | Giles, Pierce (2000) · [An Introduction to the Adjoint Approach to Design](https://doi.org/10.1023/A:1011430410075) | Introduce adjoint variables for state constraints to eliminate explicit state sensitivities |
| Model calibration | Kennedy, O’Hagan (2001) · [Bayesian Calibration of Computer Models](https://doi.org/10.1111/1467-9868.00294) | Separate observation noise from forward model discrepancy and estimate the posterior distribution of parameters |
| CMA-ES | Hansen (2016) · [The CMA Evolution Strategy: A Tutorial](https://arxiv.org/abs/1604.00772) | Use sampling and covariance adaptation for continuous derivative-free search |
| Sparse Gauss–Newton | Zehnder et al. (2021) · [SGN](https://doi.org/10.1145/3470005 "SGN: Sparse Gauss-Newton for Accelerated Sensitivity Analysis") | Retain sparse state constraints to avoid explicitly forming dense sensitivity matrices |

**See also**  [Calibration and uncertainty](models.md#calibration-and-uncertainty) · [Numerical solvers and optimization](solvers.md#numerical-solvers-and-optimization) · [Gradient checks](#gradient-checks)

**Researchers**  [Chang-Hun Kim](people.md#p-kim-chang-hun) · [C. Karen Liu](people.md#p-liu-karen) · [Libin Liu](people.md#p-liu-libin) · [Zherong Pan](people.md#p-pan-zherong) · [Xue Bin (Jason) Peng](people.md#p-peng-xuebin) · [Zoran Popović](people.md#p-popovic-zoran) · [Michiel van de Panne](people.md#p-van-de-panne-michiel) · [Enhua Wu](people.md#p-wu-enhua)

**Research groups**  [The Movement Lab · Stanford](people.md#g-movement)

## Experiments, observations and reconstruction

### Material and system identification

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Volumetric deformation | Choi, Szymczak (2009) · [Fitting solid meshes to animated surfaces using linear elasticity](https://doi.org/10.1145/1477926.1477932) | Transfer animated surface motion to a volume mesh through linear elasticity |
| Fabric | Wang et al. (2011) · [Data-driven elastic models for cloth: modeling and measurement](https://wanghmin.github.io/publication/wang-2011-dde/) | Measure stretch and bending to fit direction-dependent nonlinear responses |
| Internal friction | Miguel et al. (2013) · [Modeling and estimation of internal friction in cloth](https://doi.org/10.1145/2508363.2508389) | Estimate internal dissipation in cloth from loading and unloading cycles |
| Damping | Xu, Barbič (2017) · [Example-based damping design](https://doi.org/10.1145/3072959.3073631) | Design decay behavior from examples of target motion |
| Viscoelasticity | Hahn et al. (2019) · [Real2Sim](https://doi.org/10.1145/3355089.3356548 "Real2Sim: visco-elastic parameter estimation from dynamic motion") | Infer elasticity and viscosity jointly from observed dynamics |
| Learned constitutive models | Wang et al. (2020) · [Learning Elastic Constitutive Material and Damping Models](https://doi.org/10.1111/cgf.14128) | Fit stored energy and damping from deformation trajectories |
| Bending stiffness | Feng et al. (2022) · [Learning-Based Bending Stiffness Parameter Estimation by a Drape Tester](https://doi.org/10.1145/3550454.3555464) | Estimate material bending parameters from drape tests |
| Soft-body measurements | Chen et al. (2023) · [Capturing Animation-Ready Isotropic Materials Using Systematic Poking](https://doi.org/10.1145/3618406) | Capture material responses through systematic indentation tests |
| Neural constitutive models | Ma et al. (2023) · [Learning Neural Constitutive Laws from Motion Observations for Generalizable PDE Dynamics](https://proceedings.mlr.press/v202/ma23a.html) | Learn material laws from motion observations for use in continuum solvers |
| Non-Newtonian fluids | Hamamichi et al. (2023) · [Non-Newtonian ViRheometry](https://doi.org/10.1145/3618310 "Non-Newtonian ViRheometry via Similarity Analysis") | Estimate rheological parameters from similarities in flow appearance and motion |
| Garments and patterns | Yu et al. (2024) · [Inverse Garment and Pattern Modeling with a Differentiable Simulator](https://doi.org/10.1111/cgf.15249) | Use differentiable simulation to refine garments and sewing patterns jointly |
| Online identification | Cen et al. (2026) · [RealSimLoop: Online Real-to-Sim Adaptation via Differentiable Reduced-Order Simulation with Vision Feedback](https://arxiv.org/abs/2609.09828) | Update simulation parameters online using visual feedback and differentiable reduced-order simulation |

### Images and volume data

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Occluded cloth | White et al. (2007) · [Capturing and animating occluded cloth](https://doi.org/10.1145/1276377.1276420) | Recover hidden fabric motion from observations |
| Water surfaces | Wang et al. (2009) · [Physically guided liquid surface modeling from videos](https://faculty.cc.gatech.edu/~turk/my_papers/liquid_from_video.pdf) | Use fluid dynamics to constrain liquid surface reconstruction |
| Smoke tomography | Gregson et al. (2012) · [Stochastic Tomography](https://www.cs.ubc.ca/labs/imager/tr/2012/StochasticTomography/) | Constrain volumetric density sampling with multiview images |
| Capture and resimulation | Gregson et al. (2014) · [From Capture to Simulation](https://doi.org/10.1145/2601097.2601147 "From capture to simulation: connecting forward and inverse problems in fluids") | Recover a simulation state from fluid observations and advance it forward in time |
| Single-view observations | Eckert et al. (2018) · [Coupled Fluid Density and Motion from Single Views](https://doi.org/10.1111/cgf.13511) | Estimate density and fluid motion jointly |
| Video-based calibration | Takahashi, Lin (2019) · [Video-guided real-to-virtual parameter transfer for viscous fluids](https://doi.org/10.1145/3355089.3356551) | Fit simulation parameters to video of real viscous fluid motion |
| Long-term transport | Franz et al. (2021) · [Global Transport for Fluid Reconstruction](https://ge.in.tum.de/publications/2021-franz-globtrans/) | Enforce transport consistency across frames to reconstruct density and velocity jointly |
| Image supervision | Murthy et al. (2021) · [GradSim](https://arxiv.org/abs/2104.02646) | Combine differentiable physics and rendering to optimize system parameters and controls |
| Depth observations | Arnavaz et al. (2022) · [Differentiable Depth for Real2Sim Calibration of Soft Body Simulations](https://doi.org/10.1111/cgf.14720) | Backpropagate discrepancies between simulated and measured depth to soft-body parameters |
| Sparse views | Chu et al. (2022) · [Physics Informed Neural Fields for Smoke Reconstruction with Sparse Data](https://rachelcmy.github.io/pinf_smoke/data/paper.pdf) | Represent smoke density and velocity jointly with physics-constrained neural fields |
| Continuum mechanics | Li et al. (2023) · [PAC-NeRF](https://arxiv.org/abs/2303.05512) | Combine neural radiance fields and MPM to estimate geometry and physical parameters |
| Photoelasticity | Dave et al. (2025) · [NeST](https://doi.org/10.1145/3723873 "NeST: Neural Stress Tensor Tomography by leveraging 3D Photoelasticity") | Reconstruct three-dimensional stress tensors from polarization measurements |
| Reconstruction under static equilibrium | Ma et al. (2026) · [REST3D: Reconstructing Physically Stable 3D Scenes from a Single Image](https://arxiv.org/abs/2605.30338) | Reconstruct a stable 3D arrangement of mutually supported objects from a single image |

**Researchers**  [Jiajun Wu](people.md#p-wu-jiajun)

**See also**  [Fluid reconstruction](fluids.md#reconstruction-and-parameter-identification) · [Reconstruction and control](learning.md#reconstruction-and-control) · [Material point method](mpm.md)

### Sound and cross-modal observations

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Sound-guided motion | Langlois, James (2014) · [Inverse-Foley Animation](https://doi.org/10.1145/2601097.2601178 "Inverse-Foley animation: synchronizing rigid-body motions to sound") | Adjust rigid-body trajectories to synchronize collision events with sound |
| Instrument geometry | Bharaj et al. (2015) · [Computational design of metallophone contact sounds](https://doi.org/10.1145/2816795.2818108) | Design metal resonators for target impact pitches and vibration modes |
| Impact sound identification | Clarke et al. (2022) · [DiffImpact](https://graphics.stanford.edu/~djames/publication/diffimpact-differentiable-rendering-and-identification-of-impact-sounds/) | Propagate sound reconstruction errors to contact and material parameters |

**Observation conditions**  Camera and microphone poses · Sampling rates and clock synchronization · Lighting, exposure, acoustic transfer, and ambient noise · [Physics-based sound](sound.md)

**See also**  [Material and geometry design](sound.md#material-and-geometry-design) · [Sound field reconstruction](sound.md#sound-field-reconstruction-and-differentiable-acoustics)

## Motion and control

### Spacetime control and trajectory optimization

| Formulation | Variables and sparsity structure |
| --- | --- |
| Single shooting | Optimize only initial conditions and controls, using forward simulation to generate the trajectory |
| Multiple shooting | Assign independent initial conditions to each window and enforce continuity at the endpoints |
| Direct collocation | Retain states and controls at each node and constrain integration defects between adjacent nodes |
| DDP, iLQR | Locally linear or second-order approximations of the dynamics with backward dynamic programming |
| Model predictive control | Solve over a finite horizon, apply the first control segment, and shift the horizon as new observations arrive |

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Spacetime constraints | Witkin, Kass (1988) · [Spacetime Constraints](https://publications.ri.cmu.edu/spacetime-constraints) | Solve for the entire trajectory using dynamics, motion targets, and costs |
| Gentle control forces | Barbič, Popović (2008) · [Real-time control of physically based simulations using gentle forces](https://doi.org/10.1145/1409060.1409116) | Track known reference motions while limiting perturbations from external forces |
| Reduced optimal control | Barbič et al. (2009) · [Deformable object animation using reduced optimal control](https://doi.org/10.1145/1531326.1531359) | Optimize deformable-body motion in a low-dimensional state space |
| Contact-invariant optimization | Mordatch et al. (2012) · [Discovery of complex behaviors through contact-invariant optimization](https://doi.org/10.1145/2185520.2185539) | Adjust poses, contacts, and controls jointly during motion synthesis |
| Contact-implicit trajectories | Posa et al. (2014) · [A Direct Method for Trajectory Optimization of Rigid Bodies through Contact](https://doi.org/10.1177/0278364913506757) | Include frictional contact complementarity constraints in rigid-body trajectory optimization |
| Sparse keyframes | Schulz et al. (2014) · [Animating deformable objects using sparse spacetime constraints](https://doi.org/10.1145/2601097.2601156) | Control deformable bodies with a few spacetime constraints |

**Researchers**  [Russ Tedrake](people.md#p-tedrake-russ)

**Research groups**  [MIT Robot Locomotion Group](people.md#g-mit-rlg)

### Rigid body and character control

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Rigid-body editing | Popović et al. (2000) · [Interactive Manipulation of Rigid Body Simulations](https://grail.cs.washington.edu/wp-content/uploads/2015/08/popovic-2000-imo.pdf) | Adjust simulation trajectories using local sensitivities of collision events |
| Sketched targets | Popović et al. (2003) · [Motion sketching for control of rigid-body simulations](https://doi.org/10.1145/944020.944025) | Translate motion sketches into rigid-body dynamics constraints |
| Contact feedback | Muico et al. (2009) · [Contact-aware nonlinear control of dynamic characters](https://doi.org/10.1145/1531326.1531387) | Account for changing contact states in character dynamics |
| Modal control | Jain, Liu (2011) · [Modal-space control for articulated characters](https://doi.org/10.1145/2019627.2019637) | Control motion in the modal space of an articulated system |
| Hands and tendons | Sachdeva et al. (2015) · [Biomechanical simulation and control of hands and tendinous systems](https://doi.org/10.1145/2766987) | Solve for finger actuation using a biomechanical model |
| Muscle actuation | Lee et al. (2019) · [Scalable muscle-actuated human simulation and control](https://doi.org/10.1145/3306346.3322972) | Track and control motion in high-dimensional muscle systems |
| Receding-horizon planning | Eom et al. (2019) · [Model Predictive Control with a Visuomotor System for Physics-based Character Animation](https://doi.org/10.1145/3360905) | Combine a visuomotor system with model predictive control |
| Motion capture | Fussell et al. (2021) · [SuperTrack](https://doi.org/10.1145/3478513.3480527 "SuperTrack: motion tracking for physically simulated characters using supervised learning") | Track reference motions with simulated characters |
| Differentiable musculotendon dynamics | Wang et al. (2022) · [Differentiable Simulation of Inertial Musculotendons](https://doi.org/10.1145/3550454.3555490) | Include inertial responses of muscles and tendons in differentiable simulation |

**Researchers**  [Jovan Popović](people.md#p-popovic-jovan)

**Research groups**  [Stanford Neuromuscular Biomechanics Lab](people.md#g-nmbl)

**See also**  [Rigid and articulated bodies](rigid.md) · [Characters and biological motion](characters.md) · [Collision and contact](contact.md)

### Deformation and fluid control

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Keyframes | Treuille et al. (2003) · [Keyframe Control of Smoke Simulations](https://grail.cs.washington.edu/projects/smokeControl/) | Optimize smoke control forces to match targets at several times |
| Geometric potentials | Hong, Kim (2004) · [Controlling Fluid Animation with Geometric Potential](https://onlinelibrary.wiley.com/doi/10.1002/cav.17) | Build a potential field from target geometry to guide fluid motion |
| Target density | Fattal, Lischinski (2004) · [Target-driven smoke animation](https://doi.org/10.1145/1015706.1015743) | Drive smoke with density differences and adjust its distribution near the target |
| Adjoint control | McNamara et al. (2004) · [Fluid control using the adjoint method](https://grail.cs.washington.edu/wp-content/uploads/2015/08/mcnamara-2004-fcu.pdf) | Propagate sensitivities backward through discrete fluid simulation steps |
| Detail preservation | Thürey et al. (2009) · [Detail-preserving fluid control](https://doi.org/10.1016/j.gmod.2008.12.007) | Separate large-scale guidance from fine-scale motion |
| Interactive deformation | Hildebrandt et al. (2012) · [Interactive spacetime control of deformable objects](https://doi.org/10.1145/2185520.2185567) | Apply spacetime constraints and update deformation trajectories |
| Local editing | Barbič et al. (2012) · [Interactive editing of deformable simulations](https://doi.org/10.1145/2185520.2185566) | Modify time intervals or local motions within a full deformation simulation |
| Spacetime solvers | Pan, Manocha (2017) · [Efficient Solver for Spacetime Control of Smoke](https://doi.org/10.1145/3016963) | Exploit temporal and spatial structure in smoke control problems |
| Primal–dual methods | Inglis et al. (2017) · [Primal‐Dual Optimization for Fluids](https://doi.org/10.1111/cgf.13084) | Use split updates to satisfy flow constraints and guidance objectives together |
| Fluid editing | Sato et al. (2018) · [Editing Fluid Animation Using Flow Interpolation](https://doi.org/10.1145/3213771) | Propagate editing constraints through the evolving flow |
| Frequency-domain guidance | Forootaninia, Narain (2020) · [Frequency-domain smoke guiding](https://doi.org/10.1145/3414685.3417842) | Separate low-frequency motion from high-frequency detail |
| Wavelet guidance | Lyu et al. (2024) · [Fast Wavelet-Domain Smoke Guiding](https://diglib.eg.org/server/api/core/bitstreams/30ddf509-7ae8-41d4-808e-94a3245d3142/content) | Control smoke motion at different scales |
| Modal control | Chen et al. (2024) · [Fluid Control with Laplacian Eigenfunctions](https://doi.org/10.1145/3641519.3657468) | Solve fluid control problems in a basis of Laplacian eigenfunctions |
| Interactive mixing | D. James, E. James (2026) · [Mixwell](https://dougjam.github.io/mixwell-2026/) | Construct composable mixing brushes from analytical 2D potential flows |
| Local spacetime windows | Chen et al. (2026) · [Fluid Control with Localized Spacetime Windows](https://arxiv.org/abs/2511.15189) | Restrict fluid control to local regions of space and time |

**See also**  [Motion control and editing](fluids.md#motion-control-and-editing) · [Model reduction methods](solvers.md#model-reduction-and-adaptivity) · [Animation production pipeline](https://www.disneyanimation.com/process/simulation/)

## Geometry, materials and fabrication

### Rest shapes and predeformation

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Curves under load | Derouet-Jourdan et al. (2010) · [Stable inverse dynamic curves](https://doi.org/10.1145/1882261.1866159) | Infer the rest state that maintains a target curve under a prescribed load |
| Hair | Derouet-Jourdan et al. (2013) · [Inverse dynamic hair modeling with frictional contact](https://doi.org/10.1145/2508363.2508398) | Recover the unloaded shape of hair under frictional contact |
| Inverse elasticity | Chen et al. (2014) · [An asymptotic numerical method for inverse elastic shape design](https://doi.org/10.1145/2601097.2601189) | Solve shape design problems with an asymptotic numerical method |
| Sag-free initialization | Hsu et al. (2022) · [A general two-stage initialization for sag-free deformable simulations](https://doi.org/10.1145/3528223.3530165) | Initialize deformable bodies in force equilibrium in two stages |
| Shape after release | Panetta et al. (2022) · [Shape from Release](https://doi.org/10.1145/3550454.3555518 "Shape from Release: Inverse Design and Fabrication of Controlled Release Structures") | Design structures that assume a target shape on release of prestrain |
| Hybrid strands | Hsu et al. (2023) · [Sag-Free Initialization for Strand-Based Hybrid Hair Simulation](https://doi.org/10.1145/3592143) | Construct sag-free initial states for hybrid hair simulation |
| Rods | Takahashi, Batty (2025) · [Rest Shape Optimization for Sag-Free Discrete Elastic Rods](https://doi.org/10.1111/cgf.70019) | Optimize rest curvature and rest shape for discrete elastic rods |
| Stress-assisted design | Ruan et al. (2026) · [STAGED: Stress-Tensor Assisted Global-local-global solver for interactive Elastic shape Design](https://doi.org/10.1111/cgf.70402) | Use Cauchy stress as an auxiliary variable to separate material nonlinearity from geometric optimization |

**See also**  [Cloth, thin shells, and rods](cloth.md) · [Continuum solids](solids.md)

### Mechanisms and soft robots

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Deformable characters | Skouras et al. (2013) · [Computational design of actuated deformable characters](https://studios.disneyresearch.com/2013/07/21/computational-design-of-actuated-deformable-characters/) | Optimize material distribution and actuation to match target deformations |
| Mechanical characters | Coros et al. (2013) · [Computational design of mechanical characters](https://doi.org/10.1145/2461912.2461953) | Design mechanisms and linkages from target motions |
| Inflatable structures | Skouras et al. (2014) · [Designing inflatable structures](https://doi.org/10.1145/2601097.2601166) | Infer flat components from the desired inflated shape |
| Robot design | Megaro et al. (2015) · [Interactive design of 3D-printable robotic creatures](https://doi.org/10.1145/2816795.2818137) | Account for motion, mechanisms, and manufacturing constraints jointly |
| Compliant mechanisms | Megaro et al. (2017) · [A computational design tool for compliant mechanisms](https://doi.org/10.1145/3072959.3073636) | Adjust elastic connections to match input actuation and output trajectories |
| Soft pneumatic actuators | Ma et al. (2017) · [Computational design and fabrication of soft pneumatic objects with desired deformations](https://doi.org/10.1145/3130800.3130850) | Design air chambers and actuation to produce prescribed motion |
| Morphology search | Zhao et al. (2020) · [RoboGrammar](https://doi.org/10.1145/3414685.3417831 "RoboGrammar: graph grammar for terrain-optimized robot design") | Generate and evaluate terrain-adapted robots using graph grammars |
| Fluid–structure actuation | Ma et al. (2021) · [DiffAqua](https://doi.org/10.1145/3450626.3459832 "DiffAqua: a differentiable computational design pipeline for soft underwater swimmers with shape interpolation") | Jointly optimize the morphology and control of swimming robots |
| Surface-based inflatables | Panetta et al. (2021) · [Computational inverse design of surface-based inflatables](https://doi.org/10.1145/3450626.3459789) | Design inflatable structures from target surfaces |
| Magnetoelastic thin shells | Chen et al. (2022) · [Simulation and optimization of magnetoelastic thin shells](https://binwangbfa.github.io/publication/sig22_magneticthinshell/) | Simulate and optimize shell shapes under magnetic actuation |
| Mechanism kinematics | Maloisel et al. (2023) · [Optimal Design of Robotic Character Kinematics](https://doi.org/10.1145/3618404) | Optimize mechanical character joints to match target motion |

**Researchers**  [Moritz Bächer](people.md#p-baecher-moritz)

**Research groups**  [MIT Computational Design and Fabrication Group](people.md#g-mit-cdfg)

### Topology and material design

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Homogenization | Bendsøe, Kikuchi (1988) · [Generating Optimal Topologies in Structural Design Using a Homogenization Method](https://doi.org/10.1016/0045-7825(88)90086-2) | Describe material distribution over the design domain through microstructural parameters |
| Density methods | Sigmund (2001) · [A 99 Line Topology Optimization Code Written in Matlab](https://doi.org/10.1007/s001580050176) | Element density parameters, sensitivity filtering, and volume constraints |
| Manufacturable materials | Bickel et al. (2010) · [Design and fabrication of materials with desired deformation behavior](https://doi.org/10.1145/1778765.1778800) | Combine materials from a predefined set to achieve a target deformation response |
| Two-scale design | Wu et al. (2013) · [Inverse bi-scale material design](https://doi.org/10.1145/2508363.2508394) | Consider target macroscopic behavior and fine-scale materials together |
| Microstructures | Schumacher et al. (2015) · [Microstructures to control elasticity in 3D printing](https://doi.org/10.1145/2766926) | Control the elasticity of printed objects through unit cell geometry |
| Load uncertainty | Langlois et al. (2016) · [Stochastic structural analysis for context-aware design and fabrication](https://doi.org/10.1145/2980179.2982436) | Evaluate structures under stochastic operating conditions |
| Two-scale topology optimization | Zhu et al. (2017) · [Two-Scale Topology Optimization with Microstructures](https://doi.org/10.1145/3095815) | Combine global material distribution with microstructure design |
| Flow channels and resistance | Li et al. (2022) · [Fluidic Topology Optimization with an Anisotropic Mixture Model](https://doi.org/10.1145/3550454.3555429) | Optimize fluid channels using an anisotropic mixture model |
| Worst-case loads | Zhang et al. (2022) · [Large-Scale Worst-Case Topology Optimization](https://doi.org/10.1111/cgf.14698) | Worst-case objectives in large-scale topology design |
| Shape robustness | Xing et al. (2026) · [Worst-Case Non-parametric Shape Optimization](https://doi.org/10.1145/3841629) | Worst-case scenarios in nonparametric shape optimization |

**Researchers**  [Bernd Bickel](people.md#p-bickel-bernd)

**Research groups**  [ISTA · Bickel Group](people.md#g-ista-bickel)

**See also**  [Volumetric discretization](models.md#volume-discretization-and-locking) · [Multiphysics coupling](coupling.md) · [Nonlinear optimization](solvers.md#nonlinear-and-block-iterations)

## Differentiable simulation

**Researchers**  [Tao Du](people.md#p-du-tao) · [Yuanming Hu](people.md#p-hu-yuanming) · [Yifei Li](people.md#p-li-yifei) · [Pingchuan Ma](people.md#p-ma-pingchuan) · [Teseo Schneider](people.md#p-schneider-teseo) · [Shinjiro Sueda](people.md#p-sueda-shinjiro) · [Kiwon Um](people.md#p-um-kiwon) · [Xiaokun Wang](people.md#p-wang-xiaokun) · [Rene Winchenbach](people.md#p-winchenbach-rene)

### Derivative quantities

| Quantity | Definition and computation | Sources of error |
| --- | --- | --- |
| Directional derivative (JVP) | An input direction $v$ gives $Jv$ | Direction scaling, solver accuracy, and branch selection |
| Vector–Jacobian product (VJP) | An output cotangent $w$ gives $J^\mathsf{T}w$ | Storage and replay of intermediate values and transpose operators |
| Continuous adjoint | Vary the continuous equations and boundary conditions before discretizing | Discretization inconsistencies, boundary conditions, and jump conditions |
| Discrete adjoint | Differentiate the actual time-step residuals and accumulate in reverse order | Time discretization, nonlinear residuals, and transpose solve errors |
| Unrolled iterations | Differentiate through the fixed number of solver iterations actually executed | Iteration truncation, stopping criteria, and restarts |
| Implicit differentiation | Differentiate a converged root, optimality conditions, or a KKT system | Local uniqueness of solutions, singular linearizations, and active-set changes |
| Second-order information | Hessian–vector products and Gauss–Newton approximations | Second derivatives of residuals, constraint curvature, and damping |

### Representative approaches

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Checkpointing | Griewank, Walther (2000) · [Algorithm 799: Revolve](https://doi.org/10.1145/347837.347846) | Schedule recomputation in reverse mode under a memory budget |
| Optimization layers | Amos, Kolter (2017) · [OptNet](https://proceedings.mlr.press/v70/amos17a.html) | Backpropagate through the KKT conditions of a quadratic program |
| Differentiable MPM | Hu et al. (2019) · [ChainQueen](https://yuanming.taichi.graphics/publication/2019-chainqueenthesis/) | Optimize soft robot design and control by backpropagating through material point simulation |
| Differentiable programming | Hu et al. (2020) · [DiffTaichi](https://yuanming.taichi.graphics/publication/2020-difftaichi/) | Transform parallel simulation kernels at the source level and coordinate backpropagation across kernels |
| Differentiable PD | Du et al. (2021) · [DiffPD](https://diffpd.csail.mit.edu/ "DiffPD: Differentiable Projective Dynamics") | Exploit the local–global structure to accelerate implicit backward solves |
| Local energies | Schmidt et al. (2022) · [TinyAD](https://doi.org/10.1111/cgf.14607 "TinyAD: Automatic Differentiation in Geometry Processing Made Simple") | Automatically compute first and second derivatives of small element functions |
| Modular differentiation | Blondel et al. (2022) · [Efficient and Modular Implicit Differentiation](https://arxiv.org/abs/2105.15183) | Decouple the optimality residual from the choice of solver |
| Symbolic energies | Fernández-Fernández et al. (2025) · [SymX](https://doi.org/10.1145/3764928 "SymX: Energy-based Simulation from Symbolic Expressions") | Generate code to evaluate local energies, gradients, and Hessians |
| Automatic differentiation on meshes | Mahmoud et al. (2026) · [Locality-Aware Automatic Differentiation on the GPU for Mesh-Based Computations](https://doi.org/10.1145/3811338) | Exploit local dependencies and derivative sparsity on triangle meshes to organize GPU computation |

**Researchers**  [David I. W. Levin](people.md#p-levin-david)

### Residuals, trajectories and events

| Forward step | Backward or sensitivity calculation |
| --- | --- |
| Equilibrium $R(x,\theta)=0$ | If $R_x$ is invertible, solve $R_x^\mathsf{T}\lambda=\nabla_x L$. The total gradient is $\nabla_\theta L-R_\theta^\mathsf{T}\lambda$ |
| Linear solve $Ax=b$ | Solve $A^\mathsf{T}\lambda=\bar x$ and accumulate $\bar b=\lambda$ and $\bar A=-\lambda x^\mathsf{T}$. For sparse assembly, retain only the relevant entries |
| Trajectory $x_{k+1}=f_k(x_k,\theta)$ | Evaluate $\bar x_k=\nabla_{x_k}\ell_k+(\partial_x f_k)^\mathsf{T}\bar x_{k+1}$ in reverse order and accumulate parameter contributions at each step and the initial condition contribution |
| Event surface $g(x(t),t,\theta)=0$ | For a transverse crossing, derive timing sensitivities from the event equation and account for the reset map and the change in the vector field across impact |
| Contact set changes | Distinguish fixed active sets, one-sided derivatives, and smooth surrogate models. Record event order and timing |
| Adaptive operations | Remeshing, rebuilding neighborhoods, selecting step sizes, and replaying samples can all change the computational path |

### Differentiating rigid motion, friction and contact

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Soft contact | Geilinger et al. (2020) · [ADD](https://doi.org/10.1145/3414685.3417766 "ADD: analytically differentiable dynamics for multi-body systems with frictional contact") | Differentiate multibody dynamics with contact analytically |
| Complementarity constraints | Werling et al. (2021) · [Fast and Feature-Complete Differentiable Physics for Articulated Rigid Bodies with Contact](https://arxiv.org/abs/2103.16021) | Exploit active sets and LCP structure to compute gradients for articulated rigid bodies |
| Batched environments | Freeman et al. (2021) · [Brax](https://arxiv.org/abs/2106.13281) | Implement differentiable parallel rigid-body simulation in JAX |
| Implicit contact | Howell et al. (2022) · [Dojo](https://arxiv.org/abs/2203.00806) | Differentiate through the interior-point system for contact dynamics |
| Cloth with dry friction | Li et al. (2022) · [DiffCloth](https://people.csail.mit.edu/liyifei/publication/diffcloth/ "DiffCloth: Differentiable Cloth Simulation with Dry Frictional Contact") | Differentiate a cloth time step with stick–slip contact |
| Event gradients | Zhong et al. (2023) · [Improving Gradient Computation for Differentiable Physics Simulation with Contacts](https://proceedings.mlr.press/v211/zhong23a.html) | Analyze the effect of impact timing within a step on position, velocity, and control gradients |
| Dynamic contact | Huang et al. (2024) · [Differentiable solver for time-dependent deformation problems with contact](https://huangzizhou.github.io/research/diffipc.html) | Implicitly differentiate deformable-body time steps with barriers and friction |
| Rotation | Romanyà-Serrasolsas et al. (2025) · [Painless Differentiable Rotation Dynamics](https://doi.org/10.1145/3730944) | Handle rotation updates in differentiable dynamics |
| Heterogeneous materials | Lai et al. (2026) · [DiffPhD](https://doi.org/10.1145/3842497 "DiffPhD: A Unified Differentiable Solver for Projective Heterogeneous Materials in Elastodynamics with Contact-Rich GPU-Acceleration") | Apply a differentiable projective solver to contact-rich elastodynamics |

**See also**  [Incremental potential contact](contact.md#incremental-potential-contact-ipc) · [Friction and contact](integration.md#friction-and-contact) · [Saddle-point and constrained systems](solvers.md#saddle-point-and-constrained-systems)

### Differentiating fluids and particles

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Differentiable environments | Xian et al. (2023) · [FluidLab](https://fluidlab2023.github.io/) | Multitask environments for manipulating fluids, rigid bodies, and soft bodies |
| SPH and rigid bodies | Li et al. (2023) · [DiffFR](https://doi.org/10.1145/3618318 "DiffFR: Differentiable SPH-Based Fluid-Rigid Coupling for Rigid Body Control") | Differentiate fluid–solid interactions to control rigid-body motion |
| Hierarchical simulation | Kong et al. (2025) · [Hierarchical Differentiable Fluid Simulation](https://doi.org/10.1111/cgf.70226) | Propagate gradients through hierarchical fluid computations |
| Differentiable SPH | Winchenbach, Thuerey (2026) · [diffSPH](https://doi.org/10.1016/j.jcp.2026.114769 "diffSPH: Differentiable smoothed particle hydrodynamics for hybrid machine learning solutions in fluid mechanics") | Differentiable operators and learned modules for particle interactions |
| Gradient stabilization | Cao et al. (2026) · [End-to-End Differentiable Smoothed Particle Hydrodynamics](https://doi.org/10.1145/3860999 "End-to-End Differentiable Smoothed Particle Hydrodynamics for Fluid--Rigid Optimization with Gradient Stabilization") | Handle gradients through long-term coupling between fluids and rigid bodies |
| Surrogate differentiation | Quan et al. (2026) · [DiffSurFlow](https://doi.org/10.1145/3811337 "DiffSurFlow: Efficient and Robust Differentiable Fluid Optimization via Surrogate Strategy on Flow Map") | Construct a differentiable surrogate on the flow map for flow optimization |

**See also**  [Differentiable fluids and optimization](fluids.md#differentiable-fluids-and-optimization) · [SPH](sph.md) · [Hybrid solvers](learning.md#hybrid-solvers)

### Gradient checks

| Check | Computation and criteria |
| --- | --- |
| Central differences | Fix the parameter direction $v$, sweep $\epsilon$, and compare $\nabla L^\mathsf{T}v$ with $[L(\theta+\epsilon v)-L(\theta-\epsilon v)]/(2\epsilon)$ |
| Taylor remainder | For a locally twice continuously differentiable function, the error after subtracting the first-order term should decay quadratically with perturbation size |
| Adjoint consistency | Compute $w^\mathsf{T}(Jv)$ and $(J^\mathsf{T}w)^\mathsf{T}v$ independently |
| Implicit derivatives | Record residuals for the forward and transpose systems. Tighten each tolerance separately and track gradient changes |
| Nonsmooth events | Compare left and right differences and check whether contact pairs, stick–slip states, event order, and topology agree |
| Long sequences | Increase the time horizon and compare full backpropagation, truncation, checkpoint recomputation, and independent replay |

## References and experiments

### Books and surveys

| Area | Resources |
| --- | --- |
| Inversion and statistics | Tarantola · [Inverse Problem Theory and Methods for Model Parameter Estimation](https://doi.org/10.1137/1.9780898717921) · Kaipio, Somersalo · [Statistical and Computational Inverse Problems](https://doi.org/10.1007/b138659) |
| Automatic differentiation | Baydin et al. · [Automatic Differentiation in Machine Learning: A Survey](https://jmlr.org/papers/v18/17-468.html) |
| Differentiable simulation | [A Review of Differentiable Simulators](https://doi.org/10.1109/ACCESS.2024.3425448) · [Differentiable Visual Computing for Inverse Problems and Machine Learning](https://doi.org/10.1038/s42256-023-00743-0) |
| Computational design | [State of the Art in Methods and Representations for Fabrication-Aware Design](https://www.cs.princeton.edu/~funk/star17.pdf) |
| Optimization | [Numerical Optimization](https://doi.org/10.1007/978-0-387-40065-5) · [Convex Optimization](https://web.stanford.edu/~boyd/cvxbook/) |

### Courses and notes

| Area | Resources |
| --- | --- |
| Physics-based optimization | [Physics-Based Simulation](https://phys-sim-book.github.io/) · [Background on reduced-order control](https://viterbi-web.usc.edu/~jbarbic/femdefo/barbic-courseNotes-modelReduction.pdf) · [Contact and friction course](https://siggraphcontact.github.io/) |
| Differentiation and learning | [Physics-Based Deep Learning](https://physicsbaseddeeplearning.org/) · [SIGGRAPH 2026 workshop](https://dpgai.github.io/SIGGRAPH2026/) · [Automatic differentiation in JAX](https://docs.jax.dev/en/latest/automatic-differentiation.html) |

### Implementations and tools

| Area | Implementation |
| --- | --- |
| Automatic differentiation and optimization | [JAX](https://github.com/jax-ml/jax) · [Enzyme](https://enzyme.mit.edu/) · [CasADi](https://web.casadi.org/) · [Ceres](https://ceres-solver.org/) · [dolfin-adjoint](https://www.dolfin-adjoint.org/) |
| Differentiable simulation frameworks | [DiffTaichi](https://github.com/taichi-dev/difftaichi) · [Warp](https://nvidia.github.io/warp/) · [ChainQueen](https://github.com/yuanming-hu/ChainQueen) |
| Rigid bodies and contact | [Nimble](https://github.com/keenon/nimblephysics) · [Dojo](https://github.com/dojo-sim/Dojo.jl) · [Brax](https://github.com/google/brax) |
| Solids and cloth | [DiffPD](https://github.com/mit-gfx/diff_pd_public) · [DiffCloth](https://github.com/mit-gfx/DiffCloth) · [PolyFEM](https://github.com/polyfem/polyfem) · [DiffPhD](https://github.com/Akinesia112/DiffPhD) |
| Fluids and particles | [ΦFlow](https://github.com/tum-pbs/PhiFlow) · [diffSPH](https://github.com/tum-pbs/diffSPH) · [FluidLab](https://github.com/zhouxian/FluidLab) · [DiffSurFlow](https://github.com/illusionarydream/DiffSurFlow) |

### Data and benchmarks

| Scenes and resources | Inputs | Independent validation |
| --- | --- | --- |
| [Fabric measurements](https://wanghmin.github.io/publication/wang-2011-dde/) · [Drape experiments](https://doi.org/10.1145/3550454.3555464) | Stretch, bending, and drape profiles | Shapes and forces under unseen loads |
| [Slender rods and friction](https://doi.org/10.1145/3450626.3459931) · [DiffCloth](https://people.csail.mit.edu/liyifei/publication/diffcloth/) | Static profiles, contact trajectories, and grasping motions | Material parameters, landing positions, penetration, and event gradients |
| [PINF](https://rachelcmy.github.io/pinf_smoke/data/paper.pdf) · [PAC-NeRF](https://pac-nerf.github.io/) | Sparse camera views and video sequences | Held-out views, velocity fields, and future trajectories |
| [FluidLab](https://fluidlab2023.github.io/) · [DiffTaichi](https://github.com/taichi-dev/difftaichi) | Control targets, boundaries, and particle states | Task success rate, objective reduction, forward and backward runtimes, and peak memory |
| [DiffImpact](https://graphics.stanford.edu/~djames/publication/diffimpact-differentiable-rendering-and-identification-of-impact-sounds/) | Impact times, audio recordings, and object models | Spectra, decay, and unseen impact locations |

[Problem index](#problem-index) · [Method index](#method-index) · [Courses and lectures](courses.md) · [Books and surveys](literature.md) · [Software and tools](software.md) · [Researchers and groups](people.md) · [Home](../../README_EN.md)
