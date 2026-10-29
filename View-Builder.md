# View Builder

## MVS Extensions

#### DirectVolumeLoadingExtension

MolViewStudio's volume view models support a `direct_volume` rendering type, but the
[MVS specification](https://github.com/molstar/molstar/blob/master/src/extensions/mvs/mvs-data.md) has no
notion of a transfer function. Instead of inventing a new node kind, we keep the node's official
`params.type` as `"isosurface"` (a graceful fallback that every MVS viewer understands) and store the
transfer function in the node's `custom.transfer_function` payload:

```json
{
    "kind": "volume_representation",
    "params": { "type": { "name": "isosurface", "params": { ... } } },
    "custom": {
        "transfer_function": {
            "control_points": [[0.2, 0.0], [0.25, 0.05], ...],
            "color_stops": [[0.0, "#1d4ed8"], [0.5, "#38bdf8"], [1.0, "#fde047"]]
        }
    }
}
```

**DirectVolumeLoadingExtension** (in `src/ui/lib/molstar/directVolume.ts`) is the translation layer
between the two worlds. It is an [MVS loading extension](https://github.com/molstar/molstar/blob/master/src/extensions/mvs/load.md):
while the MVS tree is being loaded into Mol*, it runs on every node, and for `volume_representation`
nodes carrying `custom.transfer_function` it rewrites the fallback representation's params **in
place** — same state node, direct-volume params. When the tree is rendered in other MVS viewers,
the `isosurface` fallback is used instead, so the files stay portable.

### What is a transfer function?

Direct volume rendering draws the whole density field, not just a contour surface. Every voxel is
sampled and composited along the camera rays, and the transfer function decides **how each voxel
value is drawn**: its color and its opacity.

The transfer function has two parts, both defined over the volume's value range:

- **Opacity curve (control points)** — a list of `[x, alpha]` points. The **x axis** is the voxel
  value, normalized to `[0, 1]` over the volume's `[min, max]` grid statistics (the UI also shows
  the raw value and its sigma offset). The **y axis** is alpha (opacity) in `[0, 1]`. Mol* smooths
  the points with a Catmull-Rom spline into a 256-entry 1D lookup texture.
- **Color gradient (color stops)** — a list of `{ x, color }` stops over the same normalized x axis.
  Each stop is a `#rrggbb` color; the gradient between two stops is interpolated linearly in RGB.

A little math, for intuition:

```
v = (value - min) / (max - min)          normalized voxel value
alpha(v) = spline(control points)(v)     opacity of the sample
color(v) = lerp between adjacent color stops
sampleAlpha = alpha(v) * opacity         `opacity` multiplies the whole curve (MVS `opacity` node)
```

The final image is built by classic emission–absorption ray integration — each sample contributes
`color(v) * sampleAlpha` and attenuates everything behind it by `(1 - sampleAlpha)`:

```
C = Σ  color(v_i) · α_i · Π_{j<i} (1 - α_j)
```

So a narrow peak in the opacity curve (alpha near zero everywhere except a small band) renders like
an isosurface at that value, while a wide ramp renders the field as a translucent "cloud".

### Presets and editing

**Presets** are data-aware starting curves computed from the volume's robust statistics
(`Grid.getRobustStats` with zero values ignored: mean, sigma, p99) — e.g. *Ramp (auto)* for a smooth
cloud, *Sharp surface (~+2σ)* for a thin iso-band. They are computed in
`getTransferFunctionPresets` and offered in a dropdown; picking one replaces the control points.

New **color stops** are added by clicking the gradient strip, and dragged to move; the currently
selected stop can be recolored, repositioned numerically, or removed.

### How rendering actually happens

The extension does not render anything itself. `buildDirectVolumeRepresentationParams` only
*collects parameters* for Mol* and lets Mol* do the rest:

- the transfer function's control points become the `direct-volume` representation's `controlPoints`
  (the alpha curve), with Mol*'s own `DirectVolumeParams` defaults filling in the rest;
- the color stops become the `volume-value` color theme (`colorList` with `kind: "interpolate"`;
  stop offsets are rounded to 3 decimals, because Mol*'s palette sizes its lookup table as
  10^precision — full double-precision offsets would crash it);
- the overall `alpha` multiplier comes from the MVS `opacity` node, and clipping from the `clipping`
  child node if present.

One caveat: direct volume rendering uploads the grid into a WebGL 3D texture, so very large grids
exceed GPU limits. Mol* refuses such volumes with *"volume too large for direct-volume
rendering"* — the volume is expected to be downsampled in Processing first.

### UI

The whole feature is exposed through the **TransferFunctionSection** component
(`src/ui/features/viewer/components/scene-manager/view-builder-sidebar/volume/TransferFunctionSection.tsx`),
shown in the View Builder sidebar on a volume asset when its type is `direct_volume` (the regular
Representation section is hidden then). It renders Mol*'s `LineGraphComponent` with the volume's
value histogram behind the control points (resolved from the loaded Mol* state, see the
*MVS tags* page), the preset dropdown, the color gradient strip aligned to the graph's x axis, and
the selected stop editor.
