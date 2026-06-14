# scRNA-seq Analysis of the Metastatic Melanoma Tumor Microenvironment

A single-cell RNA sequencing (scRNA-seq) analysis project prepared for an introductory bioinformatics course. Single-cell transcriptomic data from metastatic melanoma patients were analyzed using the **Scanpy** library.

📓 **Full code and outputs:** [`analysis.ipynb`](./analysis.ipynb)

---

## 📋 Table of Contents

- [About the Project](#about-the-project)
- [Dataset](#dataset)
- [Setup](#setup)
- [Pipeline Overview](#pipeline-overview)
- [Results](#results)
- [References](#references)

---

## About the Project

**Research Question:** How do cell types cluster within the metastatic melanoma tumor microenvironment, and what differential gene expression patterns are observed between malignant melanoma cells and immune cells?

| Property | Detail |
|----------|--------|
| Dataset | GSE72056 (GEO) |
| Organism | *Homo sapiens* |
| Number of Cells | 4,645 |
| Number of Genes | 23,686 |
| Number of Patients | 19 |
| Platform | Smart-seq2 |
| Reference Paper | Tirosh et al., *Science* 2016 |

---

## Dataset

The data was downloaded from the NCBI Gene Expression Omnibus (GEO) database:

🔗 https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE72056

Downloaded file: `GSE72056_melanoma_single_cell_revised_v2.txt.gz`

> **Note:** The dataset is not included in this repository due to its size. To run the analysis, download it from the link above and place it in the project folder.

---

## Setup

```bash
pip install scanpy anndata leidenalg python-igraph pandas numpy matplotlib
```

| Library | Version | Purpose |
|---------|---------|---------|
| scanpy | 1.12.1 | scRNA-seq analysis pipeline |
| anndata | 0.12.16 | Data structure management |
| leidenalg | 0.12.0 | Leiden clustering algorithm |
| python-igraph | 1.0.0 | Graph operations |
| pandas | 2.3.3 | Data manipulation |
| matplotlib | 3.10.9 | Visualization |

---

## Pipeline Overview

The analysis follows the standard scRNA-seq workflow, implemented in [`analysis.ipynb`](./analysis.ipynb):

1. **Data loading** — Read the GEO expression matrix and split it into a gene expression matrix and cell-level metadata (tumor ID, malignancy status, cell type).
2. **AnnData construction** — Combine expression data and metadata into Scanpy's `AnnData` object; standardize metadata labels.
3. **Quality control** — Compute per-cell QC metrics (genes per cell, total counts, mitochondrial fraction) and visualize distributions.
4. **Normalization** — Total-count normalization (target sum 10,000) followed by log1p transformation.
5. **Highly variable gene selection** — Select the top 2,000 variable genes (Seurat method) to reduce dimensionality and noise.
6. **Scaling** — Scale gene expression to zero mean and unit variance.
7. **Dimensionality reduction** — PCA (50 components, first 20 retained) followed by UMAP for 2D visualization.
8. **Clustering** — Leiden community detection (resolution = 0.5) → 17 clusters.
9. **Cell type annotation** — Identify cluster identities using canonical marker genes (melanoma, T cell, B cell, macrophage, endothelial, CAF, NK cell) via dot plots.
10. **Differential expression analysis** — Wilcoxon rank-sum test comparing malignant vs. non-malignant cells.
11. **Per-patient composition analysis** — Stacked bar chart of cell type proportions across 19 patients to assess inter-tumoral heterogeneity.

---

## Results

- The 4,645 cells were grouped into **17 Leiden clusters** and annotated into **7 cell types** (Melanoma, T cell, B cell, Macrophage, Endothelial, CAF, NK cell).
- Malignant and non-malignant cells show clear separation in UMAP space.
- SERPINE2, S100B, and PRAME are the genes with the highest differential expression in melanoma cells (adj. p-value = 0.0).

| Rank | Gene | Log FC | Biological Role |
|------|------|--------|------------------|
| 1 | SERPINE2 | 5.09 | Tumor invasion and metastasis |
| 2 | S100B | 5.04 | Classic melanoma biomarker |
| 3 | PLP1 | 6.02 | Melanoma cell differentiation |
| 4 | PRAME | 5.49 | Immunotherapy target (CAR-T) |
| 5 | GPNMB | 4.70 | Melanoma progression |

- Substantial inter-tumoral heterogeneity was observed across patients — notably, Patient 78 showed a very low immune cell fraction, consistent with an immune evasion phenotype.

---

## References

1. Tirosh, I., Izar, B., Prakadan, S. M., et al. (2016). Dissecting the multicellular ecosystem of metastatic melanoma by single-cell RNA-seq. *Science*, 352(6282), 189-196.
2. Wolf, F. A., Angerer, P., & Theis, F. J. (2018). SCANPY: large-scale single-cell gene expression data analysis. *Genome Biology*, 19(1), 15.
3. Edgar, R., Domrachev, M., & Lash, A. E. (2002). Gene Expression Omnibus: NCBI gene expression and hybridization array data repository. *Nucleic Acids Research*, 30(1), 207-210.
4. Traag, V. A., Waltman, L., & van Eck, N. J. (2019). From Louvain to Leiden: guaranteeing well-connected communities. *Scientific Reports*, 9(1), 5233.

---

## License

This project was developed for educational purposes as part of an Introduction to Bioinformatics course.
