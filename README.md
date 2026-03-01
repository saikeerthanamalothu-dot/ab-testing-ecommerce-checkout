# A/B Test: E-Commerce Checkout Redesign — Statistical Analysis & Business Decision

**Author:** Sai Keerthana Malothu  
**Tools:** Python (pandas, scipy, statsmodels) | Power BI | Jupyter Notebook | Word/PDF  
**Domain:** Product Analytics | Experimentation | Statistical Inference | Business Decision-Making  
**Dataset:** Synthetic dataset simulating a real-world e-commerce A/B test — 40,000 users, 4 weeks, 6 segments

---

## Project Overview

This end-to-end A/B testing project analyses the impact of a new checkout design on conversion rate, average order value, and revenue. The analysis goes beyond basic statistical testing to include power analysis, logistic regression for robustness, segmentation analysis, business impact modelling, and a formal executive decision memo.

The project answers one question: **Should the new checkout design be shipped to 100% of users?**

**Answer: Yes. Immediately.**

---

## The Business Problem

An e-commerce company redesigned their checkout page to reduce friction. Before shipping to all users, they ran a controlled experiment:

- **Control group (20,000 users):** Old checkout design
- **Treatment group (20,000 users):** New checkout design
- **Duration:** 4 weeks (January 2024)
- **Primary question:** Does the new design increase conversion rate?
- **Secondary question:** Does it increase order value without harming guardrail metrics?

---

## Key Results

| Metric | Control | Treatment | Lift | Significant |
|---|---|---|---|---|
| Conversion Rate | 3.44% | 5.69% | +2.26pp (+65.6%) | YES p<0.0001 |
| Average Order Value | $91.11 | $97.52 | +$6.41 | YES p=0.0001 |
| Revenue Per Visitor | $3.13 | $5.55 | +$2.42 | YES p<0.0001 |
| Return Rate | 9.46% | 7.03% | -2.43pp | GUARDRAIL SAFE |
| Session Duration | 184.8s | 162.6s | -22.3s | GUARDRAIL SAFE |

**All 5 statistical tests passed. All guardrail metrics improved. Recommendation: Ship immediately.**

---

## Business Impact

| Scenario | Annual Revenue Uplift | Annual Profit |
|---|---|---|
| Conservative (95% CI lower) | $10,804,463 | $4,537,874 |
| **Central Estimate** | **$14,514,753** | **$6,057,196** |
| Optimistic (95% CI upper) | $15,583,514 | $6,545,076 |

**Payback period: 1 day.** The $15,000 rollout cost is recovered within a single day of full deployment.

---

## Dashboard — 4 Pages

### Page 1 — Executive Summary
![Executive Summary](screenshot_01_executive_summary.png)

### Page 2 — Statistical Results
![Statistical Results](screenshot_02_statistical_results.png)

### Page 3 — Segment Analysis
![Segment Analysis](screenshot_03_segment_analysis.png)

### Page 4 — Business Impact
![Business Impact](screenshot_04_business_impact.png)

---

## Analysis Phases

### Phase 1 — Power Analysis
Before looking at any data, verified the experiment was properly sized to detect a meaningful effect.

- Baseline conversion rate: 3.2%
- Minimum detectable effect: +0.5pp
- Required sample per group: 15,321
- Actual sample per group: 20,000
- Achieved statistical power: **99.9%** (target: 80%)

The experiment was significantly overpowered — any detected effect is real.

### Phase 2 — Data Generation
Generated a realistic synthetic dataset with conversion probabilities varying by campaign, device, age group and user type to create authentic patterns.

- 40,000 users across Control and Treatment groups
- 6 segments: Device, Country, Age Group, User Type
- Guardrail metrics: Return Rate, Session Duration
- Weekly data for trend analysis

### Phase 3 — Exploratory Data Analysis
6-chart overview covering conversion rate, AOV, revenue per visitor, guardrail metrics and weekly trend. Weekly trend confirmed the treatment gap was consistent across all 4 weeks — no novelty effect.

### Phase 4 — Statistical Testing
Five formal hypothesis tests:

| Test | Method | Result |
|---|---|---|
| Conversion Rate | Proportion Z-Test | p < 0.0001, Z = 10.81 |
| Average Order Value | Independent T-Test | p = 0.0001, t = 3.69 |
| Revenue Per Visitor | Independent T-Test | p < 0.0001, t = 11.38 |
| Return Rate (guardrail) | Proportion Z-Test | SAFE — improved |
| Session Duration (guardrail) | T-Test | SAFE — improved |

95% Confidence Interval on CVR lift: **[+1.80pp, +2.70pp]** — entire interval positive.

### Phase 5 — Regression for Robustness
Logistic regression controlling for device, country, age group and user type confirms results are not driven by sampling imbalance.

- **Odds Ratio: 1.70x** (95% CI: 1.55–1.88)
- Treatment users are 70% more likely to convert after controlling for all confounders
- Both conversion and AOV models robust after controls

### Phase 6 — Segment Analysis
Conversion lift tested across all 15 segments. Every single segment reached statistical significance.

| Top Segments | Lift | Relative Lift |
|---|---|---|
| France | +3.64pp | +116.6% |
| Tablet | +3.40pp | +121.8% |
| Returning Users | +2.77pp | +77.8% |
| 35-44 Age Group | +2.76pp | +83.4% |
| Desktop | +2.34pp | +48.5% |

No segment was harmed. Safe to roll out universally.

### Phase 7 — Business Impact Modelling
Translated statistical results into financial projections:

- Monthly revenue uplift: $1,209,563
- Annual revenue uplift: $14,514,753
- Net annual profit: $6,057,196
- Payback period: 1 day
- Conservative floor: $10,804,463 annual revenue uplift

### Phase 8 — Power BI Dashboard
4-page interactive dashboard built in Power BI:

- Page 1: Executive Summary — ship decision, KPI cards, sample sizes, statistical summary
- Page 2: Statistical Results — test results, CI chart, weekly trend with CI bands
- Page 3: Segment Analysis — CVR by device, age group, country with interactive slicers
- Page 4: Business Impact — revenue scenarios, P&L, confidence interval range

### Phase 9 — Executive Decision Memo
Formal 9-section memo addressed to Head of E-Commerce covering experiment design, statistical results, business impact, segment analysis, trade-off analysis, recommended actions, risks and conclusion.

---

## Skills Demonstrated

| Skill | Where Used |
|---|---|
| Power analysis | Pre-experiment sample size calculation |
| Proportion Z-Test | Conversion rate significance testing |
| Independent T-Test | AOV and RPV significance testing |
| Confidence intervals | CVR lift, AOV lift, revenue range |
| Logistic regression | Robustness check controlling for confounders |
| OLS regression | AOV robustness check |
| Segmentation analysis | 15 segments, all significant |
| Business impact modelling | Revenue projection with CI scenarios |
| Power BI DAX | Custom measures for formatted KPI cards |
| Executive communication | Formal decision memo — Word and PDF |

---

## Statistical Rigour

This project follows industry-standard experimental design practices:

- Power analysis conducted **before** looking at results — not after
- Guardrail metrics defined **before** the experiment — not chosen post-hoc
- Regression robustness check confirms causal inference, not just correlation
- Confidence intervals reported alongside p-values — prevents over-reliance on binary significance
- Weekly trend analysis confirms no novelty effect
- All assumptions documented and justified

---

## Repository Structure

```
ab-testing-ecommerce-checkout/
├── README.md
├── 01_ab_test_analysis.ipynb          ← Full analysis — 9 phases
├── ab_test_executive_memo.pdf         ← Executive decision memo (PDF)
├── ab_test_executive_memo.docx        ← Executive decision memo (Word)
├── ab_test_data.csv                   ← Full experiment dataset (40,000 rows)
├── test_summary.csv                   ← Statistical test results
├── segment_results_with_n.csv         ← Segment analysis with sample sizes
├── weekly_trend_ci.csv                ← Weekly CVR with confidence intervals
├── kpi_cards.csv                      ← KPI values for Power BI
├── business_impact.csv                ← Revenue scenarios
├── confidence_intervals.csv           ← CI bounds for CVR lift and revenue
├── screenshot_01_executive_summary.png
├── screenshot_02_statistical_results.png
├── screenshot_03_segment_analysis.png
└── screenshot_04_business_impact.png
```

---

## How to Run

1. Clone the repository
```bash
git clone https://github.com/saikeerthanamalothu-dot/ab-testing-ecommerce-checkout.git
cd ab-testing-ecommerce-checkout
```

2. Install dependencies
```bash
pip install pandas numpy scipy statsmodels matplotlib seaborn jupyter
```

3. Run the notebook
```bash
jupyter notebook 01_ab_test_analysis.ipynb
```

4. Run all cells top to bottom — all CSV files are regenerated automatically

5. Open Power BI Desktop and load the CSV files to rebuild the dashboard

---

## Why This Project Matters

Most analytics portfolios contain dashboards and SQL queries. Very few contain a properly designed and analysed experiment. This project demonstrates:

- **Experiment design** — knowing how to size a test before running it
- **Statistical rigour** — going beyond p-values to CIs, power, and robustness checks
- **Business translation** — converting statistical results into financial projections
- **Decision-making** — producing a clear recommendation, not just a report
- **Executive communication** — writing a formal memo a VP could act on

This mirrors what a Senior Data Analyst or Analytics Manager would deliver in a product or growth team.

---

## About

This is Project 4 in a data analytics portfolio demonstrating end-to-end capability across Python, SQL, Excel BI, Power BI, machine learning, and business analysis.

**Project 1:** [Spend Analysis & Cost Optimization Dashboard](https://github.com/saikeerthanamalothu-dot/Spend-Analysis-Cost-Optimization-Dashboard)  
**Project 2:** [SaaS Customer Churn Prediction & Retention Strategy](https://github.com/saikeerthanamalothu-dot/saas-churn-prediction)  
**Project 3:** [Mobile App Funnel & Conversion Optimization](https://github.com/saikeerthanamalothu-dot/mobile-funnel-analytics)

---

*Sai Keerthana Malothu | MSc Business Analytics*
