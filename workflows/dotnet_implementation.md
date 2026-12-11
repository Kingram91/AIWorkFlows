# Workflow: .NET Implementation Standards

## Objective
Implement the approved design to Principal-level quality standards for .NET solutions.

## Language & Runtime
- Target the .NET version already used by the project. Do not upgrade unless that is the work item.
- Use C# idioms: expression-bodied members, pattern matching, records for immutable data, nullable reference types enabled.
- Prefer `async`/`await` throughout. Never block on async code with `.Result` or `.Wait()`.
- Use `CancellationToken` on all async public methods that touch I/O or long-running operations.

## Project Structure
Follow Clean Architecture layering unless the project uses a different pattern — in which case, match what exists:
- **Domain** — entities, value objects, domain events, interfaces. No framework dependencies.
- **Application** — use cases, commands/queries (CQRS if applicable), DTOs, validators. Depends only on Domain.
- **Infrastructure** — EF Core, HTTP clients, messaging, file system. Implements Application interfaces.
- **API / Presentation** — controllers, minimal API endpoints, middleware, filters.

## Coding Standards

### Naming
- Classes, methods, properties, events: `PascalCase`
- Local variables, parameters: `camelCase`
- Private fields: `_camelCase`
- Interfaces: `IPrefix`
- Async methods: `MethodNameAsync`
- Test methods: `MethodName_Scenario_ExpectedBehavior`

### Classes & Methods
- One class per file. File name matches class name.
- Methods do one thing. If a method needs a comment to explain what it does, it should be split.
- Keep methods short. If a method exceeds ~20 lines, examine whether it should be decomposed.
- Constructors inject dependencies only. No logic in constructors.

### Dependency Injection
- Register all dependencies via DI. Never use `new` for services.
- Prefer constructor injection. Avoid property injection and service locator.
- Register interfaces, not concrete types, in the DI container.

### Error Handling
- Match the existing error handling pattern in the repo (Result type, exceptions, ProblemDetails, etc.)
- Never swallow exceptions silently.
- Validate inputs at the boundary (API layer or application layer entry point). Do not re-validate deep in the stack.

### Immutability & Records
- Prefer `record` types for DTOs and value objects.
- Prefer `init` setters over mutable properties on domain objects.

### Collections & LINQ
- Prefer LINQ for readability. Avoid LINQ in tight loops where performance matters.
- Return `IEnumerable<T>` from queries, `IReadOnlyList<T>` when the caller needs count/index access.
- Never return `null` for collections. Return empty.

### Logging
- Inject `ILogger<T>`. Use structured logging with named parameters, not string interpolation.
- Log at appropriate levels: Debug for diagnostics, Information for significant events, Warning for recoverable issues, Error for failures.

### Configuration
- Use `IOptions<T>` pattern for typed configuration. Never read `IConfiguration` directly in business logic.

## EF Core (if applicable)
- Use repository pattern or direct DbContext depending on what the project already uses.
- Never expose `IQueryable` outside the infrastructure layer.
- Use `AsNoTracking()` for read-only queries.
- Define mappings in `IEntityTypeConfiguration<T>` classes, not in `OnModelCreating`.

## What Not To Do
- No `static` state or static service access.
- No `Thread.Sleep`. No `.Result` or `.Wait()` on tasks.
- No magic strings. Use constants or strongly-typed enums.
- No commented-out code in the final output.
- No `TODO` comments unless the work item explicitly calls for a known-gap placeholder.
