# 2026-12-22 — run 1 — linear-agent-dispatch-deep-research

Live log, written during the run.

**Skill:** `deep-book-research`
**Chapter:** src/security.md

## Triggering request

> Regarding "Orchestration platforms" in surity.md: Is Linear an orchestration platform itself?

Followed by the question whether research on Linear's latest changes would make sense, and the confirmation:

> yes, run the research pass

## Seed

* Explicit subtopics, proposed by Claude in conversation and confirmed by the user.
* Context: `src/security.md` § Orchestration platforms (Linear appears only as a trigger source) and § Handling Prompt Injection; `src/vendor-neutral-toolchains.md` § Neutral agent orchestrators.

## Prior notes consulted

* `notes/2026-12-17-6-security-orchestration-platforms-deep-research/`
* `notes/2026-12-19-1-no-chapter-vendor-neutral-agent-control-planes/`
* `notes/2026-09-03-1-security-security-chapter-deep-research/` (prompt injection)
* `notes/initial-notes/harnesses.md` (Symphony polling Linear)

## Subtopic list

1. Linear hosted agent execution — does Linear run agents itself (hosted execution, own coding agent), and would it qualify as an orchestration platform per the chapter's definition?
2. Linear as a vendor-neutral dispatch layer — delegating issues to agents from different vendors (Warp Oz, Devin, Factory, Copilot, Cursor/Grok Build, Tembo, OpenHands, Codex); relevant for `src/vendor-neutral-toolchains.md`.
3. Issue-tracker trigger security — prompt injection via issue/comment text, scopes/permissions agents get via Linear's agent API, workspace access, audit.

## Follow-up in the same run: chapter edit

After the research, Claude proposed four changes, and the user confirmed:

> yes, draft all four changes

Scope of the edit (inputs, as proposed):

1. `src/security.md` § Orchestration platforms — new `#### Linear` subsection and a comparison-table row.
2. `src/security.md` § Handling Prompt Injection — new subsection on issue trackers as a trigger surface, with a mermaid flow.
3. `src/vendor-neutral-toolchains.md` § SDLC suites with agent marketplaces — Linear bullet next to Jira (logged separately in `history/vendor-neutral-toolchains/2026-12-22-1-linear-agent-dispatch.md`).
4. `src/glossary.md` — entries for new terms.

Source for the edit: `notes/2026-12-22-1-security-linear-agent-dispatch-deep-research/` (raw + summary).
