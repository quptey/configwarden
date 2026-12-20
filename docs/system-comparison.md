# Existing System Comparison

## Selected systems

Five real systems were selected. Three are MCP-specific scanners from industry and research, one is a generic secret scanner (the strongest single-purpose baseline), and one is an academic MCP audit tool. Checkov [24], a well-known infrastructure-as-code scanner, was considered as a design reference but not included: it does not target MCP files. Claims below are based on each tool's official repository, documentation or paper. Anything that could not be confirmed is marked "not documented". All rows must be re-checked against the latest version in Week 3, because these tools change quickly.

| System | Main functionality | Technologies (verified) | Target users |
|---|---|---|---|
| **Snyk Agent Scan** (formerly Invariant mcp-scan) [14] | Discovers agent configurations, MCP servers and skills on a machine; retrieves tool descriptions and checks them for prompt injection, tool poisoning and malware | Python package run with `uvx`; analysis via a Snyk/Invariant API | Developers, security teams |
| **Cisco AI Defense MCP Scanner** [11] | Scans MCP servers, tools, prompts and resources for threats | Python; YARA rules, LLM-as-judge, optional Cisco AI Defense API; CLI, REST API and SDK | Security teams, enterprises |
| **McpSafetyScanner** [19] | Agentic audit of an MCP server's tools; produces a vulnerability report | Python; LLM agents | Researchers, developers |
| **mcp-sec-audit** [12] | Detects over-privileged capabilities in MCP servers | Static pattern matching for Python servers; Docker + eBPF dynamic analysis | Developers, researchers |
| **Gitleaks** [10] | Detects hard-coded secrets in Git repositories, directories and stdin | Go; regular expressions + entropy; pre-commit hook and GitHub Action | Any developer |

## Comparison against consistent criteria

| Criterion | Snyk Agent Scan | Cisco MCP Scanner | McpSafetyScanner | mcp-sec-audit | Gitleaks | **ConfigWarden (proposed)** |
|---|---|---|---|---|---|---|
| C1. Main artifact analysed | Local agent configs → live tool metadata | Server tools/prompts/resources (live or exported JSON); server code | Live MCP server | Python server code + running server | Any text file / Git history | **Client config files + exported tool lists** |
| C2. Starts configured servers? | **Yes**: stdio servers are started to fetch tools (asks for consent) [14] | For live scans, connects to servers; offline mode for JSON tool lists | Yes (connects to server) | Dynamic mode runs server in Docker | No | **No, never** |
| C3. Sends data to a third party? | **Yes**: tool names and descriptions are shared with Snyk [14] | Optional (AI Defense API, LLM provider) | Uses LLM provider | No (not documented otherwise) | No | **No** |
| C4. Detection method | Vendor-side analysis (not documented in detail) + local checks | YARA + LLM judge + API | LLM agents | Rule patterns + sandbox monitoring | Regex + entropy | **Structure-aware rules + heuristics** |
| C5. Config-level smells (unpinned packages, `curl \| sh`, HTTP, broad paths) | Not a documented focus | Not a documented focus | No | Capability-level, not config-level | No | **Yes (core feature)** |
| C6. Hard-coded secrets in configs | Not documented | Not documented | No | No | Yes (generic, all files) | **Yes (context-aware: env, headers, URLs)** |
| C7. Tool-poisoning indicators | Yes | Yes | Indirectly (agentic) | Metadata analysis | No | **Yes (static heuristics; weaker than LLM judges)** |
| C8. Deterministic / reproducible results | Depends on vendor API | YARA yes; LLM no | No | Static yes | Yes | **Yes** |
| C9. CI and standard output | JSON output; CI usage documented | CLI, REST API, SDK | Report | Report | SARIF, JSON, CSV; GitHub Action | **SARIF 2.1.0, JSON, console; GitHub Action** |
| C10. Published precision/recall on a labeled config benchmark | Not documented | Not documented | No | Not documented | Yes, by third parties for generic secrets (46% precision [15]) | **Yes (project deliverable)** |

## Advantages and limitations

| System | Advantages | Limitations (relevant to our problem) |
|---|---|---|
| Snyk Agent Scan | Auto-discovers many clients; broad threat coverage backed by a security vendor | Executes configured stdio servers, which is risky if the command itself is malicious; shares metadata with a vendor; repository is closed to outside contributions [14] |
| Cisco MCP Scanner | Several engines; open source (Apache-2.0); offline YARA mode for tool JSON | Strongest features need an LLM or Cisco API key; focus is on tools and servers, not client config hygiene |
| McpSafetyScanner | Finds complex, multi-step attack paths | Non-deterministic; LLM cost; no labeled evaluation |
| mcp-sec-audit | Combines static and dynamic analysis; capability-based guidance | Server-side and Python-only static analysis; needs Docker/eBPF |
| Gitleaks | Mature, fast, widely used in CI | Not MCP-aware; reports any secret-like string, which lowers precision; misses non-secret config smells |

## Why the proposed solution is needed

No single existing tool checks the *client configuration* for hygiene problems (secrets, pinning, transport, privileges, launch commands) **while never executing anything and never uploading anything**, and none reports measured accuracy for this task. ConfigWarden is designed to **complement** these tools, not replace them. It is a cheap first gate in CI and on developer machines, after which teams can run deeper server-side or LLM-based scanners if they wish. This complementary positioning is stated honestly, because the LLM-based tools will likely detect sophisticated poisoning better than static heuristics.


*Numbers in square brackets refer to [references.md](references.md).*
