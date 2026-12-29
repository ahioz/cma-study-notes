# Part 2 · Section E: Case Studies

**Capital Investment Decisions · 3 case-based questions**

These cases follow the style of the CMA exam's case-based questions: a scenario, then several related requirements that mix calculations and written explanations. Allow about 20 to 30 minutes per case. Solutions are at the end; try each case on your own first.

All companies and figures are fictional.

---

## Case 1: Tabuk Dates Packaging (replacement decision)

Tabuk Dates Packaging is considering replacing an old packing machine with a new automated machine.

- **New machine:** price $600,000; installation $40,000. Depreciated straight-line over 4 years for tax, zero tax salvage. Expected sale value at the end of Year 4: $60,000.
- **Old machine:** tax book value $50,000, being depreciated at $12,500 a year for 4 more years; it can be sold today for $30,000; it would have no value at the end of Year 4.
- The new machine will reduce cash operating costs by $260,000 a year.
- Because the new machine reduces spoilage, inventory can be reduced by $20,000 at the start; the inventory level returns to normal when the machine is retired at the end of Year 4.
- Tax rate 25%; cost of capital 10%.

**Required:**
1. Calculate the initial investment.
2. Calculate the annual incremental operating cash flow for Years 1 to 4.
3. Calculate the terminal cash flow at the end of Year 4.
4. Calculate the NPV, IRR (approximate), profitability index, payback, and discounted payback. Should Tabuk replace the machine?
5. A manager argues that the $20,000 loss on selling the old machine makes replacement unattractive. Respond.

---

## Case 2: Jeddah Print Solutions (mutually exclusive projects)

Jeddah Print Solutions must choose one of two printing machines for a new contract. Both have 4-year lives and no salvage value. After-tax cash flows:

| Year | Machine M1 | Machine M2 |
|---|---|---|
| 0 | (300,000) | (600,000) |
| 1–4 (each year) | 125,000 | 230,000 |

The cost of capital is 12% (4-year annuity factor 3.0373).

**Required:**
1. Calculate the NPV, IRR, profitability index, and payback of each machine.
2. Explain why the methods rank the machines differently, and recommend a machine.
3. Calculate the crossover rate (approximately) and explain how the decision would change if the cost of capital were 16%.
4. If the company could invest only $300,000 in total this year, which machine should it choose? Explain.
5. Explain the reinvestment rate assumptions of NPV and IRR and how MIRR addresses the difference.

---

## Case 3: Al Jouf Solar Farms (risk and real options)

Al Jouf Solar Farms is evaluating a new solar plant that costs $800,000 and is expected to generate after-tax cash flows of $260,000 a year for 5 years. The company's WACC is 10%, but solar projects in new regions are considered riskier than average, and management uses a 14% risk-adjusted rate for them.

Management has prepared three scenarios for the project's NPV at the risk-adjusted rate:

| Scenario | Probability | NPV |
|---|---|---|
| Poor sunlight and low tariffs | 0.20 | (150,000) |
| Expected | 0.60 | 120,000 |
| Favorable tariffs | 0.20 | 300,000 |

The scenario NPVs come from management's separate operating forecasts for each scenario. They are not derived from the $260,000 single-point estimate, so the probability-weighted expected NPV need not equal the point-estimate NPV.

The plant is designed so that a second phase could be added in Year 3 if results are good, and the panels could be sold to another operator if the project fails.

**Required:**
1. Calculate NPV at the WACC and at the risk-adjusted rate, and the IRR (approximate). Discuss the advantages and disadvantages of using a risk-adjusted discount rate.
2. Calculate the expected NPV and the standard deviation of NPV from the scenarios. What is the probability of a negative NPV?
3. Explain how Monte Carlo simulation could improve the analysis.
4. Identify the real options in the project and explain how they affect its value (no calculation required).
5. List four qualitative factors and explain how a post-audit should be designed for this project.

---
---

# Solutions

## Case 1 solution: Tabuk Dates Packaging

**1. Initial investment**

| Item | Amount ($) |
|---|---|
| New machine and installation | (640,000) |
| Sale of old machine | 30,000 |
| Tax saving on loss: (50,000 – 30,000) × 25% | 5,000 |
| Reduction in inventory (working capital released) | 20,000 |
| **Initial investment** | **(585,000)** |

**2. Annual operating cash flow (Years 1 to 4)**

- Incremental depreciation = 640,000 ÷ 4 – 12,500 = 160,000 – 12,500 = $147,500 (the old machine's depreciation would have continued if it were kept)
- After-tax cost savings = 260,000 × 0.75 = $195,000
- Depreciation tax shield = 147,500 × 0.25 = $36,875
- **Annual operating cash flow = $231,875**

**3. Terminal cash flow (Year 4)**

- After-tax salvage of new machine = 60,000 × (1 – 0.25) = $45,000 (old machine would have had no value)
- Inventory returns to normal: working capital investment of $20,000 (outflow)
- **Terminal cash flow = $25,000**; Year 4 total = 231,875 + 25,000 = **$256,875**

**4. Evaluation**

Cash flows: Year 0: –585,000; Years 1–3: 231,875; Year 4: 256,875.
- **NPV at 10% = $167,088**
- **IRR ≈ 22.4%** (> 10%)
- **PI = (585,000 + 167,088) ÷ 585,000 = 1.29**
- **Payback = 2 + (585,000 – 463,750) ÷ 231,875 = 2.52 years**
- **Discounted payback ≈ 3.05 years**

**Recommendation:** replace the machine; it adds about $167,000 of value, with an IRR well above the cost of capital and recovery within about 2.5 years. Before deciding, management should test sensitivity to the cost savings and confirm the reliability and support of the new machine.

**5. The loss on sale**

The old machine's book value is a **sunk cost**; the accounting loss does not affect cash flows except through taxes. The loss actually creates a **tax saving** of $5,000, which is included in the analysis. What matters is the incremental after-tax cash flow from replacing versus keeping, which gives a positive NPV.

## Case 2 solution: Jeddah Print Solutions

**1. Evaluation**

| | M1 | M2 |
|---|---|---|
| PV of inflows (× 3.03735) | 379,669 | 698,590 |
| **NPV** | **79,669** | **98,590** |
| **IRR** | **24.1%** | 19.6% |
| **PI** | **1.27** | 1.16 |
| **Payback** | **2.4 years** | 2.6 years |

**2. Ranking conflict and recommendation**

IRR, PI, and payback favor M1; NPV favors M2. The conflict arises from **scale differences**: M1 earns a higher percentage return on a smaller investment, while M2 creates more total value. Because the machines are mutually exclusive and the goal is to maximize shareholder wealth, choose **M2**, which adds $18,921 more value. The incremental investment of $300,000 in M2 earns about 15% (the crossover rate), above the 12% cost of capital.

**3. Crossover rate and a 16% cost of capital**

The crossover rate is the IRR of the differential cash flows (–300,000; +105,000 a year for 4 years) ≈ **15.0%**. At a cost of capital above 15%, M1 has the higher NPV. At 16%: NPV(M1) = $49,773 and NPV(M2) = $43,582 → choose **M1**.

**4. Capital rationing of $300,000**

M2 cannot be funded. M1 has a positive NPV ($79,669) and fits the budget, so choose M1. Under capital rationing, the goal is to maximize total NPV within the budget; the profitability index helps rank divisible projects.

**5. Reinvestment assumptions**

NPV assumes intermediate cash flows are reinvested at the **cost of capital** (12%); IRR assumes reinvestment at the **IRR** (24.1% for M1, 19.6% for M2), which is often unrealistic and exaggerates the advantage of high-IRR projects. **MIRR** compounds the inflows at the cost of capital to a terminal value and finds the rate that equates it with the investment, giving a more realistic return and rankings more consistent with NPV.

## Case 3 solution: Al Jouf Solar Farms

**1. NPV, IRR, and risk-adjusted rate**

- NPV at 10% = 260,000 × 3.79079 – 800,000 = **$185,605**
- NPV at 14% = 260,000 × 3.43308 – 800,000 = **$92,601**
- IRR ≈ **18.7%**

The project is acceptable even at the risk-adjusted rate. **Advantages** of a risk-adjusted rate: simple, intuitive, consistent with the principle that higher risk requires higher return. **Disadvantages:** the premium (4% here) is subjective; a constant higher rate penalizes distant cash flows more heavily, implying that risk grows over time; it does not show the range of possible outcomes.

**2. Scenario analysis**

- Expected NPV = 0.2 × (–150,000) + 0.6 × 120,000 + 0.2 × 300,000 = **$102,000**
- Standard deviation = √[0.2 × (–252,000)² + 0.6 × (18,000)² + 0.2 × (198,000)²] = **$144,000**
- Probability of a negative NPV = **20%** (the poor scenario)

Note that the expected NPV from the scenarios ($102,000) differs from the point-estimate NPV in requirement 1 ($92,601) because the scenarios use different underlying forecasts.

The project has a positive expected NPV but a significant chance of loss; management must judge whether this fits its risk appetite and whether the options below reduce the downside.

**3. Monte Carlo simulation**

Instead of three discrete scenarios, the analyst would assign probability distributions to key variables (solar output, tariff levels, operating costs, plant life, construction cost) and their correlations, run thousands of trials, and obtain a full distribution of NPVs: expected NPV, standard deviation, percentiles, and the probability of NPV < 0. This captures interactions among variables that scenario analysis simplifies, although it depends on the quality of the assumed distributions.

**4. Real options**

- **Option to expand** (second phase in Year 3 if results are good): like a call option; it adds value because the company invests more only if conditions are favorable.
- **Option to abandon** (sell panels to another operator if the project fails): like a put option; it limits losses in the poor scenario.
- Possibly an **option to delay** construction until tariffs are confirmed.

These options increase the project's value above its static NPV (expanded NPV = static NPV + option value), and their value is higher because uncertainty about sunlight and tariffs is high.

**5. Qualitative factors and post-audit**

Qualitative factors: strategic positioning in renewable energy and alignment with national energy targets; environmental benefits and reputation; regulatory and tariff stability; land use and community relations; technology risk and panel degradation; grid connection reliability.
**Post-audit design:** review actual construction costs and schedule at completion; after one and two years of operation, compare actual output, tariffs, operating costs, and cash flows with the proposal; analyze variances (controllable vs. uncontrollable); use the findings to decide on the second phase and to improve future forecasts; report results to the investment committee without penalizing managers for factors beyond their control.
