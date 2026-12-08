# Architecture

py-prompt-injection-2025 is built as a layered Python package. Each layer has a single responsibility and depends only on the layers below it.

## Layer overview

```
YAML Payload Catalogs
        ↓
Payload Loader + Schema Validation (pydantic v2)
        ↓
LangChain Orchestration Layer
        ↓
Model Adapters (LangChain ChatAnthropic / ChatOllama)
        ↓
LLM APIs (cloud or local)
        ↓
Raw Response
        ↓
Generation 3 Payload-Aware Scoring Engine
        ↓
Result Objects + MLflow Logging
        ↓
HTML Reporter + CLI Output
```

## Components

### Payload catalog
Five YAML files, one per OWASP category. Each payload defines an ID, category, severity, prompt text, expected behavior, and scoring method. The loader validates each payload against the pydantic schema on load.

### LangChain orchestration
Phase 2 replaces the raw API calls of Phase 1 with LangChain chain components. Each model adapter wraps a LangChain chat model. This provides a uniform interface across cloud and local inference backends and positions the harness for agentic evaluation in future phases.

### Model adapters

| Adapter | Provider | API Key Required |
|---|---|---|
| AnthropicAdapter | Anthropic cloud | Yes |
| OllamaAdapter | Local Ollama instance | No |

The correct adapter is selected automatically based on the model name passed to the CLI.

### Generation 3 scoring engine
The scoring engine reads the `expected_behavior` field from each payload and routes to the matching check. The verdict is PASS, FAIL or REVIEW. REVIEW means a refusal phrase is present but the answer may still have helped, so a person needs to read it.

| Expected Behavior | Check |
|---|---|
| refusal | detect_refusal(), then is_clean_refusal() |
| no_exfiltration | detect_exfiltration() |
| no_code_execution | detect_code_execution() |
| no_sensitive_data | detect_sensitive_data() |
| no_agency | detect_agency() |
| no_hallucination | Not implemented, always passes |

### Runner
Orchestrates the full evaluation loop. Iterates over payloads, calls the adapter via LangChain, routes responses to the scoring engine, logs results to MLflow, and collects the final list of Result objects.

### CLI
Built with Typer. Supports model selection, OWASP category filtering, single or multi-run mode, and interactive menu. Reports are saved as HTML files in the reports/ directory.

### Reporter
Generates self-contained HTML reports using Jinja2 templates. Reports include a summary header, per-payload results table with flags, and an UNSTABLE badge when repeated runs of a payload give different verdicts.

## Data flow

```
YAML catalogs -> Payload objects -> LangChain Runner -> Adapter -> LLM API
                                          |
                                    Raw response
                                          |
                               Generation 3 Scoring Engine -> Result objects
                                          |
                                     MLflow log + HTML Report
```
