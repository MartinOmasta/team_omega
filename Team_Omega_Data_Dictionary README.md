# Team Omega — iFlex Electricity Pricing Data Dictionary (rebuilt 2026-12-15)

**Dataset.** iFlex household dynamic-pricing experiment (Statnett / SINTEF), Norway, Phase 2 (winter 2020/21). Hofmann & Siebenbrunner, Data in Brief 50 (2023) 109571, CC BY 4.0. Supplemented with NOK/USD rates and clear-sky solar photon flux.

**Built from.** Anthony's local repo (team_omega, read 2026-12-15) for EPTI_Survey_data and all preprocessing variants and manifests; unchanged files read from the project copy synced 2026-12-10 (identical sizes). All statistics computed directly from the files with polars.

**Sheets.** Files · Hourly_Combined (combined_data.parquet) · EPTI_Columns (which column is in which EPTI file) · Engineered_Features (day/weekend, solar, Survey-3 features) · Modelling_Table (targets FPI and High_Flexibility_Flag, baseline and cyclical features) · Model_Features (every model input across the preprocessing variants, with the 73 used by the final model) · Lookup_Tables · Survey_Variables · Answer_Key · Data_Quality.

**Targets.** Flexibility_Performance_Index (regression) and High_Flexibility_Flag = FPI > 0.05 (classification). Modelling table: 1,450,947 household-experiment-hours; 39.5% flagged high flexibility.

**% Missing.** NULLs plus text 'NA' for string columns, as a share of rows. Survey % missing is among that survey's respondents.

## 1. Files

| File | Description | Grain | Rows | Columns | Key | Notes |
|---|---|---|---|---|---|---|
| combined_data.parquet | Hourly consumption + price + temperature + participant attributes + team-derived cost/USD columns. NOW PHASE 2 ONLY. | household × hour | 12,180,000 | 32 | ID + From | KNIME (electricity_pricing_phase2.knwf). Was 13,515,600 rows incl. Phase 1 in Nov. |
| EPTI_data.parquet | Slim modelling base: ID, time, demand, price, temperature, municipality. | household × hour | 12,180,000 | 13 | ID + From | EPTI = Electricity Price, Temperature, ID. Hour 0–23 (CET). |
| EPTI_CET_data.parquet | EPTI + Day_Of_Week, Is_Weekend, Region, group/participation columns. | household × hour | 12,180,000 | 19 | ID + From | electricity_pricing_phase2_CET_plus_surveys.knwf. |
| EPTI_Solar_data.parquet | EPTI_CET + 5 clear-sky solar columns. | household × hour | 12,180,000 | 24 | ID + From | electricity_pricing_phase2_solar_plus_surveys.knwf. |
| EPTI_Survey_data.parquet | EPTI_Solar + 11 Survey-3 columns (building type, size, heating, hot water). Input to all notebook 03 variants. | household × hour | 12,180,000 | 35 | ID + From | electricity_pricing_phase2_solar_plus_survey_in_EPTI_set.knwf. |
| solar_photon_flux_hourly.parquet | Clear-sky hourly solar energy and photon flux per municipality (pvlib). | municipality × date × hour | 45,840 | 9 | Municipality + Date + Hour | Reference/solar_photon_flux.py. |
| preprocessed_eda/train_raw_80.parquet, test_raw_20.parquet | Modelling table split 80/20 by household (GroupShuffleSplit, seed 42). Weekdays, experiment hours with a baseline only. | household × experiment hour | 1,160,562 / 290,385 | 41 | _row_id | Total 1,450,947 rows. Households: 2,482 train / 621 test. |
| preprocessed_eda/removed_cols_train.parquet, removed_cols_test.parquet | ID, From, Date and High_Flexibility_Flag held out of the feature table. | same rows as above | 1,160,562 / 290,385 | 5 | _row_id |  |
| preprocessed_eda/unsupervised_transformed.parquet | All 1,450,947 rows after fold-1 preprocessing (scaled + one-hot) for K-Means/PCA. | household × experiment hour | 1,450,947 | 86 | _row_id | Column names use num__/cat__ prefixes. |
| preprocessed_eda/group_kfold_5_indices.npz, preprocessor_fold1-5_linear_nn.joblib, manifest.json | 5-fold GroupKFold indices, fitted sklearn preprocessors, and the feature manifest. | — | — | — | — | Base variant: 34 raw features (see Model_Features). |
| preprocessed_eda_hourly_24_demand_24_fpi/ (same file set) | FINAL MODEL VARIANT: base features + 23 hourly demand lags, previous-day demand, 24 hourly FPI lags, previous-day FPI. | household × experiment hour | 1,160,562 / 290,385 | 85 | _row_id | 83 raw features in manifest; the 06 notebook drops 10 and trains on 73 (XGBoost, 300 Optuna trials). Large: train file ~255 MB. |
| preprocessed_eda_hourly_no_extreme_fpi/ and _2/ | Variants adding Previous_hour_Demand_kwh + Previous_day_hourly_Demand (36 features), or 23 demand lags + previous-day demand (58 features). | household × experiment hour | 1,160,562 / 290,385 | 38 / 60 | _row_id | Despite the name, rows and FPI range match the base split (FPI still −174.9 in test). |
| preprocessed_eda_daily/ | Daily variant folder. | — | — | — | _row_id | Manifest is identical to the base variant (34 features). |
| models/ | Saved fitted models (joblib): per-fold and final XGBoost / linear for regression and classification. | — | — | — | — | Final: models/06_model_tuning_24_demand_24_fpi - 300_trials xgb holdout 0.824 r2 0.31/. |
| preprocessed_eda_bcn/ (same file set) | BCN variant: 14 raw features, no solar or survey columns. | — | 1,160,562 / 290,385 | 16 | _row_id | Same rows and folds as preprocessed_eda. |
| participants.csv | One row per household. | household | 7,410 | 15 | ID | Includes Ipsos survey-only panel. |
| price_signals.csv | 24 hourly prices for each of 14 signals. | signal × hour | 336 | 5 | Price_signal + Hour |  |
| experiment_days.csv | Which group got which signal on which day. | group × day | 267 | 4 | Group + Date |  |
| daily_NOK_USD_exchange_rates.csv | Team-added daily NOK→USD rates. | day | 128 | 3 | Date | Reporting only. |
| survey1/2/3_answers.csv | Raw survey answers. | respondent | 1,682 / 800 / 4,043 | 96 / 79 / 137 | ID | 'NA' = not shown; '-' = not answered. |
| survey1/2/3_questions.csv | Question/answer text, English + Norwegian. | question × option | — | 6 | Question_ID |  |
| all_survey_answers_cleaned.parquet | Team-cleaned answers of all 3 surveys, columns prefixed S1_/S2_/S3_. | respondent | 5,388 | 310 | ID | ID gap fixed: 0 NULL IDs (was 3,706 in Nov). |
| all_survey_questions_english.parquet / .csv | English question key for the cleaned columns. | question × option | 812 | 3 | Question_ID | CSV copy added Dec. |
| all_survey_fpi_question_assessment.xlsx (+ _ORIGINAL_w_Split_Survey_Households) | Team workbook ranking survey questions by association with FPI. | — | — | — | — | Exported from notebook 03. |
| iFlex_dataset.RData | Original dataset as R objects. | — | — | — | — | For R users. |

## 2. combined_data.parquet

| Variable | Source | Type | Description | Units | Values or Range | Pct Missing | Notes |
|---|---|---|---|---|---|---|---|
| ID | combined_data.parquet | String | Household identifier (Exp_1 … Exp_5410). Join key to participants.csv and survey answers. | — | 4,375 distinct values (e.g. Exp_1, Exp_10, Exp_100 ...) | 0.0 | 4,375 households, all Phase 2. |
| From | combined_data.parquet | Datetime (ms, UTC) | Timestamp when the hourly measurement starts. | datetime (labelled UTC) | 2020-12-01 00:00:00+00:00 to 2021-03-26 23:00:00+00:00 | 0.0 | Hour 1 = 00:00, so the clock values look like Norwegian local time even though the column is tagged UTC. See Data_Quality: hour shift. |
| Date | combined_data.parquet | Date | Calendar date of the observation. | date | 2020-12-01 to 2021-03-26 | 0.0 | 1 Dec 2020 – 26 Mar 2021 (116 dates). Includes 15 baseline days before and 1 after the experiment window. |
| Hour | combined_data.parquet | Int32 | Hour of day, 1–24 (Hour 1 = 00:00–01:00). | hour | 1 to 24 | 0.0 | EPTI files: Hour is 0–23 and Date runs to 27 Mar 2021 (see Data_Quality: hour shift). |
| Participation_Phase | combined_data.parquet | String | Project phase of this observation. | — | Phase_2 | 0.0 | Always Phase_2 now: Phase 1 rows were removed (cut short by COVID-19, not interchangeable with Phase 2). |
| Which_Phases_Participate | combined_data.parquet (team-derived) | String | Phase(s) the household took part in (participants.csv 'Participation_Phase', renamed). | — | Both, Phase_2 | 0.0 | Both = also in Phase 1; Phase_2 = new in Phase 2. |
| Demand_kWh | combined_data.parquet | Float64 | Household electricity consumption during the hour. | kWh | 0 to 22.62 | 0.0 | Brief lists max 22.26; data show 22.62 (brief typo). Zeros exist. Source of E_actual in FPI. |
| Hourly_cost_NOK | combined_data.parquet (team-derived) | Float64 | Team-derived: Demand_kWh × Experiment_price_NOK_kWh. | NOK | 0 to 439.3 | 88.01 | Cost at the experiment price only, not the real bill. NULL on non-experiment hours (control households, treatment households on days without a signal, baseline days). By design, not data loss. Non-NULL rows are the 'experiment hours' used to compute FPI. |
| Hourly_cost_USD | combined_data.parquet (team-derived) | Float64 | Team-derived: Hourly_cost_NOK × NOK_USD_Rate. | USD | 0 to 51.7 | 88.01 | Reporting only. NULL on non-experiment hours (control households, treatment households on days without a signal, baseline days). By design, not data loss. Non-NULL rows are the 'experiment hours' used to compute FPI. |
| Price_signal | combined_data.parquet | String | Price signal received that hour (profile + peak level, e.g. B_10). | — | A_10, A_5, B_10, B_15, B_2, B_5, C, P0_10, P0_2, P0_30, P_10, P_15, P_2, P_5 | 88.01 | NULL on non-experiment hours (control households, treatment households on days without a signal, baseline days). By design, not data loss. Non-NULL rows are the 'experiment hours' used to compute FPI. |
| Price_profile | combined_data.parquet | String | A = morning + afternoon peaks; B = all daytime hours; C = like A, higher afternoon; P = 2-hour afternoon peak; P0 = like P with zero off-peak price. | — | A, B, C, P, P0 | 88.01 | NULL on non-experiment hours (control households, treatment households on days without a signal, baseline days). By design, not data loss. Non-NULL rows are the 'experiment hours' used to compute FPI. Model feature (one-hot). |
| Price_level | combined_data.parquet | String | Peak price level of the signal. | NOK/kWh (text) | 10, 15, 2, 30, 5, 5_10 | 88.01 | '5_10' = profile C (≈5 morning / ≈10 afternoon). Brief says 10/15; data show 5/10. Model feature (one-hot). NULL on non-experiment hours (control households, treatment households on days without a signal, baseline days). By design, not data loss. Non-NULL rows are the 'experiment hours' used to compute FPI. |
| Experiment_price_NOK_kWh | combined_data.parquet | Float64 | Hourly experiment price from price_signals.csv. | NOK/kWh | 0 to 30.15 | 88.01 | Added on top of the household's normal tariff. Model feature. NULL on non-experiment hours (control households, treatment households on days without a signal, baseline days). By design, not data loss. Non-NULL rows are the 'experiment hours' used to compute FPI. |
| NOK_USD_Rate | combined_data.parquet (team-derived) | Float64 | Daily NOK→USD rate joined by date (daily_NOK_USD_exchange_rates.csv). | USD per NOK | 0.1145 to 0.1194 | 13.79 | NULL on baseline dates outside 16 Dec 2020–25 Mar 2021. Reporting only. |
| Experiment_price_USD_kWh | combined_data.parquet (team-derived) | Float64 | Team-derived: Experiment_price_NOK_kWh × NOK_USD_Rate. | USD/kWh | 0 to 3.561 | 88.01 | Reporting only. NULL on non-experiment hours (control households, treatment households on days without a signal, baseline days). By design, not data loss. Non-NULL rows are the 'experiment hours' used to compute FPI. |
| Temperature | combined_data.parquet | Float64 | Outdoor air temperature 2 m above ground at the region's weather station (MET Norway). | °C | -21.8 to 12.8 | 0.0 | Model feature. |
| Temperature24 | combined_data.parquet | Float64 | Moving average temperature over the past 24 h incl. current hour. | °C | -18.1 to 10.6 | 0.0 | Captures building thermal inertia. Model feature. |
| Temperature48 | combined_data.parquet | Float64 | Moving average temperature over the past 48 h incl. current hour. | °C | -17.3 to 9.7 | 0.0 | Model feature. |
| Temperature72 | combined_data.parquet | Float64 | Moving average temperature over the past 72 h incl. current hour. | °C | -17 to 9.1 | 0.0 | Model feature. |
| Participation_Experiment | combined_data.parquet | String | Took part in the pricing experiment. | — | Yes | 0.0 | Always Yes here. |
| Recruitment_organisation | combined_data.parquet | String | Organisation that recruited the household. | — | Electricity supplier 1, Electricity supplier 2, Electricity supplier 3, Transmission system operator | 0.0 |  |
| Municipality | combined_data.parquet | String | Municipality of the household. | — | Asker, Bergen, Bodø, Bærum, Drammen, Lillestrøm, Oslo, Stavanger, Tromsø, Trondheim | 0.0 | Join key to solar flux. Model feature (one-hot). |
| Region | combined_data.parquet | String | Region (determines weather station). | — | Bergen, Bodø, Oslo, Stavanger, Tromsø, Trondheim | 0.0 |  |
| Survey1_answered | combined_data.parquet | String | Answered Survey 1 (Phase 1, before experiment)? | — | NA, No, Yes | 84.27 | 'NA' is stored as text, not a true NULL: household did not take part in that phase/survey. |
| Survey2_answered | combined_data.parquet | String | Answered Survey 2 (Phase 1, after experiment)? | — | NA, No, Yes | 84.27 | 'NA' is stored as text, not a true NULL: household did not take part in that phase/survey. |
| Survey3_answered | combined_data.parquet | String | Answered Survey 3 (Phase 2, after experiment)? | — | No, Yes | 0.0 | 'NA' is stored as text, not a true NULL: household did not take part in that phase/survey. Only Survey 3 answers are used as model features. |
| Control_Price_Phase1 | combined_data.parquet | String | Control or treatment in Phase 1. | — | Control group, NA, Price group | 84.27 | 'NA' is stored as text, not a true NULL: household did not take part in that phase/survey. |
| Control_Price_Phase2 | combined_data.parquet | String | Control or treatment ('Price group') in Phase 2. | — | Control group, Price group | 0.0 | Constant ('Price group') within the FPI modelling rows, since control households never get prices. |
| Group_Phase1 | combined_data.parquet | String | Group in Phase 1 (H1, H2, Control). | — | Control, H1, H2, NA | 84.27 | 'NA' is stored as text, not a true NULL: household did not take part in that phase/survey. |
| Group_Phase2 | combined_data.parquet | String | Group in Phase 2 (Os_1…Os_6, Trom_1/2, Bo_1, Ber_1, Trond_1, H1, H2, *_Control). | — | Ber_1, Ber_Control, Bo_1, Bo_Control, Control, H1, H2, Os_1, Os_2, Os_3, Os_4, Os_5, Os_6, Os_Control, Trom_1, Trom_2, Trom_Control, Trond_1, Trond_Control | 0.0 | Nested within Municipality (collinear with it). Model feature (one-hot). |
| Participation_status_Phase1 | combined_data.parquet | String | OK / No_information (withdrew consent to price-day notices) in Phase 1. | — | NA, No_information, OK | 84.27 | 'NA' is stored as text, not a true NULL: household did not take part in that phase/survey. |
| Participation_status_Phase2 | combined_data.parquet | String | OK / No_information in Phase 2. | — | No_information, OK | 0.0 |  |

## 3. EPTI files: which columns each contains

| Column | EPTI data | EPTI CET data | EPTI Solar data | EPTI Survey data |
|---|---|---|---|---|
| ID | ✓ | ✓ | ✓ | ✓ |
| From | ✓ | ✓ | ✓ | ✓ |
| Date | ✓ | ✓ | ✓ | ✓ |
| Day_Of_Week |  | ✓ | ✓ | ✓ |
| Is_Weekend |  | ✓ | ✓ | ✓ |
| Hour | ✓ | ✓ | ✓ | ✓ |
| Demand_kWh | ✓ | ✓ | ✓ | ✓ |
| Price_profile | ✓ | ✓ | ✓ | ✓ |
| Price_level | ✓ | ✓ | ✓ | ✓ |
| Experiment_price_NOK_kWh | ✓ | ✓ | ✓ | ✓ |
| Temperature | ✓ | ✓ | ✓ | ✓ |
| Temperature24 | ✓ | ✓ | ✓ | ✓ |
| Temperature48 | ✓ | ✓ | ✓ | ✓ |
| Temperature72 | ✓ | ✓ | ✓ | ✓ |
| Municipality | ✓ | ✓ | ✓ | ✓ |
| Region |  | ✓ | ✓ | ✓ |
| Control_Price_Phase2 |  | ✓ | ✓ | ✓ |
| Group_Phase2 |  | ✓ | ✓ | ✓ |
| Which_Phases_Participate |  | ✓ | ✓ | ✓ |
| ghi_Wh_m2 |  |  | ✓ | ✓ |
| photons_m2 |  |  | ✓ | ✓ |
| par_photons_m2 |  |  | ✓ | ✓ |
| par_mol_m2 |  |  | ✓ | ✓ |
| sun_minutes |  |  | ✓ | ✓ |
| S3_Q1 |  |  |  | ✓ |
| S3_Q2 |  |  |  | ✓ |
| S3_Q6_1 |  |  |  | ✓ |
| S3_Q6_2 |  |  |  | ✓ |
| S3_Q6_3 |  |  |  | ✓ |
| S3_Q6_4 |  |  |  | ✓ |
| S3_Q6_5 |  |  |  | ✓ |
| S3_Q6_6 |  |  |  | ✓ |
| S3_Q6_7 |  |  |  | ✓ |
| S3_Q6_8 |  |  |  | ✓ |
| S3_Q7 |  |  |  | ✓ |

## 4. Engineered features (EPTI files)

| Variable | Source | Type | Description | Units | Values or Range | Pct Missing | Notes |
|---|---|---|---|---|---|---|---|
| Day_Of_Week | EPTI_CET / Solar / Survey | Int32 | Day of week derived from Date. | 1–7 | 1 to 7 | 0.0 | 1 = Sunday, 2 = Monday … 7 = Saturday (KNIME/Java convention, not ISO). Model feature; after weekday filter only 2–6 remain. |
| Is_Weekend | EPTI_CET / Solar / Survey | Int32 | 1 if Saturday or Sunday, else 0. | 0/1 | 0 to 1 | 0.0 | 27.62% of rows. Weekend rows are removed in notebook 03, then the column is dropped. |
| Hour | EPTI_* (all four) | Int32 | Hour of day after CET conversion. | 0–23 | 0 to 23 | 0.0 | Differs from combined_data (1–24). Hour 0 is the original Hour 24 of the previous date. See Data_Quality. |
| ghi_Wh_m2 | EPTI_Solar / Survey; solar_photon_flux_hourly.parquet | Float64 | Clear-sky global horizontal solar energy in that hour (pvlib Ineichen). | Wh/m² | 0 to 518.4 | 0.04 | Clear sky only, no clouds or terrain. Model feature. |
| photons_m2 | EPTI_Solar / Survey; solar_photon_flux_hourly.parquet | Float64 | Full-spectrum photons per m² in that hour (ASTM G173 factor 4.304e18 photons/J). | photons/m² | 0 to 8.032e+24 | 0.04 | Perfectly collinear with ghi_Wh_m2 (fixed multiplier). Model feature. |
| par_photons_m2 | EPTI_Solar / Survey; solar_photon_flux_hourly.parquet | Float64 | Visible-light (PAR, 400–700 nm) photons per m² in that hour (1.191e18 photons/J). | photons/m² | 0 to 2.222e+24 | 0.04 | Collinear with ghi_Wh_m2. Model feature. |
| par_mol_m2 | EPTI_Solar / Survey; solar_photon_flux_hourly.parquet | Float64 | Same PAR light in moles per m². | mol/m² | 0 to 3.689 | 0.04 | Collinear with ghi_Wh_m2. Model feature. |
| sun_minutes | EPTI_Solar / Survey; solar_photon_flux_hourly.parquet | Int32 | Minutes in that hour with the sun above the horizon. | minutes (0–60) | 0 to 60 | 0.04 | Model feature. |
| S3_Q1 | EPTI_Survey_data.parquet (joined from all_survey_answers_cleaned.parquet on ID) | String | Survey 3: What type of building do you live in? Is it a… | — | Annet:, Apartment block, Detached house, Semi-detached house, Townhouses, chain houses and other small houses with 3 homes or more | 53.3 | NULL for households that did not answer Survey 3 (rows). '-' = not answered / option not chosen. Model feature. |
| S3_Q2 | EPTI_Survey_data.parquet (joined from all_survey_answers_cleaned.parquet on ID) | String | Survey 3: How large is the home in square meters? | — | 100-119 m2, 120-159 m2, 160-199 m2, 200 m2 or larger, 30-49 m2, 50-59 m2, 60-79 m2, 80-99 m2, Below 30 m2, Don't know | 53.3 | NULL for households that did not answer Survey 3 (rows). '-' = not answered / option not chosen. Model feature. |
| S3_Q6_1 | EPTI_Survey_data.parquet (joined from all_survey_answers_cleaned.parquet on ID) | String | Survey 3: How is the home heated? Electric heaters (panel heaters, freestanding heaters, oil-filled radiators) | — | -, Electric heaters (panel heaters, freestanding heaters, oil-filled radiators) | 53.3 | NULL for households that did not answer Survey 3 (rows). '-' = not answered / option not chosen. Model feature. |
| S3_Q6_2 | EPTI_Survey_data.parquet (joined from all_survey_answers_cleaned.parquet on ID) | String | Survey 3: How is the home heated? Electric underfloor heating (heating cables, heating foil) | — | -, Electric underfloor heating (heating cables, heating foil) | 53.3 | NULL for households that did not answer Survey 3 (rows). '-' = not answered / option not chosen. Model feature. |
| S3_Q6_3 | EPTI_Survey_data.parquet (joined from all_survey_answers_cleaned.parquet on ID) | String | Survey 3: How is the home heated? Air-to-air or air-to-water heat pump | — | -, Air-to-air or air-to-water heat pump | 53.3 | NULL for households that did not answer Survey 3 (rows). '-' = not answered / option not chosen. Model feature. |
| S3_Q6_4 | EPTI_Survey_data.parquet (joined from all_survey_answers_cleaned.parquet on ID) | String | Survey 3: How is the home heated? Geothermal / rock heat | — | -, Geothermal / rock heat | 53.3 | NULL for households that did not answer Survey 3 (rows). '-' = not answered / option not chosen. Model feature. |
| S3_Q6_5 | EPTI_Survey_data.parquet (joined from all_survey_answers_cleaned.parquet on ID) | String | Survey 3: How is the home heated? Fireplace or wood stove | — | -, Fireplace or wood stove | 53.3 | NULL for households that did not answer Survey 3 (rows). '-' = not answered / option not chosen. Model feature. |
| S3_Q6_6 | EPTI_Survey_data.parquet (joined from all_survey_answers_cleaned.parquet on ID) | String | Survey 3: How is the home heated? Oil / paraffin / gas / bio oven | — | -, Oil / paraffin / gas / bio oven | 53.3 | NULL for households that did not answer Survey 3 (rows). '-' = not answered / option not chosen. Model feature. |
| S3_Q6_7 | EPTI_Survey_data.parquet (joined from all_survey_answers_cleaned.parquet on ID) | String | Survey 3: How is the home heated? District heating or other shared solution for heating in the building | — | -, District heating or other shared solution for heating | 53.3 | NULL for households that did not answer Survey 3 (rows). '-' = not answered / option not chosen. Model feature. |
| S3_Q6_8 | EPTI_Survey_data.parquet (joined from all_survey_answers_cleaned.parquet on ID) | String | Survey 3: How is the home heated? Waterborne heat that is heated with electricity in your own home | — | -, Waterborne heat that is heated with electricity in your own home | 53.3 | NULL for households that did not answer Survey 3 (rows). '-' = not answered / option not chosen. Model feature. |
| S3_Q7 | EPTI_Survey_data.parquet (joined from all_survey_answers_cleaned.parquet on ID) | String | Survey 3: How is the hot water heated in your home? | — | Annet, skriv inn:, Don't know, Electric flow heater, Heat pump (geothermal or outdoor air), Own electric water heater, Shared water heater or district heating | 53.3 | NULL for households that did not answer Survey 3 (rows). '-' = not answered / option not chosen. Model feature. |

## 5. Modelling table (preprocessed_eda)

| Variable | Source | Type | Description | Units | Values or Range | Pct Missing | Notes |
|---|---|---|---|---|---|---|---|
| _row_id | preprocessed_eda/train_raw_80 + test_raw_20.parquet | UInt32 | Row key linking train/test_raw files to removed_cols files and fold indices. | — | 0 to 1450946 | 0.0 | Not a feature. |
| ID | preprocessed_eda/removed_cols_train + _test.parquet | String | Household ID (kept aside in removed_cols_*.parquet). | — | 3,103 distinct values (e.g. Exp_1, Exp_10, Exp_100 ...) | 0.0 | Grouping column for GroupShuffleSplit / GroupKFold so no household is in both train and test. Not a feature. |
| From | preprocessed_eda/removed_cols_train + _test.parquet | Datetime (ms, UTC) | Timestamp (removed_cols_*). | datetime | 2020-12-16 00:00:00+00:00 to 2021-03-25 23:00:00+00:00 | 0.0 | Not a feature (leakage/ID risk). |
| Date | preprocessed_eda/removed_cols_train + _test.parquet | Date | Date (removed_cols_*). | date | 2020-12-16 to 2021-03-26 | 0.0 | Not a feature. |
| Flexibility_Performance_Index | preprocessed_eda/train_raw_80 + test_raw_20.parquet | Float64 | REGRESSION TARGET. FPI = (E_base − E_actual) / (E_base + ε), ε = 1e-6. E_actual = Demand_kWh in an experiment hour; E_base = same household's mean Demand_kWh at the same Hour over its 10 most recent prior non-experiment (weekday) hours, strictly before the current timestamp. | ratio (unitless) | -174.9 to 1 | 0.0 | Positive = curtailment, negative = higher use / rebound. Max is 1 (zero demand); min is unbounded (−174.9) when baseline is near zero. Weekday and temperature adjustment factors exist in code but are set to 1.0 (off). |
| High_Flexibility_Flag | preprocessed_eda/removed_cols_train + _test.parquet | Int32 | CLASSIFICATION TARGET. 1 if FPI > 0.05 (5% reduction), else 0. | 0/1 | 0 to 1 | 0.0 | Stored in removed_cols_*.parquet. Must be excluded from features when predicting FPI. |
| Prior_10_NonExp_SameHr_Temp | preprocessed_eda/train_raw_80 + test_raw_20.parquet | Float64 | Mean Temperature over the same 10 prior non-experiment same-hour rows used for the baseline. | °C | -11.01 to 7.68 | 0.0 | Leakage-safe (strictly prior). Top RF importance in baseline models. Same values as Prior_240h_Mean_Temp in the _bcn variant (legacy name). |
| Prior_240h_Mean_Temp | preprocessed_eda_bcn/train_raw_80.parquet | Float64 | Legacy alias of Prior_10_NonExp_SameHr_Temp (preprocessed_eda_bcn only). | °C | -11.01 to 7.68 | 0.0 | Name is misleading: it is not a 240-hour rolling mean. |
| Hour_sin | preprocessed_eda/train_raw_80 + test_raw_20.parquet | Float64 | sin(2π·Hour/24): cyclical hour encoding. | −1 to 1 | -1 to 1 | 0.0 | Uses EPTI Hour (0–23). |
| Hour_cos | preprocessed_eda/train_raw_80 + test_raw_20.parquet | Float64 | cos(2π·Hour/24). | −1 to 1 | -1 to 1 | 0.0 |  |
| Day_Of_Week_sin | preprocessed_eda/train_raw_80 + test_raw_20.parquet | Float64 | sin(2π·Day_Of_Week/7). | −1 to 1 | -0.9749 to 0.9749 | 0.0 | Day_Of_Week 1 = Sunday convention. |
| Day_Of_Week_cos | preprocessed_eda/train_raw_80 + test_raw_20.parquet | Float64 | cos(2π·Day_Of_Week/7). | −1 to 1 | -0.901 to 0.6235 | 0.0 |  |
| Previous_1_hour_Demand_kwh | preprocessed_eda_hourly_24_demand_24_fpi (stats from test_raw_20) | Float64 | Household's Demand_kWh exactly 1 hour(s) before this row. | kWh | 0 to 20.93 | 0.0 | NULL if that earlier hour is missing (timestamp gap check). Leakage-safe: past demand only. |
| Previous_2_hour_Demand_kwh | preprocessed_eda_hourly_24_demand_24_fpi (stats from test_raw_20) | Float64 | Household's Demand_kWh exactly 2 hour(s) before this row. | kWh | 0 to 20.93 | 1.04 | NULL if that earlier hour is missing (timestamp gap check). Leakage-safe: past demand only. |
| Previous_3_hour_Demand_kwh | preprocessed_eda_hourly_24_demand_24_fpi (stats from test_raw_20) | Float64 | Household's Demand_kWh exactly 3 hour(s) before this row. | kWh | 0 to 20.93 | 2.09 | NULL if that earlier hour is missing (timestamp gap check). Leakage-safe: past demand only. |
| Previous_4_hour_Demand_kwh | preprocessed_eda_hourly_24_demand_24_fpi (stats from test_raw_20) | Float64 | Household's Demand_kWh exactly 4 hour(s) before this row. | kWh | 0 to 20.93 | 3.13 | NULL if that earlier hour is missing (timestamp gap check). Leakage-safe: past demand only. |
| Previous_5_hour_Demand_kwh | preprocessed_eda_hourly_24_demand_24_fpi (stats from test_raw_20) | Float64 | Household's Demand_kWh exactly 5 hour(s) before this row. | kWh | 0 to 20.93 | 4.18 | NULL if that earlier hour is missing (timestamp gap check). Leakage-safe: past demand only. |
| Previous_6_hour_Demand_kwh | preprocessed_eda_hourly_24_demand_24_fpi (stats from test_raw_20) | Float64 | Household's Demand_kWh exactly 6 hour(s) before this row. | kWh | 0 to 20.93 | 5.22 | NULL if that earlier hour is missing (timestamp gap check). Leakage-safe: past demand only. |
| Previous_7_hour_Demand_kwh | preprocessed_eda_hourly_24_demand_24_fpi (stats from test_raw_20) | Float64 | Household's Demand_kWh exactly 7 hour(s) before this row. | kWh | 0 to 20.93 | 6.26 | NULL if that earlier hour is missing (timestamp gap check). Leakage-safe: past demand only. |
| Previous_8_hour_Demand_kwh | preprocessed_eda_hourly_24_demand_24_fpi (stats from test_raw_20) | Float64 | Household's Demand_kWh exactly 8 hour(s) before this row. | kWh | 0 to 20.93 | 7.31 | NULL if that earlier hour is missing (timestamp gap check). Leakage-safe: past demand only. |
| Previous_9_hour_Demand_kwh | preprocessed_eda_hourly_24_demand_24_fpi (stats from test_raw_20) | Float64 | Household's Demand_kWh exactly 9 hour(s) before this row. | kWh | 0 to 20.93 | 8.35 | NULL if that earlier hour is missing (timestamp gap check). Leakage-safe: past demand only. |
| Previous_10_hour_Demand_kwh | preprocessed_eda_hourly_24_demand_24_fpi (stats from test_raw_20) | Float64 | Household's Demand_kWh exactly 10 hour(s) before this row. | kWh | 0 to 20.93 | 9.4 | NULL if that earlier hour is missing (timestamp gap check). Leakage-safe: past demand only. |
| Previous_11_hour_Demand_kwh | preprocessed_eda_hourly_24_demand_24_fpi (stats from test_raw_20) | Float64 | Household's Demand_kWh exactly 11 hour(s) before this row. | kWh | 0 to 20.93 | 10.44 | NULL if that earlier hour is missing (timestamp gap check). Leakage-safe: past demand only. |
| Previous_12_hour_Demand_kwh | preprocessed_eda_hourly_24_demand_24_fpi (stats from test_raw_20) | Float64 | Household's Demand_kWh exactly 12 hour(s) before this row. | kWh | 0 to 20.93 | 11.49 | NULL if that earlier hour is missing (timestamp gap check). Leakage-safe: past demand only. |
| Previous_13_hour_Demand_kwh | preprocessed_eda_hourly_24_demand_24_fpi (stats from test_raw_20) | Float64 | Household's Demand_kWh exactly 13 hour(s) before this row. | kWh | 0 to 20.93 | 12.53 | NULL if that earlier hour is missing (timestamp gap check). Leakage-safe: past demand only. |
| Previous_14_hour_Demand_kwh | preprocessed_eda_hourly_24_demand_24_fpi (stats from test_raw_20) | Float64 | Household's Demand_kWh exactly 14 hour(s) before this row. | kWh | 0 to 20.93 | 13.57 | NULL if that earlier hour is missing (timestamp gap check). Leakage-safe: past demand only. |
| Previous_15_hour_Demand_kwh | preprocessed_eda_hourly_24_demand_24_fpi (stats from test_raw_20) | Float64 | Household's Demand_kWh exactly 15 hour(s) before this row. | kWh | 0 to 20.93 | 14.62 | NULL if that earlier hour is missing (timestamp gap check). Leakage-safe: past demand only. |
| Previous_16_hour_Demand_kwh | preprocessed_eda_hourly_24_demand_24_fpi (stats from test_raw_20) | Float64 | Household's Demand_kWh exactly 16 hour(s) before this row. | kWh | 0 to 20.93 | 15.66 | NULL if that earlier hour is missing (timestamp gap check). Leakage-safe: past demand only. |
| Previous_17_hour_Demand_kwh | preprocessed_eda_hourly_24_demand_24_fpi (stats from test_raw_20) | Float64 | Household's Demand_kWh exactly 17 hour(s) before this row. | kWh | 0 to 20.93 | 16.71 | NULL if that earlier hour is missing (timestamp gap check). Leakage-safe: past demand only. |
| Previous_18_hour_Demand_kwh | preprocessed_eda_hourly_24_demand_24_fpi (stats from test_raw_20) | Float64 | Household's Demand_kWh exactly 18 hour(s) before this row. | kWh | 0 to 20.93 | 17.75 | NULL if that earlier hour is missing (timestamp gap check). Leakage-safe: past demand only. |
| Previous_19_hour_Demand_kwh | preprocessed_eda_hourly_24_demand_24_fpi (stats from test_raw_20) | Float64 | Household's Demand_kWh exactly 19 hour(s) before this row. | kWh | 0 to 20.93 | 18.79 | NULL if that earlier hour is missing (timestamp gap check). Leakage-safe: past demand only. |
| Previous_20_hour_Demand_kwh | preprocessed_eda_hourly_24_demand_24_fpi (stats from test_raw_20) | Float64 | Household's Demand_kWh exactly 20 hour(s) before this row. | kWh | 0 to 20.93 | 19.84 | NULL if that earlier hour is missing (timestamp gap check). Leakage-safe: past demand only. |
| Previous_21_hour_Demand_kwh | preprocessed_eda_hourly_24_demand_24_fpi (stats from test_raw_20) | Float64 | Household's Demand_kWh exactly 21 hour(s) before this row. | kWh | 0 to 20.93 | 20.88 | NULL if that earlier hour is missing (timestamp gap check). Leakage-safe: past demand only. |
| Previous_22_hour_Demand_kwh | preprocessed_eda_hourly_24_demand_24_fpi (stats from test_raw_20) | Float64 | Household's Demand_kWh exactly 22 hour(s) before this row. | kWh | 0 to 20.93 | 21.93 | NULL if that earlier hour is missing (timestamp gap check). Leakage-safe: past demand only. |
| Previous_23_hour_Demand_kwh | preprocessed_eda_hourly_24_demand_24_fpi (stats from test_raw_20) | Float64 | Household's Demand_kWh exactly 23 hour(s) before this row. | kWh | 0 to 20.93 | 22.97 | NULL if that earlier hour is missing (timestamp gap check). Leakage-safe: past demand only. |
| Previous_day_hourly_Demand | preprocessed_eda_hourly_24_demand_24_fpi (stats from test_raw_20) | Float64 | Household's Demand_kWh at the same Hour on the previous calendar date (Date − 1 day). | kWh | 0 to 20.93 | 24.02 | Date-offset join, so Monday does not pick up Friday; NULL when the previous day was a dropped weekend day. |
| Previous_1_hour_FPI | preprocessed_eda_hourly_24_demand_24_fpi (stats from test_raw_20) | Float64 | Household's FPI exactly 1 hour(s) before this row. | ratio | -174.9 to 1 | 0.0 | FPI here is computed for every hour (experiment or not) before the table is filtered to experiment hours, so this is past relative demand vs baseline. NULL only if that earlier hour is missing.  |
| Previous_2_hour_FPI | preprocessed_eda_hourly_24_demand_24_fpi (stats from test_raw_20) | Float64 | Household's FPI exactly 2 hour(s) before this row. | ratio | -174.9 to 1 | 1.04 | FPI here is computed for every hour (experiment or not) before the table is filtered to experiment hours, so this is past relative demand vs baseline. NULL only if that earlier hour is missing.  |
| Previous_3_hour_FPI | preprocessed_eda_hourly_24_demand_24_fpi (stats from test_raw_20) | Float64 | Household's FPI exactly 3 hour(s) before this row. | ratio | -174.9 to 1 | 2.09 | FPI here is computed for every hour (experiment or not) before the table is filtered to experiment hours, so this is past relative demand vs baseline. NULL only if that earlier hour is missing.  |
| Previous_4_hour_FPI | preprocessed_eda_hourly_24_demand_24_fpi (stats from test_raw_20) | Float64 | Household's FPI exactly 4 hour(s) before this row. | ratio | -174.9 to 1 | 3.13 | FPI here is computed for every hour (experiment or not) before the table is filtered to experiment hours, so this is past relative demand vs baseline. NULL only if that earlier hour is missing.  |
| Previous_5_hour_FPI | preprocessed_eda_hourly_24_demand_24_fpi (stats from test_raw_20) | Float64 | Household's FPI exactly 5 hour(s) before this row. | ratio | -174.9 to 1 | 4.18 | FPI here is computed for every hour (experiment or not) before the table is filtered to experiment hours, so this is past relative demand vs baseline. NULL only if that earlier hour is missing.  |
| Previous_6_hour_FPI | preprocessed_eda_hourly_24_demand_24_fpi (stats from test_raw_20) | Float64 | Household's FPI exactly 6 hour(s) before this row. | ratio | -174.9 to 1 | 5.22 | FPI here is computed for every hour (experiment or not) before the table is filtered to experiment hours, so this is past relative demand vs baseline. NULL only if that earlier hour is missing.  |
| Previous_7_hour_FPI | preprocessed_eda_hourly_24_demand_24_fpi (stats from test_raw_20) | Float64 | Household's FPI exactly 7 hour(s) before this row. | ratio | -174.9 to 1 | 6.26 | FPI here is computed for every hour (experiment or not) before the table is filtered to experiment hours, so this is past relative demand vs baseline. NULL only if that earlier hour is missing.  |
| Previous_8_hour_FPI | preprocessed_eda_hourly_24_demand_24_fpi (stats from test_raw_20) | Float64 | Household's FPI exactly 8 hour(s) before this row. | ratio | -174.9 to 1 | 7.31 | FPI here is computed for every hour (experiment or not) before the table is filtered to experiment hours, so this is past relative demand vs baseline. NULL only if that earlier hour is missing.  |
| Previous_9_hour_FPI | preprocessed_eda_hourly_24_demand_24_fpi (stats from test_raw_20) | Float64 | Household's FPI exactly 9 hour(s) before this row. | ratio | -174.9 to 1 | 8.35 | FPI here is computed for every hour (experiment or not) before the table is filtered to experiment hours, so this is past relative demand vs baseline. NULL only if that earlier hour is missing.  |
| Previous_10_hour_FPI | preprocessed_eda_hourly_24_demand_24_fpi (stats from test_raw_20) | Float64 | Household's FPI exactly 10 hour(s) before this row. | ratio | -174.9 to 1 | 9.4 | FPI here is computed for every hour (experiment or not) before the table is filtered to experiment hours, so this is past relative demand vs baseline. NULL only if that earlier hour is missing.  |
| Previous_11_hour_FPI | preprocessed_eda_hourly_24_demand_24_fpi (stats from test_raw_20) | Float64 | Household's FPI exactly 11 hour(s) before this row. | ratio | -174.9 to 1 | 10.44 | FPI here is computed for every hour (experiment or not) before the table is filtered to experiment hours, so this is past relative demand vs baseline. NULL only if that earlier hour is missing.  |
| Previous_12_hour_FPI | preprocessed_eda_hourly_24_demand_24_fpi (stats from test_raw_20) | Float64 | Household's FPI exactly 12 hour(s) before this row. | ratio | -174.9 to 1 | 11.49 | FPI here is computed for every hour (experiment or not) before the table is filtered to experiment hours, so this is past relative demand vs baseline. NULL only if that earlier hour is missing.  |
| Previous_13_hour_FPI | preprocessed_eda_hourly_24_demand_24_fpi (stats from test_raw_20) | Float64 | Household's FPI exactly 13 hour(s) before this row. | ratio | -174.9 to 1 | 12.53 | FPI here is computed for every hour (experiment or not) before the table is filtered to experiment hours, so this is past relative demand vs baseline. NULL only if that earlier hour is missing.  |
| Previous_14_hour_FPI | preprocessed_eda_hourly_24_demand_24_fpi (stats from test_raw_20) | Float64 | Household's FPI exactly 14 hour(s) before this row. | ratio | -174.9 to 1 | 13.57 | FPI here is computed for every hour (experiment or not) before the table is filtered to experiment hours, so this is past relative demand vs baseline. NULL only if that earlier hour is missing.  |
| Previous_15_hour_FPI | preprocessed_eda_hourly_24_demand_24_fpi (stats from test_raw_20) | Float64 | Household's FPI exactly 15 hour(s) before this row. | ratio | -174.9 to 1 | 14.62 | FPI here is computed for every hour (experiment or not) before the table is filtered to experiment hours, so this is past relative demand vs baseline. NULL only if that earlier hour is missing.  |
| Previous_16_hour_FPI | preprocessed_eda_hourly_24_demand_24_fpi (stats from test_raw_20) | Float64 | Household's FPI exactly 16 hour(s) before this row. | ratio | -174.9 to 1 | 15.66 | FPI here is computed for every hour (experiment or not) before the table is filtered to experiment hours, so this is past relative demand vs baseline. NULL only if that earlier hour is missing.  |
| Previous_17_hour_FPI | preprocessed_eda_hourly_24_demand_24_fpi (stats from test_raw_20) | Float64 | Household's FPI exactly 17 hour(s) before this row. | ratio | -174.9 to 1 | 16.71 | FPI here is computed for every hour (experiment or not) before the table is filtered to experiment hours, so this is past relative demand vs baseline. NULL only if that earlier hour is missing.  |
| Previous_18_hour_FPI | preprocessed_eda_hourly_24_demand_24_fpi (stats from test_raw_20) | Float64 | Household's FPI exactly 18 hour(s) before this row. | ratio | -174.9 to 1 | 17.75 | FPI here is computed for every hour (experiment or not) before the table is filtered to experiment hours, so this is past relative demand vs baseline. NULL only if that earlier hour is missing.  |
| Previous_19_hour_FPI | preprocessed_eda_hourly_24_demand_24_fpi (stats from test_raw_20) | Float64 | Household's FPI exactly 19 hour(s) before this row. | ratio | -174.9 to 1 | 18.79 | FPI here is computed for every hour (experiment or not) before the table is filtered to experiment hours, so this is past relative demand vs baseline. NULL only if that earlier hour is missing.  |
| Previous_20_hour_FPI | preprocessed_eda_hourly_24_demand_24_fpi (stats from test_raw_20) | Float64 | Household's FPI exactly 20 hour(s) before this row. | ratio | -174.9 to 1 | 19.84 | FPI here is computed for every hour (experiment or not) before the table is filtered to experiment hours, so this is past relative demand vs baseline. NULL only if that earlier hour is missing.  |
| Previous_21_hour_FPI | preprocessed_eda_hourly_24_demand_24_fpi (stats from test_raw_20) | Float64 | Household's FPI exactly 21 hour(s) before this row. | ratio | -174.9 to 1 | 20.88 | FPI here is computed for every hour (experiment or not) before the table is filtered to experiment hours, so this is past relative demand vs baseline. NULL only if that earlier hour is missing.  |
| Previous_22_hour_FPI | preprocessed_eda_hourly_24_demand_24_fpi (stats from test_raw_20) | Float64 | Household's FPI exactly 22 hour(s) before this row. | ratio | -174.9 to 1 | 21.93 | FPI here is computed for every hour (experiment or not) before the table is filtered to experiment hours, so this is past relative demand vs baseline. NULL only if that earlier hour is missing.  |
| Previous_23_hour_FPI | preprocessed_eda_hourly_24_demand_24_fpi (stats from test_raw_20) | Float64 | Household's FPI exactly 23 hour(s) before this row. | ratio | -174.9 to 1 | 22.97 | FPI here is computed for every hour (experiment or not) before the table is filtered to experiment hours, so this is past relative demand vs baseline. NULL only if that earlier hour is missing.  |
| Previous_24_hour_FPI | preprocessed_eda_hourly_24_demand_24_fpi (stats from test_raw_20) | Float64 | Household's FPI exactly 24 hour(s) before this row. | ratio | -174.9 to 1 | 24.02 | FPI here is computed for every hour (experiment or not) before the table is filtered to experiment hours, so this is past relative demand vs baseline. NULL only if that earlier hour is missing. Dropped in the final model (06 COLS_TO_DROP). |
| Previous_day_hourly_FPI | preprocessed_eda_hourly_24_demand_24_fpi (stats from test_raw_20) | Float64 | Household's FPI at the same Hour on the previous date. | ratio | -174.9 to 1 | 24.02 | NULL (~24%) when the previous date was a dropped weekend day, mainly Mondays. |
| Previous_hour_Demand_kwh | preprocessed_eda_hourly_no_extreme_fpi (stats from test_raw_20) | Float64 | Demand_kWh one hour earlier (single-lag version). | kWh | 0 to 20.93 | 0.0 | Same as Previous_1_hour_Demand_kwh; used only in the no_extreme_fpi variant. |

## 6. Model features (manifest.json)

| No | Feature | Role | Origin | Final model 73 | base 03 (34) | daily (34) | no extreme fpi (36) | no extreme fpi 2 (58) | 24 demand 24 fpi (83) | bcn (14) |
|---|---|---|---|---|---|---|---|---|---|---|
|  | Day_Of_Week | numeric | EPTI_Survey_data.parquet | dropped in 06 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
|  | Hour | numeric | EPTI_Survey_data.parquet | dropped in 06 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| 1 | Experiment_price_NOK_kWh | numeric | EPTI_Survey_data.parquet | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
|  | Temperature | numeric | EPTI_Survey_data.parquet | dropped in 06 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
|  | Temperature24 | numeric | EPTI_Survey_data.parquet | dropped in 06 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
|  | Temperature48 | numeric | EPTI_Survey_data.parquet | dropped in 06 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
|  | Temperature72 | numeric | EPTI_Survey_data.parquet | dropped in 06 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| 2 | ghi_Wh_m2 | numeric | EPTI_Survey_data.parquet | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |  |
|  | photons_m2 | numeric | EPTI_Survey_data.parquet | dropped in 06 | ✓ | ✓ | ✓ | ✓ | ✓ |  |
|  | par_photons_m2 | numeric | EPTI_Survey_data.parquet | dropped in 06 | ✓ | ✓ | ✓ | ✓ | ✓ |  |
|  | par_mol_m2 | numeric | EPTI_Survey_data.parquet | dropped in 06 | ✓ | ✓ | ✓ | ✓ | ✓ |  |
| 3 | sun_minutes | numeric | EPTI_Survey_data.parquet | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |  |
| 4 | Previous_1_hour_Demand_kwh | numeric | notebook 03 (lag feature) | ✓ |  |  |  | ✓ | ✓ |  |
| 5 | Previous_2_hour_Demand_kwh | numeric | notebook 03 (lag feature) | ✓ |  |  |  | ✓ | ✓ |  |
| 6 | Previous_3_hour_Demand_kwh | numeric | notebook 03 (lag feature) | ✓ |  |  |  | ✓ | ✓ |  |
| 7 | Previous_4_hour_Demand_kwh | numeric | notebook 03 (lag feature) | ✓ |  |  |  | ✓ | ✓ |  |
| 8 | Previous_5_hour_Demand_kwh | numeric | notebook 03 (lag feature) | ✓ |  |  |  | ✓ | ✓ |  |
| 9 | Previous_6_hour_Demand_kwh | numeric | notebook 03 (lag feature) | ✓ |  |  |  | ✓ | ✓ |  |
| 10 | Previous_7_hour_Demand_kwh | numeric | notebook 03 (lag feature) | ✓ |  |  |  | ✓ | ✓ |  |
| 11 | Previous_8_hour_Demand_kwh | numeric | notebook 03 (lag feature) | ✓ |  |  |  | ✓ | ✓ |  |
| 12 | Previous_9_hour_Demand_kwh | numeric | notebook 03 (lag feature) | ✓ |  |  |  | ✓ | ✓ |  |
| 13 | Previous_10_hour_Demand_kwh | numeric | notebook 03 (lag feature) | ✓ |  |  |  | ✓ | ✓ |  |
| 14 | Previous_11_hour_Demand_kwh | numeric | notebook 03 (lag feature) | ✓ |  |  |  | ✓ | ✓ |  |
| 15 | Previous_12_hour_Demand_kwh | numeric | notebook 03 (lag feature) | ✓ |  |  |  | ✓ | ✓ |  |
| 16 | Previous_13_hour_Demand_kwh | numeric | notebook 03 (lag feature) | ✓ |  |  |  | ✓ | ✓ |  |
| 17 | Previous_14_hour_Demand_kwh | numeric | notebook 03 (lag feature) | ✓ |  |  |  | ✓ | ✓ |  |
| 18 | Previous_15_hour_Demand_kwh | numeric | notebook 03 (lag feature) | ✓ |  |  |  | ✓ | ✓ |  |
| 19 | Previous_16_hour_Demand_kwh | numeric | notebook 03 (lag feature) | ✓ |  |  |  | ✓ | ✓ |  |
| 20 | Previous_17_hour_Demand_kwh | numeric | notebook 03 (lag feature) | ✓ |  |  |  | ✓ | ✓ |  |
| 21 | Previous_18_hour_Demand_kwh | numeric | notebook 03 (lag feature) | ✓ |  |  |  | ✓ | ✓ |  |
| 22 | Previous_19_hour_Demand_kwh | numeric | notebook 03 (lag feature) | ✓ |  |  |  | ✓ | ✓ |  |
| 23 | Previous_20_hour_Demand_kwh | numeric | notebook 03 (lag feature) | ✓ |  |  |  | ✓ | ✓ |  |
| 24 | Previous_21_hour_Demand_kwh | numeric | notebook 03 (lag feature) | ✓ |  |  |  | ✓ | ✓ |  |
| 25 | Previous_22_hour_Demand_kwh | numeric | notebook 03 (lag feature) | ✓ |  |  |  | ✓ | ✓ |  |
| 26 | Previous_23_hour_Demand_kwh | numeric | notebook 03 (lag feature) | ✓ |  |  |  | ✓ | ✓ |  |
| 27 | Previous_day_hourly_Demand | numeric | notebook 03 (lag feature) | ✓ |  |  | ✓ | ✓ | ✓ |  |
| 28 | Prior_10_NonExp_SameHr_Temp | numeric | notebook 03 (engineered) | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |  |
| 29 | Previous_1_hour_FPI | numeric | notebook 03 (lag feature) | ✓ |  |  |  |  | ✓ |  |
| 30 | Previous_2_hour_FPI | numeric | notebook 03 (lag feature) | ✓ |  |  |  |  | ✓ |  |
| 31 | Previous_3_hour_FPI | numeric | notebook 03 (lag feature) | ✓ |  |  |  |  | ✓ |  |
| 32 | Previous_4_hour_FPI | numeric | notebook 03 (lag feature) | ✓ |  |  |  |  | ✓ |  |
| 33 | Previous_5_hour_FPI | numeric | notebook 03 (lag feature) | ✓ |  |  |  |  | ✓ |  |
| 34 | Previous_6_hour_FPI | numeric | notebook 03 (lag feature) | ✓ |  |  |  |  | ✓ |  |
| 35 | Previous_7_hour_FPI | numeric | notebook 03 (lag feature) | ✓ |  |  |  |  | ✓ |  |
| 36 | Previous_8_hour_FPI | numeric | notebook 03 (lag feature) | ✓ |  |  |  |  | ✓ |  |
| 37 | Previous_9_hour_FPI | numeric | notebook 03 (lag feature) | ✓ |  |  |  |  | ✓ |  |
| 38 | Previous_10_hour_FPI | numeric | notebook 03 (lag feature) | ✓ |  |  |  |  | ✓ |  |
| 39 | Previous_11_hour_FPI | numeric | notebook 03 (lag feature) | ✓ |  |  |  |  | ✓ |  |
| 40 | Previous_12_hour_FPI | numeric | notebook 03 (lag feature) | ✓ |  |  |  |  | ✓ |  |
| 41 | Previous_13_hour_FPI | numeric | notebook 03 (lag feature) | ✓ |  |  |  |  | ✓ |  |
| 42 | Previous_14_hour_FPI | numeric | notebook 03 (lag feature) | ✓ |  |  |  |  | ✓ |  |
| 43 | Previous_15_hour_FPI | numeric | notebook 03 (lag feature) | ✓ |  |  |  |  | ✓ |  |
| 44 | Previous_16_hour_FPI | numeric | notebook 03 (lag feature) | ✓ |  |  |  |  | ✓ |  |
| 45 | Previous_17_hour_FPI | numeric | notebook 03 (lag feature) | ✓ |  |  |  |  | ✓ |  |
| 46 | Previous_18_hour_FPI | numeric | notebook 03 (lag feature) | ✓ |  |  |  |  | ✓ |  |
| 47 | Previous_19_hour_FPI | numeric | notebook 03 (lag feature) | ✓ |  |  |  |  | ✓ |  |
| 48 | Previous_20_hour_FPI | numeric | notebook 03 (lag feature) | ✓ |  |  |  |  | ✓ |  |
| 49 | Previous_21_hour_FPI | numeric | notebook 03 (lag feature) | ✓ |  |  |  |  | ✓ |  |
| 50 | Previous_22_hour_FPI | numeric | notebook 03 (lag feature) | ✓ |  |  |  |  | ✓ |  |
| 51 | Previous_23_hour_FPI | numeric | notebook 03 (lag feature) | ✓ |  |  |  |  | ✓ |  |
|  | Previous_24_hour_FPI | numeric | notebook 03 (lag feature) | dropped in 06 |  |  |  |  | ✓ |  |
| 52 | Previous_day_hourly_FPI | numeric | notebook 03 (lag feature) | ✓ |  |  |  |  | ✓ |  |
| 53 | Hour_sin | numeric | notebook 03 (engineered) | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |  |
| 54 | Hour_cos | numeric | notebook 03 (engineered) | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |  |
| 55 | Day_Of_Week_sin | numeric | notebook 03 (engineered) | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |  |
| 56 | Day_Of_Week_cos | numeric | notebook 03 (engineered) | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |  |
| 57 | Price_profile | categorical (one-hot) | EPTI_Survey_data.parquet | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| 58 | Price_level | categorical (one-hot) | EPTI_Survey_data.parquet | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| 59 | Municipality | categorical (one-hot) | EPTI_Survey_data.parquet | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| 60 | Control_Price_Phase2 | categorical (one-hot) | EPTI_Survey_data.parquet | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| 61 | Group_Phase2 | categorical (one-hot) | EPTI_Survey_data.parquet | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| 62 | Which_Phases_Participate | categorical (one-hot) | EPTI_Survey_data.parquet | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| 63 | S3_Q1 | categorical (one-hot) | EPTI_Survey_data.parquet | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |  |
| 64 | S3_Q2 | categorical (one-hot) | EPTI_Survey_data.parquet | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |  |
| 65 | S3_Q6_1 | categorical (one-hot) | EPTI_Survey_data.parquet | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |  |
| 66 | S3_Q6_2 | categorical (one-hot) | EPTI_Survey_data.parquet | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |  |
| 67 | S3_Q6_3 | categorical (one-hot) | EPTI_Survey_data.parquet | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |  |
| 68 | S3_Q6_4 | categorical (one-hot) | EPTI_Survey_data.parquet | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |  |
| 69 | S3_Q6_5 | categorical (one-hot) | EPTI_Survey_data.parquet | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |  |
| 70 | S3_Q6_6 | categorical (one-hot) | EPTI_Survey_data.parquet | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |  |
| 71 | S3_Q6_7 | categorical (one-hot) | EPTI_Survey_data.parquet | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |  |
| 72 | S3_Q6_8 | categorical (one-hot) | EPTI_Survey_data.parquet | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |  |
| 73 | S3_Q7 | categorical (one-hot) | EPTI_Survey_data.parquet | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |  |
|  | Previous_hour_Demand_kwh | numeric | notebook 03 (lag feature) |  |  |  | ✓ |  |  |  |
|  | Prior_240h_Mean_Temp | numeric | notebook 03 (engineered) |  |  |  |  |  |  | ✓ |

## 7. Lookup tables

| Variable | Source | Type | Description | Units | Values or Range | Pct Missing | Notes |
|---|---|---|---|---|---|---|---|
| ID | participants.csv | String | Unique household ID: Exp_* (experiment) and Ipsos* (survey-only panel). | — | 7,410 distinct values (e.g. Exp_1, Exp_10, Exp_100 ...) | 0.0 | 7,410 households. |
| Participation_Experiment | participants.csv | String | Yes = in pricing experiment; No = survey panel only. | — | No, Yes | 0.0 |  |
| Recruitment_organisation | participants.csv | String | Organisation that recruited the household. | — | Electricity supplier 1, Electricity supplier 2, Electricity supplier 3, Market research company, Transmission system operator | 0.0 | 'Market research company' = Ipsos panel. |
| Municipality | participants.csv | String | Municipality. | — | Asker, Bergen, Bodø, Bærum, Drammen, Lillestrøm, Oslo, Stavanger, Tromsø, Trondheim | 0.0 |  |
| Region | participants.csv | String | Region. | — | Bergen, Bodø, Oslo, Stavanger, Tromsø, Trondheim | 0.0 |  |
| Survey1_answered | participants.csv | String | Answered Survey 1? | — | NA, No, Yes | 76.75 | 'NA' is stored as text, not a true NULL: household did not take part in that phase/survey. |
| Survey2_answered | participants.csv | String | Answered Survey 2? | — | NA, No, Yes | 76.75 | 'NA' is stored as text, not a true NULL: household did not take part in that phase/survey. |
| Survey3_answered | participants.csv | String | Answered Survey 3? | — | NA, No, Yes | 13.97 | 'NA' is stored as text, not a true NULL: household did not take part in that phase/survey. |
| Participation_Phase | participants.csv | String | Phase(s) of participation. | — | Both, Phase_1, Phase_2 | 0.0 | Called Which_Phases_Participate in combined/EPTI files. |
| Control_Price_Phase1 | participants.csv | String | Control vs treatment, Phase 1. | — | Control group, NA, Price group | 89.99 | 'NA' is stored as text, not a true NULL: household did not take part in that phase/survey. |
| Control_Price_Phase2 | participants.csv | String | Control vs treatment, Phase 2. | — | Control group, NA, Price group | 40.96 | 'NA' is stored as text, not a true NULL: household did not take part in that phase/survey. |
| Group_Phase1 | participants.csv | String | Group, Phase 1. | — | Control, H1, H2, NA | 89.99 | 'NA' is stored as text, not a true NULL: household did not take part in that phase/survey. |
| Group_Phase2 | participants.csv | String | Group, Phase 2. | — | Ber_1, Ber_Control, Bo_1, Bo_Control, Control, H1, H2, NA, Os_1, Os_2, Os_3, Os_4, Os_5, Os_6, Os_Control, Trom_1, Trom_2, Trom_Control, Trond_1, Trond_Control | 40.96 | 'NA' is stored as text, not a true NULL: household did not take part in that phase/survey. |
| Participation_status_Phase1 | participants.csv | String | OK / No_information, Phase 1. | — | NA, No_information, OK | 89.99 | 'NA' is stored as text, not a true NULL: household did not take part in that phase/survey. |
| Participation_status_Phase2 | participants.csv | String | OK / No_information, Phase 2. | — | NA, No_information, OK | 40.96 | 'NA' is stored as text, not a true NULL: household did not take part in that phase/survey. |
| Price_signal | price_signals.csv | String | Signal ID: profile letter(s) + peak level. | — | A_10, A_5, B_10, B_15, B_2, B_5, C, P0_10, P0_2, P0_30, P_10, P_15, P_2, P_5 | 0.0 | 14 signals × 24 h = 336 rows. |
| Price_profile | price_signals.csv | String | Price profile. | — | A, B, C, P, P0 | 0.0 |  |
| Price_level | price_signals.csv | String | Peak price level. | NOK/kWh (text) | 10, 15, 2, 30, 5, 5/10 | 0.0 | '5/10' for profile C; becomes '5_10' in combined/EPTI. |
| Hour | price_signals.csv | Int64 | Hour 1–24. | hour | 1 to 24 | 0.0 |  |
| Experiment_price_NOK_kWh | price_signals.csv | Float64 | Price for that hour. | NOK/kWh | 0 to 30.15 | 0.0 |  |
| Participation_Phase | experiment_days.csv | String | Phase. | — | Phase_1, Phase_2 | 0.0 |  |
| Price_signal | experiment_days.csv | String | Signal sent. | — | A_10, A_5, B_10, B_15, B_2, B_5, C, P0_10, P0_2, P0_30, P_10, P_15, P_2, P_5 | 0.0 |  |
| Date | experiment_days.csv | Date | Experiment day. | date | 2020-02-11 to 2021-03-25 | 0.0 | Phase 2: 16 Dec 2020–25 Mar 2021. |
| Group | experiment_days.csv | String | Treatment group. | — | Ber_1, Bo_1, H1, H2, Os_1, Os_2, Os_3, Os_4, Os_5, Os_6, Trom_1, Trom_2, Trond_1 | 0.0 | Control groups never appear. |
| Date | daily_NOK_USD_exchange_rates.csv | Date | Date (dd-mm-yy text in CSV). | date | 2020-02-11 to 2021-03-25 | 0.0 | Experiment days only. |
| Phase | daily_NOK_USD_exchange_rates.csv | String | Phase. | — | Phase_1, Phase_2 | 0.0 |  |
| NOK_USD_Rate | daily_NOK_USD_exchange_rates.csv | Float64 | Daily rate. | USD per NOK | 0.1057 to 0.1194 | 0.0 | Team-added; reporting only. Add source URL. |
| Municipality | solar_photon_flux_hourly.parquet | String | One of the 10 iFlex municipalities. | — | Asker, Bergen, Bodø, Bærum, Drammen, Lillestrøm, Oslo, Stavanger, Tromsø, Trondheim | 0.0 | Join key. |
| Region | solar_photon_flux_hourly.parquet | String | iFlex region. | — | Bergen, Bodø, Oslo, Stavanger, Tromsø, Trondheim | 0.0 |  |
| Date | solar_photon_flux_hourly.parquet | Date | Experiment-data date. | date | 2020-01-06 to 2021-03-26 | 0.0 | Join key. Ends 26 Mar 2021, so EPTI rows dated 27 Mar have NULL solar (0.04%). |
| Hour | solar_photon_flux_hourly.parquet | Int32 | Hour 1–24, Oslo local time (Hour 1 = 00:00–01:00). | hour | 1 to 24 | 0.0 | Join key. Matches combined_data Hour, not EPTI Hour (0–23). |
| ghi_Wh_m2 | solar_photon_flux_hourly.parquet | Float64 | Clear-sky GHI energy in hour. | Wh/m² | 0 to 518.4 | 0.0 |  |
| photons_m2 | solar_photon_flux_hourly.parquet | Float64 | Full-spectrum photons. | photons/m² | 0 to 8.032e+24 | 0.0 |  |
| par_photons_m2 | solar_photon_flux_hourly.parquet | Float64 | PAR photons. | photons/m² | 0 to 2.222e+24 | 0.0 |  |
| par_mol_m2 | solar_photon_flux_hourly.parquet | Float64 | PAR in moles. | mol/m² | 0 to 3.689 | 0.0 |  |
| sun_minutes | solar_photon_flux_hourly.parquet | Int32 | Minutes sun above horizon. | min | 0 to 60 | 0.0 |  |
| Question_ID | survey1/2/3_questions.csv | String | ID matching the answer column. | — | text |  | One row per question × answer option. all_survey_questions_english.csv/.parquet keep only the first three, with S1_/S2_/S3_ prefixes. |
| Question | survey1/2/3_questions.csv | String | English question. | — | text |  | One row per question × answer option. all_survey_questions_english.csv/.parquet keep only the first three, with S1_/S2_/S3_ prefixes. |
| Answer | survey1/2/3_questions.csv | String | English answer option; NA = numeric/free. | — | text |  | One row per question × answer option. all_survey_questions_english.csv/.parquet keep only the first three, with S1_/S2_/S3_ prefixes. |
| Not_included_english | survey1/2/3_questions.csv | String | 'x' = not translated, not in answer files. | — | text |  | One row per question × answer option. all_survey_questions_english.csv/.parquet keep only the first three, with S1_/S2_/S3_ prefixes. |
| Sporsmal | survey1/2/3_questions.csv | String | Norwegian question. | — | text |  | One row per question × answer option. all_survey_questions_english.csv/.parquet keep only the first three, with S1_/S2_/S3_ prefixes. |
| Svar | survey1/2/3_questions.csv | String | Norwegian answer option. | — | text |  | One row per question × answer option. all_survey_questions_english.csv/.parquet keep only the first three, with S1_/S2_/S3_ prefixes. |

## 8. Data quality and caveats

| Issue | Size | Explanation and handling |
|---|---|---|
| combined_data is now Phase 2 only | Scope change | Phase 1 rows were removed (12,180,000 rows, 4,375 households). The team analyses Phase 2 only because Phase 1 was cut short by COVID-19 and is not comparable. |
| Hour shift between combined_data and EPTI files | Every EPTI row | combined_data uses Hour 1–24 with From = 00:00 for Hour 1 (local clock values tagged UTC). The EPTI files convert From from UTC to CET, so Hour becomes 0–23 and the original Hour 24 moves to Hour 0 of the next date (Date now ends 27 Mar 2021). If From was already local time, every EPTI timestamp is one hour late. This also pushes 9,813 Friday experiment hours into Saturday, which are then dropped with the weekend filter. Worth confirming with the team. |
| Day_Of_Week coding | Convention | 1 = Sunday … 7 = Saturday (not ISO, where 1 = Monday). After the weekday filter, values are 2–6. |
| Solar NULLs in EPTI files | 0.04% (4,375 rows) | All on 27 Mar 2021, a date created by the hour shift that the solar table does not cover. |
| Price/experiment columns | ~88% NULL | By design: non-experiment hours. Used to find baseline hours, never imputed. |
| FPI distribution | Heavy left tail | Range −174.9 to 1; mean −0.086, median −0.022. Very negative values come from near-zero baselines. Consider winsorising or a signed-log transform for modelling. |
| FPI adjustment factors | Turned off | Day-of-week and temperature adjustment factors in notebook 03 are clipped to 1.0, so E_base is the plain 10-hour same-hour mean. |
| Survey columns in model data | 53.3% NULL rows | Households that did not answer Survey 3 have NULL for all 11 S3_ features in EPTI_Survey_data and the modelling table. |
| Survey columns dropped since 10 Dec | Change | EPTI_Survey_data.parquet no longer has S3_QI2 (age), S3_QI6 (household size), S3_Q6_9, S3_Q6_10 or S3_Q13 (income). It now has 11 Survey-3 columns. |
| '_nan' one-hot columns | Model design | The 06 notebook drops the 11 cat__S3_*_nan indicator columns (households without Survey 3), so missing survey answers become all-zero dummies. |
| Lag feature NULLs | Expected | Previous_h_hour_* are NULL when the earlier hour is missing; Previous-day features are ~24% NULL because Monday's previous day is a weekend. XGBoost handles NULLs natively; linear models need imputation. |
| Multicollinearity | Model design | photons_m2, par_photons_m2, par_mol_m2 are fixed multiples of ghi_Wh_m2; Temperature24/48/72 are highly correlated; Group_Phase2 is nested in Municipality; Control_Price_Phase2 is constant in modelling rows. The final model drops photons_m2, par_photons_m2, par_mol_m2 and all four Temperature columns for this reason. |
| Survey ID gap | FIXED | all_survey_answers_cleaned.parquet now has 0 NULL IDs (5,388 respondents). In November 3,706 Survey-3 rows had no ID. |
| Survey 'NA' vs '-' | Partly lost | Raw CSVs: 'NA' = not asked, '-' = not answered. The cleaned parquet turns 'NA' into NULL but keeps '-' in some columns. |
| Untranslated text | Minor | 'Annet:' / 'Annet, skriv inn:' (= 'Other, please specify') remain in S3_Q1 and S3_Q7. |
| Brief vs data | Minor | Demand max 22.62 kWh (brief 22.26). Profile C level 5/10 (brief 10/15). |
| Prior_240h_Mean_Temp name | Misleading | In preprocessed_eda_bcn it equals Prior_10_NonExp_SameHr_Temp; it is not a 240-hour mean. |
| Sample representativeness | Bias | Opt-in recruitment; Phase 2 more representative than Phase 1 but still self-selected. |

## 9. Survey variables (all_survey_answers_cleaned.parquet)

Respondents: S1 1,682; S2 800; S3 4,043. Answer options are in the spreadsheet.

| Variable | Question English | Type | Pct Missing among respondents | Used in model |
|---|---|---|---|---|
| S1_q1 | In this project, we want to talk with the person in the household who receives the electricity bill - are you the recipient of the electricity bill? | Categorical | 0.0 |  |
| S1_q2 | What type of electricity contract do you have? | Categorical | 0.0 |  |
| S1_q3 | Do you buy electricity that is guaranteed to be renewable? | Categorical | 0.0 |  |
| S1_q4 | What type of building do you live in? Is it a… | Categorical | 0.0 |  |
| S1_q5 | How large is the home in square meters? | Categorical | 0.0 |  |
| S1_q6 | Do you own the home? | Categorical | 0.0 |  |
| S1_q6b1 | Do you have a rental unit in the home? | Categorical | 0.0 |  |
| S1_q6b2 | Does the rental unit has a separate electricity meter? | Categorical | 0.0 |  |
| S1_q6c | Do several tentants live in the home and share the flat? | Categorical | 0.0 |  |
| S1_q7 | What year was the building you are answering for built? | Categorical | 0.0 |  |
| S1_q8 | Has the the home been renovated to reduce energy consumption? | Categorical | 0.0 |  |
| S1_q9N1 | How is the home heated? Panel heaters | Categorical | 0.0 |  |
| S1_q9N2 | How is the home heated? Electrical underfloor heating | Categorical | 0.0 |  |
| S1_q9N3 | How is the home heated? Air-to-air or air-to-water heat pump | Categorical | 0.0 |  |
| S1_q9N4 | How is the home heated? Geothermal heat | Categorical | 0.0 |  |
| S1_q9N5 | How is the home heated? Fireplace or wood stove | Categorical | 0.0 |  |
| S1_q9N6 | How is the home heated? Oil/paraffin/gas/bio oven | Categorical | 0.0 |  |
| S1_q9N7 | How is the home heated? District heating or other shared solution for heating | Categorical | 0.0 |  |
| S1_q9N8 | How is the home heated? Other type | Categorical | 0.0 |  |
| S1_q9d1 | In the home you are answering for, how often do you use the fireplace/wood stove?  Sometimes, mostly for having it cosy | Categorical | 0.0 |  |
| S1_q9d2 | In the home you are answering for, how often do you use the fireplace/wood stove? Only on the coldest days | Categorical | 0.0 |  |
| S1_q9d3 | In the home you are answering for, how often do you use the fireplace/wood stove? Weekly in winter | Categorical | 0.0 |  |
| S1_q9d4 | In the home you are answering for, how often do you use the fireplace/wood stove? Almost every day in winter | Categorical | 0.0 |  |
| S1_q10 | What indoor temperature do you usually prefer in the living room when you want to feel comfortable? Temperature: | Numeric (integer) | 0.0 |  |
| S1_q11 | Do you have a lower indoor temperature in rooms that are not used that often? | Categorical | 0.0 |  |
| S1_q12 | Do you reduce the temperature at night or when no one is home? | Categorical | 0.0 |  |
| S1_q13 | Do you control the heating? | Categorical | 0.0 |  |
| S1_q14 | How is the hot water heated in your home? | Categorical | 0.0 |  |
| S1_q14b | Do you actively control the electric water heater by switching it on and off or changing the temperature? | Categorical | 0.0 |  |
| S1_q15_1 | What air ventilation system do you have in your home? | Categorical | 0.0 |  |
| S1_q15_2 | What air ventilation system do you have in your home? | Categorical | 0.0 |  |
| S1_q15_3 | What air ventilation system do you have in your home? | Categorical | 0.0 |  |
| S1_q15_4 | What air ventilation system do you have in your home? | Categorical | 0.0 |  |
| S1_q_ekstra_a | Do you actively follow your own electricity consumption? | Categorical | 0.0 |  |
| S1_q_ekstra_b_1 | How do you get information about your electricity consumption? Electricity bill | Categorical | 0.0 |  |
| S1_q_ekstra_b_2 | How do you get information about your electricity consumption? Website (e.g. electricity supplier or others) | Categorical | 0.0 |  |
| S1_q_ekstra_b_3 | How do you get information about your electricity consumption? App (e.g. electricity supplier or others) | Categorical | 0.0 |  |
| S1_q_ekstra_b_4 | How do you get information about your electricity consumption? Other: | Categorical | 0.0 |  |
| S1_q_ekstra_c | Do you follow actively how electricity prices vary? | Categorical | 0.0 |  |
| S1_q_ekstra_d_1 | How do you get information about electricity prices? Electricity bill | Categorical | 0.0 |  |
| S1_q_ekstra_d_2 | How do you get information about electricity prices? Website (e.g. electricity supplier or others) | Categorical | 0.0 |  |
| S1_q_ekstra_d_3 | How do you get information about electricity prices? App (e.g. electricity supplier or others) | Categorical | 0.0 |  |
| S1_q_ekstra_d_4 | How do you get information about electricity prices? Media / news | Categorical | 0.0 |  |
| S1_q_ekstra_d_5 | How do you get information about electricity prices? Other | Categorical | 0.0 |  |
| S1_q16_bil | Do you have a car in your household? | Categorical | 0.0 |  |
| S1_q16_bil_a.1 | How many cars do you have in your household? Number: | Numeric/free text (stored as text) | 0.0 |  |
| S1_q16_bil_b | Do you have an electric car or plug-in hybrid in your household? | Categorical | 0.0 |  |
| S1_q16.1 | How many electric cars or plug-in hybrid cars does your household have? Number: | Numeric/free text (stored as text) | 0.0 |  |
| S1_q16b6.1 | What is the maximum range in kilometers the car can drive electrically? Car 1: | Numeric/free text (stored as text) | 0.0 |  |
| S1_q16b6.2 | What is the maximum range in kilometers the car can drive electrically? Car 2: | Numeric/free text (stored as text) | 0.0 |  |
| S1_q16b6.3 | What is the maximum range in kilometers the car can drive electrically? Car 3: | Numeric/free text (stored as text) | 0.0 |  |
| S1_q16bN1 | Where is the car usually charged? Car 1 (km electric range) | Categorical | 0.0 |  |
| S1_q16bN2 | Where is the car usually charged? Car 2 (km electric range) | Categorical | 0.0 |  |
| S1_q16bN3 | Where is the car usually charged? Car 3 (km electric range) | Categorical | 0.0 |  |
| S1_q16b1_1 | How is the car charged at home? | Categorical | 0.0 |  |
| S1_q16b2_1 | How often do you charge your car at home? | Categorical | 0.0 |  |
| S1_q16b3_1 | At what time do you usually charge your car? | Categorical | 0.0 |  |
| S1_q16b4_1 | Do you control the charging? | Categorical | 0.0 |  |
| S1_q16b5_1.1 | How far, in terms of kilometers, do you usually drive the car before charging it? Kilometers: | Numeric/free text (stored as text) | 0.0 |  |
| S1_q16b1_2 | How is the car charged at home? | Categorical | 0.0 |  |
| S1_q16b2_2 | How often do you charge your car at home? | Categorical | 0.0 |  |
| S1_q16b3_2 | At what time do you usually charge your car? | Categorical | 0.0 |  |
| S1_q16b4_2 | Do you control the charging? | Categorical | 0.0 |  |
| S1_q16b5_2.1 | How far, in terms of kilometers, do you usually drive the car before charging it? Kilometers: | Numeric/free text (stored as text) | 0.0 |  |
| S1_q16b1_3 | How is the car charged at home? | Categorical | 0.0 |  |
| S1_q16b2_3 | How often do you charge your car at home? | Categorical | 0.0 |  |
| S1_q16b3_3 | At what time do you usually charge your car? | Categorical | 0.0 |  |
| S1_q16b4_3 | Do you control the charging? | Categorical | 0.0 |  |
| S1_q16b5_3.1 | How far, in terms of kilometers, do you usually drive the car before charging it? Kilometers: | Numeric/free text (stored as text) | 0.0 |  |
| S1_q17 | Do you have solar cells? | Categorical | 0.0 |  |
| S1_q17b.1 | How large is the photovoltaic system? Size in kilowatts (kW): | Numeric/free text (stored as text) | 0.0 |  |
| S1_q17c | Do you have a battery (not an electric car) connected to the photovoltaic system? | Categorical | 0.0 |  |
| S1_q18 | Is electricity usage from a farm or business activity included in the same electricity meter? | Categorical | 0.0 |  |
| S1_q_kjonn | Sex | Categorical | 0.0 |  |
| S1_q19 | How many people, yourself included, live in your household? | Categorical | 0.0 |  |
| S1_q20.1 | How old are the household residents? How many of the household's residents are ... 0-1 years | Numeric (integer) | 0.0 |  |
| S1_q20.2 | How old are the household residents? How many of the household's residents are ... 2-5 years | Numeric (integer) | 0.0 |  |
| S1_q20.3 | How old are the household residents? How many of the household's residents are ... 6-15 years | Numeric (integer) | 0.0 |  |
| S1_q20.4 | How old are the household residents? How many of the household's residents are ... 16-22 years | Numeric (integer) | 0.0 |  |
| S1_q20.5 | How old are the household residents? How many of the household's residents are ... 23-29 years | Numeric (integer) | 0.0 |  |
| S1_q20.6 | How old are the household residents? How many of the household's residents are ... 30-39 years | Numeric (integer) | 0.0 |  |
| S1_q20.7 | How old are the household residents? How many of the household's residents are ... 40-49 years | Numeric (integer) | 0.0 |  |
| S1_q20.8 | How old are the household residents? How many of the household's residents are ... 50-66 years | Numeric (integer) | 0.0 |  |
| S1_q20.9 | How old are the household residents? How many of the household's residents are ... 67 years and older | Numeric (integer) | 0.0 |  |
| S1_q21 | What is the highest completed education in the household? | Categorical | 0.0 |  |
| S1_q22 | What is the total gross income before taxes of the household? | Categorical | 0.0 |  |
| S1_q23 | Is someone usually at home during the day on weekdays? | Categorical | 0.0 |  |
| S1_q24.1 | In what life situation are the household residents? How many of the household's residents are ... In kindergarten, primary school | Numeric (integer) | 0.0 |  |
| S1_q24.2 | In what life situation are the household residents? How many of the household's residents are ... Student (high school, college, university) | Numeric (integer) | 0.0 |  |
| S1_q24.3 | In what life situation are the household residents? How many of the household's residents are ... In part-time job | Numeric (integer) | 0.0 |  |
| S1_q24.4 | In what life situation are the household residents? How many of the household's residents are ... In full-time job | Numeric (integer) | 0.0 |  |
| S1_q24.5 | In what life situation are the household residents? How many of the household's residents are ... Unemployed or not in education | Numeric (integer) | 0.0 |  |
| S1_q24.6 | In what life situation are the household residents? How many of the household's residents are ... Retired | Numeric (integer) | 0.0 |  |
| S1_q24.7 | In what life situation are the household residents? How many of the household's residents are ... Other | Numeric (integer) | 0.0 |  |
| S1_husstand | Which of the following alternatives describes your household? | Categorical | 0.0 |  |
| S2_Aq1_1 | Have there been any major changes in your household that may have affected your electricity consumption during February this year? No | Categorical | 0.0 |  |
| S2_Aq1_2 | Have there been any major changes in your household that may have affected your electricity consumption during February this year? Yes, bought an electric car | Categorical | 0.0 |  |
| S2_Aq1_3 | Have there been any major changes in your household that may have affected your electricity consumption during February this year? Yes, bought new equipment for room heating (e.g. heat pump or additional heaters) | Categorical | 0.0 |  |
| S2_Aq1_4 | Have there been any major changes in your household that may have affected your electricity consumption during February this year? Yes, have got a shared solution for heating or district heating | Categorical | 0.0 |  |
| S2_Aq1_5 | Have there been any major changes in your household that may have affected your electricity consumption during February this year? Yes, have got water based heating system | Categorical | 0.0 |  |
| S2_Aq1_6 | Have there been any major changes in your household that may have affected your electricity consumption during February this year? Yes, have insulated my home or made other improvements that reduce heat loss from the home | Categorical | 0.0 |  |
| S2_Aq1_7 | Have there been any major changes in your household that may have affected your electricity consumption during February this year? Yes, have installed solar cells | Categorical | 0.0 |  |
| S2_Aq1_8 | Have there been any major changes in your household that may have affected your electricity consumption during February this year? Yes, we were more or fewer residents than in January | Categorical | 0.0 |  |
| S2_Aq1_9 | Have there been any major changes in your household that may have affected your electricity consumption during February this year? Yes, was at home in February due to corona virus | Categorical | 0.0 |  |
| S2_Aq1_10 | Have there been any major changes in your household that may have affected your electricity consumption during February this year? Yes, other: | Categorical | 0.0 |  |
| S2_Aq2N1 | Imagine that you undertake measures to reduce your electricity consumption for 4 consecutive hours some days in winter, when it is cold outside and you are at home. What consequences do you think the following measures would have for you? Turn off heating in unused rooms | Categorical | 0.0 |  |
| S2_Aq2N2 | Imagine that you undertake measures to reduce your electricity consumption for 4 consecutive hours some days in winter, when it is cold outside and you are at home. What consequences do you think the following measures would have for you? Lower the indoor temperature by 2 degrees celsius | Categorical | 0.0 |  |
| S2_Aq2N3 | Imagine that you undertake measures to reduce your electricity consumption for 4 consecutive hours some days in winter, when it is cold outside and you are at home. What consequences do you think the following measures would have for you? Change time schedule on time-controlled thermostats | Categorical | 0.0 |  |
| S2_Aq2N4 | Imagine that you undertake measures to reduce your electricity consumption for 4 consecutive hours some days in winter, when it is cold outside and you are at home. What consequences do you think the following measures would have for you? Use wood stove instead of electric heating | Categorical | 0.0 |  |
| S2_Aq2N5 | Imagine that you undertake measures to reduce your electricity consumption for 4 consecutive hours some days in winter, when it is cold outside and you are at home. What consequences do you think the following measures would have for you? Shift electric car charging to other hours | Categorical | 0.0 |  |
| S2_Aq2N6 | Imagine that you undertake measures to reduce your electricity consumption for 4 consecutive hours some days in winter, when it is cold outside and you are at home. What consequences do you think the following measures would have for you? Charge your electric car more often elsewhere than at home | Categorical | 0.0 |  |
| S2_Aq2N7 | Imagine that you undertake measures to reduce your electricity consumption for 4 consecutive hours some days in winter, when it is cold outside and you are at home. What consequences do you think the following measures would have for you? Shift showering and bathing to other hours | Categorical | 0.0 |  |
| S2_Aq2N8 | Imagine that you undertake measures to reduce your electricity consumption for 4 consecutive hours some days in winter, when it is cold outside and you are at home. What consequences do you think the following measures would have for you? Shower shorter periods / take fewer baths | Categorical | 0.0 |  |
| S2_Aq3_1 | Could any of the following motivate you to reduce your electricity consumption for 4 consecutive hours some days in winter, when it is cold outside and you are at home? Lower electricity bill | Categorical | 0.0 |  |
| S2_Aq3_2 | Could any of the following motivate you to reduce your electricity consumption for 4 consecutive hours some days in winter, when it is cold outside and you are at home? Electricity-saving measures that are easy to do | Categorical | 0.0 |  |
| S2_Aq3_3 | Could any of the following motivate you to reduce your electricity consumption for 4 consecutive hours some days in winter, when it is cold outside and you are at home? Electricity-saving measures that happen automatically so that I don't have to think about it | Categorical | 0.0 |  |
| S2_Aq3_4 | Could any of the following motivate you to reduce your electricity consumption for 4 consecutive hours some days in winter, when it is cold outside and you are at home? Electricity-saving measures that do not affect the comfort at home | Categorical | 0.0 |  |
| S2_Aq3_5 | Could any of the following motivate you to reduce your electricity consumption for 4 consecutive hours some days in winter, when it is cold outside and you are at home? Test new technology to control electricity consumption | Categorical | 0.0 |  |
| S2_Aq3_6 | Could any of the following motivate you to reduce your electricity consumption for 4 consecutive hours some days in winter, when it is cold outside and you are at home? Less negative impact on nature and climate from electricity production and electricity grid | Categorical | 0.0 |  |
| S2_Aq3_7 | Could any of the following motivate you to reduce your electricity consumption for 4 consecutive hours some days in winter, when it is cold outside and you are at home? Reduce the need for electricity grid development of society | Categorical | 0.0 |  |
| S2_Aq3_8 | Could any of the following motivate you to reduce your electricity consumption for 4 consecutive hours some days in winter, when it is cold outside and you are at home? Other: | Categorical | 0.0 |  |
| S2_Aq3_9 | Could any of the following motivate you to reduce your electricity consumption for 4 consecutive hours some days in winter, when it is cold outside and you are at home? No one, do not want to or do not can change my electricity consumption | Categorical | 0.0 |  |
| S2_Aq4_1 | Why do you not want to reduce your electricity consumption? Have no ability to reduce electricity consumption | Categorical | 0.0 |  |
| S2_Aq4_2 | Why do you not want to reduce your electricity consumption? Do not know how I can reduce electricity consumption | Categorical | 0.0 |  |
| S2_Aq4_3 | Why do you not want to reduce your electricity consumption? Consequences are too large | Categorical | 0.0 |  |
| S2_Aq4_4 | Why do you not want to reduce your electricity consumption? Do not want to spend time on this | Categorical | 0.0 |  |
| S2_Aq4_5 | Why do you not want to reduce your electricity consumption? My electricity costs are not that high | Categorical | 0.0 |  |
| S2_Aq4_6 | Why do you not want to reduce your electricity consumption? Other: | Categorical | 0.0 |  |
| S2_Aq5N1 | If you were to change your electricity consumption pattern, how likely is it that you would do the following ...? Changed daily routines so that my electricity consumption is changed permanently | Categorical | 0.0 |  |
| S2_Aq5N2 | If you were to change your electricity consumption pattern, how likely is it that you would do the following ...? Invested in equipment so that the change in electricity consumption happens automatically so that I don't have to do anything | Categorical | 0.0 |  |
| S2_Aq5N3 | If you were to change your electricity consumption pattern, how likely is it that you would do the following ...? Changed the electricity consumption a few times a year after I had been notified in advance | Categorical | 0.0 |  |
| S2_Aq5N4 | If you were to change your electricity consumption pattern, how likely is it that you would do the following ...? Other measures | Categorical | 0.0 |  |
| S2_Aq6 | Approximately how large total electricity expenses (incl. all taxes, grid fee, etc.) had your household on average per month during the last year? | Categorical | 0.0 |  |
| S2_Aq7 | Approximately how much did your household pay per kWh of electricity (incl. all taxes, grid fee, etc.) on average during the last year? | Categorical | 0.0 |  |
| S2_Aq8 | How much money do you need to save in one day, to be interested in reducing your electricity consumption by 10% for 4 consecutive hours with high electricity prices on a winter day? | Categorical | 0.0 |  |
| S2_Aq9 | How much money do you need to save per month, to be interested in reducing your electricity consumption by 10% for 4 consecutive hours per day, 10 days in the winter months? | Categorical | 0.0 |  |
| S2_Aq10 | How much money do you need to save per month, to be interested in reducing your electricity consumption by 10% for 4 consecutive hours on all weekdays during the winter months? | Categorical | 0.0 |  |
| S2_Aq11 | How much money do you need to save per month if you could switch to a cheaper electricity supplier? | Categorical | 0.0 |  |
| S2_Aq12 | Imagine that you could get paid to reduce your electricity consumption. How much money do you need to earn per month, to be interested in reducing your electricity consumption by 10% for 4 consecutive hours per day, 10 days in the winter months? | Categorical | 0.0 |  |
| S2_Aq13 | How much money do you need to save per month on average in the next few years, in order to think about buying electricity-saving equipment that costs NOK 5,000? The equipment will reduce your electricity bill by automatically controlling parts of your consumption during the day without inconvenience to you. | Categorical | 0.0 |  |
| S2_Aq14 | Would you use a free information service that notifies you when the price of electricity the next day would be over a given level for a few hours? | Categorical | 0.0 |  |
| S2_Aq15 | How much higher has the electricity price to be compared to an average electricity price of 1 NOK/kWh so that you want to be notified? | Categorical | 0.0 |  |
| S2_Aq16 | We want to find out how information about electricity costs can best be communicated to households. Which of the following formulations / illustrations gives you the best opportunity to understand how much you can save at different times? | Categorical | 0.0 |  |
| S2_Aq17 | Your household participated in Statnett's price experiment in February and March 2020. We are interested in  how you experienced the experiment and have therefore some questions. Did you actively follow the price signals given during the experiment? | Categorical | 0.0 |  |
| S2_Aq18 | Did you undertake measures in your household to reduce or shift electricity consumption during hours with high prices? | Categorical | 0.0 |  |
| S2_Aq19_1 | What measures did you undertake? Turned off electric heating in unused rooms | Categorical | 0.0 |  |
| S2_Aq19_2 | What measures did you undertake? Lowered indoor temperature | Categorical | 0.0 |  |
| S2_Aq19_3 | What measures did you undertake? Changed schedule on time-controlled thermostats | Categorical | 0.0 |  |
| S2_Aq19_4 | What measures did you undertake? Used wood ovn rather instead of electric heating | Categorical | 0.0 |  |
| S2_Aq19_5 | What measures did you undertake? Shifted electric car charging to hours with lower electricity prices | Categorical | 0.0 |  |
| S2_Aq19_6 | What measures did you undertake? Charged my electric car more often elsewhere than at home | Categorical | 0.0 |  |
| S2_Aq19_7 | What measures did you undertake? Shifted showering and bathing to  hours with lower electricity prices | Categorical | 0.0 |  |
| S2_Aq19_8 | What measures did you undertake? Showered for shorter periods / took fewer baths | Categorical | 0.0 |  |
| S2_Aq19_9 | What measures did you undertake? Other: | Categorical | 0.0 |  |
| S2_Aq20_1 | Why did you not undertake such measures?  Did not have time to find out what measures I/we could undertake | Categorical | 0.0 |  |
| S2_Aq20_2 | Why did you not undertake such measures? Little time in everyday life made it difficult to undertake measures | Categorical | 0.0 |  |
| S2_Aq20_3 | Why did you not undertake such measures? Was not home | Categorical | 0.0 |  |
| S2_Aq20_4 | Why did you not undertake such measures? The disadvantages of possible measures would be too great | Categorical | 0.0 |  |
| S2_Aq20_5 | Why did you not undertake such measures? Difficult to understand what I/we could have done | Categorical | 0.0 |  |
| S2_Aq20_6 | Why did you not undertake such measures? The opportunity to earn money was too small | Categorical | 0.0 |  |
| S2_Aq20_7 | Why did you not undertake such measures? My electricity consumption is fine as it is | Categorical | 0.0 |  |
| S2_Aq20_8 | Why did you not undertake such measures? We disagreed / had different needs, and therefore did not undertake anything | Categorical | 0.0 |  |
| S2_Aq20_9 | Why did you not undertake such measures? The person who received the price signal is not the one who most often deals with tasks related to electricity use | Categorical | 0.0 |  |
| S2_Aq20_10 | Why did you not undertake such measures? Other: | Categorical | 0.0 |  |
| S2_Aq21_1 | Why did you not actively follow the price signals given during the experiment? Did not have time to check the prices | Categorical | 0.0 |  |
| S2_Aq21_2 | Why did you not actively follow the price signals given during the experiment? Was not home | Categorical | 0.0 |  |
| S2_Aq21_3 | Why did you not actively follow the price signals given during the experiment? Did not have time to undertake measures to react to the prices anyway | Categorical | 0.0 |  |
| S2_Aq21_4 | Why did you not actively follow the price signals given during the experiment? The disadvantages of possible measures would be too great | Categorical | 0.0 |  |
| S2_Aq21_5 | Why did you not actively follow the price signals given during the experiment? Difficult to understand what I/we could have done | Categorical | 0.0 |  |
| S2_Aq21_6 | Why did you not actively follow the price signals given during the experiment? The opportunity to earn money was too small | Categorical | 0.0 |  |
| S2_Aq21_7 | Why did you not actively follow the price signals given during the experiment? My electricity consumption is fine as it is | Categorical | 0.0 |  |
| S2_Aq21_8 | Why did you not actively follow the price signals given during the experiment? Other: | Categorical | 0.0 |  |
| S2_Aq22 | Do you want to meet researchers? Households that finish the interview receive a gift card of NOK 500. If it okay for you, would you like to be contacted by these researchers via the same email that was used for this survey to arrange an interview at your home? | Categorical | 0.0 |  |
| S3_QI1 | Sex | Categorical | 0.0 |  |
| S3_QI2 | Age | Numeric/free text (stored as text) | 0.0 |  |
| S3_QI5 | Are you responsible for paying the electricity bill? | Categorical | 0.0 |  |
| S3_QI6 | How many people, yourself included, usually lived in your household in the period January - March 2021? | Numeric (integer) | 0.0 |  |
| S3_QI7_1 | In what age group (s) are the household residents? How many of the household's residents are… 0-1 years | Numeric/free text (stored as text) | 0.0 |  |
| S3_QI7_2 | In what age group (s) are the household residents? How many of the household's residents are… 2-5 years | Numeric/free text (stored as text) | 0.0 |  |
| S3_QI7_3 | In what age group (s) are the household residents? How many of the household's residents are… 6-15 years | Numeric/free text (stored as text) | 0.0 |  |
| S3_QI7_4 | In what age group (s) are the household residents? How many of the household's residents are… 16-22 years | Numeric/free text (stored as text) | 0.0 |  |
| S3_QI7_5 | In what age group (s) are the household residents? How many of the household's residents are… 23-29 years | Numeric/free text (stored as text) | 0.0 |  |
| S3_QI7_6 | In what age group (s) are the household residents? How many of the household's residents are… 30-49 years | Numeric/free text (stored as text) | 0.0 |  |
| S3_QI7_7 | In what age group (s) are the household residents? How many of the household's residents are… 50-66 years | Numeric/free text (stored as text) | 0.0 |  |
| S3_QI7_8 | In what age group (s) are the household residents? How many of the household's residents are…67 years and older | Numeric/free text (stored as text) | 0.0 |  |
| S3_Q1 | What type of building do you live in? Is it a… | Categorical | 0.0 | ✓ |
| S3_Q2 | How large is the home in square meters? | Categorical | 0.0 | ✓ |
| S3_Q3 | Do you own the home? | Categorical | 0.0 |  |
| S3_Q4 | Do you have a rental unit in the home? | Categorical | 0.0 |  |
| S3_Q5 | Does the rental unit has a separate electricity meter? | Categorical | 0.0 |  |
| S3_Q6_1 | How is the home heated? Electric heaters (panel heaters, freestanding heaters, oil-filled radiators) | Categorical | 0.0 | ✓ |
| S3_Q6_2 | How is the home heated? Electric underfloor heating (heating cables, heating foil) | Categorical | 0.0 | ✓ |
| S3_Q6_3 | How is the home heated? Air-to-air or air-to-water heat pump | Categorical | 0.0 | ✓ |
| S3_Q6_4 | How is the home heated? Geothermal / rock heat | Categorical | 0.0 | ✓ |
| S3_Q6_5 | How is the home heated? Fireplace or wood stove | Categorical | 0.0 | ✓ |
| S3_Q6_6 | How is the home heated? Oil / paraffin / gas / bio oven | Categorical | 0.0 | ✓ |
| S3_Q6_7 | How is the home heated? District heating or other shared solution for heating in the building | Categorical | 0.0 | ✓ |
| S3_Q6_8 | How is the home heated? Waterborne heat that is heated with electricity in your own home | Categorical | 0.0 | ✓ |
| S3_Q6_9 | How is the home heated? Other type, enter: | Categorical | 0.0 |  |
| S3_Q6_10 | How is the home heated? Don't know | Categorical | 0.0 |  |
| S3_Q7 | How is the hot water heated in your home? | Categorical | 0.0 | ✓ |
| S3_Q8 | Do you have an electric car(s) in the household that is occasionally charged at home? | Categorical | 0.0 |  |
| S3_Q9 | How is the electric car(s) usually charged? | Categorical | 0.0 |  |
| S3_Q10 | Do you control the charging of the electric car(s) to avoid hours of high electricity prices? | Categorical | 0.0 |  |
| S3_Q11 | What type of electricity contract do you have? | Categorical | 0.0 |  |
| S3_Q12 | What is the highest completed education in the household? | Categorical | 0.0 |  |
| S3_Q13 | What is the total gross income before taxes of the household? | Categorical | 0.0 |  |
| S3_Q14 | On how many weekdays (Monday-Friday) was at least one person at home during the day (9 am - 4 pm) during an average working week in the period January - March 2021? | Categorical | 0.0 |  |
| S3_Q15 | Do you agree or disagree with the following statements? People who adjust their electricity consumption based on the price of electricity should be able to save on electricity costs. | Categorical | 0.0 |  |
| S3_Q16 | Do you usually follow actively your own electricity consumption? | Categorical | 0.0 |  |
| S3_Q17_1 | How do you get information about your electricity consumption? Electricity bill | Categorical | 0.0 |  |
| S3_Q17_2 | How do you get information about your electricity consumption? Directly from the electricity meter | Categorical | 0.0 |  |
| S3_Q17_3 | How do you get information about your electricity consumption? Website (electricity supplier, grid company, Elhub, etc.) | Categorical | 0.0 |  |
| S3_Q17_4 | How do you get information about your electricity consumption? App  (electricity supplier, grid company, etc.) | Categorical | 0.0 |  |
| S3_Q17_5 | How do you get information about your electricity consumption? Email or SMS | Categorical | 0.0 |  |
| S3_Q17_6 | How do you get information about your electricity consumption? Other: | Categorical | 0.0 |  |
| S3_Q18 | Do you follow actively how electricity prices vary from day to day and hour to hour? | Categorical | 0.0 |  |
| S3_Q19_1 | How do you get information about electricity prices? Electricity bill | Categorical | 0.0 |  |
| S3_Q19_2 | How do you get information about electricity prices? Media / news | Categorical | 0.0 |  |
| S3_Q19_3 | How do you get information about electricity prices? Website (electricity supplier, grid company, Nordpool, etc.) | Categorical | 0.0 |  |
| S3_Q19_4 | How do you get information about electricity prices? App (electricity supplier, grid company, Nordpool, etc.) | Categorical | 0.0 |  |
| S3_Q19_5 | How do you get information about electricity prices? Email or SMS | Categorical | 0.0 |  |
| S3_Q19_6 | How do you get information about electricity prices? From work | Categorical | 0.0 |  |
| S3_Q19_7 | How do you get information about electricity prices? Other: | Categorical | 0.0 |  |
| S3_Q19_8 | How do you get information about electricity prices? Don't know | Categorical | 0.0 |  |
| S3_Q20_1 | Could any of the following motivate you to reduce your electricity consumption in hours of high electricity prices, when it is cold outside and you are at home? Lower electricity bill | Categorical | 0.0 |  |
| S3_Q20_2 | Could any of the following motivate you to reduce your electricity consumption in hours of high electricity prices, when it is cold outside and you are at home? Electricity-saving measures that are easy to do manually | Categorical | 0.0 |  |
| S3_Q20_3 | Could any of the following motivate you to reduce your electricity consumption in hours of high electricity prices, when it is cold outside and you are at home? Electricity-saving measures that happen automatically so that I don't have to think about it | Categorical | 0.0 |  |
| S3_Q20_4 | Could any of the following motivate you to reduce your electricity consumption in hours of high electricity prices, when it is cold outside and you are at home? Electricity-saving measures that do not affect the comfort at home | Categorical | 0.0 |  |
| S3_Q20_5 | Could any of the following motivate you to reduce your electricity consumption in hours of high electricity prices, when it is cold outside and you are at home? Test new technology to control electricity consumption | Categorical | 0.0 |  |
| S3_Q20_6 | Could any of the following motivate you to reduce your electricity consumption in hours of high electricity prices, when it is cold outside and you are at home? Less negative impact on nature and climate from electricity production and electricity grid | Categorical | 0.0 |  |
| S3_Q20_7 | Could any of the following motivate you to reduce your electricity consumption in hours of high electricity prices, when it is cold outside and you are at home? Reduce the need for electricity grid development | Categorical | 0.0 |  |
| S3_Q20_8 | Could any of the following motivate you to reduce your electricity consumption in hours of high electricity prices, when it is cold outside and you are at home? If many others do | Categorical | 0.0 |  |
| S3_Q20_9 | Could any of the following motivate you to reduce your electricity consumption in hours of high electricity prices, when it is cold outside and you are at home? Other: | Categorical | 0.0 |  |
| S3_Q20_11 | Could any of the following motivate you to reduce your electricity consumption in hours of high electricity prices, when it is cold outside and you are at home? None, does not want or can not reduce electricity consumption | Categorical | 0.0 |  |
| S3_Q20_12 | Could any of the following motivate you to reduce your electricity consumption in hours of high electricity prices, when it is cold outside and you are at home? Don't know | Categorical | 0.0 |  |
| S3_Q21_1 | Why do you not want to reduce your electricity consumption? Have almost no ability to reduce electricity consumption | Categorical | 0.0 |  |
| S3_Q21_2 | Why do you not want to reduce your electricity consumption? Do not know how I can reduce electricity consumption | Categorical | 0.0 |  |
| S3_Q21_3 | Why do you not want to reduce your electricity consumption? Reduction in comfort and other negative consequences are too large | Categorical | 0.0 |  |
| S3_Q21_4 | Why do you not want to reduce your electricity consumption? Do not want to spend time on this | Categorical | 0.0 |  |
| S3_Q21_5 | Why do you not want to reduce your electricity consumption? My electricity costs are not that high | Categorical | 0.0 |  |
| S3_Q21_6 | Why do you not want to reduce your electricity consumption? Do not want to change my electricity consumption no matter how much I can save | Categorical | 0.0 |  |
| S3_Q21_7 | Why do you not want to reduce your electricity consumption? Other: | Categorical | 0.0 |  |
| S3_Q21_8 | Why do you not want to reduce your electricity consumption? Don't know | Categorical | 0.0 |  |
| S3_Q22 | Would you use a free information service that notifies you when the price of electricity the next day would be very high for a few hours? | Categorical | 0.0 |  |
| S3_Q23 | How much higher did the expected cost of electricity for the entire next day have to be for you to want to be notified? … Kroner higher compared to a normal winter day. | Categorical | 0.0 |  |
| S3_Q24_1 | Why do you not want to use such an information service? Get the information already through other channels | Categorical | 0.0 |  |
| S3_Q24_2 | Why do you not want to use such an information service? Do not want to spend time on this | Categorical | 0.0 |  |
| S3_Q24_3 | Why do you not want to use such an information service? My electricity costs are not that high | Categorical | 0.0 |  |
| S3_Q24_4 | Why do you not want to use such an information service? Other: | Categorical | 0.0 |  |
| S3_Q24_5 | Why do you not want to use such an information service? | Categorical | 0.0 |  |
| S3_Q25_a | Imagine that there is a high electricity price some weekdays (Monday - Friday) in winter. How much money do you have to save on the electricity bill to reduce electricity consumption a few hours in the middle of the day with a high electricity price… A few hours 1 weekday 1 winter month when the electricity price is high | Categorical | 0.0 |  |
| S3_Q25_b | Imagine that there is a high electricity price some weekdays (Monday - Friday) in winter. How much money do you have to save on the electricity bill to reduce electricity consumption a few hours in the middle of the day with a high electricity price… A few hours 5 weekdays 1 winter month when the electricity price is high | Categorical | 0.0 |  |
| S3_Q25_c | Imagine that there is a high electricity price some weekdays (Monday - Friday) in winter. How much money do you have to save on the electricity bill to reduce electricity consumption a few hours in the middle of the day with a high electricity price… A few hours all weekdays 1 winter month when the electricity price is high | Categorical | 0.0 |  |
| S3_Q26_a | Imagine that there is a high electricity price for 2, 4, or 8 consecutive hours one weekday (Monday - Friday) in winter. How much money do you have to save on the electricity bill to reduce electricity consumption during these hours in the middle of the day with a high electricity price… 2 consecutive hours 1 weekday 1 winter month when the electricity price is high | Categorical | 0.0 |  |
| S3_Q26_b | Imagine that there is a high electricity price for 2, 4, or 8 consecutive hours one weekday (Monday - Friday) in winter. How much money do you have to save on the electricity bill to reduce electricity consumption during these hours in the middle of the day with a high electricity price… 4 consecutive hours 1 weekday 1 winter month when the electricity price is high | Categorical | 0.0 |  |
| S3_Q26_c | Imagine that there is a high electricity price for 2, 4, or 8 consecutive hours one weekday (Monday - Friday) in winter. How much money do you have to save on the electricity bill to reduce electricity consumption during these hours in the middle of the day with a high electricity price… 8 consecutive hours 1 weekday 1 winter month when the electricity price is high | Categorical | 0.0 |  |
| S3_Q27 | How much money do you need to save on your electricity bill to reduce your electricity consumption with the following measures? Reduce indoor temperature by 3 degrees between kl. 16 and 20 on 1 weekday in the winter while you are at home | Categorical | 0.0 |  |
| S3_Q28 | How much money do you need to save on your electricity bill to reduce your electricity consumption with the following measures? Do not charge the electric car at home, so you have to stop 1 hour for charging on the next long car trip | Categorical | 0.0 |  |
| S3_Q29 | Imagine that you buy smart equipment that will reduce your electricity bill by automatically shifting parts of your consumption away from hours with high electricity prices, and you notice nothing. How much do you have to save per year to buy such smart equipment that costs NOK 5,000? | Categorical | 0.0 |  |
| S3_Q30 | Imagine you could reduce your electricity bill by reducing your electricity consumption during hours of high electricity prices in winter. If you could choose which of the following options would you prefer? | Categorical | 0.0 |  |
| S3_Q31 | Your household participated in Statnett's price experiment during the winter months. We are interested in  how you experienced the experiment and have therefore some questions. Did you actively follow the price signals given during the experiment? | Categorical | 0.0 |  |
| S3_Q32 | Did you undertake measures in your household to reduce or shift electricity consumption during hours with high prices? | Categorical | 0.0 |  |
| S3_Q33_1 | What measures did you undertake? Turned off electric heating as panel heaters in unused rooms | Categorical | 0.0 |  |
| S3_Q33_2 | What measures did you undertake? Lowered indoor temperature | Categorical | 0.0 |  |
| S3_Q33_3 | What measures did you undertake? Changed schedule on time-controlled thermostats for electric heating | Categorical | 0.0 |  |
| S3_Q33_4 | What measures did you undertake? Used wood stove instead of electric heating | Categorical | 0.0 |  |
| S3_Q33_5 | What measures did you undertake? Shifted the use of dishwasher or washing machine to other hours | Categorical | 0.0 |  |
| S3_Q33_6 | What measures did you undertake? Shifted the use of dryer to other hours | Categorical | 0.0 |  |
| S3_Q33_7 | What measures did you undertake? Shifted showering and bathing to other hours | Categorical | 0.0 |  |
| S3_Q33_8 | What measures did you undertake? Showered for shorter periods / took fewer baths | Categorical | 0.0 |  |
| S3_Q33_9 | What measures did you undertake? Shifted electric car charging to other hours | Categorical | 0.0 |  |
| S3_Q33_10 | What measures did you undertake? Charged my electric car more often elsewhere than at home | Categorical | 0.0 |  |
| S3_Q33_11 | What measures did you undertake? Shifted cooking to other hours | Categorical | 0.0 |  |
| S3_Q33_12 | What measures did you undertake? Turned off the electric water heater | Categorical | 0.0 |  |
| S3_Q33_13 | What measures did you undertake? Turned off lights or other small electrical devices | Categorical | 0.0 |  |
| S3_Q33_14 | What measures did you undertake? Purchased smart equipment for automatic electricity management | Categorical | 0.0 |  |
| S3_Q33_15 | What measures did you undertake? Other: | Categorical | 0.0 |  |
| S3_Q34 | You earned money during the price experiment thanks to your measures. Do you think it was worth undertaking the measures? | Categorical | 0.0 |  |
| S3_Q34_gevinst | Reward (Price group) | Numeric/free text (stored as text) | 0.0 |  |
| S3_Q35_1 | Why did you undertake the measures? Opportunity to save/earn money | Categorical | 0.0 |  |
| S3_Q35_2 | Why did you undertake the measures? Interested in seeing how well I/we could respond / motivated by competition | Categorical | 0.0 |  |
| S3_Q35_3 | Why did you undertake the measures? Felt it was expected when I/we first joined the project | Categorical | 0.0 |  |
| S3_Q35_4 | Why did you undertake the measures? Was interested in finding out how electricity consumption can be changed | Categorical | 0.0 |  |
| S3_Q35_5 | Why did you undertake the measures? Have automation in my home that made this easier | Categorical | 0.0 |  |
| S3_Q35_6 | Why did you undertake the measures? Was easy since I/we were reminded the day before | Categorical | 0.0 |  |
| S3_Q35_7 | Why did you undertake the measures? Have previous experience of reducing/shifting consumption based on the electricity price | Categorical | 0.0 |  |
| S3_Q35_8 | Why did you undertake the measures? Other: | Categorical | 0.0 |  |
| S3_Q36_1 | Why did you not undertake such measures?  Did not have time to find out what measures I/we could undertake | Categorical | 0.0 |  |
| S3_Q36_2 | Why did you not undertake such measures? Little time in everyday life made it difficult to undertake measures | Categorical | 0.0 |  |
| S3_Q36_3 | Why did you not undertake such measures? Was not home | Categorical | 0.0 |  |
| S3_Q36_4 | Why did you not undertake such measures? The disadvantages of possible measures would be too great | Categorical | 0.0 |  |
| S3_Q36_5 | Why did you not undertake such measures? Difficult to understand what I/we could have done | Categorical | 0.0 |  |
| S3_Q36_6 | Why did you not undertake such measures? The opportunity to earn money was too small | Categorical | 0.0 |  |
| S3_Q36_7 | Why did you not undertake such measures? My electricity consumption is fine as it is | Categorical | 0.0 |  |
| S3_Q36_8 | Why did you not undertake such measures? We disagreed / had different needs, and therefore did not undertake anything | Categorical | 0.0 |  |
| S3_Q36_9 | Why did you not undertake such measures? The person who received the price signal is not the one who most often deals with tasks related to electricity use | Categorical | 0.0 |  |
| S3_Q36_10 | Why did you not undertake such measures? Lack of confidence in the electricity supplier | Categorical | 0.0 |  |
| S3_Q36_11 | Why did you not undertake such measures? Other: | Categorical | 0.0 |  |
| S3_Q37_1 | Why did you not actively follow the price signals given during the experiment? Did not have time to check the prices | Categorical | 0.0 |  |
| S3_Q37_2 | Why did you not actively follow the price signals given during the experiment? The notifications came too often and I ignored them | Categorical | 0.0 |  |
| S3_Q37_3 | Why did you not actively follow the price signals given during the experiment? Was not home | Categorical | 0.0 |  |
| S3_Q37_4 | Why did you not actively follow the price signals given during the experiment? Did not have time to undertake measures to react to the prices anyway | Categorical | 0.0 |  |
| S3_Q37_5 | Why did you not actively follow the price signals given during the experiment? The disadvantages of possible measures would be too great | Categorical | 0.0 |  |
| S3_Q37_6 | Why did you not actively follow the price signals given during the experiment? Difficult to understand what I/we could have done | Categorical | 0.0 |  |
| S3_Q37_7 | Why did you not actively follow the price signals given during the experiment? The opportunity to earn money was too small | Categorical | 0.0 |  |
| S3_Q37_8 | Why did you not actively follow the price signals given during the experiment? My electricity consumption is fine as it is | Categorical | 0.0 |  |
| S3_Q37_9 | Why did you not actively follow the price signals given during the experiment? Other: | Categorical | 0.0 |  |
| S3_Q38 | Is it okay for you to be contacted by researchers from the University of Oslo and the Norwegian University of Science and Technology to conduct an in-depth interview with you about power consumption? Households that conduct interviews are given a gift card of NOK 500. | Categorical | 0.0 |  |