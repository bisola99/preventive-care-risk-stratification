# 13. Final Research Report

## Machine Learning-Based Classification and Stratification of Colorectal Cancer Screening Gaps Using the 2024 Behavioral Risk Factor Surveillance System

**Researcher:** Bisola Oluwafadekemi Adegoke

**Project:** Preventive Care Predictive Analytics and Risk Stratification Framework

**Research phase:** Initial proof of concept

**Date:** December 2026

---

## 13.1 Executive Summary

Preventive healthcare services play an important role in early disease detection and population health improvement. However, persistent screening gaps present challenges for healthcare organizations, particularly those serving rural and underserved populations.

This research developed and internally evaluated a machine learning-based framework for identifying existing colorectal cancer screening gaps using publicly available data from the 2024 Behavioral Risk Factor Surveillance System (BRFSS).

The analytical cohort consisted of 227,647 respondents aged 45–75 with known colorectal cancer screening status. Among these respondents, 60,273 were not up to date with recommended screening, representing an unweighted prevalence of 26.48% and a survey-weighted prevalence of 29.80%.

Three classification models were developed and compared: an age-only logistic regression benchmark, multivariable logistic regression, and histogram gradient boosting.

Gradient boosting demonstrated the strongest internal classification performance, achieving a test ROC-AUC of 0.7761 and a survey-weighted ROC-AUC of 0.7826.

The model concentrated 46.36% of observed screening gaps within 19.62% of the test population, demonstrating the feasibility of using multidimensional population health information to stratify existing preventive care gaps.

These findings provide an initial methodological foundation for future longitudinal research, external validation, and the development of analytics tools that may support targeted preventive care outreach.

---

## 13.2 Research Background and Motivation

Healthcare organizations frequently manage large populations with incomplete preventive care services while operating under resource and staffing constraints.

Conventional outreach approaches may rely on existing care gap lists without systematically incorporating demographic, socioeconomic, healthcare access, and health-related characteristics.

Machine learning methods offer an opportunity to investigate whether these characteristics can improve the identification and stratification of screening gaps.

This research represents an initial step toward developing analytical frameworks that may eventually assist healthcare organizations, including Federally Qualified Health Centers, rural clinics, and other organizations serving underserved populations.

Colorectal cancer screening was selected as the initial application of the broader preventive care analytics framework.

---

## 13.3 Research Objectives

The objectives of this research were to:

1. Develop a structured analytical cohort using publicly available population health data.

2. Examine demographic, socioeconomic, healthcare access, geographic, health status, behavioral, and social determinants characteristics associated with existing colorectal cancer screening gaps.

3. Develop and compare machine learning classification models.

4. Evaluate model discrimination, classification performance, calibration, and subgroup performance.

5. Investigate whether model scores can concentrate existing screening gaps into smaller population segments.

6. Identify influential predictors using model interpretability techniques.

7. Establish reproducible analytical methods and documentation to support future research.

---

## 13.4 Data Source and Analytical Cohort

The study utilized the publicly available 2024 BRFSS dataset published by the Centers for Disease Control and Prevention.

The original dataset contained 457,670 respondents and 301 variables.

The analytical cohort was restricted to respondents aged 45–75 with a known colorectal cancer screening status based on the BRFSS calculated variable _CRCREC3.

Of the 247,542 respondents within the selected age range, 19,895 had missing screening status and were excluded.

The final analytical cohort contained 227,647 respondents.

Screening status was classified as:

- Up to date: 167,374 respondents.
- Previously screened but overdue: 16,343 respondents.
- Never screened: 43,930 respondents.

A binary classification outcome was created to distinguish respondents who were up to date from those who had an existing screening gap.

Approximately 72.9% of respondents with screening gaps had never been screened.

---

## 13.5 Data Preparation and Quality Assurance

A total of 38 candidate predictors were identified across nine research domains:

- Demographics.
- Socioeconomic characteristics.
- Healthcare access.
- Geography.
- Health status.
- Chronic conditions.
- Disability.
- Health behaviors.
- Social determinants of health.

Data preparation included response code verification, missing value classification, numerical transformations, variable standardization, and development of research data dictionaries.

Special response codes representing unknown or refused responses were converted to missing values according to documented variable-specific rules.

Seven supplementary social determinants variables were excluded from the primary machine learning specification because of incomplete survey module coverage.

The final machine learning specification included 29 predictors after excluding reporting area and metropolitan status.

---

## 13.6 Exploratory Data Analysis

Exploratory analysis identified substantial differences in screening gap prevalence across demographic, socioeconomic, and healthcare access characteristics.

### Age

Screening gap prevalence decreased across successive age groups:

- Ages 45–49: 55.78%.
- Ages 50–54: 37.90%.
- Ages 55–59: 25.82%.
- Ages 60–64: 21.92%.
- Ages 65–69: 17.47%.
- Ages 70–75: 15.66%.

### Healthcare Access

Respondents without a personal healthcare provider demonstrated a substantially higher screening gap prevalence than respondents reporting a personal provider.

Longer intervals since routine healthcare checkups, lack of health insurance coverage, and reported cost barriers were also associated with higher observed screening gap prevalence.

### Socioeconomic Characteristics

Differences in screening gap prevalence were observed across household income, education, employment, and housing categories.

### Geography

Rural respondents demonstrated a higher unweighted screening gap prevalence than urban respondents.

### Social Determinants of Health

Exploratory analysis of available social determinants responses identified differences in screening gap prevalence associated with transportation barriers, financial difficulties, food insecurity, emotional support, and loneliness.

These supplementary findings were limited by incomplete module coverage and were not interpreted as nationally representative estimates.

All exploratory subgroup comparisons were descriptive and unweighted. They do not establish independent associations or causal relationships.

---

## 13.7 Machine Learning Methodology

Three classification models were developed:

1. Age-only logistic regression benchmark.
2. Multivariable logistic regression.
3. Histogram gradient boosting classifier.

The analytical cohort was partitioned using stratified random sampling and a fixed random seed.

- Training dataset: 159,352 respondents.
- Validation dataset: 34,147 respondents.
- Testing dataset: 34,148 respondents.

Missing numerical values were handled using median imputation. Missing categorical values were represented as a separate category.

Categorical variables were encoded using one-hot encoding, and numerical variables were standardized.

Preprocessing was fitted exclusively on the training dataset.

Models were trained without survey weights. Both unweighted and survey-weighted descriptive performance estimates were subsequently calculated.

Model selection was based on validation ROC-AUC.

---

## 13.8 Machine Learning Results

The gradient boosting classifier demonstrated the strongest performance among the three evaluated models.

| Model | Validation ROC-AUC | Test ROC-AUC | Test Average Precision | Test Brier Score |
|---|---:|---:|---:|---:|
| Age-only benchmark | 0.6737 | 0.6701 | 0.4461 | 0.1788 |
| Logistic regression | 0.7679 | 0.7636 | 0.5959 | 0.1541 |
| Gradient boosting | 0.7774 | 0.7761 | 0.6141 | 0.1504 |

Gradient boosting improved test ROC-AUC by 0.1060 compared with the age-only benchmark and by 0.0125 compared with multivariable logistic regression.

The selected model achieved a survey-weighted test ROC-AUC of 0.7826, average precision of 0.6445, and Brier score of 0.1604.

These results indicate that multidimensional population health information provided additional discriminatory information beyond age alone.

---

## 13.9 Classification and Calibration Performance

A classification threshold of approximately 0.2512 was selected from the validation dataset using Youden's J statistic.

The selected model achieved the following unweighted test performance:

- Sensitivity: 67.29%.
- Specificity: 74.14%.
- Precision: 48.38%.
- Negative predictive value: 86.29%.
- Accuracy: 72.33%.
- F1 score: 0.5629.

The model correctly identified 6,084 of the 9,041 existing screening gaps in the test dataset.

Calibration analysis demonstrated reasonably close agreement between predicted probabilities and observed screening gap prevalence across most probability intervals.

Differences in some higher probability intervals, particularly after survey weighting, indicate the need for further calibration assessment.

Overall classification accuracy was slightly below the majority-class benchmark. However, the majority-class benchmark would identify no screening gaps.

---

## 13.10 Subgroup Performance and Equity Considerations

Model performance was evaluated across age, sex, race and ethnicity, and urban-rural classifications.

Sensitivity varied substantially across age groups, ranging from 99.34% among respondents aged 45–49 to 30.84% among respondents aged 70–75.

Specificity among respondents aged 45–49 was 2.93%.

These findings indicate that a common classification threshold may not perform equally well across demographic groups.

Urban and rural respondents achieved ROC-AUC values of 0.7771 and 0.7645, respectively.

Although geographic discrimination was relatively comparable, these findings do not establish algorithmic fairness.

Further subgroup validation, assessment of potential disparities, and evaluation of threshold selection strategies are necessary before operational implementation.

---

## 13.11 Screening Gap Stratification

Illustrative prioritization groups were established using the 50th and 80th percentiles of validation-set model scores.

The resulting thresholds were applied to the test dataset.

| Priority Group | Respondents | Screening Gaps | Observed Gap Prevalence | Share of All Gaps |
|---|---:|---:|---:|---:|
| Higher | 6,701 | 4,191 | 62.54% | 46.36% |
| Intermediate | 10,293 | 2,832 | 27.51% | 31.32% |
| Lower | 17,154 | 2,018 | 11.76% | 22.32% |

The higher-priority group represented 19.62% of the test population but contained 46.36% of all observed screening gaps.

This group achieved a screening gap concentration lift of 2.36 relative to the overall test population.

These findings demonstrate the feasibility of using model scores to concentrate existing screening gaps into smaller population segments.

The prioritization categories are illustrative research outputs and do not represent validated clinical recommendations or evidence of outreach effectiveness.

---

## 13.12 Model Interpretability

Permutation feature importance was evaluated using a stratified validation sample of 10,000 respondents.

Each of the 29 predictors was randomly permuted five times, and the resulting reduction in ROC-AUC was measured.

The five most influential predictors were:

| Predictor | Mean ROC-AUC Decrease |
|---|---:|
| Age | 0.07369 |
| Time since routine checkup | 0.03896 |
| Personal healthcare provider | 0.00726 |
| Education level | 0.00605 |
| Primary health coverage source | 0.00509 |

Employment status, housing tenure, household income, smoking status, and arthritis history also ranked among the ten most influential predictors.

These findings highlight the contribution of healthcare engagement, healthcare access, and socioeconomic information to model discrimination.

Permutation importance does not establish causal relationships, independent associations, or the direction of predictor effects.

---

## 13.13 Potential Applications

The research provides an initial methodological foundation for future preventive care analytics applications, including:

- Identification of populations with persistent preventive care gaps.
- Development of analytical approaches to support targeted outreach.
- Evaluation of healthcare access and socioeconomic barriers.
- Development of interpretable population health classification models.
- Investigation of preventive care disparities.
- Assessment of resource allocation strategies in resource-constrained healthcare settings.

Future applications may include Federally Qualified Health Centers, rural clinics, community health organizations, and other healthcare organizations serving underserved populations.

These potential applications require validation using appropriate healthcare data and operational settings.

---

## 13.14 Research Limitations

Several limitations must be considered when interpreting these findings.

1. The BRFSS dataset is cross-sectional and primarily based on self-reported information.

2. The models classify existing screening gaps rather than predict future screening behavior.

3. Respondents with missing screening outcomes were excluded, introducing potential selection bias.

4. Supplementary social determinants variables had incomplete survey module coverage.

5. Exploratory analysis was conducted on the full analytical cohort before dataset partitioning.

6. Random internal partitioning does not establish geographic, temporal, or external generalizability.

7. Survey-weighted performance metrics were calculated as descriptive point estimates without complex survey-adjusted confidence intervals.

8. Complex survey regression was deferred because of computational limitations during post-estimation processing. Unfinished regression findings were excluded from the research conclusions.

9. Subgroup performance differences indicate the need for further equity assessment and threshold evaluation.

10. The research does not establish causal relationships, diagnostic follow-up risk, clinical utility, outreach effectiveness, or improvements in screening completion.

11. Contemporaneous predictors, including healthcare engagement measures, may reflect existing screening behavior and may not provide equivalent information when used prospectively.

12. The framework has not been independently validated in clinical populations or operational healthcare settings.

---

## 13.15 Future Research and Development

Future research will focus on extending the initial proof of concept into a longitudinal preventive care analytics framework.

Planned research activities include:

### Phase 1: Methodological Refinement

- Complete complex survey-adjusted statistical analysis.
- Investigate missing data and potential selection bias.
- Evaluate alternative model specifications.
- Strengthen subgroup and calibration assessments.

### Phase 2: Longitudinal Model Development

- Identify appropriate authorized longitudinal healthcare datasets.
- Establish clearly defined prediction dates and future screening outcomes.
- Develop models for persistent or future screening gaps.
- Evaluate temporal and external model performance.

### Phase 3: Healthcare Implementation Research

- Investigate model applicability in rural and underserved healthcare settings.
- Develop interpretable prioritization outputs.
- Evaluate integration with existing population health workflows.
- Assess operational feasibility and potential resource allocation benefits.

### Phase 4: Evaluation and Dissemination

- Evaluate the relationship between model-assisted outreach and screening completion.
- Assess unintended consequences and equity implications.
- Disseminate reproducible research methods, technical documentation, and validated findings.
- Investigate adaptation to other preventive services through separate development and validation.

---

## 13.16 Conclusion

This research developed and internally evaluated a machine learning-based framework for classifying and stratifying existing colorectal cancer screening gaps using publicly available population health data.

The selected gradient boosting model demonstrated stronger discrimination than both an age-only benchmark and multivariable logistic regression.

The concentration of 46.36% of observed screening gaps within 19.62% of the test population illustrates the potential value of multidimensional population health information for developing targeted preventive care analytics approaches.

Model interpretability findings further highlighted the relevance of healthcare engagement, healthcare access, and socioeconomic characteristics.

However, the findings represent an initial cross-sectional proof of concept rather than a clinically validated prospective prediction tool.

This work establishes a reproducible methodological foundation for future research involving longitudinal healthcare data, external validation, equitable model development, and evaluation of preventive care outreach strategies.

---

## 13.17 Research Resources

Primary data source:

Centers for Disease Control and Prevention.
2024 Behavioral Risk Factor Surveillance System.

Supporting documentation:

- 2024 BRFSS Survey Data and Documentation.
- 2024 BRFSS Codebook.
- 2024 BRFSS Calculated Variables Documentation.
- BRFSS Complex Sampling and Weighting Documentation.

Research software:

- Python.
- pandas.
- NumPy.
- scikit-learn.
- Matplotlib.
- Google Colaboratory.
- R and the survey package for preliminary survey analysis.

All research analyses were conducted using publicly available BRFSS data. No employer-provided patient data or proprietary healthcare information was used.


**Reproduction status:** Published code was reviewed and syntax-checked, but has not been rerun against the raw XPT in the publication environment.
