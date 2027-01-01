<div align="center">

# Masterclass Convergence Cookbook
### DSA Foundations · Data Engineering · Statistics · Machine Learning · Optimisation · Agentic AI

**A Unified Data Science Masterclass — All Powered by SQLite**

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebooks-F37626?logo=jupyter&logoColor=white)](https://jupyter.org/)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni)
[![License](https://img.shields.io/badge/License-Educational%20Use-2EA44F)](#license)
[![Stars](https://img.shields.io/github/stars/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni?style=social)](https://github.com/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22049522.svg)](https://doi.org/10.5281/zenodo.22049522)

**[🇬🇧 English](#english-guide)** · **[🇮🇩 Bahasa Indonesia](#panduan-bahasa-indonesia)**

*Every notebook runs with one click on Google Colab — zero setup required.*

</div>

---

<a id="english-guide"></a>

## 🇬🇧 English Guide

### What Is This?

This repository is a **complete, beginner-to-intermediate data science masterclass** that teaches six interconnected pillars — starting from foundational **Data Structures & Algorithms** all the way to **Agentic AI**. Every concept is demonstrated with executable Jupyter notebooks that create their own data, run their own analysis, and visualize their own results.

No cloud databases. No paid APIs for the core content. Just `pip install` and run.

### Why SQLite as the Backbone?

SQLite ships with Python. It requires zero configuration, zero servers, and zero credentials. By anchoring every pillar on SQLite, we eliminate the #1 barrier to learning: **environment setup**. Whether you're on Google Colab, a local VS Code instance, or a Raspberry Pi, the notebooks just work.

### Architecture — How the 6 Pillars Connect

```mermaid
graph LR
    Z["🧱 00 DSA Foundations<br/>Structures · Algorithms"] --> A["🏗️ 01 Data Engineering<br/>SQLite · SQL · ETL"]
    A --> B["📐 02 Statistics<br/>Distributions · Testing"]
    B --> C["🤖 03 Machine Learning<br/>Features · Models · Evaluation"]
    C --> D["⚡ 04 Optimisation<br/>LP · VRP · OR-Tools"]
    D --> E["🧠 05 Agentic AI<br/>Agents · RAG · LLMs"]
    E -.->|"Agent Memory<br/>stored in SQLite"| A

    style Z fill:#607D8B,color:#fff
    style A fill:#4CAF50,color:#fff
    style B fill:#2196F3,color:#fff
    style C fill:#FF9800,color:#fff
    style D fill:#9C27B0,color:#fff
    style E fill:#F44336,color:#fff
```

**Start from the foundation:** DSA (Pillar 0) builds your programming fundamentals. Then data is engineered (Pillar 1), analyzed statistically (Pillar 2), modeled with ML (Pillar 3), optimized for decisions (Pillar 4), and orchestrated by intelligent agents (Pillar 5) — which store their memory back in SQLite, completing the loop.

---

### 📚 Complete Curriculum

#### 🧱 Pillar 0 — Data Structures & Algorithms (20 notebooks)

<details>
<summary>📖 Click to expand — Variables, Lists, Sorting, Trees, Graphs, Dynamic Programming</summary>

| # | Notebook | Level | Key Concepts | Colab |
|---|----------|-------|-------------|-------|
| 01 | [Variables & Data Types](00_data_structures_and_algorithms/01_variables_and_data_types.ipynb) | Beginner | int, float, str, bool, type casting | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/00_data_structures_and_algorithms/01_variables_and_data_types.ipynb) |
| 02 | [Lists & Arrays](00_data_structures_and_algorithms/02_lists_and_arrays.ipynb) | Beginner | Indexing, slicing, list methods | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/00_data_structures_and_algorithms/02_lists_and_arrays.ipynb) |
| 03 | [Strings & Text Processing](00_data_structures_and_algorithms/03_strings_and_text_processing.ipynb) | Beginner | Slicing, methods, palindromes | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/00_data_structures_and_algorithms/03_strings_and_text_processing.ipynb) |
| 04 | [Tuples & Sets](00_data_structures_and_algorithms/04_tuples_and_sets.ipynb) | Beginner | Immutability, set operations | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/00_data_structures_and_algorithms/04_tuples_and_sets.ipynb) |
| 05 | [Dictionaries & Hash Maps](00_data_structures_and_algorithms/05_dictionaries_and_hashmaps.ipynb) | Beginner | Key-value pairs, hashing | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/00_data_structures_and_algorithms/05_dictionaries_and_hashmaps.ipynb) |
| 06 | [Stacks](00_data_structures_and_algorithms/06_stacks.ipynb) | Beginner | LIFO, push/pop, bracket matching | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/00_data_structures_and_algorithms/06_stacks.ipynb) |
| 07 | [Queues](00_data_structures_and_algorithms/07_queues.ipynb) | Beginner | FIFO, deque, circular queue | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/00_data_structures_and_algorithms/07_queues.ipynb) |
| 08 | [Linked Lists](00_data_structures_and_algorithms/08_linked_lists.ipynb) | Beginner | Singly linked list, traversal | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/00_data_structures_and_algorithms/08_linked_lists.ipynb) |
| 09 | [Recursion Fundamentals](00_data_structures_and_algorithms/09_recursion_fundamentals.ipynb) | Beginner | Base case, factorial, Fibonacci | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/00_data_structures_and_algorithms/09_recursion_fundamentals.ipynb) |
| 10 | [Bubble & Selection Sort](00_data_structures_and_algorithms/10_bubble_and_selection_sort.ipynb) | Beginner | Step-by-step sorting, swaps | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/00_data_structures_and_algorithms/10_bubble_and_selection_sort.ipynb) |
| 11 | [Insertion & Merge Sort](00_data_structures_and_algorithms/11_insertion_and_merge_sort.ipynb) | Beginner | Divide-and-conquer, merge | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/00_data_structures_and_algorithms/11_insertion_and_merge_sort.ipynb) |
| 12 | [Quick Sort](00_data_structures_and_algorithms/12_quick_sort.ipynb) | Intermediate | Pivot, partitioning | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/00_data_structures_and_algorithms/12_quick_sort.ipynb) |
| 13 | [Linear & Binary Search](00_data_structures_and_algorithms/13_linear_and_binary_search.ipynb) | Beginner | Sequential vs binary search | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/00_data_structures_and_algorithms/13_linear_and_binary_search.ipynb) |
| 14 | [Trees & Binary Trees](00_data_structures_and_algorithms/14_trees_and_binary_trees.ipynb) | Intermediate | Nodes, edges, traversals | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/00_data_structures_and_algorithms/14_trees_and_binary_trees.ipynb) |
| 15 | [Binary Search Trees](00_data_structures_and_algorithms/15_binary_search_trees.ipynb) | Intermediate | Insert, search, delete | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/00_data_structures_and_algorithms/15_binary_search_trees.ipynb) |
| 16 | [Heaps & Priority Queues](00_data_structures_and_algorithms/16_heaps_and_priority_queues.ipynb) | Intermediate | Min-heap, max-heap, heapq | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/00_data_structures_and_algorithms/16_heaps_and_priority_queues.ipynb) |
| 17 | [Graphs — Introduction](00_data_structures_and_algorithms/17_graphs_introduction.ipynb) | Intermediate | Adjacency list/matrix | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/00_data_structures_and_algorithms/17_graphs_introduction.ipynb) |
| 18 | [Graph Traversal — BFS & DFS](00_data_structures_and_algorithms/18_graph_traversal_bfs_dfs.ipynb) | Intermediate | Breadth-first, depth-first | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/00_data_structures_and_algorithms/18_graph_traversal_bfs_dfs.ipynb) |
| 19 | [Dynamic Programming Basics](00_data_structures_and_algorithms/19_dynamic_programming_basics.ipynb) | Intermediate | Memoization, tabulation, knapsack | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/00_data_structures_and_algorithms/19_dynamic_programming_basics.ipynb) |
| 20 | [Big-O & Algorithm Analysis](00_data_structures_and_algorithms/20_big_o_and_algorithm_analysis.ipynb) | Beginner | Time/space complexity, benchmarks | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/00_data_structures_and_algorithms/20_big_o_and_algorithm_analysis.ipynb) |

</details>

#### 🏗️ Pillar 1 — Data Engineering with SQLite (7 notebooks)

<details>
<summary>📖 Click to expand — Normalization, SQL, Analytics, Visualization</summary>

| # | Notebook | Level | Key Concepts | Colab |
|---|----------|-------|-------------|-------|
| 01 | [Database Normalization: UNF → 3NF](01_data_engineering/01_database_normalization_UNF_to_3NF.ipynb) | Beginner | Functional dependencies, 1NF/2NF/3NF, ER diagrams | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/01_data_engineering/01_database_normalization_UNF_to_3NF.ipynb) |
| 02 | [Advanced SQL & Window Functions](01_data_engineering/02_advanced_sql_queries_and_window_functions.ipynb) | Intermediate | CTEs, ROW_NUMBER, LAG/LEAD, moving averages | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/01_data_engineering/02_advanced_sql_queries_and_window_functions.ipynb) |
| 03 | [Customer Data Management & Analytics](01_data_engineering/03_customer_data_management_and_analytics.ipynb) | Intermediate | RFM analysis, cohort analysis, CLV estimation | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/01_data_engineering/03_customer_data_management_and_analytics.ipynb) |
| 04 | [Healthcare Analytics](01_data_engineering/04_healthcare_analytics_with_sqlite.ipynb) | Intermediate | Patient flow, readmission rates, treatment efficacy | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/01_data_engineering/04_healthcare_analytics_with_sqlite.ipynb) |
| 05 | [Time Series Analysis & Visualization](01_data_engineering/05_time_series_analysis_and_visualization.ipynb) | Intermediate | Seasonality, trends, moving averages, YoY comparison | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/01_data_engineering/05_time_series_analysis_and_visualization.ipynb) |
| 06 | [Geographic Data Visualization](01_data_engineering/06_geographic_data_visualization.ipynb) | Intermediate | Haversine distance, spatial queries, Folium maps | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/01_data_engineering/06_geographic_data_visualization.ipynb) |
| 07 | [Interactive Dashboard with Plotly](01_data_engineering/07_interactive_dashboard_with_plotly.ipynb) | Intermediate | Plotly subplots, KPI cards, executive dashboards | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/01_data_engineering/07_interactive_dashboard_with_plotly.ipynb) |

</details>

#### 📐 Pillar 2 — Statistics (2 notebooks)

<details>
<summary>📖 Click to expand — Distributions, Hypothesis Testing, A/B Experiments</summary>

| # | Notebook | Level | Key Concepts | Colab |
|---|----------|-------|-------------|-------|
| 01 | [Descriptive Statistics & Distribution Analysis](02_statistics/01_descriptive_and_distribution_analysis.ipynb) | Beginner | Mean, IQR, skewness, KDE, normality tests, CLT | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/02_statistics/01_descriptive_and_distribution_analysis.ipynb) |
| 02 | [Hypothesis Testing & A/B Experiments](02_statistics/02_hypothesis_testing_and_ab_experiments.ipynb) | Intermediate | Welch's t-test, Chi-Square, Cohen's d, power analysis | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/02_statistics/02_hypothesis_testing_and_ab_experiments.ipynb) |

</details>

#### 🤖 Pillar 3 — Machine Learning (2 notebooks)

<details>
<summary>📖 Click to expand — Feature Engineering, Models, Evaluation, Logging</summary>

| # | Notebook | Level | Key Concepts | Colab |
|---|----------|-------|-------------|-------|
| 01 | [SQL Feature Engineering & Tabular ML](03_machine_learning/01_sql_feature_engineering_and_tabular_ml.ipynb) | Intermediate | Window features, train/test split, RF, GBM, RMSE | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/03_machine_learning/01_sql_feature_engineering_and_tabular_ml.ipynb) |
| 02 | [Model Evaluation & Prediction Logging](03_machine_learning/02_model_evaluation_and_prediction_logging.ipynb) | Intermediate | ROC-AUC, cross-validation, GridSearchCV, SQLite logging | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/03_machine_learning/02_model_evaluation_and_prediction_logging.ipynb) |

</details>

#### ⚡ Pillar 4 — Optimisation (5 notebooks)

<details>
<summary>📖 Click to expand — LP, VRP, Production Planning, Portfolio, Scheduling</summary>

| # | Notebook | Level | Key Concepts | Colab |
|---|----------|-------|-------------|-------|
| 01 | [Resource Allocation & Linear Programming](04_optimisation/01_resource_allocation_linear_programming.ipynb) | Beginner | LP formulation, OR-Tools GLOP, shadow prices | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/04_optimisation/01_resource_allocation_linear_programming.ipynb) |
| 02 | [Healthcare & Supply Chain Routing (VRP)](04_optimisation/02_healthcare_supply_routing_vrp.ipynb) | Intermediate | CVRP, time windows, route optimization, OR-Tools | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/04_optimisation/02_healthcare_supply_routing_vrp.ipynb) |
| 03 | [Production Planning & Employee Scheduling](04_optimisation/03_production_planning_and_scheduling.ipynb) | Beginner | Product-mix LP, multi-period planning, nurse scheduling MILP, PuLP | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/04_optimisation/03_production_planning_and_scheduling.ipynb) |
| 04 | [Supply Chain Network Optimization](04_optimisation/04_supply_chain_network_optimization.ipynb) | Intermediate | Transportation, facility location, network flow, PuLP | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/04_optimisation/04_supply_chain_network_optimization.ipynb) |
| 05 | [Portfolio Optimization & Advanced Techniques](04_optimisation/05_portfolio_optimization_and_advanced_techniques.ipynb) | Intermediate | Markowitz, efficient frontier, CVXPY, infeasibility diagnosis | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/04_optimisation/05_portfolio_optimization_and_advanced_techniques.ipynb) |

</details>

#### 🧠 Pillar 5 — Agentic AI (32 notebooks)

<details>
<summary>📖 Click to expand — Core Handbook (18 chapters)</summary>

| # | Notebook | Level | Key Concepts | Colab |
|---|----------|-------|-------------|-------|
| 01 | [Foundations of AI & the Agentic Paradigm](05_agentic_ai/chapter_01/01_tracing_the_perceive.ipynb) | Beginner | AI history, perception, agency | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/chapter_01/01_tracing_the_perceive.ipynb) |
| 02 | [RAG Foundations — Ingestion Pipeline](05_agentic_ai/chapter_03/01_the_six_stage_ingestion_pipeline.ipynb) | Beginner | Document chunking, embedding, vector store | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/chapter_03/01_the_six_stage_ingestion_pipeline.ipynb) |
| 03 | [A Fifteen-Line RAG Agent](05_agentic_ai/chapter_03/02_a_fifteen_line_rag_agent.ipynb) | Beginner | Minimal RAG implementation | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/chapter_03/02_a_fifteen_line_rag_agent.ipynb) |
| 04 | [Hybrid Search](05_agentic_ai/chapter_04/01_hybrid_search.ipynb) | Intermediate | BM25 + vector search fusion | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/chapter_04/01_hybrid_search.ipynb) |
| 05 | [Retrieval Evaluation Harness](05_agentic_ai/chapter_04/02_a_retrieval_evaluation_harness.ipynb) | Intermediate | Precision, recall, NDCG for RAG | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/chapter_04/02_a_retrieval_evaluation_harness.ipynb) |
| 06 | [Natural Language to SQL Tool](05_agentic_ai/chapter_05/01_a_natural_language_to_sql_tool.ipynb) | Intermediate | Text-to-SQL, schema grounding | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/chapter_05/01_a_natural_language_to_sql_tool.ipynb) |
| 07 | [Multi-Tool Investment Analyst](05_agentic_ai/chapter_06/01_a_multi_tool_investment_analyst.ipynb) | Intermediate | Tool-calling agents, financial analysis | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/chapter_06/01_a_multi_tool_investment_analyst.ipynb) |
| 08 | [No-Code Agent Automation (n8n)](05_agentic_ai/chapter_07/01_reading_a_real_n8n_workflow_s_exported_json.ipynb) | Beginner | Workflow JSON parsing, n8n | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/chapter_07/01_reading_a_real_n8n_workflow_s_exported_json.ipynb) |
| 09 | [Multi-Agent Supervisor Team](05_agentic_ai/chapter_08/01_a_three_specialist_supervisor_team.ipynb) | Intermediate | Supervisor pattern, specialist agents | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/chapter_08/01_a_three_specialist_supervisor_team.ipynb) |
| 10 | [Human-in-the-Loop Checkpoint](05_agentic_ai/chapter_09/01_adding_a_human_checkpoint_to_a_real_sequential_pipeline.ipynb) | Intermediate | Interrupt, approval gates | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/chapter_09/01_adding_a_human_checkpoint_to_a_real_sequential_pipeline.ipynb) |
| 11 | [AI Health Copilot](05_agentic_ai/chapter_10/01_the_ai_health_copilot.ipynb) | Intermediate | ML + agent integration, diabetes prediction | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/chapter_10/01_the_ai_health_copilot.ipynb) |
| 12 | [Vision Agent](05_agentic_ai/chapter_11/01_a_vision_agent.ipynb) | Intermediate | Multimodal image analysis | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/chapter_11/01_a_vision_agent.ipynb) |
| 13 | [QLoRA Fine-Tuning](05_agentic_ai/chapter_11/02_qlora_fine_tuning.ipynb) | Advanced | 4-bit quantization, LoRA adapters | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/chapter_11/02_qlora_fine_tuning.ipynb) |
| 14 | [Production Docker Deployment](05_agentic_ai/chapter_12/01_a_real_multi_service_docker_compose_file.ipynb) | Intermediate | Docker Compose, FastAPI service | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/chapter_12/01_a_real_multi_service_docker_compose_file.ipynb) |
| 15 | [Security & Rate Limiting](05_agentic_ai/chapter_13/01_hardening_the_chapter_12_deployment_with_rate_limiting_and_i.ipynb) | Intermediate | API hardening, CI/CD | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/chapter_13/01_hardening_the_chapter_12_deployment_with_rate_limiting_and_i.ipynb) |
| 16 | [SHAP Explainability](05_agentic_ai/chapter_14/01_real_shap_values.ipynb) | Intermediate | SHAP values, model interpretability | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/chapter_14/01_real_shap_values.ipynb) |
| 17 | [SQL RAG Agent (Bahasa Indonesia)](05_agentic_ai/additional_chapter/sql_rag_patria.ipynb) | Intermediate | SQL + RAG, bilingual demo | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/additional_chapter/sql_rag_patria.ipynb) |
| 18 | [SQL RAG Agent (English)](05_agentic_ai/additional_chapter/sql_rag_patria_en.ipynb) | Intermediate | SQL + RAG, English version | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/additional_chapter/sql_rag_patria_en.ipynb) |

</details>

<details>
<summary>📖 Click to expand — Use Cases: Early Detection & Equipment Performance (8 notebooks)</summary>

| # | Notebook | Level | Key Concepts | Colab |
|---|----------|-------|--------------|-------|
| 19 | [ReactorGuard Data Prep & Data Mining](05_agentic_ai/usecase_early_detection/ReactorGuard_DataPrep_DataMining.ipynb) | Intermediate | Sensor data, anomaly detection, data mining | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/usecase_early_detection/ReactorGuard_DataPrep_DataMining.ipynb) |
| 20 | [ReactorGuard Modeling & Root Cause Analysis](05_agentic_ai/usecase_early_detection/ReactorGuard_Modeling_RCA.ipynb) | Intermediate | ML modeling, RCA, early detection | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/usecase_early_detection/ReactorGuard_Modeling_RCA.ipynb) |
| 21 | [ReactorGuard AI Assistant Deployment](05_agentic_ai/usecase_early_detection/ReactorGuard_Deployment_AIAssistant.ipynb) | Advanced | AI agent deployment, Streamlit | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/usecase_early_detection/ReactorGuard_Deployment_AIAssistant.ipynb) |
| 22 | [Heat Exchanger Performance & RUL](05_agentic_ai/usecase_early_detection/HE_C307_Performance_RUL.ipynb) | Intermediate | Remaining useful life, performance curves | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/usecase_early_detection/HE_C307_Performance_RUL.ipynb) |
| 23 | [Granger Causality RCA](05_agentic_ai/usecase_early_detection/P1_RCA_Granger.ipynb) | Intermediate | Granger causality, root cause analysis | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/usecase_early_detection/P1_RCA_Granger.ipynb) |
| 24 | [Cleaning Schedule Optimizer](05_agentic_ai/usecase_early_detection/P2_Cleaning_Schedule_Optimizer.ipynb) | Intermediate | Optimization, maintenance scheduling | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/usecase_early_detection/P2_Cleaning_Schedule_Optimizer.ipynb) |
| 25 | [Adaptive Umin by Regime](05_agentic_ai/usecase_early_detection/P3_Adaptive_Umin_by_Regime.ipynb) | Advanced | Regime detection, adaptive thresholds | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/usecase_early_detection/P3_Adaptive_Umin_by_Regime.ipynb) |
| 26 | [Upset Classifier](05_agentic_ai/usecase_early_detection/P4_Upset_Classifier.ipynb) | Intermediate | Classification, process upsets | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/usecase_early_detection/P4_Upset_Classifier.ipynb) |

</details>

<details>
<summary>📖 Click to expand — Use Cases: RAG Workshop & AutoML Pipelines (3 notebooks)</summary>

| # | Notebook | Level | Key Concepts | Colab |
|---|----------|-------|--------------|-------|
| 27 | [PE Chatbot with RAG, Memory & LoRA](05_agentic_ai/usecase_rag_workshop/PE_Chatbot_MarkItDown_RAG_Memory_LoRA.ipynb) | Advanced | RAG, MarkItDown, memory, LoRA fine-tuning | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/usecase_rag_workshop/PE_Chatbot_MarkItDown_RAG_Memory_LoRA.ipynb) |
| 28 | [SDK U-Value AutoML Pipeline](05_agentic_ai/usecase_rag_workshop/SDK_UValue_AutoML_Pipeline.ipynb) | Intermediate | AutoML, feature engineering, model selection | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/usecase_rag_workshop/SDK_UValue_AutoML_Pipeline.ipynb) |
| 29 | [UCC1 Distributor Plate AutoML Pipeline](05_agentic_ai/usecase_rag_workshop/UCC1_DP_AutoML_Pipeline.ipynb) | Intermediate | AutoML, industrial use case | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/usecase_rag_workshop/UCC1_DP_AutoML_Pipeline.ipynb) |

</details>

<details>
<summary>📖 Click to expand — Use Cases: Health AI Prediction Systems (3 notebooks)</summary>

| # | Notebook | Level | Key Concepts | Colab |
|---|----------|-------|--------------|-------|
| 30 | [Diabetes Prediction System](05_agentic_ai/usecase_health_prediction/Multiple%20disease%20prediction%20system%20-%20diabetes.ipynb) | Beginner | SVM, classification, health data | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/usecase_health_prediction/Multiple%20disease%20prediction%20system%20-%20diabetes.ipynb) |
| 31 | [Heart Disease Prediction System](05_agentic_ai/usecase_health_prediction/Multiple%20disease%20prediction%20system%20-%20heart.ipynb) | Beginner | Logistic regression, feature analysis | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/usecase_health_prediction/Multiple%20disease%20prediction%20system%20-%20heart.ipynb) |
| 32 | [Parkinson's Disease Prediction System](05_agentic_ai/usecase_health_prediction/Multiple%20disease%20prediction%20system%20-%20Parkinsons.ipynb) | Beginner | SVM, voice features, Parkinson's detection | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/usecase_health_prediction/Multiple%20disease%20prediction%20system%20-%20Parkinsons.ipynb) |

</details>

---

### 🚀 Quick Start

#### Option 1: Google Colab (Recommended — Zero Setup)

1. Click any **Open in Colab** badge above
2. The notebook auto-installs dependencies and creates its SQLite database
3. Run all cells (`Runtime → Run All`) — done!

#### Option 2: Local Environment

```bash
git clone https://github.com/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni.git
cd Agentic-AI-Masterclass-Handbook-Usecases-Convergeni
pip install -r requirements.txt
jupyter notebook
```

---

### 🌟 Star This Repo

If you find this useful, please ⭐ **star this repository** and share it with your network. Every star helps more learners discover this free resource.

**[→ Star on GitHub](https://github.com/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni)**

---

<a id="panduan-bahasa-indonesia"></a>

## 🇮🇩 Panduan Bahasa Indonesia

### Apa Ini?

Repositori ini adalah **masterclass ilmu data lengkap, dari pemula hingga menengah**, yang mengajarkan lima pilar saling terhubung melalui satu teknologi terpadu: **SQLite**. Setiap konsep — mulai dari normalisasi database hingga optimisasi rute kendaraan — ditunjukkan dengan notebook Jupyter yang dapat dieksekusi, membuat datanya sendiri, menjalankan analisisnya sendiri, dan memvisualisasikan hasilnya sendiri.

Tanpa database cloud. Tanpa API berbayar untuk konten inti. Cukup `pip install` dan jalankan.

### Mengapa SQLite sebagai Fondasi?

SQLite sudah termasuk dalam Python. Tidak memerlukan konfigurasi, server, atau kredensial. Dengan mendasarkan setiap pilar pada SQLite, kita menghilangkan hambatan #1 dalam belajar: **pengaturan lingkungan**. Baik Anda di Google Colab, VS Code lokal, atau Raspberry Pi, notebook langsung berjalan.

### Arsitektur — Bagaimana 5 Pilar Terhubung

```mermaid
graph LR
    A["🏗️ 01 Rekayasa Data<br/>SQLite · SQL · ETL"] --> B["📐 02 Statistik<br/>Distribusi · Pengujian"]
    B --> C["🤖 03 Machine Learning<br/>Fitur · Model · Evaluasi"]
    C --> D["⚡ 04 Optimisasi<br/>LP · VRP · OR-Tools"]
    D --> E["🧠 05 AI Agentik<br/>Agen · RAG · LLM"]
    E -.->|"Memori Agen<br/>disimpan di SQLite"| A

    style A fill:#4CAF50,color:#fff
    style B fill:#2196F3,color:#fff
    style C fill:#FF9800,color:#fff
    style D fill:#9C27B0,color:#fff
    style E fill:#F44336,color:#fff
```

**Data mengalir dari kiri ke kanan:** data mentah direkayasa (Pilar 1), dianalisis secara statistik (Pilar 2), dimodelkan dengan ML (Pilar 3), dioptimalkan untuk keputusan (Pilar 4), dan diorkestrasi oleh agen cerdas (Pilar 5) — yang menyimpan memori mereka kembali di SQLite, melengkapi siklus.

---

### 📚 Kurikulum Lengkap

#### 🏗️ Pilar 1 — Rekayasa Data dengan SQLite (7 notebook)

<details>
<summary>📖 Klik untuk membuka — Normalisasi, SQL, Analitik, Visualisasi</summary>

| # | Notebook | Tingkat | Konsep Utama |
|---|----------|---------|-------------|
| 01 | [Normalisasi Database: UNF → 3NF](01_data_engineering/01_database_normalization_UNF_to_3NF.ipynb) | Pemula | Dependensi fungsional, 1NF/2NF/3NF, diagram ER |
| 02 | [SQL Lanjutan & Fungsi Window](01_data_engineering/02_advanced_sql_queries_and_window_functions.ipynb) | Menengah | CTE, ROW_NUMBER, LAG/LEAD, rata-rata bergerak |
| 03 | [Manajemen Data Pelanggan & Analitik](01_data_engineering/03_customer_data_management_and_analytics.ipynb) | Menengah | Analisis RFM, analisis kohort, estimasi CLV |
| 04 | [Analitik Kesehatan](01_data_engineering/04_healthcare_analytics_with_sqlite.ipynb) | Menengah | Alur pasien, tingkat rawat inap ulang, efikasi pengobatan |
| 05 | [Analisis & Visualisasi Deret Waktu](01_data_engineering/05_time_series_analysis_and_visualization.ipynb) | Menengah | Musiman, tren, rata-rata bergerak |
| 06 | [Visualisasi Data Geografis](01_data_engineering/06_geographic_data_visualization.ipynb) | Menengah | Jarak Haversine, kueri spasial, peta Folium |
| 07 | [Dasbor Interaktif dengan Plotly](01_data_engineering/07_interactive_dashboard_with_plotly.ipynb) | Menengah | Subplot Plotly, kartu KPI, dasbor eksekutif |

</details>

#### 📐 Pilar 2 — Statistik (2 notebook)

<details>
<summary>📖 Klik untuk membuka — Distribusi, Pengujian Hipotesis, Eksperimen A/B</summary>

| # | Notebook | Tingkat | Konsep Utama |
|---|----------|---------|-------------|
| 01 | [Statistik Deskriptif & Analisis Distribusi](02_statistics/01_descriptive_and_distribution_analysis.ipynb) | Pemula | Mean, IQR, skewness, KDE, uji normalitas |
| 02 | [Pengujian Hipotesis & Eksperimen A/B](02_statistics/02_hypothesis_testing_and_ab_experiments.ipynb) | Menengah | Uji-t Welch, Chi-Square, Cohen's d, analisis power |

</details>

#### 🤖 Pilar 3 — Machine Learning (2 notebook)

<details>
<summary>📖 Klik untuk membuka — Rekayasa Fitur, Model, Evaluasi, Logging</summary>

| # | Notebook | Tingkat | Konsep Utama |
|---|----------|---------|-------------|
| 01 | [Rekayasa Fitur SQL & ML Tabular](03_machine_learning/01_sql_feature_engineering_and_tabular_ml.ipynb) | Menengah | Fitur window, train/test split, RF, GBM |
| 02 | [Evaluasi Model & Logging Prediksi](03_machine_learning/02_model_evaluation_and_prediction_logging.ipynb) | Menengah | ROC-AUC, validasi silang, GridSearchCV |

</details>

#### ⚡ Pilar 4 — Optimisasi (5 notebook)

<details>
<summary>📖 Klik untuk membuka — LP, VRP, Perencanaan Produksi, Portofolio</summary>

| # | Notebook | Tingkat | Konsep Utama |
|---|----------|---------|-------------|
| 01 | [Alokasi Sumber Daya & Pemrograman Linear](04_optimisation/01_resource_allocation_linear_programming.ipynb) | Pemula | Formulasi LP, OR-Tools GLOP, harga bayangan |
| 02 | [Rute Kesehatan & Rantai Pasok (VRP)](04_optimisation/02_healthcare_supply_routing_vrp.ipynb) | Menengah | CVRP, jendela waktu, optimisasi rute |
| 03 | [Perencanaan Produksi & Penjadwalan Karyawan](04_optimisation/03_production_planning_and_scheduling.ipynb) | Pemula | LP campuran produk, perencanaan multi-periode, penjadwalan perawat MILP |
| 04 | [Optimisasi Jaringan Rantai Pasok](04_optimisation/04_supply_chain_network_optimization.ipynb) | Menengah | Transportasi, lokasi fasilitas, aliran jaringan |
| 05 | [Optimisasi Portofolio & Teknik Lanjutan](04_optimisation/05_portfolio_optimization_and_advanced_techniques.ipynb) | Menengah | Markowitz, frontier efisien, CVXPY, diagnosis ketidaklayakan |

</details>

#### 🧠 Pilar 5 — AI Agentik (32 notebook)

Lihat tabel lengkap di [bagian English](#-pillar-5--agentic-ai-32-notebooks) di atas — semua notebook dilengkapi badge Colab.

---

### 🚀 Mulai Cepat

#### Opsi 1: Google Colab (Disarankan — Tanpa Pengaturan)

1. Klik badge **Open in Colab** di tabel di atas
2. Notebook otomatis memasang dependensi dan membuat database SQLite-nya
3. Jalankan semua sel (`Runtime → Run All`) — selesai!

#### Opsi 2: Lingkungan Lokal

```bash
git clone https://github.com/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni.git
cd Agentic-AI-Masterclass-Handbook-Usecases-Convergeni
pip install -r requirements.txt
jupyter notebook
```

---

### 🌟 Beri Bintang Repo Ini

Jika Anda merasa ini bermanfaat, silakan ⭐ **beri bintang repositori ini** dan bagikan ke jaringan Anda. Setiap bintang membantu lebih banyak pelajar menemukan sumber daya gratis ini.

**[→ Beri Bintang di GitHub](https://github.com/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni)**

---

## License

This repository is provided for **educational and personal learning purposes**. All content is original work.

**Published exclusively on [Convergeni](https://convergeni.com)**

---

<div align="center">

**Made with 💡 by Harry Patria**

*First Edition · Glasgow 2026*

[Convergeni](https://convergeni.com) · [Patria & Co.](https://www.patriaco.co.uk) · [DOI: 10.5281/zenodo.22049522](https://doi.org/10.5281/zenodo.22049522)

</div>
