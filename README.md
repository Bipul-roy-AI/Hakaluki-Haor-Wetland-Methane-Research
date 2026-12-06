# Hakaluki Haor: Wetland Change, Rainfall and Atmospheric Methane

**A satellite-based study of Hakaluki Haor in northeastern Bangladesh**

This project uses satellite images and climate records to study how the radar signal over Hakaluki Haor changes through the seasons and from year to year. It also examines whether rainfall helps explain those changes, whether satellites can provide useful evidence about methane in the atmosphere, and what a newer radar sensor can add.

The study combines **Sentinel-1 radar, Sentinel-2 optical imagery, CHIRPS rainfall, ERA5-Land temperature, Sentinel-5P TROPOMI methane observations, and an ESA Biomass P-band pilot**. The main time series covers **2019–2025**. Additional scene-level analyses cover **2022–2025**, and the separate Biomass pilot uses October 2026 imagery.

> **How to read this project:** The results describe satellite observations and exploratory analysis. A dark radar pixel is not automatically floodwater, and atmospheric methane concentration is not a measurement of methane emitted by the wetland. The study has not yet produced field-validated flood maps or wetland methane flux estimates.

## Why study Hakaluki Haor?

Hakaluki Haor is a large seasonal wetland in northeastern Bangladesh. Its surface conditions change with the monsoon, rainfall, water storage and the movement of water through the surrounding landscape. Satellite images can observe parts of these changes repeatedly, but each sensor sees a different part of the system.

The research asks a practical question: **What can freely available satellite and climate data tell us about wetland change—and where do the data stop being reliable enough to support a strong conclusion?**

## Research questions

1. **Seasonal change:** How does the Sentinel-1 radar signal change across the year and between 2019 and 2025?
2. **Year-to-year differences:** Were some years unusual compared with the same months in other years?
3. **Rainfall and wetland response:** How are current and earlier rainfall related to the radar signal? Does rainfall alone explain the differences between years?
4. **Event timing:** What changes can be seen between individual satellite acquisitions that monthly summaries may hide?
5. **Reliability of radar screening:** How much do results change when the radar threshold, polarization, orbit or acquisition date changes?
6. **Independent checking:** Can cloud-free Sentinel-2 images provide enough evidence to check radar-based water screening?
7. **Methane observations:** When does TROPOMI observe atmospheric methane over the study area, especially during the monsoon? Can these observations support a local wetland-emission conclusion?
8. **New radar sensor:** What descriptive information does ESA Biomass P-band imagery provide alongside Sentinel-1 C-band and Sentinel-2?

## Objectives

- Build a consistent monthly Sentinel-1 record for 2019–2025.
- Describe seasonal patterns and compare the same calendar months between years.
- Examine rainfall and temperature relationships without treating correlation as proof of cause.
- Compare individual Sentinel-1 scenes during selected periods from 2022 to 2025.
- Test whether the mapped low-radar-backscatter area changes when different thresholds are used.
- Check the availability and coverage of optical reference images.
- Assess the seasonal availability of TROPOMI atmospheric methane observations.
- Process a separate ESA Biomass P-band example and compare it descriptively with other sensors.
- Make the analysis, figures, tables and notebooks available for inspection and further testing.

## Study area and data

The project uses a **candidate analysis boundary of about 172 km²**. This is the area used for the calculations, not a verified official wetland or regulatory boundary. Different official or ecological definitions may cover a different area.

| Dataset | What it contributes | Important point |
|---|---|---|
| [Sentinel-1 C-band SAR](https://developers.google.com/earth-engine/datasets/catalog/COPERNICUS_S1_GRD) | Radar backscatter observations in cloudy conditions | Low backscatter can indicate water, wet ground or other surface conditions; it is not a water label by itself. |
| [Sentinel-2 optical imagery](https://developers.google.com/earth-engine/datasets/catalog/COPERNICUS_S2_SR_HARMONIZED) | Visible and infrared observations, including MNDWI/NDVI-based screening | Clouds can block the view during important monsoon periods. |
| [CHIRPS rainfall](https://developers.google.com/earth-engine/datasets/catalog/UCSB-CHG_CHIRPS_DAILY) | Daily and monthly precipitation | Local rainfall does not measure upstream river flow or water level. |
| [ERA5-Land](https://developers.google.com/earth-engine/datasets/catalog/ECMWF_ERA5_LAND_MONTHLY_AGGR) | Monthly temperature context | This is a gridded reanalysis, not a local weather-station measurement. |
| [Sentinel-5P TROPOMI CH₄](https://developers.google.com/earth-engine/datasets/catalog/COPERNICUS_S5P_OFFL_L3_CH4) | Atmospheric-column methane concentration (XCH₄) | XCH₄ is not a wetland emission rate or methane flux. |
| ESA Biomass P-band | A separate 2026 radar-processing and visualization pilot | The images were acquired on different dates from the comparison sensors and are not a matched validation experiment. |

### Boundary and area note

The source and exact mapping definition of the project boundary have not been independently confirmed. All area figures in this README refer to the selected analysis domain and its valid raster support. They should not be presented as an official total area for Hakaluki Haor.

- [Boundary audit map](docs/assets/figures/hakaluki_boundary_audit_map.png)
- [Boundary documentation](data/boundary/BOUNDARY_README.md)
- [Candidate boundary files](data/boundary/)

## Methods in simple terms

### Monthly radar screening (2019–2025)

Notebook 09 selected Sentinel-1 ascending relative orbit 41 and used 214 scenes across 84 months. The main monthly series contains observations for **84 of 84 months**. A nominal VV backscatter threshold of **−17 dB** was used to count pixels with low radar return. The −19 dB and −15 dB thresholds were also tested to see how sensitive the result was to the chosen cutoff.

The term **low-VV area** is used throughout. It means the area of pixels meeting the radar screening rule—not a measured flooded area.

### Rainfall and temperature analysis

Notebook 10 compared monthly low-VV screening with CHIRPS rainfall and ERA5-Land temperature. It examined rainfall in the same month and earlier months, removed the usual seasonal pattern for some comparisons, and tested model performance by holding out one year at a time.

### Individual-scene analysis (2022–2025)

Notebooks 12 and 13A–13C examined 94 Sentinel-1 acquisitions and 86 within-orbit intervals. Six selected scene pairs were compared on a shared 30 m grid, using pixels valid in both scenes. The maps show changes in radar backscatter and in the number of pixels that pass the low-VV threshold.

### Optical reference checks

Notebooks 13E searched Sentinel-2 observations and assessed the usable coverage of 550 fixed diagnostic points. Same-date overlapping tiles were checked without counting the same point more than once. This work assessed whether independent checking was possible; it did not create an interpreted water/non-water reference dataset.

### Methane observation checks

Notebook 11 examined the availability of Level-3-derived TROPOMI XCH₄ over the study area. Notebook 13F explored hypothetical source-area and wind combinations to understand detectability. These are observation-quality and scenario analyses, not measurements of local methane emissions.

### ESA Biomass P-band pilot

A 2 October 2026 ESA Biomass P-band image was processed in four polarizations (HH, HV, VH and VV). It was compared descriptively with Sentinel-1 from 30 September 2026 and Sentinel-2 from 7 October 2026. Because the images differ in date, sensor, geometry and polarization, this comparison does not establish which sensor is more accurate for detecting water.

## Main findings

### 1. The radar screening signal has a strong seasonal pattern

The 2019–2025 record shows higher low-VV screening values in many wet-season months. This is consistent with seasonal changes in surface and wetland conditions, but the radar signal alone cannot tell us how much of the detected area was open water, flooded vegetation, wet soil or another surface type.

![Monthly low-VV screening time series](docs/assets/figures/analysis_2019_2025/inundation09_monthly_screening_timeseries.png)

![Monthly and annual low-VV screening pattern](docs/assets/figures/analysis_2019_2025/inundation09_month_year_heatmap.png)

![Annual frequency of low-VV detections](docs/assets/figures/analysis_2019_2025/inundation09_annual_lowvv_frequency_2019_2025.png)

The nominal −17 dB screening values for June illustrate why comparisons need care:

| June | Low-VV area at −19 dB | At −17 dB | At −15 dB | CHIRPS rainfall |
|---|---:|---:|---:|---:|
| 2022 | 148.30 km² | 162.78 km² | 164.77 km² | 1,041.35 mm |
| 2024 | 148.27 km² | 164.88 km² | 167.06 km² | 1,054.26 mm |
| 2025 | 146.48 km² | 161.27 km² | 164.54 km² | 479.17 mm |

June 2022 was a high-screening month, but it was **not uniquely the highest June**. At the −17 and −15 dB thresholds, June 2024 had higher values. The threshold differences are large enough that the June ranking should not be treated as a definitive flood ranking.

![June 2022 compared with other June months](docs/assets/figures/analysis_2019_2025/inundation09_2022_month_matched_departures.png)

![Spatial June 2022 low-VV screening difference](docs/assets/figures/analysis_2019_2025/inundation09_june2022_spatial_lowvv_departure.png)

The reported June 2022 difference of about **+42.68 km²** compares its low-VV screening area with the median of other Junes. It is a descriptive difference in radar screening—not 42.68 km² of independently confirmed extra floodwater.

### 2. Rainfall is related to the radar signal, but it does not explain everything

The strongest exploratory relationship was between low-VV screening and rainfall over the previous three months (month-adjusted Spearman correlation **+0.524**, based on 81 months). Same-month rainfall had a weaker relationship (**+0.232**), while previous-month rainfall was **+0.428**.

This suggests that earlier rainfall may contain useful context. However, the lag was selected after comparing 18 relationships, so it should not be treated as a pre-planned causal result.

![Rainfall, temperature and radar screening over time](docs/assets/figures/analysis_2019_2025/hydro10_timeseries_rain_temperature_lowvv.png)

![Exploratory rainfall-lag relationships](docs/assets/figures/analysis_2019_2025/hydro10_deseasonalized_lag_associations.png)

![2022 rainfall and radar screening departures](docs/assets/figures/analysis_2019_2025/hydro10_2022_radar_rainfall_departures.png)

The year-held-out model did not consistently improve on a simple seasonal baseline:

| Model | MAE | RMSE |
|---|---:|---:|
| Month-median baseline | **13.26 km²** | 19.15 km² |
| Rainfall/temperature Ridge model | 13.65 km² | **17.45 km²** |

![Model performance when each year is held out](docs/assets/figures/analysis_2019_2025/hydro10_leave_year_out_hindcast.png)

The model is an exploratory reconstruction using observed climate data, not a forecast. Rainfall, temperature and season do not fully explain the unusual radar values. Upstream river conditions, water storage, terrain and changing surface scattering were not measured well enough to separate their effects.

### 3. Individual scenes show major radar transitions

The scene-level record contains **94 acquisitions** and **86 within-orbit intervals** from May to September, 2022–2025. Twelve intervals showed a change of at least 20 km² in the same direction under all three tested VV thresholds.

Six selected pairs were mapped in detail:

| Scene pair | Change at −19 dB | Change at −17 dB | Change at −15 dB | Median VV change |
|---|---:|---:|---:|---:|
| 11–23 May 2022 | +119.42 km² | +121.26 km² | +116.86 km² | −10.17 dB |
| 4–28 June 2022 | +16.50 km² | +4.38 km² | +3.91 km² | −0.99 dB |
| 11–23 June 2023 | +121.91 km² | +121.06 km² | +118.33 km² | −10.13 dB |
| 5–17 June 2024 | −103.92 km² | −18.58 km² | +0.53 km² | +4.50 dB |
| 17–29 June 2024 | +90.91 km² | +20.55 km² | +1.45 km² | −2.00 dB |
| 22 May–3 June 2025, descending orbit | +4.65 km² | +42.07 km² | +66.46 km² | −1.81 dB |

These values are changes in **low-VV screening area**, not validated changes in water extent.

The May 2022 and June 2023 pairs show large, spatially coherent radar darkening under all three thresholds. June 2022 was comparatively stable after the earlier May change. June 2024 is especially threshold-sensitive: the apparent change can be large and negative, close to zero, or positive depending on the cutoff. This is why a single radar threshold should not be used to claim flood recession or water return.

![Scene chronology across 2022–2025](docs/assets/figures/analysis13/13C_four_year_scene_comparison.png)

![Paired VV and VH backscatter changes](docs/assets/figures/analysis13/13A_paired_VV_VH_change_diagnostics.png)

![Sensitivity of scene results to VV threshold](docs/assets/figures/analysis13/13A_threshold_sensitivity_top15.png)

#### Spatial change maps

Each map shows pixels that moved into or out of the low-VV screening class, together with continuous VV/VH changes. These are radar states, not confirmed water transitions.

![May 2022 radar transition](docs/assets/figures/analysis13/13B_2022_may_expansion_spatial_change.png)

![June 2022 radar transition](docs/assets/figures/analysis13/13B_2022_june_stable_spatial_change.png)

![June 2023 radar transition](docs/assets/figures/analysis13/13B_2023_june_expansion_spatial_change.png)

![Early to mid June 2024 radar transition](docs/assets/figures/analysis13/13B_2024_june_early_to_mid_spatial_change.png)

![Mid to late June 2024 radar transition](docs/assets/figures/analysis13/13B_2024_june_mid_to_late_spatial_change.png)

![May to June 2025 radar transition](docs/assets/figures/analysis13/13B_2025_may_june_descending_spatial_change.png)

### 4. TROPOMI methane observations are missing during many monsoon months

The study-area XCH₄ series had values in **69 of 84 months**. Observation availability was not evenly distributed:

| Period | Months with available XCH₄ |
|---|---:|
| November–April | 42 of 42 |
| June | 3 of 7 |
| July | 2 of 7 |
| August | 1 of 7 |

June 2022 had no valid monthly study-area XCH₄ value in this dataset. Of the 66 months used in the main available-month comparison, 49 were outside June–October. A weak correlation in the available months therefore cannot show that flooding has no effect on methane.

![TROPOMI availability and grid support](docs/assets/figures/analysis_2019_2025/methane11_availability_and_grid_support.png)

![Bias in the months with available methane observations](docs/assets/figures/analysis_2019_2025/methane11_observation_selection_bias.png)

![Atmospheric XCH4 over the study area and reference ring](docs/assets/figures/analysis_2019_2025/methane11_roi_ring_time_series.png)

The separate methane scenario analysis tested **27 hypothetical combinations** of source strength, emitting area and wind speed. It helps describe possible detectability under assumed conditions, but it is not a measured plume or emission rate.

![Hypothetical methane source and wind scenarios](docs/assets/figures/analysis13/13F_flux_area_wind_box_screen.png)

**Current conclusion:** The project describes atmospheric XCH₄ observations and their gaps. It does not estimate Hakaluki Haor methane emissions or establish a local methane source.

### 5. Sentinel-2 reference-image availability was checked, but accuracy was not measured

The 13E workflow assessed usable Sentinel-2 coverage at **550 fixed diagnostic points**. For several candidate dates, usable points covered roughly **16–47%** of the sample. Some selected dates, including 17 June 2024 and 3 June 2025, had no eligible points in the screened candidates.

This means independent optical checking is difficult during some monsoon periods. The project has not yet created independently interpreted water/non-water labels or a confusion matrix, so it does not report classification accuracy.

See the [Sentinel-2 candidate list](docs/assets/tables/analysis13/13E_sentinel2_candidates.csv), [same-date tile QA](docs/assets/tables/analysis13/13E_S2_same_date_tile_union_QA.csv), and [independent validation notebook](notebooks/13E_Independent_Satellite_Validation.ipynb).

### 6. ESA Biomass P-band: a separate sensor-processing pilot

The pilot processed a fully polarimetric ESA Biomass P-band image from **2 October 2026**. Sentinel-1 C-band imagery from 30 September and Sentinel-2 imagery from 7 October were used for descriptive comparison.

![ESA Biomass P-band four polarization layers](docs/assets/figures/biomass_2026/biomass_20261002_reference_gamma0_four_polarizations.png)

![P-band, C-band and optical comparison](docs/assets/figures/biomass_2026/biomass_08W_multisensor_comparison.png)

![Radar polarization contrasts](docs/assets/figures/biomass_2026/biomass_08W_polarization_contrast.png)

![Radar response across optical MNDWI groups](docs/assets/figures/biomass_2026/biomass_08X_radar_mndwi_relationships.png)

The example median polarization contrasts were about **8.16 dB** for P-band HH–HV and **11.00 dB** for C-band VV–VH. These are contrasts between polarization channels, not accuracy scores. The dates and sensor properties are not matched, and the optical groups are not verified water classes.

The pilot shows that P-band processing and multi-sensor visualization are possible. It does **not** show that P-band is more accurate than C-band for detecting flooding or flooded vegetation.

## Earlier 2022 pilot and exploratory maps

The repository also retains earlier 2022 pilot outputs and exploratory map products. They provide project history and a view of the original workflow. Some earlier maps used different screening definitions from the corrected Notebook 09 and the per-scene Analysis 13 products. Do not combine their numbers as if they came from one consistent method.

![2022 rainfall](docs/assets/figures/hakaluki_2022_rainfall.png)

![2022 radar screening area](docs/assets/figures/hakaluki_2022_water_area.png)

![2022 methane observation coverage](docs/assets/figures/hakaluki_2022_methane_coverage.png)

![2022 geographic radar comparison](docs/assets/figures/hakaluki_2022_sar_geographic_comparison.png)

The repository also contains earlier monthly summaries and seasonal exploratory figures:

- [Monthly time series](docs/assets/figures/01_monthly_timeseries.png)
- [Data completeness](docs/assets/figures/02_data_completeness.png)
- [Monthly seasonality](docs/assets/figures/03_monthly_seasonality.png)
- [Exploratory correlations](docs/assets/figures/04_exploratory_correlations.png)
- [TROPOMI coverage overview](docs/assets/figures/tropomi_l3_coverage.png)

These earlier outputs are retained for project traceability; the main results above use the more recent documented analysis outputs.

## What the study can and cannot say

| The results support | The results do not yet support |
|---|---|
| The Sentinel-1 low-VV signal changes strongly with season. | A validated total flooded area or flood severity map. |
| Large radar-scattering transitions occurred in selected scene pairs. | Exact flood onset, water depth, duration or recession dates. |
| Rainfall, especially earlier rainfall, is associated with the radar signal in exploratory tests. | Proof that rainfall caused the observed radar changes. |
| TROPOMI XCH₄ observations are seasonally incomplete over the study area. | A local wetland methane emission rate or source attribution. |
| P-band data can be processed and compared descriptively with other imagery. | Proof that P-band is superior for flood or flooded-vegetation detection. |

## Data, figures and tables

The repository contains detailed output tables and manifests. The links below open the full folders, while the tables cited in the results sections point to the specific files used.

### Main monthly and hydroclimate outputs

- [Notebook 09 monthly results, QA and scene inventory](docs/assets/tables/analysis_2019_2025/)
  - [Monthly low-VV screening, 2019–2025](docs/assets/tables/analysis_2019_2025/inundation09_monthly_2019_2025.csv)
  - [Annual coverage QA](docs/assets/tables/analysis_2019_2025/inundation09_annual_coverage_qa.csv)
  - [Scene inventory](docs/assets/tables/analysis_2019_2025/inundation09_s1_scene_inventory.csv)
  - [June 2022 spatial summary](docs/assets/tables/analysis_2019_2025/inundation09_june2022_spatial_summary.csv)
- [Notebook 10 hydroclimate results and model evaluation](docs/assets/tables/analysis_2019_2025/)
  - [Deseasonalized associations](docs/assets/tables/analysis_2019_2025/hydro10_deseasonalized_associations.csv)
  - [Held-out-year model metrics](docs/assets/tables/analysis_2019_2025/hydro10_leave_year_out_model_metrics.csv)
  - [Held-out-year predictions](docs/assets/tables/analysis_2019_2025/hydro10_leave_year_out_predictions.csv)
  - [Monthly seasonal climatology](docs/assets/tables/analysis_2019_2025/hydro10_monthly_seasonal_climatology.csv)
- [Notebook 11 methane availability and QA tables](docs/assets/tables/analysis_2019_2025/)
  - [Monthly availability](docs/assets/tables/analysis_2019_2025/methane11_monthly_availability.csv)
  - [Seasonal availability](docs/assets/tables/analysis_2019_2025/methane11_seasonal_availability.csv)
  - [Observation selection bias](docs/assets/tables/analysis_2019_2025/methane11_selection_bias_strata.csv)
- [Scene-level Sentinel-1 record and transitions](docs/assets/tables/analysis_2019_2025/)
  - [Per-acquisition observations, 2022–2025](docs/assets/tables/analysis_2019_2025/scene12_S1_per_acquisition_2022_2025.csv)
  - [Within-orbit transitions](docs/assets/tables/analysis_2019_2025/scene12_within_orbit_acquisition_transitions.csv)

### Analysis 13: scene comparisons, reference checks and methane scenarios

- [All Analysis 13 tables and manifests](docs/assets/tables/analysis13/)
- [13A radiometric statistics](docs/assets/tables/analysis13/13A_scene_radiometric_statistics.csv)
- [13A paired backscatter changes](docs/assets/tables/analysis13/13A_paired_same_location_backscatter_changes.csv)
- [13A threshold sensitivity](docs/assets/tables/analysis13/13A_threshold_sensitivity_ranked.csv)
- [13B paired spatial transitions (18 rows)](docs/assets/tables/analysis13/13B_paired_spatial_transitions.csv)
- [13C acquisition chronology](docs/assets/tables/analysis13/13C_may_june_acquisitions.csv)
- [13C within-orbit transitions](docs/assets/tables/analysis13/13C_within_orbit_transitions.csv)
- [13D observed screening windows](docs/assets/tables/analysis13/13D_observed_within_orbit_windows.csv)
- [13D hydrology data availability](docs/assets/tables/analysis13/13D_hydrology_data_availability.json)
- [13E Sentinel-2 candidates](docs/assets/tables/analysis13/13E_sentinel2_candidates.csv)
- [13E point and tile coverage QA](docs/assets/tables/analysis13/13E_S2_point_tile_union_evidence.csv)
- [13E same-date tile-union QA](docs/assets/tables/analysis13/13E_S2_same_date_tile_union_QA.csv)
- [13F hypothetical methane scenarios](docs/assets/tables/analysis13/13F_hypothetical_flux_to_XCH4_scenario_screen.csv)

### ESA Biomass P-band outputs

- [All Biomass 2026 tables](docs/assets/tables/biomass_2026/)
- [Polarization contrasts](docs/assets/tables/biomass_2026/biomass_08W_polarization_contrasts.csv)
- [Cross-sensor descriptive statistics](docs/assets/tables/biomass_2026/biomass_08W_cross_sensor_statistics.csv)
- [Processor comparison](docs/assets/tables/biomass_2026/biomass_08S_matched_gamma0_processor_comparison.csv)
- [MNDWI-stratified radar statistics](docs/assets/tables/biomass_2026/biomass_08X_mndwi_stratified_radar_statistics.csv)

## Notebooks and reproducibility

The notebooks are arranged as a research workflow:

- [00 — Boundary and Earth Engine setup](notebooks/00_boundary_and_gee_setup.ipynb)
- [01 — Initial flood, hydroclimate and methane pilot](notebooks/01_flood_hydroclimate_methane.ipynb)
- [02 — Data QA and exploratory models](notebooks/02_data_qa_and_models.ipynb)
- [03 — Future field sampling design](notebooks/03_future_field_sampling_design.ipynb)
- [04 — Exports and cartography](notebooks/04_exports_and_cartography.ipynb)
- [05 — Batch Earth Engine exports](notebooks/05_batch_gee_map_exports.ipynb)
- [06 — GitHub portfolio release workflow](notebooks/06_github_portfolio_release.ipynb)
- [07 — Academic research showcase](notebooks/07_academic_research_showcase.ipynb)
- [08 — ESA Biomass P-band feasibility pilot](notebooks/08_biomass_pband_feasibility.ipynb)
- [09 — Monthly radar screening, 2019–2025](notebooks/09_inundation_dynamics_2019_2025_QA_v3_export_fixed.ipynb)
- [10 — Hydroclimatic controls and held-out evaluation](notebooks/10_hydroclimatic_controls_2019_2025.ipynb)
- [11 — TROPOMI methane observation QA](notebooks/11_tropomi_methane_qa_2019_2025.ipynb)
- [12 — Scene-level radar dynamics, 2022–2025](notebooks/12_scene_level_wetland_dynamics_2022_2025.ipynb)
- [13A — VV/VH radiometric diagnostics](notebooks/13A_VV_VH_Radiometric_Diagnostics.ipynb)
- [13B — Paired spatial change detection](notebooks/13B_Paired_Spatial_Change_Detection.ipynb)
- [13C — Event chronology and threshold robustness](notebooks/13C_Event_Chronology_Threshold_Robustness.ipynb)
- [13D — Stage and upstream hydrology data assessment](notebooks/13D_Stage_and_Upstream_Hydrology.ipynb)
- [13E — Independent satellite reference feasibility](notebooks/13E_Independent_Satellite_Validation.ipynb)
- [13E — Tile-union and reference-design continuation](notebooks/13E_continue_tile_union_and_reference_design.ipynb)
- [13F — TROPOMI methane observability scenarios](notebooks/13F_TROPOMI_Methane_Observability.ipynb)

**Reproducibility note:** Notebooks, tables and figures are published, but successful processing or the presence of output files does not mean the full study has been independently reproduced. Some source imagery is retrieved through Google Earth Engine rather than stored in the repository. Earlier exploratory outputs may use different screening rules.

## What should happen next?

The most important next steps are to:

1. Verify and document the study-area boundary using an authoritative GIS source.
2. Create independent water/non-water reference labels across seasons and surface types.
3. Report a confusion matrix and area-adjusted uncertainty for any future water classification.
4. Add real upstream rainfall, river-stage or discharge observations where available.
5. Audit native TROPOMI Level-2 retrievals, including quality flags, precision, footprints and seasonal gaps.
6. Use wind and atmospheric transport information before attempting methane source attribution.
7. Obtain field methane-flux observations or a defensible validated inversion before reporting wetland emissions.
8. Compare P-band and C-band using matched dates or conditions and independent reference data.

## Supporting reports

- [Findings and non-findings, 2019–2025](research_docs/FINDINGS_2019_2025_AND_LIMITATIONS.md)
- [Methods and limitations](research_docs/METHODS_AND_LIMITATIONS.md)
- [Reviewed Analysis 13B findings](research_docs/reports/ANALYSIS13B_REVIEWED_FINDINGS.md)
- [Analysis 13 publication status](research_docs/reports/ANALYSIS13_PUBLICATION_STATUS.md)
- [Notebook 10 hydroclimate findings](research_docs/reports/NOTEBOOK10_HYDROCLIMATE_FINDINGS.md)
- [Notebook 11 TROPOMI QA findings](research_docs/reports/NOTEBOOK11_TROPOMI_QA_FINDINGS.md)
- [Validation plan](research_docs/VALIDATION_PLAN.md)
- [Data and output catalog](DATA_AND_OUTPUT_CATALOG.md)

---

*This repository documents an ongoing satellite-based investigation of wetland change. The strongest contribution at this stage is a careful description of what the available observations show, how sensitive the results are to method choices, and which additional evidence is needed before making claims about flooding or methane emissions.*
