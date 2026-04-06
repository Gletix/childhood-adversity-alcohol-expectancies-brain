# Early Life Adversity, Brain Structure, and Alcohol Expectancies: Analysis Code

This repository contains the R analysis code for the PhD thesis:

> **Investigating the role of structural brain changes in influencing alcohol expectancies in alcohol-naïve adolescents with and without early life adversities**
> Dhatsayini Rattambige | Australian Catholic University, Institute of Child Protection Studies
> Submitted April,2026

---

## Overview

This code supports the analysis examining whether early life adversity predicts alcohol expectancy formation in alcohol-naive adolescents, and whether structural brain changes mediate this relationship, using data from the **Adolescent Brain Cognitive Development (ABCD) Study**.

The analyses include:

- Construction of ELA+ adversity scores at baseline
- Processing of structural MRI brain volume data from T1 to T3
- Scoring of global alcohol expectancy subscales at T4
- Assembly of control variables
- Association testing (Spearman, point-biserial, phi coefficients)
- Mediation and moderation models using SEM

---

## Repository structure

| Script | Description |
|--------|-------------|
| `01_bs_setup.Rmd` | Constructs ELA+ adversity scores at baseline from ABCD items |
| `02_covariates.Rmd` | Extracts and processes control variables (age, sex, race/ethnicity, site, prenatal exposure, SES, T2 expectancies) |
| `03_smri.Rmd` | Calculates annualised percentage change in brain volumes from T1 to T3; includes imaging quality checks |
| `04_expectancies.Rmd` | Scores global alcohol expectancy subscales at T4 in alcohol-naive participants |
| `05_analysis.Rmd` | Creates the final analytic sample, produces the demographic table, and runs association tests |
| `06_med_mod.Rmd` | Runs mediation and moderation SEM models as preregistered on OSF |

Scripts should be run **in order** (01 through 06). Each script saves a processed CSV file that the next script depends on.

---

## Data access

The ABCD Study data are not included in this repository due to participant confidentiality agreements.

Researchers wishing to replicate or extend these analyses can apply for data access through the NIMH Data Archive:
- Website: [https://nda.nih.gov/abcd](https://nda.nih.gov/abcd)

**Note:** Before running any script, update the `core_path` and `brain_path` variables at the top of each file to point to your local ABCD data folder.

---

## Software and packages

All analyses were conducted in **R** using R Markdown (.Rmd) files. The following packages are required:

| Package | Purpose |
|---------|---------|
| `tidyverse` | Data wrangling and visualisation |
| `readr` | Reading CSV files |
| `dplyr` | Data manipulation |
| `haven` | Reading SPSS files |
| `lavaan` | Structural equation modelling |
| `psych` | Reliability analysis (Cronbach's alpha) |
| `Hmisc` | Correlation statistics |
| `knitr`, `kableExtra` | Table formatting and HTML export |
| `ggplot2` | Visualisation |
| `corrplot` | Correlation matrix plots |
| `interactions` | Interaction plots for moderation models |
| `broom` | Tidying model output |

All packages can be installed from CRAN using `install.packages()`.

---

## Variable reference

| Variable | Description |
|----------|-------------|
| `src_subject_id` | Participant ID (ABCD Study identifier) |
| `ela_plus` | ELA+ composite adversity score (count of adversity types, 0-13) |
| `adversity_category` | Categorical adversity (0 = none, 1 = single type, 2 = multiple types) |
| `CM_physical_abuse` | Physical abuse (binary) |
| `CM_sexual_abuse` | Sexual abuse (binary) |
| `CM_emotional_abuse` | Emotional abuse (binary) |
| `CM_physical_neglect` | Physical neglect (binary) |
| `CM_emotional_neglect` | Emotional neglect (binary) |
| `CM_divorce` | Parental divorce or separation (binary) |
| `CM_domestic_violence` | Domestic violence exposure (binary) |
| `CM_parental_mental_illness` | Parental mental illness (binary) |
| `CM_parental_incarceration` | Parental incarceration (binary) |
| `CM_parental_substance_use` | Parental substance use (binary) |
| `CM_community_violence` | Community violence exposure (binary) |
| `CM_safety_concerns` | Safety concerns (binary) |
| `CM_resource_scarcity` | Resource scarcity (binary) |
| `smri_vol_cdk_*_bilateral_annualized_pct_change` | Annualised percentage change in brain region volume from T1 to T3 |
| `global_positive_expectancy` | Global positive alcohol expectancies at T4 (mean of 4 items, scale 1-5) |
| `global_negative_expectancy` | Global negative alcohol expectancies at T4 (mean of 3 items, scale 1-5) |
| `age_t4_years` | Age at T4 in years |
| `sex` | Sex (Male / Female / Other) |
| `race_ethnicity` | Race/ethnicity (White / Black / Hispanic / Asian / Other/Mixed) |
| `site_id` | Data collection site (random effect) |
| `family_id` | Family ID for siblings (random effect) |
| `prenatal_substance` | Any prenatal substance exposure (binary) |
| `income_numeric` | Household income (ordinal, 1-10) |

---

## Contact

For questions about this code, please contact:

**Dhatsayini Rattambige**
Institute of Child Protection Studies, Australian Catholic University
dhatsayini.rattambige@acu.edu.au

---

## Citation

If you use or adapt this code, please cite the associated thesis:

> Dhatsayini Rattambige (2026). *Investigating the role of structural brain changes in influencing alcohol expectancies in alcohol-naïve adolescents with and without early life adversities*. Doctoral thesis, Australian Catholic University.
