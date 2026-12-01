This repository contains figure reproduction code, aggregated plotting datasets, geographic data, and supplementary species-level data associated with the manuscript submitted to the _American Journal of Botany_.

Olivia G. Murrell

email: omurrell.research@proton.me

## Repository contents

|File or directory|Description|
|---|---|
|`figure_reproduction.qmd`|Quarto document containing figure reproduction code and instructions|
|`figure_reproduction.html`|Rendered figure reproduction document|
|`figure-data/`|Aggregated datasets and spatial layers used to produce Figures 1–5|
|`mapping/`|QGIS project and associated basemaps used to produce Figure 1|
|`results/`|Exported manuscript figures|
|`supplementary-data/`|Species-level representation and conservation assessment data|

## Reproducing the figures

### Figure 1

Figure 1 was produced in QGIS (v3.44.15). Open the QGIS project in the `mapping/` directory and export the saved print layout. The required institutional location data and native distribution and species richness layers are provided in the repository.

The code used to prepare the native distribution and species richness layers is included in `figure_reproduction.qmd` but is not executed automatically. Reproducing these layers requires WCVP version 16 and the corresponding geographic resources.

### Figures 2–5

Figures 2–5 were produced in R (v4.6.0) using the following packages:

- dplyr (v1.2.1)
    
- tidyr (v1.3.2)
    
- stringr (v1.6.0)
    
- ggplot2 (v4.0.4)
    
- patchwork (v1.3.2)
    
- circlize (v0.4.18)
    
- ragg (v1.5.2)
    

Render `figure_reproduction.qmd` using Quarto to reproduce the figures. Figures are exported to the `results/` directory in TIFF and PDF formats.

Full session information is provided in the rendered document.

## Data availability

Original institutional collection records are subject to third-party ownership and data-sharing restrictions and are not included in this repository.

The archived datasets allow reproduction of the manuscript figures from aggregated data. Supplementary species-level data include representation in the sampled metacollection, documented provenance, sex, and conservation assessment information.

## Citation

Please cite the associated manuscript and the archived version of this repository when using these materials.

## License and reuse

This repository is provided to support scientific transparency and reproducibility of the associated manuscript. The authors permit use of their original materials for reproduction and verification of the reported figures.

No blanket reuse license is currently applied to the repository as a whole. Third-party data and derived resources remain subject to their respective licensing terms and attribution requirements.

Original institutional collection records are not distributed in this repository and remain subject to third-party ownership and data-sharing restrictions.

For permissions concerning further reuse of the authors' original materials, please contact the corresponding author.

Users wishing to reuse repository contents beyond personal research reference or manuscript evaluation should contact the corresponding author.
