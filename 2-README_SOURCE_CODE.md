# Egypt Energy Intelligence & Forecasting — Source Code

DEPI graduation project, Data Analyst Specialist track, group AST5_DAT1_S2.
This archive contains the code and model definitions of the project: the Python
data-cleaning and forecasting work, the Power BI model and report definition, and
the Tableau workbook.

## What is inside

```
notebooks/
  01_project_cleaning_notebook.ipynb    Cleaning and preparation of the raw EEHC
                                        governorate/hour/customer-type panel
                                        (missing values, duplicates, full-day checks,
                                        allowed values, outlier checks, new columns).
  02_eehc_forecasting_pipeline.ipynb    The forecasting pipeline: data audit, EDA,
                                        panel feature engineering, temporal split,
                                        global panel model training (XGBoost,
                                        Random Forest, LightGBM), per-governorate
                                        evaluation, and export of the forecast and
                                        accuracy tables used by Power BI.
powerbi/
  EEHC_Star_PBIP/                       Power BI project (PBIP) of the star-schema
                                        model and the 10-page report:
    EEHC_Star.pbip                      open this file in Power BI Desktop
    EEHC_Star.SemanticModel/model.bim   model source: 53 tables, 41 relationships,
                                        320 columns, 188 DAX measures, 2 folder
                                        parameters (DataFolder, AddedDataFolder)
    EEHC_Star.Report/                   report definition: 10 pages, every visual,
                                        theme, page and navigation asset
    README_Open_Steps.txt               version notes and opening instructions
  EEHC_PowerBI_model_guide.xlsx         Model guide, relationship list, fact schema,
                                        the full measures list, and the four
                                        dimension tables with sample fact rows.
tableau/
  EEHC-Tableau.twbx                     Tableau packaged workbook of the same
                                        modelled data.
data/
  EEHC_Dim_Date.csv, EEHC_Dim_Time.csv,
  EEHC_Dim_Governorate.csv,
  EEHC_Dim_Customer_Type.csv            The four dimension tables.
  Fact_Forecast_Accuracy.csv            Per-governorate validation accuracy.
  Fact_Model_Comparison.csv             Model comparison (MAE, RMSE, MAPE, R2).
  Egypt_Electricity_Economy_Real_Data_Sources.xlsx
                                        Economic data used in the project, sheet by
                                        sheet, with the source and URL for each.
requirements.txt                        Python packages imported by the notebooks.
README_GitHub_repository.md             The project README as published on GitHub.
```

## Opening the Power BI project

1. Extract the archive, then open `powerbi/EEHC_Star_PBIP/EEHC_Star.pbip` in Power BI
   Desktop (Power BI Desktop is required; the PBIP format is the text-based project
   format, not the single-file .pbix).
2. The model reads its source files from two folder parameters, `DataFolder` and
   `AddedDataFolder`. Point them at the folder that holds the source CSVs
   (`EEHC_Fact_Energy.csv`, `eehc_hourly_predictions_by_gov_2025_2028.csv`, the
   dimension CSVs and the `EEHC_Added_Data_v2` folders), then Refresh.
3. `README_Open_Steps.txt` records what changed in each version and the two settings
   that keep the report fast (turn off Auto date/time).

## Data

The large source files are not in this archive because of their size (the main fact
table alone is about 249 MB, and the hourly prediction file about 100 MB). They are
the raw EEHC panel and the public Egypt datasets listed in the project documentation:
the EEHC panel of 2,130,624 hourly rows for 27 governorates and 3 customer types, and
the added data from MOEE/EEHC reports, Ember, IRENA, NASA POWER, World Bank and
EgyptERA. `Egypt_Electricity_Economy_Real_Data_Sources.xlsx` gives the source and URL
for each economic sheet.

## Notes carried from the project documentation

- The raw `Energy_Share_%` column is documented as invalid and is not used as a share
  in the dashboard; `Dim_Governorate` keeps allocation weights, which are weights and
  not measured shares.
- No hourly actuals after July 2025 are available, so the reported accuracy is the
  FY 2024/25 validation result, not a measure of future-forecast error.
- Cross-checks against national generation totals indicate the panel covers roughly
  60 to 65% of national generation; dashboard consumption figures follow the panel's
  scope.
- Reserve-margin and 2030 scenario figures depend on labelled capacity assumptions.

## Tools

Excel, SQL Server, Python (pandas, scikit-learn, XGBoost, LightGBM, statsmodels,
matplotlib, seaborn), Power BI, Tableau.
