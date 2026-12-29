# 3. Payback and Discounted Payback

**Part 2 · Section E · Topic 3**
**LOS covered:** E.2.h to E.2.j

---

## 3.1 Payback and discounted payback methods (LOS E.2.h)

The **payback period** is the time needed for a project's cumulative **undiscounted** cash inflows to recover the initial investment.

```
Even cash flows: Payback = Initial investment ÷ Annual cash inflow
Uneven cash flows: Payback = Years before full recovery + (Unrecovered amount at start of year ÷ Cash flow in that year)
```

The **discounted payback period** is the time needed for cumulative **discounted** cash inflows (at the required rate) to recover the initial investment. It recognizes the time value of money.

**Decision rule:** accept a project if its payback (or discounted payback) is **shorter than a maximum acceptable period** set by management (e.g., 3 years). Among competing projects, a shorter payback is preferred under this criterion.

**Related measure:** the **bailout payback** includes the salvage value of the asset at each point in time, showing how quickly the company could recover its investment if it abandoned the project.

## 3.2 Calculating payback and discounted payback (LOS E.2.j)

> **Example 3.1: Payback for Hafr Plastics**
> Cash flows: Year 0: –$1,075,000; Years 1 to 4: +$350,000; Year 5: +$530,000.
> Because the first four years' cash flows are even: payback = 1,075,000 ÷ 350,000 = **3.07 years** (after 3 years, $1,050,000 is recovered; the remaining $25,000 takes 25,000 ÷ 350,000 = 0.07 of Year 4).

> **Example 3.2: Discounted payback for Hafr Plastics (12%)**
>
> | Year | Cash flow | PV at 12% | Cumulative PV |
> |---|---|---|---|
> | 0 | (1,075,000) | (1,075,000) | (1,075,000) |
> | 1 | 350,000 | 312,500 | (762,500) |
> | 2 | 350,000 | 279,018 | (483,482) |
> | 3 | 350,000 | 249,123 | (234,359) |
> | 4 | 350,000 | 222,431 | (11,928) |
> | 5 | 530,000 | 300,736 | 288,809 |
>
> Discounted payback = 4 + 11,928 ÷ 300,736 = **4.04 years**. The cumulative PV at the end of the project equals the NPV ($288,809).

> **Example 3.3: Uneven cash flows**
> A project costs $120,000 and generates $30,000, $40,000, $50,000, and $60,000 in Years 1 to 4. Required return 10%.
> - Cumulative undiscounted inflows: 30,000; 70,000; 120,000 → **payback = 3.0 years**.
> - Discounted inflows: 27,273; 33,058; 37,566; 40,981 → cumulative after 3 years = 97,897; remaining 22,103 ÷ 40,981 = 0.54 → **discounted payback = 3.54 years**.
> - NPV at 10% = $18,877.

**Discounted payback is always longer than simple payback** (for a positive discount rate), and a project that never reaches discounted payback within its life has a negative NPV.

## 3.3 Advantages and disadvantages (LOS E.2.i)

| Advantages | Disadvantages |
|---|---|
| **Simple** to calculate and easy to understand | **Ignores cash flows after the payback period**, so it may reject profitable long-term projects |
| Measures **liquidity**: how quickly invested cash returns | **Simple payback ignores the time value of money** (discounted payback corrects this) |
| A rough measure of **risk**: distant cash flows are less certain; short payback limits exposure (useful in unstable environments, for rapidly changing technology, or in politically risky countries) | The maximum acceptable payback period is **arbitrary**, not linked to shareholder value |
| Useful screening tool for small or numerous projects | Does not measure profitability or the **amount of value created** |
| Useful for companies with limited funds that need fast cash recovery | Biased toward short-term projects; may discourage long-term investments in research and development or new markets |
| Discounted payback adds time value of money and indicates break-even timing in PV terms | Discounted payback still ignores cash flows after the cutoff |

> **Example 3.4: Payback can mislead**
> Two mutually exclusive projects each cost $100,000; required return 10%.
>
> | Year | Project X | Project Y |
> |---|---|---|
> | 1 | 60,000 | 20,000 |
> | 2 | 50,000 | 30,000 |
> | 3 | 5,000 | 50,000 |
> | 4 | 0 | 80,000 |
> | Payback | **1.8 years** | 3.0 years |
> | NPV at 10% | (376) | **35,182** |
>
> Payback favors X, but X does not even earn the required return, while Y adds $35,182 of value. Payback should be used only as a supplementary measure (liquidity and risk), with NPV as the main criterion.

**Practical use:** surveys show that many companies use payback alongside NPV and IRR, especially for screening, for small projects, when liquidity is a concern, and as a simple indicator of risk.

---

## 3.4 Exam traps

1. Payback uses **undiscounted** cash flows; discounted payback uses **present values**.
2. For uneven cash flows, add years until recovery and **interpolate within the final year**.
3. Both methods **ignore cash flows after the cutoff**.
4. Discounted payback is **longer** than simple payback.
5. Payback measures **liquidity and risk**, not profitability.
6. A shorter payback does **not** mean a higher NPV.

---

## Key takeaways
- The payback period measures how long it takes to recover the investment from undiscounted cash flows; discounted payback uses present values.
- Payback is simple and indicates liquidity and risk, but ignores cash flows after the cutoff and (for simple payback) the time value of money.
- Payback should supplement, not replace, NPV in investment decisions.
