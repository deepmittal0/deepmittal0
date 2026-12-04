![Deep Mittal — Data analysis, operations and quality engineering](assets/profile-banner.png)

I build tools for the messy parts of operations. What happens when two ledgers disagree? Which rows broke a report? Did an API return the response we promised? These projects show how I work through those questions with Python, SQL and small, reproducible tests.

![From messy records to useful answers Follow a business question through a small reproducible example, then inspect its code and tests. Data quality   /   Ledger reconciliation   /   Workforce analytics](assets/project-illustration.jpg)

## Selected projects

| Project | What to look for |
| --- | --- |
| [Fund Ledger Reconciliation](https://github.com/deepmittal0/fund-ledger-reconciliation) | Follow a transaction across two ledgers and see how missing entries and amount mismatches surface. |
| [Data Quality Scorecard](https://github.com/deepmittal0/data-quality-scorecard) | Trace a quality score back to the source rows and validation rules that produced it. |
| [Workforce Attrition](https://github.com/deepmittal0/workforce-attrition) | Explore how department-level rates change the story behind an overall headcount figure. |
| [API Regression Suite](https://github.com/deepmittal0/api-regression-suite-with-quality-gates/pull/1) | See a local HTTP test catch a route that returns a server error instead of the expected response. |

### Inside a fix · One transaction, two matches

A repeated transaction ID can turn a ledger join into multiple matches and inflate a reconciliation report. My fix checks that each key appears once before pairing the two ledgers. A regression test feeds it a duplicate and checks that it stops before writing a misleading report.

[Read the fix and its test](https://github.com/deepmittal0/fund-ledger-reconciliation/pull/1/files)

### Watch a project in action

[Ledger reconciliation demo](https://github.com/deepmittal0/fund-ledger-reconciliation/blob/project-improvements/example/walkthrough.mp4) · [Data quality demo](https://github.com/deepmittal0/data-quality-scorecard/blob/project-improvements/example/walkthrough.mp4)

[Browse all repositories →](https://github.com/deepmittal0?tab=repositories)
