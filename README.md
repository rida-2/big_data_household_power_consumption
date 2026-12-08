
# Household Power Consumption Analysis

## Overview
Analysis of individual household electric power consumption using Python and PySpark. The project performs data cleaning, feature engineering, aggregation, pattern analysis, anomaly detection, and energy forecasting.

## Technologies
- Python 3.13
- PySpark 4.x
- Pandas
- Matplotlib
- Apache Spark

## Project Files
- `household_spark.py` – Main script containing the complete analysis.
- `requirements.txt` – Python dependencies required to run the project.

## Requirements
- Python 3.13
- Java JDK 17 or later
- Internet connection for initial dataset download.

## Installation

Install the required Python libraries:

```bash
pip install -r requirements.txt
```

Ensure Java is installed and `JAVA_HOME` is configured.

## Execution

Run the script:

```bash
python household_spark.py
```

The script automatically downloads and extracts the household power consumption dataset if it is not already available.

## Analysis Performed
1. Data loading and cleaning.
2. Feature engineering and data quality analysis.
3. Hourly, daily, and monthly energy aggregation.
4. Rolling averages, lag analysis, and peak consumption ranking.
5. Household consumption patterns by hour, weekday/weekend, and season.
6. Statistical anomaly detection using Z-scores.
7. Energy forecasting using Gradient Boosted Trees (GBT).
8. Model evaluation using RMSE and MAE, compared with a naive baseline.
9. Visualization of consumption patterns and forecasting results.

## Dataset
UCI Machine Learning Repository – Individual Household Electric Power Consumption.

https://archive.ics.uci.edu/dataset/235/individual+household+electric+power+consumption
