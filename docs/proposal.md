# Project Proposal

## Project title

**ConfigWarden: An Offline Static Security Analyzer for Model Context Protocol (MCP) Client Configurations** (working name; check that the name is free before publishing)

| Item | Details |
|---|---|
| Course | Capstone Project (CP 2026), 6B06102 Software Engineering |
| Team members | Alibek [surname] (individual project; edit if this changes) |
| Supervisor | [supervisor name, to be filled in] |
| Project type | Software engineering project with a research component (tool and empirical evaluation) |

## Project description

AI assistants such as Claude Desktop, Cursor and VS Code can now connect to external tools through the Model Context Protocol (MCP). A user enables a tool by adding an entry to a configuration file (for example `mcp.json` or `claude_desktop_config.json`). The entry says which program to start, with what arguments and environment variables, or which remote URL to call. These files are often copied from README pages and committed to Git repositories. A single file can grant an AI agent shell access, file-system access and API tokens.

ConfigWarden is a command-line tool and GitHub Action. It reads these configuration files, and optionally exported tool-description lists, **without starting any server and without sending data anywhere**. It reports security "smells" such as hard-coded API keys, unpinned package versions, `curl | sh` launch commands, unencrypted remote endpoints, over-broad file-system access and tool descriptions with hidden instructions. Results come out as readable console text, JSON and SARIF 2.1.0, so they appear in GitHub code scanning. The project also builds a labeled benchmark of real and synthetic configuration files and measures the tool's precision and recall against existing tools.

## Problem statement

Developers who add MCP servers to their AI clients have no lightweight, offline and evaluated way to check those configuration files for security mistakes before they use or share them. Existing MCP scanners mostly analyse server source code or live tool metadata. Some of them start the configured servers (which runs untrusted code) or upload tool descriptions to a vendor service. To our knowledge, none publishes detection accuracy for client-configuration problems. As a result, insecure settings such as leaked tokens, unpinned packages and full-disk access reach shared repositories and developer machines without being noticed.

## Background and motivation

MCP was introduced at the end of 2024 as an open protocol for connecting AI applications to tools and data. Within a year, thousands of community servers appeared [1]. A systematic study of the ecosystem defines a threat taxonomy with four attacker types and 16 threat scenarios across the server lifecycle, and it notes that security is still an open area [1]. An empirical study of 1,899 open-source MCP servers found general vulnerabilities in 7.2% of servers and MCP-specific tool poisoning in 5.5% [2]. Invariant Labs showed that malicious instructions placed in a tool's description are visible to the model but not to the user, and that they can make an agent leak files [3]. This is a special case of the indirect prompt injection problem first described for LLM-integrated applications [4].

Configuration files matter because they decide *which* servers are trusted and *how much* power they get. OWASP lists "Excessive Agency" (excessive functionality, permissions and autonomy) as a top-10 risk for LLM applications [5]. The official MCP security best-practices document and the OWASP MCP cheat sheet both stress least privilege, local binding and careful handling of credentials [6], [7]. Older software engineering research also shows that developers often leak secrets in public repositories [8], and that configuration-as-code files contain recurring security smells that a simple static linter can find [9]. MCP configuration files combine both risks: they are configuration-as-code, and they very often contain API tokens.

**Personal motivation.** The author is interested in cybersecurity, AI agents and developer tools, and uses MCP-enabled tools in daily work. This makes the problem easy to explain and defend. (If the author already has related work, for example the ROVLIQ project, it must be declared in the prior-work snapshot; see the charter.)

## Target users

1. **Individual developers** who use AI coding assistants (Cursor, Claude Desktop or Claude Code, VS Code) with MCP servers.
2. **Maintainers of open-source repositories** that ship example MCP configurations (`.mcp.json`, `.cursor/mcp.json`, `.vscode/mcp.json`).
3. **DevSecOps and security engineers** in small and medium software teams who want a CI check before configuration changes are merged.
4. **Educators and students** who teach or learn about AI-agent security (secondary group).

## Stakeholders

| Stakeholder | Interest | Influence |
|---|---|---|
| Author (developer) | Deliver a working, evaluated tool; pass the course | High |
| Supervisor / instructor | Academic quality, realistic scope, integrity | High |
| Target users (developers, security engineers) | Fast, accurate, private checks with few false alarms | Medium (through interviews and usability sessions) |
| MCP server and client maintainers | Fewer insecure example configurations in the ecosystem | Low |
| Open-source community | Reusable rules and benchmark | Low |

## Project aim

To design, implement and evaluate an offline static analyzer that detects common security misconfigurations in MCP client configuration files with measurable accuracy, and to compare it with existing tools on a public labeled benchmark.

## Research questions (research-oriented part)

- **RQ1 (prevalence):** Which security smells occur in publicly shared MCP client configuration files, and how often?
- **RQ2 (accuracy):** How accurately does ConfigWarden detect these smells (precision, recall, F1) compared with baseline tools?
- **RQ3 (actionability):** Can developers understand and fix a reported problem using only the tool's report?

**Baselines:** Gitleaks for the hard-coded secret rule [10]; Cisco MCP Scanner in offline YARA mode for the tool-poisoning rule [11]; a naive keyword search as a lower bound.
**Metrics:** precision, recall and F1 per rule and macro-averaged; Cohen's kappa for label agreement; scan time; number of network calls and processes started (target: zero); System Usability Scale (SUS) score and task success rate.

## Measurable objectives

| ID | Objective (SMART) | Measure | Deadline |
|---|---|---|---|
| O1 | Define a catalog of at least 10 MCP configuration security smells, each linked to a published source | Catalog document with a source per smell | Week 3 |
| O2 | Build a labeled benchmark of at least 150 configuration files (at least 100 real public files, at least 50 synthetic files with seeded smells) | Benchmark folder and label CSV in the repository | Week 7 |
| O3 | Implement at least 10 detection rules in a CLI that parses JSON, JSONC and TOML client formats | Each rule has unit tests; total coverage of 80% or more | Week 6 |
| O4 | Reach macro precision of at least 0.85 and macro recall of at least 0.80 on the held-out test split | Evaluation script output | Week 9 |
| O5 | Scan 100 files in under 5 seconds on a standard laptop, with zero network calls and zero processes started | Benchmark timing plus a network-blocked test | Week 8 |
| O6 | Produce valid SARIF 2.1.0 output that shows up in GitHub code scanning through a GitHub Action | Schema validation plus a screenshot of a demo repository | Week 8 |
| O7 | Run usability sessions with at least 5 developers; at least 4 of 5 fix a planted issue from the report alone; mean SUS of 68 or more | Session notes and SUS sheets | Week 9 |

*O4 and O7 are targets, not results. The real values will be reported honestly in the final report, even if they are below target.*

## Expected outcomes

1. An open-source CLI tool and GitHub Action (ConfigWarden) with at least 10 documented rules.
2. A security-smell catalog for MCP client configurations.
3. A labeled benchmark dataset with a reproducible evaluation script.
4. An empirical answer to RQ1–RQ3, including an honest comparison with baseline tools.
5. Project documentation: README, requirements, architecture and user guide.

## Project boundaries

- The tool analyses **files only**. It never starts MCP servers, never connects to remote servers and never calls an LLM.
- It analyses client configuration files and, optionally, exported tool lists (JSON). It does **not** analyse MCP server source code; mcp-sec-audit and Cisco's tools cover that [12], [11].
- It detects *indicators* of tool poisoning with heuristics. It cannot prove that a server is safe.
- It is not a runtime guard or proxy, and it does not block calls.
- Supported clients in the MVP: Claude Desktop, Cursor and VS Code (JSON). Claude Code and others are a stretch goal.

---

# Evidence of Relevance

## Target user groups for validation

| Group | Why they matter | How to reach them (plan) |
|---|---|---|
| Developers using AI coding assistants with MCP | Primary users; they write and copy configurations | University classmates, local developer chats and meetups in Astana |
| Security / DevOps engineers | Decide whether a CI check is adopted | Contacts at local IT companies; lecturers |
| Open-source maintainers who ship MCP configurations | Source of real configuration files | GitHub issues and discussions (only after the tool exists) |

## How the problem will be validated

Three independent kinds of evidence will be used. The assignment allows interviews, client discussions, observation or analysis of available data.

1. **Analysis of available data (main evidence).** Public GitHub repositories will be searched for MCP configuration files (for example the file names `mcp.json`, `.mcp.json` and `claude_desktop_config.json`). A pilot sample of about 50 files will be checked manually in Week 2 or 3 for the smells in the catalog. This directly tests the assumption that insecure configurations exist in practice. Secrets found in public data will be reported only as counts and will never be copied into the repository.
2. **User interviews (3–5).** These test whether developers see the problem as important, how they currently check configurations, and which output format and false-positive rate they will accept.
3. **Published evidence.** Peer-reviewed and preprint studies already document tool poisoning and vulnerabilities in MCP servers [2], [3] and secret leakage on GitHub [8].

## Verified facts and assumptions

| Statement | Status | Basis / validation plan |
|---|---|---|
| MCP has a large and growing ecosystem of community servers | **Verified (literature)** | [1], [2] |
| Tool poisoning through tool descriptions is a demonstrated attack | **Verified (literature)** | [3], [13] |
| A measurable share of open-source MCP servers contain vulnerabilities or tool poisoning | **Verified (preprint, not yet peer-reviewed)** | [2] |
| Some existing MCP scanners start configured servers and share tool metadata with a vendor | **Verified (official documentation)** | [14] |
| Secret detection tools produce many false positives | **Verified (peer-reviewed)** | [15] |
| Public MCP *client configuration files* often contain hard-coded secrets or other smells | **Assumption** | Pilot data analysis (Weeks 2–3) |
| Developers would use an offline, non-executing checker in CI | **Assumption** | Interviews Q5–Q8 |
| Developers accept a scanner only if false positives are rare | **Assumption (supported by** [16]**)** | Interviews Q7; usability sessions |
| Developers in Kazakhstan use MCP-enabled tools | **Assumption** | Interview screening question |

## Interview plan (no interviews have been conducted yet)

**Participants (3–5):**

| ID | Profile (planned) | Recruitment |
|---|---|---|
| P1 | Software developer who uses Cursor or Claude Desktop with at least one MCP server | Classmate or developer community |
| P2 | Developer who has written or published an MCP server | GitHub or community chats |
| P3 | DevOps or security engineer at an IT company | Lecturer or industry contact |
| P4 | Team lead who reviews developer tooling or CI | Industry contact |
| P5 (optional) | University lecturer in information security | Department |

**Format:** 20–30 minutes, online or in person, semi-structured. Verbal consent is obtained first. Notes are taken; audio is recorded only with permission. No personal data goes into the repository; participants are coded P1–P5.

**Questions:**

1. Which AI assistants do you use for development, and do you use MCP servers or tools with them?
2. How did you add your last MCP server? Where did the configuration come from?
3. Where do you keep API keys that MCP servers need? Have you ever committed one by mistake?
4. Before enabling a new server, what do you check, if anything?
5. Would you run a scanner that reads your configuration but never starts the servers? Why or why not?
6. Would you accept a tool that sends your tool descriptions to an external service for analysis?
7. How many false alarms per scan would make you stop using a security tool?
8. Which output is most useful to you: terminal text, a GitHub code-scanning alert or an HTML report?
9. Here are three example findings (shown on screen). Which are important to you, and which are noise?
10. What would make you recommend such a tool to your team?

**How results will be used:** Answers will be summarised in a table (participant code, key finding, requirement affected). Every requirement that depends on interviews will be traced to a finding (see the requirements document). Answers that contradict an assumption will be reported and the scope adjusted. Findings will not be invented or "improved".

**Evidence to store in the repository:** an anonymised summary (`docs/interviews/summary.md`) and the question guide. Raw notes stay private.


*Numbers in square brackets refer to [references.md](references.md).*
