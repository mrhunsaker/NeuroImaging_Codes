# NeuroImaging Codes

A working collection of neuroimaging pipelines and scripts, with an emphasis on command-line tools and open-source software built around the ITK and VTK ecosystems.

This repository is an evolving record of practical imaging methods rather than a single packaged application. Pipeline details, dependencies, and recommended practices may change as methods are revised.

[Browse the source repository](https://github.com/mrhunsaker/NeuroImaging_Codes) · [Browse the project site](https://mrhunsaker.github.io/NeuroImaging_Codes/)

## Scope and approach

The stated project direction is to favor freely available, open-source command-line tools, particularly tools based on or interoperable with the Insight Toolkit (ITK) and Visualization Toolkit (VTK). This supports scriptable workflows and makes individual processing stages easier to inspect and rerun.

The repository is a collection of methods and pipeline components. Do not assume every script belongs to one end-to-end workflow or that all pipelines share the same input requirements.

## Choosing and running a pipeline

1. Browse the repository and identify the script or pipeline relevant to the imaging task.
2. Read adjacent README files, comments, configuration files, and referenced documentation.
3. Confirm required software and versions using upstream documentation.
4. Work from copies of source imaging data; preserve original acquisitions unchanged.
5. Record commands, software versions, parameters, and output locations.
6. Inspect intermediate and final images before using them in subsequent analysis.

Individual tools may differ in input formats, coordinate conventions, image-geometry assumptions, and output types. Treat documentation adjacent to each script as the authoritative runbook; do not generalize a command from one pipeline to the entire repository.

## Reproducibility and data integrity

Neuroimaging workflows can transform or resample data in ways that affect spatial metadata and interpretation. At appropriate stages, validate:

- image orientation and voxel dimensions;
- coordinate frame and affine/header metadata;
- registration overlays and alignment of anatomical landmarks;
- mask coverage and label integrity;
- output datatype, intensity range, and dimensions;
- whether resampling or interpolation changed the intended quantitative values.

Keep command logs, parameter files, and intermediate outputs when needed to audit a workflow. Never overwrite the only copy of raw data.

## Status and contribution

The collection is evolving. A missing step or incomplete pipeline should be treated as unfinished rather than inferred from a script name. When reporting a problem, include the script path, operating system, tool versions, exact command, relevant input characteristics, and error output.

## Legacy workflow notes

- [Historical toolchain and pipeline notes](legacy-pipeline-notes.md)
- [Reproducibility checklist](reproducibility-checklist.md)
- [Original static workflow page](https://mrhunsaker.github.io/NeuroImaging_Codes/)
