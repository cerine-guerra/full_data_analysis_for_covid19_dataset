<div align="center">
  <img src="./assets/banner.svg" width="100%" alt="COVID-19 Multi-Dataset Exploratory Data Analysis" />
</div>

---

## 1. Project Introduction

An end-to-end data cleaning, preparation, and exploratory data analysis (EDA) study across **6 COVID-19 datasets** using **Python (Pandas & Matplotlib)** to examine global, regional, and country-level trends in confirmed cases, deaths, recoveries, and testing.

## 2. Datasets Covered

1. `full_grouped.csv` — Daily country-level metrics including province/state detail.
2. `covid_19_clean_complete.csv` — Daily country-level metrics (cleaned aggregate).
3. `country_wise_latest.csv` — Snapshot of latest country-level totals.
4. `day_wise.csv` — Global daily progression.
5. `usa_county_wise.csv` — Daily U.S. county-level breakdown.
6. `worldometer_data.csv` — Global Worldometer summary statistics.

## 3. Analysis Workflow

- **Data Understanding & Cleaning**: Inspected schemas, null values, duplicates, and data types across all six files.
- **Preparation & Aggregation**: Standardized date/numeric types and grouped metrics by WHO region and country.
- **Visualizations**: Built comparative Matplotlib charts covering global daily progression, top-10 affected countries, regional case-fatality rates, active cases by continent, and deaths vs. recoveries scatter analysis.

## 4. Repository Structure

```text
full_data_analysis_for_covid19_dataset/
├── assets/
│   └── banner.svg             # Repository header graphic
├── data cleaning.ipynb        # Jupyter notebook containing full EDA & plots
├── requirements.txt           # Python dependencies
└── LICENSE                    # MIT License
```

## 5. How to Run

```bash
git clone https://github.com/cerine-guerra/full_data_analysis_for_covid19_dataset.git
cd full_data_analysis_for_covid19_dataset
pip install -r requirements.txt
jupyter notebook "data cleaning.ipynb"
```

## 6. License

Licensed under the [MIT License](LICENSE).
