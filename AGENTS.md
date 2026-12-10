# AGENTS.md: Calc Quest + AP Calc handoff

Context for any coding agent (opencode, Claude Code, etc.) picking up this work.
Last updated: 2026-12-09.

## Who and what
- Student: Jose, taking AP Calculus AB Sem A online through UT High School (UTHS).
- Course hard deadline: **Mon Jan 4, 2027**. Progress: 35/67 Canvas items (per the Dec 8 handoff; confirm in Canvas).
- Grade weights: graded assignments 50%, summatives 25%, final 25%. Exams are taken at home through Proctorio.
- Next milestone: 1st Summative (Unit 1). Rule: pass the Calc Quest Boss at 80%+ first.
- Full human-readable guide (Claude Doc): https://claude.ai/artifact/MAZDZL3ydceHE1xa2xFYnC

## This repo
- Calc Quest: a single-file study game, `index.html` (vanilla HTML/CSS/JS, no build step, no dependencies).
- Live: https://joselaurencio.github.io/calc-quest/ (GitHub Pages from `main`, repo is public).
- Deploy = commit and push to `main`. Pages redeploys in about a minute.
- Test locally: open `index.html` in a browser. Check both a desktop width and an iPad width (Jose plays on a school iPad in Safari, added to the home screen).

## How the game works (keep these behaviors)
- `L` array = stations. Each has `id`, `t` (title), a lesson card with a memory trick, and questions.
- 9 stations: lim, cont, alg, inf, def, basic, prod, chain, tan (Unit 1: limits, continuity, derivatives, product/quotient/chain rules, tangent lines).
- Station run: 5 questions, 3 hearts. 5/5 = 3 stars, n-1 = 2 stars, otherwise 1, out of hearts = 0.
- XP: 10 per right answer + streak bonus (2 per streak step, capped at 5 steps). Level = every 100 XP.
- Wrong answers go into `S.miss` (the review pile) until answered right.
- Boss: 15 random questions from all stations, no hearts, no lesson cards. 80%+ = "ready", 60-79% = review then retry.
- State lives in `localStorage` key `calcquest-v1`: `{xp, best, stars, miss, log}`. `log` entries: time, station, score, XP, minutes.
- "My log" screen has Save backup / Load backup (JSON). Never break backward compatibility with existing saves; merge new fields with defaults.
- Nothing is sent to any server. Keep it that way: no analytics, no external requests, no accounts.

## Rules (from Jose, non-negotiable)
- Never type or store passwords. Jose signs in on their own.
- Review before anything is sent, submitted or turned in. Ask first.
- Commit messages: lowercase, informal, but still detailed (e.g. `calc quest: adds unit 2 stations + fixes boss shuffle`).
- Don't commit or push without Jose's OK.
- Questions are practice that match UTHS topics. Never present them as the real exam, and don't copy real UTHS/Canvas exam questions.
- Math must be correct. Double-check every answer key and explanation.

## Places (this repo is public: never commit emails, grades or other personal info)
- UTHS Canvas: https://uths.instructure.com/courses/5269 (course 5269). Jose signs in; the agent never does.
- Tracker file: `~/UTHS-Calc-Tracker.md` (outside this repo; weekly plan, daily log, Sunday resets).
- Notion: "AP Calculus AB Sem A (UTHS)" page under "School Hub".
- Extension request: drafted in Gmail, not sent, no recipient yet. Send only when Jose says.

## Assignment status
| # | Khan AP Calc AB unit | Attempts | Status |
|---|---|---|---|
| 01 | 1: Limits & continuity | unlimited | done (redo allowed) |
| 02 | 1: Limits & continuity | unlimited | done |
| 03 | 1-2 | 1 only | done |
| 04 | 2: Differentiation, basic rules | unlimited | to do |
| 05 | 3: Composite, implicit & inverse functions | unlimited | to do |
| 06 | 3: Composite, implicit & inverse functions | 1 only | to do |
| 07 | 5: Analytical applications | 1 only | to do |
| 08 | 5: Analytical applications | unlimited | to do |
| 09 | 4: Contextual applications | unlimited | to do |
| 10 | 7: Differential equations | unlimited | to do |
| 11 | 5: Analytical applications | unlimited | to do |
| 12 | 4: Contextual applications | 1 only | to do |

Exams: 1st Summative (after 01-06, target Dec 17-18), 2nd Summative (after 07-12, about Dec 29), Final (Thu Dec 31; Jan 2 is a Saturday, Jan 1 is a holiday).

## Good next tasks for an agent
1. Add stations for the 2nd Summative topics (Khan units 3, 4, 5 and 7) plus a second Boss for them.
2. Add a "weak spots" view that ranks stations by stars and review-pile count.
3. Add an export of the log as CSV for the tracker.
Ask Jose which one before starting.

## Known issue
- The scheduled tasks `uths-calc-daily-check` (9 PM Sun-Fri) and `uths-calc-sunday-reset` (8 AM Sun) have not been able to read Canvas since Nov 26 because it asks for a login. Don't try to log in for him.
