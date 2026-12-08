# Preventive Care Predictive Analytics and Risk Stratification Framework

## Project Overview

Persistent preventive-care gaps remain a significant challenge in U.S. healthcare delivery, contributing to missed opportunities for early detection, delayed healthcare interventions, health disparities, and inefficient allocation of healthcare resources.

This project aims to develop, evaluate, and document reproducible AI-assisted healthcare analytical methods that support preventive-care gap identification, associated-factor analysis, predictive risk stratification, and actionable decision support.

The initial application focuses on colorectal cancer screening, with the long-term objective of adapting and independently validating the framework for other recommended preventive screenings and services.

## Research Objectives

- Identify and characterize preventive-care gaps using publicly available U.S. healthcare data.
- Investigate demographic, socioeconomic, healthcare access, and other factors associated with screening noncompletion.
- Evaluate disparities in preventive-care utilization across population subgroups.
- Develop and compare statistical and machine learning models.
- Assess model performance, calibration, interpretability, and subgroup reliability.
- Explore analytical approaches to patient outreach prioritization and healthcare resource allocation.
- Develop reproducible analytical methods, technical documentation, and implementation guidance.

## Public Data Sources

The initial phase of this project will use publicly available healthcare datasets from authoritative U.S. government sources.

| Data Source | Intended Application |
|---|---|
| CDC Behavioral Risk Factor Surveillance System (BRFSS) | Screening status, associated factors, and healthcare access disparities |
| National Health Interview Survey (NHIS) | Comparative population health analysis |
| HRSA Uniform Data System (UDS) | Health center performance and preventive-care disparities |
| USPSTF Recommendations | Clinical reference for screening eligibility and recommendations |

### Official Data Sources

- CDC BRFSS: https://www.cdc.gov/brfss/
- CDC NHIS: https://www.cdc.gov/nchs/nhis/
- HRSA UDS: https://data.hrsa.gov/topics/health-centers/uds
- USPSTF: https://www.uspreventiveservicestaskforce.org/

Dataset selection, variable availability, and suitability will be verified before analysis.

## Proposed Analytical Framework

1. Public data acquisition and documentation
2. Data cleaning, standardization, and validation
3. Study population and screening outcome definition
4. Exploratory data analysis
5. Survey-weighted statistical analysis
6. Feature engineering
7. Statistical and machine learning modeling
8. Model evaluation and interpretation
9. Subgroup performance assessment
10. Experimental decision-support development
11. Reproducibility and technical documentation

## Planned Technologies

- Python
- SQL
- Pandas
- NumPy
- Scikit-learn
- Statsmodels
- Matplotlib
- Jupyter Notebook
- Git and GitHub

## Intended Beneficiaries

- Population health teams
- Healthcare data analysts
- Quality improvement professionals
- Accountable care organizations
- Federally Qualified Health Centers
- Rural healthcare organizations
- Healthcare organizations serving underserved populations

## Expected Deliverables

- Documented research methodology
- Public data dictionary
- Reproducible data preparation pipelines
- Exploratory and statistical analyses
- Experimental machine learning models
- Model evaluation and interpretability reports
- Experimental outreach prioritization framework
- Technical documentation and implementation guidance

## Research Limitations

The initial public-use survey datasets are cross-sectional and cannot directly establish future patient-level screening completion or diagnostic follow-up.

Initial models will estimate existing screening noncompletion rather than prospectively validated clinical risk.

Future longitudinal validation will require appropriately authorized data, suitable outcome definitions, and independent evaluation.

## Data Privacy and Responsible Use

This project uses publicly available data for research and analytical development.

No confidential patient information, proprietary employer data, or unauthorized organizational resources will be included.

The experimental framework is not a clinically validated decision-support system and should not be used to make individual patient care decisions.

## Project Status

Current phase: Research planning and public data source identification.

Completed activities, analytical findings, methodological decisions, and technical limitations will be documented as development progresses.

