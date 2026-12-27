# Material point methods and granular materials

[中文](../mpm.md) · [Home](../../README_EN.md) · [Research map](../../README_EN.md#research-map) · [Topic index](#topic-index) · [Books and surveys](#books-and-surveys) · [Courses and notes](#courses-and-notes) · [Open-source implementations](#open-source-implementations) · [Data and benchmarks](#data-and-benchmarks) · [Researchers and groups](people.md)

## Topic index

| Materials and problems | Models | Numerical methods |
| --- | --- | --- |
| Large deformations of continua | [Material point method (MPM)](#material-point-method-mpm) · [Viscoelasticity and multiphysics materials](#viscoelasticity-and-multiphysics-materials) | [Transfer and material errors](#transfer-and-material-errors) · [Quadrature and grid crossing](#quadrature-and-grid-crossing) · [Time integration and stability](#time-integration-and-stability) |
| Fibers, shells, and damage | [Contact and material separation](#contact-and-material-separation) · [Cracks and damage](#cracks-and-damage) | [Finite elements](solids.md#finite-element-method-fem) · [Cloth and thin shells](cloth.md#cloth-and-thin-shells) |
| Granular piles, silos, and sand columns | [Sand, snow and granular materials](#sand-snow-and-granular-materials) · [Discrete elements and grain contacts](#discrete-elements-and-grain-contacts) · [Dry sand and continuum rheology](#dry-sand-and-continuum-rheology) · [Elastoplasticity and yield criteria](#elastoplasticity-and-yield-criteria) | [Transitions between grains and continua](#transitions-between-grains-and-continua) · [Frictional contact](contact.md#collision-detection-and-contact-response) |
| Snow, mud, and wet sand | [Snow and avalanches](#snow-and-avalanches) · [Pore flow and wet grains](#pore-flow-and-wet-grains) | [Landform evolution](terrain.md#landform-evolution) · [Multiphysics coupling](coupling.md#multiphysics-coupling-and-phase-change) |
| Large-scale simulation and inverse problems | [Parallelism and adaptivity](#parallelism-and-adaptivity) · [Differentiable simulation and material identification](#differentiable-simulation-and-material-identification) | [Parallel computing](solvers.md#reduction-adaptivity-and-parallel-computing) · [Learned constitutive models](learning.md#materials-and-constitutive-laws) |

**Researchers**  [Gilles Daviet](people.md#p-daviet-gilles) · [Ming Gao](people.md#p-gao-ming) · [Yuanming Hu](people.md#p-hu-yuanming) · [David Hyde](people.md#p-hyde-david) · [Chenfanfu Jiang](people.md#p-jiang-chenfanfu) · [Craig Schroeder](people.md#p-schroeder-craig) · [Alexey Stomakhin](people.md#p-stomakhin-alexey) · [Joseph Teran](people.md#p-teran-joseph) · [Stephanie Wang](people.md#p-wang-stephanie) · [Yonghao Yue](people.md#p-yue-yonghao)

**Research groups**  [NVIDIA High-Fidelity Physics Research](people.md#g-nvidia)

## Material point method (MPM)

### Basic formulation

| Discretization stage | State and operators | Quantities to check |
| --- | --- | --- |
| Material points | Mass, volume, position, velocity, deformation gradient, plastic history, and internal variables | Mass and volume units, reference and current configurations |
| Particle to grid (P2G) | Scatter mass and momentum using shape function weights, optionally including a local affine velocity field | Sum of weights, first moments, linear and angular momentum |
| Internal force assembly | Form the weak equations using first Piola–Kirchhoff stress and reference volume or Cauchy stress and current volume | Configuration used for shape function gradients, stress symmetry, and power |
| Grid update | Internal and external forces, pressure, contact, friction, and boundary constraints | Effective mass, reaction forces, residuals, and contact dissipation |
| Grid to particle (G2P) | Transfer velocities or velocity increments back to particles and update positions, velocity gradients, and deformation | Dissipation from repeated transfers, velocity oscillations, and volume drift |
| Constitutive integration | Elastic trial step, yield check, plastic return mapping, and hardening update | Yield residual, plastic volume change, and irreversible dissipation |

**Researchers**  [Martin Berzins](people.md#p-berzins-martin) · [Deborah Sulsky](people.md#p-sulsky-deborah)

### Selected papers

| Approach | Selected work | Core formulation |
| --- | --- | --- |
| History variables | Sulsky et al. (1994) · [A particle method for history-dependent materials](https://www.sciencedirect.com/science/article/pii/0045782594901120) | Material points store internal state while the background grid enforces momentum balance |
| PIC for solids | Sulsky et al. (1995) · [Application of a particle-in-cell method to solid mechanics](https://doi.org/10.1016/0010-4655%2894%2900170-7) | Discretize internal forces in solids using grid shape functions |
| Generalized interpolation (GIMP) | Bardenhagen, Kober (2004) · [The Generalized Interpolation Material Point Method](https://www.techscience.com/CMES/v5n6/33378) | Integrate shape functions over finite particle domains |
| Convected particle domain interpolation (CPDI) | Sadeghirad et al. (2011) · [A convected particle domain interpolation technique to extend applicability of the material point method for problems involving massive deformations](https://doi.org/10.1002/nme.3110) | Approximate integrals over particle domains that deform with the material |
| Snow simulation in graphics | Stomakhin et al. (2013) · [A material point method for snow simulation](https://alexey.stomakhin.com/research/snow.html) | Multiplicative decomposition, plastic compaction, hardening, and semi-implicit integration |
| MLS-MPM and CPIC | Hu et al. (2018) · [A moving least squares material point method with displacement discontinuity and two-way rigid body coupling](https://yuanming.taichi.graphics/publication/2018-mlsmpm/) | Moving least squares transfers and force discretization, with compatibility tests for cutting and rigid-body coupling |
| Mixed formulations | Daviet (2026) · [Mixed Material Point Methods for Stiff Elastoplasticity](https://research.nvidia.com/labs/prl/mixed_mpm/) | Compare approximation spaces for velocity and stress and constraints for near-incompressibility |
| Fixed quadrature points | Feng et al. (2026) · [MPM Lite: Linear Kernels and Integration without Particles](https://mpmlite.github.io/) | Resample particle states at voxel quadrature points, then assemble internal forces and integrate in time on the grid |

### Transfer and material errors

| Transfer scheme | Selected work | Retained degrees of freedom and sources of error |
| --- | --- | --- |
| PIC | Harlow (1962) · [The particle-in-cell method for numerical solution of problems in fluid dynamics](https://doi.org/10.2172/4769185) | Interpolate grid velocities. Repeated smoothing damps small-scale motion |
| FLIP | Brackbill, Ruppel (1986) · [FLIP: A method for adaptively zoned, particle-in-cell calculations of fluid flows in two dimensions](https://doi.org/10.1016/0021-9991%2886%2990211-1) | Transfer velocity increments back to particles, allowing high-frequency particle motion to persist |
| Weighted fitting | Wallstedt, Guilkey (2011) · [A weighted least squares particle‐in‐cell method for solid mechanics](https://doi.org/10.1002/nme.3041) | Reconstruct local velocity fields by least squares |
| Higher-order interpolation | Edwards, Bridson (2012) · [A high‐order accurate particle‐in‐cell method](https://doi.org/10.1002/nme.3356) | Increase the polynomial accuracy of particle–grid transfers |
| APIC | Jiang et al. (2015) · [The affine particle-in-cell method](https://www.disneyanimation.com/publications/the-affine-particle-in-cell-method/) | Store an affine velocity field and conserve angular momentum with matched transfer operators |
| Angular momentum conservation | Jiang et al. (2017) · [An Angular Momentum Conserving Affine-Particle-in-Cell Method](https://doi.org/10.1016/j.jcp.2017.02.050) | Conditions on momentum transfers between affine particles and the grid |
| PolyPIC | Fu et al. (2017) · [A polynomial particle-in-cell method](https://doi.org/10.1145/3130800.3130878) | Enrich the local polynomial modes carried by particles |
| Separation and dissipation | Fei et al. (2021) · [Revisiting integration in the material point method: a scheme for easier separation and less dissipation](https://doi.org/10.1145/3450626.3459678) | Modify integration and transfers to reduce spurious sticking |
| Power cells | Qu et al. (2022) · [The power particle-in-cell method](https://doi.org/10.1145/3528223.3530066) | Use weighted Voronoi cells to organize particle–grid transfers |

**Researchers**  [Ron Fedkiw](people.md#p-fedkiw-ron)

**See also**  [PIC, FLIP, and fluid animation](fluids.md#particlegrid-transfers) · [Kernel interpolation and SPH](sph.md#kernels-and-particle-distributions)

### Quadrature and grid crossing

| Problem | Selected work | Spatial discretization |
| --- | --- | --- |
| Quadrature error | Steffen et al. (2008) · [Analysis and reduction of quadrature errors in the material point method (MPM)](https://doi.org/10.1002/nme.2360) | Changes in particle distribution, cell crossing, and smooth basis functions |
| Space and time discretization errors | Steffen et al. (2010) · [Decoupling and balancing of space and time errors in the material point method (MPM)](https://doi.org/10.1002/nme.2787) | Separate the effects of time step, grid spacing, and quadrature |
| Material interfaces | Sadeghirad et al. (2013) · [Second‐order convected particle domain interpolation (CPDI2) with enrichment for weak discontinuities at material interfaces](https://doi.org/10.1002/nme.4526) | Second-order convected particle domains and enrichment for weak discontinuities |
| Kinematic locking | Mast et al. (2012) · [Mitigating kinematic locking in the material point method](https://doi.org/10.1016/j.jcp.2012.04.032) | Density of particle constraints relative to grid degrees of freedom |
| Volumetric locking | Coombs et al. (2018) · [Overcoming volumetric locking in material point methods](https://doi.org/10.1016/j.cma.2018.01.010) | Correct volumetric deformation in nearly incompressible materials |
| Mixed discretization | Iaconeta et al. (2019) · [A stabilized mixed implicit Material Point Method for non-linear incompressible solid mechanics](https://doi.org/10.1007/s00466-018-1647-9) | Stabilized displacement–pressure coupling |
| Essential boundary conditions | Cortis et al. (2018) · [Imposition of essential boundary conditions in the material point method](https://doi.org/10.1002/nme.5606) | Impose displacement constraints on material boundaries |
| Spline boundaries | Bing et al. (2019) · [B-spline based boundary conditions in the material point method](https://doi.org/10.1016/j.compstruc.2018.11.003) | Treatment of B-splines at discrete boundaries |
| Total Lagrangian formulation | de Vaucorbeil et al. (2020) · [A Total-Lagrangian Material Point Method for solid mechanics problems involving large deformations](https://doi.org/10.1016/j.cma.2019.112783) | Keep shape functions associated with particles in the reference configuration |
| Local enrichment | Zhu et al. (2016) · [Dynamically Enriched MPM for Invertible Elasticity](https://doi.org/10.1111/cgf.12987) | Add degrees of freedom in regions of extreme deformation |
| Compactly supported kernels | Liu et al. (2025) · [CK-MPM: A Compact-Kernel Material Point Method](https://doi.org/10.1145/3731155) | Reduce the transfer stencil while controlling cell-crossing errors |

**Researchers**  [Wojciech T. Sołowski](people.md#p-solowski-wojciech)

**See also**  [Particles and background grids](models.md#particles-and-background-grids) · [Element quadrature](solids.md#elements-and-numerical-integration) · [Time-step and iteration errors](integration.md#time-step-and-iteration-errors)

### Time integration and stability

| Explicit update order | Internal forces and stress updates | Velocity gradient evaluation |
| --- | --- | --- |
| USF (Update Stress First) | Advance stress before the grid momentum update and assemble internal forces using the new stress | Use the nodal velocity gradient at the start of the step |
| USL (Update Stress Last) | Assemble internal forces using the old stress and advance stress after the grid momentum update | Use the nodal velocity gradient after the momentum update |
| MUSL (Modified USL) | Update particle velocities, map momentum to the grid again, then advance stress | Use the nodal velocity gradient from the second transfer |

| Solution method | Selected work | Numerical issues |
| --- | --- | --- |
| Energy balance | Bardenhagen (2002) · [Energy Conservation Error in the Material Point Method for Solid Mechanics](https://doi.org/10.1006/jcph.2002.7103) | Discrete energy errors in MPM for solids |
| Explicit schemes | Wallstedt, Guilkey (2008) · [An evaluation of explicit time integration schemes for use with the generalized interpolation material point method](https://doi.org/10.1016/j.jcp.2008.07.019) | Compare the ordering of stress and velocity updates |
| Time step restrictions | Sun et al. (2020) · [Effective time step restrictions for explicit MPM simulation](https://doi.org/10.1111/cgf.14101) | Material wave speed, particle motion, and explicit stability conditions |
| Stability analysis | Bai, Schroeder (2022) · [Stability analysis of explicit MPM](https://doi.org/10.1111/cgf.14620) | Joint stability of explicit transfers and force updates |
| Implicit integration | Guilkey, Weiss (2003) · [Implicit time integration for the material point method: Quantitative and algorithmic comparisons with the finite element method](https://doi.org/10.1002/nme.729) | Nonlinear equilibrium and tangent stiffness, with comparisons against finite elements |
| Energy consistency | Love, Sulsky (2006) · [An energy‐consistent material‐point method for dynamic finite deformation plasticity](https://doi.org/10.1002/nme.1512) | Internal work and time integration in finite-strain plasticity dynamics |
| Implicit dynamics | Sulsky, Kaul (2004) · [Implicit dynamics in the material-point method](https://doi.org/10.1016/j.cma.2003.12.011) | Implicit iterations for large-deformation dynamics |
| Hierarchical optimization | Wang et al. (2020) · [Hierarchical Optimization Time Integration for CFL-Rate MPM Stepping](https://doi.org/10.1145/3386760) | Use multilevel solvers to reduce the cost of implicit steps |
| Incompressibility projection | Kularathna, Soga (2017) · [Comparison of two projection methods for modeling incompressible flows in MPM](https://doi.org/10.1016/s1001-6058%2816%2960750-3) | Compare two projections of the MPM velocity field |
| Free surfaces | Zhang et al. (2017) · [Incompressible material point method for free surface flow](https://doi.org/10.1016/j.jcp.2016.10.064) | Volume constraints and pressure boundary conditions |
| Second-order integration | Su et al. (2021) · [A unified second-order accurate in time MPM formulation for simulating viscoelastic liquids with phase change](https://doi.org/10.1145/3450626.3459820) | Time discretization of viscoelastic liquids undergoing phase changes |

### Contact and material separation

| Geometry and contact | Selected work | Mechanism |
| --- | --- | --- |
| Granular contact | Bardenhagen et al. (2000) · [The material-point method for granular materials](https://doi.org/10.1016/s0045-7825%2899%2900338-2) | Track distinct momenta and velocities for neighboring bodies on a shared background grid |
| Multimaterial contact | Ma et al. (2014) · [A new contact algorithm in the material point method for geotechnical simulations](https://doi.org/10.1002/nag.2266) | Keep separate velocities for different materials at grid nodes |
| Fracture and contact | Homel, Herbold (2017) · [Field‐gradient partitioning for fracture and frictional contact in the material point method](https://doi.org/10.1002/nme.5317) | Partition material points by field gradients and resolve friction |
| Frictional heating | Nairn et al. (2018) · [Generalized contact and improved frictional heating in the material point method](https://doi.org/10.1007/s40571-017-0168-1) | Interfacial slip and heat generation by friction |
| Yarn and hair | Jiang et al. (2017) · [Anisotropic elastoplasticity for cloth, knit and hair frictional contact](https://doi.org/10.1145/3072959.3073623) | Anisotropic elastoplasticity and interfiber friction |
| Thin shells | Guo et al. (2018) · [A material point method for thin shells with frictional contact](https://www.disneyanimation.com/publications/a-material-point-method-for-thin-shells-with-frictional-contact/) | Subdivision shell elements and material point contact |
| Multimaterial friction | Han et al. (2019) · [A Hybrid Material Point Method for Frictional Contact with Diverse Materials](https://stephaniewang.page/files/hybrid_mpm_paper.pdf) | Separation and tangential constraints in a hybrid representation |
| Interacting fluids and solids | Yan et al. (2018) · [MPM simulation of interacting fluids and solids](https://doi.org/10.1111/cgf.13523) | Fluid pressure and solid stress jointly determine the grid velocity |
| Interface quadrature | Fang et al. (2020) · [IQ-MPM: an interface quadrature material point method for non-sticky strongly two-way coupled nonlinear solids and fluids](https://doi.org/10.1145/3386569.3392438) | Strong two-way fluid–solid coupling at nonadhesive interfaces |
| FEM and MPM | Li et al. (2024) · [A Dynamic Duo of Finite Elements and Material Points](https://doi.org/10.1145/3641519.3657449) | Transfer motion between the two sets of degrees of freedom |

### Cracks and damage

| Representation | Selected work | State and geometry |
| --- | --- | --- |
| Explicit cracks | Nairn (2003) · [Material Point Method Calculations with Explicit Cracks](https://www.techscience.com/CMES/v4n6/33290) | Crack geometry and independent velocity fields on opposite sides of a crack |
| Cohesion | Sulsky, Schreyer (2004) · [MPM simulation of dynamic material failure with a decohesion constitutive model](https://doi.org/10.1016/j.euromechsol.2004.02.007) | Interfacial traction decreases as separation increases |
| Phase-field fracture | Kakouris, Triantafyllou (2018) · [Material point method for crack propagation in anisotropic media: a phase field approach](https://doi.org/10.1007/s00419-017-1272-7) | Diffuse damage bands in anisotropic materials |
| Continuum damage | Wolper et al. (2019) · [CD-MPM: continuum damage material point methods for dynamic fracture animation](https://doi.org/10.1145/3306346.3322949) | Material softening and dynamic fracture in CD-MPM |
| Ductile fracture | Wang et al. (2019) · [Simulation and Visualization of Ductile Fracture with the Material Point Method](https://doi.org/10.1145/3340259) | Yield criteria such as von Mises, softening, and fracture surface visualization |
| Anisotropic damage | Wolper et al. (2020) · [AnisoMPM: animating anisotropic damage mechanics](https://doi.org/10.1145/3386569.3392428) | Direction-dependent failure and crack paths |
| Fracture design | Cao et al. (2020) · [Fracture Patterns Design for Anisotropic Models with the Material Point Method](https://doi.org/10.1111/cgf.14129) | Material anisotropy and target fracture patterns |
| Brittle cracks | Fan et al. (2022) · [Simulating Brittle Fracture with Material Points](https://doi.org/10.1145/3522573) | Separation of motion across fractured regions and crack propagation |

**See also**  [Fracture and cutting](solids.md#deformable-solids-fracture-and-cutting) · [Topology updates](coupling.md#topology-updates)

### Viscoelasticity and multiphysics materials

| Phenomenon | Selected work | Coupled variables |
| --- | --- | --- |
| Melting and solidification | Stomakhin et al. (2014) · [Augmented MPM for phase-change and varied materials](https://disneyanimation.com/publications/augmented-mpm-for-phase-change-and-varied-materials/) | Pressure, heat, and material phase |
| Viscoelasticity and sponges | Ram et al. (2015) · [A material point method for viscoelastic fluids, foams and sponges](https://doi.org/10.1145/2786784.2786798) | Viscous flow and elastic recovery |
| Foam | Yue et al. (2015) · [Continuum Foam: A Material Point Method for Shear-Dependent Flows](https://doi.org/10.1145/2751541) | Shear-dependent constitutive response |
| Rubber and viscoplasticity | Fang et al. (2019) · [Silly rubber: an implicit material point method for simulating non-equilibrated viscoelastic and elastoplastic solids](https://doi.org/10.1145/3306346.3322968) | Nonequilibrium stress and implicit relaxation |
| Baking | Ding et al. (2019) · [A thermomechanical material point method for baking and cooking](https://doi.org/10.1145/3355089.3356537) | Temperature changes, material expansion, and deformation |
| High surface energy | Hyde et al. (2020) · [An implicit updated lagrangian formulation for liquids with large surface energy](https://dabh.io/papers/implicit_mpm_surface_tension.pdf) | Surface energy and implicit time integration |
| Capillarity | Chen et al. (2021) · [A momentum-conserving implicit material point method for surface tension with contact angles and spatial gradients](https://doi.org/10.1145/3450626.3459874) | Surface energy, contact angles, and surface tension gradients |
| Magnetic materials | Sun et al. (2021) · [A material point method for nonlinearly magnetized materials](https://doi.org/10.1145/3478513.3480541) | Nonlinear magnetization and material deformation |
| Phase fields and phase transitions | Tu et al. (2024) · [A Unified MPM Framework Supporting Phase-field Models and Elastic-viscoplastic Phase Transition](https://doi.org/10.1145/3638047) | Evolution of phase-field variables, elasticity, and viscoplasticity |

**See also**  [Material points for fluids](fluids.md#material-points-for-fluids) · [Phase change and heat transport](fluids.md#phase-change-and-heat-transport)

**Researchers**  [Alexey Stomakhin](people.md#p-stomakhin-alexey)

**Research groups**  [Disney Animation Research](people.md#g-disney)

## Sand, snow and granular materials

### Scales and constitutive models

| Representation | Variables | Phenomena for comparison |
| --- | --- | --- |
| Discrete element method (DEM) | Grain size and shape, translation and rotation, normal and tangential interactions, and bond history | Force chains, rolling, sieving, arching, and collapse |
| Granular continua | Pressure, shear rate, internal friction angle, yield surface, and plastic volume change | Angle of repose, shear bands, compression, and collapse |
| Multiphase mixtures | Porosity, saturation, solid and liquid velocities, pore pressure, and drag | Seepage, liquefaction, erosion, and deposition |
| Snow and cohesive materials | Density, hardening, tensile strength, compaction, and damage | Footprints, snowball breakup, weak-layer collapse, and avalanches |
| Hybrid scales | Continuum stress, discrete particles, transition regions, and fluxes | Transitions between individual grains in close-up and bulk deposits in the far field |

### Elastoplasticity and yield criteria

| Constitutive quantity or model | Yield and evolution | Material example |
| --- | --- | --- |
| Hencky strain | Compute principal strains as logarithms of the elastic principal stretches and separate volumetric and deviatoric parts | [Large deformations of dry sand](https://www.math.ucdavis.edu/~jteran/papers/KGPSJT16.pdf) |
| J2 plasticity | The second invariant of the deviatoric stress determines the von Mises equivalent stress. Yield strength may vary with plastic history | [Ductile deformation and failure](https://doi.org/10.1145/3340259) |
| Drucker–Prager | Yield strength varies with confining pressure. A cone in principal stress space approximates frictional yield | [Cohesionless sand piles](https://www.math.ucdavis.edu/~jteran/papers/KGPSJT16.pdf) |
| Mohr–Coulomb | Effective normal compressive stress, internal friction angle, and cohesion determine shear strength | [Seismic loading of soil slopes](https://doi.org/10.1002/nme.7383) |
| Cohesive Cam-Clay | A capped yield surface in mean–deviatoric stress space models compaction and tensile strength, with hardening or softening under plastic deformation | [Porous weak layers in snow](https://doi.org/10.1038/s41467-018-05181-w) |
| Principal stretch limits for snow | Clamp elastic principal stretches, transfer excess deformation to the plastic part, and adjust elastic parameters with plastic volume change | [Compaction of a snowball](https://alexey.stomakhin.com/research/snow.html) |

### Discrete elements and grain contacts

| Contact model | Selected work | Grain-scale mechanics |
| --- | --- | --- |
| Discrete elements | Cundall, Strack (1979) · [A Discrete Numerical Model for Granular Assemblies](https://doi.org/10.1680/geot.1979.29.1.47) | Update forces at individual contacts and advance grain motion |
| Granular animation | Bell et al. (2005) · [Particle-based simulation of granular materials](https://doi.org/10.1145/1073368.1073379) | Approximate irregular grains with particle clusters |
| Friction and cohesion | Alduán, Otaduy (2011) · [SPH granular flow with friction and cohesion](https://doi.org/10.1145/2019406.2019410) | Friction and cohesion within SPH neighborhoods |
| Fine-scale granular motion | Ihmsen et al. (2013) · [A Lagrangian framework for simulating granular material with high detail](https://doi.org/10.1016/j.cag.2013.04.010) | Lagrangian particles and local grain motion |
| Smooth and nonsmooth DEM | Servin et al. (2014) · [Examining the smooth and nonsmooth discrete element approaches to granular matter](https://doi.org/10.1002/nme.4612) | Compare finite-stiffness contact forces with nonsmooth contact constraints |
| Bond fracture | Lu et al. (2025) · [Implicit Bonded Discrete Element Method with Manifold Optimization](https://cg.cs.tsinghua.edu.cn/papers/TOG-2025-discrete-Element.pdf) | Breakable bonds, rotational degrees of freedom, and optimization on manifolds |

### Dry sand and continuum rheology

| Model | Selected work | Stress and motion |
| --- | --- | --- |
| Silo discharge | Więckowski et al. (1999) · [A particle-in-cell solution to the silo discharging problem](https://doi.org/10.1002/%28sici%291097-0207%2819990730%2945:9%3C1203::aid-nme626%3E3.0.co%3B2-c) | Granular outflow in a particle–grid discretization |
| Implicit granular PIC | Cummins, Brackbill (2002) · [An Implicit Particle-in-Cell Method for Granular Materials](https://doi.org/10.1006/jcph.2002.7101) | Treat granular stresses implicitly |
| Fluid approximation | Zhu, Bridson (2005) · [Animating sand as a fluid](https://www.cs.ubc.ca/~rbridson/docs/zhu-siggraph05-sandfluid.pdf) | Use a friction criterion to identify regions that move as a rigid body |
| μ(I) rheology | Jop et al. (2006) · [A Constitutive Law for Dense Granular Flows](https://www.nature.com/articles/nature04801) | The friction coefficient varies with the inertial number |
| Free-flowing grains | Narain et al. (2010) · [Free-flowing granular materials with two-way solid coupling](https://doi.org/10.1145/1882261.1866195) | Two-way interaction between rigid bodies and granular flows that can separate |
| Drucker–Prager | Klár et al. (2016) · [Drucker-prager elastoplasticity for sand animation](https://www.math.ucdavis.edu/~jteran/papers/KGPSJT16.pdf) | Frictional yield and return mapping in logarithmic strain space |
| Nonsmooth friction | Daviet, Bertails-Descoubes (2016) · [A semi-implicit material point method for the continuum simulation of granular materials](https://doi.org/10.1145/2897824.2925877) | Solve friction constraints in a granular continuum semi-implicitly |
| Monolithic optimization | Takahashi, Batty (2021) · [FrictionalMonolith: a monolithic optimization-based approach for granular flow with contact-aware rigid-body coupling](https://doi.org/10.1145/3478513.3480539) | Resolve friction constraints within the granular material and at rigid-body interfaces together |

**Researchers**  [Rook Bridson](people.md#p-bridson-rook) · [Rahul Narain](people.md#p-narain-rahul)

### Transitions between grains and continua

| Scale transition | Selected work | Transferred quantities |
| --- | --- | --- |
| Multiscale appearance | Meng et al. (2015) · [Multi-scale modeling and rendering of granular materials](https://doi.org/10.1145/2766949) | Grain geometry and the appearance of a volumetric medium |
| Hybrid grains | Yue et al. (2018) · [Hybrid grains: adaptive coupling of discrete and continuum simulations of granular media](https://doi.org/10.1145/3272127.3275095) | Switch locally and adaptively between DEM and continuum models |
| Multiscale transitions | Gao et al. (2021) · [Simulating Multi-Scale, Granular Materials and Their Transitions With a Hybrid Euler-Lagrange Solver](https://doi.org/10.1109/tvcg.2021.3107597) | Transfer state between Eulerian and Lagrangian models |
| Mesoscale inelasticity | Qu et al. (2023) · [Power Plastics: A Hybrid Lagrangian/Eulerian Solver for Mesoscale Inelastic Flows](https://doi.org/10.1145/3618344) | Local plastic flow in a hybrid discretization |
| Rigid obstacles | Ceccato et al. (2018) · [Impact forces of granular flows on rigid structures: Comparison between discontinuous (DEM) and continuous (MPM) numerical approaches](https://doi.org/10.1016/j.compgeo.2018.07.014) | Compare DEM and MPM impact loads on the same structure |
| Wheels and soil | Agarwal et al. (2019) · [Modeling of the interaction of rigid wheels with dry granular media](https://doi.org/10.1016/j.jterra.2019.06.001) | Rigid wheel motion and resistance from dry grains |
| Numerical homogenization | Chen et al. (2025) · [Numerical Homogenization of Sand from Grain-level Simulations](https://visualcomputing.ist.ac.at/publications/2025/HomogenizedSand/) | Derive macroscopic stress responses from grain-scale loading tests |

### Snow and avalanches

| Scale | Selected work | Process |
| --- | --- | --- |
| Local contact | [Stomakhin et al. (2013)](https://alexey.stomakhin.com/research/snow.html) | Snow compaction, plastic deformation, and breakup |
| Weak-layer failure | Gaume et al. (2018) · [Dynamic anticrack propagation in snow](https://doi.org/10.1038/s41467-018-05181-w) | Snow layer collapse and dynamic anticrack propagation |
| Snow cover on slopes | Cordonnier et al. (2018) · [Interactive Generation of Time‐evolving, Snow‐Covered Landscapes with Avalanches](https://doi.org/10.1111/cgf.13379) | Evolving snow cover and avalanches over terrain |
| Compressible particles | Gissler et al. (2020) · [An implicit compressible SPH solver for snow simulation](https://doi.org/10.1145/3386569.3392431) | Snow constitutive model for compressible SPH |
| Suspended powder snow | Nascimento et al. (2025) · [Digital Animation of Powder-Snow Avalanches](https://doi.org/10.1145/3730862) | Dilute powder clouds in avalanches |

### Pore flow and wet grains

| Phases | Selected work | Interfacial interactions |
| --- | --- | --- |
| Saturated media | Zhang et al. (2009) · [Material point method for dynamic analysis of saturated porous media under external contact/impact of solid bodies](https://doi.org/10.1016/j.cma.2008.12.006) | Solid contact loading, skeleton deformation, and pore pressure |
| Fluid–grain mixtures | Lenaerts, Dutré (2009) · [Mixing Fluids and Granular Materials](https://doi.org/10.1111/j.1467-8659.2009.01360.x) | Mixing of fluids and discrete grains |
| Multispecies sand–water mixtures | Tampubolon et al. (2017) · [Multi-species simulation of porous sand and water mixtures](https://doi.org/10.1145/3072959.3073651) | Porosity, interphase drag, and water content in sand |
| Landslides in porous media | Tran et al. (2024) · [MPMICE: A Hybrid MPM-CFD Model for Simulating Coupled Problems in Porous Media. Application to Earthquake-Induced Submarine Landslides](https://doi.org/10.1002/nme.7383) | An MPM solid skeleton, pore flow, and seismic loading |
| Granule-in-cell | Tang et al. (2025) · [The Granule-In-Cell Method for Simulating Sand–Water Mixtures](https://doi.org/10.1145/3763279) | Momentum exchange between discrete grains and grid-based fluids |
| Capillary bridges | Xu et al. (2026) · [Dynamic Capillary Bonds: A Unified Particle Framework for Multiphase Sand-Water Mixtures](https://doi.org/10.1145/3873961) | Dynamic liquid bridges and cohesion between wet grains |
| Air, water, and sand | Xiao et al. (2026) · [Volume-Preserving LBM-MPM Coupling for Air-Water-Sand Mixtures](https://doi.org/10.1145/3811302) | Volume-preserving LBM–MPM coupling |

**Researchers**  [Gilles Daviet](people.md#p-daviet-gilles) · [Chenfanfu Jiang](people.md#p-jiang-chenfanfu) · [Jia-Ming Lu](people.md#p-lu-jia-ming) · [Krishna Kumar](people.md#p-kumar-krishna)

**Research groups**  [Computational Geomechanics · Berkeley](people.md#g-cbgeo)

## Parallelism and adaptivity

| Granularity | Selected work | Coupling strategies |
| --- | --- | --- |
| Spatial adaptivity | Gao et al. (2017) · [An adaptive generalized interpolation material point method for simulating elastoplastic materials](https://doi.org/10.1145/3130800.3130879) | Grid and particle resolution in regions of large deformation |
| Regional time stepping | Fang et al. (2018) · [A Temporally Adaptive Material Point Method with Regional Time Stepping](https://doi.org/10.1111/cgf.13524) | Advance subdomains according to local stability limits |
| GPU | Gao et al. (2018) · [GPU optimization of material point methods](https://mingg13.github.io/papers/2018_GPU_MPM.pdf) | Particle sorting, scattering to the grid, and memory access |
| Multiple GPUs | Wang et al. (2020) · [A massively parallel and scalable multi-GPU material point method](https://doi.org/10.1145/3386569.3392442) | Domain partitioning, boundary synchronization, and load balancing |
| Parallel solvers | de Vaucorbeil et al. (2021) · [Karamelo: an open source parallel C++ package for the material point method](https://doi.org/10.1007/s40571-020-00369-8) | Distributed material points and interfaces for constitutive models |
| Sparse distributed grids | Qiu et al. (2023) · [A Sparse Distributed Gigascale Resolution Material Point Method](https://doi.org/10.1145/3570160) | Active grid blocks and computation across nodes |

**See also**  [Sparse storage and assembly](solvers.md#sparse-storage-and-assembly) · [Regional time stepping](integration.md#multirate-and-asynchronous-updates)

## Differentiable simulation and material identification

| Task | Selected work | Inputs and outputs |
| --- | --- | --- |
| Automatic differentiation | Hu et al. (2020) · [DiffTaichi: Differentiable Programming for Physical Simulation](https://arxiv.org/abs/1910.00935) | Material point time integration and reverse-mode gradients |
| Deformable object manipulation | Huang et al. (2021) · [PlasticineLab: A Soft-Body Manipulation Benchmark with Differentiable Physics](https://arxiv.org/abs/2104.03311) | Control trajectories and target shapes for plastic objects |
| Constitutive identification | Ma et al. (2023) · [Learning Neural Constitutive Laws from Motion Observations for Generalizable PDE Dynamics](https://proceedings.mlr.press/v202/ma23a.html) | Recover material response from motion |
| Reduced-order stress | Zong et al. (2023) · [Neural Stress Fields for Reduced-order Elastoplasticity and Fracture](https://doi.org/10.1145/3610548.3618207) | Compress elastoplastic and damage states |
| Gaussian representations | Xie et al. (2024) · [PhysGaussian: Physics-Integrated 3D Gaussians for Generative Dynamics](https://arxiv.org/abs/2311.12198) | Update Gaussian centers and covariances using material motion |

**See also**  [Material and system identification](inverse.md#material-and-system-identification) · [Measurements and constitutive modeling](learning.md#measurements-and-constitutive-modeling) · [Differentiating fluids and particles](inverse.md#differentiating-fluids-and-particles)

<a name="test-problems"></a>

## Data and benchmarks

| Test case | Controlled variables | Observables |
| --- | --- | --- |
| Vibrations of a one-dimensional elastic rod | Compare USF, USL, and MUSL with the same grid, mass matrix, and time step | Exchange between kinetic and strain energy, phase error, and long-term drift |
| Uniform translation and rigid rotation | Repeat only P2G and G2P, varying particle offsets and kernel order | Linear momentum, angular momentum, kinetic energy, and velocity field reproduction |
| Elastic waves crossing grid cells | Hold wavelength and material fixed. Vary the time step and number of particles per cell independently | Phase, stress oscillations, and error convergence rate |
| Compression of an incompressible block | Poisson’s ratio, particle density, displacement boundary conditions, and pressure space | Reaction forces, volume ratio, locking, and pressure oscillations |
| Frictional incline and separation of two blocks | Friction coefficient, slope angle, contact normal, and initial velocity | Angle at onset of sliding, tangential impulse, and residual sticking |
| [Axisymmetric granular column collapse (Lube et al.)](https://www.cambridge.org/core/journals/journal-of-fluid-mechanics/article/abs/axisymmetric-collapses-of-granular-columns/63A4EB819D115C4BD6123708E454BBE7) | Initial aspect ratio, grain size, and substrate roughness | Normalized runout radius, final height, and front position over time |
| Pile formation, silo discharge, and direct shear | Grain size distribution, outlet size, contact parameters, and confining pressure | Angle of repose, flow rate, clogging probability, and dilation |
| [Snow propagation test](https://www.nature.com/articles/s41467-018-05181-w) | Weak-layer thickness, load, and initial cut length | Critical length, propagation speed, and collapse displacement |
| [PlasticineLab](https://github.com/hzaskywalker/PlasticineLab) | Match the initial state, number of control steps, and target geometry | Target error, gradient direction, and number of training samples |

## Books and surveys

| Category | Reference |
| --- | --- |
| Method | Zhang et al. (2016) · [The Material Point Method: A Continuum-Based Particle Method for Extreme Loading Cases](https://shop.elsevier.com/books/the-material-point-method/zhang/978-0-12-407716-4) |
| Surveys | de Vaucorbeil et al. (2020) · [Material Point Method after 25 Years: Theory, Implementation, and Applications](https://doi.org/10.1016/bs.aams.2019.11.001) |
| Granular flow | Forterre, Pouliquen (2008) · [Flows of Dense Granular Media](https://doi.org/10.1146/annurev.fluid.40.111406.102142) |
| Geohazards | Soga et al. (2016) · [Trends in large-deformation analysis of landslide mass movements with particular emphasis on the material point method](https://doi.org/10.1680/jgeot.15.lm.005) |
| Snow and ice | Goswami (2024) · [Snow and Ice Animation Methods in Computer Graphics](https://doi.org/10.1111/cgf.15059) |

<a name="courses-and-code"></a>

## Courses and notes

- Jiang et al. (2016) · [The Material Point Method for Simulating Continuum Materials](https://alexey.stomakhin.com/research/siggraph2016_mpm.pdf)
- Hu et al. (2019) · [On Hybrid Lagrangian-Eulerian Simulation Methods](https://yuanming.taichi.graphics/publication/2019-mpm-tutorial/) · [Annotated short implementation in Chinese](https://zhuanlan.zhihu.com/p/97700605)

## Open-source implementations

| Project | Resources |
| --- | --- |
| [Taichi MPM](https://github.com/yuanming-hu/taichi_mpm) · [DiffTaichi](https://github.com/taichi-dev/difftaichi) | MLS-MPM, CPIC, and differentiable material point examples |
| [Ziran](https://github.com/penn-graphics-research/ziran2019) · [Newton](https://github.com/newton-physics/newton) | Elastoplastic materials and contact solvers |
| [CB-Geo MPM](https://github.com/cb-geo/mpm) | Large-deformation examples in geomechanics and continuum mechanics |
| [Granular contact in LAMMPS](https://docs.lammps.org/pair_granular.html) · [Project Chrono](https://projectchrono.org/) | Grain friction, cohesion, and interactions between grains and rigid bodies |

[Topic index](#topic-index) · [Courses and lectures](courses.md#courses-by-topic) · [Paper search](literature.md#conferences-journals-and-search) · [Software and tools](software.md) · [Researchers and groups](people.md) · [Home](../../README_EN.md)
