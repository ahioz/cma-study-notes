# 4. Asset Valuation I: Receivables and Inventory

**Part 1 · Section A · Topic 4**
**LOS covered:** A.2.a, A.2.b, A.2.c, A.2.d, A.2.e, A.2.f, A.2.g, A.2.h, A.2.i

---

## Part I: Accounts Receivable

## 4.1 Recognizing receivables (LOS A.2.a)

A **receivable** is a claim to receive cash (or other assets) from another party. **Trade receivables** arise from selling goods and services on credit; **nontrade receivables** include loans to employees, tax refunds, and amounts due from the sale of assets.

**When is a receivable recognized?** At the same time as the revenue that creates it. Under ASC 606 / IFRS 15, revenue is recognized when (or as) a performance obligation is satisfied, that is, when control of the goods or services passes to the customer. At that point the seller has an **unconditional right to consideration** (only the passage of time is needed before payment is due), and it records a receivable.

- If the seller has performed but its right to payment is **conditional on something other than time** (e.g., completing a second deliverable), it records a **contract asset**, not a receivable.
- If the customer pays **before** the seller performs, the seller records a **contract liability** (unearned revenue).

**Initial measurement.** Receivables are measured at the transaction price. Two adjustments are common:
- **Trade discounts** (list price reductions) are never recorded; the receivable is recorded at the net invoice price.
- **Cash (sales) discounts** for early payment (e.g., *2/10, net 30*) are treated as variable consideration: the seller estimates the amount it expects to receive. In practice, under the **net method**, the receivable and revenue are recorded net of the expected discount.
- Receivables due within one year are not discounted for the time value of money. Long-term notes receivable are recorded at the present value of future cash flows.

## 4.2 Estimating the allowance for credit losses (LOS A.2.a)

Receivables are reported at **net realizable value**: gross receivables minus an **allowance for credit losses** (formerly called the allowance for doubtful accounts).

### The current expected credit loss (CECL) model, U.S. GAAP (ASC 326)
- The allowance reflects the credit losses **expected over the entire contractual life** of the receivables, based on historical experience, current conditions, and **reasonable and supportable forecasts**.
- It is recognized from **day one**, even if no loss has occurred yet. The old "incurred loss" model (wait until a loss is probable) no longer applies.
- Acceptable estimation methods include loss-rate methods, aging schedules (provision matrices), roll-rate methods, discounted cash flows, and probability-of-default methods.

### IFRS 9 comparison
IFRS 9 also uses an **expected credit loss** model. For general financial assets it uses a three-stage approach (12-month expected losses until credit risk increases significantly, then lifetime losses). For **trade receivables without a significant financing component**, IFRS 9 requires the **simplified approach**: lifetime expected credit losses from initial recognition, which is similar in practice to CECL.

### Two classic estimation approaches

| Approach | Basis | Focus | What you calculate |
|---|---|---|---|
| **Percentage-of-sales** (income statement approach) | A percentage of credit sales for the period | Matching bad debt expense with revenue | **Bad debt expense** directly; the allowance is whatever results |
| **Percentage-of-receivables / aging** (balance sheet approach) | Percentages applied to receivables, usually by age category | Reporting receivables at net realizable value | The **required ending allowance**; bad debt expense is the adjustment needed to reach it |

Under CECL, the balance sheet approach (estimating the required allowance) is the conceptual basis. The **direct write-off method** (recording expense only when a specific account is written off) does **not** comply with GAAP unless the amounts are immaterial.

> **Example 4.1: Aging schedule**
> At 31 December, Tabuk Electrical has gross receivables of $320,000. Based on history adjusted for current economic forecasts, it expects the following loss rates:
>
> | Age | Balance | Expected loss rate | Required allowance |
> |---|---|---|---|
> | Current (not yet due) | 200,000 | 1% | 2,000 |
> | 1–30 days past due | 80,000 | 4% | 3,200 |
> | 31–60 days past due | 30,000 | 15% | 4,500 |
> | Over 60 days past due | 10,000 | 40% | 4,000 |
> | **Total** | **320,000** | | **13,700** |
>
> Before adjustment, the allowance has a **credit** balance of $4,500.
> Bad debt (credit loss) expense = 13,700 – 4,500 = **$9,200**.
> Entry: Dr Credit loss expense 9,200 / Cr Allowance for credit losses 9,200.
> Net receivables reported = 320,000 – 13,700 = **$306,300**.
>
> **Trap:** if the unadjusted allowance had a **debit** balance of $1,000 (more write-offs than expected), the expense would be 13,700 + 1,000 = $14,700.

### Write-offs and recoveries under the allowance method

| Event | Entry | Effect on net receivables | Effect on income |
|---|---|---|---|
| Write off a specific customer's balance of $3,000 | Dr Allowance 3,000 / Cr Accounts receivable 3,000 | **None** (both gross receivables and the allowance fall by 3,000) | None |
| The customer later pays $3,000 after all | 1. Dr Accounts receivable 3,000 / Cr Allowance 3,000 (reinstate); 2. Dr Cash 3,000 / Cr Accounts receivable 3,000 | None overall | None |

> The expense was already recognized when the allowance was estimated. A write-off only confirms an estimate that was already made.

**Useful relationship:**
```
Opening allowance + credit loss expense – write-offs + recoveries = Closing allowance
```

## 4.3 Factoring receivables: with and without recourse (LOS A.2.b)

Companies speed up cash collection by **transferring receivables** to a finance company (a **factor**) or by **pledging** them as collateral for a loan.

- **Pledging (assignment):** the receivables stay on the balance sheet; the company records a loan. The pledge is disclosed in the notes.
- **Factoring:** the company sells the receivables to the factor, usually for a fee, and the factor often holds back part of the price (a **holdback** or reserve) to cover returns and allowances.

### Sale or secured borrowing? (ASC 860)
A transfer of receivables is accounted for as a **sale** only if the transferor **surrenders control**. All three conditions must be met:
1. The transferred assets are **legally isolated** from the transferor (beyond the reach of the transferor and its creditors, even in bankruptcy).
2. The transferee has the **right to pledge or exchange** the assets it received.
3. The transferor does **not maintain effective control** (e.g., no agreement that both entitles and obligates it to repurchase the assets before maturity).

If any condition fails, the transfer is a **secured borrowing**: the receivables stay on the books and a liability is recorded.

### With recourse vs. without recourse

| | Without recourse | With recourse |
|---|---|---|
| Who bears the risk of customers not paying? | The factor | The seller (it must reimburse the factor for uncollectible accounts) |
| Fee charged by the factor | Higher (the factor takes credit risk) | Lower |
| Accounting | Sale: receivables are derecognized; a loss on sale is recorded | Sale if the ASC 860 conditions are met, with a **recourse liability** recorded at fair value; otherwise a secured borrowing |
| Balance sheet effect | Receivables fall; cash and a receivable from the factor (holdback) rise | If a sale: receivables fall, a recourse liability appears. If a borrowing: receivables stay, and a liability appears |

> **Example 4.2: Factoring**
> Riyadh Medical Supplies factors $100,000 of receivables. The factor charges a 3% fee and holds back 5% for returns.
>
> **(a) Without recourse (a sale):**
>
> | Account | Debit | Credit |
> |---|---|---|
> | Cash (100,000 – 3,000 – 5,000) | 92,000 | |
> | Due from factor (holdback) | 5,000 | |
> | Loss on sale of receivables | 3,000 | |
> | Accounts receivable | | 100,000 |
>
> **(b) With recourse, meeting the sale conditions.** The fair value of the recourse obligation is estimated at $1,500.
>
> | Account | Debit | Credit |
> |---|---|---|
> | Cash | 92,000 | |
> | Due from factor | 5,000 | |
> | Loss on sale of receivables (3,000 + 1,500) | 4,500 | |
> | Recourse liability | | 1,500 |
> | Accounts receivable | | 100,000 |
>
> **(c) With recourse, failing the sale conditions (secured borrowing):** receivables stay on the balance sheet (they may be shown as pledged/assigned). Riyadh records only the borrowing: Dr Cash 92,000, Dr Interest (finance) expense 3,000, Cr Liability to factor (note payable) 95,000. No "due from factor" is recorded, because the holdback relates to receivables Riyadh still reports. As customers pay, the receivables and the liability are reduced. Any holdback the factor later releases is received in cash.
>
> **Ratio effect:** a sale without recourse reduces receivables and increases cash, which shortens days sales outstanding (DSO). A secured borrowing increases liabilities and leaves DSO unchanged.

---

## Part II: Inventory

## 4.4 Three questions in inventory accounting (LOS A.2.c)

Every inventory valuation answers three questions:
1. **Which goods** are included (ownership)?
2. **Which costs** are included?
3. **Which cost flow assumption** is used to allocate costs between ending inventory and cost of goods sold?

### Question 1: which goods belong in inventory?
The rule is **legal title / control**, not physical location.

| Situation | Included in the inventory of |
|---|---|
| Goods in transit shipped **FOB shipping point** | The **buyer** (title passes when goods leave the seller) |
| Goods in transit shipped **FOB destination** | The **seller** (title passes on arrival) |
| **Consigned goods** (held by an agent, the consignee, to sell on behalf of the owner) | The **consignor** (owner), even though they are in the consignee's store |
| Goods sold under a **bill-and-hold** arrangement that meets revenue criteria | The **buyer** |
| Goods sold with a **right of return** | The seller removes them from inventory and records an asset for the right to recover products expected to be returned |
| **Sales on installment** (title passes on final payment) | Normally the buyer once control has passed and collection is probable |
| Goods held for a customer's **layaway** | The seller until the customer pays and takes control |

### Question 2: which costs are included?
Inventory cost includes all costs to bring the goods to their **present location and condition**:

| Included (capitalized) | Excluded (expensed as incurred) |
|---|---|
| Purchase price, less trade discounts, rebates, and (under the net method) purchase discounts | Abnormal amounts of wasted materials, labor, or other production costs |
| Import duties and non-recoverable taxes | Storage costs after production (unless necessary before a further production stage, e.g., aging wine) |
| **Freight-in** and handling | Administrative overhead not related to production |
| Direct materials, direct labor, and **production overhead** (variable and fixed) for manufactured goods | **Selling costs** and **freight-out** (delivery to customers) |
| Fixed production overhead based on **normal capacity** (unallocated overhead from low production is expensed) | Interest costs (generally; under both U.S. GAAP and IFRS, interest is capitalized only for qualifying assets, e.g. inventory built as a discrete long-term project, such as ships or real estate, not routinely manufactured goods) |

**Purchase discounts: gross vs. net method**
- **Gross method:** purchases are recorded at the invoice price; discounts taken are recorded when paid (as a reduction of purchases).
- **Net method:** purchases are recorded net of the discount; discounts **not** taken are recorded as **purchase discounts lost**, a financing expense. The net method is theoretically better because it shows the cost of missing discounts.

**Product vs. period costs.** Product costs are attached to inventory and expensed as cost of goods sold when the goods are sold. Period costs are expensed immediately.

## 4.5 Cost flow assumptions (LOS A.2.d)

The physical flow of goods does not have to match the cost flow assumption.

| Method | Idea | Ending inventory reflects | COGS reflects |
|---|---|---|---|
| **Specific identification** | Track the actual cost of each item | Actual costs of items on hand | Actual costs of items sold |
| **FIFO** (first-in, first-out) | The oldest costs are sold first | **Most recent** costs (close to current value) | **Oldest** costs |
| **LIFO** (last-in, first-out) | The newest costs are sold first | **Oldest** costs (can be decades old) | **Most recent** costs (better matching) |
| **Weighted average** (periodic) / **moving average** (perpetual) | All units carry the same average cost | Average cost | Average cost |

- **Specific identification** suits unique, high-value items (cars, jewelry, real estate), but it allows manipulation of income by choosing which items to "sell".
- **Periodic vs. perpetual:** FIFO gives the **same** result under both systems. LIFO and average cost can give different results under periodic and perpetual systems.

> **Example 4.3: Comparing cost flow methods (periodic system)**
> Oasis Home Appliances has the following for one model of air conditioner in 2025:
>
> | Date | Units | Unit cost | Total |
> |---|---|---|---|
> | Beginning inventory | 100 | $10 | $1,000 |
> | March purchase | 200 | $12 | $2,400 |
> | July purchase | 300 | $13 | $3,900 |
> | October purchase | 100 | $15 | $1,500 |
> | **Goods available for sale** | **700** | | **$8,800** |
>
> 550 units were sold at $25 each (sales revenue $13,750). Ending inventory is 150 units.
>
> **FIFO:** ending inventory = the newest 150 units = 100 × 15 + 50 × 13 = **$2,150**. COGS = 8,800 – 2,150 = **$6,650**.
> **LIFO:** ending inventory = the oldest 150 units = 100 × 10 + 50 × 12 = **$1,600**. COGS = 8,800 – 1,600 = **$7,200**.
> **Weighted average:** average cost = 8,800 ÷ 700 = $12.5714. Ending inventory = 150 × 12.5714 = **$1,885.71**. COGS = **$6,914.29**.
>
> | | FIFO | Weighted average | LIFO |
> |---|---|---|---|
> | Ending inventory | 2,150 | 1,885.71 | 1,600 |
> | COGS | 6,650 | 6,914.29 | 7,200 |
> | Gross profit | **7,100** | 6,835.71 | **6,550** |
>
> In a period of **rising prices**, FIFO gives the highest ending inventory and profit; LIFO gives the lowest; weighted average falls between. With a 25% tax rate, LIFO saves (7,100 – 6,550) × 25% = **$137.50** of tax this year.
>
> **LIFO reserve** = FIFO inventory – LIFO inventory = 2,150 – 1,600 = **$550**. Companies using LIFO disclose this reserve so analysts can convert their results to FIFO.

### LIFO in more depth
- **LIFO conformity rule (U.S. tax law):** a company that uses LIFO for tax purposes must also use it for financial reporting.
- **LIFO liquidation:** if a LIFO company sells more units than it buys, old low-cost layers flow into COGS, which **inflates profit** temporarily and increases taxes. Analysts treat this profit as low-quality.
- **IFRS prohibits LIFO.** U.S. companies that use LIFO cannot use it in IFRS statements.

## 4.6 Lower of cost or market and lower of cost or NRV (LOS A.2.e)

Inventory is an asset because it will be sold for more than its cost. If its value falls below cost (damage, obsolescence, falling prices), the inventory must be written down. Under U.S. GAAP (ASC 330, as updated in 2015), the test depends on the cost method:

| Cost method | Test |
|---|---|
| **LIFO** and the **retail inventory method** | **Lower of cost or market (LCM)** |
| All other methods (**FIFO, weighted average**, specific identification) | **Lower of cost or net realizable value (LCNRV)** |

**Net realizable value (NRV)** = estimated selling price in the ordinary course of business – reasonably predictable costs of completion, disposal, and transportation.

**"Market" under LCM** is the **current replacement cost**, but restricted to a range:
- **Ceiling** = NRV
- **Floor** = NRV – normal profit margin

So **market = the middle value** of replacement cost, ceiling, and floor. Then compare market with cost and take the lower.

> **Example 4.4: LCM (LIFO company) and LCNRV (FIFO company)**
> Each unit has a selling price of $60, costs to sell of $8 (NRV = $52), and a normal profit margin of $10 (floor = $42).
>
> | Item | Cost | Replacement cost | Ceiling (NRV) | Floor | Market (middle value) | LCM |
> |---|---|---|---|---|---|---|
> | A | 50 | 44 | 52 | 42 | **44** | **44** |
> | B | 50 | 55 | 52 | 42 | **52** | **50** (cost is lower) |
> | C | 50 | 38 | 52 | 42 | **42** | **42** |
>
> For a **FIFO** company with the same items, compare cost (50) with NRV (52): no write-down is needed for any item.
> If NRV for an item fell to $46, the FIFO company writes it down to **$46**.

**Other rules:**
- The test may be applied to individual items, categories, or total inventory, as long as the approach reflects income most clearly and is applied consistently. Item-by-item is the most conservative.
- **Reversals:** under U.S. GAAP, a write-down creates a **new cost basis**; it **cannot be reversed** if prices recover (except within the same fiscal year for interim reporting). **IFRS (IAS 2)** uses lower of cost and NRV for all inventories and **requires reversal** of write-downs (up to the original cost) when NRV recovers.
- The write-down is normally charged to **cost of goods sold**, or to a separate loss account if material.

### The retail inventory method
Retailers with thousands of items estimate inventory cost using the **cost-to-retail ratio**.

```
Ending inventory at cost = Ending inventory at retail × Cost-to-retail ratio
```

- **Conventional (LCM) retail method:** the ratio includes net **markups** but **excludes net markdowns**. The lower ratio approximates lower of cost or market. U.S. GAAP applies LCM to this method.
- **Average cost retail method:** the ratio includes both markups and markdowns.

> **Example 4.5: Retail method**
>
> | | Cost | Retail |
> |---|---|---|
> | Beginning inventory | 20,000 | 30,000 |
> | Purchases | 70,000 | 110,000 |
> | Net markups | | 10,000 |
> | **Goods available (for the conventional ratio)** | **90,000** | **150,000** |
> | Net markdowns | | (6,000) |
> | Sales | | (120,000) |
> | **Ending inventory at retail** | | **24,000** |
>
> **Conventional (LCM) ratio** = 90,000 ÷ 150,000 = 60% → ending inventory at cost = 24,000 × 60% = **$14,400**.
> **Average cost ratio** = 90,000 ÷ 144,000 = 62.5% → ending inventory at cost = **$15,000**.
> The conventional method gives the lower (more conservative) value.

## 4.7 Effect of inventory methods on income and assets (LOS A.2.f)

| In a period of rising prices and stable or growing inventory | FIFO | LIFO |
|---|---|---|
| Ending inventory (balance sheet) | Higher (closer to current cost) | Lower (old costs) |
| COGS | Lower | Higher (current costs) |
| Gross profit and net income | Higher | Lower |
| Income taxes | Higher | Lower |
| Operating cash flow (after tax) | Lower | **Higher** (less tax paid) |
| Current ratio and working capital | Higher | Lower |
| Inventory turnover | Lower | Higher (small inventory denominator) |
| Matching of current costs with current revenues | Poorer | Better |
| Balance sheet relevance | Better | Poorer |

When prices are **falling**, the effects reverse. When prices move steadily in one direction, weighted average falls between FIFO and LIFO.

## 4.8 Inventory errors (LOS A.2.g)

```
Beginning inventory + Purchases – Ending inventory = COGS
```

An error in **ending** inventory affects COGS and net income in the **same** year in the **opposite** direction for COGS and the **same** direction for net income. Because this year's ending inventory is next year's beginning inventory, the error **reverses (counterbalances)** in the next year. After two years, retained earnings are correct if the error is not corrected.

| Error | Current year COGS | Current year net income | Ending retained earnings (current year) | Next year COGS | Next year net income | Retained earnings after year 2 |
|---|---|---|---|---|---|---|
| Ending inventory **overstated** | Understated | **Overstated** | Overstated | Overstated | Understated | Correct |
| Ending inventory **understated** | Overstated | **Understated** | Understated | Understated | Overstated | Correct |
| Beginning inventory overstated | Overstated | Understated | — | — | — | — |
| Purchases (and AP) understated, with ending inventory correct | Understated | Overstated | Overstated | — | — | — |
| Purchases and ending inventory both understated by the same amount (goods in transit missed) | No effect | No effect | No effect (but AP and inventory are understated) | — | — | — |

> **Example 4.6: Counterbalancing error**
> Desert Sports overstated its 31 December 2025 inventory by $8,000 because some items were counted twice. Ignoring taxes:
> - 2025: COGS understated by $8,000 → net income overstated by $8,000 → retained earnings at year-end overstated by $8,000; current assets overstated.
> - 2026: beginning inventory overstated → COGS overstated by $8,000 → net income understated by $8,000.
> - At 31 December 2026, retained earnings are correct (the two errors cancel), but **both years' net income was wrong**, so trend analysis was distorted. If found in 2026 before closing, the error is corrected as a **prior period adjustment** to opening retained earnings.

## 4.9 Advantages and disadvantages, and choosing a method (LOS A.2.h, A.2.i)

| Method | Advantages | Disadvantages |
|---|---|---|
| **Specific identification** | Matches actual cost with actual revenue; ideal for unique, expensive items | Costly to track; allows profit manipulation by choosing which identical items to sell |
| **FIFO** | Balance sheet close to current cost; usually follows physical flow; hard to manipulate; allowed under IFRS | In inflation, matches old costs with current revenues, showing "paper profits" and higher taxes |
| **LIFO** | Matches current costs with current revenues; lower taxes and higher cash flow in inflation | Balance sheet inventory out of date; LIFO liquidations distort profit; conformity rule; not allowed under IFRS; higher record-keeping cost; possible manipulation by timing year-end purchases |
| **Weighted average** | Simple; smooths price fluctuations; suitable for homogeneous goods (fuel, grain, chemicals); allowed under IFRS | Neither balance sheet nor income statement reflects current costs |

**How to recommend a method (typical exam reasoning):**
- **Unique, high-value items** (luxury cars, custom machinery, real estate) → **specific identification**.
- **Perishable goods or goods with expiry dates** (food, medicine) where physical flow is first-in, first-out, or a company reporting under **IFRS** → **FIFO**.
- **U.S. company, rising prices, stable inventory levels, wanting to minimize taxes and maximize cash flow** → **LIFO** (if it accepts the conformity rule and lower reported profit).
- **Homogeneous goods mixed together** (oil in a tank, grain in a silo) → **weighted average**.
- **Retailer with many low-value items** → **retail inventory method**.
- A company planning to raise capital or meet loan covenants based on profit and current ratio may prefer FIFO, but the choice must be justified and **applied consistently**. Changing methods is a change in accounting principle (see Topic 7 and Part 2).

---

## 4.10 Exam traps

1. **Writing off** a specific receivable under the allowance method does **not** change net receivables or income.
2. **CECL** requires lifetime expected losses from day one; it is not limited to losses that are "probable" or have already occurred.
3. **Factoring with recourse** is not automatically a borrowing; it can be a sale if the ASC 860 conditions are met (with a recourse liability).
4. **FOB shipping point:** goods in transit belong to the **buyer**. **Consigned goods** belong to the **consignor**.
5. **Freight-in** is an inventory cost; **freight-out** is a selling expense.
6. **LCM applies only to LIFO and retail**; all other methods use LCNRV. Market is the **middle** of replacement cost, NRV, and NRV minus normal profit.
7. Write-downs are **not reversed** under U.S. GAAP but **are reversed** under IFRS.
8. An overstated **ending** inventory **overstates** net income this year and **understates** it next year.
9. **IFRS does not allow LIFO.**

---

## Key takeaways
- Receivables are recognized with revenue and reported at net realizable value using an expected credit loss allowance (CECL under U.S. GAAP).
- Factoring is a sale if control is surrendered; with recourse, the seller records a recourse liability; otherwise it is a secured borrowing.
- Inventory includes goods the company owns and all costs to bring them to their present location and condition.
- FIFO, LIFO, weighted average, and specific identification allocate the same total cost differently; in inflation, LIFO lowers profit and taxes, FIFO raises them.
- LIFO and retail use lower of cost or market; other methods use lower of cost or NRV; U.S. GAAP never reverses write-downs.
- Ending inventory errors counterbalance over two years but distort each year's income.
