# Fluid simulation and animation

<a name="fluid-animation-and-transport"></a>

[中文](../fluids.md) · [Home](../../README_EN.md) · [Research map](../../README_EN.md#research-map) · [Phenomena index](#phenomena-index) · [Method index](#method-index) · [Books and surveys](#books-and-surveys) · [Courses and notes](#courses-and-notes) · [Open-source implementations](#open-source-implementations) · [Data and benchmarks](#data-and-benchmarks) · [Researchers and groups](people.md)

<a name="liquids-smoke-and-flames"></a>

## Phenomena index

| Fluid or scene | Research problems | Related methods |
| --- | --- | --- |
| Water, drops and splashes | [Free surfaces and multiple scales](#free-surfaces-and-multiple-scales) · [Surface tension and wetting](#surface-tension-and-wetting) · [Bubbles, foam and whitewater](#bubbles-foam-and-whitewater) | [Pressure projection and boundaries](#pressure-projection-and-boundaries) · [Particle–grid transfers](#particlegrid-transfers) · [Particle fluids and incompressibility](#particle-fluids-and-incompressibility) |
| Oceans, coastlines and wakes | [Ocean waves and shallow water](#ocean-waves-and-shallow-water) · [Breaking waves and multiscale water](#breaking-waves-and-multiscale-water) | Wave spectra and dispersion · Height fields · Local 3D solves |
| Smoke, fire, explosions and clouds | [Smoke and combustion](#smoke-and-combustion) · [Clouds and the atmosphere](#clouds-and-the-atmosphere) · [Volume data and images](#volume-data-and-images) | [Advection and numerical dissipation](#advection-and-numerical-dissipation) · [Flow maps](#flow-maps) · [Vortices and turbulence](#vortices-and-turbulence) |
| Oil and water, mixtures and vapor | [Multiphase flow and miscibility](#multiphase-flow-and-miscibility) · [Phase change and heat transport](#phase-change-and-heat-transport) | [Lattice Boltzmann methods](#lattice-boltzmann-methods) · Interface jump conditions · Mixture models |
| Honey, foams and ferrofluids | [Viscosity and non-Newtonian fluids](#viscosity-and-non-newtonian-fluids) · [Ferrofluids](#ferrofluids) | Viscous stress · Viscoelastic laws · [Material points for fluids](#material-points-for-fluids) |
| Films, threads and surface flows | [Filaments, sheets and liquid films](#filaments-sheets-and-liquid-films) · [Surface flows](#surface-flows) | Lower-dimensional models · Surface differential operators · Mesh topology updates |
| Obstacles, wet fabric and sediment | [Fluid–structure interaction](#fluidstructure-interaction) · [Hair, fabric and porous media](#hair-fabric-and-porous-media) | Two-way momentum exchange · Capillary transport · Coupled media |

## Method index

| Computational task | Topics |
| --- | --- |
| Modeling and discretization | [Equations and representations](#equations-and-representations) · [Grids and geometric discretization](#grids-and-geometric-discretization) · [Particle fluids and incompressibility](#particle-fluids-and-incompressibility) · [Particle–grid transfers](#particlegrid-transfers) · [Material points for fluids](#material-points-for-fluids) · [Lattice Boltzmann methods](#lattice-boltzmann-methods) |
| Time stepping | [Advection and numerical dissipation](#advection-and-numerical-dissipation) · [Pressure projection and boundaries](#pressure-projection-and-boundaries) · [Flow maps](#flow-maps) · [Vortices and turbulence](#vortices-and-turbulence) |
| Interfaces and detail | [Free surfaces and multiple scales](#free-surfaces-and-multiple-scales) · [Surface reconstruction](#surface-reconstruction) · [Surface tension and wetting](#surface-tension-and-wetting) · [Volume data and images](#volume-data-and-images) |
| Production and inverse problems | [Motion control and editing](#motion-control-and-editing) · [Differentiable fluids and optimization](#differentiable-fluids-and-optimization) · [Reconstruction and parameter identification](#reconstruction-and-parameter-identification) · [Learned solvers and detail synthesis](#learned-solvers-and-detail-synthesis) |
| Scale and accuracy | [Adaptive and parallel computation](#adaptive-and-parallel-computation) · [Reduced and spectral models](#reduced-and-spectral-models) · [Data and benchmarks](#data-and-benchmarks) · [Numerical checks](#numerical-checks) |

## Physical models and spatial discretization

<a name="core-papers"></a>

### Equations and representations

| Model | State and equations | Applications |
| --- | --- | --- |
| Incompressible Euler | Velocity and pressure, zero velocity divergence and no viscous stress | Large-scale water flow and vortices |
| Incompressible Navier–Stokes | Viscous stresses enter the momentum equation. Pressure enforces incompressibility. | Free surfaces, viscous flows and flow past obstacles |
| Stokes flow | Pressure, viscosity and external forces balance with negligible inertia | Low Reynolds numbers and slow deformation |
| Low-Mach gases | Density, temperature and species. Thermal expansion can produce nonzero divergence. | Smoke columns, flames and thermal plumes |
| Compressible flow | Conservation of mass, momentum and total energy with an equation of state | Pressure waves, shocks and explosions |
| Shallow water | Water depth, depth-integrated momentum and hydrostatic pressure | Floods, shores and channels |
| Potential flow and surface waves | Velocity potential in irrotational regions, surface elevation or boundary unknowns | Dispersive waves, ocean swells and boundary integrals |

| Description | Motion and sampling | Examples |
| --- | --- | --- |
| Eulerian | Update fields at spatial locations and account explicitly for advection | MAC grids, finite volumes and LBM |
| Lagrangian | Samples move with the flow. Update states on particles, curves or meshes. | SPH, vortex filaments and moving meshes |
| Hybrid | Moving samples carry state. An auxiliary grid handles forces or projection. | PIC, FLIP, APIC, MPM |
| Interface or lower-dimensional | Discretize boundaries, free surfaces, manifolds or centerlines | Boundary integrals, films and viscous threads |

**Foundations**  [Fluid equations and discretization](https://www.cs.ubc.ca/~rbridson/fluidsimulation/fluids_notes.pdf) · [Continuum mechanics](models.md#motion-and-materials) · [Time integration](integration.md#time-integration-and-stability) · [Geometry and state representations](models.md#geometry-and-state-representations)

**Researchers**  [Rook Bridson](people.md#p-bridson-rook) · [Jos Stam](people.md#p-stam-jos) · [Ron Fedkiw](people.md#p-fedkiw-ron) · [Bo Ren](people.md#p-ren-bo) · [Xiaokun Wang](people.md#p-wang-xiaokun) · [Doyub Kim](people.md#p-kim-doyub) · [Sunil Hadap](people.md#p-hadap-sunil) · [Shi-Min Hu](people.md#p-hu-shi-min) · [Insung Ihm](people.md#p-ihm-insung) · [Byungmoon Kim](people.md#p-kim-byungmoon) · [Chang-Hun Kim](people.md#p-kim-chang-hun) · [Yiying Tong](people.md#p-tong-yiying)

**Groups**  [Stanford Computer Graphics Laboratory](people.md#g-stanford) · [ISTA · Computer Graphics and Physics Simulation](people.md#g-ista-wojtan) · [TUM Physics-Based Simulation](people.md#g-tum) · [Computational Sciences Group · KAUST](people.md#g-csg)

### Grids and geometric discretization

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Staggered grid | Harlow, Welch (1965) · [Marker-and-Cell (MAC)](https://doi.org/10.1063/1.1761178 "Numerical Calculation of Time-Dependent Viscous Incompressible Flow of Fluid with Free Surface") | Store pressure at cell centers and normal velocity on faces. Markers define the liquid domain. |
| 3D liquids | Foster, Metaxas (1996) · [Realistic Animation of Liquids](https://doi.org/10.1006/gmip.1996.0039) | Solve for velocity and pressure on a 3D grid and track liquid and obstacles |
| Tetrahedral grids | Ando et al. (2013) · [Highly Adaptive Liquid Simulations on Tetrahedral Meshes](https://doi.org/10.1145/2461912.2461982) | Discretize pressure on adaptive tetrahedra and carry liquid motion on particles |
| Overlapping grids | English et al. (2013) · [Chimera Grids for Water Simulation](https://doi.org/10.1145/2485895.2485897) | Move local grids with objects and exchange fields between grids |
| Discontinuous Galerkin | Edwards, Bridson (2014) · [Detailed Water with Coarse Grids](https://doi.org/10.1145/2601097.2601167 "Detailed water with coarse grids: combining surface meshes and adaptive discontinuous Galerkin") | Adaptive high-order discretization and explicit surface meshes |
| Moving polyhedra | de Goes et al. (2015) · [Power Particles](https://www.geometry.caltech.edu/pubs/dGWH%2B15.pdf) | Constrain particle motion through weighted Voronoi cell volumes |
| Optimal transport | Lévy (2022) · [Partial Optimal Transport](https://doi.org/10.1016/j.jcp.2021.110838 "Partial optimal transport for a constant-volume Lagrangian mesh with free boundaries") | Construct a fixed-volume Lagrangian mesh with a free boundary via partial optimal transport |
| Polyhedral PIC | Tao et al. (2022) · [VEMPIC](https://doi.org/10.1145/3528223.3530138 "VEMPIC: particle-in-polyhedron fluid simulation for intricate solid boundaries") | Virtual element projection and particle transfers on polyhedral meshes |
| Monte Carlo | Rioux-Lavoie et al. (2022) · [A Monte Carlo Method for Fluid Simulation](https://cs.uwaterloo.ca/~thachisu/mcfluid.pdf) | Estimate projection and diffusion for incompressible flow by random sampling |
| Continuous basis functions | Xing et al. (2025) · [Gaussian Fluids](https://xjr01.github.io/GaussianFluids/) | Represent velocity with Gaussian bases and optimize their parameters |
| Body-fitted discretization | Zhang, Ren (2026) · [Fast VEM Fluid Simulation](https://arxiv.org/abs/2607.17725) | Fitted polygonal or polyhedral grids, virtual elements and geometric multigrid |
| Kinetic flux reconstruction | Xu, Zhang, Liu (2026) · [Kinetic Predicted-Moment Flux Reconstruction for High-Order High-Performance Fluid Simulation](https://kpm-fr.zike.graphics/) | Build high-order fluxes from predicted moments to reduce storage for kinetic simulation |

**Researchers**  [Fernando de Goes](people.md#p-de-goes-fernando) · [Toshiya Hachisuka](people.md#p-hachisuka-toshiya) · [Christopher Batty](people.md#p-batty-christopher) · [Mengyu Chu](people.md#p-chu-mengyu)

### Particle fluids and incompressibility

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Smoothed particle hydrodynamics (SPH) | Lucy (1977) · [A Numerical Approach to the Testing of the Fission Hypothesis](https://doi.org/10.1086/112164), Gingold, Monaghan (1977) · [Smoothed Particle Hydrodynamics](https://doi.org/10.1093/mnras/181.3.375 "Smoothed particle hydrodynamics: theory and application to non-spherical stars") | Approximate continuous fields with mass-carrying particles and smoothing kernels |
| Moving particle semi-implicit method | Koshizuka, Oka (1996) · [Moving-Particle Semi-Implicit Method (MPS)](https://doi.org/10.13182/nse96-a24205 "Moving-Particle Semi-Implicit Method for Fragmentation of Incompressible Fluid") | Construct operators from neighbor weights and solve for incompressibility pressure |
| SPH in graphics | Müller et al. (2003) · [Particle-Based Fluid Simulation for Interactive Applications](https://matthias-research.github.io/pages/publications/sca03.pdf) | Evaluate density, pressure, viscosity and surface forces by kernel interpolation |
| Weakly compressible SPH | Becker, Teschner (2007) · [WCSPH](https://cg.informatik.uni-freiburg.de/publications/2007_SCA_SPH.pdf) | Convert density deviations to pressure through an equation of state |
| Predictor–corrector | Solenthaler, Pajarola (2009) · [Predictive-Corrective Incompressible SPH (PCISPH)](https://doi.org/10.1145/1531326.1531346 "Predictive-corrective incompressible SPH") | Iteratively predict particle positions and densities and accumulate pressure corrections |
| Position constraints | Macklin, Müller (2013) · [Position Based Fluids (PBF)](https://blog.mmacklin.com/position-based-fluids/ "Position based fluids") | Project particle positions iteratively to satisfy density constraints |
| Implicit pressure | Ihmsen et al. (2014) · [Implicit Incompressible SPH (IISPH)](https://cg.informatik.uni-freiburg.de/publications/2013_TVCG_IISPH.pdf "Implicit Incompressible SPH") | Linearize predicted density with respect to pressure and solve the system iteratively |
| Density and divergence | Bender, Koschier (2015) · [Divergence-Free SPH (DFSPH)](https://animation.rwth-aachen.de/publication/054/) | Constrain predicted density and velocity divergence separately |
| Free surfaces and walls | Schechter, Bridson (2012) · [Ghost SPH for Animating Water](https://doi.org/10.1145/2185520.2185557) | Restore kernel support near free surfaces and solids using ghost particles |
| Implicit walls | Koschier, Bender (2017) · [Density Maps](https://doi.org/10.1145/3099564.3099565 "Density maps for improved SPH boundary handling") | Precompute the solid contribution to neighborhood density |
| Wall volume | Bender et al. (2019) · [Volume Maps](https://animation.rwth-aachen.de/media/papers/65/2019-MIG-VolumeMaps.pdf) | Approximate solid volume within kernel support using implicit volume maps |
| Boundary density | Nogina, Sellán (2026) · [Tube Maps](https://gatc.cs.columbia.edu/projects/tubemaps.html "Tube Maps: Fast SPH Boundary Handling with Tubular Coordinates") | Estimate boundary density from local geometry near the closest surface point and tubular coordinates |
| Multiphase pressure | Bender et al. (2026) · [Primal SPH Solver](https://diglib.eg.org/items/48169c40-2d31-4fdb-95a0-613a825148f4 "Primal SPH Solver for Strongly Coupled Multiphase Simulations with High Density Ratios") | Strongly coupled pressure solve for multiphase particles at high density ratios |
| Velocity projection | Kee et al. (2026) · [Implicit Velocity Projection Method for Incompressible SPH Fluids](https://sa2026.conference-schedule.org/presentation/?id=papers_1432&sess=sess127) | Enforce incompressibility with an implicit velocity projection |

**Topics**  [Kernel discretization](sph.md#scope-of-particle-discretization) · [Pressure solvers](sph.md#pressure-and-incompressibility) · [Walls and benchmarks](sph.md#boundary-tests) · [PBD and XPBD](integration.md#pbd-and-xpbd)

**Researchers**  [Matthias Müller-Fischer](people.md#p-muller-matthias) · [Matthias Teschner](people.md#p-teschner-matthias) · [Barbara Solenthaler](people.md#p-solenthaler-barbara) · [Jan Bender](people.md#p-bender-jan) · [Dan Koschier](people.md#p-koschier-dan) · [Miles Macklin](people.md#p-macklin-miles) · [Rene Winchenbach](people.md#p-winchenbach-rene) · [Markus Ihmsen](people.md#p-ihmsen-markus)

### Particle–grid transfers

<a name="velocity-transfer-rules"></a>

| Transfer | Velocity data on particles | Grid to particle (G2P) |
| --- | --- | --- |
| PIC | Velocity | Interpolate updated grid velocities |
| FLIP | Previous velocity | Add interpolated grid velocity increments |
| APIC | Velocity and a local affine field | Reconstruct translation and first-order velocity variation |
| PolyPIC | Local polynomial coefficients | Project onto a chosen polynomial basis |

<a name="research-history"></a>

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Particle in cell | Harlow (1962) · [Particle-in-Cell (PIC)](https://doi.org/10.2172/4769185 "The particle-in-cell method for numerical solution of problems in fluid dynamics") | Advect material on moving particles and discretize fluid equations on a grid |
| Velocity increments | Brackbill, Ruppel (1986) · [FLIP](https://doi.org/10.1016/0021-9991%2886%2990211-1 "FLIP: A method for adaptively zoned, particle-in-cell calculations of fluid flows in two dimensions") | Retain particle velocities and transfer grid increments back |
| Graphics applications | Zhu, Bridson (2005) · [Animating Sand as a Fluid](https://www.cs.ubc.ca/~rbridson/docs/zhu-siggraph05-sandfluid.pdf) | Particle transport, grid projection, friction and granular surface reconstruction |
| Affine transfer | Jiang et al. (2015) · [The Affine Particle-In-Cell Method](https://www.disneyanimation.com/publications/the-affine-particle-in-cell-method/) | Preserve rotation and shear using local affine velocities |
| Narrow bands | Ferstl et al. (2016) · [Narrow Band FLIP](https://doi.org/10.1111/cgf.12825 "Narrow Band FLIP for Liquid Simulations") | Use FLIP near the surface and Eulerian advection in the interior |
| Higher-order transfers | Fu et al. (2017) · [A Polynomial Particle-In-Cell Method](https://www.math.ucdavis.edu/~jteran/papers/FGGJT17.pdf) | Enrich the local velocity basis on each particle |
| Impulse transfer | Sancho et al. (2024) · [Impulse Particle-In-Cell (IPIC)](https://doi.org/10.1111/cgf.15022 "The Impulse Particle‐In‐Cell Method") | Introduce impulse variables and vortex transport into APIC |
| Spacetime discretization | Braun et al. (2026) · [Spatiotemporal FLIP for Fast Free-Surface and Two-Phase Simulation with Very Large Time Steps](https://ge.in.tum.de/publications/spatiotemporal-flip/) | Spacetime transfers for large-step free-surface and two-phase flows |

**Topics**  [Particle to grid (P2G) and grid updates](mpm.md#basic-formulation) · [Transfer and material errors](mpm.md#transfer-and-material-errors) · [Interactive demo](https://matthias-research.github.io/pages/tenMinutePhysics/18-flip.html)

**Researchers**  [Chenfanfu Jiang](people.md#p-jiang-chenfanfu) · [Craig Schroeder](people.md#p-schroeder-craig) · [Rook Bridson](people.md#p-bridson-rook) · [Bernhard Braun](people.md#p-braun-bernhard) · [Alexey Stomakhin](people.md#p-stomakhin-alexey) · [Jan Bender](people.md#p-bender-jan) · [Fernando de Goes](people.md#p-de-goes-fernando) · [Rene Winchenbach](people.md#p-winchenbach-rene)

**Groups**  [Disney Animation Research](people.md#g-disney)

### Material points for fluids

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Thermomechanical coupling | Stomakhin et al. (2014) · [Augmented MPM for Phase-Change and Varied Materials](https://disneyanimation.com/publications/augmented-mpm-for-phase-change-and-varied-materials/) | Particles carry phase state. The grid handles heat diffusion and mechanical updates. |
| Shear-dependent flow | Yue et al. (2015) · [Continuum Foam](https://doi.org/10.1145/2751541 "Continuum Foam: A Material Point Method for Shear-Dependent Flows") | Represent shear-dependent foam rheology on material points |
| Transfers and stress | Hu et al. (2018) · [MLS-MPM and CPIC](https://yuanming.taichi.graphics/publication/2018-mlsmpm/ "A moving least squares material point method with displacement discontinuity and two-way rigid body coupling") | Moving least squares transfers, stress discretization and discontinuous boundaries |
| High surface energy | Hyde et al. (2020) · [An Implicit Updated Lagrangian Formulation for Liquids with Large Surface Energy](https://dabh.io/papers/implicit_mpm_surface_tension.pdf) | Treat liquid surface energy implicitly in an updated Lagrangian formulation |
| Interface integration | Fang et al. (2020) · [IQ-MPM](https://doi.org/10.1145/3386569.3392438 "IQ-MPM: an interface quadrature material point method for non-sticky strongly two-way coupled nonlinear solids and fluids") | Use interface quadrature for two-way fluid–solid coupling and slip |
| Contact lines | Chen et al. (2021) · [Momentum-Conserving Implicit MPM](https://doi.org/10.1145/3450626.3459874 "A momentum-conserving implicit material point method for surface tension with contact angles and spatial gradients") | Surface tension gradients, contact angles and momentum conservation |

**Topics**  [Material point method (MPM)](mpm.md#material-point-method-mpm) · [Sand, snow and granular materials](mpm.md#sand-snow-and-granular-materials) · [Surface tension and wetting](#surface-tension-and-wetting) · [Hair, fabric and porous media](#hair-fabric-and-porous-media)

**Researchers**  [Yuanming Hu](people.md#p-hu-yuanming) · [David Hyde](people.md#p-hyde-david) · [Joseph Teran](people.md#p-teran-joseph) · [Chenfanfu Jiang](people.md#p-jiang-chenfanfu) · [Yonghao Yue](people.md#p-yue-yonghao)

### Lattice Boltzmann methods

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Gas flow | Wei et al. (2004) · [The Lattice-Boltzmann Method for Simulating Gaseous Phenomena](https://doi.org/10.1109/TVCG.2004.1260768) | Model gas–obstacle interactions with lattice velocity distributions |
| Free surfaces | Thürey, Rüde (2005) · [Turbulent Free Surface Flows with the Lattice Boltzmann Method](https://www10.cs.fau.de/publications/reports/TechRep_2005-07.pdf) | Collision and streaming of discrete distributions, free-surface cells and grid coarsening |
| Turbulence | Liu et al. (2014) · [Adaptive Multi-Relaxation Lattice Boltzmann Modeling](https://doi.org/10.1109/tvcg.2012.303 "Turbulence Simulation by Adaptive Multi-Relaxation Lattice Boltzmann Modeling") | Adjust moment relaxation rates to the local flow |
| Multiple scales | Li et al. (2019) · [Continuous-Scale Kinetic Fluid Simulation](https://doi.org/10.1109/tvcg.2018.2859931) | Kinetic fluid discretization across spatial scales |
| Multiphase transport | Li et al. (2021) · [Kinetic-Based Multiphase Flow Simulation](https://doi.org/10.1109/tvcg.2020.2972357) | Evolve multiphase flows through distribution functions |
| Mixing and stratification | Li et al. (2024) · [Kinetic Simulation of Turbulent Multifluid Flows](https://www.geometry.caltech.edu/pubs/LWD24.pdf) | Combine a conservative phase field with lattice Boltzmann discretization for varying miscibility |
| Air, water and sand | Xiao et al. (2026) · [Volume-Preserving LBM-MPM Coupling](https://s2026.conference-schedule.org/presentation/?id=papers_297&sess=sess108) | Couple LBM fluids to MPM grains with water retention and volume constraints |

**Topics**  [LBM course](https://s2026.conference-schedule.org/presentation/?id=gensub_311&sess=sess192) · [Grid and mesh discretization](models.md#grid-and-mesh-discretization) · [Multiphase flow and miscibility](#multiphase-flow-and-miscibility)

**Researchers**  [Xiaopei Liu](people.md#p-liu-xiaopei) · [Wei Li](people.md#p-li-wei) · [Mathieu Desbrun](people.md#p-desbrun-mathieu) · [Kui Wu](people.md#p-wu-kui)

## Transport, pressure and vorticity

### Advection and numerical dissipation

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Semi-Lagrangian advection | Stam (1999) · [Stable Fluids](https://graphics.stanford.edu/courses/cs448-01-spring/papers/stam.pdf) | Trace characteristics backward and interpolate. Split advection, diffusion and projection. |
| Round-trip error compensation | Kim et al. (2005) · [FlowFixer](https://diglib.eg.org/items/e446fc6e-73e7-4808-b5da-918c049dacc0) | Estimate error from forward and backward passes. BFECC corrects the initial field and advects it again. |
| Predictor–corrector | Selle et al. (2008) · [An Unconditionally Stable MacCormack Method](https://doi.org/10.1007/s10915-007-9166-4) | Two semi-Lagrangian passes with local extrema limiting |
| Conservative transport | Lentine et al. (2011) · [Mass and Momentum Conservation for Fluid Simulation](https://doi.org/10.1145/2019406.2019419) | Correct mass and momentum errors in semi-Lagrangian transfers |
| Long-range backtracing | Sato et al. (2018) · [Spatially Adaptive Long-Term Semi-Lagrangian Method](https://doi.org/10.1007/s41095-018-0117-9 "Spatially adaptive long-term semi-Lagrangian method for accurate velocity advection") | Adapt the tracing interval locally to reduce velocity resampling |
| Advection–projection splitting | Zehnder et al. (2018) · [Advection-Reflection](https://doi.org/10.1145/3197517.3201324 "An advection-reflection solver for detail-preserving fluid simulation") | Use reflection updates to reduce dissipation from splitting advection and projection |
| Resampling | Kim, Um (2026) · [Lanczos Advection](https://rtg.hufs.ac.kr/publications/SIGRAPHASIA26_lowres.pdf) | Reconstruct semi-Lagrangian samples with a windowed sinc kernel |

**See also**  [Step size and temporal error](integration.md#time-step-and-iteration-errors) · [Flow maps](#flow-maps) · [Numerical checks](#numerical-checks)

### Pressure projection and boundaries

| Condition | Discrete quantities | Constraint or interface data |
| --- | --- | --- |
| Constant-density incompressible flow | Velocity divergence, pressure gradient and Poisson equation | Zero divergence after projection |
| Variable-density incompressible flow | Face-centered inverse density and variable-coefficient pressure operator | Normal velocity and pressure jumps at interfaces |
| Impermeable walls | Wall velocity and normal fluid flux | Zero relative normal velocity. No-slip also constrains tangential motion. |
| Single-phase free surface | Surface location and exterior pressure | Surface pressure equals ambient pressure when normal viscous stress and surface tension are neglected |
| Pure Neumann problem in a closed domain | Pressure nullspace and net flux | Enforce flux compatibility and fix a pressure gauge on each connected component |

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Projection method | Chorin (1968) · [Numerical Solution of the Navier-Stokes Equations](https://doi.org/10.1090/s0025-5718-1968-0242392-2) | Separate velocity prediction from divergence-free projection |
| Interface jumps | Fedkiw et al. (1999) · [Ghost Fluid Method (GFM)](https://doi.org/10.1006/jcph.1999.6236 "A Non-oscillatory Eulerian Approach to Interfaces in Multimaterial Flows (the Ghost Fluid Method)") | Represent discontinuous quantities across interfaces with ghost states |
| Free-surface pressure | Gibou et al. (2002) · [Symmetric Discretization of the Poisson Equation on Irregular Domains](https://doi.org/10.1006/jcph.2001.6977 "A Second-Order-Accurate Symmetric Discretization of the Poisson Equation on Irregular Domains") | Discretize Dirichlet conditions using the actual distance from grid points to the interface |
| Cut cells | Batty et al. (2007) · [A Fast Variational Framework for Accurate Solid-Fluid Coupling](https://www.cs.ubc.ca/labs/imager/tr/2007/Batty_VariationalFluids/) | Minimize kinetic energy to construct a projection for partially filled cells and solid walls |
| Stream functions | Ando et al. (2015) · [A Stream Function Solver for Liquid Simulations](https://doi.org/10.1145/2766935) | Construct divergence-free velocities from stream functions or vector potentials with surfaces and walls |
| Geometric multigrid | Weber et al. (2015) · [A Cut-Cell Geometric Multigrid Poisson Solver](https://doi.org/10.1111/cgf.12577 "A Cut‐Cell Geometric Multigrid Poisson Solver for Fluid Simulation") | Solve cut-cell pressure equations across grid levels |
| Thin obstacles and narrow gaps | Azevedo et al. (2016) · [Preserving Geometry and Topology for Fluid Flows](https://cs.uwaterloo.ca/~c2batty/papers/Azevedo2016.pdf "Preserving geometry and topology for fluid flows with thin obstacles and narrow gaps") | Preserve distinct regions and narrow-channel connectivity within a cell |
| Separating boundaries | Lai et al. (2020) · [Fluid Pressure Equations with Separating Solid Boundaries](https://doi.org/10.1111/cgf.13909 "Fast and Scalable Solvers for the Fluid Pressure Equations with Separating Solid Boundary Conditions") | Solve unilateral contact and pressure when liquid can detach from walls |
| Unbounded exterior | Ni et al. (2026) · [Efficient Open-Boundary Poisson Solves](https://doi.org/10.1145/3842558) | Couple interior finite volumes to exterior boundary elements by matching values and normal derivatives |

**See also**  [Discrete pressure equations](models.md#pressure-projection-and-transport) · [Preconditioning and linear systems](solvers.md#linear-systems-and-preconditioning) · [Multigrid](solvers.md#multilevel-solvers-and-domain-decomposition) · [Fluid–structure interaction](#fluidstructure-interaction)

**Researchers**  [Christopher Batty](people.md#p-batty-christopher) · [Rook Bridson](people.md#p-bridson-rook) · [Vinicius C. Azevedo](people.md#p-azevedo-vinicius) · [Ron Fedkiw](people.md#p-fedkiw-ron) · [Nuttapong Chentanez](people.md#p-chentanez-nuttapong)

### Flow maps

<a name="long-range-transport"></a>

| Representation | Transported quantity | Numerical operation |
| --- | --- | --- |
| Forward map | Reference to current position | Integrate particle trajectories and scatter or reconstruct fields |
| Backward map | Current to reference position | Sample the reference field and compose maps across steps |
| Map differential | Line elements, covectors or fluxes | Apply Jacobian, transpose or cofactor transformations according to the transported quantity |
| History and resets | Reference fields, sources and accumulated error | Reinitialize maps, resample particles and update velocity history |

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Bidirectional maps | Qu et al. (2019) · [BiMocq²](https://doi.org/10.1145/3306346.3322945 "Efficient and conservative fluids using bidirectional mapping") | Forward and backward maps, error compensation and adaptive resets |
| Covectors | Nabizadeh et al. (2022) · [Covector Fluids](https://cseweb.ucsd.edu/~viscomp/projects/SIG22CovectorFluids/) | Pull back the velocity one-form and project onto divergence-free fields |
| Neural velocity cache | Deng et al. (2023) · [Fluid Simulation on Neural Flow Maps](https://yitongdeng-projects.github.io/neural_flow_maps_webpage/) | Store velocity history in a spacetime neural field and integrate paths and map derivatives |
| Particle flow maps | Zhou et al. (2024) · [Eulerian-Lagrangian Fluid Simulation on Particle Flow Maps](https://pfm-gatech.github.io/pfm-website/index.html) | Represent both maps on particles with two scales for different transported quantities |
| Particle-laden flow | Li et al. (2024) · [Particle-Laden Fluid on Flow Maps](https://doi.org/10.1145/3687916) | Model exchange between particles and the carrier fluid using flow maps |
| Adaptive flow maps | Wang et al. (2025) · [Cirrus](https://doi.org/10.1145/3731190 "Cirrus: Adaptive Hybrid Particle-Grid Flow Maps on GPU") | Particles transport impulse and guide GPU grid adaptation |
| Vortex particles | Wang et al. (2025) · [Fluid Simulation on Vortex Particle Flow Maps](https://vpfm.sinanw.com/) | Carry vorticity and map information on particles to reconstruct velocity |
| Real-time integration | Sun et al. (2025) · [Leapfrog Flow Maps](https://yuchen-sun-cg.github.io/projects/lfm/ "Leapfrog Flow Maps for Real-Time Fluid Simulation") | Hybrid velocity and impulse representation with staggered stepping |
| Compressible flow | Chen et al. (2025) · [Fluid Simulation on Compressible Flow Maps](https://doi.org/10.1145/3731192) | Extend flow map transport to compressible flow |

**Implementation**  [BiMocq²](https://github.com/ziyinq/Bimocq) · [Neural Flow Maps](https://github.com/yitongdeng-projects/neural_flow_maps_code) · [Particle Flow Maps](https://github.com/pfm-gatech/particle-flow-maps) · [Neural representations](learning.md#state-representation-and-evolution)

**Researchers**  [Yitong Deng](people.md#p-deng-yitong) · [Yuchen Sun](people.md#p-sun-yuchen) · [Bo Zhu](people.md#p-zhu-bo)

<a name="vortices-and-surface-flow"></a>

### Vortices and turbulence

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Vorticity confinement | Fedkiw et al. (2001) · [Visual Simulation of Smoke](https://graphics.stanford.edu/papers/smoke/) | Concentrate confinement forces along vortical structures in coarse-grid smoke |
| Vortex particles | Selle et al. (2005) · [A Vortex Particle Method for Smoke, Water and Explosions](https://www.graphics.stanford.edu/papers/vortex_particle-sig05/) | Preserve local rotation on moving particles coupled to grid velocities |
| Vortex filaments | Angelidis, Neyret (2005) · [Simulation of Smoke Based on Vortex Filament Primitives](https://evasion.inrialpes.fr/Publications/2005/AN05/) | Drive smoke with velocities induced by discrete vortex filaments |
| Filament reconnection | Weißmann, Pinkall (2010) · [Filament-Based Smoke](https://page.math.tu-berlin.de/~pinkall/forDownload/filaments.pdf) | Boundary vortex shedding and variational reconnection of filaments |
| Vortex sheets | Pfaff et al. (2012) · [Lagrangian Vortex Sheets for Animating Fluids](https://cgl.ethz.ch/Downloads/Publications/Papers/2012/Pfa12/Pfa12.pdf) | Discretize sheet strength and buoyancy-driven vorticity generation on moving surfaces |
| Vorticity recovery | Zhang et al. (2015) · [Restoring the Missing Vorticity](https://doi.org/10.1145/2766982 "Restoring the missing vorticity in advection-projection fluid solvers") | Estimate and restore vorticity lost in advection and projection |
| Micropolar fluids | Bender et al. (2017) · [A Micropolar Material Model for Turbulent SPH Fluids](https://doi.org/10.1145/3099564.3099578) | Add microrotation degrees of freedom to particle translation |
| Vortex segments | Xiong et al. (2021) · [Incompressible Flow Simulation on Vortex Segment Clouds](https://doi.org/10.1145/3450626.3459865) | Represent vorticity by unstructured segments and recover velocity |

**Geometric and potential representations**

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Geometric integration | Mullen et al. (2009) · [Energy-Preserving Integrators for Fluid Animation](https://geometry.caltech.edu/pubs/MCPTD09.pdf) | Discrete differential forms and energy-preserving time stepping |
| Wave functions | Chern et al. (2016) · [Schrödinger’s Smoke](https://cseweb.ucsd.edu/~alchern/projects/SchrodingersSmoke/SchrodingersSmoke.pdf) | Recover incompressible velocity and vortices from complex wave functions |
| Clebsch variables | Yang et al. (2021) · [Clebsch Gauge Fluid](https://doi.org/10.1145/3450626.3459866) | Combine advected scalar potentials to represent rotational flow |
| Impulse variables | Feng et al. (2023) · [Impulse Fluid Simulation](https://doi.org/10.1109/tvcg.2022.3149466) | Advect impulse and recover velocity by projection |

**See also**  [Geometric representation](models.md#geometry-and-state-representations) · [Surface flows](#surface-flows) · [Smoke and combustion](#smoke-and-combustion) · [Reduced and spectral models](#reduced-and-spectral-models)

**Researchers**  [Albert Chern](people.md#p-chern-albert) · [Peter Schröder](people.md#p-schroder-peter) · [Ulrich Pinkall](people.md#p-pinkall-ulrich) · [Shiying Xiong](people.md#p-xiong-shiying) · [Tobias Pfaff](people.md#p-pfaff-tobias) · [Yuchen Sun](people.md#p-sun-yuchen) · [Bo Zhu](people.md#p-zhu-bo) · [Fabrice Neyret](people.md#p-neyret-fabrice)

## Liquids, oceans and gas–liquid interfaces

### Free surfaces and multiple scales

| Interface representation | Stored quantities | Geometric update |
| --- | --- | --- |
| Volume of fluid (VOF) | Volume fractions of each phase per cell | Face flux transport and subcell interface reconstruction |
| Level set | Implicit function and zero level set | Field transport, reinitialization, normal and curvature estimation |
| Particle level set (PLS) | Level set and marker particles on both sides | Correct local interface errors using escaped particles |
| Explicit mesh | Vertices, edges, faces and connectivity | Vertex advection, collision handling, remeshing and topology changes |
| Phase field | Phase variable in a transition zone of finite thickness | Advection and diffusion with free energy or interface compression terms as appropriate |

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Volume fractions | Hirt, Nichols (1981) · [Volume of Fluid Method](https://doi.org/10.1016/0021-9991%2881%2990145-5 "Volume of fluid (VOF) method for the dynamics of free boundaries") | Track free boundaries using control volumes |
| Level sets | Osher, Sethian (1988) · [Fronts Propagating with Curvature-Dependent Speed](https://doi.org/10.1016/0021-9991%2888%2990002-2 "Fronts propagating with curvature-dependent speed: Algorithms based on Hamilton-Jacobi formulations") | Represent moving interfaces and topology changes with an implicit function |
| Fast marching | Sethian (1996) · [Fast Marching Method](https://doi.org/10.1073/pnas.93.4.1591 "A fast marching level set method for monotonically advancing fronts.") | Solve the Eikonal equation in arrival-time order to build a distance field |
| 3D liquid animation | Foster, Fedkiw (2001) · [Practical Animation of Liquids](https://graphics.stanford.edu/papers/water/water.pdf) | Combine grid fluids, particles and implicit surfaces |
| Particle level sets | Enright et al. (2002) · [A Hybrid Particle Level Set Method](https://doi.org/10.1006/jcph.2002.7166 "A Hybrid Particle Level Set Method for Improved Interface Capturing"), Enright et al. (2002) · [Animation and Rendering of Complex Water Surfaces](https://www-graphics.stanford.edu/papers/water-sg02/) | Correct interface transport with particles to retain overturning waves, sheets and breakup |
| Dynamic meshes | Brochu, Bridson (2009) · [El Topo](https://www.cs.ubc.ca/labs/imager/tr/2009/eltopo/eltopo.html) | Collision-safe updates and topology changes on explicit surfaces |
| Mass conservation | Chentanez, Müller (2012) · [Mass-Conserving Eulerian Liquid Simulation](https://matthias-research.github.io/pages/publications/masscon_sca.pdf) | Maintain liquid mass through local Eulerian grid fluxes |
| Thin sheets | Ando et al. (2012) · [Preserving Fluid Sheets](https://ryichando.graphics/sheetflip/tvcg.html "Preserving Fluid Sheets with Adaptively Sampled Anisotropic Particles") | Detect thin regions with anisotropic particles and resample adaptively |
| Interface error | Bojsen-Hansen, Wojtan (2013) · [Liquid Surface Tracking with Error Compensation](https://doi.org/10.1145/2461912.2461991) | Derive corrections from surface tracking errors |
| Volume and geometry | Cho, Ko (2013) · [Geometry-Aware Volume-of-Fluid Method](https://doi.org/10.1111/cgf.12058) | Joint reconstruction with subgrid level sets and volume fractions |
| Boundary integrals | Da et al. (2016) · [Surface-Only Liquids](https://www.cs.columbia.edu/cg/surfaceliquids/) | Solve for surface velocity and boundary forces of inviscid constant-density liquids on triangle meshes |
| Multimaterial interfaces | Heiss-Synak et al. (2024) · [Multi-Material Mesh-Based Surface Tracking with Implicit Topology Changes](https://visualcomputing.ist.ac.at/publications/2024/SDTF/) | Nonmanifold surface meshes with implicit topology updates |

**See also**  [Interface tracking](coupling.md#interface-tracking) · [Topology updates](coupling.md#topology-updates) · [Surface reconstruction](#surface-reconstruction) · [Multiphase flow and miscibility](#multiphase-flow-and-miscibility)

**Researchers**  [Ryoichi Ando](people.md#p-ando-ryoichi) · [Christopher Batty](people.md#p-batty-christopher) · [Zhehao Li](people.md#p-li-zhehao) · [Chris Wojtan](people.md#p-wojtan-chris) · [Takashi Kanai](people.md#p-kanai-takashi) · [Ron Fedkiw](people.md#p-fedkiw-ron) · [Stanley Osher](people.md#p-osher-stanley) · [James A. Sethian](people.md#p-sethian-james)

### Surface reconstruction

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Isosurface extraction | Lorensen, Cline (1987) · [Marching Cubes](https://graphics.stanford.edu/courses/cs348a-20-winter/Papers/Marching_Cubes.pdf) | Triangulate from vertex samples and isosurface crossings within cells |
| Implicit particle surfaces | Zhu, Bridson (2005) · [Animating Sand as a Fluid](https://www.cs.ubc.ca/~rbridson/docs/zhu-siggraph05-sandfluid.pdf) | Define implicit surfaces using locally weighted particle centers and radii |
| Screen space | van der Laan et al. (2009) · [Screen Space Fluid Rendering with Curvature Flow](https://doi.org/10.1145/1507149.1507164) | Particle depth maps, curvature flow smoothing and normal reconstruction |
| Anisotropic kernels | Yu, Turk (2013) · [Reconstructing Surfaces of Particle-Based Fluids Using Anisotropic Kernels](https://faculty.cc.gatech.edu/~turk/my_papers/sph_surfaces.pdf) | Adapt kernel shape to neighborhood covariance to reconstruct thin sheets and rivulets |
| Boundary detection | Sandim et al. (2016) · [Boundary Detection in Particle-Based Fluids](https://doi.org/10.1111/cgf.12824) | Identify free-surface samples in a particle cloud |
| Embedded surfaces | Goldade et al. (2016) · [High-Resolution Embedded Liquid Surfaces](https://doi.org/10.1111/cgf.12826 "A Practical Method for High‐Resolution Embedded Liquid Surfaces") | Separate surface detail from flow resolution |

**Researchers**  [Greg Turk](people.md#p-turk-greg) · [Afonso Paiva](people.md#p-paiva-afonso) · [Takashi Kanai](people.md#p-kanai-takashi)

### Surface tension and wetting

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Surface drops | Wang et al. (2005) · [Water Drops on Surfaces](https://faculty.cc.gatech.edu/~turk/my_papers/droplet.pdf) | Drop motion, contact angles and deformation on solids |
| Pressure jump | Hong, Kim (2005) · [Discontinuous Fluids](https://doi.org/10.1145/1073204.1073283) | Preserve density and pressure jumps across gas–liquid interfaces under surface tension |
| Particle surface forces | Akinci et al. (2013) · [Versatile Surface Tension and Adhesion for SPH Fluids](https://doi.org/10.1145/2508363.2508395) | Particle cohesion, surface curvature and wall adhesion |
| Lower-dimensional surface energy | Wang et al. (2020) · [Codimensional Surface Tension Flow](https://doi.org/10.1145/3386569.3392487 "Codimensional surface tension flow using moving-least-squares particles") | Represent surface tension on filaments and sheets with moving least squares particles |
| Strong surface forces | Hyde et al. (2020) · [Liquids with Large Surface Energy](https://dabh.io/papers/implicit_mpm_surface_tension.pdf "An implicit updated lagrangian formulation for liquids with large surface energy") | Implicitly advance surface-energy-dominated liquids |
| Three-phase contact lines | Ruan et al. (2021) · [Solid-Fluid Interaction with Surface-Tension-Dominant Contact](https://cfcs.pku.edu.cn/baoquan/docs/2021-08/20210801195259756621.pdf) | Interfacial forces and coupling at solid–liquid–air junctions |
| Contact angles and gradients | Chen et al. (2021) · [Implicit MPM for Surface Tension](https://doi.org/10.1145/3450626.3459874 "A momentum-conserving implicit material point method for surface tension with contact angles and spatial gradients") | Contact angles, spatially varying tension and momentum conservation |
| Nonlocal variational methods | Liu et al. (2026) · [A Nonlocal Monolithic Variational Framework for Free Surface Flows](https://s2026.conference-schedule.org/presentation/?id=papers_1171&sess=sess108) | Solve incompressibility, viscosity and surface tension together through particle optimization |

**See also**  [Multiphase flow and surface tension](coupling.md#multiphase-flow-and-surface-tension) · [Filaments, sheets and liquid films](#filaments-sheets-and-liquid-films) · [Material points for fluids](#material-points-for-fluids)

**Researchers**  [Huamin Wang](people.md#p-wang-huamin) · [Greg Turk](people.md#p-turk-greg) · [David Hyde](people.md#p-hyde-david)

### Bubbles, foam and whitewater

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Dispersed bubbles | Kim et al. (2010) · [A Practical Simulation of Dispersed Bubble Flow](https://doyub.com/a-practical-simulation-of-dispersed-bubble-flow/) | Interactions between subgrid bubbles and the surrounding liquid |
| Liquid foam | Busaryev et al. (2012) · [Animating Bubble Interactions in a Liquid Foam](https://doi.org/10.1145/2185520.2335414) | Contacts, deformation and adjacency of discrete bubbles |
| Diffuse particles | Ihmsen et al. (2012) · [Unified Spray, Foam and Bubbles for Particle-Based Fluids](https://cg.informatik.uni-freiburg.de/publications/2012_CGI_sprayFoamBubbles.pdf) | Generate particles from local flow and switch between spray, foam and bubbles |
| Air entrainment and generation | Patkar et al. (2013) · [Bubble Generation and Dynamics](https://doi.org/10.1145/2485895.2485912 "A hybrid Lagrangian-Eulerian formulation for bubble generation and dynamics") | Hybrid solver for Lagrangian bubbles and Eulerian fluids |
| Mist | Nielsen, Østerby (2013) · [A Two-Continua Approach to Eulerian Simulation of Water Spray](https://doi.org/10.1145/2461912.2461918) | Model air and dispersed water drops as two continua |
| Bubble sounds | Langlois et al. (2016) · [Toward Animating Water with Complex Acoustic Bubbles](https://doi.org/10.1145/2897824.2925904) | Bubble formation, oscillation and water sound synthesis |
| Bubble rings | Padilla et al. (2019) · [On Bubble Rings and Ink Chandeliers](https://doi.org/10.1145/3306346.3322962) | Viscous vortex filaments with variable cross sections and ring geometry |
| Enclosed air pockets | Goldade et al. (2020) · [Constraint Bubbles and Affine Regions](https://doi.org/10.1145/3386569.3392455 "Constraint bubbles and affine regions: reduced fluid models for efficient immersed bubbles and flexible spatial coarsening") | Volume-constrained bubbles with local affine velocity reduction |
| Whitewater | Wretborn et al. (2022) · [Guided Bubbles and Wet Foam](https://doi.org/10.1145/3528223.3530059 "Guided bubbles and wet foam for realistic whitewater simulation") | Couple discrete bubbles and a sparse grid bidirectionally to generate wet foam |

**See also**  [Bubble sound and radiation](sound.md#bubble-acoustics) · [Filaments, sheets and liquid films](#filaments-sheets-and-liquid-films) · [Breaking waves and multiscale water](#breaking-waves-and-multiscale-water)

**Researchers**  [Doyub Kim](people.md#p-kim-doyub) · [Timothy Langlois](people.md#p-langlois-timothy) · [Doug L. James](people.md#p-james-doug) · [Changxi Zheng](people.md#p-zheng-changxi)

### Ocean waves and shallow water

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Geometric wave profiles | Fournier, Reeves (1986) · [A Simple Model of Ocean Waves](https://www.iro.umontreal.ca/~poulin/fournier/papers/p75-fournier.pdf) | Parametric particle orbits for propagation and nearshore deformation |
| Shallow water height fields | Kass, Miller (1990) · [Rapid, Stable Fluid Dynamics for Computer Graphics](https://ohiostate.pressbooks.pub/app/uploads/sites/45/2017/09/kass-miller.pdf) | Wave propagation over bathymetry using depth and horizontal velocity |
| Ocean wave spectra | Tessendorf (2001) · [Simulating Ocean Water](https://people.computing.clemson.edu/~jtessen/reports/papers_files/coursenotes2002.pdf) | Wind-wave spectra, frequency-domain evolution and inverse FFT synthesis |
| Wave particles | Yuksel et al. (2007) · [Wave Particles](https://www.cemyuksel.com/research/waveparticles/) | Particles carry local wave profiles through propagation, subdivision and reflection |
| Interactive waves | Tessendorf (2008) · [Simulation of Interactive Surface Waves](https://jtessen.people.clemson.edu/reports/papers_files/SimInterSurfWaves.pdf) | iWave convolution operator and local perturbations |
| Boundary integrals | Keeler, Bridson (2014) · [Ocean Waves Animation Using Boundary Integral Equations](https://doi.org/10.1145/2614217.2614245 "Ocean waves animation using boundary integral equations and explicit mesh tracking") | Solve potential flow on an explicit water surface mesh |
| Dispersion kernels | Canabal et al. (2016) · [Dispersion Kernels for Water Wave Simulation](https://doi.org/10.1145/2980179.2982415) | Scale-dependent phase speed and obstacle interaction |
| Wave packets | Jeschke, Wojtan (2017) · [Water Wave Packets](https://visualcomputing.ist.ac.at/publications/2017/WWP/) | Track group velocity and phase in different frequency bands |
| Water surface wavelets | Jeschke et al. (2018) · [Water Surface Wavelets](https://doi.org/10.1145/3197517.3201336) | Organize local wave energy by position, direction and frequency |
| Wavefront curves | Skrivan et al. (2020) · [Wave Curves](https://doi.org/10.1145/3386569.3392466 "Wave curves: simulating lagrangian water waves on dynamically deforming surfaces") | Track Lagrangian wavefronts on dynamic water surfaces |

**Researchers**  [Jerry Tessendorf](people.md#p-tessendorf-jerry) · [Cem Yuksel](people.md#p-yuksel-cem) · [Stefan Jeschke](people.md#p-jeschke-stefan) · [Camille Schreck](people.md#p-schreck-camille) · [Fabrice Neyret](people.md#p-neyret-fabrice) · [Chris Wojtan](people.md#p-wojtan-chris)

### Breaking waves and multiscale water

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Overturning | Mihalef et al. (2004) · [Animation and Control of Breaking Waves](https://doi.org/10.1145/1028523.1028565) | Locally control wave breaking and curling |
| Shallow water breaking | Thürey et al. (2007) · [Real-Time Breaking Waves for Shallow Water Simulations](https://cgl.ethz.ch/Downloads/Publications/Papers/2007/Thue07b/Thue07b.pdf) | Detect wavefronts in shallow water and attach overturning surfaces |
| Height fields and splashes | Chentanez, Müller (2010) · [Real-Time Simulation of Large Bodies of Water with Small Scale Details](https://matthias-research.github.io/pages/publications/hfFluid.pdf) | Convert between height fields and splash or foam particles |
| Local 3D refinement | Chentanez et al. (2015) · [Coupling 3D Eulerian, Heightfield and Particle Methods](https://doi.org/10.1109/tvcg.2015.2449303 "Coupling 3D Eulerian, Heightfield and Particle Methods for Interactive Simulation of Large Scale Liquid Phenomena") | Exchange water among local 3D grids, height fields and particles |
| Ships and wakes | Huang et al. (2021) · [Ships, Splashes, and Waves on a Vast Ocean](https://doi.org/10.1145/3478513.3480495) | Couple volumetric flow around a hull with far-field surface waves |
| Near- and far-field coupling | Schreck, Wojtan (2022) · [Coupling 3D Liquid Simulation with 2D Wave Propagation](https://doi.org/10.1111/cgf.14478 "Coupling 3D Liquid Simulation with 2D Wave Propagation for Large Scale Water Surface Animation Using the Equivalent Sources Method") | 3D Navier–Stokes solves and 2D wave propagation with equivalent sources |

**See also**  [Terrain erosion and deposition](terrain.md#landform-evolution) · [Fluid–structure interaction](#fluidstructure-interaction) · [Bubbles, foam and whitewater](#bubbles-foam-and-whitewater)

**Researchers**  [Nuttapong Chentanez](people.md#p-chentanez-nuttapong) · [Nils Thuerey](people.md#p-thuerey-nils) · [Matthias Müller-Fischer](people.md#p-muller-matthias) · [Camille Schreck](people.md#p-schreck-camille)

## Smoke, fire and the atmosphere

### Smoke and combustion

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Procedural wind | Stam, Fiume (1993) · [Turbulent Wind Fields for Gaseous Phenomena](https://doi.org/10.1145/166117.166163) | Stochastic wind fields and multiscale gas motion |
| Hot gases | Foster, Metaxas (1997) · [Modeling the Motion of a Hot, Turbulent Gas](https://doi.org/10.1145/258734.258838) | Temperature transport, buoyancy and obstacle interaction |
| Blast waves | Yngve et al. (2000) · [Animating Explosions](https://publications.ri.cmu.edu/animating-explosions) | Solve for shock propagation in compressible gases and interaction with objects |
| Smoke | Fedkiw et al. (2001) · [Visual Simulation of Smoke](https://graphics.stanford.edu/papers/smoke/) | Smoke density and temperature transport, buoyancy and vorticity confinement |
| Reaction fronts | Nguyen et al. (2002) · [Physically Based Modeling and Animation of Fire](https://graphics.stanford.edu/~henrik/papers/fire/) | Track flames with level sets and account for velocity jumps between fuel and products |
| Dust explosions | Feldman et al. (2003) · [Animating Suspended Particle Explosions](https://doi.org/10.1145/882262.882336) | Suspended fuel particles, heat release and gas expansion |
| Reaction kinetics | Ihm et al. (2004) · [Animation of Reactive Gaseous Fluids through Chemical Kinetics](https://diglib.eg.org/items/244092d4-3b6e-4a4b-9434-6ac8ff994573) | Heat release driven by species concentrations and reaction rates |
| High- and low-speed flow | Gao et al. (2009) · [Simulating Gaseous Fluids with Low and High Speeds](https://graphics.eecs.berkeley.edu/papers/Gao-SGF-2009-10/) | Gas dynamics and numerical coupling between high- and low-speed regions |
| Combustion sound | Chadwick, James (2011) · [Animating Fire with Sound](https://www.cs.cornell.edu/projects/Sound/fire/) | Synthesize sound from combustion in flame simulations |
| Wildfires | Wrede et al. (2026) · [Flamescapes](https://helgewrede.github.io/flamescapes/ "Flamescapes: Simulating the Wildlandfire Urban Interface") | Fuel, vegetation and fire spread at the wildland–urban interface |

**Turbulent detail and appearance**

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Procedural detail | Bridson et al. (2007) · [Curl-Noise for Procedural Fluid Flow](https://doi.org/10.1145/1275808.1276435) | Take the curl of a noise potential to produce divergence-free velocity fluctuations |
| Multiscale synthesis | Kim et al. (2008) · [Wavelet Turbulence for Fluid Simulation](https://graphics.stanford.edu/~djames/publication/wavelet-turbulence-for-fluid-simulation/) | Synthesize detail from coarse flow energy spectra and advect texture coordinates |
| Wall turbulence | Liao et al. (2018) · [Animating Wall-Bounded Turbulent Smoke](https://doi.org/10.1109/tvcg.2017.2665551 "Animating Wall-Bounded Turbulent Smoke via Filament-Mesh Particle-Particle Method") | Couple vortex filaments, grids and particles to simulate near-wall smoke |
| Appearance transfer | Jamriška et al. (2015) · [LazyFluids](https://doi.org/10.1145/2766983 "LazyFluids: appearance transfer for fluid animations") | Transfer texture details from examples to fluid animations |
| Stylization | Kim et al. (2019) · [Transport-Based Neural Style Transfer for Smoke Simulations](https://doi.org/10.1145/3355089.3356560) | Edit smoke appearance subject to transport constraints |

**See also**  [Vortices and turbulence](#vortices-and-turbulence) · [Flow maps](#flow-maps) · [Motion control and editing](#motion-control-and-editing) · [Vegetation and wind](terrain.md#growth-and-wind-driven-motion) · [Physics-based sound](sound.md)

**Researchers**  [Ron Fedkiw](people.md#p-fedkiw-ron) · [Jos Stam](people.md#p-stam-jos) · [Theodore Kim (Ted Kim)](people.md#p-kim-theodore) · [Chenfeng Li](people.md#p-li-chenfeng) · [Shi-Min Hu](people.md#p-hu-shi-min) · [Insung Ihm](people.md#p-ihm-insung) · [Enhua Wu](people.md#p-wu-enhua) · [Dominik L. Michels](people.md#p-michels-dominik) · [Sören Pirk](people.md#p-pirk-soren)

**Groups**  [Computational Sciences Group · KAUST](people.md#g-csg)

### Clouds and the atmosphere

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Cloud evolution | Dobashi et al. (2000) · [A Simple, Efficient Method for Realistic Animation of Clouds](https://cgl.ethz.ch/Downloads/Seminar_Arbeiten/2002_03/dobashiSiggraph00clouds.pdf) | Cellular automata update water vapor, cloud and activity states |
| Cloud dynamics | Harris et al. (2003) · [Simulation of Cloud Dynamics on Graphics Hardware](https://markmark.net/cloudsim/) | Temperature and moisture transport, condensation and latent heat feedback |
| Cumulus control | Dobashi et al. (2008) · [Feedback Control of Cumuliform Cloud Formation](https://imelab.jp/doba/projects/cloud_control/cloud_control.htm) | Regulate cumulus formation through feedback from target silhouettes |
| Near-surface winds | Wejchert, Haumann (1991) · [Animation Aerodynamics](https://doi.org/10.1145/122718.122719) | Aerodynamic forces between objects and air, and disturbances to nearby flow |

**Researchers**  [Yoshinori Dobashi](people.md#p-dobashi-yoshinori) · [Tomoyuki Nishita](people.md#p-nishita-tomoyuki) · [Fabrice Neyret](people.md#p-neyret-fabrice)

### Volume data and images

| Stage | Data and operations | Resources |
| --- | --- | --- |
| Sparse volumes | Density, temperature, velocity and active voxels | Museth (2013) · [VDB](https://doi.org/10.1145/2487228.2487235) · [OpenVDB](https://www.openvdb.org/) |
| GPU volumes | Dynamic topology and sequential voxel processing | Sifakis et al. (2026) · [Dynamic GPU Sparse Grids and Voxel-sequential Processing in NanoVDB](https://research.nvidia.com/labs/prl/publication/sifakis2026dynamic/) |
| Participating media | Extinction, scattering, emission and transmittance | [Ray Tracing: The Next Week](https://raytracing.github.io/books/RayTracingTheNextWeek.html) · [Physically Based Rendering](https://www.pbr-book.org/4ed/Light_Transport_II_Volume_Rendering/The_Equation_of_Transfer) |
| Volume reconstruction | Multiview images, density sequences and velocity estimation | [ScalarFlow](https://ge.in.tum.de/publications/2019-scalarflow-eckert/) · [Reconstruction and parameter identification](#reconstruction-and-parameter-identification) |

**Researchers**  [Ken Museth](people.md#p-museth-ken) · [Eftychios Sifakis](people.md#p-sifakis-eftychios) · [Peter Shirley (Pete Shirley)](people.md#p-shirley-pete) · [Yoshinori Dobashi](people.md#p-dobashi-yoshinori) · [Tomoyuki Nishita](people.md#p-nishita-tomoyuki) · [Derek Nowrouzezahrai](people.md#p-nowrouzezahrai-derek)

## Multiphase and complex fluids

### Multiphase flow and miscibility

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Immiscible interfaces | Hong, Kim (2005) · [Discontinuous Fluids](https://doi.org/10.1145/1073204.1073283) | Density contrast, pressure jumps and curvature forces at gas–liquid interfaces |
| Multiple liquid regions | Losasso et al. (2006) · [Multiple Interacting Liquids](https://www.andyselle.com/papers/4/) | Multiregion particle level sets with phase-specific velocity and pressure updates |
| Two-way gas–liquid coupling | Boyd, Bridson (2012) · [MultiFLIP](https://doi.org/10.1145/2159516.2159522 "MultiFLIP for energetic two-phase fluid simulation") | Solve incompressible air and liquid together to retain entrainment and venting |
| Junctions | Da et al. (2014) · [Multimaterial Mesh-Based Surface Tracking](https://www.cs.columbia.edu/cg/multitracker/) | Topology changes in explicit multimaterial meshes and triple junctions |
| Mixture SPH | Ren et al. (2014) · [Multiple-Fluid SPH Simulation Using a Mixture Model](https://doi.org/10.1145/2645703) | Volume fractions, mixture velocity and relative phase drift |
| Partial miscibility | Yang et al. (2015) · [Fast Multiple-Fluid Simulation Using Helmholtz Free Energy](https://doi.org/10.1145/2816795.2818117) | Free-energy-driven diffusion, extraction and partial dissolution |
| Divergence-free mixtures | Jiang et al. (2020) · [A Divergence-Free Mixture Model for Multiphase Fluids](https://doi.org/10.1111/cgf.14102) | Phase transport and a divergence-free mixture constraint |
| Multicomponent phase fields | Li et al. (2024) · [Kinetic Simulation of Turbulent Multifluid Flows](https://www.geometry.caltech.edu/pubs/LWD24.pdf) | Unified phase fields for miscible, partially miscible and immiscible fluids |
| Adaptive gas–liquid interfaces | Braun et al. (2025) · [Adaptive Phase-Field-FLIP](https://ge.in.tum.de/publications/very-large-scale-two-phase-flip/ "Adaptive Phase-Field-FLIP for Very Large Scale Two-Phase Fluid Simulation") | Combine phase fields and FLIP to adapt resolution in large two-phase flows |
| Stratified and dispersed phases | Wretborn et al. (2026) · [A Unified Multi-Scale Method for Simulating Two-Phase Immiscible Flows](https://alexey.stomakhin.com/research/unifluids.html) | Combine two-fluid equations on a shared grid with particle phase fractions to bridge resolved interfaces and subgrid dispersions |
| Two-phase gas-kinetic schemes | Wu, Bai, Liu (2026) · [An Extended Full GKS Formulation for High-Efficiency and Low-Memory Two-Phase Flow Simulation](https://faculty.sist.shanghaitech.edu.cn/faculty/liuxp/projects/gks-two-phase/gks-two-phase.html) | Extend gas-kinetic schemes to transport two-phase interfaces while controlling memory cost |

**See also**  [Multiphase flow and interface forces](coupling.md#multiphase-flow-and-surface-tension) · [SPH pressure and incompressibility](sph.md#pressure-and-incompressibility) · [Bubbles, foam and whitewater](#bubbles-foam-and-whitewater)

**Researchers**  [Bo Ren](people.md#p-ren-bo) · [Ming C. Lin](people.md#p-lin-ming) · [Nils Thuerey](people.md#p-thuerey-nils) · [Chenfeng Li](people.md#p-li-chenfeng) · [Matthias Teschner](people.md#p-teschner-matthias) · [Christopher Batty](people.md#p-batty-christopher) · [Alexey Stomakhin](people.md#p-stomakhin-alexey)

### Phase change and heat transport

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Melting | Carlson et al. (2002) · [Melting and Flowing](https://faculty.cc.gatech.edu/~turk/melting/melting.html) | Temperature-dependent viscosity and flow after melting |
| Non-Newtonian fluids | Paiva et al. (2006) · [Particle-Based Non-Newtonian Fluid Animation for Melting Objects](https://doi.org/10.1109/sibgrapi.2006.33) | Model melting and flow using particle rheology |
| Boiling | Mihalef et al. (2006) · [Physics-Based Boiling Simulation](https://www.math.fsu.edu/~sussman/sca2006boil.pdf) | Wall nucleation, heat transport, vapor bubble growth and departure |
| Solid–liquid transitions | Stomakhin et al. (2014) · [Augmented MPM](https://disneyanimation.com/publications/augmented-mpm-for-phase-change-and-varied-materials/ "Augmented MPM for phase-change and varied materials") | Grid heat diffusion, latent heat and phase-dependent material response |
| Evaporation and condensation | Hochstetter, Kolb (2017) · [Evaporation and Condensation of SPH-Based Fluids](https://doi.org/10.1145/3099564.3099580) | Mass and heat exchange between liquid and gas |

**See also**  [Thermal and material coupling](coupling.md#multiphysics-coupling-and-phase-change) · [Clouds and the atmosphere](#clouds-and-the-atmosphere) · [Smoke and combustion](#smoke-and-combustion)

### Viscosity and non-Newtonian fluids

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Free-surface viscosity | Batty, Bridson (2008) · [Accurate Viscous Free Surfaces](https://www.cs.ubc.ca/labs/imager/tr/2008/Batty_ViscousFluids/) | Stress boundary conditions, buckling and coiling in highly viscous flows |
| Implicit viscosity | Takahashi et al. (2015) · [Implicit Formulation for SPH-Based Viscous Fluids](https://gamma.cs.unc.edu/ViscousSPH/ViscousSPH.pdf) | Implicit viscous solve for particle velocities |
| Pressure and viscosity | Larionov et al. (2017) · [Variational Stokes](https://doi.org/10.1145/3072959.3073628 "Variational stokes: a unified pressure-viscosity solver for accurate viscous liquids") | Solve pressure, viscosity and free-surface stress conditions together |
| Multigrid | Aanjaneya et al. (2019) · [An Efficient Geometric Multigrid Solver for Viscous Liquids](https://cs.uwaterloo.ca/~c2batty/papers/Aanjaneya2019/Aanjaneya2019.pdf) | Local block smoothing and multigrid for coupled velocity components |
| Grid viscoelasticity | Goktekin et al. (2004) · [A Method for Animating Viscoelastic Fluids](https://doi.org/10.1145/1186562.1015746) | Advect elastic strain and construct restoring forces |
| Particle viscoelasticity | Clavet et al. (2005) · [Particle-Based Viscoelastic Fluid Simulation](https://diglib.eg.org/server/api/core/bitstreams/fbe12062-dca1-427c-ba8a-ec78222cec40/content) | Double-density relaxation, particle springs and plastic updates |
| Shear-dependent rheology | Yue et al. (2015) · [Continuum Foam](https://doi.org/10.1145/2751541 "Continuum Foam: A Material Point Method for Shear-Dependent Flows") | Model dense microbubble flow with a continuum constitutive law |
| Conformation tensor | Barreiro et al. (2017) · [Conformation Constraints](https://doi.org/10.1145/3130800.3130854 "Conformation constraints for efficient viscoelastic fluid simulation") | Constrain conformation to evolve viscoelastic stresses |
| Lower-dimensional non-Newtonian flows | Zhu et al. (2015) · [Codimensional Non-Newtonian Fluids](https://doi.org/10.1145/2766981) | Discretize non-Newtonian threads and sheets on simplicial complexes |

**See also**  [Viscous SPH](sph.md#viscosity-and-vorticity) · [Stress and constitutive laws](models.md#motion-and-materials) · [Filaments, sheets and liquid films](#filaments-sheets-and-liquid-films)

**Researchers**  [Mridul Aanjaneya](people.md#p-aanjaneya-mridul) · [Adam Bargteil](people.md#p-bargteil-adam) · [Christopher Batty](people.md#p-batty-christopher) · [Xiaowei He](people.md#p-he-xiaowei) · [Sheng Li (Li Sheng)](people.md#p-li-sheng) · [Afonso Paiva](people.md#p-paiva-afonso) · [Tetsuya Takahashi](people.md#p-takahashi-tetsuya) · [Etienne Vouga](people.md#p-vouga-etienne) · [Egor Larionov](people.md#p-larionov-egor)

### Ferrofluids

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Magnetic fields and free surfaces | Huang et al. (2019) · [Large-Scale Simulation of Ferrofluids](https://doi.org/10.1145/3306346.3322973 "On the accurate large-scale simulation of ferrofluids") | Magnetization, magnetic fields and free-surface deformation |
| Implicit interfaces | Ni et al. (2020) · [A Level-Set Method for Magnetic Substance Simulation](https://doi.org/10.1145/3386569.3392445) | Level sets and magnetic force evaluation |
| Boundary solvers | Huang, Michels (2020) · [Surface-Only Ferrofluids](https://doi.org/10.1145/3414685.3417799) | Recover magnetic fields and surface motion from boundary unknowns |
| Current loop model | Shao et al. (2023) · [A Current Loop Model for the Fast Simulation of Ferrofluids](https://doi.org/10.1109/tvcg.2022.3211414) | Compute magnetic interactions with equivalent current loops |

### Filaments, sheets and liquid films

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Viscous threads | Bergou et al. (2010) · [Discrete Viscous Threads](https://www.cs.columbia.edu/cg/threads/) | Centerlines, cross sections, stretching, bending and twisting |
| Viscous sheets | Batty et al. (2012) · [Discrete Viscous Sheets](https://doi.org/10.1145/2185520.2185609) | In-plane flow, thickness and viscous bending |
| Soap films and foam | Da et al. (2015) · [Double Bubbles Sans Toil and Trouble](https://www.cs.columbia.edu/cg/doublebubbles/ "Double bubbles sans toil and trouble: discrete circulation-preserving vortex sheets for soap films and foams") | Advance tension-driven film networks using circulation-preserving discrete vortex sheets |
| Surface-bound films | Vantzos et al. (2017) · [Functional Thin Films on Surfaces](https://doi.org/10.1109/tvcg.2016.2605083) | Film thickness evolution and tangential transport on surfaces |
| Free films | Ishida et al. (2020) · [A Model for Soap Film Dynamics with Evolving Thickness](https://doi.org/10.1145/3386569.3392405) | Couple film motion and thickness changes |
| Surfactants | Huang et al. (2020) · [Chemomechanical Simulation of Soap Film Flow on Spherical Bubbles](https://doi.org/10.1145/3386569.3392094) | Chemical transport and surface tension variations on spherical bubble films |
| Particle films | Wang et al. (2021) · [Thin-Film Smoothed Particle Hydrodynamics Fluid](https://doi.org/10.1145/3450626.3459864) | Represent film deformation and tangential flow with particles |
| Watercolor films | Herson et al. (2026) · [Dripping Thin Films for Real-time Digital Painting](https://doi.org/10.1111/cgf.70416) | Simulate pigment flow and dripping in a reparameterized film model |

**See also**  [Rods and hair](cloth.md#rods-and-hair) · [Thin shells](cloth.md#cloth-and-thin-shells) · [Surface tension and wetting](#surface-tension-and-wetting) · [Bubbles, foam and whitewater](#bubbles-foam-and-whitewater)

**Researchers**  [Eitan Grinspun](people.md#p-grinspun-eitan) · [Etienne Vouga](people.md#p-vouga-etienne) · [Max Wardetzky](people.md#p-wardetzky-max) · [Christopher Batty](people.md#p-batty-christopher) · [Chris Wojtan](people.md#p-wojtan-chris)

### Surface flows

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Triangle meshes | Shi, Yu (2004) · [Inviscid and Incompressible Fluid Simulation on Triangle Meshes](https://i.cs.hku.hk/~yzyu/publication/fstm.pdf) | Local parameterizations, transport across triangles and surface incompressibility |
| Operator representation | Azencot et al. (2014) · [Functional Fluids on Surfaces](https://ddg.num.math.uni-goettingen.de/pdf/ff-surf.pdf) | Represent tangent fields as differential operators on scalar functions |
| Spherical flows | Hill, Henderson (2016) · [Efficient Fluid Simulation on the Surface of a Sphere](https://doi.org/10.1145/2879177) | Velocity transport and incompressibility on spheres |
| Topological degrees of freedom | Abt et al. (2026) · [Adaptive Fluid Cohomology on Surfaces](https://arxiv.org/abs/2607.12001) | Adaptive spacetime discretization and harmonic components on multiply connected surfaces |
| Surface point vortices | Veerkhare, Yin, Chern (2026) · [Divisor Dynamics for Surface Fluid Simulation](https://rudresh.net/publications/divisor-dynamics/) | Evolve point vortices and harmonic components together on surfaces of arbitrary topology |

**Researchers**  [Mirela Ben-Chen](people.md#p-ben-chen-mirela) · [Yizhou Yu](people.md#p-yu-yizhou) · [Max Wardetzky](people.md#p-wardetzky-max) · [Albert Chern](people.md#p-chern-albert)

## Fluids coupled to other media

### Fluid–structure interaction

| Coupling scenario | Fluid side | Solid side |
| --- | --- | --- |
| Prescribed wall motion | Normal flux, slip or no slip | Prescribed position and velocity |
| Two-way rigid body coupling | Pressure and viscous stress | Net force, torque and rigid body velocity |
| Deformables and shells | Interface velocity, pressure and shear on each side of a shell | Deformation, elasticity and inertia |
| Wetting and permeation | Contact lines and interfacial mass flux | Liquid content, capillarity and drag |

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Thin shells | Guendelman et al. (2005) · [Coupling Water and Smoke to Thin Deformable and Rigid Shells](https://graphics.stanford.edu/papers/thin_shells_fluid_coupling-sig05/) | Discretize fluid forces on each side separately to prevent leakage through shells |
| Variational projection | Batty et al. (2007) · [A Fast Variational Framework for Accurate Solid-Fluid Coupling](https://www.cs.ubc.ca/labs/imager/tr/2007/Batty_VariationalFluids/) | Couple incompressibility, wall motion and pressure forces |
| Rigid and deformable solids | Robinson-Mosher et al. (2008) · [Two-Way Coupling of Fluids to Rigid and Deformable Solids and Shells](https://physbam.stanford.edu/papers/stanford2008-01.pdf) | Solve jointly for fluid pressure and solid velocity increments |
| Particle rigid bodies | Akinci et al. (2012) · [Versatile Rigid-Fluid Coupling for Incompressible SPH](https://doi.org/10.1145/2185520.2185558) | Boundary particle volume weights and two-way momentum exchange |
| Cut cells | Zarifi, Batty (2017) · [A Positive-Definite Cut-Cell Method](https://doi.org/10.1145/3099564.3099572 "A positive-definite cut-cell method for strong two-way coupling between fluids and deformable bodies") | Strong coupling of fluids and deformables through a positive definite system |
| Pressure, viscosity and contact | Takahashi, Batty (2020) · [Monolith](https://doi.org/10.1145/3414685.3417798 "Monolith: a monolithic pressure-viscosity-contact solver for strong two-way rigid-rigid rigid-fluid coupling") | Unify fluid–solid coupling with multibody contact |
| Large-deformation solids | Fang et al. (2020) · [IQ-MPM](https://doi.org/10.1145/3386569.3392438 "IQ-MPM: an interface quadrature material point method for non-sticky strongly two-way coupled nonlinear solids and fluids") | Interface quadrature and two-way coupling to nonlinear elastic solids |

**Topics**  [Partitioned and monolithic solvers](coupling.md#coupling-strategies) · [Boundary conditions and exchange](coupling.md#boundary-conditions-and-exchange) · [Rigid and articulated bodies](rigid.md) · [Deformables](solids.md) · [Contact and friction](contact.md)

**Researchers**  [Tamar Shinar](people.md#p-shinar-tamar) · [Christopher Batty](people.md#p-batty-christopher) · [Ron Fedkiw](people.md#p-fedkiw-ron) · [Jan Bender](people.md#p-bender-jan) · [Tetsuya Takahashi](people.md#p-takahashi-tetsuya)

### Hair, fabric and porous media

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Permeation and wetting | Patkar, Chaudhuri (2013) · [Wetting of Porous Solids](https://doi.org/10.1109/tvcg.2013.8) | Surface liquids and absorption into porous materials |
| Wet hair | Fei et al. (2017) · [A Multi-Scale Model for Simulating Liquid-Hair Interactions](https://www.cs.columbia.edu/cg/liquidhair/index.html) | Bulk liquid, films on hair strands, capillarity and dripping |
| Wet textiles | Fei et al. (2018) · [A Multi-Scale Model for Simulating Liquid-Fabric Interactions](https://doi.org/10.1145/3197517.3201392) | Pore pressure, liquid migration, buoyancy and drag in fabric |
| Viscous liquids and bristles | Fei et al. (2019) · [Coupling Strands with Shear-Dependent Liquid](https://doi.org/10.1145/3355089.3356532 "A multi-scale model for coupling strands with shear-dependent liquid") | Effects of films and shear-dependent viscosity on slender rod motion |
| Saturated and unsaturated soils | Tampubolon et al. (2017) · [Multi-Species Simulation of Porous Sand and Water Mixtures](https://doi.org/10.1145/3072959.3073651) | Multicomponent continua, pore water and the soil skeleton |
| Suspended sediment and deposition | Gao et al. (2018) · [Animating Fluid Sediment Mixture in Particle-Laden Flows](https://doi.org/10.1145/3197517.3201309) | Locally averaged fluid equations, material point transport and phase interactions |
| Three-phase media | Xiao et al. (2026) · [Volume-Preserving LBM-MPM Coupling](https://s2026.conference-schedule.org/presentation/?id=papers_297&sess=sess108) | Phase volumes of air, water and sand and changes in water content |

**Topics**  [Fabric](cloth.md#yarn-and-textiles) · [Hair](cloth.md#rods-and-hair) · [Granular materials](mpm.md#sand-snow-and-granular-materials) · [Erosion and deposition](terrain.md#landform-evolution) · [Coupling tests](coupling.md#coupling-tests)

**Implementation**  [libWetHair](https://github.com/raymondyfei/libWetHair) · [libWetCloth](https://github.com/raymondyfei/libwetcloth)

**Researchers**  [Raymond Yun Fei](people.md#p-fei-yun) · [Eitan Grinspun](people.md#p-grinspun-eitan) · [Chenfanfu Jiang](people.md#p-jiang-chenfanfu)

## Control, observations and data-driven methods

### Motion control and editing

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Keyframe control | Treuille et al. (2003) · [Keyframe Control of Smoke Simulations](https://grail.cs.washington.edu/projects/smokeControl/) | Infer time-varying external forces from target smoke densities |
| Target shapes | Fattal, Lischinski (2004) · [Target-Driven Smoke Animation](https://doi.org/10.1145/1015706.1015743) | Attraction to a target and density gathering |
| Preserving detail | Thürey et al. (2009) · [Detail-Preserving Fluid Control](https://doi.org/10.1016/j.gmod.2008.12.007) | Control particles guide large-scale motion while retaining local flow detail |
| Local editing | Pan et al. (2013) · [Interactive Localized Liquid Motion Editing](https://doi.org/10.1145/2508363.2508429) | Specify local motion in an existing liquid animation |
| Blending liquid animations | Raveendran et al. (2014) · [Blending Liquids](https://doi.org/10.1145/2601097.2601126) | Match two liquid motions and construct intermediate states |
| Spacetime control | Pan, Manocha (2017) · [Efficient Solver for Spacetime Control of Smoke](https://doi.org/10.1145/3016963) | Solve for dense control forces subject to multiple keyframes |
| Guidance and constraints | Inglis et al. (2017) · [Primal-Dual Optimization for Fluids](https://doi.org/10.1111/cgf.13084) | Use primal–dual iterations for target velocities and physical constraints |
| Flow interpolation | Sato et al. (2018) · [Editing Fluid Animation Using Flow Interpolation](https://doi.org/10.1145/3213771) | Reuse flow clips and edit local motion |
| Frequency-domain guidance | Forootaninia, Narain (2020) · [Frequency-Domain Smoke Guiding](https://doi.org/10.1145/3414685.3417842) | Retain guidance and fine motion in different spatial frequency bands |
| Wavelet guidance | Lyu et al. (2024) · [Fast Wavelet-Domain Smoke Guiding](https://diglib.eg.org/server/api/core/bitstreams/30ddf509-7ae8-41d4-808e-94a3245d3142/content) | Replace or blend velocity wavelet coefficients by scale |
| Interactive brushes | D. James, E. James (2026) · [Mixwell](https://dougjam.github.io/mixwell-2026/) | Construct composable fluid mixing brushes from analytic 2D potential flows |

**See also**  [Control and design](inverse.md#control-design-and-inverse-problems) · [Reduced and spectral models](#reduced-and-spectral-models) · [Smoke and combustion](#smoke-and-combustion)

**Researchers**  [Zoran Popović](people.md#p-popovic-zoran) · [Rahul Narain](people.md#p-narain-rahul) · [Zherong Pan](people.md#p-pan-zherong) · [Dinesh Manocha](people.md#p-manocha-dinesh) · [Enhua Wu](people.md#p-wu-enhua)

### Differentiable fluids and optimization

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Adjoints | McNamara et al. (2004) · [Fluid Control Using the Adjoint Method](https://grail.cs.washington.edu/wp-content/uploads/2015/08/mcnamara-2004-fcu.pdf) | Accumulate objective gradients with respect to controls backward along the trajectory |
| Automatic differentiation | Hu et al. (2020) · [DiffTaichi](https://yuanming.taichi.graphics/publication/2020-difftaichi/) | Generate reverse computations for physics programs including fluid simulators |
| Object manipulation | Xian et al. (2023) · [FluidLab](https://fluidlab2023.github.io/) | Differentiable fluid manipulation environments and trajectory optimization tasks |
| Reduced control | Chen et al. (2024) · [Fluid Control with Laplacian Eigenfunctions](https://doi.org/10.1145/3641519.3657468) | Optimize controls in a velocity space spanned by Laplacian eigenfunctions |
| Local spacetime windows | Chen et al. (2026) · [Fluid Control with Localized Spacetime Windows](https://arxiv.org/abs/2511.15189) | Limit the control region and interval and parameterize forces on a separate coarse grid |
| Particle operators | Winchenbach, Thuerey (2026) · [diffSPH](https://doi.org/10.1016/j.jcp.2026.114769 "diffSPH: Differentiable smoothed particle hydrodynamics for hybrid machine learning solutions in fluid mechanics") | Differentiable SPH discretization and hybrid learning |
| Flow map gradients | Quan et al. (2026) · [DiffSurFlow](https://doi.org/10.1145/3811337 "DiffSurFlow: Efficient and Robust Differentiable Fluid Optimization via Surrogate Strategy on Flow Map") | Propagate surrogate gradients along flow maps to reduce higher-order reverse computations |

**Implementation**  [DiffTaichi](https://github.com/taichi-dev/difftaichi) · [ΦFlow](https://github.com/tum-pbs/PhiFlow) · [diffSPH](https://github.com/tum-pbs/diffSPH) · [DiffSurFlow](https://github.com/illusionarydream/DiffSurFlow) · [Gradient checks](inverse.md#gradient-checks)

**Researchers**  [Yuanming Hu](people.md#p-hu-yuanming) · [David I. W. Levin](people.md#p-levin-david) · [Timothy Langlois](people.md#p-langlois-timothy) · [Nils Thuerey](people.md#p-thuerey-nils) · [Rene Winchenbach](people.md#p-winchenbach-rene) · [Xubo Yang](people.md#p-yang-xubo)

### Reconstruction and parameter identification

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Stereo video | Wang et al. (2009) · [Physically Guided Liquid Surface Modeling from Videos](https://faculty.cc.gatech.edu/~turk/my_papers/liquid_from_video.pdf) | Recover surface geometry using image correspondences and dynamics constraints |
| Multiview tomography | Gregson et al. (2012) · [Stochastic Tomography](https://www.cs.ubc.ca/labs/imager/tr/2012/StochasticTomography/) | Recover 3D concentration fields of mixing liquids from multiple cameras |
| Monocular smoke | Eckert et al. (2018) · [Coupled Fluid Density and Motion from Single Views](https://doi.org/10.1111/cgf.13511) | Jointly estimate 3D density and motion |
| Viscosity parameters | Takahashi, Lin (2019) · [Video-Guided Real-to-Virtual Parameter Transfer for Viscous Fluids](https://doi.org/10.1145/3355089.3356551) | Identify viscous fluid parameters from real video |
| Global transport | Franz et al. (2021) · [Global Transport for Fluid Reconstruction](https://ge.in.tum.de/publications/2021-franz-globtrans/) | Reconstruct volumes using interframe transport consistency and learned priors |
| Physics-informed neural fields | Chu et al. (2022) · [Physics Informed Neural Fields for Smoke Reconstruction with Sparse Data](https://rachelcmy.github.io/pinf_smoke/data/paper.pdf) | Recover continuous density and velocity fields from sparse cameras |

**See also**  [Observation models](inverse.md#parameterization-and-observations) · [Parameter identification and validation](inverse.md#identification-and-validation) · [Reconstruction and control](learning.md#reconstruction-and-control) · [Volume data and images](#volume-data-and-images)

**Researchers**  [Mengyu Chu](people.md#p-chu-mengyu) · [Huamin Wang](people.md#p-wang-huamin) · [Tetsuya Takahashi](people.md#p-takahashi-tetsuya) · [Ming C. Lin](people.md#p-lin-ming) · [Nils Thuerey](people.md#p-thuerey-nils)

### Learned solvers and detail synthesis

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Pressure approximation | Tompson et al. (2017) · [Accelerating Eulerian Fluid Simulation with Convolutional Networks](https://proceedings.mlr.press/v70/tompson17a.html) | Estimate pressure corrections from velocity divergence and geometry |
| Volume super-resolution | Xie et al. (2018) · [tempoGAN](https://doi.org/10.1145/3197517.3201304 "tempoGAN: a temporally coherent, volumetric GAN for super-resolution fluid flow") | Generate high-resolution smoke using temporal discriminators and transport constraints |
| Parametric generation | Kim et al. (2019) · [Deep Fluids](https://ge.in.tum.de/2018/06/07/new-paper-online-deep-fluids-a-generative-network-for-parameterized-fluid-simulations/ "Deep Fluids: A Generative Network for Parameterized Fluid Simulations") | Synthesize velocity fields from scene and control parameters |
| Latent evolution | Wiewel et al. (2019) · [Latent Space Physics](https://doi.org/10.1111/cgf.13620 "Latent Space Physics: Towards Learning the Temporal Evolution of Fluid Flow") | Compress fluid states and predict their evolution in latent space |
| Particle graph networks | Sanchez-Gonzalez et al. (2020) · [Learning to Simulate Complex Physics with Graph Networks](https://proceedings.mlr.press/v119/sanchez-gonzalez20a.html) | Pass messages on neighborhood graphs to predict particle dynamics |
| Continuous convolution | Ummenhofer et al. (2020) · [Lagrangian Fluid Simulation with Continuous Convolutions](https://github.com/isl-org/DeepLagrangianFluids) | Convolve irregular neighborhoods to predict fluid particle updates |
| Iterative correction | Um et al. (2020) · [Solver-in-the-Loop](https://arxiv.org/abs/2007.00016) | Insert learned corrections into a numerical solver and unroll multiple steps during training |
| Neural operators | Li et al. (2021) · [Fourier Neural Operator](https://openreview.net/forum?id=c8P9NQVtmnO) | Parameterize kernels in frequency space and learn the Navier–Stokes solution operator |
| Particle upsampling | Roy et al. (2021) · [Neural UpFlow](https://doi.org/10.1145/3480147 "Neural UpFlow: A Scene Flow Learning Approach to Increase the Apparent Resolution of Particle-Based Liquids") | Learn scene flow to increase the apparent resolution of liquid animations |
| Neural fields and projection | Jain et al. (2024) · [Neural Monte Carlo Fluid Simulation](https://pranav-jain.github.io/projects/nmcfs/index.html) | Neural velocity fields, geometric boundaries and Monte Carlo fluid solvers |
| Video detail synthesis | Chen et al. (2026) · [Fluid Composer: Fluid Detail Composition and Rendering Using Video Diffusion Models](https://doi.org/10.1111/cgf.70300) | Use coarse flow to guide conditional diffusion of fluid detail and appearance |

**Groups**  [AI4Science · Caltech](people.md#g-caltech-ai)

**See also**  [State representation and evolution](learning.md#state-representation-and-evolution) · [Hybrid solvers](learning.md#hybrid-solvers) · [Model evaluation](learning.md#model-evaluation) · [Data and benchmarks](#data-and-benchmarks)

**Researchers**  [Kiwon Um](people.md#p-um-kiwon) · [Mengyu Chu](people.md#p-chu-mengyu) · [Nils Thuerey](people.md#p-thuerey-nils) · [Toshiya Hachisuka](people.md#p-hachisuka-toshiya) · [Anima Anandkumar](people.md#p-anandkumar-anima) · [Zongyi Li](people.md#p-li-zongyi) · [Alvaro Sanchez-Gonzalez](people.md#p-sanchez-gonzalez-alvaro) · [Benjamin Ummenhofer](people.md#p-ummenhofer-benjamin)

## Scalability and validation

### Adaptive and parallel computation

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Adaptive grids | Losasso et al. (2004) · [Simulating Water and Smoke with an Octree Data Structure](https://physbam.stanford.edu/papers/stanford2004-02.pdf) | Refine interfaces and local flow regions with octrees |
| Particle resolution | Adams et al. (2007) · [Adaptively Sampled Particle Fluids](https://doi.org/10.1145/1276377.1276437) | Split and merge particles according to local detail |
| Sparse paging | Setaluri et al. (2014) · [SPGrid](https://doi.org/10.1145/2661229.2661269 "SPGrid: a sparse paged grid structure applied to adaptive smoke simulation") | Use sparse paged grids for high-resolution smoke and multilevel operations |
| Continuous particle sizing | Winchenbach et al. (2017) · [Infinite Continuous Adaptivity for Incompressible SPH](https://doi.org/10.1145/3072959.3073713) | Vary particle sizes continuously and update neighborhoods |
| Parallel pressure solvers | Chu et al. (2017) · [A Schur Complement Preconditioner](https://doi.org/10.1145/3092818 "A Schur Complement Preconditioner for Scalable Parallel Fluid Simulation") | Domain decomposition, subdomain interfaces and parallel Poisson preconditioning |
| Sparse GPU grids | Wu et al. (2018) · [Fast Fluid Simulations with Sparse Volumes on the GPU](https://doi.org/10.1111/cgf.13350) | FLIP simulation on sparse hierarchical voxels |
| Distributed simulation | Mashayekhi et al. (2018) · [Distributing Eulerian and Hybrid Fluid Simulations in the Cloud](https://doi.org/10.1145/3173551 "Automatically Distributing Eulerian and Hybrid Fluid Simulations in the Cloud") | Partition grid and particle tasks across nodes and exchange subdomain boundary data |
| Asynchronous stepping | Koike et al. (2020) · [Asynchronous Eulerian Liquid Simulation](https://doi.org/10.1111/cgf.13907) | Advance grid regions with local time steps |
| Surface adaptivity | Ando, Batty (2020) · [A Practical Octree Liquid Simulator](https://doi.org/10.1145/3386569.3392460 "A practical octree liquid simulator with adaptive surface resolution") | Control local grid resolution according to surface detail |
| Particle storage | Winchenbach, Kolb (2020) · [Multi-Level Memory Structures for SPH](https://doi.org/10.1111/cgf.14090 "Multi‐Level Memory Structures for Simulating and Rendering Smoothed Particle Hydrodynamics") | Store, query neighbors and render multiresolution particles |
| Adaptive tall cells | Narita, Kanai (2026) · [Adaptive Optical Layers: Efficient Tall Cell Grids for Liquid Simulation](https://doi.org/10.1111/cgf.70357) | Vary the depth of the fine grid layer with the surface and merge cells vertically away from the interface |

**Topics**  [Sparse solvers and preconditioning](solvers.md#linear-systems-and-preconditioning) · [Domain decomposition](solvers.md#multilevel-solvers-and-domain-decomposition) · [Parallel architectures](solvers.md#computer-architecture) · [Tools](software.md#linear-algebra-and-parallel-tools)

**Researchers**  [Ryoichi Ando](people.md#p-ando-ryoichi) · [Eftychios Sifakis](people.md#p-sifakis-eftychios) · [Rene Winchenbach](people.md#p-winchenbach-rene) · [Andreas Kolb](people.md#p-kolb-andreas) · [Ken Museth](people.md#p-museth-ken)

### Reduced and spectral models

| Topic | Selected work | Key ideas |
| --- | --- | --- |
| Snapshot subspaces | Treuille et al. (2006) · [Model Reduction for Real-Time Fluids](https://doi.org/10.1145/1141911.1141962) | Build a low-dimensional velocity basis from full flow snapshots |
| Eigenfunctions | De Witt et al. (2012) · [Fluid Simulation Using Laplacian Eigenfunctions](https://doi.org/10.1145/2077341.2077351) | Discretize nonlinear advection in a divergence-free eigenbasis |
| Resimulation | Kim, Delaney (2013) · [Subspace Fluid Re-Simulation](https://doi.org/10.1145/2461912.2461987) | Reuse a reference simulation subspace and edit dynamics |
| Geometric reduction | Liu et al. (2015) · [Model-Reduced Variational Fluid Simulation](https://doi.org/10.1145/2816795.2818130) | Variational integration with reduced velocity representations |
| Scalable spectral methods | Cui et al. (2018) · [Scalable Laplacian Eigenfluids](https://doi.org/10.1145/3197517.3201352) | Exploit modal interaction structure to reduce memory and computation |
| Radial domains | Cui et al. (2021) · [Spiral-Spectral Fluid Simulation](https://doi.org/10.1145/3478513.3480536) | Represent flows in disks and balls using helical spectral bases |

**See also**  [Model reduction and adaptivity](solvers.md#model-reduction-and-adaptivity) · [Differentiable fluids and optimization](#differentiable-fluids-and-optimization) · [Latent spaces and rollouts](learning.md#representations-reduction-and-rollouts)

### Data and benchmarks

| Data or test | Source | Quantities to compare |
| --- | --- | --- |
| [SPHERIC Test 02](https://www.spheric-sph.org/tests/test-02) | 3D dam-break experiment, geometry and measurements | Free-surface evolution, water level and pressure at probes |
| [PySPH 3D dam break](https://github.com/pypr/pysph/blob/main/pysph/examples/dam_break_3d.py) | Simulation script | Particle spacing, boundary layout and front position |
| [ScalarFlow](https://ge.in.tum.de/publications/2019-scalarflow-eckert/) · [Paper](https://arxiv.org/abs/2011.10284) | Multiview capture and volumetric reconstruction of real smoke plumes | Images, reconstructed density and estimated velocity |
| [PDEBench](https://github.com/pdebench/PDEBench) · [Data](https://doi.org/10.18419/darus-2986) | Numerical solutions of multiple PDE families | Per-step errors, spectral errors and conserved quantities |
| [FluidLab](https://fluidlab2023.github.io/) | Fluid manipulation and trajectory optimization environment | Task objectives, optimization iterations and compute budget |
| [Perceptual Evaluation of Liquid Simulation Methods](https://www.cs.cit.tum.de/fileadmin/w00cfj/cg/Research/Publications/2017/um2017sig.pdf) | Perceptual experiments on simulated liquids | Observer judgments and numerical metrics |

<a name="error-diagnosis"></a>
<a name="comparison-tests"></a>

### Numerical checks

| Problem | Test and controls | Measurements |
| --- | --- | --- |
| Advection | Periodic translation or one full rotation at fixed initial scalar field and grid | Field error and changes in peak and integral on returning to the initial position |
| Particle–grid transfers | Repeat P2G and G2P at fixed particle positions without forcing, advection or projection | Linear and angular momentum, kinetic energy and affine reproduction error |
| Pressure projection | Prescribe intermediate velocity, wall flux and linear solver tolerance | Pressure residual, projected divergence and normal flux error |
| SPH incompressibility | Hydrostatic column and dam break with fixed particle spacing and kernel radius | Relative density error of interior particles, velocity divergence and pressure iterations |
| Free surfaces | Periodic deformation and reversal at fixed interface resolution | Volume drift, interface location error and sheet connectivity |
| Surface tension | Stationary spherical drop of radius R in 3D with constant surface tension σ | Deviation of the pressure jump from 2σ/R and spurious speed |
| Viscosity | Planar Couette and Poiseuille flows | Steady velocity profile error against the analytic solution |
| Vorticity and energy | Periodic 2D Taylor–Green vortex and interacting vortex rings | Kinetic energy decay, circulation and integrated squared vorticity |
| Wave propagation | Prescribe wavelength, water depth and boundaries. Measure by frequency band. | Phase and group speeds, reflection and amplitude decay |
| Two-way fluid–solid interaction | Moving rigid body in a closed system with external impulses accounted for | Interface velocity mismatch, momentum balance and liquid penetration |
| Learning and inference | Unseen boundaries, resolution transfer, multistep rollouts and held-out views | Field error, long-term drift, image error and directional derivative checks |
| Computational cost | Match simulated duration, hardware and accuracy targets | Wall time, peak memory, iterations and active degrees of freedom |

**See also**  [Error decomposition](models.md#error-decomposition) · [Convergence and stopping criteria](solvers.md#convergence-and-stopping-criteria) · [Numerical correctness and perception](models.md#numerical-correctness-and-perception) · [Reproduction log](guide.md#reproduction-log)

## Literature and implementations

<a name="reading-paths"></a>

### Books and surveys

| Authors | Title | Publication |
| --- | --- | --- |
| Bridson | [Fluid Simulation for Computer Graphics](https://www.routledge.com/Fluid-Simulation-for-Computer-Graphics-Second-Edition/Bridson/p/book/9781482232837) | 2nd edition, CRC Press |
| Stam | [The Art of Fluid Animation](https://www.routledge.com/The-Art-of-Fluid-Animation/Stam/p/book/9781498700207) · [Chinese edition](https://book.douban.com/subject/30269335/) | CRC Press |
| Kim | [Fluid Engine Development](https://www.routledge.com/Fluid-Engine-Development/Kim/p/book/9781498719926) · [Companion notes](https://fluidenginedevelopment.org/documentation/) · [Chinese edition](https://www.aijiaocai.com/textbook/details?textbook_id=8968904) | CRC Press |

| Authors | Surveys | Journals and conferences |
| --- | --- | --- |
| Wang et al. | [Physics-Based Fluid Simulation in Computer Graphics: Survey, Research Trends, and Challenges](https://doi.org/10.1007/s41095-023-0368-y) · [Full text](https://eprints.bournemouth.ac.uk/39854/7/s41095-023-0368-y.pdf) | Computational Visual Media, 2024 |
| Darles et al. | [A Survey of Ocean Simulation and Rendering Techniques in Computer Graphics](https://diglib.eg.org/items/13496d23-2351-443a-bbc9-f07c1510b574) | Computer Graphics Forum, 2011 |
| Ihmsen et al. | [SPH Fluids in Computer Graphics](https://cg.informatik.uni-freiburg.de/publications/2014_EG_SPH_STAR.pdf) | Eurographics STAR, 2014 |
| Koschier et al. | [A Survey on SPH Methods in Computer Graphics](https://animation.rwth-aachen.de/publication/0577/) | Computer Graphics Forum, 2022 |
| Ren et al. | [Visual Simulation of Multiple Fluids in Computer Graphics: A State-of-the-Art Report](https://cg.informatik.uni-freiburg.de/publications/2018_JCST_multipleFluids.pdf) | Journal of Computer Science and Technology, 2018 |
| Holz et al. | [Multiphysics Simulation Methods in Computer Graphics](https://doi.org/10.1111/cgf.70082) | Computer Graphics Forum, 2025 |
| Chen et al. | [Data-Driven Simulation in Fluids Animation: A Survey](https://doi.org/10.1016/j.vrih.2021.02.002) | Virtual Reality & Intelligent Hardware, 2021 |

### Courses and notes

| Course | Authors or institution | Resources |
| --- | --- | --- |
| Fluid Simulation for Computer Animation | Bridson, Müller-Fischer | [SIGGRAPH 2007 notes and examples](https://www.cs.ubc.ca/~rbridson/fluidsimulation/) |
| Smoothed Particle Hydrodynamics | Koschier, Bender, Solenthaler, Teschner | [SPH tutorial](https://sph-tutorial.physics-simulation.org/) · [Course examples](https://interactivecomputergraphics.github.io/SPH-Tutorial/) |
| The Material Point Method for Simulating Continuum Materials | Jiang et al. | [SIGGRAPH 2016 notes](https://alexey.stomakhin.com/research/siggraph2016_mpm.pdf) |
| Fluid Simulation with the Lattice Boltzmann Method | Li et al. | [SIGGRAPH 2026 course](https://s2026.conference-schedule.org/presentation/?id=gensub_311&sess=sess192) |
| Optimal Transport for Fluid Simulation: New and Old | Lévy, Plateau--Holleville | [SIGGRAPH 2026 course](https://s2026.conference-schedule.org/presentation/?id=gensub_373&sess=sess188) |
| Multiphysics Simulation Methods in Computer Graphics | Löschner et al. | [Eurographics course](https://multi.physics-simulation.org/) |
| Physics-Based Animation of Solids and Fluids | CMU | [15-769](https://www.cs.cmu.edu/~15769-f23/) · [15-763](https://www.cs.cmu.edu/~15763-s26/) |
| Introduction to Physics-Based Computer Animation (Chinese) | Huamin Wang | [GAMES103](https://games-cn.org/games103/) |
| Fluid Simulation in Computer Graphics (Chinese) | USTC summer courses | Bo Ren · [Multifluid simulation (Chinese)](https://www.bilibili.com/video/BV1Kf4y157WW?p=8) · Xiaopei Liu · [High-performance visual fluid computing (Chinese)](https://www.bilibili.com/video/BV1Kf4y157WW?p=9) |

### Open-source implementations

| Topic | Implementations and examples |
| --- | --- |
| Interactive experiments | [Eulerian smoke](https://matthias-research.github.io/pages/tenMinutePhysics/17-fluidSim.html) · [PIC / FLIP](https://matthias-research.github.io/pages/tenMinutePhysics/18-flip.html) · [Height-field water](https://matthias-research.github.io/pages/tenMinutePhysics/20-heightFieldWater.html) · [Flames](https://matthias-research.github.io/pages/tenMinutePhysics/21-fire.html) |
| Grid and hybrid simulation | [Mantaflow](https://github.com/thunil/mantaflow) · [Jet / Fluid Engine Dev](https://github.com/doyubkim/fluid-engine-dev) · [Shiokaze](https://github.com/ryichando/shiokaze) · [Bridson’s PCG solver](https://www.cs.ubc.ca/~rbridson/fluidsimulation/pcgsolver.tar.gz) |
| SPH | [SPlisHSPlasH](https://github.com/InteractiveComputerGraphics/SPlisHSPlasH) · [PySPH](https://github.com/pypr/pysph) · [diffSPH](https://github.com/tum-pbs/diffSPH) |
| Material points and coupling | [Taichi MPM](https://github.com/yuanming-hu/taichi_mpm) · [Ziran](https://github.com/penn-graphics-research/ziran2019) · [libWetHair](https://github.com/raymondyfei/libWetHair) · [libWetCloth](https://github.com/raymondyfei/libwetcloth) |
| Flow maps | [BiMocq²](https://github.com/ziyinq/Bimocq) · [NFM](https://github.com/yitongdeng-projects/neural_flow_maps_code) · [PFM](https://github.com/pfm-gatech/particle-flow-maps) · [VPFM](https://github.com/pfm-gatech/VPFM) · [LFM](https://github.com/yuchen-sun-cg/lfm) · [Cirrus](https://github.com/wang-mengdi/Cirrus) |
| Continuous representations | [Gaussian Fluids](https://github.com/xjr01/Gaussian-Fluids-Code) · [Deep Lagrangian Fluids](https://github.com/isl-org/DeepLagrangianFluids) |
| Differentiable and learned methods | [ΦFlow](https://github.com/tum-pbs/PhiFlow) · [DiffTaichi](https://github.com/taichi-dev/difftaichi) · [DiffSurFlow](https://github.com/illusionarydream/DiffSurFlow) · [PDEBench](https://github.com/pdebench/PDEBench) |
| Volume data | [OpenVDB and NanoVDB](https://www.openvdb.org/) · [OpenVDB source](https://github.com/AcademySoftwareFoundation/openvdb) |

[Phenomena index](#phenomena-index) · [Method index](#method-index) · [Courses and lectures](courses.md) · [Literature search](literature.md#conferences-journals-and-search) · [Software and tools](software.md#fluids-and-continua) · [Researchers and groups](people.md) · [Home](../../README_EN.md)
