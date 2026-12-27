# Terrain evolution and vegetation dynamics

[中文](../terrain.md) · [Home](../../README_EN.md) · [Research map](../../README_EN.md#research-map) · [Topic index](#topic-index) · [Books and surveys](#books-and-surveys) · [Courses and notes](#courses-and-notes) · [Open-source implementations](#open-source-implementations) · [Data and benchmarks](#data-and-benchmarks) · [Researchers and groups](people.md)

## Topic index

| Scales and settings | Processes | Representation and control |
| --- | --- | --- |
| Mountain ranges, drainage divides, and river valleys | [Tectonics and river incision](#tectonics-and-river-incision) · [Channels and alluvial landforms](#channels-and-alluvial-landforms) | [Surface representation and geometry](#surface-representation-and-geometry) · [Drainage extraction and terrain metrics](#drainage-extraction-and-terrain-metrics) |
| Rainfall, scour, and landslides | [Hydraulic erosion and sediment](#hydraulic-erosion-and-sediment) · [Hillslopes and weathering](#hillslopes-and-weathering) | [Shallow water](fluids.md#ocean-waves-and-shallow-water) · [Seepage and granular materials](mpm.md#pore-flow-and-wet-grains) |
| Sand dunes, snow cover, and glaciers | [Windblown sand, snow and ice](#windblown-sand-snow-and-ice) | [Dry sand rheology](mpm.md#dry-sand-and-continuum-rheology) · [Avalanches](mpm.md#snow-and-avalanches) |
| Terrain authoring and reconstruction | [Terrain generation and editing](#terrain-generation-and-editing) · [Inverse and data-driven terrain modeling](#inverse-and-data-driven-terrain-modeling) | [Data and benchmarks](#data-and-benchmarks) |
| Branches, leaves, roots, and whole-plant development | [Plant morphology and development](#plant-morphology-and-development) · [Environmental response and resource allocation](#environmental-response-and-resource-allocation) | [Plant reconstruction and editing](#plant-reconstruction-and-editing) |
| Branch motion and plant communities | [Branch and leaf mechanics in wind animation](#branch-and-leaf-mechanics-in-wind-animation) · [Plant communities and terrain feedback](#plant-communities-and-terrain-feedback) · [Vegetation combustion and wildfire](#vegetation-combustion-and-wildfire) | [Rods and hair](cloth.md#rods-and-hair) · [Smoke and combustion](fluids.md#smoke-and-combustion) |

**Researchers**  [Bedřich Beneš](people.md#p-benes-bedrich) · [Guillaume Cordonnier](people.md#p-cordonnier-guillaume)

## Landform evolution

| Process | State and drivers | Outputs and balances |
| --- | --- | --- |
| Tectonic uplift and erosion | Uplift rate, bedrock resistance to erosion, drainage area, and slope | Elevation, river networks, drainage divide migration, and basin outflow |
| Hillslope erosion and collapse | Soil and rock thickness, slope, moisture content, and internal friction angle | Runout distance, eroded volume, and deposit morphology |
| Sediment transport by water | Water depth, flow velocity, suspended sediment concentration, and erodible layer thickness | Solid material at the surface, suspended load, bed load, and sediment export across boundaries |
| Windblown sand | Near-surface wind speed, sand supply, entrainment threshold, and vegetation cover | Sediment flux, dune migration, and bedrock abrasion |
| Snow and glaciers | Accumulation, ablation, ice thickness, sliding, and basal conditions | Mass balance, glacier tongue position, and trough cross section |

**Researchers**  [Éric Galin](people.md#p-galin-eric)

### Surface representation and geometry

| Discretization | Selected work | Geometry and updates |
| --- | --- | --- |
| Elevation rasters | Miller (1986) · [The definition and rendering of terrain maps](https://doi.org/10.1145/15886.15890) | Map each horizontal location to a single elevation |
| Irregular meshes | Braun, Sambridge (1997) · [Modelling landscape evolution on geological time scales: a new method based on irregular spatial discretization](https://doi.org/10.1046/j.1365-2117.1997.00030.x) | Simulate long-term landscape evolution with nonuniform spatial discretization |
| Nested grids | Losasso, Hoppe (2004) · [Geometry clipmaps: terrain rendering using nested regular grids](https://doi.org/10.1145/1015706.1015799) | Update multiscale elevations as the viewpoint moves |
| Complex strata | Peytavie et al. (2009) · [Arches: a Framework for Modeling Complex Terrains](https://doi.org/10.1111/j.1467-8659.2009.01385.x) | Represent arches, overhangs, and multiple layers |
| Deforming meshes | Tychonievich, Jones (2010) · [Delaunay deformable mesh for the weathering and erosion of 3D terrain](https://doi.org/10.1007/s00371-010-0506-2) | Delaunay meshes for three-dimensional erosion and weathering |
| Volumetric terrain | Becher et al. (2017) · [Feature-based volumetric terrain generation](https://doi.org/10.1145/3023368.3023383) | Build three-dimensional volumes from terrain features |
| Multilayer landscapes | Argudo et al. (2017) · [Coherent multi-layer landscape synthesis](https://doi.org/10.1007/s00371-017-1393-6) | Keep bedrock, surface, and overlying layers consistent |
| Local implicit details | Paris et al. (2019) · [Terrain Amplification with Implicit 3D Features](https://doi.org/10.1145/3342765) | Add three-dimensional features to a height field |

**Researchers**  [Adrien Peytavie](people.md#p-peytavie-adrien)

**See also**  [Geometry and state representations](models.md#geometry-and-state-representations) · [Grid and mesh discretization](models.md#grid-and-mesh-discretization)

### Drainage extraction and terrain metrics

| Property | Selected work | Computation |
| --- | --- | --- |
| D8 flow direction | O'Callaghan, Mark (1984) · [The extraction of drainage networks from digital elevation data](https://doi.org/10.1016/s0734-189x%2884%2980011-0) | Choose the steepest downhill slope among the eight neighbors |
| Multiple flow directions | Quinn et al. (1991) · [The prediction of hillslope flow paths for distributed hydrological modelling using digital terrain models](https://doi.org/10.1002/hyp.3360050106) | Split flow among downstream cells using weights based on slope and other factors |
| Continuous flow direction (D∞) | Tarboton (1997) · [A new method for the determination of flow directions and upslope areas in grid digital elevation models](https://doi.org/10.1029/96wr03137) | Distribute flow to neighboring cells using the steepest descent direction on local triangular facets |
| Flat areas | Garbrecht, Martz (1997) · [The assignment of drainage direction over flat surfaces in raster digital elevation models](https://doi.org/10.1016/s0022-1694%2896%2903138-1) | Determine drainage order in regions of equal elevation |
| Channel carving and drainage | Soille et al. (2003) · [Carving and adaptive drainage enforcement of grid digital elevation models](https://doi.org/10.1029/2002wr001879) | Modify the digital elevation model to connect flow paths to downstream outlets |
| Priority-Flood | Barnes et al. (2014) · [Priority-flood: An optimal depression-filling and watershed-labeling algorithm for digital elevation models](https://doi.org/10.1016/j.cageo.2013.04.024) | Fill depressions and label watersheds using a priority queue |
| GPU flow routing | Jain et al. (2024) · [FastFlow: GPU Acceleration of Flow and Depression Routing for Landscape Simulation](https://doi.org/10.1111/cgf.15243) | Compute flow directions and route drainage through depressions in parallel |
| Height above nearest drainage (HAND) | Nobre et al. (2011) · [Height Above the Nearest Drainage – a hydrologically relevant new terrain model](https://doi.org/10.1016/j.jhydrol.2011.03.051) | Use the hydrologically connected drainage cell as a local elevation reference |
| Drainage divides | Scherler, Schwanghart (2020) · [Drainage divide networks – Part 1: Identification and ordering in digital elevation models](https://doi.org/10.5194/esurf-8-245-2020) | Extract and classify drainage divide networks |
| Mountain morphology | Argudo et al. (2019) · [Orometry-based terrain analysis and synthesis](https://doi.org/10.1145/3355089.3356535) | Analyze and synthesize mountain terrain from peaks, saddles, and their spatial relationships |
| Terrain perception | Rajasekaran et al. (2022) · [PTRM: Perceived Terrain Realism Metric](https://doi.org/10.1145/3514244) | Evaluate terrain appearance by perceived realism |

### Tectonics and river incision

| Process | Selected work | Mechanism |
| --- | --- | --- |
| Stream erosion | Kelley et al. (1988) · [Terrain simulation using a model of stream erosion](https://doi.org/10.1145/378456.378519) | Drainage networks guide valley formation |
| Stream power model | Whipple, Tucker (1999) · [Dynamics of the stream‐power river incision model: Implications for height limits of mountain ranges, landscape response timescales, and research needs](https://doi.org/10.1029/1999jb900120) | Drainage area, local slope, and erodibility determine the incision rate |
| Implicit solution | Braun, Willett (2013) · [A Very Efficient O(n), Implicit and Parallel Method to Solve the Stream Power Equation Governing Fluvial Incision and Landscape Evolution](https://www.sciencedirect.com/science/article/abs/pii/S0169555X12004618) | Update elevations in dependency order along the flow graph |
| Uplift and erosion | Cordonnier et al. (2016) · [Large Scale Terrain Generation from Tectonic Uplift and Fluvial Erosion](https://doi.org/10.1111/cgf.12820) | Tectonic uplift and river incision jointly shape mountain ranges |
| Subsurface structure | Cordonnier et al. (2018) · [Sculpting Mountains: Interactive Terrain Modeling Based on Subsurface Geology](https://doi.org/10.1109/tvcg.2017.2689022) | Control mountain forms through stratigraphic geometry and lithology |
| Plate evolution | Cortial et al. (2019) · [Procedural Tectonic Planets](https://doi.org/10.1111/cgf.13614) | Generate tectonic plates and landforms at planetary scale |

### Channels and alluvial landforms

| Feature | Selected work | Algorithms and phenomena |
| --- | --- | --- |
| Drainage divides and valleys | Belhadj, Audibert (2005) · [Modeling landscapes with ridges and rivers: bottom up approach](https://doi.org/10.1145/1101389.1101479) | Construct ridgelines and channels jointly |
| River classification | Rosgen (1994) · [A classification of natural rivers](https://doi.org/10.1016/0341-8162%2894%2990001-9) | Slope, sinuosity, and cross-sectional features |
| Alluvial rivers | Church (2006) · [BED MATERIAL TRANSPORT AND THE MORPHOLOGY OF ALLUVIAL RIVER CHANNELS](https://doi.org/10.1146/annurev.earth.33.092203.122721) | Bed material transport and channel morphology |
| Hydrology-based generation | Génevaux et al. (2013) · [Terrain generation using procedural models based on hydrology](https://doi.org/10.1145/2461912.2461996) | Build valleys and adjacent divides from a drainage graph |
| River animation | Yu et al. (2009) · [Scalable real‐time animation of rivers](https://doi.org/10.1111/j.1467-8659.2009.01363.x) | Multiscale water surface motion guided by the river channel |
| Waterfalls | Emilien et al. (2015) · [Interactive Procedural Modelling of Coherent Waterfall Scenes](https://doi.org/10.1111/cgf.12515) | Coordinate elevation drops, flow paths, and surrounding geometry |
| Riverscapes | Peytavie et al. (2019) · [Procedural Riverscapes](https://doi.org/10.1111/cgf.13814) | River channels, floodplains, and surrounding landforms |
| Meanders | Paris et al. (2023) · [Authoring and Simulating Meandering Rivers](https://doi.org/10.1145/3618350) | Edit channel paths and simulate meander migration |

### Hydraulic erosion and sediment

| Model | Selected work | Material exchange and computation |
| --- | --- | --- |
| Erosion and deposition | Roudier et al. (1993) · [Landscapes Synthesis Achieved through Erosion and Deposition Process Simulation](https://doi.org/10.1111/1467-8659.1230375) | Flow transports and redeposits surface material |
| Velocity fields | Chiba et al. (1998) · [An erosion model based on velocity fields for the visual simulation of mountain scenery](https://doi.org/10.1002/%28sici%291099-1778%281998100%299:4%3C185::aid-vis178%3E3.0.co%3B2-2) | Drive surface erosion with local flow velocity |
| Hydrodynamics | Beneš (2006) · [Physically-Based Hydraulic Erosion](https://www.cs.purdue.edu/cgvlab/www/publications/Benes06SCCG/) | Three-dimensional water flow, erodible terrain, and sediment |
| Shallow water on the GPU | Mei et al. (2007) · [Fast Hydraulic Erosion Simulation and Visualization on GPU](https://doi.org/10.1109/pg.2007.15) | Use virtual pipes to update water flux and sediment load between adjacent cells |
| SPH | Krištof et al. (2009) · [Hydraulic Erosion Using Smoothed Particle Hydrodynamics](https://doi.org/10.1111/j.1467-8659.2009.01361.x) | Transport sediment through interactions between fluid particles and the ground |
| Tile refinement | Vanek et al. (2011) · [Large-Scale Physics-Based Terrain Editing Using Adaptive Tiles on the GPU](https://doi.org/10.1109/mcg.2011.66) | Adaptive GPU tiling and local terrain editing |
| Interactive erosion | Schott et al. (2023) · [Large-scale Terrain Authoring through Interactive Erosion Simulation](https://doi.org/10.1145/3592787) | Control erosion over large landscapes |
| Multiscale refinement | Schott et al. (2024) · [Terrain Amplification using Multi Scale Erosion](https://doi.org/10.1145/3658200) | Generate finer landforms through erosion at multiple scales |
| Analytical approximations | Tzathas et al. (2024) · [Physically‐based analytical erosion for fast terrain generation](https://doi.org/10.1111/cgf.15033) | Approximate physical erosion processes for fast height field synthesis |
| Stochastic transport | McDonald, Cordonnier (2026) · [Stochastic geomorphological transport for terrain erosion simulation](https://erosiv.studio/publications/stochastic-geomorphological-transport) | Stochastic transport and deposition trajectories that account for momentum |

**See also**  [Fluid particles](sph.md#pressure-and-incompressibility) · [Sediment and multiphase granular flow](coupling.md#sediment-and-multiphase-granular-flow) · [Multiscale computation](solvers.md#reduction-adaptivity-and-parallel-computing) · [Shallow-water waves](fluids.md#ocean-waves-and-shallow-water) · [Wet grains](mpm.md#pore-flow-and-wet-grains)

### Hillslopes and weathering

| Phenomenon | Selected work | Process |
| --- | --- | --- |
| Thermal weathering and slope relaxation | Musgrave et al. (1989) · [The synthesis and rendering of eroded fractal terrains](https://doi.org/10.1145/74334.74337) | Redistribute loose material on fractal terrain according to slope |
| Debris-flow incision | Stock, Dietrich (2003) · [Valley incision by debris flows: Evidence of a topographic signature](https://doi.org/10.1029/2001wr001057) | Identify the influence of debris flows from valley morphology |
| Rock abrasion | Jones et al. (2010) · [Directable Weathering of Concave Rock Using Curvature Estimation](https://doi.org/10.1109/tvcg.2009.39) | Use curvature to control weathering in concave areas |
| Rock piles | Peytavie et al. (2009) · [Procedural Generation of Rock Piles using Aperiodic Tiling](https://doi.org/10.1111/j.1467-8659.2009.01557.x) | Aperiodic tiling and rock placement |
| Seepage-induced failure | Wang et al. (2021) · [Visual Simulation of Soil-Structure Destruction with Seepage Flows](https://doi.org/10.1145/3480141) | Feedback between soil structure, saturation, and deformation |
| Steep-slope erosion | Jain et al. (2024) · [Efficient Debris-flow Simulation for Steep Terrain Erosion](https://doi.org/10.1145/3658213) | Simulate debris flows and material transport on steep terrain |

### Windblown sand, snow and ice

| Phenomenon | Selected work | Drivers and outputs |
| --- | --- | --- |
| Sand ripples and dunes | Miao et al. (2001) · [Computer simulation of aeolian sand ripples and dunes](https://doi.org/10.1016/s0375-9601%2801%2900525-4) | Formation of wind-driven ripples and dunes |
| Wind erosion and abrasion | Paris et al. (2019) · [Desertscape Simulation](https://doi.org/10.1111/cgf.13815) | Adjust near-surface winds to terrain relief, transport sand, and abrade bedrock |
| Snow cover | Germer et al. (2011) · [Lagrangian Coherent Structures with Guaranteed Material Separation](https://doi.org/10.1111/j.1467-8659.2011.01925.x) | Approximate local redistribution of snow by diffusion |
| Snow cover and avalanches | Cordonnier et al. (2018) · [Interactive Generation of Time‐evolving, Snow‐Covered Landscapes with Avalanches](https://doi.org/10.1111/cgf.13379) | Simulate the evolution and downslope movement of snow cover |
| Glacier evolution | Argudo et al. (2020) · [Simulation, modeling and authoring of glaciers](https://doi.org/10.1145/3414685.3417855) | Glacial accumulation, ice flow, and shape editing |
| Glacial erosion | Cordonnier et al. (2023) · [Forming Terrains by Glacial Erosion](https://www.cs.purdue.edu/cgvlab/www/publications/Cordonnier_2023_ToG/) | Shape troughs and mountain terrain through glacial motion |
| Powder clouds | Nascimento et al. (2025) · [Digital Animation of Powder-Snow Avalanches](https://doi.org/10.1145/3730862) | Avalanche fronts and suspended snow particle motion |

### Terrain generation and editing

| Control input | Selected work | Result |
| --- | --- | --- |
| Fractal constraints | Belhadj (2007) · [Terrain modeling: a constrained fractal model](https://doi.org/10.1145/1294685.1294717) | Constrained elevations and stochastic detail |
| Vector curves | Bruneton, Neyret (2008) · [Real‐Time Rendering and Editing of Vector‐based Terrains](https://doi.org/10.1111/j.1467-8659.2008.01128.x) | Blend linear features such as roads and rivers into the surrounding terrain |
| Contour sketches | Gain et al. (2009) · [Terrain sketching](https://doi.org/10.1145/1507149.1507155) | Edit ridgelines in projected views |
| Feature lines | Hnaidi et al. (2010) · [Feature based terrain generation using diffusion equation](https://doi.org/10.1111/j.1467-8659.2010.01806.x) | Interpolate terrain constraints by solving a diffusion equation |
| Feature primitives | Génevaux et al. (2015) · [Terrain Modelling from Feature Primitives](https://doi.org/10.1111/cgf.12530) | Combine peaks, ridges, and valleys |
| Gradients | Guérin et al. (2022) · [Gradient Terrain Authoring](https://doi.org/10.1111/cgf.14460) | Edit local slope direction and magnitude |
| Vector primitives | Perche et al. (2025) · [Vector‐Based Terrain Modelling](https://doi.org/10.1111/cgf.70160) | Generate editable terrain from vector representations |
| Contour lines | Huftier et al. (2026) · [Terrain Synthesis and Authoring based on Iso‐Contours](https://doi.org/10.1111/cgf.70389) | Control terrain shape with elevation contours |

**Researchers**  [Éric Guérin](people.md#p-guerin-eric)

### Inverse and data-driven terrain modeling

| Input | Selected work | Result |
| --- | --- | --- |
| Elevation samples | Zhou et al. (2007) · [Terrain Synthesis from Digital Elevation Models](https://doi.org/10.1109/tvcg.2007.1027) | Reuse terrain patches and local features |
| Sketches and examples | Guérin et al. (2017) · [Interactive example-based terrain authoring with conditional generative adversarial networks](https://doi.org/10.1145/3130800.3130804) | Synthesize height fields with a conditional generative network |
| Aerial imagery | Argudo et al. (2018) · [Terrain Super‐resolution through Aerial Imagery and Fully Convolutional Networks](https://doi.org/10.1111/cgf.13345) | Increase the spatial resolution of terrain |
| Multiple landform types | Zhao et al. (2019) · [Multi-theme generative adversarial terrain amplification](https://doi.org/10.1145/3355089.3356553) | Condition terrain detail enhancement on landform type |
| Elevation constraints | Scott, Dodgson (2021) · [Example-based terrain synthesis with pit removal](https://doi.org/10.1016/j.cag.2021.06.012) | Example-based synthesis with drainage pit removal |
| Diffusion models | Lochner et al. (2023) · [Interactive Authoring of Terrain using Diffusion Models](https://doi.org/10.1111/cgf.14941) | Control terrain generation interactively |
| Inverse erosion | Yang et al. (2024) · [Unerosion: Simulating Terrain Evolution Back in Time](https://doi.org/10.1111/cgf.15182) | Estimate past landforms using present-day terrain as a constraint |
| Graph from a single example | Liu, Benes (2025) · [Single‐Shot Example Terrain Sketching by Graph Neural Networks](https://doi.org/10.1111/cgf.15281) | Control terrain generation through relationships in the sketch |
| Terrain imagery | Jain et al. (2026) · [Pixels2Peaks: Converting Terrain Images to Heightmaps](https://doi.org/10.1145/3811288) | Recover height maps from images |

**See also**  [Images and volume data](inverse.md#images-and-volume-data) · [Neural operators](learning.md#neural-operators) · [Reconstruction from observations](learning.md#video-sound-and-parameter-inference)

## Growth and wind-driven motion

| Scale | State | Drivers |
| --- | --- | --- |
| Organs and branches | Buds, internodes, branching order, inflorescences, leaves, and roots | Developmental rules, tropisms, light, and resource allocation |
| Branches and crowns | Cross sections, stiffness, damping, occlusion, and connectivity | Gravity, aerodynamic drag, local turbulence, and contact |
| Communities and landscapes | Individual locations, species, ages, and canopy cover | Competition, climate, moisture, terrain, and disturbance |
| Vegetation and fire | Fuel load, moisture content, temperature, and damaged geometry | Heat transfer, combustion, wind, and spotting |

**Researchers**  [John Keyser](people.md#p-keyser-john) · [Dominik L. Michels](people.md#p-michels-dominik) · [Wojtek Palubicki](people.md#p-palubicki-wojtek) · [Sören Pirk](people.md#p-pirk-soren) · [Przemysław Prusinkiewicz](people.md#p-prusinkiewicz-przemysaw)

### Plant morphology and development

| Representation | Selected work | Structure and rules |
| --- | --- | --- |
| Parametric branching | Honda (1971) · [Description of the form of trees by the parameters of the tree-like body: Effects of the branching angle and the branch length on the shape of the tree-like body](https://doi.org/10.1016/0022-5193%2871%2990191-3) | Branch lengths and angles determine tree shape |
| Developmental models | Prusinkiewicz et al. (1988) · [Developmental Models of Herbaceous Plants for Computer Imagery Purposes](https://algorithmicbotany.org/papers/developmental.sig1988.pdf) | Rewrite organs and internodes in parallel using L-systems |
| Plant architecture | de Reffye et al. (1988) · [Plant models faithful to botanical structure and development](https://doi.org/10.1145/378456.378505) | Organize plant organs according to botanical development |
| Interactive modeling | Lintermann, Deussen (1999) · [Interactive modeling of plants](https://doi.org/10.1109/38.736469) | Combine generative components and parameters |
| Inflorescences | Ijiri et al. (2005) · [Floral diagrams and inflorescences: interactive flower modeling using botanical structural constraints](https://doi.org/10.1145/1073204.1073253) | Floral diagrams and plant organ hierarchies |
| Leaf venation | Runions et al. (2005) · [Modeling and Visualization of Leaf Venation Patterns](https://www.algorithmicbotany.org/papers/venation.sig2005.pdf) | Simulate auxin source distribution, leaf expansion, and vein branching |
| Graph rewriting | Kurth et al. (2005) · [Relational Growth Grammars – A Graph Rewriting Approach to Dynamical Systems with a Dynamical Structure](https://doi.org/10.1007/11527800_5) | Apply growth grammars to explicit plant topology |
| Space colonization | Runions et al. (2007) · [Modeling Trees with a Space Colonization Algorithm](https://www.algorithmicbotany.org/papers/colonization.egwnp2007.pdf) | Determine branch growth directions from spatial attraction points |
| Self-organization | Palubicki et al. (2009) · [Self-organizing tree models for image synthesis](https://wp.faculty.wmi.amu.edu.pl/Self.html) | Local competition for space, bud activation, and resource allocation |
| Morphogenesis | Pirk et al. (2012) · [Capturing and animating the morphogenesis of polygonal tree models](https://doi.org/10.1145/2366145.2366188) | Recover and animate growth from static tree models |
| Climbing plants | Hädrich et al. (2017) · [Interactive Modeling and Authoring of Climbing Plants](https://doi.org/10.1111/cgf.13106) | Guide stem and vine growth along supporting geometry |

**Researchers**  [Adam Runions](people.md#p-runions-adam)

**Research groups**  [Algorithmic Botany · University of Calgary](people.md#g-calgary)

### Environmental response and resource allocation

| Process | Selected work | Growth feedback |
| --- | --- | --- |
| Open L-systems | Měch, Prusinkiewicz (1996) · [Visual Models of Plants Interacting with Their Environment](https://www.algorithmicbotany.org/papers/enviro.sig96.pdf) | Exchange information between environmental queries, organ growth, and spatial occupancy |
| Canopy radiation | Soler et al. (2003) · [An efficient instantiation algorithm for simulating radiant energy transfer in plant models](https://doi.org/10.1145/636886.636890) | Branch and leaf geometry and irradiance |
| Morphological plasticity | Pirk et al. (2012) · [Plastic trees: interactive self-adapting botanical tree models](https://doi.org/10.1145/2185520.2185546) | Reorganization of branching structure after environmental changes |
| Wind and competition for light | Eloy et al. (2017) · [Wind loads and competition for light sculpt trees into self-similar structures](https://doi.org/10.1038/s41467-017-00995-6) | Mechanical loading, competition for light, and self-similarity in tree form |
| Tropisms and elasticity | Moulia et al. (2022) · [The shaping of plant axes and crowns through tropisms and elasticity: an example of morphogenetic plasticity beyond the shoot apical meristem](https://doi.org/10.1111/nph.17913) | Growth regulation and bending under self-weight |
| Root reconstruction | Ying Zheng et al. (2011) · [Detailed reconstruction of 3D plant root shape](https://doi.org/10.1109/iccv.2011.6126475) | Constrain root geometry using measured three-dimensional shapes |
| Root–shoot coordination | Li et al. (2023) · [Rhizomorph: The Coordinated Function of Shoots and Roots](https://doi.org/10.1145/3592145) | Share resources between aboveground and belowground organs |
| Branch parameters | Nauber et al. (2024) · [Parametrization of biological assumptions to simulate growth of tree branching architectures](https://doi.org/10.1093/treephys/tpae045) | Parameterization of growth assumptions and branch development |
| Canopy lighting | Nauber, Mäder (2025) · [Light Distribution Models for Tree Growth Simulation](https://doi.org/10.1111/cgf.15268) | Growth responses under different models of light distribution |

### Plant reconstruction and editing

| Input | Selected work | Output |
| --- | --- | --- |
| Three-dimensional scans | Xu et al. (2007) · [Knowledge and heuristic-based modeling of laser-scanned trees](https://doi.org/10.1145/1289603.1289610) | Recover trunks and branches from scanned points |
| Sketches | Chen et al. (2008) · [Sketch-based tree modeling using Markov random field](https://doi.org/10.1145/1409060.1409062) | Estimate tree structure with a Markov random field |
| Point clouds | Livny et al. (2010) · [Automatic reconstruction of tree skeletal structures from point clouds](https://doi.org/10.1145/1882261.1866177) | Branch skeletons and connectivity |
| Simulation-ready assets | Zhao, Barbič (2013) · [Interactive authoring of simulation-ready plants](https://doi.org/10.1145/2461912.2461961) | Organize geometry, mechanical material properties, and simulation degrees of freedom |
| Terrestrial LiDAR | Raumonen et al. (2013) · [Fast Automatic Precision Tree Models from Terrestrial Laser Scanner Data](https://doi.org/10.3390/rs5020491) | Quantitative structure models and wood volume |
| Branch graphs | Guo et al. (2020) · [Inverse Procedural Modeling of Branching Structures by Inferring L-Systems](https://doi.org/10.1145/3394105) | Infer L-systems from existing topology |
| Multiple views | Guo et al. (2020) · [Realistic Procedural Plant Modeling from Multiple View Images](https://doi.org/10.1109/tvcg.2018.2869784) | Parametric procedural plant models |
| Single photograph | Li et al. (2021) · [Learning to reconstruct botanical trees from single images](https://doi.org/10.1145/3478513.3480525) | Estimate tree branching and spatial structure |
| Point cloud decomposition | Liu et al. (2021) · [TreePartNet: neural decomposition of point clouds for 3D tree reconstruction](https://doi.org/10.1145/3478513.3480486) | Recover topology from individual branch instances |
| Symbol sequences | Lee et al. (2023) · [Latent L-systems: Transformer-based Tree Generator](https://doi.org/10.1145/3627101) | Generate L-system expressions with a Transformer |
| Sketches and growth | Butler et al. (2026) · [Sketch2Growth: Generating Stochastic, Evolving Branching Shapes From a Single Sketch](https://doi.org/10.1111/cgf.70593) | Generate stochastic branching processes from sketches |
| 3D Gaussians | Luo, Umetani (2026) · [LeafFit: Plant Assets Creation from 3D Gaussian Splatting](https://doi.org/10.1111/cgf.70374) | Fit plant assets to reconstructed representations |

**Researchers**  [Oliver Deussen](people.md#p-deussen-oliver)

### Branch and leaf mechanics in wind animation

| Representation | Selected work | Motion |
| --- | --- | --- |
| Levels of detail | Beaudoin, Keyser (2004) · [Simulation Levels of Detail for Plant Motion](https://diglib.eg.org/items/dc5c410b-1613-406e-98d3-062f934cf0e1) | Merge dynamic degrees of freedom from branch tips toward the trunk |
| Procedural wind | Zioma (2007) · [GPU-Generated Procedural Wind Animations for Trees](https://developer.nvidia.com/gpugems/gpugems3/part-i-geometry/chapter-6-gpu-generated-procedural-wind-animations-trees) | Generate swaying motion on the GPU using the branch hierarchy |
| Physical guidance | Habel et al. (2009) · [Physically Guided Animation of Trees](https://doi.org/10.1111/j.1467-8659.2009.01391.x) | Derive wind animation from loads and tree geometry |
| Wind projection basis | Diener et al. (2009) · [Wind projection basis for real‐time animation of trees](https://doi.org/10.1111/j.1467-8659.2009.01393.x) | Project wind loads onto a precomputed response basis |
| Large and small eddies | Selino, Jones (2012) · [Large and Small Eddies Matter: Animating Trees in Wind Using Coarse Fluid Simulation and Synthetic Turbulence](https://doi.org/10.1111/j.1467-8659.2012.03232.x) | Drive crown motion with coarse wind fields and synthetic turbulence |
| Leaf drying | Jeong et al. (2013) · [Simulation of Morphology Changes in Drying Leaves](https://doi.org/10.1111/cgf.12009) | Shrinkage and changes in leaf shape due to water loss |
| Stress and development | Pirk et al. (2014) · [Windy trees: computing stress response for developmental tree models](https://storage.googleapis.com/pirk.io/papers/Pirk.etal-2014-WindyTrees.pdf) | Branch stress and developmental tree models |
| Biomechanical materials | Wang et al. (2017) · [Botanical materials based on biomechanics](https://doi.org/10.1145/3072959.3073655) | Build plant mechanics models from structural and material properties |
| Interactive animation | Quigley et al. (2018) · [Real-Time Interactive Tree Animation](https://doi.org/10.1109/tvcg.2017.2661308) | Loads and real-time tree motion |

**See also**  [Elastic rods](cloth.md#centerlines-cross-sections-and-material-frames) · [Model reduction for solids](solids.md#modes-subspaces-and-hyper-reduction) · [Aerodynamic and combustion sounds](sound.md#aeroacoustics-and-combustion)

### Plant communities and terrain feedback

| Scale | Selected work | Interaction and control |
| --- | --- | --- |
| Competition between individuals | Deussen et al. (1998) · [Realistic Modeling and Rendering of Plant Ecosystems](https://www.graphics.stanford.edu/papers/ecosys/) | Competition for space and the resulting vegetation distribution |
| Landscapes and erosion | Cordonnier et al. (2017) · [Authoring landscapes by combining ecosystem and terrain erosion simulation](https://doi.org/10.1145/3072959.3073667) | Vegetation distribution and terrain erosion evolve together |
| Painting plant communities | Gain et al. (2017) · [EcoBrush: Interactive Control of Visually Consistent Large-Scale Ecosystems](https://doi.org/10.1111/cgf.13107) | Specify plant communities interactively according to local habitat |
| Forest management and growth | Makowski et al. (2019) · [Synthetic silviculture: multi-scale modeling of plant ecosystems](https://doi.org/10.1145/3306346.3323039) | Multiscale tree development, competition, and community structure |
| Large-scale landscapes | Kapp et al. (2020) · [Data-driven authoring of large-scale ecosystems](https://doi.org/10.1145/3414685.3417848) | Infer the spatial distribution of vegetation from examples |
| Flora and fauna | Ecormier-Nocca et al. (2021) · [Authoring consistent landscapes with flora and fauna](https://doi.org/10.1145/3450626.3459952) | Constrain plant habitats and animal activity |
| Urban forests | Niese et al. (2022) · [Procedural Urban Forestry](https://doi.org/10.1145/3502220) | Place trees along streets and around buildings |
| Climate response | Pałubicki et al. (2022) · [Ecoclimates: climate-response modeling of vegetation](https://doi.org/10.1145/3528223.3530146) | Changes in vegetation form and distribution with climate |
| Interactive control | Louis-Itty et al. (2026) · [Interactive Control of Large-Scale Ecosystem Simulation](https://doi.org/10.1145/3842499) | Adjust community dynamics in large-scale ecosystem simulations |
| Wood decay | Yang et al. (2026) · [Woodstock: Interactive Modeling of Fungal Wood Decay](https://s2026.conference-schedule.org/presentation/?id=papers_1334&sess=sess103) | Couple decay progression, wood properties, and the mechanics of fiber bundles to simulate patterns of decomposition |

### Vegetation combustion and wildfire

| Scale | Selected work | Exchange processes |
| --- | --- | --- |
| Individual plants | Pirk et al. (2017) · [Interactive wood combustion for botanical tree models](https://doi.org/10.1145/3130800.3130814) | Wood combustion, loss of material, and heat exchange |
| Forest stands | Hädrich et al. (2021) · [Fire in paradise: mesoscale simulation of wildfires](https://wp.faculty.wmi.amu.edu.pl/papers/Haedrich.etal-2021-Wildfires.pdf) | Mesoscale vegetation combustion, wind, and fire spread |
| Fuel structure | Kokosza et al. (2024) · [Scintilla: Simulating Combustible Vegetation for Wildfires](https://doi.org/10.1145/3658192) | Structure and simulation of combustible vegetation |
| Wildland–urban interface | Wrede et al. (2026) · [Flamescapes: Simulating the Wildlandfire Urban Interface](https://helgewrede.github.io/flamescapes/) | Fire spread between forests, buildings, and surrounding fuels |

**See also**  [Multiphysics coupling](coupling.md#multiphysics-coupling-and-phase-change) · [Reactions and combustion](coupling.md#reactions-and-combustion) · [Environmental sounds and fluids](sound.md#from-motion-to-sound)

<a name="software-and-tests"></a>

## Data and benchmarks

| Scenes and data | Controlled variables | Metrics |
| --- | --- | --- |
| [OpenTopography](https://www.opentopography.org/start) · [Elevation models for reproducible evaluation](https://doi.org/10.1080/15230406.2020.1830856) | Match map projection, horizontal and vertical units, sample spacing, and no-data masks | Elevation spectrum, slope distribution, ridgelines, and local curvature |
| Flat surface, closed basin, and terrain with two outlets | Rainfall, boundary hydraulic head, cell adjacency, and depression-filling strategy | Drainage area, spill points, flow cycles, and water balance |
| Bedrock channels | Constant uplift rate U, erodibility K, and exponents m and n | Check U = K Aᵐ Sⁿ in steady-state reaches, where A is drainage area and S is slope |
| Sudden water release on a slope and sediment export | Water volume, material density, porosity, bedrock, and loose surface layer | Surface material loss, increase in suspended sediment, deposition, and net sediment export |
| Glaciers and dunes | Accumulation and ablation zones, or prevailing wind direction, sand supply, and substrate | Glacier tongue length, trough profiles, lateral dune migration, and mass balance |
| [Evaluation of tree structure reconstruction](https://doi.org/10.1093/aob/mcu062) | Keep sampling, occlusion, and geometric scale fixed | Skeletal connectivity, branch length and diameter distributions, and fraction of missed branches |
| [ICTree](https://doi.org/10.1145/3478513.3480519) · Individual plant growth | Vary competition intensity with fixed growth rules, light field, and random seed | Perceived appearance, branching order, projected crown area, and fraction exposed to light |
| Cantilever branch and wind gusts | Branch length, second moment of area, elastic modulus, and damping | Static deflection, natural frequencies, phase, and discontinuities at level-of-detail transitions |
| Communities and wildfires | Use multiple random seeds with the same terrain, fuels, and wind direction | Density, species composition, fire front arrival time, and burned area |

## Books and surveys

| Category | Reference |
| --- | --- |
| Geomorphology | Anderson, Anderson (2010) · [Geomorphology: The Mechanics and Chemistry of Landscapes](https://doi.org/10.1017/cbo9780511794827) |
| Landscape evolution models | Tucker, Hancock (2010) · [Modelling landscape evolution](https://doi.org/10.1002/esp.1952) |
| Terrain modeling | Galin et al. (2019) · [A Review of Digital Terrain Modeling](https://diglib.eg.org/items/47f03175-46e8-44e8-94ef-663bef354d1c) |
| Terrain analysis | Argudo et al. (2025) · [Terrain descriptors for landscape synthesis, analysis and simulation](https://doi.org/10.1111/cgf.70080) |
| Algorithmic botany | Prusinkiewicz, Lindenmayer (1990) · [The Algorithmic Beauty of Plants](https://algorithmicbotany.org/papers/abop/abop.pdf) |
| Plant development | Prusinkiewicz (1998) · [Modeling of spatial structure and development of plants: a review](https://doi.org/10.1016/s0304-4238%2898%2900084-3) |
| Representations of plant architecture | Godin (2000) · [Representing and encoding plant architecture: A review](https://doi.org/10.1051/forest:2000132) |
| Functional–structural modeling | Godin, Sinoquet (2005) · [Functional–structural plant modelling](https://doi.org/10.1111/j.1469-8137.2005.01445.x) |
| Plant reconstruction | Okura (2022) · [3D modeling and reconstruction of plants and trees: A cross-cutting review across computer graphics, vision, and plant phenotyping](https://doi.org/10.1270/jsbbs.21074) |

## Courses and notes

- Galin · [Erosion Simulation](https://perso.liris.cnrs.fr/eric.galin/M2/Landscapes/3-erosion-simulation.pdf)
- Algorithmic Botany · [L-Systems: From the Theory to Visual Models of Plants](https://algorithmicbotany.org/papers/sigcourse.2003/2-1-lsystems.pdf) · [Papers and courses](https://algorithmicbotany.org/papers/)
- [L-studio user guide](https://www.algorithmicbotany.org/lstudio/whatis.html) · [PlantGL tutorial](https://plantgl.readthedocs.io/en/latest/)

## Open-source implementations

| Project | Model |
| --- | --- |
| [Fastscape](https://github.com/fastscape-lem/fastscape) · [Landlab](https://github.com/landlab/landlab) | Flow routing, river incision, hillslope diffusion, and long-term landscape evolution |
| [TopoToolbox](https://github.com/wschwanghart/topotoolbox) · [RichDEM](https://github.com/r-barnes/richdem) | Watershed delineation, terrain analysis, and depression handling |
| [OpenAlea L-Py](https://github.com/openalea/lpy) · [PlantGL](https://github.com/openalea/plantgl) | L-system rewriting, organ geometry, and visualization |
| [CPlantBox](https://github.com/Plant-Root-Soil-Interactions-Modelling/CPlantBox) | Root systems, growth, water and carbon transport |
| [DisMech](https://github.com/structurescomp/dismech-rods) | Tests for elastic rods, branch bending, and torsion |

[Topic index](#topic-index) · [Courses and lectures](courses.md#courses-by-topic) · [Paper search](literature.md#conferences-journals-and-search) · [Software and tools](software.md) · [Researchers and groups](people.md) · [Home](../../README_EN.md)
