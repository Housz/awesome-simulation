# Multiphysics coupling and interfaces

[中文](../coupling.md) · [Home](../../README_EN.md) · [Research map](../../README_EN.md#research-map) · [Topic index](#topic-index) · [Books and surveys](#books-and-surveys) · [Courses and notes](#courses-and-notes) · [Open-source implementations](#open-source-implementations) · [Data and benchmarks](#data-and-benchmarks) · [Researchers and groups](people.md)

## Topic index

| System | Physical processes | Geometry and solvers |
| --- | --- | --- |
| Rigid bodies, shells, flexible structures, and fluids | [Incompressible flow and moving solids](#incompressible-flow-and-moving-solids) · [Particles and mixed discretizations](#particles-and-mixed-discretizations) | [Coupling strategies](#coupling-strategies) · [Boundary conditions and exchange](#boundary-conditions-and-exchange) · [Coupled pressure and contact solves](#coupled-pressure-and-contact-solves) |
| Oil, water, bubbles, and liquid films | [Multiphase flow and surface tension](#multiphase-flow-and-surface-tension) · [Mixtures and species transport](#mixtures-and-species-transport) · [Bubbles and films](#bubbles-and-films) | [Interface tracking](#interface-tracking) · [Topology updates](#topology-updates) |
| Wet hair, cloth, and sediment | [Capillarity and contact lines](#capillarity-and-contact-lines) · [Wet fibers and porous media](#wet-fibers-and-porous-media) · [Sediment and multiphase granular flow](#sediment-and-multiphase-granular-flow) | [Slender structures](cloth.md#yarn-and-textiles) · [Granular materials](mpm.md#pore-flow-and-wet-grains) |
| Heat, phase changes, reactions, and external fields | [Heat transport and phase change](#heat-transport-and-phase-change) · [Reactions and combustion](#reactions-and-combustion) · [Electromagnetic fields and mechanics](#electromagnetic-fields-and-mechanics) | [Fluids](fluids.md#phase-change-and-heat-transport) · [Terrain and vegetation](terrain.md#growth-and-wind-driven-motion) |
| Multiple materials and scales | [Heterogeneous solids and friction](#heterogeneous-solids-and-friction) · [Multiscale and distributed coupling](#multiscale-and-distributed-coupling) | [Fracture and cutting](solids.md#fracture-and-cutting) · [Particles and grids](mpm.md#material-point-method-mpm) |

## Multiphysics coupling and phase change

### Representative problems

| System | Exchanged quantities | Interface conditions and balances |
| --- | --- | --- |
| Fluids and rigid bodies | Pressure, shear stress, and rigid-body linear and angular velocities | Match normal velocities and integrate surface tractions to obtain forces and torques |
| Fluids and thin shells | Pressure, shear stress, and boundary velocity on both sides | Treat fluids on opposite sides independently and combine their tractions to obtain the net force |
| Multiple liquids and air | Density, velocity, pressure, and surface tension | Velocity conditions, curvature-induced pressure jump, and tangential Marangoni stress |
| Liquids and porous solids | Saturation, pore pressure, seepage velocity, and skeleton stress | Pore fluid mass, interphase drag, and effective stress |
| Melting and evaporation | Temperature, phase fractions, heat flux, and mass flux | Latent heat, volume change, and interface propagation speed |
| Heterogeneous elastic solids | Displacement, interface forces, and tangential slip | Bonding, separation, friction, and contact work |
| Magnetic fields and materials | Magnetization, magnetic field, force, and torque | Material distribution and deformation modify the field, and magnetic forces feed back into the dynamics |

**Researchers**  [Baoquan Chen](people.md#p-chen-baoquan) · [Wei Li](people.md#p-li-wei) · [Stephanie Wang](people.md#p-wang-stephanie)

### Coupling strategies

| Aspect | Approaches | Coupling operations |
| --- | --- | --- |
| Feedback | One-way or two-way | Prescribe motion or forces as input, or update both systems in response to each other |
| Time | Explicit exchange, subcycling, implicit interface iterations | Extrapolate from the previous step, interpolate at synchronization times, or iterate until interface quantities converge |
| Algebraic system | Partitioned, monolithic, or block elimination | Solve subsystems separately, or assemble a block matrix and eliminate internal degrees of freedom |
| Space | Body-fitted grids, embedded boundaries, nonmatching discretizations | Interface quadrature, cell cutting, force distribution, and velocity interpolation |
| Unified representation | Energies, particles, or constraints | Combined potential energy, shared neighborhoods, or joint constraint projection |

| Coupling strategy | Selected work | Numerical problem |
| --- | --- | --- |
| Added mass | Causin et al. (2005) · [Added-Mass Effect in the Design of Partitioned Algorithms for Fluid–Structure Problems](https://doi.org/10.1016/j.cma.2004.12.005) | Stability of explicit exchange between light structures and incompressible flows |
| Partitioned and monolithic methods | Degroote et al. (2009) · [Performance of a New Partitioned Procedure versus a Monolithic Procedure in Fluid–Structure Interaction](https://doi.org/10.1016/j.compstruc.2008.11.013) | Computational costs of subiterations and monolithic solves |
| Conservative partitioning | Akbay et al. (2018) · [An extended partitioned method for conservative solid-fluid coupling](https://doi.org/10.1145/3197517.3201345) | Interface exchange between fluid and solid substeps |
| Unified particles | Macklin et al. (2014) · [Unified particle physics for real-time applications](https://doi.org/10.1145/2601097.2601152) | A common particle constraint framework for different phases and materials |
| Projection methods | Weiler et al. (2016) · [Projective fluids](https://doi.org/10.1145/2994258.2994282) | Fluid constraints and projective dynamics |
| Contact splitting | Xie et al. (2023) · [A Contact Proxy Splitting Method for Lagrangian Solid-Fluid Coupling](https://doi.org/10.1145/3592115) | Use contact proxies to separate the solid and fluid subproblems |
| Multibody and granular systems | Tasora et al. (2016) · [Chrono: An Open Source Multi-physics Dynamics Engine](https://doi.org/10.1007/978-3-319-40361-8_2) | Combine rigid-body, flexible-body, and granular modules in a dynamics engine |
| Film production | Lesser et al. (2022) · [Loki: a unified multiphysics simulation framework for production](https://doi.org/10.1145/3528223.3530058) | A unified multiphysics framework for production |

**See also**  [Time integration and stability](integration.md#time-integration-and-stability) · [Numerical solvers and optimization](solvers.md#numerical-solvers-and-optimization)

### Incompressible flow and moving solids

| Discretization | Selected work | Motion and loads |
| --- | --- | --- |
| Rigid bodies in fluids | Takahashi et al. (2002) · [The simulation of fluid-rigid body interaction](https://doi.org/10.1145/1242073.1242279) | Rigid-body motion and fluid forces |
| Rigid regions | Carlson et al. (2004) · [Rigid fluid: animating the interplay between rigid bodies and fluid](https://doi.org/10.1145/1015706.1015733) | Project fluid grid velocities onto rigid-body motion |
| Two-sided thin shells | Guendelman et al. (2005) · [Coupling water and smoke to thin deformable and rigid shells](https://graphics.stanford.edu/papers/thin_shells_fluid_coupling-sig05/) | Resolve fluxes and pressures of water or smoke separately on each side of a thin shell |
| Variational cut cells | Batty et al. (2007) · [A fast variational framework for accurate solid-fluid coupling](https://www.cs.ubc.ca/labs/imager/tr/2007/Batty_VariationalFluids/) | Minimize kinetic energy over partially filled cells |
| Two-way coupling | Robinson-Mosher et al. (2008) · [Two-way coupling of fluids to rigid and deformable solids and shells](https://physbam.stanford.edu/papers/stanford2008-01.pdf) | Couple fluids, rigid bodies, deformable solids, and shells through pressure impulses |
| Tangential velocity | Robinson-Mosher et al. (2009) · [Accurate tangential velocities for solid fluid coupling](https://doi.org/10.1145/1599470.1599500) | Reconstruct tangential velocity components near fluid–solid boundaries |
| Lagrangian meshes | Clausen et al. (2013) · [Simulating liquids and solid-liquid interactions with lagrangian meshes](https://doi.org/10.1145/2451236.2451243) | Contact between a moving liquid mesh and solids |
| Vortices | Vines et al. (2014) · [Vortical Inviscid Flows with Two-Way Solid-Fluid Coupling](https://doi.org/10.1109/tvcg.2013.95) | Two-way interaction between solid motion and inviscid vortical flow |
| Eulerian solids | Teng et al. (2016) · [Eulerian solid-fluid coupling](https://doi.org/10.1145/2980179.2980229) | Update solids and fluids on a common spatial grid |
| Positive-definite systems | Zarifi, Batty (2017) · [A positive-definite cut-cell method for strong two-way coupling between fluids and deformable bodies](https://doi.org/10.1145/3099564.3099572) | Use cut-cell geometry for strong coupling between fluids and elastic bodies |
| Reduced immersed methods | Brandt et al. (2019) · [The reduced immersed method for real-time fluid-elastic solid interaction and contact simulation](https://doi.org/10.1145/3355089.3356496) | Reduced degrees of freedom for elastic solids, fluids, and contact |
| Flow maps | Chen et al. (2024) · [Solid-Fluid Interaction on Particle Flow Maps](https://doi.org/10.1145/3687959) | Update solid–liquid interactions using particle flow maps |

**Researchers**  [Christopher Batty](people.md#p-batty-christopher) · [Philip Dutré](people.md#p-dutre-philip) · [Ron Fedkiw](people.md#p-fedkiw-ron) · [Raymond Yun Fei](people.md#p-fei-yun) · [Tamar Shinar](people.md#p-shinar-tamar) · [Fabian Löschner](people.md#p-loeschner-fabian)

**See also**  [Rigid bodies and fluids](rigid.md#fluids-fields-and-fracture) · [Swimming and flight](characters.md#swimming-flight-and-passive-motion) · [Fluid and soft body control](learning.md#fluid-and-soft-body-control)

### Particles and mixed discretizations

| Discretizations | Selected work | State transfer |
| --- | --- | --- |
| Unified particles | Solenthaler et al. (2007) · [A unified particle model for fluid–solid interactions](https://doi.org/10.1002/cav.162) | Represent material phases and interactions within a particle framework |
| Direct forcing | Becker et al. (2009) · [Direct Forcing for Lagrangian Rigid-Fluid Coupling](https://doi.org/10.1109/tvcg.2008.107) | Derive constraint forces from prescribed boundary velocities |
| SPH and rigid bodies | Akinci et al. (2012) · [Versatile rigid-fluid coupling for incompressible SPH](https://doi.org/10.1145/2185520.2185558) | Boundary particle volumes, pressure, and reaction forces |
| Staggered meshfree methods | He et al. (2012) · [Staggered meshless solid-fluid coupling](https://doi.org/10.1145/2366145.2366168) | Staggered solid and fluid variables and interface exchange |
| Fluids and finite elements | Yang et al. (2012) · [Realtime Two‐Way Coupling of Meshless Fluids and Nonlinear FEM](https://doi.org/10.1111/j.1467-8659.2012.03196.x) | Meshfree fluid loads and nonlinear elastic displacements |
| SPH and elastic solids | Akinci et al. (2013) · [Coupling elastic solids with smoothed particle hydrodynamics fluids](https://doi.org/10.1002/cav.1499) | Force transfer between fluids and deforming boundaries |
| MLS-MPM | Hu et al. (2018) · [A moving least squares material point method with displacement discontinuity and two-way rigid body coupling](https://doi.org/10.1145/3197517.3201293) | Compatibility criteria and two-way rigid-body interaction |
| SPH and PBD | Abu Rumman et al. (2020) · [ISPH–PBD: coupled simulation of incompressible fluids and deformable bodies](https://doi.org/10.1007/s00371-019-01700-y) | Feedback between incompressibility projection and deformation constraints |
| IQ-MPM | Fang et al. (2020) · [IQ-MPM: an interface quadrature material point method for non-sticky strongly two-way coupled nonlinear solids and fluids](https://doi.org/10.1145/3386569.3392438) | Enforce separation conditions at interface quadrature points |
| Kinetic methods and solids | Li, Desbrun (2023) · [Fluid-Solid Coupling in Kinetic Two-Phase Flow Simulation](https://doi.org/10.1145/3592138) | Two-phase distribution functions and solid motion |
| Differentiable rigid-body control | Li et al. (2023) · [DiffFR: Differentiable SPH-Based Fluid-Rigid Coupling for Rigid Body Control](https://doi.org/10.1145/3618318) | Backpropagate through SPH coupling to the control variables |

**Researchers**  [Jan Bender](people.md#p-bender-jan) · [Chenfanfu Jiang](people.md#p-jiang-chenfanfu) · [Barbara Solenthaler](people.md#p-solenthaler-barbara)

**See also**  [Two-way momentum exchange in SPH](sph.md#two-way-momentum-exchange) · [Fluid–structure interaction](fluids.md#fluidstructure-interaction) · [Gradient checks](inverse.md#gradient-checks)

### Coupled pressure and contact solves

| Unknowns | Selected work | Constraints |
| --- | --- | --- |
| Pressure and viscosity | Larionov et al. (2017) · [Variational stokes: a unified pressure-viscosity solver for accurate viscous liquids](https://doi.org/10.1145/3072959.3073628) | Solve incompressibility, viscous stress, and boundary conditions together |
| Rigid-body and particle pressures | Gissler et al. (2019) · [Interlinked SPH Pressure Solvers for Strong Fluid-Rigid Coupling](https://doi.org/10.1145/3284980) | Interlink the two pressure solvers |
| Pressure, viscosity, and contact | Takahashi, Batty (2020) · [Monolith: a monolithic pressure-viscosity-contact solver for strong two-way rigid-rigid rigid-fluid coupling](https://doi.org/10.1145/3414685.3417798) | Solve fluid and rigid-body contact constraints in a monolithic system |
| Grains and rigid bodies | Takahashi, Batty (2021) · [FrictionalMonolith: a monolithic optimization-based approach for granular flow with contact-aware rigid-body coupling](https://doi.org/10.1145/3478513.3480539) | Internal granular stresses, contact, and friction |
| Elastic solids and liquids | Takahashi, Batty (2022) · [ElastoMonolith: A Monolithic Optimization-Based Liquid Solver for Contact-Aware Elastic-Solid Coupling](https://doi.org/10.1145/3550454.3555474) | Elastic potential energy, incompressibility, and contact |
| SPH and friction | Probst, Teschner (2023) · [Monolithic Friction and Contact Handling for Rigid Bodies and Fluids Using SPH](https://doi.org/10.1111/cgf.14727) | Monolithic treatment of particle fluids and rigid-body contact |
| Wetting and friction | Probst, Teschner (2024) · [Unified Pressure, Surface Tension and Friction for SPH Fluids](https://doi.org/10.1145/3708034) | Unified pressure, surface tension, and friction constraints |

### Heterogeneous solids and friction

| Objects | Selected work | Coupling method |
| --- | --- | --- |
| Rods, shells, and volumes | Martin et al. (2010) · [Unified simulation of elastic rods, shells, and solids](https://doi.org/10.1145/1778765.1778776) | Unified geometric discretization of elasticity |
| Codimensional elastoplasticity | Jiang et al. (2017) · [Anisotropic elastoplasticity for cloth, knit and hair frictional contact](https://doi.org/10.1145/3072959.3073623) | Direction-dependent deformation and friction in fibers and fabrics |
| Shells and material points | Guo et al. (2018) · [A material point method for thin shells with frictional contact](https://doi.org/10.1145/3197517.3201346) | Thin-shell elastic energy and grid-based frictional contact |
| Multiple materials | Han et al. (2019) · [A Hybrid Material Point Method for Frictional Contact with Diverse Materials](https://doi.org/10.1145/3340258) | Hybrid material point discretization and contact |
| Coulomb friction | Ding, Schroeder (2020) · [Penalty Force for Coupling Materials with Coulomb Friction](https://doi.org/10.1109/tvcg.2019.2891591) | Penalty forces and sliding between materials |
| Contact across dimensions | Li et al. (2021) · [Codimensional incremental potential contact](https://doi.org/10.1145/3450626.3459767) | Distance-based potentials between points, curves, sheets, and volumes |
| Rigid and deformable bodies | Fernández-Fernández et al. (2024) · [STARK: A Unified Framework for Strongly Coupled Simulation of Rigid and Deformable Bodies with Frictional Contact](https://doi.org/10.1109/icra57147.2024.10610574) | Coupled potential energy, rigid-body degrees of freedom, and frictional contact |
| FEM and MPM | Li et al. (2024) · [A Dynamic Duo of Finite Elements and Material Points](https://www.physicsbasedanimation.com/2024/07/27/a-dynamic-duo-of-finite-elements-and-material-points/) | Combine two spatial discretizations and time integration schemes |
| Partitioning and displacement truncation | Chen et al. (2026) · [Divide and Truncate: A Penetration and Inversion Free Framework for Coupled Multi-physics System](https://doi.org/10.1145/3799902.3811143) | Truncate displacements within mutually exclusive regions to limit both penetration and element inversion |

**Researchers**  [Anka He Chen](people.md#p-chen-anka)

**See also**  [Incremental potential contact](contact.md#incremental-potential-contact-ipc) · [Material separation](mpm.md#contact-and-material-separation)

### Multiphase flow and surface tension

| Interface type | Selected work | Treatment across phases |
| --- | --- | --- |
| Two-phase level sets | Sussman et al. (1994) · [A Level Set Approach for Computing Solutions to Incompressible Two-Phase Flow](https://www.sciencedirect.com/science/article/pii/S0021999184711557) | Determine density and viscosity distributions from the level set |
| Interface jumps | Hong, Kim (2005) · [Discontinuous fluids](https://doi.org/10.1145/1073204.1073283) | Represent discontinuities in physical quantities across phases |
| Multiregion level sets | Losasso et al. (2006) · [Multiple interacting liquids](https://www.andyselle.com/papers/4/) | Update multiple liquid regions simultaneously |
| Lattice kinetic methods | Li et al. (2021) · [Kinetic-Based Multiphase Flow Simulation](https://doi.org/10.1109/tvcg.2020.2972357) | Use distribution functions to model interactions in multiphase flow |
| Subgrid dispersed phase | Mihalef et al. (2009) · [Simulation of two‐phase flow with sub‐scale droplet and bubble effects](https://doi.org/10.1111/j.1467-8659.2009.01362.x) | Exchange between small droplets or bubbles and the primary phase |
| MultiFLIP | Boyd, Bridson (2012) · [MultiFLIP for energetic two-phase fluid simulation](https://doi.org/10.1145/2159516.2159522) | Update particle velocities separately for the two phases |
| Unstructured grids | Misztal et al. (2014) · [Multiphase Flow of Immiscible Fluids on Unstructured Moving Meshes](https://doi.org/10.1109/tvcg.2013.97) | Represent interfaces between immiscible fluids explicitly with a moving mesh |
| Lattice Boltzmann method | Guo et al. (2017) · [A Unified Detail-Preserving Liquid Simulation by Two-Phase Lattice Boltzmann Modeling](https://doi.org/10.1109/tvcg.2016.2532335) | Two-phase kinetics and liquid surface details |
| Kinetic models | Li et al. (2022) · [Efficient kinetic simulation of two-phase flows](https://doi.org/10.1145/3528223.3530132) | Distribution functions in two-phase flow |
| Impulse ghost fluid method (GFM) | Sun et al. (2024) · [An Impulse Ghost Fluid Method for Simulating Two-Phase Flows](https://doi.org/10.1145/3687963) | Handle jumps between phases in the impulse formulation of the velocity update |
| Phase-field FLIP | Braun et al. (2025) · [Adaptive Phase-Field-FLIP for Very Large Scale Two-Phase Fluid Simulation](https://doi.org/10.1145/3730854) | Adaptive phase fields and particle–grid transfers |
| High density ratios | Bender et al. (2026) · [Primal SPH Solver for Strongly Coupled Multiphase Simulations with High Density Ratios](https://doi.org/10.1111/cgf.70559) | Multiphase SPH in primal variables |
| Multiscale two-phase flow | Wretborn et al. (2026) · [A unified multi-scale method for simulating two-phase immiscible flows](https://alexey.stomakhin.com/research/unifluids.html) | Connect resolved interfaces between layers with a subgrid dispersed phase |

### Mixtures and species transport

| Formulation | Selected work | Coupled variables |
| --- | --- | --- |
| Interfacial free energy | Cahn, Hilliard (1958) · [Free Energy of a Nonuniform System. I. Interfacial Free Energy](https://doi.org/10.1063/1.1744102) | Component concentrations and gradient energy |
| Mixture SPH | Ren et al. (2014) · [Multiple-Fluid SPH Simulation Using a Mixture Model](https://doi.org/10.1145/2645703) | Component volume fractions and relative drift |
| Free energy models | Yang et al. (2015) · [Fast multiple-fluid simulation using Helmholtz free energy](https://doi.org/10.1145/2816795.2818117) | Helmholtz free energy and mixing of multiple fluids |
| Mixing control | He et al. (2015) · [Simulation of fluid mixing with interface control](https://doi.org/10.1145/2786784.2786791) | Species diffusion and interface control |
| Multiphase solids and liquids | Yan et al. (2016) · [Multiphase SPH simulation for interactive fluids and solids](https://doi.org/10.1145/2897824.2925897) | Particle phase states and interactions between materials |
| Divergence-free mixtures | Jiang et al. (2020) · [A Divergence‐free Mixture Model for Multiphase Fluids](https://doi.org/10.1111/cgf.14102) | Divergence of the mixture velocity and mass transport in each phase |
| Nonequilibrium phases | Jiang, Lan (2021) · [A Dynamic Mixture Model for Non‐equilibrium Multiphase Fluids](https://doi.org/10.1111/cgf.14403) | Time-varying relative motion of components |
| Implicit mixing | Xu et al. (2023) · [An Implicitly Stable Mixture Model for Dynamic Multi-fluid Simulations](https://doi.org/10.1145/3610548.3618215) | Coupled interphase interactions and implicit stabilization |
| Multiphase viscoelasticity | Zhang et al. (2024) · [Multiphase Viscoelastic Non‐Newtonian Fluid Simulation](https://doi.org/10.1111/cgf.15180) | Viscoelastic stress in each phase and the mixture state |

**See also**  [Multiphase flow and miscibility](fluids.md#multiphase-flow-and-miscibility) · [Multiphase and non-Newtonian SPH](sph.md#multiphase-and-non-newtonian-fluids)

**Researchers**  [Bernhard Braun](people.md#p-braun-bernhard) · [Baoquan Chen](people.md#p-chen-baoquan) · [David Hyde](people.md#p-hyde-david) · [Xiaopei Liu](people.md#p-liu-xiaopei) · [Bo Ren](people.md#p-ren-bo) · [Andrew Selle](people.md#p-selle-andrew) · [Mark Sussman](people.md#p-sussman-mark) · [Yonghao Yue](people.md#p-yue-yonghao)

### Capillarity and contact lines

| Forces and geometry | Selected work | Discretization |
| --- | --- | --- |
| Continuum surface force | Brackbill et al. (1992) · [A Continuum Method for Modeling Surface Tension](https://www.sciencedirect.com/science/article/pii/002199919290240Y) | Construct a volumetric force from curvature and the color field gradient |
| Surface droplets | Wang et al. (2005) · [Water drops on surfaces](https://doi.org/10.1145/1073204.1073284) | Interactions between droplets and solid surfaces |
| Particle adhesion | Akinci et al. (2013) · [Versatile surface tension and adhesion for SPH fluids](https://doi.org/10.1145/2508363.2508395) | Liquid cohesion and adhesion to solid walls |
| Codimensional surface tension | Zhu et al. (2014) · [Codimensional surface tension flow on simplicial complexes](https://doi.org/10.1145/2601097.2601201) | Simplicial complexes for films, filaments, and bulk liquid |
| Subgrid interfaces | Chen et al. (2020) · [An extended cut-cell method for sub-grid liquids tracking with surface tension](https://doi.org/10.1145/3414685.3417859) | Extended cut cells and surface tension |
| High surface energy | Hyde et al. (2020) · [An implicit updated lagrangian formulation for liquids with large surface energy](https://dabh.io/papers/implicit_mpm_surface_tension.pdf) | Treat surface energy implicitly in an updated Lagrangian formulation |
| Three-phase contact line | Ruan et al. (2021) · [Solid-fluid interaction with surface-tension-dominant contact](https://cfcs.pku.edu.cn/baoquan/docs/2021-08/20210801195259756621.pdf) | Solid–liquid–gas contact dominated by surface tension |
| Variable surface tension | Chen et al. (2021) · [A momentum-conserving implicit material point method for surface tension with contact angles and spatial gradients](https://doi.org/10.1145/3450626.3459874) | Contact angle, surface tension gradients, and momentum conservation |
| Hydrophilic and hydrophobic surfaces | Liu et al. (2022) · [Hydrophobic and Hydrophilic Solid-Fluid Interaction](https://doi.org/10.1145/3550454.3555478) | Wetting properties of solids and liquid motion |
| Implicit particle forces | Jeske et al. (2024) · [Implicit Surface Tension for SPH Fluid Simulation](https://doi.org/10.1145/3631936) | Solve for surface tension and velocity together |

### Bubbles and films

| Scale | Selected work | Physical constraints |
| --- | --- | --- |
| Bubble clusters | Kim et al. (2007) · [Simulation of bubbles in foam with the volume control method](https://doi.org/10.1145/1276377.1276500) | Bubble volume and interface motion |
| Liquid foam | Busaryev et al. (2012) · [Animating bubble interactions in a liquid foam](https://doi.org/10.1145/2185520.2185559) | Geometry and forces between neighboring bubbles |
| Multiple surfaces | Da et al. (2015) · [Double bubbles sans toil and trouble: discrete circulation-preserving vortex sheets for soap films and foams](https://doi.org/10.1145/2767003) | Soap film junctions and circulation |
| Enclosed gas pockets | Goldade et al. (2020) · [Constraint bubbles and affine regions: reduced fluid models for efficient immersed bubbles and flexible spatial coarsening](https://doi.org/10.1145/3386569.3392455) | Represent bubbles with volume constraints |
| Variable thickness | Ishida et al. (2020) · [A model for soap film dynamics with evolving thickness](https://doi.org/10.1145/3386569.3392405) | Film geometry and local drainage |
| Surfactants | Huang et al. (2020) · [Chemomechanical simulation of soap film flow on spherical bubbles](https://doi.org/10.1145/3386569.3392094) | Surface concentration transport and surface tension gradients |
| Bubble acoustics | Xue et al. (2023) · [Improved Water Sound Synthesis using Coupled Bubbles](https://doi.org/10.1145/3592424) | Coupled bubble oscillations and sound radiation |
| Sharp interfaces | Wang et al. (2025) · [Kinetic Free-Surface Flows and Foams with Sharp Interfaces](https://doi.org/10.1145/3763288) | Represent free surfaces and foams in a kinetic framework |

**See also**  [Bubbles, foam and whitewater](fluids.md#bubbles-foam-and-whitewater) · [Physics-based sound](sound.md#from-motion-to-sound) · [Bubble acoustics](sound.md#bubble-acoustics)

### Wet fibers and porous media

| Material | Selected work | Transport and forces |
| --- | --- | --- |
| Porous bodies | Lenaerts et al. (2008) · [Porous flow in particle-based fluid simulations](https://doi.org/10.1145/1360612.1360648) | Transport between free liquid and liquid stored in pores |
| Wet hair | Rungjiratananon et al. (2012) · [Wetting Effects in Hair Simulation](https://doi.org/10.1111/j.1467-8659.2012.03191.x) | Liquid-induced cohesion between hair strands |
| Porous surfaces | Patkar, Chaudhuri (2013) · [Wetting of Porous Solids](https://doi.org/10.1109/tvcg.2013.8) | Wetting and internal liquid absorption |
| Free liquid and hair | Fei et al. (2017) · [A multi-scale model for simulating liquid-hair interactions](https://www.cs.columbia.edu/cg/liquidhair/index.html) | Bulk liquid, films along strands, and liquid bridges between fibers |
| Fabric | Fei et al. (2018) · [A multi-scale model for simulating liquid-fabric interactions](https://doi.org/10.1145/3197517.3201392) | Fabric deformation, pore pressure, drag, and liquid migration |
| Cloth staining | Wang et al. (2018) · [Stain Formation on Deforming Inelastic Cloth](https://doi.org/10.1109/tvcg.2017.2789203) | Fabric deformation and solute deposition |
| Shear-dependent liquids | Fei et al. (2019) · [A multi-scale model for coupling strands with shear-dependent liquid](https://doi.org/10.1145/3355089.3356532) | Strand motion and non-Newtonian liquid films |
| Multifluid seepage | Ren et al. (2021) · [Unified particle system for multiple-fluid flow and porous material](https://doi.org/10.1145/3450626.3459764) | Particle representations of multiple liquids and porous materials |
| Implicit seepage | Böttcher et al. (2025) · [Implicit Incompressible Porous Flow using SPH](https://doi.org/10.1145/3763325) | Incompressibility constraints on pore fluid and free liquid |

**Researchers**  [Stefan Rhys Jeske](people.md#p-jeske-stefan)

### Sediment and multiphase granular flow

| Phases | Selected work | Coupling mechanism |
| --- | --- | --- |
| Fluids and grains | Lenaerts, Dutré (2009) · [Mixing Fluids and Granular Materials](https://doi.org/10.1111/j.1467-8659.2009.01360.x) | Grain contact, interphase interactions, and mixing |
| Wet sand | Tampubolon et al. (2017) · [Multi-species simulation of porous sand and water mixtures](https://doi.org/10.1145/3072959.3073651) | Porosity and momentum exchange in multispecies sand–water mixtures |
| Sediment | Gao et al. (2018) · [Animating fluid sediment mixture in particle-laden flows](https://doi.org/10.1145/3197517.3201309) | Suspension and settling |
| Seepage and instability | Wang et al. (2021) · [Visual Simulation of Soil-Structure Destruction with Seepage Flows](https://doi.org/10.1145/3480141) | Forces on soil and seepage-induced failure |
| Granule-in-cell | Tang et al. (2025) · [The Granule-In-Cell Method for Simulating Sand–Water Mixtures](https://doi.org/10.1145/3763279) | Grain volume and exchange with the water grid |
| Air, water, and sand | Xiao et al. (2026) · [Volume-Preserving LBM-MPM Coupling for Air-Water-Sand Mixtures](https://s2026.conference-schedule.org/presentation/?id=papers_297&sess=sess108) | Volume and momentum transfers between LBM and MPM |
| Dynamic capillary bridges | Xu et al. (2026) · [Dynamic Capillary Bonds: A Unified Particle Framework for Multiphase Sand-Water Mixtures](https://doi.org/10.1145/3873961) | Water distribution and grain cohesion |

**Researchers**  [Bedřich Beneš](people.md#p-benes-bedrich)

### Heat transport and phase change

| Process | Selected work | State transitions |
| --- | --- | --- |
| Melting ice | Iwasaki et al. (2010) · [Fast Particle‐based Visual Simulation of Ice Melting](https://doi.org/10.1111/j.1467-8659.2010.01810.x) | Heat absorption by ice particles and motion of the resulting liquid |
| Ice formation | Im et al. (2013) · [A Particle‐Grid Method for Opaque Ice Formation](https://doi.org/10.1111/cgf.12057) | Particle–grid heat exchange and formation of opaque ice |
| Solid–liquid phase change | Stomakhin et al. (2014) · [Augmented MPM for phase-change and varied materials](https://disneyanimation.com/publications/augmented-mpm-for-phase-change-and-varied-materials/) | Pressure, temperature, phase fractions, and constitutive response |
| Thermoviscoelasticity | Takahashi et al. (2014) · [Fast simulation of viscous fluids with elasticity and thermal conductivity using position-based dynamics](https://doi.org/10.1016/j.cag.2014.06.002) | Heat conduction and rheological properties |
| Evaporation and condensation | Hochstetter, Kolb (2017) · [Evaporation and condensation of SPH-based fluids](https://doi.org/10.1145/3099564.3099580) | Mass and heat transfer between the liquid and gas phases |
| Cooking and deformation | Ding et al. (2019) · [A thermomechanical material point method for baking and cooking](https://doi.org/10.1145/3355089.3356537) | Temperature changes, volumetric expansion, and material response |
| Viscoelastic phase changes | Su et al. (2021) · [A unified second-order accurate in time MPM formulation for simulating viscoelastic liquids with phase change](https://doi.org/10.1145/3450626.3459820) | Second-order time integration of thermal and constitutive evolution |
| Thermal spraying | Jeske et al. (2022) · [Application and benchmark of SPH for modeling the impact in thermal spraying](https://doi.org/10.1007/s40571-022-00459-9) | Droplet impact, heat transfer, and phase evolution |
| Melt pools | Jeske et al. (2023) · [Quantitative evaluation of SPH in TIG spot welding](https://doi.org/10.1007/s40571-022-00465-x) | Heat sources, solid–liquid phase boundaries, and flow |
| Radiative heat transfer | Bati et al. (2023) · [Coupling Conduction, Convection and Radiative Transfer in a Single Path-Space: Application to Infrared Rendering](https://doi.org/10.1145/3592121) | Combined conduction, convection, and radiative transfer |
| Phase fields | Tu et al. (2024) · [A Unified MPM Framework Supporting Phase-field Models and Elastic-viscoplastic Phase Transition](https://doi.org/10.1145/3638047) | Phase-field variables and elastic–viscoplastic transitions |
| Thin-film freezing | Liu et al. (2025) · [Controllable Complex Freezing Dynamics Simulation on Thin Films](https://doi.org/10.1145/3731170) | Freezing fronts and crystal morphology in thin films |

### Reactions and combustion

| System | Selected work | Feedback |
| --- | --- | --- |
| Combustion interfaces | Nguyen et al. (2002) · [Physically Based Modeling and Animation of Fire](https://graphics.stanford.edu/~henrik/papers/fire/) | Flame front propagation and expansion due to combustion |
| Premixed flames | Hong et al. (2007) · [Wrinkled flames and cellular patterns](https://doi.org/10.1145/1239451.1239498) | Flame wrinkling and cellular instability |
| Surface combustion | Jeong, Kim (2013) · [Combustion Waves on the Point Set Surface](https://doi.org/10.1111/cgf.12230) | Propagation of combustion waves over a surface |
| Trees | Pirk et al. (2017) · [Interactive Wood Combustion for Botanical Tree Models](https://storage.googleapis.com/pirk.io/papers/Pirk.etal-2017-WoodCombustion.pdf) | Pyrolysis, changes in wood geometry, and heat flux |
| Forests and buildings | Wrede et al. (2026) · [Flamescapes: Simulating the Wildlandfire Urban Interface](https://doi.org/10.1145/3842518) | Fire spread between vegetation and buildings |

### Electromagnetic fields and mechanics

| Interaction | Selected work | Exchanged quantities |
| --- | --- | --- |
| Electrical breakdown | Kim, Lin (2007) · [Fast Animation of Lightning Using an Adaptive Mesh](https://www.tkim.graphics/FAST_LIGHTNING/) | Electric potential distribution and growth of discharge channels |
| Permanent magnets | Thomaszewski et al. (2008) · [Magnets in motion](https://doi.org/10.1145/1409060.1409115) | Rigid-body pose, magnetic force, and torque |
| Ferrofluids | Huang et al. (2019) · [On the accurate large-scale simulation of ferrofluids](https://doi.org/10.1145/3306346.3322973) | Feedback between the liquid surface and the surrounding magnetic field |
| Interfacial magnetic forces | Huang, Michels (2020) · [Surface-only ferrofluids](https://doi.org/10.1145/3414685.3417799) | Boundary formulation for ferrofluids |
| Nonlinear magnetization | Sun et al. (2021) · [A material point method for nonlinearly magnetized materials](https://doi.org/10.1145/3478513.3480541) | Material point deformation and magnetization state |
| Magnetoelastic shells | Chen et al. (2022) · [Simulation and optimization of magnetoelastic thin shells](https://doi.org/10.1145/3528223.3530142) | External field, magnetization direction, and thin-shell deformation |
| Current loops | Shao et al. (2023) · [A Current Loop Model for the Fast Simulation of Ferrofluids](https://doi.org/10.1109/tvcg.2022.3211414) | Equivalent current representation of ferrofluids |
| Strongly coupled rigid bodies | Westhofen et al. (2024) · [Strongly Coupled Simulation of Magnetic Rigid Bodies](https://doi.org/10.1111/cgf.15185) | Update magnetic forces and rigid-body motion implicitly |
| Grid-based ferrofluids | Ni et al. (2024) · [An Induce-on-Boundary Magnetostatic Solver for Grid-Based Ferrofluids](https://doi.org/10.1145/3658124) | Solve the magnetostatic problem on material boundaries |

**See also**  [Ferrofluids](fluids.md#ferrofluids) · [Magnetoelasticity and active materials](solids.md#active-materials-and-fluidstructure-interaction) · [Mechanism design](inverse.md#mechanisms-and-soft-robots)

### Multiscale and distributed coupling

| Subsystems | Selected work | Conversion and synchronization |
| --- | --- | --- |
| SPH and level sets | Losasso et al. (2008) · [Two-Way Coupled SPH and Particle Level Set Fluid Simulation](https://doi.org/10.1109/tvcg.2008.37) | Exchange flow information between particle and grid regions |
| Water bodies and height fields | Chentanez et al. (2015) · [Coupling 3D Eulerian, Heightfield and Particle Methods for Interactive Simulation of Large Scale Liquid Phenomena](https://doi.org/10.1109/tvcg.2015.2449303) | Fluxes between 3D water volumes, 2D height fields, and spray particles |
| Discrete and continuum granular models | Yue et al. (2018) · [Hybrid grains: adaptive coupling of discrete and continuum simulations of granular media](https://doi.org/10.1145/3272127.3275095) | Switch scales based on local motion |
| Turbulence and moving bodies | Li et al. (2020) · [Fast and scalable turbulent flow simulation with two-way coupling](https://doi.org/10.1145/3386569.3392400) | Scalable two-way fluid–solid coupling |
| Waves and three-dimensional liquids | Schreck, Wojtan (2022) · [Coupling 3D Liquid Simulation with 2D Wave Propagation for Large Scale Water Surface Animation Using the Equivalent Sources Method](https://doi.org/10.1111/cgf.14478) | Two-dimensional wave propagation and local three-dimensional motion |
| Fluids and rigid bodies across compute nodes | Shi et al. (2024) · [Adaptive Distributed Simulation of Fluids and Rigid Bodies](https://doi.org/10.1145/3677388.3696334) | Distributed domain decomposition and coupling |
| Nonlinear waves | Wang et al. (2026) · [Hamiltonian Two-Way Coupling of Nonlinear Waves and 3D Flows](https://doi.org/10.1145/3842540) | Waves and three-dimensional flows in a Hamiltonian system |

**See also**  [Exchange between materials](models.md#exchange-between-materials) · [Multirate updates](integration.md#multirate-and-asynchronous-updates) · [Parallelism and load balancing](solvers.md#parallelism-and-load-balancing)

## Interfaces, boundaries and topology changes

### Interface tracking

| Representation | Selected work | Geometry update |
| --- | --- | --- |
| Volume of fluid (VOF) | Hirt, Nichols (1981) · [Volume of Fluid (VOF) Method for the Dynamics of Free Boundaries](https://doi.org/10.1016/0021-9991%2881%2990145-5) | Phase fractions and fluxes in control volumes |
| Level sets | Osher, Sethian (1988) · [Fronts Propagating with Curvature-Dependent Speed: Algorithms Based on Hamilton–Jacobi Formulations](https://doi.org/10.1016/0021-9991%2888%2990002-2) | Advance the interface as the zero level set of a higher-dimensional function |
| Front tracking | Unverdi, Tryggvason (1992) · [A Front-Tracking Method for Viscous, Incompressible, Multi-Fluid Flows](https://www.sciencedirect.com/science/article/pii/002199919290307K) | Transfer interface information between an explicit front and a fixed grid |
| Particle level sets | Enright et al. (2002) · [Animation and Rendering of Complex Water Surfaces](https://www-graphics.stanford.edu/papers/water-sg02/) | Use escaped particles to correct the signed distance field |
| Error compensation | Bojsen-Hansen, Wojtan (2013) · [Liquid surface tracking with error compensation](https://doi.org/10.1145/2461912.2461991) | Correct transport using errors in liquid surface tracking |
| Semi-Lagrangian contouring | Li et al. (2016) · [Multiphase Interface Tracking with Fast Semi-Lagrangian Contouring](https://doi.org/10.1109/tvcg.2015.2476788) | Advection and reconstruction of multiphase contours |
| Semi-explicit surfaces | Yang et al. (2019) · [A Semi-Explicit Surface Tracking Mechanism for Multi-Phase Immiscible Liquids](https://doi.org/10.1109/tvcg.2018.2864283) | Interfaces between multiple immiscible liquids |
| Gradients and reference maps | Li et al. (2023) · [GARM-LS: A Gradient-Augmented Reference-Map Method for Level-Set Fluid Simulation](https://doi.org/10.1145/3618377) | Trace interface positions and derivatives backward |
| Neural particle level sets | Chen et al. (2025) · [A Neural Particle Level Set Method for Dynamic Interface Tracking](https://doi.org/10.1145/3730399) | Learn a particle-assisted representation of moving interfaces |
| Multiphase distance fields | Galin et al. (2026) · [The PhaseTree: Multiphase Signed Distance Fields](https://doi.org/10.1145/3811379) | Hierarchical representation of material regions and signed distances |

**Researchers**  [Ryoichi Ando](people.md#p-ando-ryoichi) · [Vinicius C. Azevedo](people.md#p-azevedo-vinicius) · [Christopher Batty](people.md#p-batty-christopher) · [Baoquan Chen](people.md#p-chen-baoquan) · [Ron Fedkiw](people.md#p-fedkiw-ron) · [Fabrice Neyret](people.md#p-neyret-fabrice) · [Éric Paquette](people.md#p-paquette-eric) · [Andrew Selle](people.md#p-selle-andrew) · [Mark Sussman](people.md#p-sussman-mark) · [Greg Turk](people.md#p-turk-greg) · [Chris Wojtan](people.md#p-wojtan-chris) · [Xubo Yang](people.md#p-yang-xubo) · [Stanley Osher](people.md#p-osher-stanley) · [James A. Sethian](people.md#p-sethian-james)

**Research groups**  [ISTA Visual Computing](people.md#g-ista)

### Boundary conditions and exchange

| Condition | Representative discretization | Checks near the interface |
| --- | --- | --- |
| No penetration and no slip | Peskin (2002) · [The Immersed Boundary Method](https://math.nyu.edu/~peskin/papers/acta_numerica.pdf) | Power consistency between velocity interpolation and boundary force distribution |
| Interface jumps | Fedkiw et al. (1999) · [A Non-oscillatory Eulerian Approach to Interfaces in Multimaterial Flows (the Ghost Fluid Method)](https://doi.org/10.1006/jcph.1999.6236) | Check whether ghost states reproduce the prescribed jumps |
| Irregular voxels | Roble et al. (2005) · [Cartesian grid fluid simulation with irregular boundary voxels](https://doi.org/10.1145/1187112.1187279) | Normal velocity and net flux at cut boundaries |
| Separation from solids | Lai et al. (2020) · [Fast and Scalable Solvers for the Fluid Pressure Equations with Separating Solid Boundary Conditions](https://doi.org/10.1111/cgf.13909) | Unilateral pressure, gap, and relative normal velocity |
| Particle walls | Bender et al. (2019) · [Volume Maps: An Implicit Boundary Representation for SPH](https://doi.org/10.1145/3359566.3360077) | Boundary volume and missing kernel support |
| Interior–exterior coupling | Ni et al. (2026) · [Efficient Open-Boundary Poisson Solves](https://doi.org/10.1145/3842558) | Match field values and normal derivatives between finite volumes and boundary elements |
| Open boundaries | Tafuni et al. (2018) · [A versatile algorithm for the treatment of open boundary conditions in Smoothed particle hydrodynamics GPU models](https://doi.org/10.1016/j.cma.2018.08.004) | Inlet and outlet flow rates, reflections, and particle insertion and removal |

**Researchers**  [Vinicius C. Azevedo](people.md#p-azevedo-vinicius) · [Dan Koschier](people.md#p-koschier-dan) · [Xinxin Zhang](people.md#p-zhang-xinxin)

### Topology updates

| Event | Selected work | Geometric operation |
| --- | --- | --- |
| Local splitting and merging | Wojtan et al. (2009) · [Deforming meshes that split and merge](https://doi.org/10.1145/1531326.1531382) | Deforming meshes and implicit detection of topology changes |
| Explicit surfaces | Brochu, Bridson (2009) · [Robust Topological Operations for Dynamic Explicit Surfaces](https://doi.org/10.1137/080737617) | Update connectivity with collision detection |
| Multimaterial junctions | Da et al. (2014) · [Multimaterial mesh-based surface tracking](https://doi.org/10.1145/2601097.2601146) | Nonmanifold surfaces with region labels |
| Implicit topology changes | Heiss-Synak et al. (2024) · [Multi-Material Mesh-Based Surface Tracking with Implicit Topology Changes](https://visualcomputing.ist.ac.at/publications/2024/SDTF/) | Use local implicit fields to determine separation and merging of material regions |
| Adaptive cloth | Narain et al. (2012) · [Adaptive Anisotropic Remeshing for Cloth Simulation](https://escholarship.org/uc/item/5s1775xd) | Change mesh connectivity and transfer material state |
| In-timestep remeshing | Ferguson et al. (2023) · [In-Timestep Remeshing for Contacting Elastodynamics](https://zferg.us/research/in-timestep-remeshing/) | Update the discretization during the elastic contact solve |
| Material fracture | Wolper et al. (2019) · [CD-MPM: continuum damage material point methods for dynamic fracture animation](https://doi.org/10.1145/3306346.3322949) | Damage evolution creates new material boundaries |

<a name="coupling-tests"></a>

## Data and benchmarks

| Benchmark | Fixed inputs | Measurements and errors |
| --- | --- | --- |
| [Turek–Hron fluid–structure interaction benchmark](https://docs.feelpp.org/toolboxes/latest/fsi/TurekHron/index.html) | Channel, cylinder, and elastic tail plate with prescribed inlet conditions and material parameters | Tip displacement, lift, drag, amplitude, and frequency |
| [Rising bubble (Hysing et al.)](https://doi.org/10.1002/fld.1934) | Gas-to-liquid density and viscosity ratios, surface tension, and initial radius | Center of mass, rise velocity, circularity, and area |
| Static drop, liquid bridge, and floating needle | Curvature sign convention, contact angle, and surface tension | Laplace pressure jump, spurious currents, contact line, and support force |
| Light floating body | Fluid-to-solid mass ratio, time step, subiterations, and relaxation | Normal velocity mismatch, net impulse, interface power, and residuals |
| Dripping wet fabric | Porosity, capillary pressure, inflow, and outflow fluxes | Liquid stored in pores, attached film, free liquid, and cumulative outflow |
| One-dimensional Stefan problem | Thermal conductivity, initial temperature, latent heat, and boundary temperature | Temperature profile, phase boundary position, total enthalpy, and boundary heat flux |
| Vortex reversal and droplet coalescence | Reversible velocity field or prescribed contact event | Geometric error after flow reversal, volume of each phase, and number of connected components |
| Exchange across grids | Hold the load fixed and vary the resolution on each side and the ratio of time steps | Net force, net torque, and power balance across the interface |

## Books and surveys

| Category | Reference |
| --- | --- |
| Computer graphics | Holz et al. (2025) · [Multiphysics Simulation Methods in Computer Graphics](https://doi.org/10.1111/cgf.70082) |
| Free surfaces | Scardovelli, Zaleski (1999) · [Direct Numerical Simulation of Free-Surface and Interfacial Flow](https://doi.org/10.1146/annurev.fluid.31.1.567) |
| Partitioned solvers | Degroote (2013) · [Partitioned Simulation of Fluid-Structure Interaction: Coupling Black-Box Solvers with Quasi-Newton Techniques](https://doi.org/10.1007/s11831-013-9085-5) |
| Multiphase particle flows | Wang et al. (2016) · [An overview of smoothed particle hydrodynamics for simulating multiphase flow](https://doi.org/10.1016/j.apm.2016.06.030) |
| Magnetic fields | Ni et al. (2026) · [Magnetic Modeling and Simulation for Computer Graphics](https://doi.org/10.1111/cgf.70418) |
| Fluid animation | Bridson (2015) · [Fluid Simulation for Computer Graphics](https://doi.org/10.1201/9781315266008) |

## Courses and notes

- Holz et al. (2025) · [Eurographics STAR report and slides](https://multi.physics-simulation.org/)
- Löschner et al. (2026) · [Simulation Methods for Multiphysics Phenomena in Visual Computing](https://multi.physics-simulation.org/)
- Jiang et al. (2016) · [The Material Point Method for Simulating Continuum Materials](https://alexey.stomakhin.com/research/siggraph2016_mpm.pdf)

## Open-source implementations

| Implementation | Coupling or geometry modules |
| --- | --- |
| [preCICE](https://github.com/precice/precice) · [Tutorials](https://github.com/precice/tutorials) | Partitioned solvers, mapping between grids, and interface iterations |
| [STARK](https://github.com/InteractiveComputerGraphics/stark) | Rigid bodies, elastic solids, and frictional contact |
| [libWetHair](https://github.com/raymondyfei/libWetHair) · [libWetCloth](https://github.com/raymondyfei/libwetcloth) | Hair, fabric, liquid films, and bulk liquid |
| [SPlisHSPlasH](https://github.com/InteractiveComputerGraphics/SPlisHSPlasH) | Boundary sampling, particle pressure, and fluid–solid exchange |
| [El Topo](https://www.cs.ubc.ca/labs/imager/tr/2009/eltopo/eltopo.html) · [El Topo source code](https://github.com/tysonbrochu/eltopo) | Explicit surface tracking and topology changes |

[Topic index](#topic-index) · [Courses and lectures](courses.md#courses-by-topic) · [Paper search](literature.md#conferences-journals-and-search) · [Software and tools](software.md) · [Researchers and groups](people.md) · [Home](../../README_EN.md)
