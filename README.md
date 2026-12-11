# Awesome ReSTIR

A reading guide to **Reservoir-based Spatiotemporal Importance Resampling (ReSTIR)**, with paper walkthroughs, worked examples and links to implementations.

A renderer might have thousands of lights to choose from and time for only a few shadow rays per pixel. ReSTIR lets a pixel try a light sample that worked for a neighbor or in an earlier frame. A reservoir stores the selected sample and the information needed to weight it.

[Start with the basics](notes/before-restir.md) · [Math guide](math/README.md) · [Research directions](directions/README.md) · [Paper index](resources/papers.md) · [ReSTIR Explorer](https://thelogarhythm.github.io/restir-lab/) · [ReSTIR Lab](https://github.com/TheLogarhythm/restir-lab)

## Start here

New to rendering? Start with [light transport and Monte Carlo sampling](notes/before-restir.md). If you already know how a path tracer samples lights, go straight to [resampling and reservoirs](notes/foundations.md).

Next, use the [SIGGRAPH 2023 course](https://intro-to-restir.cwyman.org/) alongside the [ReSTIR DI walkthrough](notes/restir-di.md). Follow one light sample through the diagram in Explorer and see how its weight changes.

## Interactive research map

[![Open ReSTIR Explorer with ReSTIR DI selected](assets/explorer.png)](https://thelogarhythm.github.io/restir-lab/#paper=restir_di2020)

[Open ReSTIR Explorer](https://thelogarhythm.github.io/restir-lab/). Select a paper, open **Connections** and expand a relationship to see its evidence. Arrows run from earlier to later work. **Method lineage** means the later work adopts or extends a method. A **citation** alone establishes only that the later work references it.

Try [Compatibility-Guided Neighbor Selection (CGNS)](https://thelogarhythm.github.io/restir-lab/#paper=cgns2026). Switch from **Method lineage** to **All connections**. Stochastic MIS appears in the second view because CGNS cites it. The map records no direct method inheritance for that pair.

## Core papers

Read GI before GRIS if you want a concrete example of moving a sample between pixels.

| Read | Question to take to the paper | Explorer |
| --- | --- | --- |
| [Resampled importance sampling (RIS)](https://diglib.eg.org/items/7b8d7c38-ee96-4415-acdd-3dd164fa8fad) · Talbot et al., 2005 | How can we choose one candidate and still estimate an integral? | [RIS](https://thelogarhythm.github.io/restir-lab/#paper=ris2005) |
| [Direct illumination (DI)](https://research.nvidia.com/labs/rtr/publication/bitterli2020spatiotemporal/) · Bitterli et al., 2020 | When is a neighbor's light worth testing here? | [DI](https://thelogarhythm.github.io/restir-lab/#paper=restir_di2020) |
| [Global illumination (GI)](https://research.nvidia.com/publication/2021-06_restir-gi-path-resampling-real-time-path-tracing) · Ouyang et al., 2021 | What changes when we reconnect to a surface instead of a light? | [GI](https://thelogarhythm.github.io/restir-lab/#paper=restir_gi2021) |
| [Generalized RIS (GRIS) and ReSTIR path tracing (PT)](https://research.nvidia.com/labs/rtr/publication/lin2022generalized/) · Lin et al., 2022 | How do we weight a path when we cannot evaluate its sampling density? | [GRIS](https://thelogarhythm.github.io/restir-lab/#paper=gris2022) |
| [Conditional RIS](https://research.nvidia.com/labs/rtr/publication/kettunen2023conditional/) · Kettunen et al., 2023 | Which part of a path can stay fixed while the rest is resampled? | [Conditional RIS](https://thelogarhythm.github.io/restir-lab/#paper=conditional2023) |

**Reading guides** · [DI](notes/restir-di.md) → [GI](notes/restir-gi.md) → [GRIS](notes/gris.md) → [ReSTIR PT](notes/restir-pt.md) → [Conditional RIS](notes/conditional-ris.md)

[Compare DI, GI and PT in one room](comparisons/di-vs-gi-vs-pt.md) to see which parts of a path each method can reuse.

## Mathematical foundations

[The math guide](math/README.md) follows two lamps from a first Monte Carlo estimate to a reservoir merge. Jump to [RIS normalization](math/ris.md) if a winner seems too bright, [reservoir merging](math/reservoir-combination.md) if counts are confusing, or [the wall example](math/jacobians.md) if you are unsure which way the Jacobian goes.

## Research directions

[Choose a route by the problem you see in a render](directions/README.md), or browse a topic directly.

- [Foundations](directions/foundations.md) · [Reuse quality](directions/reuse-quality.md) · [Cameras and motion](directions/cameras-and-motion.md)
- [Light transport](directions/light-transport.md) · [Estimator extensions](directions/estimator-extensions.md) · [Learning and implementation](directions/learning-and-implementation.md)

The [paper index](resources/papers.md) groups 44 works by research area and labels each as **Mainline**, **Branch**, **Optimization** or **Resource**.

## Code and experiments

- [RTXDI](https://github.com/NVIDIA-RTX/RTXDI) has a minimal sample for tracing the direct-lighting passes. [Falcor](https://github.com/NVIDIAGameWorks/Falcor) provides a research renderer for path tracing.
- Compare [Daqi Lin's ReSTIR PT](https://github.com/DQLin/ReSTIR_PT) with [NVIDIA RTX Path Tracing](https://github.com/NVIDIA-RTX/RTXPT). For another DI implementation, see [tatran5's renderer](https://github.com/tatran5/Reservoir-Spatio-Temporal-Importance-Resampling-ReSTIR).
- [ReSTIR Lab](https://github.com/TheLogarhythm/restir-lab) hosts the Explorer and experiments with RTXDI and Falcor. Its [six-view comparison](https://github.com/TheLogarhythm/restir-lab/blob/main/results/summaries/falcor-pt-spatial-reuse/README.md) tests ordinary spatial reuse against project adaptations of PDF Similarity and CGNS. The runs match sampling settings. GPU time varies by method.
- For the original authors' explanation, watch the [2020 DI presentation](https://developer.nvidia.com/siggraph/2020/video/sig02-vid).

## Contributing

Link to a primary source, name the problem it solves and suggest what to read first. For a method relationship, point to the section or figure where the later work uses the earlier technique. Include code or a talk when it helps readers try the idea.

[CC0 1.0](LICENSE) applies to the original guide. Linked papers, software and third-party material retain their own terms.
