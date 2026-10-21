# How I work with AI

I use AI tools every day: Claude Code and ChatGPT for my own projects, and Microsoft Copilot at work to work through error codes and logs. This page explains what that means in practice, because "built with AI" can mean anything from a copied answer to a maintained system.

## What I do and what the tools do

**My part:**

- Decide what to build and write the rules it must follow, before any code exists.
- Read the results against real data and catch where they are wrong.
- Debug: trace a wrong result back to its cause and decide the fix.
- Keep the project's documentation and rules current, so each session starts from the same ground.
- Decide when a result is good enough, and when the honest answer is "this does not work".

**The tools' part:** most of the code itself, the test scaffolding, and first drafts of documentation, written to my requirements and checked by me.

I describe this as AI-assisted development, with my role as requirements, validation, debugging and iteration. I would say the same in an interview.

## Why checking the output matters

AI tools are often confidently wrong. Two examples from my job-search pipeline:

- A posting that required "a minimum of five years" in one line and "two years of SQL" in another was read as asking for two years. I caught it while reading the daily report, and the pipeline now flags any posting that mentions five or more years anywhere.
- One employer appeared under a division name on one job site and its plain name on another, so the same job showed up twice. I traced the duplicates and set the rule for matching them.

Neither would have been caught by trusting the output.

## The habits behind every project

- **Requirements first.** Each project starts with a written brief and a rules file the tools read at the start of every session.
- **Tests before trust.** Changes are checked by automated tests and by reading real results.
- **Pre-registration and holdouts** in the research projects: the test is decided before the data is scored, and a held-out period is used once.
- **Written audits.** Every project keeps audits and fix lists, so problems are recorded, not forgotten.
- **Plain-English documentation.** I am not a professional developer, so I require code and documentation I can read and audit later.
