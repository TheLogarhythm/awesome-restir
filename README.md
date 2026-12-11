# Awesome ReSTIR

A street scene has thousands of lights. A pixel on a wet road might reflect just a few of them. If a nearby pixel found a useful light, can we try it here without tracing another long list of shadow rays?

**Reservoir-based Spatiotemporal Importance Resampling (ReSTIR)** lets pixels share samples with their neighbors and with earlier frames. A reservoir keeps a selected sample and the information needed to weight it. Much of the research below asks when that sample still works at a new pixel.

[Start with the basics](notes/before-restir.md) · [Math guide](math/README.md) · [Paper index](resources/papers.md) · [ReSTIR Explorer](https://thelogarhythm.github.io/restir-lab/) · [ReSTIR Lab](https://github.com/TheLogarhythm/restir-lab)

## Start here

1. **New to rendering?** Review [light transport and Monte Carlo sampling](notes/before-restir.md). Try explaining why sampling a tiny light directly helps.
2. **Already tracing paths?** Work through [resampling and reservoirs](notes/foundations.md), then watch [A Gentle Introduction to ReSTIR](https://intro-to-restir.cwyman.org/) (SIGGRAPH 2023).
3. **Reading your first paper?** Follow [one pixel through ReSTIR DI](notes/restir-di.md). Open the DI pipeline in the map and track what survives each pass.

## Interactive research map

[![ReSTIR Explorer with direct illumination selected. Arrows connect RIS to DI and its later extensions.](assets/explorer.png)](https://thelogarhythm.github.io/restir-lab/#paper=restir_di2020)

[Open ReSTIR Explorer](https://thelogarhythm.github.io/restir-lab/). Select a paper, then **Connections** to see the source passage behind a link. Arrows run from earlier to later work. **Method lineage** means the later work adopts or extends a method. A **citation** alone establishes only that the later work references it.

Try [Compatibility-Guided Neighbor Selection (CGNS)](https://thelogarhythm.github.io/restir-lab/#paper=cgns2026). Switch from **Method lineage** to **All connections**. Why does Stochastic MIS appear as an earlier work only in the second view?

## Core papers

Read GI before GRIS if you want a concrete example of moving a sample between pixels.

| Read | Question to take to the paper | Explorer |
| --- | --- | --- |
| [RIS](https://diglib.eg.org/items/7b8d7c38-ee96-4415-acdd-3dd164fa8fad) · Talbot et al., 2005 | How can we choose one candidate and still estimate an integral? | [RIS](https://thelogarhythm.github.io/restir-lab/#paper=ris2005) |
| [ReSTIR DI](https://research.nvidia.com/labs/rtr/publication/bitterli2020spatiotemporal/) · Bitterli et al., 2020 | When is a neighbor's light worth testing here? | [DI](https://thelogarhythm.github.io/restir-lab/#paper=restir_di2020) |
| [ReSTIR GI](https://research.nvidia.com/publication/2021-06_restir-gi-path-resampling-real-time-path-tracing) · Ouyang et al., 2021 | What changes when we reconnect to a surface instead of a light? | [GI](https://thelogarhythm.github.io/restir-lab/#paper=restir_gi2021) |
| [GRIS and ReSTIR PT](https://research.nvidia.com/labs/rtr/publication/lin2022generalized/) · Lin et al., 2022 | How do we weight a path when we cannot evaluate its sampling density? | [GRIS](https://thelogarhythm.github.io/restir-lab/#paper=gris2022) |
| [Conditional RIS](https://research.nvidia.com/labs/rtr/publication/kettunen2023conditional/) · Kettunen et al., 2023 | Which part of a path can stay fixed while the rest is resampled? | [Conditional RIS](https://thelogarhythm.github.io/restir-lab/#paper=conditional2023) |

**Reading guides** · [DI](notes/restir-di.md) → [GI](notes/restir-gi.md) → [GRIS](notes/gris.md) → [ReSTIR PT](notes/restir-pt.md) → [Conditional RIS](notes/conditional-ris.md)

[Compare DI, GI and PT in one room](comparisons/di-vs-gi-vs-pt.md) to see which parts of a path each method can reuse.

## Mathematical foundations

Start with [two lamps and a worked example](math/README.md). Jump to [RIS normalization](math/ris.md) if a winner seems too bright, [reservoir merging](math/reservoir-combination.md) if counts are confusing, or [the wall example](math/jacobians.md) if you are unsure which way the Jacobian goes.

## Research directions

| If you're asking… | Browse | Start with |
| --- | --- | --- |
| Why do the weights work? | [Foundations](resources/papers.md#foundations) | [ReSTIR DI](https://thelogarhythm.github.io/restir-lab/#paper=restir_di2020) |
| What makes a good neighbor? | [Reuse quality](resources/papers.md#reuse-quality) | [Production ReSTIR](https://thelogarhythm.github.io/restir-lab/#paper=production2021) |
| What happens when the camera moves or the lens opens? | [Cameras and motion](resources/papers.md#cameras-and-motion) | [Area ReSTIR](https://thelogarhythm.github.io/restir-lab/#paper=area2024) |
| Can I reuse indirect paths or sample fog? | [Light transport](resources/papers.md#light-transport) | [ReSTIR GI](https://thelogarhythm.github.io/restir-lab/#paper=restir_gi2021) |
| What if I need a derivative? | [Estimator extensions](resources/papers.md#estimator-extensions) | [Inverse rendering](https://thelogarhythm.github.io/restir-lab/#paper=inverse2023) |
| Where can I see this running? | [Learning and implementation](resources/papers.md#learning-and-implementation) | [SIGGRAPH course](https://thelogarhythm.github.io/restir-lab/#paper=course2023) |

The [paper index](resources/papers.md) labels each entry as **Mainline**, **Branch**, **Optimization** or **Resource**. Start with the mainline for the theory, then pick a problem you care about.

## Code and experiments

- [RTXDI](https://github.com/NVIDIA-RTX/RTXDI) has a minimal sample for tracing the direct-lighting passes. [Falcor](https://github.com/NVIDIAGameWorks/Falcor) provides a research renderer for path tracing.
- Compare [Daqi Lin's ReSTIR PT](https://github.com/DQLin/ReSTIR_PT) with [NVIDIA RTX Path Tracing](https://github.com/NVIDIA-RTX/RTXPT). For another DI implementation, see [tatran5's renderer](https://github.com/tatran5/Reservoir-Spatio-Temporal-Importance-Resampling-ReSTIR).
- [ReSTIR Lab](https://github.com/TheLogarhythm/restir-lab) hosts the Explorer and experiments with RTXDI and Falcor. Its [six-view comparison](https://github.com/TheLogarhythm/restir-lab/blob/main/results/summaries/falcor-pt-spatial-reuse/README.md) tests ordinary spatial reuse against project adaptations of PDF Similarity and CGNS. The runs match sampling settings. GPU time varies by method.
- For the original authors' explanation, watch the [2020 DI presentation](https://developer.nvidia.com/siggraph/2020/video/sig02-vid).

## Contributing

Link to a primary source, name the problem it solves and suggest what to read first. For a method relationship, point to the section or figure where the later work uses the earlier technique. Include code or a talk when it helps readers try the idea.

[CC0 1.0](LICENSE) applies to the original guide. Linked papers, software and third-party material retain their own terms.
