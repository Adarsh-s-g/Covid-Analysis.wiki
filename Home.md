# COVID-19 Data Analysis Project

## Overview

This project analyzes COVID-19 data obtained from the official source. The data cleaning and exploration were performed using SQL, followed by visualizations in Python.

- **Data Source**: WHO
- **Tech Stack**: SQL for cleaning and exploration, Python (Pandas, Matplotlib, Seaborn) for visualization.

## Project Files

| Folder | Description |
|--------|-------------|
| **data/** | Contains the raw data and cleaned SQL data files |
| **sql/** | SQL scripts used for data cleaning, exploration, and table creation |
| **visualizations/** | Python code and Jupyter notebook for generating visualizations |
| **src/** | Python scripts for database connections and visualizations |
| **plots/** | Folder where generated plots are stored |

## Data Cleaning

The raw COVID-19 dataset was processed to handle missing values, incorrect data types, and other data quality issues. The cleaned data was saved as SQL tables for further analysis.

- **SQL Script**: [Link to the `data_cleaning.sql`](../blob/main/sql/data_cleaning.sql)
- **Raw Data**: [Link to `raw_data.csv`](../blob/main/data/raw_data.csv)
- **Cleaned Data**: [Link to `cleaned_data.sql`](../blob/main/data/cleaned_data.sql)

### Key Cleaning Steps:
1. **Handling Missing Values**: Replaced or removed missing data.
2. **Data Type Correction**: Fixed any incorrect data types for consistency.
3. **Outlier Detection**: Removed or flagged outliers affecting the analysis.

## Data Exploration

Once the data was cleaned, SQL queries were used to explore various aspects of the pandemic, including case numbers, recovery rates, and death rates.

- **SQL Script for Exploration**: [Link to `data_exploration.sql`](../blob/main/sql/data_exploration.sql)

### Key Explorations:
1. **Case Rates Over Time**: Analyzed how case rates changed over time.
2. **Region-Wise Comparison**: Compared COVID-19 statistics across different regions.
3. **Recovery and Death Rates**: Measured the trends in recovery and death rates.

## Data Visualization

The exploration results were visualized using Python, enabling a better understanding of the trends. The visualizations were created with libraries like Pandas, Matplotlib, and Seaborn.

- **Jupyter Notebook**: [Link to `covid_visuals.ipynb`](../blob/main/visualizations/covid_visuals.ipynb)
- **Python Visualization Script**: [Link to `visualization.py`](../blob/main/src/visualization.py)

### Key Visualizations:
1. **Daily Case Trends**: A line plot showing the daily increase in COVID-19 cases.
   
   <p align="center">
      <img src="https://github.com/user-attachments/assets/15ce88c1-db44-4593-bd46-c2ef09685c53" width="190">
   </p>

2. **Region-Wise Cases**: A bar chart comparing total cases across different regions.
   
   <p align="center">
      <img src="https://github.com/user-attachments/assets/e852bc40-db61-456e-b5aa-affcb1e93eee" width="190">
   </p>

3. **Recovery vs Death Rates**: A comparative chart of recovery and death rates over time.
   
   <p align="center">
      <img src="https://github.com/user-attachments/assets/357757a8-f9a3-464a-9024-fa80d831bdc1" width="190">
   </p>




