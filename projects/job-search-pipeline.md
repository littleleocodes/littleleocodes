# Job-search data pipeline

A data pipeline that collects job postings from many sources, cleans and deduplicates them, scores each one against what I am looking for, and publishes a readable report twice a day. It also watches my email for replies to the applications I send. Built in October 2026 with Claude Code; my role was requirements, output validation, debugging and iterative refinement.

## The problem

Job postings arrive from several job sites and employer career pages, often for the same job under slightly different names. Reading them all by hand takes hours, and the important details (years of experience asked, remote or not, pay) are buried in the text.

## How it works

```mermaid
flowchart LR
    A[Email job alerts] --> N[Normalize]
    B[Public employer job feeds] --> N
    C[Job search APIs] --> N
    N --> D[Deduplicate across sources]
    D --> F[Hard filters with recorded reasons]
    F --> S[Score with configurable weights]
    S --> R[Daily report]
    M[Mailbox watch] --> R
```

- **Collect:** job-alert emails read over IMAP (read-only), public applicant-tracking feeds for dozens of employers, and two job-search APIs. No logins to job sites and no automated applying: those were rules from the first day.
- **Normalize and deduplicate:** titles, companies and locations are cleaned, and the same job from two sources is recognized as one posting.
- **Filter:** postings that are too senior, outside the target area, below a pay floor or requiring a security clearance are excluded, and every exclusion keeps its reason so the decisions can be audited.
- **Check requirements:** a second pass reads each posting's requirement lines and holds back postings with a hard requirement, such as a certification, a specific platform or more years than allowed, listing each with its reason instead of hiding it.
- **Score:** each remaining posting gets a score from configurable weights (title, experience asked, remote, keywords), plus flags for things that matter but do not change the score.
- **Report:** a report is written twice a day, with the best matches first.
- **Watch replies:** a second process reads my inboxes for mail about applications I have sent and labels each message as a receipt, a rejection or an interview request.

The run is scheduled on my PC twice a day, with a cloud run as a backup when the PC is off.

## Quality checks

- About 450 automated tests cover the parsers, the filters, the scoring and the report.
- When a posting is misread, the rule is fixed, a test is added from the posting's own wording, and the last 30 days of postings are re-checked before and after, so a fix does not quietly break something else.
- Claude Code works from a written instruction file I keep with the project's rules, decisions and guardrails, so every session follows the same decisions.
- The parsers are tested against real, redacted alert emails, so a change in an email layout shows up as a failing test.
- A validator checks my application documents before I use them, so nothing in them overstates my experience.

## What I changed after reading the results

The first scoring weights favored postings that mentioned tools I am weakest in. After a week of reading the reports, I changed the weights to reward the work I have actually done and to mark the postings that predicted a poor fit. The weights live in a plain configuration file, so changes like that take minutes and are recorded.

## Skills shown

Data pipeline design, data cleaning and normalization, deduplication across sources, rules and scoring, scheduling and automation, automated testing, documentation.
