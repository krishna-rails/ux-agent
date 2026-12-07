# UI patterns: concrete rules

These are the defaults for how things look and behave. A project's own design system or `AGENTS.md`
overrides any value here. These rules apply where the project is silent.

---

## 1. Spacing

- **8px grid.** Use 4px and 12px only for tight internal spacing. Never use arbitrary values (7, 13, 25px). Every value comes from spacing tokens.
- **Page container padding:** at least 24px horizontal on desktop and 16px on mobile.
- **Controls:** 8px vertical and 16px horizontal padding (4px and 8px for compact table controls).
- **Rows:** 8px or 12px vertical padding when dense. Use one row height (about 40px) and one compact height (about 32px). Density means switching row height, not writing a second stylesheet.
- **Cards and sections:** at least 24px internal padding.
- **Gaps:** 8px or 12px between related text, and 24px or 32px between separate blocks.
- **Line length:** keep reading text to 60–75 characters.

## 2. Type scale (four steps)

| Step | Size / weight | Used for |
|---|---|---|
| Title | ~15–20px / 600, slightly negative tracking | screen and section titles, grand totals |
| Body | ~13–16px / 400, line-height 1.5 | body text, table cells, inputs, nav |
| Meta | one step below body / 400 | dates, help text, buttons, secondary lines |
| Label | ~11px / 550–600, uppercase, +0.04em tracking | eyebrows, table heads, group labels |

- **One family** (a system or UI sans), plus monospace only for codes. Use `tabular-nums` for numbers.
- **No hero title on app screens.** A breadcrumb in the top bar (`Invoices › New invoice`) replaces a large page title, and it is also the way back.
- **Nothing below 11px.**
- Use weight and size for hierarchy, never a third font or many colours.

## 3. Colour and elevation

- **Three surfaces:** page, subtle (hover, table heads, group bands, footers) and sunken (chips, inset wells). A fourth is a defect.
- **Three text steps:** primary, muted (secondary, labels) and faint (placeholders, disabled). Faint is never body text.
- **Two border strengths:** a hairline for structure, and a stronger one for control outlines.
- **One accent colour.** Use it only on the primary button, links, toggles, focus rings and the selected-row fill. Everything structural stays neutral. An accent-coloured table header or card border is wrong.
- **Four status roles plus neutral:** ok, warn, bad and info, each with a soft fill and a line colour.
- **Rough distribution:** about 60% neutral surface, 30% secondary, 10% accent.
- **Elevation, in order:** a border first, then a soft shadow. Cards are flat (border, no shadow). Popovers and menus get a small shadow, and modals a larger one. That's three steps in total.
- **Three radii:** controls about 4px, cards about 6px, modals about 8px.
- **Contrast:** at least 4.5:1 for text and 3:1 for UI and focus (principles §6).

## 4. Status and booleans

- **Status is a dot or ring plus the word**, never a coloured pill alone:
  not started = dashed ring · in progress = half-filled ring · done = filled circle with a check ·
  partial = faded half ring · failed or cancelled = filled circle with a cross.
- **A boolean is a check plus the word, or a dash plus the word.** Never show a boolean through a workflow pill, which leads to an active customer reading "Approved".
- **In grouped lists, name the state once per group**, not on every row.
- Show a status column only when the current view mixes statuses.

## 5. Icons

- **One icon set, used consistently** (for example Lucide, 14–16px, stroke 2, `currentColor`).
- **Labels stay.** Icons sit beside labels, not in place of them. Icon-only buttons are allowed only in a toolbar, with a tooltip and an `aria-label`.
- Give each nav item, tab, toolbar button and form-section header one icon, and put one icon above the copy and button in every empty state.

## 6. Tables and registers (lists of records)

1. **Layout:** left-align text and right-align numbers and money. Headers align with their cells. Secondary text sits under its primary value. Status uses colour plus a word or icon.
2. **Anchors:** sticky headers. Pin the selection column and the identifying column. Row hover must not shift the layout. Rows are borderless, separated by a faint inset line.
3. **Control:**
   - **Search:** live, debounced 300ms.
   - **Row actions:** in an inline menu.
   - **Bulk selection:** checkboxes with select-all and an indeterminate state.
   - **Sorting:** every data-column header sorts on click, Enter or Space. Show the direction, set `aria-sort`, use a comparator that fits the type, and sort the **full** result set, not just the page.
4. **Lifecycle filters:** visible text tabs with an underline or pill above the table, not a dropdown. Each tab has a count and its icon. Default to the user's own actionable queue. Past about 6 tabs, group the list or move the tabs into the side nav.
5. **Safety:**
   - Keep search, filters, sort, page and columns in the URL, so Back restores the view.
   - Empty states have an icon, a label and a next action.
   - A destructive action confirms by naming the record or count.
6. **Flexibility:** a column picker, saved filter presets, mobile behaviour that keeps the primary data and actions, and full keyboard operation.
7. **Pagination and export:** always show pagination: the range, the total, page X of Y and a page-size picker. Search, counts, sort, Copy and Export all cover the **full** matching set. Copy and Excel sit top-right in the toolbar. Export only the visible columns, in display order, and neutralise spreadsheet formula prefixes.
8. **Group bands** are rows of the same table (same columns), not nested tables or cards. If a band's numbers cover only the loaded page, say "on this page".
9. **Bulk buttons name their scope:** "Submit 1,284 of 1,302", not "Submit".

## 7. Forms

- Every input has a visible label. Placeholders are only for format hints.
- Use as few fields as possible (Conway's Law). Smart defaults and autofill.
- Validate on blur and clear the error as soon as it's fixed. Errors say what to do. Never block typing.
- Use one column for most forms, and group related fields under section headers.
- **File upload:** the button opens the native file chooser directly, with no intermediate dialog. Choose the file first, then do any preparation. Cancelling creates nothing. Show progress, errors and retry inline.

## 8. Dialogs, drawers and pages

- Pick the lightest surface: edit inline for one field, a slide-over or modal for a short task, a page for anything with its own URL or many steps.
- **The dialog header is the only header.** Don't draw a second card header inside it.
- **Have exactly one primary button, and only when it does something.** Its label states the decision ("Import 1,847 valid rows", not "Proceed" or "OK"). Destructive and secondary actions go on the left and the primary on the right.
- A multi-step dialog uses a one-line stepper (`1 Choose file → 2 Validate → 3 Import`).
- The outcome block says what happened in one sentence, then the counts, then *where* (which rows or sheets failed).
- **Settings:** each panel has its own URL. Use one toolbar holding Save, and don't stack toolbars.

## 9. Feedback and loading

- **Under 100ms:** show nothing. **Up to 1s:** show an inline spinner. **Longer:** show a skeleton in the final layout.
- Give immediate local feedback on input. Optimistic updates are fine only when they're reversible and low-risk.
- **Never show a financial save, approval, payment, deletion or upload as done before the server confirms it.**
- Background jobs show their state in the list itself (status column, gated actions). The confirmation copy says the result arrives later.
- Announce status messages (`aria-live`) without moving focus.

## 10. Copy

- Headings are short. Skip subtext when the heading, fields and actions already explain the screen. Keep helper text only when it prevents an error, explains a rule or makes a destructive action safe.
- Buttons start with a verb ("Approve invoice"). Never use "OK", "Submit" or "Proceed".
- Errors never blame the user, and always offer a way to recover.
- **Never show internal names:** project, source-system or migration terms, in labels, messages or empty states.
- **Never show internal record IDs** (database keys, UUIDs, run IDs) on screen, in exports or in confirmations. Use the document number, or the record's name, or "Draft {type}" when it has no number. Business codes such as SKU, tax IDs and GST/VAT numbers are fine; label them as codes.

## 11. Charts: choose by the question

**First ask: does this need a chart at all?** A single number with its comparison (target, last period) is often clearer as plain text (principles §5, anchoring).

| The question the user asks | Chart |
|---|---|
| One number, and is it on target? | Number + delta vs target or previous. Add a bullet bar (actual vs target vs forecast) if it helps |
| Are we past the line? (coverage, runway, pacing) | Segment or arc gauge, coloured by zone |
| How far along is a share? | Ring or progress bar (≤ 3 rings) |
| Which way is it moving? | Sparkline (small) or line chart (large) |
| The same over time, as discrete periods | Column bars, latest highlighted |
| Signed movement (in vs out, gain vs loss) | Positive/negative bars |
| What is it made of? | Stacked bar (best) · donut only for ≤ 5 parts · treemap for many parts |
| Who is biggest? | Horizontal ranked bars, sorted |
| Over or under plan, per item? | Variance bars around zero |
| How did we get from opening to closing? | Waterfall |
| Where do we lose people or items? | Funnel |
| Where are we in a process? | Steps / stage track |
| Deadlines or SLA | Due-date list, countdown, tick meter with zones |
| When does it happen? | Calendar heatmap (weeks × weekdays) |
| Status per day | Uptime strip |
| Before vs after, per entity | Slope chart |
| How are values spread? | Histogram / dot histogram; range dots per group |
| Relationship between two measures | Scatter |
| Deep analysis (zoom, many series, axes) | A full charting library, on its own page, not on a card |

**Chart rules**
- **One chart, one question.** Write the question as the chart's title or label.
- **Small charts on cards, large ones on pages.** A dashboard card is a number plus at most one small chart.
- **Colour:**
  - Series use a fixed, colour-blind-safe order. Don't reorder it. Past 6 series, fold the rest into "Other" in neutral grey.
  - A single meter uses one calm colour, and turns to the "bad" colour only when the reading is bad, with a line saying why.
  - Zones are good, at risk, breach. Ordered buckets (ageing 0–30 … 90+) use a sequential risk scale.
  - Unfilled parts use a soft tint, not opacity.
  - Never use colour alone; label it or add a legend (WCAG 1.4.1). Chart marks need 3:1 contrast (1.4.11).
- **Numbers:**
  - Use the locale's format and one unit system per screen (never mix lakh/crore with million).
  - Use compact units on charts and full values in tooltips and tables.
  - Deltas are signed (+4.1%).
- **Honest framing:** bar axes start at zero, and no 3D, dual axes that mislead, or cherry-picked ranges (principles §5).
- **Every chart has** a loading state, an empty state ("No invoices this month"), an error state, and a text alternative or a data table for screen readers.
