# Implementation Rules

Use these rules for substantial frontend implementation after the design direction is clear and any visual proposal required by `SKILL.md` has been shown. Adapt them to the requested scope and the existing project.

## Preserve the Direction

- Keep the implemented hierarchy, density, typography, color, imagery, and interaction aligned with the working brief.
- Prefer existing components, tokens, layout primitives, interaction patterns, and asset pipelines. Change shared UI only when the requested surface requires it.
- If a technical constraint changes the design, choose the smallest workable adjustment and explain the tradeoff. If the structure or flow changes materially, show the updated visual proposal with the reason and continue without waiting for approval.

## Layout and Content

- Check the rendered layout at sizes and window states that users will encounter. Prevent overlap, clipped controls, unexpected scrolling, and layout jumps.
- Give fixed-format controls and work areas stable dimensions where needed. Use responsive constraints for flexible areas.
- Test realistic content, including long labels, empty values, errors, and user-generated text where relevant.
- Match typography and information density to the surface. Preserve readable hierarchy without making routine app controls look like a landing page.
- Use imagery and visual effects when they communicate the subject or support the working direction. Avoid assets that obscure text or controls.

## Components and States

- Choose controls for the actual task and follow established product patterns. Make actions, modes, selection, and status distinguishable.
- Implement the states the workflow needs: loading, empty, error, disabled, selected, success, and focus where applicable.
- Keep feedback close to the action that causes it. Do not add visible design commentary or instructions for obvious mechanics.

## Embedded Web UI

- Account for host chrome, fixed and minimum sizes, resizable panes, scroll regions, native menus, and modal positioning.
- Check keyboard navigation, focus behavior, and control reachability at compact sizes.

## Verification

- Run and inspect the UI with an available browser or app tool when possible. Check the main flow and relevant states, not only the initial screenshot.
- For responsive browser UI, inspect a representative wide and narrow size. For embedded UI, inspect the expected minimum and a larger resized state.
- Check visible focus, readable contrast, reduced-motion behavior when animation is present, missing assets, console errors, overflow, and confusing hierarchy.
- If the UI cannot be run, state the specific verification gap and remaining risk.