# Known issue register

| Ref | Area | Status | Summary |
|---|---|---|---|
| KI-1 | FAB iOS All Events | open (pilot) | Portal +11 (25 Nov 2026) and +12 (26 Nov 2026) vs verified report (4191 on 26 Nov). Waiting for 26 Nov exports, the verified report, extra exclusions and the sheet-check choice. See docs/clients/fab.md. |
| KI-2 | Event reports | by design | AppsFlyer revises past days slightly; previous-day mismatches are warnings for built-in recipes. |
| KI-3 | Mayfair decks | needs input | The "Targeting" table needs a region breakdown or ad sets named West Bay / Geo-target Doha. |
| KI-4 | ATC Frequency | by design | Frequency shows '-' when reach is 0 (the hand-made deck showed 0.00). |
| KI-5 | Staging | gap | No staging service; use Render preview environments for fix PRs (docs/ai-support.md). |

- 2026-11-28: Agent PR test status stuck on "pending" with a fine-grained token (no Checks permission). Fixed by falling back to Actions runs, then commit statuses. See docs/fixes/2026-11-28-checks-fallback.md.
- 2026-12-07: FAB AppsFlyer exports submitted as a Campaign report crashed with KeyError '_excluded'. Now blocked with a message naming 'Daily app-event report', and refused at submit. See docs/fixes/2026-12-07-appsflyer-as-campaign-report.md.
<<<<<<< HEAD
- 2026-12-07: FAB IOS-PLT CASA sheet check always failed (expected one table; the team's sheet has a block per campaign). Now checks the Conventional and Islamic blocks, and the dashboard export fills Impression, Clicks and Installs. See docs/fixes/2026-12-07-casa-sheet-blocks.md.
=======
>>>>>>> f685024410ef338cfcedd9eafbe3a6d7858947bb
