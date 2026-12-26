# Honesty audit — SelmiAbderrahim/pulsy.org — SLA reports

Public repo github.com/SelmiAbderrahim/pulsy.org (AGPL-3.0), read from source at
commit 1fb4e02ca9a46d34502644d82f1fca53a8596abd (master, 2026-12-23). Date: 2026-12-26.
Method: follow the path check → check log → stats → SLA report model → PDF, monthly
email, CSV/JSON export.
Not requested by the maintainers; written from public source, every line re-checkable
at the commit above.
One question for every number: is it measured, or is it the absence of a record?

## What the number claims

docs/sla-reports.md: "Check success percentage is `up checks / all recorded checks`,
rounded to two decimal places … No recorded checks means unknown, never 0% or 100%.
Paused intervals and missing observations are not inferred as successes."
The report also shows average and p95 duration, daily rows, and incident downtime.

## How the number is actually produced

1. apps/server/src/services/uptime/stats-service.ts:198 —
   `uptimePercentage = checkSuccessPercent(successfulChecks, totalChecks)`.
   checkSuccessPercent (stats-service.ts:62-63) = `total > 0 ? Math.round(up/total*10000)/100 : null`.
   totalChecks = logs.length (stats-service.ts:168) — the number of uptimeCheckLog rows
   that exist inside [from, to]. Nothing asks how many checks should have existed.
2. The window (sla-report-service.ts:66-89, resolveWindow): `days` → now − days·24h .. now;
   `range` → a calendar month.
3. Daily rows (stats-service.ts:333-368, getMonitorDailyUptime): the same logs bucketed by
   UTC date; only dates with at least one log are returned.
4. The report model (sla-report-service.ts:48-64, SlaReportModel) carries stats, incidents,
   incidentList, dailyUptime — and no coverage field: no expected check count, no first/last
   observation, no number of days observed.
5. PDF (renderSlaReportPdf, sla-report-service.ts:204): headline percentage (line 242),
   "Check success" (243), basis line (244), then total/successful/degraded/failed counts
   (249-253). Email (renderSlaReportEmailHtml, 310): uptime (333), degraded checks (334),
   incident count (335) — total checks is not in the email at all.

So the percentage is a ratio over whatever records exist. Missing records do not lower
it; they leave the denominator.

## Findings

### 1. A window with almost no data still prints one confident percentage — high
A 30-day report on a monitor that was paused for 29 days and ran one successful check
prints "Check success 100.00%" under the Period line (2026-11-26 – 2026-12-26), with
"Total checks: 1". The basis line defines the ratio (successful recorded ÷ all recorded);
it does not say how much of the period the ratio covers. One recorded check becomes the
uptime of the whole period — exactly the claim the docs say the product never makes
("missing observations are not inferred as successes").
Retention sharpens it: CHECK_LOG_RETENTION_DAYS defaults to 30 (docs) while
GET /api/reports/sla/:id.pdf accepts days 1–366 (apps/server/src/reports/sla-report-route.ts:18).
A 366-day report after 30-day retention prints a 366-day Period and a percentage computed
from the retained tail only; the docs warn the operator to review retention, the report
itself says nothing about what part of its own period it covers.
The email is the barest form: uptime + degraded checks + incident count, no denominator
of any kind (sla-report-service.ts:333-335).
Fix shape: put coverage next to the percentage — observed days / window days (or recorded
vs expected checks from the monitor interval): "Check success 100.00% — 1 check, 1 of 30
days observed". When coverage < window, say it; do not print a bare period percentage.
Acceptance test: monitor checked only on the last day of a 30-day window → PDF, email
and JSON export all state coverage (1/30 days), not only the percentage.

### 2. The monthly email's "Download full PDF" link does not lead to the report it was sent with — medium
renderSlaReportEmailHtml:315 — `const link = slaReportPdfUrl(model.uptimeMonitorId, model.windowDays)`
 `/api/reports/sla/<id>.pdf?days=31` (slaReportPdfUrl, sla-report-service.ts:193-196).
The route's `days` is a rolling window ending at request time (resolveWindow kind "days",
sla-report-service.ts:70-78, periodLabel "31d").
The email says "Here is your SLA report for <monitor> (2026-11)." and links
"Download full PDF"; clicking it later returns a different window (e.g. 26 Nov – 26 Dec),
different numbers, and a period label of "31d" instead of "2026-11".
docs/sla-reports.md does say the link "opens the authenticated on-demand PDF route rather
than a permanently stored monthly attachment" — but the reader of the email does not read
docs, and the link text claims the full PDF of this report. The route has no from/to form,
so the link cannot point back at the month.
Fix shape: drop the link in monthly emails (the PDF is attached), or rename it to
"Download a rolling 31-day report", or give the route a validated from/to form for a fixed
calendar window.
Acceptance test: click the link in a November email → the PDF's Period reads 1–30 Nov, or
the link text no longer claims to be that report.

### 3. Days with no checks disappear from the daily table; partial days look like full days — medium
getMonitorDailyUptime (stats-service.ts:352-367) returns only dates that have ≥1 log, and
DailyUptimeEntry.uptimePercentage is a non-nullable number (stats-service.ts:25-29), so a
zero-check day cannot be represented. The PDF loops over the returned rows
(sla-report-service.ts:288-289) and prints "date: pct (n)" — nothing marks a missing day.
CSV/JSON export dump dailyUptime as-is.
For a rolling window the first and last UTC day are partial (the window starts at
now − 30·24h, mid-day): "2026-11-26: 100.00% (37)" is six hours of checks printed in the
same shape as a full day.
Fix shape: iterate every UTC date in [from, to]; emit the row with "no data" when there
were no checks; mark the first/last row partial when the window does not start/end at
midnight UTC.
Acceptance test: checks on day 1 and day 30 only → the table has 30 rows, 28 of them
"no data"; a rolling window's first row is marked partial.

### 4. Rounding can print "100.00%" next to "Failed checks: 1" — low
checkSuccessPercent (stats-service.ts:62-63) rounds to 2 dp: 19,999 / 20,000 = 99.995 →
100.00. The PDF prints the headline (line 242) and the failed count (line 253) a few
lines apart; the CSV carries check_success_percentage next to failed_checks.
Fix shape: never round up to 100 when a check failed (cap at 99.99, or show more digits
within rounding distance of 100).
Acceptance test: 19,999 up + 1 failed → the headline does not read 100.00%.

## Verified clean

- No recorded checks → null → "No data for this period", not 0% or 100% (checkSuccessPercent
  total>0 guard; PDF fallback at sla-report-service.ts:242).
- Incident downtime is clipped at the window edges, an open incident ends at window end
  (getMonitorIncidentsForWindow, stats-service.ts:375-408); totals derive from the same
  clipped rows (summarizeWindowIncidents:411-417).
- Degraded is not counted successful; counts keep it separate.
- Window and daily buckets are UTC; the PDF names the display timezone and the UTC bucket
  basis (slaReport.timezoneBasis, slaReport.dailyUptimeUtc).
- PDF text strips control characters and replaces glyphs the built-in font cannot draw with
  "?" and says so (pdfText/hasUnencodable/pdfCharsNote); Arabic labels fall back to English.
- CSV neutralizes spreadsheet formulas in user text and doubles quotes
  (apps/web/src/lib/uptime/sla-report-export.ts, cell()).
- Email HTML escapes every user-controlled value.
- p95 is nearest-rank (ceil(0.95·n) − 1) — a stated definition, not a defect.

## Not checked

- Did not run the app; read from source only.
- Did not audit the History / reliability-goal path (reliability-math.ts — separate model;
  it does carry coveragePercent and unknownMs).
- Did not audit the scheduler, alerting or status pages.

Contact: github.com/adaliaai/honesty-audit
