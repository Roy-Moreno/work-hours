# Roadmap — work-hours

## CHORE: Hosting on GitHub Pages

**Summary**
- Why: PWA must be served over HTTPS to install on phone.
- How: Public repo Roy-Moreno/work-hours, Pages from `main` root → https://roy-moreno.github.io/work-hours/
- Advantage: Free, no build step, every push to `main` redeploys.
- Disadvantage: Repo must stay public on free plan.

**Status:** Done

**Tasks**
- [x] Connect remote and push `main`
- [x] Make repo public
- [x] Enable Pages on `main`
- [ ] Install app on phone and smoke-test
- [x] Remove stray nested `work-hours/` duplicate folder

**Caution**
- `sw.js` is network-first, so online phones get updates on next load; bump `CACHE` (`wh-v1`) only when the asset list changes.

## FEATURE: In-app help

**Summary**
- Why: Home screen has many buttons; user unsure what to press.
- How: "?" in top bar → sheet with TL;DR + collapsible section per tab, current tab expanded; auto-opens once on first launch.

**Status:** Done

**Tasks**
- [x] Help sheet + "?" button
- [x] First-run auto-open
- [x] Test in browser preview
- [x] Commit and push to Pages

## FEATURE: Vacation pay and yearly balance

**Summary**
- Why: Vacation days are limited per year and paid; sick days not necessarily paid. App treated both as unpaid labels.
- How: Vacation day paid at regular start→end hours, added to salary stats; yearly quota + per-year adjustment in Settings; home shows remaining days. Sick days counted, unpaid.

**Status:** Done

**Tasks**
- [x] Settings: yearly quota + per-year adjustment
- [x] Vacation pay in salary stats
- [x] Balance on home + breakdown on sheet
- [x] Help text updated
- [x] Commit and push to Pages
- [x] ~~Set real yearly quota in phone Settings~~ (replaced by monthly accrual)

**Caution**
- Balance is per calendar year, not employment year. Carried days go in the per-year adjustment field.
- Half-day vacation not supported (a day is all or nothing).

## FEATURE: Academic pay period

**Summary**
- Why: Payroll months run 24th → 23rd and are named by when salary arrives (July pay = 24/6–23/7). Report deadline changes every month.
- How: All calculations by pay period (`periodStart`, default 24; 1 = calendar). Sheet has a view-only calendar toggle. Deadline set per month from the Finish screen; Settings day is the fallback.

**Status:** Done

**Tasks**
- [x] Period-aware month helpers + deadline by real date
- [x] Range shown in sheet / finish / home / report text
- [x] Calendar as sheet view only (no effect on calculations)
- [x] Per-month deadline (Finish header + home alert)
- [x] Help + README
- [x] Commit and push to Pages

**Caution**
- Changing `periodStart` re-buckets days; submitted flags stay keyed by month name. Set it once.

## FEATURE: Paid / unpaid holidays

**Summary**
- Why: System holidays can be paid (e.g. election day) or unpaid; vacation can be signed on unpaid ones.
- How: Day types "חג בתשלום" (paid, not deducted) and "חג ללא תשלום"; vacation on a holiday = mark "חופש". Marked manually monthly per payroll email.

**Status:** Done

**Tasks**
- [x] Split holiday type, pay paid holidays at regular-day hours
- [x] Stats, badges, legend, editor
- [x] Help + README
- [x] Commit and push to Pages

## FEATURE: Visible report deadline

**Summary**
- Why: Deadline moves every month; user wants it obvious on home and in the sheet.
- How: Strip with date + days left (violet → orange ≤5 days → red late → green done) on home and sheet; deadline day framed violet with badge.

**Status:** Done

**Tasks**
- [x] Strip on home + sheet, replaces 5-day alert
- [x] Highlight deadline day in sheet (pay + calendar views)
- [x] Legend, help, README
- [x] Commit and push to Pages

## FEATURE: Per-day times for future days

**Summary**
- Why: Planned hours differ per day (e.g. 5h Sunday, 6.5h Monday); step 1 of Finish only had one start/end for all days.
- How: Each future-day row gets its own start/end + hours. Global start/end stay and update every row not edited by hand; button shows days + total hours.

**Status:** Done

**Tasks**
- [x] Per-day start/end in Finish step 1
- [x] Global pair keeps applying to rows not edited by hand
- [x] Fix Finish header deadline link inheriting round-button style
- [x] Help + README
- [x] Commit and push to Pages

## FEATURE: Monthly vacation accrual

**Summary**
- Why: Real policy is 0 days at year start, +1 per month, unused days carry over between months, but not to the next year. Yearly quota model didn't fit.
- How: Settings: balance from payslip + "as of end of" pay month + monthly accrual (default 1). Balance = opening + accrual × months since − vacation days after that month (planned ones included). Resets to 0 at the start of each pay year (January's pay month).

**Status:** Done

**Tasks**
- [x] Replace yearly quota / per-year correction with accrual model
- [x] Home shows "יתרת חופש: X ימים (אחרי N מתוכננים)"
- [x] Breakdown line under balance: opening · +accrued · −taken · −planned dates (wording was confusing)
- [ ] Commit and push breakdown line
- [x] Hint text for opening hours balance field
- [x] Align form fields (wrapped labels, select height, right-aligned time/number, per-day rows)
- [x] Help + README
- [x] Commit and push to Pages
- [x] Yearly reset: unused days don't carry into January's pay month
- [ ] Enter real balance from payslip on phone

**Caution**
- Accrual is credited at the start of each pay month. Old `vacQuota`/`vacExtra` stay in stored settings but are unused.

## BUGFIX: Bug sweep (Dec 2026)

**Summary**
- Why: User asked for a full pass over the app to find and fix bugs.
- How: Exercised clock in/out, editor, sheet, finish wizard (distribute, submit, post-submit drift, carry), WhatsApp import, deadline dialog in the preview; fixed what broke.

**Status:** Done

**Tasks**
- [x] Forgotten clock-out from a past day no longer counts as live hours / pay
- [x] WhatsApp import: dotted times (8.30-16.00), "חג ללא תשלום", dated lines with year
- [x] Double-tap cancel no longer leaves an empty day record
- [x] Deadline dialog text (strip is always visible)
- [x] Commit and push to Pages

## BUGFIX: Report filled without actual hours shows as a deficit

**Summary**
- Why: Filling only "דיווח למערכת" for a past day left actual hours empty, so the whole day became hours owed.
- How: On save the editor asks whether these hours were worked and copies them to actual; "✔️ עבדתי בשעות האלה" button does the same for days already saved.

**Status:** Done

**Caution**
- Not automatic on purpose: a planned (future) report that was not worked must stay a deficit.
