# QA Session Traceability

> Living document — update during implementation, not only at the end.

## Task summary

Restore Monthly bill editing. Double-click on a bill, including a recurring one, should show name, amount, and account on the row.

## Work type

[x] Personal app — hostess / finance-hub

## QA tier

**Tier:** 1 — localized layout fix in the existing Monthly row. Same repair already made in the old sparkkeeping copy of this app.

## User intent (verbatim)

"can you check how we fixed the edit function for the pensive app in Sparkkeeper? I need it fixed for Pensive since I am trying to edit a recurring bill and it's broken"

"it could be in the sparkkeeping workspace since that's the old version"

## Acceptance criteria

- [x] AC-1: Double-click a Monthly expense row (recurring or one-off) shows a name field, an amount field, and an account dropdown, each wide enough to use
- [x] AC-2: While editing, the closed-row name, amount, account tag, paid check, and more button are hidden
- [x] AC-3: Closing the row restores that chrome
- [x] AC-4: Salary and extra income edit on the same row. The salary name stays visible. There is no blank row above the fields.

## Verification notes

- Source of the fix: sparkkeeping chat on 21 Oct 2026. `grid-area: unset` cancelled the full-width edit line, so only the account dropdown was visible. The finished layout puts the fields on the row.
- Local page, unsigned, with a sample December month: double-click on a recurring Internet row showed name, amount, and account dropdown. Changing the name saved on the bill and left it recurring. Closing the row brought the label back.
- Money in: opening Salary shows the name, the amount, and Starts on one row. Extra income shows name, amount, and the recurring control on one row. Closing Salary restores the label and the amount.

- Money in alignment: Salary and extra income share `--edit-name-col` and `--edit-amt-col` on desktop, so the name, amount, and third control start at the same x position in both rows. At 390px both rows stay inside the card.

- Paid button: one tap, no modal. Unpaid selection shows Paid (check_circle) and marks paid. Paid selection shows Not paid (remove_done) and marks unpaid. A mixed selection shows Paid. Checked locally with `save()` stubbed. Linked payables still sync through `toggleDone`. The unused Mark As modal and its functions were removed.

## Files touched

- `design-system/monthly.css`
- `index.html` — extra income row class
- `.cursor/qa/session-traceability.md`

## Regression risks

- Three-up period cards and the phone layout both set their own row grid. The expanded rule has to win in both, including the cell named `main`.
- Salary keeps its name while editing. Bills and extra income replace the closed label with the field.
- `display: contents` on the edit wrap makes the inputs grid items. A later `> *` reset must not clear their grid areas.

## Status

Verified locally. Tier 1, so Rose was not run. Signed-in Firebase data was not edited.
