# 🏗️ Pillar 1 — Data Engineering with SQLite

Seven hands-on notebooks covering database design, advanced SQL, analytics, and visualization — all powered by SQLite.

## Quick Start

```bash
pip install -r requirements.txt
jupyter notebook
```

Or click any **Open in Colab** badge below — zero setup required.

## Notebooks

| # | Notebook | Level | Colab |
|---|----------|-------|-------|
| 01 | [Database Normalization: UNF → 3NF](01_database_normalization_UNF_to_3NF.ipynb) | Beginner | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/01_data_engineering/01_database_normalization_UNF_to_3NF.ipynb) |
| 02 | [Advanced SQL Queries & Window Functions](02_advanced_sql_queries_and_window_functions.ipynb) | Beginner | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/01_data_engineering/02_advanced_sql_queries_and_window_functions.ipynb) |
| 03 | [Customer Data Management & Analytics](03_customer_data_management_and_analytics.ipynb) | Intermediate | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/01_data_engineering/03_customer_data_management_and_analytics.ipynb) |
| 04 | [Healthcare Analytics](04_healthcare_analytics_with_sqlite.ipynb) | Intermediate | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/01_data_engineering/04_healthcare_analytics_with_sqlite.ipynb) |
| 05 | [Time Series Analysis & Visualization](05_time_series_analysis_and_visualization.ipynb) | Intermediate | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/01_data_engineering/05_time_series_analysis_and_visualization.ipynb) |
| 06 | [Geographic Data Visualization](06_geographic_data_visualization.ipynb) | Intermediate | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/01_data_engineering/06_geographic_data_visualization.ipynb) |
| 07 | [Interactive Dashboard with Plotly](07_interactive_dashboard_with_plotly.ipynb) | Intermediate | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/01_data_engineering/07_interactive_dashboard_with_plotly.ipynb) |

<details>
<summary>📖 TL;DR — Click to expand detailed descriptions</summary>

### What You'll Learn

- **Notebook 01** — Walk through UNF → 1NF → 2NF → 3NF on a retail dataset. Identify functional dependencies, eliminate partial and transitive dependencies, and verify lossless joins.
- **Notebook 02** — Master CTEs, recursive CTEs, window functions (ROW_NUMBER, RANK, LAG, LEAD, NTILE), running totals, and moving averages — all in pure SQL.
- **Notebook 03** — Build an RFM (Recency–Frequency–Monetary) segmentation engine, cohort retention analysis, and customer lifetime value estimation using SQL queries against SQLite.
- **Notebook 04** — Analyze patient flow, readmission rates, average length of stay, treatment efficacy, and lab value trends from a synthetic healthcare database.
- **Notebook 05** — Explore SQLite date/time functions, time-based aggregations, trend detection, seasonality, and moving average overlays with calendar heatmaps.
- **Notebook 06** — Store geographic coordinates in SQLite, compute Haversine distances in SQL, cluster locations, and visualize delivery zones with Folium maps.
- **Notebook 07** — Connect SQL queries to Plotly figures: build an executive dashboard with revenue trends, top products, regional performance, and KPI cards.

### How to Evaluate Results

Each notebook prints summary statistics and renders visualizations inline. Run all cells top-to-bottom (`Shift+Enter` or `Runtime → Run All` in Colab) and compare the output charts and tables against the markdown explanations.

</details>
