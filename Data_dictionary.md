# Data Dictionary — GSBA 594 European Soccer Injury & Workload Analytics

**Master Dataset:** `merged_injury_workload.parquet` (14,792 injury events | 2020–2025)  
**Excel Workbook:** `cleaned_soccer_analytics_data.xlsx` (3 tabs: `Merged_Injury_Workload`, `Cleaned_Injuries_Only`, `StatsBomb_Tactical_Load`)

---

## 1. Identifiers & Player Metadata (Sources 1 & 2)

| Variable | Type | Source | Description |
| :--- | :--- | :--- | :--- |
| `player_id` | Integer | Transfermarkt | Unique player identifier key used for relational joins. |
| `player_name` | String | European Injuries | Full name of the injured player. |
| `player_clean` | String | Engineered | Accent-stripped, lowercase normalized name used for entity resolution across datasets. |
| `club` | String | European Injuries | Club name at the time of injury (e.g., Barcelona, Chelsea, Real Madrid). |
| `age` | Float | European Injuries | Player's chronological age (in years) on the date of injury onset. |
| `position` | String | European Injuries | Specific tactical role (e.g., Centre-Back, Left Winger, Central Midfield). |
| `macro_position` | Categorical | Engineered | Standardized 4-level position grouping: `GK`, `DEF`, `MID`, `FWD`. |

---

## 2. Injury & Clinical Outcome Variables (Source 1)

| Variable | Type | Source | Description |
| :--- | :--- | :--- | :--- |
| `injury` | String | European Injuries | Raw medical diagnosis text (e.g., `Hamstring injury`, `Cruciate ligament tear`). |
| `injury_tier` | Categorical | Engineered (NLP) | Clinical severity & mechanism classification: `Soft_Tissue_Workload`, `Severe_Structural`, `Contact_Knock`, `Illness`, or `Other`. |
| `injury_from` | Date | European Injuries | Start date of the injury absence (`YYYY-MM-DD`). |
| `injury_until` | Date | European Injuries | Return-to-fitness date (`YYYY-MM-DD`). |
| `days` | Integer | Engineered (Regex) | Total calendar days sidelined (parsed from raw text strings; primary target for Gamma GLM). |
| `games_missed` | Integer | European Injuries | Number of official competitive matches missed during the injury spell. |
| `severe_absence` | Binary (0/1) | Engineered | Target variable for Random Forest classification: `1` if `days >= 28` (4+ weeks out), `0` otherwise. |

---

## 3. Rolling Workload & Financial Exposure Variables (Source 2 — Leakage-Free)

| Variable | Type | Source | Description |
| :--- | :--- | :--- | :--- |
| `mins_last_30d` | Float | Transfermarkt / Engineered | Cumulative competitive match minutes played in the 30 days strictly prior to `injury_from` (via backward `merge_asof`). |
| `matches_last_30d` | Integer | Transfermarkt / Engineered | Number of official appearances in the 30 days strictly prior to `injury_from`. |
| `days_since_last_match` | Float | Transfermarkt / Engineered | Recovery/rest days elapsed between the player's last pre-injury match and `injury_from`. |
| `market_value_in_eur` | Float | Transfermarkt | Point-in-time player transfer valuation (EUR) immediately preceding the injury date. |
| `est_sunk_salary_eur` | Float | Engineered | Estimated direct wage sunk cost (EUR) incurred while sidelined, proxied from valuation-implied annual salary prorated by `days`. |

---

## 4. On-Pitch Tactical Intensity Benchmark (Source 3 — `StatsBomb_Tactical_Load` Tab)

| Variable | Type | Source | Description |
| :--- | :--- | :--- | :--- |
| `position` | String | StatsBomb Open Data | On-pitch tactical position recorded in event-level match logs. |
| `matches_sampled` | Integer | StatsBomb Open Data | Number of player-match appearances aggregated from StatsBomb competition data. |
| `actions_per_match` | Float | Engineered | Mean high-intensity on-pitch actions per match (`Pressure`, `Carry`, `Duel`, `Ball Recovery`, `Shot`). |
