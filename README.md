# Analysis of Nuclear Plants Data (PySpark)

> Statistical analysis, preprocessing and visualisation of sensor data from nuclear power plants,
> built with PySpark on Databricks.

## Objective
Nuclear power plants must run efficiently and safely. This project explores a dataset of sensor
measurements (power range, pressure and vibration sensors) to understand how the sensors relate to
each other and how their behaviour differs between normal and abnormal plant states.

## Tech stack
PySpark (DataFrames, `VectorAssembler`, `pyspark.ml.stat.Correlation`), Databricks, pandas, Matplotlib, Seaborn

## Data
One row per measurement: a `Status` label plus 12 sensors
(`Power_range_sensor_1-4`, `Pressure_sensor_1-4`, `Vibration_sensor_1-4`).
Place the CSV in `data/` (not versioned) or upload it to a Databricks volume and set `DATA_PATH`.

## What the notebook does
1. **Loading and schema**: read the CSV with Spark, normalise column names (stray spaces such as `Pressure _sensor_1`).
2. **Preprocessing**: type casting, missing values, duplicates, class balance of `Status`.
3. **Descriptive statistics**: `summary()` for each sensor and mean per `Status`.
4. **Correlation analysis**: sensors assembled into a feature vector, Pearson correlation computed by Spark, heatmap.
5. **Strongest sensor relationships** and **correlation inside each `Status` group**.
6. **Visualisation**: boxplots of every sensor by `Status`, class distribution.

## Key findings
<!-- Fill in after running on the real data, for example: -->
- Most correlated sensors: ...
- Sensors whose distribution changes the most between normal and abnormal states: ...

![Correlation matrix](reports/figures/correlation_matrix.png)

## Getting started
```bash
git clone https://github.com/ismaelzang/nuclear-plant-sensor-analysis.git
cd nuclear-plant-sensor-analysis
pip install -r requirements.txt            # requires Java 17+ for local PySpark
NUCLEAR_DATA=data/nuclear_plants.csv python notebooks/nuclear_plant_analysis.py
```
On Databricks: import `notebooks/nuclear_plant_analysis.py` as a notebook, set `DATA_PATH`, run all cells.

## Next steps
- Train a classifier (Random Forest / gradient boosting with Spark ML) to detect abnormal states.
- Add anomaly detection on the sensor time series if timestamps are available.

## Author
Ismaël Zang - [LinkedIn](https://www.linkedin.com/in/your-profile)
