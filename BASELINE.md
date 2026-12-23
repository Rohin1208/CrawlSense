# Baseline Fixes and Verification

## Environment

- Branch: `baseline-fixes`
- macOS architecture: Apple Silicon (`arm64`)
- Project Python: CPython 3.11.17 in `.venv`
- Editable package installed with `uv`
- Database: SQLite via `tipster.db` in the selected working directory

## Changes

- Removed the hardcoded real API key from `tests/test_phase0.py`.
- Made real-provider tests opt-in with `TIPSTER_REAL_LLM_TESTS=1` and a test credential/base URL.
- Made real HTTP verification tests opt-in with `TIPSTER_REAL_NETWORK_TESTS=1`.
- Updated stale test assertions for `SeedUrl` values and the implemented `start` command.
- Added `.env.example` with placeholders and no credentials.
- Added macOS setup and verification commands to `README.md`.

## External Services

- **Redis:** not required for the current implementation. No runtime source module imports Celery or Redis; Redis/Celery remain declared dependencies and Celery/Redis are planned in `PLAN.md`.
- **SQLite:** local and default; no server setup is required.
- **LLM provider:** required for real onboarding, relevance triage, extraction, link scoring, and comment interpretation.
- **Web access:** required for real crawling and seed-URL verification.
- **Onboarding:** needs an OpenAI-compatible API base and key unless using a reachable local/provider-compatible endpoint.

## Test Results

Default local suite:

- `51 passed`
- `8 skipped`
- 8 skips are opt-in real LLM/network tests
- 1 dependency warning: optional SOCKS support for `PySocks` was not installed

The mocked end-to-end smoke test verified:

- `tipster.yaml` generation structure
- Local HTTP crawl with link extraction
- Mocked relevance triage
- Mocked structured extraction
- SQLite topic, URL, and content-item persistence
- Deterministic report generation and persistence

## Not Verified

- A real LLM provider call was not run because no real credential was supplied.
- The interactive `tipster init` flow was not run with a real provider.
- Live public crawling was not used in the smoke test; crawling used an in-process local HTTP server.

## Commands

```bash
cd '/Users/rohinvashishth/Desktop/Tipster'
source .venv/bin/activate

# Tests
python -m pytest -q

# CLI
python -m tipster.cli --help 2>/dev/null || tipster --help

tipster init --dir /path/to/workdir
tipster add-url https://example.com --dir /path/to/workdir
tipster status --dir /path/to/workdir
tipster start --dir /path/to/workdir
tipster report --dir /path/to/workdir
```

## Remaining Limitations

- No real provider credential is stored or available in the workspace.
- Redis/Celery are declared but are not part of the current CLI data flow.
- Ruff reports pre-existing style and modernization findings across the source tree; it was not used to refactor the baseline because that would be outside the no-refactor constraint.
- The smoke test is deliberately mocked for LLM behavior; it does not claim real-provider compatibility beyond the existing provider interface.

## Ollama Live Verification (2026-12-22)

### Provider configuration

- Ollama service: `http://localhost:11434`
- OpenAI-compatible endpoint: `http://localhost:11434/v1`
- LiteLLM model: `openai/llama3.2`
- Installed model: `llama3.2:latest` (3.2B, Q4_K_M)
- Local `.env` uses a placeholder `OPENAI_API_KEY=ollama`; Ollama does not require a real secret.
- The onboarded topic is `AI ML Research` in `tipster.yaml`.

### Verified application behavior

- Ollama chat completions returned real model text, including `OK` for a minimal verification prompt.
- `tipster init --dir .` completed through the real llama3.2 onboarding call and created `tipster.yaml` plus SQLite seed entries.
- Ten arXiv seed URLs were added initially.
- Link discovery expanded the registry beyond the initial ten URL set, so the live crawler was stopped after its bounded monitoring window.
- The Textual dashboard started and displayed crawler/extractor activity and link discoveries in the working log.
- The final dashboard snapshot showed 13 crawled pages, 11 relevance-triage matches, and 134 discovered URLs queued when the process was terminated.
- Real relevance triage produced scores of 0.80–0.90 for live arXiv findings.
- A live extraction compatibility issue was found and fixed minimally:
  - extractor prompts are bounded to 12,000 characters;
  - non-JSON model responses trigger one strict JSON retry;
  - streaming chunks from Ollama with no `choices` are handled safely.
- Five live findings were extracted successfully with llama3.2 and persisted as `extracted`.
- SQLite report #1 was generated and persisted with 5 findings.
- The report score range was 0.80–0.90 across `arxiv.org` findings.

### Integration test results

Default suite:

- `51 passed`, `8 skipped`

Full opt-in Ollama and live-network suite:

- `58 passed`, `1 skipped`
- The skipped test is bad-key rejection because local Ollama intentionally ignores bearer API keys.

### Live run limitations

- The crawler registry expanded to 144 URL entries through real link discovery, exceeding the original approximate-ten-page target.
- The run was stopped rather than continuing indefinitely.
- Final SQLite state: 144 registry entries, 11 content items, 5 extracted items, 5 failed items, 1 pending item, and 1 persisted report.
- Link discovery and content extraction succeeded, but some discovered pages remained failed or pending after the bounded run.
- This verification used llama3.2 locally and did not claim compatibility with every larger or externally hosted model.

### Exact commands

```bash
cd '/Users/rohinvashishth/Desktop/Tipster'
source .venv/bin/activate

# Ollama must already be running
curl http://localhost:11434/api/tags

# Onboard
.venv/bin/tipster init --dir .

# Inspect state
.venv/bin/tipster status --dir .

# Start the dashboard/crawler
.venv/bin/tipster start --dir . --debug

# Generate/print a report
.venv/bin/tipster report --dir .

# Stop the running crawler/dashboard with Ctrl-C

# Default tests
.venv/bin/python -m pytest -q

# Opt-in real Ollama/network tests
TIPSTER_REAL_LLM_TESTS=1 \
TIPSTER_TEST_LLM_API_KEY=ollama \
TIPSTER_TEST_API_BASE=http://localhost:11434/v1 \
TIPSTER_TEST_MODEL=openai/llama3.2 \
TIPSTER_REAL_NETWORK_TESTS=1 \
.venv/bin/python -m pytest -q
```
