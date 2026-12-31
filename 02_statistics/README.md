# 📐 Pillar 2 — Statistics & Hypothesis Testing

Two notebooks covering descriptive statistics, distribution analysis, hypothesis testing, and A/B experiments — all computed from SQLite data.

## Quick Start

```bash
pip install -r requirements.txt
jupyter notebook
```

## Notebooks

| # | Notebook | Level | Colab |
|---|----------|-------|-------|
| 01 | [Descriptive & Distribution Analysis](01_descriptive_and_distribution_analysis.ipynb) | Beginner | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/02_statistics/01_descriptive_and_distribution_analysis.ipynb) |
| 02 | [Hypothesis Testing & A/B Experiments](02_hypothesis_testing_and_ab_experiments.ipynb) | Intermediate | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/02_statistics/02_hypothesis_testing_and_ab_experiments.ipynb) |

<details>
<summary>📖 TL;DR — Click to expand detailed descriptions</summary>

### What You'll Learn

- **Notebook 01** — Compute mean, median, variance, standard deviation, IQR, skewness, and kurtosis via SQL aggregates and Python. Visualize distributions with histograms, KDE plots, box plots, and Q-Q plots. Run Shapiro-Wilk and D'Agostino normality tests. Demonstrate the Central Limit Theorem.
- **Notebook 02** — Formulate null and alternative hypotheses. Run Welch's t-test, paired t-test, Chi-Square test of independence, Mann-Whitney U, and one-way ANOVA on customer and healthcare cohorts from SQLite. Calculate effect sizes (Cohen's d), construct confidence intervals, and apply Bonferroni correction for multiple comparisons.

### How to Evaluate Results

- Each test prints the test statistic, p-value, and a plain-language verdict (reject/fail to reject).
- Visualizations overlay group distributions and shade confidence intervals so you can visually confirm the statistical conclusions.
- Compare your p-values against α = 0.05 and verify effect sizes are consistent with the plotted distributions.

</details>
