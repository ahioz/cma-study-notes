# 2. Breakeven, Target Profit, Sales Mix, and Sensitivity Analysis

**Part 2 · Section C · Topic 2**
**LOS covered:** C.1.f to C.1.l

Running example (from Topic 1): **Asir Furniture**: chair price $250, variable cost $150, CM $100 (CM ratio 40%), fixed costs $400,000.

---

## 2.1 Breakeven point (LOS C.1.f)

The **breakeven point** is the volume at which total revenue equals total costs, so operating income is zero (total CM = fixed costs).

```
Breakeven units = Fixed costs ÷ CM per unit
Breakeven sales dollars = Fixed costs ÷ CM ratio
```

> **Example 2.1: Breakeven for Asir Furniture**
> - Breakeven units = 400,000 ÷ 100 = **4,000 chairs**
> - Breakeven sales = 400,000 ÷ 0.40 = **$1,000,000** (= 4,000 × $250)
>
> Check: sales 1,000,000 – variable costs 600,000 – fixed costs 400,000 = 0.

**Rounding:** if the result is not a whole number, round **up** to the next whole unit to reach breakeven (e.g., 4,705.9 → 4,706 units).

## 2.2 Target operating income and target net income (LOS C.1.f)

### Target operating income (before tax)
```
Units required = (Fixed costs + Target operating income) ÷ CM per unit
Sales required = (Fixed costs + Target operating income) ÷ CM ratio
```

> **Example 2.2: Target operating income**
> Asir wants operating income of $200,000.
> Units = (400,000 + 200,000) ÷ 100 = **6,000 chairs**; sales = 600,000 ÷ 0.40 = **$1,500,000**.

### Target operating income as a percentage of sales
If the target is a percentage of sales (e.g., 15% of sales), treat it as an additional variable cost per unit:
```
Units required = Fixed costs ÷ (CM per unit – Target % × Price)
```

> Target OI = 15% of sales: CM per unit after the target = 100 – 0.15 × 250 = 62.50 → units = 400,000 ÷ 62.50 = **6,400 chairs** (sales $1,600,000; OI = $240,000 = 15% × 1,600,000).

### Target net income (after tax) (LOS C.1.l)
Income taxes do **not** change the breakeven point (no income, no tax), but they do change the volume needed for a target **net** income. Convert the target net income to pre-tax operating income first:
```
Target operating income = Target net income ÷ (1 – tax rate)
Units required = [Fixed costs + Target net income ÷ (1 – t)] ÷ CM per unit
```

> **Example 2.3: Target net income**
> Asir wants net income of $180,000; the tax rate is 25%.
> Required operating income = 180,000 ÷ 0.75 = $240,000
> Units = (400,000 + 240,000) ÷ 100 = **6,400 chairs**
> Check: OI 240,000 – tax 60,000 = NI 180,000.
>
> At 7,000 chairs: OI = $300,000; NI = 300,000 × 0.75 = **$225,000**.

**Exam trap:** do not add the target **net** income directly to fixed costs; gross it up for taxes first. Taxes also reduce the effect of each additional unit on net income: each chair adds $100 × (1 – 0.25) = $75 to net income.

## 2.3 Multiple products and sales mix (LOS C.1.g, C.1.h)

**Sales mix** is the relative proportion of each product in total sales (in units or in dollars). With several products, CVP analysis uses a **weighted average contribution margin**, which depends on the mix.

### Method 1: composite unit (bundle) approach (mix in units)
```
Composite CM = Σ (Units of each product in the bundle × CM per unit)
Breakeven bundles = Fixed costs ÷ Composite CM
```
### Method 2: weighted average CM ratio (mix in sales dollars)
```
Weighted CM ratio = Total CM ÷ Total sales (at the planned mix)
Breakeven sales dollars = Fixed costs ÷ Weighted CM ratio
```

> **Example 2.4: Asir adds a desk**
> Asir adds an office desk: price $600, variable cost $330, CM $270 (CM ratio 45%). Total fixed costs rise to $570,000. The expected mix is **3 chairs : 1 desk**.
>
> | | Chair | Desk | Bundle (3 chairs + 1 desk) |
> |---|---|---|---|
> | Sales | 3 × 250 = 750 | 600 | 1,350 |
> | CM | 3 × 100 = 300 | 270 | 570 |
>
> - Breakeven bundles = 570,000 ÷ 570 = **1,000 bundles** → **3,000 chairs and 1,000 desks**
> - Weighted CM ratio = 570 ÷ 1,350 = 42.22% → breakeven sales = 570,000 ÷ 0.4222 = **$1,350,000**
> - Weighted average CM per unit = 570 ÷ 4 units = $142.50 → breakeven = 4,000 units in total, split 3:1.
>
> At planned sales of 3,600 chairs and 1,200 desks: OI = 3,600 × 100 + 1,200 × 270 – 570,000 = **$114,000**.

### Why there is no unique breakeven point with multiple products (LOS C.1.h)
The breakeven point holds **only for the assumed sales mix**. If the mix shifts toward products with a higher CM, breakeven falls; if it shifts toward lower-CM products, breakeven rises. There are many combinations of products that produce zero income.

> **Example 2.5: Mix shift**
> If the mix becomes **1 chair : 1 desk**, the bundle CM = 100 + 270 = $370 and bundle sales = $850 (CM ratio 43.5%).
> Breakeven = 570,000 ÷ 370 = 1,540.5 → **1,541 bundles** (1,541 chairs and 1,541 desks), breakeven sales ≈ **$1,309,459**.
> The breakeven sales figure is lower than at the 3:1 mix ($1,350,000) because the mix now contains more of the higher-CM-ratio desk. Total sales can therefore rise while income falls (or the reverse) if the mix moves toward lower-margin products.

**Practical points:** managers should push sales of products with higher CM (per unit, or per unit of the constrained resource; Topic 4), and sales commissions based on revenue rather than CM can encourage the wrong mix.

## 2.4 Margin of safety (LOS C.1.i)

The **margin of safety** is how far sales can fall before the company reaches breakeven: a measure of operating risk.
```
Margin of safety (units) = Actual or planned units – Breakeven units
Margin of safety ($) = Actual or planned sales – Breakeven sales
Margin of safety ratio = Margin of safety ÷ Actual or planned sales
```

> **Example 2.6: Margin of safety at 7,000 chairs**
> - Margin of safety = 7,000 – 4,000 = **3,000 chairs** = **$750,000**
> - Margin of safety ratio = 3,000 ÷ 7,000 = **42.9%**: sales can fall 42.9% before losses begin.

### Link to operating leverage
**Degree of operating leverage (DOL)** = Contribution margin ÷ Operating income (Section A, Topic 2).
At 7,000 chairs: DOL = 700,000 ÷ 300,000 = **2.33** → a 10% increase in sales raises operating income by 23.3% (to $370,000, as in Topic 1).
**DOL = 1 ÷ Margin of safety ratio** (1 ÷ 0.4286 = 2.33). A low margin of safety means high operating leverage and high risk.

## 2.5 Sensitivity analysis (LOS C.1.j)

**Sensitivity analysis** examines how the results (breakeven, operating income) change when one input changes, to identify the variables that matter most and the risk of the plan. **Scenario analysis** changes several inputs together (best case, worst case, most likely).

> **Example 2.7: Sensitivity of breakeven to each input (one change at a time)**
>
> | Change | New CM per unit | New fixed costs | Breakeven chairs | Change in breakeven |
> |---|---|---|---|---|
> | Base | 100 | 400,000 | 4,000 | — |
> | Price –10% ($225) | 75 | 400,000 | 5,334 | +33% |
> | Variable cost +10% ($165) | 85 | 400,000 | 4,706 | +18% |
> | Fixed costs +$50,000 | 100 | 450,000 | 4,500 | +12.5% |
>
> Breakeven is most sensitive to price. Managers should be cautious about discounting and should monitor price and material costs closely.

**Cost structure choice (operating leverage):** companies can trade variable costs for fixed costs (e.g., automation).

> **Example 2.8: Automation decision**
> Asir can automate: fixed costs would rise to $600,000 and variable cost would fall to $110 (CM $140).
> - Breakeven: current 4,000 chairs; automated 600,000 ÷ 140 = 4,285.7 → **4,286 chairs**
> - **Indifference point** (same OI): 100Q – 400,000 = 140Q – 600,000 → Q = 200,000 ÷ 40 = **5,000 chairs**
> - At 7,000 chairs: current OI $300,000; automated OI = 140 × 7,000 – 600,000 = **$380,000**; DOL rises from 2.33 to 2.58.
>
> Above 5,000 chairs, automation earns more; below it, the current structure is better. If expected demand is above 5,000 chairs (as at the planned 7,000), automation raises expected profit, but it always raises risk (higher breakeven and DOL). If demand may fall below 5,000, the current cost structure is safer.

Other uses of sensitivity analysis: spreadsheet "what-if" tables, **expected value** analysis when probabilities of different volumes are known, and **probabilistic** estimates of reaching breakeven.

## 2.6 Recommending a course of action using CVP (LOS C.1.k)

A CVP-based recommendation should:
1. **Compute** the effect of each alternative on operating (or net) income, breakeven, and margin of safety.
2. **Compare** the incremental CM with incremental fixed costs: a promotion is worthwhile if the extra CM exceeds its cost.
3. **Consider risk**: higher breakeven and DOL mean higher risk.
4. **Check the assumptions**: relevant range, capacity, constant mix, linearity.
5. **Add qualitative factors**: customer reactions, competitors' responses, quality, employee morale, long-term strategy.

> **Example 2.9: Price cut with advertising**
> Marketing proposes cutting the price to $240 and spending an extra $50,000 on advertising, expecting sales to rise from 7,000 to 8,000 chairs.
> New OI = (240 – 150) × 8,000 – 450,000 = **$270,000**, compared with $300,000 now.
> **Recommendation:** reject the proposal: income falls by $30,000 and breakeven rises to 450,000 ÷ 90 = 5,000 chairs. The proposal would break even with the current plan only if sales reached (450,000 + 300,000) ÷ 90 = 8,334 chairs. Before deciding, management should test how reliable the sales forecast is.

## 2.7 Income taxes in CVP analysis (LOS C.1.l)

- Breakeven is **unaffected** by income taxes.
- Target net income must be converted to pre-tax income: **OI = NI ÷ (1 – t)**.
- Each unit's effect on net income = CM per unit × (1 – t).
- A change in tax rate changes the volume required for a target net income, not the breakeven point.

> At a tax rate of 30% instead of 25%, the volume for $180,000 net income becomes (400,000 + 180,000 ÷ 0.70) ÷ 100 = 6,571.4 → **6,572 chairs**.

---

## 2.8 Exam traps

1. Breakeven units = F ÷ CM per unit; breakeven dollars = F ÷ CM ratio.
2. **Round up** breakeven and target units to whole units.
3. Gross up target net income: NI ÷ (1 – t). Taxes do not affect breakeven.
4. A target expressed as a **% of sales** reduces the CM per unit used in the formula.
5. Multiproduct breakeven depends on the **sales mix**; a shift to higher-CM products lowers breakeven.
6. Margin of safety ratio = (sales – breakeven sales) ÷ sales; DOL = 1 ÷ MOS ratio.
7. Indifference point between cost structures: set the two OI equations equal.
8. Sensitivity: price changes usually have the largest effect because they change CM on every unit.

---

## Key takeaways
- Breakeven and target profit formulas divide fixed costs (plus target profit) by the CM per unit or CM ratio.
- Taxes affect target net income calculations but not the breakeven point.
- Multiproduct CVP uses a weighted average CM based on a constant sales mix; there is no unique breakeven point.
- The margin of safety and DOL measure operating risk.
- Sensitivity and scenario analysis show which inputs matter most and help evaluate cost structure choices.
- Recommendations combine CVP calculations with risk assessment and qualitative factors.
