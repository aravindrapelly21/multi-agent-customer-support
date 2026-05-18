# Multi-Agent Customer Support System

> **Python · OpenAI API · LangChain · BM25 · FastAPI · Arize Phoenix**

An end-to-end agentic AI pipeline that automatically routes, decomposes, and resolves customer support requests using LLM-powered agents — grounded in verified policy documentation via retrieval-augmented generation (RAG).

---

## Problem

Manual customer support workflows suffer from three compounding issues:

- **Routing latency** — requests are triaged by hand before any work begins
- **Inconsistent responses** — agents answering from memory produce variable quality with no policy grounding
- **No quality signal** — no systematic way to evaluate whether responses are accurate or complete

---

## What Was Built

A production-quality multi-agent pipeline with four distinct layers:

```
Incoming Request
       │
       ▼
┌─────────────────┐
│  Routing Agent  │  ← Classifies and routes to department-specific sub-agent
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Planning Agent  │  ← Decomposes request into actionable steps via tool use
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  RAG Retrieval  │  ← BM25 search over SOP knowledge base for policy grounding
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│    Response     │  ← Grounded, structured output via FastAPI endpoint
└─────────────────┘
         │
         ▼
┌─────────────────┐
│  Eval Pipeline  │  ← LLM-as-Judge + Arize Phoenix tracing per calibration cycle
└─────────────────┘
```

### Routing Agent
LLM-powered classifier using OpenAI's function-calling API with structured output schemas. Reads incoming requests and routes them to the correct department-specific sub-agent with consistent, parseable decisions.

### Planning Agent
Receives the routed request and decomposes it into a sequence of actionable steps. Built on LangChain's agent framework with tool-use capabilities — the agent decides which retrieval or execution steps are needed to fulfil the request.

### RAG Retrieval Layer
BM25-based retrieval pipeline over a knowledge base of standard operating procedures (SOPs). When the planning agent requires policy context, it queries this layer and injects relevant documentation chunks into the prompt as grounding context — reducing hallucination risk.

### Evaluation Pipeline
Automated benchmarking harness using **LLM-as-Judge** methodology. Custom benchmark datasets were constructed per workflow type. Judges assessed routing accuracy, retrieval relevance, and response quality across every calibration iteration, with full traces captured via Arize Phoenix.

---

## AI Tools Used

| Tool | Purpose |
|---|---|
| **OpenAI API (GPT-4)** | Core LLM — routing classification, planning, and response generation via function-calling and structured outputs |
| **LangChain** | Agent orchestration — managing tool use, memory, and multi-step reasoning chains |
| **BM25 (`rank-bm25`)** | Keyword-weighted retrieval over the SOP knowledge base for policy grounding |
| **Arize Phoenix** | LLM observability — full call tracing, latency monitoring, prompt/response logging |
| **LLM-as-Judge** | Automated evaluation of routing accuracy, retrieval consistency, and response quality |
| **FastAPI** | REST API layer exposing the agent system as a deployable service endpoint |

---

## Tech Stack

```
Python 3.11
├── openai              — LLM inference + function calling
├── langchain           — agent orchestration + tool use
├── rank-bm25           — retrieval layer
├── fastapi + uvicorn   — API serving
├── arize-phoenix       — observability + tracing
└── pandas / numpy      — data handling for eval datasets
```

---

## Outcomes

- **Routing accuracy improved measurably** across successive calibration cycles, tracked through the LLM-as-Judge evaluation harness with documented delta scores per cycle
- **Grounded responses** via RAG retrieval significantly reduced instances of the model generating answers inconsistent with policy documentation
- **Reusable architecture** — retrieval, evaluation, and orchestration modularised as independent components, enabling rapid model substitution and experimentation
- **Full observability** — end-to-end LLM call traces in Arize Phoenix provided visibility into latency, token usage, and failure patterns

---

## Engineering Approach

Built using **Continuous Calibration and Continuous Deployment (CCCD)** — an iterative loop of:

1. Deploy agent configuration
2. Run evaluation harness against benchmark datasets
3. Analyse failure modes through Arize Phoenix traces
4. Release improved configuration

This treats agent behaviour as a measurable, tunable property rather than a fixed output — borrowing from ML model development practices and applying them to LLM agent systems.

Each layer exposes a clean interface, enabling independent testing and substitution. The FastAPI layer wraps the full pipeline as a deployable REST service with structured output contracts at every agent boundary.

---

## Project Structure

```
multi-agent-support/
├── agents/
│   ├── router.py          # Routing agent — classifies and dispatches requests
│   ├── planner.py         # Planning agent — decomposes tasks using tool use
│   └── responder.py       # Response generation with RAG-grounded context
├── retrieval/
│   ├── bm25_index.py      # BM25 index builder and query interface
│   └── knowledge_base/    # SOP documents used for grounding
├── evaluation/
│   ├── judge.py           # LLM-as-Judge evaluation logic
│   ├── benchmarks/        # Custom benchmark datasets per workflow type
│   └── metrics.py         # Routing accuracy, retrieval relevance, response quality
├── api/
│   └── main.py            # FastAPI endpoint wrapping the full pipeline
├── tracing/
│   └── phoenix_setup.py   # Arize Phoenix instrumentation
└── README.md
```

---

## Author

**Aravind Rapelly**
[aravindhrapelli@gmail.com](mailto:aravindhrapelli@gmail.com) · [linkedin.com/in/aravind-rapelly](https://linkedin.com/in/aravind-rapelly)
