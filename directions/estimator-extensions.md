# Estimator extensions · What are we estimating?

[Directions](README.md) · [Sources](../resources/papers.md#estimator-extensions) · [Start in Explorer](https://thelogarhythm.github.io/restir-lab/#paper=inverse2023)

The word *gradient* can refer to two different experiments. Change a texture parameter and ask how the image responds. Or leave the scene alone and subtract the color of one pixel from its neighbor. The samples we want to share depend on which question we ask.

## Two kinds of gradients

| | Parameter derivative | Image difference |
| --- | --- | --- |
| What changes? | A scene parameter, such as a texel's reflectance | The pixel where we measure radiance |
| Where does reuse help? | Across nearby optimization iterations | Across neighboring pixels and frames |
| What can be negative? | The change in a pixel value as a parameter increases | The signed difference between two pixel values |

[Inverse-rendering ReSTIR](https://thelogarhythm.github.io/restir-lab/#paper=inverse2023) reuses differential samples during optimization. Look for the distinction between changes within a visible region and changes at a boundary. [Parameter-space ReSTIR](https://thelogarhythm.github.io/restir-lab/#paper=parameter2023) associates reservoirs with optimization parameters. Its [worked explanation](https://weschang.com/publications/restir-dr/) follows a derivative back to the parameter that produced it.

[Gradient-Domain ReSTIR PT](https://thelogarhythm.github.io/restir-lab/#paper=gradient2026) estimates pixel differences alongside colors. When a pair spans a foreground edge, its two pixels can have different motion vectors. [Section 4.3.1](https://research.nvidia.com/labs/rtr/publication/wang2026gradient/wang2026gradient.pdf) uses the nearer pixel's fractional motion vector for both endpoints to help preserve depth ordering. The final image still requires reconstruction.

In either setting, the result can be signed. Reservoir selection probabilities must remain nonnegative. Look for where each method separates the selection score from the signed quantity accumulated at the end.

## Three more questions

- **Why does color noise remain?** A path with high luminance can contribute very little blue. [ReSTCV](https://thelogarhythm.github.io/restir-lab/#paper=restcv2026) uses control variates and corrections to reduce residual color noise. Compare this with the separate channel reservoirs in [RGB ReSTIR](https://thelogarhythm.github.io/restir-lab/#paper=rgb2026).
- **When did the light arrive?** A [time-of-flight measurement](https://thelogarhythm.github.io/restir-lab/#paper=tof2026) can accept only a narrow interval of optical path lengths. A shifted path can stay visible yet arrive outside the time gate. The [path diagrams](https://juhyeonkim95.github.io/project-pages/tof_restir/) show how the reconnection point moves.
- **Which lights deserve a detailed shadow map?** [ReSTIR-sampled shadow maps](https://thelogarhythm.github.io/restir-lab/#paper=shadow_maps2025) use the selected lights to distribute a rasterization budget. Check which lights receive full maps and how visibility is approximated for the rest.
