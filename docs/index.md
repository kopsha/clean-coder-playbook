# The Clean Coder's Playbook

_Software should be easy to understand, easy to verify, and inexpensive to
change._

- A developer new to the code can follow its logic without tracing the
  entire system.
- The team can check that a change has the intended effect and preserves
  other required behaviour.
- The team can meet a new requirement without reworking unrelated parts
  of the system.

## Foundations

- **Structured programming** makes control flow explicit so developers
  can reason about a program one part at a time.
- **[Extreme Programming (XP)](practices/extreme-programming.md)** uses
  frequent feedback to guide design.
  In test-driven development (TDD), developers specify the desired
  behaviour in a failing test before implementing it.
- **The Zen of Python** favours simple, explicit code that is easy to read.

## How to use the playbook

- Compare designs using the criteria in [Principles](principles.md).
- Work through [Object Calisthenics](practices/object-calisthenics-summary.md)
  to see how strict rules expose problems in object-oriented design.
- Consult the [JavaScript and TypeScript](guides/javascript.md) and
  [Python](guides/python.md) guides for conventions and examples that
  apply the principles in each language.

The same principle can lead to different practices across teams and
languages. Adopt a rule when it solves a problem in your code. Reconsider
it when the costs outweigh the benefits.
