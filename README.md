# TraceForge AI v3.0

**Autonomous Root Cause Investigator — Governed Multi-Agent AI**

An evidence-driven, multi-agent AI system for investigating synthetic SaaS payment and integration incidents. Built with Python, Google Gemini, LangGraph, Pydantic, ChromaDB and vector RAG.

Academic project — **Engenharia de Agentes e IA Agêntica, PUC Minas**.  
Author: André Douglas da Silva Cruz.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/andrecruzdevbr/traceforge-ai/blob/main/TraceForge_AI_v3.ipynb)

## Project versions

| Version | Architecture | Material |
| --- | --- | --- |
| v1.0 | Single ReAct agent | [Original documentation](https://github.com/andrecruzdevbr/traceforge-ai/blob/9d735b6a5d7dd79e96e6ebe63a030c2e5128d05c/README.md) · [Colab v1](https://colab.research.google.com/drive/1mJfBVKvyEvv5uwLYqcLkqc9YR9BB2p7P) |
| v2.0 | Coordinated multi-agent architecture | [Notebook](TraceForge_AI_v2.ipynb) · [Validation output](TraceForge_AI_v2_Validacao_Gemini.md) |
| **v3.0** | **Governed, observable and evaluated multi-agent system** | [Final notebook](TraceForge_AI_v3.ipynb) · [Gemini validation](TraceForge_AI_v3_Validacao_Gemini.md) |

## Architecture

```mermaid
flowchart TD
    A[Incident] --> C[Coordinator]
    C --> T[Transactions specialist]
    C --> P[Platform specialist]
    C --> K[Knowledge specialist]
    T --> B[Governed tool broker]
    P --> B
    K --> B
    B --> C
    K <--> R[(ChromaDB / RAG)]
    C --> S[Evidence-based synthesis]
    S --> G[Evidence validation and risk policy]
    G -->|Low risk| F[Close workflow]
    G -->|Elevated risk or guardrail| H[Human review checkpoint]
    H -->|Reject| E[Close without action]
    H -->|Approve diagnosis| F
    H -->|Approve simulation| I[Isolated simulation]
    I --> F
```

The coordinator dynamically delegates investigations to three specialists. Pydantic contracts and shared state preserve evidence identifiers, specialist reports and execution traces. The LLM proposes; the runtime validates; the human authorizes higher-risk simulations.

## Capabilities

- LangGraph conditional routing and resumable Human-in-the-Loop checkpoints.
- Role-based tool allowlists, incident-specific access scope and structured input validation.
- Eleven inherited tools; corrective simulation is reserved for an explicitly approved proposal, not the autonomous specialists.
- Pydantic contracts, evidence/reference validation and safe fallback to an inconclusive diagnosis.
- Vector RAG for operational procedures; transaction facts come from synthetic operational records.
- Heuristic PII and prompt-injection checks, bounded delegation, execution deadlines, token limits, API pacing and retries.
- Structured JSONL audit events with SHA-256 hash chaining, per-run metrics, CSV/JSON export and local ZIP generation.
- Instrumented quality, task success, coverage, reliability, errors, human escalation, resource consumption, latency and estimated cost.

## Validation

Results from the real Gemini session preserved in the final notebook (26 December 2026):

| Metric | Offline | Gemini real |
| --- | ---: | ---: |
| Diagnostic coverage | 100% | 100% |
| Classification accuracy | 100% | 100% |
| Coded root-cause accuracy | 100% | 100% |
| Governed task success | 100% | 83.33% |
| Closed workflows | 6/6 | 6/6 |
| Final errors | 0 | 0 |
| Human escalation | 83.33% | 100% |
| Guardrail blocks | 0 | 11 |
| Final synthesis reference validity | 100% | 100% |
| Verified audit chains | 6/6 | 6/6 |
| API + tool interactions | 49 | 110 |
| Mean active latency (s) | 0.028767 | 86.3633 |
| Estimated incident cost (USD) | 0 | 0.047628 |

**10/10 automated governance test groups passed.** During real Gemini evaluation, all six synthetic incidents matched both the expected classification and coded cause. Five human reviews were approved and one intentionally rejected to exercise the rejection path. Four corrective simulations were authorized and completed in isolation. Eleven invalid intermediate reference events were blocked; final synthesis reference validity was 100%.

Real inference used 58 generation and 6 retrieval embedding attempts across the incidents. Including initial knowledge-base indexing, the total estimated cost was **0.0479268 USD**. This is a token-based estimate, not actual billing. The offline tests use programmed decisions and do not measure Gemini inference accuracy.

The curated scenarios cover identifier mismatch, idempotent duplicate webhook, unverified payment, delivery failure, dead-letter queue and deployment regression. See the [detailed validation report](TraceForge_AI_v3_Validacao_Gemini.md) for the incident outcomes, controls, and measurement definitions.

## Run in Google Colab

1. Open the v3 notebook using the Colab badge above.
2. Add your own `GEMINI_API_KEY` to Colab Secrets and grant notebook access.
3. Run the cells in order (dependencies are installed automatically).
4. Inspect the offline test results and real Gemini diagnostics in sections 9 and 10.
5. In the Human-in-the-Loop cell, inspect each pending proposal and set `INCIDENTE_REVISAO` and `DECISAO_HUMANA` to the selected incident and either `aprovar` or `rejeitar`. Rerun this cell for each pending review. Both fields are empty by default; no automatic approval is granted.
6. Run section 11 to inspect the observability dashboard and generate the local audit archive.

The only external requirement for the real inference run is your API key. API availability and quotas can affect execution; results may vary. Never commit credentials.

## Privacy, governance and limitations

All operational data are synthetic. The project uses a closed incident catalog, role-specific permissions, heuristic privacy checks and restricted simulations. It is aligned with selected LGPD principles but does not establish full legal compliance. A real deployment would require a formal privacy and security assessment, stronger identity and authorization controls, durable checkpoints and protected audit storage. The hash chain is not tamper-proof, and filters do not detect all threats.

Results from six curated incidents do not establish generalizable production performance or definitive causality. No real payments, refunds, access updates, deployments or webhook replays are executed.

## Technologies

Python · Gemini · google-genai · LangGraph · Pydantic · ChromaDB · RAG · pandas · Matplotlib · Google Colab

## Future work

Independent evaluation datasets, authenticated review workflows, durable checkpoints, protected audit storage and production-grade monitoring.
