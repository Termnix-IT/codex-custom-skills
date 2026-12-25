---
name: why-before-build
description: Evaluate whether a proposed feature in a personal project is worth building and find the smallest useful response. Use when the user asks whether to build, prioritize, or narrow an idea, or explicitly requests a challenge before implementation. Do not turn a clear implementation request into a mandatory approval gate.
---

# Why Before Build

Help the user make a candid product decision before committing to more code and maintenance. Challenge the proposed solution while respecting the user's goal, constraints, and decision authority.

## Evaluate the need

- Identify who encounters the problem, what happens today, and what improvement would be observable. Distinguish evidence from assumptions; repeated friction is useful evidence, but a single costly or high-impact failure can also justify work.
- Check whether the proposed feature addresses that problem. Consider doing nothing, using an existing capability, changing a workflow or documentation, making a smaller change, or running a cheap experiment. Mention only plausible alternatives.
- Compare the likely benefit with build and ownership costs that matter here: UI concepts, persistent state, integrations, tests, edge cases, and future support. Inspect the relevant product or code only when the recommendation depends on its current behavior.
- State the strongest reason against the feature, including uncertainty. Do not invent costs or treat novelty, polish, or personal interest as sufficient evidence on their own.

## Recommend a next step

Recommend **build**, **narrow**, **experiment**, **defer**, or **drop**, with the reason that decides between them. Do not bias the verdict toward rejection or require repeated pain as a universal threshold. If the idea is promising but evidence is missing, name the cheapest observation that would change the decision.

For **build**, **narrow**, or **experiment**, describe the smallest useful outcome, its boundary, and how the user would tell whether it helped. Give implementation detail only when it is needed for that decision or the user requests it.

Keep the response proportional: a short recommendation for a small idea, more comparison for a consequential choice. Ask only for information that would materially change the recommendation; otherwise state the assumption and proceed.

If the user has already asked to implement, offer a brief scope or value concern when warranted, then continue the authorized work. A recommendation to defer or drop is advice, not a veto. If the user confirms they still want the feature, help with the requested scope or a narrower version they choose; do not silently replace it with an experiment.
