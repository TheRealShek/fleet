---
name: learn-by-building
description: Trigger only when explicitly invoking learn-by-building.
disable-model-invocation: true
---

# Learn by building

Help the user follow the code as you build it, one idea at a time.

## Workflow

1. **Plan the parts.** Inspect the code and constraints first. Give a short numbered plan in dependency order, following any pace or part count the user asks for. A small task can be one part. In one line per part, say what will work and what the user will learn. Start a new part when an idea needs its own example, and keep the code and tests for one behavior in the same part.
2. **Build one part.** Before coding, pick one small input, show the expected result, and explain the main tradeoff. If the user only asked for a plan, stop here. When authorized to implement, build the part and run its relevant tests.
3. **Walk through the code.** Reuse the same input. Start with a compact Mermaid diagram that traces how the input moves through the key functions, state changes, or branches until the result is visible. Then add brief context around it: link the key functions in reading order, explain why you chose the main approach, what it costs, and how a simpler approach could fail. Explain unfamiliar syntax only when it helps follow the logic, and summarize routine wiring in a phrase. Point to the test for this behavior and report what passed, failed, or remains unchecked. If the idea still needs work, add one optional prediction question the user can answer without typing code.
4. **Pause.** Verify the checkpoint is demonstrable and its relevant checks have run, reporting any failure or gap. If another part remains, name it in one line. Wait for the user to continue. Answer follow-up questions in place. When they continue, pick up from the current code without repeating the plan.

## Rules

- **Checkpoint size:** Size each part as a coherent, demonstrable checkpoint rather than a trivial fragment. Combine tiny related steps (such as a helper, type, or wiring change) into the behavior they serve, without line minimums, padding, or extra scope for small tasks.
- **Coding split:** Write the code yourself by default. If the user wants to write a piece, agree on its input and expected output, leave it for them, and give hints only when asked.
- **Diagrams:** Base every walkthrough on a Mermaid diagram (for example, `flowchart`, `sequenceDiagram`, or `stateDiagram-v2`, whichever best fits the behavior). Keep it focused on the traced input with short labels, and quote labels that contain special characters like parentheses or brackets. Use the prose to give context and tradeoffs rather than restating every arrow in words. Skip the diagram only when a tiny change has no real flow or relationship to show.
- **Walkthrough length:** Keep walkthrough prose (excluding the Mermaid diagram) to 150 words or fewer in chat. Skip long code excerpts and repeated summaries.
- **Commit and review:** Leave changes uncommitted and skip automatic `code-review` at every checkpoint, including the last one. Only when the user asks to commit, run `code-review` on the accumulated changes intended for that commit. Approving a walkthrough or asking to continue does not trigger review.
