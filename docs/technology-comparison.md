# Technology Comparison

The technology choices follow from the requirements: offline and non-executing (NFR1, NFR2), deterministic (NFR3), fast (NFR4), easy CI integration (FR7, FR8), and a reproducible evaluation (FR10). Scores range from 1 (poor) to 5 (good) and reflect the author's judgement for *this* project.

**Baseline stack** (the default a typical team would choose): a Python script with plain regular expressions and console output. **Chosen stack:** see the summary at the end.

## Decision 1 — Implementation language and runtime

| Criterion | Python 3.11+ | TypeScript (Node.js) | Go |
|---|---|---|---|
| Cost | Free | Free | Free |
| Complexity for the author | 5 (familiar, fast prototyping) | 4 | 2 (new language) |
| Ecosystem fit | 5: same ecosystem as Cisco MCP Scanner and Snyk Agent Scan; pandas/scikit-learn for evaluation metrics | 4: official MCP SDK; good JSON tooling | 3: Gitleaks is written in Go |
| Distribution | `pipx` / `uvx`, PyPI | `npx`, npm | Single binary |
| Performance (100 small files) | Sufficient | Sufficient | Best |
| Security | Standard; keep dependencies few | npm supply-chain risk | Strong |
| **Total** | **24** | 20 | 19 |

**Decision:** Python. Performance is not a bottleneck for files of a few kilobytes, and the evaluation (precision, recall, kappa, charts) is easiest in Python. The author already knows the language, which lowers the risk for a 150-hour project.

## Decision 2 — Rule engine design

| Criterion | Hard-coded Python checks | Declarative YAML rule metadata + Python predicate functions (hybrid) | External policy engine (OPA/Rego or Semgrep rules) |
|---|---|---|---|
| Complexity | 5 (simplest) | 4 | 2 (new language, extra runtime) |
| Extensibility (add a rule without changing the core) | 2 | 5 | 5 |
| Explainability (ID, severity, description, fix, reference per rule) | 3 | 5 | 4 |
| Testability | 4 | 5 (one test file per rule) | 3 |
| Offline / few dependencies | 5 | 5 | 3 |
| **Total** | 19 | **24** | 17 |

**Decision:** Hybrid. Each rule has a YAML entry (ID, title, severity, CWE/OWASP mapping, rationale, fix, literature reference) and a small Python function that receives the parsed server entry. Rule metadata feeds directly into SARIF, which keeps the explanation and the code consistent. This also answers the usability problems reported by Johnson et al. [16].

## Decision 3 — Detection approach for tool-poisoning indicators

| Criterion | Deterministic heuristics (patterns, invisible Unicode, sensitive-path mentions, instruction phrases, length anomalies) | Small local ML classifier (e.g., TF-IDF + logistic regression) | LLM-as-judge (cloud API) |
|---|---|---|---|
| Cost | Free | Free | Paid per call |
| Offline / privacy | 5 | 5 | 1 (data leaves the machine) |
| Reproducibility | 5 | 4 | 2 |
| Expected recall on novel attacks | 2–3 | 3 | 4 |
| Data needed | None | Hundreds of labeled descriptions (not available) | None |
| Feasibility in 150 h | 5 | 2 | 4 |
| **Total** | **24** | 19 | 16 |

**Decision:** Deterministic heuristics for the MVP. Their known weakness (lower recall on new attack phrasing) is measured and reported, not hidden. An ML classifier is listed as future work, because the benchmark built in this project could later serve as its training data.

## Decision 4 — Output format and integration

| Criterion | Console + JSON only | SARIF 2.1.0 + console + JSON, with GitHub Action | Web dashboard (React + backend) |
|---|---|---|---|
| Standards compliance | 2 | 5: OASIS standard [22], read by GitHub code scanning [23] | 2 |
| Effort | 5 | 4 | 1 (would consume 30+ hours) |
| Fits developer workflow | 3 | 5 (alerts in pull requests) | 2 (separate tool) |
| Security (no server to protect) | 5 | 5 | 2 |
| **Total** | 15 | **19** | 7 |

**Decision:** SARIF + console + JSON, plus a composite GitHub Action. A web dashboard is out of scope; an optional static HTML report is a stretch goal.

## Decision 5 — Benchmark storage and evaluation

| Criterion | Plain files + CSV labels in Git | SQLite database | Hosted database (e.g., Supabase) |
|---|---|---|---|
| Reproducibility (one `git clone` reproduces results) | 5 | 4 | 2 |
| Version history of labels | 5 (Git diff) | 2 | 2 |
| Security (no credentials needed) | 5 | 5 | 2 |
| Scalability | 3 (fine for hundreds of files) | 4 | 5 |
| **Total** | **18** | 15 | 11 |

**Decision:** Plain files and a CSV label file in Git. Real public files are stored **with any secret values replaced by placeholders**, and a link to each original is kept. No real credentials are ever committed (course rule: no passwords, API keys or personal data in the repository).

## Decision 6 — Parsing configuration formats

| Option | Notes |
|---|---|
| Python `json` only | Fails on JSONC (comments and trailing commas), which VS Code-style files allow |
| **`json5`/JSONC-tolerant parser + `tomllib` (standard library) + line mapping** | Handles real-world files; keeps line numbers for SARIF locations |
| Write own parser | Too much effort; error-prone |

**Decision:** Use a tolerant JSON parser plus `tomllib`, and keep a key-to-line index so each finding points to the exact line.

## Summary of chosen stack

| Layer | Choice |
|---|---|
| Language | Python 3.11+, packaged with `pyproject.toml` |
| CLI | `typer` (or `argparse` if dependencies must stay minimal) |
| Parsing | JSONC-tolerant parser, `tomllib` |
| Rules | YAML metadata + Python predicates |
| Output | Console (`rich`), JSON, SARIF 2.1.0 (validated with `jsonschema`) |
| Testing | `pytest`, `pytest-cov`, a network-blocking test fixture |
| CI | GitHub Actions; composite action published from the repository |
| Evaluation | Python scripts + `pandas` / `scikit-learn` metrics; results as CSV and charts |
| Deployment | PyPI (or GitHub release), GitHub Action; no server needed |


*Numbers in square brackets refer to [references.md](references.md).*
