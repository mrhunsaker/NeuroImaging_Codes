# Legacy pipeline notes

The original repository landing page describes a neuroimaging workflow assembled from command-line tools, with a preference for free/open-source software and tools based on the ITK and VTK ecosystems. The older static project page remains part of the repository and contains the most specific surviving pipeline notes.

## Tools named in the legacy workflow

The legacy page lists:

- `dcm2nii` for DICOM-to-NIfTI conversion;
- ANTs for image registration/normalization workflows;
- ITK and Convert3D for image processing;
- FSL for neuroimaging analysis utilities;
- R for statistical analysis;
- Mango for image visualization/inspection;
- a batch-renaming utility with regular-expression support;
- Bash for command-line orchestration.

These names describe the historical toolchain recorded by the project, not a guarantee that current releases, installation methods, or command-line options remain compatible. Check each upstream project's current documentation and version requirements before reproducing an old command.

## How to approach an archived pipeline

1. Read the corresponding section in the [legacy workflow page](https://mrhunsaker.github.io/NeuroImaging_Codes/).
2. Identify the input modality and file format, and preserve the original acquisition.
3. Record the exact versions of dcm2nii, ANTs, ITK, FSL, Convert3D, R, and any visualization tools used.
4. Run each conversion/registration step on a copy of the data.
5. Inspect image orientation, voxel spacing, coordinate frame, registration overlays, and output headers after each transform.
6. Retain command logs, parameter files, and intermediate outputs needed to reproduce the result.

## Status and applicability

The README explicitly characterizes the pipeline as work in progress and describes it as the author's evolving state of the art at the time it was written. Treat the commands as legacy research notes, not a validated clinical workflow. Revalidate all steps against current software and the imaging protocol before applying them to new data.