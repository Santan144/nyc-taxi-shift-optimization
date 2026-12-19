# NYC Taxi Shift & Revenue Optimization Analysis

**Tools:** Google Sheets, Tableau, Google Slides

**Dataset:** 208,658 cleaned NYC TLC trip records (Tuesday & Thursday)  

**Deliverables:** Presentation Deck (`PDF`), Full Workbook (`Google Sheets`)

## Resources & Files
* 📊 **[View Full Analysis Workbook (Google Sheets)](https://docs.google.com/spreadsheets/d/1aIaMk6TUU7BDRBx3XqIBb2tH5wm04k5iy4hFnUOtxx8/edit?usp=sharing)** — Contains all four tabs (`Analysis_Summary`, `Raw_Data`, `Cleaned_Data`, and `Cleaning_Log`).
* 📄 **Presentation Slides (`PDF`)** — Included in this repository above.

## Overview
Taxi drivers and fleet managers face a constant trade-off between **passenger volume** and **hourly earning efficiency**. High-demand windows often bring heavy traffic congestion that lowers hourly pay, while quieter periods can offer faster rides with fewer pickups. This capstone evaluates real NYC trip data to identify when and under what ride profiles drivers maximize revenue per hour.

## Workbook Structure
* **`Analysis_Summary`** *(placed first for immediate review)* — Executive KPIs, grouped tables, and shift takeaways
* **`Raw_Data`** — Uncleaned source records
* **`Cleaned_Data`** — Validated trip records (`208,658` trips)
* **`Cleaning_Log`** — Record of removed/corrected anomalies, outliers, and filtering rules

## Key Findings
* **Morning Rush (`6–9 AM`) drives volume:** `101,015` trips, `13.65` min average duration, **`$75.19/hr`**.
* **Midday (`10 AM–3 PM`) takes a congestion hit:** `86,844` trips, slower `15.52` min average duration, **`$69.43/hr`**.
* **Late Night (`12–5 AM`) maximizes hourly pace:** `20,787` trips, fast `11.29` min average duration, **`$106.01/hr`**.
* **Trip category beats ticket size:**
  * **Airport / Flat-Rate Transfers** (`RatecodeID` 2 & 3): **`$141.64/hr`** (`$67.95` avg fare, `4,097` trips)
  * **Short Urban Hops** (`<10` min): **`$95.16/hr`** (`$8.05` avg fare, `86,086` trips)
  * **Long-Distance City Trips** (`>25` min): **`$66.02/hr`** (`$39.98` avg fare)
  * **Standard Urban Trips** (`10–25` min): **`$61.29/hr`** (`$15.82` avg fare, `96,314` trips)
* **Weekday comparison:** Tuesday outperformed Thursday (**`$79.35/hr`** vs. **`$70.59/hr`**) on faster turnover (`13.44` vs. `15.39` min avg), despite Thursday's slightly higher average fare (`$16.13` vs. `$15.28`).

## Recommendations
1. **Tier fleet coverage by clock:** Staff heavily for Morning Rush (`6–9 AM`) volume, then run a leaner Late Night (`12–5 AM`) crew to capture high hourly earnings without oversaturating streets.
2. **Favor quick turnovers in Midday gridlock:** Prioritize short urban hops in dense corridors over getting stuck in long metered cross-town rides.
3. **Position near airport/flat-rate hubs:** Stage drivers for high-efficiency transfers during peak travel windows.
