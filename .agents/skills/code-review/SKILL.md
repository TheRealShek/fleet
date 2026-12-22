---
name: code-review
description: Trigger when asked for a review or code audit, or before handing off risky changes.
---

# Code review

## Decide whether to review

- Review when explicitly requested, within the requested scope. Honor repository-specific overrides and the user's limits.
- Review before handing off substantial or autonomous work whenever changes could cause issues downstream. Do not wait only for commits or PRs.
- Automatically review unreviewed changes with meaningful correctness, security, data-preservation, concurrency, resource-lifetime, multi-module, or integration risks.
- Skip automatic review for routine wording, formatting, static appearance, isolated test updates, and simple configuration-value changes that carry no downstream risks.
- Review a completed change set after relevant checks and before publishing, activating consequential behavior, or declaring task completion. Do not automatically review each intermediate adjustment. A new substantive request in the same conversation can justify another review.

## Set the scope and reuse coverage

Automatic reviews cover the task's changes and affected callers. PR reviews cover the proposed PR diff. Whole-repository audits require an explicit request; inspect the requested tree or areas without requiring a diff or an originating feature spec.

Reuse completed reviews from earlier turns. Review only the new unreviewed delta and its affected callers. Do not re-audit commits covered in a previous turn, and skip re-review when fixes add no new risks.

Identify pre-existing changes and unclear ownership without attributing them to this task or silently expanding its scope. Include pre-existing edits that belong to the requested PR or audit scope. Ask before changing edits the current agent did not make or whose ownership is unclear.

## Establish the comparison and requirements

Honor an explicit comparison point. For the current implementation, use its captured starting revision or snapshot. For a branch or PR review, infer the base from the existing PR, then branch upstream, then `origin/HEAD`. Ask only when ambiguity materially changes the scope. State the inferred comparison point before reviewing.

For a Git base, confirm it resolves with `git rev-parse <base>`. Use `git diff <base>...HEAD` for the committed comparison, resolve `git merge-base <base> HEAD`, and use `git diff <merge-base>` for the full tracked diff, including staged and unstaged edits. Inspect `git log <base>..HEAD --oneline`, `git status --short`, and untracked files in scope. A captured snapshot can isolate task changes in an already dirty tree. Do not treat the current `HEAD` as a past starting revision without evidence. Stop before delegation if the comparison is invalid or the scoped change set is empty.

Use the user's accepted request, supplied spec, or linked issue as requirements. The conversation is a valid source; do not require a separate document. Read relevant repository specs when they add context. If `docs/agents/issue-tracker.md` exists, follow it for linked issues; otherwise use the documented tracker workflow or available integration.

Ask about missing requirements only when the answer materially affects the review. Otherwise review correctness and standards, and state the requirements coverage limit.

## Review

Use one independent reviewer per review. Give them fresh context and ask them to form their own judgment.

Make the scoped changes, the user's accepted request or spec, and a readable path to any applicable convention skill accessible to the reviewer. Use this brief:

> Your role is to independently review the changes for correctness, security, and code quality. Flag any meaningful deviation from what the user asked for, including missing behavior or work that went beyond the request. Tell the main agent what you found, why it matters, and what evidence supports it. Say when you're unsure.
>
> For new or modified Go or Rust code under review, read the matching `go-conventions` or `rust-conventions` skill (using the provided path if given) and check all applicable sections, including crate or package layout, entry-point thinness, naming, concurrency or async, performance, readability, and comments, not only the areas highlighted in the summary. Cite the rule for each violation on new or modified code, and follow repository instructions if they conflict. If the required conventions file cannot be read, explicitly report that standards coverage is incomplete rather than passing silently.

Keep the review read-only and use no further delegation. Follow the host's delegation tools and the user's model preferences. If independent review fails or is unavailable, stop and ask the user whether to try another review approach, model, or proceed without it.

The reviewer checks:

- **Correctness:** behavior, failure handling, data preservation, concurrency, resource bounds, and affected callers. A defect need not violate a written spec or standard to matter.
- **Requirements:** missing or incorrect behavior and unrequested scope, against the accepted request or spec.
- **Security:** follow changed trust boundaries. Check who can perform each action, how untrusted input is handled, and whether sensitive data can leak.
- **Code quality:** check whether the code is easy to understand, test, and change. Flag unnecessary complexity, duplicated rules that can drift, and abstractions that make behavior harder to follow. Explain the concrete cost of each finding. Flag overengineering when abstractions, indirection, or configuration make the code harder to read, test, or maintain, and explain how a simpler approach could meet the same requirements.
- **Standards:** repository instructions, contribution guidance, language conventions, and the smell baseline below. Check structural rules that tooling does not catch, including module boundaries and thin entry points (`main`), while skipping formatting or lint checks already enforced by tooling; inspect substantive behavior even when tests pass.

### Smell baseline

These Fowler code smells (*Refactoring*, ch. 3) are judgment calls, not hard violations. Repository standards and language conventions (`go-conventions`, `rust-conventions`) override them. Flag a smell only when it causes a concrete maintenance problem in scope; do not require speculative refactors or style cleanup. Give reviewers this baseline or its readable path.

- **Mysterious Name**: a function, variable, or type whose name doesn't reveal what it does or holds. → rename it; if no honest name comes, the design's murky.
- **Duplicated Code**: the same logic shape appears in more than one hunk or file in the change. → extract the shared shape, call it from both.
- **Feature Envy**: a method that reaches into another object's data more than its own. → move the method onto the data it envies.
- **Data Clumps**: the same few fields or params keep travelling together (a type wanting to be born). → bundle them into one type, pass that.
- **Primitive Obsession**: a primitive or string standing in for a domain concept that deserves its own type. → give the concept its own small type.
- **Repeated Switches**: the same `switch`/`if`-cascade on the same type recurs across the change. → replace with polymorphism, or one map both sites share.
- **Shotgun Surgery**: one logical change forces scattered edits across many files in the diff. → gather what changes together into one module.
- **Divergent Change**: one file or module is edited for several unrelated reasons. → split so each module changes for one reason.
- **Speculative Generality**: abstraction, parameters, or hooks added for needs the spec doesn't have. → delete it; inline back until a real need shows.
- **Message Chains**: long `a.b().c().d()` navigation the caller shouldn't depend on. → hide the walk behind one method on the first object.
- **Middle Man**: a class or function that mostly just delegates onward. → cut it, call the real target direct.
- **Refused Bequest**: a subclass or implementer that ignores or overrides most of what it inherits. → drop the inheritance, use composition.

## Report findings

Report concrete findings with location, impact, evidence, and a practical fix. Label findings as correctness, requirements, security, code quality, or standards. Cite the requirement or standard when claiming a violation. Identify pre-existing findings and distinguish confirmed defects, verification gaps, and optional suggestions.

Deduplicate repeated findings and put substantive findings first. State when there are no substantive findings. Summarize what was inspected or tested and any material coverage limits. Do not claim source inspection establishes real desktop input, displayed behavior, or other untested user paths.

## Recheck and stop

When fixes are authorized, address substantive findings and recheck affected behavior and relevant tests locally. Reuse the rest of the review. Another independent review requires a new material risk or an unresolved substantive concern; limit it to the affected changes and interactions.

Stop when substantive findings are resolved and affected checks pass. Report remaining minor concerns without pursuing cleanup or speculative improvements unless the user requests them. Do not dismiss explicit requirements, security risks, data loss, or correctness failures as nitpicks. A review-only request does not authorize fixes.
