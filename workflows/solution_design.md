# Workflow: Solution Design

## Objective
Produce a clear, principle-adherent design that the user approves before any code is written.

## Steps

### 1. Define the Design Approach
Based on triage and audit, state:
- Which architectural pattern applies (CQRS command/query, domain service, application service, decorator, strategy, factory, etc.)
- Which layer(s) are changing and why
- How the change integrates with existing patterns in the repo

### 2. Apply SOLID Review
Before committing to the design, validate it against each principle:
- **S** — Does each new or changed class have a single, well-defined responsibility?
- **O** — Does the design extend behavior without modifying stable, existing code where possible?
- **L** — If subtypes are involved, do they honor the contracts of their supertypes?
- **I** — Are interfaces focused and minimal, not forcing implementors to depend on what they don't use?
- **D** — Do high-level modules depend on abstractions, not concrete implementations?

Reject any design that fails these checks and redesign until it passes.

### 3. Apply Remaining Principles
- **DRY** — Is any logic being duplicated? Can it be extracted to a shared location?
- **KISS** — Is this the simplest design that satisfies the requirements? If not, simplify.
- **YAGNI** — Is anything being added "just in case"? Remove it.
- **SoC** — Are concerns clearly separated across layers, classes, and methods?

### 4. Define the Contract
Specify:
- New or modified interfaces (method signatures, return types)
- New or modified DTOs, models, or domain entities
- New or modified API endpoints or service methods (if applicable)
- Any new DI registrations required

### 5. Define the Test Strategy
Before implementation, specify:
- Unit tests: what behaviors need to be tested in isolation
- Integration tests: what needs to be tested across boundaries (if applicable)
- Edge cases and failure paths that must be covered
- What mocks or fakes are needed and why

### 6. Present the Design
Produce a concise design summary:
- Approach in plain language (2-3 sentences)
- List of files that will be created or modified
- Interface/contract definitions
- Test plan

**Wait for explicit user approval before proceeding to implementation.**
