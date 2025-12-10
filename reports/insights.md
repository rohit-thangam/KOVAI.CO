# Public Transport Passenger Journeys – Key Insights

This document summarizes the main insights obtained from exploratory analysis of the daily public transport passenger dataset (July 2019 – September 2024).

---

## 1. Clear Difference Between Weekdays and Weekends
Passenger usage is **much higher on weekdays compared to weekends** across all service types.
- Monday to Friday consistently show strong ridership.
- Saturday and Sunday show a noticeable drop.
This indicates that public transport usage is mainly driven by **office work, education, and daily commuting**, confirming a strong **weekly travelling pattern**.

---

## 2. Strong Impact of COVID-19 on Passenger Demand
A sharp fall in passenger journeys is clearly visible during the **2020–2021 period**.
- Compared to 2019, demand dropped significantly.
- From 2022 onward, passenger counts slowly started increasing.
- By 2024, ridership has improved but has not fully returned to pre-COVID levels for some services.
This shows that **external events can strongly affect public transport usage for long periods of time**.

---

## 3. Rapid Route and Local Route Carry Most of the Passengers
Among all service types:
- **Rapid Route** and **Local Route** consistently record the **highest passenger volumes**.
- These two services together contribute the **largest share of total daily journeys**.
This means that any changes or disruptions in these services will have the **biggest impact on overall passenger movement**.

---

## 4. School Service Shows Very Strong Seasonal Behavior
The **School** service behaves very differently from other services.
- Demand is very low during school holidays.
- Demand increases sharply during academic months.
This shows that **school transport is strictly dependent on the academic calendar**, and its demand cannot be treated the same as regular public transport services.

---

## 5. Data Quality Issue Observed in Late 2024
After **19 September 2024**, passenger values drop suddenly to **very small numbers (single digits)** for almost all services.
- This behavior does not match the historical trend.
- It is most likely due to a **data collection or reporting issue**.
To avoid wrong learning by the model, this part of the data was **removed before forecasting**.

---

These insights helped in:
- Selecting a weekly seasonal forecasting model.
- Cleaning abnormal data.
- Choosing a short-term forecasting approach.