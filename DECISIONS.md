# IAS – Project context and decision log

*Artificial Intelligence and Society 2026/2027 · Individual project · Lecturer: Miriam Seoane Santos*

*Last updated: 24/12/2026*

## 1. Current status

- **Proposal approved** by the lecturer (“YES” in the shared sheet).
- **Lecturer's condition:** do not mix “real” and “generated” missing data. They become two separate analyses (section 3).
- **Data exploration completed** (`01_survey_exploration.ipynb`).
- **Reference gap notebook written** (`02_reference_gap.ipynb`); with observations on its outputs.
- **Analysis 1 written** (`03_missing_real.ipynb`); with observations and conclusions.
- **Analysis 2 run** (`04_simulation.ipynb`), main setting and robustness checks.
- **Pending:** sensitivity of analysis 2 with the 1,000,000 USD limit; report.
- **Deadline:** 5 January. No extensions; submissions up to 4 days late are penalised 7.5% per day.
- **Deliverables:** report (max. 6 pages, references included, appendices do not count, ACM template) and reproducible experiments (zip on Moodle or GitHub repository with a README).

## 2. Topic and question

**Title:** Who Doesn’t Tell Their Salary? How Missing Pay Data and Imputation Shape the Measured Gender Pay Gap

**Core idea:** salary is one of the most sensitive and most often skipped survey questions, and those who skip it are probably not a random sample. The project studies how missing salaries, and the way they are imputed, change the gender pay gap an analyst ends up measuring.

**Data:** Stack Overflow Annual Developer Survey, 2018 to 2022 editions, treated as separate datasets. Salary is optional: in the US, among full-time workers, it is missing in about 17% to 28% of responses, depending on the year.

**Link to the course:** missing data (module 5), bias and fairness, data-centric AI.

## 3. Study structure: two separate analyses

### Analysis 1 – Exploratory (“real” missingness)

**Question:** is missing salary in the real data related to gender or to other variables (country, experience, role, age, education)?

- Missing rates by group, missingness indicator as the response variable (e.g. logistic regression), visualisations (missingno, heatmaps).
- Only **evidence** of MAR or MNAR: the mechanism cannot be identified from the data alone.
- **No imputation** in this analysis, and its results are **not** used as “ground truth” for analysis 2.

### Analysis 2 – Empirical (“generated” missingness)

**Question:** when missing salaries are generated in a controlled way and then imputed, how far does the estimated gender pay gap move from the real one?

- Start only from respondents who **reported** a salary, where the “true” gap is known.
- Remove salaries with controlled mechanisms: MCAR, MAR (depending on gender and experience) and MNAR (higher earners skip more, optionally differently by gender), at several rates (e.g. steps of 10%).
- Impute with mean, KNN and MICE.
- **Measure:** estimation error of the gap (raw, with medians, and regression-adjusted) and imputation error by gender (NMAE and KS distance).
- Fix splits, masks and seeds: only the mechanism, the rate and the imputer change. Repeat with several seeds.
- **Hypothesis (to be tested, not assumed):** simple imputation shrinks the measured gap, even more so under MNAR.

Analysis 1 may at most **motivate** the choice of variables or scenarios in analysis 2, and this must be stated as motivation, not validation. The results of the two analyses go in separate sections and tables.

## 4. Points to watch

### Design and rigour

1. **Do not mix** real and generated missingness (lecturer's instruction).
2. **Avoid circularity:** the question is the error in estimating a known statistic, not “discovering” the missingness that was injected.
3. **The “truth” refers to a subset:** the “real” gap is that of respondents who reported a salary, not of the population. State this clearly.
4. **Full control:** same masks and seeds in all conditions; only the factor under study changes. Report variability across seeds.
5. **Define the “gap” early:** raw (median) and adjusted (regression with experience, country, role…).
6. **Decide whether gender is an input to the imputer.** This changes the results and must be explicit.

### Data

7. **Columns and categories change between years:** harmonise before comparing.
8. **Currency and country:** restrict to one or two countries or normalise by country, so that gender is not confounded with country.
9. **Outliers and extreme salaries:** define one rule and apply it equally to everyone.
10. **Gender:** the “other” group is very small; compare only women and men and explain the limitation. Watch for multiple answers (separated by “;”).
11. **Self-selected sample of developers:** do not generalise to the labour market.

### Writing and submission

12. **Report:** 6 pages including references; ACM template without changing margins, spacing or font; remove `anonymous,review` from `\documentclass`.
13. **Mandatory sections:** Ethics and Privacy Statement and, if LLMs are used, Acknowledgements stating how (as per the FAQ).
14. **Appendices:** supporting material only; the work within the 6 pages must stand on its own.
15. **Reproducibility:** notebook or .py project, README with the steps, fixed seeds. If the files exceed 100 MB, submit the PDF with a link.
16. **Cite everything:** data, code, tools.
17. **Language:** avoid long sentences, filler and vague expressions; the lecturer notices the difference.

**Grading criteria:** creativity and problem definition (3), quality of experiments (7), reflections and insights (7), clarity and organisation (2), bibliography (1).

## 5. Tools and background material

- **Module 5 and tutorial T05:** mdatagen (generating MCAR, MAR and MNAR missingness), missingno (visualisation), SimpleImputer, KNNImputer and IterativeImputer (scikit-learn), fancyimpute.
- **Imputation metrics from module 5:** predictive accuracy (NMAE, RMSE), distributional accuracy (KS distance), classification error (not applicable here).
- **Module 5 references:**
  - Santos et al. (2019), Generating Synthetic Missing Data: A Review by Missing Mechanism, IEEE Access.
  - García-Laencina et al. (2010), Pattern Classification with Missing Data: A review.
  - Lin and Tsai (2019), Missing Data Imputation: a review and analysis of the literature.
  - Santos et al. (2022), The impact of heterogeneous distance functions on missing data imputation and classification performance.

## 6. Open points

- Sensitivity of analysis 2 with a maximum of 1,000,000 USD (decided, not yet run).
- Submission language (confirm whether it must be English).
- Backup alternative, if needed: under-representation of women in clinical data (heart disease) and the effect of imputation.

## 7. Decision log

*Always add the date and what was decided that day.*

### Early December 2026

- Idea of explanations × synthetic data (privacy) dropped due to overlap with colleagues' projects. Unlearning idea discarded as computationally heavy.
- Salary and missing data topic chosen. Proposal filled in on the shared sheet.

### 23/12/2026

- The lecturer approved the proposal (“YES”).
- Decided to split the study into two independent analyses: exploratory (real missingness) and empirical (generated missingness).
- Created this context document. 13 days left until submission.

### 24/12/2026

**Editions**

| Editions | Decision | Reason |
|---|---|---|
| 2015–2016 | Excluded without exploration | Salary collected in ranges |
| 2017 | Explored, excluded | Maximum US salary of 197,000 USD (suggests top truncation) and salary missing for more than 55% of both women and men |
| 2018–2022 | Included, analysed separately | Gender, annual salary in USD and identification of full-time work |
| 2023–2025 | Excluded without exploration | No gender question |
| 2026 | Explored, excluded | Does not separate full-time from part-time main employment |

**Population and filters**

- Full-time employees.
- Analysis 1: US, United Kingdom, Germany, India and Canada (the countries with most women reporting a salary), keeping rows without salary.
- Analysis 2: US only, women and men, salaries between 10,000 and 500,000 USD.
- Sensitivity: repeat analysis 2 with a maximum of 1,000,000 USD.
- The outlier rule removes 3.8% to 10.1% of salaries, almost all through the upper limit, and proportionally more men.

**Reference gap (`02_reference_gap.ipynb`)**

| Aspect | Decision |
|---|---|
| Reference | Gap among respondents who reported a salary, before any removal or imputation, one value per year |
| Raw gap | 100 × (1 − median of women / median of men); positive means women earn less |
| Raw gap uncertainty | 95% bootstrap interval, 1,000 resamples, seed 42 |
| Adjusted gap | OLS on log salary: gender, experience and its square, education and role; gap = 100 × (1 − exp(coefficient of woman)) |
| Adjusted gap uncertainty | 95% interval with HC3 robust errors |
| Missing covariates | Rows without experience, education or role are left out of the adjusted gap only |
| Age | Not included: collected in different formats and overlaps with experience |
| Sensitivity | Both gaps recomputed with a maximum of 1,000,000 USD |

**Reference gap results (500,000 USD limit)**

| Year | Women / men | Raw gap % (95% CI) | Adjusted gap % (95% CI) | Raw / adjusted % with 1,000,000 USD limit |
|---|---|---|---|---|
| 2018 | 854 / 9,435 | 15.0 (10.0 to 16.0) | 4.5 (2.1 to 6.8) | 15.0 / 3.9 |
| 2019 | 1,264 / 10,914 | 11.7 (7.5 to 14.6) | 3.1 (0.8 to 5.3) | 11.6 / 3.5 |
| 2020 | 673 / 5,837 | 8.8 (4.3 to 13.0) | 3.0 (-0.3 to 6.1) | 9.6 / 4.5 |
| 2021 | 526 / 7,838 | 13.6 (10.6 to 16.4) | 7.6 (4.4 to 10.7) | 12.4 / 6.9 |
| 2022 | 461 / 6,924 | 10.0 (7.1 to 13.6) | 4.7 (1.1 to 8.2) | 11.3 / 4.4 |

- The adjusted gap is lower than the raw gap in every year. It includes zero only in 2020.
- Raising the upper limit changes the gap by at most 1.5 points and never changes its sign.

**Notebook plan**

| Notebook | Content |
|---|---|
| `01_survey_exploration` | Data quality and choice of editions, countries, population and outlier rule |
| `02_reference_gap` | US, reported salaries only: raw and adjusted gap by year, and how women and men differ in experience, role and education |
| `03_missing_real` | Analysis 1: who skips the salary question, in the five countries |
| `04_simulation` | Analysis 2: generate missingness, impute and compare with the reference from 02 |

**Analysis 1 (`03_missing_real`)**

- One logistic regression per year, response = missing salary. Predictors: gender, country, experience, age, education and role.
- Missing salary is associated with observed variables: evidence against MCAR. MNAR cannot be ruled out.
- Odds ratio for women vs men: 1.21 to 1.32 (1.14 to 1.32 with complete answers only); all 95% intervals above 1.

**Analysis 2 (`04_simulation`): settings**

| Aspect | Decision |
|---|---|
| Missing rates | 10% to 50%, steps of 10% |
| Seeds | 10; same random numbers across mechanisms and rates |
| MAR | Women have 2 times the weight of men; each SD of experience multiplies it by 1.5 |
| MNAR | Each SD of log salary multiplies the weight by 2 (same rule for both genders) |
| Methods | Drop (baseline), mean, KNN (k = 5), MICE; KNN and MICE with and without gender |
| Imputer inputs | Experience (and square, missing flag), education, role; optionally gender |
| MICE | Single imputation: one posterior draw per run |
| Metrics | Error of raw and adjusted gap; NMAE and KS distance by gender |
| Robustness | Seeds (cumulative mean); strength factor 0.5, 1.0, 1.5 and k = 5, 15, 50 (KNN with gender, 30%, 3 seeds) |

**Analysis 2: main results**

- Mean imputation removes the whole raw gap from 30% missing.
- Including gender in the imputer reduces the gap error.
- Dropping rows has a smaller adjusted-gap error than imputation in most conditions; MICE with gender is the closest imputer in most conditions.
- Under MAR and MNAR, every method shrinks the adjusted gap in every year.
- With mean imputation at 50%, the adjusted error is larger under MAR (-4.07) than under MNAR (-3.27): the "more so under MNAR" part of the hypothesis is not supported.
- Stronger mechanisms and larger k increase the adjusted error (KNN with gender).# IAS – Project context and decision log

*Artificial Intelligence and Society 2026/2027 · Individual project · Lecturer: Miriam Seoane Santos*

*Last updated: 24/12/2026*

## 1. Current status

- **Proposal approved** by the lecturer (“YES” in the shared sheet).
- **Lecturer's condition:** do not mix “real” and “generated” missing data. They become two separate analyses (section 3).
- **Data exploration completed** (`01_survey_exploration.ipynb`).
- **Reference gap notebook written** (`02_reference_gap.ipynb`); with observations on its outputs.
- **Analysis 1 written** (`03_missing_real.ipynb`); with observations and conclusions.
- **Analysis 2 run** (`04_simulation.ipynb`), main setting and robustness checks.
- **Sensitivity of analysis 2** (1,000,000 USD limit, 30% missing) run.
- **Pending:** report.
- **Deadline:** 5 January. No extensions; submissions up to 4 days late are penalised 7.5% per day.
- **Deliverables:** report (max. 6 pages, references included, appendices do not count, ACM template) and reproducible experiments (zip on Moodle or GitHub repository with a README).

## 2. Topic and question

**Title:** Who Doesn’t Tell Their Salary? How Missing Pay Data and Imputation Shape the Measured Gender Pay Gap

**Core idea:** salary is one of the most sensitive and most often skipped survey questions, and those who skip it are probably not a random sample. The project studies how missing salaries, and the way they are imputed, change the gender pay gap an analyst ends up measuring.

**Data:** Stack Overflow Annual Developer Survey, 2018 to 2022 editions, treated as separate datasets. Salary is optional: in the US, among full-time workers, it is missing in about 17% to 28% of responses, depending on the year.

**Link to the course:** missing data (module 5), bias and fairness, data-centric AI.

## 3. Study structure: two separate analyses

### Analysis 1 – Exploratory (“real” missingness)

**Question:** is missing salary in the real data related to gender or to other variables (country, experience, role, age, education)?

- Missing rates by group, missingness indicator as the response variable (e.g. logistic regression), visualisations (missingno, heatmaps).
- Only **evidence** of MAR or MNAR: the mechanism cannot be identified from the data alone.
- **No imputation** in this analysis, and its results are **not** used as “ground truth” for analysis 2.

### Analysis 2 – Empirical (“generated” missingness)

**Question:** when missing salaries are generated in a controlled way and then imputed, how far does the estimated gender pay gap move from the real one?

- Start only from respondents who **reported** a salary, where the “true” gap is known.
- Remove salaries with controlled mechanisms: MCAR, MAR (depending on gender and experience) and MNAR (higher earners skip more, optionally differently by gender), at several rates (e.g. steps of 10%).
- Impute with mean, KNN and MICE.
- **Measure:** estimation error of the gap (raw, with medians, and regression-adjusted) and imputation error by gender (NMAE and KS distance).
- Fix splits, masks and seeds: only the mechanism, the rate and the imputer change. Repeat with several seeds.
- **Hypothesis (to be tested, not assumed):** simple imputation shrinks the measured gap, even more so under MNAR.

Analysis 1 may at most **motivate** the choice of variables or scenarios in analysis 2, and this must be stated as motivation, not validation. The results of the two analyses go in separate sections and tables.

## 4. Points to watch

### Design and rigour

1. **Do not mix** real and generated missingness (lecturer's instruction).
2. **Avoid circularity:** the question is the error in estimating a known statistic, not “discovering” the missingness that was injected.
3. **The “truth” refers to a subset:** the “real” gap is that of respondents who reported a salary, not of the population. State this clearly.
4. **Full control:** same masks and seeds in all conditions; only the factor under study changes. Report variability across seeds.
5. **Define the “gap” early:** raw (median) and adjusted (regression with experience, country, role…).
6. **Decide whether gender is an input to the imputer.** This changes the results and must be explicit.

### Data

7. **Columns and categories change between years:** harmonise before comparing.
8. **Currency and country:** restrict to one or two countries or normalise by country, so that gender is not confounded with country.
9. **Outliers and extreme salaries:** define one rule and apply it equally to everyone.
10. **Gender:** the “other” group is very small; compare only women and men and explain the limitation. Watch for multiple answers (separated by “;”).
11. **Self-selected sample of developers:** do not generalise to the labour market.

### Writing and submission

12. **Report:** 6 pages including references; ACM template without changing margins, spacing or font; remove `anonymous,review` from `\documentclass`.
13. **Mandatory sections:** Ethics and Privacy Statement and, if LLMs are used, Acknowledgements stating how (as per the FAQ).
14. **Appendices:** supporting material only; the work within the 6 pages must stand on its own.
15. **Reproducibility:** notebook or .py project, README with the steps, fixed seeds. If the files exceed 100 MB, submit the PDF with a link.
16. **Cite everything:** data, code, tools.
17. **Language:** avoid long sentences, filler and vague expressions; the lecturer notices the difference.

**Grading criteria:** creativity and problem definition (3), quality of experiments (7), reflections and insights (7), clarity and organisation (2), bibliography (1).

## 5. Tools and background material

- **Module 5 and tutorial T05:** mdatagen (generating MCAR, MAR and MNAR missingness), missingno (visualisation), SimpleImputer, KNNImputer and IterativeImputer (scikit-learn), fancyimpute.
- **Imputation metrics from module 5:** predictive accuracy (NMAE, RMSE), distributional accuracy (KS distance), classification error (not applicable here).
- **Module 5 references:**
  - Santos et al. (2019), Generating Synthetic Missing Data: A Review by Missing Mechanism, IEEE Access.
  - García-Laencina et al. (2010), Pattern Classification with Missing Data: A review.
  - Lin and Tsai (2019), Missing Data Imputation: a review and analysis of the literature.
  - Santos et al. (2022), The impact of heterogeneous distance functions on missing data imputation and classification performance.

## 6. Open points

- Submission language (confirm whether it must be English).
- Backup alternative, if needed: under-representation of women in clinical data (heart disease) and the effect of imputation.

## 7. Decision log

*Always add the date and what was decided that day.*

### Early December 2026

- Idea of explanations × synthetic data (privacy) dropped due to overlap with colleagues' projects. Unlearning idea discarded as computationally heavy.
- Salary and missing data topic chosen. Proposal filled in on the shared sheet.

### 23/12/2026

- The lecturer approved the proposal (“YES”).
- Decided to split the study into two independent analyses: exploratory (real missingness) and empirical (generated missingness).
- Created this context document. 13 days left until submission.

### 24/12/2026

**Editions**

| Editions | Decision | Reason |
|---|---|---|
| 2015–2016 | Excluded without exploration | Salary collected in ranges |
| 2017 | Explored, excluded | Maximum US salary of 197,000 USD (suggests top truncation) and salary missing for more than 55% of both women and men |
| 2018–2022 | Included, analysed separately | Gender, annual salary in USD and identification of full-time work |
| 2023–2025 | Excluded without exploration | No gender question |
| 2026 | Explored, excluded | Does not separate full-time from part-time main employment |

**Population and filters**

- Full-time employees.
- Analysis 1: US, United Kingdom, Germany, India and Canada (the countries with most women reporting a salary), keeping rows without salary.
- Analysis 2: US only, women and men, salaries between 10,000 and 500,000 USD.
- Sensitivity: repeat analysis 2 with a maximum of 1,000,000 USD.
- The outlier rule removes 3.8% to 10.1% of salaries, almost all through the upper limit, and proportionally more men.

**Reference gap (`02_reference_gap.ipynb`)**

| Aspect | Decision |
|---|---|
| Reference | Gap among respondents who reported a salary, before any removal or imputation, one value per year |
| Raw gap | 100 × (1 − median of women / median of men); positive means women earn less |
| Raw gap uncertainty | 95% bootstrap interval, 1,000 resamples, seed 42 |
| Adjusted gap | OLS on log salary: gender, experience and its square, education and role; gap = 100 × (1 − exp(coefficient of woman)) |
| Adjusted gap uncertainty | 95% interval with HC3 robust errors |
| Missing covariates | Rows without experience, education or role are left out of the adjusted gap only |
| Age | Not included: collected in different formats and overlaps with experience |
| Sensitivity | Both gaps recomputed with a maximum of 1,000,000 USD |

**Reference gap results (500,000 USD limit)**

| Year | Women / men | Raw gap % (95% CI) | Adjusted gap % (95% CI) | Raw / adjusted % with 1,000,000 USD limit |
|---|---|---|---|---|
| 2018 | 854 / 9,435 | 15.0 (10.0 to 16.0) | 4.5 (2.1 to 6.8) | 15.0 / 3.9 |
| 2019 | 1,264 / 10,914 | 11.7 (7.5 to 14.6) | 3.1 (0.8 to 5.3) | 11.6 / 3.5 |
| 2020 | 673 / 5,837 | 8.8 (4.3 to 13.0) | 3.0 (-0.3 to 6.1) | 9.6 / 4.5 |
| 2021 | 526 / 7,838 | 13.6 (10.6 to 16.4) | 7.6 (4.4 to 10.7) | 12.4 / 6.9 |
| 2022 | 461 / 6,924 | 10.0 (7.1 to 13.6) | 4.7 (1.1 to 8.2) | 11.3 / 4.4 |

- The adjusted gap is lower than the raw gap in every year. It includes zero only in 2020.
- Raising the upper limit changes the gap by at most 1.5 points and never changes its sign.

**Notebook plan**

| Notebook | Content |
|---|---|
| `01_survey_exploration` | Data quality and choice of editions, countries, population and outlier rule |
| `02_reference_gap` | US, reported salaries only: raw and adjusted gap by year, and how women and men differ in experience, role and education |
| `03_missing_real` | Analysis 1: who skips the salary question, in the five countries |
| `04_simulation` | Analysis 2: generate missingness, impute and compare with the reference from 02 |

**Analysis 1 (`03_missing_real`)**

- One logistic regression per year, response = missing salary. Predictors: gender, country, experience, age, education and role.
- Missing salary is associated with observed variables: evidence against MCAR. MNAR cannot be ruled out.
- Odds ratio for women vs men: 1.21 to 1.32 (1.14 to 1.32 with complete answers only); all 95% intervals above 1.

**Analysis 2 (`04_simulation`): settings**

| Aspect | Decision |
|---|---|
| Missing rates | 10% to 50%, steps of 10% |
| Seeds | 10; same random numbers across mechanisms and rates |
| MAR | Women have 2 times the weight of men; each SD of experience multiplies it by 1.5 |
| MNAR | Each SD of log salary multiplies the weight by 2 (same rule for both genders) |
| Methods | Drop (baseline), mean, KNN (k = 5), MICE; KNN and MICE with and without gender |
| Imputer inputs | Experience (and square, missing flag), education, role; optionally gender |
| MICE | Single imputation: one posterior draw per run |
| Metrics | Error of raw and adjusted gap; NMAE and KS distance by gender |
| Robustness | Seeds (cumulative mean); strength factor 0.5, 1.0, 1.5 and k = 5, 15, 50 (KNN with gender, 30%, 3 seeds) |

**Analysis 2: main results**

- Mean imputation removes the whole raw gap from 30% missing.
- Including gender in the imputer reduces the gap error.
- Dropping rows has a smaller adjusted-gap error than imputation in most conditions; MICE with gender is the closest imputer in most conditions.
- Under MAR and MNAR, every method shrinks the adjusted gap in every year.
- With mean imputation at 50%, the adjusted error is larger under MAR (-4.07) than under MNAR (-3.27): the "more so under MNAR" part of the hypothesis is not supported.
- Stronger mechanisms and larger k increase the adjusted error (KNN with gender).
- Sensitivity (1,000,000 USD, 30% missing, 10 seeds): gender in the imputer still reduces the error and MAR and MNAR still shrink the gap; adjusted-gap errors are smaller under MAR and MNAR, so magnitudes depend on the upper limit.


### 26/12/2026

- Reviewed the four notebooks and added figure saving (PDF, `figures/<notebook>/`).
- Notebook 01 figures for the report: `missing_by_country`, `salary_distribution`, `salary_us_limits`.
- Gender: Woman / Man only for single answers; "No answer" (empty or "Prefer not to say"); "Other or multiple".
- In 2022, full-time counts even when combined with other employment statuses.
- Countries ranked by the yearly minimum of women with a salary, 2018–2022: US 486, UK 109, Germany 86, India 85, Canada 68 (next: France, 43).
- Median used instead of mean, because of implausible extreme values.
- Report: drafted abstract, introduction and data section; to be shortened to fit the page limit.