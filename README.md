# ✈️ SFO Air Traffic Performance and Landing Dynamics (1999–2025)

## 📌 Project Overview
This project performs an in-depth analysis of nearly three decades of historical aircraft landing data at San Francisco International Airport (SFO). By exploring patterns from 1999 to 2025, we uncover aviation trends, seasonal fluctuations, and the market dominance of various airlines and manufacturers, providing actionable insights into SFO's operational landscape.

## 🎯 Project Objectives
* **Analyze airline traffic dominance** at SFO.
* **Evaluate recovery patterns** following global economic cycles (9/11, 2008 Crisis, COVID-19).
* **Identify seasonal landing patterns** to assist with staffing and maintenance planning.
* **Assess fleet composition** by manufacturer and aircraft model.
* **Conduct geographical analysis** of flight origins/destinations.
* **Provide data-driven insights** for strategic airport management.

## 🛠 Tools & Technologies
* **Language:** Python (Pandas, Matplotlib, Seaborn)
* **Dataset:** SFO Airport Open Data (Data.gov)
* **Techniques:** Data Cleaning, Feature Engineering, Exploratory Data Analysis (EDA), Time-Series Analysis.

## 🧹 Data Cleaning & Preprocessing
To ensure high-quality analysis, the following pipeline was implemented:
* **Cleaning:** Dropped irrelevant columns (`data_as_of`, `data_loaded_at`) and removed duplicates.
* **Imputation:** Hierarchical imputation of missing IATA codes and aircraft versions using modal values by group.
* **Formatting:** Converted `activity_period_start_date` to datetime objects and standardized text (Title Case/Uppercase).
* **Feature Engineering:** * Created time-based features: `year`, `month`, `quarter`.
    * Calculated efficiency metrics: `Weight_Per_Landing`.
    * Binary classification: `Is_International`.

## 📊 Key Findings & Insights
### Market & Fleet Dynamics
* **International vs. Domestic:** SFO operates as a balanced hub with 51.2% international and 48.8% domestic traffic.
* **Airline Dominance:** **United Airlines** maintains a clear leadership position in total landed weight, followed by American Airlines, SkyWest, and Delta.
* **Operational Efficiency:** A shift toward larger, heavier aircraft is evident, with a clear positive correlation (0.28) between the year and `Weight_Per_Landing`.
* **Weight Correlation:** A strong positive correlation (0.96) exists between `landing count` and `total_landed_weight`, confirming that flight frequency directly drives aggregate airport throughput.

### Historical Trends
* **Resilience:** The data illustrates a consistent recovery trend following major disruptions (9/11, 2008 financial crisis, and COVID-19), with strong growth projected through 2025.
* **Seasonality:** Domestic traffic remains high year-round. International segments show distinct peaks: Canada (Spring/Fall) and Asia (Summer).

## 🧠 Types of Analysis
### Descriptive Analysis
* Summarized landing distributions and total weight.
* Visualized fleet hierarchies using Sunburst charts.
* Mapped market share by geographical regions.

### Diagnostic Analysis
* Investigated the impact of global events on landing frequency.
* Analyzed correlations between fleet size, frequency, and weight efficiency.
* Evaluated seasonal variances to diagnose operational bottlenecks.

## 🚀 Potential Future Analysis
* **Predictive Forecasting:** Implementing time-series models (ARIMA/Prophet) to forecast future landing counts and demand.
* **Prescriptive Modeling:** Using optimization algorithms for gate assignment, staffing levels, and runway maintenance scheduling based on predicted traffic patterns.
* **Contingency Planning:** Simulating the impact of future disruptions to develop pre-emptive operational strategies.

## 🏁 Conclusion
SFO exhibits remarkable resilience, functioning as a vital dual-hub for domestic and international travel. The transition toward heavier, more efficient aircraft and the ability to rebound from global economic stressors underscore the airport’s strategic importance. These findings provide a solid foundation for data-driven capacity planning and long-term infrastructure investment.
