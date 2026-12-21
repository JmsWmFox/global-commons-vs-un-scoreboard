# Design system

## Surface

The app is an operational dashboard for reviewing and updating a Commons-versus-UN decision ledger. It prioritizes an immediately scannable scoreboard and a comparison-first record, with the event calendar and organization contacts close at hand.

## Visual world

- **Color strategy:** restrained, dark UN-blue foundations with a cool slate structure. Brass identifies the primary action and Commons emphasis; pale blue marks navigation and supporting controls; green and amber distinguish impact states.
- **Core colors:** ink `#071827`, raised ink `#0b2031`, panel `#10283a`, hover `#17364b`, paper `#f0f4f6`, text `#d3dee4`, muted `#a9bac5`, blue `#8bc7e6`, brass `#f0c978`, green `#a9d8bd`, coral `#f0aaa0`.
- **Typography:** system sans stack (`Segoe UI`, `Helvetica Neue`, Arial) for reliable, compact dashboard reading. Tabular figures are used for counts and dates.
- **Material and structure:** a blue institutional field, thin slate ledger rules, squared 4px control corners, and direct labels. Avoid ornamental glows or unnecessary containers.

## Layout

- A narrow masthead carries identity, language, print, and reset controls.
- The opening thesis and export actions lead directly to a four-measure scoreboard.
- The primary workspace pairs the deliberation ledger with the chronological event calendar and contact directory.
- At tablet widths the introduction stacks; at mobile widths the content becomes a single column and score measures reduce to two columns.
- Arabic and Persian switch the document to RTL while retaining familiar native control affordances.

## Components and states

- Buttons share one border, corner, hover, pressed, disabled, and focus treatment. The brass primary action is reserved for adding a record or event.
- Ledger entries use a compact tier/date line, decision title, note, and four aligned facts: Commons vote, UN vote/veto, UN outcome, and impact.
- Tier filters expose the selected state through `aria-pressed` as well as color.
- Add-record and schedule-event forms expand inline, validate through native form semantics, and report status through live regions.
- Events are chronological, with a visible reminder checkbox and individual ICS action; the bulk calendar export enables only when an upcoming reminder is selected.
- Contact records use explicit illustrative-only notices and provide individual vCard downloads.

## Accessibility and data integrity

Semantic landmarks, a skip link, visible keyboard focus, readable body contrast, reduced-motion handling, live status messages, and print styles are built into the surface. Seed content is marked illustrative. No live UN or organization data is implied.
