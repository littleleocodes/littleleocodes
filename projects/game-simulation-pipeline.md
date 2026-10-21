# Game simulation pipeline

A simulation and data pipeline that works out the best character builds for every class of an upcoming online game, nine classes across two play modes, before the game's release, and generates a guide site from the results. Built from late September to October 2026 with Claude Code; my role was requirements, output validation, debugging and iterative refinement.

## The problem

A new version of an online game changes hundreds of character options at once. Players want to know which choices are best before release, when no one has real play data yet.

## How it works

- **Read the game data** from the beta version of the game: every option, its requirements and how it changed from the previous version.
- **Build drafts:** start from known-good choices in the earlier version, audit them option by option against the new rules, and re-spend them into draft builds.
- **Simulate:** the project's own simulators for solo play and healing, plus an adapted community combat simulator, race the drafts against builds found by automated parameter searches.
- **Audit:** builds are audited option by option, the simulators themselves are audited, problems go on a fix list, and simulations are re-run after fixes.
- **Generate the guide:** the guide's player pages and rankings are generated automatically from the results, so they never drift out of date.

## What the project taught about models

The simulator numbers are models, not measurements. The guide says so, treats small differences as ties, and labels which results come from which model. The job of the audits is to make sure the model is honest about what it does not know.

## Skills shown

Modeling and simulation, parameter searches, validating model output, auditing and fixing, generating readable documentation from data, steering a long AI-assisted build.
