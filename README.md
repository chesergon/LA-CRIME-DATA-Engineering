# 🚔 LA Crime Data Analysis (2020–2024)

An end-to-end data analysis project using **Python**, **SQL**, and **Tableau** to explore and visualize crime patterns in Los Angeles from 2020 to 2024 using the LAPD's publicly available crime dataset.

---

## 📁 Project Structure

```
├── datacleaning.ipynb       # Data cleaning and preprocessing
├── datasql.ipynb            # SQL analysis and querying
├── cleaned_crimes.csv       # Cleaned dataset output
├── crimes.db                # SQLite database
└── README.md
```

---

## 📊 Dataset

- **Source:** [LAPD Crime Data 2020–2024](https://data.lacity.org/)
- **File:** `Crime_Data_from_2020_to_2024.csv`
- **Coverage:** Crime incidents reported to the LAPD from 2020 to 2024
- **Key fields:** Date, time, area, crime type, victim demographics, weapon, premise, and investigation status

---

## Data Cleaning (`datacleaning.ipynb`)

### Steps performed:

**1. Initial Exploration**
- Loaded the raw CSV using `pandas`
- Inspected shape, data types, missing values with `.info()`, `.describe()`, `.isna().sum()`

**2. Dropped Irrelevant Columns**
- Removed sparse/unused columns: `Crm Cd 2`, `Crm Cd 3`, `Crm Cd 4`, `Crm Xd 1`

**3. Renamed Columns**
- Renamed all columns from raw LAPD naming conventions to clean snake_case for readability e.g. `DR_NO` → `report_id`, `AREA NAME` → `area_name`

**4. Removed Duplicates**
- Dropped duplicate rows based on `report_id` to ensure one record per crime report

**5. Date & Time Parsing**
- Converted `date_reported` and `date_occurred` to datetime
- Extracted `year`, `month`, `month_name`, `day_of_week` from `date_occurred`
- Parsed `time_occurred` (stored as HHMM integer) into `hour`
- Created `time_of_day` categories: Morning, Afternoon, Evening, Night

**6. Handling Missing Values**
- `victim_sex` → filled nulls with `"X"` (LAPD code for Unknown)
- `victim_descent` → filled nulls with `"O"` (LAPD code for Other/Unknown)
- `victim_age` → replaced `0` with `NaN` (age 0 indicates not recorded)
- `weapon_code/description` → filled nulls with `0` / `"No Weapon"`
- `premise_code/description` → filled nulls with `0` / `"Unknown"`
- `cross_street`, `modus_operandi`, `status_code` → filled with empty string or `"UNK"`

**7. Text Standardization**
- Stripped whitespace and applied `.str.title()` to all text columns for consistency

**8. Decoded LAPD Codes**
- Mapped `victim_descent` letter codes (e.g. `"H"`) to human-readable labels (e.g. `"Hispanic"`) using a custom descent map
- Mapped `victim_sex` codes (`M`, `F`, `X`) to `Male`, `Female`, `Unknown`

**9. Export**
- Saved the cleaned dataset to `cleaned_crimes.csv`

---

##  SQL Analysis (`datasql.ipynb`)

Loaded the cleaned CSV into a **SQLite** database (`crimes.db`) and created indexes on key columns for query performance.

### Indexes Created
```sql
idx_date       ON date_occurred
idx_area       ON area_name
idx_crime      ON crime_code
idx_year       ON year
idx_part       ON day_of_week
```

### Queries & Insights

| # | Query | Purpose |
|---|-------|---------|
| Q1 | Top 10 most common crimes | Identify prevalent crime types |
| Q2 | Crimes per year | Trend analysis over time |
| Q3 | Crimes by area | Identify high-crime neighbourhoods |
| Q4 | Crimes by time of day | When do most crimes occur |
| Q5 | Top 10 weapons used | Most common weapons (excluding none) |
| Q6 | Crimes by day of week | Weekly patterns |
| Q7 | Crimes by hour | Hourly distribution |
| Q8 | Top 10 premises | Where crimes most commonly occur |
| Q9 | Investigation status breakdown | Case resolution rates |
| Q10 | Crimes by victim sex | Gender distribution of victims |

### Summary Statistics
Also computed a single-row summary including:
- Total crimes recorded
- Total unique areas
- Unique crime types
- Date range (earliest to latest)
- Crimes involving a weapon
- Average victim age

---

##  Tableau Visualizations

Interactive dashboards were built in Tableau Public to explore the cleaned data visually.

🔗 **[View the Tableau Dashboard](#)** ← *(replace with your Tableau Public link)*

### Dashboard Overview

**Homepage** — Navigation hub to all dashboards

**Dashboard 1 — Executive Summary**
- Crime trend over time
- Top crime types
- Geographic map of crime by area
- Metric selector (switch between count, weapon involvement, etc.)

**Dashboard 2 — Regional Summary**
- Country/area filter
- Treemap of crime categories
- Sub-region breakdown by state/area
- Horizontal product/category breakdown chart

**Dashboard 3 — Customer Summary** *(adapted for demographic analysis)*
- Victim age and gender breakdown
- Crime distribution by victim descent
- Gender representation across years

> **Note on visualizations:** Screenshots of the dashboards are included below for reference. For full interactivity, use the Tableau Public link above.

### Dashboard Screenshots

| Dashboard | Preview |
|-----------|---------|
| Homepage | *(add screenshot)* |
| Executive Summary | *(add screenshot)* |
| Regional Summary | *(add screenshot)* |

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|------|---------|
| Python (pandas) | Data cleaning and preprocessing |
| SQLite | Structured querying and analysis |
| Jupyter Notebook | Development environment |
| Tableau Public | Interactive data visualization |

---

## ▶️ How to Run

1. Clone this repository
```bash
git clone https://github.com/yourusername/la-crime-analysis.git
cd la-crime-analysis
```

2. Install dependencies
```bash
pip install pandas jupyter
```

3. Download the raw dataset from [LA City Open Data](https://data.lacity.org/) and place it in the root folder as `Crime_Data_from_2020_to_2024.csv`

4. Run the notebooks in order:
```
1. datacleaning.ipynb
2. datasql.ipynb
```

---

## 💡 Key Findings

- Most crimes occur during the **evening and night hours**
- **Vehicle theft and battery** are among the most reported crime types
- Certain LAPD areas consistently report higher crime volumes
- A significant portion of crimes are recorded with **no weapon involved**
- Victim demographics show varied distribution across descent and sex categories

---

## 📌 Notes

- Victim sex coded as `X` and descent coded as `O` follow LAPD's own recording standards for unknown demographics
- The dataset was truncated to 1,000,000 rows for performance during analysis
- Tableau dashboards include navigation actions — clicking the global map navigates directly to the Regional Summary dashboard
