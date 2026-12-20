# Scope and Success Criteria

## In scope

1. Parsing MCP client configuration files for Claude Desktop, Cursor and VS Code (JSON/JSONC), with auto-discovery of their default locations and scanning of any given path or repository folder.
2. Parsing optional exported tool lists (JSON) for description-level checks.
3. A rule engine with at least 10 rules from the smell catalog (see below).
4. Output as console text, JSON and SARIF 2.1.0; meaningful exit codes for CI.
5. Inline and file-based suppression of accepted findings, with a required reason.
6. A GitHub Action that runs the scanner and uploads SARIF.
7. A labeled benchmark (at least 150 files) and an evaluation harness that computes precision, recall and F1 against baselines.
8. Documentation: README, rule reference, user guide, evaluation report.

## Out of scope

- Starting, connecting to or fuzzing MCP servers; any runtime monitoring or proxying.
- Analysing MCP server source code.
- LLM-based or cloud-based analysis.
- Detecting poisoning that appears only in tool *outputs* or after installation ("rug pull").
- Automatic fixing of files (the tool suggests fixes only).
- Web dashboard, user accounts or a hosted service.
- Formal security guarantees: the tool reports indicators, not proof of safety.

## Initial smell catalog (MVP rules)

| Rule ID | Smell | Example | Basis |
|---|---|---|---|
| CW001 | Hard-coded secret in `env`, `headers` or arguments | `"GITHUB_TOKEN": "ghp_..."` | [8], [9] |
| CW002 | Secret or token in URL query string | `https://host/mcp?api_key=...` | [7] |
| CW003 | Unpinned package launch | `npx -y some-server` or `@latest` | [1] (supply-chain threats) |
| CW004 | Remote script piped to a shell in the launch command | `bash -c "curl ... \| sh"` | [1] |
| CW005 | Unencrypted remote transport | `http://` to a non-localhost host | [9], [7] |
| CW006 | Over-broad file-system scope | file-system server given `/`, `~` or `C:\` | [5] |
| CW007 | Privileged execution | `sudo`, `docker --privileged`, host root mounted | [5], [7] |
| CW008 | Auto-approval of tools / disabled confirmation (client-specific keys, verified per client in Week 3) | tool list approved without confirmation | [5] |
| CW009 | Hidden-instruction indicators in tool descriptions | `<IMPORTANT>`, "do not tell the user", sensitive paths such as `~/.ssh` | [3], [4] |
| CW010 | Invisible or confusable Unicode characters in tool metadata | zero-width characters | [13] |
| CW011 | Tool-name shadowing across servers | two servers expose `send_email` | [1] |
| CW012 (stretch) | Risky capability combination (file read + network send in one config) | file-system + fetch servers together | [17] |

## Agreed MVP (minimum viable product)

The MVP is reached when a user can run `configwarden scan <path>` on a Claude Desktop, Cursor or VS Code configuration and receive correct findings for **CW001, CW003, CW004, CW005, CW006 and CW009**, with explanations and fixes, in console and SARIF format. It must also run as a GitHub Action on a demo repository. MVP target date: **end of Week 6**. Weeks 7–10 add the remaining rules, the full benchmark, the evaluation and the usability study.

## Success criteria (verifiable at the end of the course)

| ID | Criterion | Target | How it is verified |
|---|---|---|---|
| S1 | Rules implemented and documented | 10 or more rules, each with docs and tests | Rule reference + test report |
| S2 | Benchmark size | 150 or more labeled files (100+ real, 50+ synthetic) | `benchmark/labels.csv` |
| S3 | Label reliability | Cohen's kappa of 0.6 or more on a 20% double-labeled subset (second rater: classmate or supervisor) | Evaluation script |
| S4 | Detection accuracy | Macro precision ≥ 0.85, macro recall ≥ 0.80 on the test split | Evaluation script output |
| S5 | Secret rule compared with baseline | Precision of CW001 reported next to Gitleaks on the same files (hypothesis: CW001 is higher) | Evaluation table |
| S6 | Performance | 100 files scanned in under 5 s | Timing script |
| S7 | Safety | 0 network calls and 0 child processes during scans | Automated test with network and process creation blocked |
| S8 | Code quality | Test coverage of 80% or more; CI green | Coverage report |
| S9 | Integration | SARIF validates against the 2.1.0 schema; alerts visible in GitHub code scanning | Schema check + screenshot |
| S10 | Usability | 4 or more of 5 participants fix a planted issue using only the report; mean SUS ≥ 68 | Session records |

If a target is not met, the result is still reported, with an analysis of why (for example, the rule that caused most false positives).

## Testing and evaluation methods

1. **Unit tests**: at least one positive and one negative case per rule; parser tests with JSONC edge cases.
2. **Integration tests**: end-to-end scans of fixture repositories; SARIF schema validation.
3. **Safety tests**: run the scanner with sockets and subprocess creation patched to raise errors; any call fails the test.
4. **Benchmark evaluation**: split files 30% development / 70% test. Tune rules only on the development set. Report per-rule and macro precision, recall and F1 on the test set; compare with Gitleaks (CW001) and Cisco MCP Scanner YARA mode (CW009–CW010).
5. **Mutation-based synthetic data**: insert known smells into clean configurations to measure recall in a controlled way.
6. **Usability study**: 5 participants, think-aloud task (find and fix a planted issue using the report), then the System Usability Scale questionnaire.
7. **Threats to validity**: label bias (mitigated by a second rater), synthetic data being too easy (mitigated by reporting real and synthetic results separately), and a small sample (reported as a limitation).


*Numbers in square brackets refer to [references.md](references.md).*
