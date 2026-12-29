# 2. Discounted Cash Flow Methods: NPV, IRR, and Profitability Index

**Part 2 · Section E · Topic 2**
**LOS covered:** E.2.a to E.2.g, E.2.k, E.2.l

Running example (Topic 1): **Hafr Plastics**: Year 0: –$1,075,000; Years 1 to 4: +$350,000; Year 5: +$530,000. Hurdle rate 12%.

---

## 2.1 Net present value and internal rate of return (LOS E.2.a)

**Net present value (NPV)** is the present value of all future cash flows of a project, discounted at the required rate of return, minus the initial investment:

```
NPV = Σ [CFt ÷ (1 + k)^t] – Initial investment
```

- NPV > 0: the project earns more than the required return and **increases shareholder value** by the NPV amount → accept.
- NPV = 0: the project earns exactly the required return.
- NPV < 0: reject.

**Internal rate of return (IRR)** is the discount rate that makes the NPV equal to zero (the present value of inflows equals the initial investment). It is the project's expected rate of return.

```
0 = Σ [CFt ÷ (1 + IRR)^t] – Initial investment
```

- IRR > hurdle rate → accept; IRR < hurdle rate → reject.

## 2.2 Calculating NPV and IRR (LOS E.2.b)

> **Example 2.1: NPV of Hafr Plastics at 12%**
>
> | Year | Cash flow | PV factor at 12% | Present value |
> |---|---|---|---|
> | 0 | (1,075,000) | 1.0000 | (1,075,000) |
> | 1–4 | 350,000 | 3.03735 (annuity) | 1,063,072 |
> | 5 | 530,000 | 0.567427 | 300,736 |
> | **NPV** | | | **288,809** (rounded; PV of inflows $1,363,809) |
>
> NPV is positive → accept the extrusion line; it is expected to add about $289,000 to the company's value.

> **Example 2.2: IRR of Hafr Plastics**
> NPV at different discount rates:
>
> | Rate | 10% | 12% | 15% | 20% | 25% |
> |---|---|---|---|---|---|
> | NPV ($) | 363,541 | 288,809 | 187,746 | 44,052 | (74,770) |
>
> NPV falls to zero between 20% and 25%. Interpolating: IRR ≈ 20% + 5% × 44,052 ÷ (44,052 + 74,770) ≈ 21.9%; the exact IRR (by spreadsheet) is **21.7%** > 12% → accept.

**Calculation notes:**
- For an **even** stream of cash flows with no terminal value, IRR is the rate at which the annuity factor = investment ÷ annual cash flow (look up in the annuity table for n years).
- For **uneven** cash flows, IRR is found by trial and error, interpolation, or a financial calculator/spreadsheet (=IRR function).
- The **NPV profile** plots NPV against the discount rate; it crosses the horizontal axis at the IRR. Conventional projects have downward-sloping NPV profiles.

## 2.3 Decision criteria (LOS E.2.c)

| Method | Accept if | Reject if |
|---|---|---|
| NPV | NPV > 0 | NPV < 0 |
| IRR | IRR > hurdle rate | IRR < hurdle rate |
| Profitability index (§2.7) | PI > 1.0 | PI < 1.0 |

For a single, conventional, **independent** project, NPV, IRR, and PI always give the **same accept/reject decision**, because NPV > 0 exactly when IRR > k and PI > 1.

## 2.4 Comparing NPV and IRR: independent vs. mutually exclusive projects, multiple IRRs (LOS E.2.d)

| | NPV | IRR |
|---|---|---|
| Measures | Dollar increase in value | Percentage return |
| Consistency with shareholder wealth maximization | **Direct** | Indirect |
| Reinvestment assumption | Cash flows reinvested at the **required rate** (more realistic) | Cash flows reinvested at the **IRR** |
| Mutually exclusive projects | Always chooses correctly (higher NPV) | May rank incorrectly (scale and timing differences) |
| Varying discount rates over time | Easily handled | Difficult (one rate compared with several hurdles) |
| Non-conventional cash flows | Works | May give multiple IRRs or none |
| Intuitive appeal | Less intuitive to some managers | Popular: a percentage easy to compare with the cost of capital |

**Independent projects:** both methods agree; accept all projects with NPV > 0 (IRR > k), subject to capital constraints.

**Mutually exclusive projects:** choose the project with the **highest NPV**, even if another has a higher IRR.

**Multiple IRRs:** a project with **non-conventional cash flows** (sign changes more than once, e.g., –, +, – for a mine with large closing costs) can have more than one IRR (up to the number of sign changes in the cash flow stream) or no real IRR. IRR is then meaningless; use NPV (or the modified IRR).

> **Example 2.3: Multiple IRRs**
> Cash flows: Year 0: –$100,000; Year 1: +$230,000; Year 2: –$132,000.
> NPV = 0 at both **10% and 20%**; NPV is positive between these rates and negative outside them. With a 12% cost of capital, NPV is positive (about $128), so the project is (marginally) acceptable, but the IRR rule cannot be applied.

## 2.5 Ranking conflicts between NPV and IRR (LOS E.2.e)

Conflicts arise between **mutually exclusive** projects because of:
1. **Scale (size) differences:** a small project may have a higher IRR but a lower NPV than a large project.
2. **Timing differences:** a project with early cash flows tends to have a higher IRR; one with later cash flows may have a higher NPV at low discount rates.

The **crossover rate** is the discount rate at which the NPVs of the two projects are equal (the IRR of the differential cash flows). Below the crossover rate, the methods may conflict; above it, they agree.

> **Example 2.4: Scale conflict (k = 10%)**
>
> | Year | Project A | Project B |
> |---|---|---|
> | 0 | (500,000) | (200,000) |
> | 1 | 100,000 | 90,000 |
> | 2 | 150,000 | 80,000 |
> | 3 | 200,000 | 70,000 |
> | 4 | 250,000 | 60,000 |
> | 5 | 300,000 | 50,000 |
> | **NPV at 10%** | **222,169** | 72,553 |
> | **IRR** | 23.3% | **25.0%** |
> | PI | 1.44 | 1.36 |
>
> IRR ranks B first; NPV ranks A first. The crossover rate is about 22.6%: at any cost of capital below 22.6%, A has the higher NPV. Choose **A**: it adds $149,616 more value. B's higher percentage return applies to a much smaller investment.

> **Example 2.5: Timing conflict (k = 10%)**
>
> | Year | Project C (early cash flows) | Project D (late cash flows) |
> |---|---|---|
> | 0 | (100,000) | (100,000) |
> | 1 | 70,000 | 0 |
> | 2 | 40,000 | 30,000 |
> | 3 | 20,000 | 125,000 |
> | **NPV at 10%** | 11,721 | **18,708** |
> | **IRR** | **18.2%** | 17.0% |
>
> The crossover rate is about 15.5%. At 10%, D has the higher NPV and should be chosen; IRR favors C because its cash flows arrive sooner.

## 2.6 Underlying assumptions: reinvestment rate (LOS E.2.f)

- **NPV** assumes that intermediate cash flows are reinvested at the **required rate of return (cost of capital)**.
- **IRR** assumes reinvestment at the **IRR** itself; for high-IRR projects this is usually unrealistic, overstating the true return.
- Both methods treat the cash flow estimates as given point estimates (expected values) and normally apply a single discount rate (constant over the project's life) that reflects the project's risk. Risk is handled separately (sensitivity, scenario, simulation, risk-adjusted rates, or certainty equivalents discounted at the risk-free rate; see Topic 4).

**Modified IRR (MIRR)** corrects the reinvestment problem: it compounds inflows to the end of the project at the cost of capital (terminal value) and finds the rate that equates the PV of outflows with this terminal value:

```
MIRR = (Terminal value of inflows ÷ PV of outflows)^(1/n) – 1
```

> For Hafr Plastics: terminal value of inflows at 12% = $2,403,497 → MIRR = (2,403,497 ÷ 1,075,000)^(1/5) – 1 = **17.5%**, lower than the 21.7% IRR but still above 12%.

## 2.7 Profitability index (LOS E.2.k)

```
Profitability index (PI) = PV of future cash flows ÷ Initial investment = 1 + NPV ÷ Initial investment
```

- PI > 1.0 → accept (equivalent to NPV > 0).
- PI shows the **value created per dollar invested**; it is useful for ranking projects under **capital rationing**.
- For mutually exclusive projects without capital rationing, PI can rank incorrectly (like IRR, it favors small projects); use NPV.

> Hafr Plastics: PI = 1,363,809 ÷ 1,075,000 = **1.27**.

> **Example 2.6: Capital rationing**
> A company can invest only $900,000 this year in these independent projects:
>
> | Project | Investment | PV of inflows | NPV | PI |
> |---|---|---|---|---|
> | P | 400,000 | 560,000 | 160,000 | 1.40 |
> | Q | 300,000 | 390,000 | 90,000 | 1.30 |
> | R | 500,000 | 600,000 | 100,000 | 1.20 |
> | S | 200,000 | 290,000 | 90,000 | 1.45 |
>
> Ranking by PI: S, P, Q, R. Choose S + P + Q (total $900,000) → total NPV = **$340,000**. Choosing by NPV alone (P, then R) would use the $900,000 on P + R for an NPV of only $260,000. (When projects are indivisible, check combinations that use the budget fully; linear programming handles complex cases.)

## 2.8 Sensitivity analysis of DCF results (LOS E.2.l)

Sensitivity analysis tests how NPV (or IRR) changes when one input changes, holding others constant: sales volume, price, operating costs, initial investment, project life, salvage value, tax rate, discount rate. It identifies the **critical variables** that need the most careful estimation and monitoring.

> **Example 2.7: Sensitivity of Hafr Plastics' NPV**
> - Discount rate: NPV = $363,541 at 10%; $288,809 at 12%; $187,746 at 15%.
> - **Annual revenue −10%** ($80,000 a year): after-tax cash flow falls by 80,000 × 0.75 = $60,000 a year → PV at 12% = 60,000 × 3.60478 = $216,287 → NPV = 288,809 – 216,287 = **$72,522**.
> - **Break-even annual revenue decline:** NPV becomes zero if after-tax cash flows fall by 288,809 ÷ 3.60478 = $80,118 a year, i.e., revenues fall by 80,118 ÷ 0.75 = $106,824 (**13.4%**).
> NPV is highly sensitive to revenue: a 13% shortfall would eliminate the project's value. Management should test the sales forecast carefully.

Sensitivity analysis is simple and highlights key assumptions, but it changes one variable at a time and ignores probabilities and correlations; **scenario analysis** and **Monte Carlo simulation** (Topic 4) address these weaknesses.

## 2.9 Recommending a project using DCF (LOS E.2.g)

A recommendation should:
1. Present the incremental after-tax cash flows and key assumptions.
2. Calculate NPV (primary criterion), IRR, PI, and payback.
3. For mutually exclusive projects, choose the **highest NPV**; under capital rationing, maximize total NPV (rank by PI).
4. Test sensitivity of the result to the critical variables, and discuss risk.
5. Consider qualitative and strategic factors (Topic 4).

---

## 2.10 Exam traps

1. **NPV is the theoretically preferred method**: it measures value added and uses a realistic reinvestment rate.
2. For independent conventional projects, NPV, IRR, and PI give the **same decision**.
3. For mutually exclusive projects, choose the **highest NPV**, not the highest IRR or PI.
4. Conflicts come from **scale** and **timing** differences; the crossover rate is the IRR of the differential cash flows.
5. Non-conventional cash flows can produce **multiple IRRs**.
6. IRR assumes reinvestment at the IRR; NPV at the cost of capital; MIRR fixes IRR's assumption.
7. PI = PV of inflows ÷ investment; rank by PI under **capital rationing**.
8. Sensitivity analysis changes **one variable at a time**.

---

## Key takeaways
- NPV discounts incremental cash flows at the required return; a positive NPV increases shareholder value.
- IRR is the rate that makes NPV zero; accept if it exceeds the hurdle rate.
- NPV and IRR agree on independent projects but may conflict on mutually exclusive projects because of scale and timing; NPV is the correct guide.
- IRR's reinvestment assumption and the possibility of multiple IRRs are its main weaknesses; MIRR addresses the first.
- The profitability index ranks projects under capital rationing.
- Sensitivity analysis identifies the variables that drive NPV.
