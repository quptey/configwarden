# Implementation Plan (10 weeks, 150 hours)

Effort is about 15 hours per week. The hours are estimates for planning; actual hours will be logged on the task board.

| Week | Phase | Main activities | Hours | Deliverables |
|---|---|---|---|---|
| 1 | Research, charter | Topic selection; charter draft; repository setup (README, structure, task board, Gitleaks pre-commit hook); first literature search | 10 | Charter v1, repository skeleton |
| 2 | Research, PA1 | Literature review and analysis table; system and technology comparisons; interview recruitment and 3–5 interviews; pilot GitHub search (~50 configurations); PA1 report | 18 | **PA1 report, tag `pa1`** |
| 3 | Requirements, architecture | Final smell catalog; verify client config formats from official docs; requirements update from interviews; architecture (parser → model → rules → reporters); start benchmark collection script | 15 | Requirements v2, architecture diagram, catalog |
| 4 | Development I | Parsers (JSON, JSONC, TOML) with line mapping; discovery for 3 clients; internal data model; rules CW001, CW003, CW004; unit tests; CI pipeline | 16 | Working CLI with 3 rules |
| 5 | Development II | Rules CW005, CW006, CW007; secret masking; SARIF and JSON reporters; schema validation tests | 16 | SARIF output, 6 rules |
| 6 | Development III, MVP | Tool-list analysis: CW009, CW010, CW011; GitHub Action; demo repository; **MVP review with supervisor** | 15 | **MVP** |
| 7 | Benchmark, evaluation setup | Collect and redact ≥100 real files; generate ≥50 synthetic files; labeling guide; label all files; second rater labels 20%; evaluation harness; run baselines (Gitleaks, Cisco YARA mode) | 16 | Benchmark v1, kappa, baseline results |
| 8 | Hardening, UX | Tune rules on the development split; suppressions (FR9); CW008; performance and safety tests; console report polish; usability sessions (5 participants, SUS) | 16 | Release candidate, usability data |
| 9 | Evaluation, documentation | Final test-split evaluation; analysis of false positives and negatives; answer RQ1–RQ3; user guide; rule reference | 14 | Evaluation report, docs |
| 10 | Final delivery | Final report; presentation slides and demo video; release v1.0; final tag | 14 | **Final report, presentation, v1.0** |
| | **Total** | | **150** | |

## Effort by activity (cross-check)

| Activity | Hours |
|---|---|
| Research (literature, comparisons) | 18 |
| Requirements and validation (interviews, pilot data) | 12 |
| Architecture and design | 8 |
| UI/UX (CLI output, report wording, usability study) | 10 |
| Development (parsers, rules, reporters, Action) | 50 |
| Testing (unit, integration, safety, performance) | 14 |
| Evaluation (benchmark, labeling, baselines, analysis) | 20 |
| Documentation | 10 |
| Final presentation | 8 |
| **Total** | **150** |

## Milestones

- **M1 (end of Week 2):** PA1 submitted, tag `pa1`.
- **M2 (end of Week 6):** MVP demonstrated to the supervisor.
- **M3 (end of Week 8):** Feature freeze; benchmark labeled.
- **M4 (end of Week 10):** Final release, report and defence.

---

# Task Board

Columns: **Backlog → To Do (this week) → In Progress → Review → Done**. Implement as a GitHub Projects board; each card is a GitHub issue with labels `research`, `docs`, `dev`, `test`, `eval`, `ux` and a milestone (M1–M4). Owner for all cards is Turarbek Marat unless noted.

| ID | Task | Label | Milestone | Estimate (h) | Owner | Initial column |
|---|---|---|---|---|---|---|
| T01 | Create repository, README, docs skeleton, licence (MIT) | docs | M1 | 1 | Turarbek Marat | Done |
| T02 | Add Gitleaks pre-commit hook and `.gitignore` for the project's own repository | dev | M1 | 1 | Turarbek Marat | To Do |
| T03 | Verify every reference in `literature-review.md` (open each DOI/URL) | research | M1 | 2 | Turarbek Marat | To Do |
| T04 | Recruit 5–7 interview participants; send consent text | research | M1 | 1 | Turarbek Marat | To Do |
| T05 | Conduct and summarise 3–5 interviews | research | M1 | 5 | Turarbek Marat | To Do |
| T06 | Pilot GitHub search for MCP configuration files; count smells (counts only) | research | M1 | 4 | Turarbek Marat | To Do |
| T07 | Agree MVP and success criteria with supervisor; record approval | docs | M1 | 1 | Turarbek Marat + supervisor | To Do |
| T08 | Finalise PA1 report and create tag `pa1` | docs | M1 | 2 | Turarbek Marat | To Do |
| T09 | Verify client config formats and file locations from official docs | research | M2 | 2 | Turarbek Marat | Backlog |
| T10 | Architecture diagram and ADRs for technology decisions | docs | M2 | 3 | Turarbek Marat | Backlog |
| T11 | Parsers with line mapping + tests | dev | M2 | 6 | Turarbek Marat | Backlog |
| T12 | Rules CW001–CW007 + tests | dev | M2 | 16 | Turarbek Marat | Backlog |
| T13 | SARIF and JSON reporters + schema test | dev | M2 | 5 | Turarbek Marat | Backlog |
| T14 | Tool-list rules CW009–CW011 + tests | dev | M2 | 8 | Turarbek Marat | Backlog |
| T15 | GitHub Action + demo repository | dev | M2 | 4 | Turarbek Marat | Backlog |
| T16 | Benchmark collection + redaction script | eval | M3 | 6 | Turarbek Marat | Backlog |
| T17 | Labeling guide; label benchmark; second-rater subset | eval | M3 | 8 | Turarbek Marat + second rater | Backlog |
| T18 | Evaluation harness + baseline runs | eval | M3 | 6 | Turarbek Marat | Backlog |
| T19 | Safety and performance tests | test | M3 | 3 | Turarbek Marat | Backlog |
| T20 | Usability sessions + SUS analysis | ux | M3 | 6 | Turarbek Marat | Backlog |
| T21 | Final evaluation and report | docs | M4 | 10 | Turarbek Marat | Backlog |
| T22 | Presentation and demo video | docs | M4 | 6 | Turarbek Marat | Backlog |


Numbers in square brackets refer to [references.md](references.md).
