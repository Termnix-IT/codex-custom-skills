---
name: frontend-design-brief
description: Use when Codex needs to clarify, evaluate, or preserve frontend design direction before implementing or modifying browser-based or embedded web UIs, including websites, web apps, Electron, Tauri, WebView-based desktop apps, VS Code webviews, dashboards, local tools, and other HTML/CSS/JS-rendered interfaces. Trigger when the user provides generated images, screenshots, existing UI, asks for design changes, asks to redesign part or all of a frontend, or wants implementation rules that keep visual design consistent.
---

# Frontend Design Brief

Use this skill to turn vague frontend design intent into an explicit design brief before implementation, then keep the implementation aligned with that brief.

This skill owns design clarification and brief creation. When implementation begins, use this brief alongside `frontend-skill` for visual composition, imagery, hierarchy, and motion.

## Core Rule

Before non-trivial frontend design work, clarify the design direction. Ask 1-3 focused questions only when an unresolved choice materially affects the result and cannot be inferred from the request or existing UI. A clear written direction removes the need for clarification questions; new screens and substantial layout or navigation changes still need the visual proposal below.

## Workflow

1. Identify the design source: generated image, screenshot, existing UI, written direction, or requested redesign.
2. If images are provided, analyze them before proposing a direction.
3. If modifying existing UI, determine the intended scope: small, medium, or large.
4. Ask scope-appropriate questions only when needed.
5. Produce a concise design brief.
6. For new screens or substantial layout or navigation changes, present a visual wireframe, then implement the proposed UI without waiting for approval.
7. During implementation, preserve the chosen visual direction and brief.
8. After frontend changes, verify the rendered UI with Browser or Playwright whenever the project can be run locally.

## Visual Proposal Before Implementation

- Show a visual proposal for new screens and substantial changes to layout, information hierarchy, or navigation, then continue to implementation without waiting for a reply. Skip the proposal for typo fixes, small spacing or color adjustments, behavior fixes that preserve the screen structure, and work within a design that is already settled.
- Build the smallest visual proposal that makes the decision concrete: normally one representative screen at the intended viewport size, with key content, controls, and the main action. Include another size or state only when it changes the layout or flow being proposed. Do not design every screen in advance.
- Show an actual viewable wireframe using a local HTML preview, rendered image, or another available visual tool. Use realistic labels and content lengths. If color, typography, or atmosphere is central to the request, add a styled mockup. Explain what the preview demonstrates and which details are provisional; a text brief or file path alone does not count as a visual proposal.
- Use the preview to find structural problems early and to let the user notice a wrong direction before much is built. Keep it limited to communicating the proposal; start production UI integration, behavior, and data connections only after showing it. Keep the brief in chat rather than creating a new Markdown document by default.
- Present the preview with a short explanation of the main layout decisions and the reasons for them. Check it yourself against the main task, hierarchy, and constraints, fix the problems you find, and proceed to implementation. If the user asks for changes while you work, apply them. If a visual preview cannot be shown, describe the limitation and the chosen layout in text and proceed. Wait for an answer only when the user explicitly asks to review the design first.
- Reuse a mockup or wireframe the user supplied for implementation when it covers the affected layout and flow. If implementation reveals a need to change the proposed structure or flow materially, show the updated proposal with the reason and continue. Ask first only when the change would depart substantially from a design the user specified.

## Image-Based Direction

When the user provides or references an image from `gpt-image-2.0`, Codex app image generation, screenshots, mockups, or other visual references:

- Analyze layout, composition, color, typography, spacing, surface treatment, visual density, component shape, imagery, and mood.
- Name the apparent design styles with established design vocabulary.
- Ask how closely to follow those styles only when the user's intent is unclear.
- Do not treat a reference image as a request to redesign everything it shows; reuse a design supplied for implementation under the visual proposal rule.

Read `references/design-vocabulary.md` when style labels or design terminology would help.

## Existing UI Modification

When modifying an existing UI, infer the intended scope from the request and choose the smallest scope that achieves it. Ask only when the choice would materially change the result.

Classify scope:

- Small: one component, one section, one visual rule, or a narrow UI issue.
- Medium: multiple related components, shared layout, design system alignment, or one feature area.
- Large: whole-page redesign, app-wide direction change, brand-level visual change, or major style shift.

Read `references/question-patterns.md` for scope-specific questions.

## Embedded Web UI

For Electron, Tauri, WebView, VS Code webviews, and similar embedded web UI:

- Treat the UI as an app surface, not a marketing page.
- Respect fixed, minimum, and resizable window constraints.
- Account for title bars, sidebars, status bars, native menus, and app chrome.
- Prefer dense, durable, repeat-use interfaces over oversized landing-page composition.
- Check resize behavior, scroll regions, focus states, and modal positioning.

## Implementation Rules

During implementation:

- Follow the design brief.
- Prefer existing project design patterns, components, tokens, and layout primitives.
- Avoid unrelated redesigns.
- Keep typography, spacing, color, component shape, density, and hierarchy coherent.
- Prevent text overflow, layout shifts, and incoherent overlap.
- Use visual assets when the experience needs product, place, object, game, or visual identity context.
- Verify rendered output after frontend changes when possible.

Read `references/implementation-rules.md` before substantial implementation work.

## Design Brief Output

After clarification, produce a short design brief with:

- Scope
- Target surface
- Design direction, distinguishing what the user specified from what Codex chose
- Visual vocabulary
- Layout rules
- Component rules
- Color and typography direction
- Constraints
- Verification plan
