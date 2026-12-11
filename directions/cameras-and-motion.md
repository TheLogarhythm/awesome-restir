# Cameras and motion · Where did the sample go?

[Directions](README.md) · [Sources](../resources/papers.md#cameras-and-motion) · [Start in Explorer](https://thelogarhythm.github.io/restir-lab/#paper=area2024)

A thin fence moves across a bright wall. In one pixel, a ray through the left side hits the wire and a ray through the right side reaches the wall. A single depth and motion vector for the pixel cannot describe both paths.

## Follow the fence through three papers

**Which ray did we trace?** [Area ReSTIR](https://thelogarhythm.github.io/restir-lab/#paper=area2024) includes the film position within the pixel and the point on the lens. Each contributes two coordinates. Opening the aperture makes the lens sample matter even when the pixel stays fixed. Inspect the [project images](https://research.nvidia.com/labs/rtr/publication/zhang2024area/) for the difference between fine edges and out-of-focus highlights.

**Where did its first hit move?** Backward reprojection starts from a current pixel and looks into the past. [Reservoir Splatting](https://thelogarhythm.github.io/restir-lab/#paper=splatting2025) starts from a previous path's first hit and projects it forward. Separate wall and wire samples can land in different pixels. Multiple samples may also land together, leaving other pixels empty. Section 4 of the [paper](https://research.nvidia.com/labs/rtr/publication/liu2025splatting/) describes the forward pass. Look for the backward proposals used alongside it.

**Was the wall visible last frame?** If the wire covered the wall, a single visible layer may have lost the wall's history. [Multi-Layer Reservoir Splatting](https://thelogarhythm.github.io/restir-lab/#paper=multilayer2026) retains occluded samples in additional layers. Moving information between layers costs work. Depth ranges help avoid unnecessary ray queries. A wall that has never been seen still needs fresh samples.

## When the surface changes identity

A mesh can change topology as the camera moves away. The old triangle index may cease to identify the same place. [ReSTIR LoD](https://thelogarhythm.github.io/restir-lab/#paper=lod2026) uses consistent texture coordinates across levels of detail to recover a correspondence. Read §4.4 with [the Jacobian example](../math/jacobians.md) nearby.

[Object-space shading](https://thelogarhythm.github.io/restir-lab/#paper=object_space2024) takes another route. Store samples on the surface and search adjacent surface elements. The paper's ReSTIR GI experiment omits bias correction (§4). Keep that limitation in mind when comparing images.

With the fence still and the aperture open, two lens samples may see different surfaces. With the aperture closed and the fence moving, the wall may have been visible two frames ago. The first case calls for a camera model that includes the lens. The second can benefit from retained layers.
