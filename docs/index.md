# The Clean Coder's Playbook

This playbook teaches developers how to design software that others can
maintain. Use it to evaluate designs, review changes and agree on team
conventions.

## Goals

- **Easy to understand.** A developer new to the code can follow its
  logic without tracing the entire system.
- **Easy to verify.** The team can check that a change has the intended
  effect and preserves other required behaviour.
- **Inexpensive to change.** The team can adapt the software to a new
  requirement without reworking unrelated parts of the system.

## Foundations

- **Structured programming** makes control flow explicit so developers
  can reason about a program one part at a time.
- **Extreme Programming (XP)** uses frequent feedback to check assumptions
  and adapt the design in small steps.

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
