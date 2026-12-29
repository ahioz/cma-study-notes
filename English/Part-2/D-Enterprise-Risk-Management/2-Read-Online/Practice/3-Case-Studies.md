# Part 2 · Section D: Case Studies

**Enterprise Risk Management · 3 case-based questions**

These cases follow the style of the CMA exam's case-based questions: a scenario, then several related requirements that mix calculations and written explanations. Allow about 20 to 30 minutes per case. Solutions are at the end; try each case on your own first.

All companies and figures are fictional.

---

## Case 1: Red Sea Shipping (measuring risk)

Red Sea Shipping operates container vessels. Its risk manager has estimated the annual distribution of uninsured cargo damage losses:

| Annual loss | Probability |
|---|---|
| $0 | 0.70 |
| $500,000 | 0.20 |
| $2,000,000 | 0.08 |
| $10,000,000 | 0.02 |

The company's largest vessel is worth $40 million. Red Sea also holds a portfolio of fuel futures worth $8 million, with a daily standard deviation of returns of 2.5%. Expected operating cash flow next year is $30 million with a standard deviation of $6 million (normally distributed); debt service of $22 million is due next year.

**Required:**
1. Calculate the expected annual cargo loss, and explain how expected losses should be managed.
2. Calculate the unexpected loss at the 95% and 99% confidence levels, and explain how unexpected losses should be covered. What is the maximum possible loss from a single vessel?
3. Calculate the one-day and five-day 95% VaR of the fuel futures portfolio (z = 1.645), and explain two limitations of VaR.
4. Calculate the 95% cash flow at risk, and estimate the probability that operating cash flow will not cover the debt service. Recommend two actions.

---

## Case 2: Qassim Foods (risk responses and cost-benefit)

Qassim Foods produces packaged dairy products. The risk committee is reviewing its top risks (likelihood and impact on 1–5 scales):

| Risk | Likelihood | Impact |
|---|---|---|
| Product contamination leading to a recall | 2 | 5 |
| Loss of the main packaging supplier | 3 | 4 |
| Milk price increases | 4 | 3 |
| Minor workplace injuries | 4 | 1 |
| New food labeling regulation | 3 | 2 |

For the product recall risk, the company estimates a 10% annual probability and an impact of $3,000,000. Options:
- **Insurance:** a recall policy with a premium of $380,000 a year and a $200,000 deductible.
- **Quality assurance (QA) system:** costs $150,000 a year and would reduce the probability to 4% and the impact to $2,500,000. If the QA system is installed, the insurer would cut the premium to $160,000 (same deductible).

**Required:**
1. Rank the risks using a likelihood × impact score, describe how a risk map would present them, and suggest an appropriate response (avoid, retain, reduce, transfer, exploit) for each.
2. Calculate the inherent expected loss from the recall risk and the expected annual cost of buying insurance only.
3. Calculate the residual expected loss and net benefit of the QA system alone, and the expected annual cost of QA plus insurance.
4. Recommend a response for the recall risk, considering risk appetite and qualitative factors.
5. Distinguish risk appetite, risk tolerance, and risk capacity, using Qassim Foods as an example.

---

## Case 3: Riyadh Health Clinics (implementing ERM)

Riyadh Health Clinics operates 25 outpatient clinics. Risks have been managed separately: the finance department buys insurance, IT handles cybersecurity, and clinic managers deal with patient safety. After a ransomware attack shut down appointment systems for four days, the board asked management to implement enterprise risk management based on the 2017 COSO framework.

**Required:**
1. Explain how ERM differs from the clinics' current approach, and list four benefits ERM could bring.
2. Describe the five components of the COSO 2017 framework and give one practical action Riyadh Health Clinics could take under each.
3. Recommend four techniques the clinics could use to identify risk events, including at least one leading indicator.
4. Describe the roles of the board, management, a chief risk officer, and internal audit (using the Three Lines Model).
5. Explain how scenario analysis could be used for the ransomware risk, and list three mitigation strategies.

---
---

# Solutions

## Case 1 solution: Red Sea Shipping

**1. Expected loss**

Expected loss = 0.20 × 500,000 + 0.08 × 2,000,000 + 0.02 × 10,000,000 = 100,000 + 160,000 + 200,000 = **$460,000**.
Expected losses are a normal cost of doing business: they should be budgeted, built into freight rates, and reduced where cost-effective (loss prevention, better handling, container inspection).

**2. Unexpected and maximum possible loss**

Cumulative probabilities: $0 → 70%; $500,000 → 90%; $2,000,000 → 98%; $10,000,000 → 100%.
- Loss at 95% confidence = $2,000,000 → **unexpected loss = 2,000,000 – 460,000 = $1,540,000**
- Loss at 99% confidence = $10,000,000 → **unexpected loss = $9,540,000**
- Unexpected losses must be covered by **capital and reserves** (equity, liquidity buffers, committed credit lines) or **transferred** (cargo insurance with appropriate deductibles, catastrophe cover).
- **Maximum possible loss** from a single vessel = **$40 million** (total loss of the vessel), plus any cargo and liability claims; this is usually insured through hull and protection-and-indemnity insurance.

**3. VaR of the fuel futures portfolio**

- One-day 95% VaR = 1.645 × 0.025 × 8,000,000 = **$329,000**
- Five-day 95% VaR = 329,000 × √5 = **$735,666**

(The LOS says VaR calculations are not required; this practises the concept.)

Limitations: VaR does not show the size of losses beyond the 95% level (5% of days will be worse); it assumes normal distributions and stable volatility, which often fail in crises; results depend on the method and historical period; and it can create false confidence. It should be supplemented by stress tests and expected shortfall.

**4. Cash flow at risk**

- CFaR (95%) = 1.645 × 6 = **$9.87 million**: at 95% confidence, cash flow should not fall below 30 – 9.87 = $20.13 million.
- Probability that cash flow < $22 million: z = (22 – 30) ÷ 6 = –1.33 → about **9%**.

There is roughly a 9% chance that operating cash flow will not cover debt service, above a typical 5% tolerance. Recommended actions: arrange a committed revolving credit line or liquidity reserve; hedge fuel and freight exposures to reduce cash flow volatility; refinance part of the debt to extend maturities; and set a cash flow tolerance and monitor it monthly.

## Case 2 solution: Qassim Foods

**1. Ranking and responses**

| Risk | Score | Rank | Suggested response |
|---|---|---|---|
| Loss of main packaging supplier | 3 × 4 = 12 | 1 | **Reduce**: qualify a second supplier, hold safety stock; **transfer** part through contracts |
| Milk price increases | 4 × 3 = 12 | 1 | **Reduce/transfer**: long-term supply contracts, price adjustment clauses with customers, hedging where available |
| Product contamination / recall | 2 × 5 = 10 | 3 | **Reduce** (QA system) and **transfer** residual through recall insurance; high impact makes it a priority despite lower likelihood |
| New labeling regulation | 3 × 2 = 6 | 4 | **Reduce/accept**: monitor regulation, plan packaging changes |
| Minor workplace injuries | 4 × 1 = 4 | 5 | **Reduce** through safety training; **retain** small costs; workers' compensation insurance as legally required |

A **risk map** plots each risk on a grid of likelihood (horizontal) and impact (vertical), with red, amber, and green zones. The recall risk sits in the high-impact zone even though its likelihood is low; supplier and milk price risks sit in the red/amber zone. The map is used to show the board the inherent and residual positions.

**2. Inherent expected loss and insurance only**

- Inherent expected loss = 10% × 3,000,000 = **$300,000**
- Insurance only: expected annual cost = 380,000 + 10% × 200,000 = **$400,000** (and the maximum annual cost is limited to premium plus deductible, $580,000)

**3. QA system**

- Residual expected loss = 4% × 2,500,000 = **$100,000**
- Net benefit of QA alone = (300,000 – 100,000) – 150,000 = **$50,000** a year
- QA plus insurance: 150,000 + 160,000 + 4% × 200,000 = **$318,000** expected annual cost (compared with $250,000 for QA alone, but with the large loss transferred)

**4. Recommendation**

Install the QA system: it has a positive net benefit, reduces the likelihood and severity of contamination (protecting consumers and the brand, which insurance cannot do), and lowers insurance premiums. Whether to add insurance depends on risk appetite and capacity: with QA alone, Qassim still faces a 4% chance of a $2.5 million loss. If such a loss would strain liquidity or breach covenants, the extra expected cost of insurance ($68,000 a year) is a reasonable price for transferring the catastrophic portion. For a food company, reputational harm and regulatory sanctions from a recall make a low appetite for this risk appropriate. **Recommendation: QA plus insurance.**

**5. Appetite, tolerance, and capacity**

- **Risk appetite:** the amount and type of risk Qassim is willing to accept, e.g., "very low appetite for food safety risk: we will invest in prevention and transfer catastrophic recall losses; moderate appetite for commodity price risk."
- **Risk tolerance:** acceptable variation around objectives, e.g., "gross margin between 28% and 32%"; "no more than one minor quality incident per quarter."
- **Risk capacity:** the maximum loss Qassim could absorb without threatening survival, determined by equity, cash, and borrowing capacity, e.g., about $5 million. Appetite must remain well within capacity.

## Case 3 solution: Riyadh Health Clinics

**1. ERM vs. the current approach; benefits**

The current approach is **siloed**: each function manages its own risks, with no common view, appetite, or prioritization; the ransomware attack showed that an IT risk can become an operational, patient safety, financial, and reputational risk at the same time. ERM is **integrated, enterprise-wide, and linked to strategy**; it takes a **portfolio view** of interdependent risks, considers opportunities, and is overseen by the board.
Benefits: fewer surprises and losses; better allocation of resources to the most important risks; improved resilience and continuity of patient care; better compliance with health and data protection regulations; more informed strategic decisions (e.g., opening new clinics); greater confidence of regulators, lenders, and patients.

**2. COSO 2017 components and actions**

| Component | Example action |
|---|---|
| **Governance and Culture** | Board risk committee oversees ERM; define a culture where staff report incidents and near misses without fear |
| **Strategy and Objective-Setting** | Define risk appetite (e.g., zero appetite for patient safety risks; low appetite for data breaches) and consider risk when choosing growth strategies |
| **Performance** | Identify and assess risks across clinics, prioritize them on a risk map, implement responses (backups, training), and develop a portfolio view |
| **Review and Revision** | Review risk and performance after major changes (new IT system, new regulation) and improve ERM practices annually |
| **Information, Communication, and Reporting** | Use a risk register and dashboards with KRIs; report the top risks and their status to the board quarterly |

**3. Event identification techniques**

Facilitated workshops with clinic managers, doctors, and IT staff; event inventories (industry lists of healthcare and cyber risks); process flow analysis of patient journeys (appointments, treatment, billing); loss event and incident databases (including near misses); and **leading indicators** such as phishing test failure rates, unpatched system counts, staff turnover, and patient complaint trends.

**4. Roles (Three Lines Model)**

- **Board:** oversees ERM, approves risk appetite, reviews the risk profile and major risks.
- **Management (first line):** clinic and functional managers own and manage risks in daily operations and implement controls.
- **Chief risk officer and risk/compliance functions (second line):** design the ERM framework, provide tools and expertise, aggregate and report risks, and challenge the first line.
- **Internal audit (third line):** provides independent assurance to the board on the effectiveness of ERM and controls.

**5. Scenario analysis and mitigation for ransomware**

Develop scenarios such as "all clinic systems unavailable for 7 days" and "patient records stolen and published." Estimate effects on patient care (cancelled appointments), revenue, recovery costs, regulatory fines, legal claims, and reputation; compare with risk appetite and capacity; and define triggers and responses.
Mitigation strategies: offline and immutable data backups with tested restoration; network segmentation, multi-factor authentication, and regular patching; staff phishing training; incident response and business continuity plans (paper-based procedures for clinics); and cyber insurance to transfer residual financial losses.
