<p align="center">
  <img src="assets/header.svg" alt="Amazon India Sales Data Analysis" width="100%" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Pandas-Data%20Cleaning-150458?style=flat-square&logo=pandas&logoColor=white" alt="Pandas" />
  <img src="https://img.shields.io/badge/NumPy-Analysis-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy" />
  <img src="https://img.shields.io/badge/Matplotlib-Visualizations-11557C?style=flat-square" alt="Matplotlib" />
  <img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?style=flat-square&logo=jupyter&logoColor=white" alt="Jupyter" />
</p>

<p align="center">
  <img src="assets/kpi_strip.svg" alt="Key Metrics Summary" width="100%" />
</p>

---

## Overview

Exploratory sales analysis of an Amazon India clothing and accessories report covering **March 31 to June 29, 2022** (~129k raw rows). The goal of this project is to clean a messy real-world sales export, separate valid revenue from cancelled/returned orders, and uncover practical patterns across months, product categories, sizes, cities, and fulfilment methods.

## Animated Daily Revenue Trend (Q2 2022)

<p align="center">
  <img src="charts/sales_trend_animated.gif" alt="Animated Daily Revenue Trend" width="92%" />
</p>

## Data Cleaning Pipeline

Before running any aggregations, several real-world data issues had to be fixed in [`sales_analysis.ipynb`](sales_analysis.ipynb):

| Issue Found | Action Taken | Impact |
| :--- | :--- | :--- |
| Empty export columns (`New`, `PendingS`) + redundant `index` | Dropped all 3 columns | Cleaner schema (18 useful columns) |
| Exact duplicate rows | Removed via `drop_duplicates()` | **959** duplicate rows removed (`128,017` remaining) |
| Mixed date string formats (`04-30-22` and `05-01-2022`) | Parsed with `pd.to_datetime(..., format="mixed")` | Uniform `datetime64` timeline |
| Category typo (`Blazzer`) & city variants (`BANGALORE`, `DELHI`) | Normalized casing/spacing & mapped aliases | Bengaluru volume accurately consolidated |
| Cancelled orders carrying non-null `Amount` (`10,703` rows) | Filtered out cancelled, returned, damaged & `Qty == 0` rows | Prevented overstating net revenue (**107,649** valid orders) |

## Key Findings

- **Monthly sales decline:** Full-month net revenue fell **17.7%** across Q2 — from **INR 25.48M** in April to **INR 23.37M** in May and **INR 20.98M** in June — driven by lower order volume even as average order value edged up from INR 628 to INR 661.
- **Core apparel dominance:** **T-shirts** (49.9%) and **Shirts** (27.1%) generate **77%** of total net revenue. Sizes `M`, `L`, and `XL` account for the majority of units sold.
- **Metro concentration:** **Bengaluru** leads all cities at **INR 7.37M** (10.6% share), followed by Hyderabad (INR 4.98M), Mumbai (INR 3.89M), New Delhi (INR 3.76M), and Chennai (INR 3.23M). The top 10 cities contribute **43.4%** of total revenue.
- **Fulfilment gap:** Merchant-fulfilled orders show a higher cancellation rate (**17.4%**) than Amazon-fulfilled orders (**12.6%**), along with a **5.4%** return rate. Sunday is the highest-grossing day of the week, while Thursday is the slowest.

## Visual Analysis

<details open>
<summary><b>Monthly & Daily Sales Trend</b></summary>
<br/>
<img src="charts/monthly_daily_sales.png" alt="Monthly and Daily Sales" width="100%" />
</details>

<details open>
<summary><b>Top Product Categories & Size Demand</b></summary>
<br/>
<img src="charts/category_and_size.png" alt="Categories and Sizes" width="100%" />
</details>

<details open>
<summary><b>Top 10 Cities by Net Revenue</b></summary>
<br/>
<img src="charts/top_cities.png" alt="Top 10 Cities" width="90%" />
</details>

<details open>
<summary><b>Fulfilment Cancellation Rates & Day-of-Week Pattern</b></summary>
<br/>
<img src="charts/fulfilment_and_weekday.png" alt="Fulfilment and Day of Week" width="100%" />
</details>

## Project Structure

```text
.
├── Amazon Sale Report.csv      # Raw Kaggle dataset
├── sales_analysis.ipynb        # Main notebook (Colab & Jupyter ready)
├── assets/
│   ├── header.svg              # Animated SVG banner
│   └── kpi_strip.svg           # Animated KPI summary cards
├── charts/
│   ├── sales_trend_animated.gif
│   ├── monthly_daily_sales.png
│   ├── category_and_size.png
│   ├── top_cities.png
│   └── fulfilment_and_weekday.png
├── requirements.txt
└── README.md
```

## Running Locally or in Google Colab

```bash
pip install -r requirements.txt
jupyter notebook sales_analysis.ipynb
```

To run in Google Colab, upload `sales_analysis.ipynb` and `Amazon Sale Report.csv` to your Colab session and run all cells.
