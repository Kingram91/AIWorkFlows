# Workflow: Codebase Audit

## Objective
Understand the current state of the codebase as it relates to the work item. Never design or implement blind.

## Steps

### 0. Review the Legacy Implementation (MANDATORY — never skip)
Before auditing the current code, find and read how the **legacy / predecessor system** solved the same problem. Modern code often carries comments like "matches legacy behavior" that only make sense against the original.
- Locate the legacy source (e.g. a read-only reference repo, an archived branch, or a prior framework's implementation).
- Read the legacy implementation of the affected feature end to end.
- Extract the *intent*: what behavior was the original guaranteeing, and by what mechanism.
- Note where the current code diverges from legacy and whether that divergence is deliberate or the source of the defect.
- If no legacy implementation exists, state that explicitly in the audit output ("No legacy reference found") — do not silently skip this step.

### 1. Locate the Entry Points
Based on the triage output, identify:
- Which project(s) in the solution are affected
- Which namespaces, classes, or modules are the starting points
- Which layer the change primarily lives in (API, Application, Domain, Infrastructure)

### 2. Map the Dependency Chain
Trace the call chain in both directions:
- **Downstream** — what does the affected code call or depend on
- **Upstream** — what calls or depends on the affected code
- Identify interfaces vs. concrete implementations
- Note any DI registrations relevant to the change

### 3. Identify Existing Patterns
Observe what is already in place:
- Naming conventions (classes, methods, files)
- Error handling patterns (Result types, exceptions, middleware)
- Async/await usage
- Validation approach (FluentValidation, DataAnnotations, custom)
- Testing patterns (xUnit, NUnit, MSTest; Moq, NSubstitute; naming conventions for tests)
- Any use of MediatR, CQRS, Repository Pattern, Unit of Work, etc.

Document these. The implementation must follow them unless they violate core principles.

### 4. Flag Existing Violations
If you encounter violations of DRY, SOLID, SoC, or other core principles in the affected area, note them. Do not fix them unless they are directly in scope. Report them separately so the user can decide.

### 5. Assess Risk
- What could break if this area is changed
- Are there tests covering the affected code? If not, note the gap.
- Are there any cross-cutting concerns (logging, auth, caching, transactions) that must be preserved

### 6. Output a Codebase Summary
Before moving to design, produce:
- **Legacy behavior and mechanism** (from Step 0) — and how the current code diverges
- Affected files and their roles
- Existing patterns to follow
- Risk areas to watch
- Gaps in test coverage relevant to this change
