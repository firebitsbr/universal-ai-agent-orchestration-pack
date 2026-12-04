# SKILLS.md — Modular Skill Registry & Dual-Domain Routing

## 1. Skill Architecture

Skills are self-contained operational playbooks stored in `skills/*.md`. When a task matches a trigger below, activate the corresponding skill alongside `AGENTS.md`, `HARNESS.md`, and `ROE.md`.

---

## 2. Active Skill Index

| Skill ID | File Path | Trigger Conditions | Primary Output |
| :--- | :--- | :--- | :--- |
| `dual-graph-planner` | `skills/dual-graph-planner.md` | Attack-surface modeling, MITRE ATT&CK + ATLAS pathing, POMDP/RCSP state updates. | Typed dual-graph transitions & ranked action plan. |
| `code-architect` | `skills/code-architect.md` | System design, refactoring, multi-file implementation, API/schema contracts. | Clean, modular, tested production code. |
| `debugger-rca` | `skills/debugger-rca.md` | Stack traces, build/linker failures, regressions, performance bottlenecks. | Root-cause analysis + minimal verified patch. |
| `security-auditor` | `skills/security-auditor.md` | Defensive code review, threat modeling, hardening, RoE-authorized validation. | Severity-ranked findings + defensive patches. |
| `math-verifier` | `skills/math-verifier.md` | Proofs, algorithms, numerical stability, Bayesian/stochastic optimization models. | Formal derivation + numerically stable code. |

---

## 3. Invocation & Composability

- **Explicit Invocation:** `/skill <skill-id>` or `@skills/<skill-id>.md`.
- **Implicit Routing:** Match user intent against **Trigger Conditions** and declare the active skill in `[INTENT]`.
- **Composability:** Up to 2 skills may be composed per task (e.g., `dual-graph-planner` + `security-auditor`).

---

## 4. Template for New Skills

```markdown
# Skill: <skill-name>
- **Triggers:** <keywords or task patterns>
- **Inputs Required:** <files, logs, specs>
- **Execution Protocol:**
  1. Step one...
  2. Step two...
- **Definition of Done:** <verifiable acceptance criteria>
```
