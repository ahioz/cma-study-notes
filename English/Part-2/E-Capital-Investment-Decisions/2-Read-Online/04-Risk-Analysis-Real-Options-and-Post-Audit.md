# 4. Risk Analysis, Real Options, Qualitative Factors, and Post-Audits

**Part 2 · Section E · Topic 4**
**LOS covered:** E.1.h to E.1.n

Running example: **Hafr Plastics** extrusion line: base-case NPV $288,809 at 12% (Topic 2).

---

## 4.1 Approaches to risk in capital budgeting (LOS E.1.h)

Capital projects are risky because cash flows are estimates of an uncertain future. Approaches to incorporate risk:

| Approach | Description |
|---|---|
| **Sensitivity analysis** | Changes one input at a time to see its effect on NPV; identifies critical variables (§4.2) |
| **Scenario analysis** | Changes several inputs together to create best, base, and worst cases, often with probabilities (§4.2) |
| **Monte Carlo simulation** | Uses probability distributions for many inputs and thousands of random trials to produce a distribution of NPVs (§4.2) |
| **Risk-adjusted discount rate (RADR)** | Uses a higher discount rate for riskier projects (§4.3) |
| **Certainty equivalent approach** | Converts risky cash flows to their certain equivalents (lower amounts) and discounts them at the risk-free rate |
| **Shorter payback requirement** | Requires riskier projects to pay back faster (crude but common) |
| **Decision trees** | Map sequential decisions and chance events with probabilities to find expected values |
| **Real options analysis** | Values management's flexibility to change the project later (§4.4–4.5) |

Risk can be viewed at three levels: **stand-alone risk** (the project's own variability), **corporate (within-firm) risk** (its effect on the company's total risk, considering diversification across projects), and **market (beta) risk** (its effect on shareholders' diversified portfolios, which is what the cost of capital reflects in theory).

## 4.2 Sensitivity analysis, scenario analysis, and Monte Carlo simulation (LOS E.1.i)

### Sensitivity analysis
Shows how much NPV changes for a given change in one variable, and the **break-even value** of each variable (the value at which NPV = 0). Topic 2 showed that Hafr's NPV falls to zero if revenues fall by 13.4%.
- *Strength:* simple; highlights critical variables.
- *Weakness:* changes one variable at a time (variables often move together); gives no probabilities.

### Scenario analysis
Combines consistent changes in several variables into scenarios (e.g., a recession reduces volume and prices and raises unit costs) and estimates NPV under each, often weighting them by probabilities to get an **expected NPV** and a measure of dispersion.

> **Example 4.1: Scenario analysis for Hafr Plastics**
>
> | Scenario | Probability | Annual operating cash flow | NPV at 12% |
> |---|---|---|---|
> | Worst case (weak demand) | 0.25 | 250,000 | (71,669) |
> | Base case | 0.50 | 350,000 | 288,809 |
> | Best case (strong demand) | 0.25 | 450,000 | 649,286 |
>
> (Terminal cash flow of $180,000 in Year 5 in all scenarios.)
> - Expected NPV = 0.25 × (–71,669) + 0.50 × 288,809 + 0.25 × 649,286 = **$288,809**
> - Standard deviation of NPV = **$254,896**; coefficient of variation = 0.88
> - There is a 25% probability of a negative NPV.
>
> Management can compare this risk profile with other projects and with its risk appetite, and consider whether options (such as abandonment) can limit the worst case.

### Monte Carlo simulation
1. Specify probability distributions for key variables (volume, price, costs, life) and correlations among them.
2. A computer draws random values for each variable and calculates NPV; this is repeated thousands of times.
3. The result is a **distribution of NPVs**: expected NPV, standard deviation, probability that NPV < 0, percentiles.
- *Strengths:* considers many variables and interactions; gives a full risk profile.
- *Weaknesses:* requires estimates of distributions and correlations (garbage in, garbage out); can be complex and costly; does not by itself give a decision rule (management must judge acceptable risk).

## 4.3 Risk-adjusted discount rates (LOS E.1.j)

A **risk-adjusted discount rate** adds a risk premium to the base cost of capital for projects riskier than the company's average (and subtracts for less risky ones). It may be based on project categories (e.g., replacement: WACC; expansion: WACC + 2%; new products: WACC + 5%), divisional costs of capital, or the beta of comparable pure-play companies.

> **Example 4.2:** If Hafr's management judges the extrusion line riskier than average and requires 15% instead of 12%, NPV falls from $288,809 to **$187,746**, still positive: accept. At 20%, NPV is $44,052; the project remains acceptable up to its IRR of 21.7%.

**Advantages:** easy to apply and understand; consistent with the idea that investors demand higher returns for higher risk. **Disadvantages:** the size of the premium is subjective; a single higher rate penalizes distant cash flows more heavily, implicitly assuming risk grows over time (which may not be true); it combines time value and risk in one number.

## 4.4 Options to expand, accelerate, slow, or discontinue (LOS E.1.k)

Traditional NPV assumes a project is accepted and run as planned. In reality, managers can **adapt** as information emerges. This flexibility has value:
- **Expand** (or follow-on investments): if demand is strong, add capacity, enter new markets, or launch related products.
- **Accelerate**: speed up investment or production to capture a favorable market.
- **Slow (scale back, contract) or temporarily shut down**: reduce output or delay further spending if conditions are poor.
- **Discontinue (abandon)**: stop the project and sell the assets if results are poor, limiting losses.

Projects designed with such flexibility (modular plants, leased rather than purchased equipment, staged investments, flexible production systems) are worth more than rigid ones. Ignoring these options **understates** the value of projects, especially risky ones.

## 4.5 Real options (LOS E.1.l)

A **real option** is the right, but not the obligation, to take an action on a real (non-financial) asset in the future, such as expanding, abandoning, or delaying a project. Real options are analogous to financial options (Section B, Topic 3).

| Real option | Description | Financial analogy | Example |
|---|---|---|---|
| **Option to abandon** | Stop the project and sell the assets (or redeploy them) if it performs poorly | Put option (the salvage value is the "strike") | Selling Hafr's extrusion line to another manufacturer if demand collapses |
| **Option to delay (timing option)** | Wait before investing until uncertainty is resolved (prices, demand, regulation) | Call option | Holding land or a mining license until mineral prices rise |
| **Option to expand** | Invest more later if the project succeeds | Call option | Building a plant with space for a second production line |
| **Option to scale back (contract)** | Reduce operations if conditions are poor | Put option | Reducing shifts or closing part of a plant |

**Key points (no calculation required by the LOS):**
- **Expanded (strategic) NPV = traditional (static) NPV + value of real options.** A project with a slightly negative static NPV may be worth undertaking if it contains valuable options.
- Real options are **more valuable** when **uncertainty is high**, when the option lasts longer, and when management can respond to new information.
- Options to delay have a cost: lost cash flows during the waiting period and the risk that competitors move first.
- Real options are valued with decision trees, binomial models, or option-pricing models (e.g., Black-Scholes), but estimating their inputs is difficult.

## 4.6 Qualitative considerations (LOS E.1.m)

Capital investment decisions also depend on factors that are hard to quantify:
- **Strategic fit** with the company's mission, competitive position, and long-term plans.
- **Quality, flexibility, and speed** improvements (e.g., from automation) that may increase future sales.
- **Customer and market effects**: brand, customer satisfaction, market share, competitors' reactions.
- **Employee effects**: safety, morale, training needs, layoffs, union relations.
- **Legal, regulatory, and environmental** issues (emissions, permits, safety standards) and sustainability goals.
- **Technology risk**: obsolescence, reliability, compatibility with existing systems.
- **Political and country risk** for foreign investments; exchange rates.
- **Ethical and social responsibility** considerations; community impact.
- **Reliability of the estimates**: managers' optimism bias and the risk of manipulated forecasts to obtain approval.

Qualitative factors can justify rejecting a positive-NPV project or accepting a project with a small negative NPV; such decisions should be explicit and documented.

## 4.7 The post-audit (post-completion review) (LOS E.1.n)

A **post-audit** compares a project's **actual** results (costs, revenues, cash flows, timing) with the **estimates** in the original proposal, usually one or two years after implementation and at completion.

**Purposes and benefits:**
- **Improves forecasting:** managers who know their estimates will be reviewed make more careful, realistic forecasts (discouraging optimistic or biased proposals).
- **Improves operations:** identifies problems early so corrective action can be taken (or the project abandoned).
- **Learning:** lessons from successes and failures improve future capital budgeting procedures and estimates.
- **Accountability:** links managers' performance evaluation to the results of their projects.

**Difficulties:**
- Isolating a project's incremental cash flows after implementation is hard when it is integrated with other operations.
- Results are affected by uncontrollable factors (economy, competitors), so post-audits should not unfairly punish managers for reasonable decisions with bad outcomes.
- Post-audits take time and cost money; they are usually applied to large projects.
- Fear of post-audits may make managers too conservative, avoiding risky but valuable projects.

> **Example 4.3: Post-audit findings for Hafr Plastics (after 2 years)**
>
> | Item | Estimate (per year) | Actual (average of 2 years) |
> |---|---|---|
> | Incremental revenue | 800,000 | 720,000 |
> | Incremental cash operating costs | 400,000 | 430,000 |
>
> Actual after-tax operating cash flow ≈ (720,000 – 430,000) × 0.75 + 50,000 = $267,500, compared with $350,000 estimated. The review finds that the sales forecast assumed a major customer contract that was delayed, and that energy costs were underestimated. Actions: renegotiate energy contracts, pursue the delayed contract, and require independent review of sales forecasts in future proposals.

---

## 4.8 Exam traps

1. **Sensitivity analysis** changes one variable at a time; **scenario analysis** changes several together; **Monte Carlo** uses distributions and many trials.
2. A **risk-adjusted discount rate** raises the rate for riskier projects; it penalizes distant cash flows more.
3. **Certainty equivalents** are discounted at the **risk-free rate**.
4. **Real options** (abandon, delay, expand, scale back) add value; static NPV ignores them.
5. Real options are worth more when **uncertainty is higher**.
6. The abandonment option is like a **put**; expansion and delay options are like **calls**.
7. Post-audits improve **forecasting, operations, and accountability**, but must consider uncontrollable factors.

---

## Key takeaways
- Risk in capital budgeting is addressed with sensitivity, scenario, and simulation analyses, risk-adjusted discount rates, certainty equivalents, decision trees, and real options.
- Scenario analysis and Monte Carlo simulation give the expected NPV and the dispersion of possible outcomes.
- Managerial flexibility (options to expand, accelerate, slow, abandon, or delay) adds value that static NPV ignores.
- Qualitative factors such as strategy, employees, the environment, and estimate reliability can be decisive.
- Post-audits compare actual results with estimates to improve forecasts, operations, and accountability.
