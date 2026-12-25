---
name: feature-dev
description: Develop non-trivial features in an existing codebase by tracing current behavior, resolving consequential design choices, implementing, and validating the result. Use when a feature or significant behavior change needs more than a straightforward edit.
---

# Feature Development

Use this skill to keep feature work grounded in the user's goal and the actual codebase. Apply the amount of discovery and design work that the change warrants. Follow the user's instructions and applicable `AGENTS.md` first.

## Establish the task

- Identify the user-visible outcome, constraints, and how success can be observed.
- Check the working tree and applicable instructions before editing. Preserve unrelated changes.
- Ask about a decision only when it materially changes the result and cannot be inferred from the request or code. Continue independent work while waiting for an answer.
- Treat a request to implement as authorization to carry the work through. Seek approval only when a specific action requires it under the active instructions or its effects warrant it.

## Investigate the relevant path

- Find the entry point, trace the behavior to its output or side effect, and read the files that determine the change. Use [explorer.md](agents/explorer.md) when the path is hard to locate or spans components.
- Identify reusable code, conventions, tests, and likely regression points. Expand the search only when evidence points beyond the current path.
- For dependencies, architecture, external APIs, data storage, or security decisions, follow any applicable research requirements before choosing an approach.

## Choose an approach

- Prefer the smallest change that fully meets the outcome and fits existing responsibilities.
- Compare alternatives when they have a meaningful tradeoff in behavior, migration, maintenance, or risk. Use [architect.md](agents/architect.md) for a substantial design choice; a routine extension needs only a brief rationale.
- Resolve important uncertainty before the dependent edit. State consequential assumptions to the user when proceeding on them.

## Implement and verify

- Make the change, including necessary integration points, user-facing behavior, and documentation updates to existing relevant files.
- Add or adjust tests where they verify behavior or guard a credible regression. Run focused checks first and broader checks when the change or project requires them.
- Inspect the diff and review for missing behavior, regressions, unnecessary complexity, and unintended edits. Use [reviewer.md](agents/reviewer.md) for a larger or riskier change. Fix material findings and recheck the affected path.
- Report what changed, why, what was verified, and any remaining limitation. Keep the report proportionate to the work.

## Using the perspectives

The linked files are optional checklists for local reasoning. Use them as sub-agent briefs only when the user or applicable instructions explicitly call for delegation. Do not require a fixed file count, option count, phase sequence, or approval checkpoint merely because this skill is active.
