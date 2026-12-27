# The Clean Coder's Playbook

_Software should be easy to understand, easy to verify, and inexpensive to
change._

You're asked to lower the threshold for free standard delivery from €50 to
€40. You've never worked on the checkout before, but you soon find the
line, make the change and try a €45 order. Standard delivery is free.

What does express delivery cost now?

It should still cost €15. All the tests pass. You look for one that
checks the express charge on orders above the threshold. There isn't one.

Changing one line took a minute. You spend the rest of the morning
tracing the calculation to make sure the new threshold applies only
to standard delivery.

> "Design and programming are human activities; forget that and all is lost."
>
> — Bjarne Stroustrup, [*Overload*, February 2021, p. 10](https://www.stroustrup.com/invisible.pdf#page=4)

When I say *easy to understand*, I mean easy for you, on your first
morning with the checkout code. I can assume you know how to write a
program. I can't assume you know how this one works.

## What would make this change easier?

Imagine you open the function that calculates the delivery charge.
The first thing it does is check whether the customer chose express
delivery. If so, it returns €15.

How much further do you need to read?

That's one way structured programming helps. You can see that an express
order never reaches the line you're about to change.

How do you get there from the code you inherited? Let's try two
practices from Extreme Programming (XP).

Go back to the start of the morning, while the threshold is still €50.
Write a test that checks the €15 express charge on your €45 order.
Once it passes, refactor the calculation to put the express check first.
Take small steps and run the tests after each one.

Now write a test for free standard delivery on the same order. Watch it
fail. Lower the threshold to €40 and run the tests again. This time
both should pass.

Should every function return as early as possible?

Suppose the original function had a simple `if` and `else`. One branch
set the express charge to €15. The other calculated the standard charge.
The next line returned the result. You could already see that changing
the threshold wouldn't affect express delivery.

Would you ask a colleague to rewrite it?

That's how I'd like you to read this book. When you come across a rule,
ask what problem it solves. Do you have that problem in the code in
front of you?

## Where should you start?

Start with [Principles](principles.md). In "Simplicity", the shop
charges a flat rate for delivery. Read the first version of
`shipping_cost` and stop there. How would you add the €15 express option?

Then try the eighth exercise in
[Object Calisthenics](practices/object-calisthenics-summary.md#8-do-not-use-classes-with-more-than-two-instance-variables).
You're allowed at most two fields per class. You move the street, city
and postcode out of `Customer` and into `Address`. Now `Address` breaks
the rule. Would you split it again?

When do you need an address in the first place? Open
`shippingCost` in the [JavaScript and TypeScript guide](guides/javascript.md#control-flow)
or `shipping_cost` in the [Python guide](guides/python.md#control-flow).
Swap the first two checks.

Can you still order this book as a download without giving an address?

Before you turn to [Principles](principles.md), name the two tests you
wrote for the €45 order.

Now suppose a colleague has to put the threshold back up to €50.
You and I have just talked through what happens to each delivery charge.
Your colleague missed that conversation.

Could they tell from the names alone which test should fail and why?
