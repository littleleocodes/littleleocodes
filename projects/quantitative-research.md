# Quantitative research program

A research program for testing ideas on financial time series under strict statistical rules, built from July to early August 2026 with Claude Code. My role was research design, requirements, output validation, debugging and iterative refinement. This was research only; no strategy was ever deployed.

## The question

Can any candidate strategy, tested on financial time series, survive tests designed to catch the ways backtests fool people?

## How it works

The work began as several separate experiments and was consolidated from nine earlier projects into one research environment with shared infrastructure, after each was audited. In that environment a claim has to survive:

- **Pre-registered studies:** the test is written down before the data is scored.
- **Walk-forward cross-validation with purging and an embargo,** so information from the future cannot leak into the test.
- **Permutation tests against a null,** to see whether a result beats what chance alone produces.
- **A measured transaction-cost model,** built from measured costs rather than assumed ones.
- **An untouched holdout period,** spent once and logged.
- **Evidence ledgers and written audits** for every study, including a list of lessons about how backtests mislead.

A replay engine was checked event for event against the original system before any result from it was trusted.

## Result

No candidate strategy passed, and none was admitted. That is the honest result of the method, and the method is the point: a research setup that can say "no" reliably is worth more than one that only produces good-looking numbers.

## Skills shown

Research design and pre-registration, statistical testing, model validation, handling large datasets, consolidating many projects into one maintained system, written audits.
