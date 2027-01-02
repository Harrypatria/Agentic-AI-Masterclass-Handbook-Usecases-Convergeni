<div align="center">

<img src="assets/hero-banner.svg" alt="Masterclass Convergence Cookbook" width="100%"/>

[![Stars](https://img.shields.io/github/stars/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni?style=flat-square)](https://github.com/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/stargazers)
[![Forks](https://img.shields.io/github/forks/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni?style=flat-square)](https://github.com/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/network/members)
[![Notebooks](https://img.shields.io/badge/notebooks-82-3366CC?style=flat-square)](#complete-curriculum)
[![Pillars](https://img.shields.io/badge/pillars-6-3366CC?style=flat-square)](#complete-curriculum)
[![License](https://img.shields.io/badge/license-MIT-3366CC?style=flat-square)](LICENSE)
[![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.22049522-3366CC?style=flat-square)](https://doi.org/10.5281/zenodo.22049522)

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)
![Colab](https://img.shields.io/badge/Google_Colab-F9AB00?style=flat-square&logo=googlecolab&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![PuLP](https://img.shields.io/badge/PuLP-3366CC?style=flat-square)
![OR-Tools](https://img.shields.io/badge/OR--Tools-3366CC?style=flat-square)
![LangGraph](https://img.shields.io/badge/LangGraph-3366CC?style=flat-square)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![SHAP](https://img.shields.io/badge/SHAP-3366CC?style=flat-square)

**6 Pillars (00-05) . 82 Notebooks . Python & SQLite Core . EN / ID . 1-Click Colab . Glasgow 2026**

**[English](#english-guide)** | **[Bahasa Indonesia](#panduan-bahasa-indonesia)**

</div>

---

<a id="english-guide"></a>

## From Data to Insight

<img src="assets/data-to-insight.svg" alt="Data to Insight Pipeline" width="100%"/>

This repository is a complete, beginner-to-intermediate data science masterclass that teaches six interconnected pillars. Starting from foundational **Data Structures & Algorithms**, it progresses through **Data Engineering**, **Statistics**, **Machine Learning**, **Optimisation**, and culminates in **Agentic AI**. Every concept is demonstrated with executable Jupyter notebooks that create their own data, run their own analysis, and visualise their own results.

No cloud databases. No paid APIs for the core content. Just `pip install` and run.

### Why Python & SQLite as the Backbone?

SQLite ships with Python. It requires zero configuration, zero servers, and zero credentials. By anchoring every pillar on Python & SQLite, we eliminate the number one barrier to learning: **environment setup**. Whether you are on Google Colab, a local VS Code instance, or a Raspberry Pi, the notebooks just work.

---

## Impact

<img src="assets/impact-sankey.svg" alt="Impact Sankey" width="100%"/>

---

## Leadership Context

<img src="assets/leadership-radial.svg" alt="Leadership Radial" width="100%"/>

---

## Repository Timeline

<img src="assets/repo-timeline-scurve.svg" alt="Repository Timeline S-Curve" width="100%"/>

---

## Periodic Table of Topics

<img src="assets/repo-periodic-table.svg" alt="Periodic Table of Topics" width="100%"/>

---

## Agentic Pipeline

<img src="assets/agentic-pipeline.svg" alt="Agentic Pipeline Architecture" width="100%"/>

---

## The Journey

<img src="assets/claude-journey.svg" alt="The Journey" width="100%"/>

---

## WEF 2032 Alignment

<img src="assets/wef-2032-alignment.svg" alt="WEF 2032 Alignment" width="100%"/>

---

## Research

<img src="assets/research-timeline.svg" alt="Research Timeline" width="100%"/>

<img src="assets/research-matrix.svg" alt="Research Matrix" width="100%"/>

<img src="assets/research-longitudinal.svg" alt="Research Longitudinal" width="100%"/>

---

## Without vs With This Cookbook

| Dimension | Without | With Cookbook |
|-----------|---------|-------------|
| Setup time | Hours configuring databases and environments | One click on Colab or `pip install` locally |
| Data backbone | Scattered CSV files, cloud dependencies | Unified SQLite across all 6 pillars |
| Language | English only | Bilingual: English and Bahasa Indonesia |
| Scope | Isolated tutorials per topic | End-to-end pipeline: DSA to Agentic AI |
| Reproducibility | "Works on my machine" | Every notebook self-contained, deterministic |
| Cost | Paid APIs and cloud services | Zero cost for core content |

---

## Quick Start

### Option 1: Google Colab (Recommended)

1. Click any **Open in Colab** badge in the curriculum below
2. The notebook auto-installs dependencies and creates its SQLite database
3. Run all cells (`Runtime > Run All`)

### Option 2: Local Environment

```bash
git clone https://github.com/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni.git
cd Agentic-AI-Masterclass-Handbook-Usecases-Convergeni

# Per-pillar setup (each folder has its own requirements.txt)
cd 00_data_structures_and_algorithms
pip install -r requirements.txt
jupyter notebook
```

---

<a id="complete-curriculum"></a>

## Complete Curriculum

### Pillar 0: Data Structures & Algorithms (20 notebooks)

<details>
<summary>Variables, Lists, Sorting, Trees, Graphs, Dynamic Programming</summary>

| # | Notebook | Level | Key Concepts | Colab |
|---|----------|-------|-------------|-------|
| 01 | [Variables & Data Types](00_data_structures_and_algorithms/01_variables_and_data_types.ipynb) | Beginner | int, float, str, bool, type casting | [![Colab](https://img.shields.io/badge/Colab-Open-F9AB00?style=flat-square&logo=googlecolab)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/00_data_structures_and_algorithms/01_variables_and_data_types.ipynb) |
| 02 | [Lists & Arrays](00_data_structures_and_algorithms/02_lists_and_arrays.ipynb) | Beginner | Indexing, slicing, list methods | [![Colab](https://img.shields.io/badge/Colab-Open-F9AB00?style=flat-square&logo=googlecolab)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/00_data_structures_and_algorithms/02_lists_and_arrays.ipynb) |
| 03 | [Strings & Text Processing](00_data_structures_and_algorithms/03_strings_and_text_processing.ipynb) | Beginner | Slicing, methods, palindromes | [![Colab](https://img.shields.io/badge/Colab-Open-F9AB00?style=flat-square&logo=googlecolab)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/00_data_structures_and_algorithms/03_strings_and_text_processing.ipynb) |
| 04 | [Tuples & Sets](00_data_structures_and_algorithms/04_tuples_and_sets.ipynb) | Beginner | Immutability, set operations | [![Colab](https://img.shields.io/badge/Colab-Open-F9AB00?style=flat-square&logo=googlecolab)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/00_data_structures_and_algorithms/04_tuples_and_sets.ipynb) |
| 05 | [Dictionaries & Hash Maps](00_data_structures_and_algorithms/05_dictionaries_and_hashmaps.ipynb) | Beginner | Key-value pairs, hashing | [![Colab](https://img.shields.io/badge/Colab-Open-F9AB00?style=flat-square&logo=googlecolab)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/00_data_structures_and_algorithms/05_dictionaries_and_hashmaps.ipynb) |
| 06 | [Stacks](00_data_structures_and_algorithms/06_stacks.ipynb) | Beginner | LIFO, push/pop, bracket matching | [![Colab](https://img.shields.io/badge/Colab-Open-F9AB00?style=flat-square&logo=googlecolab)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/00_data_structures_and_algorithms/06_stacks.ipynb) |
| 07 | [Queues](00_data_structures_and_algorithms/07_queues.ipynb) | Beginner | FIFO, deque, circular queue | [![Colab](https://img.shields.io/badge/Colab-Open-F9AB00?style=flat-square&logo=googlecolab)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/00_data_structures_and_algorithms/07_queues.ipynb) |
| 08 | [Linked Lists](00_data_structures_and_algorithms/08_linked_lists.ipynb) | Beginner | Singly linked list, traversal | [![Colab](https://img.shields.io/badge/Colab-Open-F9AB00?style=flat-square&logo=googlecolab)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/00_data_structures_and_algorithms/08_linked_lists.ipynb) |
| 09 | [Recursion Fundamentals](00_data_structures_and_algorithms/09_recursion_fundamentals.ipynb) | Beginner | Base case, factorial, Fibonacci | [![Colab](https://img.shields.io/badge/Colab-Open-F9AB00?style=flat-square&logo=googlecolab)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/00_data_structures_and_algorithms/09_recursion_fundamentals.ipynb) |
| 10 | [Bubble & Selection Sort](00_data_structures_and_algorithms/10_bubble_and_selection_sort.ipynb) | Beginner | Step-by-step sorting, swaps | [![Colab](https://img.shields.io/badge/Colab-Open-F9AB00?style=flat-square&logo=googlecolab)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/00_data_structures_and_algorithms/10_bubble_and_selection_sort.ipynb) |
| 11 | [Insertion & Merge Sort](00_data_structures_and_algorithms/11_insertion_and_merge_sort.ipynb) | Beginner | Divide-and-conquer, merge | [![Colab](https://img.shields.io/badge/Colab-Open-F9AB00?style=flat-square&logo=googlecolab)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/00_data_structures_and_algorithms/11_insertion_and_merge_sort.ipynb) |
| 12 | [Quick Sort](00_data_structures_and_algorithms/12_quick_sort.ipynb) | Intermediate | Pivot, partitioning | [![Colab](https://img.shields.io/badge/Colab-Open-F9AB00?style=flat-square&logo=googlecolab)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/00_data_structures_and_algorithms/12_quick_sort.ipynb) |
| 13 | [Linear & Binary Search](00_data_structures_and_algorithms/13_linear_and_binary_search.ipynb) | Beginner | Sequential vs binary search | [![Colab](https://img.shields.io/badge/Colab-Open-F9AB00?style=flat-square&logo=googlecolab)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/00_data_structures_and_algorithms/13_linear_and_binary_search.ipynb) |
| 14 | [Trees & Binary Trees](00_data_structures_and_algorithms/14_trees_and_binary_trees.ipynb) | Intermediate | Nodes, edges, traversals | [![Colab](https://img.shields.io/badge/Colab-Open-F9AB00?style=flat-square&logo=googlecolab)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/00_data_structures_and_algorithms/14_trees_and_binary_trees.ipynb) |
| 15 | [Binary Search Trees](00_data_structures_and_algorithms/15_binary_search_trees.ipynb) | Intermediate | Insert, search, delete | [![Colab](https://img.shields.io/badge/Colab-Open-F9AB00?style=flat-square&logo=googlecolab)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/00_data_structures_and_algorithms/15_binary_search_trees.ipynb) |
| 16 | [Heaps & Priority Queues](00_data_structures_and_algorithms/16_heaps_and_priority_queues.ipynb) | Intermediate | Min-heap, max-heap, heapq | [![Colab](https://img.shields.io/badge/Colab-Open-F9AB00?style=flat-square&logo=googlecolab)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/00_data_structures_and_algorithms/16_heaps_and_priority_queues.ipynb) |
| 17 | [Graphs: Introduction](00_data_structures_and_algorithms/17_graphs_introduction.ipynb) | Intermediate | Adjacency list/matrix | [![Colab](https://img.shields.io/badge/Colab-Open-F9AB00?style=flat-square&logo=googlecolab)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/00_data_structures_and_algorithms/17_graphs_introduction.ipynb) |
| 18 | [Graph Traversal: BFS & DFS](00_data_structures_and_algorithms/18_graph_traversal_bfs_dfs.ipynb) | Intermediate | Breadth-first, depth-first | [![Colab](https://img.shields.io/badge/Colab-Open-F9AB00?style=flat-square&logo=googlecolab)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/00_data_structures_and_algorithms/18_graph_traversal_bfs_dfs.ipynb) |
| 19 | [Dynamic Programming Basics](00_data_structures_and_algorithms/19_dynamic_programming_basics.ipynb) | Intermediate | Memoisation, tabulation, knapsack | [![Colab](https://img.shields.io/badge/Colab-Open-F9AB00?style=flat-square&logo=googlecolab)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/00_data_structures_and_algorithms/19_dynamic_programming_basics.ipynb) |
| 20 | [Big-O & Algorithm Analysis](00_data_structures_and_algorithms/20_big_o_and_algorithm_analysis.ipynb) | Beginner | Time/space complexity, benchmarks | [![Colab](https://img.shields.io/badge/Colab-Open-F9AB00?style=flat-square&logo=googlecolab)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/00_data_structures_and_algorithms/20_big_o_and_algorithm_analysis.ipynb) |

</details>

### Pillar 1: Data Engineering with SQLite (7 notebooks)

<details>
<summary>Normalisation, SQL, Analytics, Visualisation</summary>

| # | Notebook | Level | Key Concepts | Colab |
|---|----------|-------|-------------|-------|
| 01 | [Database Normalisation: UNF to 3NF](01_data_engineering/01_database_normalization_UNF_to_3NF.ipynb) | Beginner | Functional dependencies, 1NF/2NF/3NF, ER diagrams | [![Colab](https://img.shields.io/badge/Colab-Open-F9AB00?style=flat-square&logo=googlecolab)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/01_data_engineering/01_database_normalization_UNF_to_3NF.ipynb) |
| 02 | [Advanced SQL & Window Functions](01_data_engineering/02_advanced_sql_queries_and_window_functions.ipynb) | Intermediate | CTEs, ROW_NUMBER, LAG/LEAD, moving averages | [![Colab](https://img.shields.io/badge/Colab-Open-F9AB00?style=flat-square&logo=googlecolab)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/01_data_engineering/02_advanced_sql_queries_and_window_functions.ipynb) |
| 03 | [Customer Data Management & Analytics](01_data_engineering/03_customer_data_management_and_analytics.ipynb) | Intermediate | RFM analysis, cohort analysis, CLV estimation | [![Colab](https://img.shields.io/badge/Colab-Open-F9AB00?style=flat-square&logo=googlecolab)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/01_data_engineering/03_customer_data_management_and_analytics.ipynb) |
| 04 | [Healthcare Analytics](01_data_engineering/04_healthcare_analytics_with_sqlite.ipynb) | Intermediate | Patient flow, readmission rates, treatment efficacy | [![Colab](https://img.shields.io/badge/Colab-Open-F9AB00?style=flat-square&logo=googlecolab)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/01_data_engineering/04_healthcare_analytics_with_sqlite.ipynb) |
| 05 | [Time Series Analysis & Visualisation](01_data_engineering/05_time_series_analysis_and_visualization.ipynb) | Intermediate | Seasonality, trends, moving averages, YoY comparison | [![Colab](https://img.shields.io/badge/Colab-Open-F9AB00?style=flat-square&logo=googlecolab)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/01_data_engineering/05_time_series_analysis_and_visualization.ipynb) |
| 06 | [Geographic Data Visualisation](01_data_engineering/06_geographic_data_visualization.ipynb) | Intermediate | Haversine distance, spatial queries, Folium maps | [![Colab](https://img.shields.io/badge/Colab-Open-F9AB00?style=flat-square&logo=googlecolab)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/01_data_engineering/06_geographic_data_visualization.ipynb) |
| 07 | [Interactive Dashboard with Plotly](01_data_engineering/07_interactive_dashboard_with_plotly.ipynb) | Intermediate | Plotly subplots, KPI cards, executive dashboards | [![Colab](https://img.shields.io/badge/Colab-Open-F9AB00?style=flat-square&logo=googlecolab)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/01_data_engineering/07_interactive_dashboard_with_plotly.ipynb) |

</details>

### Pillar 2: Statistics (2 notebooks)

<details>
<summary>Distributions, Hypothesis Testing, A/B Experiments</summary>

| # | Notebook | Level | Key Concepts | Colab |
|---|----------|-------|-------------|-------|
| 01 | [Descriptive Statistics & Distribution Analysis](02_statistics/01_descriptive_and_distribution_analysis.ipynb) | Beginner | Mean, IQR, skewness, KDE, normality tests, CLT | [![Colab](https://img.shields.io/badge/Colab-Open-F9AB00?style=flat-square&logo=googlecolab)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/02_statistics/01_descriptive_and_distribution_analysis.ipynb) |
| 02 | [Hypothesis Testing & A/B Experiments](02_statistics/02_hypothesis_testing_and_ab_experiments.ipynb) | Intermediate | Welch's t-test, Chi-Square, Cohen's d, power analysis | [![Colab](https://img.shields.io/badge/Colab-Open-F9AB00?style=flat-square&logo=googlecolab)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/02_statistics/02_hypothesis_testing_and_ab_experiments.ipynb) |

</details>

### Pillar 3: Machine Learning (2 notebooks)

<details>
<summary>Feature Engineering, Models, Evaluation, Logging</summary>

| # | Notebook | Level | Key Concepts | Colab |
|---|----------|-------|-------------|-------|
| 01 | [SQL Feature Engineering & Tabular ML](03_machine_learning/01_sql_feature_engineering_and_tabular_ml.ipynb) | Intermediate | Window features, train/test split, RF, GBM, RMSE | [![Colab](https://img.shields.io/badge/Colab-Open-F9AB00?style=flat-square&logo=googlecolab)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/03_machine_learning/01_sql_feature_engineering_and_tabular_ml.ipynb) |
| 02 | [Model Evaluation & Prediction Logging](03_machine_learning/02_model_evaluation_and_prediction_logging.ipynb) | Intermediate | ROC-AUC, cross-validation, GridSearchCV, SQLite logging | [![Colab](https://img.shields.io/badge/Colab-Open-F9AB00?style=flat-square&logo=googlecolab)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/03_machine_learning/02_model_evaluation_and_prediction_logging.ipynb) |

</details>

### Pillar 4: Optimisation (5 notebooks)

<details>
<summary>LP, VRP, Production Planning, Supply Chain, Portfolio</summary>

| # | Notebook | Level | Key Concepts | Colab |
|---|----------|-------|-------------|-------|
| 01 | [Resource Allocation & Linear Programming](04_optimisation/01_resource_allocation_linear_programming.ipynb) | Beginner | LP formulation, OR-Tools GLOP, shadow prices | [![Colab](https://img.shields.io/badge/Colab-Open-F9AB00?style=flat-square&logo=googlecolab)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/04_optimisation/01_resource_allocation_linear_programming.ipynb) |
| 02 | [Healthcare & Supply Chain Routing (VRP)](04_optimisation/02_healthcare_supply_routing_vrp.ipynb) | Intermediate | CVRP, time windows, route optimisation, OR-Tools | [![Colab](https://img.shields.io/badge/Colab-Open-F9AB00?style=flat-square&logo=googlecolab)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/04_optimisation/02_healthcare_supply_routing_vrp.ipynb) |
| 03 | [Production Planning with PuLP](04_optimisation/03_production_planning_with_pulp.ipynb) | Beginner | Product-mix LP, multi-period planning, nurse scheduling MILP, PuLP | [![Colab](https://img.shields.io/badge/Colab-Open-F9AB00?style=flat-square&logo=googlecolab)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/04_optimisation/03_production_planning_with_pulp.ipynb) |
| 04 | [Supply Chain Network Optimisation](04_optimisation/04_supply_chain_network_optimization.ipynb) | Intermediate | Transportation, facility location, network flow, PuLP | [![Colab](https://img.shields.io/badge/Colab-Open-F9AB00?style=flat-square&logo=googlecolab)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/04_optimisation/04_supply_chain_network_optimization.ipynb) |
| 05 | [Portfolio & Scheduling Optimisation](04_optimisation/05_portfolio_and_scheduling_optimization.ipynb) | Intermediate | Markowitz, efficient frontier, CVXPY, infeasibility diagnosis | [![Colab](https://img.shields.io/badge/Colab-Open-F9AB00?style=flat-square&logo=googlecolab)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/04_optimisation/05_portfolio_and_scheduling_optimization.ipynb) |

</details>

### Pillar 5: Agentic AI (46 notebooks + 31 scripts)

<details>
<summary>Core Handbook (18 chapters)</summary>

| # | Notebook | Level | Key Concepts | Colab |
|---|----------|-------|-------------|-------|
| 01 | [Foundations of AI & the Agentic Paradigm](05_agentic_ai/chapter_01/01_tracing_the_perceive.ipynb) | Beginner | AI history, perception, agency | [![Colab](https://img.shields.io/badge/Colab-Open-F9AB00?style=flat-square&logo=googlecolab)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/chapter_01/01_tracing_the_perceive.ipynb) |
| 02 | [RAG Foundations: Ingestion Pipeline](05_agentic_ai/chapter_03/01_the_six_stage_ingestion_pipeline.ipynb) | Beginner | Document chunking, embedding, vector store | [![Colab](https://img.shields.io/badge/Colab-Open-F9AB00?style=flat-square&logo=googlecolab)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/chapter_03/01_the_six_stage_ingestion_pipeline.ipynb) |
| 03 | [A Fifteen-Line RAG Agent](05_agentic_ai/chapter_03/02_a_fifteen_line_rag_agent.ipynb) | Beginner | Minimal RAG implementation | [![Colab](https://img.shields.io/badge/Colab-Open-F9AB00?style=flat-square&logo=googlecolab)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/chapter_03/02_a_fifteen_line_rag_agent.ipynb) |
| 04 | [Hybrid Search](05_agentic_ai/chapter_04/01_hybrid_search.ipynb) | Intermediate | BM25 + vector search fusion | [![Colab](https://img.shields.io/badge/Colab-Open-F9AB00?style=flat-square&logo=googlecolab)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/chapter_04/01_hybrid_search.ipynb) |
| 05 | [Retrieval Evaluation Harness](05_agentic_ai/chapter_04/02_a_retrieval_evaluation_harness.ipynb) | Intermediate | Precision, recall, NDCG for RAG | [![Colab](https://img.shields.io/badge/Colab-Open-F9AB00?style=flat-square&logo=googlecolab)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/chapter_04/02_a_retrieval_evaluation_harness.ipynb) |
| 06 | [Natural Language to SQL Tool](05_agentic_ai/chapter_05/01_a_natural_language_to_sql_tool.ipynb) | Intermediate | Text-to-SQL, schema grounding | [![Colab](https://img.shields.io/badge/Colab-Open-F9AB00?style=flat-square&logo=googlecolab)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/chapter_05/01_a_natural_language_to_sql_tool.ipynb) |
| 07 | [Multi-Tool Investment Analyst](05_agentic_ai/chapter_06/01_a_multi_tool_investment_analyst.ipynb) | Intermediate | Tool-calling agents, financial analysis | [![Colab](https://img.shields.io/badge/Colab-Open-F9AB00?style=flat-square&logo=googlecolab)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/chapter_06/01_a_multi_tool_investment_analyst.ipynb) |
| 08 | [No-Code Agent Automation (n8n)](05_agentic_ai/chapter_07/01_reading_a_real_n8n_workflow_s_exported_json.ipynb) | Beginner | Workflow JSON parsing, n8n | [![Colab](https://img.shields.io/badge/Colab-Open-F9AB00?style=flat-square&logo=googlecolab)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/chapter_07/01_reading_a_real_n8n_workflow_s_exported_json.ipynb) |
| 09 | [Multi-Agent Supervisor Team](05_agentic_ai/chapter_08/01_a_three_specialist_supervisor_team.ipynb) | Intermediate | Supervisor pattern, specialist agents | [![Colab](https://img.shields.io/badge/Colab-Open-F9AB00?style=flat-square&logo=googlecolab)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/chapter_08/01_a_three_specialist_supervisor_team.ipynb) |
| 10 | [Human-in-the-Loop Checkpoint](05_agentic_ai/chapter_09/01_adding_a_human_checkpoint_to_a_real_sequential_pipeline.ipynb) | Intermediate | Interrupt, approval gates | [![Colab](https://img.shields.io/badge/Colab-Open-F9AB00?style=flat-square&logo=googlecolab)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/chapter_09/01_adding_a_human_checkpoint_to_a_real_sequential_pipeline.ipynb) |
| 11 | [AI Health Copilot](05_agentic_ai/chapter_10/01_the_ai_health_copilot.ipynb) | Intermediate | ML + agent integration, diabetes prediction | [![Colab](https://img.shields.io/badge/Colab-Open-F9AB00?style=flat-square&logo=googlecolab)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/chapter_10/01_the_ai_health_copilot.ipynb) |
| 12 | [Vision Agent](05_agentic_ai/chapter_11/01_a_vision_agent.ipynb) | Intermediate | Multimodal image analysis | [![Colab](https://img.shields.io/badge/Colab-Open-F9AB00?style=flat-square&logo=googlecolab)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/chapter_11/01_a_vision_agent.ipynb) |
| 13 | [QLoRA Fine-Tuning](05_agentic_ai/chapter_11/02_qlora_fine_tuning.ipynb) | Advanced | 4-bit quantisation, LoRA adapters | [![Colab](https://img.shields.io/badge/Colab-Open-F9AB00?style=flat-square&logo=googlecolab)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/chapter_11/02_qlora_fine_tuning.ipynb) |
| 14 | [Production Docker Deployment](05_agentic_ai/chapter_12/01_a_real_multi_service_docker_compose_file.ipynb) | Intermediate | Docker Compose, FastAPI service | [![Colab](https://img.shields.io/badge/Colab-Open-F9AB00?style=flat-square&logo=googlecolab)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/chapter_12/01_a_real_multi_service_docker_compose_file.ipynb) |
| 15 | [Security & Rate Limiting](05_agentic_ai/chapter_13/01_hardening_the_chapter_12_deployment_with_rate_limiting_and_i.ipynb) | Intermediate | API hardening, CI/CD | [![Colab](https://img.shields.io/badge/Colab-Open-F9AB00?style=flat-square&logo=googlecolab)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/chapter_13/01_hardening_the_chapter_12_deployment_with_rate_limiting_and_i.ipynb) |
| 16 | [SHAP Explainability](05_agentic_ai/chapter_14/01_real_shap_values.ipynb) | Intermediate | SHAP values, model interpretability | [![Colab](https://img.shields.io/badge/Colab-Open-F9AB00?style=flat-square&logo=googlecolab)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/chapter_14/01_real_shap_values.ipynb) |
| 17 | [SQL RAG Agent (Bahasa Indonesia)](05_agentic_ai/additional_chapter/sql_rag_patria.ipynb) | Intermediate | SQL + RAG, bilingual demo | [![Colab](https://img.shields.io/badge/Colab-Open-F9AB00?style=flat-square&logo=googlecolab)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/additional_chapter/sql_rag_patria.ipynb) |
| 18 | [SQL RAG Agent (English)](05_agentic_ai/additional_chapter/sql_rag_patria_en.ipynb) | Intermediate | SQL + RAG, English version | [![Colab](https://img.shields.io/badge/Colab-Open-F9AB00?style=flat-square&logo=googlecolab)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/additional_chapter/sql_rag_patria_en.ipynb) |

</details>

<details>
<summary>Use Cases: Early Detection & Equipment Performance (8 notebooks)</summary>

| # | Notebook | Level | Key Concepts | Colab |
|---|----------|-------|--------------|-------|
| 19 | [ReactorGuard Data Prep & Data Mining](05_agentic_ai/usecase_early_detection/ReactorGuard_DataPrep_DataMining.ipynb) | Intermediate | Sensor data, anomaly detection, data mining | [![Colab](https://img.shields.io/badge/Colab-Open-F9AB00?style=flat-square&logo=googlecolab)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/usecase_early_detection/ReactorGuard_DataPrep_DataMining.ipynb) |
| 20 | [ReactorGuard Modeling & Root Cause Analysis](05_agentic_ai/usecase_early_detection/ReactorGuard_Modeling_RCA.ipynb) | Intermediate | ML modeling, RCA, early detection | [![Colab](https://img.shields.io/badge/Colab-Open-F9AB00?style=flat-square&logo=googlecolab)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/usecase_early_detection/ReactorGuard_Modeling_RCA.ipynb) |
| 21 | [ReactorGuard AI Assistant Deployment](05_agentic_ai/usecase_early_detection/ReactorGuard_Deployment_AIAssistant.ipynb) | Advanced | AI agent deployment, Streamlit | [![Colab](https://img.shields.io/badge/Colab-Open-F9AB00?style=flat-square&logo=googlecolab)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/usecase_early_detection/ReactorGuard_Deployment_AIAssistant.ipynb) |
| 22 | [Heat Exchanger Performance & RUL](05_agentic_ai/usecase_early_detection/HE_C307_Performance_RUL.ipynb) | Intermediate | Remaining useful life, performance curves | [![Colab](https://img.shields.io/badge/Colab-Open-F9AB00?style=flat-square&logo=googlecolab)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/usecase_early_detection/HE_C307_Performance_RUL.ipynb) |
| 23 | [Granger Causality RCA](05_agentic_ai/usecase_early_detection/P1_RCA_Granger.ipynb) | Intermediate | Granger causality, root cause analysis | [![Colab](https://img.shields.io/badge/Colab-Open-F9AB00?style=flat-square&logo=googlecolab)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/usecase_early_detection/P1_RCA_Granger.ipynb) |
| 24 | [Cleaning Schedule Optimiser](05_agentic_ai/usecase_early_detection/P2_Cleaning_Schedule_Optimizer.ipynb) | Intermediate | Optimisation, maintenance scheduling | [![Colab](https://img.shields.io/badge/Colab-Open-F9AB00?style=flat-square&logo=googlecolab)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/usecase_early_detection/P2_Cleaning_Schedule_Optimizer.ipynb) |
| 25 | [Adaptive Umin by Regime](05_agentic_ai/usecase_early_detection/P3_Adaptive_Umin_by_Regime.ipynb) | Advanced | Regime detection, adaptive thresholds | [![Colab](https://img.shields.io/badge/Colab-Open-F9AB00?style=flat-square&logo=googlecolab)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/usecase_early_detection/P3_Adaptive_Umin_by_Regime.ipynb) |
| 26 | [Upset Classifier](05_agentic_ai/usecase_early_detection/P4_Upset_Classifier.ipynb) | Intermediate | Classification, process upsets | [![Colab](https://img.shields.io/badge/Colab-Open-F9AB00?style=flat-square&logo=googlecolab)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/usecase_early_detection/P4_Upset_Classifier.ipynb) |

</details>

<details>
<summary>Use Cases: RAG Workshop & AutoML Pipelines (3 notebooks)</summary>

| # | Notebook | Level | Key Concepts | Colab |
|---|----------|-------|--------------|-------|
| 27 | [PE Chatbot with RAG, Memory & LoRA](05_agentic_ai/usecase_rag_workshop/PE_Chatbot_MarkItDown_RAG_Memory_LoRA.ipynb) | Advanced | RAG, MarkItDown, memory, LoRA fine-tuning | [![Colab](https://img.shields.io/badge/Colab-Open-F9AB00?style=flat-square&logo=googlecolab)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/usecase_rag_workshop/PE_Chatbot_MarkItDown_RAG_Memory_LoRA.ipynb) |
| 28 | [SDK U-Value AutoML Pipeline](05_agentic_ai/usecase_rag_workshop/SDK_UValue_AutoML_Pipeline.ipynb) | Intermediate | AutoML, feature engineering, model selection | [![Colab](https://img.shields.io/badge/Colab-Open-F9AB00?style=flat-square&logo=googlecolab)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/usecase_rag_workshop/SDK_UValue_AutoML_Pipeline.ipynb) |
| 29 | [UCC1 Distributor Plate AutoML Pipeline](05_agentic_ai/usecase_rag_workshop/UCC1_DP_AutoML_Pipeline.ipynb) | Intermediate | AutoML, industrial use case | [![Colab](https://img.shields.io/badge/Colab-Open-F9AB00?style=flat-square&logo=googlecolab)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/usecase_rag_workshop/UCC1_DP_AutoML_Pipeline.ipynb) |

</details>

<details>
<summary>Use Cases: Health AI Prediction Systems (3 notebooks)</summary>

| # | Notebook | Level | Key Concepts | Colab |
|---|----------|-------|--------------|-------|
| 30 | [Diabetes Prediction System](05_agentic_ai/usecase_health_prediction/Multiple%20disease%20prediction%20system%20-%20diabetes.ipynb) | Beginner | SVM, classification, health data | [![Colab](https://img.shields.io/badge/Colab-Open-F9AB00?style=flat-square&logo=googlecolab)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/usecase_health_prediction/Multiple%20disease%20prediction%20system%20-%20diabetes.ipynb) |
| 31 | [Heart Disease Prediction System](05_agentic_ai/usecase_health_prediction/Multiple%20disease%20prediction%20system%20-%20heart.ipynb) | Beginner | Logistic regression, feature analysis | [![Colab](https://img.shields.io/badge/Colab-Open-F9AB00?style=flat-square&logo=googlecolab)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/usecase_health_prediction/Multiple%20disease%20prediction%20system%20-%20heart.ipynb) |
| 32 | [Parkinson's Disease Prediction System](05_agentic_ai/usecase_health_prediction/Multiple%20disease%20prediction%20system%20-%20Parkinsons.ipynb) | Beginner | SVM, voice features, Parkinson's detection | [![Colab](https://img.shields.io/badge/Colab-Open-F9AB00?style=flat-square&logo=googlecolab)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/usecase_health_prediction/Multiple%20disease%20prediction%20system%20-%20Parkinsons.ipynb) |

</details>

---

<a id="panduan-bahasa-indonesia"></a>

<details>
<summary><strong>Panduan Bahasa Indonesia</strong></summary>

### Apa Ini?

Repositori ini adalah **masterclass ilmu data lengkap, dari pemula hingga menengah**, yang mengajarkan enam pilar saling terhubung melalui satu teknologi terpadu: **Python & SQLite**. Setiap konsep ditunjukkan dengan notebook Jupyter yang dapat dieksekusi, membuat datanya sendiri, menjalankan analisisnya sendiri, dan memvisualisasikan hasilnya sendiri.

Tanpa database cloud. Tanpa API berbayar untuk konten inti. Cukup `pip install` dan jalankan.

### Mengapa Python & SQLite sebagai Fondasi?

SQLite sudah termasuk dalam Python. Tidak memerlukan konfigurasi, server, atau kredensial. Dengan mendasarkan setiap pilar pada Python & SQLite, kita menghilangkan hambatan nomor satu dalam belajar: **pengaturan lingkungan**. Baik Anda di Google Colab, VS Code lokal, atau Raspberry Pi, notebook langsung berjalan.

### 6 Pilar

| Pilar | Topik | Notebook |
|-------|-------|----------|
| 00 | Struktur Data & Algoritma | 20 |
| 01 | Rekayasa Data dengan SQLite | 7 |
| 02 | Statistik | 2 |
| 03 | Machine Learning | 2 |
| 04 | Optimisasi | 5 |
| 05 | AI Agentik | 46 |

### Mulai Cepat

**Opsi 1: Google Colab (Disarankan)**

1. Klik badge **Colab** di tabel kurikulum di atas
2. Notebook otomatis memasang dependensi dan membuat database SQLite-nya
3. Jalankan semua sel (`Runtime > Run All`)

**Opsi 2: Lingkungan Lokal**

```bash
git clone https://github.com/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni.git
cd Agentic-AI-Masterclass-Handbook-Usecases-Convergeni

# Setup per-pilar (setiap folder memiliki requirements.txt sendiri)
cd 00_data_structures_and_algorithms
pip install -r requirements.txt
jupyter notebook
```

</details>

---

<div align="center">

Glasgow 2026 . [Convergeni](https://convergeni.com) . [Patria & Co.](https://www.patriaco.co.uk) . [10.5281/zenodo.22049522](https://doi.org/10.5281/zenodo.22049522) . MIT

</div>
