<p align="center"><img src="images/Team_Omega_Logo.png" alt="Team Omega logo" width="110"></p>

# Norwegian Heating - It's Electric!
### Customers as routine Creatures-of-Habit or as Homo Economicus - driven by rational self-interest

Merrimack College DSE6311 Data Science Capstone, Fall-2 2026 - **Team Omega**

Anthony Ruoti, Benjamin Niemi, Martin Omasta, Jayarao Chejarla (roles rotate each sprint)

---

## Section 1: Background

Team Omega investigates how residential electricity customers in Norway respond to experimental hourly pricing signals during winter peak periods, and whether household attributes, thermal conditions, and prior consumption patterns can predict demand flexibility. Our guiding question is:

> Which households shift electricity use in response to variable pricing, and can we predict their flexibility?

We frame households in three behavioral types: **The Optimizers** (Homo Economicus), who are highly responsive and excel at rapid load shifting; **The Inelastic** (Creatures-of-Habit), who have a fairly flat response to price signals; and **The Constrained**, who are willing but may be physically unable to shift because of poor insulation, irregular habitation of the dwelling, or busy lives.

- **Stakeholder:** Statnett SF, the state-owned Norwegian transmission system operator, which initiated, benefited from, and financed the study. Because Statnett manages real-time grid balance, Team Omega models flexibility at the hourly level to capture true morning and evening peak hours and to separate load shedding from load shifting and rebound.
- **Flexibility Performance Index (FPI):** the regression target, measuring relative demand deviation from an expected baseline, `FPI = (E_base - E_actual) / (E_base + ε)`. The baseline is the same household's mean demand at the same hour over the 10 most recent eligible non-experiment weekdays. Positive FPI indicates curtailment and negative FPI indicates higher-than-baseline use or rebound.
- **High_Flexibility_Flag:** the secondary classification target, set when FPI is greater than 5%.
- **Success criteria:** lower RMSE/MAE than a naive mean baseline, Spearman ρ > 0.45 on held-out data, and ROC-AUC > 0.75 for the classifier, with SHAP used to explain which features drive flexibility.

## Section 2: Data

The primary source is the iFlex dynamic pricing dataset: hourly smart-meter consumption, experimental price signals, regional temperatures, participant metadata, and three survey waves ([Zenodo, doi:10.5281/zenodo.8248802](https://doi.org/10.5281/zenodo.8248802); provided through the [Capstone Project Bank](https://github.com/ksgeist/dse6311_capstone/tree/main/Capstone_Project_Bank/Electricity_Pricing)). We supplement it with daily NOK to USD exchange rates, used only for reporting, and clear-sky hourly solar photon flux for the 10 iFlex municipalities, calculated with pvlib.

- **Phase 2 only:** Phase 1 was cut short by COVID-19 lockdowns, so the two winters are not interchangeable. Team Omega uses Phase 2 (16 Dec 2020 to 25 Mar 2021).
- **Weekdays only:** price experiments ran only on weekdays, so weekend rows (27.62%) are filtered out, leaving 8,815,625 rows.
- **Structural missingness:** about 88% of price fields are NULL because they mark non-experiment hours, not lost data. They are used to identify baseline hours rather than imputed.
- **Modeling table:** 1,450,947 household-experiment-hour observations (`df_fpi_hourly_experiment`).

Because the combined data holds about 13.5 million rows and more than 340 columns, we use polars with ZSTD-compressed Parquet instead of pandas and CSV. A full data dictionary is in `Data/Team_Omega_Data_Dictionary.xlsx`.

## Section 3: Repository Structure

| Folder | Contents |
|---|---|
| `Data/` | Raw and processed Parquet files, KNIME workflows (`.knwf`), R confirmation scripts, survey results, and the source papers |
| `Data/preprocessed_eda/` | Outputs of notebook 03: grouped 80/20 split, 5-fold indices, fitted preprocessors, and `manifest.json` |
| `notebooks/` | Analysis notebooks (see Section 4) |
| `Deliverables/` | Project Charter and sprint reports |
| `images/` | Team logo and report figures |
| `Reference/` | Literature and the solar photon flux module (`solar_photon_flux.py`) |
| `Archive/` | Superseded notebook versions |


Notes on Cloning the Team Omega Repository: <br>
A. Due to deep folder nesting ensure you're in your target parent directory folder and run:
    git config --global core.longpaths true <br>
B. The Team Omega repository utilizes the Large File System LFS component due to models > 100MB. in the parent directory folder run:
    git lfs install <br>
C. Due to the large size of the repository >7GB, allot upwards of 20 minutes time to initiate
    https://github.com/MartinOmasta/team_omega.git <br>

## Section 4: Notebooks and Reproducibility

Run the notebooks from inside `notebooks/`; they load data from `../Data/`.  <br>
Note: If there are no Folders with a JSON 'manifest' in `../Data/`, then Notebook 03 must run before 04 and 06. <br>
Step A. If you wish to begin with 03_preprocessing_and_leakage_prevention_hourly_24_demand_24_fpi_no_extreme_fpi_(track3) for data exploration,
        there are directions in cell 1. You can ablate rows with EXTREME_FPI_THRESHOLD_TO_REMOVE, or explore the output of Team Omega EDA. <br>
Step B. You can, however, jump right to running 06_model_tuning_hourly_24_demand_24_fpi_no_extreme_fpi_(track3), 
        assuming your Environment has the requisite packages. Inspect the 'data_dir' variable in cell 2 and ensure that a matching directory exists in the `../Data/` folder. <br>
Step C. Choose an Avenue - either unsupervised or linear vs tree based scoping. Edit cell starting "07. Optuna-Tuned Model Comparison" 
        CONSTANTS for type of model TUNED_MODELS = ["linear", "rf", "xgb", "nori", "mlp"], number of trials, specific folds, 
        Learning Curves on/off, SHAP on/off, total rows to train or inspect, plus more tunable items. <br>
Step D. Outputs include tables, charts, and printed information. Cell starting "07. Optuna-Tuned Model Comparison" output shows all
        of the training evaluation metrics. Cell starting "09. Evaluate saved models on the untouched 20% hold-out set" shows all 
        hold-out test set metrics. <br>

1. `01_exploratory_data_analysis.ipynb`: initial EDA across the 11 source files.
2. `solar_photon_flux_notebook.ipynb`: builds the hourly solar photon flux table and joins it to the hourly data.
3. `03_preprocessing_and_leakage_prevention_{with various postfix}.ipynb`: Phase 2 and weekday filtering, baseline and FPI construction, household-grouped train/test split (GroupShuffleSplit) and 5-fold GroupKFold cross-validation, and preprocessors for each model family.
4. `04_exploratory_data_analysis.ipynb`: unsupervised models (K-Means, PCA) and baseline models (linear, Random Forest, XGBoost) with SHAP.
5. `06_model_tuning.ipynb_{with various postfix}`: Optuna tuning of Random Forest, XGBoost, MLP, and Nori, with variants that add survey answers.

In notebooks 04 and 06, edit only the Control Panel cell (`AVENUE`, `FOLD`, `SAMPLE_ROWS`) and run top to bottom. Notebooks with a letter prefix (such as `a3` or `c6`) are alternate runs of the same step. Utilizing VS Code any utilizing the "Notebook Cell Skip" Extension will automatically place our intended cell skips to allow for one-click running of each notebook in turn. You must ensure that the output directory of the 03_preprocessing notebook match the input directory for the 06_model_tuning notebook. The _{with various postfix} match between those two notebooks for visual simplicity.

**Environment:** Python 3.10+ with `polars`, `pandas`, `numpy`, `scikit-learn`, `xgboost`, `optuna`, `shap`, `pvlib`, `matplotlib`, `seaborn`, `joblib`, and `pyarrow` (optional: `torch`, `synthefy-nori`). R is used for redundant confirmation checks, and the free KNIME Analytics Platform opens the data wrangling workflows. `synthefy-nori` must be installed with pip

## Section 5: Deliverables

- `Deliverables/01_Capstone_Project_Charter.pdf`: Project Charter (Sprint 1)
- `Deliverables/03_Preprocessing_and_Leakage_Prevention_Report.pdf`: Preprocessing & Leakage Prevention Report
- `Deliverables/04_EDA_Unsupervised_and_Baseline_Models_Report.pdf`: EDA, Unsupervised & Baseline Models Report
- `Data/Team Omega Baseline and FPI investigation.pdf`: Baseline and FPI investigation

## License and Works Cited

Team Omega's work is released under CC0 1.0 Universal (see `LICENSE`). The iFlex dataset and article are published under CC BY 4.0.

- M. Hofmann and T. Siebenbrunner, "A rich dataset of hourly residential electricity consumption data and survey answers from the iFlex dynamic pricing experiment," *Data Brief*, vol. 50, p. 109571, Oct. 2023, doi: 10.1016/j.dib.2023.109571.
