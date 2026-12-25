---
name: frontend-design-brief
description: Clarify and preserve design direction for browser-based or embedded web UI when a request changes its appearance, layout, or interaction, or supplies visual references. Use for websites, apps, dashboards, Electron, Tauri, and webviews; skip when a narrow behavior change has no design decisions.
---

# Frontend Design Brief

Turn the user's UI intent and the existing product context into a small set of decisions that can guide implementation. Use this skill for design interpretation and scope. Use `frontend-skill` for composition and implementation when visual quality matters.

## Start From Evidence

- Identify the surface, its users and main task, the requested change, and what must remain consistent.
- Inspect the current rendered UI when available. Note layout, information density, components, tokens, interaction patterns, and constraints such as window size or host chrome. Read relevant code only to resolve design and implementation decisions.
- Treat screenshots and mockups as references. Separate details the user explicitly requested from incidental styling in the image. A generated image does not by itself approve a redesign.
- Identify the smallest scope that achieves the request: a component, feature area, page, or product-wide direction. Do not extend a local change into an unrelated redesign.

## Resolve Decisions

Ask only when an unresolved choice would materially change the result and cannot be inferred from the request, reference, or existing UI. Bundle up to three focused questions and give concrete options when useful. If the user delegates the choice, make a recommendation and proceed to the visual proposal when it applies. Neither the brief nor the visual proposal requires approval; for new screens and substantial layout or navigation changes, show the concrete visual proposal below and continue.

Useful decisions include the intended audience and task, what content or interactions have priority, whether to preserve an existing visual system, how closely to follow a reference, and the scope of a redesign. Use [question patterns](references/question-patterns.md) only when a question is actually needed. Use [design vocabulary](references/design-vocabulary.md) when a style label helps communicate a decision; describe its visible effect in plain language.

## Working Brief

Record the direction concisely in the conversation, scaled to the work. A narrow edit may need one or two sentences. For larger work, cover:

- Goal, target surface, and scope.
- What to preserve and what to change.
- Visual hierarchy, density, typography, color, imagery, and component direction where relevant.
- Primary user flow and meaningful UI states.
- Viewport, resizing, accessibility, content, and platform constraints.
- How the rendered result will be checked.

Keep the brief in chat as a working decision aid. Distinguish what the user specified from what you chose, and align it with the visual proposal. Revise it when the user changes direction or the implementation reveals a concrete constraint.

## Visual Proposal Before Implementation

- Show a visual proposal for new screens and substantial changes to layout, information hierarchy, or navigation, then continue to implementation without waiting for a reply. Skip the proposal for typo fixes, small spacing or color adjustments, behavior fixes that preserve the screen structure, and work within a design that is already settled.
- Build the smallest visual proposal that makes the decision concrete: normally one representative screen at the intended viewport size, with key content, controls, and the main action. Include another size or state only when it changes the layout or flow being proposed. Do not design every screen in advance.
- Show an actual viewable wireframe using a local HTML preview, rendered image, or another available visual tool. Use realistic labels and content lengths. If color, typography, or atmosphere is central to the request, add a styled mockup. Explain what the preview demonstrates and which details are provisional; a text brief or file path alone does not count as a visual proposal.
- Use the preview to find structural problems early and to let the user notice a wrong direction before much is built. Keep it limited to communicating the proposal; start production UI integration, behavior, and data connections only after showing it. Keep the brief in chat rather than creating a new Markdown document by default.
- Present the preview with a short explanation of the main layout decisions and the reasons for them. Check it yourself against the main task, hierarchy, and constraints, fix the problems you find, and proceed to implementation. If the user asks for changes while you work, apply them. If a visual preview cannot be shown, describe the limitation and the chosen layout in text and proceed. Wait for an answer only when the user explicitly asks to review the design first.
- Reuse a mockup or wireframe the user supplied for implementation when it covers the affected layout and flow. If implementation reveals a need to change the proposed structure or flow materially, show the updated proposal with the reason and continue. Ask first only when the change would depart substantially from a design the user specified.

## During Implementation

Use the brief with the project's existing components, tokens, and interaction patterns. For substantial UI work, read [implementation rules](references/implementation-rules.md). Apply `frontend-skill` when the task needs composition, imagery, content hierarchy, or motion decisions. Preserve the requested scope and explain material deviations.

After changes, run and inspect the rendered UI when possible. Check the main task and relevant states at sizes appropriate to the surface. If rendering cannot be inspected, report the specific visual risk that remains.