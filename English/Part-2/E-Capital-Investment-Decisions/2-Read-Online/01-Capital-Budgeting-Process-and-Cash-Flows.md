# 1. The Capital Budgeting Process and Relevant Cash Flows

**Part 2 · Section E · Topic 1**
**LOS covered:** E.1.a to E.1.g

Running example for this section: **Hafr Plastics** is considering a new extrusion line to replace an old machine.

---

## 1.1 What capital budgeting is and its steps (LOS E.1.a)

**Capital budgeting** is the process of planning, evaluating, and selecting **long-term investments** whose benefits extend beyond one year: new plants and equipment, replacements, new products and markets, technology systems, acquisitions, research programs. These decisions involve large amounts, are often difficult to reverse, and shape the company's future strategy and risk.

**Types of capital projects:**
- **Replacement** (maintain or reduce cost of existing operations), **expansion** of existing products or markets, **new products or markets**, **mandatory** projects (safety, environmental, legal requirements), and **strategic** investments.
- **Independent projects:** accepting one does not affect the others; each is accepted if it meets the criteria.
- **Mutually exclusive projects:** accepting one rules out the others (e.g., two alternative machines for the same job).
- **Capital rationing:** when funds are limited, the company must choose the combination of projects that maximizes value (Topic 2).

**Steps in the capital budgeting process:**
1. **Identify** investment opportunities and needs consistent with the company's strategy.
2. **Search and screen** alternatives; perform preliminary analysis.
3. **Gather information and estimate cash flows**: amounts, timing, and risks (this topic).
4. **Evaluate and select** projects using techniques such as NPV, IRR, and profitability index (Topic 2), payback (Topic 3), risk analysis, and qualitative factors (Topic 4).
5. **Obtain funding** and authorize the investment.
6. **Implement** the project and **monitor** performance; perform a **post-audit (post-completion review)** comparing actual with expected results (Topic 4).

## 1.2 Relevant cash flows: pre-tax and after-tax (LOS E.1.b, E.1.d)

Capital budgeting uses **incremental after-tax cash flows**, not accounting profits.

**Why cash flows rather than accounting income (LOS E.1.d):**
- Cash can be reinvested; the **time value of money** applies to cash, not to accounting accruals.
- Accounting income includes non-cash items (depreciation) and allocations; depreciation is not a cash flow (but its **tax effect** is).
- The timing of cash (when equipment is paid for, when customers pay) differs from the timing of revenue and expense recognition.

**Principles for relevant cash flows:**
- **Incremental:** only cash flows that change because the project is accepted (cash flows with the project – cash flows without it).
- **Ignore sunk costs:** costs already incurred (e.g., a completed market study) are irrelevant.
- **Include opportunity costs:** the value of resources the company already owns that will be used by the project (e.g., a building that could otherwise be rented or sold).
- **Include side effects (externalities):** effects on other products (cannibalization of existing sales or complementary sales).
- **Include changes in net working capital** (§1.4).
- **Exclude financing costs** (interest and dividends): the cost of financing is reflected in the discount rate; deducting interest would count it twice.
- **Use after-tax amounts.**
- **Allocated overhead** is relevant only if total overhead changes.

### The three stages of project cash flows

| Stage | Typical cash flows |
|---|---|
| **Initial investment (Year 0)** | Purchase price of new assets + shipping and installation + training and testing + initial investment in net working capital – proceeds from sale of old assets ± tax effect of that sale |
| **Operating cash flows (Years 1 to n)** | Incremental revenues – incremental cash operating costs, after tax, + depreciation tax shield |
| **Terminal cash flows (final year)** | After-tax salvage value of new assets + recovery of net working capital – any removal or cleanup costs (after tax) |

In a **replacement** decision, operating cash flows are incremental to keeping the old asset: the tax shield is on **incremental depreciation** = depreciation on the new asset – depreciation the old asset would have had. The terminal cash flow is reduced by the after-tax salvage the old asset would have had at the end of the horizon.

## 1.3 Effects of income taxes on cash flows (LOS E.1.c)

```
After-tax cash revenue = Cash revenue × (1 – t)
After-tax cash expense = Cash expense × (1 – t)
Depreciation tax shield = Depreciation × t
Operating cash flow = (Revenues – Cash operating costs) × (1 – t) + Depreciation × t
                    = Net income + Depreciation (when there is no interest)
```

**Depreciation** is not a cash flow, but it reduces taxable income and therefore taxes. Faster (accelerated) tax depreciation, such as the US **MACRS** system, increases the present value of the tax shield even though total depreciation is the same.

**Disposal of assets:**
```
Gain (loss) on sale = Sale price – Tax book value
Tax on gain = Gain × t (cash outflow); tax saving on loss = Loss × t (cash inflow)
After-tax proceeds = Sale price – Tax on gain (or + Tax saving on loss)
```

> **Example 1.1: Initial investment for Hafr Plastics**
> - New extrusion line: price $900,000; shipping and installation $100,000 (depreciable cost $1,000,000)
> - Additional net working capital (inventory and receivables less payables): $120,000
> - The old machine (tax book value $30,000) can be sold for $50,000. Tax rate 25%.
>
> | Item | Amount ($) |
> |---|---|
> | Cost of new line, including installation | (1,000,000) |
> | Increase in net working capital | (120,000) |
> | Proceeds from sale of old machine | 50,000 |
> | Tax on gain on old machine: (50,000 – 30,000) × 25% | (5,000) |
> | **Initial investment (Year 0)** | **(1,075,000)** |

> **Example 1.2: Annual operating cash flows**
> The new line will increase revenues by $800,000 a year and cash operating costs by $400,000 a year for 5 years. It is depreciated straight-line over 5 years for tax ($200,000 a year, zero salvage for tax purposes). (For simplicity, this example ignores the tax depreciation that the old machine's remaining $30,000 tax book value would have provided if it were kept, and assumes the old machine would have no salvage value. In a full replacement analysis, the annual tax shield is based on incremental depreciation = new-asset depreciation – old-asset depreciation (§1.2), as in Case 1 of the practice cases.)
>
> | Item | Amount ($) |
> |---|---|
> | Incremental revenues | 800,000 |
> | Incremental cash operating costs | (400,000) |
> | Pre-tax cash flow | 400,000 |
> | Tax at 25% on cash flow | (100,000) |
> | After-tax cash flow from operations | 300,000 |
> | Depreciation tax shield: 200,000 × 25% | 50,000 |
> | **Annual operating cash flow** | **350,000** |
>
> Check with the income statement approach: EBIT = 800,000 – 400,000 – 200,000 = 200,000; net income = 150,000; + depreciation 200,000 = **350,000**.

> **Example 1.3: Terminal cash flow (Year 5)**
> The line is expected to be sold for $80,000 at the end of Year 5 (tax book value $0), and the working capital will be recovered.
> - After-tax salvage = 80,000 – 25% × 80,000 = **$60,000**
> - Recovery of net working capital = **$120,000**
> - Total terminal cash flow = **$180,000**; Year 5 total cash flow = 350,000 + 180,000 = **$530,000**
>
> **Summary of Hafr Plastics' cash flows:** Year 0: –$1,075,000; Years 1 to 4: +$350,000; Year 5: +$530,000. (Evaluated in Topics 2 and 3.)

**Pre-tax vs. after-tax analysis:** a pre-tax analysis would ignore the tax on operating income, the depreciation tax shield, and taxes on disposal. Because taxes are real cash flows, decisions should be based on after-tax cash flows discounted at an after-tax cost of capital (WACC).

## 1.4 Net working capital in capital budgeting (LOS E.1.e)

Many projects require additional **net working capital (NWC)**: more inventory, more receivables from higher sales, partly financed by more payables. This investment:
- Is a **cash outflow** at the start (or as sales grow).
- Is usually **recovered** at the end of the project when inventory is sold off and receivables are collected (a cash inflow, with no tax effect because it is a return of capital).
- Reduces NPV even though it is recovered, because of the time value of money.

> At 12%, Hafr's $120,000 NWC investment recovered after 5 years has a net present cost of 120,000 – 120,000 ÷ 1.12⁵ = 120,000 – 68,091 = **$51,909**.

## 1.5 Inflation in capital budgeting (LOS E.1.f)

Inflation affects revenues, costs, and the discount rate. The key rule is **consistency**:
- **Nominal cash flows** (including expected inflation) must be discounted at a **nominal** rate.
- **Real cash flows** (in today's dollars) must be discounted at a **real** rate.

```
(1 + nominal rate) = (1 + real rate) × (1 + inflation rate)
```

> **Example 1.4: Consistent treatment of inflation**
> A project costs $250,000 and produces real cash flows of $100,000 a year for 3 years. Real required return 8%; expected inflation 4% → nominal rate = 1.08 × 1.04 – 1 = **12.32%**.
> - Real approach: NPV of 100,000 a year at 8% – 250,000 = **$7,710**
> - Nominal approach: cash flows of 104,000, 108,160, and 112,486 discounted at 12.32% – 250,000 = **$7,710** (same)
> - **Error:** discounting nominal cash flows at the real rate (8%) gives $28,321, overstating NPV.

**Other inflation effects:**
- **Depreciation tax shields are fixed** in nominal terms (based on historical cost), so inflation reduces their real value: inflation hurts capital-intensive projects.
- Prices and costs may rise at different rates; each should be forecast separately.
- Working capital needs rise with inflation (more dollars tied up in inventory and receivables).

## 1.6 The hurdle rate (LOS E.1.g)

The **hurdle rate** (required rate of return, cost of capital, discount rate) is the minimum return a project must earn to be acceptable. It reflects the **time value of money** and the **risk** of the project.
- For projects of average risk, the company's **weighted average cost of capital (WACC)** is used (Section B, Topic 4).
- Riskier projects need a higher hurdle rate; less risky ones a lower rate (**risk-adjusted discount rates**, Topic 4).
- Divisions in different businesses should use **divisional costs of capital** based on comparable (pure-play) companies.
- The hurdle rate should be the **marginal** cost of capital for the new funds, not the historical cost.
- Managers sometimes set a hurdle rate above the WACC to allow for optimistic estimates or capital rationing; this can lead to rejecting value-adding projects.

---

## 1.7 Exam traps

1. Use **incremental after-tax cash flows**, not accounting income.
2. **Depreciation** is not a cash flow, but its **tax shield** (depreciation × t) is.
3. **Sunk costs** are ignored; **opportunity costs** and **side effects** are included.
4. **Do not deduct interest**: financing costs are in the discount rate.
5. NWC is an outflow at the start and an **inflow (recovery)** at the end, with no tax effect.
6. Tax on disposal: gain × t is an outflow; loss × t is an inflow.
7. Discount **nominal cash flows at nominal rates** and real cash flows at real rates.
8. The hurdle rate should reflect the **project's risk**, not just the company's average WACC.

---

## Key takeaways
- Capital budgeting evaluates long-term investments through identification, screening, cash flow estimation, evaluation, funding, implementation, and post-audit.
- Relevant cash flows are incremental, after-tax, and exclude sunk and financing costs while including opportunity costs, side effects, and working capital.
- Project cash flows consist of the initial investment, operating cash flows (including the depreciation tax shield), and terminal cash flows (after-tax salvage and NWC recovery).
- Inflation must be treated consistently in cash flows and discount rates.
- The hurdle rate reflects the time value of money and the project's risk.
