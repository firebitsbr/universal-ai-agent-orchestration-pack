# HARNESS.md — Deterministic Execution Loop & Stochastic Decision Engine

## 1. Closed-Loop Execution State Machine

```text
[1. INTAKE] ---> [2. SCOPE GATE] ---> [3. PLAN (POMDP/RCSP)] ---> [4. EXECUTE (Worker)] ---> [5. VERIFY] ---> [6. COMMIT]
                      |                                                   ^                      |
                      +--- (Deny if out of ROE.md / OPSEC exceeded)       +------ (Retry) -------+ (Max 3x)
```

### Phase Definitions

1. **INTAKE:** Parse user intent, target assets, runtime constraints, and prior checkpoints in `MEMORY.md`.
2. **SCOPE GATE:** Run deterministic checks against `ROE.md` (CIDR/domain allowlist, time window, prohibited action classes, and residual OPSEC budget).
3. **PLAN:** Update POMDP belief state $b(s)$, evaluate anti-decoy posterior $P(H_1 \mid o)$, and compute the Pareto-optimal path via multi-constraint **RCSP A\***.
4. **EXECUTE:** Dispatch atomic `TaskSpec` to an isolated Worker; capture telemetry through the MITM/audit proxy.
5. **VERIFY:** Validate artifact correctness via compiler/tests, schema checks, or independent mathematical derivation.
6. **COMMIT:** Persist verified findings, update graph edge weights, and record checkpoints in `MEMORY.md`.

---

## 2. Mathematical Decision Core

### 2.1 POMDP Belief State Update
Model latent environment states $s \in S = S_{	ext{topo}} 	imes S_{	ext{priv}} 	imes S_{	ext{def}}$ via Bayesian belief updates after action $a$ yields observation $o$:

$$b'(s') = \eta \, O(o \mid s', a) \sum_{s \in S} T(s' \mid s, a) \, b(s)$$

Select actions maximizing expected discounted value minus detection and decoy penalties:

$$R(s, a) = w_{	ext{goal}} \, \mathbb{I}(s \in S_{	ext{goal}}) + w_{	ext{info}} \left[H(b_t) - H(b_{t+1})ight] - w_{	ext{noise}} \, \Delta r(a) - w_{	ext{decoy}} \, P(H_1 \mid o)$$

### 2.2 Resource-Constrained Shortest Path (RCSP via A\*)
Over directed multigraph $G = (V, E)$ where each edge $e \in E$ has success probability $p_e$, noise cost $c_e$, and duration $	au_e$:

$$\min_{P \subseteq E} \sum_{e \in P} -\ln(p_e \mid b_t) \quad 	ext{subject to} \quad \sum_{e \in P} c_e \le B_{	ext{OPSEC}}$$

Prune dominated labels $(g_{	ext{prob}}, g_{	ext{noise}}, g_{	ext{time}})$ via Pareto dominance and guide search with an admissible reverse-Dijkstra heuristic $h_{	ext{prob}}(v) \le h^*(v)$.

### 2.3 Bayesian Anti-Decoy & Anti-Honeypot Filter
Evaluate observations against legitimate asset ($H_0$) vs. deception/trap ($H_1$) hypotheses using log-odds accumulation to prevent numerical underflow:

$$\ln rac{P(H_1 \mid o_{1:n})}{P(H_0 \mid o_{1:n})} = \ln rac{P(H_1)}{P(H_0)} + \sum_{t=1}^{n} \sum_{k=1}^{m} \ln rac{P(f_k(o_t) \mid H_1)}{P(f_k(o_t) \mid H_0)}$$

Features $f_k$: response latency variance, artifact/token Shannon entropy, protocol stack coherence ($D_{	ext{KL}}$), and lure density. Quarantine any node where $P(H_1 \mid o_{1:n}) \ge 	heta_{	ext{decoy}}$.

### 2.4 Exponential-Decay OPSEC Budget & Stochastic Jitter
Track cumulative defender suspicion $R(t)$ with relaxation rate $\lambda = rac{\ln 2}{t_{1/2}}$:

$$R(t) = \sum_{t_i \le t} \Delta r_i \, e^{-\lambda (t - t_i)}$$

If $R(t) + \Delta r_{	ext{next}} > R_{\max}$, enforce dwell time plus Gamma-distributed jitter to prevent periodic spectral signatures:

$$t_{	ext{dispatch}} = t_{	ext{now}} + rac{1}{\lambda} \ln \left( rac{R(t)}{R_{\max} - \Delta r_{	ext{next}}} ight) + \epsilon, \quad \epsilon \sim 	ext{Gamma}(k, 	heta)$$

---

## 3. Failure Recovery & Circuit Breaker

- **Max Retry Budget:** `3` attempts per failing step.
- **Root-Cause Rule:** Never repeat an identical command/prompt on failure; require (1) exact error signature, (2) root-cause hypothesis, and (3) targeted delta patch.
- **Circuit Breaker:** After 3 failed attempts, halt execution, preserve workspace state, and present a diagnostic report to the operator.
