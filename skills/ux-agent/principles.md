# UI/UX principles (knowledge base)

Summarised from the uxhints.com cheat sheets (see README credits).
Each section names its source. Read the whole file before designing.

---

## 1. Business first (Conway's Law, Law of the Hammer, Baby Duck)

- **Conway's Law.** Organisations ship UIs that mirror their internal structure, not user needs.
  Design around the user's task, never around departments, tables or modules.
  Example: a contact form asks Name, E-mail and Message. It does not ask First/Last, Phone,
  Address, ZIP, Country, T&C and "Receive news" because some team wanted the data.
- **Law of the Hammer.** "If the only tool you have is a hammer, everything looks like a nail."
  A design system must not dictate the UX. Start from the user's problem, then pick the pattern.
  If no existing pattern fits, say so and propose a new one instead of forcing a wrong one.
- **Baby Duck Syndrome.** Users judge every new UI against the first one they learned, and dislike
  change. When redesigning an existing screen, keep familiar placement, names and flows unless
  the change clearly earns its cost. Change in small steps, and say what moved.

## 2. Simplicity (Occam's Razor)

"Entities should not be multiplied beyond necessity." Prefer the simplest design with the fewest assumptions.
- **Simplify navigation:** streamline menus, group similar items, use clear labels.
- **Reduce cognitive load:** show less at once, split complex tasks into steps, give clear instructions.
- **Minimise input:** fewer fields, smart defaults, autofill.
- **Clarity and consistency:** the same visual elements, type and colours everywhere, so users build one mental model.
- **Remove what doesn't serve the user's goal:** features, buttons, content.
- **Optimise for mobile:** responsive, touch-friendly, navigable on small screens.
- **Usability over aesthetics.**
- **Test and iterate** with real user feedback.

## 3. Visual design principles

- **Emphasis / Dominance:** one deliberate focal point per screen, usually the primary action or key number.
- **Unity / Rhythm:** repeat elements in a pattern for harmony (consistent spacing grid, repeated card or row structure).
- **Hierarchy:** rank importance with size, weight, colour and position.
- **Balance:** distribute shape and whitespace evenly.
- **Proportion / Scale:** establish a size baseline so users can compare elements.
- **Contrast:** separate elements with colour, shape or size. (This is also an accessibility requirement; see §6.)
- **Similarity:** things that look alike are read as a group. Make related items share a style, and keep unrelated items visually distinct.

**What each looks like on screen** (from the cheat sheet's wireframes; ■ = accent, ▭ = neutral):

```
Emphasis           Unity / Rhythm        Hierarchy            Balance
┌──────────────┐   ┌──────────────┐      ┌──────────────┐     ┌──────────────┐
│ ■■■■■■■  ▭▭  │   │ ●─●─●─●─●    │      │ ▭▭▭▭▭▭▭▭▭▭   │     │ ▭▭▭▭▭▭▭▭▭▭▭  │
│          ▭▭  │   │ ▭▭▭▭▭▭▭▭▭    │      │ ■■■■■        │     │  ●    ●    ● │
│ ▭▭▭▭         │   │ ▭▭▭▭▭▭▭▭▭    │      │ ▭▭▭          │     │  ■■   ■■   ■■│
│ ▭▭▭▭▭▭▭▭▭    │   │          ▭▭  │      │ ■■■■■        │     │  ■■   ■■   ■■│
└──────────────┘   └──────────────┘      │ ▭▭▭          │     └──────────────┘
One large accent   A repeated pattern    Size and colour     Even spread of
block = the focal  (steps, cards) with   rank title, then    shape and space
point; the rest    even spacing           subheads, then
is neutral.                               body.

Proportion / Scale    Contrast              Similarity
┌──────────────┐      ┌──────────────┐      ┌──────────────┐
│ █            │      │ ┌────┐┌────┐ │      │ ▭▭▭▭▭▭▭▭▭▭   │
│ █ █          │      │ │ ■● ││ ▭● │ │      │ ▭▭▭▭▭▭▭▭     │
│ █ █ █ █      │      │ └────┘└────┘ │      │ ■■ ■■ ■■ ■■  │
│ █ █ █ █ █ █  │      │ Same shape,  │      │ Same style = │
└──────────────┘      │ different    │      │ one group    │
Sizes share a base-   │ colour = the │      │ (tags, chips)│
line so they can be   │ selected one │      └──────────────┘
compared.             └──────────────┘
```

Concrete values for spacing, type, colour, components and charts are in `ui-patterns.md`.

## 4. Typography

Vocabulary: baseline, x-height, cap height, ascender/descender, tracking (letter spacing),
kerning (pair spacing) and leading (line spacing).
Applied rules (derived from the cheat sheet plus WCAG 1.4.12):
- Body text needs leading of at least 1.5× (WCAG text spacing). Headings can be tighter (about 1.2×).
- Don't add tracking to body text. Slight positive tracking is fine only for small all-caps labels.
- Keep one type family and a short size scale. Use weight and size for hierarchy, not extra fonts.
- Use relative units (`rem`) for font sizes so browser zoom works (WCAG 1.4.4, 200% resize).

## 5. Cognitive biases: use them honestly, never as dark patterns

- **Framing effect:** "40% opened" and "60% dropped off" are the same data read differently.
  Frame metrics neutrally, and show the positive framing only when it is the true goal direction.
- **Anchoring:** the first number seen sets expectations ($99 → $75). Put the reference
  value (budget, target, last period) next to the key number.
- **Contrast effect:** the same colour looks different on different backgrounds. Check colours in context.
- **Decoy effect:** a dominated third option shifts choices. Don't fake decoys in pricing or plans.
- **Ambiguity effect:** users pick the option whose outcome they know. Show what will happen
  before a click (preview, counts, "this will email 12 customers").
- **Backfire effect:** contradicting users' beliefs makes them dig in. Guide with evidence
  and defaults, and don't lecture.

## 6. Accessibility (POUR + WCAG 2.1). Target: Level AA

**Perceivable**
- Text alternatives for all non-text content (1.1.1). Captions and transcripts for media (1.2.x).
- Structure is in the markup: headings, lists, tables and labels (1.3.1). The reading order is meaningful (1.3.2).
  Instructions don't rely on shape, position or sound alone (1.3.3). Works in both orientations (1.3.4).
  Inputs declare their purpose with `autocomplete` (1.3.5).
- Never use colour alone to carry meaning (1.4.1). Contrast is at least 4.5:1 for text and 3:1 for large text (1.4.3),
  and at least 3:1 for UI controls, focus rings and chart marks (1.4.11).
- Text resizes to 200% (1.4.4). Content reflows at 320 CSS px with no horizontal scroll (1.4.10).
  Survives user text spacing: line-height 1.5, paragraph spacing 2×, letter spacing 0.12em, word spacing 0.16em (1.4.12).
- Hover and focus content can be dismissed, hovered over and stays visible until dismissed (1.4.13). Don't use images of text (1.4.5).

**Operable**
- Everything works from the keyboard (2.1.1) with no keyboard traps (2.1.2). Single-key shortcuts can be turned off or remapped (2.1.4).
- Time limits can be adjusted (2.2.1). Moving or auto-updating content can be paused, stopped or hidden (2.2.2).
- Nothing flashes more than 3 times a second (2.3.1). Honour `prefers-reduced-motion`.
- Provide skip links (2.4.1), a unique page `<title>` (2.4.2), a logical focus order (2.4.3) and link text that makes sense in context (2.4.4).
  Offer more than one way to find a page (2.4.5), descriptive headings and labels (2.4.6) and a **visible focus** indicator (2.4.7).
- Multi-point and path gestures have single-pointer alternatives (2.5.1). Actions fire on pointer up (2.5.2).
  A control's visible label is part of its accessible name (2.5.3). Motion actuation has an alternative (2.5.4).
  Target size: aim for 44×44px (2.5.5).

**Understandable**
- Set the page language with `lang` (3.1.1, 3.1.2).
- Focusing or typing never changes context unexpectedly (3.2.1, 3.2.2). Navigation and naming stay consistent across pages (3.2.3, 3.2.4).
- Errors are identified in text (3.3.1). Inputs have labels and instructions (3.3.2). Errors suggest a fix (3.3.3).
  **Legal, financial and data submissions can be reversed, are checked, or are confirmed** (3.3.4).

**Robust**
- Valid markup (4.1.1). Every control exposes its name, role and value (4.1.2). Status messages are announced without moving focus, using `role="status"` or `aria-live` (4.1.3).

## 7. Design handoff checklist (communicate design with developers)

Every design spec must answer:
- **Platforms and breakpoints** in scope, and which front-end framework and libraries are used.
- **Technical feasibility:** component and interaction limits, what back-end data exists, how fast it loads, whether it scales.
- **Semantic structure:** HTML5 landmarks, heading hierarchy (H1→H2→H3, no skipping), and no dark SEO patterns.
- **Every state:** empty, loading, error, partial, success, disabled, no-permission and filtered-to-zero.
- **Variable content:** short and long copy, 1-line and 2-line headings, truncation with ellipsis and a full value on hover/focus,
  progressive disclosure, and layouts that scale.
- **Naming conventions:** CSS variables, files, folders, components. Use the codebase's names.
- **Placeholders:** avatars, image placeholders, default backgrounds.
- **Units and resizing:** rem for type, relative units for layout, behaviour under browser zoom, browser support.
- **File formats:** SVG icons, optimised images.
- **Accessibility:** AA target, audit, and test for visual, auditory and cognitive impairments. Localisation.
- **Microinteractions:** define transitions, desktop and touch differences, and prototype complex interactions.

## 8. Defining success (SMART goals, HEART, SUS, NPS)

Every design starts with a **SMART** goal: Specific, Measurable, Actionable, Relevant (to a business
objective), Trackable. Example: "Raise lead conversion 20% by end of next quarter, measured as
primary-CTA clicks ÷ unique visitors."

Choose the **HEART** dimension the design moves, then a signal and a metric:

| Goal | Signal | Metric |
|---|---|---|
| Happiness (satisfaction) | surveys, interviews | satisfaction rating, NPS |
| Engagement (discovery) | time in app, shares | session length, page views |
| Adoption (onboarding) | registrations, new-feature use | registration and feature-adoption rate |
| Retention (loyalty) | returning users, renewals | renewal rate, churn |
| Task success (goal completion) | usability studies, analytics | task completion rate, time on task, error rate |

For internal business tools the usual dimension is **Task success**: fewer clicks, fewer errors and faster completion.

**SUS (System Usability Scale):** 10 statements, each rated 1–5. Odd items score (answer − 1) and even items score (5 − answer).
Add them up and multiply by 2.5 to get a score from 0 to 100 (not a percentage). The average is 68; 80.3 or higher is an A; 51 or lower is an F.
The 10 statements: would use frequently · unnecessarily complex · easy to use · need technical support ·
functions well integrated · too much inconsistency · most people learn quickly · very cumbersome ·
felt confident · needed to learn a lot first.

**NPS:** "On a scale of 0–10, how likely are you to recommend …?" 0–6 are detractors, 7–8 passives and 9–10 promoters.
NPS = %promoters − %detractors. Follow up with "why", segment users by loyalty, and track the score over time.
