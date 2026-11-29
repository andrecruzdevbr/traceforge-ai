# TraceForge AI v1.0

**Autonomous Root Cause Investigator**

An evidence-driven, single-agent AI system for investigating synthetic SaaS payment and integration incidents. Built with **Python**, **Gemini**, **ReAct**, **ChromaDB** and **vector RAG**, and designed to run in **Google Colab**.

[Open the latest notebook in Google Colab](https://colab.research.google.com/drive/1mJfBVKvyEvv5uwLYqcLkqc9YR9BB2p7P)

## Architecture

```text
Incident + objectives
        |
  Gemini ReAct agent
  (decide / act / observe)
        |
  Python runtime & guardrails
   /       |         \
11 tools  RAG     Isolated
          |       simulation
       ChromaDB
   \       |         /
   Evidence-backed report
```

One LLM agent chooses the next action. Python tools fetch operational evidence, while the runtime enforces limits, validates structured decisions and evidence identifiers, and handles transient errors. RAG retrieves contextual procedures, not transaction facts.

## Features

- **11 investigation tools:** payment and order records, webhooks, logs, queue status, deployment context, invariant checks, knowledge retrieval, and isolated hypothesis testing.
- **ReAct loop:** tool selection follows a decide–act–observe cycle.
- **Vector RAG:** Gemini embeddings + ChromaDB; 12 synthetic knowledge documents organized into 19 chunks in the evaluated index.
- **Pydantic structured outputs**, evidence identifiers and checked document citations.
- **Robust runtime:** bounded steps and tool calls, request pacing, retries and validation feedback.
- **Safe demonstrations:** synthetic incidents, no real payment integrations and no production mutations.

## Evaluation

| Metric | Result |
| --- | ---: |
| Offline tests | 28 / 28 passed |
| Synthetic incidents correctly classified | 6 / 6 |
| Accuracy on the evaluated synthetic suite | 100% |
| API interruptions in the final run | 0 |

The tested incidents cover confirmed failures, an idempotent duplicate webhook scenario and an inconclusive case with insufficient payment evidence. A separate live investigation verified that the Gemini agent could call the RAG tool and cite a retrieved source.

**Evaluation limitation:** Results reflect six curated synthetic incidents in the tested run. They do not establish generalization to real-world incidents or guarantee production accuracy.

## Run

1. Open the Colab notebook linked above.
2. Store your own `GEMINI_API_KEY` using **Google Colab Secrets** and enable access for the notebook.
3. Run cells sequentially; dependencies are installed within the notebook.
4. Inspect the offline tests, RAG demonstration, tool traces and incident classification table.

Never paste API keys in code or commit them to GitHub. Gemini API executions depend on current access, quotas and availability. Readers can review saved outputs without re-running the notebook.

## Technologies

Python · Google Gemini · google-genai · ReAct · RAG · ChromaDB · Pydantic · pandas · Google Colab

## Context

Academic project created for **Engenharia de Agentes e IA Agêntica** at **PUC Minas**. This repository documents the first-stage single-agent implementation.
