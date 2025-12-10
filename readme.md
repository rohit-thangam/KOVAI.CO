# Public Transport Passenger Forecasting – Kovai.co Task

## Project Overview
This project focuses on **analyzing and forecasting daily public transport passenger journeys** by service type using time series techniques.  

## Dataset Information
**File Name:**  
`Daily_Public_Transport_Passenger_Journeys_by_Service_Type_20250603.csv`

**Time Period:** July 2019 to September 2024  
**Frequency:** Daily  
**Service Types:**
- Local Route
- Light Rail
- Peak Service
- Rapid Route
- School
- Other

Each row in the dataset represents the number of passenger journeys for each service on a given day.

Data after **19-09-2024** was excluded from training due to abnormal single-digit values that could distort forecasting results.

---

## Methodology

### 1. Data Preprocessing
- Converted the `Date` column into datetime format.
- Sorted the data chronologically.
- Set `Date` as the time index.
- Enforced daily frequency using `asfreq('D')`.
- Handled missing values in the `Other` column.
- Removed abnormal tail data after 19-09-2024.

### 2. Exploratory Data Analysis (EDA)
- Created **monthly trend plots** for all service types.
- Analyzed **day-of-week patterns** using boxplots.
- Identified weekly seasonality, COVID impact, and service-wise demand behavior.

### 3. Forecasting Model
- **Algorithm Used:** Holt-Winters Exponential Smoothing
- **Trend:** Additive
- **Seasonality:** Additive
- **Seasonal Period:** 7 (weekly)

Separate Holt-Winters models were trained for each service type.

### 4. Model Validation
- Used the **last 30 days** as a test set.
- Evaluated model performance using:
  - MAE (Mean Absolute Error)
  - RMSE (Root Mean Squared Error)
- Negative prediction values were clipped to zero.

### 5. Final Forecast
- Trained the model on the full clean dataset.
- Generated **7-day forecasts** for:
  - Local Route
  - Light Rail
  - Peak Service
  - Rapid Route
  - School

---

## Outputs
- `forecast_results.csv` – 7-day numerical forecast
- `forecast_visualization.png` – Forecast plots
- `insight_trend.png` – Monthly trend analysis
- `insight_dow.png` – Day-of-week distribution
- `reports/insights.md` – Written insights
- `reports/technical_report.md` – Technical explanation of the model

---