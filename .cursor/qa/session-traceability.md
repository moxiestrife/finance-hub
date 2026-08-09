# QA Session Traceability

> Living document — update during implementation, not only at the end.

## Task summary

1) Desktop scroll: sticky side rail + document scrollbar on browser edge.
2) Eric month cursor: login / Monthly re-entry was jumping to May because `homeDefaultPeriodId` picked the oldest unpaid period across all history, and empty-month Monthly renders re-poisoned `homePeriodId` via period nav.
3) App bar min-height reserves scope-toggle row so header height is stable with or without Just me / Household.

## Work type

[x] Personal app — hostess / finance-hub

## QA tier

**Tier:** 2 — Home/Monthly period cursor behavior (multi-path: login, tab switch, empty month)

## User intent (verbatim)

1. "can you fix the left panel on web so it's not scrolling with parent?"
2. "a verttcal scrollbar appeared in the content area. It should be on the right end of the browser and not in the container window, and should only appear when scrolling."
3. "can you also check Eric's view. Seems when he logs in the view defaults to May and when he goes back to monthly, goes back to may"
4. "Can you also fix the headers seems the height is different when there's a toggle… min height to assume there's a toggle"
5. "okay seems good now. please ship"

## Acceptance criteria

- [x] AC-1: Side rail stays put while content scrolls
- [x] AC-2: Scrollbar on browser edge; only when content overflows
- [x] AC-3: Eric login defaults to nearest month with data to today (not oldest unpaid / May)
- [x] AC-4: Navigating to another month then leaving & returning to Monthly does not yank back to May
- [x] AC-5: Empty-month Monthly create-flow does not invent a cursor in another month via period nav
- [x] AC-6: Elly fortnightly Home/Monthly cursor still prefers unpaid within the preferred month
- [x] AC-7: App bar height matches with or without scope toggle

## Files touched

- `design-system/app.css` — sticky rail; document scroll; app-bar min-height
- `design-system/home.css` — `#tab-home` overflow visible
- `design-system/components.css` — desktop app-page overflow visible; scope height token
- `design-system/tokens.css` — `--app-bar-control-height` / `--app-bar-min-height`
- `index.html` — `homeDefaultPeriodId`, `homeResolvePeriodRef`, `shiftHomePeriod` null guard, clear `homePeriodId` on budget user switch
- `.cursor/qa/session-traceability.md`

## Regression risks

- Home default when current calendar month empty (should land on latest ≤ today)
- Monthly empty-month period nav label (“No period”)
- Impersonate Eric / back to Elly cursor reset
- Elly multi-period unpaid preference within month

## Status

Rose: **PASS WITH NOTES** ([Rose](3f0f177d-d2c6-4662-9d74-fb9d4241809d)). Follow-ups applied. Shipped to `main` for GitHub Pages.
