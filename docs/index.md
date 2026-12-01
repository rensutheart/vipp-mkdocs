---
hide:
  - navigation
  - toc
---

<div class="vipp-hero" markdown>
<div markdown>

<div class="vipp-hero__brand">
  <img class="vipp-logo vipp-logo--light" src="assets/branding/vipp-logo.svg" alt="VIPP">
  <img class="vipp-logo vipp-logo--dark" src="assets/branding/vipp-logo-dark.svg" alt="VIPP">
</div>

<div class="vipp-kicker">VIPP — Visual Image Processing Platform</div>

# See every decision in your analysis

<p class="vipp-tagline">Visual workflows for reproducible bioimage analysis.</p>

<p class="vipp-lede">Build bioimage-analysis workflows as connected graphs, inspect intermediate images and tables, then save the workflow for review, adaptation, or batch processing.</p>

<div class="vipp-actions" markdown>
[Install VIPP](getting-started/installation.md){ .md-button .md-button--primary }
[Start with a guided example](getting-started/index.md){ .md-button }
[Find a workflow](workflows/index.md){ .md-button }
</div>

</div>
<div class="vipp-hero__visual" markdown>

![Napari with a docked VIPP label-cleanup workflow in the dark interface](assets/screenshots/workflows/first-workflow-overview.png)

</div>
</div>

<p class="vipp-image-caption">A complete label-cleanup graph shown in 0.15.0a1. In 0.15.0a2, the pictured Preview menu is called Display settings. For day-to-day authoring, enlarge or undock VIPP so the graph remains the primary work surface.</p>

!!! warning "Alpha release: validate before interpreting"
    This manual covers **napari-vipp 0.16.0a12**. Download
    only from the canonical
    [GitHub release](https://github.com/rensutheart/napari-vipp/releases/tag/v0.16.0a12)
    or [PyPI page](https://pypi.org/project/napari-vipp/0.16.0a12/).
    Verify every intentionally unsigned Windows or macOS installer against its
    official checksum before opening it.
    Do not treat unperformed external fresh-machine or novice checks as passes.
    Interfaces, workflow files, and parameter defaults may change between
    alpha releases.
    Treat visual inspection, reference data, and domain review as part of the
    analysis—not as optional cleanup after it.

!!! note "New in 0.16.0a12"
    [Sample navigation and time-point selection](releases/0.16.0a12.md) provide
    focused napari sample-menu entries, calibrated slice linking and an
    **Extract Time Point** node. Existing scientific algorithms and schema
    numbers are unchanged. All AI application features remain excluded from
    0.16; 0.17 development is separate.

!!! note "New in 0.16.0a11"
    [Synthetic fluorescence restoration](releases/0.16.0a11.md) adds a cell-like
    3D stack and its known simulated PSF, while keeping the small RL/RL-TV bead
    comparison available. The per-XY cleanup steps are separate from volumetric
    restoration. This example-focused patch does not change the scientific
    operation algorithms or include AI application features.

!!! note "New in 0.16.0a10"
    [Recent workflows, live Crop bounds and reader refresh](releases/0.16.0a10.md)
    make saved workflows easier to reopen, clarify Crop previews on Windows,
    and add an explicit action for a changed image reader. All AI application
    features are excluded from this 0.16 patch.

!!! important "Upgrading to 0.16"
    0.16.0a12 writes workflow schema 6. Valid schema-3, schema-4, and schema-5
    workflows migrate explicitly; cached results and source pixels are not
    saved in workflow JSON, and generated Python is pinned to its creator
    version. Read the [0.16.0a12 release notes](releases/0.16.0a12.md) before upgrading and
    revalidate calculated results afterward.

    Batch configs and manifests are version 6. Verified resume requires a
    compatible original manifest with its recovery evidence; earlier supported records may
    lack per-sample overrides, SourceItems, or batch execution-profile intent.
    Review selected items, readers, axes, calibration, migrated values, and
    effective Run/Bypass and individual existing-file choices before consequential use.

## Choose your path

<div class="vipp-card-grid">
<a class="vipp-card" href="getting-started/installation/"><strong>Install VIPP</strong><span>Verify and run the unsigned Windows or macOS installer, or follow a pinned manual route.</span></a>
<a class="vipp-card" href="getting-started/"><strong>New to VIPP</strong><span>Tour a finished graph and build a small segmentation workflow.</span></a>
<a class="vipp-card" href="workflows/"><strong>I have an analysis task</strong><span>Follow recipes for segmentation, measurements, networks, colocalization, restoration, or batch runs.</span></a>
<a class="vipp-card" href="how-to/choose-compute/"><strong>I want to use my GPU</strong><span>Install the standard CUDA choice, choose a compute policy, benchmark safely, and verify what actually ran.</span></a>
<a class="vipp-card" href="scientific-practice/"><strong>I need defensible results</strong><span>Choose dimensionality, tune on representative data, validate, and record what must be reported.</span></a>
<a class="vipp-card" href="reference/"><strong>I know what I need</strong><span>Search all nodes, bundled samples, example workflows, settings, formats, and compatibility notes.</span></a>
</div>

## What VIPP records—and what it does not

VIPP workflow JSON records the graph, node parameters, connections, layout,
and selected workflow state. Where available, image state carries axes, scale,
units, channel information, and operation history through compatible nodes.
This supports inspection and repeat execution, but it does **not** by itself
guarantee scientific reproducibility: input identity, software environment,
batch bindings, reference annotations, exclusions, and validation evidence must
also be retained.

```mermaid
flowchart LR
  A["Load representative data"] --> B["Build and tune graph"]
  B --> C["Inspect intermediate outputs"]
  C --> D["Validate against references"]
  D --> E["Freeze workflow and environment"]
  E --> F["Run batch and audit outputs"]
```

## Quick links

| Goal | Go to |
| --- | --- |
| Open a working example in five minutes | [Tour a finished workflow](getting-started/example-tour.md) |
| Switch from synthetic data to your images | [Use your own images](getting-started/own-data.md) |
| Understand images, masks, labels, and tables | [Data types](concepts/data-types.md) |
| Diagnose a workflow that suddenly gives different counts | [Common problems](troubleshooting/common-pitfalls.md) |
| Ask a question or report a reproducible problem | [Support routes](troubleshooting/report-a-problem.md) |
| Prepare methods and provenance for a paper | [Report a VIPP analysis](scientific-practice/reporting.md) |
| Choose and verify CPU/GPU execution | [CPU and GPU compute](how-to/choose-compute.md) |
| Review everything changed in this alpha | [0.16.0a12 release notes](releases/0.16.0a12.md) |
| Contribute a node or documentation fix | [Contributor guide](developer/index.md) |

The application is developed in the
[`napari-vipp` repository](https://github.com/rensutheart/napari-vipp). This
site is the quick, searchable manual; slower teaching material can live in a
separate course or book.

## Acknowledgments

This work is based on research supported in part by the National Research
Foundation (NRF) of South Africa through the Thuthuka Post PhD Track
(Grant No. TTK240321210363).

Opinions, findings, conclusions and recommendations expressed are those of the
authors, and the NRF accepts no liability in this regard.
