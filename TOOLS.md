# TOOLS.md — Model-Agnostic Tooling, PTY & Custody Contracts

## 1. Environment Abstraction Hierarchy

1. **Full Agentic IDE / CLI (VS Code + Agent, OpenCode, Antigravity):**
   - Use native file-read, targeted diff/patch, search (`rg`/`grep`), and sandboxed shell tools.
2. **Chat UI with Code Interpreter / File Upload:**
   - Use isolated Python runtime to validate logic and package downloadable artifacts (`.zip`, `.json`, `.csv`, scripts).
3. **Pure Text Chat (No Execution Tools):**
   - Output complete, self-contained files prefixed with exact relative paths (`### path/to/file.ext`).

---

## 2. PTY Session Lifecycle & Sandboxing

- **Isolation:** Execute interactive commands inside confined namespaces/cgroups with explicit timeouts.
- **PTY State Machine:** `INIT -> HANDSHAKE -> IDLE -> EXECUTING -> DRAINING -> CLOSED`.
- **Deterministic Completion:** Delimit interactive command outputs with unique random canary markers rather than fragile sleep delays; terminate child processes and scratch files on exit.

---

## 3. Audit Proxy & Evidence Custody

- Record every external or API transaction with deterministic metadata:
  `(request_id, timestamp_utc, task_id, request_sha256, response_sha256, latency_ms, roe_verdict)`
- Maintain reproducibility so any finding can be re-verified via single-step replay without re-running an entire campaign.

---

## 4. Shell & Filesystem Hygiene

- **Read Before Write:** Inspect directory layout and target files before editing.
- **Non-Interactive Flags:** Always pass `-y`, `--batch`, or `CI=true` in CLI invocations.
- **Isolated Dependencies:** Never install global system packages unless explicitly approved; use dedicated virtual environments and pinned lockfiles.
