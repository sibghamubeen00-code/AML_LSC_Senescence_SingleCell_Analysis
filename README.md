# LSC-like and Senescence-Associated Expression Programs in AML PDX Single-Cell Data

## Overview
This project independently reanalyzes the acute myeloid leukemia (AML) patient-derived xenograft (PDX) single-cell RNA-seq dataset from Naldini et al. (2023) (GEO: GSE185834, subseries of GSE185993 / BioProject: PRJNA770973) using R/RStudio. Using Molecular Signatures Database (MSigDB) gene sets retrieved via msigdbr, the workflow scores a leukemia stem cell (LSC)-like signature and a senescence-associated signature in 96,631 cells from 16 xenograft samples and 4 donors, and compares them across samples, donors, treatment conditions, timepoints, and annotated cell populations.

## Research Question
Do AML PDX cells with higher expression of an LSC-like gene program (GAL_LEUKEMIC_STEM_CELL_UP) also show higher expression of a senescence-associated gene program (FRIDMAN_SENESCENCE_UP), and how do these scores differ between treated and control samples within the same donor?

## Key Findings

* 96,631 cells were matched and validated across 16 PDX samples (M52–M55, M60–M63, M68–M71, M76–M79) and 4 donors (PT01, PT03, PT15, PT16). Cells were assigned to 13 broad SingleR-annotated hematopoietic populations; 31 cells had no annotation.
* LSC-like and senescence-associated scores were positively correlated at the cell level but not across samples:
   * Within all 16 samples: Spearman rho = 0.020 to 0.329 (median 0.177)
   * All 96,631 pooled cells: rho = 0.169
   * After trimming the 1st–99th percentile extremes (92,914 cells): rho = 0.154
   * Within donors: PT01 0.124, PT03 0.265, PT15 0.156, PT16 0.283
   * Across the 16 sample means: rho = -0.0147, p = 0.957

![Cell-level scatter of LSC-associated vs senescence-associated signature scores](biological_program_analysis/plots/LSC_vs_senescence_cell_scatter_updated.png)

*Plot 1A. Cell-level association between LSC-associated and senescence-associated signature scores. Each dot is one AML PDX cell (n = 96,631), colored by LSC score. The red line is the fitted trend. Spearman rho = 0.169.*

![Sample-mean scatter of LSC-associated vs senescence-associated signature scores, colored by condition](biological_program_analysis/plots/LSC_vs_senescence_sample_means_coloured.png)

*Plot 1B. Sample-level association between mean LSC-associated and mean senescence-associated scores. Each dot is one sample mean (n = 16), colored by condition (blue = control, red = treated). Spearman rho = -0.0147 (p = 0.957). The positive cell-level association in 1A does not carry over to sample means.*

* Donor-paired treated-minus-control differences (sample means averaged within donor and timepoint):
   * Diagnosis (3 donor pairs: PT01, PT15, PT16):
      * LSC-like score: median +0.00793 (range -0.00502 to +0.0137), increased in 2 of 3 donors
      * Senescence-associated score: median +0.0250 (range +0.0216 to +0.0475), increased in 3 of 3 donors
   * Relapse (1 donor pair: PT03, descriptive only):
      * LSC-like score: -0.00228
      * Senescence-associated score: -0.00258

![Donor-paired treated-minus-control differences in LSC-like (left) and senescence-associated (right) scores](LSC_Senescence_Integrated_Results/plots/15_Donor_Aware_Treatment_Effects.png)

*Plot 2. Treated-minus-control difference in signature score, by donor. Each dot is one donor (mean of its treated samples minus mean of its control samples); circles = diagnosis, triangle = relapse. The dashed line marks no difference. Diagnosis has 3 donor pairs (PT01, PT15, PT16); relapse has 1 (PT03, descriptive only).*

*Plot 2 (left panel, LSC-like score). At diagnosis, the median difference was +0.00793 (range -0.00502 to +0.0137), with an increase in 2 of 3 donors. At relapse (PT03), the difference was -0.00228.*

*Plot 2 (right panel, senescence-associated score). At diagnosis, the median difference was +0.0250 (range +0.0216 to +0.0475), with an increase in 3 of 3 donors. At relapse (PT03), the difference was -0.00258.*

## Cohort Design and Scoring Context

| Donor | Timepoint | Control Samples | Treated Samples |
|---|---|---|---|
| PT16 | Diagnosis | M52, M53 | M54, M55 |
| PT03 | Relapse | M62, M63 | M60, M61 |
| PT15 | Diagnosis | M68, M69 | M70, M71 |
| PT01 | Diagnosis | M78, M79 | M76, M77 |

Per-cell scores were computed in R from 10x Genomics count matrices normalized to a library size of 10,000 with log1p transformation. Each score is the mean log-normalized expression of the signature genes present in the expression matrix: GAL_LEUKEMIC_STEM_CELL_UP (129 genes in MSigDB) and FRIDMAN_SENESCENCE_UP (77 genes in MSigDB). Genes present in the matrix but not detected in a cell contribute zero. The number of signature genes found in each sample's matrix is recorded in `signature_gene_coverage.csv`. The two scores come from different gene sets, so their absolute values are not directly comparable; the analysis compares how they vary together and how each changes between conditions.

## Limitations

* This project is an independent signature-based reanalysis of GSE185834, not a full reproduction of every experiment in Naldini et al. (2023).
* LSC-like and senescence-associated scores are transcriptional program proxies, not functional confirmation of stemness or cellular senescence.
* Cells are nested within 16 samples and 4 donors, so cell-level p-values are descriptive and not independent-replicate evidence.
* Treatment comparisons rest on 3 diagnosis donor pairs and 1 relapse donor pair, so they are preliminary and do not establish causality.
* Diagnosis-versus-relapse comparisons are confounded by donor identity because relapse is represented only by PT03.
* Cell-population labels are SingleR annotations (Novershtern hematopoietic reference) supplied in the GEO metadata, not experimentally validated cell identities. They were not recomputed in this project.

## Data Availability
The input data and the reference paper are large and are not stored in this repository. Download them as follows.

**PDX single-cell RNA-seq data (GSE185834)**
* Source: GEO series [GSE185834](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE185834) (BioProject PRJNA770973).
* Download from the "Supplementary file" table at the bottom of the GEO page: the 10x Genomics count files (matrix, features and barcodes) for the 16 samples (M52–M55, M60–M63, M68–M71, M76–M79) and the PDX metadata `.rds` file.
* Save them in a `PDX/` folder inside the project folder (for example `PDX/GSE185834_PDX_metadata.rds`), which is where the notebooks look for them.

**Reference gene signatures**
* The LSC-like (GAL_LEUKEMIC_STEM_CELL_UP, 129 genes) and senescence-associated (FRIDMAN_SENESCENCE_UP, 77 genes) gene sets come from the [Molecular Signatures Database (MSigDB)](https://www.gsea-msigdb.org/gsea/msigdb).
* They do not need to be downloaded manually. Notebook 05 retrieves them with the R package [msigdbr](https://cran.r-project.org/package=msigdbr), so an internet connection and `install.packages("msigdbr")` are required on the first run.

**Reference paper**
* Naldini et al. (2023), Nature Communications 14, 1285, is open access: [https://doi.org/10.1038/s41467-023-36969-0](https://doi.org/10.1038/s41467-023-36969-0). It is not included in this repository.

## Reproducibility
The repository contains the 18 sequential R Markdown notebooks, rendered HTML reports, validation audits, processed result tables, and generated figures. Raw GEO/10x expression matrices, the metadata `.rds` file, and large intermediate matched `.rds` objects are not included because of file size. See Data Availability above for how to download the raw data, then run the notebooks in order (01 to 18) to regenerate the intermediate files. R packages used: Matrix, msigdbr, dplyr, tidyr, ggplot2, readr, stringr, ggrepel, and knitr.

## Repository Structure

```
AML_scRNA/
├── 01_inspect_metadata.Rmd
├── 02_prepare_pdx_inputs.Rmd
├── 03_create_matched_datasets.Rmd
├── 04_validate_matched_datasets.Rmd
├── 05_score_lsc_senescence.Rmd
├── 06_compare_lsc_senescence.Rmd
├── 07_inspect_cell_populations.Rmd
├── 08_overall_lsc_senescence_association.Rmd
├── 09_lsc_senescence_by_population.Rmd
├── 10_explore_high_lsc_high_senescence_cells.Rmd
├── 11_lsc_senescence_by_donor_population.Rmd
├── 12_LSC_Senescence_Integrated_Results.Rmd
├── 13_AML_PDX_Validate_Integrated_Results.Rmd
├── 14_Cell_Type_Stratified_Analysis.Rmd
├── 15_Donor_Paired_Treatment_Effects.Rmd
├── 16_Timepoint_Stratified_Analysis.Rmd
├── 17_Sensitivity_and_Robustness_Checks.Rmd
├── 18_Final_Integrated_Report_REVISED.Rmd
├── PDX/                      # downloaded from GEO GSE185834 (not in the repository)
├── biological_program_analysis/
│   ├── plots/
│   └── *.csv
├── LSC_Senescence_Integrated_Results/
│   ├── plots/
│   └── results/
├── README.md
└── .gitignore
```

## Project Purpose
This independent computational project was developed to practice single-cell RNA-seq data validation, metadata integration, MSigDB gene-set scoring, hierarchical (cell-, sample-, donor-, and cell-type-stratified) statistical analysis, sensitivity testing, and reproducible reporting in R.

## References

**Study and data used**

Naldini, M. M., Casirati, G., Barcella, M., et al. (2023). Longitudinal single-cell profiling of chemotherapy response in acute myeloid leukemia. Nature Communications, 14, 1285. https://doi.org/10.1038/s41467-023-36969-0

GEO Accession GSE185834: Dormant leukemia stem cells reinforced by chemotherapy drive early treatment failure in acute myeloid leukemia patients [scRNA_PDX]. https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE185834

**Gene signatures used (retrieved from MSigDB with msigdbr)**

Fridman, A. L., & Tainsky, M. A. (2008). Critical pathways in cellular senescence and immortalization revealed by gene expression profiling. Oncogene. PMID: 18711403. (Source of the senescence gene sets in MSigDB, including FRIDMAN_SENESCENCE_UP.)

GAL_LEUKEMIC_STEM_CELL_UP: the source publication is listed on its MSigDB page, https://www.gsea-msigdb.org/gsea/msigdb/human/geneset/GAL_LEUKEMIC_STEM_CELL_UP.html

Liberzon, A., Birger, C., Thorvaldsdóttir, H., et al. (2015). The Molecular Signatures Database (MSigDB) hallmark gene set collection. Cell Systems, 1(6), 417–425. https://doi.org/10.1016/j.cels.2015.12.004

## Author
Sibgha Mubeen