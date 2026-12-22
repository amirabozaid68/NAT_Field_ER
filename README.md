# NAT_Field_ER

Code for the study **"Separating cell composition from cell-intrinsic state in histologically normal tissue adjacent to oestrogen receptor-positive breast cancer"**.

Histologically normal tissue adjacent to ER+ breast tumours (NAT) differs from healthy breast. This code asks how much of that difference comes from cell composition (more hormone-sensing luminal, LumHR, cells) and how much from the state of each LumHR cell, and builds a bulk read-out that separates the two.

All data are public. Every number and figure in the manuscript is produced by the R Markdown notebooks in `notebooks/`, run in order.

## Data used

| Layer | Source | Accession |
|---|---|---|
| Bulk RNA-seq, healthy breast | GTEx v8, via recount3 | BREAST (GTEx) |
| Bulk RNA-seq, NAT and ER+ tumours | TCGA-BRCA, via recount3 | BRCA (TCGA) |
| Single-nucleus references | Human Breast Cell Atlas, Komen Tissue Bank, GTEx (CZ CELLxGENE) | dataset IDs in `notebooks/03_sc_reference.Rmd` |
| Single-cell, ER+ tumours and healthy donors | Pal et al. 2021 | GSE161529 |
| Single-cell replication | Wu et al. 2021 | GSE176078 |
| Sampling position along the duct | Abdalla et al. 2017 | GSE72644 |
| Sampling distance from the tumour | Lau et al. 2023 | GSE211729 |

The notebooks download everything themselves. The one file they cannot download is `GSE161529_sample_sheet.csv` (one row per Pal et al. library, built from the GEO record). It is in the main folder of this repository: move it into `data/raw/singlecell/pal2021/` before running notebook 07.

## Notebooks

| Notebook | Step | Output |
|---|---|---|
| 00_setup | Packages and project folders | |
| 01_bulk_acquisition | GTEx and TCGA-BRCA from recount3 | Fig. S1 |
| 02_bulk_qc | Gene filtering, PCA, NAT contamination scores | Fig. S2 |
| 03_sc_reference | CELLxGENE inventory and download | |
| 04_sc_reference_build | Healthy-donor references, QC, shared labels | Fig. S3 |
| 05_deconvolution | BayesPrism (InstaPrism), three references | Fig. 1B, Fig. S4 |
| 06_decomposition | Composition statistics, differential expression with and without composition | Fig. 1C to D, Table S1 |
| 07_sc_pal2021_qc | Pal et al. QC, doublets, SingleR labels | Fig. S5 |
| 08_sc_cnv | inferCNV with a lineage-matched healthy reference | Fig. S6 |
| 09a_depth_check | Genes per cell by copy-number call | Fig. S7 |
| 09b_coclustering | Expression neighbourhoods | Fig. S8 |
| 09c_patient0064_own_normal | Patient 0064 against her own normal breast | Fig. S9 |
| 09d_patient0064_cnv_own_reference | Copy-number check with her own normal reference | Fig. S10 |
| 09_sc_pseudobulk | Depth-gated pseudobulk, edgeR, position axis, ambient check | Fig. 2 |
| 10_signature | LumHR content and state genes, content-normalised bulk read-out | Fig. 4, Table 2 |
| 11_sc_wu2021 | Replication in Wu et al. | Fig. 3 |
| 12_distance_datasets | GSE72644 and GSE211729 | Fig. S11 |

Run 09a to 09d before 09, since 09 uses their conclusions to set the depth gate and the patient list.

## How to run

1. Install R (4.5 or later), RStudio and, on Windows, Rtools.
2. Download this repository (Code, Download ZIP) and unzip it.
3. Open `NAT_Field_ER.Rproj` in RStudio.
4. In the Console, run `install.packages("renv")`, then `renv::init(bare = TRUE)`, and then `renv::restore()` to install the package versions recorded in `renv.lock`.
5. Open each notebook in order and click Knit.

BayesPrism, InstaPrism and copyKAT are installed from their GitHub ZIP files (see the install chunks of notebooks 05 and 08). inferCNV needs Python on the system path (notebook 08).

Tables are written to `results/tables/` and figures to `figures/`, one folder per manuscript figure.

## Citation

If you use this code, please cite the article and this repository (see `CITATION.cff`, or the Zenodo DOI on the repository page).

## Licence

MIT. See `LICENSE`.
