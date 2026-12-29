# Part 1 · Section F: Case Studies (CBQ Format)

**Technology and Analytics · 3 cases**

Each case gives a scenario with exhibits, followed by tasks of different types. Allow about **25 to 30 minutes per case**. Try all tasks before reading the solutions at the end.

---

## Case 1: Riyadh Retail Group (ERP, cloud, and automation)

Riyadh Retail Group operates 60 stores. It uses one package for accounting, another for inventory, a separate payroll system, and spreadsheets for budgeting. Month-end closing takes 15 working days, and store managers complain that inventory figures differ between reports.

**Exhibit 1: ERP options (costs over a 5-year horizon)**

| | On-premise ERP | Cloud ERP (SaaS) |
|---|---|---|
| Up-front license | 1,200,000 | — |
| Up-front hardware | 400,000 | — |
| Up-front implementation | 900,000 | 600,000 |
| Annual maintenance / subscription | 240,000 | 560,000 |
| Annual internal IT support | 150,000 | 30,000 |

The company's cost of capital is 10%. (Present value of an annuity of $1 for 5 years at 10% = 3.7908.)

**Exhibit 2: RPA proposal for the finance team**
- Six AP and AR clerks (cost $48,000 each per year) spend 60% of their time on rules-based tasks (invoice matching, cash application, reconciliations).
- Bots could automate 70% of these tasks.
- Implementation $70,000; annual license and support $45,000.

**Tasks**

**1.1 (Judgment).** Explain three problems caused by the current separate systems, linking them to the symptoms described.

**1.2 (Numeric entry).** Calculate the total 5-year cost (undiscounted) and the present value of costs for each ERP option. Which option is cheaper, and by how much in present value terms?

**1.3 (Numeric entry).** Calculate the net annual benefit and the payback period of the RPA proposal, assuming freed time is redeployed.

**1.4 (Multiple choice).** The company wants to minimize the risk of disruption during the ERP changeover across 60 stores but cannot afford to run two systems everywhere. The most suitable conversion method is:
- A. Direct conversion in all stores at once
- B. Parallel conversion in all stores
- C. Pilot conversion in a few stores, then rollout
- D. No conversion; keep the old systems

**1.5 (Judgment).** Identify four risks of choosing the cloud ERP and how management could address each.

---

## Case 2: Jazan Health Insurance (data governance and fraud analytics)

Jazan Health Insurance processes about 1.5 million medical claims a year. The CFO wants an analytics program to detect fraudulent and duplicate claims.

**Exhibit 1: Data quality findings in the claims data**

| # | Finding |
|---|---|
| 1 | Claims data come from three systems (hospital portal, paper claims scanned by OCR, pharmacy network) with different member ID formats |
| 2 | 2.3% of claims have no diagnosis code |
| 3 | Some claim amounts are recorded in halalas instead of riyals (100 times too large) |
| 4 | Claim dates must be converted into "days between service and submission" for analysis |
| 5 | Of 220 available fields, many are irrelevant or duplicated |

**Exhibit 2: Claims table (simplified)**
`Claims(Claim_ID, Member_ID, Provider_ID, Service_Date, Amount, Diagnosis_Code, Status)`

**Exhibit 3: Results of two fraud models (labeled historical claims)**

| Model | Accuracy on training data | Accuracy on test data |
|---|---|---|
| Model X (gradient-boosted trees, 160 variables) | 99% | 74% |
| Model Y (logistic regression, 14 variables) | 88% | 86% |

**Tasks**

**2.1 (Matching).** For each finding in Exhibit 1, name the data preprocessing step that addresses it (consolidation, cleaning, transformation, or reduction).

**2.2 (Numeric entry / technical).** Write an SQL query that lists possible duplicate claims: the same member, provider, service date, and amount appearing more than once, with the number of occurrences.

**2.3 (Multiple choice).** Which model should the company use, and why?
- A. Model X, because it has the highest training accuracy
- B. Model Y, because it performs better on unseen data; Model X is overfitted
- C. Model X, because more variables always improve predictions
- D. Neither; accuracy cannot be measured

**2.4 (Judgment).** The analytics team also wants to group providers with similar billing patterns to find unusual groups, without any labels. Which technique is this, and how does it differ from the fraud models in Exhibit 3?

**2.5 (Judgment).** Describe the data governance roles and two policies the company should put in place before using member health data for analytics.

---

## Case 3: Al Khobar Beverages (regression, simulation, and visualization)

Al Khobar Beverages is improving its cost forecasting and evaluating a new energy drink.

**Exhibit 1: Regression models for monthly distribution cost (48 months of data)**

| | Model 1 | Model 2 |
|---|---|---|
| Intercept | 18,000 | 9,500 |
| Cases shipped (coefficient) | 2.10 (t = 8.2) | 1.80 (t = 9.0) |
| Number of deliveries (coefficient) | — | 95 (t = 5.3) |
| R² | 0.78 | 0.93 |
| Adjusted R² | 0.77 | 0.92 |
| Standard error of the estimate | 6,500 | 3,600 |

Next month: 20,000 cases and 260 deliveries are expected.

**Exhibit 2: Monte Carlo simulation of the energy drink launch (10,000 trials)**

| Result | Value |
|---|---|
| Mean NPV | $1,200,000 |
| 5th percentile NPV | –$900,000 |
| 95th percentile NPV | $3,400,000 |
| Probability that NPV < 0 | 22% |

Single-point (base case) NPV estimate prepared earlier: $1,450,000.

**Exhibit 3: A chart from the marketing presentation**
A 3-D column chart compares this year's sales ($96 million) with the competitor's ($100 million). The vertical axis starts at $90 million, so the company's column appears only about 60% as tall as the competitor's (6 vs. 10 units above the axis). A second chart is a 3-D pie with nine slices showing sales by region.

**Tasks**

**3.1 (Multiple choice).** Which regression model should be used for forecasting, and why?
- A. Model 1, because it is simpler
- B. Model 2, because it has a higher adjusted R², a lower standard error, and both variables are significant
- C. Model 1, because its intercept is higher
- D. Model 2, because it has more variables, which always improves a model

**3.2 (Numeric entry).** Using the chosen model, forecast next month's distribution cost and an approximate 95% prediction interval.

**3.3 (Judgment).** Interpret the simulation results for the board. How do they change the picture given by the single-point estimate?

**3.4 (Judgment).** Identify the problems with the charts in Exhibit 3 and recommend better alternatives.

**3.5 (Judgment).** List three limitations of the regression and simulation models that management should keep in mind.

---
---

# Solutions

## Case 1 solutions

**1.1**
- **Data redundancy and inconsistency:** inventory data are stored in both the accounting and inventory systems and updated at different times, so reports show **different inventory figures**.
- **Manual interfaces and re-entry:** data must be exported, re-keyed, and reconciled between systems and spreadsheets, causing errors and the **15-day close**.
- **Poor, slow reporting and weak controls:** no single view of the business; spreadsheet budgets with limited access control and audit trail; decisions rely on outdated or conflicting information.

**1.2**

| | On-premise | Cloud |
|---|---|---|
| Up-front | 1,200,000 + 400,000 + 900,000 = 2,500,000 | 600,000 |
| Annual | 240,000 + 150,000 = 390,000 | 560,000 + 30,000 = 590,000 |
| **5-year total (undiscounted)** | 2,500,000 + 5 × 390,000 = **4,450,000** | 600,000 + 5 × 590,000 = **3,550,000** |
| **PV of costs** | 2,500,000 + 390,000 × 3.7908 = **3,978,412** | 600,000 + 590,000 × 3.7908 = **2,836,572** |

The **cloud ERP** is cheaper by about **$1,141,840** in present value terms (and $900,000 undiscounted). Over a longer horizon the gap would narrow, because cloud subscriptions continue while on-premise costs are front-loaded; the decision should also weigh qualitative factors.

**1.3**
- Time freed = 6 × 48,000 × 60% × 70% = **$120,960** per year.
- Net annual benefit = 120,960 – 45,000 = **$75,960**.
- Payback = 70,000 ÷ 75,960 ≈ **0.92 years** (about 11 months).
- The freed capacity (about 2.5 full-time staff) must be redeployed (e.g., to analysis) or reduced through attrition for the savings to be real.

**1.4 C.** A pilot in a few stores tests the system and procedures with limited risk; lessons are applied before rollout. A is high risk. B is too costly across 60 stores. D does not solve the problem.

**1.5**

| Risk | Response |
|---|---|
| Data security and privacy (customer and employee data held by the provider) | Review the provider's SOC 2 report and certifications; encryption; strong access controls and MFA; contractual security and breach notification terms |
| Availability and dependence on internet connectivity | Service level agreement with uptime guarantees and penalties; redundant internet links; provider's disaster recovery arrangements |
| Vendor lock-in and rising subscription prices | Contract terms on price increases; data export rights in standard formats; exit plan |
| Limited customization; processes must change | Business process analysis before implementation; change management and training; accept standard processes where possible |
| Data location and regulatory compliance | Contract specifying data residency in permitted locations |
| Loss of control over upgrade timing | Participate in provider release testing; test key processes before each release |

## Case 2 solutions

**2.1**

| # | Step |
|---|---|
| 1 | **Consolidation** (integrating three sources and standardizing member IDs) |
| 2 | **Cleaning** (handling missing values: impute, flag, or exclude) |
| 3 | **Cleaning** (correcting erroneous values and units) |
| 4 | **Transformation** (creating a new derived variable) |
| 5 | **Reduction** (selecting relevant variables) |

**2.2** One possible query:
```sql
SELECT Member_ID, Provider_ID, Service_Date, Amount,
       COUNT(*) AS Occurrences
FROM Claims
GROUP BY Member_ID, Provider_ID, Service_Date, Amount
HAVING COUNT(*) > 1
ORDER BY Occurrences DESC, Amount DESC;
```
`GROUP BY` collects identical combinations; `HAVING COUNT(*) > 1` keeps only those that appear more than once. The results should be reviewed, because some repeats may be legitimate (e.g., two identical sessions on the same day).

**2.3 B.** Model X is overfitted: 99% on training data but only 74% on unseen data. Model Y generalizes better (86% on test data) and, as a logistic regression with 14 variables, is easier to explain to investigators, providers, and regulators.

**2.4** Grouping providers without labels is **clustering**, an **unsupervised** technique. It discovers natural groups; analysts then examine small or unusual clusters (e.g., providers billing many high-cost procedures per patient). The fraud models in Exhibit 3 are **classification** models (supervised): they learn from claims already **labeled** fraudulent or legitimate and assign new claims to those predefined classes.

**2.5**
- **Roles:** a data governance council (senior management) approving policies; a chief data officer or equivalent; **data owners** (e.g., the head of claims for claims data) accountable for access and quality; **data stewards** maintaining definitions and quality rules; **IT data custodians** securing storage and backups; privacy/compliance officer.
- **Policies (any two):**
  - **Data classification and access policy:** health data classified as restricted; role-based access on a need-to-know basis; logging and review of access.
  - **Privacy and consent policy:** use of personal health data only for permitted purposes under applicable data protection law; de-identification or pseudonymization of data used for model development.
  - **Data quality standards** with measurable targets and monitoring.
  - **Retention and disposal policy:** keep claims data only as long as legally required and needed; secure deletion; litigation holds.
  - **Model governance policy:** validation, monitoring for drift and bias, documentation, and human review of flagged claims before action.

## Case 3 solutions

**3.1 B.** Model 2 explains more variation even after adjusting for the extra variable (adjusted R² 0.92 vs. 0.77), has a much smaller standard error (3,600 vs. 6,500), and both variables have t-statistics well above 2. D is wrong because adding variables does not always improve a model; adjusted R² is the right comparison.

**3.2**
- Forecast = 9,500 + 1.80 × 20,000 + 95 × 260 = 9,500 + 36,000 + 24,700 = **$70,200**.
- Approximate 95% prediction interval = 70,200 ± 2 × 3,600 = **$63,000 to $77,400**.
- (Model 1 would have predicted $60,000, ignoring the effect of the number of deliveries.)

**3.3**
- The **expected NPV ($1.2 million) is positive**, so on average the launch adds value, but it is lower than the single-point estimate of $1.45 million: the base case was optimistic or ignored the effect of combined uncertainties.
- There is a **22% probability of losing value** (NPV < 0), and a 5% chance of losing $900,000 or more.
- There is also substantial upside (5% chance of NPV above $3.4 million).
- The board should compare this risk profile with the company's **risk appetite** and consider ways to reduce downside risk: a test-market launch before a full launch, flexible production contracts, staged investment (real options), or partnering.

**3.4**

| Problem | Why it misleads | Better alternative |
|---|---|---|
| Column chart axis starts at $90 million | A 4% gap looks like a 40% gap (the company's column is 6 units tall against 10 for the competitor) | Start the axis at zero, or show the values and the percentage difference in a simple table or labeled bar chart |
| 3-D columns | Perspective distorts heights | Use flat 2-D bars |
| 3-D pie with nine slices | Hard to compare slice sizes; perspective exaggerates front slices | Use a sorted horizontal bar chart of sales by region (with values labeled) |
| Possibly missing context | Comparison to one competitor only | Add market share, trend over several years, and source of data |

**3.5** Limitations (any three):
- Regression relies on **historical relationships** that may change (new routes, fuel prices, outsourcing deliveries).
- Predictions are valid only within the **relevant range** of the data (e.g., 20,000 cases must be within past volumes).
- **Correlation is not causation**; omitted variables (fuel prices, wage rates) may matter.
- Simulation results depend on the **assumed probability distributions** and correlations between inputs; poor assumptions give misleading probabilities.
- Results can give **false precision**; they should be presented with ranges and used with management judgment and qualitative factors.
