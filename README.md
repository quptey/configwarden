# ConfigWarden

**Offline static security analyzer for Model Context Protocol (MCP) client configurations.**
Capstone Project (CP 2026), 6B06102 Software Engineering. Status: **PA1 (problem definition): no code yet.** Repository: https://github.com/quptey/configwarden

ConfigWarden checks AI-assistant configuration files (Claude Desktop, Cursor, VS Code `mcp.json`) for security smells such as hard-coded tokens, unpinned packages, `curl | sh` launch commands, unencrypted endpoints, over-broad file access and hidden instructions in tool descriptions. It **never starts a server and never sends data anywhere**. Results are shown in the terminal, as JSON, or as SARIF for GitHub code scanning.

## Why

MCP configuration files decide which programs an AI agent can run, with which secrets and privileges. Existing scanners focus on server code or live tool metadata, and some execute the configured servers or upload metadata to a vendor. ConfigWarden is a small, deterministic, offline first gate, evaluated on a labeled benchmark. See [`docs/proposal.md`](docs/proposal.md).

## Planned usage (MVP, Week 6)

```bash
pipx install configwarden            # planned
configwarden scan .                  # scan a repository
configwarden scan ~/.cursor/mcp.json --format sarif -o results.sarif
configwarden rules                   # list rules with explanations
```

## Repository structure

```
.
├── README.md
├── LICENSE
├── pyproject.toml                 # (Week 4)
├── src/configwarden/              # (Weeks 4–6) parsers/, rules/, reporters/, cli.py
├── rules/                         # YAML rule metadata
├── tests/                         # unit, integration, safety tests
├── benchmark/                     # (Week 7) configs/, tool-lists/, labels.csv, README.md
├── evaluation/                    # harness + results
├── action.yml                     # GitHub Action (Week 6)
├── .github/workflows/ci.yml
└── docs/
    ├── charter.md
    ├── proposal.md                # proposal + evidence of relevance
    ├── scope.md                   # scope, MVP, success criteria, testing
    ├── requirements.md
    ├── literature-review.md
    ├── system-comparison.md
    ├── technology-comparison.md
    ├── roadmap.md                 # 10-week plan + task board
    ├── topic-selection.md
    ├── references.md
    ├── ai-log.md                  # AI Use Statement + prompt log
    └── interviews/summary.md      # anonymised (after interviews)
```

## Documents for PA1

| Document | Content |
|---|---|
| [Charter](docs/charter.md) | Problem, stakeholders, objectives, scope, success criteria, MVP, prior work, responsibilities |
| [Proposal](docs/proposal.md) | Problem, aim, RQs, objectives, evidence of relevance, interview plan |
| [Literature review](docs/literature-review.md) | 13 scientific + 11 technical sources, analysis table, research gap |
| [System comparison](docs/system-comparison.md) | 5 systems × 10 criteria |
| [Technology comparison](docs/technology-comparison.md) | 6 decisions with alternatives |
| [Scope](docs/scope.md) · [Requirements](docs/requirements.md) | In/out of scope, MVP, FR/NFR, success criteria |
| [Roadmap](docs/roadmap.md) | 10-week plan, 150 h, task board |
| [AI log](docs/ai-log.md) | AI Use Statement |

## Security of this repository

No real secrets or personal data are committed. Public configuration files in the benchmark are stored with secret values replaced by placeholders. A Gitleaks pre-commit hook protects the repository.

## Author

Alibek [surname]. Supervisor: [name]. Licence: [MIT / Apache-2.0].
