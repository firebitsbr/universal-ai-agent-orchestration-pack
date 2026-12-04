# Skill: code-architect

## Metadata
- **ID:** `code-architect`
- **Triggers:** Architecture design, new feature implementation, refactoring, module boundaries, API contracts.

## Execution Protocol

1. **Interface-First Design:** Define data structures, types, error enums, and function signatures before writing implementation logic.
2. **Separation of Concerns:** Isolate pure domain logic from I/O, network, database, and UI layers.
3. **Defensive Edge-Case Handling:** Validate inputs at system boundaries; handle timeouts, empty collections, integer overflows, and partial failures explicitly.
4. **Minimal Dependency Footprint:** Prefer standard library primitives before introducing external crates/packages.
5. **Test Coverage:** Provide unit tests covering nominal paths, boundary conditions, and failure modes.

## Definition of Done
- Code compiles/parses cleanly with zero warnings.
- Public interfaces are documented with concise docstrings.
- All unit tests pass.
