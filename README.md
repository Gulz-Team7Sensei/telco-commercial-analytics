# Telco Commercial Performance & Initiative Impact

A Power BI commercial performance pack for a fictional South African mobile operator, built
on a synthetic data pipeline where every reported number is verified twice.

> **The data is synthetic and the operator is fictional.** No real company's data, prices or
> customers are used. The data was built to contain known commercial events, and the analysis
> is judged on whether it recovers them. Findings below are statements about that planted
> scenario, not about any real business.

**[Open the live interactive report](https://app.powerbi.com/view?r=eyJrIjoiZDVhNjJhZWMtMjc5ZC00YWQwLWIzMzItZDM1MzQyMzY0MjQyIiwidCI6IjlhOTU2NzJjLTYyNTItNGUyZS04ZTliLWRlNWYxZDkzMjlmOCJ9)** (Power BI, no sign-in needed)

**[View the full report as a PDF](docs/CommercialPerformance.pdf)** (five pages, no software needed)

## The question

The October 2026 month-end pack looks healthy: revenue is up on last year and ahead of
budget, and gross additions are at a record. **Is the prepaid recovery real?**

## The short answer

Not as real as the headline suggests.

- **Revenue is up 5.9% on last year (R211,391), but 40% of that is a contract price
  increase** (R85,670). Prepaid ARPU is lower than a year ago.
- **Record gross additions are low quality.** A commission push through informal trade
  lifted prepaid additions by about 40%, but the share that kept recharging fell from 56% to
  43%, and to 28% once SIM swaps are excluded. A quality addition through that channel cost
  about R263, four to five times the other channels.
- **Two different shocks hit Gauteng in March 2026, and the data separates them.** A
  competitor offer drew voice-heavy prepaid customers across the province. A network failure
  hit one district, Ekurhuleni, across all customer types. Contract revenue fell only in
  Ekurhuleni, which is the signature of the network cause.
- **Recharging fell three months before reported churn moved.** Under a 90-day inactivity
  rule, churn is a lagging measure. Sizing the revenue at risk early (about R306,000 a month
  in Ekurhuleni) is the case for acting before churn shows it.
- **The retention offer cut churn but paid for itself only in the high-risk group.** Margin
  per SIM rose R17.38 there (95% interval R3.84 to R30.91). Across all targeted SIMs the
  effect was −R3.94 (−R11.56 to +R3.68), which cannot be told apart from zero.

## The report

### 1. Revenue bridge

Why revenue moved against the same month last year, and whether new customers are staying.

![Revenue bridge page](docs/images/01-revenue-bridge.png)

Each SIM is assigned to exactly one situation between the two months (new, churned, changed
plan, stayed), so the bridge components sum exactly to the total movement with no
unexplained residual.

### 2. Diagnosis and revenue at risk

What caused the Gauteng decline, and how much revenue was exposed in the damaged district.

![Diagnosis page](docs/images/02-diagnosis.png)

Ekurhuleni lost about 29% of revenue in March 2026 as network availability fell to 82%, and
about R134,000 across March and April before service was restored.

### 3. Initiative measurement

A retention offer measured against a randomised control group, by risk group, with the
uncertainty shown.

![Initiative measurement page](docs/images/03-initiative.png)

Margin is compared as each SIM's change from its own pre-launch baseline, test against
control. The evidence supports retargeting the offer to the high-risk group, not extending
it as it is.

### 4. Controls and lineage

Whether the numbers can be trusted, what broke, and what was done about it.

![Controls and lineage page](docs/images/04-controls.png)

Validation found six data breaks. Four were fixed and confirmed by reconciliation; two could
not be fixed from the reporting data and were escalated. Reconciliation cells within
tolerance rose from 389 to 430 of 432, and the revenue variance to billing fell from R31,872
to −R3,352, which is exactly the escalated missing rows.

### 5. Metric definitions

Every metric's definition, source columns and verification status, shown inside the report.

![Metric definitions page](docs/images/05-metrics.png)

## How the numbers were verified

1. **A known truth.** Each commercial event was planted in the data with stated parameters,
   so every finding can be checked against what was actually put in.
2. **Reconciliation to source.** The reporting data is checked against billing control totals
   by month, region and plan type, with stated tolerances. The checks recovered all five
   planted data-quality breaks, to the cent.
3. **Every measure computed twice.** Each KPI is calculated in Python and again in DAX. The
   two were compared at every grain; counts, revenue and margin match exactly.
4. **The bridge proves itself.** Check measures in the model confirm, for every month, that
   the bridge components equal the revenue movement taken straight from the fact table.

## The model

A star schema at monthly grain, where a subscriber is a SIM: 19 tables, 23 single-direction
relationships and 70 documented measures.

![Core of the data model](docs/images/star_schema_core_fact_subscriber_month.png)

Built with Python (pandas, numpy) for the data pipeline and reference calculations, and
Power BI for the semantic model and report.

## Assumptions and limitations

- All metric definitions are this project's own assumptions, for example churn as three
  consecutive months without a recharge, and a quality addition as a new SIM that recharged
  in at least two of its first three months.
- The bridge compares each month with the previous month and with the same month a year
  earlier.
- Revenue lost in the damaged district is measured against a fixed three-month baseline, so
  it includes seasonal change as well as the event.
- The retention offer's overall margin effect is small compared with the variation between
  SIMs. Only the high-risk and medium-risk results are clearly different from zero.

## About this repository

This repository is a showcase of the finished report and its findings. The data pipeline,
semantic model and supporting documentation are available on request.

© 2026 Moremogolo Tsatsi. All rights reserved. Shared for viewing as a portfolio piece.
