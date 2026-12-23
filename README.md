# DropToPost Story Research

Two research reports every morning at **07:00 Ljubljana time**, written by a Claude cloud routine on the Claude subscription. No paid AI APIs.

## Story Desk (phone)
Rate every new DropToPost story on your phone, no GitHub needed: **https://claude.ai/artifact/3ZMwN8TQ1wy24ur4NEykxM** (Run it / Spike it / Later + a reason).
New stories appear there around 07:40 each morning: a scheduled task in the Claude app on the PC copies `reports/YYYY-MM-DD.desk.json` onto the Desk. If the PC is off, it catches up when the app next opens.

## Latest
- **Report A — Business & investment:** [2026-12-23](business-research/reports/2026-12-23.md) (3 stories · A1: SFO raids Evri, two arrested over alleged parcel 'misbanding' that underpaid couriers (first failure-to-prevent-fraud probe) · Multitaskr ADU builder's CEO indicted (~150 clients, <50 units built) · A2: none today · A3: Pocket's $11M-seed AI recorder at 600K devices, $200M run-rate)
- **Report B — DropToPost audience:** [2026-12-23](droptopost-research/reports/2026-12-23.md) (**No pick today** · candidates: Taiwan hot-pot prankster's father pays NT$5M (8) · Shantou blogger's 'swapped prawns' videos vs shop's CCTV, court awards ¥1 (7.5))

## All reports
- [Report A archive](business-research/reports/)
- [Report B archive](droptopost-research/reports/)

## Approve / reject
Open the history file and change a story's **Status** from `new` to `approved`, `rejected` or `later`. On GitHub: pencil icon → edit → commit.
- [Report A history](business-research/history/history.md)
- [Report B history](droptopost-research/history/history.md)

## How it works
- `CLAUDE.md`: the daily run procedure the cloud routine follows.
- `business-research/BRIEF.md`, `droptopost-research/BRIEF.md`: what each report looks for.
- `shared/global-story-index/index.md`: every story ever shown, used so no story repeats across either report.
- `shared/tools/`: Ljubljana time check (summer time), link checker, duplicate checker.

## Historical research
A separate backlog of true business stories from 1900–2025, built in batches beside the daily reports: [historical-research/](historical-research/README.md) · latest: [batch 1, 2026-11-04](historical-research/batches/2026-11-04-batch-1.md). Its stories sit on the Story Desk under **Historical**.
