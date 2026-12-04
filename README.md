# Universal AI Agent Orchestration Pack

Portable, vendor-agnostic orchestration specification (`AGENTS.md`, `HARNESS.md`, `SKILLS.md`, `ROE.md`, `MEMORY.md`, `TOOLS.md`) integrating a **Planner–Worker** POMDP decision engine, multi-constraint **RCSP A\*** routing, **Bayesian Anti-Decoy** filtering, exponential-decay **OPSEC budgeting**, and a dual **MITRE ATT&CK + MITRE ATLAS** graph—engineered to work across any LLM provider (OpenAI, Google Gemini, Anthropic Claude, local open-weights models) and any environment (Web Chats, VS Code, OpenCode, Antigravity IDE, CLI agents).

> **Use responsibly and at your own risk.** You are responsible for how you use, modify, or deploy this pack, online or offline. Use it only with proper authorization. The authors and contributors are not responsible for your use or its consequences. Read [DISCLAIMER.md](DISCLAIMER.md).

## Architecture Overview

```text
+-------------------------------------------------------------------+
|                        IDE / Chat / CLI Host                      |
|  (VS Code, OpenCode, Antigravity, Web UI, Local LLM Runner)       |
+-------------------------------------------------------------------+
        |                 |                 |                |
        v                 v                 v                v
  [AGENTS.md]       [HARNESS.md]       [SKILLS.md]       [ROE.md]
  Planner-Worker    POMDP, RCSP A*,    ATT&CK + ATLAS    Scope Gates,
  & Routing         Verify & Commit    & Domain Skills   HITL & Hardening
        |                 |                 |                |
        +-----------------+--------+--------+----------------+
                                   |
                                   v
                        [MEMORY.md] & [TOOLS.md]
                        Belief State, ADR & Sandboxed I/O
```

## Included Files

| File | Purpose |
| :--- | :--- |
| `AGENTS.md` | Core system contract, decoupled Planner–Worker topology, cross-model protocol, and anti-hallucination rules. |
| `HARNESS.md` | Closed-loop execution state machine, POMDP belief updates, Pareto RCSP A* solver, exponential OPSEC decay, and 3x circuit breaker. |
| `SKILLS.md` | Modular skill registry, routing table, and composability rules across ATT&CK and ATLAS domains. |
| `skills/*.md` | Standalone domain playbooks (`code-architect.md`, `debugger-rca.md`, `security-auditor.md`, `math-verifier.md`, `dual-graph-planner.md`). |
| `ROE.md` | Deterministic Rules of Engagement (RoE), CIDR/domain scope gates, HITL checkpoints, and hardened anti-injection controls. |
| `DISCLAIMER.md` | Plain-language and formal notices about responsible use, warranties, and liability. |
| `MEMORY.md` | Persistent belief-state summary, architectural invariants, ADR log, and task checkpoints. |
| `TOOLS.md` | Model-agnostic tool abstraction layer, PTY session lifecycle, MITM telemetry custody, and filesystem hygiene. |
| `.vscode/settings.json` | VS Code configuration enabling Markdown instruction files automatically without telemetry clutter. |

## Quick Start

1. **In VS Code / IDE Agents (OpenCode, Antigravity, Copilot, Cline, Continue):**
   - Extract this folder into the root of your repository.
   - Reference `@AGENTS.md @HARNESS.md` in your initial prompt.
2. **In Web Chats (ChatGPT, Gemini, Claude):**
   - Upload the `.zip` archive directly or paste `AGENTS.md` + `HARNESS.md` + `ROE.md` into Project / Custom Instructions.
3. **With Local LLMs (Ollama / llama.cpp):**
   - Concatenate `AGENTS.md` and `HARNESS.md` into your `--system-prompt-file`.
