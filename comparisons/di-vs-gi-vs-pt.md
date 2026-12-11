# What changes from ReSTIR DI to GI to PT?

[Home](../README.md) · [DI guide](../notes/restir-di.md) · [GI guide](../notes/restir-gi.md) · [GRIS theory](../notes/gris.md) · [PT guide](../notes/restir-pt.md)

Stand in a room with a ceiling panel, a white wall and a polished floor. A renderer can estimate different parts of the same image with different methods. Follow the camera ray to the floor and ask what a neighboring pixel can offer.

| | ReSTIR DI | ReSTIR GI | ReSTIR PT |
| --- | --- | --- | --- |
| Example path from the camera | Floor → panel | Floor → wall → panel | Floor → glossy object → wall → panel |
| What the neighbor offers | A light sample | A secondary surface point with estimated outgoing radiance | A path represented by the data needed to shift it |
| What changes at the receiver | Direction, material response and visibility to the panel | Direction to the wall, visibility, material response and solid angle | Potentially several vertices, their sampling densities and the path contribution |
| A likely failure | The panel is hidden at the new pixel | The wall reflects different radiance toward the new pixel | Reconnection misses a narrow reflection or replay hits another object |
| First figure to read | [Figure 3](https://research.nvidia.com/sites/default/files/pubs/2020-07_Spatiotemporal-reservoir-resampling/ReSTIR.pdf) | [Figure 4](https://d1qx31qr3h6wln.cloudfront.net/publications/ReSTIR%20GI.pdf) | [Figure 5](https://d1qx31qr3h6wln.cloudfront.net/publications/sig22_GRIS.pdf) |

These paths are examples. GI can include many bounces in the wall's radiance estimate. The PT prototype in §8 of the GRIS paper uses DI for direct light and PT for indirect light. The useful distinction is what the receiver can reconstruct and reevaluate.

## Three small changes to the room

**Put a beam in front of the panel.** The neighboring light still exists. Test the new shadow segment before accepting its contribution. A visibility result copied across the beam's edge can put light in a shadow.

**Replace the white paint with a mirror.** The wall point may remain visible from both pixels. Its outgoing radiance can now depend strongly on the viewing direction. Correcting the solid angle cannot fix the GI approximation that reuses the same radiance.

**Move the camera slightly.** A path through a glossy object may need a different point on the wall. Replaying the scattering choices can preserve a useful direction longer than an immediate reconnection. It also means tracing more segments. Check the timings beside Figure 6 in the PT paper before comparing the images.

## Which paper next?

For many small lights, start with [DI](../notes/restir-di.md). For diffuse bounce lighting, trace the two reservoirs in [GI](../notes/restir-gi.md). For a path through a glossy object, work through the shift in [PT](../notes/restir-pt.md). If the question is why any of these weights work, start with [GRIS](../notes/gris.md).
