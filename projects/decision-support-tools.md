# Decision-support tools

Dashboards and browser tools that turn data into decisions for a non-technical user, including an in-season fantasy football decision aid. Built in 2026 with Claude Code; my role was requirements, output validation, debugging and iterative refinement.

## What they are

- **Dashboards:** Streamlit dashboards and browser tools with Chart.js charts and CSV automation.
- **An in-season decision aid** for a fantasy football league: weekly help with lineups, waiver pickups and trades, built on calibrated player projections that account for recent form, variance, schedule and the waiver pool.

## The rule that shaped it: backtest before shipping

Every decision rule was tested against five past seasons before it was allowed to influence a decision. Most of the ideas that seemed obvious lost when they were measured, so they were never shipped. The tool's documentation keeps a list of what failed, so the same ideas are not rebuilt later.

Two other rules from the project:

- **Report weak results plainly.** State the sample size and the uncertainty, and say so when an effect is inside the noise.
- **Simple beats clever when the data says so.** Mechanical improvements to how decisions are made held up; attempts to out-predict a consensus did not.

## Skills shown

Dashboards and visualization, calibration, backtesting before release, building tools for a non-technical user, CSV automation.
