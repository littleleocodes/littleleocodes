# Sports analytics platform: NFL, NBA, NHL and MLB

A sports analytics platform that collects public data for four leagues on a schedule and tests whether published team-performance ratings can predict game outcomes. Built from July to October 2026 with Claude Code; my role was requirements, output validation, debugging and iterative refinement.

## The question

Public team-strength ratings and efficiency measures are widely published. Do any of them, alone or combined, predict outcomes better than a published consensus, once the testing is done honestly?

## How it works

- **Collect:** public team-performance ratings, efficiency metrics, schedules and results, gathered by scraping and public data sources. For the NFL the history runs from 2009 to 2025. Collection for NBA, NHL and MLB runs several times a day during their seasons.
- **Transform:** data from different sources is matched team by team and game by game, with checks that a value read from one source agrees with the same value from another.
- **Report:** formatted Excel reports with statistical calculations and rolling averages, weekly reports, and a dashboard.

## How the testing is kept honest

- **Pre-registration:** every rule is written down before the data is scored.
- **Holdout seasons:** the most recent season is held out and used once, never to discover rules.
- **Standard errors next to every rate,** so a lucky streak is not mistaken for a pattern.
- **Out-of-sample backtests** across rolling splits of past seasons.
- **Corrections for testing many variants,** since testing enough combinations always produces a few that look good by chance.
- **Written audits** of the whole project, with a charter, a runbook and a synthesis of findings.

## Result

The tested rules showed no reliable predictive edge once the testing was honest. Results that looked strong in a single season fell back inside the noise across many seasons. That conclusion is the useful output: it is what stops a decision being made on a pattern that is not real.

## Skills shown

Data collection from several public sources, scheduled automation, data matching and validation, statistical validation (holdouts, standard errors, multiple-comparison control), reporting and dashboards, written audits.
