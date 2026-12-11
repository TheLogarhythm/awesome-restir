# Reuse quality · Which neighbor is worth a ray?

[Directions](README.md) · [Sources](../resources/papers.md#reuse-quality) · [Start in Explorer](https://thelogarhythm.github.io/restir-lab/#paper=production2021)

A glossy tile sits beside a matte one. Their depths and normals match, yet a bright highlight on one can be almost useless on the other. Follow the sample through the renderer and locate the decision each paper changes.

## Before and during a merge

1. **Prepare candidates.** [Production ReSTIR](https://thelogarhythm.github.io/restir-lab/#paper=production2021) presamples lights to improve memory access. [Tiled Reservoirs](https://thelogarhythm.github.io/restir-lab/#paper=tiled_reservoir2021) considers how distance to nearby virtual point lights changes the quality of those candidates.
2. **Choose whom to ask.** [CGNS](https://thelogarhythm.github.io/restir-lab/#paper=cgns2026) samples neighbors with probabilities informed by geometric compatibility. Read §§4–5 of the [paper](https://research.nvidia.com/labs/rtr/publication/junkins2026compatibility/). A high score makes a neighbor more likely to be tried. It cannot guarantee visibility or matching materials.
3. **Check the proposed neighbor.** [PDF Similarity](https://thelogarhythm.github.io/restir-lab/#paper=pdf_similarity2023) compares the shapes of normalized target distributions. A poor match can reduce the donor's effective candidate count. This is the rejection heuristic in §3 and Algorithm 2 of [Tokuyoshi's paper](https://yusuketokuyoshi.com/papers/2023/Efficient_Spatial_Resampling_Using_the_PDF_Similarity.pdf). The original method focuses on single-bounce connections, such as direct lighting on the two tiles.
4. **Pay for the weights.** With many neighbors, even evaluating the multiple importance sampling (MIS) denominator can be expensive. [Stochastic Pairwise MIS](https://thelogarhythm.github.io/restir-lab/#paper=spmis2026) estimates the weights with random samples. Look for both the shift count and the dark speckles that can remain with a small budget.

## When good samples become too common

A good path can spread until a whole patch shares its noise. [Markov chain Monte Carlo (MCMC) mutations](https://thelogarhythm.github.io/restir-lab/#paper=mcmc2024) perturb reused paths. [Histogram stratification](https://thelogarhythm.github.io/restir-lab/#paper=histogram2025) reorganizes candidate selection to retain stratification. [RGB ReSTIR](https://thelogarhythm.github.io/restir-lab/#paper=rgb2026) keeps separate reservoirs for color channels. Compare which method changes the path, the selection process or the state stored per pixel.

Three other places to intervene are the shadow test in [Visibility Reuse](https://thelogarhythm.github.io/restir-lab/#paper=visibility_reuse2024), the footprint of a path's contribution in [Image-Space Shape Splatting](https://thelogarhythm.github.io/restir-lab/#paper=shape_splatting2024), and the handling of duplicate paths in [PT Enhanced](https://thelogarhythm.github.io/restir-lab/#paper=pt_enhanced2026).

## Read a comparison

[ReSTIR Lab's PT adaptations](https://github.com/TheLogarhythm/restir-lab/blob/main/docs/reproductions/falcor-pt.md) separate neighbor selection from weighting. CGNS chooses a donor before shifting. To extend PDF Similarity to longer paths, the Lab models only the first segment's directions with a single lobe. It scales the donor's count using similarity and confidence in that fit. Two strong reflection directions can be hard to summarize with one lobe.

Compare Bistro Exterior and Emerald Square in the [six-view results](https://github.com/TheLogarhythm/restir-lab/blob/main/results/summaries/falcor-pt-spatial-reuse/README.md). The PDF adaptation changes the error in opposite directions. What measurement would test whether the directional fit was responsible? The table alone cannot establish the cause.

## Further questions

The Explorer summaries for [multi-viewer caching](https://thelogarhythm.github.io/restir-lab/#paper=multiview2023), [alternative MIS weights](https://thelogarhythm.github.io/restir-lab/#paper=mis_weight2024), [sample-space filtering](https://thelogarhythm.github.io/restir-lab/#paper=sample_space2024) and [blue-noise dithering](https://thelogarhythm.github.io/restir-lab/#paper=blue_noise2026) rely on abstracts. Use them to find papers on sharing across views, correcting weights, filtering samples or shaping the noise spectrum. Check the full papers before implementing those methods.
