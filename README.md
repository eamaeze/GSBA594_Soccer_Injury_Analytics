# The Multi-Million Dollar Cost of Fixture Congestion: Predictive Injury & Workload Analytics in European Football

**Course:** GSBA 594 – 42H: AI & Machine Learning in Business Analytics (University of San Diego)  
**Author:** [Your Name]  

---

## 1. Executive Summary & Business Problem
Elite European soccer clubs face an escalating financial and competitive crisis driven by fixture congestion and player injuries. According to the **Howden Men's European Football Injury Index**, clubs across Europe's top five leagues suffered over **€3.45 billion** in direct salary sunk costs over five seasons. Furthermore, research in *BMJ Open Sport & Exercise Medicine* estimates that each single drop in final league rank costs top-flight clubs roughly **€4.9 million** in lost broadcast and UEFA prize money, while **FIFPRO's Player Workload Monitoring (PWM) Reports** warn that expanded international calendars and short (<5-day) recovery windows are driving preventable soft-tissue injuries.

### Key Stakeholders
* **Club CFOs & Owners:** Protecting multi-million-euro player assets and minimizing sunk salary losses.
* **Sporting Directors:** Optimizing squad depth investments and transfer valuations using injury-risk adjustments.
* **Medical & Performance Directors:** Establishing quantitative workload thresholds to trigger proactive player rotation.

---

## 2. Multi-Source Data Architecture
This project integrates **three distinct real-world data sources** into a unified, leakage-free analytical dataset of **14,792 injury events** (2020–2025):

1. **European Football Injuries (2020–2025) [Kaggle]:** 15,603 injury records across Europe's Big 5 leagues containing raw diagnoses, days sidelined, games missed, player age, position, and club.
2. **Transfermarkt Relational Database [Kaggle / GitHub]:** Over 1.89 million match-level appearance logs (`minutes_played`, fixture dates) and historical player market valuations (`market_value_in_eur`).
3. **StatsBomb Open Data (`statsbombpy`):** Event-level on-pitch action logs (pressures, carries, duels, ball recoveries, shots) used to benchmark high-intensity tactical workload by positional role.

*(See `DATA_DICTIONARY.md` for complete definitions, data types, and units of all original and engineered variables.)*

---

## 3. Preprocessing & Feature Engineering Pipeline
* **Regex String Parsing & Normalization:** Extracted numeric durations from raw text strings (e.g., `"43 days"` $\rightarrow$ `43`) and normalized accented Unicode player names across datasets.
* **NLP Clinical Categorization:** Classified unstructured medical diagnoses into four business-relevant tiers (`Soft_Tissue_Workload`, `Severe_Structural`, `Contact_Knock`, `Illness`) to isolate fatigue-driven injuries from random contact trauma.
* **Leakage-Free Rolling Workload (`merge_asof`):** Performed backward point-in-time joins strictly prior to each injury onset date (`injury_from`) to compute:
  * `mins_last_30d`: Cumulative match minutes played in the 30 days preceding injury.
  * `days_since_last_match`: Rest days between the player's last pre-injury appearance and injury onset.
  * `est_sunk_salary_eur`: Estimated daily wage amortization proxy multiplied by total days sidelined.

---

## 4. Analytical Methodology & Key Findings

### A. Financial Exposure Analysis
* **Top Sunk-Salary Clubs:** Barcelona (**€133.6M**), Chelsea (**€118.7M**), Real Madrid (**€112.7M**), and Bayern Munich (**€104.3M**) experienced the highest estimated sunk salary costs from injuries.
* **Preventable Workload Share:** Soft-tissue muscular injuries represent **35%–42%** of total injuries among Europe's top clubs.

### B. Gamma Generalized Linear Model (Recovery Duration)
Because injury recovery duration (`days`) is strictly positive and heavily right-skewed, a **Gamma GLM with a log link** was fitted rather than Ordinary Least Squares (OLS):
* **Severe Structural Injuries (ACL/Fractures):** Multiply expected recovery duration by **3.64x** ($p < 0.0001$) relative to contact knocks.
* **Workload & Rest Significance:** Both `mins_last_30d` ($p < 0.0001$) and `days_since_last_match` ($p = 0.0035$) are statistically significant predictors of recovery length.

### C. Random Forest Classification (Severe Absence Risk $\ge 28$ Days)
* A class-balanced **Random Forest Classifier** achieved a **0.722 ROC-AUC** on out-of-sample test data, identifying clinical tier, rolling 30-day minutes, player valuation/usage tier, and age as primary drivers of month-long absences.

---

## 5. Repository Structure
```text
├── GSBA594_Soccer_Injury_Analytics.ipynb   # End-to-end data cleaning, merging, modeling & visualization notebook
├── cleaned_soccer_analytics_data.xlsx      # Multi-tab cleaned dataset (Merged, Injuries, StatsBomb Tactical)
├── merged_injury_workload.parquet          # Full 14,792-row processed modeling dataset
├── DATA_DICTIONARY.md                      # Complete schema & variable documentation
├── chart1_club_sunk_salary.png             # Top 10 clubs by sunk injury salary
├── chart2_injury_tier_financials.png       # Frequency vs. financial cost by clinical tier
├── chart3_rf_feature_importance.png        # Random Forest drivers of severe absences
├── chart4_statsbomb_position_intensity.png # On-pitch high-intensity actions per match by role
└── README.md                               # Project overview, methodology & business insights
