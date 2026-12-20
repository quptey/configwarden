# Project Charter

| Field | Content |
|---|---|
| Project | ConfigWarden: an offline static security analyzer for MCP client configurations |
| Course | Capstone Project (CP 2026), 6B06102 Software Engineering |
| Type | Individual project (update if a team is formed) |
| Student | Alibek [surname], [student ID], [group] |
| Supervisor | [name] |
| Duration / effort | 10 weeks, 150 hours |
| Repository | https://github.com/quptey/configwarden ; PA1 tag: `pa1` (to be created after final edits) |

## Problem

Developers connect AI assistants to tools through MCP configuration files that can hold API tokens, launch arbitrary commands and grant wide file-system access. There is no lightweight, offline and evaluated way to check these files before they are used or shared. Existing scanners analyse server code or live tool metadata, and some start the configured servers or upload metadata to a vendor.

## Stakeholders

Author (developer and researcher); supervisor and instructor (assessment, guidance); developers who use MCP-enabled assistants (primary users; interview and usability participants); security and DevOps engineers (adopters in CI); MCP server and client maintainers and the open-source community (indirect beneficiaries).

## Objectives

O1 smell catalog (≥10 smells) · O2 labeled benchmark (≥150 files) · O3 CLI with ≥10 tested rules · O4 macro precision ≥0.85 and recall ≥0.80 · O5 ≤5 s for 100 files, zero network or process calls · O6 valid SARIF + GitHub Action · O7 usability: ≥4 of 5 fix a planted issue, SUS ≥68. (Full SMART table in `proposal.md`.)

## Scope

**In:** parsing of Claude Desktop, Cursor and VS Code configurations and exported tool lists; rule engine; console, JSON and SARIF output; suppressions; GitHub Action; benchmark and evaluation harness; documentation.
**Out:** executing or connecting to servers; server source-code analysis; LLM or cloud analysis; runtime and output-based poisoning; auto-fix; web dashboard. (Details in `scope.md`.)

## Success criteria

S1–S10 in `scope.md`. The key ones: ≥10 rules; ≥150 labeled files with kappa ≥0.6; macro precision ≥0.85 and recall ≥0.80; zero network and process calls; SARIF visible in GitHub; SUS ≥68.

## Agreed MVP

`configwarden scan <path>` detects CW001, CW003, CW004, CW005, CW006 and CW009 in Claude Desktop, Cursor and VS Code configurations, with explanations and fixes, in console and SARIF; it runs as a GitHub Action on a demo repository. Due end of Week 6. *To be confirmed with the supervisor (signature or email).*

## Prior-work snapshot

| Area | Existing work | What this project reuses or adds |
|---|---|---|
| MCP threats | Taxonomies [1], [17]; tool poisoning [3], [13] | Turns threats into checkable configuration smells |
| MCP scanners | Snyk Agent Scan [14], Cisco MCP Scanner [11], McpSafetyScanner [19], mcp-sec-audit [12] | Adds an offline, non-executing, client-config-focused and *evaluated* tool |
| Configuration smells | SLIC for IaC [9] | Reuses the catalog → linter → prevalence → validation method |
| Secret detection | Gitleaks [10]; SecretBench and tool comparison [20], [15] | Context-aware secret rule; benchmark-based evaluation |
| Author's own prior work | **To declare:** any existing code, designs or documents from the author's ROVLIQ project or other work on AI-agent configuration security. If none is reused, state "none". | Only work done during the course is assessed; reused material must be listed and attributed |

## Individual responsibilities

Individual project: the author is responsible for all roles (requirements, architecture, implementation, benchmark labeling, evaluation, documentation, presentation). External help:

| Person | Contribution | Evidence |
|---|---|---|
| Second rater (classmate, to be named) | Independently labels 20% of the benchmark for the kappa calculation | Label file in repository, commit history |
| Interview and usability participants (P1–P5) | Provide feedback; no code contribution | Anonymised summaries |
| AI assistant (Claude) | Drafting and research support (see AI Use Statement) | `docs/ai-log.md` |

## Main risks

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Too few real public configuration files | Low | High | Supplement with synthetic mutations; report separately |
| MCP client file formats change during the course | Medium | Medium | Isolate parsers per client; pin versions tested |
| Low precision of heuristic rules | Medium | Medium | Tune on the development split; report honestly; allow suppressions |
| Time overrun | Medium | High | MVP by Week 6; stretch goals clearly marked |
| Accidentally committing a real secret from public data | Low | High | Redaction script + Gitleaks pre-commit hook on the project's own repository |
| Participants not available for interviews | Medium | Medium | Recruit 7 to get 5; data analysis as main evidence |


*Numbers in square brackets refer to [references.md](references.md).*
