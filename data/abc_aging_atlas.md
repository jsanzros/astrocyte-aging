# Allen Brain Cell Atlas aging dataset (`Zeng-Aging-Mouse-10Xv3`)

Single-cell RNA-seq (10x v3) of the mouse brain at two ages, adult (2 months) and aged (18 months),
from Jin, K., Yao, Z., van Velthoven, C.T.J. et al. Nature 638, 182-196 (2025),
doi:10.1038/s41586-024-08350-8. Used for Fig. 3g-k and Extended Data Fig. 5e
(`notebooks/senescence_signatures.ipynb`).

## Files

Public, no account needed.

| Content | Location |
|---|---|
| Expression, 1,162,565 cells x 32,285 genes, 13.3 GB | `s3://allen-brain-cell-atlas/expression_matrices/Zeng-Aging-Mouse-10Xv3/20241130/Zeng-Aging-Mouse-10Xv3-log2.h5ad` |
| Cell metadata, cluster annotations, donors | `abc_atlas_access` package, directory `Zeng-Aging-Mouse-10Xv3`, files `cell_metadata`, `cell_cluster_annotations`, `donor` |

`.X` is log2(CPM + 1). `var["gene_symbol"]` holds the gene symbols. Cells are indexed by
`cell_label` in the h5ad and in both metadata tables.

```python
import anndata as ad
from abc_atlas_access.abc_atlas_cache.abc_project_cache import AbcProjectCache

cache = AbcProjectCache.from_cache_dir("abc_atlas")
cells = cache.get_metadata_dataframe(directory="Zeng-Aging-Mouse-10Xv3", file_name="cell_metadata").set_index("cell_label")
clusters = cache.get_metadata_dataframe(directory="Zeng-Aging-Mouse-10Xv3", file_name="cell_cluster_annotations").set_index("cell_label")
adata = ad.read_h5ad("Zeng-Aging-Mouse-10Xv3-log2.h5ad", backed="r")   # read rows in chunks
```

## Columns used

| Column | Table | Content |
|---|---|---|
| `donor_label` | cell_metadata | Donor (the unit of replication) |
| `donor_age_category` | cell_metadata | `adult` or `aged` |
| `donor_sex`, `donor_genotype` | cell_metadata | Donor sex and genotype |
| `anatomical_division_label` | cell_metadata | Brain division (below) |
| `gene_count`, `umi_count` | cell_metadata | Genes and UMIs detected per cell |
| `cluster_name` | cell_cluster_annotations | Cluster, e.g. `787_Astro-TE NN_3` |

Donors: 108 in the `donor` table.

| donor_genotype | adult | aged |
|---|---|---|
| `Snap25-IRES2-Cre/wt;Ai14(RCL-tdT)/wt` | 58 | 30 |
| `Ai14(RCL-tdT)/wt` | 6 | 12 |
| `wt/wt` | 0 | 2 |

Cells per anatomical division:

| Division | Cells |
|---|---|
| Isocortex | 280,802 |
| HPF | 236,985 |
| MB | 212,520 |
| STR | 143,348 |
| P | 140,340 |
| HY | 82,431 |
| PAL | 66,139 |

## Cell classes

The five non-neuronal classes are pooled from `cluster_name` after removing the leading cluster
number and the trailing index (`787_Astro-TE NN_3` -> `Astro-TE NN`):

| Pooled class | Labels |
|---|---|
| Vascular | `Endo NN`, `Peri NN`, `SMC NN`, `VLMC NN`, `ABC NN` |
| Microglia/BAM | `Microglia NN`, `BAM NN` |
| OPC | `OPC NN` |
| Oligodendrocyte | `MOL NN` (mature oligodendrocytes only; `MFOL NN` and `COP NN` are not included) |
| Astrocyte | `Astro-TE NN`; for the all-division analysis also `Astro-NT NN` |

All divisions, with `Astro-NT NN` included (659,011 cells):

| Pooled class | adult | aged |
|---|---|---|
| Vascular | 34,702 | 50,019 |
| Microglia/BAM | 25,101 | 47,057 |
| OPC | 33,243 | 54,927 |
| Oligodendrocyte | 73,065 | 79,509 |
| Astrocyte | 95,923 | 165,465 |

## Subsets used in the paper

| Panels | Cells | Settings in `senescence_signatures.ipynb` |
|---|---|---|
| Fig. 3h, i | HPF, aged, the five classes (`Astro-TE NN` astrocytes): 74,116 cells | `CLASS_KEY` = pooled class, `DONOR_KEY = "donor_label"`, `DEPTH_KEY = "gene_count"`, `FILTER = {"donor_age_category": ["aged"]}` |
| Fig. 3j, k | HPF, aged, cluster `787_Astro-TE NN_3` (protoplasmic astrocytes): 32,584 cells, 15 donors with at least 200 cells | as above, class = that cluster |
| Extended Data Fig. 5e | All divisions, both ages, the five classes with `Astro-NT NN` | split by `anatomical_division_label` and `donor_age_category` |
