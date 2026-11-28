# SEA-AD multiregion single-nucleus RNA-seq

Single-nucleus RNA-seq of human brain regions from the Seattle Alzheimer's Disease Brain Cell Atlas
(SEA-AD), release 2026-06-22. Used for Fig. 3l-p (hippocampus) and Extended Data Fig. 5f (ten
regions) (`notebooks/senescence_signatures.ipynb`).

## Files

Public bucket `s3://sea-ad-single-cell-profiling` (anonymous access). One final-nuclei object per
region, found with the pattern `<region>/RNAseq/*final-nuclei*.h5ad`; for the hippocampus,
`HIP/RNAseq/SEAAD_HIP_RNAseq_final-nuclei.2026-06-22.h5ad`. `Caudate_Nucleus` and `DREAM` were not
used.

| Region | File size | Nuclei | Low / Not AD glial nuclei | Low / Not AD donors | Age at death |
|---|---|---|---|---|---|
| HIP | 4.98 GB | 208,843 | 17,188 | 12 | 72-99 |
| LEC | 4.24 GB | 182,260 | 14,160 | 11 | 72-99 |
| MEC | 25.71 GB | 970,118 | 93,425 | 21 | 72-102 |
| AnG | 5.33 GB | 255,953 | 18,080 | 12 | 72-99 |
| FI | 5.39 GB | 259,108 | 19,530 | 11 | 72-99 |
| ITG | 11.47 GB | 412,674 | 27,645 | 12 | 72-99 |
| STG | 16.14 GB | 545,215 | 33,914 | 12 | 72-99 |
| MTG | 32.98 GB | 1,178,694 | 61,259 | 21 | 72-102 |
| PFC | 38.52 GB | 1,357,145 | 94,714 | 21 | 72-102 |
| V1C | 16.54 GB | 643,336 | 35,909 | 12 | 72-99 |

## Matrices

`.X` is stored as CSR (cells x genes); its normalisation is recorded in `uns["X_normalization"]`.
UMI counts are in `layers["UMIs"]`. The `var` index holds gene symbols (the index column is named in
`var.attrs["_index"]`).

Because `.X` is row-compressed and the cells used are a few percent of each object, the analysis
reads `obs` first and then only the rows of the selected nuclei, without loading the whole file.

## Columns used (`obs`)

| Column | Content |
|---|---|
| `Donor ID` | Donor (the unit of replication) |
| `Subclass` | Cell subclass; `Immune` is a single subclass (no separate microglia label) |
| `Supertype` | Finer annotation within each subclass |
| `Overall AD neuropathological Change` | `Not AD`, `Low`, `Intermediate`, `High` |
| `Genes detected` | Genes detected per nucleus |
| `Age at Death`, `Sex`, `Cognitive Status` | Donor information |

## Cell classes

| Pooled class | `Subclass` |
|---|---|
| Vascular | `Endothelial`, `VLMC & Perivascular` |
| Microglia/Immune | `Immune` |
| OPC | `OPC` |
| Oligodendrocyte | `Oligodendrocyte` |
| Astrocyte | `Astrocyte` |

## Hippocampus

208,843 nuclei from 40 donors, age at death 68-100. Donors by neuropathology and cognitive status:

| Cognitive Status | High | Intermediate | Low | Not AD |
|---|---|---|---|---|
| Dementia | 13 | 3 | 2 | 0 |
| No dementia | 8 | 4 | 6 | 4 |

Low / Not AD subset: 12 donors (age at death 72-99), 17,188 nuclei in the five pooled classes, of which
5,642 astrocytes from 11 donors.

## Subsets used in the paper

All panels use donors with `Overall AD neuropathological Change` in `Not AD` or `Low`, set in
`senescence_signatures.ipynb` with `FILTER = {"Overall AD neuropathological Change": ["Not AD", "Low"]}`,
`DONOR_KEY = "Donor ID"`, `DEPTH_KEY = "Genes detected"`, `CLASS_KEY` = pooled class, `SPECIES = "human"`.

| Panels | Cells |
|---|---|
| Fig. 3m, n | HIP, the five pooled classes: 17,188 nuclei, 12 donors |
| Fig. 3o, p | HIP, astrocytes: 5,642 nuclei, 11 donors |
| Extended Data Fig. 5f | The ten regions above, the five pooled classes, split by region |
