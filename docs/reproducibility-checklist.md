# Neuroimaging pipeline reproducibility checklist

Use this checklist for each pipeline run. Complete it in a lab notebook, project record, or other access-controlled location appropriate for the data. Do not place identifiable imaging data or private paths in public issue reports.

## Study and input provenance

- Study/project identifier:
- Dataset or de-identified subject code:
- Imaging modality and acquisition:
- Source file format(s):
- Number of input volumes/series:
- Source-data checksum or immutable archive reference:
- Data-use approval and permitted processing scope:

Preserve original acquisitions. Work on a verified copy and document any conversion from DICOM to NIfTI or other formats.

## Software environment

| Component | Version / build | Notes |
|---|---|---|
| Operating system | | |
| dcm2nii / conversion tool | | |
| ANTs | | |
| ITK / Convert3D | | |
| FSL | | |
| R and packages | | |
| Mango or other viewer | | |
| Pipeline script commit | | |

Record installation source and relevant environment variables when they affect tool selection or library loading.

## Processing record

For each processing stage, record:

1. Script or executable and version.
2. Exact command line and configuration/parameter files.
3. Input files and their checksums.
4. Output files and their checksums.
5. Start/end status and exit code.
6. Warnings, errors, and manual interventions.
7. Quality-control checks performed and reviewer.

Do not overwrite intermediate files that are needed to reproduce or audit the analysis.

## Image quality-control checks

As appropriate to the pipeline, inspect:

- dimensions, voxel spacing, orientation, and affine/header metadata;
- coordinate-system conventions and image origin;
- registration overlays and anatomical alignment;
- mask/label alignment and coverage;
- interpolation/resampling choices;
- output datatype, intensity scaling, and unexpected data loss;
- consistency of outputs across reruns or software versions.

A successful process exit code does not prove that a registration, segmentation, or transformation is scientifically valid.

## Reporting

In a methods record or publication, report the relevant software names and versions, preprocessing steps, parameters, quality-control procedure, exclusions, and any deviations from the planned pipeline. Distinguish automated processing from manual review.

## Issue-report template

When reporting a software problem publicly, use a small synthetic or properly de-identified example and include the script path, software versions, command, expected behavior, actual behavior, and error text. Do not upload protected health information, DICOM headers containing identifiers, or private subject data.
