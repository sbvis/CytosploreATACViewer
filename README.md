# CytosploreATACViewer

<img width="1920" height="1102" alt="ATACViewerTitle" src="images/ATACViewerTitle.png" />


## Overview

Cytosplore ATAC Viewer supports interactive exploration of chromatin accessibility and gene expression in the marmoset subcortex. It links ATAC-seq peaks to RNA-seq genes through shared cell-type annotations and spatial maps, allowing users to search between modalities and inspect the associated cell types.

<img width="1405" height="1592" alt="ATACViewerWorkflow" src="images/ATACViewerWorkflow.png" />

_Integrative analysis of chromatin accessibility and gene expression in the ATAC Viewer. Selecting a transcription factor, such as OTX2 (a), retrieves associated chromatin accessibility peaks, with top peaks shown in an interactive bar chart (b). Selecting a peak updates spatial maps (c), embedding views (d), and cell type composition charts (e), preserving cellular context. Queries can also start from genomic loci or ATAC peaks, such as chr13:33033079-33033580 (f), to identify RNA genes with similar spatial distributions across linked views._

## Repositories

Cytosplore ATAC Viewer combines project-specific plugins with shared ManiVault components.

### Components developed for Cytosplore ATAC Viewer

| Repository | Role | Code Contributors |
| --- | --- | :---: |
| [ATACControllerPlugin](https://github.com/ManiVaultStudio/ATACControllerPlugin) | Provides the ATAC-specific controller for coordinating the viewer workflow and linked interactions. | [![Contributors](https://contrib.rocks/image?repo=ManiVaultStudio/ATACControllerPlugin&columns=6)](https://github.com/ManiVaultStudio/ATACControllerPlugin/graphs/contributors) |
| [ProjectAveragesPlugin](https://github.com/ManiVaultStudio/ProjectAveragesPlugin) | Computes project-level averages used to summarize data in the viewer. | [![Contributors](https://contrib.rocks/image?repo=ManiVaultStudio/ProjectAveragesPlugin&columns=6)](https://github.com/ManiVaultStudio/ProjectAveragesPlugin/graphs/contributors) |

### Reused ManiVault components

| Repository | Role | Code Contributors |
| --- | --- | :---: |
| [ManiVault Core](https://github.com/ManiVaultStudio/core.git) | Hosts plugins and provides dataset, view, and action APIs. | [![Contributors](https://contrib.rocks/image?repo=ManiVaultStudio/core&columns=6)](https://github.com/ManiVaultStudio/core/graphs/contributors) |
| [Scatterplot Plugin](https://github.com/ManiVaultStudio/Scatterplot.git) | Provides linked scatterplot views for spatial and embedding data. | [![Contributors](https://contrib.rocks/image?repo=ManiVaultStudio/Scatterplot&columns=6)](https://github.com/ManiVaultStudio/Scatterplot/graphs/contributors) |
| [PcaPlugin](https://github.com/ManiVaultStudio/PcaPlugin) | Provides PCA analysis for user-selected ATAC peaks or genes. | [![Contributors](https://contrib.rocks/image?repo=ManiVaultStudio/PcaPlugin&columns=6)](https://github.com/ManiVaultStudio/PcaPlugin/graphs/contributors) |
| [GeneSurfer (ATAC branch)](https://github.com/ManiVaultStudio/GeneSurfer/tree/release/core_bican_bg/bican_bg) | Supports searching between ATAC peak-accessibility patterns and RNA gene-expression patterns. | [![Contributors](https://contrib.rocks/image?repo=ManiVaultStudio/GeneSurfer&columns=6)](https://github.com/ManiVaultStudio/GeneSurfer/graphs/contributors) |

## Installers

Installer executable is available from the [Cytosplore Viewer website](https://viewer.cytosplore.org/#get).

## Publications

**November 2026 · Cell · Research Article**

### [Spatial and regulatory organization of cell identity across the primate subcortex](https://doi.org/10.1016/j.cell.2026.10.007)

## Development resources

These resources explain how the ATAC Viewer fits into the Cytosplore and ManiVault workflows. The project page describes the ATAC-seq and RNA-seq data experience; plugin guides cover the viewer-specific components and their build requirements; and the shared component guides describe the framework, plotting, PCA, and cross-modal search capabilities needed to assemble the full workspace.

- [Cytosplore Viewer projects](https://viewer.cytosplore.org/projects/): project descriptions and data workflows, including ATAC-seq Marmoset Subcortex.
- [ATACControllerPlugin README](https://github.com/ManiVaultStudio/ATACControllerPlugin#readme): controller implementation and build guidance.
- [ProjectAveragesPlugin README](https://github.com/ManiVaultStudio/ProjectAveragesPlugin#readme): project-average calculations and build guidance.
- [ManiVault Core](https://github.com/ManiVaultStudio/core#readme): plugin framework and development setup.
- [Scatterplot Plugin](https://github.com/ManiVaultStudio/Scatterplot#readme): scatterplot implementation and build requirements.
- [PcaPlugin](https://github.com/ManiVaultStudio/PcaPlugin#readme): PCA analysis component used by the viewer.
- [GeneSurfer ATAC branch](https://github.com/ManiVaultStudio/GeneSurfer/tree/release/core_bican_bg/bican_bg): gene and ATAC-peak search implementation used in this workflow.


