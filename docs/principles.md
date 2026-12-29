# Principles

## Make behaviour easy to understand

### Naming

Choose names that give readers the information they need to predict
behaviour.

- Use the vocabulary of the domain. Read each name in the expressions
  where it appears.
- Name a value for what it represents and an operation for what it does.
- Distinguish commands from events. "Cancel order" requests an action.
  "Order cancelled" reports what happened.
- Name a test for the condition it checks and the expected outcome.

"Standard delivery is free on a €45 order" describes a fixed example.
"Standard delivery is free above the threshold" describes a rule. Raising
the threshold from €40 to €50 invalidates the example but leaves the
rule intact. Use the second name for a test that sets the order total
relative to the threshold.

### Control flow

- Build control flow from sequence, selection and iteration.
- Keep each function at one level of abstraction. Make the next step
  clear without requiring the reader to trace other functions.
- Keep side effects out of conditions. Name a complex condition for the
  decision it represents, such as "eligible for a refund".
- Use a default branch only when the same action applies to every
  remaining case.
- Make failure paths as clear as the successful path.

Early returns help when they remove nesting or make preconditions
explicit. A simple `if` and `else` can be clearer when the two branches
represent equally important alternatives.

### Interfaces and contracts

- Define what an operation accepts, what it guarantees and how it can
  fail. Require only the capabilities it uses.
- Give results a predictable structure. A search can return a collection
  regardless of how many matches it finds.
- Make side effects and costly operations explicit in the interface.
  State when an operation modifies its inputs or contacts a service.

### Data and state

- Keep mutable state local to the code that owns it. Prefer immutable
  values when several parts of the system share them.
- Use local mutation when it is simpler than copying. For example,
  append items to a new collection as you build it.
- Distinguish missing, empty, zero and false when they have different
  meanings.

If a missing delivery charge means the price is unknown, defaulting
to zero makes delivery free.

## Make behaviour easy to verify

### Correctness

- Make invalid states difficult to represent.
- Validate external data at system boundaries. Represent validated values
  so that later operations can rely on those checks.
- Describe what prevented the operation from succeeding. Use a distinct
  error type when callers need to handle a failure differently. Provide
  details as structured data so callers can act without parsing messages.
- Handle failures where recovery is possible. Otherwise, let them
  propagate. When translating a failure at a boundary, preserve the
  original cause for diagnosis.

### Dependencies and side effects

- Make dependencies explicit. Pass only the data an operation needs.
- Separate decisions from side effects when doing so makes either
  easier to verify.
- Make the owner of each resource responsible for releasing it on
  success, failure and cancellation.

### Testing

- Assert the outcomes that matter to callers. A change to internal
  steps alone should leave the tests valid.
- Make tests repeatable. Control the clock, random inputs and
  environment when they affect the result.
- Use test doubles at system boundaries when external services make
  tests slow or unpredictable. Check the real integration separately.
- When practical, reproduce a defect with a failing test before fixing it.

Test a price calculation without taking a payment. Check separately
that the payment provider receives the calculated amount.

## Keep changes inexpensive

### Simplicity

- Choose the simplest design that meets current requirements. Defer
  extension points until a concrete need justifies them.
- Check the codebase and standard library before adding a helper or
  dependency. Reuse an existing solution when its contract fits.
- Give each business rule one place to change. Keep independent rules
  separate even when they produce the same result.
- Measure the cost of a suspected performance problem before optimising.
- Remove unused code, configuration and dependencies.

Standard delivery costs €5 and express delivery costs €15. The prices
alone do not tell us whether the rates should change together.

- If the rates are independent, store each separately. Increasing the
  standard rate to €6 leaves the express rate at €15.
- If express delivery always costs €10 more, derive the express rate
  from the standard rate. The same increase makes express delivery €16.

### Decomposition

- Group code that changes for the same reason. Hide decisions likely to
  change behind small, stable interfaces.
- Give each function one purpose. Extract a step when its name lets the
  reader understand the caller without opening the function. Keep
  cohesive logic together even when it exceeds a preferred line count.
- Judge a boundary by the work it saves across all callers. A shorter
  function can leave every caller responsible for the same checks.
- Prefer composition when inheritance would couple otherwise independent
  parts of the system.

A function usually suffices for a single operation. Use a class when
instances have an identity or lifecycle, maintain state or protect an
invariant. For example, an immutable `Quantity` that accepts only positive
whole numbers saves each caller from repeating that check.

## Comparing designs

Treat local rules as defaults. When rules conflict, compare the designs
they suggest against the same requirements. Identify the work each adds
or removes. Give more weight to frequent changes and to mistakes that
would be costly to miss.

A function calculates a discount and saves the invoice. Extracting the
calculation makes it easier to test but introduces another interface.

| Criterion | Calculate inline | Extract a function |
| --- | --- | --- |
| Understanding | The formula is visible where it is used. | The name explains the step. The formula is elsewhere. |
| Verification | Each test exercises the code that saves the invoice. | Tests can check discounts without setting up storage. |
| Cost of change | The formula can use any field already on the invoice. | A new input may require changes to the function and its callers. |

Keep an obvious calculation inline when the caller is easy to test.
Extract it when the cost of setting up storage for each case outweighs
the cost of maintaining a separate interface. Keep a test that checks
the discount on the saved invoice.

Record significant trade-offs and the evidence that would justify
revisiting the decision.

## Working as a team

### Incremental development and feedback

- Deliver small, complete changes that the team can verify independently.
  Keep the main branch releasable.
- Seek feedback while it can still influence the decision. Use tests,
  code review, observations from production and feedback from users.
- Make failures easy to diagnose. Record enough context to trace an
  outcome. Omit secrets and avoid logging entire requests.
- Prefer reversible decisions while requirements are uncertain. Revise
  them when the evidence changes.

### Shared maintenance

- Agree on conventions and use them consistently.
- Use comments to explain constraints and decisions the code cannot
  express. Keep them close to the code they affect and revise them when
  the reasoning changes.
- Share responsibility for critical code. More than one team member
  should be able to change and operate it safely.
- Automate repeated checks and routine releases. Make the effects of a
  release observable and plan how to recover from a failed release.
- Keep a sustainable pace. Account for the recurring cost of workarounds
  and the team's capacity to maintain what it builds.

## Extreme Programming practices

Extreme Programming (XP) combines short feedback cycles with shared
responsibility for the design.

### Test-driven development (TDD)

1. Write an automated test for the new behaviour before implementing it.
   Run the test and confirm that it fails for the expected reason.
2. Write just enough code to make the test pass. Run the test suite.
3. With the tests passing, improve the design without changing observable
   behaviour. Run the tests after each refactoring step.

Tests can detect regressions only in the behaviour they check. Before
refactoring, add any missing tests for behaviour that must stay the same.
These tests should pass against the existing code. Separate refactoring
from changes in behaviour to make failures easier to trace.

### Team practices

- **Pair programming** spreads knowledge of the design.
- **Collective ownership** lets any team member improve any part of the
  system.
- **Continuous integration** combines and verifies changes frequently
  so the team can detect conflicts early.
- **Small releases** give the team feedback from users before it commits
  to further changes.

## Language guides

The [JavaScript and TypeScript](guides/javascript.md) and
[Python](guides/python.md) guides apply these principles to the
conventions of each language.

## Further reading

- Edsger W. Dijkstra, [*Notes on Structured Programming*](https://www.cs.utexas.edu/~EWD/ewd02xx/EWD249.PDF) — a foundational discussion of
  structured programming and reasoning about programs.
- Kent Beck and Cynthia Andres, [*Extreme Programming Explained: Embrace
  Change*](https://www.informit.com/store/extreme-programming-explained-embrace-change-9780321278654),
  2nd edition — an account of XP practices and how teams can adapt them.
- Martin Fowler with Kent Beck, [*Refactoring: Improving the Design of Existing Code*](https://martinfowler.com/books/refactoring.html),
  2nd edition — small changes to the structure of code that preserve
  its behaviour.
- Robert C. Martin, [*Clean Code: A Handbook of Agile Software
  Craftsmanship*](https://www.pearson.com/en-us/subject-catalog/p/clean-code-a-handbook-of-agile-software-craftsmanship-2nd-edition/P200000013239),
  2nd edition — guidance on writing and improving code that people can
  understand and maintain.
- Jack Diederich, [*Stop Writing Classes*](https://us.pycon.org/2012/schedule/presentation/352/),
  PyCon US 2012 — examples of removing unnecessary classes, exceptions, and
  modules.
