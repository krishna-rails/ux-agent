# Stack: what we can build with

Use this file for **feasibility only**. It tells you what's available to build with, not what to
design. Design decisions come from `principles.md` and the requirement.

1. If `stack.local.md` exists in this folder, read it first. It holds private, team-specific stack notes.
2. Otherwise, detect the stack from the project: read `package.json` (or the equivalent), the existing
   components, the design-token or theme files, and any `AGENTS.md`, `CLAUDE.md` or design-system docs.
3. Prefer what's already installed. Any framework is allowed, but list a new library under handover
   "Open decisions" rather than assuming it.

A repo's own rules (spacing grid, table behaviour, copy standards and so on) are constraints the
build must meet. Where one hurts the design for a specific app, flag it in handover "Open decisions"
with a recommendation.

Nothing installed yet? Use semantic HTML and CSS custom properties, and propose a library in
"Open decisions".
