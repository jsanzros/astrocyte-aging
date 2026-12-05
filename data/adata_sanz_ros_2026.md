# `adata_sanz_ros_2026.h5ad`

Xenium spatial transcriptomics of the mouse brain across aging: one brain section from each of 12
C57BL/6J mice (The Jackson Laboratory, stock 000664) at 6, 12 and 24 months, two males and two
females per age. 813,252 cells x 5,063 genes, 9.47 GB.

Download: Zenodo, https://doi.org/10.5281/zenodo.24847335.

```python
import anndata as ad
adata = ad.read_h5ad("adata_sanz_ros_2026.h5ad")
```

## Xenium outputs

Eight Xenium outputs on two slides. `Batch` identifies the output of each cell. Some outputs hold
two sections; each section is one `sample_id`. Cell counts are those in this object. The raw
outputs are deposited in the Stanford Digital Repository, one zip per output folder:
https://doi.org/10.25740/yy071qf8518.

| Batch | Slide | Xenium output folder | sample_id | Cells |
|---|---|---|---|---|
| A | 0066365 | `output-XETG00277__0066365__Region_1__20260430__194617` | 1, 2 | 120,970 |
| B | 0066365 | `output-XETG00277__0066365__Region_2__20260430__194618` | 3 | 78,566 |
| C | 0066365 | `output-XETG00277__0066365__Region_3__20260430__194618` | 4, 5 | 129,212 |
| D | 0066365 | `output-XETG00277__0066365__Region_4__20260430__194618` | 6 | 75,369 |
| E | 0066433 | `output-XETG00277__0066433__Region_1__20260430__194618` | 7 | 56,865 |
| F | 0066433 | `output-XETG00277__0066433__Region_2__20260430__194618` | 8 | 82,676 |
| G | 0066433 | `output-XETG00277__0066433__Region_3__20260430__194618` | 9, 10 | 122,703 |
| H | 0066433 | `output-XETG00277__0066433__Region_4__20260430__194618` | 11, 12 | 146,891 |

Cell index (`obs_names`): `<cell_id>_<k>`, where `cell_id` is the Xenium cell ID and `k` the
output, 0 to 7 for Batch A to H. `cell_id` alone is unique only within one output.

## Cell selections (`regions.zip`)

Cell selections exported from Xenium Explorer, deposited with the raw Xenium outputs as
`regions.zip` (https://doi.org/10.25740/yy071qf8518). Each CSV starts with two comment lines (selection name and area). The `*_cells`
files list the selected cells (`Cell ID` is the `cell_id` of that output); the coordinate files list
the vertices of the drawn outline (`X`, `Y` in µm).

| Files | Use |
|---|---|
| `regions/<region>_<slide>_<side>_cells.csv`, `..._coords.csv` | Cells of each section, and the outline drawn, for the outputs that hold two sections (Batch A, C, G, H); each selection is one `sample_id` |
| `regions/region1_0066433_cells_toremove.csv` | Cells removed from Batch E before analysis |
| `regions/hippocampus/*_cells_hippo.csv`, `*_coordinates_hippo.csv` | Cells inside the hippocampus outline of each section, and the outline; these define `in_hippocampus` |

## Samples

One sample per mouse.

| sample_id | Sex | Age (months) | Slide | Batch | Cells | Cells in hippocampus |
|---|---|---|---|---|---|---|
| 1 | M | 12 | 0066365 | A | 59,658 | 7,835 |
| 2 | M | 6 | 0066365 | A | 61,312 | 5,782 |
| 3 | F | 6 | 0066365 | B | 78,566 | 3,931 |
| 4 | F | 12 | 0066365 | C | 65,267 | 6,998 |
| 5 | M | 24 | 0066365 | C | 63,945 | 6,261 |
| 6 | F | 24 | 0066365 | D | 75,369 | 5,528 |
| 7 | M | 6 | 0066433 | E | 56,865 | 6,999 |
| 8 | F | 6 | 0066433 | F | 82,676 | 7,392 |
| 9 | M | 12 | 0066433 | G | 62,559 | 3,521 |
| 10 | M | 24 | 0066433 | G | 60,144 | 5,703 |
| 11 | F | 12 | 0066433 | H | 69,503 | 5,905 |
| 12 | F | 24 | 0066433 | H | 77,388 | 7,497 |

## Gene panel

Xenium Mouse 5K Pan Tissue & Pathways Panel (design mAtlas_v1, version 1.0.0, 5,006 genes) plus a
100-gene custom add-on (mMulti_100g, design XP6Z2P, version 1.0.0). Chemistry v2, decoder
xenium_decoding_v2. Of the 5,106 gene targets, the 5,063 genes detected in at least 100 cells are
kept: 4,963 from the base panel and all 100 add-on genes. Panel details are in `uns["panel"]`.

## Matrices

| Slot | Content |
|---|---|
| `.X` | Not included, to keep the file smaller (see below) |
| `layers["counts"]` | Transcript counts per cell and gene |
| `.raw.X` | Log-normalised expression: counts scaled to 1,000 per cell, then natural log(1 + x) |

`.X` is `.raw.X` scaled per gene to unit variance, without centring, clipped at 10 (the per-gene
`mean` and `std` are in `var`). To rebuild it:

```python
import scanpy as sc
adata.X = adata.raw.X.copy()
sc.pp.scale(adata, max_value=10, zero_center=False)
```

## Embeddings and graphs

| Slot | Content |
|---|---|
| `obsm["X_pca"]` | 50 principal components of the scaled expression of the 2,000 highly variable genes |
| `obsm["X_pca_harmony"]` | The same 50 components after Harmony integration over `sample_id` |
| `obsm["X_umap"]` | UMAP of the neighbour graph |
| `obsm["spatial"]` | Cell centroids in µm, in the coordinates of each Xenium output |
| `obsm["spatial_aligned"]` | Display coordinates: the 12 sections side by side on a grid (below) |
| `obsp["connectivities"]`, `obsp["distances"]` | Neighbour graph: 50 neighbours on `X_pca_harmony` (50 components) |
| `varm["PCs"]` | Gene loadings of the 50 principal components |

`spatial_aligned` grid, one row per age (y increases downwards in the plots):

| Age | Column 1 | Column 2 | Column 3 | Column 4 |
|---|---|---|---|---|
| 6 months | 2 | 7 | 3 | 8 |
| 12 months | 1 | 9 | 4 | 11 |
| 24 months | 5 | 10 | 6 | 12 |

## Cell metadata (`obs`)

From the Xenium output:

| Column | Content |
|---|---|
| `cell_id` | Xenium cell ID (unique within one output) |
| `transcript_counts` | Gene transcripts per cell |
| `control_probe_counts`, `genomic_control_counts`, `control_codeword_counts`, `unassigned_codeword_counts`, `deprecated_codeword_counts` | Negative-control counts per cell |
| `cell_area`, `nucleus_area` | Areas in µm²; `nucleus_area` is missing for 1,438 cells without a segmented nucleus |
| `nucleus_count` | Nuclei per cell |
| `segmentation_method` | `Segmented by interior stain (18S)` 732,250; `Segmented by boundary stain (ATP1A1+CD45+E-Cadherin)` 58,800; `Segmented by nucleus expansion of 5.0µm` 22,202 |
| `z_level` | Z level of the cell |
| `region`, `cell_labels` | Link to the Xenium cell segmentation labels |

Samples and analysis:

| Column | Content |
|---|---|
| `Slide`, `Batch`, `sample_id`, `Sex`, `Age` | As in the tables above; `Age` in months |
| `total_counts`, `n_counts` | Transcripts per cell over all panel genes |
| `leiden` | Leiden clusters (29) |
| `major_cell_type` | Cell type (15 labels) |
| `granular_annotation_all_cells` | Subtype where one was assigned, otherwise the cell type (53 labels) |
| `in_hippocampus` | Cell inside the hippocampus outline of its section (73,352 cells) |

## Cell type labels

`major_cell_type`, and the `granular_annotation_all_cells` labels within it. Labels are exact
strings; select them by exact match (for example, `Microglia` and `Proliferating Microglia` are
different labels).

| major_cell_type | Cells | granular_annotation_all_cells (cells) |
|---|---|---|
| Glutamatergic | 218,201 | Diencephalon Mixed Neurons (36,778), NP CT L6b (27,703), L4/5 IT (26,791), L2/3 IT (25,046), L2/3 IT PIR ENTl (17,796), Unassigned_glut (17,302), L6 IT (14,597), Amygdala Mixed Neurons (14,445), L2/3 IT RSP (7,585), L5 ET (7,121), Habenula Glut (6,399), L5 IT (6,174), CLA EPd Car3 (5,448), L5 NP (3,713), L4 RSP ACA (1,303) |
| Oligodendrocytes | 151,974 | Oligodendrocytes (151,974) |
| Astrocytes | 91,783 | Protoplasmic Astrocytes (37,559), Diencephalon/Amygdala Astrocytes (32,243), Unassigned_astro (9,568), Fibrous Astrocytes (6,642), Glia limitans Astrocytes (5,771) |
| Hypothalamus / Amygdala Neuronal | 71,316 | Diencephalon Mixed Neurons (51,632), Amygdala Mixed Neurons (18,935), Cholinergic (348), Cajal Retzius (322), Histaminergic (79) |
| Endothelial | 64,260 | Endothelial (64,260) |
| GABAergic | 58,747 | Pvalb (11,052), STR D2 (8,433), Sst (8,060), STR D1 (6,860), Intercalated Amygdala GABA (6,424), Vip (4,604), Lamp5 (4,293), Unassigned_gaba (4,278), Sncg (2,457), Lamp5 Lhx6 (1,051), STR Prox1 Lhx6 (713), Sst Chodl (522) |
| Microglia_Immune | 30,408 | Microglia (29,851), T Cells (355), Proliferating Microglia (108), B Cells (94) |
| OPCs | 24,603 | OPCs (24,603) |
| Dentate gyrus | 23,809 | Dentate gyrus (23,809) |
| VLMCs | 22,652 | VLMCs (22,652) |
| Pericytes | 19,497 | Pericytes (19,497) |
| Hippocampus CA | 17,737 | CA1 (8,891), CA3 (5,437), Unassigned_CA (1,779), CA2 (1,451), DG_polymorphic_layer (179) |
| Ependymal | 7,946 | Ependymal (7,946) |
| TRN | 5,769 | TRN (5,769) |
| Choroid plexus | 4,550 | Choroid plexus (4,550) |

`Unassigned_*` labels are cells of that cell type not assigned to a subtype.

## Gene metadata (`var`, also in `.raw.var`)

| Column | Content |
|---|---|
| index `gene_symbol` | Mouse gene symbol |
| `ensembl_id` | Ensembl gene ID |
| `n_probes` | Probes per gene in the panel (1 to 5) |
| `panel_source` | `Xenium Mouse 5K Pan Tissue & Pathways Panel` or `mMulti_100g` (add-on) |
| `n_cells` | Cells in which the gene is detected |
| `highly_variable`, `means`, `dispersions`, `dispersions_norm` | Highly variable gene selection (2,000 genes, flavor `seurat`) |
| `mean`, `std` | Per-gene mean and standard deviation of `.raw.X`, used for scaling |

## Unstructured (`uns`)

| Key | Content |
|---|---|
| `panel` | Gene panel: base panel and add-on names, design IDs and versions, species, chemistry, decoder, number of targets, panel file checksum |
| `animals` | Species, strain, vendor, stock number, ages, animals per age, sex per age |
| `major_cell_type_colors`, `granular_annotation_all_cells_colors`, `leiden_colors`, `sample_id_colors` | Plot colours, in category order |
| `hvg`, `pca`, `neighbors`, `umap`, `leiden`, `log1p` | Parameters of those steps |

## Processing

Cells with at least 100 transcripts (813,252 of 844,397) and genes detected in at least 100 cells
(5,063 of 5,106) were kept. Counts were
normalised to 1,000 per cell and log-transformed (`.raw.X`). The 2,000 most variable genes (flavor
`seurat`) were used for PCA (50 components) on the scaled matrix, followed by Harmony integration over
`sample_id`, a 50-neighbour graph on the 50 Harmony components, UMAP and Leiden clustering
(resolution 0.8, igraph, 2 iterations, random state 0). Clusters were annotated by hand into cell
types, and cell types were subclustered (PCA, Harmony over `sample_id`, Leiden) and annotated into
subtypes. Code: `notebooks/xenium_preprocessing.ipynb`.

## Rebuilding the object from the Stanford Digital Repository files

The raw Xenium outputs and the cell selections are at https://doi.org/10.25740/yy071qf8518.

1. Follow the instructions in the Stanford Digital Repository record to download the files and recreate the eight
   Xenium output folders and `regions/` in one folder.
2. In the settings cell of `notebooks/xenium_preprocessing.ipynb`, set:

```python
XENIUM = {
    "output-XETG00277__0066365__Region_1__20260430__194617": {
        "1": "regions/region1_0066365_right_cells.csv",
        "2": "regions/region1_0066365_left_cells.csv"},
    "output-XETG00277__0066365__Region_2__20260430__194618": "3",
    "output-XETG00277__0066365__Region_3__20260430__194618": {
        "4": "regions/region3_0066365_up_cells.csv",
        "5": "regions/region3_0066365_down_cells.csv"},
    "output-XETG00277__0066365__Region_4__20260430__194618": "6",
    "output-XETG00277__0066433__Region_1__20260430__194618": "7",
    "output-XETG00277__0066433__Region_2__20260430__194618": "8",
    "output-XETG00277__0066433__Region_3__20260430__194618": {
        "9": "regions/region3_0066433_up_cells.csv",
        "10": "regions/region3_0066433_down_cells.csv"},
    "output-XETG00277__0066433__Region_4__20260430__194618": {
        "11": "regions/region4_0066433_up_cells.csv",
        "12": "regions/region4_0066433_down_cells.csv"},
}
REMOVE = {"output-XETG00277__0066433__Region_1__20260430__194618":
          "regions/region1_0066433_cells_toremove.csv"}
```

3. Sex and age per `sample_id` are in the Samples table above.

Cluster and subtype names are given by hand in the notebook (`LABELS`, `SUB_LABELS`), so a rerun
needs its clusters named again. The notebook stores them as `cell_type`, `subtype` and
`annotation` (the subtype where one was assigned, otherwise the cell type); in this object
`cell_type` is `major_cell_type` and `annotation` is `granular_annotation_all_cells`. To run
`xenium_analysis.ipynb` on it, first set
`adata.obs["annotation"] = adata.obs["granular_annotation_all_cells"]`.
