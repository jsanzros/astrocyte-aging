# Aging shifts hippocampal synapse phagocytosis from astrocytes to microglia

Analysis code for the paper. Each notebook is a self-contained tool that runs in Google Colab or any
Jupyter environment on any dataset of the same kind: set the inputs in its settings cell and run it
top to bottom. Analysis parameters (thresholds, filters, cut-offs, gene sets) default to the values
used in the paper; the experimental design (sample, condition, covariates and contrasts) is set in
the settings cell. In the paper, differential expression used `~ Age + Sex`, comparing 24 and 12
months with 6 months. Each notebook installs what it needs and prints the library versions it ran
with. For a local environment with the tested versions:
`pip install -r requirements.txt`.

## Notebooks

| Notebook | What it does | Input |
|---|---|---|
| `synapse_phagocytosis_reporter.ipynb` | Astrocyte and anti-RFP puncta segmentation of reporter stacks, pHmScarlet classification, containment, per-object and per-stack readouts, inside-versus-outside test | 3D TIFF stacks: anti-RFP, pHmScarlet, astrocyte channels |
| `xenium_preprocessing.ipynb` | Xenium outputs to an annotated AnnData: QC, normalisation, PCA, Harmony, UMAP, clustering, cell type and subtype annotation, spatial layout; QC and marker plots | Xenium output folders |
| `xenium_analysis.ipynb` | Pseudobulk DESeq2, preranked GSEA, transcription factor activity (signed GSEA and per-cell ULM), spatial expression and activity maps, ligand-receptor analysis | Annotated Xenium AnnData |
| `c4_microglia_engulfment.ipynb` | C4, VGLUT1 and IBA1 segmentation, C4 tagging of VGLUT1 puncta against a shifted-C4 null, microglial engulfment readouts | 3D TIFF stacks: VGLUT1, C4, IBA1 channels |
| `vglut1_psd95_synapse_density.ipynb` | VGLUT1 and PSD95 puncta segmentation, synapses as mutual nearest VGLUT1-PSD95 centroid pairs, per-stack puncta and synapse densities | 3D TIFF stacks: PSD95, VGLUT1 channels |
| `human_astrocyte_gh2ax_engulfment.ipynb` | Astrocyte, nucleus, engulfed VGLUT1 and nuclear gH2AX segmentation in human tissue, per-astrocyte readouts | 3D TIFF stacks: VGLUT1, gH2AX, ALDH1L1, DAPI channels |
| `senescence_signatures.ipynb` | SenFlag call and module detection by cell class, cell-cycle arrest genes, SenMayo axis with depth-controlled per-donor correlations, PROGENy pathways along the axis | Single-cell or single-nucleus AnnData, mouse or human |

The imaging notebooks read one TIFF per stack (OME-TIFF or ImageJ hyperstack) holding all channels
and z-planes, with the voxel size in its metadata (or set `voxel_size_um` in `CFG`) and the pixel
values as acquired, not rescaled or converted to another bit depth.

## Figure panels

| Figure | Panels | Notebook |
|---|---|---|
| Fig. 1 | d, e; readouts for f, j | `synapse_phagocytosis_reporter` |
| Fig. 2 | a-d | `xenium_preprocessing` |
| Fig. 2 | e-m | `xenium_analysis` |
| Fig. 2 | n (image export), readouts for o | `c4_microglia_engulfment` |
| Fig. 3 | h-k, m-p | `senescence_signatures` |
| Fig. 3 | q (image export), readouts for r | `human_astrocyte_gh2ax_engulfment` |
| Fig. 4 | a, f, g | `xenium_analysis` |
| Fig. 4 | readouts for k | `synapse_phagocytosis_reporter` |
| Fig. 4 | l (image export), readouts for m | `c4_microglia_engulfment` |
| Fig. 4 | readouts for o-q | `vglut1_psd95_synapse_density` |
| Extended Data Fig. 1 | c-e, g; readouts for h-o | `synapse_phagocytosis_reporter` |
| Extended Data Fig. 2 | a, c-j; readouts for b | `xenium_preprocessing` |
| Extended Data Fig. 3 | c-f, h-m | `xenium_analysis` |
| Extended Data Fig. 4 | readouts for b-g | `c4_microglia_engulfment` |
| Extended Data Fig. 5 | e (table), f | `senescence_signatures` |
| Extended Data Fig. 6 | a, c | `xenium_analysis` |
| Extended Data Fig. 6 | readouts for f-j | `c4_microglia_engulfment` |
| Supplementary Fig. 1 | a, b, e, f, h, i; readouts for c, d, g | `xenium_preprocessing` |

"Readouts": the notebook writes the table the bar chart was drawn from.

## CellProfiler pipelines

Cultured-astrocyte image measurements were made with CellProfiler; the pipelines are in
`cellprofiler/` (open the `.cppipe` in CellProfiler, add your images, run; results are written to the
default output folder). Each image is one multichannel file. Save the images as ImageJ TIFFs with all
channels (Fiji: File > Save As > Tiff), keeping the 8-bit values and the channel order: CellProfiler
4.2.8 read OME-TIFF copies of the same images with the wrong channels.

| Pipeline | Measures | Panels |
|---|---|---|
| `phrodo_synaptosome_uptake` | pHrodo-synaptosome intensity and astrocyte (CMFDA) area per image | Fig. 3c, 4d |
| `mertk_megf10_intensity` | MERTK and MEGF10 mean intensity | Fig. 3e |
| `p21_nuclear_intensity` | Nuclei per image and nuclear p21 mean intensity | Extended Data Fig. 5b, c |

## Data

`data/` describes the datasets the notebooks were run on in the paper:

- `adata_sanz_ros_2026.md`: the annotated Xenium object (output of `xenium_preprocessing`), downloadable from Zenodo: https://doi.org/10.5281/zenodo.24847335
- `abc_aging_atlas.md`: Allen Brain Cell Atlas aging dataset (Jin et al., 2025), used by `senescence_signatures`
- `sea_ad.md`: SEA-AD multiregion single-nucleus RNA-seq, used by `senescence_signatures`

## Spatial viewer

[![Xenium atlas viewer: 813,252 cells across 12 coronal brain sections at 6, 12 and 24 months, coloured by cell type, with the UMAP alongside](data-spatial-viewer/teaser.png)](https://jsanzros.github.io/astrocyte-aging/spatial-viewer.html)

[Open the Xenium atlas viewer](https://jsanzros.github.io/astrocyte-aging/spatial-viewer.html) to
explore the mouse Xenium dataset in the browser: cell positions, cell types, gene expression and
differential expression, with nothing to install. The viewer is `spatial-viewer.html` and reads its
data from `data-spatial-viewer/`. The same viewer and data are also on Zenodo (https://doi.org/10.5281/zenodo.24847335) for offline use.

## Citation

- Code: https://doi.org/10.5281/zenodo.24907891
- Data: https://doi.org/10.5281/zenodo.24847335

## License

MIT; see `LICENSE`.
