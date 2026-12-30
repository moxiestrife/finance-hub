# QA Session Traceability

## Task summary

Monthly bill and savings rows share tick, menu, Edit, Calculate, drag, and Recurring/Variable behaviour. General Savings stays recurring on its pay period and copies into the next month.

## Work type

[x] Personal app: hostess / finance-hub

## QA tier

**Tier:** 2. Monthly row interactions, savings parity, and a production push after QA.

## User intent (verbatim)

"okay looks good QA and then when all good, push to prod"

Earlier in this work:
"i cant seem to drag rent under water."
"also looks like it allows for me to drag it to variable but it doesnt stick."
"Savings section also needs to work like the bills line with the same functions."

## Acceptance criteria

- [x] AC-1: Tick circle marks paid or unpaid and does not open the menu.
- [x] AC-2: Row click and the dot menu open the action menu. Ctrl and Shift multi-select.
- [x] AC-3: Calculate is disabled for one row. Edit is in the menu and opens that row.
- [x] AC-4: Drag reorder sticks, including a drop into Variable for bills and savings.
- [x] AC-5: Savings rows use the same functions as bill rows.
- [x] AC-6: General Savings cannot be deleted, moved to another period, or set to Variable. Next-month copy keeps the General Savings amount.

## Verification notes

Local page at `http://127.0.0.1:8765/index.html?v=qa-prod1`. Firebase writes stubbed. Local budget restored after the checks.

- Rent tick marked paid and the menu stayed closed.
- Rent row click opened the menu. Calculate was disabled. Paid showed Not paid. Edit opened the Rent fields.
- Ctrl-click added Water. Calculate enabled for two rows.
- Rent dropped onto Water. Rent became Variable and sat under Water. Sort chip showed Custom order.
- Holiday tick marked done and the menu stayed closed.
- Holiday dropped onto Emergency and stayed in Variable.
- General Savings dropped onto the Variable savings list and stayed Recurring.
- General Savings dropped onto period 2 stayed on period 1.
- General Savings menu: Move, Recurring, and Delete disabled. Edit opened the row with the name read-only.
- `copySavingsGoals` kept a General Savings row even when `recurring` was false, and forced it back to recurring.

Rose first pass: FAIL ([Rose](45774d1d-90fd-4fe4-8a35-d77778740d35)). General Savings could leave Recurring, and month copy kept only recurring savings. Fixed before this local pass.

Rose re-review: PASS WITH NOTES ([Rose](a54e8807-185f-495c-9a3a-d8d9d0208172)). Remaining notes: a mixed delete that includes General Savings still counts that row in the confirm copy, then keeps it.

## Files touched

- `index.html`
- `design-system/app.css`
- `design-system/components.css`
- `design-system/monthly.css`
- `.cursor/qa/session-traceability.md`

## Status

Rose: PASS WITH NOTES. Ready to push the Monthly frontend files. Functions and SETUP.md stay out of this release.
