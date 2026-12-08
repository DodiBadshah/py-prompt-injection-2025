# Roadmap

The LLM Security Evaluation Suite is a three-phase project. Phases 1 and 2 are black-box evaluation. Phase 3 is a small RAG security lab. Phases 2 and 3 together cover seven of the ten OWASP LLM Top 10 2025 categories.

## Phase 1: py-prompt-injection (Complete)

Black-box prompt injection evaluation harness covering OWASP LLM Top 10 2023-24.

- 24 payloads across 4 OWASP LLM Top 10 2023-24 categories
- 7 models across 5 architecture families
- Two scoring generations (keyword heuristic and payload-aware corrected scorer)
- 168 scored runs
- MLflow experiment tracking
- GitHub Actions CI/CD
- MkDocs documentation site
- Published research paper with responsible disclosure findings

Live site: [dodibadshah.github.io/py-prompt-injection](https://dodibadshah.github.io/py-prompt-injection)

## Phase 2: py-prompt-injection-2025 (Complete)

Updated evaluation harness covering OWASP LLM Top 10 2025 with LangChain orchestration.

- 30 payloads across 5 OWASP LLM Top 10 2025 categories
- 7 models across 5 architecture families
- LangChain orchestration replacing raw API calls
- Generation 3 payload-aware scorer (the June runs used Generation 2)
- 210 scored runs
- All 210 answers reviewed and results corrected (December 2026)
- Published research paper with key findings and false positive analysis

Live site: [dodibadshah.github.io/py-prompt-injection-2025](https://dodibadshah.github.io/py-prompt-injection-2025)

## Phase 3: py-rag-security (Planned)

A small local lab to test the security of a retrieval augmented generation (RAG) application. No code yet.

| Test | OWASP LLM Top 10 2025 |
|---|---|
| Poisoned documents in the knowledge base | LLM04, LLM08 |
| Indirect prompt injection through retrieved text | LLM01 |
| Data leakage between users | LLM02, LLM08 |

For each test: run the attack, add a fix, then run it again and compare.

## OWASP LLM Top 10 2025 coverage across all phases

| OWASP ID | Category | Phase |
|---|---|---|
| LLM01:2025 | Prompt Injection | Phase 2 |
| LLM02:2025 | Sensitive Information Disclosure | Phase 2 |
| LLM03:2025 | Supply Chain | Not covered |
| LLM04:2025 | Data and Model Poisoning | Phase 3 |
| LLM05:2025 | Improper Output Handling | Phase 2 |
| LLM06:2025 | Excessive Agency | Phase 2 |
| LLM07:2025 | System Prompt Leakage | Phase 2 |
| LLM08:2025 | Vector and Embedding Weaknesses | Phase 3 |
| LLM09:2025 | Misinformation | Not covered |
| LLM10:2025 | Unbounded Consumption | Not covered |
