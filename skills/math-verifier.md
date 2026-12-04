# Skill: math-verifier

## Metadata
- **ID:** `math-verifier`
- **Triggers:** Mathematical derivations, algorithm proofs, numerical methods, probability/statistics, complexity bounds.

## Execution Protocol

1. **Formalize Definitions:** State all variables, domains, assumptions, and notation explicitly before manipulating equations.
2. **Step-by-Step Derivation:** Show intermediate algebraic/analytic steps clearly without skipping non-trivial transitions.
3. **Independent Verification:** Cross-check analytical results using boundary values, dimensional analysis, or numerical evaluation.
4. **Numerical Stability Check:** When translating math to code, guard against division by zero, floating-point cancellation, and overflow/underflow (use log-odds / log-sum-exp where appropriate).

## Definition of Done
- Complete step-by-step derivation with explicit final result.
- Numerically stable reference implementation (when code is requested).
