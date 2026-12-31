# ⚡ Pillar 4 — Optimisation

Five notebooks covering linear programming, vehicle routing, production planning, supply chain network design, and portfolio optimization — using OR-Tools, PuLP, and SciPy with SQLite.

## Quick Start

```bash
pip install -r requirements.txt
jupyter notebook
```

## Notebooks

| # | Notebook | Level | Colab |
|---|----------|-------|-------|
| 01 | [Resource Allocation & Linear Programming](01_resource_allocation_linear_programming.ipynb) | Beginner | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/04_optimisation/01_resource_allocation_linear_programming.ipynb) |
| 02 | [Healthcare & Supply Chain Routing (VRP)](02_healthcare_supply_routing_vrp.ipynb) | Intermediate | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/04_optimisation/02_healthcare_supply_routing_vrp.ipynb) |
| 03 | [Production Planning with PuLP](03_production_planning_with_pulp.ipynb) | Beginner | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/04_optimisation/03_production_planning_with_pulp.ipynb) |
| 04 | [Supply Chain Network Optimization](04_supply_chain_network_optimization.ipynb) | Intermediate | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/04_optimisation/04_supply_chain_network_optimization.ipynb) |
| 05 | [Portfolio Optimization & Employee Scheduling](05_portfolio_and_scheduling_optimization.ipynb) | Intermediate | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/04_optimisation/05_portfolio_and_scheduling_optimization.ipynb) |

<details>
<summary>📖 TL;DR — Click to expand detailed descriptions</summary>

### What You'll Learn

- **Notebook 01** — Formulate LP problems (decision variables, objective functions, constraints). Solve with OR-Tools GLOP. Visualize 2D feasible regions. Analyze shadow prices and sensitivity.
- **Notebook 02** — Solve TSP and Capacitated VRP with OR-Tools routing solver. Optimize clinic supply delivery with capacity constraints. Compare naive vs optimized routes with color-coded plots.
- **Notebook 03** — Product-mix LP and multi-period production planning with inventory carry-over using PuLP. Shadow prices and parametric sensitivity analysis.
- **Notebook 04** — Transportation problem, facility location (mixed-integer), and multi-echelon network flow optimization. Network flow diagrams and cost breakdown charts.
- **Notebook 05** — Markowitz mean-variance portfolio optimization with efficient frontier (SciPy). Employee shift scheduling MILP with binary assignment variables (PuLP).

### How to Evaluate Results

- Each solver prints its status (OPTIMAL, FEASIBLE, etc.) and the objective value.
- Allocation bar charts and route plots let you visually verify the solution makes sense.
- All results are stored to SQLite tables — query them to confirm values match the solver output.

</details>
