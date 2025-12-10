# Technical Report: Public Transport Forecasting using Holt-Winters Method

## 1. Objective
The main objective of this project is to **forecast the passenger journeys for the next 7 days** for the following public transport services:
- Local Route
- Light Rail
- Peak Service
- Rapid Route
- School

The dataset contains **daily passenger counts from July 2019 to September 2024**. These forecasts will help in short-term planning and decision making.

---

## 2. Dataset Overview
The dataset is a **daily time series dataset**, where:
- Each row represents one day.
- Each column represents a different service type.
- Passenger counts are numerical and always non-negative.

During data checking, it was observed that **after 19-09-2024**, passenger values dropped to very small numbers (single digits). Since this pattern did not match historical trends, that part of the data was **removed before training the model**.

---

## 3. Why Holt-Winters Algorithm was Chosen
The **Holt-Winters Exponential Smoothing method** was selected for this forecasting task because:

1. The data shows a clear **weekly pattern** (high usage on weekdays and low on weekends).
2. The data contains both **trend and seasonality**.
3. We need only a **short-term forecast (7 days)**.
4. Holt-Winters is:
   - Easy to understand
   - Fast to train
   - Widely used for business time series forecasting

Since each service type is a single numerical column, **separate univariate Holt-Winters models** were trained for each service.

---

## 4. Model Configuration (Parameters Used)
For all five services, the Holt-Winters model was configured with:

- **Trend = Additive**  
  This allows the model to follow an increasing or decreasing pattern in the data.

- **Seasonality = Additive**  
  This allows the model to capture repeating weekly patterns.

- **Seasonal Period = 7**  
  This represents the **7 days in a week**, since ridership changes weekly.

The model automatically calculates three internal parameters during training:

- **Alpha (α)** – controls how quickly the model reacts to new daily values.
- **Beta (β)** – controls how quickly the model adjusts the trend.
- **Gamma (γ)** – controls how quickly weekly seasonal patterns are updated.

These parameters are **automatically optimized by the software** and do not need to be manually set.

---

## 5. Model Training and Validation
To check if the model performs well:

- The **last 30 days of data** were used as a test set.
- The remaining data was used to train the model.
- Forecast accuracy was measured using:
  - **MAE (Mean Absolute Error)**
  - **RMSE (Root Mean Squared Error)**

Since passenger numbers cannot be negative, any negative forecast values were **replaced with zero**.

This validation step ensured that the model gives **reasonable and reliable predictions**.

---

## 6. Final Forecasting
After validation, the model was retrained using the **entire clean dataset** up to 19-09-2024 and used to predict the **next 7 days** for:

- Local Route
- Light Rail
- Peak Service
- Rapid Route
- School

The final forecast is saved in:
- `forecast_results.csv`
- `forecast_visualization.png`

---

## 7. Limitations
- The model only uses **past passenger data**.
- It does not consider **weather, holidays, events, or policy changes**.
- Sudden unexpected events (like COVID-19) cannot be predicted accurately.

However, for **short-term forecasting**, Holt-Winters gives stable and practical results.

---

## 8. Conclusion
In this project, Holt-Winters Exponential Smoothing was successfully used to forecast short-term public transport demand.  
The model captured:
- Daily trends
- Weekly seasonal patterns  
and produced reliable 7-day forecasts for all major service types.

This makes the model suitable for **operational planning and service management**.