# Validation record

Date: 17 October 2026.

One GPT-6.1 Sol subagent with medium reasoning effort generated the drafts. The same subagent handled retries and holdouts; no additional subagent was used. The parent independently inspected outputs and compared the profile with the saved source articles. Generated prose remains outside the repository.

## Findings and corrections

- A short personal draft repeated its facts to meet a minimum length. The profile now forbids padding and requires an honest length note when the source cannot support the requested length. The original sparse request still did not meet its minimum; an additional case with fuller notes passed.
- The initial research drafts were clearer than they were distinctive. A source audit found that their repeated call for further investigation displaced the engineering judgment. An original research calibration example now shows the benefit, mechanism, supported local result, and relevant limit together.
- The initial team rewrite lost the supplied first-person stance. The profile now explicitly preserves supplied I and we. Follow-up personal and team rewrites retained their narrators without inventing experience.
- A procedure referred to the prompt's supplied signs of success. The profile now tells the writer to address the intended reader and omit drafting instructions. The procedural retry used the actual steps and observable outcomes.

## Final behavioural checks

Two successive final batches produced seven inspected drafts with no new actionable findings:

- Procedure retry: 110 whitespace-separated words, within the requested 100 to 150.
- Relative-symlink holdout: 171 words, within 150 to 210, with the target resolved from the link's directory.
- Condition-variable holdout: 155 words, within 140 to 190, with five lines of labelled pseudocode and the predicate rechecked under the mutex.
- Team rewrite: 117 words, within 110 to 160, preserving we, the measurements, memory cost, and different-day limitation.
- British personal note: 76 words, within 75 to 105, preserving the literal `color_mode` identifier.
- Research holdout: 166 words, within 140 to 190, preserving the fictional-study label, measurements, proposed mechanism, and untested limits.
- Configuration explanation: 180 words, within 150 to 200, distinguishing a changed file from settings already held in memory and limiting the explanation to the stated application.

Earlier regression checks also preserved an exact quotation containing an em dash and a legitimate technical use of robust, kept a requested three-bullet format, and followed British spelling without changing identifiers. The sparse-note case returned its supported short draft and reported the length limitation separately.

## Installation and structural checks

A fresh Codex app-server `skills/list` request with `forceReload` discovered an enabled user-scoped `write-like-me` skill from a directory outside Fleet. Its path resolved to the canonical `SKILL.md`, and its display name was Write like me. No model conversation was started for that catalog check. The earlier subagent's injected catalog had been stale; it used the installed path explicitly.

The skill validator, metadata, Markdown references, whitespace, and all three global symlinks were checked. Codex, Claude, and Antigravity links resolve to the same canonical skill and readable profile. Fresh Claude and Antigravity conversation discovery was not tested.

These are small behavioural tests and a qualitative comparison with calibration material. They do not guarantee results across every topic. The evidence is strongest for technical explanation and research discussion. Personal writing remains a conservative adaptation of those habits.

## Document context and scope, 31 October 2026

The earlier README experiment shortened sentences while retaining nearly every source detail. The entrypoint's preservation rule and the evaluator's fact-inventory check encouraged that result. The skill now chooses content from the reader's task and the document's role, inspects nearby documentation, and checks structure before sentence style. Essential steps, accurate claims, explicit preservation requests, and relevant qualifications still apply.

Three fresh writers used the installed skill. The parent independently inspected two Shambles README drafts and nine synthetic outputs across three batches. Writers inspected relevant project sources; the parent checked supporting project documents without reading the original README. Temporary requests, drafts, context maps, and reviews were saved under `/tmp/fleet-context-test.Pgeica/`, not as voice references.

- Both README drafts kept suitability, prerequisites, launch effects, a disposable demo, and the basic workflow. Detailed controls, internals, and evidence went to existing documents whose coverage was inspected. Relative link targets and anchors passed checks against the source repository.
- A fictional CLI README used existing usage and development documents. A separate README without supporting docs retained commands, overwrite behavior, exit statuses, and limitations without inventing links.
- Complete key-rotation and queue-recovery procedures retained prerequisites, guarded resume, failure paths, and escalation. The decision brief selected evidence and unknown costs without importing unrelated internal notes.
- Existing release-note, procedure, research, and exact-quotation cases retained their requested formats, facts, and qualifications. The procedure repeated a success check and the research passage ended with a recap; the writer corrected both under the unchanged requests. Their final lengths were 101 and 150 words, within their requested ranges. The quotation case retained its exact wording and met its 100 to 140 word range at 105 words.

The corrected second batch and fresh third batch revealed no further actionable findings in parent review. The final README, unchanged-source checksum, JSON fixtures, whitespace, and three global skill links passed checks. This is qualitative writing evaluation, not application testing or proof that every future document will choose its scope correctly. Fresh cross-provider discovery was not retested.
