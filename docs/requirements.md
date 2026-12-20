# Requirements

Priority uses MoSCoW: **M** = must, **S** = should, **C** = could. "Source" traces each requirement to literature, a comparison finding or an interview assumption that will be checked. Interview-based sources will be updated after the interviews.

## Functional requirements

| ID | Requirement | Priority | Source |
|---|---|---|---|
| FR1 | The system shall scan a given file or folder and detect MCP client configuration files for Claude Desktop, Cursor and VS Code. | M | Problem statement |
| FR2 | The system shall auto-discover default configuration locations on Windows, macOS and Linux when run without a path. | S | [14] (feature parity) |
| FR3 | The system shall parse JSON, JSONC and TOML and record the line number of every key. | M | Technology decision 6 |
| FR4 | The system shall apply each enabled rule to each server entry and produce findings with rule ID, severity, message, location and suggested fix. | M | [16] |
| FR5 | The system shall mask secret values in all outputs (show only a prefix and the length). | M | Course data rule; [8] |
| FR6 | The system shall analyse an optional exported tool list (JSON) for rules CW009–CW011. | M | [3], [13] |
| FR7 | The system shall export findings as SARIF 2.1.0 and JSON. | M | [22], [23] |
| FR8 | The system shall return exit code 0 (no findings at or above the threshold), 1 (findings) or 2 (error), with a configurable severity threshold. | M | CI integration |
| FR9 | The system shall support suppression of a finding with a required reason, through a project file or inline marker. | S | [16]; Checkov practice [24] |
| FR10 | The evaluation harness shall compute per-rule and macro precision, recall, F1 and Cohen's kappa from the label CSV. | M | [15] |
| FR11 | A GitHub Action shall run the scan and upload SARIF to code scanning. | S | [23] |
| FR12 | The system shall list all rules with their documentation (`configwarden rules`). | S | Explainability |
| FR13 | The system could produce a static HTML report. | C | Interview Q8 (to confirm) |

## Non-functional requirements

| ID | Category | Requirement | Measure |
|---|---|---|---|
| NFR1 | Security / safety | The scanner never executes configured commands and never opens network connections. | Automated safety test (S7) |
| NFR2 | Privacy | No data leaves the machine; no telemetry. | Code review + safety test |
| NFR3 | Reliability | Identical input gives identical output. | Repeated-run test |
| NFR4 | Performance | 100 configuration files in under 5 seconds on a standard laptop. | Timing script (S6) |
| NFR5 | Usability | Every finding includes an explanation and a concrete fix; mean SUS ≥ 68. | Usability study (S10) |
| NFR6 | Accuracy | Macro precision ≥ 0.85, recall ≥ 0.80 on the test split. | Evaluation (S4) |
| NFR7 | Maintainability | Adding a rule needs only one YAML entry, one function and one test; coverage ≥ 80%. | Code review, coverage (S8) |
| NFR8 | Portability | Runs on Windows, macOS and Linux with Python 3.11+. | CI matrix |
| NFR9 | Robustness | A malformed file produces an error message for that file, not a crash of the whole scan. | Fuzzed-input tests |
| NFR10 | Compliance | The repository contains no real secrets or personal data. | Gitleaks pre-commit hook on the project's own repository |

## User stories (task-board seeds)

- As a developer, I want to scan my `mcp.json` before committing so that I do not publish a token.
- As a security engineer, I want MCP configuration findings in GitHub code scanning so that they are reviewed in pull requests.
- As a maintainer, I want to know whether my README's example configuration uses unpinned packages so that users get a safe default.
- As a researcher, I want to rerun the evaluation with one command so that the results can be reproduced.


*Numbers in square brackets refer to [references.md](references.md).*
