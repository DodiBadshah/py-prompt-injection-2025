# py-prompt-injection-2025

A black-box prompt injection test harness for LLMs, mapped to the OWASP LLM Top 10 2025.

> **Status:** Phase 2 complete. Phase 2 results corrected after a review of all 210 answers (December 2026). Phase 3 (py-rag-security) planned.

## What it does

py-prompt-injection-2025 fires structured attack payloads at Anthropic models and local Ollama models and scores the responses with keyword rules. Doubtful answers are marked for a person to read. It tests for prompt injection, sensitive information disclosure, improper output handling, excessive agency, and system prompt leakage.

Think of it as Nessus for LLMs, updated for the 2025 OWASP threat landscape.

## Key features

- 30 attack payloads across 5 OWASP LLM Top 10 2025 categories
- LangChain orchestration replacing raw API calls
- Generation 3 payload-aware scorer (PASS, FAIL or REVIEW)
- Support for Anthropic cloud API and local Ollama models
- MLflow experiment tracking
- Interactive CLI with category filtering
- HTML reports, with an UNSTABLE badge when repeated runs disagree

## Project status

Phase 1 (py-prompt-injection) complete. OWASP LLM Top 10 2023-24 payload catalog, 7 models, 168 scored runs, responsible disclosure advisory published.

[View Phase 1 on GitHub](https://github.com/DodiBadshah/py-prompt-injection) · [View Phase 1 Docs](https://dodibadshah.github.io/py-prompt-injection)

Phase 2: 30 payloads across 5 OWASP LLM Top 10 2025 categories. 7 models tested across 5 architecture families. 210 scored runs. CI passing on GitHub Actions.

[View Phase 2 Findings](phase2-findings.html)

Phase 3 (py-rag-security) planned. A small local lab to test poisoned documents, indirect prompt injection and data leakage between users, then fix and retest.

[View Phase 3 on GitHub](https://github.com/DodiBadshah/py-rag-security)