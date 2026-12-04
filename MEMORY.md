# MEMORY.md — Persistent Belief State, Invariants & Decision Log

> Update this file during `[6. COMMIT]` to preserve state across chats, LLM providers, and IDE sessions.

## 1. Environment & Toolchain Profile

- **Primary OS / Shell:** Linux (`bash`/`zsh`) — POSIX-compliant paths and commands preferred.
- **Primary Editor:** VS Code / CLI Agentic Workflow.
- **Version Control:** Git (atomic commits, clean working tree, cryptographic audit hashes for evidence).

---

## 2. Architectural Invariants

- Strict separation between strategic `PLANNER` state and sandboxed `WORKER` execution.
- Deterministic `ROE.md` validation gate precedes every external or state-mutating operation.
- Log-odds / log-sum-exp formulation mandatory for Bayesian and POMDP probability updates to prevent underflow.
- Zero-telemetry tooling; prefer auditable, minimal-dependency implementations.

---

## 3. Decision Log (ADR Summary)

| Date | Decision | Rationale | Status |
| :--- | :--- | :--- | :--- |
| `YYYY-MM-DD` | Initialized Universal Agent Orchestration Pack | Unify Planner–Worker POMDP/RCSP methodology across all models and IDEs | `ACTIVE` |

---

## 4. Active Task Checkpoint

- **Current Objective:** `<Define active goal>`
- **Current Belief / Graph State:** `<Summary of verified nodes and residual OPSEC budget>`
- **Next Verified Action:** `<Next atomic step>`
