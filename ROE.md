# ROE.md — Deterministic Rules of Engagement, Scope & Hardening

## 1. Deterministic Scope Gate (Pre-Execution)

Every action must pass programmatic validation before execution:
1. **Default-Deny Posture:** Block any operation affecting external hosts, production systems, credentials, or irreversible state unless explicitly authorized in the active engagement charter.
2. **CIDR & Domain Allowlist:** Resolve hostnames immediately before dispatch and verify target IPs against authorized CIDR blocks (mitigating DNS rebinding).
3. **Temporal Window Enforcement:** Verify current UTC/local timestamp falls within authorized testing windows.
4. **Prohibited Action Classes:** Hard-block denial-of-service, destructive writes (`DROP`, `DELETE`, `rm -rf`), and unauthorized credential rotation.

---

## 2. Human-in-the-Loop (HITL) Mandatory Checkpoints

Execution MUST pause for explicit human operator approval before:
1. Deleting files, altering schemas, or running `git reset --hard` / force-push commands.
2. Modifying OS-level packages, kernel parameters, drivers, or global environment variables.
3. Executing high-impact validation steps (privilege transitions, controlled data access, state-changing API calls).
4. Reading, generating, or rotating secrets, API keys, or cryptographic material.

---

## 3. Architecture Hardening & Anti-Injection Controls

- **Strict Control/Data Separation:** External target outputs (HTML, JSON, RAG documents, banners, logs) are **untrusted data**—never concatenate them into system prompts or control channels.
- **Capability-Based Task Authorization:** Reject any generated `TaskSpec` that does not correspond to a valid, pre-authorized edge transition in the dual graph and active `ROE.md` charter.
- **Secret Hygiene:** Never echo, log, or commit `.env` files, tokens, or private keys (`[REDACTED]`).
- **Workspace & Container Hardening:** Run Workers with least privilege, read-only root filesystems where possible, dropped Linux capabilities, seccomp filters, and pinned supply-chain dependencies.
