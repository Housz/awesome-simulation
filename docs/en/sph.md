# Smoothed particle hydrodynamics

[中文](../sph.md) · [Home](../../README_EN.md) · [Research map](../../README_EN.md#research-map) · [Topic index](#topic-index) · [Books and surveys](#books-and-surveys) · [Courses and notes](#courses-and-notes) · [Open-source implementations](#open-source-implementations) · [Data and benchmarks](#data-and-benchmarks) · [Researchers and groups](people.md)

## Topic index

| Phenomena and tasks | Methods | Related topics |
| --- | --- | --- |
| Bodies of water, droplets, and splashes | [Pressure and incompressibility](#pressure-and-incompressibility) · [Surface tension and wetting](#surface-tension-and-wetting) · [Thin layers and surface reconstruction](#thin-layers-and-surface-reconstruction) | [Free surfaces and multiple scales](fluids.md#free-surfaces-and-multiple-scales) |
| High-speed flows, viscous flows, and vortices | [Kernels and particle distributions](#kernels-and-particle-distributions) · [Viscosity and vorticity](#viscosity-and-vorticity) | [Vortices and turbulence](fluids.md#vortices-and-turbulence) |
| Floating bodies, shells, and absorbent materials | [Walls and open boundaries](#walls-and-open-boundaries) · [Two-way momentum exchange](#two-way-momentum-exchange) · [Heat transport and porous media](#heat-transport-and-porous-media) | [Multiphysics coupling](coupling.md#multiphysics-coupling-and-phase-change) |
| Mixing, deformation, and fracture | [Multiphase and non-Newtonian fluids](#multiphase-and-non-newtonian-fluids) · [Elastic solids and grains](#elastic-solids-and-grains) | [Sand, snow and granular materials](mpm.md#sand-snow-and-granular-materials) |
| Scalability and control | [Neighborhood search and adaptivity](#neighborhood-search-and-adaptivity) · [Control and differentiable simulation](#control-and-differentiable-simulation) | [Particle–grid transfers](fluids.md#particlegrid-transfers) · [Gradient checks](inverse.md#gradient-checks) |

**Researchers**  [Philip Dutré](people.md#p-dutre-philip) · [Xiaowei He](people.md#p-he-xiaowei) · [Dan Koschier](people.md#p-koschier-dan) · [Sheng Li](people.md#p-li-sheng) · [Tetsuya Takahashi](people.md#p-takahashi-tetsuya) · [Matthias Teschner](people.md#p-teschner-matthias) · [Rene Winchenbach](people.md#p-winchenbach-rene)

**Research groups**  [ETH Zürich · Simulation and Animation](people.md#g-eth) · [Interactive Computer Graphics](people.md#g-icg)

## Scope of particle discretization

| Discretization | Particle attributes | Neighborhood or grid operations |
| --- | --- | --- |
| Classical SPH | Mass, position, velocity, and density | Compute density by kernel-weighted mass summation or by integrating the continuity equation. Exchange momentum between particle pairs |
| Position-based fluids | Positions, predicted positions, and constraint multipliers | Correct positions using local density constraints, then update velocities |
| SPH solids | Reference configuration, deformation gradient, and stress | Discretize displacement gradients and internal forces over reference or current neighborhoods |
| Hybrid solvers | Particle velocities, grid velocities, and grid pressures | [IISPH and FLIP](#neighborhood-search-and-adaptivity) · [MPM transfers](mpm.md#transfer-and-material-errors) |
| Surface reconstruction | Sample centers, kernel shapes, and weights | Reconstruct an isosurface with a kernel scale independent of the dynamics discretization |

### Kernels and particle distributions

| Problem | Selected work | Discretization |
| --- | --- | --- |
| Origins | Lucy (1977) · [A Numerical Approach to the Testing of the Fission Hypothesis](https://doi.org/10.1086/112164) | Particle approximation of self-gravitating fluids |
| Kernel interpolation | Gingold, Monaghan (1977) · [Smoothed particle hydrodynamics: theory and application to non-spherical stars](https://doi.org/10.1093/mnras/181.3.375) | Reconstruct density and its spatial derivatives from moving samples |
| XSPH | Monaghan (1989) · [On the Problem of Penetration in Particle Methods](https://www.sciencedirect.com/science/article/pii/0021999189900326) | Add a kernel-weighted average of relative velocities to the particle advection velocity to reduce interpenetration between streams |
| Compactly supported kernels | Wendland (1995) · [Piecewise Polynomial, Positive Definite and Compactly Supported Radial Functions of Minimal Degree](https://doi.org/10.1007/BF02123482) | Compactly supported radial basis functions for different dimensions and smoothness orders |
| Deformable bodies | Desbrun, Gascuel (1996) · [Smoothed Particles: A new paradigm for animating highly deformable bodies](https://doi.org/10.1007/978-3-7091-7486-9_5) | Kernel-weighted interpolation and meshfree internal forces |
| Interactive animation | Müller et al. (2003) · [Particle-Based Fluid Simulation for Interactive Applications](https://matthias-research.github.io/pages/publications/sca03.pdf) | Separate operators for density, pressure gradients, viscosity, and surface forces |
| Artificial stress | Monaghan (2000) · [SPH without a Tensile Instability](https://doi.org/10.1006/jcph.2000.6439) | Short-range repulsion in regions under tension |
| Pairing instability | Dehnen, Aly (2012) · [Improving convergence in smoothed particle hydrodynamics simulations without pairing instability: SPH without pairing instability](https://doi.org/10.1111/j.1365-2966.2012.21439.x) | Fourier properties of kernels, Wendland kernels, and sampling with many neighbors |
| Consistency | Litvinov et al. (2015) · [Towards consistence and convergence of conservative SPH approximations](https://doi.org/10.1016/j.jcp.2015.08.041) | Particle quadrature errors and convergence of conservative gradient approximations |
| Kernel normalization | Calderon-Sanchez et al. (2019) · [A geometric formulation of the Shepard renormalization factor](https://doi.org/10.1016/j.compfluid.2019.02.020) | Shepard normalization over truncated neighborhoods |
| First derivatives | Westhofen et al. (2023) · [A comparison of linear consistent correction methods for first-order SPH derivatives](https://doi.org/10.1145/3606933) | Compare linear field reproduction and gradient correction schemes |
| Density diffusion | Antuono et al. (2010) · [Free-surface flows solved by means of SPH schemes with numerical diffusive terms](https://doi.org/10.1016/j.cpc.2009.11.002) | Numerical diffusion in the continuity equation and pressure noise |
| δ-SPH | Marrone et al. (2011) · [δ-SPH Model for Simulating Violent Impact Flows](https://doi.org/10.1016/j.cma.2010.12.016) | Use density diffusion to suppress spurious pressure oscillations under strong impacts |
| Particle shifting | Lind et al. (2012) · [Incompressible smoothed particle hydrodynamics for free-surface flows: A generalised diffusion-based algorithm for stability and validations for impulsive flows and propagating waves](https://doi.org/10.1016/j.jcp.2011.10.027) | Adjust sample positions based on particle distribution and correct the sampled fields |
| Transport velocity | Adami et al. (2013) · [A transport-velocity formulation for smoothed particle hydrodynamics](https://doi.org/10.1016/j.jcp.2013.01.043) | Distinguish the velocity that defines momentum from the velocity used to advect particles |
| Tensile instability | Sun et al. (2018) · [Multi-resolution Delta-plus-SPH with tensile instability control: Towards high Reynolds number flows](https://doi.org/10.1016/j.cpc.2017.11.016) | Treatment of negative pressure in multiresolution δ⁺-SPH |

**Researchers**  [Andreas Kolb](people.md#p-kolb-andreas) · [Afonso Paiva](people.md#p-paiva-afonso) · [Greg Turk](people.md#p-turk-greg) · [Xubo Yang](people.md#p-yang-xubo)

**See also**  [Kernel approximation and meshfree methods](models.md#kernel-approximation-and-meshfree-methods) · [Particle neighborhoods and parallelism](solvers.md#sparse-storage-and-assembly)

## Pressure and incompressibility

| Pressure formulation | Selected work | Equations and unknowns |
| --- | --- | --- |
| Free surfaces | Monaghan (1994) · [Simulating Free Surface Flows with SPH](https://doi.org/10.1006/jcph.1994.1034) | Weakly compressible liquids with free surfaces |
| Projection methods | Cummins, Rudman (1999) · [An SPH Projection Method](https://doi.org/10.1006/jcph.1999.6246) | Form a pressure Poisson equation from velocities predicted without pressure forces |
| Weakly compressible SPH (WCSPH) | Becker, Teschner (2007) · [Weakly Compressible SPH for Free Surface Flows](https://cg.informatik.uni-freiburg.de/publications/2007_SCA_SPH.pdf) | The Tait equation of state maps density deviations to pressure. The artificial speed of sound limits the explicit time step |
| Predictive–corrective SPH (PCISPH) | Solenthaler, Pajarola (2009) · [Predictive-corrective incompressible SPH](https://doi.org/10.1145/1531326.1531346) | Iteratively predict density and accumulate pressure corrections |
| Local Poisson solves | He et al. (2012) · [Local Poisson SPH For Viscous Incompressible Fluids](https://www.graphics.pku.edu.cn/docs/20180717165117640087.pdf) | Approximate pressure–viscosity coupling in local neighborhoods |
| Constrained dynamics | Bodin et al. (2012) · [Constraint Fluids](https://doi.org/10.1109/tvcg.2011.29) | Control density with constraint forces |
| Position-based fluids (PBF) | Macklin, Müller (2013) · [Position based fluids](https://blog.mmacklin.com/position-based-fluids/) | Iteratively displace particles to correct density errors |
| Implicit incompressible SPH (IISPH) | Ihmsen et al. (2014) · [Implicit Incompressible SPH](https://cg.informatik.uni-freiburg.de/publications/2013_TVCG_IISPH.pdf) | Linearize the dependence of predicted density on pressure |
| Divergence-free SPH (DFSPH) | Bender, Koschier (2015) · [Divergence-free smoothed particle hydrodynamics](https://animation.rwth-aachen.de/publication/054/) | Correct velocity divergence and predicted density errors in separate steps |
| Pressure right-hand side | Cornelis et al. (2019) · [An optimized source term formulation for incompressible SPH](https://doi.org/10.1007/s00371-018-1488-8) | Discretization of the source term in the pressure system |
| Pressure and viscosity | Liu et al. (2022) · [Adapted SIMPLE Algorithm for Incompressible SPH Fluids With a Broad Range Viscosity](https://doi.org/10.1109/tvcg.2021.3055789) | SIMPLE pressure correction and velocity iterations |
| Dual particles | Liu et al. (2024) · [A Dual-Particle Approach for Incompressible SPH Fluids](https://doi.org/10.1145/3649888) | Sample pressure and velocity at different locations |
| Semi-implicit pressure | He et al. (2025) · [A Semi‐Implicit SPH Method for Compressible and Incompressible Flows with Improved Convergence](https://doi.org/10.1111/cgf.70043) | Pressure updates for compressible and incompressible flows |
| Implicit velocity projection | Kee et al. (2026) · [Implicit Velocity Projection Method for Incompressible SPH Fluids](https://sa2026.conference-schedule.org/presentation/?id=papers_1432&sess=sess127) | Recast projected relaxed Jacobi as an implicit fixed-point update |

**See also**  [Constraint projection](integration.md#constraints-projection-and-optimization) · [Grid-based pressure projection](fluids.md#pressure-projection-and-boundaries)

**Researchers**  [Jan Bender](people.md#p-bender-jan) · [Markus Gross](people.md#p-gross-markus) · [Miles Macklin](people.md#p-macklin-miles) · [Matthias Müller-Fischer](people.md#p-muller-matthias) · [Barbara Solenthaler](people.md#p-solenthaler-barbara) · [Markus Ihmsen](people.md#p-ihmsen-markus)

## Viscosity, boundaries and coupling

### Viscosity and vorticity

| Problem | Selected work | Method |
| --- | --- | --- |
| Physical viscosity | Flebbe et al. (1994) · [Smoothed Particle Hydrodynamics: Physical viscosity and the simulation of accretion disks](https://doi.org/10.1086/174526) | Particle approximation of shear stress |
| Implicit viscosity | Takahashi et al. (2015) · [Implicit Formulation for SPH‐based Viscous Fluids](https://gamma.cs.unc.edu/ViscousSPH/ViscousSPH.pdf) | Discretize viscous forces implicitly and solve for velocity |
| Velocity gradients | Peer et al. (2015) · [An implicit viscosity formulation for SPH fluids](https://doi.org/10.1145/2766925) | Reconstruct velocities from target velocity gradients |
| Rotational component | Peer, Teschner (2017) · [Prescribed Velocity Gradients for Highly Viscous SPH Fluids with Vorticity Diffusion](https://doi.org/10.1109/tvcg.2016.2636144) | Prescribe velocity gradients and control vorticity |
| Incompressible viscous flows | Bender, Koschier (2017) · [Divergence-Free SPH for Incompressible and Viscous Fluids](https://doi.org/10.1109/tvcg.2016.2578335) | Viscosity updates subject to divergence and density constraints |
| Conservation and dissipation | Weiler et al. (2018) · [A Physically Consistent Implicit Viscosity Solver for SPH Fluids](https://doi.org/10.1111/cgf.13349) | Pairwise viscous forces, rigid rotation, and momentum conservation |
| Local vortices | Zhu et al. (2010) · [Creating and Preserving Vortical Details in SPH Fluid](https://www.cs.ubc.ca/~yefan/pg_sph.pdf) | Generate vorticity locally and transport it with particles |
| Micropolar fluids | Bender et al. (2017) · [A micropolar material model for turbulent SPH fluids](https://doi.org/10.1145/3099564.3099578) | Couple independent angular and linear velocity fields |
| Foam | Bender et al. (2019) · [Turbulent Micropolar SPH Fluids with Foam](https://doi.org/10.1109/tvcg.2018.2832080) | Microrotation and fine-scale foam features |
| Vorticity refinement | Liu et al. (2021) · [Turbulent Details Simulation for SPH Fluids via Vorticity Refinement](https://doi.org/10.1111/cgf.14095) | Recover fine vortical details from coarse-scale velocities |
| Random sampling | Ye et al. (2024) · [Monte Carlo Vortical Smoothed Particle Hydrodynamics for Simulating Turbulent Flows](https://doi.org/10.1111/cgf.15024) | Monte Carlo estimation and vorticity evolution |

### Walls and open boundaries

| Boundary representation | Selected work | Boundary quantities |
| --- | --- | --- |
| Ghost particles | Schechter, Bridson (2012) · [Ghost SPH for animating water](https://doi.org/10.1145/2185520.2185557) | Complete kernel support at free surfaces and solid walls |
| Pressure extrapolation | Adami et al. (2012) · [A generalized wall boundary condition for smoothed particle hydrodynamics](https://doi.org/10.1016/j.jcp.2012.05.005) | Extrapolate fluid pressure to solid walls |
| Semi-analytical integration | Ferrand et al. (2013) · [Unified semi‐analytical wall boundary conditions for inviscid, laminar or turbulent flows in the meshless SPH method](https://doi.org/10.1002/fld.3666) | Kernel integrals over truncated support and wall terms |
| Density maps | Koschier, Bender (2017) · [Density maps for improved SPH boundary handling](https://doi.org/10.1145/3099564.3099565) | Precompute the solid contribution to fluid density |
| Pressure boundaries | Band et al. (2018) · [Pressure Boundaries for Implicit Incompressible SPH](https://doi.org/10.1145/3180486) | Implicit pressure at solid walls |
| Moving least squares | Band et al. (2018) · [MLS pressure boundaries for divergence-free and viscous SPH fluids](https://doi.org/10.1016/j.cag.2018.08.001) | Reconstruct boundary pressure for divergence and viscosity calculations |
| Volume maps | Bender et al. (2019) · [Volume Maps: An Implicit Boundary Representation for SPH](https://doi.org/10.1145/3359566.3360077) | Local boundary volume from implicit geometry |
| Subparticle features | Winchenbach et al. (2020) · [Semi-analytic boundary handling below particle resolution for smoothed particle hydrodynamics](https://doi.org/10.1145/3414685.3417829) | Wall features smaller than the particle spacing |
| Tubular coordinates | Nogina, Sellán (2026) · [Tube Maps: Fast SPH Boundary Handling with Tubular Coordinates](https://gatc.cs.columbia.edu/projects/tubemaps.html) | Estimate boundary density near the closest surface point |
| Friction | Bender et al. (2020) · [Implicit Frictional Boundary Handling for SPH](https://doi.org/10.1109/tvcg.2020.3004245) | Treat relative tangential motion implicitly |
| Inlets and outlets | Tafuni et al. (2018) · [A versatile algorithm for the treatment of open boundary conditions in Smoothed particle hydrodynamics GPU models](https://doi.org/10.1016/j.cma.2018.08.004) | Create and remove particles and prescribe their states in buffer zones |
| Absorbing boundaries | Ni et al. (2018) · [A SPH numerical wave flume with non-reflective open boundary conditions](https://doi.org/10.1016/j.oceaneng.2018.06.034) | Limit reflections at the outlet of a numerical wave tank |

### Two-way momentum exchange

| Interaction | Selected work | Exchange mechanism |
| --- | --- | --- |
| Thin shells | Lenaerts, Dutré (2008) · [Unified SPH Model for Fluid-Shell Simulations](https://graphics.cs.kuleuven.be/publications/USPHMFFSS/index.html) | Represent fluids and shells with a common particle model |
| Rigid bodies | Akinci et al. (2012) · [Versatile rigid-fluid coupling for incompressible SPH](https://doi.org/10.1145/2185520.2185558) | Boundary particle volume weights and reaction forces |
| Elastic solids | Akinci et al. (2013) · [Coupling elastic solids with smoothed particle hydrodynamics fluids](https://doi.org/10.1002/cav.1499) | Couple solid deformation to fluid pressure |
| Cloth | Huber et al. (2015) · [Boundary Handling at Cloth–Fluid Contact](https://doi.org/10.1111/cgf.12455) | Contact with thin boundaries and leakage prevention |
| Strong coupling | Gissler et al. (2019) · [Interlinked SPH Pressure Solvers for Strong Fluid-Rigid Coupling](https://doi.org/10.1145/3284980) | Interlink the fluid and rigid-body pressure solves |
| Contact friction | Probst, Teschner (2023) · [Monolithic Friction and Contact Handling for Rigid Bodies and Fluids Using SPH](https://doi.org/10.1111/cgf.14727) | Solve rigid-body contact and fluid constraints together |
| Moving boundaries | Liu et al. (2026) · [A Semi‐Analytical Energy Model for Particle‐Based Fluid Simulation Involving Complex Moving Boundaries](https://doi.org/10.1111/cgf.70333) | Model complex moving boundaries with a semi-analytical energy formulation |
| Free-surface contact | Probst, Teschner (2024) · [Unified Pressure, Surface Tension and Friction for SPH Fluids](https://doi.org/10.1145/3708034) | Solve for pressure, surface tension, and friction together |

**Researchers**  [Fabian Löschner](people.md#p-loeschner-fabian)

**See also**  [Rigid bodies and fluids](rigid.md#fluids-fields-and-fracture) · [Fluids and heterogeneous discretizations](coupling.md#particles-and-mixed-discretizations) · [Frictional contact](contact.md#contact-across-media)

### Surface tension and wetting

| Representation | Selected work | Forces and parameters |
| --- | --- | --- |
| Interparticle forces | Tartakovsky, Meakin (2005) · [Modeling of surface tension and contact angles with smoothed particle hydrodynamics](https://doi.org/10.1103/physreve.72.026301) | Material-pair interaction parameters, interfacial tension, and contact angle |
| Cohesion and adhesion | Akinci et al. (2013) · [Versatile surface tension and adhesion for SPH fluids](https://doi.org/10.1145/2508363.2508395) | Liquid cohesion, surface curvature, and adhesion to solid walls |
| Particle classification | Zorilla et al. (2020) · [Accelerating Surface Tension Calculation in SPH via Particle Classification and Monte Carlo Integration](https://doi.org/10.3390/computers9020023) | Restrict surface-force evaluation to a subset of particles |
| Implicit surface forces | Jeske et al. (2024) · [Implicit Surface Tension for SPH Fluid Simulation](https://doi.org/10.1145/3631936) | Account for capillary stiffness in the velocity update |
| Interface classification | Tang et al. (2026) · [Implicit Surface Tension for Incompressible SPH Fluids with Interface Classification](https://doi.org/10.1111/cgf.70658) | Formulate implicit surface tension by interface type |

### Multiphase and non-Newtonian fluids

| Material | Selected work | Discretization and constitutive model |
| --- | --- | --- |
| Density jumps | Hu, Adams (2006) · [A multi-phase SPH method for macroscopic and mesoscopic flows](https://doi.org/10.1016/j.jcp.2005.09.001) | Volume weights and pressure forces at interfaces between phases |
| Incompressible multiphase flow | Hu, Adams (2007) · [An incompressible multi-phase SPH method](https://doi.org/10.1016/j.jcp.2007.07.013) | Pressure projection for particles of different densities |
| Mixtures | Ren et al. (2014) · [Multiple-Fluid SPH Simulation Using a Mixture Model](https://doi.org/10.1145/2645703) | Component volume fractions and relative drift velocities |
| Multiphase solids and liquids | Yan et al. (2016) · [Multiphase SPH simulation for interactive fluids and solids](https://doi.org/10.1145/2897824.2925897) | Phase transport and solid–liquid interactions |
| Deformation and volume | Ren et al. (2022) · [Incompressibility Enforcement for Multiple-Fluid SPH Using Deformation Gradient](https://doi.org/10.1109/tvcg.2021.3062643) | Enforce incompressibility in multiple fluids using the deformation gradient |
| High density ratios | Bender et al. (2026) · [Primal SPH Solver for Strongly Coupled Multiphase Simulations with High Density Ratios](https://diglib.eg.org/items/48169c40-2d31-4fdb-95a0-613a825148f4) | Solve for the motion of all phases together in primal variables |
| Double-density relaxation | Clavet et al. (2005) · [Particle-Based Viscoelastic Fluid Simulation](https://diglib.eg.org/items/7cad7994-b781-40ce-ad04-0bf61dc94279) | Relax density and near-density and model viscoelasticity with interparticle springs |
| Viscoelasticity | Takahashi et al. (2016) · [Volume preserving viscoelastic fluids with large deformations using position-based velocity corrections](https://doi.org/10.1007/s00371-014-1055-x) | Volume preservation under large deformations |
| Conformation tensor | Barreiro et al. (2017) · [Conformation constraints for efficient viscoelastic fluid simulation](https://doi.org/10.1145/3130800.3130854) | Update the viscoelastic state using constraints |
| Multiphase rheology | Zhang et al. (2024) · [Multiphase Viscoelastic Non‐Newtonian Fluid Simulation](https://doi.org/10.1111/cgf.15180) | Couple phase composition to non-Newtonian viscoelasticity |

**See also**  [Non-Newtonian particle models and melting](https://sites.google.com/icmc.usp.br/apneto/publications) · [Ferrofluids](fluids.md#ferrofluids) · [Multiphase flow and miscibility](fluids.md#multiphase-flow-and-miscibility)

### Heat transport and porous media

| Process | Selected work | State variables |
| --- | --- | --- |
| Heat conduction | Cleary, Monaghan (1999) · [Conduction Modelling Using Smoothed Particle Hydrodynamics](https://doi.org/10.1006/jcph.1998.6118) | Heat flux with spatially varying thermal conductivity |
| Evaporation and condensation | Hochstetter, Kolb (2017) · [Evaporation and condensation of SPH-based fluids](https://doi.org/10.1145/3099564.3099580) | Liquid–vapor transitions and particle mass |
| Welding | Jeske et al. (2023) · [Quantitative evaluation of SPH in TIG spot welding](https://doi.org/10.1007/s40571-022-00465-x) | Heat transfer, melt pool dynamics, and experimental measurements |
| Absorption | Lenaerts et al. (2008) · [Porous flow in particle-based fluid simulations](https://doi.org/10.1145/1360612.1360648) | Liquid transport between free fluid and porous media |
| Incompressible seepage | Böttcher et al. (2025) · [Implicit Incompressible Porous Flow using SPH](https://doi.org/10.1145/3763325) | Pore flow and implicit pressure constraints |

**Researchers**  [Stefan Rhys Jeske](people.md#p-jeske-stefan)

### Elastic solids and grains

| Model | Selected work | Discretization and material response |
| --- | --- | --- |
| Granular materials | Alduán, Otaduy (2011) · [SPH granular flow with friction and cohesion](https://doi.org/10.1145/2019406.2019410) | Friction and cohesion |
| Zero-energy modes | Ganzenmüller (2015) · [An hourglass control algorithm for Lagrangian Smooth Particle Hydrodynamics](https://doi.org/10.1016/j.cma.2014.12.005) | Hourglass control in a total Lagrangian formulation |
| Linear elasticity | Peer et al. (2018) · [An Implicit SPH Formulation for Incompressible Linearly Elastic Solids](https://doi.org/10.1111/cgf.13317) | Implicit solution for incompressible solids |
| Snow | Gissler et al. (2020) · [An implicit compressible SPH solver for snow simulation](https://doi.org/10.1145/3386569.3392431) | Pressure and compaction in compressible snow |
| Corotated elasticity | Kugelstadt et al. (2021) · [Fast Corotated Elastic SPH Solids with Implicit Zero-Energy Mode Control](https://doi.org/10.1145/3480142) | Rotation extraction and implicit control of zero-energy modes |
| Hyperelasticity | Kee et al. (2023) · [An Optimization‐based SPH Solver for Simulation of Hyperelastic Solids](https://doi.org/10.1111/cgf.14756) | Optimization of deformation energy |
| Elastoplastic fracture | Probst, Teschner (2026) · [An SPH Method for Elastoplastic Fracture with St. Venant-Kirchhoff Elasticity](https://doi.org/10.1145/3872758) | St. Venant–Kirchhoff elasticity and irreversible fracture |

**See also**  [Meshfree solids](solids.md#meshfree-eulerian-and-boundary-methods) · [Discrete grains](mpm.md#discrete-elements-and-grain-contacts)

### Thin layers and surface reconstruction

| Scale | Selected work | Representation |
| --- | --- | --- |
| Bubbles and spray | Ihmsen et al. (2012) · [Unified spray, foam and air bubbles for particle-based fluids](https://doi.org/10.1007/s00371-012-0697-9) | Generate secondary particles from the primary flow and advect them |
| Anisotropic kernels | Yu, Turk (2013) · [Reconstructing surfaces of particle-based fluids using anisotropic kernels](https://faculty.cc.gatech.edu/~turk/my_papers/sph_surfaces.pdf) | Use neighborhood covariance to determine kernel shape for isosurface reconstruction |
| Explicit surfaces | Yu et al. (2012) · [Explicit Mesh Surfaces for Particle Based Fluids](https://doi.org/10.1111/j.1467-8659.2012.03062.x) | Preserve surface features with a moving triangle mesh |
| Sparsely sampled filaments | He et al. (2014) · [Robust Simulation of Sparsely Sampled Thin Features in SPH-Based Free Surface Flows](https://doi.org/10.1145/2682630) | Preserve undersampled liquid sheets and filaments |
| Surface detection | Sandim et al. (2016) · [Boundary Detection in Particle‐based Fluids](https://doi.org/10.1111/cgf.12824) | Identify boundary samples from the particle distribution |
| Thin films | Wang et al. (2021) · [Thin-film smoothed particle hydrodynamics fluid](https://doi.org/10.1145/3450626.3459864) | Discretize particle motion and film thickness along a thin layer |

## Neighborhood search and adaptivity

| Task | Selected work | Technique |
| --- | --- | --- |
| GPU particle simulation | Kolb, Cuntz (2005) · [Dynamic Particle Coupling for GPU-Based Fluid Simulation](https://www.cg.informatik.uni-siegen.de/de/node/112) | Evaluate neighborhood interactions on graphics hardware |
| Parallel queries | Ihmsen et al. (2011) · [A Parallel SPH Implementation on Multi-Core CPUs](https://doi.org/10.1111/j.1467-8659.2010.01832.x) | Spatial sorting, neighbor indexing, and parallel traversal |
| Multilevel storage | Winchenbach, Kolb (2020) · [Multi‐Level Memory Structures for Simulating and Rendering Smoothed Particle Hydrodynamics](https://doi.org/10.1111/cgf.14090) | Store particles and neighborhoods for multiple support radii |
| Octrees | Fernández-Fernández et al. (2022) · [Fast Octree Neighborhood Search for SPH Simulations](https://doi.org/10.1145/3550454.3555523) | Adaptive spatial partitioning and batched neighborhood queries |
| Splitting and merging | Adams et al. (2007) · [Adaptively sampled particle fluids](https://doi.org/10.1145/1276377.1276437) | Adapt sampling to local geometry and flow |
| Two-scale simulation | Solenthaler, Gross (2011) · [Two-scale particle simulation](https://doi.org/10.1145/2010324.1964976) | Exchange information between detailed regions and the coarse simulation |
| Continuous adaptivity | Winchenbach et al. (2017) · [Infinite continuous adaptivity for incompressible SPH](https://doi.org/10.1145/3072959.3073713) | Vary particle size and local resolution continuously |
| Sampling optimization | Winchenbach, Kolb (2021) · [Optimized Refinement for Spatially Adaptive SPH](https://doi.org/10.1145/3363555) | Optimize particle positions and distribution after refinement |
| Time step | Violeau, Leroy (2015) · [Optimal time step for incompressible SPH](https://doi.org/10.1016/j.jcp.2015.02.015) | Stability conditions and the cost of incompressibility iterations |
| Asynchronous stepping | Reinhardt et al. (2017) · [Fully asynchronous SPH simulation](https://doi.org/10.1145/3099564.3099571) | Local update times for individual particles |
| Particles and level sets | Losasso et al. (2008) · [Two-Way Coupled SPH and Particle Level Set Fluid Simulation](https://doi.org/10.1109/tvcg.2008.37) | Transfer information in both directions between the two representations |
| Grid acceleration | Cornelis et al. (2014) · [IISPH‐FLIP for incompressible fluids](https://doi.org/10.1111/cgf.12324) | Apply implicit pressure to a hybrid particle–grid discretization |

## Control and differentiable simulation

| Task | Selected work | Inputs and outputs |
| --- | --- | --- |
| Regression | Ladický et al. (2015) · [Data-driven fluid simulations using regression forests](https://doi.org/10.1145/2816795.2818129) | Predict particle motion updates from local neighborhood features |
| Rigging | Lu et al. (2019) · [A Rigging‐Skinning Scheme to Control Fluid Simulation](https://doi.org/10.1111/cgf.13856) | Control fluid motion with a skeleton and skinning weights |
| Animation guidance | Schoentgen et al. (2020) · [Particle‐based Liquid Control using Animation Templates](https://doi.org/10.1111/cgf.14103) | Target templates and fluid particle motion |
| Reconstruction from observations | Nie et al. (2021) · [Fluid Reconstruction and Editing from a Monocular Video based on the SPH Model with External Force Guidance](https://doi.org/10.1111/cgf.14203) | Recover editable particle flows from monocular video |
| Differentiable operators | Toshev et al. (2024) · [JAX-SPH: A Differentiable Smoothed Particle Hydrodynamics Framework](https://arxiv.org/abs/2403.04750) | Implement particle discretization and time stepping in an automatic differentiation framework |
| Rigid-body control | Li et al. (2023) · [DiffFR: Differentiable SPH-Based Fluid-Rigid Coupling for Rigid Body Control](https://doi.org/10.1145/3618318) | Backpropagate from target rigid-body motion through fluid forces |
| Hybrid learning | Winchenbach, Thuerey (2026) · [diffSPH: Differentiable Smoothed Particle Hydrodynamics for Hybrid Machine Learning Solutions in Fluid Mechanics](https://www.sciencedirect.com/science/article/abs/pii/S0021999126001191) | Differentiable particle operators and learned terms |
| Gradient stability | Cao et al. (2026) · [End-to-End Differentiable Smoothed Particle Hydrodynamics for Fluid–Rigid Optimization with Gradient Stabilization](https://doi.org/10.1145/3860999) | End-to-end optimization of coupled fluids and rigid bodies |

**See also**  [Particle graph networks](learning.md#particles-and-graph-networks) · [Differentiating particle simulations](inverse.md#differentiating-fluids-and-particles) · [Inverse problems and gradients](fluids.md#differentiable-fluids-and-optimization)

<a name="boundary-tests"></a>

## Data and benchmarks

| Test case | Controlled conditions | Observables |
| --- | --- | --- |
| Constant and linear fields | Sample the interior, near-wall regions, and free surfaces separately. Vary the support radius relative to particle spacing | Sum of kernel weights, first moments, and gradient reproduction error |
| Refinement sequences | Let Δx be the particle spacing, h the smoothing length, and κh the support radius. Compare fixed h/Δx with simultaneous refinement as h → 0 and Δx/h → 0 | Kernel approximation error, particle quadrature error, neighbor count, and order of convergence |
| Weak compressibility and projection | At fixed resolution, vary the artificial sound speed, time step, and projection residual tolerance independently | Maximum Mach number, relative density error, pressure noise, and wall time per unit of simulated time |
| Hydrostatic column and moving wall | Water depth, gravity, number of boundary particle layers or volume map resolution | Hydrostatic pressure profile, residual velocity, and penetration depth |
| [SPHERIC Test 02](https://www.spheric-sph.org/tests/test-02) · [PySPH dam-break script](https://github.com/pypr/pysph/blob/main/pysph/examples/dam_break_3d.py) | Match the water column, obstacle, and probe geometry to the experiment. Report the initial conditions in the script separately | Water level, front position, pressure histories at the probes, and impulse |
| Periodic Taylor–Green vortex | Viscosity, resolution, time step, and pressure tolerance | Kinetic energy decay, divergence, and interior density error |
| Stationary spherical and sessile drops | Radius, interfacial tension, and contact angle | Three-dimensional Laplace pressure jump 2σ/R, spurious currents, and contact line |
| Floating body and elastic beam | Solid-to-liquid density ratio, time step, and interface iteration count | Buoyancy, beam tip displacement, and total linear and angular momentum |
| Adaptivity and parallelism | Match the simulated duration, error tolerances, and initial conditions | Neighbor-count distribution, rebuild time, iteration count, and peak memory |
| Differentiable time stepping | Test perturbations with fixed neighborhoods separately from those that cross the kernel support boundary | Directional derivatives, centered finite differences, and gradient norms over long horizons |

<a name="surveys-and-code"></a>

## Books and surveys

| Category | Reference |
| --- | --- |
| Foundations | Monaghan (1992) · [Smoothed Particle Hydrodynamics](https://doi.org/10.1146/annurev.aa.30.090192.002551) |
| Foundations | Monaghan (2005) · [Smoothed particle hydrodynamics](https://doi.org/10.1088/0034-4885/68/8/r01) |
| Method | Liu, Liu (2010) · [Smoothed Particle Hydrodynamics (SPH): an Overview and Recent Developments](https://doi.org/10.1007/s11831-010-9040-7) |
| Free surfaces | Violeau, Rogers (2016) · [Smoothed particle hydrodynamics (SPH) for free-surface flows: past, present and future](https://doi.org/10.1080/00221686.2015.1119209) |
| Multiphase flow | Wang et al. (2016) · [An overview of smoothed particle hydrodynamics for simulating multiphase flow](https://doi.org/10.1016/j.apm.2016.06.030) |
| Numerical analysis | Vacondio et al. (2021) · [Grand challenges for Smoothed Particle Hydrodynamics numerical schemes](https://doi.org/10.1007/s40571-020-00354-1) |
| Computer graphics | Ihmsen et al. (2014) · [SPH Fluids in Computer Graphics](https://cg.informatik.uni-freiburg.de/publications/2014_EG_SPH_STAR.pdf) |
| Computer graphics | Koschier et al. (2022) · [A Survey on SPH Methods in Computer Graphics](https://animation.rwth-aachen.de/publication/0577/) |

## Courses and notes

- Koschier, Bender, Solenthaler, Teschner · [Eurographics SPH tutorial](https://sph-tutorial.physics-simulation.org/) · [Course examples](https://interactivecomputergraphics.github.io/SPH-Tutorial/)
- Interactive Computer Graphics · [Interactive physics simulation notes](https://interactivecomputergraphics.github.io/physics-simulation/)
- SPHERIC · [Grand Challenges](https://www.spheric-sph.org/grand-challenges)

## Open-source implementations

| Tool | Modules |
| --- | --- |
| [SPlisHSPlasH](https://github.com/InteractiveComputerGraphics/SPlisHSPlasH) · [CompactNSearch](https://github.com/InteractiveComputerGraphics/CompactNSearch) | Pressure, viscosity, and boundary schemes, plus neighborhood search |
| [PySPH](https://github.com/pypr/pysph) · [DualSPHysics](https://github.com/DualSPHysics/DualSPHysics) | Governing equations and examples, CPU and GPU free-surface simulation |
| [SPHinXsys](https://github.com/Xiangyu-Hu/SPHinXsys) | Fluids, solids, and multiphysics |
| [diffSPH](https://github.com/tum-pbs/diffSPH) · [JAX-SPH](https://github.com/tumaer/jax-sph) | Differentiable flow and hybrid learning |

[Topic index](#topic-index) · [Courses and lectures](courses.md#courses-by-topic) · [Paper search](literature.md#conferences-journals-and-search) · [Software and tools](software.md) · [Researchers and groups](people.md) · [Home](../../README_EN.md)
