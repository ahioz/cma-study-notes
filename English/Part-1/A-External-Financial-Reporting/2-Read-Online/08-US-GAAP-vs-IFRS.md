# 8. Major Differences Between U.S. GAAP and IFRS

**Part 1 · Section A · Topic 8**
**LOS covered:** A.2.ff (i) to (vi)

---

## 8.1 Background

- **U.S. GAAP** is issued by the **FASB** and codified in the Accounting Standards Codification (ASC). It is required for U.S. public companies (SEC registrants) and widely used by U.S. private companies.
- **IFRS** is issued by the **IASB** (part of the IFRS Foundation) and is required or permitted in more than 140 jurisdictions, including the EU, the UK, Saudi Arabia (IFRS as endorsed by SOCPA), the UAE, and most of Asia, Africa, and Latin America. Some countries, such as Egypt, use national standards based on IFRS (Egyptian Accounting Standards). The SEC accepts financial statements prepared under IFRS as issued by the IASB from foreign private issuers without reconciliation to U.S. GAAP.

The two frameworks were partly converged (revenue recognition is almost identical, and leases and credit losses are similar in concept), but important differences remain. A common generalization: **U.S. GAAP is more rules-based**, with detailed guidance and bright lines, while **IFRS is more principles-based**, relying more on judgment. The CMA LOS list six specific areas.

---

## 8.2 (i) Expense recognition: share-based payments and employee benefits

### Share-based payments (ASC 718 vs. IFRS 2)
Both frameworks measure **equity-settled** awards to employees at **grant-date fair value** and recognize the cost over the **service (vesting) period**. Key differences:

| Issue | U.S. GAAP | IFRS |
|---|---|---|
| **Awards with graded vesting** (portions vest at different dates) and only a service condition | **Policy choice:** recognize cost **straight-line** over the total vesting period (but at least the amount vested to date), **or** treat each tranche separately (accelerated attribution) | **Must** treat each tranche as a **separate award** (graded, accelerated attribution) |
| **Forfeitures** | **Policy choice:** estimate expected forfeitures, **or** account for them **as they occur** | **Must estimate** forfeitures and true up |
| **Employer payroll taxes** on awards | Recognized when the taxable event occurs (usually exercise or vesting) | Accrued over the vesting period |
| **Deferred taxes** | Based on the cumulative **compensation cost recognized**; differences between the actual tax deduction and the DTA go to income tax expense | Based on the **estimated future tax deduction** (often the current intrinsic value) at each reporting date; excess goes to equity |
| **Nonemployee awards** | Largely aligned with employee guidance (ASU 2018-07) | Measured at the fair value of goods or services received (if reliably measurable) |

> **Example 8.1: Graded vesting**
> On 1 January 2025, Saudi Fintech grants 3,000 options to its CFO. 1,000 options vest on 31 December of each of 2025, 2026, and 2027. Each option has a grant-date fair value of $10, so each tranche is worth $10,000 (total $30,000). Assume no forfeitures.
>
> **IFRS (each tranche is a separate award):**
>
> | Year | Tranche 1 (1-year vesting) | Tranche 2 (2 years) | Tranche 3 (3 years) | Total expense |
> |---|---|---|---|---|
> | 2025 | 10,000 | 5,000 | 3,333.33 | **18,333.33** |
> | 2026 | — | 5,000 | 3,333.33 | **8,333.33** |
> | 2027 | — | — | 3,333.34 | **3,333.34** |
> | Total | 10,000 | 10,000 | 10,000 | 30,000 |
>
> **U.S. GAAP:** the company may use the same accelerated pattern, **or** choose **straight-line**: $10,000 per year. (Straight-line passes the minimum test: by the end of 2025, the cost recognized, $10,000, is at least equal to the value of the vested tranche, $10,000.)
>
> IFRS therefore **front-loads** the expense compared with the U.S. GAAP straight-line option.

### Employee benefits: defined benefit pension plans (ASC 715 vs. IAS 19)
Both frameworks report the **funded status** of a defined benefit plan on the balance sheet (the projected or defined benefit obligation minus plan assets at fair value). The differences are in how the cost is split between **profit or loss** and **OCI**:

| Issue | U.S. GAAP | IFRS (IAS 19) |
|---|---|---|
| **Return on plan assets in profit or loss** | **Expected** return on plan assets (based on a long-term expected rate) reduces pension cost | **Net interest** approach: interest is calculated on the **net** defined benefit liability (asset) using the **discount rate**. There is no "expected return" |
| **Actuarial gains and losses** (remeasurements) | Recognized in **OCI**, then **amortized** into net income over time if they exceed the **corridor** (10% of the greater of the obligation or plan assets); immediate recognition in net income is also allowed | Recognized in **OCI** as remeasurements and **never reclassified** to profit or loss |
| **Prior service cost** (plan amendments) | Recognized in **OCI**, then **amortized** into net income over the remaining service period | Recognized **immediately in profit or loss** |
| **Presentation in the income statement** | **Service cost** in operating expenses (with other compensation costs); **other components** (interest cost, expected return, amortization) **outside** operating income | No specific requirement on where components are presented; service cost and net interest are in profit or loss, remeasurements in OCI |
| **Asset ceiling** for a surplus | No ceiling | A net pension asset is limited to the **asset ceiling** (the present value of available refunds or reductions in future contributions) |

**Effect:** U.S. GAAP spreads actuarial gains and losses and prior service cost into net income over time ("recycling"); IFRS keeps remeasurements permanently in OCI and recognizes plan amendments immediately.

Other employee benefits (short-term absences, termination benefits) are broadly similar, with some differences in timing for termination benefits.

---

## 8.3 (ii) Intangible assets: development costs and revaluation

### Research and development

| | U.S. GAAP (ASC 730) | IFRS (IAS 38) |
|---|---|---|
| **Research** costs | Expensed | Expensed |
| **Development** costs | **Expensed** as incurred (with exceptions: software to be sold after **technological feasibility** is established; internal-use software costs in the **application development stage** (ASU 2025-06 replaces the stage model with a "probable-to-complete" threshold, effective for annual periods beginning after 15 December 2027; early adoption permitted); certain costs in specific industries) | **Capitalized** as an intangible asset when **all six criteria** are met; expensed before that |

**IFRS capitalization criteria for development costs** (the entity must demonstrate all of them):
1. **Technical feasibility** of completing the asset so it will be available for use or sale.
2. **Intention** to complete the asset and use or sell it.
3. **Ability** to use or sell the asset.
4. How the asset will generate **probable future economic benefits** (a market exists for the output or the asset itself, or it is useful internally).
5. **Availability of adequate technical, financial, and other resources** to complete development.
6. **Ability to measure reliably** the expenditure attributable to the asset during development.

> **Memory aid: "PIRATE"** → **P**robable benefits, **I**ntention, **R**esources, **A**bility to use or sell, **T**echnical feasibility, **E**xpenditure reliably measured.

> **Example 8.2**
> Riyadh MedTech spends $2,000,000 in 2025 developing a new diagnostic device: $800,000 before technical feasibility was proven in May, and $1,200,000 afterward, when all six IFRS criteria were met.
> - **U.S. GAAP:** expense the entire **$2,000,000** in 2025 (it is not software).
> - **IFRS:** expense $800,000; **capitalize $1,200,000** as an intangible asset, amortized from when the device is available for use, and tested for impairment.
>
> IFRS reports higher 2025 profit and higher assets; U.S. GAAP reports higher amortization-free profits in later years.

### Revaluation of intangible assets

| | U.S. GAAP | IFRS |
|---|---|---|
| Measurement after recognition | **Cost model only**: cost less amortization and impairment | **Cost model** or **revaluation model** |
| Revaluation model conditions | Not permitted | Allowed only if fair value can be determined by reference to an **active market** (rare for intangibles; examples: taxi licenses, fishing quotas, emission rights in some markets). Applied to the entire class |

---

## 8.4 (iii) Inventories: costing methods, valuation, and write-downs

| Issue | U.S. GAAP (ASC 330) | IFRS (IAS 2) |
|---|---|---|
| **LIFO** | **Permitted** | **Prohibited** |
| Cost formulas allowed | Specific identification, FIFO, LIFO, weighted average, retail | Specific identification (required for items not ordinarily interchangeable), FIFO, weighted average. The **same cost formula** must be used for all inventories of a similar nature and use |
| **Measurement test** | **Lower of cost or market** (LIFO and retail methods); **lower of cost or NRV** (all others) | **Lower of cost and NRV** for all inventories |
| **Reversal of write-downs** | **Prohibited**; the write-down creates a new cost basis | **Required** when NRV increases, limited to the amount of the original write-down (inventory cannot exceed original cost) |
| Agricultural produce at harvest, commodity broker-traders | Limited fair value guidance | Measured at fair value less costs to sell (IAS 41 and IAS 2) |

> **Example 8.3: Write-down and reversal**
> At 31 December 2025, Oasis Furniture has inventory with a cost of $100,000 and an NRV of $85,000. In March 2026, before the goods are sold, the NRV recovers to $97,000.
> - **2025 (both frameworks, FIFO):** write down by $15,000 to $85,000.
> - **2026, U.S. GAAP:** no reversal; inventory stays at $85,000 (new cost basis).
> - **2026, IFRS:** reverse $12,000 (97,000 – 85,000), increasing inventory to $97,000 and reducing cost of sales. If NRV had recovered to $110,000, the reversal would be limited to $15,000 (back to original cost).

---

## 8.5 (iv) Leases: lessee accounting for operating and finance leases

| Issue | U.S. GAAP (ASC 842) | IFRS 16 |
|---|---|---|
| Lessee model | **Dual model:** finance leases and operating leases | **Single model:** all leases accounted for like finance leases |
| Balance sheet | ROU asset and lease liability for both types | ROU asset and lease liability |
| Income statement | Finance: amortization + interest (front-loaded). Operating: **single straight-line lease cost** | **Depreciation + interest** for all leases (front-loaded) |
| Cash flow statement | Operating lease payments: **operating**. Finance lease: principal **financing**, interest **operating** | Principal: **financing**. Interest: operating or financing (policy choice under IAS 7) |
| Exemptions | **Short-term** leases (12 months or less) | Short-term leases **and low-value assets** (e.g., tablets, small furniture) |
| Remeasurement for changes in an index or rate | Not remeasured unless remeasured for another reason | Remeasured when cash flows change because of a change in the index or rate |
| Discount rate | Rate implicit in the lease, or incremental borrowing rate; private companies may use a **risk-free rate** | Rate implicit in the lease, or incremental borrowing rate |

**Effect on metrics:** for a company with many leases that would be operating leases under U.S. GAAP, IFRS shows **higher EBITDA** (no lease cost above EBITDA), **higher operating cash flow** (principal goes to financing), and **higher early-year total expense**.

---

## 8.6 (v) Long-lived assets: revaluation, depreciation, and capitalization of borrowing costs

### Revaluation

| | U.S. GAAP (ASC 360) | IFRS (IAS 16) |
|---|---|---|
| Measurement model for PP&E | **Cost model only** (except impairment write-downs) | **Cost model or revaluation model**, chosen by **class** of assets (e.g., all land and buildings) |
| Revaluation increases | Not permitted | Credited to **OCI** (revaluation surplus in equity), except to the extent they reverse a revaluation decrease previously recognized in profit or loss (then to profit or loss) |
| Revaluation decreases | — (only impairment) | Charged to **profit or loss**, except to the extent of any existing revaluation surplus for the same asset (then debited to OCI) |
| Frequency | — | Regular enough that the carrying amount does not differ materially from fair value |
| Investment property | Cost model | IAS 40: **fair value model** (changes in profit or loss) or cost model |

> **Example 8.4: Revaluation of land (IFRS)**
> Al Khobar Logistics uses the revaluation model for land, which cost $500,000.
>
> | Date | Fair value | Change | Treatment |
> |---|---|---|---|
> | 31 Dec 2025 | 650,000 | +150,000 | OCI: revaluation surplus 150,000 |
> | 31 Dec 2026 | 450,000 | –200,000 | OCI –150,000 (eliminates the surplus); **profit or loss –50,000** |
> | 31 Dec 2027 | 520,000 | +70,000 | **Profit or loss +50,000** (reverses the earlier loss); OCI +20,000 |
>
> Under U.S. GAAP, the land stays at $500,000 cost throughout unless it is impaired; an impairment would not be reversed.

### Depreciation

| | U.S. GAAP | IFRS |
|---|---|---|
| **Component depreciation** | Permitted, rarely used | **Required**: each part of an item with a cost significant to the total and a different useful life is depreciated separately (e.g., an aircraft's engines, cabin, and frame) |
| Review of useful life, residual value, and method | When events indicate a change | **At least at each financial year-end** |
| Depreciation of revalued assets | — | Based on the revalued amount |

### Capitalization of borrowing costs
Both frameworks require capitalization of borrowing costs directly attributable to the acquisition, construction, or production of a **qualifying asset** (one that takes a substantial period of time to get ready for its intended use or sale, e.g., a factory or a ship being built). Differences:

| Issue | U.S. GAAP (ASC 835-20) | IFRS (IAS 23) |
|---|---|---|
| Name | Capitalized interest | Borrowing costs |
| Costs eligible | **Interest** costs only | Interest **and** certain other costs, including exchange differences on foreign currency borrowings to the extent they are regarded as an adjustment to interest costs |
| Investment income earned on borrowed funds temporarily invested | **Generally not offset** against the interest capitalized (except for certain tax-exempt borrowings) | **Deducted** from the borrowing costs eligible for capitalization (for specific borrowings) |
| Calculation basis | Based on **weighted-average accumulated expenditures**: specific borrowing rate first, then the weighted average rate of other borrowings | Specific borrowings: actual costs less investment income; general borrowings: a capitalization rate applied to expenditures |
| Equity-method investees | Investments in investees with qualifying activities can be qualifying assets | Not qualifying assets |

---

## 8.7 (vi) Impairment of assets: determination, calculation, and reversal

| Issue | U.S. GAAP | IFRS (IAS 36) |
|---|---|---|
| **When to test** PP&E and finite-life intangibles | When **indicators** (triggering events) exist | **Assess indicators at each reporting date**; test when indicators exist |
| **Level of testing** | **Asset group**: the lowest level with identifiable cash flows largely independent of other assets | **Cash-generating unit (CGU)**: the smallest group of assets generating largely independent cash inflows (usually smaller groupings than U.S. asset groups) |
| **Method for PP&E and finite-life intangibles** | **Two steps:** (1) recoverability test using **undiscounted** cash flows; (2) loss = carrying amount – **fair value** | **One step:** loss = carrying amount – **recoverable amount**. Recoverable amount = **higher of** (a) fair value less costs of disposal and (b) **value in use** (PV of future cash flows) |
| **Indefinite-life intangibles** | Annual test (optional qualitative assessment); loss = carrying amount – fair value | Annual test; loss = carrying amount – recoverable amount |
| **Goodwill: level** | **Reporting unit** (operating segment or one level below) | **CGU or group of CGUs** (no larger than an operating segment) |
| **Goodwill: method** | Optional qualitative assessment; then **one step**: loss = carrying amount of the reporting unit – its fair value, **limited to goodwill** | Compare carrying amount of the CGU (including goodwill) with its **recoverable amount**; the loss is allocated **first to goodwill**, then **pro rata to other assets** in the CGU (no asset below the highest of its fair value less costs of disposal, value in use, and zero) |
| **Reversal of impairment losses** | **Prohibited** for assets held and used, indefinite-life intangibles, and goodwill | **Required** (when indicators show the loss has decreased) for all assets **except goodwill**, up to the carrying amount that would have existed (net of depreciation) had no impairment been recognized |
| Private company alternatives | Goodwill amortization (10 years or less) and simplified testing | None (IFRS for SMEs requires goodwill amortization) |

> **Example 8.5: Impairment and reversal (IFRS)**
> Jeddah Plastics bought a machine on 1 January 2023 for $1,000,000 (10-year life, no residual value, straight-line).
> - **31 Dec 2024:** carrying amount = 800,000. Because demand fell, the recoverable amount is $600,000 → **impairment loss $200,000**. New annual depreciation = 600,000 ÷ 8 = $75,000.
> - **31 Dec 2026:** carrying amount = 600,000 – 2 × 75,000 = $450,000. Demand recovers, and the recoverable amount rises to $700,000.
> - Carrying amount if no impairment had ever been recognized = 1,000,000 – 4 × 100,000 = **$600,000**.
> - **Reversal** = 600,000 – 450,000 = **$150,000** (not 250,000), recognized in **profit or loss**. The carrying amount becomes $600,000.
>
> **Under U.S. GAAP:** first, the 2024 test might not have produced a loss at all if undiscounted cash flows exceeded $800,000. And if a loss had been recognized, the **reversal in 2026 would be prohibited**.

---

## 8.8 Other differences worth knowing (background)

| Area | U.S. GAAP | IFRS |
|---|---|---|
| Extraordinary items | Prohibited (since 2015) | Prohibited |
| Interest and dividends in the cash flow statement | Fixed classification (Topic 1) | Choices (until IFRS 18) |
| Contingent liabilities | Recognize if **probable** (generally > 70%–75% likelihood in practice) and estimable; if a range, recognize the **minimum** when no amount in the range is a better estimate | Recognize a provision if **probable (more likely than not, > 50%)**; if a range, use the **midpoint** (single obligation: most likely outcome) |
| Classification of debt with covenant breaches | Waivers obtained after year-end (before issuance) can allow noncurrent classification | Waiver must be obtained by the reporting date |
| Consolidation model | Voting interest and VIE models | Single control model |
| Joint ventures | Equity method (proportionate consolidation in limited industries) | Equity method for joint ventures; share of assets and liabilities for joint operations |
| Deferred tax asset recognition | Recognize in full, then a valuation allowance if more likely than not to be unrealized | Recognize only to the extent probable |
| Measurement of NCI | Fair value (full goodwill) | Choice: fair value or proportionate share of net assets |

---

## 8.9 Exam traps

1. **IFRS prohibits LIFO**; U.S. GAAP permits it.
2. **IFRS reverses** inventory write-downs and asset impairments (except goodwill); **U.S. GAAP does not**.
3. **Development costs** are **capitalized** under IFRS when the criteria are met; **expensed** under U.S. GAAP (except software).
4. **Revaluation** of PP&E and intangibles is allowed only under **IFRS**; increases go to OCI, decreases to profit or loss (after using any surplus).
5. IFRS requires **graded attribution** for graded-vesting awards; U.S. GAAP allows straight-line.
6. U.S. GAAP impairment uses an **undiscounted** cash flow screen; IFRS compares carrying amount with **recoverable amount** (the higher of fair value less costs of disposal and value in use).
7. IFRS 16 has **one** lessee model with a **low-value** exemption; ASC 842 has **two** lessee models and no low-value exemption.
8. IFRS **requires component depreciation** and annual reviews of useful lives.
9. Under IFRS, pension **remeasurements stay in OCI** forever; under U.S. GAAP, net actuarial gains and losses in AOCI are amortized into net income to the extent they exceed the corridor (or recognized immediately if that policy is elected); prior service cost is amortized.

---

## Key takeaways
- Share-based payments: IFRS requires graded attribution and estimated forfeitures; U.S. GAAP allows policy choices.
- Pensions: U.S. GAAP uses expected returns and amortizes OCI items into net income (actuarial gains and losses only above the corridor); IFRS uses net interest and never recycles remeasurements.
- Intangibles: IFRS capitalizes development costs (six criteria) and allows revaluation with an active market; U.S. GAAP does neither.
- Inventory: IFRS bans LIFO, uses lower of cost and NRV, and reverses write-downs.
- Leases: U.S. GAAP has a dual model; IFRS a single model.
- Long-lived assets: IFRS allows revaluation, requires component depreciation, and has some differences in borrowing costs.
- Impairment: U.S. GAAP uses a two-step test with no reversals; IFRS uses recoverable amount in one step and reverses losses except on goodwill.
