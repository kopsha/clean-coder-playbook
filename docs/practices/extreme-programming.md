# Extreme Programming

Extreme Programming (XP) combines short feedback cycles with shared
responsibility for the design.

## Test-driven development (TDD)

1. Write an automated test for the new behaviour before implementing it.
   Run the test and confirm that it fails for the expected reason.
2. Write just enough code to make the test pass. Run the test suite.
3. With the tests passing, improve the design without changing observable
   behaviour. Run the tests after each refactoring step.

Repeat the cycle for each change in behaviour. Before refactoring
existing code, [check which behaviour the tests cover](../principles.md#testing).

## Team practices

- **Pair programming** spreads knowledge of the design.
- **Collective ownership** lets any team member improve any part of the
  system.
- **Continuous integration** combines and verifies changes frequently
  so the team can detect conflicts early.
- **Small releases** give the team feedback from users before it commits
  to further changes.
