# ATP Tennis Statistical Analysis 🎾

## Project Overview

This project explores professional ATP tennis match data using Python and statistical analysis. It investigates the relationship between player rankings, court surfaces, and match outcomes.

## Research Question

Does the higher-ranked player win more often, and does this pattern vary across different court surfaces?

## Dataset

- **Source:** [ATP Tennis Dataset — Kaggle](https://www.kaggle.com/datasets/dissfya/atp-tennis-2000-2023daily-pull)
- **Records:** 69,100 matches
- **Features:** 17 columns
- **Domain:** Professional Tennis

## Tools and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Google Colab

## Data Cleaning

- Checked missing values and duplicate records.
- Replaced `-1` placeholders with missing values.
- Converted match dates to datetime format.
- Replaced invalid zero betting odds with missing values.
- Investigated extreme player rankings and retained legitimate observations.

## Exploratory Data Analysis

Five visualisations were developed:

1. Distribution of matches by court surface.
2. Higher-ranked player win rate by court surface.
3. Ranking distribution of match winners and losers.
4. Annual distribution of ATP tennis matches.
5. Higher-ranked player win rate by ranking gap.

## Statistical Analysis

A Chi-square test of independence was performed to examine the association between court surface and whether the higher-ranked player wins.

| Metric | Result |
|---|---:|
| Chi-square statistic | 17.8230 |
| P-value | 0.0004784123 |
| Degrees of freedom | 3 |
| Cramér's V | 0.0161 |

The test identified a statistically significant association. However, the very small Cramér's V indicates that the association is weak.

## Key Findings

- Hard courts represent the largest share of matches.
- Higher-ranked players win approximately 62–66% of matches across surfaces.
- Winners generally have better ATP rankings than losers.
- Match counts dropped sharply in 2020.
- The higher-ranked player's win rate generally increases as the ranking gap widens.
- Court surface has a statistically significant but very small association with higher-ranked player outcomes.

## Conclusion

Player rankings are associated with professional tennis match outcomes. Although court surface also shows a statistically significant association with whether the higher-ranked player wins, its effect size is very small.

These findings describe associations and do not establish causation.

## Project Files

- `ATP_Tennis_Statistical_Analysis_Submission.ipynb(1)` — Complete analysis notebook.
