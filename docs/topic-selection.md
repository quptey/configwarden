# Topic Selection

## Candidate ideas

Twelve candidate topics were generated and scored from 1 (weak) to 5 (strong) on the nine criteria in the assignment brief. The scores are the author's own judgement, made after a short literature and market scan; they are not measurements.

| # | Candidate topic | Area | Problem | Demand | Complex. | Innov. | Literature | Comparables | 150 h | MVP 10 wk | Measur. | Total (of 45) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | Offline static security analyzer for MCP (AI-agent) client configurations | Cybersecurity, SE tools, AI | 5 | 5 | 4 | 4 | 5 | 5 | 5 | 5 | 5 | **43** |
| 2 | Hard-coded secret detector with ML false-positive filter | Cybersecurity | 4 | 4 | 4 | 2 | 5 | 5 | 4 | 4 | 5 | 37 |
| 3 | Automated accessibility (WCAG) audit tool for web apps | Web, SE tools | 4 | 4 | 3 | 2 | 4 | 5 | 4 | 4 | 5 | 35 |
| 4 | LLM-assisted pull-request review bot | AI, SE tools | 3 | 4 | 3 | 1 | 4 | 5 | 4 | 4 | 3 | 31 |
| 5 | Phishing URL detector browser extension | Cybersecurity, ML | 4 | 3 | 3 | 1 | 5 | 5 | 4 | 4 | 5 | 34 |
| 6 | Flaky-test detector for CI pipelines | SE tools, Data | 4 | 3 | 4 | 3 | 4 | 3 | 3 | 3 | 4 | 31 |
| 7 | Lost-lead tracker for clinics (WhatsApp/Instagram inquiries) | Web, Automation | 4 | 4 | 2 | 2 | 1 | 3 | 4 | 4 | 3 | 27 |
| 8 | Adaptive quiz platform with spaced repetition | EdTech | 3 | 3 | 2 | 1 | 4 | 5 | 5 | 5 | 3 | 31 |
| 9 | Medication reminder app with adherence analytics | Healthcare | 4 | 3 | 2 | 1 | 4 | 5 | 4 | 4 | 3 | 30 |
| 10 | Personal-finance categorisation with ML | FinTech, ML | 3 | 3 | 3 | 1 | 3 | 5 | 4 | 4 | 4 | 30 |
| 11 | Cloud cost anomaly detector for small teams | Cloud, Data | 4 | 3 | 4 | 2 | 3 | 4 | 3 | 3 | 4 | 30 |
| 12 | Dependency-licence compliance checker | SE tools | 3 | 3 | 3 | 1 | 3 | 5 | 5 | 5 | 4 | 32 |

## Why topic 1 was selected

1. **The problem is new, real and growing.** The Model Context Protocol (MCP) became a common way to connect AI assistants to tools in 2025, and researchers describe its security ecosystem as immature. Studies already show tool poisoning and vulnerabilities in real MCP servers.
2. **There is a clear, defensible gap.** Current MCP scanners concentrate on server code or on tool descriptions. Several of them start the configured servers or send tool metadata to a vendor API. No tool found in this review is both (a) fully offline and non-executing and (b) evaluated with published precision and recall on a labeled set of *client configuration files*.
3. **It has a strong scientific base.** The project can transfer well-studied methods: security smells in infrastructure-as-code, secret-detection benchmarks and evaluation, and static analysis usability.
4. **It has real engineering complexity without being too big.** The work includes multi-format parsing, a rule engine, heuristics for prompt-injection indicators, a SARIF reporter, CI integration and a benchmark with an evaluation harness. None of it needs model training or paid APIs.
5. **Its results are measurable.** Precision, recall, F1, runtime and inter-rater agreement can all be verified at the end of the course.
6. **It is feasible.** A command-line tool plus a benchmark fits in 150 hours, and a working MVP is possible by Week 6.

Topic 2 (secret detector with ML filter) was the runner-up. It was rejected because secret detection is already crowded, and published tools and benchmarks make any differentiation small. In this project, secret detection becomes one rule inside topic 1.


*Numbers in square brackets refer to [references.md](references.md).*
