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

Your colleague still has to work out whether €45 qualifies for free
delivery. You've saved them a trip into the test to find the amount.

That's a small example of what I mean by *simplicity*. Some of the
work comes with the problem. We create the rest by the way we
write the program.

When someone tells you a design is simpler, ask them to show you
what you no longer have to do. Then check who, if anyone, has to
do it instead.


## Simplicity

Let's go back to the day the shop opened. Delivery costs €5, however
much you spend.

```python
def shipping_cost() -> Money:
    return Money("5.00")
```

The shop wants to offer express delivery for €15 and keep standard
delivery at €5. Stop here and write your version of `shipping_cost`.

Here's mine.

```python
STANDARD_RATE = Money("5.00")
EXPRESS_RATE = Money("15.00")


def shipping_cost(method: DeliveryMethod) -> Money:
    match method:
        case DeliveryMethod.STANDARD:
            return STANDARD_RATE
        case DeliveryMethod.EXPRESS:
            return EXPRESS_RATE
        case _:
            raise ValueError(f"Unknown delivery method: {method}")


assert shipping_cost(DeliveryMethod.STANDARD) == Money("5.00")
assert shipping_cost(DeliveryMethod.EXPRESS) == Money("15.00")
```

I've assumed those are the only two methods we know how to price.
If we get a third, I'd sooner raise an error than guess what to charge.

Suppose your colleague wrote one line differently.

```python
EXPRESS_RATE = STANDARD_RATE + Money("10.00")
```

Both tests pass. Which version is simpler?

Change `STANDARD_RATE` to €6 in each version. Which tests fail?

The standard delivery test fails in both. In your colleague's version
the express test fails too. Express delivery now costs €16.

To keep express delivery at €15 in that version, you'd have to change
the €10 to €9 as well. Try explaining that second edit to the person
who asked you to change one price.

Now suppose the shop had said, "Express delivery always costs €10
more than standard delivery."

I'd take your colleague's version. In mine, every time you changed
the standard rate you'd have to remember to change the express rate
as well. In theirs, you can read the rule straight off the page.

The two prices tell you what to charge today. They don't tell you
whether the prices have to change together. That's a question for
the shop.

### What can you leave out?

- **Build what you need today.** Before you design a plug-in system,
  find out who needs to extend the program without changing it.
- **Make the rule obvious.** `3 * STANDARD_RATE` also gives you €15
  when the standard rate is €5. Which of the shop's rules does it
  express?
- **Remove duplication when it represents one decision.** If the
  basket and the checkout both calculate the same delivery charge,
  give that calculation one home.
- **Keep independent decisions separate.** If gift wrapping also
  costs €5, let it have a price of its own.
- **Measure before you optimise.** A cache may save you a trip to
  the database. Is that trip slowing you down enough to justify
  working out when to throw the cached result away?
- **Delete what you no longer use.** When you remove a feature,
  look for the code, configuration and dependencies that only it
  needed. Every switch you leave behind gives the next programmer
  another case to consider.

Sometimes the simplest change adds code. Think of the test you
wrote for express delivery in the introduction. How much of that
morning would it have saved you?


## Control Flow

- Build control flow from sequence, selection, and iteration.
- Keep control flow explicit and locally understandable.
- Prefer early returns when they reduce nesting and make preconditions clear.
- Avoid unstructured jumps, hidden execution, and unnecessary recursion.
- Keep each unit at one consistent level of abstraction.
- Make exceptional paths as deliberate and understandable as successful paths.

Suppose you're about to change the call to `collectPayment`. What do
you know about the order by the time you get there? Try answering
that question in each version of `submit` below.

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

In both versions the order has at least one item and the customer
can buy it. In the first you establish that by working your way out
through two enclosing `if` statements. In the second you can read
down the page and rule out each failure as you go.

If you could already do that with the original code, I'd leave it alone.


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

We've given the caller another argument to supply. What did we get
in return? To check how much `checkout` charges, a test can pass in
an asynchronous function that records the amount and returns a payment.
You can write that test without knowing how to log in to the payment
provider or how to undo a charge.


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
data together. When you're tempted to remove one, ask what its callers
would have to do for themselves.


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

Take away `ReceiptFormatter` and you can still format a receipt in
one call. Take away `Quantity` and pass numbers around instead. Where
would you check that you weren't about to dispatch half a book?
How many callers would need to know about that check?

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

Suppose you move the express check and lower the threshold in the
same edit. The express test fails. Which change broke it?

Run the test after moving the check, while the threshold is still
€50. If it fails, you can rule out the change to the threshold.
That's one reason to separate a refactoring from a change in behaviour.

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

Before you record an event, ask what decision it will help you make.
A customer gives you a payment reference and asks whether the order
went through. What would you like to have recorded when checkout
completed?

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

With both references in the same record, you can look up the order
without piecing together a sequence of events from their timestamps.
If you can't find the event, can you conclude that the payment failed?
Would you ask the customer to pay again?

Record enough context to investigate the outcome. Keep secrets and
full checkout requests out of the log.


## Collective Maintainability

- Write code for the next reader.
- Follow shared conventions consistently.
- Use the language of the domain.
- Keep documentation close to the decisions it explains.
- Ensure important areas are understood by more than one person.
- Improve code whenever you work in it without expanding changes recklessly.
- Treat the codebase as a shared responsibility.

Imagine your colleague is reviewing the change from €5 to €6. They
find a test that expects express delivery to cost €15. Where can they
find out whether that price was meant to stay fixed?

Once you've settled that with the shop, put the answer where the
next person will look. If the prices are independent, I'd explain
in the review why I changed one test and left the other alone.
Then I'd put the two rates side by side in the code, each with a
price of its own.


## Sustainable Engineering

- Maintain a pace that preserves judgement and quality.
- Automate repetitive verification and delivery.
- Make releases routine, reversible, and observable.
- Address technical debt deliberately instead of allowing it to accumulate
  invisibly.
- Do not trade long-term system health for unexamined short-term speed.
- Keep operational responsibilities proportional to the team's capacity.

I might try a €45 order by hand to settle a question about the
checkout. Would I ask everyone who releases it to remember which
order to try, which delivery methods to select and what to expect?

Those two tests from the introduction give us a way to repeat the
check. We pay for that convenience every time we have to update the
tests. How often do we expect to repeat the check? How often do we
expect the rule to change?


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

Pick a change you've just made. Show a colleague the old code and
the new code. Tell them what they can now do more easily. Be specific.

> "Before, to find out which test would fail, you had to open it and
> look up the order total. Now you can tell from the name."

Try it from the caller's point of view as well. If you made one
function simpler by giving its callers more work, was it worth it?

When rules appear to conflict, ask yourself these questions.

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

Finally, what would make you change your mind? For the two delivery
rates, all it took was one sentence from the shop.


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
