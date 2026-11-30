# Nepenthes metacollection — code and figure reproduction

Deposit candidate, 24 November 2026. **Review before upload.** The aggregate data, reference data and geographic assets require appropriate redistribution permissions. This folder is not a completed public archive.

## Reproduce Figures 1–4

Open `reproduce_figures_1_4.qmd` in RStudio/Quarto from the repository root and Render. It reads only the six CSV files in `figure_data/`, checks their counts, and writes PDF and 600 dpi LZW TIFF files to `results/`. It reproduces figure graphics from frozen aggregated inputs, not the upstream analysis. The full analysis file was successfully rendered in a clean R session by the author; the standalone file was subsequently rendered successfully by the author in a separate folder, and its rendered HTML records the aggregate plotting QA and export checks passing. File bytes can vary by system, fonts and graphics device.

Required R packages: dplyr, tidyr, stringr, ggplot2, patchwork, circlize, ragg. Verified analysis environment: R 4.6.0; dplyr 1.2.1, tidyr 1.3.2, stringr 1.6.0, ggplot2 4.0.4, patchwork 1.3.2, circlize 0.4.18, ragg 1.5.2; macOS Tahoe 26.2, aarch64-apple-darwin23. Quarto is required for rendering; exact version for the figure render was not recorded here.

## Record-level analysis (authorized access only)

`analysis/manuscript_figs_AJB_clean_session.qmd` is the verified analytical code, not a complete replay of historical data cleaning. Run a copy from the original private project root with its required input files. The two institutional RDS inputs and the record-level checkpoint are deliberately excluded. Do not publicly upload those files, or a rendered document containing confidential diagnostics. Reference inputs are listed in `analysis/README.md`. Access to restricted data must be agreed with the data owners and journal; no access guarantee is made.

## Tutorial

`tutorial/metacollection_cleaning_tutorial.qmd` is a worked example using synthetic data, with additional refinements beyond the original analysis. It is not the actual historical cleaning script, a validated universal workflow, or a formally validated Darwin Core Archive/PlantSearch upload. The revised source, matching rendered HTML, bibliography, synthetic output tables and attributed WCVP reference subset are included. See `tutorial/README.md` for dependencies.

## Geographic map

`geographic_map/native_distribution_preparation.qmd` documents the distribution and richness steps. The QGIS project and frozen layers exist in the author's working files and have been reopened successfully. They are held back from this candidate pending clearance of layer redistribution and institutional coordinate disclosure. See `geographic_map/README.md` for the required files. The historical map-preparation script includes private-collection information and is not included.

## Data availability and rights

The aggregate tables represent records, not necessarily individual plants or genetically distinct founders. Underlying third-party institutional submissions and record-level derived data are restricted. The archive does not reproduce all upstream cleaning or mapping decisions independently. See `RIGHTS_AND_RELEASE.md` for verified source licences and remaining release checks. The repository is not yet cleared for public release. The final DOI and citation should be added once deposited.
