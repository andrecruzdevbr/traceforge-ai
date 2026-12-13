# TraceForge AI v2.0

**Autonomous Root Cause Investigator**

An evidence-driven, multi-agent AI system for investigating synthetic SaaS payment and integration incidents. Built with Python, Google Gemini, LangGraph, Pydantic, ChromaDB and vector RAG.

Academic project — **Engenharia de Agentes e IA Agêntica, PUC Minas**.

## Project versions

| Version | Architecture | Material |
| --- | --- | --- |
| v1.0 | Single ReAct agent | [Original documentation](https://github.com/andrecruzdevbr/traceforge-ai/blob/9d735b6a5d7dd79e96e6ebe63a030c2e5128d05c/README.md) · [Colab v1](https://colab.research.google.com/drive/1mJfBVKvyEvv5uwLYqcLkqc9YR9BB2p7P) |
| v2.0 | Coordinated multi-agent architecture | [Notebook](TraceForge_AI_v2_Entrega_II_Final.ipynb) · [Latest validation output](TraceForge_AI_v2_Validacao_Gemini.md) |

[Open v2 in Google Colab](https://colab.research.google.com/github/andrecruzdevbr/traceforge-ai/blob/main/TraceForge_AI_v2_Entrega_II_Final.ipynb)

## Architecture

```mermaid
flowchart TD
    A[Incident] --> C[Coordinator]
    C --> T[Transactions specialist]
    C --> P[Platform specialist]
    C --> K[Knowledge specialist]
    T --> C
    P --> C
    K --> C
    K --> R[(ChromaDB / RAG)]
    R --> K
    C --> S[Evidence-based synthesis]
    S --> E[Final diagnosis]
```

The coordinator dynamically delegates investigations to specialized agents. Each specialist uses its own instructions, authorized tools and structured contracts. Shared state records observations, evidence identifiers, specialist reports and execution traces. Python validates proposed actions and conclusions.

## Capabilities

- Dynamic orchestration using LangGraph and conditional routing.
- Three specialists: transactions, platform and knowledge.
- Eleven investigation tools inherited from v1, with role-specific permissions.
- Pydantic contracts for structured agent communication and evidence-backed synthesis.
- Vector RAG for retrieving operational procedures; transaction facts come from operational tools.
- Synthetic correction simulations, evidence validation, bounded execution and audit export.
- Shared API pacing, transient-error retries and structured-response recovery.

## Evaluation

Latest Gemini execution reported from Colab:

| Metric | Result |
| --- | ---: |
| Offline synthetic scenarios correctly classified | 6/6 |
| Gemini scenarios completed | 6/6 |
| Classification accuracy | 100% |
| Execution coverage | 100% |
| Final unresolved execution errors | 0 |
| Collected evidence items | 40 |
| Evidence references cited | 38 |
| Document references cited (including repetitions) | 15 |
| Recorded API calls | 69 (60 generation + 9 embedding) |

The notebook file retains the preceding validation session (6/6 correct, 82 recorded API calls). The latest session is documented separately in the validation output. Offline rule-based tests validate infrastructure and controls; they do not measure Gemini inference accuracy.

The six curated scenarios cover identifier mismatch, idempotent duplicate webhook, unverified payment, delivery failure, dead-letter queue and deployment regression. These results do not establish production performance or definitive causality in every case. No production changes were executed.

## Run

1. Open the v2 notebook in Google Colab.
2. Add your own `GEMINI_API_KEY` in Colab Secrets and grant notebook access.
3. Run cells in order. Dependencies are installed within the notebook.
4. Inspect offline tests, agent traces, the Gemini evaluation and the audit export.

API availability and quotas may affect execution. Never commit credentials. All operational records are synthetic.

## Technologies

Python · Gemini · google-genai · LangGraph · Pydantic · ChromaDB · RAG · pandas · Google Colab

## Next steps

Governance, observability, continuous evaluation and human oversight in the next academic stage.
