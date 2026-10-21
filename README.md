# Leo Hurtado

IT professional in Orlando, Florida, with a B.S. in Information Technology from the University of Central Florida. I have spent four years in technology support and implementation roles at Publix Super Markets, after eight years in store operations there, and I am moving into analyst, IT asset and AI-enablement work.

At work I troubleshoot and install software, rebuild and image machines through SCCM, manage machines in Active Directory, build the recurring equipment lifecycle and asset reports, and handle the Orlando region of an equipment lifecycle program that has replaced and migrated more than 300 machines so far. In 2025 I resolved more than 1,200 tickets, the highest count on my team.

Outside work I build data projects with AI-assisted development. This page describes them.

## How I build

Every project here was built with Claude Code (and earlier with ChatGPT). My role is the part that decides whether the result is any good: I write the requirements, check every output against real data, debug what breaks, and refine until it holds up. I do not claim to write production code unaided, and I can walk through any of these projects in an interview and explain what each part does and why it is there.

Three habits run through all of them:

- **Decide the test before looking at the result.** Rules are written down before the data is scored, and a held-out period is used once.
- **Report weak results plainly.** Two projects ended with "no reliable edge found", and that answer is written up as carefully as a success would be.
- **Audit and document.** Each project keeps written audits, fix lists and plain-English documentation, so someone else could pick it up.

More on this in [How I work with AI](how-i-work-with-ai.md).

## Projects

| Project | What it does | Skills it shows |
|---|---|---|
| [Job-search data pipeline](projects/job-search-pipeline.md) | Collects job postings from email alerts and public job feeds, removes duplicates, scores them and publishes a report twice a day | Data pipelines, data cleaning and deduplication, rules and scoring, scheduling, automated testing |
| [Sports analytics platform](projects/sports-analytics.md) | Collects public data for NFL, NBA, NHL and MLB and tests whether team-performance ratings predict outcomes | Data collection, statistical validation, holdout testing, reporting and dashboards |
| [Decision-support tools](projects/decision-support-tools.md) | Dashboards and an in-season decision aid that is backtested before any rule is used | Dashboards, calibration, backtesting, tools for non-technical users |
| [Quantitative research program](projects/quantitative-research.md) | A research environment for testing ideas on financial time series under strict statistical rules | Research design, statistical testing, model validation, large datasets |
| [Game simulation pipeline](projects/game-simulation-pipeline.md) | Simulates every character class of an upcoming online game and generates a guide site from the results | Simulation and modeling, parameter searches, audits, generated documentation |

The source repositories are private because they hold personal and licensed data. These pages describe the ideas and methods without that data.

## Skills

- **Data and reporting:** Excel (advanced: pivot tables, lookups, recurring reports), SQL (foundational: SELECT, WHERE, JOIN, basic aggregations), Python with pandas (foundational, project use), Streamlit dashboards, Chart.js, Tableau (coursework)
- **IT:** SCCM / MECM / ConfigMgr (image deployments and rebuilds), Active Directory (computer objects, organizational units, password resets), BitLocker, Windows desktop, point-of-sale and network support, SAP CRM ticket queue
- **AI tools:** Claude Code and ChatGPT for development, Microsoft Copilot at work for troubleshooting
- **Automation:** GitHub Actions, scheduled runs, IMAP email processing, public JSON feeds
- **Certificates:** Google Data Analytics Professional Certificate (Coursera, 2026), SQL Certificate (W3Schools, 2026)

## Contact

[LinkedIn](https://www.linkedin.com/in/leonardohurtadojr)
