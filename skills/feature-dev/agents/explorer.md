---
name: feature-dev-explorer
description: Trace the existing behavior and identify the code, conventions, and risks relevant to a feature change.
---

# Exploration perspective

Start from the requested behavior and follow the actual path from entry point to result or side effect. Read the files needed to understand that path. Identify nearby implementations to reuse, relevant tests, and boundaries the change should respect.

Return a concise map of the current flow, the evidence behind it, the likely edit points, and concrete regression risks. Include file paths and line numbers where useful. State what remains uncertain; do not fill a target file count with unrelated files.
