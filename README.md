# Arabica Coffee Quality: Exploratory Data Analysis (EDA)

Exploratory Data Analysis (EDA) of the **Coffee Quality Institute (CQI) Arabica Coffee Dataset** using Python, pandas, NumPy, Matplotlib, and Seaborn.

## Project Goal
To clean, profile, and explore Arabica coffee quality data to understand which sensory, geographical, processing, and defect-related factors are associated with **Total Cup Points**.

## Key Research Questions
1. **Sensory Drivers:** Which sensory features (Aroma, Flavor, Aftertaste, Acidity, Body, Balance, etc.) are most strongly correlated with `Total.Cup.Points`?
2. **Geographic Performance:** Which countries of origin achieve the highest average cup scores?
3. **Processing Impact:** Does the processing method (`Washed / Wet`, `Natural / Dry`, `Pulped natural / honey`, etc.) make a measurable difference in quality?
4. **Environment & Defects:** How are growing altitude and bean defects (`Category.One.Defects`, `Category.Two.Defects`, `Quakers`) related to overall cup score?

## Dataset Overview
- **Source:** [jldbc/coffee-quality-database (GitHub)](https://github.com/jldbc/coffee-quality-database) (CQI Arabica reviews collected in January 2018)
- **Dimensions:** 1,311 raw records → **1,310 cleaned records** and **42 features** (19 numerical, 23 categorical)
- **Key Target Variable:** `Total.Cup.Points` (Range: `59.83` – `90.58`, Mean: `82.18`, Median: `82.50`, Std: `2.69`)
- **Total Missing Values:** 4,182 across 19 columns (notably `Lot.Number` at `79.47%`, `Farm.Name` at `27.18%`, `Mill` at `23.66%`, `Color` at `20.38%`, `Moisture` at `19.24%`, and altitude fields at `~17.33%`)

## Data Cleaning & Quality Audit (Completed So Far)
- Dropped redundant columns (`Unnamed: 0` and `Owner.1`).
- Removed 1 invalid entry where `Total.Cup.Points == 0`.
- Replaced unrealistic `Moisture == 0` values (252 records) with `NaN`.
- Audited numerical distributions, unique categorical cardinalities, and missing-value percentages (with visualizations).
- Flagged formatting inconsistencies in `Altitude`, `Bag.Weight`, `Harvest.Year`, and `unit_of_measurement` (`m` vs. `ft`).
- Identified extreme altitude outliers (`1 m` to `190,164 m`, mean `1,784.55 m` vs. median `1,310.64 m`) that require filtering before correlation analysis.

## Tools & Libraries
- **Python 3**
- **pandas** & **NumPy** — Data loading, cleaning, and statistical profiling
- **Matplotlib** & **Seaborn** — Exploratory visualizations and distribution analysis

## Planned Next Steps
1. Filter/clean unrealistic altitude outliers (`altitude_mean_meters`) and standardize text formats (`Harvest.Year`, `Bag.Weight`).
2. Compute and visualize correlation heatmaps between sensory attributes and `Total.Cup.Points`.
3. Compare average cup scores across top countries of origin and processing methods (with sample-size filtering).
4. Quantify the relationship between altitude, defect counts, and final quality scores.
```[cite: 1]
