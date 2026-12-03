# Egypt Energy Intelligence & Forecasting

End-to-end data analytics and machine learning project using Excel, SQL, Python, Power BI and Tableau.

Graduation project developed under the Digital Egypt Pioneers Initiative (DEPI), Data Analyst Specialist track. Group: AST5_DAT1_S2.

## Team

| ID | Member | Role | Responsibilities |
|----|--------|------|------------------|
| T-1 | Mostafa Shaaban | Team Leader | Continued the dashboard, data model fixes, DAX, SQL |
| T-2 | Mohamed Mahmoud | Data Modeling & Dashboards | Python, star schema, new data, ML dashboard, Tableau version |
| T-3 | Mohamed Ahmed | Team member | Built the base dashboard, base data, DAX, SQL, table setup |
| T-4 | Bishoy Nassim | Team member | Excel, modeling |
| T-5 | Mira Mamdouh | Team member | Excel, data modeling and base-data cleaning |
| T-6 | Omnia Ashraf | Team member | Python, base-data cleaning |

## Overview

The project analyzes the Egyptian electricity sector, from raw governorate-level hourly data to an interactive executive dashboard. It extends three fiscal years of historical consumption into a three-year hourly demand forecast (FY 2025/26 to FY 2027/28) for all 27 Egyptian governorates.

## Phases

1. **Data cleaning, preprocessing and modeling.** The raw Egyptian Electricity Holding Company (EEHC) panel dataset has 2,130,624 rows and 14 columns, covering 26,304 consecutive hourly timestamps, 27 governorates and 3 customer types. It was audited, cleaned and validated with Python (Pandas) and Excel. It was then combined with more than twenty public Egypt-specific datasets (Ministry of Electricity, EEHC annual reports, Ember, IRENA, NASA POWER, World Bank, EgyptERA and others) into a Power BI star-schema model of 53 tables, 41 relationships and 188 DAX measures.
2. **Analysis questions.** Twenty structured questions were answered with SQL-style queries, DAX measures and Python. They cover four domains: Demand & Consumption, Regional Analysis, Forecasting & Capacity, and Supply, Fuel & Economy.
3. **Machine learning forecasting.** A Python pipeline with leakage-free feature engineering and strict temporal validation. An XGBoost global panel regressor won, with a validation MAPE of 2.58% (R2 0.999) on a full unseen fiscal year. Random Forest scored 3.15%, LightGBM 3.55% and a seasonal-naive baseline 5.62%.
4. **Visualization.** A ten-page Power BI dashboard (cover plus nine analytical pages), a companion Light/Dark demand-forecast dashboard, and a parallel Tableau edition on the same modeled data.

Dashboard pages: Overview, Demand Analysis, Forecasting, Seasonal Insights, Regional View, Energy Mix, Supply & Plants, Fuel & Economy, Distribution.

## Headline results

- National consumption of 435.03 TWh across FY 2022/23 to FY 2024/25, with +5.5% year-over-year growth in FY 2024/25.
- The evening peak window (18:00 to 22:00) carries 24.9% of all energy.
- Residential customers account for 66.9% of consumption.
- Projected FY 2026/27 demand is 172.58 TWh (+13.1% vs FY 2024/25), with a forecast coincident peak load of 29.83 GW.
- Under the project's capacity assumptions, the reserve margin turns negative from FY 2025/26 onward. That flags a capacity-planning risk.

## Data notes and limitations

- The provided `Energy_Share_%` column sums to 112.6% nationally, so it was flagged as invalid, documented and excluded from the dashboard. `EnergySharePct` in `Dim_Governorate` holds approximate allocation weights that sum to 112.6, so they cannot be read as shares of a 100% total. The rescaled column `EnergyShareNormPct = (EnergySharePct / 112.6) x 100` sums to 100, but the values are still allocation weights, not measured shares. Rescaling does not update any dashboard or forecast by itself.
- No hourly actuals after July 2025 were available, so future-forecast error cannot yet be measured. The reported accuracy is the FY 2024/25 validation result.
- Cross-checks against national generation totals (for example Ember) indicate the panel represents roughly 60 to 65% of national generation. Dashboard consumption figures reflect the panel's scope, not the whole national grid.
- Reserve-margin and 2030 scenario figures depend on labeled assumptions (such as assumed grid capacity growth), not on official capacity plans.

## Full documentation contents

1. Introduction
2. Dataset (sources, structure, profiling, data dictionary)
3. Phase One: cleaning, preprocessing and data modeling (conceptual, logical and physical models, star schema, relationships, DAX measures)
4. Phase Two: the 20 analysis questions, findings by domain, SQL Server implementation and query evidence
5. Phase Three: machine learning forecasting (features, validation, models, per-governorate reliability, limitations, notebook code)
6. Phase Four: dashboard walkthrough (every page, base Light/Dark dashboard, navigation, Tableau edition)
7. Conclusion and recommendations
8. Project planning
9. Stakeholder analysis
10. UI/UX design

## Tools

Excel, SQL Server, Python (Pandas, XGBoost, scikit-learn, LightGBM), Power BI, Tableau.
