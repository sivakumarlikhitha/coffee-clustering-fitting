# Global Coffee Production: Clustering and Trend Fitting (1961–2022)

## Overview

This repository contains the data preparation, exploratory statistics, correlation analysis, K-means clustering, and linear trend fitting analysis for global coffee production across 85 countries/areas and 4 continents from 1961 to 2022 (4,818 country-year records)[cite: 5].

## Dataset

- Source file: `Coffee_Production_1961-2022.csv` (with fallback check for `Coffee_Production_1961-2022(1).csv`)[cite: 5]
- Columns: `Area`, `Year`, `Production.t`, `Area.Harvested`, `Production.Yield`, `Continent`, and `Region`[cite: 5]

## Analysis Workflow (`Assignment_2_Coffee_Clustering_and_Fitting_Final_Check.ipynb`)

- Data Cleaning and Descriptive Statistics: Removes duplicates, converts numerical columns to numeric types, filters non-negative values, and summarises `Production.t`, `Area.Harvested`, and `Production.Yield`[cite: 5].
- Exploratory Visualisations: Plots a logarithmic-scale histogram of `Production.t`, a bar chart of average production by continent, a yearly total production line chart (1961–2022), and a numerical correlation heatmap[cite: 5].
- K-Means Clustering: Aggregates country/area averages (`Mean_Production`, `Mean_Harvested_Area`, `Mean_Yield`), applies `log1p` transformation and `StandardScaler` normalisation, evaluates `k` from 2 to 10 using elbow inertia and silhouette scores, back-scales cluster centres to original units, and predicts cluster assignments for new test profiles[cite: 5].
- Linear Regression and Forecasting: Uses a chronological 80/20 train/test split (1961–2009 training set, 2010–2022 test set), fits a linear regression model across all 62 annual observations, and produces 2023–2027 predictions with 95% confidence and prediction intervals[cite: 5].

## Requirements and Execution

- Python packages: `numpy`, `pandas`, `matplotlib`, `seaborn`, `scikit-learn`, `scipy`, and `jupyter`[cite: 5].
- Place `Assignment_2_Coffee_Clustering_and_Fitting_Final_Check.ipynb` and `Coffee_Production_1961-2022.csv` in the same folder and run all cells in sequence[cite: 5].
