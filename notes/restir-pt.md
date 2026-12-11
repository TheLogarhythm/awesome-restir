# ReSTIR PT · Moving a path between pixels

Lin et al., SIGGRAPH 2022 · [Paper](https://research.nvidia.com/labs/rtr/publication/lin2022generalized/) · [PDF](https://d1qx31qr3h6wln.cloudfront.net/publications/sig22_GRIS.pdf) · [Explorer](https://thelogarhythm.github.io/restir-lab/#paper=gris2022) · [Author code](https://github.com/DQLin/ReSTIR_PT) · [Home](../README.md)

[GRIS](gris.md) gives the weighting rules. The second half of the paper asks how to turn a useful path at one pixel into a useful path at another, with a limited budget for rays and storage.

## Read Figure 5 from the camera

Suppose you see a sunlit wall reflected in polished metal. Your neighbor found a bright path. Connecting your surface point directly to the neighbor's next vertex might miss the narrow reflection lobe. The connection could be visible and still contribute almost nothing.

| Shift | What stays the same? | What can go wrong? |
| --- | --- | --- |
| Reconnection | Keep a downstream vertex and connect a new segment to it. | The new direction might be occluded or fall outside a glossy lobe. |
| Random replay | Reuse random numbers to sample scattering at the new vertices. | A small change can send the ray to a different object. More bounces cost more rays. |
| Hybrid | Replay where reconnection is a poor fit, then reconnect when the path meets the chosen conditions. | Forward and reverse choices must agree on a valid mapping. Some proposals fail. |

See [shift mappings](../math/shift-mappings.md) for the role of the inverse. In Figure 5, replay carries the offset path through the early bounces. The new third vertex connects to the original fourth vertex. The two consecutive rough vertices make that connection more forgiving. Trace the alternative early connection in the caption to see why roughness matters.

## Where the renderer spends time

- **Generate.** The real-time prototype traces one path tree per pixel, then resamples one path from that tree (§8.3). A reservoir stores the winning path in a form that supports the chosen shift. The prototype in §8.2 keeps a replay seed and reconnection data along with the weights.
- **Reuse.** Try reprojected history, then spatial neighbors (§6.3). Shift each proposed path to the receiver. Check validity, evaluate its new contribution and account for the Jacobian. Computing multiple importance sampling (MIS) weights can also require evaluating shifts in the other direction.
- **Estimate.** Multiply the selected path contribution by its contribution weight. The paper calls $M$ a confidence weight (§6). Capping it limits the influence of earlier frames. Even an uncapped count can include repeated descendants of the same path.

## Compare two costs

In Figure 6, compare the reconnection and hybrid images of the glossy boxes. Both use one sample per pixel. Now read the timings. If the cheaper method could trace more paths in the same time, what experiment would settle which image is better?

The [author implementation](https://github.com/DQLin/ReSTIR_PT) accompanies the paper. [ReSTIR Lab's Falcor methods](https://github.com/TheLogarhythm/restir-lab/blob/main/docs/reproductions/falcor-pt.md) describe separate adaptations of spatial reuse. Keep their measurements tied to the corresponding implementation.

[Next: Conditional RIS](conditional-ris.md) · [Compare DI, GI and PT](../comparisons/di-vs-gi-vs-pt.md)
