# Models, harnesses and agents

Operating standard for distinguishing the model, the harness, the tools and the control loop before automating marketing or site operations.

## Three separate layers

An AI workflow is not one black box. It has three distinct layers that fail in different ways and can be upgraded independently:

- **The model** predicts text, code or structured tool calls from the context window it is given. It has no persistent memory, no filesystem access and no authority on its own.
- **The harness** wraps the model: it loads system instructions, manages conversation history and context budgets, exposes tools, enforces permissions and sandboxes, and runs checks before or after actions.
- **The agent loop** lets the model inspect state, call a tool, read the tool's output, and take the next step until a stop condition or human gate is reached.

Upgrading the model without fixing a sloppy harness (missing context, vague tool contracts, or no verification checks) rarely fixes unreliable output.

## Choosing model tier by task risk

Use a tiered model policy rather than sending every task to the largest or cheapest model:

- Fast, low-cost tiers fit bounded classification, extraction, formatting, and high-volume mechanical transforms where outputs are checked programmatically.
- Frontier reasoning tiers fit architecture choices, ambiguous research synthesis, multi-file debugging, and editorial review where judgment errors are expensive.
- Never let a cheaper tier silently skip verification or override safety boundaries set in the harness.

## Tool boundaries and context discipline

Give each agent the narrowest toolset and context required for its job:

- Separate read-only research roles from write-and-deploy roles so exploration cannot accidentally mutate live files or production state.
- Keep durable rules, schemas and grounding files on disk where the harness loads them deterministically, instead of repeating long instructions in chat.
- Bound every agent loop with explicit stop rules: maximum retries, budget caps, and mandatory escalation when a check fails twice or evidence conflicts.
