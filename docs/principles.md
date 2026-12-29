# Principles

Your colleague opens the checkout tests and finds these two names.

- "Standard delivery is free above the threshold"
- "Express delivery costs €15 on a €45 order"

When the threshold for free standard delivery goes back up from €40 to
€50, which test should fail?

The first one?

How do you know?

You wrote the test. You remember using a €45 order.

Suppose you'd used a €55 order in the first test instead. Would you
still expect it to fail?

Could you have given it exactly the same name?

That's what bothers me about "Standard delivery is free above the
threshold". With the threshold at €40, the name fits either order.
Raise it to €50 and the test fails for €45 but passes for €55.

I'd call it "Standard delivery is free on a €45 order". Now your
colleague can predict the failure without opening the test.

When you name a test, a function or a variable, think about the
decisions someone will make on the strength of that name. What do
they need to know to make those decisions?

Look again at the names you chose. How much of our conversation would
your colleague need to hear before they could tell you which test
should fail?


## Simplicity

Let's go back to the day the shop opened. The shop charges €5 for
standard delivery, however much you spend. That's the only option.

```python
def shipping_cost() -> Money:
    return Money("5.00")
```

The shop now wants to offer express delivery for €15. Standard
delivery still costs €5.

Stop here and write your version of `shipping_cost`. What would you
pass to it?

Would you have written the same code if express delivery also cost €5?

You'd still have to tell the warehouse which delivery method the
customer chose. Would you have to tell `shipping_cost`?

I'd leave the function alone. It's only when the two prices differ
that `shipping_cost` needs to know which method the customer chose.

Here's my version for €5 standard delivery and €15 express delivery.

```python
def shipping_cost(method: DeliveryMethod) -> Money:
    match method:
        case DeliveryMethod.STANDARD:
            return Money("5.00")
        case DeliveryMethod.EXPRESS:
            return Money("15.00")
        case _:
            raise ValueError(f"Unknown delivery method: {method}")


assert shipping_cost(DeliveryMethod.STANDARD) == Money("5.00")
assert shipping_cost(DeliveryMethod.EXPRESS) == Money("15.00")
```

Why bother with that last case? Suppose a colleague adds free
collection from the shop and forgets to change `shipping_cost`.
If I'd written "€15 for express, €5 for everything else", we'd
charge you €5 to come and collect your own order. I'd sooner raise
an error for a method we don't know how to price.

Now bring back the €50 threshold for free standard delivery. Try
the €45 and €55 orders again. For the first time, knowing that both
customers chose standard delivery won't tell you what to charge.

I'd pass in the order total and use it only in the standard case.

Could you tell from your code that express delivery still costs €15
without reading how you calculate the standard charge?


## Control Flow

- Build control flow from sequence, selection, and iteration.
- Keep control flow explicit and locally understandable.
- Prefer early returns when they reduce nesting and make preconditions clear.
- Avoid unstructured jumps, hidden execution, and unnecessary recursion.
- Keep each unit at one consistent level of abstraction.
- Make exceptional paths as deliberate and understandable as successful paths.

A reader should be able to follow the execution of a unit without reconstructing
the whole system in their head.

For example, guard clauses can make preconditions explicit and keep the main
path visible:

```ts
// Harder to follow
function submit(order: Order): Receipt {
  if (!order.isEmpty) {
    if (order.customer.canPurchase) {
      return createReceipt(collectPayment(order));
    }
    throw new PurchaseNotAllowed();
  }
  throw new EmptyOrder();
}

// Main path remains visible
function submit(order: Order): Receipt {
  if (order.isEmpty) {
    throw new EmptyOrder();
  }

  if (!order.customer.canPurchase) {
    throw new PurchaseNotAllowed();
  }

  const payment = collectPayment(order);
  return createReceipt(payment);
}
```


## Decomposition

- Divide systems into cohesive modules with explicit responsibilities.
- Let each function perform one conceptual operation.
- Hide implementation details behind small, stable interfaces.
- Prefer composition over deep inheritance and shared mutable state.
- Keep dependencies visible and directed.
- Introduce abstractions after understanding the concrete cases they represent.

Decomposition should reduce the amount of context needed to understand a
change. A boundary that merely moves complexity elsewhere is not an
improvement.

Keep dependencies visible by passing capabilities into the operation that uses
them:

```ts
type Charge = (amount: Money) => Promise<Payment>;

async function checkout(
  order: Order,
  charge: Charge,
): Promise<Receipt> {
  const payment = await charge(order.total);
  return Receipt.for(order, payment);
}

const receipt = await checkout(order, stripeGateway.charge);
```

The domain operation does not need to know which payment provider performs the
charge, and a test can supply the same capability without infrastructure.


## Stop Writing Classes

If an object is created only to call one method and is then discarded, use a
function instead. A class with two methods, one of them the constructor, is a
strong signal that the class adds ceremony without providing useful state or
behaviour.

```ts
// Unnecessary lifecycle and indirection
class ReceiptFormatter {
  constructor(private readonly currency: Currency) {}

  format(receipt: Receipt): string {
    return `${receipt.total.toString()} ${this.currency.code}`;
  }
}

const output = new ReceiptFormatter(currency).format(receipt);

// The operation is the abstraction
function formatReceipt(receipt: Receipt, currency: Currency): string {
  return `${receipt.total.toString()} ${currency.code}`;
}

const output = formatReceipt(receipt, currency);
```

Before introducing a class, ask whether the language already provides the data
structure you need. A thin wrapper around a map, list, tuple, or record is not a
domain model unless it adds meaningful invariants or behaviour. Prefer the
built-in representation until the domain demands more.

Apply the same pressure to the structure surrounding a class:

- Keep namespaces shallow. They prevent name collisions; they should not encode
  an elaborate taxonomy.
- Do not create a module merely to hold one class or one exception.
- Introduce a custom exception only when callers can handle the failure more
  meaningfully than they could with an existing error type.
- Judge an API by the code required to use it. Layers that only forward a call
  or rename a value are costs, not abstractions.

Use a class when instances have a meaningful identity or lifecycle, preserve
state across operations, or protect invariants by keeping related behaviour and
data together. Do not introduce one merely to give a single operation a noun.


## Correctness

- Express contracts and invariants through types, interfaces, validation, and
  tests.
- Validate data at system boundaries.
- Handle errors explicitly; never silently discard meaningful failures.
- Keep side effects visible, contained, and observable.
- Test observable behaviour rather than implementation details.
- Add a reproducible test for every defect when practical.
- Make invalid states difficult to represent.

Correctness is not established by tests alone. It comes from clear contracts,
sound design, executable checks, and production evidence working together.

Keep validation and side effects at visible boundaries so the domain operation
can work with trusted values:

```python
def handle_checkout(payload: object) -> Receipt:
    request = CheckoutRequest.parse(payload)
    order = repository.get(request.order_id)

    receipt = checkout(order)
    repository.save(order)

    return receipt
```

Use domain types to validate values once and make invalid states difficult to
pass deeper into the system:

```ts
class Quantity {
  private constructor(readonly value: number) {}

  static from(value: number): Quantity {
    if (!Number.isInteger(value) || value <= 0) {
      throw new InvalidQuantity(value);
    }

    return new Quantity(value);
  }
}
```

Separate decisions from effects when doing so makes the behaviour easier to
verify:

```python
def decide_discount(order: Order) -> Discount:
    if order.total >= MONEY_100:
        return Discount.percent(10)

    return Discount.none()


def complete_order(order: Order, repository: OrderRepository) -> None:
    discount = decide_discount(order)
    order.apply(discount)
    repository.save(order)
```

Test the observable contract rather than the private steps used to implement
it:

```ts
it("rejects checkout when the order is empty", async () => {
  const order = Order.empty();

  await expect(checkout(order, charge))
    .rejects.toBeInstanceOf(EmptyOrder);

  expect(charge).not.toHaveBeenCalled();
});
```


## Incremental Development

- Work in small, complete, verifiable changes.
- Keep the main branch working and releasable throughout development.
- Integrate frequently.
- Refactor continuously while tests protect existing behaviour.
- Separate behavioural changes from structural changes when that improves
  reviewability.
- Prefer reversible decisions when uncertainty is high.
- Deliver the smallest useful slice and learn from it.

Small steps reduce risk, shorten feedback loops, and make mistakes easier to
locate and reverse.

A useful increment crosses the layers it needs to deliver verified behaviour;
it is not merely one unfinished architectural layer:

```text
Change 1: calculate the order total and test it
Change 2: expose the total through the checkout endpoint
Change 3: collect payment and record the outcome
Change 4: add production telemetry and failure handling
```


## Feedback

- Obtain feedback from tests, users, production telemetry, and teammates.
- Shorten the time between making a decision and learning whether it was
  correct.
- Treat code review as collaborative design, not merely approval.
- Prefer running software and measured outcomes over assumptions.
- Revise decisions when new evidence appears.
- Make failures fast, visible, and informative.

Feedback is valuable only when it can influence the work. Automate it where
possible and keep it close to the decision it evaluates.

Prefer structured, actionable telemetry over messages that lose the context of
an operation:

```python
logger.info(
    "checkout_completed",
    extra={
        "order_id": str(order.id),
        "payment_id": str(receipt.payment_id),
        "total": str(order.total),
    },
)
```

Record enough context to investigate behaviour, but do not log secrets or full
request payloads by default.


## Collective Maintainability

- Write code for the next reader.
- Follow shared conventions consistently.
- Use the language of the domain.
- Keep documentation close to the decisions it explains.
- Ensure important areas are understood by more than one person.
- Improve code whenever you work in it without expanding changes recklessly.
- Treat the codebase as a shared responsibility.

Maintainability is a property of both software and team practice. Code that
only one person can safely change is an operational risk.


## Sustainable Engineering

- Maintain a pace that preserves judgement and quality.
- Automate repetitive verification and delivery.
- Make releases routine, reversible, and observable.
- Address technical debt deliberately instead of allowing it to accumulate
  invisibly.
- Do not trade long-term system health for unexamined short-term speed.
- Keep operational responsibilities proportional to the team's capacity.

Sustainable work is not slower work. It avoids the recurring cost of exhaustion,
fragile systems, emergency releases, and preventable rework.


## Core eXtreme Programming Practices

The principles above are reinforced by a set of practical habits:

- **Test-first development:** clarify expected behaviour before or alongside
  implementation.
- **Continuous integration:** combine and verify changes frequently.
- **Refactoring:** improve the design without changing observable behaviour.
- **Simple design:** build what is needed now and keep the design open to
  evidence.
- **Pairing and collaboration:** solve difficult problems with more than one
  perspective.
- **Collective ownership:** allow any qualified team member to improve any part
  of the system.
- **Small releases:** deliver useful increments and learn from real use.
- **Sustainable pace:** preserve the team's ability to make sound decisions.

These practices support one another. Tests enable refactoring, small changes
enable frequent integration, and frequent feedback keeps simple designs honest.


## Applying the Playbook

When rules appear to conflict, ask:

1. Which choice makes the behaviour easiest to understand?
2. Which choice makes correctness easiest to verify?
3. Which choice is least expensive to change?
4. What evidence supports the additional complexity?
5. Can the decision be postponed until more is known?
6. Are inputs validated at the system boundary?
7. Are side effects and dependencies visible?
8. Does the change include verification proportionate to its risk?
9. Is each new abstraction supported by concrete cases?
10. Can another team member safely understand, operate, and change it?

Choose deliberately, document consequential trade-offs, and revise the decision
when the context changes.


## Language-specific Guidance

- [JavaScript and TypeScript](guides/javascript.md) - types, naming, errors,
  asynchronous work, modules, state, and testing.
- [Python](guides/python.md) - typing, naming, exceptions, control flow,
  packages, state, and testing.


## Foundations and Further Reading

These works offer useful context for the principles in this playbook. They
cover structured programming, evolutionary design, and the craft of changing
and reading code; the summaries here do not replace the original material.

- Edsger W. Dijkstra, [*Notes on Structured Programming*](https://www.cs.utexas.edu/~EWD/ewd02xx/EWD249.PDF) — a foundational discussion of
  structured programming and reasoning about programs.
- Kent Beck and Cynthia Andres, [*eXtreme Programming Explained: Embrace
  Change*](https://www.informit.com/store/extreme-programming-explained-embrace-change-9780321278654),
  2nd edition — an account of XP practices and how teams can adapt them.
- Martin Fowler, [*Refactoring: Improving the Design of Existing Code*](https://martinfowler.com/books/refactoring.html),
  2nd edition — a practical guide to improving code through small,
  behavior-preserving transformations.
- Robert C. Martin, [*Clean Code: A Handbook of Agile Software
  Craftsmanship*](https://www.pearson.com/en-us/subject-catalog/p/clean-code-a-handbook-of-agile-software-craftsmanship-2nd-edition/P200000013239),
  2nd edition — guidance on writing and improving code that people can
  understand and maintain.
- Jack Diederich, [*Stop Writing Classes*](https://us.pycon.org/2012/schedule/presentation/352/),
  PyCon US 2012 — examples of removing unnecessary classes, exceptions, and
  modules.
