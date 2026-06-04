# Overrepresentation Analysis (ORA) and Gene Set Enrichment Analysis (GSEA) with clusterProfiler

## Project Overview

This project performs functional enrichment analyses on differential expression results using the
**clusterProfiler** R package.

### ORA (Overrepresentation Analysis / Pathway Enrichment Analysis)
Identifies biological pathways significantly overrepresented among a list of differentially
expressed genes (DEGs) compared to a background gene set. Implemented using `enricher()` from
clusterProfiler with MSigDB C5 GO Biological Process (GO:BP) gene sets for *Mus musculus*.

### GSEA (Gene Set Enrichment Analysis)
Ranks all genes by log2FoldChange and tests whether predefined gene sets are enriched at the top
or bottom of the ranked list. Implemented using `GSEA()` from clusterProfiler with MSigDB C5
GO:BP gene sets for *Mus musculus*.

### Input
- **File:** `input/FinalRes.xlsx` (DESeq2 results)
- **Required columns:** `GeneSymbol`, `log2FoldChange`, `padj`
- **Species:** *Mus musculus*
- **Gene sets:** MSigDB C5 GO Biological Process (GO:BP)

---

## Repository Structure

```
project-root/
|-- input/
|   `-- FinalRes.xlsx          # DESeq2 results input file
|-- output/                    # Generated results (CSV, PDF, TXT)
|-- renv/                      # renv package library (auto-managed)
|-- renv.lock                  # Lockfile for reproducible package versions
`-- ora_gsea_clusterprofiler_v2.Rmd   # Main analysis script
```

---

## Requirements

- **R version:** 4.x or higher
- **Package management:** `renv`

### Key R Packages

| Package | Purpose |
|---|---|
| tidyverse | Data wrangling and plotting |
| clusterProfiler | ORA and GSEA analysis |
| enrichplot | Enrichment visualizations |
| msigdbr | MSigDB gene set collections |
| org.Hs.eg.db | Gene annotation database |
| DOSE | Disease ontology and utilities |
| pheatmap | Heatmap visualization |
| RColorBrewer | Color palettes |
| openxlsx | Write Excel files |
| readxl | Read Excel files |
| ggupset | Upset plot support for enrichplot |

---

## Getting Started

1. **Clone or download** this repository to your local machine.

2. **Open** `ora_gsea_clusterprofiler_v2.Rmd` in [Positron](https://github.com/posit-dev/positron)
   or **RStudio**.

3. **Restore packages** using renv to install all dependencies at the exact versions specified in
   `renv.lock`:
   ```r
   renv::restore()
   ```

4. **Place your input file** `FinalRes.xlsx` in the `input/` folder.

5. **Run all chunks** in the `.Rmd` file (Ctrl+Alt+R in RStudio, or Run All in Positron).


---

## Input Data

**File:** `input/FinalRes.xlsx`

| Column | Description |
|---|---|
| GeneSymbol | HGNC/MGI gene symbols |
| log2FoldChange | Log2 fold change from DESeq2 |
| padj | Adjusted p-value (Benjamini-Hochberg) |
| (other columns) | Additional DESeq2 output columns (baseMean, lfcSE, stat, pvalue, etc.) |

### DEG Cutoffs Applied

- **log2FoldChange:** > 0.5 (upregulated) or < -0.5 (downregulated)
- **padj:** < 0.05

---

## Output Files

All outputs are saved to the `output/` directory.

### CSV Files

| File | Description |
|---|---|
| DEGs.csv | Filtered differentially expressed genes |
| ORA_results.csv | Full ORA results table |
| GSEA_results.csv | Full GSEA results table |

### PDF Plots

| File | Description |
|---|---|
| barplot.pdf | ORA barplot (top pathways by gene count) |
| barplot2.pdf | ORA barplot (alternative styling) |
| dotplot.pdf | ORA dotplot |
| heatplot.pdf | ORA heatplot (gene-pathway matrix) |
| enrichment_map.pdf | ORA enrichment map |
| upset_plot.pdf | ORA upset plot |
| treeplot.pdf | ORA treeplot (pathway clustering) |
| gsea_dotplot.pdf | GSEA dotplot (top enriched sets) |
| gsea_individual_plots.pdf | Individual GSEA enrichment score plots |

### Other

| File | Description |
|---|---|
| sessionInfo.txt | R session and package version information |

---

## Analysis Workflow

1. **Load DESeq2 results** from `input/FinalRes.xlsx`
2. **Filter DEGs** using log2FoldChange and padj cutoffs
3. **Define background genes** as all genes present in the DESeq2 results
4. **Load MSigDB gene sets** for *Mus musculus* C5 GO:BP collection via `msigdbr`
5. **Run ORA** with `enricher()` using DEG list against background
6. **Run GSEA** with `GSEA()` using all genes ranked by log2FoldChange
7. **Generate visualizations** (barplots, dotplots, heatplot, enrichment map, upset, treeplot,
   GSEA plots)
8. **Save results** as CSV files and PDF plots to `output/`

---

## Key Parameters

| Parameter | Value | Description |
|---|---|---|
| log2FoldChange cutoff | 0.5 | Minimum absolute log2FC for DEG filtering |
| padj cutoff | 0.05 | Maximum adjusted p-value for DEG filtering |
| Min gene set size | 5 | Minimum genes per pathway (ORA and GSEA) |
| Max gene set size (GSEA) | 500 | Maximum genes per pathway for GSEA |
| GSEA permutations | 1000 | Number of permutations for GSEA p-value estimation |
| p-value adjustment | BH | Benjamini-Hochberg multiple testing correction |

---

## renv Package Management

This project uses [`renv`](https://rstudio.github.io/renv/) to ensure reproducibility.

- **`renv.lock`** records the exact versions of all packages used in this analysis. Sharing this
  file allows collaborators to recreate the identical package environment.
- **`renv::restore()`** reads `renv.lock` and installs all packages at the specified versions into
  the project-local library.
- **`renv::snapshot()`** updates `renv.lock` after you install or upgrade packages. Run this
  whenever you add new dependencies to keep the lockfile current.

---

## Troubleshooting

### Package Install Failures
If `renv::restore()` fails for Bioconductor packages, install them manually using
`BiocManager::install()`:
```r
BiocManager::install("clusterProfiler")
BiocManager::install("org.Hs.eg.db")
```

### Memory Issues with Large Gene Sets
Processing large MSigDB collections can require significant RAM. If you encounter memory errors:
- Reduce the maximum gene set size parameter
- Filter the MSigDB gene sets to a specific subcategory before analysis
- Increase available memory if running on a server or cloud instance

---

## Citations and Acknowledgements

- **clusterProfiler:** Wu T, Hu E, Xu S, et al. clusterProfiler 4.0: A universal enrichment tool
  for interpreting omics data. *Innovation*. 2021. https://doi.org/10.1016/j.xinn.2021.100141
- **MSigDB:** Liberzon A, et al. The Molecular Signatures Database Hallmark Gene Set Collection.
  *Cell Systems*. 2015. https://doi.org/10.1016/j.cels.2015.12.004
- **enrichplot:** Yu G. enrichplot: Visualization of Functional Enrichment Result. R package.
  https://github.com/YuLab-SMU/enrichplot
- **msigdbr:** Dolgalev I. msigdbr: MSigDB Gene Sets for Multiple Organisms in a Tidy Data
  Format. R package. https://cran.r-project.org/package=msigdbr
