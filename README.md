# Climate Period Clustering using Mean Shift

This project applies the **Mean Shift clustering algorithm** to historical global temperature data to identify distinct climate periods. Using monthly average temperature records from the **Global Land Temperatures** dataset, the model groups time periods with similar climate characteristics.

## Objective
To uncover natural groupings in global climate data without predefining the number of clusters, enabling a data-driven view of historical climate patterns.

## Dataset
- **Source:** [Global Land Temperatures - Kaggle](https://www.kaggle.com/datasets/berkeleyearth/climate-change-earth-surface-temperature-data)
- **Features Used:**
  - LandAverageTemperature
  - LandMaxTemperature
  - LandMinTemperature
  - LandAndOceanAverageTemperature
- **Period Covered:** 1750–2015 (monthly data)

## Methodology
1. **Data Preprocessing**
   - Extracted Year and Month from the date column
   - Removed missing values
   - Standardized climate features for uniform scaling
2. **Clustering**
   - Applied Mean Shift to automatically determine the number of clusters
   - Analyzed cluster characteristics using descriptive statistics
3. **Visualization**
   - Plotted climate clusters over time
   - Heatmap showing average climate values for each cluster

## Key Insights
- The algorithm identified distinct periods with similar temperature trends.
- Later years form separate clusters, reflecting modern climate shifts.
- No prior assumption of cluster count was required.

## Tech Stack
- Python, Pandas, NumPy
- Scikit-learn (Mean Shift)
- Matplotlib, Seaborn

## Applications
- Climate trend analysis
- Historical weather pattern comparison
- Supporting climate change research

---
