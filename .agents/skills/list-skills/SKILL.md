---
name: list-skills
description: Trigger only when skill discovery is missing or asked to list skills.
---

# List skills

Use this registry when the harness omits Fleet skills or the user asks what is available. If the catalog already includes the needed skill, read that skill directly. Do not load this registry routinely or read every skill body.

For a task, select the relevant skill below and read its linked `SKILL.md` before using it. When asked for a list, show the relevant names, briefs, and invocation rules without running their workflows.

Links are relative to this file. The canonical root is `/Drive2/Coding_Skills/Personal/fleet/.agents/skills/`; each skill lives at `<name>/SKILL.md`. Missing filesystem access cannot be repaired by this registry. Report an unreadable skill rather than inventing its instructions. A listed skill does not supply tools absent from the harness.

## Automatic skills

Use these when their task conditions apply. Global and task instructions take precedence.

| Skill | When to use |
| --- | --- |
| [rust-conventions](../rust-conventions/SKILL.md) | Trigger when writing, changing, or reviewing Rust code. |
| [go-conventions](../go-conventions/SKILL.md) | Trigger when writing, changing, or reviewing Go code. |
| [code-review](../code-review/SKILL.md) | Trigger when asked for a review or code audit, or before handing off risky changes. |
| [diagnosing-bugs](../diagnosing-bugs/SKILL.md) | Trigger when a bug resists quick debugging, or when asked to diagnose deeply. |
| [grill-with-docs](../grill-with-docs/SKILL.md) | Trigger when asked to interview me and finalize a new project or feature spec. |
| [pr-file](../pr-file/SKILL.md) | Trigger when opening, drafting, or updating a pull request. |
| [write-like-me](../write-like-me/SKILL.md) | Trigger when writing human-sounding prose in the user's voice (docs, posts, outreach, PRs, bios). |
| [list-skills](SKILL.md) | Trigger only when skill discovery is missing or asked to list skills. |

## Skills requiring a request

These require the user to ask explicitly.

| Skill | When requested |
| --- | --- |
| [learn-by-building](../learn-by-building/SKILL.md) | Trigger only when explicitly invoking `learn-by-building`. |
| [frontend-design](../frontend-design/SKILL.md) | Trigger only when explicitly asked to design or redesign frontend visuals. |

## Permissions and boundaries

- Only `code-review` and `grill-with-docs` may use subagents without a separate user request. Other skills do not gain delegation permission by appearing here.
- Follow `code-review`'s trigger, skip, and review-reuse rules.
- Skill discovery does not authorize edits, commits, publishing, messaging, or desktop interaction beyond the user's task. Preserve read-only requests and explicit restrictions.
