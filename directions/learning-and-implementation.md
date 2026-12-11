# Learning and implementation · From a figure to a frame

[Directions](README.md) · [Sources](../resources/papers.md#learning-and-implementation) · [Start in Explorer](https://thelogarhythm.github.io/restir-lab/#paper=course2023)

Pick one pixel and keep a small record of what it stores. Each time a pass changes the winner, write down the old sample, the new one and the reason the new one could win.

## Without a renderer

Start with the [SIGGRAPH course](https://intro-to-restir.cwyman.org/). Pause at the first reservoir update and run [three candidates](../notes/foundations.md) through it on paper. Then open the [DI](https://thelogarhythm.github.io/restir-lab/#paper=restir_di2020) and [GI](https://thelogarhythm.github.io/restir-lab/#paper=restir_gi2021) entries and choose **View ReSTIR DI pipeline** or **View ReSTIR GI pipeline**.

Trace the arrows that leave the temporal pass. Which buffer supplies next frame's history in the GI diagram? Which buffer supplies the current shading result? [The GI guide](../notes/restir-gi.md) explains how those two roles differ.

## With source code

| Starting point | What to locate |
| --- | --- |
| [RTXDI](https://github.com/NVIDIA-RTX/RTXDI) | In the minimal sample, find the local reservoir and the step that evaluates the light at a new surface. Identify the target score and the final contribution weight. |
| [Grid-based light reservoirs (ReGIR)](https://thelogarhythm.github.io/restir-lab/#paper=regir2021) | Read [chapter 23, §23.3](https://cwyman.org/papers/rtg2-manyLightReGIR.pdf). A world-space grid preselects lights. What material information becomes available when a shading point resamples those candidates? |
| [ReSTIR PT](https://github.com/DQLin/ReSTIR_PT) | Use [the path guide](../notes/restir-pt.md) to trace where the implementation needs a replay seed and where it needs a surface vertex. |
| [ReSTIR Lab](https://github.com/TheLogarhythm/restir-lab) | Read the [Falcor adaptations](https://github.com/TheLogarhythm/restir-lab/blob/main/docs/reproductions/falcor-pt.md). Compare the project's point reservoirs with the area reservoirs in the [CGNS authors' Fast configuration](https://research.nvidia.com/labs/rtr/publication/junkins2026compatibility/). |

## Read one result critically

Open the [six-view comparison](https://github.com/TheLogarhythm/restir-lab/blob/main/results/summaries/falcor-pt-spatial-reuse/README.md) at Emerald Square. The project's CGNS adaptation lowers [symmetric mean absolute percentage error (SMAPE)](https://github.com/TheLogarhythm/restir-lab/blob/main/docs/metrics.md) on linear luminance from 25.55% to 19.74%. The difference is **5.81 percentage points**, about **22.7% relative** to ordinary reuse.

The GPU timing cells for that scene are blank because repeated measurements disagreed. The comparison fixes samples per pixel and enables temporal reuse. It cannot tell you which method gives the best image in the same number of milliseconds. For the controls, see the [benchmark protocol](https://github.com/TheLogarhythm/restir-lab/blob/main/docs/reproductions/pt-6-views-spatial-compare.md).

**Try it.** Choose one timed scene. If the slower method had to meet the faster method's frame budget, what would you measure again?
