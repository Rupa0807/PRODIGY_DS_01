
# Prodigy InfoTech — Task 01: Global Economic & Demographic Distribution Analysis

An exploratory data analysis and visualization project examining global development indicators from `World_Indicator.csv` (World Bank data) across **2016–2025**, using histograms and bar charts to compare distributions and country-level metrics in Python.

## Overview

This project investigates how economic growth and population size are distributed across countries, highlighting central tendencies, skewness, outliers, and notable country comparisons using `pandas`, `matplotlib`, `seaborn`

## Dataset & Preprocessing

* **Source:** `World_Indicator.csv` (World Bank development indicators), containing **1,040 rows** and **14 columns** (`Country Name`, `Country Code`, `Series Name`, `Series Code`, and yearly columns for **2016–2025**) across **52 unique series**.
* **Year Column Cleanup:** Standardized `YYYY [YRYYYY]` column headers into four-digit year strings (`2016`–`2025`).
* **Numeric Coercion & Missing Values:** Converted non-numeric entries to numeric (`NaN`), observed higher missingness in recent years (roughly **18.29%** in `2024` and **40.50%** in `2025`), and filled remaining missing entries with `0` prior to plotting.
* **Multi-Year Reshaping:** Filtered `Population, total` for **China**, **India**, and the **United States** (`2016`–`2025`) and reshaped (`melt`) the data into long format (`Year`, `Population`).

> **Note:** Replacing `NaN` with `0` can pull averages or distributions toward zero where data is missing or not yet reported. Filtering out missing/zero values before plotting or ranking is worth considering when refining the analysis.

## Key Findings & Visualizations

### 1. GDP Growth Rate Distribution & Country Comparison (2025)
* **Distribution:** Most countries cluster around moderate growth (**~0.5% to 2.5%**, peaking near **1%–1.5%**), with positive skewness and a high-growth outlier near **7.5%**.
* **Country Comparison:** **India** leads among the compared countries (**7.6%**), with solid growth across major Asian economies such as **India**, **Indonesia**, and **China**, while several developed economies (**UK**, **Italy**, **Germany**, **Japan**, **Korea**) show slower growth (with **Germany** near **0.25%**).

*(Optional: Add your chart image, e.g., `![2025 GDP Growth Distribution](images/gdp_growth_2025.png)`)*

### 2. Population Distribution & Top Countries (2016–2025)
* **Distribution:** Country populations are heavily concentrated **below 200 million**, producing strong positive skewness due to extreme outliers above **1 billion** (**India** and **China**).
* **Top 5 Most Populated Countries (2025):**
  1. **India** (~1.464 billion)
  2. **China** (~1.407 billion)
  3. **United States** (~341.8 million)
  4. **Indonesia** (~285.7 million)
  5. **Brazil** (~212.8 million)



## Project Structure

```text
├── World_Indicator.csv
├── Task_01.ipynb          # Main analysis and visualization notebook
├── images/                # Exported charts (optional)
└── README.md
