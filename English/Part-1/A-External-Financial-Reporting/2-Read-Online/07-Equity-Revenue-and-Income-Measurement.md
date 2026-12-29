# 7. Equity Transactions, Revenue Recognition, and Income Measurement

**Part 1 · Section A · Topic 7**
**LOS covered:** A.2.v, A.2.w, A.2.x, A.2.y, A.2.z, A.2.aa, A.2.bb, A.2.cc, A.2.dd, A.2.ee

---

## Part I: Equity Transactions

## 7.1 Paid-in capital vs. retained earnings (LOS A.2.v)

Shareholders' equity has two main sources:
- **Contributed (paid-in) capital:** what owners invested in the company. It includes **common stock** and **preferred stock** at par (or stated) value, plus **additional paid-in capital (APIC)**, the amount received above par.
- **Earned capital (retained earnings):** cumulative net income minus cumulative dividends (and certain other adjustments).

Other components: **accumulated other comprehensive income (AOCI)**, **treasury stock** (a deduction), and **noncontrolling interest** (in consolidated statements).

| Transaction | Paid-in capital | Retained earnings | Total equity |
|---|---|---|---|
| Issue shares for cash above par | ↑ (common stock at par + APIC) | — | ↑ |
| Issue shares for noncash assets or services | ↑ at the fair value of what is received or given, whichever is more clearly determinable | — | ↑ |
| Share-based compensation expense (stock options, restricted stock) | ↑ APIC | ↓ indirectly (through expense in net income) | No net change from the expense entry itself |
| Net income / net loss | — | ↑ / ↓ | ↑ / ↓ |
| Cash dividends declared | — | ↓ | ↓ |
| Property dividends declared | — | ↓ at fair value (gain or loss on the asset recognized first) | ↓ |
| Small stock dividend | ↑ | ↓ (at fair value) | No change |
| Large stock dividend | ↑ (at par) | ↓ (at par) | No change |
| Stock split | No change in total (par per share changes) | — | No change |
| Purchase of treasury stock (cost method) | — | — | ↓ (treasury stock is a contra-equity account) |
| Reissue treasury stock above cost | ↑ APIC (treasury stock) | — | ↑ |
| Reissue treasury stock below cost | ↓ APIC (treasury stock) up to its balance, then ↓ RE | ↓ if APIC (treasury) is exhausted | ↑ (by cash received) |
| Retire shares | ↓ | possibly ↓ | No change if retiring treasury shares already held (equity was reduced when they were bought); ↓ by the cash paid if shares are bought back and retired directly |
| Prior period adjustment (correction of an error) | — | ↑ or ↓ opening balance | ↑ or ↓ |
| Retrospective effect of a change in accounting principle | — | ↑ or ↓ opening balance | ↑ or ↓ |

**Key principle:** a company **never** reports gains or losses in net income from transactions in its **own shares**. Differences go to APIC (or, for losses beyond APIC, to retained earnings).

> **Example 7.1: Treasury stock (cost method)**
> Nile Pharma has 100,000 shares of $1 par common stock outstanding.
> 1. It buys back 5,000 shares at $20: Dr Treasury stock 100,000 / Cr Cash 100,000.
> 2. It reissues 2,000 shares at $25: Dr Cash 50,000 / Cr Treasury stock 40,000 / Cr APIC – treasury stock 10,000.
> 3. It reissues 3,000 shares at $18: Dr Cash 54,000 / Dr APIC – treasury stock 6,000 / Cr Treasury stock 60,000.
>
> The "loss" of $6,000 on the second reissue is absorbed by APIC from the earlier treasury stock transaction. If that APIC had been insufficient, the rest would reduce retained earnings. Net income is not affected at any stage.

### Cash dividend dates

| Date | Meaning | Entry |
|---|---|---|
| **Declaration date** | The board declares the dividend; a legal liability is created | Dr Retained earnings / Cr Dividends payable |
| **Ex-dividend date** | Shares bought on or after this date do not receive the dividend (usually set by the exchange relative to the record date) | None |
| **Record date** | Shareholders on the register at this date receive the dividend | None |
| **Payment date** | Cash is paid | Dr Dividends payable / Cr Cash |

**Preferred stock features:** **cumulative** preferred dividends not paid in a year become **dividends in arrears**; they are not a liability until declared but must be **disclosed**, and they must be paid before any common dividend. **Participating** preferred shares share in dividends above the stated rate.

## 7.2 Stock dividends and stock splits (LOS A.2.w)

| | Small stock dividend | Large stock dividend | Stock split |
|---|---|---|---|
| Size (U.S. GAAP guideline) | **Less than 20%–25%** of shares outstanding | **More than 20%–25%** | Any (e.g., 2-for-1, 3-for-1) |
| Why the line | Small issues are not expected to change the market price much, so they are "capitalized" at fair value | Large issues will reduce the market price per share substantially | — |
| Amount transferred from retained earnings | **Fair value** of the shares issued | **Par value** of the shares issued (legal minimum) | **None** |
| Journal entry | Dr RE (FV) / Cr Common stock (par) / Cr APIC (excess) | Dr RE (par) / Cr Common stock (par) | No entry; memorandum only |
| Par value per share | Unchanged | Unchanged | **Reduced** in proportion (2-for-1 halves the par) |
| Number of shares | ↑ | ↑ | ↑ |
| Total equity | No change | No change | No change |
| Each shareholder's % ownership | No change | No change | No change |
| EPS | Restated retroactively for all periods presented | Restated | Restated |

A **reverse split** (e.g., 1-for-5) reduces the number of shares and increases par; again, total equity is unchanged.

> **Example 7.2: Stock dividends vs. split**
> Delta Foods has 100,000 shares of $1 par common stock outstanding. The market price is $15 per share. Retained earnings are $900,000.
>
> **(a) 10% stock dividend (small):** 10,000 new shares × $15 fair value = $150,000.
> Dr Retained earnings 150,000 / Cr Common stock 10,000 / Cr APIC 140,000.
> Retained earnings fall to $750,000; total equity is unchanged.
>
> **(b) 50% stock dividend (large):** 50,000 new shares × $1 par = $50,000.
> Dr Retained earnings 50,000 / Cr Common stock 50,000.
>
> **(c) 2-for-1 stock split:** shares outstanding become 200,000 with a par value of $0.50 each. Common stock stays at $100,000. No entry.
>
> **Why companies do it:** to lower the market price per share into a more attractive trading range, signal confidence, or (stock dividends) reward shareholders without paying cash.

---

## Part II: Revenue Recognition

## 7.3 The core principle (LOS A.2.x)

ASC 606 and IFRS 15 (converged standards, *Revenue from Contracts with Customers*) state the core principle:

> An entity recognizes revenue to depict the **transfer of promised goods or services** to customers in an amount that reflects the **consideration to which the entity expects to be entitled** in exchange for those goods or services.

Revenue is earned when **control** transfers, not when cash is received, and not simply when a contract is signed.

## 7.4 The five steps (LOS A.2.y)

### Step 1: Identify the contract with a customer
A contract exists (it can be written, oral, or implied by customary business practice) when **all** of these are met:
1. The parties have **approved** the contract and are committed to perform.
2. Each party's **rights** regarding the goods or services can be identified.
3. The **payment terms** can be identified.
4. The contract has **commercial substance** (it is expected to change the entity's future cash flows).
5. It is **probable** that the entity will **collect** the consideration to which it will be entitled.

If these are not met, cash received is recorded as a liability until the criteria are met or the contract ends. Two or more contracts with the same customer at or near the same time may have to be **combined**. A **contract modification** is accounted for as a separate contract if it adds distinct goods or services at their standalone selling prices.

### Step 2: Identify the performance obligations
A **performance obligation** is a promise to transfer a **distinct** good or service (or a series of substantially the same distinct goods or services). A good or service is distinct if both:
- The customer **can benefit** from it on its own or together with other readily available resources (**capable of being distinct**), and
- The promise is **separately identifiable** from other promises in the contract (it is not, for example, an input to a combined output, significantly modified by another promise, or highly interdependent with others) (**distinct in the context of the contract**).

**Examples:** a phone and a two-year service plan are two performance obligations. The bricks, labor, and design in a construction contract are usually **one** performance obligation (the building), because the contractor provides a significant service of integrating them.

### Step 3: Determine the transaction price
The transaction price is the amount of consideration the entity **expects to be entitled to**, excluding amounts collected for third parties (e.g., sales taxes, VAT). Consider:
- **Variable consideration** (discounts, rebates, refunds, incentives, performance bonuses, penalties, rights of return): estimate it using the **expected value** (probability-weighted, suited to many similar contracts) or the **most likely amount** (suited to binary outcomes such as a bonus that is either earned or not).
- **Constraint on variable consideration:** include variable consideration only to the extent that it is **probable** (IFRS: highly probable) that a **significant reversal** of revenue will not occur when the uncertainty is resolved.
- **Significant financing component:** if payment timing gives either party a significant financing benefit, adjust the price for the time value of money (practical expedient: ignore it if the period between transfer and payment is one year or less).
- **Noncash consideration:** measured at fair value.
- **Consideration payable to the customer** (e.g., slotting fees paid to a retailer, coupons): a **reduction** of the transaction price unless it pays for a distinct good or service from the customer.

### Step 4: Allocate the transaction price to the performance obligations
Allocate in proportion to the **standalone selling prices (SSPs)** of the distinct goods or services. If an SSP is not directly observable, estimate it:
- **Adjusted market assessment approach:** what customers in the market would pay (often using competitors' prices adjusted for differences).
- **Expected cost plus a margin approach.**
- **Residual approach:** total transaction price minus the observable SSPs of other goods or services. Allowed only if the SSP is **highly variable or uncertain** (e.g., software sold at very different prices).

A **discount** is allocated proportionately to all performance obligations unless there is observable evidence that it relates to only some of them.

### Step 5: Recognize revenue when (or as) each performance obligation is satisfied
A performance obligation is satisfied **over time** if **any one** of these criteria is met:
1. The customer **simultaneously receives and consumes** the benefits as the entity performs (e.g., cleaning, payroll processing, transport services).
2. The entity's performance **creates or enhances an asset that the customer controls** as it is created (e.g., building on the customer's land).
3. The entity's performance **does not create an asset with an alternative use** to the entity, **and** the entity has an **enforceable right to payment** for performance completed to date (e.g., a custom-designed machine).

Otherwise, revenue is recognized **at a point in time**, when control transfers. Indicators of transfer of control:
- The entity has a present **right to payment**.
- The customer has **legal title**.
- The customer has **physical possession**.
- The customer has the **significant risks and rewards** of ownership.
- The customer has **accepted** the asset.

**Measuring progress over time:**
- **Output methods:** surveys of work performed, milestones reached, units produced or delivered, time elapsed.
- **Input methods:** costs incurred (cost-to-cost), labor hours, machine hours, resources consumed, relative to the total expected.

> **Example 7.3: Allocating the transaction price**
> Cloud Tech sells a bundle to a hospital for $120,000: a software license (delivered on 1 January 2025), installation (completed in January), and 2 years of technical support. Standalone selling prices: license $90,000, installation $10,000, support $40,000 (total $140,000).
>
> | Performance obligation | SSP | Allocation (120,000 × SSP ÷ 140,000) | When recognized |
> |---|---|---|---|
> | License | 90,000 | 77,142.86 | At a point in time: January 2025 (when the customer can use and benefit from the license) |
> | Installation | 10,000 | 8,571.43 | January 2025 (over a short period) |
> | Support | 40,000 | 34,285.71 | Over time, straight-line across 24 months ($1,428.57 per month) |
> | **Total** | **140,000** | **120,000.00** | |
>
> The $20,000 discount is spread across all three items because there is no evidence it relates to only one.

> **Example 7.4: Long-term contract recognized over time (cost-to-cost)**
> Gulf Builders signs a contract to build a warehouse on the customer's land for a fixed price of $10,000,000. Estimated total costs are $8,000,000.
>
> **Year 1:** costs incurred $2,000,000. Progress = 2,000,000 ÷ 8,000,000 = 25%.
> Revenue = 25% × 10,000,000 = **$2,500,000**; gross profit = 2,500,000 – 2,000,000 = **$500,000**.
>
> **Year 2:** cumulative costs $5,400,000; revised estimated total costs $9,000,000. Progress = 5,400,000 ÷ 9,000,000 = 60%.
> Cumulative revenue = 60% × 10,000,000 = 6,000,000. **Year 2 revenue = 6,000,000 – 2,500,000 = $3,500,000.**
> Year 2 costs = 5,400,000 – 2,000,000 = 3,400,000. **Year 2 gross profit = $100,000.**
> The revision is a change in estimate, applied in the current and future periods (cumulative catch-up), not by restating Year 1.
>
> **If a loss is expected:** if revised total costs exceeded $10,000,000, the **entire expected loss** on the contract is recognized **immediately**.

### Revenue from various types of transactions

| Transaction | Treatment |
|---|---|
| **Right of return** | Recognize revenue for goods not expected to be returned; record a **refund liability** for expected returns and an **asset** (right to recover products) at the former carrying amount less recovery costs |
| **Consignment** | The consignor recognizes revenue only when the **consignee sells** to the end customer. The consignee recognizes only its **commission** |
| **Principal vs. agent** | A **principal** controls the good or service before transfer and reports revenue **gross**. An **agent** arranges for another party to provide it and reports revenue **net** (the commission). Indicators of a principal: primary responsibility for fulfillment, inventory risk, discretion in setting the price |
| **Bill-and-hold** | Revenue when the customer has obtained control: substantive reason for the arrangement, goods separately identified, ready for transfer, and cannot be used or redirected by the seller |
| **Gift cards and prepayments** | A contract liability when sold; revenue when redeemed. Expected unredeemed amounts (**breakage**) are recognized in proportion to the pattern of redemption if the entity expects to be entitled to them |
| **Customer loyalty points** | A material right and a separate performance obligation: allocate part of the transaction price to the points; recognize when redeemed or expired |
| **Licenses of intellectual property** | **Right to access** (e.g., a brand that the licensor keeps developing) → over time. **Right to use** (e.g., software as it exists, a film) → point in time |
| **Franchise fees** | Initial fees usually relate to the right to access the franchisor's IP over the franchise term → recognized over time unless they relate to distinct goods or services; **sales-based royalties** are recognized as the franchisee's sales occur |
| **Warranties** | See Topic 6 (assurance-type vs. service-type) |
| **Repurchase agreements** | If the seller has an obligation or right to repurchase, control has not transferred; account as a lease or a financing arrangement |

**Contract costs:** the incremental costs of obtaining a contract (e.g., sales commissions) are capitalized as an asset if expected to be recovered and amortized as revenue is recognized (practical expedient: expense them if the amortization period is one year or less). Costs to fulfill a contract are capitalized if they relate directly to the contract, generate resources used to satisfy future performance obligations, and are expected to be recovered.

## 7.5 The matching principle and expense recognition (LOS A.2.z, A.2.cc)

**Matching:** expenses are recognized in the same period as the revenues they help generate. In practice, expense recognition follows three approaches:

| Approach | When it applies | Examples |
|---|---|---|
| **Direct association (cause and effect)** | A direct link exists between the cost and specific revenue | Cost of goods sold, sales commissions, shipping costs, warranty costs |
| **Systematic and rational allocation** | Costs benefit several periods, but there is no direct link to specific revenues | Depreciation, amortization of intangibles, insurance prepaid for several years, rent |
| **Immediate recognition** | Costs provide no identifiable future benefit, or the benefit cannot be measured reliably | Most administrative salaries, advertising, research and development (U.S. GAAP), losses, utilities |

**Accrual basis:** expenses are recognized when **incurred** (when the asset is used up or the liability is created), regardless of when cash is paid. Examples:
- **Accrued expenses:** expense recognized before payment (e.g., December wages paid in January): Dr Wages expense / Cr Wages payable.
- **Prepaid expenses:** payment made before the expense (e.g., a 12-month insurance premium): recorded as an asset and expensed as time passes.

**Modern view:** the conceptual frameworks base recognition on the definitions of assets and liabilities. Matching is used to guide allocation but cannot justify recording something that does not meet the definition of an asset or a liability (e.g., deferring a cost simply to smooth income).

---

## Part III: Income Measurement

## 7.6 Gains and losses and their presentation (LOS A.2.aa)

- **Gains** are increases in equity from **peripheral or incidental transactions**, other than revenues or investments by owners.
- **Losses** are decreases in equity from peripheral or incidental transactions, other than expenses or distributions to owners.

The distinction between revenue/expense and gain/loss depends on the company's **ongoing major or central operations**. A car dealer that sells a car reports revenue; a bank that sells one of its company cars reports a gain or loss.

**Presentation:**
- Gains and losses are usually reported **net** (proceeds minus carrying amount), unlike revenues and expenses, which are reported gross.
- In a multi-step income statement, they are normally shown in **other income and expenses** (nonoperating). Some, such as impairment losses and gains or losses on disposal of operating assets, are often included in operating income.
- **Unusual or infrequent items** are reported as a separate line in **income from continuing operations** (before tax), with disclosure. Since 2015, U.S. GAAP **no longer allows "extraordinary items"** (ASU 2015-01); IFRS prohibits them too.
- Some gains and losses go to **OCI** instead of net income (see 7.8).

## 7.7 Gains and losses on disposal of fixed assets (LOS A.2.bb)

When a fixed asset is sold, scrapped, or exchanged:
1. **Record depreciation up to the date of disposal.**
2. **Remove** the asset's cost and accumulated depreciation from the books.
3. **Record** the proceeds received.
4. **Gain or loss** = proceeds – carrying amount (cost – accumulated depreciation).

> **Example 7.5**
> On 30 June 2025, Sinai Transport sells a truck for $22,000. The truck cost $80,000. Accumulated depreciation at 1 January 2025 was $50,000, and annual straight-line depreciation is $10,000.
> - Depreciation for January to June 2025: 10,000 × 6/12 = $5,000. Dr Depreciation expense 5,000 / Cr Accumulated depreciation 5,000.
> - Carrying amount at 30 June = 80,000 – 55,000 = $25,000.
> - Loss = 22,000 – 25,000 = **$(3,000)**.
>
> | Account | Debit | Credit |
> |---|---|---|
> | Cash | 22,000 | |
> | Accumulated depreciation | 55,000 | |
> | Loss on sale of equipment | 3,000 | |
> | Equipment | | 80,000 |
>
> **Cash flow statement:** $22,000 is an **investing inflow**; the $3,000 loss is **added back** in the operating section under the indirect method.

**Other disposals:**
- **Involuntary conversion** (fire, flood, expropriation): a gain or loss is recognized even if the insurance proceeds are reinvested in replacement assets.
- **Nonmonetary exchanges** with commercial substance: the new asset is recorded at the fair value of the asset given up (or received, if more clearly evident), and a gain or loss is recognized. Without commercial substance, the exchange is recorded at the carrying amount (no gain; losses are still recognized).
- **Abandonment** or scrapping: loss = carrying amount (less any scrap value).

## 7.8 Comprehensive income (LOS A.2.dd)

**Comprehensive income** = the change in equity during a period from transactions and other events from **non-owner sources**.

```
Comprehensive income = Net income + Other comprehensive income (OCI)
```

**Main OCI items (U.S. GAAP):**
1. Unrealized holding gains and losses on **available-for-sale debt securities** (and reclassification adjustments when realized).
2. **Foreign currency translation adjustments** for foreign subsidiaries using the current rate method.
3. **Pension and other postretirement benefit** items: actuarial gains and losses and prior service costs not yet recognized in net periodic benefit cost.
4. The effective portion of gains and losses on **cash flow hedges**.
5. Changes in **instrument-specific credit risk** for liabilities measured under the fair value option.

Under **IFRS**, OCI also includes revaluation surplus on PP&E and intangibles, and fair value changes on equity investments designated at FVOCI. Some IFRS OCI items are **never reclassified** to profit or loss (revaluation surplus, remeasurement of defined benefit plans, FVOCI equity investments); others are recycled.

**Presentation:** either one continuous statement of comprehensive income, or two separate but consecutive statements. OCI items are shown **net of tax** (or before tax with one line for the related tax). **Reclassification adjustments** avoid double counting: when an AFS security is sold, the gain previously in OCI is removed from OCI and included in net income.

**AOCI** is the cumulative balance of OCI, reported in equity on the balance sheet.

> **Example 7.6**
> For 2025, Levant Industries reports net income of $400,000 and the following items, all net of tax:
> - Unrealized gain on AFS debt securities: $30,000
> - Foreign currency translation loss: $(12,000)
> - Pension actuarial loss: $(8,000)
>
> OCI = 30,000 – 12,000 – 8,000 = **$10,000**.
> Comprehensive income = 400,000 + 10,000 = **$410,000**.
> If opening AOCI was $25,000 (credit), closing AOCI = **$35,000**.
> Note that **dividends** and **share issues** are owner transactions, so they are **not** part of comprehensive income.

## 7.9 Discontinued operations (LOS A.2.ee)

A **disposal of a component** (or group of components) of an entity is reported as a **discontinued operation** if:
1. The component has been **disposed of** (by sale, abandonment, or spin-off) **or is classified as held for sale**, **and**
2. The disposal represents a **strategic shift** that has (or will have) a **major effect** on the entity's operations and financial results.

A **component** has operations and cash flows that can be clearly distinguished, operationally and for financial reporting, from the rest of the entity (e.g., a reportable segment, an operating segment, a reporting unit, a subsidiary, or an asset group).

**Examples of a strategic shift:** disposal of a major geographic area (e.g., exiting all operations in Europe), a major line of business, a major equity-method investment, or another major part of the entity. Closing one store out of 500 is usually not a strategic shift. A newly acquired business classified as held for sale on acquisition is also reported as a discontinued operation.

**Presentation:**
- Shown **separately, below income from continuing operations**, **net of tax**.
- Includes (1) the **results of operations** of the component for the period (from the start of the period until the disposal date) and (2) the **gain or loss on disposal**, or the **impairment loss** to write the component down to fair value less costs to sell if it is held for sale.
- **Prior periods** presented are **restated** to show the component as discontinued, so continuing operations are comparable.
- **EPS** for income from continuing operations and for discontinued operations is reported on the face of the income statement or in the notes.
- Assets and liabilities of a component held for sale are presented separately on the balance sheet.

> **Example 7.7**
> In 2025, Cairo Retail Group decides to exit its entire electronics business (a reportable segment) to focus on groceries, a strategic shift with a major effect. The segment is sold on 30 September 2025.
> - Operating loss of the segment from 1 January to 30 September: $(200,000) before tax.
> - Loss on the sale of the segment's net assets: $(100,000) before tax.
> - Tax rate: 25%.
>
> | Income statement (extract) | $ |
> |---|---|
> | Income from continuing operations (after tax) | 1,500,000 |
> | Discontinued operations: | |
> | Loss from operations of the electronics segment, net of tax benefit of $50,000 | (150,000) |
> | Loss on disposal of the electronics segment, net of tax benefit of $25,000 | (75,000) |
> | **Loss from discontinued operations** | **(225,000)** |
> | **Net income** | **1,275,000** |
>
> The 2024 comparative income statement is restated to move the segment's results into discontinued operations.

---

## 7.10 Exam traps

1. Transactions in the company's **own shares** never create gains or losses in net income.
2. **Stock dividends and splits do not change total equity.** Small stock dividends move **fair value** from retained earnings; large ones move **par value**; splits move nothing.
3. **Cumulative preferred dividends in arrears** are disclosed, not recorded as liabilities, until declared.
4. Revenue follows **control transfer**, not cash receipt. Know the **five steps** and the **three over-time criteria**.
5. Variable consideration is included only to the extent that it is **probable (IFRS: highly probable) that a significant reversal will not occur** (the constraint).
6. Allocate the transaction price based on **relative standalone selling prices**; the residual approach is allowed only when the SSP is highly variable or uncertain.
7. A **consignor** recognizes revenue when the consignee sells to the end customer. An **agent** reports revenue **net**.
8. On disposal of a fixed asset, **update depreciation to the date of sale** before calculating the gain or loss.
9. Comprehensive income **excludes owner transactions** (dividends, share issues, buybacks).
10. **Discontinued operations** require a **strategic shift with a major effect**; they are presented net of tax below continuing operations, and prior periods are restated. Extraordinary items no longer exist.

---

## Key takeaways
- Paid-in capital records owner contributions; retained earnings records accumulated earnings less dividends; treasury stock reduces equity.
- Stock dividends and splits change the number of shares but not total equity.
- Revenue is recognized using the five-step model when or as control of goods or services transfers to the customer.
- Expenses are recognized by direct association, systematic allocation, or immediately.
- Gains and losses are peripheral items reported net; comprehensive income adds OCI to net income; discontinued operations are shown separately, net of tax.
