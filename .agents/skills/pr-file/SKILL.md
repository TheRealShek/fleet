---
name: pr-file
description: Trigger when opening, drafting, or updating a pull request.
---

# PR Filing

## Prepare

1. Read the repository instructions and contribution guide.
2. Identify the actual base branch and inspect the complete diff for unintended changes or sensitive data.
3. Check for an existing PR for the branch. Update or report it instead of creating a duplicate.
4. Read each issue before linking it and confirm how the change relates to it.
5. Run the relevant tests and record the results.
6. Apply `code-review`'s trigger and reuse rules to the proposed PR diff, using the actual base branch.
7. Address valid findings and rerun relevant tests before opening the PR. If a fix is not authorized, stop and report the finding instead.

Follow the global Git rules for local commits and publishing. Keep code changes within the authorized scope.

## UI screenshots

Include before and after screenshots only when the PR makes a noticeable visual change, such as layout, styling, text, or a visible interaction state. Apply this rule even when using a PR template. Changes to UI code alone do not require screenshots. For behavior-only changes with no visible difference, report the relevant interaction checks instead.

Choose a state that shows the change. Capture the actual base and changed UI with the same viewport, data, and interaction steps, without changing the user's focus or overwriting their work. For a focus change, for example, show the affected control after the same keyboard steps in both versions. Inspect both captures for stale frames, loading overlays, or unrelated differences that obscure the comparison. Omit pairs that show no relevant difference. If a required comparison cannot be captured reliably or uploaded, report the blocker without substituting unrelated images.

When a visual change is small or easy to miss, add a thin, high-contrast outline box around the affected area in both screenshots. Mark corresponding areas with the same box style and enough padding to keep borders, text, and focus outlines visible. Keep enough surrounding UI to show where the change is. Preserve the original captures and annotate copies without altering the UI pixels inside the boxes. Identify the boxes as annotations in the caption, and inspect the annotated images at the size shown in the PR body to confirm the change remains visible.

Stack each pair vertically, with Before above After. Give each image its own label and paragraph. Use descriptive alt text and image URLs reviewers can access. Verify both images render in the PR description.

Before each pair, name the screen and state, give any steps needed to reach it, and tell the reviewer exactly what to inspect and what changed. A generic label such as "native picker" is insufficient. Do not claim screenshots prove keyboard routing, timing, or other behavior they cannot show.

Use this layout, replacing the placeholders with observed details and accessible image URLs:

```markdown
Process picker, after pressing Tab: compare the Scan button's focus outline.

**Before**

![Scan button before the focus change](BEFORE_IMAGE_URL)

**After**

![Scan button after the focus change](AFTER_IMAGE_URL)
```

For Hyprland windows, use `grim -T <identifier> <output.png>`. Get the identifier from the Wayland foreign-toplevel list, not the `hyprctl` window address. This also works on inactive workspaces.

## High-level change diagrams

For behavior changes involving interacting components or state transitions, include one high-level Before/After Mermaid comparison by default. Show the affected components, their relationships, and the changed behavior or outcome. Omit the comparison only when it adds no useful understanding beyond the prose. Use function names only when they help explain the change, and verify them against the base and final code. Changes spanning multiple functions alone do not require diagrams.

Combine related changes into that single comparison pair. Add another pair only when it explains a distinct, important relationship that the first pair and short prose cannot explain clearly. Do not create a pair for every fix or function.

Before each diagram or comparison pair, name the scenario and explain what the reviewer should look at. For a pair, also give each diagram a short caption describing the old or new behavior. Stack the labeled Before and After diagrams vertically in separate fenced `mermaid` blocks. After the complete pair, add a Markdown horizontal rule (`---`) on its own line, with a blank line above and below. Keep the pair together without a separator between its diagrams.

Use both width and height when the relationships benefit from it. Arrange stages across the page and branches or related components vertically, using subgraphs and direction settings where useful. Avoid long single-row or single-column chains. Choose the layout around the relationships without adding artificial branches or forcing a grid. Check that labels remain readable at PR-body width and that arrows are easy to follow.

Omit unchanged internals and repeated prose. Do not invent calls or imply that a diagram proves runtime behavior. Pure renames, formatting, and documentation changes do not need diagrams.

## Write

Write so a reviewer can tell what changed, why it matters, and how risky or urgent it is in 30 seconds without reading the diff. Use the repo's PR template if it has one. Otherwise, use the title and body format below.

Write the title as `<type>(<scope>): <outcome>`, for example `feat(analytics): report connected client platforms` or `fix(web): closing a maximized diff no longer reopens it maximized`. Use types like `feat`, `fix`, `perf`, `docs`, `test`, `refactor`, `ci`, `build`, `chore`, or `revert`. Prefer the package or module name as the scope, and state the user-facing or system outcome (imperative or plain-language behavioral phrasing) instead of internal code mechanics. Put issue links in the body (`Fixes #123`), not in the title.

Include these sections in order. Always use the exact `##` heading for every section you include, never merge two sections under one heading or rename them, and skip any optional item that does not apply instead of making things up:

1. `## Breaking changes` **(Optional):** Put breaking changes and migration steps first if there are any. Otherwise skip this.
2. `## Motivation and impact` **(Required):** State what is broken or missing, who or what it hits, and why this change matters in one short paragraph.
3. `## What changed` **(Required):** Describe what changed and how the system behaves now in one short paragraph or at most five bullets. When adding a rule, filter, or security boundary, include one tiny concrete example showing what passes and what is rejected.
4. `## Validation and results` **(Required):** List what ran and what passed or failed in at most three bullets, including independent code review if one ran. For bug fixes, include the failing repro or test output before the fix alongside the passing result, and note anything not verified or skipped. If nothing ran, write `Not run` and say why.
5. `## Tradeoffs and risk` **(Optional):** Note material limits, tradeoffs, review risks, or rollback steps only when they affect review or use. Otherwise skip this.
6. **Issue link (Optional):** Add a standalone verified issue line when one applies: use `Fixes #123` or `Closes #123` only when the PR fully resolves the issue and targets the default branch, and use `Part of #123` or `Related to #123` for partial, follow-up, or non-default-branch work. Never guess an issue number, and skip this when no issue applies.
7. `> [!NOTE]` **(Required):** End with a GitHub `[!NOTE]` blockquote naming the company and model that worked on the PR, plus the reviewer model if a separate model reviewed it (for example, `> [!NOTE]` followed by `> Google Gemini 4 Helium worked on this PR. Reviewed by OpenAI GPT-6.2 Sol.`). Omit the second sentence when no separate model reviewed it. Never mention reasoning effort, and never mention the user or imply they were overseeing or absent.

## Description limits

- Keep the description under 200 words, excluding screenshot markup, Mermaid blocks, and required template boilerplate. Treat this as a ceiling, not a target.
- Keep the whole description easy to scan, including diagrams and screenshots. Excluding Mermaid syntax from the word limit does not justify extra diagrams.
- Group related changes together. Skip file-by-file inventories, repeated checks, and debugging history.
- State what validation passed, failed, or was skipped. Keep details that affect confidence in the change.
- Exceed the 200-word limit only for necessary breaking-change or migration instructions, or when the user asks for more detail.

## Open and Verify

1. Open a ready PR when the work is complete. Open a draft only when the user requests one.
2. Verify the title, base, head, description, URL, and issue references. When using `Fixes`, confirm GitHub lists the closing issue.
3. Report the PR link and any failed checks or blockers.

## Babysit and merge

When asked to babysit, follow the global monitoring and ownership rules. Before merging, confirm that relevant local tests, required CI, and requested acceptance checks pass for the final code. Green status checks alone are insufficient, especially when CI is absent or only checks security or style.

For keyboard, focus, or other desktop interaction changes, verify the real input path and displayed result when they are part of the requested behavior. Events dispatched directly into the app do not establish OS input routing, and an inactive-window capture may not establish the displayed result. Measure frame latency only when timing is part of the requirement or acceptance criteria.

Complete independent checks first. If remaining tests need desktop control, prepare a bounded test with the exact app, inputs, expected results, duration, and restoration steps. As the last step before desktop testing, ask about that concrete test and follow the global desktop-testing permission rule. Do not silently replace a required test with a weaker check or merge while it remains incomplete. If blocked, report what remains and keep the PR unmerged unless the user explicitly accepts that specific gap.
