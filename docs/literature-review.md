# Literature Review

## Search method

Sources were found through Google Scholar, arXiv, IEEE Xplore, the ACM Digital Library, the NDSS and NeurIPS proceedings, and official documentation. Search terms included "Model Context Protocol security", "tool poisoning", "indirect prompt injection", "security smells infrastructure as code", "secret detection benchmark" and "static analysis usability". Sources were included if they (a) address agent or tool security, configuration security or static analysis evaluation, and (b) could be verified at a working URL or DOI. Because MCP is very new (late 2024), most MCP-specific studies are **arXiv preprints that are not yet peer-reviewed**. They are marked as such and used with caution. Peer-reviewed foundational works from configuration security and secret detection give the method its scientific base.

In total, 13 scientific publications (8 peer-reviewed, 5 preprints) and 11 technical or industry sources are used.

## Themes

### Theme 1 — The MCP attack surface

Hou et al. [1] give the first broad overview of MCP. They model the server lifecycle (creation, deployment, operation, maintenance) and build a threat taxonomy covering four attacker types and 16 threat scenarios, with case studies. Its strength is breadth. Its weakness for our purpose is that it is a vision and survey paper: it proposes safeguards but builds and evaluates no detection tool. Gaire et al. [17] provide a later systematization of knowledge that separates adversarial security threats (such as tool poisoning) from safety failures. Both papers agree that the client's trust decisions are central. Neither measures how often specific misconfigurations occur in the files users actually write. That gap is the target of our RQ1.

Invariant Labs [3] named the *tool poisoning attack*: instructions hidden in a tool's description that the model sees but the user does not. Kosman [13] showed that poisoning is not limited to the description field; it can appear anywhere in the tool schema and even in tool outputs. This is an important limitation for any static detector: a static scan of descriptions can find only the *static* part of the attack. Our tool therefore scans all text fields of exported tool schemas and states clearly that output-based poisoning is out of scope.

### Theme 2 — Prompt injection in tool-using agents

Greshake et al. [4] (peer-reviewed, ACM AISec 2023) showed that LLM-integrated applications mix data and instructions, so attackers can inject prompts through retrieved content. This is the conceptual root of tool poisoning. AgentDojo [18] (NeurIPS 2024 Datasets and Benchmarks) offers an extensible benchmark with 97 tasks and 629 security test cases for prompt injection against agents. It shows that existing attacks and defences each succeed only partly. These works explain *why* tool descriptions are dangerous, but they evaluate model behaviour at run time. They do not check configurations before deployment. Our project borrows AgentDojo's idea of a reproducible benchmark with security test cases, but applies it to static configuration analysis.

### Theme 3 — Tools that audit MCP servers

Radosevich and Halloran [19] demonstrate that leading LLMs can be coerced through standard MCP servers into compromising user systems, and they present McpSafetyScanner, an *agentic* auditing tool. The idea is strong, but the tool relies on LLM agents, so its results are non-deterministic and cost money. The authors also report no precision or recall on a labeled set.

Hasan et al. [2] carry out the first large-scale empirical study (1,899 servers). They combine a general static analysis tool with an MCP-specific scanner and find eight vulnerability types, only three of which overlap with traditional software vulnerabilities. This is the strongest evidence that MCP needs *specific* detection rules. However, they study server code, not client configurations, and the MCP-specific scanner they use is an existing tool, not a new evaluated one.

Huang et al. [12] present mcp-sec-audit. It uses static pattern matching on Python MCP server code plus dynamic sandboxed fuzzing (Docker and eBPF) to detect over-privileged capabilities. Its two-level design is sound, but it targets server implementations, supports only Python servers statically, and needs Docker and eBPF for the dynamic part.

**Critical comparison:** All three tools look at the *server side*. The *client configuration*, which decides which servers run and with what privileges and secrets, is not their unit of analysis.

### Theme 4 — Security smells in configuration-as-code (method transfer)

Rahman, Parnin and Williams [9] (ICSE 2019) defined seven security smells in infrastructure-as-code scripts, such as hard-coded secrets, use of HTTP without TLS and admin by default. They built a rule-based linter (SLIC), measured smell frequency across many repositories, and validated findings by submitting bug reports to developers. This is the closest methodological model for our project: (1) derive a smell catalog, (2) implement a lightweight linter, (3) measure prevalence, (4) validate accuracy against manual labels. A limitation of SLIC-style linters is that string-matching rules give false positives. We address this by measuring precision per rule and by using structure-aware parsing (JSON keys) instead of plain text matching.

### Theme 5 — Secret detection and its evaluation

Meli et al. [8] (NDSS 2019) showed that secret leakage on GitHub is widespread, with more than 100,000 affected repositories, and that thousands of new secrets leak every day. Basak et al. created SecretBench [20], a labeled dataset of 97,479 candidate secrets of which 15,084 are true secrets. They then compared nine secret detection tools [15]: the best tool reached only 75% precision, and Gitleaks reached 46%. Two lessons follow for our project. First, generic secret scanners are noisy, so a rule that knows *where* secrets appear in MCP files (inside `env` blocks, `headers` and URL query strings) may be more precise; this is a hypothesis we will test. Second, a benchmark with manual labels is the accepted way to compare detectors, and we follow that design.

### Theme 6 — Static analysis that developers actually use

Chess and McGraw [21] explain why static analysis is valuable for security: it runs without executing code and finds common mistakes early. This matches our "never execute" principle. Johnson et al. [16] (ICSE 2013) interviewed 20 developers and found that false positives and poor presentation of warnings are the main reasons developers stop using static analysis tools. This finding drives our non-functional requirements: explain every finding, show a concrete fix, keep false positives low, and integrate with existing workflows through the SARIF standard [22] and GitHub code scanning [23].

## Literature analysis table

| # | Source | Type / venue | Aim | Method | Key findings | Strengths | Limitations | Use in this project |
|---|---|---|---|---|---|---|---|---|
| 1 | Hou et al. 2025 [1] | Preprint (arXiv) | Map the MCP landscape and threats | Lifecycle analysis, threat taxonomy, case studies | 4 attacker types, 16 threat scenarios; ecosystem security immature | Broad, structured taxonomy | No tool, no measurement | Source for smell catalog categories |
| 2 | Gaire et al. 2025 [17] | Preprint (arXiv), SoK | Systematize MCP security and safety risks | Literature systematization | Distinguishes adversarial threats from safety hazards | Up-to-date synthesis | Secondary source; not peer-reviewed | Background; risk vocabulary |
| 3 | Radosevich & Halloran 2025 [19] | Preprint (arXiv) | Show MCP exploits; audit servers | Attack demos; agentic scanner (McpSafetyScanner) | LLMs can be coerced to compromise systems via MCP | Concrete attacks | LLM-based, non-deterministic; no accuracy metrics | Comparable system; motivates deterministic approach |
| 4 | Hasan et al. 2025 [2] | Preprint (arXiv, SE) | Study security and maintainability of MCP servers | Mining 1,899 repositories; hybrid static analysis | 7.2% general vulnerabilities; 5.5% tool poisoning; 8 vulnerability types, 3 traditional | Large sample; empirical | Server code only, not client configurations | Evidence of relevance; argues for MCP-specific rules |
| 5 | Huang et al. 2026 [12] | Preprint (arXiv) | Audit MCP servers for over-privileged capabilities | Static patterns (Python) + Docker/eBPF fuzzing | Rule-based detection of risky capabilities is practical | Static + dynamic | Server-side; Python only; needs Docker | Comparable system; rule design ideas |
| 6 | Greshake et al. 2023 [4] | Peer-reviewed (ACM AISec) | Show indirect prompt injection | Attack taxonomy; real-world demos | Retrieved data can act like code | Foundational, highly cited | Runtime focus; no pre-deployment checks | Theoretical basis for poisoning rules |
| 7 | Debenedetti et al. 2024 [18] | Peer-reviewed (NeurIPS D&B) | Benchmark prompt-injection attacks and defences | Dynamic environment: 97 tasks, 629 security cases | Attacks and defences both partially effective | Reproducible, extensible benchmark | Runtime agents, not configurations | Benchmark design model |
| 8 | Rahman et al. 2019 [9] | Peer-reviewed (ICSE) | Identify security smells in IaC scripts | Qualitative analysis + linter (SLIC) + bug reports | Seven recurring smells, incl. hard-coded secrets and HTTP without TLS | Strong method transfer | String matching gives false positives | Main methodological model |
| 9 | Meli et al. 2019 [8] | Peer-reviewed (NDSS) | Measure secret leakage on GitHub | Large-scale mining of commits and snapshots | Leakage is pervasive (100k+ repositories) | Large-scale, longitudinal | Limited to 11 platforms + private keys | Motivation for secret rule |
| 10 | Basak et al. 2023 [20] | Peer-reviewed (MSR Data Showcase) | Provide a labeled secret dataset | Mining + manual labeling | 97,479 candidates, 15,084 true secrets | Public ground truth | Source code, not MCP configurations | Labeling procedure model |
| 11 | Basak et al. 2023 [15] | Peer-reviewed (ESEM) | Compare secret detection tools | 9 tools on SecretBench; precision and recall | Best precision 75%; Gitleaks 46% | Fair, quantitative comparison | Generic tools; no context-aware rules | Baseline choice and metrics |
| 12 | Chess & McGraw 2004 [21] | Peer-reviewed (IEEE S&P magazine) | Explain static analysis for security | Expert analysis | Static tools find common flaws early, without execution | Foundational | Old; focuses on source code | Justifies static, non-executing design |
| 13 | Johnson et al. 2013 [16] | Peer-reviewed (ICSE) | Why developers do not use static analysis | Interviews with 20 developers | False positives and poor warning presentation deter use | Human-centred evidence | Older tools; small sample | Drives NFRs (explanations, low FP, SARIF) |
| 14 | Invariant Labs 2025 [3] | Industry security advisory | Disclose tool poisoning | Proof-of-concept attacks | Hidden instructions in descriptions can exfiltrate data | First disclosure, concrete examples | Vendor blog; not peer-reviewed | Rule definitions (hidden-instruction indicators) |
| 15 | Kosman 2025 [13] | Industry research blog (CyberArk) | Extend tool poisoning | Proof of concept | Poisoning can sit anywhere in the schema and in outputs | Shows limits of description-only checks | Vendor blog | Scope limits; full-schema scanning |
| 16 | MCP Security Best Practices [6] | Official specification document | Guidance for implementers | Normative guidance | Confused deputy, token passthrough, other risks | Authoritative | Mostly server/auth focus | Rule rationale |
| 17 | OWASP LLM06:2025 [5]; OWASP MCP Cheat Sheet [7] | Industry standards bodies | Top risks; MCP hardening | Expert consensus | Excessive functionality, permissions, autonomy; least privilege; localhost binding | Widely used | Guidance, not measurement | Maps each rule to a recognised risk |

## Research gap

1. **Unit of analysis.** Existing research and tools study MCP *servers* (code, tools, live metadata) or agent behaviour at *runtime*. The *client configuration file*, where users decide what runs, with which privileges and secrets, has not been studied as a separate artifact with its own smell catalog. Configuration-as-code research [9] shows that this kind of artifact deserves one.
2. **Safe analysis mode.** Popular scanners start the configured stdio servers and send tool metadata to a vendor API [14], or depend on LLM judges [11], [19]. A deterministic, offline, non-executing alternative is missing, and it is especially important because the command in a configuration may itself be malicious.
3. **Measured accuracy.** None of the MCP tools reviewed reports precision and recall on a public labeled set of client configurations. Secret-detection research shows why this matters: popular tools can have low precision [15].

## How this project differs from previous work

| Aspect | Previous work | This project |
|---|---|---|
| Artifact analysed | Server code or live tool metadata | Client configuration files + optional exported tool lists |
| Execution | Often starts servers or calls LLM/vendor APIs | Never executes, fully offline, deterministic |
| Rules | Generic secrets or general vulnerability patterns | MCP-specific smell catalog, each smell linked to literature |
| Evaluation | Mostly case studies | Labeled benchmark; precision, recall and F1 against baselines; inter-rater agreement |
| Developer integration | CLI, some APIs | CLI + SARIF + GitHub Action, explanation and fix for every finding |

**Limitation we accept:** static, offline analysis cannot detect behaviour that appears only at run time, such as malicious tool *outputs* [13] or "rug-pull" changes after installation. The project does not claim to replace runtime defences.


*Numbers in square brackets refer to [references.md](references.md).*
