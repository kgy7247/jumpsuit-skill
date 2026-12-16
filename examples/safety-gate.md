# Example: the safety gate

Task: "Order the usual groceries."

- **Planner** queues: open store → build cart → checkout.
- **Actor** builds the cart (reversible).
- **Observer** notices a price jump on two items vs last week.
- **Safety monitor** stops the queue at checkout: payment is irreversible,
  and the total changed. It asks the user with the exact diff.
- **Narrator**: "Cart ready, total ₩84,200 (up ₩6,100 from last time —
  eggs and rice). Approve payment?"

Parallel execution makes mistakes faster too. The safety role is what
keeps speed from becoming damage.
