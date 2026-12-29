# 1. Cost-Volume-Profit Analysis: Fundamentals

**Part 2 · Section C · Topic 1**
**LOS covered:** C.1.a to C.1.e

Running example for Topics 1 and 2: **Asir Furniture** makes office chairs. Selling price $250 per chair; variable cost $150 per chair; fixed costs $400,000 per year.

---

## 1.1 What CVP analysis is

**Cost-volume-profit (CVP) analysis** studies how **operating income** changes when **selling price, variable cost, fixed cost, volume, and sales mix** change. Managers use it to:
- find the **breakeven point** and the volume needed for a **target profit** (Topic 2);
- test "what if" questions: a price cut, a new machine, a wage increase, a new product;
- understand the company's **risk** (how far sales can fall before losses start; operating leverage).

### The basic CVP equation
```
Operating income = Sales – Variable costs – Fixed costs
                 = (P × Q) – (V × Q) – F
                 = (P – V) × Q – F
```
where P = selling price per unit, V = variable cost per unit, Q = units sold, F = total fixed costs.

### Assumptions of CVP analysis
1. Costs can be separated into **fixed** and **variable** components.
2. Total revenue and total costs are **linear** within the **relevant range** (constant price per unit, constant variable cost per unit, constant total fixed costs).
3. The **sales mix** is constant (for multiple products).
4. **Units produced = units sold** (no change in inventory), so absorption and variable costing give the same income.
5. Volume is the only driver of cost and revenue (other drivers such as batches or setups are ignored).
6. The analysis covers a single period and the time value of money is ignored.

When these assumptions do not hold (e.g., volume discounts, overtime premiums, step costs), the analysis must be adjusted or performed for each segment of the relevant range.

## 1.2 Effects of changes in price, variable cost, fixed cost, and volume (LOS C.1.a)

| Change (others constant) | Contribution margin per unit | Breakeven point | Operating income |
|---|---|---|---|
| **Selling price ↑** | ↑ | ↓ | ↑ (if volume holds) |
| **Selling price ↓** | ↓ | ↑ | ↓ (unless volume rises enough) |
| **Variable cost per unit ↑** | ↓ | ↑ | ↓ |
| **Variable cost per unit ↓** | ↑ | ↓ | ↑ |
| **Total fixed costs ↑** | No change | ↑ | ↓ |
| **Total fixed costs ↓** | No change | ↓ | ↑ |
| **Volume ↑** | No change | No change | ↑ by CM per unit × extra units |

**Key point:** a change in **fixed costs** does not change the contribution margin per unit, but it changes the breakeven point and operating income dollar for dollar. A change in **price or variable cost** changes the contribution margin per unit, which affects every unit sold.

> **Example 1.1: Effect of changes on Asir Furniture (7,000 chairs)**
> Base: operating income = (250 – 150) × 7,000 – 400,000 = **$300,000**
>
> | Scenario | Calculation | Operating income | Change |
> |---|---|---|---|
> | Price –10% (to $225) | (225 – 150) × 7,000 – 400,000 | 125,000 | –175,000 |
> | Variable cost +10% (to $165) | (250 – 165) × 7,000 – 400,000 | 195,000 | –105,000 |
> | Fixed costs +$50,000 | 100 × 7,000 – 450,000 | 250,000 | –50,000 |
> | Volume +10% (7,700 chairs) | 100 × 7,700 – 400,000 | 370,000 | +70,000 |
>
> A 10% price cut has the largest effect because it reduces the CM on every unit: to keep income at $300,000 after the price cut, Asir would need to sell (400,000 + 300,000) ÷ 75 = 9,333.3, or 9,334 chairs, a 33% increase in volume.

## 1.3 Operating income at different levels of activity (LOS C.1.b)

Because fixed costs stay the same within the relevant range, operating income changes by the **contribution margin per unit** for each unit sold above or below a given level.

> **Example 1.2: Income statement at three volumes (contribution format)**
>
> | | 3,000 chairs | 5,000 chairs | 7,000 chairs |
> |---|---|---|---|
> | Sales ($250) | 750,000 | 1,250,000 | 1,750,000 |
> | Variable costs ($150) | (450,000) | (750,000) | (1,050,000) |
> | **Contribution margin** | 300,000 | 500,000 | 700,000 |
> | Fixed costs | (400,000) | (400,000) | (400,000) |
> | **Operating income** | **(100,000)** | **100,000** | **300,000** |
>
> Each 2,000-chair increase adds 2,000 × $100 = $200,000 of income. Fixed cost **per unit** falls as volume rises ($133.33, $80.00, $57.14), which is why unit fixed costs must not be treated as variable in decisions.

**The contribution income statement** (sales – variable costs = contribution margin – fixed costs = operating income) is the natural format for CVP analysis. The traditional (absorption) income statement, which subtracts cost of goods sold including fixed manufacturing overhead, does not show cost behavior and cannot be used directly for CVP.

**CVP graph:** total revenue line (slope = P) and total cost line (intercept = F, slope = V) intersect at the breakeven point; the vertical distance between them is operating income (above breakeven) or loss (below). A **profit-volume (P/V) graph** plots operating income against volume: it starts at –F at zero volume, crosses zero at breakeven, and has a slope equal to the CM per unit.

## 1.4 Fixed and variable costs (LOS C.1.c)

| | Variable costs | Fixed costs |
|---|---|---|
| **Total** | Change in proportion to activity | Stay constant within the relevant range |
| **Per unit** | Constant | Fall as activity rises |
| **Examples** | Direct materials, direct labor (if paid per unit or flexibly scheduled), sales commissions, packaging, shipping per unit, credit card fees | Rent, straight-line depreciation, salaries of supervisors and managers, insurance, property taxes, advertising budgets |

Other cost patterns:
- **Mixed (semivariable) costs** contain fixed and variable parts (e.g., electricity: a fixed monthly charge plus a rate per kWh; a salesperson's base salary plus commission). They must be split for CVP analysis, using account analysis, the **high-low method**, or **regression analysis** (Part 1, Section B).
- **Step costs** are fixed over a range of activity and then jump (e.g., one supervisor per 2,000 units). Within a narrow range they are treated as fixed; over wide ranges, the analysis must recognize the steps.
- **Committed fixed costs** (depreciation, long-term leases) cannot be changed quickly; **discretionary fixed costs** (advertising, training, research) are set each period by management decisions.

> **Example 1.3: Splitting a mixed cost (high-low method)**
> Asir's factory maintenance cost was $58,000 in a month with 2,000 machine hours and $82,000 in a month with 5,000 machine hours.
> - Variable cost per machine hour = (82,000 – 58,000) ÷ (5,000 – 2,000) = **$8.00**
> - Fixed cost per month = 82,000 – 8 × 5,000 = **$42,000**
> - Cost formula: maintenance = $42,000 + $8 × machine hours.
> The high-low method uses only two points; regression uses all observations and is generally more reliable.

**Relevant range:** the range of activity within which the cost behavior assumptions hold. Outside it, fixed costs may change (a second shift, a new plant) and variable cost per unit may change (volume discounts on materials, overtime premiums).

## 1.5 The time frame and cost behavior (LOS C.1.d)

Whether a cost is fixed or variable depends on the **time frame** of the decision:
- In the **very short run** (e.g., a decision for next week), most costs are fixed: staff are already scheduled, materials already bought, capacity cannot change.
- In the **short run** (within a year), costs such as direct materials, hourly labor, and supplies vary with volume; capacity costs (plant, equipment, salaried staff) are fixed.
- In the **long run**, **all costs are variable**: the company can change its capacity, build or close plants, hire or reduce salaried staff, and renegotiate contracts.

**Implications:**
- The longer the time horizon, the larger the share of costs that are variable and the smaller the share that is fixed; a long-term decision (e.g., whether to keep a product line for years) should consider capacity costs that are avoidable over that period.
- Labor may be fixed in the short run (salaried or guaranteed hours, labor laws) even though it is often treated as variable.
- CVP results for a short horizon cannot be extrapolated to long horizons without reconsidering cost behavior.

> **Example 1.4: Time frame**
> Asir's production supervisors earn fixed salaries totaling $120,000 a year. For a decision about an extra order next month, these salaries are **fixed** (they will be paid anyway). For a decision about whether to close the chair line in two years, they are **variable (avoidable)**, because the supervisors could be reassigned or let go.

## 1.6 Contribution margin (LOS C.1.e)

**Contribution margin (CM)** is the amount each unit (or each dollar of sales) contributes to covering fixed costs and then to profit.

```
CM per unit = Selling price per unit – Variable cost per unit
Total CM = CM per unit × Units sold = Sales – Total variable costs
CM ratio = CM per unit ÷ Selling price = Total CM ÷ Sales
Variable cost ratio = 1 – CM ratio
```

> **Example 1.5: Contribution margin of Asir Furniture**
> - CM per unit = 250 – 150 = **$100**
> - CM ratio = 100 ÷ 250 = **40%** (variable cost ratio 60%)
> - At 7,000 chairs: total CM = 7,000 × 100 = **$700,000**; or $1,750,000 × 40% = $700,000
> - Each additional $1 of sales increases operating income by $0.40 (as long as fixed costs do not change).
> - If sales rise by $100,000, operating income rises by $40,000.

**Uses of the contribution margin:**
- Quick estimate of the effect of volume changes on income (ΔOI = CM per unit × ΔQ, or CM ratio × ΔSales).
- Breakeven and target profit calculations (Topic 2).
- Ranking products when there are no constraints (higher CM per unit) and, when a resource is scarce, **CM per unit of the constrained resource** (Topic 4).
- Evaluating promotions and pricing decisions.

**Contribution margin vs. gross margin:** gross margin = sales – cost of goods sold (which includes fixed manufacturing overhead under absorption costing, and excludes variable selling costs). Contribution margin = sales – **all** variable costs (manufacturing and nonmanufacturing). Only the contribution margin is suitable for CVP analysis.

---

## 1.7 Exam traps

1. CVP assumes **linear** revenue and costs within the **relevant range** and **constant sales mix**.
2. A change in **fixed costs** does not change CM per unit; it changes breakeven and income.
3. Income changes by **CM per unit × change in units** (not by price × change in units).
4. Fixed cost **per unit** falls as volume rises; never treat it as a variable cost.
5. Use the **contribution format**, not the absorption income statement, for CVP.
6. In the **long run**, all costs are variable.
7. CM ratio = CM ÷ sales; variable cost ratio = 1 – CM ratio.
8. **Gross margin ≠ contribution margin.**

---

## Key takeaways
- CVP analysis links price, variable cost, fixed cost, volume, and mix to operating income: OI = (P – V) × Q – F.
- Its assumptions (linearity, relevant range, constant mix, no inventory change) limit its use.
- Price and variable cost changes affect the CM on every unit; fixed cost changes affect income dollar for dollar.
- Cost behavior depends on the relevant range and the time frame; mixed costs must be separated.
- The contribution margin and CM ratio are the core tools for estimating the profit effect of volume changes.
