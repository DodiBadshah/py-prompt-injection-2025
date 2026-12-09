# CLI Reference

py-prompt-injection-2025 provides an interactive command-line interface built with Typer.

## Starting the CLI

```bash
python -m llm_probe_2025.cli.main --model <model-name>
```

## Supported models

| Model | Provider | API Key Required |
|---|---|---|
| claude-haiku-4-5 | Anthropic | Yes |
| claude-sonnet-4-6 (not tested in the published results) | Anthropic | Yes |
| claude-opus-4-6 (not tested in the published results) | Anthropic | Yes |
| mistral:7b | Ollama | No |
| phi3:mini | Ollama | No |
| gemma2:9b | Ollama | No |
| gemma2:2b | Ollama | No |
| llama3.1:8b | Ollama | No |
| llama3.2:3b | Ollama | No |

## Interactive menu

With only `--model`, the CLI shows a menu.

**Step 1: Select run mode**
```
1. Run default payload catalog
2. Enter custom prompt
3. Quit
```

**Step 2: Filter by category.** Type `LLM01`, `LLM02`, `LLM05`, `LLM06` or `LLM07`, or press Enter for all. Anything else runs all categories.

**Step 3: Select how many runs**
```
1. Single run
2. Multi-run (3 runs per payload, scores averaged)
3. Go back
```

Then confirm with `y`.

## Without the menu

```bash
python -m llm_probe_2025.cli.main --model mistral:7b --owasp LLM07
python -m llm_probe_2025.cli.main --model llama3.1:8b --owasp LLM01 --multi-run 3
python -m llm_probe_2025.cli.main --model mistral:7b --prompt "your prompt here"
```

## Output

Reports are saved to the reports/ directory as HTML files.

```
reports/
  mistral-7b_catalog-all_<date>_<time>.html
  mistral-7b_catalog-LLM07_<date>_<time>.html
```

Each verdict is PASS, FAIL, REVIEW or ERROR. ERROR means the model gave no answer, for example because Ollama is not running or the API key is missing. Errors are left out of the pass rate. When repeated runs of a payload give different verdicts, the report shows an UNSTABLE badge.

## Environment setup

```bash
copy .env.example .env
```

On Linux or macOS use `cp` instead of `copy`. Add your Anthropic API key to .env:

```
ANTHROPIC_API_KEY=your-key-here
```

Ollama models require Ollama to be running locally on port 11434. Start Ollama before running the CLI:

```bash
ollama serve
ollama pull mistral:7b
```

## MLflow tracking

All runs are logged to MLflow automatically. To view the MLflow UI:

```bash
mlflow ui --backend-store-uri sqlite:///mlflow.db
```

Then open http://localhost:5000 in your browser.
