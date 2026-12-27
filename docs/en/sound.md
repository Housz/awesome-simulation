# Physics-based sound synthesis

[中文](../sound.md) · [Home](../../README_EN.md) · [Research map](../../README_EN.md#research-map) · [Topic index](#topic-index) · [Books and surveys](#books-and-surveys) · [Courses and notes](#courses-and-notes) · [Open-source implementations](#open-source-implementations) · [Data and benchmarks](#data-and-benchmarks) · [Researchers and groups](people.md)

## Topic index

| Sources and tasks | Source models | Transfer and inverse problems |
| --- | --- | --- |
| Tapping, impacts, rolling, and friction | [From motion to sound](#from-motion-to-sound) · [Impact and sustained contact](#impact-and-sustained-contact) | [Vibration modes and reduction](#vibration-modes-and-reduction) · [Sound radiation and transfer](#sound-radiation-and-transfer) |
| Shells, rods, cloth, and fracture | [Thin structures and fracture](#thin-structures-and-fracture) | [Moving boundaries and wave sources](#moving-boundaries-and-wave-sources) · [Rods and hair](cloth.md#rods-and-hair) |
| Drops, rain, ocean waves, and bubbles | [Bubble acoustics](#bubble-acoustics) · [Liquids and precipitation](#liquids-and-precipitation) | [Bubbles, foam and whitewater](fluids.md#bubbles-foam-and-whitewater) · [Interface tracking](coupling.md#interface-tracking) |
| Airflow, flames, and environmental sounds | [Aeroacoustics and combustion](#aeroacoustics-and-combustion) | [Geometric acoustics](#geometric-acoustics) · [Wave propagation](#wave-propagation) · [Hybrid solvers and reverberation](#hybrid-solvers-and-reverberation) |
| Interactive scenes and listeners | [Precomputed propagation and dynamic scenes](#precomputed-propagation-and-dynamic-scenes) | [Binaural and spatial audio](#binaural-and-spatial-audio) · [Auditory and audiovisual evaluation](#auditory-and-audiovisual-evaluation) |
| Recovering materials, shapes, and spatial structure | [Object identification and inverse Foley](#object-identification-and-inverse-foley) · [Data-driven sound sources](#data-driven-sound-sources) | [Material and geometry design](#material-and-geometry-design) · [Sound field reconstruction and differentiable acoustics](#sound-field-reconstruction-and-differentiable-acoustics) |

**Researchers**  [Doug L. James](people.md#p-james-doug) · [Timothy Langlois](people.md#p-langlois-timothy) · [Wei Li](people.md#p-li-wei) · [Zhehao Li](people.md#p-li-zhehao) · [Ming C. Lin](people.md#p-lin-ming) · [James F. O’Brien](people.md#p-obrien-james) · [Kui Wu](people.md#p-wu-kui) · [Changxi Zheng](people.md#p-zheng-changxi)

**Research groups**  [Berkeley Graphics](people.md#g-berkeley) · [Stanford Computer Graphics Laboratory](people.md#g-stanford)

## From motion to sound

| Stage | Inputs and degrees of freedom | Outputs and checks |
| --- | --- | --- |
| Animation and contact | Object positions, impact times, sliding velocities, impulses, and contact normals | Locate excitations from contact events. The integral of each finite-duration force pulse should equal the impulse |
| Elastic vibration | Mass, stiffness, damping, constraints, and external force histories | Displacement, normal velocity or acceleration, natural frequencies, and decay rates |
| Bubbles and fluid sources | Bubble volume, shape, pressure, neighboring bubbles, and free surfaces | Volume oscillations, coupled frequencies, and sound pressure |
| Sound radiation | Vibrating boundaries, volume flux, medium density, and sound speed | Radiated field as a function of frequency, distance, and direction |
| Propagation through a scene | Source and listener trajectories, obstacle geometry, absorption, and scattering | Direct sound, early reflections, diffraction, and late reverberation |
| Rendering at the listener | Directions of arrival, head pose, and individual head-related transfer functions | Left and right ear signals, interaural time and level differences, and spectral cues |
| Clock synchronization | Physics steps, contact substeps, acoustic steps, audio samples, and video frames | Use a common time origin and distinguish event latency, propagation time, and processing delay |

### Impact and sustained contact

| Excitation | Selected work | Modeled response |
| --- | --- | --- |
| Shape and sound | van den Doel, Pai (1998) · [The Sounds of Physical Shapes](https://doi.org/10.1162/105474698565794) | Shape, material, contact location, and acoustic response |
| Physical motion | O'Brien et al. (2001) · [Synthesizing sounds from physically based motion](https://jamesobrien.com/papers/Obrien-SSF-2001-08/index.html) | Deformation, surface vibration, and sound radiation |
| Real-time Foley | van den Doel et al. (2001) · [FoleyAutomatic: physically-based sound effects for interactive simulation and animation](https://doi.org/10.1145/383259.383322) | Ongoing excitation from collisions, sliding, and rolling |
| Rigid-body animation | O'Brien et al. (2002) · [Synthesizing sounds from rigid-body simulations](https://doi.org/10.1145/545261.545290) | Excite audible vibrations with rigid-body contact events |
| Rough surfaces | Ren et al. (2010) · [Synthesizing contact sounds between textured models](https://doi.org/10.1109/vr.2010.5444799) | Distribute contact excitation across geometric shape, surface texture, and microscopic roughness |
| Modal contact | Zheng, James (2011) · [Toward high-quality modal contact sound](https://doi.org/10.1145/1964921.1964933) | Interaction between contact forces and high-frequency object vibrations |
| Acceleration noise | Chadwick et al. (2012) · [Precomputed acceleration noise for improved rigid-body sound](https://doi.org/10.1145/2185520.2185599) | Transient sound radiated by rapidly accelerating rigid bodies |
| Ground sound | Qu, James (2019) · [On the Impact of Ground Sound](https://graphics.stanford.edu/papers/ground/) | Include the impacted ground among the sound sources |

**Researchers**  [Kees van den Doel](people.md#p-van-den-doel-kees)

**See also**  [Collisions and contact response](contact.md#collision-detection-and-contact-response) · [Solids and finite elements](solids.md#finite-element-method-fem)

### Thin structures and fracture

| Sound source | Selected work | Excitation and response |
| --- | --- | --- |
| Thin shells | Chadwick et al. (2009) · [Harmonic shells: a practical nonlinear sound model for near-rigid thin shells](https://doi.org/10.1145/1661412.1618465) | Nonlinear harmonics of nearly rigid thin shells |
| Fragments | Zheng, James (2010) · [Rigid-body fracture sound with precomputed soundbanks](https://doi.org/10.1145/1833349.1778806) | Precomputed sound banks and contact events among fragments after fracture |
| Cloth | An et al. (2012) · [Motion-driven concatenative synthesis of cloth sounds](https://doi.org/10.1145/2185520.2185598) | Use cloth motion features to retrieve and concatenate matching recordings |
| Crumpling | Cirio et al. (2016) · [Crumpling sound synthesis](https://doi.org/10.1145/2980179.2982400) | Transient sounds from buckling and crumpling of thin sheets |
| Elastic rods | Schweickart et al. (2017) · [Animating elastic rods with sound](https://doi.org/10.1145/3072959.3073680) | Connect visible rod motion to audible vibrations |

### Bubble acoustics

| Scale | Selected work | Frequency and excitation |
| --- | --- | --- |
| Isolated spherical bubbles | Minnaert (1933) · [XVI. On musical air-bubbles and the sounds of running water](https://doi.org/10.1080/14786443309462277) | Bubble radius, ambient pressure, and radial pulsation frequency in a liquid |
| Nonspherical bubbles | Strasberg (1953) · [The Pulsation Frequency of Nonspherical Gas Bubbles in Liquids](https://doi.org/10.1121/1.1907076) | Effect of bubble shape on natural frequencies |
| Interactions | Feuillade (2001) · [Acoustically coupled gas bubbles in fluids: Time-domain phenomena](https://doi.org/10.1121/1.1369102) | Time-domain acoustic coupling between bubbles |
| Bubble clouds | Leroy et al. (2005) · [The bubble cloud as an N-degree of freedom harmonic oscillator](https://doi.org/10.1140/epje/i2004-10139-4) | Collective response of a system of oscillators with multiple degrees of freedom |
| Detachment | Deane, Czerski (2008) · [The acoustic excitation mechanism of bubbles released from a nozzle](https://doi.org/10.1121/1.2934587) | Acoustic excitation as a bubble detaches from a nozzle |
| Breakup | Czerski, Deane (2011) · [The effect of coupling on bubble fragmentation acoustics](https://doi.org/10.1121/1.3514416) | Sound radiated by bubble splitting and interactions |
| Coalescence | Czerski (2011) · [A candidate mechanism for exciting sound during bubble coalescence](https://doi.org/10.1121/1.3553175) | Excitation mechanisms as two bubbles merge |
| Bubble arrays | Leroy et al. (2018) · [Acoustics of Bubble Arrays: Role Played by the Dipole Response of Bubbles](https://doi.org/10.3390/fluids3040095) | Dipole contributions to the collective acoustic response |
| Shape to frequency | Li et al. (2026) · [BubbleGym: A Practical Shape-to-Frequency Model for Acoustic Bubbles](https://li-zhehao.github.io/BubbleGym-OpenSource/) | Estimate resonant frequencies from nonspherical bubble geometry |

**See also**  [Surface tension](fluids.md#surface-tension-and-wetting) · [Bubbles, foam and whitewater](fluids.md#bubbles-foam-and-whitewater) · [Bubbles and films](coupling.md#bubbles-and-films)

### Liquids and precipitation

| Phenomenon | Selected work | Simulation variables |
| --- | --- | --- |
| Procedural water sounds | van den Doel (2005) · [Physically Based Models for Liquid Sounds](https://doi.org/10.1145/1101530.1101554) | Statistical models of bubble size distributions and excitation events |
| Fluid animation | Zheng, James (2009) · [Harmonic Fluids](https://www.cs.cornell.edu/projects/HarmonicFluids/) | Extract bubble events from simulations and compute the sound of pulsating bubbles |
| Automatic liquid sound synthesis | Moss et al. (2010) · [Sounding liquids: Automatic sound synthesis from fluid simulation](https://doi.org/10.1145/1805964.1805965) | Generate time-varying liquid sounds from fluid motion |
| Complex bubbles | Langlois et al. (2016) · [Toward animating water with complex acoustic bubbles](https://doi.org/10.1145/2897824.2925904) | Acoustic response accounting for bubble geometry and surroundings |
| Coupled bubbles | Xue et al. (2023) · [Improved Water Sound Synthesis using Coupled Bubbles](https://graphics.stanford.edu/~djames/publication/improved-water-sound-synthesis-using-coupled-bubbles/) | Solve multiple bubble oscillations together and update source strengths |
| Water drops | Bolsée, Bolsée (2018) · [A Fast Water Droplet Sound Simulation](https://doi.org/10.1109/ic3d.2018.8657882) | Transient sounds of drops entering water |
| Rainfall | Liu et al. (2019) · [Physically-based statistical simulation of rain sound](https://doi.org/10.1145/3306346.3323045) | Statistical distribution and impact sounds of raindrops |
| Breaking waves | Deane, Stokes (2002) · [Scale dependence of bubble creation mechanisms in breaking waves](https://doi.org/10.1038/nature00967) | Air entrainment and the size distribution of the resulting bubbles |
| Underwater wave noise | Deane, Stokes (2010) · [Model calculations of the underwater noise of breaking waves and comparison with experiment](https://doi.org/10.1121/1.3419774) | Underwater noise from bubble clouds generated by breaking waves |
| Airborne wave noise | Bolin, Åbom (2010) · [Air-borne sound generated by sea waves](https://doi.org/10.1121/1.3327815) | Airborne sound generated by waves at the shoreline |
| Example-based wave sounds | Wang, Liu (2018) · [Example‐based synthesis for sound of ocean waves caused by bubble dynamics](https://doi.org/10.1002/cav.1835) | Match wave recordings using bubble dynamics |
| Sound retrieval | Saito et al. (2021) · [A Liquid Sound Retrieval using History of Velocities in Physically-based Simulation](https://doi.org/10.1145/3476124.3488643) | Match sound clips to the history of water velocities |

### Aeroacoustics and combustion

| Phenomenon | Selected work | Spatial and temporal representation |
| --- | --- | --- |
| Flow around objects | Dobashi et al. (2003) · [Real-time rendering of aerodynamic sound using sound textures based on computational fluid dynamics](https://doi.org/10.1145/882262.882339) | Generate reusable aerodynamic sound textures from computational fluid dynamics simulations |
| Turbulence | Dobashi et al. (2004) · [Synthesizing Sound from Turbulent Field using Sound Textures for Interactive Fluid Simulation](https://doi.org/10.1111/j.1467-8659.2004.00785.x) | Control sound textures using turbulent flow parameters |
| Flames | Chadwick, James (2011) · [Animating fire with sound](https://doi.org/10.1145/2010324.1964979) | Flame motion, expansion due to combustion, and synchronized fire sounds |
| Environmental sounds | Verron et al. (2010) · [A 3-D Immersive Synthesizer for Environmental Sounds](https://doi.org/10.1109/tasl.2009.2037402) | Spatially distributed procedural sources of environmental sound |
| Extended sources | Zhang et al. (2019) · [Acoustic texture rendering for extended sources in complex scenes](https://doi.org/10.1145/3355089.3356566) | Construct acoustic textures from scene geometry and source extent |
| Soundscapes | Zheng et al. (2020) · [Real-time rendering of decorative sound textures for soundscapes](https://doi.org/10.1145/3414685.3417875) | Schedule ambient sound textures in real time |

**See also**  [Smoke and combustion](fluids.md#smoke-and-combustion) · [Vortices and turbulence](fluids.md#vortices-and-turbulence) · [Vegetation combustion](terrain.md#vegetation-combustion-and-wildfire)

## Modes, propagation and reconstruction

### Vibration modes and reduction

| Computation | Variables and operations | Verification |
| --- | --- | --- |
| Eigenproblem | For small deformations in the linear regime, solve $K\phi_i=\omega_i^2 M\phi_i$. Constraints and supports determine the mode shapes | Remove zero-frequency rigid-body modes of free bodies and check mass orthogonality and eigenpair residuals |
| Modal projection | After mass normalization, compute generalized forces as $\phi_i^\mathsf{T} f(t)$ | Vary the impact location and direction and check modal excitation near vibration nodes |
| Modal response | Assume classical damping and integrate a second-order oscillator for each mode | Natural frequencies, damping ratios, decay, and sampling bandwidth |
| Modal truncation | Select modes by frequency band, radiation efficiency, and excitation amplitude | Compare band energies, spectral peaks, and perceptual differences |
| Contact resampling | Map finite-duration pulses to the audio sample clock | Preserve impulse and onset time while controlling aliasing and numerical jitter |

| Task | Selected work | Algorithm |
| --- | --- | --- |
| Large-scale eigenproblems | Arbenz et al. (2005) · [A comparison of eigensolvers for large-scale 3D modal analysis using AMG-preconditioned iterative methods](https://doi.org/10.1002/nme.1365) | Compare preconditioned eigensolvers for sparse modal analysis |
| Real-time scheduling | Raghuvanshi, Lin (2006) · [Interactive sound synthesis for large scale environments](https://doi.org/10.1145/1111411.1111429) | Allocate computation to active sound sources and vibrations in large scenes |
| Frequency-domain synthesis | Bonneel et al. (2008) · [Fast modal sounds with scalable frequency-domain synthesis](https://doi.org/10.1145/1399504.1360623) | Select frequency components and combine modal sounds in the frequency domain |
| Mode shape compression | Langlois et al. (2014) · [Eigenmode compression for modal sound models](https://doi.org/10.1145/2601097.2601177) | Compress spatial mode shape data to reduce the cost of contact queries |
| Block eigensolvers | Duersch et al. (2018) · [A Robust and Efficient Implementation of LOBPCG](https://doi.org/10.1137/17m1129830) | LOBPCG implementation for large sparse problems |

**See also**  [Model reduction and parallel computing](solvers.md#reduction-adaptivity-and-parallel-computing) · [Elastic vibration modes](solids.md#modes-subspaces-and-hyper-reduction) · [Model reduction and sampling](solvers.md#bases-and-sampling) · [Time discretization and stability](integration.md#time-integration-and-stability)

### Sound radiation and transfer

| Approach | Selected work | From vibrating surfaces to sound fields |
| --- | --- | --- |
| FEM and BEM | Kopuz, Lalor (1995) · [Analysis of interior acoustic fields using the finite element method and the boundary element method](https://doi.org/10.1016/0003-682x%2894%2900045-w) | Compare domain finite elements and boundary elements for enclosed sound fields |
| Precomputed acoustic transfer (PAT) | James et al. (2006) · [Precomputed acoustic transfer: output-sensitive, accurate sound generation for geometrically complex vibration sources](https://graphics.stanford.edu/~djames/publication/precomputed-acoustic-transfer-output-sensitive-accurate-sound-generation-for-geometrically-complex-vibration-sources/) | Precompute a spatial radiation function for each vibration mode |
| Compact transfer operators | Antani et al. (2012) · [Interactive sound propagation using compact acoustic transfer operators](https://doi.org/10.1145/2077341.2077348) | Represent acoustic transfer with compressed operators |
| Interactive approximations | Li et al. (2015) · [Interactive Acoustic Transfer Approximation for Modal Sound](https://doi.org/10.1145/2820612) | Approximate the response to modal sounds at the listener |
| Time-domain precomputation | Wang, James (2019) · [KleinPAT: optimal mode conflation for time-domain precomputation of acoustic transfer](https://doi.org/10.1145/3306346.3322976) | KleinPAT groups modal excitations to reduce the number of wave solves |
| Directivity | Lemke et al. (2025) · [Physics-Informed Identification and Interpolation of the Directivity of Sound Sources](https://doi.org/10.1109/taslp.2024.3519872) | Estimate source directivity from a limited set of measurements |

### Moving boundaries and wave sources

| Boundary or medium | Selected work | Treatment |
| --- | --- | --- |
| Moving interfaces | Wang et al. (2018) · [Toward wave-based sound synthesis for computer animation](https://doi.org/10.1145/3197517.3201318) | Supply surface accelerations and other boundary data from animation to a time-domain wave solver |
| Blended discretizations | Xue et al. (2024) · [WaveBlender: Practical Sound-Source Animation in Blended Domains](https://graphics.stanford.edu/papers/waveblender/) | Blend discretizations at successive time steps to handle moving or deforming boundaries |
| Dynamic media | Wang et al. (2026) · [Robust Volumetric Wave Rendering for Aerial Spatial Audio in Dynamic Media via Cumulant LBM](https://doi.org/10.1111/cgf.70547) | Simulate spatial sound in air with the cumulant lattice Boltzmann method |

### Geometric acoustics

| Propagation paths | Selected work | Scene representation |
| --- | --- | --- |
| Ray tracing | Krokstad et al. (1968) · [Calculating the acoustical room response by the use of a ray tracing technique](https://doi.org/10.1016/0022-460x%2868%2990198-3) | Record arrival times and energy of reflected rays reaching the receiver region |
| Image sources | Allen, Berkley (1979) · [Image method for efficiently simulating small-room acoustics](https://doi.org/10.1121/1.382599) | Equivalent sources and path lengths for specular reflection from planes |
| Beam tracing | Funkhouser et al. (1998) · [A beam tracing approach to acoustic modeling for interactive virtual environments](https://doi.org/10.1145/280814.280818) | Trace beams through visible regions and reflect them recursively |
| Edge diffraction | Tsingos et al. (2001) · [Modeling acoustics in virtual environments using the uniform theory of diffraction](https://doi.org/10.1145/383259.383323) | Approximate propagation into geometric shadow regions using the uniform theory of diffraction |
| Acoustic rendering equation | Siltanen et al. (2007) · [The room acoustic rendering equation](https://doi.org/10.1121/1.2766781) | Express surface reflection and sound propagation as an integral equation |
| Frustum tracing | Lauterbach et al. (2007) · [Interactive sound rendering in complex and dynamic scenes using frustum tracing](https://doi.org/10.1109/tvcg.2007.70567) | Process bundles of propagation paths in dynamic scenes |
| Higher-order paths | Schissler et al. (2014) · [High-order diffraction and diffuse reflections for interactive sound propagation in large environments](https://doi.org/10.1145/2601097.2601216) | Higher-order diffraction and diffuse reflections |
| Bidirectional tracing | Cao et al. (2016) · [Interactive sound propagation with bidirectional path tracing](https://doi.org/10.1145/2980179.2982431) | Connect paths generated from the source and receiver |
| Dynamic geometry | Schissler et al. (2021) · [Fast diffraction pathfinding for dynamic sound propagation](https://doi.org/10.1145/3450626.3459751) | Accelerate diffraction path searches in dynamic scenes |
| Diffraction filters | Kirsch, Ewert (2023) · [A Universal Filter Approximation of Edge Diffraction for Geometrical Acoustics](https://doi.org/10.1109/taslp.2023.3264737) | Encode edge diffraction as a filter |

**Researchers**  [Nicolas Tsingos](people.md#p-tsingos-nicolas)

### Wave propagation

| Solution method | Selected work | Numerical computation |
| --- | --- | --- |
| Finite-difference time domain | Botteldooren (1995) · [Finite-difference time-domain simulation of low-frequency room acoustic problems](https://doi.org/10.1121/1.413817) | Solve directly for the low-frequency sound field in a room |
| Absorbing boundaries | Liu, Tao (1997) · [Perfectly matched layers for acoustic waves in viscous media: Applications to underwater acoustics](https://doi.org/10.1121/1.419314) | Place perfectly matched layers at the boundaries of the wave domain |
| Digital waveguide meshes | Murphy et al. (2007) · [Acoustic Modeling Using the Digital Waveguide Mesh](https://doi.org/10.1109/msp.2007.323264) | Simulate sound fields with a discrete wave propagation network |
| Rectangular decomposition | Raghuvanshi et al. (2009) · [Efficient and Accurate Sound Propagation Using Adaptive Rectangular Decomposition](https://doi.org/10.1109/tvcg.2009.28) | Partition the wave domain into adaptive rectangular regions |
| Parallel time-domain solvers | Mehra et al. (2012) · [An efficient GPU-based time domain solver for the acoustic wave equation](https://doi.org/10.1016/j.apacoust.2011.05.012) | Accelerate the acoustic wave equation solve on GPUs |
| Equivalent sources | Mehra et al. (2013) · [Wave-based sound propagation in large open scenes using an equivalent source formulation](https://doi.org/10.1145/2451236.2451245) | Approximate the field scattered by objects in large open scenes |
| Higher-order finite differences | Hamilton, Bilbao (2017) · [FDTD Methods for 3-D Room Acoustics Simulation With High-Order Accuracy in Space and Time](https://doi.org/10.1109/taslp.2017.2744799) | Improve spatial and temporal accuracy while controlling numerical dispersion |
| Two-dimensional approximation | Rosen et al. (2020) · [Interactive sound propagation for dynamic scenes using 2D wave simulation](https://doi.org/10.1111/cgf.14099) | Use two-dimensional wave simulation for interactive dynamic scenes |

**Researchers**  [Stefan Bilbao](people.md#p-bilbao-stefan)

**Research groups**  [NESS · University of Edinburgh](people.md#g-edinburgh)

### Hybrid solvers and reverberation

| Decomposition | Selected work | Combinations and approximations |
| --- | --- | --- |
| Artificial reverberation | Schroeder (1962) · [Natural Sounding Artificial Reverberation](https://aes.org/publications/elibrary-page/?id=849) | Approximate decay with delays, comb filters, and all-pass filters |
| Room acoustics | Naylor (1993) · [ODEON—Another hybrid room acoustical model](https://doi.org/10.1016/0003-682x%2893%2990047-a) | Combine image sources and ray tracing |
| Frequency band decomposition | Southern et al. (2013) · [Room Impulse Response Synthesis and Validation Using a Hybrid Acoustic Model](https://doi.org/10.1109/tasl.2013.2263139) | Combine room acoustic models to generate and validate impulse responses |
| Waves and rays | Yeh et al. (2013) · [Wave-ray coupling for interactive sound propagation in large complex scenes](https://doi.org/10.1145/2508363.2508420) | Transfer sound fields between local wave domains and ray paths in large scenes |

### Precomputed propagation and dynamic scenes

| Scene | Selected work | Storage and scheduling |
| --- | --- | --- |
| Moving sources and listeners | Taylor et al. (2009) · [RESound: interactive sound rendering for dynamic virtual environments](https://doi.org/10.1145/1631272.1631311) | Interactive propagation and rendering with dynamic geometry |
| Wave precomputation | Raghuvanshi et al. (2010) · [Precomputed wave simulation for real-time sound propagation of dynamic sources in complex scenes](https://doi.org/10.1145/1778765.1778805) | Precompute propagation responses for pairs of source and receiver positions |
| Parametric compression | Raghuvanshi, Snyder (2014) · [Parametric wave field coding for precomputed sound propagation](https://doi.org/10.1145/2601097.2601184) | Encode propagation delays, sound levels, reverberation, and related parameters |
| Virtual environments | Mehra et al. (2015) · [WAVE: Interactive Wave-based Sound Propagation for Virtual Environments](https://doi.org/10.1109/tvcg.2015.2391858) | Wave-based propagation for interactive applications |
| Multiple sources | Schissler, Manocha (2016) · [Interactive Sound Propagation and Rendering for Large Multi-Source Scenes](https://doi.org/10.1145/2943779) | Path computation and sound rendering in large scenes |
| Directional compression | Raghuvanshi, Snyder (2018) · [Parametric directional coding for precomputed sound propagation](https://doi.org/10.1145/3197517.3201339) | Store sound fields with spatially varying directions of arrival |
| Reciprocity | Chaitanya et al. (2020) · [Directional sources and listeners in interactive sound propagation using reciprocal wave field coding](https://doi.org/10.1145/3386569.3392459) | Account for source and listener directivity together |

**Researchers**  [Nikunj Raghuvanshi](people.md#p-raghuvanshi-nikunj)

### Binaural and spatial audio

| Representation | Selected work | Listener-side information |
| --- | --- | --- |
| Binaural reproduction | Møller (1992) · [Fundamentals of binaural technology](https://doi.org/10.1016/0003-682x%2892%2990046-u) | Direction-dependent acoustic transfer around the head and pinnae |
| Sound field synthesis | Berkhout et al. (1993) · [Acoustic control by wave field synthesis](https://doi.org/10.1121/1.405852) | Reconstruct a sound field over a region with a loudspeaker array |
| Ambisonics | Malham, Myatt (1995) · [3-D Sound Spatialization using Ambisonic Techniques](https://doi.org/10.2307/3680991) | Encode, rotate, and decode sound fields using spherical harmonics |
| Binaural cues | Baumgarte, Faller (2003) · [Binaural cue coding-part I: psychoacoustic fundamentals and design principles](https://doi.org/10.1109/tsa.2003.818109) | Spatial parameters including interaural level differences, time differences, and coherence |
| Source localization | Faller, Merimaa (2004) · [Source localization in complex listening situations: Selection of binaural cues based on interaural coherence](https://doi.org/10.1121/1.1791872) | Selection of binaural cues in reverberant environments |
| Individual HRTFs | Ziegelwanger et al. (2015) · [Numerical calculation of listener-specific head-related transfer functions and sound localization: Microphone model and mesh discretization](https://doi.org/10.1121/1.4922518) | Individual head geometry, microphone models, and mesh discretization errors |
| Perceptual fitting | Yamamoto, Igarashi (2017) · [Fully perceptual-based 3D spatial sound individualization with an adaptive variational autoencoder](https://doi.org/10.1145/3130800.3130838) | Personalize spatial sound using listener feedback |

### Object identification and inverse Foley

| Observation | Selected work | Inference target |
| --- | --- | --- |
| Controlled interactions | Pai et al. (2001) · [Scanning Physical Interaction Behavior of 3D Objects](https://www.cs.ubc.ca/labs/lci/papers/docs2001/pai-acmesiggraph2001.pdf) | Measure an object's multimodal response to interaction |
| Sample recordings | Ren et al. (2013) · [Example-guided physically based modal sound synthesis](https://gamma-web.iacs.umd.edu/AUDIO_MATERIAL/examplebasedsoundsynthesis.pdf) | Fit modal parameters to sound samples |
| Target soundtrack | Langlois, James (2014) · [Inverse-Foley animation: synchronizing rigid-body motions to sound](https://www.cs.cornell.edu/Projects/Sound/ifa/) | Solve for rigid-body motion synchronized with sound events |
| Minute vibrations | Davis et al. (2014) · [The visual microphone: passive recovery of sound from video](https://doi.org/10.1145/2601097.2601119) | Recover sound from surface vibrations in high-speed video |
| Material recordings | Sterling et al. (2019) · [Audio-Material Reconstruction for Virtualized Reality Using a Probabilistic Damping Model](https://doi.org/10.1109/tvcg.2019.2898822) | Recover acoustic material properties with a probabilistic damping model |
| Impact sounds | Clarke et al. (2022) · [DiffImpact: Differentiable Rendering and Identification of Impact Sounds](https://graphics.stanford.edu/~djames/publication/diffimpact-differentiable-rendering-and-identification-of-impact-sounds/) · [PMLR](https://proceedings.mlr.press/v164/clarke22a.html) | Differentiate through contact, vibration, and radiation to fit object properties |

**Researchers**  [Jiajun Wu](people.md#p-wu-jiajun)

### Data-driven sound sources

| Representation | Selected work | Prediction target |
| --- | --- | --- |
| Video to sound | Owens et al. (2016) · [Visually Indicated Sounds](https://arxiv.org/abs/1512.08512) | Estimate sound from visible striking motions and material appearance |
| Modal parameters | Jin et al. (2020) · [Deep-Modal: Real-Time Impact Sound Synthesis for Arbitrary Shapes](https://doi.org/10.1145/3394171.3413572) | Predict impact sounds for arbitrary object shapes |
| Modes and radiation | Jin et al. (2022) · [NeuralSound: learning-based modal sound synthesis with acoustic transfer](https://doi.org/10.1145/3528223.3530184) | Learn modal vibrations and acoustic transfer from object geometry |
| Audio-visual modal fields | Shao et al. (2026) · [Objects as Audio-Visual Modal Sound Fields](https://arxiv.org/abs/2608.05145) | Reconstruct object-level modal sound fields from multiple views and acoustic samples |
| Interactive synthesis | Zhao et al. (2026) · [NeuroSonic: Instant Neural Impact Sound Synthesis With Learned Acoustic Transfer](https://doi.org/10.1002/cav.70162) | Reduce runtime cost with learned approximations of mode shapes and radiation |

### Material and geometry design

| Objective | Selected work | Design variables |
| --- | --- | --- |
| Sound field control | Dühring et al. (2008) · [Acoustic design by topology optimization](https://doi.org/10.1016/j.jsv.2008.03.042) | Modify the acoustic response through material topology |
| Contact timbre | Bharaj et al. (2015) · [Computational design of metallophone contact sounds](https://doi.org/10.1145/2816795.2818108) | Tune the geometry and natural frequencies of the struck structure |
| Modular filters | Li et al. (2016) · [Acoustic voxels: computational optimization of modular acoustic filters](https://doi.org/10.1145/2897824.2925960) | Arrange voxel components to obtain a target acoustic filter |
| Surface response | Chew et al. (2025) · [Acoustic Reliefs](https://doi.org/10.1145/3763287) | Optimize a diffuser for uniform scattering across directions and visual similarity to a target image |

### Sound field reconstruction and differentiable acoustics

| Observation or objective | Selected work | Estimated quantities |
| --- | --- | --- |
| Acoustic measurements | Pelzer, Vorländer (2013) · [Inversion of a room acoustics model for the determination of acoustical surface properties in enclosed spaces](https://doi.org/10.1121/1.4800297) | Infer acoustic properties of room boundaries |
| Measured reverberation | Pilch (2020) · [Optimization-based method for the calibration of geometrical acoustic models](https://doi.org/10.1016/j.apacoust.2020.107495) | Calibrate a geometric acoustics scene |
| Spatial sampling | Luo et al. (2022) · [Learning Neural Acoustic Fields](https://arxiv.org/abs/2204.00628) | Predict position-dependent acoustic responses from sparse measurements |
| Early reflections | Zhi et al. (2023) · [A Differentiable Image Source Model for Room Acoustics Optimization](https://doi.org/10.1109/waspaa58266.2023.10248140) | Differentiable image source models and room parameters |
| Directional sound fields | Ick et al. (2025) · [Direction-Aware Neural Acoustic Fields for Few-Shot Interpolation of Ambisonic Impulse Responses](https://arxiv.org/abs/2505.13617) | Interpolate multichannel impulse responses as a function of direction |
| Geometric acoustics gradients | Finnendahl et al. (2025) · [Differentiable Geometric Acoustic Path Tracing using Time-Resolved Path Replay Backpropagation](https://doi.org/10.1145/3730900) | Replay propagation paths and backpropagate through time-varying responses |

**See also**  [Control, design and inverse problems](inverse.md#control-design-and-inverse-problems) · [Differentiable simulation](inverse.md#differentiable-simulation) · [Cross-modal observations](inverse.md#sound-and-cross-modal-observations) · [Video, sound and parameter inference](learning.md#video-sound-and-parameter-inference)

## Evaluation and resources

### Auditory and audiovisual evaluation

| Problem | Selected work | Observables |
| --- | --- | --- |
| Event attribution | Sekuler et al. (1997) · [Sound alters visual motion perception](https://doi.org/10.1038/385308a0) | How sound changes judgments of visual motion |
| Temporal synchronization | Morein-Zamir et al. (2003) · [Auditory capture of vision: examining temporal ventriloquism](https://doi.org/10.1016/s0926-6410%2803%2900089-2) | Effect of sound on the perceived timing of visual events |
| Spatial localization | Alais, Burr (2004) · [The Ventriloquist Effect Results from Near-Optimal Bimodal Integration](https://doi.org/10.1016/j.cub.2004.01.029) | Reliability of visual and auditory location cues |
| Material recognition | Bonneel et al. (2010) · [Bimodal perception of audio-visual material properties for virtual environments](https://doi.org/10.1145/1658349.1658350) | Joint influence of visual appearance and contact sounds on material judgments |
| Perceptual prioritization | Tsingos et al. (2004) · [Perceptual audio rendering of complex virtual environments](https://doi.org/10.1145/1015706.1015710) | Select sounds in complex environments according to audibility |
| Progressive computation | Moeck et al. (2007) · [Progressive perceptual audio rendering of complex scenes](https://doi.org/10.1145/1230100.1230133) | Perceptual error as the computational budget for sound sources varies |
| Cross-modal resource allocation | Doukakis et al. (2017) · [Audiovisual Resource Allocation for Bimodal Virtual Environments](https://doi.org/10.1111/cgf.13258) | Allocate interactive rendering resources between sound and image synthesis |

## Data and benchmarks

| Dataset or platform | Source | Controlled or observed quantities |
| --- | --- | --- |
| Acoustic transfer | Clarke et al. (2023) · [RealImpact: A Dataset of Impact Sound Fields for Real Objects](https://arxiv.org/abs/2306.09944) | Impact locations, force histories, and object and microphone poses |
| Multisensory objects | Gao et al. (2022) · [ObjectFolder 2.0: A Multisensory Object Dataset for Sim2Real Transfer](https://arxiv.org/abs/2204.02389) | Object geometry, tactile response, and impact response |
| Room acoustics (BRAS) | Brinkmann et al. (2021) · [A benchmark for room acoustical simulation. Concept and database](https://doi.org/10.1016/j.apacoust.2020.107867) | Geometry, boundary conditions, and measured impulse responses |
| Sound field learning | Chen et al. (2022) · [SoundSpaces 2.0: A Simulation Platform for Visual-Acoustic Learning](https://arxiv.org/abs/2206.08312) | Spatial relationships between indoor scenes, sources, and listeners |
| Individual transfer functions | Algazi et al. (2001) · [The CIPIC HRTF Database](https://www.ece.ucdavis.edu/cipic/wp-content/uploads/sites/12/2015/04/cipic_WASSAP_2001_143.pdf) | Measurement directions, anthropometric data, and binaural responses |
| Moving sound sources | [WaveSolver Dataset](https://graphics.stanford.edu/projects/wavesolver/dataset/dataset_table.html) | Object motion, boundary excitation, and resulting sound fields |
| Spatial audio data | [SOFA datasets and file conventions](https://www.sofaconventions.org/mediawiki/index.php/Files) | Directional coordinates, sampling rate, distance, and channel order |

## Implementations and reproducible experiments

| Test case | Controlled variables | Quantities to compare |
| --- | --- | --- |
| Striking a suspended thin plate | Keep geometry, supports, material, and listener distance fixed. Vary impact location and duration | Spectral peaks, relative modal amplitudes, decay times, and onset timing error |
| Sliding and rolling | Surface roughness, load, and relative velocity | Band energies, dependence on speed, and periodicity |
| Isolated vibrating sphere | Source radius, frequency, medium, receiver positions, and distance to the outer boundary | Propagation delay, near- and far-field amplitudes, phase, and reflection error |
| Single bubbles and bubble clouds | Hold ambient pressure and liquid density fixed. Vary radius, shape, and bubble spacing in turn | Inverse relationship between spherical bubble frequency and radius, frequency splitting due to coupling, and decay |
| Impulse in an empty room | Room dimensions, reflection conditions, and source and receiver positions | Image source path delays, early decay time (EDT), reverberation time, and clarity |
| Diffraction and moving sources | Fix the edge geometry and relative trajectory and vary spatial and temporal step sizes | Frequency response in the shadow region, Doppler shift, and spurious pulses at boundary crossings |
| Head rotation | Keep the source fixed and calibrate head coordinates and pose timestamps | Interaural time and level differences, front–back confusion, and angular error |
| Audio-visual comparisons | Isolate a single cue, match loudness, and randomize presentation order | Synchrony judgment thresholds, material recognition accuracy, localization error, and confidence intervals |

## Books and surveys

| Category | Reference |
| --- | --- |
| Computer graphics | Liu, Manocha (2020) · [Sound Synthesis, Propagation, and Rendering: A Survey](https://arxiv.org/abs/2011.05538) |
| Audio-visual perception | Hulusic et al. (2012) · [Acoustic Rendering and Auditory–Visual Cross‐Modal Perception and Interaction](https://doi.org/10.1111/j.1467-8659.2011.02086.x) |
| Sound source modeling | Avanzini (2023) · [Procedural Modeling of Interactive Sound Sources in Virtual Reality](https://doi.org/10.1007/978-3-031-04021-4_2) |
| Reverberation | Välimäki et al. (2012) · [Fifty Years of Artificial Reverberation](https://doi.org/10.1109/TASL.2012.2189567) |
| Acoustic boundary elements | Kirkup (2019) · [The Boundary Element Method in Acoustics: A Survey](https://doi.org/10.3390/app9081642) |
| Auralization | Vorländer (2020) · [Auralization: Fundamentals of Acoustics, Modelling, Simulation, Algorithms and Acoustic Virtual Reality](https://doi.org/10.1007/978-3-030-51202-6) |
| Auditory scenes | Bregman (1990) · [Auditory Scene Analysis: The Perceptual Organization of Sound](https://doi.org/10.7551/mitpress/1486.001.0001) |

## Courses and notes

- James, Langlois, Mehra, Zheng · [Physically Based Sound for Computer Animation and Virtual Environments, SIGGRAPH 2016](https://graphics.stanford.edu/courses/sound/)
- Stanford CS 448Z · [Physically Based Animation and Sound](https://graphics.stanford.edu/courses/cs448z/) · [Rigid-body dynamics and modal analysis assignment](https://graphics.stanford.edu/courses/cs448z-15-fall/HW2/CS448Z_2015fa_HW2_RBD_Modal.pdf)
- Doug L. James · [Physics-Based Sound Synthesis](https://graphics.stanford.edu/~djames/research/physics-based-sound/)

## Open-source implementations

| Project | Components |
| --- | --- |
| [ModalSound](https://github.com/cxzheng/ModalSound) · [TDW PyImpact](https://github.com/threedworld-mit/tdw/blob/master/Documentation/lessons/py_impact/py_impact.md) | Modal sound course code and rigid-body collision events |
| [NeuralSound](https://github.com/hellojxt/NeuralSound) | Deep-Modal and NeuralSound |
| [BubbleGym](https://github.com/stanford-gfxsim/BubbleGym) | Bubble geometry, source frequencies, and tests |
| [Bempp-cl](https://github.com/bempp/bempp-cl) | Acoustic boundary integral operators |
| [Pyroomacoustics](https://github.com/LCAV/pyroomacoustics) | Image sources, room impulse responses, and microphone arrays |
| [Steam Audio](https://github.com/ValveSoftware/steam-audio) | Interactive propagation, reflections, and spatial audio |
| [SoundSpaces](https://github.com/facebookresearch/sound-spaces) | Joint visual and acoustic simulation |

[Topic index](#topic-index) · [Courses and lectures](courses.md#courses-by-topic) · [Paper search](literature.md#conferences-journals-and-search) · [Software and tools](software.md) · [Researchers and groups](people.md) · [Home](../../README_EN.md)
