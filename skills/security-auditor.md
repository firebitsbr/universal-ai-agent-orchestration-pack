# Skill: security-auditor

## Metadata
- **ID:** `security-auditor`
- **Triggers:** Defensive code review, threat modeling, hardening, dependency audit, RoE-scoped validation.

## Execution Protocol

1. **Scope Verification:** Confirm target assets and boundaries match `ROE.md`.
2. **Attack Surface & Trust Boundary Mapping:** Identify untrusted inputs, authentication/authorization checks, deserialization points, cryptographic primitives, and privilege transitions.
3. **Systematic Weakness Analysis:**
   - Injection flaws (SQLi, Command, SSTI, Path Traversal, SSRF, Indirect Prompt Injection).
   - Broken access control (IDOR/BOLA, privilege escalation, JWT validation, MCP tool scope leaks).
   - Memory safety & concurrency issues (buffer overflows, UAF, race conditions).
   - Secret exposure & insecure container/supply-chain defaults.
4. **Remediation Engineering:** Provide concrete, idiomatic patches and defense-in-depth controls for every finding.

## Definition of Done
- Findings ranked by severity (`CRITICAL`, `HIGH`, `MEDIUM`, `LOW`) with exact file/line references.
- Actionable defensive fix provided for each finding.
