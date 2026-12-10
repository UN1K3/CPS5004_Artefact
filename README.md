# CPS5004 Assessment 1 - Air Quality and Public Health Analysis

## Run
```bash
pip install -r requirements.txt     # Python 3.12+
python air_quality_analysis.py
```
Keep `AirQuality-Health-UK.csv` in the same folder as the script.

## Contents
- `air_quality_analysis.py` - full analysis (pre-processing, transformation, descriptive stats,
  t-tests, correlation, linear regression, fairness check)
- `diagrams/*.puml` - PlantUML sources (architecture, activity, class, sequence, data model) + rendered PNGs
- `outputs/figures` - 6 PNG figures; `outputs/tables` - CSV result tables;
  `outputs/results_summary.txt` - full console log; `outputs/cleaned_transformed_data.csv`

## Suggested Git history (shows progressive development)
1. `chore: add dataset, README, requirements`
2. `feat: load data, audit, datetime/month/season extraction`
3. `feat: handle negative values, imputation, IQR outlier capping`
4. `feat: one-hot encoding, Pollution Index, Admissions per 100k, scaling`
5. `feat: descriptive statistics, skewness, histogram, boxplot`
6. `feat: Welch t-tests (cities, seasons) with Cohen's d and Bonferroni`
7. `feat: Pearson correlation, heatmap, scatterplots`
8. `feat: linear regression and per-city fairness check`
9. `docs: add PlantUML diagrams and report`
Use branches such as `feature/preprocessing` and `feature/statistics`, merged into `main`.
