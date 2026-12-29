# 5. Asset Valuation II: Investments, Depreciation, and Impairment

**Part 1 · Section A · Topic 5**
**LOS covered:** A.2.j, A.2.k, A.2.l, A.2.m, A.2.n

---

## Part I: Investments in Debt and Equity Securities

## 5.1 Debt securities: three categories (LOS A.2.j)

A **debt security** is a creditor relationship: bonds, notes, commercial paper, Treasury bills, and similar instruments. Under U.S. GAAP (ASC 320), the investor classifies each debt security at acquisition, based on its **intent and ability**:

| Category | Definition | Balance sheet measurement | Unrealized holding gains and losses | Classification on balance sheet |
|---|---|---|---|---|
| **Trading** | Bought and held mainly to sell in the near term to profit from short-term price changes | **Fair value** | **Net income** | Usually current |
| **Available-for-sale (AFS)** | Debt securities not classified as trading or held-to-maturity | **Fair value** | **Other comprehensive income (OCI)**, accumulated in AOCI; reclassified ("recycled") to net income when sold | Current or noncurrent |
| **Held-to-maturity (HTM)** | Debt securities the investor has the **positive intent and ability** to hold until maturity | **Amortized cost** (less allowance for credit losses) | **Not recognized** | Current or noncurrent |

**What goes to net income in all categories:** interest income (including amortization of premium or discount using the effective interest method), realized gains and losses on sale, and credit losses.

**Credit losses:**
- **HTM:** CECL allowance (lifetime expected losses), like receivables.
- **AFS:** when fair value falls below amortized cost, the part of the decline caused by **credit losses** is recognized in net income through an allowance (limited to the amount by which fair value is below amortized cost); the rest of the decline stays in OCI. If the company intends to sell, or will more likely than not be required to sell, the whole decline goes to net income.

**HTM is strict.** Selling an HTM security before maturity (other than for specific allowed reasons, such as a significant deterioration in the issuer's creditworthiness, or a change in tax law or regulatory requirements) "taints" the portfolio and calls the company's intent into question; the remaining HTM securities may have to be reclassified to AFS.

**Transfers between categories** are made at fair value:
- Into or out of trading: the unrealized gain or loss is recognized in net income immediately.
- HTM to AFS: the unrealized gain or loss is recognized in OCI.
- AFS to HTM: the unrealized gain or loss in AOCI is amortized over the remaining life of the security.

## 5.2 Equity securities (LOS A.2.k)

An **equity security** is an ownership interest: common shares, preferred shares, rights, warrants, and call or put options. The accounting depends on the level of influence:

| Ownership / influence | Typical holding | U.S. GAAP treatment |
|---|---|---|
| No significant influence | Less than 20% | **Fair value through net income** (ASC 321). The AFS category no longer exists for equity securities (since 2018). |
| No significant influence and **no readily determinable fair value** | Less than 20%, private company shares | Fair value, **or** the **measurement alternative**: cost minus impairment, plus or minus changes from observable price changes in orderly transactions for identical or similar securities |
| Significant influence | 20%–50% | **Equity method** (see Topic 2) unless the fair value option is elected |
| Control | More than 50% (or primary beneficiary of a VIE) | **Consolidation** |

Dividends received on equity securities measured at fair value are **dividend income** in net income. Under the equity method, dividends **reduce the investment**.

> **Example 5.1: Year-end fair value changes**
> On 1 January 2025, Eastern Logistics buys:
> - Bonds with a face value of $100,000 at par, paying 5% interest annually on 31 December.
> - 1,000 shares of a listed company (a 1% holding) for $50,000.
>
> At 31 December 2025, the bonds have a fair value of $96,000 (because market interest rates rose; there is no credit loss) and the shares have a fair value of $58,000.
>
> | | Trading | AFS | HTM |
> |---|---|---|---|
> | Interest income in net income | 5,000 | 5,000 | 5,000 |
> | Unrealized loss of $4,000 on bonds | Net income (loss of 4,000) | OCI (loss of 4,000) | Not recognized |
> | Bonds on balance sheet | 96,000 | 96,000 | 100,000 (amortized cost) |
>
> **Shares:** unrealized gain of 58,000 – 50,000 = **$8,000** goes to **net income**, whatever the investor's intent, because equity securities with readily determinable fair values are measured at fair value through net income.

### Amortized cost and the effective interest method
When a bond is bought at a **discount** (below face value), the discount is amortized as additional interest income over the bond's life. When bought at a **premium**, the premium is amortized as a reduction of interest income.

```
Interest income = Carrying amount at start of period × Market (effective) rate at purchase
Cash received   = Face value × Coupon (stated) rate
Amortization    = Interest income – Cash received   (discount: carrying amount rises toward face value)
```

> **Example 5.2: Bond bought at a discount, classified as HTM**
> On 1 January 2025, Eastern Logistics buys 5-year bonds with a face value of $100,000 and a 5% annual coupon, when the market rate for similar bonds is 6%.
>
> Price = PV of interest + PV of principal at 6%
> = 5,000 × (annuity factor, 5 years, 6% = 4.2124) + 100,000 × (PV factor, 5 years, 6% = 0.7473)
> = **$95,787.64** (rounded table factors give approximately $95,792)
>
> **Year 1 (2025):**
> - Interest income = 95,787.64 × 6% = **$5,747.26**
> - Cash received = 100,000 × 5% = $5,000
> - Discount amortized = **$747.26**
> - Carrying amount at 31 December 2025 = 95,787.64 + 747.26 = **$96,534.89**
>
> Entry: Dr Cash 5,000 / Dr Investment in bonds 747.26 / Cr Interest income 5,747.26.
> By maturity, the carrying amount reaches exactly $100,000.

### IFRS 9 comparison (background)
IFRS 9 classifies financial assets based on the **business model** and the **contractual cash flow characteristics** (whether the cash flows are solely payments of principal and interest, "SPPI"):
- **Amortized cost:** business model is to hold to collect contractual cash flows, and the SPPI test is met (similar to HTM).
- **Fair value through OCI (FVOCI) for debt:** hold to collect **and** sell, and SPPI is met (similar to AFS, with recycling to profit or loss on sale).
- **Fair value through profit or loss (FVTPL):** everything else, including trading.
- **Equity investments:** FVTPL by default, but an **irrevocable election** at initial recognition allows **FVOCI** for equity investments not held for trading. Under this election, gains and losses are **never recycled** to profit or loss, even on sale; only dividends go to profit or loss.

---

## Part II: Property, Plant, and Equipment and Depreciation

## 5.3 What depreciation is

PP&E is recorded at **historical cost**: purchase price plus all costs necessary to get the asset ready for its intended use (freight, installation, testing, site preparation, and, for self-constructed qualifying assets, capitalized interest during construction).

**Depreciation** is the **systematic and rational allocation** of the cost of a tangible long-lived asset, less its residual (salvage) value, over its useful life. It is an **allocation of cost**, not a process of valuation. The carrying amount of an asset (cost – accumulated depreciation) is not intended to equal its market value.

Three inputs:
1. **Cost** (the depreciable base = cost – residual value).
2. **Useful life** (in years, or in units of output or hours).
3. **Method** (the pattern in which the asset's benefits are consumed).

Land is **not** depreciated (unlimited life). Land improvements (parking lots, fences) are depreciated.

## 5.4 Depreciation methods and their effects (LOS A.2.l)

| Method | Formula | Pattern |
|---|---|---|
| **Straight-line (SL)** | (Cost – residual value) ÷ useful life | Equal charge each year |
| **Units-of-production (activity)** | (Cost – residual value) ÷ total estimated units × units this period | Varies with usage |
| **Declining balance** (e.g., **double-declining balance, DDB**) | Opening carrying amount × (rate × 1 ÷ life). Residual value is **ignored** in the calculation but the asset is **not depreciated below** residual value | Accelerated (higher charges early) |
| **Sum-of-the-years'-digits (SYD)** | (Cost – residual value) × remaining life at start of year ÷ sum of the years' digits. Sum = n(n + 1) ÷ 2 | Accelerated, declining by a constant amount each year |

> **Example 5.3: Comparing methods**
> Hail Printing buys a machine for $110,000 on 1 January 2025. Residual value is $10,000. Useful life is 5 years or 100,000 operating hours. Hours used: 30,000; 25,000; 20,000; 15,000; 10,000.
>
> - SL: (110,000 – 10,000) ÷ 5 = $20,000 per year.
> - Units of production: 100,000 ÷ 100,000 hours = $1 per hour.
> - DDB rate = 2 × (1 ÷ 5) = 40% of the opening carrying amount.
> - SYD: sum of digits = 5 × 6 ÷ 2 = 15. Fractions 5/15, 4/15, 3/15, 2/15, 1/15 of $100,000.
>
> | Year | Straight-line | Units of production | DDB | DDB carrying amount (end of year) | SYD |
> |---|---|---|---|---|---|
> | 2025 | 20,000 | 30,000 | 44,000 | 66,000 | 33,333 |
> | 2026 | 20,000 | 25,000 | 26,400 | 39,600 | 26,667 |
> | 2027 | 20,000 | 20,000 | 15,840 | 23,760 | 20,000 |
> | 2028 | 20,000 | 15,000 | 9,504 | 14,256 | 13,333 |
> | 2029 | 20,000 | 10,000 | **4,256** (plug to reach residual value of 10,000) | 10,000 | 6,667 |
> | **Total** | **100,000** | **100,000** | **100,000** | | **100,000** |
>
> All methods depreciate the same total over the asset's life. They differ only in **timing**.

**Effects on the financial statements (accelerated vs. straight-line) in the early years:**

| Item | Accelerated (DDB, SYD) | Straight-line |
|---|---|---|
| Depreciation expense | Higher | Lower |
| Net income | Lower | Higher |
| Carrying amount of PP&E and total assets | Lower | Higher |
| Return on assets | Lower early, higher later | More stable |
| Asset turnover (sales ÷ assets) | Higher (smaller asset base) | Lower |
| **Cash flow** | **No direct effect** (depreciation is noncash), except through taxes if the same method is used for tax purposes | |

> **Tax note:** in many countries, tax depreciation follows its own rules (e.g., MACRS in the U.S.) regardless of the book method. Differences between book and tax depreciation create **deferred taxes** (Topic 6). Book depreciation itself never uses cash.

### Partial years, changes, and disposals
- **Partial year:** companies use a convention (e.g., a full month for acquisitions in the first half of a month, or the half-year convention).
- **Change in useful life, residual value, or method:** a **change in accounting estimate**, applied **prospectively**: the remaining depreciable base (carrying amount – new residual value) is spread over the remaining life. A change in depreciation method is treated as a change in estimate effected by a change in principle (prospective).
- **Disposal:** gain or loss = proceeds – carrying amount at the disposal date (Topic 7).

> **Example 5.4: Change in estimate**
> Using Example 5.3 with straight-line, at the start of 2027 Hail Printing decides the machine will last until the end of 2030 (4 more years) with a residual value of $4,000.
> Carrying amount at 1 January 2027 = 110,000 – 40,000 = 70,000.
> New annual depreciation = (70,000 – 4,000) ÷ 4 = **$16,500**. Prior years are **not** restated.

## 5.5 Choosing a depreciation method (LOS A.2.m)

The method should reflect the **pattern in which the asset's economic benefits are consumed**:

| Situation | Suitable method | Reason |
|---|---|---|
| Benefits spread evenly over time; usage similar each year (buildings, office furniture) | **Straight-line** | Simple and matches even consumption |
| Wear depends on use, which varies (vehicles by kilometers, machines by hours, mining equipment by tonnes) | **Units of production** | Matches expense to activity and revenue |
| Asset is most productive early, or becomes technologically obsolete quickly, or repair costs rise with age (computers, technology, vehicles) | **Accelerated (DDB or SYD)** | Higher early expense; combined with rising repairs gives a more even total cost of using the asset |
| A company wants to show the smoothest earnings and highest early profits (e.g., before raising capital) | Straight-line, but the choice must still reflect the consumption pattern; management preference alone is not a valid basis | |

**IFRS note:** IAS 16 requires **component depreciation**: significant parts of an asset with different useful lives (e.g., an aircraft's engines vs. its body) are depreciated separately. U.S. GAAP permits but does not require this. IFRS also requires residual values, useful lives, and methods to be reviewed at least **annually**.

---

## Part III: Impairment of Long-Lived Assets, Intangibles, and Goodwill (LOS A.2.n)

**Impairment** means an asset's carrying amount is higher than the amount the company can recover from it. Assets should not be reported above their recoverable value.

## 5.6 Long-lived assets held and used (PP&E and finite-life intangibles), U.S. GAAP (ASC 360)

**When to test:** only when **events or changes in circumstances** (indicators) suggest the carrying amount may not be recoverable. Examples:
- A significant decrease in the asset's market price.
- A significant adverse change in how the asset is used or in its physical condition.
- A significant adverse change in legal factors or the business climate, including adverse action by a regulator.
- Costs significantly above the amount originally expected to acquire or build the asset.
- Operating or cash flow losses, combined with a history or forecast of losses.
- An expectation, more likely than not, that the asset will be sold or disposed of significantly before the end of its useful life.

**Two steps:**
1. **Recoverability test:** compare the carrying amount with the **sum of undiscounted future cash flows** expected from using and disposing of the asset (or asset group). If undiscounted cash flows ≥ carrying amount, there is **no impairment**, and you stop.
2. **Measurement:** if undiscounted cash flows < carrying amount, impairment loss = **carrying amount – fair value**.

After the loss is recorded:
- The reduced carrying amount becomes the **new cost basis**. Depreciation in future years is based on it.
- **Reversal of an impairment loss is prohibited** under U.S. GAAP.
- The loss is reported in **income from continuing operations** (usually in operating income), not as other comprehensive income.

## 5.7 Long-lived assets held for sale

An asset (or disposal group) is **held for sale** when management commits to a plan to sell, the asset is available for immediate sale, an active program to find a buyer has started, sale is probable within one year, and it is being actively marketed at a reasonable price.

- Measured at the **lower of carrying amount or fair value less costs to sell**.
- **No depreciation** while held for sale.
- Later **increases** in fair value less costs to sell can be recognized as a gain, but **only up to the cumulative losses previously recognized** (the asset cannot go above its carrying amount before it was classified as held for sale).
- Presented separately on the balance sheet.

## 5.8 Intangible assets

| Type | Examples | Amortization | Impairment test |
|---|---|---|---|
| **Finite life** | Patents, customer lists, franchises with a fixed term, software, licenses | Amortized over useful life (straight-line unless another pattern is more reliable) | Same as PP&E: indicators → undiscounted cash flow recoverability test → loss = carrying amount – fair value |
| **Indefinite life** | Trademarks and broadcast licenses expected to be renewed indefinitely at little cost | **Not amortized** | Tested **at least annually** (and when indicators arise). Optional qualitative assessment first; then **one step**: loss = carrying amount – fair value (no recoverability test) |
| **Goodwill** | Arises only in a business combination | **Not amortized** (public companies) | At least annually at the **reporting unit** level (see below) |

**Internally developed intangibles:** under U.S. GAAP, research and development costs are generally **expensed** (exceptions: certain software development costs after technological feasibility, and internal-use software in the application development stage (ASU 2025-06 replaces the stage model with a "probable-to-complete" threshold, effective for annual periods beginning after 15 December 2027; early adoption permitted)). IFRS requires **development** costs to be capitalized once specific criteria are met (Topic 8).

## 5.9 Goodwill impairment (U.S. GAAP, ASC 350, after ASU 2017-04)

Goodwill is assigned to **reporting units** (an operating segment or one level below). At least annually:

1. **Optional qualitative assessment ("step zero"):** if it is **not more likely than not** (≤ 50%) that the fair value of the reporting unit is less than its carrying amount, no further testing is required.
2. **Quantitative test (one step):** compare the **fair value of the reporting unit** with its **carrying amount including goodwill**.
   - If fair value ≥ carrying amount: no impairment.
   - If fair value < carrying amount: impairment loss = **carrying amount – fair value**, **limited to the carrying amount of goodwill** allocated to that reporting unit.

The old second step (calculating the "implied fair value of goodwill") was eliminated by ASU 2017-04.

**Private companies** may elect to **amortize goodwill** on a straight-line basis over 10 years or less (and test it for impairment only when a triggering event occurs).

**Goodwill impairment losses are never reversed** under either U.S. GAAP or IFRS.

> **Example 5.5: Impairment of equipment (U.S. GAAP)**
> Jazan Fisheries has a fleet of processing equipment with a carrying amount of $500,000. Fish stocks have declined sharply (an impairment indicator).
>
> **Case A:** undiscounted future cash flows = $480,000; fair value = $400,000.
> - Step 1: 480,000 < 500,000 → not recoverable.
> - Step 2: impairment loss = 500,000 – 400,000 = **$100,000**. New carrying amount = $400,000.
>
> **Case B:** undiscounted future cash flows = $520,000; fair value = $400,000.
> - Step 1: 520,000 ≥ 500,000 → recoverable. **No impairment** under U.S. GAAP, even though fair value is far below the carrying amount.
>
> **Case B under IFRS (IAS 36):** recoverable amount = higher of fair value less costs of disposal ($395,000) and **value in use** (the present value of future cash flows, say $430,000) = $430,000. Impairment loss = 500,000 – 430,000 = **$70,000**. IFRS has no undiscounted cash flow screen, so impairments are recognized earlier and more often under IFRS.

> **Example 5.6: Goodwill impairment**
> The Retail Division (a reporting unit) of Delta Group has a carrying amount of $2,000,000, including goodwill of $300,000.
> - If the division's fair value is $1,800,000: impairment = 2,000,000 – 1,800,000 = **$200,000**. Goodwill falls to $100,000.
> - If the fair value is $1,500,000: the difference is $500,000, but the loss is **limited to goodwill of $300,000**. Goodwill becomes zero. The other assets of the unit are tested under their own rules (performed **before** the goodwill test).

**Order of testing under U.S. GAAP:** test other assets (e.g., inventory, PP&E, indefinite-life intangibles) first, adjust their carrying amounts, and then test goodwill.

---

## 5.10 Exam traps

1. **Trading** securities: unrealized gains and losses go to **net income**. **AFS**: to **OCI**. **HTM**: not recognized (amortized cost).
2. **Equity securities** with readily determinable fair values go through **net income**; there is no AFS category for equity under U.S. GAAP.
3. Dividends under the **equity method** reduce the investment; under fair value accounting they are income.
4. **Depreciation is cost allocation**, not valuation; it is noncash and has no direct cash flow effect.
5. **DDB ignores residual value** in the rate calculation but never depreciates below residual value.
6. A change in useful life or residual value is applied **prospectively**.
7. The U.S. GAAP impairment test for assets held and used uses **undiscounted** cash flows for recoverability, then **fair value** to measure the loss.
8. **No reversals** of impairment for assets held and used or goodwill under U.S. GAAP. IFRS allows reversals (except for goodwill).
9. Goodwill impairment is limited to the carrying amount of goodwill.
10. Assets **held for sale** are not depreciated.

---

## Key takeaways
- Debt securities: trading and AFS at fair value (gains in net income vs. OCI); HTM at amortized cost. Equity securities: fair value through net income unless the equity method or consolidation applies.
- Depreciation allocates cost over useful life; methods differ only in timing, affecting net income, assets, and ratios, not cash.
- Choose the method that reflects how the asset's benefits are consumed.
- U.S. GAAP impairment for PP&E and finite-life intangibles uses a two-step test; indefinite-life intangibles and goodwill use a one-step fair value test; U.S. GAAP never reverses these losses.
