# scRNAseq-system-immunology-demo-2026103247

## Project overview

This repository contains R scripts for a basic scRNA-seq analysis workflow using Seurat. It is a course assignment for practicing GitHub and VS Code workflow, including version control, `.gitignore`, remote repositories and revision branches.

The project is designed for medical omics and systems immunology research, especially for immune cell heterogeneity analysis, quality control, clustering and marker gene visualization.

## Research field

Medical omics and systems immunology.

## Analysis workflow

This demo contains two R scripts:

1. `01_create_seurat_object.R`  
   Load 10X Genomics scRNA-seq data and create a Seurat object.

2. `02_qc_cluster_marker.R`  
   Perform quality control, normalization, dimensional reduction, clustering, UMAP visualization, marker gene analysis and immune marker visualization.

## Directory structure

```text
scRNAseq-system-immunology-demo-2026103247/
│
├── README.md
├── .gitignore
│
├── scripts/
│   ├── 01_create_seurat_object.R
│   └── 02_qc_cluster_marker.R
│
├── data/
│   ├── raw/
│   └── metadata/
│
├── results/
│   ├── objects/
│   └── tables/
│
├── figures/
│   └── figure1/
│
└── docs/
    └── analysis_notes.md
```

## Input data

The expected input data are 10X Genomics formatted files stored locally in:

```text
data/raw/filtered_feature_bc_matrix/
```

This folder usually contains:

```text
barcodes.tsv.gz
features.tsv.gz
matrix.mtx.gz
```

The raw data are not included in this repository. Place them locally before running the scripts.

## Running order

```bash
Rscript scripts/01_create_seurat_object.R
Rscript scripts/02_qc_cluster_marker.R
```

## Output files

Main output files include:

```text
results/objects/01_raw_seurat_object.rds
results/objects/02_processed_seurat_object.rds
results/tables/cluster_markers.csv
figures/figure1/QC_violin_before_filtering.pdf
figures/figure1/UMAP_clusters.pdf
figures/figure1/marker_dotplot.pdf
figures/figure1/featureplot_marker_genes.pdf
```

## Git workflow and revision branch

- `main` is the stable version of the workflow.
- `revision_1` is a separate branch for a review-response example. It tightens the mitochondrial filtering threshold from `percent.mt < 15` to `percent.mt < 10` and updates the analysis notes. The branch is kept separate so the original parameters remain available for comparison.
- Commit messages describe the specific change, for example `Initial commit for scRNA-seq analysis workflow` and `Update mitochondrial filtering threshold for revision 1`.

## Notes

Large sequencing data and large Seurat objects are not uploaded to GitHub. This repository stores code, documentation, and small result files only.

The scripts create output directories automatically. The 10X input data must be provided locally. Parameters such as mitochondrial threshold and clustering resolution should be adjusted according to species, tissue source, sequencing depth and biological question.
