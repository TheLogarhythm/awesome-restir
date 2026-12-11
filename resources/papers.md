# Papers and resources

[Learning guide](../README.md) · [Research directions](../directions/README.md) · [Interactive map](https://thelogarhythm.github.io/restir-lab/) · [Collection and evidence](https://github.com/TheLogarhythm/restir-lab/tree/main/docs/literature/restir-map)

These 44 entries match the [Explorer collection](https://github.com/TheLogarhythm/restir-lab/blob/main/docs/literature/restir-map/papers.json) through **30 October 2026**. Each appears once under its first research tag. A paper can have several tags in the map. Select a title for the source or **Map** for figures, connections and further links.

**Mainline** introduces the core methods. A **Branch** applies them to a different problem. An **Optimization** changes how a method runs or how well it samples. A **Resource** helps with learning or implementation. These roles describe how to read a work, independently of its publication venue.

† The Explorer record draws on the abstract alone. Check the full text before relying on implementation details or experimental claims.

[Foundations](#foundations) · [Reuse quality](#reuse-quality) · [Cameras and motion](#cameras-and-motion) · [Light transport](#light-transport) · [Estimator extensions](#estimator-extensions) · [Learning and implementation](#learning-and-implementation)

## Foundations

[Reading route](../directions/foundations.md)

| Year | Work | Author and venue | Role | Explorer |
| --- | --- | --- | --- | --- |
| 2005 | [Importance Resampling for Global Illumination](https://diglib.eg.org/items/7b8d7c38-ee96-4415-acdd-3dd164fa8fad) | Talbot et al., EGSR | Mainline | [Map](https://thelogarhythm.github.io/restir-lab/#paper=ris2005) |
| 2020 | [Spatiotemporal Reservoir Resampling for Real-time Ray Tracing with Dynamic Direct Lighting](https://research.nvidia.com/labs/rtr/publication/bitterli2020spatiotemporal/) | Bitterli et al., TOG / SIGGRAPH | Mainline | [Map](https://thelogarhythm.github.io/restir-lab/#paper=restir_di2020) |
| 2021 | [Rearchitecting Spatiotemporal Resampling for Production](https://research.nvidia.com/labs/rtr/publication/wyman2021rearchitecting/) | Wyman & Panteleev, HPG | Optimization | [Map](https://thelogarhythm.github.io/restir-lab/#paper=production2021) |
| 2021 | [ReSTIR GI: Path Resampling for Real-Time Path Tracing](https://research.nvidia.com/publication/2021-06_restir-gi-path-resampling-real-time-path-tracing) | Ouyang et al., CGF / HPG | Mainline | [Map](https://thelogarhythm.github.io/restir-lab/#paper=restir_gi2021) |
| 2022 | [Generalized Resampled Importance Sampling: Foundations of ReSTIR](https://research.nvidia.com/labs/rtr/publication/lin2022generalized/) | Lin et al., TOG / SIGGRAPH | Mainline | [Map](https://thelogarhythm.github.io/restir-lab/#paper=gris2022) |
| 2023 | [Conditional Resampled Importance Sampling and ReSTIR](https://research.nvidia.com/labs/rtr/publication/kettunen2023conditional/) | Kettunen et al., SIGGRAPH Asia Conference | Mainline | [Map](https://thelogarhythm.github.io/restir-lab/#paper=conditional2023) |

## Reuse quality

[Reading route](../directions/reuse-quality.md)

| Year | Work | Author and venue | Role | Explorer |
| --- | --- | --- | --- | --- |
| 2021 | [Tiled Reservoir Sampling for Many-Light Rendering](https://yusuketokuyoshi.com/papers/2021/TiledReservoirSampling21-11-ecdc.pdf) | Tokuyoshi, AMD technical report | Resource | [Map](https://thelogarhythm.github.io/restir-lab/#paper=tiled_reservoir2021) |
| 2023 | [Effect-based Multi-viewer Caching for Cloud-native Rendering](https://doi.org/10.1145/3592431) † | Weinrauch et al., TOG | Branch | [Map](https://thelogarhythm.github.io/restir-lab/#paper=multiview2023) |
| 2023 | [Efficient Spatial Resampling Using the PDF Similarity](https://doi.org/10.1145/3585501) | Tokuyoshi, PACMCGIT / I3D | Optimization | [Map](https://thelogarhythm.github.io/restir-lab/#paper=pdf_similarity2023) |
| 2024 | [Decorrelating ReSTIR Samplers via MCMC Mutations](https://research.nvidia.com/labs/rtr/publication/sawhney2024decorrelating/) | Sawhney et al., TOG | Optimization | [Map](https://thelogarhythm.github.io/restir-lab/#paper=mcmc2024) |
| 2024 | [Enhancing Spatiotemporal Resampling with a Novel MIS Weight](https://onlinelibrary.wiley.com/doi/10.1111/cgf.15049) † | Pan et al., CGF / Eurographics | Optimization | [Map](https://thelogarhythm.github.io/restir-lab/#paper=mis_weight2024) |
| 2024 | [A ReSTIR GI Method Using the Sample-Space Filtering](https://link.springer.com/chapter/10.1007/978-3-031-50078-7_7) † | Jiang et al., CGI 2023 proceedings | Optimization | [Map](https://thelogarhythm.github.io/restir-lab/#paper=sample_space2024) |
| 2024 | [Efficient Image-Space Shape Splatting for Monte Carlo Rendering](https://doi.org/10.1145/3687943) | Tong & Hachisuka, TOG / SIGGRAPH Asia | Optimization | [Map](https://thelogarhythm.github.io/restir-lab/#paper=shape_splatting2024) |
| 2024 | [Efficient Visibility Reuse for Real-time ReSTIR](https://doi.org/10.1145/3641233.3664320) | Tokuyoshi, SIGGRAPH Talk | Resource | [Map](https://thelogarhythm.github.io/restir-lab/#paper=visibility_reuse2024) |
| 2025 | [Histogram Stratification for Spatio-Temporal Reservoir Sampling](https://iribis.github.io/publication/2025_Stratified_Histogram_Resampling) | Salaün et al., SIGGRAPH Conference | Optimization | [Map](https://thelogarhythm.github.io/restir-lab/#paper=histogram2025) |
| 2026 | [Blue Noise Dithering for Reservoir-Based Spatio-Temporal Importance Resampling](https://doi.org/10.1109/TVCG.2026.3708022) † | Shi & Xu, IEEE TVCG | Optimization | [Map](https://thelogarhythm.github.io/restir-lab/#paper=blue_noise2026) |
| 2026 | [Compatibility-Guided Neighbor Selection for ReSTIR](https://research.nvidia.com/labs/rtr/publication/junkins2026compatibility/) | Junkins et al., PACMCGIT / HPG | Optimization | [Map](https://thelogarhythm.github.io/restir-lab/#paper=cgns2026) |
| 2026 | [ReSTIR PT Enhanced: Algorithmic Advances for Faster and More Robust ReSTIR Path Tracing](https://research.nvidia.com/labs/rtr/publication/lin2026restirptenhanced/) | Lin et al., PACMCGIT / I3D | Optimization | [Map](https://thelogarhythm.github.io/restir-lab/#paper=pt_enhanced2026) |
| 2026 | [RGB ReSTIR: Decorrelating Spatiotemporal Importance Resampling with Per-Channel Reservoirs](https://webpages.tuni.fi/vga/publications/RGB_ReSTIR.html) | Mäkitalo et al., GRAPP | Optimization | [Map](https://thelogarhythm.github.io/restir-lab/#paper=rgb2026) |
| 2026 | [Stochastic Pairwise MIS for Unbiased Large-Kernel Reuse in Real-Time](https://research.nvidia.com/labs/rtr/publication/hedstrom2026stochastic/) | Hedstrom et al., CGF / Eurographics | Optimization | [Map](https://thelogarhythm.github.io/restir-lab/#paper=spmis2026) |

## Cameras and motion

[Reading route](../directions/cameras-and-motion.md)

| Year | Work | Author and venue | Role | Explorer |
| --- | --- | --- | --- | --- |
| 2024 | [Area ReSTIR: Resampling for Real-Time Defocus and Antialiasing](https://research.nvidia.com/labs/rtr/publication/zhang2024area/) | Zhang et al., TOG / SIGGRAPH | Branch | [Map](https://thelogarhythm.github.io/restir-lab/#paper=area2024) |
| 2024 | [Real-time Seamless Object Space Shading](https://diglib.eg.org/items/538ea8c6-183c-4c07-bf4c-73dd852a411a) | Li & Guo, Eurographics Short Papers | Branch | [Map](https://thelogarhythm.github.io/restir-lab/#paper=object_space2024) |
| 2025 | [Reservoir Splatting for Temporal Path Resampling and Motion Blur](https://research.nvidia.com/labs/rtr/publication/liu2025splatting/) | Liu et al., SIGGRAPH Conference | Branch | [Map](https://thelogarhythm.github.io/restir-lab/#paper=splatting2025) |
| 2026 | [Real-Time Level-of-Detail Rendering with ReSTIR](https://research.nvidia.com/labs/rtr/publication/wang2026levelofdetail/) | Wang et al., SIGGRAPH Conference | Branch | [Map](https://thelogarhythm.github.io/restir-lab/#paper=lod2026) |
| 2026 | [Multi-Layer Reservoir Splatting for Temporal Reuse under Disocclusion](https://research.nvidia.com/labs/rtr/publication/hong2026multilayer/) | Hong et al., SIGGRAPH Conference | Branch | [Map](https://thelogarhythm.github.io/restir-lab/#paper=multilayer2026) |

## Light transport

[Reading route](../directions/light-transport.md)

| Year | Work | Author and venue | Role | Explorer |
| --- | --- | --- | --- | --- |
| 2021 | [Fast Volume Rendering with Spatiotemporal Reservoir Resampling](https://research.nvidia.com/publication/2021-11_fast-volume-rendering-spatiotemporal-reservoir-resampling) · [Equal-time comparisons](https://graphics.cs.utah.edu/research/projects/volumetric-restir/) | Lin et al., TOG / SIGGRAPH Asia | Branch | [Map](https://thelogarhythm.github.io/restir-lab/#paper=volume2021) |
| 2021 | [World-Space Spatiotemporal Reservoir Reuse for Ray-Traced Global Illumination](https://doi.org/10.1145/3478512.3488613) | Boissé, SIGGRAPH Asia Technical Communications | Branch | [Map](https://thelogarhythm.github.io/restir-lab/#paper=world_space2021) |
| 2022 | [Dynamic Diffuse Global Illumination Resampling](https://onlinelibrary.wiley.com/doi/10.1111/cgf.14427) | Majercik et al., CGF 41(1) | Branch | [Map](https://thelogarhythm.github.io/restir-lab/#paper=ddgi_resampling2022) |
| 2023 | [Light subpath reservoir for interactive ray-traced global illumination](https://doi.org/10.1016/j.cag.2023.01.004) † | Liu & Gan, Computers & Graphics | Branch | [Map](https://thelogarhythm.github.io/restir-lab/#paper=light_subpath2023) |
| 2024 | [ReSTIR FG: Real-Time Reservoir Resampled Photon Final Gathering](https://diglib.eg.org/items/df98f89d-a0ca-4800-9bc4-74528feaf872) † | Kern et al., EGSR Symposium Track | Branch | [Map](https://thelogarhythm.github.io/restir-lab/#paper=fg2024) |
| 2024 | [ReSTIR Subsurface Scattering for Real-Time Path Tracing](https://cg.ivd.kit.edu/english/restir-sss.php) | Werner et al., PACMCGIT / HPG | Branch | [Map](https://thelogarhythm.github.io/restir-lab/#paper=sss2024) |
| 2025 | [ReSTIR BDPT: Bidirectional ReSTIR Path Tracing with Caustics](https://research.nvidia.com/labs/rtr/publication/hedstrom2025restir/) | Hedstrom et al., TOG | Branch | [Map](https://thelogarhythm.github.io/restir-lab/#paper=bdpt2025) |
| 2025 | [ReSTIR PG: Path Guiding with Spatiotemporally Resampled Paths](https://research.nvidia.com/labs/rtr/publication/zeng2025restirpg/) | Zeng et al., SIGGRAPH Asia Conference | Branch | [Map](https://thelogarhythm.github.io/restir-lab/#paper=pg2025) |
| 2025 | [Sample Space Partitioning and Spatiotemporal Resampling for Specular Manifold Sampling](https://research.nvidia.com/labs/rtr/publication/hong2025partition/) | Hong et al., SIGGRAPH Asia Conference | Branch | [Map](https://thelogarhythm.github.io/restir-lab/#paper=psms2025) |
| 2026 | [Ghost ReSTIR: Volumetric Resampling with Ghost Vertices in Null-Scattering Space](https://cwyman.org/abstracts/sig2026_ghostReSTIR.pdf) | Zhang et al., SIGGRAPH poster abstract | Branch | [Map](https://thelogarhythm.github.io/restir-lab/#paper=ghost2026) |
| 2026 | [Guided ReSTIR FG+ Photon Resampling for Large Scenes and Many Lights](https://diglib.eg.org/items/f4bbd38a-fda9-4c43-afc9-dd31e3c5eec1) | Kern et al., EGSR Symposium Track | Branch | [Map](https://thelogarhythm.github.io/restir-lab/#paper=guided_fg2026) |

## Estimator extensions

[Reading route](../directions/estimator-extensions.md)

| Year | Work | Author and venue | Role | Explorer |
| --- | --- | --- | --- | --- |
| 2023 | [Amortizing Samples in Physics-Based Inverse Rendering using ReSTIR](https://research.nvidia.com/labs/rtr/publication/wang2023amortizing/) | Wang et al., TOG / SIGGRAPH Asia | Branch | [Map](https://thelogarhythm.github.io/restir-lab/#paper=inverse2023) |
| 2023 | [Parameter-space ReSTIR for Differentiable and Inverse Rendering](https://weschang.com/publications/restir-dr/) | Chang et al., SIGGRAPH Conference | Branch | [Map](https://thelogarhythm.github.io/restir-lab/#paper=parameter2023) |
| 2025 | [Many-Light Rendering Using ReSTIR-Sampled Shadow Maps](https://research.nvidia.com/labs/rtr/publication/zhang2025many-light/) | Zhang et al., CGF / Eurographics | Branch | [Map](https://thelogarhythm.github.io/restir-lab/#paper=shadow_maps2025) |
| 2026 | [Gradient-Domain ReSTIR Path Tracing](https://research.nvidia.com/labs/rtr/publication/wang2026gradient/) | Wang et al., CGF / Eurographics | Branch | [Map](https://thelogarhythm.github.io/restir-lab/#paper=gradient2026) |
| 2026 | [Spatio-Temporal Control Variates with ReSTIR for Real-Time Rendering](https://hercier.github.io/restcv/) | Shi et al., SIGGRAPH Conference | Branch | [Map](https://thelogarhythm.github.io/restir-lab/#paper=restcv2026) |
| 2026 | [ToF ReSTIR: Time-of-Flight Rendering with Spatio-temporal Reservoir Resampling](https://juhyeonkim95.github.io/project-pages/tof_restir/) | Kim et al., TOG / SIGGRAPH | Branch | [Map](https://thelogarhythm.github.io/restir-lab/#paper=tof2026) |

## Learning and implementation

[Reading route](../directions/learning-and-implementation.md)

| Year | Work | Author and venue | Role | Explorer |
| --- | --- | --- | --- | --- |
| 2021 | [Rendering Many Lights with Grid-Based Reservoirs](https://research.nvidia.com/labs/rtr/publication/boksansky2021rendering/) | Boksansky et al., Ray Tracing Gems II, ch. 23 | Resource | [Map](https://thelogarhythm.github.io/restir-lab/#paper=regir2021) |
| 2023 | [A Gentle Introduction to ReSTIR: Path Reuse in Real-time](https://intro-to-restir.cwyman.org/) | Wyman et al., SIGGRAPH Course | Resource | [Map](https://thelogarhythm.github.io/restir-lab/#paper=course2023) |
