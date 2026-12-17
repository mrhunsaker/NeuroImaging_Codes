# NeuroImaging Codes

A working collection of neuroimaging pipelines and scripts, with an emphasis on command-line tools and open-source software built around the ITK and VTK ecosystems.

This repository is an evolving record of practical imaging methods rather than a single packaged application. Pipeline details, dependencies, and recommended practices may change as the methods are revised.

[Browse the source repository](https://github.com/mrhunsaker/NeuroImaging_Codes) · [Browse the project site](https://mrhunsaker.github.io/NeuroImaging_Codes/)

## Scope and approach

The stated project direction is to favor freely available, open-source command-line tools, particularly tools based on or interoperable with the Insight Toolkit (ITK) and Visualization Toolkit (VTK). This approach supports scriptable, reproducible workflows and makes individual processing stages easier to inspect and rerun.

The repository should be treated as a collection of methods and pipeline components. Do not assume every script belongs to one end-to-end workflow or that every pipeline has identical input requirements.

## How to use the repository

1. Browse the repository and identify the script or pipeline relevant to the imaging task.
2. Read any adjacent README, comments, configuration files, and referenced documentation before running it.
3. Confirm the required software and versions on the relevant upstream project documentation.
4. Work from copies of source imaging data and preserve original acquisitions unchanged.
5. Record command-line arguments, software versions, parameters, and outputs so the analysis can be reproduced.

Because individual tools may have different input formats, coordinate conventions, image geometry assumptions, and output types, use the documentation adjacent to each pipeline as the authoritative runbook. A command that is appropriate for one script should not be generalized to the entire repository.

## Reproducibility and data integrity

Neuroimaging workflows can transform or resample data in ways that affect spatial metadata and interpretation. Validate orientation, voxel dimensions, coordinate frames, masks, and registration outputs at each relevant stage. Keep intermediate outputs and logs when they are needed to audit a workflow. Never overwrite the only copy of raw data.

## Status and contribution

The collection is explicitly evolving. A missing step or incomplete pipeline should be treated as unfinished rather than inferred from the name of a script. When reporting a problem, include the script path, operating system, tool versions, exact command, relevant input characteristics, and error output.

For current source and project history, use the [GitHub repository](https://github.com/mrhunsaker/NeuroImaging_Codes).

## Legacy workflow notes

- [Historical toolchain and pipeline notes](legacy-pipeline-notes.md)
- [Original static workflow page](https://mrhunsaker.github.io/NeuroImaging_Codes/)


## Legacy workflow notes

- [Historical toolchain and pipeline notes](legacy-pipeline-notes.md)
- [Original static workflow page](https://mrhunsaker.github.io/NeuroImaging_Codes/)
