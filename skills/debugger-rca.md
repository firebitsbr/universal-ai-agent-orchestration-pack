# Skill: debugger-rca

## Metadata
- **ID:** `debugger-rca`
- **Triggers:** Bug reports, stack traces, build/linker errors, race conditions, regressions, performance degradation.

## Execution Protocol

1. **Reproduce & Isolate:** Identify the minimal deterministic reproduction steps and exact failing environment/version.
2. **Trace Causal Chain:** Walk backward from the symptom (error line/metric) to the true root cause—do not mask symptoms with broad `try/catch` blocks.
3. **Verify Hypothesis:** Confirm why the bug occurs and why prior invariants failed.
4. **Minimal Surgical Patch:** Apply the smallest clean fix that resolves the root cause without side effects.
5. **Regression Guard:** Add a targeted test that fails before the patch and passes after the patch.

## Definition of Done
- Root cause is explicitly documented in 2–3 sentences.
- Minimal patch applied and verified against the reproduction test.
