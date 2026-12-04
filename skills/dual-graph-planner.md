# Skill: dual-graph-planner

## Metadata
- **ID:** `dual-graph-planner`
- **Triggers:** Attack-surface mapping, MITRE ATT&CK + MITRE ATLAS modeling, POMDP belief updates, RCSP path optimization, OPSEC scheduling.

## Execution Protocol

1. **Unify Graph Entities ($G = (V, E)$):**
   - **ATT&CK Nodes:** Hosts, subnets, IAM principals, OAuth tokens, storage buckets, REST/GraphQL/gRPC endpoints.
   - **ATLAS Nodes:** Inference endpoints, system prompts, RAG vector stores, MCP/function-calling tools, model artifacts.
   - **Cross-Domain Bridges:** Map transitions where infrastructure/IAM exposure compromises AI pipelines (e.g., RAG poisoning) or where indirect prompt injection pivots into tool/cloud permissions.
2. **Update Belief & Anti-Decoy Scores:**
   - Recompute $b'(s')$ from `ObservationEnvelope` telemetry.
   - Evaluate log-odds decoy score $\ln rac{P(H_1 \mid o)}{P(H_0 \mid o)}$; quarantine nodes exceeding $	heta_{	ext{decoy}}$.
3. **Solve Constrained Route (RCSP A\*):**
   - Rank candidate paths minimizing $\sum -\ln(p_e \mid b_t)$ subject to $\sum c_e \le B_{	ext{OPSEC}}$.
4. **Enforce OPSEC Dwell & RoE Gate:**
   - Compute residual $R(t)$ and apply Gamma jitter if throttling is required; validate `TaskSpec` against `ROE.md`.

## Definition of Done
- Ranked candidate edge transitions with explicit probabilities, OPSEC noise cost, and `ROE.md` verification status.
