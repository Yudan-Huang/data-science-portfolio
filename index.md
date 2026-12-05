---
layout: default
title: Data Science Portfolio
---

# Huang Yudan

I am a data science student at the University of Macau. I like taking messy, real-world
data and turning it into something that can be checked: a rule, a test, a chart that either
supports a claim or does not. My current interest is **data quality** - the unglamorous
work of deciding whether the numbers you are about to analyse can be trusted at all.

- **Email:** mc65363@um.edu.mo
- **GitHub:** [@Yudan-Huang](https://github.com/Yudan-Huang)

---

## Technical skills

| Area | Tools I use |
| --- | --- |
| Data wrangling | Python, pandas, NumPy |
| Validation and testing | rule-based validation, pytest, reproducible pipelines |
| Visualisation | matplotlib |
| Querying | SQL, pandas |
| Working with scale | chunked CSV processing, grouped transforms |

---

## Project showcase

### Auditing a 9.85-million-row e-commerce event log

**Research question.** Which rows in an order-event log are defective, and what kind of
defect is each one?

An order-event log records every step of an online sale: order created, paid, shipped,
delivered, refunded. Revenue reporting and fulfilment both assume that log is clean. I
built a nine-rule audit over 18 columns and 9.85 million events to find the rows that
break it.

![Events flagged by rule](images/fig1_flags_by_rule.png)

**What the chart shows.** The x-axis lists the nine audit rules and the y-axis counts the
events each rule flagged in the 1% sample (96,743 events). Roughly three quarters of all
flags are *formatting* problems -
identifiers that do not match the `EV` + 12 digits pattern, vocabulary variants such as
`Paid` instead of `PAYMENT_SUCCESS`, and event labels outside the eight allowed types.
Arithmetic inconsistency is the rarest category. The log does not mainly mis-state money;
it mis-spells things.

![Flag rate by event type](images/fig2_by_event_type.png)

**Why it matters.** Once labels are normalised, defect rates sit between 5% and 13%. But
every row carrying a hand-typed label - `ORDER CREATED`, `Delivery Complete`, `已签收` - is
defective by construction. The defect is not spread evenly: it concentrates wherever a
human typed the vocabulary instead of a system emitting it.

**Findings.** Across the full log, 13.49% of events were defective, and my course submission
of this analysis reached a **precision of 96.01% and a recall of 93.34% (F1 94.66)** on the
course evaluator. The public repository is a cleaned-up nine-rule version of the same
pipeline, written so that each rule can be read and tested on its own.

**Limitation.** The nine rules were written by reading the specification, not learned from
labelled defects, so recall against defect types the specification does not describe is
unknown; the published figures are also computed on a 1% row sample, and the full-scale
numbers depend on the restricted course dataset, which is not redistributed here.

- **Repository:** [data-science-project](https://github.com/Yudan-Huang/data-science-project)
- **Status:** completed
- **Reproducible:** `README.md` documents the exact commands; a synthetic data generator is
  included so the pipeline runs without the restricted dataset.

---

### Macao GGR and visitor arrivals: a regime-aware forecast evaluation (Team 02)

**Research question.** Does the link between visitor arrivals and gaming revenue stay the
same across the pre-COVID, pandemic and reopening regimes?

I extended a monthly Macao panel to 84 months (2019-01 to 2025-12), merging and cleaning
three official DICJ / MGTO / DSEC series. The project runs EDA and regime-break tests,
compares pooled baselines with a regime-aware model, selects the training window on 2024
validation data only, and reports a 2025 holdout plus a conservative rolling backtest, with
a local Dash demo on top.

![Predicted vs actual GGR](images/fig_semester_pred_vs_actual.png)

**Findings.** The selected 24-month-window model tracks the reopening segment.
The evaluation keeps weak results visible: negative pooled-test R², a narrow
window-selection margin, and a non-significant edge over the last-value benchmark are
reported rather than smoothed over.

**Limitation.** The 2025 holdout is one 12-month window inside an unusual reopening
period, so the reported accuracy is an in-period result rather than evidence that the model
generalises to future regimes; with only 84 monthly observations, few regime breaks can be
estimated with confidence.

- **Repository:** [macao-ggr-visitors-forecast](https://github.com/Yudan-Huang/macao-ggr-visitors-forecast)
- **Demo walkthrough (≈3.5 min):** [demo_walkthrough.mp4](images/demo_walkthrough.mp4)
- **Status:** completed, submitted for grading (December 2026)
- **Reproducible:** the notebook reruns end to end; the cleaned panel, codebook and eight
  figures are included in the project archive.

---

### Assignment 01 - Macao GGR and inbound visitor arrivals: a preliminary regression study

**Research question.** How far does monthly inbound visitor volume explain Macao gross
gaming revenue, and does that relationship hold outside the sample used to fit the model?

This was the preliminary study that the semester project above grew out of. I built one
monthly panel from DICJ gaming revenue and MGTO/DSEC visitor arrivals (2022-2025), cleaned
and merged it in pandas, ran four EDA charts, then trained three regression models - simple
linear regression on total visitors, multiple regression by source market, and a lagged
model using the current and previous month - on a time-ordered 80/20 split.

![Seasonality of gaming revenue and visitor arrivals](images/fig_assignment01_seasonality.png)

**Findings.** The chart plots calendar month on the x-axis, average monthly GGR on the left
axis in million MOP, and average monthly visitor arrivals on the right axis in 10,000 persons.
Revenue and arrivals move together in
level but not month by month: both peak in August and October and both collapse in
September, which is why the regressions fit the training data so well (training R² 0.94, 0.96
and 0.95). That fit does not survive the holdout: test R² was -0.25, 0.03 and -0.12 for the
three models, so the source-market model with the most parameters was the least bad, and
none of them beat a naive baseline convincingly. The honest reading is that arrivals and
revenue share a trend and a seasonal shape, not a stable month-to-month relationship.

**Limitation.** The panel covers only 48 months (2022-2025), a period dominated by the
pandemic closure and the reopening, so the holdout window sits inside a structural break
rather than a normal year; the models also use no supply-side or policy variables, which is
why the follow-up project moved to a regime-aware evaluation.

- **Repository:** [CISC7204](https://github.com/Yudan-Huang/CISC7204) (proposal notebook, data and report)
- **Status:** completed, submitted for grading (Assignment 01, October 2026)

---

## What I am working on next

Adding prediction intervals and more rolling folds to the forecast evaluation; bringing in
supply-side variables; and strengthening the narrative between each chart and its
conclusion. On the audit side, an order-level evidence graph, so that rules can reason
about conditions that span several events of the same order.

---

*Built with GitHub Pages. Last updated: November 2026.*
