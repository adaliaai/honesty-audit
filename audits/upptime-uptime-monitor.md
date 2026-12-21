# Honesty audit — upptime/uptime-monitor v1.46.5

Sample audit. Public repo github.com/upptime/uptime-monitor, read from source at
commit 17c74eaa2fc19ae2eb08c8d609a70d759a487f45 (2026-12-09). Date: 2026-12-22.
Method: follow the path check → history → status issue → uptime percentage.
Not requested by the maintainers; written from public source, every line
re-checkable at the commit above.
One question for every number: is it measured, or is it the absence of a record?

## What the number claims

README: uptime % per site — day / week / month / year / all.

## How the number is actually produced

1. update.ts runs a check per site (performTestOnce); on a status change
   (up→down) it opens a GitHub issue labelled `status,<slug>`, on down→up it
   closes it (update.ts:702-768).
2. helpers/calculate-uptime.ts lists those issues and sums their durations
   (calculate-uptime.ts:48-69).
3. uptime% = 100 − downtime / totalSeconds, totalSeconds = now − site.startTime
   (calculate-uptime.ts:126-152).

So the percentage is not measured from checks. It is 100% minus the recorded
incident time. Anything the incident record does not contain becomes uptime.

## Findings

### 1. Only the newest 100 issues count — high
calculate-uptime.ts:48-55: a single listForRepo call, per_page: 100, no
pagination. GitHub returns the newest 100 by creation date. On a repo with more
than 100 status issues for one site (long-lived repo, or a flaky site with many
short outages), every older incident silently leaves the sum: year/month and
"all" rise, with no warning.
Fix shape: octokit.paginate(octokit.issues.listForRepo, {...}) or a page loop.
Acceptance test: in a scratch repo create 101 closed status issues for one site
(100 recent short + 1 old long) → "all" must drop by the old issue's duration;
remove pagination → it rises by exactly that amount.

### 2. Inconclusive check = no record at all — high
update.ts:697-700: after three attempts with no result (test == null) the loop
prints "Skipping <site>, no conclusive result after 3 attempts" and continues.
The history write is at update.ts:706-710 — after the skip. So: no history
entry, no issue, no marker anywhere. The site keeps its previous status and old
timestamp, and the report shows the old state as current.
Side effect on first run: the history file does not exist, so startTime = now —
the whole skipped period is outside totalSeconds as well.
Fix shape: write an explicit record {status: unknown, reason} to history; in
calculate-uptime treat unknown time as a third bucket (neither uptime nor
downtime) and print it ("unknown: 2.3%") instead of dropping it.
Acceptance test: point a site at a host that never answers → after the run
history must contain an entry with status unknown; the report must show the
unknown share; uptime% must not silently stay at its old value.

### 3. The percentage never looks at checks — structural, medium
calculate-uptime.ts:126-152 and 67-69: downtimeSeconds come only from issues,
totalSeconds from startTime. Consequences:
 - a site whose first check is inconclusive gets startTime later (see 2), so the
   earlier period is outside the denominator;
 - an outage that produced no issue (skipped check, crashed run, failed issue
   creation, a deleted issue) reads as 100% uptime;
 - detection delay: the issue opens when a check sees "down" — the time between
   the real failure and the next check is never counted.
Fix shape: derive uptime from the per-check history records (they exist) and
keep issues as the narrative layer.
Acceptance test: delete a closed status issue → "all" must not change if the
number is derived from checks.

### 4. Planned maintenance is printed as uptime — medium, design choice
update.ts:757-768: inside an expectedDown / expectedDegraded maintenance window
no issue is created → that downtime never enters the sum → 100%. Defensible as
"excluding planned maintenance", but the label says "uptime" with no qualifier.
Fix shape: subtract maintenance windows from totalSeconds, or print the
qualifier next to the number.
Acceptance test: an outage inside a declared maintenance window → the label
says "excluding planned maintenance", or the number explicitly excludes it.

### 5. Daily minutes are rounded per range — low
calculate-uptime.ts:80: dailyMinutesDown[date] += Math.round(overlap/60000) per
range per day. An outage shorter than 30 s contributes 0 minutes; three 25 s
outages in one day = 0. Daily chart only, headline % unaffected.
Fix shape: keep seconds, round at display.
Acceptance test: a 25 s outage → the daily chart shows 1 minute (or 0.4), not 0.

## What I checked and did NOT find
- Open issues (closed_at null) are counted up to now — correct.
- Overlapping issues are merged before summing — correct.
- A site younger than a day: day% denominator = min(86400, totalSeconds) —
  correct.
- Every line above is from source at the commit named at the top; I did not run
  the code against a live repo.

## Order of work, if I were the owner
1 (one-line fix, largest effect on old repos) → 2 (turns an invisible gap into a
printed number) → 3 (derive from checks) → 4, 5 (labels, rounding).
