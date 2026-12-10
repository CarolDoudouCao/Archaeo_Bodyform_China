# Spatiotemporal Variation in Human Body Form across Ancient Chinese Populations

This repository contains the data and R code supporting the manuscript *Spatiotemporal Variation in Human Body Form across Ancient Chinese Populations*, currently under review at the *Journal of Archaeological Science*.

The study examines **variation in human body form, including stature, body mass, and body proportions**, using osteometric data from **2,931 individuals (1,566 males and 1,365 females) across 64 archaeological sites in China**. The dataset is organised into **71 site–period groups**, spanning the **Early Neolithic to the Late Imperial period**.

**Bayesian generalised additive mixed models (GAMMs)** are used to investigate temporal trends, nonlinear spatial patterns, associations with environmental variables, and variation among site–period groups.

The workflow covers data preparation, Bayesian modelling, model diagnostics, predictions, and figure production.

## Repository contents

| Path | Contents |
| :--- | :--- |
| `data/bodyform_data_AUDITED_v2.xlsx` | Measurement data and individual-level metadata; the analysis reads the `Analysis_Data` sheet. |
| `mapdata/` | China boundary shapefile and supporting map files. |
| `ancient_Chinese_body_form.Rmd` | Main analysis notebook at the repository root. Fits the 14 primary models and generates the figures. |
| `renv.lock` | R version and package versions used for this analysis. |
| `.Rprofile`, `renv/activate.R` | Activate the project package library when R starts in the repository root. |
| `climatic data/` | Local folder for the WorldClim layers downloaded from the external source below. |
| `output/audit/` | Generated model datasets, sample counts, exclusions, environmental checks, and prediction draw IDs. |
| `output/tables/` | Generated model summaries, diagnostics, scaling parameters, and numerical results. |
| `output/models/` | Fitted model objects generated locally. |
| `output/figures/` | Individual and combined figures generated locally. |
| `output/` | The notebook writes spatial prediction CSV files and R session information here. |

The repository includes sample counts, model summaries, diagnostic tables and selected fitted models. The notebook creates the output directories and generates the full set of results. Download the external spatial rasters as described below.

## Data and variables

The dataset contains 2,959 records, including 28 from the commingled Sding Chung assemblage. Excluding these records yields the primary analytical dataset of 2,931 individuals: 1,566 males and 1,365 females across 71 site–period groups, spanning the Early Neolithic to the Late Imperial period. A site may contribute more than one group where samples represent different archaeological periods. Individual models use subsets of this dataset according to the measurements required for each analysis.

The dataset combines measurements collected directly by Doudou Cao at Gaoshan, Zhijiaozhongxin, Phiyang-Dungkar, Pukar Gongma, Buta-Siongqu, and Gulie with comparative measurements compiled from published osteological sources. Sex estimates for the directly examined primary samples were based on pelvic morphology; classifications for published comparative samples follow their original sources.

The analysis fits separate male and female models for seven traits: femoral maximum length (FXL), femoral head diameter (FHD), tibial maximum length (TXL), humeral maximum length (HXL), radial maximum length (RXL), brachial index (BI), and crural index (CI).

Key fields in the measurement workbook are:

| Field | Meaning and use |
| :--- | :--- |
| `indiv_id` | Individual identifier. |
| `site_id` | Site-period group identifier used for the random intercept; different groups can belong to the same archaeological site. |
| `site_id_chinese`, `province_region` | Chinese site name and province or region. |
| `sex` | `0` = male; `1` = female. |
| `longitude`, `latitude` | Site coordinates in decimal degrees, WGS84. |
| `period_proposed` | Period classification used in the analysis. |
| `period_original` | Earlier period classification retained in the workbook. |
| `FXL`, `FHD`, `TXL`, `HXL`, `RXL` | Skeletal measurements in millimetres. |
| `FBL` | Bicondylar femur length (mm). The notebook retains the workbook value where available. |
| `BI`, `CI` | Brachial and crural indices, recalculated from the component lengths during preparation. |

The analysis uses the following broad chronological categories:

| Code | Period | Approximate date range |
| :--- | :--- | :--- |
| `E_Neo` | Early Neolithic | ca. 7050–5050 BCE |
| `M_Neo` | Middle Neolithic | ca. 5050–2550 BCE |
| `L_Neo` | Late Neolithic | ca. 2550–1550 BCE |
| `Bronze_Early_Iron` | Bronze–Early Iron Age | ca. 1550–221 BCE |
| `EarlyImp` | Early Imperial | 221 BCE–589 CE |
| `MiddleImp` | Middle Imperial | 589–1368 CE |
| `LateImp` | Late Imperial | 1368–1912 CE |

These ranges provide a broad framework for comparison. Neolithic assignments also reflect documented local cultural phases; the analysis uses the workbook’s `period_proposed` classification.

The notebook keeps each available workbook FBL value. Where FBL is missing and FXL is available, it estimates FBL as `0.995 × FXL − 1.557`, with both lengths in millimetres. The same equation is used for both sexes. [Auerbach (2011), p. 76](https://doi.org/10.1002/ajpa.21469).

BI is calculated as `100 × RXL / HXL` and CI as `100 × TXL / FBL`, using the retained or estimated FBL. Each index requires both component lengths.

Each model uses individuals with the required skeletal measurements and a valid period classification from `period_proposed`. FHD models additionally require FXL. Individuals need not have complete measurements for every trait, and missing primary skeletal measurements are not imputed. Coordinates and environmental covariates are checked before model fitting. The following table reports the analytical sample sizes for the primary models.

| Trait | Male | Female |
| :--- | ---: | ---: |
| FXL | 1,311 | 1,105 |
| FHD | 504 | 427 |
| TXL | 585 | 424 |
| HXL | 360 | 276 |
| RXL | 276 | 217 |
| BI | 223 | 160 |
| CI | 479 | 330 |

The CI models include 809 individuals in total. Model-specific counts are reported in `output/audit/sample_flow.csv`. FHD measurements were available for 1,118 individuals (586 males and 532 females), of whom 931 (504 males and 427 females) also had FXL measurements and were included in the FHD models.

## External spatial data

### WorldClim

Download the **WorldClim 2.1 bioclimatic variables and elevation at 30 arc-second resolution** from the [official download page](https://www.worldclim.org/data/worldclim21.html). Select `bio 30s` and `elev 30s`, extract the archives, and place these five files directly in `climatic data/` at the repository root:

| Required filename | Variable in the code | Environmental measure |
| :--- | :--- | :--- |
| `wc2.1_30s_bio_6.tif` | `Mintemp` | Coldest-month minimum temperature |
| `wc2.1_30s_bio_5.tif` | `Maxtemp` | Warmest-month maximum temperature |
| `wc2.1_30s_bio_14.tif` | `Minprecip` | Driest-month precipitation |
| `wc2.1_30s_bio_13.tif` | `Maxprecip` | Wettest-month precipitation |
| `wc2.1_30s_elev.tif` | `Altitude` | Elevation |

WorldClim's climatic reference period is **1970–2000**. These layers provide the spatial environmental covariates used in the analysis. The script extracts values in their source units and standardises them within each model sample. The model's `Altitude` comes from the elevation raster; lowercase `altitude` in the workbook remains source metadata.

The file names and MD5 checksums used in a run are saved in `output/audit/environmental_file_manifest.csv`. See the [WorldClim variable definitions](https://www.worldclim.org/data/bioclim.html) for further details.

### Mapping files

Keep `china.shp`, `china.shx`, `china.dbf` and `china.prj` together in `mapdata/`. The notebook transforms the boundary to WGS84 for plotting.

The grey background uses **Natural Earth Gray Earth with Shaded Relief, Hypsography, and Flat Water**. If it is not included locally, download the large version from the [Natural Earth 1:10m Gray Earth page](https://www.naturalearthdata.com/downloads/10m-raster-data/10m-gray-earth/) and place `GRAY_HR_SR_W.tif` in `mapdata/`. This raster is used for map display; environmental predictors are extracted from WorldClim.

## Running the analysis

The analysis environment used R 4.6.0, Stan 2.39.0, RStan 2.32.7 and brms 2.24.0. The lockfile also records the versions of the spatial and plotting packages, including terra 1.9-60, sf 1.1-3 and ggplot2 4.0.4.

1. Download or clone the complete repository and prepare the five WorldClim files and the Natural Earth raster described above.
2. Use R 4.6.0 with a working C++ toolchain for RStan and Pandoc for HTML output. RStudio includes Pandoc. [RStan setup guide](https://github.com/stan-dev/rstan/wiki/RStan-Getting-Started)
3. Start a fresh R session **in the repository root**, the folder containing `README.md`, `renv.lock` and `ancient_Chinese_body_form.Rmd`. The project `.Rprofile` loads `renv/activate.R`.
4. In the R console, restore the recorded package versions. Once restoration finishes, render the notebook.

```r
renv::restore()
rmarkdown::render("ancient_Chinese_body_form.Rmd")
```

The notebook runs shared preparation, male and female FXL, FHD, TXL, HXL, RXL, BI, and CI analyses, and then the combined figures. Later sections reuse objects created earlier, so run them in this order.

The default configuration uses four chains, 4,000 iterations per chain, 1,000 warm-up iterations, `adapt_delta = 0.99`, and `max_treedepth = 15`. This retains 12,000 posterior draws per model. The base random seed is 42, with explicit offsets for subsequent models and prediction steps.

Model fitting is the most computationally demanding stage. The default `refit_mode = "on_change"` reuses eligible saved fits. To refit every model, or after changing sampling settings or seeds, set `refit_mode <- "always"` in `setup` before running. The optional SDC analyses for FXL and FHD can be enabled with `run_sdc_sensitivity <- TRUE` and a full rerun from preparation onward.

The notebook records R and package versions in `output/sessionInfo.txt` and in the trait-specific session files. The final combined-figure stage writes `output/sessionInfo_combined_figures.txt`.

## Models and predictions

All models use a Student-t response distribution, period effects, a two-dimensional spatial smooth of longitude and latitude, environmental covariates, and a random intercept for `site_id`. FHD models additionally include standardised FXL. Responses and continuous predictors are standardised separately within each sex-and-trait model sample; the means and standard deviations are exported for reuse and back-transformation.

The general model formula is:

```text
Trait_z ~ period + t2(longitude_scaled, latitude_scaled) +
          mintemp_scaled + maxtemp_scaled +
          minprecip_scaled + maxprecip_scaled +
          altitude_scaled + (1 | site_id)
```

FHD models add `FXL_z` to this formula. Period uses sum-to-zero contrasts, and the site-period random intercept provides partial pooling across groups.

Temporal plots show posterior median expected values and 90% credible intervals with continuous covariates fixed at their model-sample means and site random effects excluded. FHD predictions also hold `FXL_z = 0`, corresponding to the mean FXL in that FHD model's sample. Period is a categorical predictor, with categories arranged chronologically in the plots.

Spatial predictions exclude site random effects and use local environmental values on a 350 × 350 longitude–latitude grid, restricted to a buffered convex hull of the sites represented in each model. The default uses 1,000 selected posterior draws and processes 250 grid cells at a time. Across-period surfaces give equal weight to the periods represented in the model: predictions are averaged **within each posterior draw**, then summarised by their median and 5th and 95th percentiles. These intervals describe uncertainty in the expected response. The FHD surfaces average across six periods because no Early Neolithic FHD observations were available. FHD maps use the same `FXL_z = 0` condition as the temporal plots.

## Finding figures and numerical results

Individual model chunks follow the pattern `male-fxl-data`, `male-fxl-fit`, `male-fxl-diagnostics`, `male-fxl-period`, `male-fxl-fixed`, `male-fxl-random`, `male-fxl-grid`, `male-fxl-predictions`, and `male-fxl-spatial-trends`. Other models use the corresponding sex and trait in their chunk names.

The table gives the notebook chunk that assembles each figure and the TIFF filename written to `output/figures/`. The `fig2-save` chunk exports Fig. 2. The `combined-figures-save` chunk exports the other figures listed here.

| Figure | Contents | Notebook chunk | TIFF filename |
| :--- | :--- | :--- | :--- |
| Fig. 2 | Sample distribution | `fig2-sample-map` | `Fig2_sample_size_map.tiff` |
| Fig. 3 | Male FXL, FHD, BI and CI spatial medians | `combined-spatial-medians` | `Fig3_combined_male_spatial2.tiff` |
| Fig. 4 | Female FXL, FHD, BI and CI spatial medians | `combined-spatial-medians` | `Fig4_combined_female_spatial2.tiff` |
| Fig. 5 | Temporal predictions for FXL and FHD | `combined-temporal` | `Fig5_combined_temporal_bodysize.tiff` |
| Fig. 6 | Temporal predictions for BI and CI | `combined-temporal` | `Fig6_combined_temporal_proportion.tiff` |
| Fig. 7 | Environmental fixed effects on FXL, FHD, BI and CI | `combined-fixed-effects` | `Fig7_fixed_effects.tiff` |
| Fig. 8 | Group-level random intercepts for FXL | `combined-random-effects` | `Fig8_random_effects_fxl.tiff` |
| Supplementary Fig. 1 | TXL, HXL and RXL spatial medians | `combined-spatial-medians` | `FigS1_combined_spatial_thr2.tiff` |
| Supplementary Fig. 2 | Male FXL, FHD, BI and CI spatial interval bounds | `combined-spatial-bounds` | `FigS2_combined_male_uncertain_1_2.tiff` |
| Supplementary Fig. 3 | Female FXL, FHD, BI and CI spatial interval bounds | `combined-spatial-bounds` | `FigS3_combined_female_uncertain_1_2.tiff` |
| Supplementary Fig. 4 | Male TXL, HXL and RXL spatial interval bounds | `combined-spatial-bounds` | `FigS4_combined_male_uncertain_2_2.tiff` |
| Supplementary Fig. 5 | Female TXL, HXL and RXL spatial interval bounds | `combined-spatial-bounds` | `FigS5_combined_female_uncertain_2_2.tiff` |
| Supplementary Fig. 6 | Temporal predictions for TXL, HXL and RXL | `combined-temporal` | `FigS6_combined_temporal_thr.tiff` |
| Supplementary Fig. 7 | Environmental fixed effects on TXL, HXL and RXL | `combined-fixed-effects` | `FigS7_fixed_effects_thr.tiff` |
| Supplementary Fig. 8 | Group-level random intercepts for FHD | `combined-random-effects` | `FigS8_random_effects_fhd.tiff` |

Numerical outputs include the following:

- `output/tables/sample_size_by_period.csv` and `sample_size_by_group_location.csv`: sample distribution underlying the map.
- `output/audit/sample_flow.csv` and model-specific datasets: the individuals and groups entering each analysis.
- `output/tables/*_model_summary.txt`, `*_posterior_diagnostics.csv`, and `*_sampler_diagnostics.csv`: estimates and sampling diagnostics.
- Trait-specific temporal, fixed-effect, random-effect, and scaling tables in `output/tables/`.
- `output/*_grid_all_periods_draw_average_CI90.csv`: across-period spatial medians and credible intervals, with columns `Longitude`, `Latitude`, `med`, `low`, and `high`.
- Period-specific spatial predictions in the corresponding `*_grid_epred_*.csv` files.

The saved prediction tables can be used to redraw spatial results without repeating posterior prediction. Figure dimensions and export resolutions for the combined plots are recorded in `output/figures/combined_figure_settings.csv`.

## Citation

Please cite the manuscript and the specific archived version of the data and code used in your analysis. All archived versions are listed on [Zenodo](https://doi.org/10.5281/zenodo.23205754).

Cao, D., et al. *Spatiotemporal Variation in Human Body Form across Ancient Chinese Populations*. Manuscript under review.

Full publication details and the article DOI will be added after publication.

Related doctoral thesis:

Cao, D. (2025). *Adaptation at High Altitudes: A Comparative Analysis of Body Size and Proportions in Ancient Tibetan and Lowland Chinese Populations*. Apollo, University of Cambridge Repository. [https://doi.org/10.17863/CAM.123688](https://doi.org/10.17863/CAM.123688).

## Contact

**Doudou Cao** — Institute for the Humanities and Social Sciences (IHSS), University of Hong Kong. [dcao@hku.hk](mailto:dcao@hku.hk).

For questions about the analysis or to report a reproducibility issue, please open an issue in this repository or contact the author.

