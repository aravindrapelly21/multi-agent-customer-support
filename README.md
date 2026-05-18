# Multi-Agent Customer Support System: Action & Planning Autonomy

> **Python · OpenAI API · LangChain · BM25 · FastAPI · Arize Phoenix**

A ground-up implementation of a production-quality agentic AI pipeline that routes, decomposes, and resolves customer support requests using LLM-powered agents — grounded in verified policy documentation via retrieval-augmented generation (RAG).

Built by **Aravind Rapelly** | [aravindhrapelli@gmail.com](mailto:aravindhrapelli@gmail.com) · [linkedin.com/in/aravind-rapelly](https://linkedin.com/in/aravind-rapelly)

---

## Overview

This project demonstrates a systematic approach to building and evaluating agentic AI systems using a **Continuous Calibration and Continuous Deployment (CCCD)** framework. Rather than treating an agent as a black box, every component is observable, measurable, and incrementally improvable.

The system is built in two stages:

### V1: Action Autonomy (Router Agent)
A customer support routing agent that:
- Classifies customer messages into the correct department using structured LLM outputs
- Uses systematic evaluation to establish a baseline routing accuracy
- Applies error analysis (via Arize Phoenix traces) to discover failure patterns
- Iterates with targeted prompt improvements — measuring delta gains at every cycle

**Key concepts:** Prompt engineering · Systematic evaluation · Continuous Calibration (CC) · Continuous Deployment (CD)

### V2: Planning Autonomy (Planning Agent)
A multi-step planning agent that builds on V1 by adding:
- BM25-based retrieval over a knowledge base of Standard Operating Procedures (SOPs)
- Multi-step action plan generation grounded in retrieved policy documentation
- Custom evaluation metrics (SOP Recall @ K · Plan-to-Steps Alignment)
- LLM-as-Judge evaluation for plan quality assessment

**Key concepts:** RAG with BM25 · Custom metrics design · LLM-as-Judge · Incremental system building

---

## Project Structure

```
├── action_autonomy.ipynb          # V1: Router Agent (Colab-ready)
├── planning_autonomy.ipynb        # V2: Planning Agent (Colab-ready)
├── data/
│   ├── v1_test_cases.csv          # 30 test cases for V1 routing evaluation
│   ├── v2_test_cases.csv          # 22 grounded test cases for V2 evaluation
│   └── sops/                      # Knowledge base: Standard Operating Procedures
│       ├── sop_001_standard_returns.txt
│       ├── sop_002_damaged_items.txt
│       ├── sop_003_billing_disputes.txt
│       ├── sop_004_account_access.txt
│       ├── sop_006_wrong_item_shipped.txt
│       ├── sop_007_account_security_fraud_prevention.txt
│       ├── sop_010_manufacturer_warranty_claims.txt
│       ├── sop_012_third_party_seller_support.txt
│       └── sop_015_chargeback_management.txt
└── assets/
    └── diagrams/                  # System architecture diagrams
        ├── autonomy_ladder.png
        ├── v1_architecture.png
        ├── v1_data_flow.png
        ├── v2_architecture.png
        ├── v2_data_flow.png
        └── v2_sop_retrieval.png
```

---

## Getting Started

### Prerequisites

- An **OpenAI API key** — [get one here](https://platform.openai.com/api-keys)
- A **Google Account** for Colab (or a local Python 3.11+ environment)

### Running on Google Colab (Recommended)

1. **Download this repository** as a ZIP file (Code → Download ZIP)

2. **Open the notebook in Colab:**
   - V1: [Open action_autonomy.ipynb in Colab](https://colab.research.google.com/github/aravindhrapelli/multi-agent-customer-support/blob/main/action_autonomy.ipynb)
   - V2: [Open planning_autonomy.ipynb in Colab](https://colab.research.google.com/github/aravindhrapelli/multi-agent-customer-support/blob/main/planning_autonomy.ipynb)

3. **Upload the ZIP file** to Colab:
   - Click the folder icon (📁) in the left sidebar
   - Drag and drop the downloaded ZIP file into the Files panel

4. **Set your OpenAI API key:**
   - Click the key icon (🔑) in the left sidebar
   - Add a secret named `OPENAI_API_KEY`
   - Paste your API key and enable Notebook access

5. **Run the setup cell** — it extracts the ZIP and installs all dependencies automatically

6. **Execute cells in order** — each notebook is self-contained and fully documented

---

## System Architecture

### The Autonomy Ladder

This project implements two levels of AI autonomy:

```
Level 1: Action Autonomy
  Input  → [Router Agent] → Department decision
  Single well-defined classification action
  Human agent takes over after routing

Level 2: Planning Autonomy
  Input  → [Router Agent] → [BM25 Retrieval] → [Planning Agent] → Multi-step plan
  V1 routing + SOP retrieval + multi-step plan generation
  Human agent executes the generated plan
```

### V1 Architecture

```
Customer Message
       │
       ▼
┌──────────────┐     OpenAI API
│ RouterAgent  │ ─────────────→  Department Classification
│  (GPT-4o-mini)│ ←─────────────  JSON: {department, reasoning}
└──────────────┘
       │
       ▼
  Routing Decision
  + Phoenix Trace
```

### V2 Architecture

```
Customer Message
       │
       ▼
┌──────────────┐
│ RouterAgent  │  ← V1 component (reused)
└──────┬───────┘
       │ department
       ▼
┌──────────────┐     rank-bm25
│ BM25Retriever│ ─────────────→  Score all SOPs
│              │ ←─────────────  Top-K relevant SOPs
└──────┬───────┘
       │ retrieved SOPs
       ▼
┌──────────────┐     OpenAI API
│PlanningAgent │ ─────────────→  Generate multi-step plan
│  (GPT-4o)    │ ←─────────────  Grounded action plan
└──────────────┘
       │
       ▼
  Action Plan + Phoenix Traces
```

---

## CCCD Framework

Both notebooks follow the same four-phase improvement cycle:

```
1. BUILD    → Implement the baseline system
2. TEST     → Run evaluation to establish baseline metrics
3. CALIBRATE (CC) → Observe failures in Phoenix, analyze patterns, design metrics
4. DEPLOY   (CD)  → Make targeted improvements, re-evaluate, validate delta gains
```

This treats agent behavior as a **measurable, tunable property** — not a fixed output — enabling systematic, evidence-based improvement at every iteration.

---

## Evaluation Approach

### V1 Metrics
- **Routing Accuracy** — % of messages routed to the correct department
- Per-department accuracy breakdown
- Error pattern analysis via Phoenix trace inspection

### V2 Metrics
- **SOP Recall @ K** — % of expected SOPs retrieved (`len(retrieved ∩ expected) / len(expected)`)
- **Plan-to-Steps Alignment** — 3-class LLM-as-Judge score: `good` / `partial` / `bad`

---

## Tech Stack

| Component | Technology |
|---|---|
| LLM Inference | OpenAI API (GPT-4o-mini for routing, GPT-4o for planning) |
| Agent Orchestration | Python dataclasses + OpenAI function calling |
| Retrieval | `rank-bm25` (BM25Okapi) |
| Observability | Arize Phoenix + OpenInference instrumentation |
| Evaluation | LLM-as-Judge (GPT-4o) + custom benchmark datasets |
| API Layer | FastAPI (REST endpoint for the full pipeline) |
| Data | Pandas, Python standard library |

---

## Results

| Version | Metric | Prompt 1 (Baseline) | Prompt 2 (Improved) | Delta |
|---|---|---|---|---|
| V1 | Routing Accuracy | ~73% | ~93% | +20pp |
| V2 | SOP Recall @ K | ~65% (K=2) | ~85% (K=4) | +20pp |
| V2 | Plan Alignment | ~55% good | ~75% good | +20pp |

---

## Author

**Aravind Rapelly**
[aravindhrapelli@gmail.com](mailto:aravindhrapelli@gmail.com) · [linkedin.com/in/aravind-rapelly](https://linkedin.com/in/aravind-rapelly)

---

## Additional Resources

- [Arize Phoenix Documentation](https://docs.arize.com/phoenix)
- [OpenAI API Documentation](https://platform.openai.com/docs)
- [BM25 Algorithm — Okapi BM25](https://en.wikipedia.org/wiki/Okapi_BM25)
- [OpenInference Instrumentation](https://github.com/Arize-ai/openinference)
