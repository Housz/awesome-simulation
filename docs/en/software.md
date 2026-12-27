# Code, engines and tools

[中文](../software.md) · [Home](../../README_EN.md) · [Research map](../../README_EN.md#research-map) · [Resources](../../README_EN.md#resources) · [Researchers and groups](people.md)

- **Simulators and algorithms**  [Rigid and articulated bodies](#rigid-and-articulated-bodies) · [Deformables and contact](#deformables-and-contact) · [Fluids and continua](#fluids-and-continua) · [Natural phenomena and characters](#natural-phenomena-and-characters) · [Differentiable and learned simulation](#differentiable-and-learned-simulation)
- **Experiments and implementations**  [Implementations and experimental data](#implementations-and-experimental-data) · [Geometry and spatial discretization](#geometry-and-spatial-discretization) · [Linear algebra and parallel tools](#linear-algebra-and-parallel-tools) · [Production and experimentation](#production-and-experimentation)

## Rigid and articulated bodies

| Task | Engine or algorithm library | What to compare |
| --- | --- | --- |
| 2D stacking and collisions | [Box2D](https://box2d.org/) · [Solver2D](https://box2d.org/posts/2024/02/solver2d/) | Contact manifolds, sequential impulses, substeps, and compliant constraints |
| Real-time 3D rigid bodies | [Bullet / PyBullet](https://github.com/bulletphysics/bullet3) · [ODE](https://ode.org/) · [ReactPhysics3D](https://www.reactphysics3d.com/) · [Jolt](https://github.com/jrouwe/JoltPhysics) | Collision shapes, joints, stacking, and sleeping |
| Articulated dynamics | [Pinocchio](https://github.com/stack-of-tasks/pinocchio) · [RBDL](https://github.com/rbdl/rbdl) · [RigidBodyDynamics.jl](https://github.com/JuliaRobotics/RigidBodyDynamics.jl) · [GEAR](https://github.com/junggon/gear) | Mass matrices, bias terms, and forward and inverse dynamics for a fixed joint tree |
| Mechanical systems and control | [DART](https://dartsim.github.io/index.html) · [MuJoCo](https://mujoco.org/) · [Drake](https://drake.mit.edu/) | Multibody constraints, actuators, contacts, and control inputs |
| Musculoskeletal and vehicle models | [Simbody](https://github.com/simbody/simbody) · [OpenSim](https://github.com/opensim-org/opensim-core) · [Project Chrono](https://projectchrono.org/) | Musculoskeletal systems, vehicles, wheel–ground interactions, and granular contact |
| Parallel simulation | [PhysX](https://github.com/NVIDIA-Omniverse/PhysX) · [Newton](https://github.com/newton-physics/newton) · [MuJoCo Warp](https://github.com/google-deepmind/mujoco_warp) | Constraint batching, parallel simulation of identically structured scenes, and device-resident state |
| Unified particles | [FleX (legacy project)](https://developer.nvidia.com/flex) · [PositionBasedDynamics](https://github.com/InteractiveComputerGraphics/PositionBasedDynamics) | Particle neighborhoods, rigid shape constraints, and cloth coupling |

**See also**  [Survey of multibody software](http://www.cs.rpi.edu/~trink/sim_packages.html) · [Multibody representations](rigid.md#multibody-representations) · [Contact iterations](solvers.md#contact-iterations) · [Evaluating motion and control](characters.md#evaluating-motion-and-control)

## Deformables and contact

### Elasticity, cloth and rods

| Task | Software | What to compute |
| --- | --- | --- |
| Elasticity discretization | [Solid Simulation Tutorial](https://github.com/phys-sim-book/solid-sim-tutorial) · [Vega FEM](https://viterbi-web.usc.edu/~jbarbic/vega/) · [PolyFEM](https://github.com/polyfem/polyfem) | Element deformation, stress derivatives, sparse assembly, and time integration |
| Multiphysics finite elements | [FEniCSx](https://fenicsproject.org/) · [MFEM](https://mfem.org/) · [SOFA](https://www.sofa-framework.org/) | Weak forms, higher-order discretization, scene components, and interaction |
| Projection methods | [PositionBasedDynamics](https://github.com/InteractiveComputerGraphics/PositionBasedDynamics) · [Interactive Graphics](https://interactive-graphics.de/) · [Ten Minute Physics](https://matthias-research.github.io/pages/tenMinutePhysics/index.html) | Distance, bending, and volume constraints and their compliance |
| Cloth | [ARCSim](https://graphics.berkeley.edu/resources/ARCSim/) · [OpenCloth](https://github.com/mmmovania/opencloth) · [BS-Cloth](https://github.com/Simulation-Intelligence/BS-Cloth) | Dynamic remeshing, cloth simulation examples, and B-spline shells |
| Curves and gridshells | [DisMech](https://github.com/structurescomp/dismech-rods) · [ElasticRods](https://github.com/jpanetta/ElasticRods) | Rod bending, twist, joints, and elastic gridshells |
| Wet slender structures | [libWetHair](https://github.com/raymondyfei/libWetHair) · [libWetCloth](https://github.com/raymondyfei/libwetcloth) | Liquid flow along hair, absorption by yarn, and structural deformation |

### Geometric queries and contact solvers

| Stage | Software | Inputs or outputs |
| --- | --- | --- |
| Distance and intersection | [FCL](https://github.com/flexible-collision-library/fcl) · [libccd](https://github.com/danfis/libccd) | Geometric distances, separation and intersection of convex bodies |
| Continuous collision detection | [Tight Inclusion](https://continuous-collision-detection.github.io/tight_inclusion/) · [CCD-Wrapper](https://github.com/Continuous-Collision-Detection/CCD-Wrapper) | Collision queries for prescribed vertex–face and edge–edge trajectories |
| Contact primitives | [IPC Toolkit](https://github.com/ipc-sim/ipc-toolkit) | Candidate pairs, minimum distances, barriers, friction, and derivatives |
| Full solvers | [IPC](https://github.com/ipc-sim/IPC) · [Rigid IPC](https://github.com/ipc-sim/rigid-ipc) · [Codim-IPC](https://github.com/ipc-sim/Codim-IPC) | Contact time stepping for volume meshes, rigid-body trajectories, shells, and line elements |
| Multibody and parallel simulation | [GPU IPC](https://github.com/KemengHuang/GPU_IPC) · [libuipc](https://github.com/spiriMirror/libuipc) · [Stark](https://github.com/InteractiveComputerGraphics/stark) | GPU contact evaluation, unified simulation, and energy assembly |

**See also**  [Finite elements](solids.md#finite-element-method-fem) · [Cloth and thin shells](cloth.md#cloth-and-thin-shells) · [Rods and hair](cloth.md#rods-and-hair) · [Geometric queries](contact.md#geometric-queries) · [Incremental potential contact](contact.md#incremental-potential-contact-ipc) · [PBD and XPBD](integration.md#pbd-and-xpbd)

## Fluids and continua

### Grids, transfers and transport

| Task | Software or code | What to compare |
| --- | --- | --- |
| Grid-based fluids and free surfaces | [Fluid Engine Dev / Jet](https://github.com/doyubkim/fluid-engine-dev) · [Mantaflow](https://github.com/thunil/mantaflow) · [Shiokaze](https://github.com/ryichando/shiokaze) | MAC grids, pressure projection, FLIP particles, and adaptive grids |
| Finite volumes | [OpenFOAM](https://openfoam.org/) · [Basilisk](https://basilisk.fr/) | Conservative fluxes, multiphase flows, interfaces, and mesh refinement |
| Kinetic methods | [OpenLB](https://www.openlb.net/) · [LBM Taichi](https://github.com/hietwll/LBM_Taichi) | Discrete velocities, collision, streaming, and wall conditions |
| Flow maps | [BiMocq²](https://github.com/ziyinq/Bimocq) · [Neural Flow Maps](https://github.com/yitongdeng-projects/neural_flow_maps_code) · [Particle Flow Maps](https://github.com/pfm-gatech/particle-flow-maps) | Forward and backward maps, velocity histories, and particle states |
| Flow maps and fine detail | [VPFM](https://github.com/pfm-gatech/VPFM) · [LFM](https://github.com/yuchen-sun-cg/lfm) · [Cirrus](https://github.com/wang-mengdi/Cirrus) | Vorticity, flow maps, and fine-scale flow features |
| Continuous representations | [Gaussian Fluids](https://github.com/xjr01/Gaussian-Fluids-Code) · [Deep Lagrangian Fluids](https://github.com/isl-org/DeepLagrangianFluids) | Gaussian representations and learning from point neighborhoods |
| Examples and papers | [PhysBAM and Stanford papers](https://physbam.stanford.edu/) | Solid–liquid coupling, combustion, free surfaces, and deformation |

### SPH, material points and coupling

| Task | Implementation | What to compare |
| --- | --- | --- |
| SPH and neighborhoods | [SPlisHSPlasH](https://github.com/InteractiveComputerGraphics/SPlisHSPlasH) · [CompactNSearch](https://github.com/InteractiveComputerGraphics/CompactNSearch) | Pressure solves, boundary sampling, and neighborhood search |
| Free-surface SPH | [PySPH](https://github.com/pypr/pysph) · [DualSPHysics](https://github.com/DualSPHysics/DualSPHysics) | Example scripts, wave tanks, waves, and interactions with solids |
| Multimaterial particles | [SPHinXsys](https://github.com/Xiangyu-Hu/SPHinXsys) | Two-way exchange between fluids and elastic solids across interfaces |
| Material point method | [Taichi MPM](https://github.com/yuanming-hu/taichi_mpm) · [MLS-MPM example](https://github.com/yuanming-hu/taichi_mpm/blob/master/mls-mpm88.cpp) · [Ziran](https://github.com/penn-graphics-research/ziran2019) · [Newton](https://github.com/newton-physics/newton) | Stress updates, particle–grid transfers, elastoplasticity, and large deformations |
| Geomechanics and granular materials | [CB-Geo MPM](https://github.com/cb-geo/mpm) · [GeoTaichi](https://github.com/Yihao-Shi/GeoTaichi) · [LAMMPS](https://www.lammps.org/) | Soil sliding, continuum and discrete grain models, and contact networks |
| Partitioned coupling | [preCICE](https://precice.org/) · [Coupling tutorials](https://github.com/precice/tutorials) | Interface data mapping, time windows, subiterations, and residuals |

**See also**  [Fluid solvers](fluids.md#open-source-implementations) · [Particle–grid transfers](fluids.md#particlegrid-transfers) · [Flow maps](fluids.md#flow-maps) · [SPH](sph.md) · [MPM](mpm.md) · [Multiphysics](coupling.md#coupling-strategies)

## Natural phenomena and characters

| Topic | Implementation or environment | Inputs and outputs |
| --- | --- | --- |
| [Landform evolution](terrain.md#landform-evolution) | [Fastscape](https://github.com/fastscape-lem/fastscape) · [Landlab](https://github.com/landlab/landlab) | Elevation, uplift, and drainage patterns for modeling river networks, erosion, and deposition |
| [Vegetation and branches](terrain.md#growth-and-wind-driven-motion) | [L-Py](https://github.com/openalea/lpy) · [PlantGL](https://github.com/openalea/plantgl) · [DisMech](https://github.com/structurescomp/dismech-rods) | Branching rules, organ geometry, and elastic rod systems |
| [Contact sound](sound.md) | [ModalSound](https://github.com/cxzheng/ModalSound) · [PyImpact](https://github.com/threedworld-mit/tdw/blob/master/Documentation/lessons/py_impact/py_impact.md) · [Clatter](https://github.com/alters-mit/clatter) | Synthesize audio from material properties, collisions, and sliding events |
| [Fluid sounds](sound.md#from-motion-to-sound) | [BubbleGym](https://github.com/stanford-gfxsim/BubbleGym) | Bubble shapes and vibration frequencies |
| [Sound propagation](sound.md#modes-propagation-and-reconstruction) | [pyroomacoustics](https://github.com/LCAV/pyroomacoustics) · [Steam Audio](https://github.com/ValveSoftware/steam-audio) | Room impulse responses, occlusion, and spatialization |
| [Character motion imitation](characters.md#dynamics-and-control) | [DeepMimic](https://github.com/xbpeng/DeepMimic) · [ProtoMotions](https://github.com/NVlabs/ProtoMotions) · [ProtoMotions experiment documentation](https://nvlabs.github.io/ProtoMotions/user_guide/experiments.html) | Motion capture clips, target poses, policies, and state trajectories |
| [Musculoskeletal dynamics](characters.md#soft-tissue-and-biomimetics) | [OpenSim](https://github.com/opensim-org/opensim-core) · [Moco](https://github.com/opensim-org/opensim-moco) | Joint and muscle models, inverse dynamics, and optimal control |
| [Control environments](characters.md#implementations-and-controlled-experiments) | [dm_control](https://github.com/google-deepmind/dm_control) · [Isaac Lab](https://github.com/isaac-sim/IsaacLab) · [MuJoCo Playground](https://github.com/google-deepmind/mujoco_playground) | Action interfaces, task rewards, and batched training |

## Differentiable and learned simulation

| Research area | Implementation | Quantities to compare |
| --- | --- | --- |
| Program differentiation | [DiffTaichi](https://github.com/taichi-dev/difftaichi) · [NVIDIA Warp](https://nvidia.github.io/warp/) · [JAX](https://github.com/jax-ml/jax) | Gradients and GPU memory use for computational kernels and time-stepping loops |
| Rigid bodies and joints | [Tiny Differentiable Simulator](https://github.com/bulletphysics/tiny-differentiable-simulator) · [Brax](https://github.com/google/brax) · [Nimble](https://github.com/keenon/nimblephysics) | State Jacobians, control gradients, and contact transitions |
| Solids and garments | [DiffPD](https://github.com/mit-gfx/diff_pd_public) · [DiffCloth](https://people.csail.mit.edu/liyifei/publication/diffcloth/) · [JAX-FEM](https://github.com/deepmodeling/jax-fem) | Material, shape, and boundary inputs and trajectory losses |
| Grid-based fluids | [ΦFlow](https://github.com/tum-pbs/PhiFlow) · [JAX-CFD](https://github.com/google/jax-cfd) · [DiffSurFlow](https://github.com/illusionarydream/DiffSurFlow) | Deviations from target velocities, densities, and free surfaces |
| Particle fluids | [diffSPH](https://github.com/tum-pbs/diffSPH) · [JAX-SPH](https://github.com/tumaer/jax-sph) | Effects of kernel functions, pressure, and neighborhood changes on gradients |
| Mesh and particle networks | [MeshGraphNets](https://github.com/google-deepmind/deepmind-research/tree/master/meshgraphnets) · [Graph Network Simulator](https://github.com/google-deepmind/deepmind-research/tree/master/learning_to_simulate) | Connectivity, message passing, rollout error, and prediction across scenes |
| Materials and deformation | [NeuralClothSim](https://github.com/navamikairanda/neuralclothsim/) · [NeDO](https://github.com/zhojyu/nedo) | Neural cloth deformation fields and iterative optimization of deformable bodies |
| Partial differential equations | [NeuralOperator](https://github.com/neuraloperator/neuraloperator) · [DeepXDE](https://github.com/lululxvi/deepxde) · [PhysicsNeMo](https://github.com/NVIDIA/physicsnemo) | Operator learning, equation residuals, and errors across resolutions |

**See also**  [Parameter identification](inverse.md#identification-and-validation) · [Gradient checks](inverse.md#gradient-checks) · [Rollout prediction](learning.md#representations-reduction-and-rollouts) · [Model evaluation](learning.md#model-evaluation)

## Implementations and experimental data

### Geometry, contact and structures

| Data, examples, or replication materials | Type | Replication experiments |
| --- | --- | --- |
| [Thingi10K](https://ten-thousand-models.appspot.com/) · [ABC](https://deep-geometry.github.io/abc-dataset/) | Meshes for 3D printing and CAD geometry | Surface defects, volume meshing success rate, and element quality |
| [Polyhedral discretization benchmark](https://courant.nyu.edu/gcl/papers/2026-polytopal.pdf) | Comparative study of discretizations | Compare element types and computational cost using the same analytical field and accuracy metrics |
| [CCD benchmark](https://continuous-collision-detection.github.io/) · [Tight Inclusion](https://continuous-collision-detection.github.io/tight_inclusion/) | Vertex–face and edge–edge trajectory queries | Degenerate inputs, missed collisions, conservative false positives, and time per query |
| [IPC](https://github.com/ipc-sim/IPC) · [Codim-IPC](https://github.com/ipc-sim/Codim-IPC) | Volume, shell, and rod simulation examples | Minimum gap, penetration, nonlinear iterations, and time step truncation |
| [CLOTH3D](https://github.com/hbertiche/CLOTH3D) · [ClothCap](https://doi.org/10.1145/3072959.3073711) | Synthetic garment sequences and capture of real clothed subjects | Body–garment registration, deformation, wrinkles, and interpenetration |
| [SimBenchmark](https://leggedrobotics.github.io/SimBenchmark/) · [ContactBench](https://github.com/Simple-Robotics/contactbench) | Rigid-body engine and frictional contact comparisons | Velocities, slip, constraint violations, and time per step |
| [Tet vs. Hex](https://github.com/polyfem/tet-vs-hex) · [Scalable CCD](https://continuous-collision-detection.github.io/scalable_ccd/) | Volume element benchmarks and continuous collision tests | Compare accuracy and degrees of freedom for volume elements, and conservativeness, parallel scale, and runtime for CCD |
| [Benchmarking the Sim-to-Real Gap in Cloth Manipulation](https://github.com/dblanm/benchmarking_cloth) | Real and simulated cloth manipulation | Cloth surface error across actions and materials |
| [SuiteSparse Matrix Collection](https://sparse.tamu.edu/) | Sparse matrices and problem metadata | Fix the matrix, right-hand side, and residual tolerance. Report setup and solve times separately |

### Fluids, materials and interfaces

| Dataset or experiment | Type | Observables |
| --- | --- | --- |
| [SPHERIC Test 02](https://www.spheric-sph.org/tests/test-02) · [PySPH dam-break example](https://github.com/pypr/pysph/blob/main/pysph/examples/dam_break_3d.py) | Three-dimensional dam-break experiment and simulation script. Record their initial geometries separately | Free surface, water level, probe pressures, and front velocity |
| [ScalarFlow](https://ge.in.tum.de/publications/2019-scalarflow-eckert/) | Multiview smoke plume experiments and volumetric reconstruction | Held-out views, reconstructed density, and estimated velocity |
| [Turek–Hron](https://doi.org/10.1007/3-540-34596-5_15) | Numerical benchmark for flow past a cylinder and flexible plate | Plate tip amplitude, frequency, lift, and drag |
| [PDEBench](https://github.com/pdebench/PDEBench) · [Data](https://doi.org/10.18419/darus-2986) | Numerical PDE solutions | Field errors, conservation errors, and errors by frequency band |
| [The Well](https://github.com/PolymathicAI/the_well) · [Paper](https://arxiv.org/abs/2412.00568) | Numerical trajectories for multiphysics systems | Generalization across systems and transfer across variables and resolutions |
| [LagrangeBench](https://github.com/tumaer/lagrangebench) | Lagrangian fluid learning benchmark | Particle trajectories, neighborhood evolution, and long-term stability |
| [PlasticineLab](https://github.com/hzaskywalker/PlasticineLab) · [FluidLab](https://fluidlab2023.github.io/) | Material shaping and fluid manipulation tasks | Target geometry error, task success rate, optimization iterations, and sample cost |

### Motion, sound and landforms

| Resource | Data source | Quantities to compare |
| --- | --- | --- |
| [CMU Motion Capture](http://mocap.cs.cmu.edu/) · [AMASS](https://amass.is.tue.mpg.de/) | Skeletal motion capture and a unified human body parameterization | Retargeted joint trajectories, foot sliding, and pose error |
| [AddBiomechanics](https://addbiomechanics.org/) | Kinematics, force measurements, and musculoskeletal models | Marker residuals, ground reaction forces, and joint torques |
| [MyoSuite](https://github.com/MyoHub/myosuite) · [MASS](https://github.com/lsw9021/MASS) · [LocoMuJoCo](https://arxiv.org/abs/2311.02496) | Musculoskeletal control and motion imitation tasks | Tracking error, muscle activation, recovery from perturbations, and task return |
| [RealImpact](https://arxiv.org/abs/2306.09944) | Impact sound fields measured at multiple positions | Force histories, impact positions, and radiation directions |
| [SOFA spatial audio format](https://www.sofaconventions.org/mediawiki/index.php/Files) | Spatial audio data and interchange specifications | Directions, distances, and channel order for head-related transfer functions |
| [MuJoCo Menagerie](https://github.com/google-deepmind/mujoco_menagerie) | Robot model collection | Joint limits, end-effector trajectories, and contact behavior for the same model |
| [ObjectFolder](https://github.com/rhgao/ObjectFolder) | Visual, auditory, and tactile object data | Impact location, material classification, and sound spectra |
| [SRTM](https://www.earthdata.nasa.gov/s3fs-public/2025-05/SRTM_Quick_Guide.pdf) · [OpenTopography](https://opentopography.org/) | Elevation rasters, terrain, and point clouds | Elevation errors, slope distributions, basin morphology, and sampling scale |

**Experiment logs**  [Benchmark scenes](guide.md#benchmark-scenes) · [Diagnosing errors](guide.md#diagnosing-errors) · [Fluid datasets and benchmarks](fluids.md#data-and-benchmarks) · [Computational performance](models.md#accuracy-stability-and-performance) · [Reproduction log](guide.md#reproduction-log)

## Geometry and spatial discretization

| Task | Tool | Outputs and checks |
| --- | --- | --- |
| Surfaces and discrete geometry | [libigl](https://libigl.github.io/) · [CGAL](https://www.cgal.org/) · [Geometry Central](https://geometry-central.net/) | Connectivity, curvature, discrete operators, and mesh quality |
| Planar and volume meshes | [Triangle](https://www.cs.cmu.edu/~quake/triangle.html) · [TetGen](https://wias-berlin.de/software/tetgen/) · [Gmsh](https://gmsh.info/) | Boundary constraints, element quality, and region and material labels |
| Irregular surface input | [fTetWild](https://github.com/wildmeshing/fTetWild) · [TetWild](https://github.com/Yixin-Hu/TetWild) | Generate volume meshes from triangles and check envelope error and volume |
| Sparse volumes and particles | [OpenVDB](https://www.openvdb.org/) · [Partio](https://github.com/wdas/partio) | Distance fields, smoke density, particle attributes, and coordinate transformations |
| Mesh interchange and field data | [meshio](https://github.com/nschloe/meshio) · [VTK](https://vtk.org/) · [ParaView](https://www.paraview.org/) | Element numbering, point and cell attributes, cross sections, and time series |

**See also**  [Mesh generation and discrete geometry](models.md#mesh-generation-and-discrete-geometry) · [Interface tracking](coupling.md#interface-tracking) · [Adaptive and parallel computation](fluids.md#adaptive-and-parallel-computation)

## Linear algebra and parallel tools

| Computational steps | Tool | What to compare |
| --- | --- | --- |
| Dense and sparse linear algebra | [Eigen](https://libeigen.gitlab.io/) · [oneMKL](https://www.intel.com/content/www/us/en/developer/tools/oneapi/onemkl.html) · [SciPy](https://scipy.org/) | Factorizations, blocking, and storage formats for coefficient matrices |
| Sparse direct methods | [PARDISO](https://www.pardiso-project.org/) · [SuiteSparse](https://github.com/DrTimothyAldenDavis/SuiteSparse) | Ordering, symbolic analysis, numerical factorization, back substitution, and factor reuse |
| Iterative methods and multigrid | [PETSc](https://petsc.org/) · [hypre](https://github.com/hypre-space/hypre) · [AMGCL](https://github.com/ddemidov/amgcl) · [AMGX](https://github.com/NVIDIA/AMGX) | Preconditioner setup, interlevel transfers, iteration counts, and device memory |
| Ordinary differential and differential-algebraic systems | [SUNDIALS](https://sundials.readthedocs.io/) · [OrdinaryDiffEq.jl](https://github.com/SciML/OrdinaryDiffEq.jl) · [PETSc TS](https://petsc.org/release/manual/ts/) | Stiff equations, adaptive time steps, error tolerances, and nonlinear iterations |
| Optimization and least squares | [Ipopt](https://github.com/coin-or/Ipopt) · [Ceres Solver](https://ceres-solver.org/) · [CasADi](https://web.casadi.org/) | Nonlinear constraints, sparse Jacobians, trajectory parameters, and sensitivities |
| Symbolic and automatic differentiation | [SymX](https://vci.rwth-aachen.de/publication/0596/) · [Matrix Calculus](https://www.matrixcalculus.org/) · [Enzyme](https://enzyme.mit.edu/) | Energy gradients, Hessians, and directional derivatives |
| Parallel kernels | [Taichi](https://www.taichi-lang.org/) ([Code](https://github.com/taichi-dev/taichi)) · [NVIDIA Warp](https://nvidia.github.io/warp/) · [Kokkos](https://github.com/kokkos/kokkos) | Data layout, kernel runtime, atomic updates, and host–device transfers |

**See also**  [Time integration](integration.md#time-integration-and-stability) · [Sparse systems](solvers.md#linear-systems-and-preconditioning) · [Parallel computing](solvers.md#computer-architecture) · [Algorithms and course assignments](courses.md#assignments)

## Production and experimentation

| Workflow stage | Software and resources |
| --- | --- |
| Animation, visual effects, and node-based computation | [Blender](https://www.blender.org/) · [Houdini](https://www.sidefx.com/products/houdini/) · [Maya](https://www.autodesk.com/products/maya/) · [ZENO](https://github.com/zenustech/zeno) |
| Interactive and real-time scenes | [Unity](https://unity.com/) · [Unreal Engine](https://www.unrealengine.com/) |
| Animation caches and scene descriptions | [Alembic](https://www.alembic.io/) · [OpenUSD](https://openusd.org/) · [UsdPhysics](https://openusd.org/release/api/usd_physics_page_front.html) |
| Experiments and examples | [Interactive Graphics](https://interactive-graphics.de/) · [Ten Minute Physics](https://matthias-research.github.io/pages/tenMinutePhysics/index.html) · [David Li’s web demos](https://david.li/) · [SimpleSimulationEngine](https://github.com/ProkopHapala/SimpleSimulationEngine) · [NumericalProjectsCollections (community collection)](https://github.com/Leon-Zhaohw/NumericalProjectsCollections) |
| Build and run records | [Code Replicability in Computer Graphics](https://github.com/GraphicsReplicability/replicability.graphics) · [Replicability review data](https://github.com/GraphicsReplicability/sig20-paper-supplementary-materials) · [Reproduction log](guide.md#reproduction-log) |

**Replication across tools**  Units of length, mass, and time · Coordinate system and rotation order · Normal orientation and thickness · Mesh topology and material labels · Simulation time step and cache frame rate · Solver tolerances · Code version and data licenses
