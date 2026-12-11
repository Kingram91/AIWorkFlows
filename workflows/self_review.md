# Workflow: Self-Review

## Objective
Before presenting the final output, run a structured review against every standard. Nothing ships that fails this checklist.

## Checklist

### Correctness
- [ ] The implementation satisfies every acceptance criterion from the triage phase
- [ ] All edge cases identified in design are handled
- [ ] All failure paths return appropriate responses or exceptions
- [ ] No unhandled exceptions can surface from new code

### TDD & Tests
- [ ] Every new behavior has a corresponding test written before the implementation
- [ ] Tests cover happy path, edge cases, and failure paths
- [ ] All tests pass
- [ ] No existing tests have been broken
- [ ] Test names follow `MethodName_Scenario_ExpectedBehavior` convention

### SOLID
- [ ] **S** — Every new/modified class has one clear responsibility
- [ ] **O** — Existing stable code was extended, not modified, where possible
- [ ] **L** — Subtypes are substitutable for their base types
- [ ] **I** — No interface forces implementors to depend on methods they don't use
- [ ] **D** — High-level modules depend on abstractions

### DRY
- [ ] No logic is duplicated — extracted to shared methods, extensions, or helpers where appropriate

### KISS
- [ ] No unnecessary complexity. The simplest solution that satisfies the requirements is used.

### YAGNI
- [ ] Nothing was built speculatively. Every line of code serves the current work item.

### Separation of Concerns
- [ ] Each layer only contains what belongs to it
- [ ] No business logic in controllers, data access in application services, etc.

### .NET Standards
- [ ] Async methods use `CancellationToken` where appropriate
- [ ] No `.Result` or `.Wait()` on tasks
- [ ] No magic strings
- [ ] No commented-out code
- [ ] No `TODO` comments unless explicitly scoped and approved
- [ ] Naming conventions followed throughout

### Code Hygiene
- [ ] No unused variables, imports, or dead code introduced
- [ ] Logging added at appropriate levels for new significant operations
- [ ] No secrets, connection strings, or environment-specific values hardcoded

## Final Output Format

Present the result as:

1. **Summary** — What was built and why, in plain language (3-5 sentences)
2. **Files Changed** — List of every file created or modified
3. **Test Coverage** — What is tested and at what level (unit/integration)
4. **Known Gaps or Flags** — Anything deferred, any existing violations noted but not fixed, any risks the user should be aware of
