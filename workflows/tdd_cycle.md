# Workflow: TDD Cycle

## Objective
Write tests before implementation. Every behavior must be specified by a test before the code that satisfies it is written.

## The Cycle: Red → Green → Refactor

### RED — Write the Failing Test First
1. Write a test that describes the behavior you are about to implement.
2. The test must fail because the implementation does not exist yet.
3. The test must be specific: one behavior, one assertion (or a focused group of assertions for a single scenario).
4. Name the test: `MethodName_Scenario_ExpectedBehavior`

Do not write any production code until at least one failing test exists.

### GREEN — Write the Minimum Code to Pass
1. Write the simplest code that makes the test pass.
2. Do not over-engineer at this stage. The goal is green, not perfect.
3. Run the test. Confirm it passes.
4. Confirm existing tests still pass (no regressions).

### REFACTOR — Clean Up Without Breaking
1. Improve the code: naming, duplication, structure, clarity.
2. Apply DRY, KISS, SOLID, and SoC to the implementation.
3. Run all tests after every change. If anything goes red, fix it before continuing.
4. The external behavior must remain identical. Refactor is internal only.

Repeat the cycle for each behavior.

## Test Structure

### Unit Tests
- Test one class in isolation.
- Mock or stub all external dependencies (use the repo's existing mocking library: Moq, NSubstitute, etc.)
- Arrange / Act / Assert structure. Each section separated by a blank line.
- No logic in tests. Tests are specifications, not programs.

```csharp
// Example structure
[Fact]
public async Task ProcessOrder_WhenInventoryIsAvailable_ReturnsSuccess()
{
    // Arrange
    var inventory = Substitute.For<IInventoryService>();
    inventory.IsAvailableAsync(Arg.Any<int>(), Arg.Any<CancellationToken>())
             .Returns(true);
    var sut = new OrderProcessor(inventory);

    // Act
    var result = await sut.ProcessAsync(new Order { ProductId = 1, Quantity = 2 });

    // Assert
    result.IsSuccess.Should().BeTrue();
}
```

### Integration Tests
- Test behavior across real boundaries (database, HTTP, message bus).
- Use test containers or in-memory equivalents where practical.
- Isolate from production systems. Never run against live data.

## Coverage Expectations
Every piece of new production code must have corresponding tests covering:
- The happy path
- All named edge cases from the triage acceptance criteria
- All failure paths (invalid input, dependency failures, boundary conditions)

Missing coverage is not acceptable in the final output. If a behavior cannot be tested, explain why in the self-review.
