# SOURCE-Canada

**SOURCE-Canada (Simulation of Opioid Use, Response, Consequences, and Effects – Canada)** is a system dynamics simulation model designed to examine the evolution of the opioid crisis in Canada and evaluate the potential impacts of public health interventions.

Adapted from the U.S. SOURCE model, SOURCE-Canada incorporates Canadian-specific data, model structures, and parameters to simulate the number of people who use illegal opioids and/or prescription opioids not as prescribed (PWUIO-RxNP), opioid use disorder (OUD), treatment and recovery, and opioid-related overdose deaths. The model accounts for dynamic feedback mechanisms, including social influence and risk perception, and distinguishes between prescription opioids and heroin/illegal synthetic opioids.

The Canadian adaptation retains the core system dynamics framework while incorporating structural modifications, Canadian-specific data, and recalibrated parameters.

The original U.S. SOURCE model and its associated materials are available here:

🔗 **[SOURCE U.S. GitHub Repository](https://github.com/MJ-LAB-Harvard/SOURCE)**
---

## Repository Contents

This repository is intended to contain the **model files, result files, and analysis code** used in the study. It enables researchers to:

- Reproduce the model projections and strategy analyses presented in the manuscript and its supplementary materials.
- Explore alternative assumptions about the future, such as prescribing practices, treatment capacity, and overdose risk.
- Extend the modeling framework to investigate additional public health strategies and opioid-related outcomes.

---

## Publication

**Modeling the Opioid Crisis in Canada: Future Projections and the Impact of Intervention Strategies**

Hasgul, Z., Mahmoudi, H., Plouffe, R., Sadeghieh, T., Johnson, K., Graham, E., & Jalali, M.S.


The study uses SOURCE-Canada to project opioid-related outcomes through 2036 using historical Canadian data from **2009 to 2025**, the model generates projections through **2036** under three scenarios:

- **Base:** Continuation of historical trends and modeled conditions.
- **Optimistic:** More favorable future conditions related to prescribing, treatment capacity, and overdose risk.
- **Pessimistic:** Less favorable future conditions affecting opioid use and related outcomes.

The study also evaluates **twelve strategies**, individually and in combination, targeting opioid use initiation, prescribing practices, OUD development, recovery support, overdose harm reduction, and treatment engagement.

The main outcomes include:

- People who use illegal opioids and/or prescription opioids not as prescribed (PWUIO-RxNP).
- People with opioid use disorder (OUD).
- Opioid-related overdose deaths.

Outcomes are estimated separately for prescription opioids and heroin/illegal synthetic opioids, as well as for all opioids combined.

---



## Data Availability

The SOURCE-Canada model draws on Canadian national surveys, administrative data, public health surveillance, and additional sources. Details of the data sources and model parameterization are provided in the manuscript and Supplementary Information.

Key data sources include:

- **PWUIO-RxNP and OUD prevalence:** Canadian Community Health Survey (CCHS), Canadian Alcohol and Drug Survey (CADS), and Canadian Substance Use Survey (CSUS).
- **Overdose mortality:** Canadian Vital Statistics Death Database and Public Health Agency of Canada opioid and stimulant surveillance data.
- **Drug supply and fentanyl-related indicators:** Health Canada's Drug Analysis Service.
- **Prescribing and treatment-related inputs:** IQVIA\* and information from provincial and territorial sources.

The model uses historical data from **2009 to 2025** for calibration and input time series.

\*Researchers interested in accessing the IQVIA data should contact IQVIA directly at `researchdata@iqvia.com` to discuss applicable access and licensing requirements.

---


## Replication

### Software

| Tool | Used for |
|---|---|
| Vensim DSS (Ventana Systems) | the model and the `.cmd` command files (calibration, MCMC and sensitivity runs) |
| R | the `.Rmd` scripts (tables and figures) |

- R packages: `rmarkdown`, `knitr`, `data.table`, `dplyr`, `tidyr`, `tidyverse`, `purrr`, `readr`, `readxl`, `stringr`, `scales`, `ggplot2`, `patchwork`, `svglite`.
- Vensim DSS is needed to run the command files (calibration, MCMC and sensitivity runs).
- Run every `.cmd` file and knit every `.Rmd` from this folder.
- Approximate run times on our machine: Powell calibration a few hours, MCMC (2 million iterations) about 3 hours, each projection or strategy run (5,000 draws) 2–5 minutes.

### Before running

Create the Vensim data files (`inputtimeseries.vdfx`, `validationtimeseries.vdfx`, `monthlytimeseries.vdfx`, `YearSubs.vdfx`) in Vensim by importing each sheet of `Data imported into Vensim.xlsx` with the same name into a `.vdfx` file. The rows based on IQVIA data\* are blank in this file; the model runs only after these rows are filled in.

### Workflow

| Step | Vensim command file | Writes | R script | Article output (in `figures and tables/`) |
|---|---|---|---|---|
| 1. Calibration (Powell) | `Canada_main_full.cmd` | `Canada_main_full.out` | | |
| 2. Calibration (MCMC) | `Canada_main_MC.cmd` | `Canada_main_MC.out`, `Canada_main_MC_MCMC_sample.tab` | `MCMC sub sample_Canada.Rmd` → `Canada_main_MC_MCMC_sample_frac.tab` (5,000 draws) | |
| 3. Parameter estimates | | | `parameter estimates.Rmd` | `Table S5.csv` |
| 4. Input projections | | | `ProjEndVals.Rmd` (reads `Data imported into Vensim.xlsx`) | `Figure S2.svg`; `Table S1_projection end values.csv` (end values in Table S1 and in `ProjEndValsCA_*.cin`) |
| 5. Model fit | `Canada_projection_rsquared.cmd` | `squaredrun.csv` | `r squared.Rmd` | `Figure S3.svg`, `Table S4.csv` |
| 6. Projections | `Canada_projection_sensitivity.cmd` (with measurement noise) | `baserun.csv`, `optimisticrun.csv`, `pessimisticrun.csv` | `projection plot - Noise.Rmd` | `Figure 1.svg`, `Table S6.csv` |
| 7. Peer recovery strength | `PeerRecovery_check.cmd` | `PeerSIcheck.csv` (best fit, base scenario) and `BestFit_<strategy>20.csv` | | strength in `PeerRecovery{10,20,50}.cin` = −ln(0.9, 0.8, 0.5) / ln(SI on remission relative in 2029) |
| 8. Single strategies | `Canada_Interventions_Sensitivity_Noise{10,20,50}.cmd` | `Pol_Base_singles{XX}.csv`, `Pol_<strategy>_sens{XX}.csv` | `interventions plot_Noise{10,20,50}.Rmd` | `Figure 2.svg` (20%), `Figure S4.svg` (10%), `Figure S5.svg` (50%), each with `_2036 values.csv` |
| | | | `interventions_IO Rx separation.Rmd` (20%) | `Table S7.csv` |
| 9. Strategy combinations | `Canada_Interventions_Sensitivity_Package_Noise{10,20,50}.cmd` | `Pol_Base_packages{XX}.csv`, `<Use/OUD/ODD/Top3/All>Package{XX}.csv` | `interventions plot_combined{10,20,50}.Rmd` | `Figure 3.svg` (20%), `Figure S6.svg` (10%), `Figure S7.svg` (50%), each with `_2036 values.csv` |

- **Steps 1–2 are optional.** Their outputs (`Canada_main_full.out`, `Canada_main_MC.out`, `Canada_main_MC_MCMC_sample_frac.tab`) are included, so steps 3–9 can be run directly. `Canada_main_full.cmd` starts from `Canada_main_MC.out` and then reads `MMTNoInitCorrection.cin` and `BoundsStart.cin`.
- **Exact reproduction:** use the provided `Canada_main_MC_MCMC_sample_frac.tab`. `MCMC sub sample_Canada.Rmd` selects the same 5,000 draws (`set.seed(1)`) only from the same `Canada_main_MC_MCMC_sample.tab`.
- **Strategy combinations** are the top three single strategies (20%) for each outcome in 2036 (the same three are obtained with cumulative 2026–2036 effects): use (DivRxInit, HInit, RxRate), OUD (DevOUD, ReturntoOUD, PeerRec), overdose deaths (FentODRisk, NxKits, ODwitnessed); Top3 is the best strategy for each outcome (RxRate, ReturntoOUD, FentODRisk); All combines the twelve.
- **Where the R scripts look:** the command files write their CSVs to this folder. The R scripts look in `results/` first and then in this folder, so the files can stay where Vensim writes them or be moved to `results/`.
- The R scripts create the `.svg` figures. The values behind each figure are in `results/` and in the `_2036 values.csv` files.
- Figure S1 (model structure) and Tables S2–S3 are not produced by code. Table S1 is written by hand; its end values come from `ProjEndVals.Rmd`.

### Main files

- `SOURCE_CA.mdl`: the SOURCE-Canada Vensim model.
- **Model inputs:**
  - `Data imported into Vensim.xlsx`: input and calibration data and their sources, used to create the `.vdfx` data files (see Before running).
  - `Data Calculations.xlsx`: data processing. Its "US vs Canada changes" tab lists the conceptual changes from the US SOURCE model.
  - `Plot data with error bars.xlsx`: historical estimates with error bars shown in Figure 1.
- **Calibration settings:**
  - `payoff_SOURCE_CA.vpd`: payoff definition.
  - `optcontrol_SOURCE_CA.voc` and `optcontrol_SOURCE_CA_MC.voc`: calibrated parameters and their ranges, for Powell and MCMC.
  - `CalWts_SOURCE_CA.cin`: calibration weights.
  - `BoundsStart.cin`: parameters fixed during the calibration (perceived-risk effects on heroin quitting, fixed at the US value) and a start value; `MMTNoInitCorrection.cin`: no initial-stock correction for the methadone stocks (methadone data start in 2015).
  - `savelist_*_SOURCE_CA.lst`: variables saved by each run.
  - `sensitivity_SOURCE_CA.vsc`: sensitivity runs over the 5,000 posterior draws.
- **Scenario and strategy settings:**
  - `ProjEndValsCA_{base,optimistic,pessimistic}.cin`: projection end values for the three scenarios.
  - `Data2024.cin` and `Data2024_noise.cin`: data period settings.
  - `Noise2024.cin`: measurement noise from 2024 (series-specific standard deviations) for the projections with prediction intervals.
  - `<Strategy>{10,20,50}.cin`: the twelve strategies at 10/20/50% effect sizes.
  - `Reset.cin`: resets all strategy levers.
  - `PeerRecovery{10,20,50}.cin`: peer recovery strengths (see step 7).
- **Results:** `results/` holds summaries of the Vensim runs, with the values plotted in the article's figures (`projection_summary.csv` for Figure 1 and Table S6; `interventions_change_summary_{10,20,50}.csv`, `interventions_by_substance_2036_20.csv` and `interventions_packages_change_summary_{10,20,50}.csv` for Figures 2, 3 and S4–S7 and Table S7).

---


## Acknowledgements

This work was funded by the **Public Health Agency of Canada (PHAC)**, which provided data, subject matter expertise, and input into study design and interpretation.

Model development and analyses were conducted by the Mass General Brigham research team.
