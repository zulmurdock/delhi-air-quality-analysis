# Delhi Air Quality: Where and When to Act

An analysis of eight years of hourly PM2.5 data from Delhi's monitoring stations, built with Python, MySQL and Excel. It answers two questions: **where** in Delhi the air is worst, and **when** it is worst, so that action can be aimed at the right place and the right time.

**Author:** Mohammadzulnoon Attar

---

## Interactive Power BI Executive Suite (3 Pages)

Built on a conformed star schema over the `delhi_aqi` MySQL warehouse (`vw_daily_station_metrics`, `vw_hourly_diurnal_profile`, `Dim_Date`, and `stations`), featuring synced cross-page slicers (`Year`, `Season`, `Agency`, `8 Yr Panel`)[cite: 1, 2, 3]:

### 1. Executive Overview — Regulatory Compliance & Seasonal Trajectory
![Power BI Page 1 - Executive Overview](powerbi/page1_executive_overview.png)
- **Top-Line Compliance KPIs:** Tracks **103.53 µg/m³** all-station mean PM2.5, **57.39%** all-station NAAQS breach rate (`61.4%` on ≥18-hour validated station-days), **6.44x** November-vs-August spike ratio, and **7,028** severe station-days (`>250 µg/m³`)[cite: 1].
- **96-Month Trajectory & Annual Severity Bands:** Benchmarks monthly mean PM2.5 against the `60 µg/m³` CPCB 24-hour NAAQS limit and decomposes each year (`2018–2025`) across CPCB severity categories (`Good` to `Severe`)[cite: 1].

### 2. Pollutants & Diurnal Dynamics — Traffic Trapping & Meteorology
![Power BI Page 2 - Pollutants and Diurnal](powerbi/page2_pollutants_diurnal.png)
- **Diurnal Rush-Hour & Nocturnal Trapping Profile:** Dual-axis comparison of hourly mean `NO₂` vs. `PM2.5`, isolating the `08:00–09:00` morning traffic bump, `14:00–16:00` boundary-layer ventilation trough, and `20:00–23:00` nocturnal inversion peak[cite: 2].
- **Meteorological Stagnation & 96-Month Heatmap:** Maps wind speed (`m/s`) against `PM2.5` across Delhi's four meteorological seasons and visualizes month-by-year intensity from `2018` to `2025` (including the Spring 2020 lockdown dip to `45–58 µg/m³`)[cite: 2].

### 3. Station Audit — Hotspot Ranking & Sensor Uptime Ledger
![Power BI Page 3 - Station Audit](powerbi/page3_station_audit.png)
- **36-Station Severity Ranking & Uptime Audit:** Ranks all 36 CAAQMS monitors (`Jahangirpuri` at `130.24 µg/m³` and `Anand Vihar` at `129.70 µg/m³` leading) alongside regulatory `Breach %`, `Severe Days`, and conditional `Uptime %` shading to distinguish genuine air-quality shifts from sensor downtime gaps (such as `Burari Crossing` at `66.0%` uptime).

---

## Key findings

| Finding | Result |
| --- | --- |
| Station-days above the national daily limit (60 µg/m³) | 61.4% |
| Station-days above the WHO guideline (15 µg/m³) | 98.5% |
| Mean daily PM2.5 | 104.7 µg/m³ |
| Worst month against best month | November 220.9 against August 35.5 (6.2 times) |
| Worst stations | Anand Vihar 130.0, Jahangirpuri 129.0, Wazirpur 125.8, Bawana 124.1, Mundka 120.7 |
| Trend on a fixed 25-station panel | 118.1 in 2018 to 99.6 in 2025 (down 15.7%) |
| 2020 lockdown window (25 Mar to 31 May) | 48.2 against 82.0 in other years (down 41.2%, 95% interval 36.0% to 46.8%) |
| Winter hourly peak | 22:00 to 23:00 (249.0 µg/m³) |
| Winter PM2.5 in low wind (under 0.5 m/s) against high wind (2.5 m/s and above) | 234 against 156 |
| Worst day | 18 November 2024 (585.0 µg/m³ city-wide mean) |
| November to January | 25.5% of days but 49.0% of total exposure |


## Recommendations: Where and When to Act

Based on the 2018 to 2025 evidence, enforcement and public health budgets should shift from year-round broad measures to targeted interventions:

* **Target the Top 5 Industrial and Transit Hotspots (Where):** Concentrate permanent dust suppression, industrial emission audits, and mechanized road sweeping in **Anand Vihar, Jahangirpuri, Wazirpur, Bawana, and Mundka**, which consistently exceed 120 µg/m³ (more than 2x the national limit).
* **Front-Load GRAP Resources into a 90-Day Window (When):** Because **November to January accounts for 49.0% of annual exposure** in just 25.5% of the year, pre-deploy Graded Response Action Plan (GRAP) enforcement teams by mid-October rather than reacting after AQI crosses severe thresholds.
* **Enforce Nighttime Emission Controls (Time of Day):** Winter PM2.5 peaks between **22:00 and 23:00 (249.0 µg/m³)** due to nocturnal boundary-layer trapping and heavy commercial vehicle entry. Shifting heavy freight bans and biomass-burning patrols to evening/night hours targets the worst exposure window.
* **Trigger Preemptive Alerts on Low-Wind Forecasts (Meteorology):** With winter PM2.5 jumping 50% in calm conditions (**234 µg/m³ under 0.5 m/s** vs. **156 µg/m³ at 2.5+ m/s**), municipal authorities should pair CPCB readings with 48-hour wind-speed forecasts to issue early school and construction advisories.

## Visual Highlights

### Where to Act: Chronic Pollution Hotspots (2023 to 2025)
![Station Ranking](charts/01_station_ranking.png)

### When to Act: Seasonal & Hourly Exposure Peaks
![Monthly PM2.5 Profile](charts/02_monthly_profile.png)
![Hourly PM2.5 Profile](charts/03_hourly_profile.png)

### Statistical Validation: 2020 Lockdown Impact (10,000-Iteration Bootstrap)
![Lockdown Bootstrap](charts/09_lockdown_bootstrap.png)

<details>
<summary><b>View All Additional Charts (Yearly Trend, Wind Speed, Worst Days & Rolling Mean)</b></summary>

#### Fixed 25-Station Panel Trend (2018 to 2025)
![Yearly Change](charts/04_yearly_change.png)

#### 2020 Lockdown Window Comparison
![Lockdown Window](charts/05_lockdown_window.png)

#### Impact of Wind Speed on Winter PM2.5
![Wind Speed Impact](charts/06_wind_speed.png)

#### Extreme Air Emergency Dates
![Worst Days](charts/07_worst_days.png)

#### Multi-Day Episode Persistence (7-Day Rolling Mean)
![Rolling 7-Day Mean](charts/08_rolling_7day.png)

</details>


## Data

- **Source:** Central Pollution Control Board (CPCB) hourly station exports, 2018 to 2025.
- **Size:** 288 CSV files (one per station per year), 2,524,608 hourly rows, 36 stations.
- **Main variable:** PM2.5 in µg/m³. PM10, CO, temperature, humidity and wind speed are used as supporting variables.
- **Not included in this repository.** The raw files are large. Download them and place them under `data/<year>/`. File names follow the pattern `site_<id>_<Station>_Delhi_<Agency>_1Hr.csv`.

## Method in brief

1. **Combine and clean** the 288 files into one table. Unreadable values become missing, duplicates are removed, and checks stop the script if counts are wrong.
2. **Store in MySQL** with a composite primary key on station and time, so a duplicate reading cannot exist.
3. **Never edit the raw data.** A view called `aqi_clean` turns impossible values into missing and flags suspect rows.
4. **Daily table.** `daily_pm25` keeps station-days with at least 18 of 24 hours of data (94,315 of 105,192).
5. **Fixed panel.** Trends use only the 25 stations with at least 75% of PM2.5 hours in every year, so the same stations are compared over time.
6. **Lockdown comparison.** The same calendar window is compared across years, using the 19 stations with enough data in every year.
7. **Uncertainty.** A bootstrap resamples the 19 stations 10,000 times (seed 42) to give a 95% interval.
8. **Robustness.** A sensitivity script changes one threshold at a time and checks that the headline results hold.

Missing readings are kept as missing and never treated as zero.

## Project structure

    delhi-air-quality/
      data/
        2018/ ... 2025/           raw CPCB files (not committed)
        processed/
          delhi_aqi_2018_2025.csv combined output of load_data.py
      sql/                        schema, aqi_clean view, daily_pm25 table, queries Q1 to Q10
      ├── powerbi/
    │   ├── Delhi_AQI_Compliance.pbix        # 3-page Power BI executive dashboard & DAX star schema
    │   ├── page1_executive_overview.png     # Page 1 export
    │   ├── page2_pollutants_diurnal.png     # Page 2 export
    │   └── page3_station_audit.png          # Page 3 export
      excel/                      exported query tables
      charts/                     PNG figures
      load_data.py
      load_to_sql.py
      audit.py
      sensitivity.py
      lockdown_bootstrap.py
      charts.py
      requirements.txt
      README.md

## How to run

**Requirements:** Python 3.10 or newer, MySQL 8, and the packages in `requirements.txt` (pandas, numpy, matplotlib, sqlalchemy, pymysql).

    python -m venv myenv
    myenv\Scripts\activate          (Linux or Mac: source myenv/bin/activate)
    pip install -r requirements.txt

    python load_data.py              # combine the 288 files into one CSV
    (run sql/01_schema.sql in MySQL)
    python load_to_sql.py          # load into MySQL (asks for the password)
    (run sql/02_clean_and_daily.sql, then the queries in sql/03_queries.sql)
    python audit.py                  # data quality checks
    python sensitivity.py            # threshold robustness check
    python lockdown_bootstrap.py     # lockdown change with 95% interval
    python charts.py                 # figures

The database password is requested at run time and is never stored in the code.

## Business Questions Answered (SQL Queries)

| Query | Business / Policy Question | Decision Enabled |
| --- | --- | --- |
| Q1 | What share of station-days breach NAAQS (60 µg/m³) and WHO (15 µg/m³) compliance limits? | Establishes baseline regulatory non-compliance across the city |
| Q2 | Which monitoring zones represent chronic pollution hotspots (2023 to 2025)? | Prioritizes inspection budgets and localized remediation to the top 5 stations |
| Q3 | How does pollution load vary by month across the annual cycle? | Guides seasonal budgeting and pre-winter resource staging |
| Q4 | At what hours of the day does PM2.5 peak in winter versus monsoon? | Optimizes heavy-vehicle entry windows, night patrols, and public health advisories |
| Q5 | Is Delhi's air quality structurally improving on a consistent 25-station panel? | Evaluates long-term policy effectiveness without station-addition bias |
| Q6 | How much did PM2.5 drop when traffic and industrial activity halted during the 2020 lockdown? | Benchmarks the maximum achievable reduction from local anthropogenic sources |
| Q7 | How strongly do low wind speeds amplify winter PM2.5 concentrations? | Supports weather-linked early warning triggers before severe spikes hit |
| Q8 | Which historical dates recorded extreme city-wide air emergencies? | Benchmarks worst-case hospital and emergency response capacity |
| Q9 | Do severe pollution events occur as isolated spikes or multi-day episodes (7-day rolling mean)? | Determines whether short-term advisories or sustained multi-day bans are needed |
| Q10 | What share of total annual exposure is concentrated in the peak winter months? | Quantifies the ROI of focusing enforcement on the Nov to Jan window |

## Limitations

- The lockdown result is an **association, not proof of cause**. Weather and other differences between years are not adjusted for.
- The 75% coverage rule and the 18-hour rule are judgement calls. The sensitivity script tests alternatives, but they are not unique.
- The fixed panel covers 25 of 36 stations, so trend results describe those stations.
- The station ranking chart uses 2023 to 2025 means for the 35 stations with data in that period.
- Station readings do not equal each person's exposure.
- Only PM2.5 is analysed in depth. Other pollutants answer different questions and are measured at fewer stations.

## Possible next steps

- Adjust for weather (wind, rain, temperature) to separate the lockdown effect from meteorology.
- Extend the analysis to other pollutants and other cities.
- Publish an interactive Power BI version of the dashboard.

## Data source and licence

Data: Central Pollution Control Board (CPCB), Government of India. Check CPCB's terms before redistributing the raw files.

Code in this repository is licensed under the [MIT License](LICENSE).
