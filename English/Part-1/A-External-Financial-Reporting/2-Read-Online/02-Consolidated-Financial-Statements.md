# 2. Consolidated Financial Statements (U.S. GAAP)

**Part 1 · Section A · Topic 2**
**LOS covered:** A.1.h, A.1.i, A.1.j, A.1.k

---

## 2.1 What consolidated financial statements are (LOS A.1.h)

When one company (the **parent**) controls another company (the **subsidiary**), the two are separate legal entities but one **economic entity**. **Consolidated financial statements** present the parent and all its subsidiaries **as if they were a single company**.

- The parent's own ("separate") statements show the subsidiary as one line: *Investment in subsidiary*.
- The consolidated statements replace that line with **100% of the subsidiary's individual assets, liabilities, revenues, and expenses**, combined line by line with the parent's.
- Transactions **inside the group** (e.g., the parent selling goods to the subsidiary) are **eliminated**, because a company cannot earn profit or owe money to itself.
- If the parent owns less than 100%, the portion of the subsidiary's equity owned by outsiders is shown as **noncontrolling interest (NCI)** inside equity.

**Why it matters:** without consolidation, a parent could hide debt in subsidiaries, or report "sales" to its own subsidiaries as revenue. Consolidation shows the resources and obligations that the group as a whole controls.

---

## 2.2 When must a company consolidate? The two U.S. GAAP models (LOS A.1.i)

U.S. GAAP (ASC 810) uses two models. You first ask whether the investee is a **variable interest entity (VIE)**. If it is, use the VIE model. If it is not, use the voting interest model.

### Voting interest entity model
A reporting entity consolidates an investee when it holds a **controlling financial interest**, usually **more than 50% of the outstanding voting shares**, directly or indirectly.

Exceptions: control may not exist even with a majority of votes if, for example, the subsidiary is in legal reorganization or bankruptcy, or operates under severe foreign exchange restrictions or government controls that cast doubt on the parent's ability to control it.

### Variable interest entity (VIE) model
A **VIE** is a legal entity in which control is not determined by voting shares. An entity is a VIE if, for example:
- Its **equity at risk is not sufficient** to finance its activities without additional subordinated financial support, **or**
- The equity holders, as a group, **lack the characteristics of a controlling financial interest** (they lack the power to direct the key activities through voting rights, the obligation to absorb expected losses, or the right to receive expected residual returns), **or**
- Voting rights are disproportionate to economic interests, and substantially all activities are conducted on behalf of an investor with disproportionately few votes.

A **variable interest** is a contractual, ownership, or other financial interest whose value changes with the VIE's net assets (e.g., loans to the VIE, guarantees of its debt, equity investments, certain service or lease contracts).

The **primary beneficiary** consolidates the VIE. The primary beneficiary is the party that has **both**:
1. The **power to direct the activities** that most significantly affect the VIE's economic performance, **and**
2. The **obligation to absorb losses** of the VIE, **or the right to receive benefits** from the VIE, that could potentially be significant to the VIE.

> **Example 2.1: VIE**
> Al Noor Retail creates a special-purpose entity (SPE) to own its new warehouse. An outside investor contributes $1 million of equity (2% of the cost), and a bank lends $49 million, with Al Noor guaranteeing the loan. Al Noor leases the warehouse, decides how it is used and maintained, and absorbs any decline in value through its guarantee.
>
> The equity at risk (2%) is clearly insufficient to finance the entity without Al Noor's support, so the SPE is a VIE. Al Noor has the power over the key activities and absorbs potentially significant losses, so **Al Noor is the primary beneficiary and must consolidate** the SPE, even though it owns **no** voting shares. The warehouse and the $49 million loan appear on Al Noor's consolidated balance sheet.

The VIE model exists because entities like Enron used SPEs to keep debt off their balance sheets while owning little or no voting equity.

### Summary decision flow
```
Is the investee a VIE?
├── Yes → Is the reporting entity the primary beneficiary (power + losses/benefits)?
│          ├── Yes → Consolidate
│          └── No  → Do not consolidate (account for the interest under other GAAP)
└── No  → Voting interest model: does the reporting entity hold > 50% of the votes (controlling financial interest)?
           ├── Yes → Consolidate
           └── No  → Significant influence (usually 20%–50%)? → Equity method
                     Otherwise → Fair value (or measurement alternative) for equity securities
```

**IFRS comparison (background):** IFRS 10 uses a **single control model** for all entities: an investor controls an investee when it has (1) power over the investee, (2) exposure or rights to variable returns, and (3) the ability to use its power to affect those returns. IFRS can find control with less than 50% of the votes (*de facto control*), for example when the remaining shares are widely dispersed.

---

## 2.3 Full consolidation, proportionate consolidation, and the equity method (LOS A.1.j)

These are three ways of reporting an interest in another entity. They give the **same net income attributable to the investor** and the **same equity attributable to the investor**, but very different line items.

The LOS calls the third type **equity consolidation**; it is the **equity method** (sometimes called one-line consolidation).

| | Full consolidation | Proportionate consolidation | Equity method |
|---|---|---|---|
| Used for (U.S. GAAP) | Subsidiaries (control) | Limited cases: undivided interests in certain industries (e.g., oil and gas, construction) | Investments with significant influence (generally 20%–50% of votes) and corporate joint ventures |
| What is included in the investor's statements | **100%** of the subsidiary's assets, liabilities, revenues, and expenses | The investor's **percentage share** of each asset, liability, revenue, and expense | A **single line** on the balance sheet (*Investment in X*) and a single line in the income statement (*Equity in earnings of X*) |
| Outside owners' share | Shown as **noncontrolling interest** in equity and in net income | Not shown (only the investor's share is included) | Not shown |
| Effect on ratios | Shows the full size and debt of the group | Shows a share of the investee's debt | Hides the investee's debt and revenue ("one-line consolidation") |

**IFRS note:** IFRS 11 classifies joint arrangements as **joint operations** (each party recognizes its share of assets, liabilities, revenue, and expenses, similar to proportionate consolidation) or **joint ventures** (equity method required; proportionate consolidation is not allowed).

### Full consolidation and noncontrolling interest
When the parent owns less than 100%, the consolidated statements still include 100% of the subsidiary's assets and liabilities. The outsiders' share is reported as follows:
- **Balance sheet:** NCI is a separate component of **equity**, not a liability and not "mezzanine" (except in special redemption cases).
- **Income statement:** consolidated net income is split between **net income attributable to the parent** and **net income attributable to NCI**.

### Acquisition accounting and goodwill (background for consolidation)
At the acquisition date, under the acquisition method (ASC 805):
1. Identifiable assets acquired and liabilities assumed are measured at **fair value**.
2. NCI is measured at **fair value** under U.S. GAAP (IFRS allows a choice: fair value or the proportionate share of identifiable net assets).
3. **Goodwill** = consideration transferred + fair value of NCI + fair value of any previously held interest – fair value of identifiable net assets.
4. If the result is negative, it is a **bargain purchase gain**, recognized in income after reassessing all values.

> **Example 2.2: Goodwill and NCI**
> On 1 January 2025, Gulf Holdings pays $640,000 cash for 80% of Sahara Trading. On that date:
> - Sahara's book value of net assets is $700,000 (common stock $300,000 + retained earnings $400,000).
> - Sahara's land has a fair value $50,000 above its book value, so identifiable net assets at fair value are $750,000.
> - The fair value of the 20% NCI is $160,000.
>
> Goodwill = 640,000 + 160,000 – 750,000 = **$50,000**.
>
> **Consolidation entries at the acquisition date (worksheet only):**
>
> | Account | Debit | Credit |
> |---|---|---|
> | Common stock (Sahara) | 300,000 | |
> | Retained earnings (Sahara) | 400,000 | |
> | Land | 50,000 | |
> | Goodwill | 50,000 | |
> | Investment in Sahara (Gulf's books) | | 640,000 |
> | Noncontrolling interest | | 160,000 |
>
> Notice that Sahara's equity disappears completely. Consolidated equity = Gulf's equity + NCI. Only the **parent's** share capital and retained earnings remain (at the acquisition date).

### The equity method in detail
Significant influence is presumed at **20% to 50%** of the voting shares, but it depends on facts: board representation, participation in policy-making, material intercompany transactions, interchange of managers, or technological dependence. A 15% holder with two board seats may have significant influence; a 25% holder that is ignored by a majority owner may not.

**Basic mechanics:**
```
Investment, opening
+ Investor's share of investee's net income (– share of net loss)
– Dividends received from the investee (they reduce the investment, not income)
± Amortization of any excess of cost over book value attributable to depreciable assets
– Investor's share of unrealized intercompany profit
= Investment, closing
```

> **Example 2.3: Equity method**
> Red Sea Cement buys 30% of Coastal Blocks for $300,000 on 1 January 2025 (equal to 30% of Coastal's book value, so there is no excess to amortize). In 2025, Coastal reports net income of $100,000 and pays dividends of $40,000.
>
> - Equity in earnings recognized in Red Sea's income statement: 30% × 100,000 = **$30,000**.
> - Dividends received: 30% × 40,000 = $12,000. This is a **return of investment**: Dr Cash 12,000, Cr Investment 12,000. It is **not** income.
> - Investment balance at 31 December 2025: 300,000 + 30,000 – 12,000 = **$318,000**.
>
> In the cash flow statement (indirect method), Red Sea subtracts $18,000 (equity income of 30,000 minus dividends received of 12,000) from net income, because only the $12,000 was received in cash.

**If the investor paid more than book value:** the excess is attributed to specific assets at fair value (e.g., undervalued equipment), and the remainder is implicit goodwill. The portion related to depreciable assets is amortized over their remaining lives, reducing equity income. Implicit goodwill is not amortized (for public companies) and is not tested separately; the investment as a whole is tested for impairment (other-than-temporary decline in value).

**Losses beyond zero:** the investor stops applying the equity method when the investment reaches zero, unless it has guaranteed the investee's obligations or committed to provide further support.

---

## 2.4 Intercompany balances and transactions to eliminate (LOS A.1.k)

The consolidated statements must show only transactions with **outsiders**. Everything that happens inside the group is eliminated on the consolidation worksheet (never in the books of the individual companies).

| Intercompany item | Elimination |
|---|---|
| Parent's investment in the subsidiary vs. subsidiary's equity | Eliminate the investment account against the subsidiary's equity at acquisition; recognize fair value adjustments, goodwill, and NCI |
| Intercompany receivables and payables (including loans and accrued interest) | Eliminate both balances (Dr Payable, Cr Receivable) |
| Intercompany sales and purchases | Eliminate the full amount of intercompany revenue and the related cost of sales (Dr Sales, Cr Cost of goods sold) |
| Unrealized profit in ending inventory | Remove the profit on goods still held by the buying company at year-end (Dr Cost of goods sold, Cr Inventory) |
| Unrealized profit on transfers of PP&E | Remove the gain and restore the asset to its original carrying amount; adjust excess depreciation in later years |
| Intercompany interest income and expense | Eliminate both |
| Intercompany dividends | Eliminate the parent's dividend income against the subsidiary's dividends declared |
| Intercompany management fees, rent, and royalties | Eliminate both the income and the expense |
| Intercompany bond holdings | Eliminate the investment against the bonds payable; any difference is a gain or loss on constructive retirement |

### Downstream vs. upstream sales
- **Downstream:** the parent sells to the subsidiary. The unrealized profit belongs entirely to the parent's shareholders.
- **Upstream:** the subsidiary sells to the parent. The unrealized profit sits in the subsidiary's income, so the elimination is **shared between the parent and the NCI** in proportion to ownership.

> **Example 2.4: Unrealized profit in inventory (upstream)**
> Continuing Example 2.2, during 2025 Sahara (80%-owned) sells goods to Gulf for $100,000. Sahara's cost was $70,000. At 31 December 2025, Gulf still holds 40% of these goods in inventory.
>
> **Entry 1: eliminate the intercompany sale**
> Dr Sales 100,000 / Cr Cost of goods sold 100,000
>
> **Entry 2: eliminate the unrealized profit in ending inventory**
> Unrealized profit = (100,000 – 70,000) × 40% = **$12,000**
> Dr Cost of goods sold 12,000 / Cr Inventory 12,000
>
> **Effect on NCI:** the sale was upstream, so the reduction in profit is shared. Net income attributable to NCI falls by 20% × 12,000 = **$2,400**; net income attributable to Gulf's shareholders falls by $9,600.
>
> **Why:** from the group's point of view, the goods that were resold to outsiders (60%) generated real profit. The goods still in Gulf's warehouse have only moved between two rooms of the same company, so no profit has been earned on them yet. That $12,000 will be recognized in the year Gulf sells the goods to an outside customer.
>
> **Check on consolidated amounts:** consolidated inventory shows the goods at the group's original cost: 40% × 70,000 = $28,000, not Gulf's purchase price of $40,000.

> **Example 2.5: Downstream sale to an equity-method investee**
> Red Sea Cement (30% owner of Coastal Blocks) sells materials costing $60,000 to Coastal for $80,000. Half remain in Coastal's inventory at year-end.
> Red Sea eliminates its share of the unrealized profit: (80,000 – 60,000) × 50% × 30% = **$3,000**, reducing equity income (and the investment). Under the equity method, only the **investor's share** is eliminated, because the investee is not consolidated.

### Intercompany receivables and dividends
> **Example 2.6**
> At year-end, Gulf owes Sahara $25,000 for the purchases above. Sahara declared dividends of $50,000 during the year (Gulf received 80% = $40,000, NCI received $10,000).
> - Dr Accounts payable 25,000 / Cr Accounts receivable 25,000.
> - Dr Dividend income (Gulf) 40,000 / Dr NCI 10,000 / Cr Dividends declared (Sahara) 50,000. The dividends paid to NCI are a real outflow to outsiders and reduce NCI; the dividends to Gulf are internal.

---

## 2.5 Exam traps

1. **Consolidated statements include 100% of the subsidiary's assets and liabilities**, even at 60% ownership. Only NCI reflects the outsiders' share.
2. **NCI is part of equity** under both U.S. GAAP and IFRS.
3. **Dividends from an equity-method investee reduce the investment.** They are not income.
4. **The entire intercompany sale is eliminated**, not only the profit part. The profit elimination applies only to goods still held at year-end.
5. **Upstream profit eliminations affect NCI**; downstream eliminations do not.
6. **A VIE is consolidated by the primary beneficiary**, which may own no voting shares at all.
7. **Ownership percentage alone is not decisive.** Significant influence and control depend on facts and circumstances.
8. **Eliminations are made on the worksheet**, not in the separate books of the parent or the subsidiary.

---

## Key takeaways
- Consolidated statements present the parent and subsidiaries as one economic entity.
- U.S. GAAP has two models: the voting interest model (> 50% of votes) and the VIE model (the primary beneficiary, with power and significant economic exposure, consolidates).
- Full consolidation brings in 100% of the subsidiary's line items with NCI; proportionate consolidation brings in a percentage share of each line item; the equity method brings in one line.
- All intercompany balances and transactions are eliminated, including unrealized profit on intragroup transfers of inventory and fixed assets.
