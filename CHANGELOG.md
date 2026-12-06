# Changelog

Every notable change, newest first. Each release moves the Unreleased items under its version.

## [Unreleased]

### Changed
- The README reads plainer, without bold openers or dot separators, and its test count, eval scores, tabs and repo map are up to date
- The keep-awake workflow visits the dashboard every hour instead of every 4 hours, since the app fell asleep between visits
- The dashboard's wording is plainer: no emoji in its labels, no bold label openers, and its caveats as plain sentences with the same meaning. The About tab now says only an error check stops the save

## [1.1.0] - 2026-11-21
Stricter evaluation, two views of risk, a redesigned dashboard, and four data fixes found by checking the numbers.

### Added
- A CI check that a dashboard change keeps every SQL query, data file, safeguard and caveat, run on every pull request
- A link hand check, `python -m shortagesignal.link_check`: a blind sheet of 30 links to test the backtest's automatic route and company comparisons
- A Pipeline health tab on the dashboard: recent runs, the latest data checks, data freshness, and the code and Claude versions behind the numbers
- The run log records the commit of the code each run used
- The risk log saves the drug and event each flag was matched to that day, and the forward test judges flags on them
- The forward test reports 30, 90 and 180 days, each only on flags old enough, and lead time on its own
- The Ask the data eval asks trick questions too: ambiguous ones, false premises and ones the tables can't answer, scored on their own
- The Ask the data tab shows how Claude read each question and how fresh the data is, under every answer

### Changed
- The README's pipeline diagram is four short columns, readable at normal zoom, and its picture shows the new dashboard
- The dashboard has a new look: a shortage-board theme in light and dark mode, caveats at body size under the numbers they qualify, a recall board of the 10 strongest matches, and labeled bars on What follows a recall
- The daily run starts at 12:23 UTC and the weekly digest at 13:41 UTC, off the top of the hour, where GitHub delays or skips scheduled runs
- The Risk flags tab splits into current exposure, with how strong each match is, and future monitoring, with the odds and lead time next to the watch flags
- The dashboard says what the odds count, and that older years are undercounted, right under them
- Every daily run works out the risk flag's backtest and saves it to the data branch, so the dashboard and the digest always quote today's numbers
- The backtest starts each recall's year on its report date, counts only recalls with a full year since, counts a shortage three ways (any link, the same route, the same company) with the same route as the headline, and compares the watch flag with flagging every recall on precision, share caught, review work and lead time

### Fixed
- Company names drop a parent company named after the firm, so "Hospira, Inc., a Pfizer Company" matches plain "Hospira, Inc.", which moves 299 links up to the same drug and company
- A fresh hand label that named the wrong drug, EDTA as salicylic acid, is corrected, with the first score kept
- Each drug's root cause in the analysis and the backtest is the same on every run, with ties broken A to Z, where MODE picked among tied causes at random
- Drug names: a store brand like CVS never counts as a drug, flavor and cough-drop words are stripped, and a second drug after a strength, as in ergotamine 1 mg/caffeine 100 mg, is kept when the combination is a known drug
- Recalls FDA gives no recall number, or N/A, each keep their own row under an NA- key instead of overwriting each other, and one already lost that way comes back from the history

## [1.0.0] - 2026-11-08
### Added
- A live Streamlit dashboard: risk flags, the weekly control chart, what follows a recall, and an About tab
- Ask the data: Claude writes one read-only SQL query over a locked, in-memory copy of six tables and answers from the rows, with the query shown. It sits behind a passcode with 50 questions a day, on its own key with a spend limit, and is scored on 18 test questions
- A weekly digest every Monday, posted as a GitHub issue, with an Excel list of what needs a person's look and a Keeping it running section for credits, key expiry and paused schedules
- A Power BI report on the pipeline's tables, saved as a Power BI project so git tracks it
- Fresh hand labels: 30 recalls labeled blind, none of them tuned on, with tools to draw and score them
- The forward test of the risk flag, `python -m shortagesignal.risk check-log`, which the Monday digest also reports
- A data dictionary built from the real files, so it can't drift
- A workflow that keeps the dashboard awake on Streamlit's free tier
- Docs: a README rewrite with the findings, a runbook, AI evals and limitations
- Evidence queries for the risk flag, with 95% ranges and the strength of each link

### Changed
- The analysis and the backtest count one drug in one recall event instead of one recall event. That cut sterility from about 3 times the average to about 1.3 times, and the old high flag from about 4 times to none
- The risk flag: high now means the drug is on FDA's shortage list right now, and watch means an injectable, the one sign that held up
- Claude's drug name for a combination is used when every part is a known drug, which took recalls with a drug name from 76% to 83%
- The dashboard and the digest quote the latest backtest instead of numbers typed in by hand
- The Risk flags tab shows what each flag means and leads with the drug, the firm and why it was flagged

### Removed
- The sterility and maker-count points from the risk flag. Both are still shown as facts and reported in the backtest

### Fixed
- Ask the data connects recalls and shortages through the links table, after its first live question came back empty
- Eye drops in vials no longer count as injectables

## [0.3.0] - 2026-10-16
### Added
- Root-cause tagging for every recall: SQL rules first, Claude Haiku for the rest, scored against the hand audit
- Claude names the drug for recalls matching can't, checked against known drug names, with before and after match rates
- Recall-to-shortage analysis by root cause, counted by recall event
- A risk flag on every recall, maker counts from the NDC directory, and a control chart on weekly recall events
- A Pipeline numbers table on the run page

## [0.2.0] - 2026-10-12
### Added
- Matching IDs: NDCs normalized to 11 digits from text, openfda and the NDC directory, plus firm keys
- Matching: a drug identity for every recall, links to shortages at four strengths, and an unmatched recalls table
- Data checks: 16 checks per run. Errors stop the run, warnings show on the run page, and the history goes to check_log.csv
- Hand audit tool: a 200-recall review sheet, and scoring that turns it into an answer key

## [0.1.0] - 2026-10-11
### Added
- Project setup: package layout, CI with linting and tests, pull request template, git workflow, backlog script
- Dev container, so the project opens ready to use in GitHub Codespaces
- Day 1 modules to pull the full recall history and shortage list, and to explore them
- Day 1 data findings in the decision log
- Daily ingestion: recalls merged from a 60-day window with a version history, dated shortage snapshots, weekly NDC directory refresh
- Daily GitHub Actions run with a data branch, run log, 30-day backups and all-or-nothing updates
