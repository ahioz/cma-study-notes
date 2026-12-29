# 1. Types of Risk and Risk Measurement

**Part 2 · Section D · Topic 1**
**LOS covered:** D.a to D.g, D.r, D.s

---

## 1.1 What risk is

**Risk** is the possibility that events will occur and affect the achievement of an organization's strategy and objectives. Risk has two sides:
- **Downside risk (pure or hazard risk):** the possibility of loss only (fire, theft, injury).
- **Upside and downside risk (speculative risk):** outcomes can be better or worse than expected (a new product, an investment, a currency position). Managing risk includes seizing **opportunities**, not only avoiding losses.

**Uncertainty** in a narrow sense means outcomes whose probabilities cannot be estimated; **risk** means outcomes whose probabilities can be estimated. In practice, both terms are used broadly.

## 1.2 Categories of risk (LOS D.a)

| Category | Meaning | Examples |
|---|---|---|
| **Business risk** | Uncertainty about operating results because of the nature of the business: demand, competition, cost structure, product life cycles. Business risk is often described as the risk inherent in the company's operations before financing | Falling demand, new competitors, changing customer tastes, high operating leverage |
| **Hazard risk** | Risks of loss from accidents, natural events, and other insurable perils | Fire, flood, earthquake, theft, injury to employees or customers, product liability |
| **Financial risk** | Risks arising from financial markets and financing decisions | Interest rate risk, foreign exchange risk, commodity price risk, credit (default) risk, liquidity risk, and the risk from using debt (financial leverage) |
| **Operational risk** | Risk of loss from inadequate or failed internal processes, people, and systems, or from external events (§1.3) | Errors, fraud, IT failures, supply chain disruptions, cyberattacks |
| **Strategic risk** | Risks that affect the company's ability to achieve its strategic objectives; arise from strategic decisions or changes in the business environment | A failed acquisition, a wrong technology bet, disruptive competitors, reputational damage, changes in regulation affecting the business model |

Categories overlap: a cyberattack is an operational risk that can become a strategic (reputation) risk; a supplier's bankruptcy is an operational and credit risk.

## 1.3 Operational risk (LOS D.b)

The Basel Committee on Banking Supervision defines operational risk as **the risk of loss resulting from inadequate or failed internal processes, people, and systems, or from external events**. It includes legal risk but excludes strategic and reputational risk in that definition.

| Source | Examples |
|---|---|
| **Processes** | Transaction errors, poor documentation, inadequate controls, model errors, supply chain failures |
| **People** | Human error, fraud, insufficient skills, loss of key staff, health and safety incidents, labor disputes |
| **Systems** | IT failures, software bugs, data corruption, cyberattacks, inadequate backup |
| **External events** | Natural disasters, pandemics, terrorism, power outages, failures of outsourcing providers |

Operational risk is present in every activity, often does not produce any upside, and is managed mainly through internal controls, process design, training, business continuity planning, and insurance.

## 1.4 Legal, compliance, and political risk (LOS D.c)

- **Legal risk:** the risk of loss from lawsuits, unenforceable contracts, or changes in laws (e.g., product liability claims, contract disputes, intellectual property infringement).
- **Compliance (regulatory) risk:** the risk of penalties, sanctions, or loss of license from failure to comply with laws, regulations, and standards (tax, environmental, data protection, anti-bribery, securities laws, industry regulations).
- **Political risk:** the risk that political decisions or instability in a country will affect the company: expropriation or nationalization, restrictions on converting or remitting currency, changes in taxes or tariffs, sanctions, war, civil unrest, corruption. It is particularly important for multinational companies and is managed through diversification, political risk insurance, local partners, and careful contract structures.

## 1.5 Volatility and time (LOS D.d)

**Volatility** is the degree of variation in a variable (prices, earnings, cash flows), usually measured by the **standard deviation**. Higher volatility means greater risk.

**Effect of time:** the longer the time horizon, the wider the range of possible outcomes. When period-to-period changes are independent, volatility grows with the **square root of time**:

```
σ(T periods) = σ(1 period) × √T
```

> **Example 1.1: Volatility and time**
> A share price has a daily standard deviation of 1.2%. Over 10 trading days: 1.2% × √10 = **3.8%**; over a year of 250 trading days: 1.2% × √250 = **19.0%**.
> The range of possible outcomes over a year is much wider than over a day, although it grows less than proportionally with time.

Implications: longer-term projects and contracts carry more uncertainty; risk measures (such as value at risk, §1.10) must state the time horizon; and companies with long-term exposures (long-term debt, long-term contracts) need risk management over longer horizons.

## 1.6 Capital adequacy: solvency, liquidity, and reserves (LOS D.e)

**Capital adequacy** is the ability of an organization to absorb unexpected losses and still meet its obligations and continue operating.

- **Solvency:** the ability to meet long-term obligations; total assets exceed total liabilities, and the company can pay its debts as they fall due over time. Measures: debt-to-equity, debt-to-assets, interest coverage (Section A, Topic 2).
- **Liquidity:** the ability to meet short-term obligations; having enough cash, liquid assets, and committed credit lines. Measures: current ratio, quick ratio (Section A, Topic 2), cash flow forecasts (Section B, Topic 6).
- **Reserves:** funds or capital set aside to absorb losses: equity capital, retained earnings, insurance reserves, self-insurance funds, contingency reserves, and unused borrowing capacity.

The amount of capital and liquidity a company needs depends on its **risk profile**: companies with more volatile cash flows and larger potential losses need more equity and liquidity. Banks and insurers are subject to **regulatory capital requirements** (e.g., Basel III capital and liquidity ratios; insurance solvency regimes) that link required capital to measured risk. Non-financial companies use similar ideas: **economic capital** is the amount of capital needed to cover unexpected losses at a chosen confidence level (§1.8).

## 1.7 Probability and expected loss (LOS D.f)

Risk assessment considers two dimensions:
- **Likelihood (probability):** how likely the event is to occur in a period.
- **Impact (severity, consequence):** the size of the loss (or gain) if it occurs.

```
Expected loss = Probability of the event × Loss if it occurs
For several outcomes: Expected loss = Σ (Probability × Loss)
```

> **Example 1.2: Expected loss**
> Tabuk Logistics estimates a 5% annual probability of a warehouse fire that would cause a loss of $2,000,000.
> Expected annual loss = 0.05 × 2,000,000 = **$100,000**.
>
> A more detailed estimate of annual losses from all warehouse incidents:
>
> | Annual loss | Probability | Probability × Loss | Cumulative probability |
> |---|---|---|---|
> | $0 | 0.80 | 0 | 0.80 |
> | $200,000 | 0.15 | 30,000 | 0.95 |
> | $1,000,000 | 0.04 | 40,000 | 0.99 |
> | $4,000,000 | 0.01 | 40,000 | 1.00 |
> | **Expected loss** | | **110,000** | |

Expected loss is the average loss over many periods; it is a normal cost of doing business that should be built into prices and budgets. It does not show how bad things could get in a single bad year, which is why unexpected loss is also measured.

## 1.8 Unexpected loss and maximum possible loss (LOS D.g)

- **Unexpected loss:** the amount by which the actual loss could **exceed the expected loss** at a chosen confidence level (e.g., 95% or 99%). It is often measured as the loss at that confidence level minus the expected loss, or by the standard deviation of losses. Unexpected losses must be covered by **capital and reserves**.
- **Maximum possible loss (worst case):** the largest loss that could occur (e.g., total destruction of an asset, the full value of a contract, or the total amount invested). **Maximum probable loss** is the largest loss that is reasonably likely, considering protective measures.

> **Example 1.3: Unexpected and maximum possible loss (Tabuk Logistics, continued)**
> - Expected loss = $110,000
> - Loss at the 99% confidence level = $1,000,000 (the loss will not exceed this amount in 99% of years)
> - **Unexpected loss at 99% = 1,000,000 – 110,000 = $890,000**: the capital Tabuk should hold (or insurance it should buy) to cover a bad year at that confidence level.
> - **Maximum possible loss = $4,000,000** (all warehouses and contents destroyed).
>
> Tabuk might budget $110,000 a year for expected losses, hold reserves or insurance for the unexpected $890,000, and buy catastrophe insurance for losses up to $4,000,000.

**Loss distributions** are usually skewed: many small losses and a few very large ones (**tail risk**). Risk managers pay special attention to **low-probability, high-impact** events, which simple expected values underweight.

## 1.9 Cash flow at risk, earnings at risk, and earnings distributions (LOS D.r)

Non-financial companies are more concerned about cash flows and earnings than about the market value of a trading portfolio. They use measures similar to VaR (§1.10):

- **Cash flow at risk (CFaR):** the maximum shortfall of cash flow below its expected level over a period, at a given confidence level.
- **Earnings at risk (EaR):** the maximum shortfall of earnings below expected (or budgeted) earnings over a period, at a given confidence level.
- **Earnings distributions and EPS distributions:** probability distributions of possible earnings (or EPS) outcomes, often built with **Monte Carlo simulation** of key risk factors (prices, volumes, exchange rates, interest rates). They show the probability of missing earnings targets, breaching debt covenants, or reporting a loss.

> **Example 1.4: Cash flow at risk and earnings at risk**
> Najd Chemicals expects operating cash flow of $50 million next year, with a standard deviation of $8 million (normally distributed).
> - At 95% confidence (one-tailed z = 1.645): the minimum likely cash flow = 50 – 1.645 × 8 = **$36.84 million**
> - **CFaR (95%) = $13.16 million**: there is a 5% chance that cash flow will fall more than $13.16 million below expectations.
>
> Expected net income is $24 million (standard deviation $5 million) on 20 million shares (expected EPS $1.20). At 95% confidence, net income should not fall below 24 – 1.645 × 5 = $15.78 million: **EaR = $8.23 million**; EPS would be about $0.79.
>
> If Najd's loan covenant requires operating cash flow of at least $35 million: z = (35 − 50) ÷ 8 = −1.875, so the probability of a breach is about 3%, which is below 5% because $35 million is below the 95% floor of $36.84 million. Management may still hedge or arrange additional liquidity.

## 1.10 Value at risk (VaR) (LOS D.s)

**Value at risk (VaR)** is the **maximum loss** in the value of a portfolio (or company) expected over a specified **time period** at a specified **confidence level**, under normal market conditions.

Example statement: "The one-day 95% VaR is $197,400" means that on 95% of days the loss should not exceed $197,400; on 5% of days (about one day in 20) it will be larger.

**Methods:**
- **Parametric (variance-covariance):** assumes normally distributed returns: VaR = z × σ × portfolio value (× √T for T periods).
- **Historical simulation:** applies actual past changes in risk factors to the current portfolio.
- **Monte Carlo simulation:** generates thousands of random scenarios from assumed distributions.

> **LOS note:** LOS D.1.s says VaR calculations are not required. Focus on what VaR means, its three methods, and its limitations; the calculation below is shown only to make the concept concrete.

> **Example 1.5: Parametric VaR**
> A treasury portfolio is worth $10 million; its daily return standard deviation is 1.2%.
> - One-day 95% VaR = 1.645 × 0.012 × 10,000,000 = **$197,400**
> - One-day 99% VaR = 2.326 × 0.012 × 10,000,000 = **$279,120**
> - Ten-day 95% VaR = 197,400 × √10 = **$624,234**

**Limitations of VaR:**
- It does **not** say how large losses can be beyond the confidence level (tail losses); **conditional VaR (expected shortfall)** measures the average loss in the worst cases.
- It relies on assumptions (normal distribution, stable correlations, historical data) that often fail in crises.
- Different methods and parameters give different results; it can give a false sense of security.
- It should be complemented with **stress testing and scenario analysis** (Topic 3).

---

## 1.11 Exam traps

1. **Hazard** risks are insurable perils; **financial** risks come from markets and financing; **operational** risks come from processes, people, systems, and external events; **strategic** risks affect strategy.
2. Volatility grows with the **square root of time**.
3. **Expected loss** = probability × loss; it is a cost of doing business, covered by pricing and budgets.
4. **Unexpected loss** = loss at a confidence level – expected loss; it is covered by **capital**.
5. **Maximum possible loss** is the worst case, not the most likely.
6. **VaR** = maximum loss over a period at a confidence level; it does not measure losses beyond that level.
7. CFaR and EaR apply VaR thinking to **cash flows and earnings** of non-financial companies.
8. Solvency is long-term; liquidity is short-term.

---

## Key takeaways
- Risks are classified as business, hazard, financial, operational, and strategic, plus legal, compliance, and political risks; categories overlap.
- Operational risk arises from processes, people, systems, and external events.
- Volatility measures risk and increases with the time horizon.
- Capital adequacy (solvency, liquidity, reserves) allows a company to absorb unexpected losses.
- Expected loss, unexpected loss, and maximum possible loss describe different parts of the loss distribution.
- VaR, CFaR, and EaR quantify potential losses at a confidence level over a period, but must be supplemented by stress tests and scenario analysis.
