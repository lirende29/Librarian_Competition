# Librarian_Competition

[![License CC BY 4.0](httpsimg.shields.iobadgeLicense-CC%20BY%204.0-lightgrey.svg)](httpscreativecommons.orglicensesby4.0)

## Overview

This repository contains the data and analysis scripts supporting the following manuscript

 Li, R. D., Feng, S. M., & Xu, X. Y. (2026). Fostering effective human-AI interactions How librarian-mediated AI literacy shapes instruction and undergraduate mathematical modelling. Journal of Computer Assisted Learning.

The study followed 60 undergraduate mathematical modelling teams (180 students) across four annual cycles (2023–2026) of an internal 72-hour mock contest at a research-intensive university. Data sources include librarian consultation logs, workshop attendance records, AI literacy surveys, AI interaction logs, verification event records, and expert-rated submission scores.

Institutional ethics approval was granted under Protocol 24SKPY04 (15 January 2024). All participants provided informed consent. Full team-level records are not publicly available to protect participant privacy; de-identified aggregate data are provided here. Requests for additional data should be directed to the corresponding author and are subject to a data-use agreement consistent with the ethics approval.

---

## Repository Structure

```
Librarian_Competition
├── README.md                   # This file
├── LICENSE                     # CC BY 4.0
├── data
│   ├── team_level_data.csv     # Main analytic dataset (60 teams)
│   ├── weekly_practice.csv     # Weekly efficiency scores (weeks 1–12)
│   ├── cohort_baseline.csv     # Baseline characteristics by workshop cohort
│   └── codebook.md             # Variable definitions, units, and coding rules
├── scripts
│   ├── 01_descriptives.R       # Descriptive statistics and Table 2
│   ├── 02_regression.R         # Main and sensitivity regressions (Table 3)
│   ├── 03_cohort_comparison.R  # Workshop cohort comparisons (Figure 3)
│   ├── 04_replicator.R         # Replicator dynamics simulation (Table 1)
│   ├── 05_utility_model.R      # Stylized utility model and threshold (Figure 2)
│   └── 06_figures.R            # All manuscript figures (Figures 1–4)
└── output
    ├── figures                # Exported figures (PDF and PNG)
    └── tables                 # Exported regression tables
```

---

## Data Files

### `datateam_level_data.csv`

Main analytic dataset. Each row represents one team (N = 60).

 Variable  Type  Description 
---------
 `team_id`  string  Anonymous team identifier (T001–T060) 
 `cycle`  integer  Contest cycle (2023, 2024, 2025, 2026) 
 `major_math`  numeric  Proportion of team members studying mathematics (0–1) 
 `major_cs`  numeric  Proportion studying computer science (0–1) 
 `major_eng`  numeric  Proportion studying engineering (0–1) 
 `mean_age`  numeric  Mean age of team members (years) 
 `prior_experience`  numeric  Mean number of prior modelling courses or contests per member 
 `prior_gpa`  numeric  Mean prior academic performance (standardised, M = 0, SD = 1) 
 `baseline_ai_literacy`  numeric  Mean week-0 AI literacy survey score (1–5) 
 `consult_hours`  numeric  Mean pre-contest librarian consultation hours per member (excluding workshop time) 
 `workshops_attended`  numeric  Mean number of workshops completed per member (0–4) 
 `survey_w12`  numeric  Mean week-12 AI literacy survey score (1–5) 
 `engagement_E`  numeric  Composite engagement index (0–1); see codebook for formula 
 `engagement_Eexp`  numeric  Exposure-only engagement index (0–1); see codebook for formula 
 `workshop_cohort`  string  Workshop schedule assignment `none`, `compressed`, `sustained` 
 `eta_contest`  numeric  Contest-phase AI efficiency score; may be negative 
 `eta_practice_w12`  numeric  Week-12 practice AI efficiency score; may be negative 
 `halluc_rate`  numeric  Proportion of submitted references rated unverifiable (0–1) 
 `verif_events`  integer  Total recorded verification events during 72-hour contest 
 `prompt_iterations`  numeric  Mean prompt iterations to reach usable output 
 `submission_quality`  numeric  Expert-rated submission quality (0–100) 
 `ai_task_coverage`  numeric  Proportion of 15 member-task combinations with recorded AI use (0–1) 

### `dataweekly_practice.csv`

Weekly efficiency scores for all teams across 12 practice exercises.

 Variable  Type  Description 
---------
 `team_id`  string  Anonymous team identifier 
 `week`  integer  Practice week (1–12) 
 `eta_practice`  numeric  AI efficiency score for that week's exercise; may be negative 
 `threshold_crossed`  integer  1 if eta_practice = 0.60 in this week, 0 otherwise 

### `datacohort_baseline.csv`

Baseline characteristics aggregated by workshop cohort. Used to produce Table A1 in the manuscript supplementary materials.

 Variable  Type  Description 
---------
 `cohort`  string  `none`, `compressed`, or `sustained` 
 `n_teams`  integer  Number of teams in cohort 
 `mean_major_math`  numeric  Mean proportion of mathematics-major members 
 `mean_major_cs`  numeric  Mean proportion of computer-science-major members 
 `mean_major_eng`  numeric  Mean proportion of engineering-major members 
 `mean_age`  numeric  Mean age across cohort 
 `mean_prior_experience`  numeric  Mean prior modelling experience 
 `mean_prior_gpa`  numeric  Mean prior academic performance (standardised) 
 `mean_baseline_ai_literacy`  numeric  Mean week-0 AI literacy survey score 

---

## Codebook

Full variable definitions, units, coding rules, and notes on missing data are provided in `datacodebook.md`. Key points are summarised below.

Engagement index formula

$$E_i = 0.4 frac{C_i}{C_{max}} + 0.3 frac{W_i}{4} + 0.3 frac{S_i - 1}{4}$$

where $C_i$ is mean pre-contest consultation hours, $C_{max}$ is the maximum $C_i$ across all 60 teams, $W_i$ is mean workshops attended (0–4), and $S_i$ is mean week-12 survey score (1–5).

Exposure-only index formula

$$E_i^{text{exposure}} = frac{4}{7} frac{C_i}{C_{max}} + frac{3}{7} frac{W_i}{4}$$

Efficiency formula

$$eta = 0.5 frac{text{usable outputs}}{text{total queries}} + 0.5 frac{T_{i0} - T_{iAI}}{T_{i0}}$$

Usable outputs are those rated at least 3 on a five-point rubric by domain experts. $T_{i0}$ is the no-AI baseline time derived from the June 2023 pilot study (N = 30 students). $T_{iAI}$ includes review, verification, correction, and integration time. Negative values occur when AI-assisted work takes longer than the baseline and are retained without truncation.

Citation hallucination rate

Proportion of references in a team's submitted bibliography that three domain experts could not verify against bibliographic databases. Denominator is the total number of references submitted by that team (range 8–31). Quartile-level percentages in Table 2 are unweighted means of team-level rates and are reported as descriptive summaries only.

Verification events

Any logged instance in which a team member checked an AI output against an external source, a test, or a person, confirmed by two coders. Recorded events understate actual checking behaviour; teams differed in willingness and ability to log verification actions.

Missing data

Missing records are neither coded as zero nor imputed. Teams with missing values on any covariate are excluded from adjusted regression models. The number of complete cases for each model is reported in the analysis scripts.

---

## Analysis Scripts

All scripts are written in R (version 4.4.1). Required packages are listed at the top of each script. The full session information is saved in `outputsession_info.txt`.

 Script  Purpose  Manuscript output 
---------
 `01_descriptives.R`  Summary statistics, quartile descriptives  Table 2 
 `02_regression.R`  OLS with robust SE, sensitivity analyses  Table 3 
 `03_cohort_comparison.R`  Cohort means, t-tests, effect sizes, baseline Table A1  Figure 3, Table A1 
 `04_replicator.R`  Forward Euler replicator dynamics simulation  Table 1 
 `05_utility_model.R`  Utility maximisation, threshold derivation  Figure 2 
 `06_figures.R`  All manuscript figures  Figures 1–4 

To reproduce all results, run scripts in numbered order from the repository root directory

```r
source(scripts01_descriptives.R)
source(scripts02_regression.R)
source(scripts03_cohort_comparison.R)
source(scripts04_replicator.R)
source(scripts05_utility_model.R)
source(scripts06_figures.R)
```

---

## Software and Computational Environment

- R version 4.4.1 (2024-06-14)
- Key packages `tidyverse` 2.0.0, `sandwich` 3.1-0, `lmtest` 0.9-40, `ggplot2` 3.5.1, `irr` 0.84.1, `deSolve` 1.40
- Operating system tested on macOS 14.5 and Windows 11
- Full session information `outputsession_info.txt`

---

## FAIR Principles Compliance

This repository is designed to meet the FAIR data principles (httpswww.gofair.foundationfair-principles)

- Findable The repository is publicly accessible at httpsgithub.comlirende29Librarian_Competition and linked from the published manuscript.
- Accessible De-identified aggregate data are openly available under CC BY 4.0. Full team-level records are available on reasonable request subject to a data-use agreement (Protocol 24SKPY04).
- Interoperable Data are stored in plain-text CSV format with a full codebook. Analysis scripts use open-source software (R).
- Reusable A codebook describes all variables, units, and coding conventions. A license (CC BY 4.0) specifies permitted reuse. Provenance of all parameter values is documented in the manuscript and in script comments.

---

## Citation

When using these data or scripts, please cite

 Li, R. D., Feng, S. M., & Xu, X. Y. (2026). Fostering effective human-AI interactions How librarian-mediated AI literacy shapes instruction and undergraduate mathematical modelling. Journal of Computer Assisted Learning.

---

## License

This repository is licensed under the Creative Commons Attribution 4.0 International License (CC BY 4.0). See the `LICENSE` file for full terms. You are free to share and adapt the material for any purpose, provided appropriate credit is given, a link to the license is provided, and any changes are indicated.

---

## Contact

For questions about the data, analysis scripts, or data-use agreement, please contact the corresponding author via the journal's manuscript management system or through the institutional repository contact listed in the published article.
