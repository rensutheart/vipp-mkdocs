# Node Index

This page lists all **147 operation specifications** registered by
`NODE_LIBRARY` in 0.16.0a12. The palette exposes **145**: the two
legacy scatter raster operations remain loadable but are hidden from new-node
selection. The 0.16.0a1 additions are **Grow Regions from Seeds — CellProfiler
Propagation** and six [CellProfiler compartment stages](cellprofiler-compartments.md);
0.15.0a5 has **126** specifications and **124** palette nodes.

!!! info "New in 0.16.0a12"
    **Extract Time Point** selects a zero-based frame on an explicit time axis
    under **Image Data → Axes & Regions** and is included in the counts above.
    See [channel and axis controls](channel-axis-controls.md#extract-one-time-point).

!!! info "New in 0.16.0a3"
    **Template Match**, **Find Peaks**, and **Detect Spots per Frame** are
    CPU nodes under **Image Data → Detection**; **Build Tracks** is under
    **Image Data → Tracking**. All four are included in the release counts below.

!!! info "New in 0.16.0a4"
    **Review Images** is a presentation-only two-input sink with **Open review…**,
    a linked side-by-side/overlay window and saved display recipes. It has no
    scientific image output and is included in the counts above. See
    [the review reference](image-review.md). **Compare Images** remains the
    separate quantitative comparison node. **ImageJ Gaussian Blur** adds the
    bounded CPU ImageJ 1.54p compatibility operation under Smoothing & Denoising.

!!! info "New in 0.16.0a2"
    Five additions are included in the counts above: **Estimate
    Registration**, **Apply Transform**, **Compare Images**, **Skeletonize
    Labels** and **Analyze Skeleton per Label**. The registration nodes are
    described [below](#registration).

    **Skeletonize Labels** and **Analyze Skeleton per Label** are marked
    separately below. They preserve original object IDs for morphology joins;
    see the [skeleton reference](skeleton-nodes.md#choose-what-an-id-means).
    Existing **Label Skeleton Components** behavior is unchanged.

**Save Image** accepts images or 3D meshes and passes the connected
image/mesh type downstream. Its format menu and **Batch Output**'s menu follow
the connected input; see [mesh saving](../workflows/mask-to-mesh.md#save-the-mesh).

!!! info "Scope of this reference"
    Titles and families follow the 0.16.0a12 source registry.
    Input and output summaries describe the ordinary/default ports; `Split Channels`,
    `Split Axis`, `Born-Wolf PSF`, and other multi-output nodes can resolve ports
    from runtime data. Parameter widgets, defaults, and bounds in the installed
    release remain the source of truth until a generated parameter reference is
    published.

Since 0.14.0a1, manual/cached nodes and nodes selected for isolated tuning use
the same graph-wide execution language.
Bright amber identifies the node that needs action; dark amber identifies
downstream nodes that are stale but waiting for that action. **Tune node in
isolation** recalculates only the selected node until
the session is applied or cancelled. This changes execution and presentation,
not the operation's scientific definition.

Implemented nodes can also show an actual-run **CPU**, **GPU · CuPy**, or amber
**CPU fallback** badge. The badge is execution provenance for
the accepted result, not part of the operation's scientific definition. A GPU
choice appears for an operation with a declared provider; it is not filtered by
the current dtype, parameters, shape, memory, dependencies, or environment.
Call-specific admission happens during planning and can select CPU, visibly
fall back, or fail. See the
[0.15.0a3 CPU/GPU operation matrix](../how-to/choose-compute.md#gpu-regions-in-0150a3)
for the accelerated node families and their current public regions.

| Family | Palette nodes |
| --- | ---: |
| Image Data | 33 |
| Filtering | 19 |
| Segmentation | 22 |
| Morphology | 16 |
| 3D Meshes | 8 |
| Measurements | 16 |
| Colocalization & Spatial Analysis | 13 |
| Label Operations | 10 |
| Intensity & Contrast | 5 |
| Projection | 3 |
| **Total** | **145** |

## Image Data

### Review

| Node | Inputs | Outputs | Purpose |
| --- | --- | --- | --- |
| `Review Images` (new in 0.16.0a4) | current aligned Image A, optional Image B | none | Open linked side-by-side or overlay panes; display recipes do not change scientific arrays or calculations. See [linked image review](image-review.md). |

### Detection

| Node | Input | Output | Use |
| --- | --- | --- | --- |
| `Template Match` | scalar YX/ZYX search and template images | calibrated match scores and Boolean valid scores | Match one fixed-size, fixed-orientation pattern over complete source windows. |
| `Find Peaks` | scalar score/intensity image and optional valid mask | detection table | Retain local maxima with explicit cutoff, pixel/physical separation, border exclusion and result cap. |
| `Detect Spots per Frame` | scalar TYX/TZYX and optional fixed spatial template | frame-indexed observations | Detect independently per frame, retaining empty/capped-frame evidence. |

See [Detect repeated patterns](../how-to/detect-patterns.md) and the
[coordinate, validity and separation rules](detection.md). No segmentation labels
or editable points output are created.

### Tracking

**Build Tracks** consumes a complete calibrated observation series from Detect
Spots per Frame or time-series object measurements. It outputs **Tracked
observations** and **Track summary** tables with one-to-one links, explicit gaps and review
flags. See [Track objects and spots](../how-to/track-objects.md) and
[tracking rules](tracking.md). It does not infer divisions or fusions.

### Registration

These three CPU nodes are new in 0.16.0a2. See
[Register images and correct drift](../how-to/register-images.md) and the
[registration reference](registration.md).

| Node | Input | Output | Use |
| --- | --- | --- | --- |
| `Estimate Registration` | two images or one time series | transform and diagnostics table | Estimate translation, rigid or affine motion; whole XYZ volumes move as units. |
| `Apply Transform` | array and transform | aligned array and valid coverage mask | Resample original data once and reuse motion across compatible channels/labels. |
| `Compare Images` | two aligned arrays, optional coverage mask | table | Compare RMSE, correlation, SSIM and PSNR without implicit registration or normalization. |

### Source & Output

| Node | Input | Output | Use |
| --- | --- | --- | --- |
| `Image Source` | none | image | Load a napari layer, file, store, or bundled sample. |
| `Save Image` | array or mesh | same as input | Save an image or mesh during interactive recompute. |
| `Batch Output` | any | same as input | Mark an output for folder batch execution. |

### Axes & Regions

| Node | Input | Output | Use |
| --- | --- | --- | --- |
| `Crop Stack` | image, mask, or labels | same as input | Crop explicit Y/X and optional Z edges while preserving T/C, graph-port type, calibration, and origin; an eligible sole direct local OME-Zarr source can read only the retained window. |
| `Select Axis Slice` | array | any | Keep or select an index/range along an axis. |
| [`Extract Time Point`](channel-axis-controls.md#extract-one-time-point) (new in 0.16.0a12) | image, mask, or labels | same as input | Select one zero-based index on an explicit time axis and remove that axis from the output. |
| `Split Axis` | array | dynamic outputs | Split time, z, or other non-channel axes. |
| `Reorder Axes` | array | same as input | Transpose pixels and their existing axis records into a reviewed order; does not rename axes. |
| `Set Pixel Size / Units` | array | same as input | Repair or define physical calibration. |
| `Set Microscope Metadata` | array | same as input | Record missing channel emission wavelengths, objective numerical aperture, or immersion refractive index without changing pixels. |
| `Rescale Axes` | array | same as input | Resample X/Y/Z and update physical scale. |

### Channels & Composites

| Node | Input | Output | Use |
| --- | --- | --- | --- |
| `Extract Channel` | array | image | Select one channel from a multichannel image. |
| `Combine Channels` | array inputs | image | Stack inputs into a multichannel image. |
| `Split Channels` | array | dynamic outputs | Emit one output per channel. |
| `Composite → RGB` | array | image | Render multichannel data as RGB. |
| `Assign Channel Colors` | array | same as input | Change carried channel display colors. |

`Composite → RGB` separates **Channel axis mode** and **RGB mapping mode**.
Each can be Auto, with its resolved choice shown read-only, or Manual. Manual
axis mode permits any valid deliberate axis choice. Manual mapping provides a
dynamic selector for every source channel: Unassigned, Red, Green, Blue,
Magenta, Cyan, or Yellow. Unassigned channels contribute nothing; all assigned
channels, including stacks wider than RGB/RGBA, mix additively. Changing the
mapping invalidates the composite and its descendants only. Every calculated
manual result upstream remains cached in every cache mode; unchanged automatic
intermediates remain eligible for normal Smart/Low-memory pruning. Intensity
mapping is a separate native-preserving versus explicitly lossy percentile
choice.

### Math & Logic

| Node | Input | Output | Use |
| --- | --- | --- | --- |
| `Calculate New Image` | arrays | image | Weighted multi-input image calculation. |
| `Add` | arrays | image | Add images. |
| `Subtract` | arrays | image | Subtract images. |
| `Ratio` | arrays | image | Ratio image with epsilon guard. |
| `Mask Image` | image plus mask/labels | image | Apply mask to image, broadcasting over compatible axes. |
| `Logical AND` | arrays | mask | Combine masks. |
| `Logical OR` | arrays | mask | Combine masks. |
| `Logical XOR` | arrays | mask | Exclusive mask combination. |
| `Invert` | any | any | Invert masks or intensity-like inputs. |

### Utilities

| Node | Input | Output | Use |
| --- | --- | --- | --- |
| `Convert Dtype` | array | any | Convert array dtype. |

## Intensity & Contrast

| Node | Output | Use |
| --- | --- | --- |
| `Linear Scale + Offset` | image | Apply scale and offset. |
| `Gamma Correction` | image | Nonlinear brightness/contrast remapping. |
| `Rescale Intensity` | image | Contrast stretch between input/output ranges. |
| `Normalize` | image | Normalize intensity values. |
| `Clamp Intensity` | image | Clamp values to the chosen lower and upper bounds. |

`Rescale Intensity` offers exact full-input percentiles or saved explicit input
values. `Clamp Intensity` offers an unchanged full-data-range mode or saved explicit clamp
values. Integer percentiles and clipping preserve native int64/uint64 levels;
unrepresentable fractional bounds or intervals too wide for faithful ratio
arithmetic report an error rather than being silently rounded. Auto Contrast
for `Linear Scale + Offset` writes calculated parameters
and is not merely a display adjustment. See
[Tune without fooling yourself](../scientific-practice/parameter-tuning.md).

## Filtering

### Background Correction

| Node | Output | Use |
| --- | --- | --- |
| `Rolling-Ball Background` | image | Estimate background. |
| `Subtract Background` | image | Remove smooth background. |

### Smoothing And Denoising

| Node | Output | Use |
| --- | --- | --- |
| `Average Blur` | image | Simple local averaging. |
| `Gaussian Blur` | image | Gaussian smoothing. |
| `ImageJ Gaussian Blur` (new in 0.16.0a4) | image | CPU ImageJ 1.54p direct Gaussian on scalar uint8/uint16/finite float32 YX planes, sigma 0–8.5 pixels. See [compatibility limits](fiji-imagej-compatibility.md#imagej-gaussian-blur). |
| `Smooth — CellProfiler Gaussian` (new in 0.16.0a1) | image | One YX float32 plane; diameter-to-sigma conversion and normalized borders from CP4.2.6. See [profile](cellprofiler-compartments.md). |
| `Gaussian Blur 3D` | image | Volumetric Gaussian smoothing. |
| `Median Filter` | image | Remove salt-and-pepper noise. |
| `Sigma Filter` | image | Edge-preserving local smoothing using a sigma-selected circular neighborhood; see [Sigma Filter Plus compatibility](fiji-imagej-compatibility.md#sigma-filter). |
| `Bilateral Filtering` | image | Edge-preserving smoothing. |
| `Non-Local Means` | image | Denoising for suitable data. |

### Edge And Detail

| Node | Output | Use |
| --- | --- | --- |
| `Difference of Gaussians` | image | Enhance features by scale difference. |
| `Unsharp Mask` | image | Sharpen details. |
| `Sobel Edges` | image | Edge magnitude image. |
| `Canny Edges` | mask | Edge mask. |
| `Laplace Filter` | image | Laplacian edge/detail response. |

### Restoration And PSF

These nodes have been public since 0.14.0a1 and remain available in 0.15.0a2.
They have synthetic examples and automated coverage, but broad real-image
restoration validation remains an evidence gap;
see [validation status](validation-status.md).

| Node | Input | Output | Execution | Use |
| --- | --- | --- | --- | --- |
| `Born-Wolf PSF` | image/reference metadata | image | automatic | Generate a PSF from metadata or parameter overrides. |
| `Prepare / Validate PSF` | image | image | automatic | Center, clip, normalize, and validate a PSF. |
| `Richardson-Lucy Deconvolution` | image plus PSF | image | manual | Baseline PSF-aware deconvolution. |
| `Richardson-Lucy TV Deconvolution` | image plus PSF | image | manual | TV-regularized Richardson-Lucy restoration. |

## Projection

| Node | Output | Use |
| --- | --- | --- |
| `Maximum Projection` | image | Quick maximum intensity projection. |
| `Project Image` | image | Axis-aware projection with selectable reducer. |
| `Orthogonal Projection` | image | Orthogonal view respecting physical scale. |

## Segmentation

### Global Thresholds

| Node | Output |
| --- | --- |
| `Otsu Threshold` | mask |
| `Triangle Threshold` | mask |
| `Li Threshold` | mask |
| `Threshold — CellProfiler Minimum Cross-Entropy` (new in 0.16.0a1) | mask; normalized float32 YX profile with threshold calculated before optional smoothing |
| `Yen Threshold` | mask |
| `Isodata Threshold` | mask |
| `Minimum Threshold` | mask |
| `Binary Threshold` | mask |
| `Hysteresis Threshold` | mask |
| `ImageJ Default Threshold (8-bit)` ([experimental compatibility](fiji-imagej-compatibility.md#imagej-default-threshold)) | mask |

Otsu, Triangle, Yen, Isodata, and Minimum count every finite input value.
Integers use exact native levels for observed spans up to 65,536; floats use the
saved 2–65,536 bin setting (default 256). Li operates on raw finite values.
Minimum also saves its maximum smoothing iterations and fails explicitly when
it cannot identify a valid two-peak histogram. See
[Segmentation and label cleanup](../workflows/segmentation-label-cleanup.md).

### Local Thresholds

| Node | Output |
| --- | --- |
| `Adaptive Mean Threshold` | mask |
| `Adaptive Gaussian Threshold` | mask |
| `Sauvola Threshold` | mask |
| `Niblack Threshold` | mask |

### Object Separation

| Node | Input | Output | Use |
| --- | --- | --- | --- |
| `Auto Watershed From Mask` | mask/array | labels | One-node marker watershed helper. |
| `Euclidean Distance Transform` | array | image | Distance map for watershed. |
| `H-Maxima Markers` | array | labels | Marker generation. |
| `Marker-Controlled Watershed` | image/distance plus markers plus mask | labels | Split touching objects. |
| `Segment Nuclei — CellProfiler Shape` (new in 0.16.0a1) | normalized float32 nuclear image | retained and pre-filter labels | Manual/cached 2D CP4.2.6 shape profile. |
| `Prepare Seeds — CellProfiler Propagation` (new in 0.16.0a1) | pre-filter plus retained nuclei | labels | Preserve excluded border competitors for faithful cell growth. |
| `Grow Regions from Seeds — CellProfiler Propagation` (new in 0.16.0a1) | guidance image plus seed labels plus Boolean foreground mask | labels | Manual/cached CPU growth on one YX plane using Centrosome. See [inputs and compatibility](seeded-segmentation.md). |
| `Expand Labels` | labels | labels | Grow labels without overlap. |

## Morphology

| Node | Input | Output | Use |
| --- | --- | --- | --- |
| `Dilation` | array | mask | Expand foreground. |
| `Erosion` | array | mask | Shrink foreground. |
| `Convex Hull` | Boolean mask | mask | Fill one convex hull around all foreground per 2D slice or 3D volume. See [scope and caveats](../workflows/segmentation-label-cleanup.md#convex-hull). |
| `Opening` | array | mask | Remove small foreground structures. |
| `Closing` | array | mask | Close small gaps. |
| `Top Hat` | array | mask | Binary top-hat operation. |
| `Black Hat` | array | mask | Binary black-hat operation. |
| `Morphological Gradient` | array | mask | Boundary-like morphology response. |
| `Fill Holes` | mask | mask | Fill enclosed holes by area/volume. |
| `Remove Small Objects` | mask or labels | same type | Remove connected objects below size threshold. |
| `Remove Outliers (Binary)` | mask | mask | Remove foreground specks or fill background notches with circular YX neighborhoods; see [ImageJ compatibility limits](fiji-imagej-compatibility.md#remove-outliers-binary). |

### Skeleton / Network QC

| Node | Input | Output |
| --- | --- | --- |
| `Skeletonize` | mask | mask |
| `Skeletonize Labels` (new in 0.16.0a2) | original labels | skeleton with original labels |
| `Skeleton Keypoints` | mask | endpoints, junctions, isolated masks |
| `Skeleton Graph Overlay` | mask | RGB image |
| `Prune Skeleton Branches` | mask | mask |

<span id="3d-meshes-nightly"></span>

## 3D Meshes

All eight nodes are CPU operations, manual/cached by default. Mesh outputs are
inspected as napari surfaces, not graph thumbnails. See the
[mesh-object tutorial](../workflows/mask-to-mesh.md) for grouping, calibration,
refinement caveats and 3MF/OBJ export.

| Group | Node | Input → output | Use |
| --- | --- | --- | --- |
| Create surfaces | `Mask to 3D Mesh` | Boolean 3D mask → mesh | One foreground object or separate face-connected objects. |
| Create surfaces | `Labels to 3D Mesh` | 3D labels → mesh | One mesh object per positive label, retaining IDs. |
| Objects & colours | `Colour Mesh Objects` | mesh → mesh | Categorical IDs or current-geometry measurement colours. |
| Objects & colours | `Combine Meshes` | 2–16 meshes → mesh | Collect objects and colours in one calibrated frame; no union or registration. |
| Objects & colours | `Split Mesh Objects` | mesh → mesh | Separate shared-edge components; cavity walls split too. |
| Objects & colours | `Filter Mesh Objects` | mesh → mesh | Keep objects inside/outside a measurement or ID range. |
| Refine geometry | `Smooth Mesh` | mesh → mesh | Explicit Taubin-style surface smoothing. |
| Refine geometry | `Simplify Mesh` | mesh → mesh | Approximate quadric-error triangle reduction. |

## Label Operations

| Node | Input | Output | Use |
| --- | --- | --- | --- |
| `Finish Cell Regions — CellProfiler` (new in 0.16.0a1) | grown regions plus retained nuclei | labels | Fill labelled holes and map cells to retained nucleus IDs. |
| `Extract Cytoplasm — CellProfiler` (new in 0.16.0a1) | cells plus nuclei | labels | Subtract nuclei, optionally retaining their one-pixel outline. |
| `Label Connected Components` | mask | labels | Convert mask to object IDs. |
| `Clear Border Objects` | mask or labels | same type | Remove objects touching image boundary. |
| `Filter Labels By Volume` | labels | labels | Keep/remove labels by pixel/voxel count. |
| `Filter Labels By Property` | labels plus table | labels | Filter labels using table columns. |
| `Relabel Sequential` | labels | labels | Compact labels after filtering. |
| `Find Label Boundaries` (new in 0.15.0a3) | labels or Boolean mask | Boolean mask | Same-grid boundary QC with inside/outside/both placement; no retained IDs or mesh. |
| `Label Skeleton Components` | mask | labels | Label connected skeleton components. |
| `Label Skeleton Branches` | mask | labels | Label skeleton branch paths. |

See [Inspect label boundaries](../workflows/segmentation-label-cleanup.md#inspect-label-boundaries)
for placement, connectivity, spatial scope and crop-border caveats. Find Label
Boundaries runs on CPU and preserves the input calibration.

## Measurements

| Node | Input | Output | Execution | Use |
| --- | --- | --- | --- | --- |
| `Intensity Histogram` | numeric image | table | manual | Reproducible full-data intensity distribution with saved bin definitions. |
| `Measure Objects` | labels | table | manual | Object morphology. |
| `Measure Objects + Intensity` | labels plus intensity image | table | manual | Object morphology plus intensity statistics. |
| `Measure 3D Mesh Morphology` | labels, Boolean mask or mesh | table | manual | Surface morphology; existing meshes are measured per object without remeshing. |

### Skeleton / Network QC

| Node | Output | Execution |
| --- | --- | --- |
| `Analyze Skeleton` | table | manual |
| `Analyze Skeleton per Label` (new in 0.16.0a2) | per-original-label summary and component-detail tables | manual |
| `Measure Skeleton Branches` | table | manual |
| `Summarize Skeleton Branches` | table | automatic |
| `Skeleton Graph Tables` | graph-node table and graph-edge table | manual |
| `Measure Overall Skeleton Network` | table | manual |

### Tables

| Node | Input | Output | Use |
| --- | --- | --- | --- |
| `Table Source` (new in 0.16.0a1) | saved VIPP measurement dataset | table | Load collected results with their retained types, units and identity records. |
| `Merge Tables` | tables | table | Join measurement branches. |
| `Add Metadata Columns` | table | table | Add treatment, replicate, condition, batch, or other fields. |
| `Select Table Columns` | table | table | Keep and reorder columns. |
| `Summarize Measurements` / `Statistics` (name and recipe new in 0.16.0a1) | table | table | Descriptive summaries; new recipes explicitly distinguish objects, image means and sample means with weighting, exclusions and counts. |
| `Plot Results` (new in 0.16.0a1) | table | plot | Compare individual/grouped points, histograms, cumulative distributions and scatter plots; open an editable window and export a sized figure. |

See [Plot measurement results](../how-to/plot-measurement-results.md) for
single-image examples, image means, exclusions and export. Plot Results is
descriptive; it does not add statistical tests. See
[Summarize measurements](../how-to/summarize-measurements.md) for Statistics;
older summaries retain their legacy calculations until explicit upgrade.

## Colocalization And Spatial Analysis

| Node | Input | Output | Execution |
| --- | --- | --- | --- |
| `Colocalization Metrics` | channel 1 plus channel 2 | table | manual |
| `Masked Colocalization Metrics` | channel 1 plus channel 2 plus ROI | table | manual |
| `Colocalized Voxels` | channel 1 plus channel 2 | image | automatic |
| `Masked Colocalized Voxels` | channel 1 plus channel 2 plus ROI | image | automatic |
| `Colocalization Mask` (new in 0.15.0a5) | channel 1 plus channel 2 | Boolean mask | automatic |
| `RACC Index` | channel 1 plus channel 2 | image | manual |
| `Masked RACC Index` | channel 1 plus channel 2 plus ROI | image | manual |
| `Colocalization Scatter Plot` (legacy, hidden) | channel 1 plus channel 2 | image | manual |
| `Masked Colocalization Scatter Plot` (legacy, hidden) | channel 1 plus channel 2 plus ROI | image | manual |
| `Object Colocalization Metrics` | labels plus two channels | table | manual |
| `Label Overlap Association` | reference plus target labels | table | manual |
| `Nearest Object Distance` | reference plus target labels | table | manual |
| `Event Localization` | events plus regions | table | manual |
