# Global Health & Development Analysis

This project analyzes global health and development indicators using country-level datasets. It explores trends in health outcomes, regional comparisons, and missing-value patterns across countries.

## Files Included

- `Global Health & Development Analysis.ipynb` — main analysis notebook
- `health_indicators.csv` — historical health and development data
- `country_latest.csv` — latest available country statistics
- `indicator_metadata.csv` — metadata for indicators

## Objectives

- Clean and preprocess health datasets
- Analyze missing values and data quality
- Compare indicators across regions
- Study development and health trends

## Tools Used

- Python
- pandas
- Jupyter Notebook
- matplotlib

## Sample Code

```python
import pandas as pd

health = pd.read_csv("health_indicators.csv")
latest = pd.read_csv("country_latest.csv")
meta = pd.read_csv("indicator_metadata.csv")
