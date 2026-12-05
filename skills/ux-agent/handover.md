# Developer handover

Source: "How to Communicate Design with Developers" (principles §7).
Fill in every section for each design. Write "N/A, because …" rather than deleting a section.

## 1. Scope and platforms
- [ ] Platforms in scope (desktop web, mobile web, tablet, other)
- [ ] Breakpoints, and what changes at each one (what collapses, hides or moves)
- [ ] Framework and libraries to use (from `stack.md`), plus anything missing

## 2. Technical feasibility
- [ ] Back-end data each element needs (source, fields), and anything not yet exposed
- [ ] Data volume, expected load time, and paging or streaming approach
- [ ] Interactions or components that may be hard to build, with a fallback for each
- [ ] Scalability concerns (large lists, many users, heavy charts)

## 3. Semantic structure
- [ ] Page `<title>` and `lang`
- [ ] Landmarks (header, nav, main, aside, footer)
- [ ] Heading outline (H1→H2→H3, no skipped levels)
- [ ] Reading and focus order

## 4. States (per screen and per component)
- [ ] Empty: message and next action
- [ ] Loading: skeleton, spinner or none, depending on duration
- [ ] Error: copy that says what happened and how to recover
- [ ] Partial, success, disabled, no-permission, filtered-to-zero
- [ ] Other content or interaction states (selected, expanded, dirty or unsaved)

## 5. Variable content
- [ ] Shortest and longest realistic values per field
- [ ] Truncation rules (ellipsis, line clamp, where the full value appears)
- [ ] 1-line and 2-line headings and labels
- [ ] 0, 1 and many items
- [ ] Progressive disclosure: what's hidden by default, and how users reveal it

## 6. Naming
- [ ] Component names, and which existing components are reused
- [ ] Tokens and CSS variables used (no new raw values)
- [ ] File and folder names

## 7. Placeholders
- [ ] Avatars, images, default backgrounds, missing-value text ("—", "Not recorded")

## 8. Units and resizing
- [ ] Type in rem, layout in relative units
- [ ] Behaviour at 200% zoom and 320px width
- [ ] Browser support

## 9. Assets
- [ ] Icon set and format (SVG)
- [ ] Image formats and optimisation

## 10. Accessibility (WCAG 2.1 AA)
- [ ] Contrast: text ≥ 4.5:1, UI and focus ≥ 3:1
- [ ] Full keyboard path, visible focus, no traps, shortcuts listed
- [ ] Labels and accessible names for every control, and alt text for non-text content
- [ ] Errors in text with a suggested fix. Financial, legal and data actions confirmed or reversible
- [ ] Status messages announced (`aria-live`), not colour-only
- [ ] Reduced-motion behaviour
- [ ] Localisation: text expansion, date and number formats

## 11. Microinteractions
- [ ] Transitions: property, duration, easing
- [ ] Hover, focus, pressed and touch differences
- [ ] Complex interactions to prototype first
- [ ] Optimistic vs confirmed updates (never show a financial action as successful before the server confirms it)

## 12. Success measurement
- [ ] SMART goal
- [ ] HEART dimension, signal and metric, and how it will be tracked
- [ ] Post-launch check (SUS or NPS survey, task-completion test)

## 13. Open decisions
- [ ] Places where the design needs something the stack lacks, or conflicts with a repo rule. Give a recommendation for each.
