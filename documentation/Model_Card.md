# Model card: histogram gradient boosting

**Owner:** Bisola Oluwafadekemi Adegoke. **Version:** initial research proof of concept, December 2026.

**Intended use:** retrospective classification of existing self-reported CRC screening gaps for methodological research. Not for clinical decisions, diagnosis, future risk prediction, withholding screening or actual outreach prioritization without further validation.

**Data:** 2024 BRFSS, 227,647 respondents, 29 predictors including age, sex and race/ethnicity. Training 159,352; validation 34,147; test 34,148. Unweighted training; survey-weighted descriptive evaluation.

**Performance:** test AUC 0.7761, AP 0.6141, Brier 0.1504; weighted AUC 0.7826. Validation-selected threshold approximately 0.2512: sensitivity 67.29%, specificity 74.14%, precision 48.38%, accuracy 72.33%. Majority-class accuracy 73.52%, with zero sensitivity. Higher-score group captures 46.36% of existing gaps in 19.62% of test respondents.

**Equity and limitations:** sensitivity varies sharply by age; youngest specificity 2.93%. Urban/rural AUC 0.7771/0.7645. These are not fairness guarantees. Self-report, missing outcome exclusions, contemporaneous predictors, full-cohort EDA before splitting and lack of external validation limit interpretation. Survey-weighted metrics lack design-adjusted intervals. No clinical utility or outreach impact demonstrated. Model binaries are not distributed. See aggregate subgroup and calibration tables for details.
