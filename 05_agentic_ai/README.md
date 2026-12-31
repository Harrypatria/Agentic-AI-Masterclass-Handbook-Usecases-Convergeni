# 🧠 Pillar 5 — Agentic AI

41 notebooks covering the full spectrum of AI agents: from foundational concepts through RAG systems, multi-agent orchestration, production deployment, and real-world industry use cases.

## Quick Start

```bash
pip install -r requirements.txt
# Set your API key (required for LLM-based notebooks)
export OPENAI_API_KEY="your-key-here"
jupyter notebook
```

> **Note:** Chapters 1–16 require an OpenAI API key. The use-case notebooks in `usecase_health_prediction/` run entirely offline with scikit-learn.

## Core Chapters

| Chapter | Topic | Colab |
|---------|-------|-------|
| 01 | Foundations of AI & the Agentic Paradigm | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/chapter_01/01_tracing_the_perceive.ipynb) |
| 03 | RAG Ingestion Pipeline & 15-Line RAG Agent | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/chapter_03/01_the_six_stage_ingestion_pipeline.ipynb) |
| 05 | Natural Language to SQL Tool | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/chapter_05/01_a_natural_language_to_sql_tool.ipynb) |
| 06 | Multi-Tool Investment Analyst Agent | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/chapter_06/01_a_multi_tool_investment_analyst.ipynb) |
| 08 | Three-Specialist Supervisor Team | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/chapter_08/01_a_three_specialist_supervisor_team.ipynb) |
| 10 | AI Health Copilot | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/chapter_10/01_the_ai_health_copilot.ipynb) |
| 11 | QLoRA Fine-Tuning | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/05_agentic_ai/chapter_11/02_qlora_fine_tuning.ipynb) |

## Use Cases

| Folder | Notebooks | Description |
|--------|-----------|-------------|
| `usecase_early_detection/` | 8 | ReactorGuard anomaly detection, equipment RUL, Granger causality |
| `usecase_rag_workshop/` | 3 | PE Chatbot RAG + LoRA, industrial AutoML pipelines |
| `usecase_health_prediction/` | 3 | Diabetes, heart disease, Parkinson's prediction (no API key needed) |

<details>
<summary>📖 TL;DR — Click to expand detailed descriptions</summary>

### Core Handbook (Chapters 1–16)

The handbook walks through the complete journey of building production AI systems:

1. **Foundations** — AI history, perception, the agentic paradigm
2. **Retrieval** — RAG pipelines, vector stores, hybrid search, evaluation harnesses
3. **Tool Use** — Natural language to SQL, multi-tool agents, investment analysts
4. **Orchestration** — Supervisor teams, workflow engines, human-in-the-loop checkpoints
5. **Applications** — Health copilots, vision agents, fine-tuning with QLoRA
6. **Production** — Docker deployment, FastAPI services, rate limiting, SHAP explainability

### Industry Use Cases

- **Early Detection** — End-to-end pipeline for industrial equipment: data prep → data mining → ML modeling → root cause analysis → AI assistant deployment. Includes Granger causality, cleaning schedule optimization, and upset classification.
- **RAG Workshop** — Real petrochemical industry use cases: document chatbot with MarkItDown + RAG + memory + LoRA, and AutoML pipelines for equipment performance prediction.
- **Health Prediction** — Three disease prediction systems (diabetes, heart, Parkinson's) using SVM and logistic regression. Runs entirely offline — no API key needed.

### How to Evaluate Results

- Core chapters: Follow the markdown instructions. Most notebooks produce conversational output from the LLM agent. Verify the agent uses the correct tools and returns grounded answers.
- Use cases: Each notebook outputs model accuracy, confusion matrices, and feature importance plots. Compare metrics against the baselines described in the markdown cells.

</details>
