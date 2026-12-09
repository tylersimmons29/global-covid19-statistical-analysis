# Global COVID-19 Statistical Analysis

Country-level exploratory and inferential analysis of reported COVID-19 outcomes, population and economic indicators across 184 countries.

## Scope and methodology
- Validated 184 records and nine variables; no missing values, duplicate rows or duplicate countries were reported.
- Compared absolute and population-adjusted outcomes using distributions and country rankings.
- Evaluated 21 pairwise Pearson correlations and eight simple ordinary least squares regressions.
- Examined residual-versus-fitted and normal Q-Q plots to assess model limitations.

## Key findings
| Relationship | Result |
|---|---:|
| Total cases and total deaths | Pearson r = 0.9043 |
| GDP and total cases | R² = 0.5860 |
| GDP per capita and cases per million | R² = 0.4432 |

Fourteen correlations and six regressions were significant at the nominal 0.05 level. These are exploratory, unadjusted tests. The reported R² values measure in-sample fit, not validated predictive performance.

## Limitations
Skewed distributions, outliers and non-normal residuals limit interpretation. Differences in testing and reporting may confound country comparisons. Associations do not establish causation. No out-of-sample validation was performed.

## Run locally
Install dependencies with `pip install -r requirements.txt`. Place `covid19_global_statistics_2026_with_imf_gdp.csv` beside the notebook, then open `covid19_analysis.ipynb` in Jupyter. The CSV is not included; its provenance and redistribution permissions need confirmation. The notebook was reconstructed from the submitted HTML and has not been rerun; saved outputs are retained from the submission.

## Academic context
Tyler Simmons — MSBA 320, Golden Gate University. Graduate coursework adapted for a technical portfolio.
