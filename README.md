![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Star%20Schema-0284C7?style=flat-square)
![Data Scale](https://img.shields.io/badge/Observations-2.52M%20Rows-10B981?style=flat-square)
![Stations](https://img.shields.io/badge/CAAQMS%20Monitors-36%20Stations-6366F1?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-64748B?style=flat-square)


# Delhi Air Quality: Where and When to Act

An end-to-end environmental data engineering, statistical validation, and Power BI analytics suite examining **eight years (2018–2025) of hourly air quality data** across **36 monitoring stations in Delhi** (`2,524,608` hourly observations). Built with **Python, MySQL, Excel, and Power BI**, it answers two policy questions—**where** in Delhi the air is worst, and **when** it is worst—so enforcement and public health budgets can target the right zones and windows.

**Author:** Mohammadzulnoon Attar

---

## Interactive Power BI Executive Suite (3 Pages)

Built on a conformed star schema over the `delhi_aqi` MySQL warehouse (`vw_daily_station_metrics`, `vw_hourly_diurnal_profile`, `Dim_Date`, and `stations`), featuring synced cross-page slicers (`Year`, `Season`, `Agency`, `8 Yr Panel`):

### 1. Executive Overview — Regulatory Compliance & Seasonal Trajectory
![Power BI Page 1 - Executive Overview](powerbi/page1_executive_overview.png)
- **Top-Line Compliance KPIs:** Tracks **103.53 µg/m³** all-station mean PM2.5, **57.39%** all-station NAAQS breach rate (`61.4%` on ≥18-hour validated station-days), **6.44x** November-vs-August spike ratio, and **7,028** severe station-days (`>250 µg/m³`).
- **96-Month Trajectory & Annual Severity Bands:** Benchmarks monthly mean PM2.5 against the `60 µg/m³` CPCB 24-hour NAAQS limit and decomposes each year (`2018–2025`) across CPCB severity categories (`Good` to `Severe`).

### 2. Pollutants & Diurnal Dynamics — Traffic Trapping & Meteorology
![Power BI Page 2 - Pollutants and Diurnal](powerbi/page2_pollutants_diurnal.png)
- **Diurnal Rush-Hour & Nocturnal Trapping Profile:** Dual-axis comparison of hourly mean `NO₂` vs. `PM2.5`, isolating the `08:00–09:00` morning traffic bump, `14:00–16:00` boundary-layer ventilation trough, and `20:00–23:00` nocturnal inversion peak.
- **Meteorological Stagnation & 96-Month Heatmap:** Maps wind speed (`m/s`) against `PM2.5` across Delhi's four meteorological seasons and visualizes month-by-year intensity from `2018` to `2025` (including the Spring 2020 lockdown dip to `45–58 µg/m³`).

### 3. Station Audit — Hotspot Ranking & Sensor Uptime Ledger
![Power BI Page 3 - Station Audit](powerbi/page3_station_audit.png)
- **36-Station Severity Ranking & Uptime Audit:** Ranks all 36 CAAQMS monitors (`Jahangirpuri` at `130.24 µg/m³` and `Anand Vihar` at `129.70 µg/m³` leading) alongside regulatory `Breach %`, `Severe Days`, and conditional `Uptime %` shading to distinguish genuine air-quality shifts from sensor downtime gaps (such as `Burari Crossing` at `66.0%` uptime).

---

## Key Statistical Findings (SQL & Python Pipeline)

| Finding | Result |
| --- | --- |
| Station-days above the national daily limit (`60 µg/m³`, ≥18h valid days) | **61.4%** (`57.39%` across all valid station-days) |
| Station-days above the WHO guideline (`15 µg/m³`) | **98.5%** |
| Mean daily PM2.5 (`≥18h` validated days / all valid station-days) | **104.7 µg/m³** / **103.53 µg/m³** |
| Worst month against best month | **November 220.9** against **August 35.5** (**6.2x**; **6.44x** across all valid days) |
| Worst stations (2023–2025 / 8-year all-station ranking) | **Anand Vihar** (`130.0` / `129.70`), **Jahangirpuri** (`129.0` / `130.24`), **Wazirpur** (`125.8` / `121.10`), **Bawana** (`124.1` / `123.13`), **Mundka** (`120.7` / `121.98`) |
| Trend on a fixed 25-station panel (`≥75%` annual coverage) | **118.1 µg/m³** in 2018 to **99.6 µg/m³** in 2025 (**down 15.7%**) |
| 2020 lockdown window (`25 Mar` to `31 May`, 19-station panel) | **48.2** against **82.0** in other years (**down 41.2%**, 95% CI: `36.0%` to `46.8%`) |
| Winter hourly peak | **22:00 to 23:00** (**249.0 µg/m³**) |
| Winter PM2.5 in low wind (`<0.5 m/s`) vs. high wind (`≥2.5 m/s`) | **234 µg/m³** against **156 µg/m³** (**+50%** in calm conditions) |
| Worst single day | **18 November 2024** (**585.0 µg/m³** city-wide mean) |
| November to January concentration | **25.5% of days** account for **49.0% of total exposure** |

---

## Recommendations: Where and When to Act

Based on the 2018 to 2025 evidence, enforcement and public health budgets should shift from year-round broad measures to targeted interventions:

- **Target the Top 5 Industrial and Transit Hotspots (Where):** Concentrate permanent dust suppression, industrial emission audits, and mechanized road sweeping in **Anand Vihar, Jahangirpuri, Wazirpur, Bawana, and Mundka**, which consistently exceed `120 µg/m³` (more than 2x the national daily limit).
- **Front-Load GRAP Resources into a 90-Day Window (When):** Because **November to January accounts for 49.0% of annual exposure** in just 25.5% of the year, pre-deploy Graded Response Action Plan (GRAP) enforcement teams by mid-October rather than reacting after AQI crosses severe thresholds.
- **Enforce Nighttime Emission Controls (Time of Day):** Winter PM2.5 peaks between **22:00 and 23:00 (`249.0 µg/m³`)** due to nocturnal boundary-layer trapping and heavy commercial vehicle entry. Shifting heavy freight bans and biomass-burning patrols to evening/night hours targets the worst exposure window.
- **Trigger Preemptive Alerts on Low-Wind Forecasts (Meteorology):** With winter PM2.5 jumping 50% in calm conditions (**`234 µg/m³` under `0.5 m/s`** vs. **`156 µg/m³` at `2.5+ m/s`**), municipal authorities should pair CPCB readings with 48-hour wind-speed forecasts to issue early school and construction advisories.
- **Audit Under-Reporting Monitors Before Policy Scoring (Data Governance):** Track station-level uptime (`Uptime %` in Page 3 of the Power BI suite) alongside concentration trends so sensor outages (e.g., **Burari Crossing at `66.0%` uptime**) are not mistaken for localized air-quality improvements.

---

## Statistical & Diagnostic Charts (Python / Matplotlib)

### Where to Act: Chronic Pollution Hotspots (2023 to 2025)
![Station Ranking](charts/01_station_ranking.png)

### When to Act: Seasonal & Hourly Exposure Peaks
![Monthly PM2.5 Profile](charts/02_monthly_profile.png)
![Hourly PM2.5 Profile](charts/03_hourly_profile.png)

### Statistical Validation: 2020 Lockdown Impact (10,000-Iteration Bootstrap)
![Lockdown Bootstrap](charts/09_lockdown_bootstrap.png)

<details>
<summary><b>View All Additional Python Diagnostic Charts (Yearly Trend, Wind Speed, Worst Days & Rolling Mean)</b></summary>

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

---

## Data

- **Source:** Central Pollution Control Board (CPCB) hourly station exports, 2018 to 2025.
- **Size:** 288 CSV files (one per station per year), 2,524,608 hourly rows, 36 stations across 4 operating agencies (`DPCC`, `CPCB`, `IITM`, `IMD`).
- **Main variables:** `PM2.5` (`µg/m³`) as primary pollutant; `PM10`, `NO₂`, `CO`, temperature, relative humidity, and wind speed (`m/s`) as supporting analytical variables.
- **Not included in this repository:** Raw files are excluded due to size. Download them and place under `data/<year>/` following `site_<id>_<Station>_Delhi_<Agency>_1Hr.csv`.

---

## Method in Brief

1. **Combine and clean (`load_data.py`):** Merges all 288 CSVs into one standardized dataset. Unreadable values become `NULL`, duplicates are removed, and row-count assertions halt execution on mismatch.
2. **Store in MySQL (`load_to_sql.py`):** Loads into `delhi_aqi` with a composite primary key on `(station_id, obs_time)` to enforce uniqueness at the database layer.
3. **Preserve raw data (`aqi_clean` view):** Turns physically impossible sensor readings into `NULL` and flags suspect rows without mutating raw ingested records.
4. **Daily & BI aggregation layers:** `daily_pm25` retains station-days with `≥18` of 24 valid hours (`94,315` of `105,192` station-days) for strict statistical analysis, while Power BI views (`vw_daily_station_metrics`, `vw_hourly_diurnal_profile`) power interactive cross-filtering and uptime auditing.
5. **Fixed panel trend:** Longitudinal trends (`2018–2025`) evaluate only the 25 stations with `≥75%` hourly PM2.5 coverage in every year to eliminate station-addition bias.
6. **Lockdown comparison & bootstrap uncertainty:** Compares `25 Mar–31 May` across years on a balanced 19-station panel, resampling stations 10,000 times (`seed = 42`) to derive a 95% confidence interval (`36.0%` to `46.8%` reduction).
7. **Robustness (`sensitivity.py`):** Varies coverage thresholds one at a time to verify that headline policy conclusions remain stable.

Missing readings are preserved as `NULL` and never imputed as zero.

---

## Project Structure

```text
delhi-air-quality/
├── data/
│   ├── 2018/ ... 2025/                  # raw CPCB files (not committed)
│   └── processed/
│       └── delhi_aqi_2018_2025.csv      # combined output of load_data.py
├── sql/                                 # schema, aqi_clean view, daily_pm25 table, BI views, queries Q1–Q10
├── powerbi/
│   ├── Delhi_AQI_Compliance.pbix        # 3-page Power BI executive dashboard & DAX star schema
│   ├── page1_executive_overview.png     # Page 1 export
│   ├── page2_pollutants_diurnal.png     # Page 2 export
│   └── page3_station_audit.png          # Page 3 export
├── excel/                               # exported query tables
├── charts/                              # Python/Matplotlib PNG figures (01 to 09)
├── load_data.py
├── load_to_sql.py
├── audit.py
├── sensitivity.py
├── lockdown_bootstrap.py
├── charts.py
├── requirements.txt
└── README.md
```

---

## How to Run

**Requirements:** Python 3.10+, MySQL 8.0+, Power BI Desktop (to open `.pbix`), and the packages in `requirements.txt` (`pandas`, `numpy`, `matplotlib`, `sqlalchemy`, `pymysql`).

```bash
python -m venv myenv
myenv\Scripts\activate          # Linux/macOS: source myenv/bin/activate
pip install -r requirements.txt

python load_data.py              # Combine the 288 CPCB files into one CSV
# Run sql/01_schema.sql in MySQL
python load_to_sql.py            # Load 2.52M rows into MySQL (prompts securely for password)
