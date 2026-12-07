# ux-agent

A product-designer agent for AI coding tools. Give it a business requirement and it:

1. writes a brief: who uses it, the job, the data, a SMART goal and its HEART metric
2. sets a design direction specific to that app, so every app doesn't get the same screen
3. designs the screens with every state, mobile and WCAG 2.1 AA
4. reviews itself against a checklist
5. fills in a developer handover covering platforms, data, structure, states, accessibility, interactions and metrics

All of it is plain Markdown, so it works with any model and any tool that reads files.

## Install

### Claude Code (any model, including OpenRouter and Ollama)

    /plugin marketplace add krishna-rails/ux-agent
    /plugin install ux-agent@ux-agent

Then:
- Ask normally: "Use the ux-designer agent to design the invoice approval screen in ./apps/billing".
- Or run the skill inline: `/ux-agent:ux-agent design the signup flow`.

To use it for *every* UI task automatically, add this to `~/.claude/CLAUDE.md`:

    - For any UI/UX design work, design first with the `ux-designer` agent, then build from its developer handover.

### claude.ai / Claude Desktop

Zip `skills/ux-agent/` and upload it under Settings → Capabilities → Skills.

### Cursor, Codex, Gemini CLI and others

Clone the repo and add this to the project's `AGENTS.md` or rules file:

    For any UI work, first read and follow <path>/skills/ux-agent/SKILL.md

## Files

| File | Purpose |
|---|---|
| `skills/ux-agent/SKILL.md` | The process: requirement → design direction → screens → self-review → handover |
| `skills/ux-agent/principles.md` | The UX knowledge base |
| `skills/ux-agent/ui-patterns.md` | Concrete rules: spacing, type, colour, status, tables, forms, dialogs, loading, copy and charts |
| `skills/ux-agent/handover.md` | The developer handover checklist |
| `skills/ux-agent/stack.md` | How to detect what the project can build with |
| `skills/ux-agent/stack.local.md` | *Optional, gitignored.* Your private stack notes |
| `agents/ux-designer.md` | Claude Code subagent (designs in its own context) |

## Credits

The principles are summarised from the [uxhints.com](https://uxhints.com) cheat sheets: Conway's Law,
Law of the Hammer, Baby Duck Syndrome, Occam's Razor, Design Principles in UI, Typography Anatomy,
Cognitive Biases, POUR, the WCAG 2.1 Map, How to Communicate Design with Developers, SMART goals,
HEART, SUS and NPS. The original PDFs are not redistributed here.

## License

MIT
