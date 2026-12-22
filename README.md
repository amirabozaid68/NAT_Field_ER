# NAT_Field_ER

Code for the manuscript **"Separating cell composition from cell-intrinsic state in histologically normal tissue adjacent to oestrogen receptor-positive breast cancer"** (Abozaid A, Assal MF, Kojima Y, Zaky AB, Osman A), submitted to the *British Journal of Cancer*.

## Question
Histologically normal tissue adjacent to ER+ breast tumours (NAT) differs from healthy breast. This project asks how much of that difference comes from a different mix of cells and how much from changed cells. It tests two hypotheses:

- **H1.** NAT holds a larger share of hormone-responsive luminal (LumHR) cells in its epithelium.
- **H2.** LumHR cells near the tumour carry a cell-intrinsic rise in hormone-response genes (*ESR1*, *PGR*) once composition and tumour cells are accounted for.

## Approach
1. **Bulk composition.** GTEx healthy breast (n = 174) and TCGA-BRCA NAT from ER+ patients (n = 77), from recount3, deconvolved with BayesPrism (InstaPrism) against three healthy single-nucleus references (HBCA, Komen Tissue Bank, GTEx).
2. **Single cells in tumours.** Copy-number-normal LumHR cells inside ER+ tumours, called with inferCNV against a lineage-matched healthy reference, compared with healthy LumHR cells by pseudobulk edgeR with the patient as the unit (Pal et al. 2021), and replicated in a second cohort (Wu et al. 2021).
3. **Bulk state read-out.** LumHR state genes (*ESR1*, *PGR*, *TMEM26*) read against LumHR content genes (*ANKRD30A*, *LYPD6B*, *STC2*), with *TFF1* as a sentinel for tumour cells.

## Data
All data are public. Nothing is stored in this repository. The notebooks download it.

| Data | Source | Accession |
|---|---|---|
| Healthy breast and TCGA-BRCA bulk RNA-seq | recount3 | GTEx v8, TCGA-BRCA |
| Healthy single-nucleus references | CZ CELLxGENE | HBCA (Kumar et al. 2023), Komen Tissue Bank (Bhat-Nakshatri et al. 2024), GTEx (Eraslan et al. 2022) |
| Single-cell ER+ tumours and healthy donors | GEO | GSE161529 (Pal et al. 2021) |
| Single-cell ER+ tumours, replication | GEO | GSE176078 (Wu et al. 2021) |
| Epithelium by distance from the tumour | GEO | GSE72644, GSE211729 |

## Running the analysis
1. Install R 4.6.2 and RStudio. On Windows also install Rtools for your R version from CRAN.
2. Download this repository (green **Code** button, then **Download ZIP**), unzip it and double-click `NAT_Field_ER.Rproj`.
3. In the RStudio Console type `install.packages("renv")` and then `renv::restore()`. This installs the package versions recorded in `renv.lock`.
4. Open `notebooks/00_setup.Rmd`, run the install chunk with its green arrow, then click **Knit**. This also creates the output folders.
5. Knit the other notebooks in the order below. Each one writes its tables to `results/tables` and its figures to `figures/`.

Bioconductor packages are installed with BiocManager.

## Notebooks and outputs

| Notebook | What it does | Manuscript output |
|---|---|---|
| `00_setup` | Packages, renv snapshot, output folders | |
| `01_bulk_acquisition` | GTEx and TCGA-BRCA counts from recount3, ER status, one sample per donor | Supplementary Fig. S1 |
| `02_bulk_qc` | Gene filtering, PCA, NAT tumour-contamination check | Supplementary Fig. S2 |
| `03_sc_reference` | CELLxGENE inventory, reference download, donor metadata | |
| `04_sc_reference_build` | Healthy donors, quality control, shared cell-type labels | Supplementary Fig. S3 |
| `05_deconvolution` | Cell-type fractions and cell-type-specific expression | Fig. 1B, Supplementary Fig. S4 |
| `06_decomposition` | Composition effects, bulk differential expression before and after adjustment | Figure 1, Supplementary Table S1 |
| `07_sc_pal2021_qc` | Pal et al. download, quality control, cell-type labels | Supplementary Fig. S5 |
| `08_sc_cnv` | inferCNV calls of malignant and non-malignant epithelial cells | Supplementary Fig. S6 |
| `09_sc_pseudobulk` | Non-malignant tumour LumHR cells against healthy LumHR cells | Figure 2 |
| `09a_depth_check` | Tests whether non-malignant LumHR cells are low-RNA malignant cells | Supplementary Fig. S7 |
| `09b_coclustering` | Neighbourhoods of non-malignant LumHR cells | Supplementary Fig. S8 |
| `09c_patient0064_own_normal` | Patient 0064 tumour LumHR cells against her own normal breast | Supplementary Fig. S9 |
| `09d_patient0064_cnv_own_reference` | Patient 0064 copy-number check against her own normal breast | Supplementary Fig. S10 |
| `10_signature` | Content-normalised read-out of LumHR state | Figure 4, Table 2 |
| `11_sc_wu2021` | Replication in Wu et al. 2021 | Figure 3 |
| `12_distance_datasets` | LumHR state by distance from the tumour | Supplementary Fig. S11 |

## Folders

| Folder | Content |
|---|---|
| `notebooks/` | Numbered R Markdown notebooks, run in order |
| `data/raw/` | Downloads (not tracked) |
| `data/processed/` | Objects written by the notebooks (not tracked) |
| `results/tables/` | Tables behind every number in the manuscript |
| `results/figure_objects/` | Saved ggplot objects used to assemble Figure 1 |
| `figures/` | One folder per manuscript figure, plus `Supplementary/` |

Raw and processed data, `.RData`, `.Rhistory` and knitted HTML files are excluded by `.gitignore`.

## Licence and citation
The code is released under the MIT licence. If you use it, please cite the manuscript above and the archived release on Zenodo, version 1.1.0: https://doi.org/10.5281/zenodo.25544302

## Contact
Amira Abozaid, Biotechnology Program, Institute of Basic and Applied Sciences, Egypt-Japan University of Science and Technology (E-JUST). amira.abozaid@ejust.edu.eg, ORCID 0000-0002-3042-0781.
