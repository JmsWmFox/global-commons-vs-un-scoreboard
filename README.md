# The Global Commons vs The UN — Scoreboard

A standalone, single-file browser accountability app. It compares named principle references and advice with attributed UN decisions, then records alignment, mixed trade-offs, impacts, rationale, and source text.

## Run locally

Open `index.html` in a modern browser. No build step, dependencies, account, or network connection is required. If your browser restricts storage for local files, serve this folder with any static file server and open the local address.

## Use

- Filter the ledger by local, national, regional, or global tier.
- Add decisions with the principle advice and UN outcome side by side, plus honored/traded-off principles, beneficiaries, harms, actor positions, rationale, and sources. The app does not preload a formal principle catalog.
- Record a separate alignment category and (optionally) a manual 0–100 reconciliation score. A score is accepted only with an assessed category, rationale, and source/evidence text. Votes do not calculate the score.
- Review the overall reconciliation score and local-day score. Both use an equal-weight arithmetic mean rounded to the nearest whole point and include only non-demo entries with a numeric score, assessed category, rationale, and evidence text. The daily score is unavailable when no eligible decision exists for the browser's local date.
- Schedule events with the inline form.
- Toggle event reminders and download an individual `.ics` file or all selected upcoming reminders.
- Export the record as JSON or Markdown; export contacts as vCards; use Print / PDF for a printable view.
- Use **Download app** to save a standalone `.html` copy of the app. It is not an installer or a data export; it runs offline in a browser. Changes remain in that browser and do not sync with the live site.
- Choose English, French, Spanish, Arabic, or Persian. Arabic and Persian use right-to-left layout.
- Reset returns the app to the original sample data and removes saved changes.

Records created in the app are stored in the browser's local storage. Export a JSON backup before clearing browser data or switching browsers. The score method and basis are included in JSON and Markdown exports. Source text is user-entered and not independently verified. Demo scenarios and seeded events and organization contacts are synthetic illustrations, not factual assessments; replace them with verified data before relying on or sharing them. Demo and real entries are never blended in the overall score.
