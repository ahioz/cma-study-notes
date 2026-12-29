# 4. Budget Methodologies

**Part 1 · Section B · Topic 4**
**LOS covered:** B.4.a, B.4.b, B.4.c, B.4.d, B.4.e, B.4.f, B.4.g

For each budget system (annual/master, project, activity-based, zero-based, continuous/rolling, and flexible), the LOS require you to know its purpose and time frame, its components, how it is developed, its benefits and limitations, when to recommend it, how to prepare it, and how to calculate the impact of incremental changes. This topic covers each system in turn, then compares them.

---

## 4.1 The annual (master) budget

### Purpose, use, and time frame
The **master budget** is the comprehensive, coordinated plan for the whole organization for **one fiscal year**, usually broken down into quarters and months. It is the financial expression of the first year of the strategic plan and the main tool for planning, coordination, and control.

### Components and how they interrelate
```
                          SALES BUDGET (starting point)
                                   │
          ┌────────────────────────┼────────────────────────────┐
          ▼                        ▼                            ▼
   Production budget        Selling & administrative     (Ending finished goods
          │                 expense budget                inventory budget)
   ┌──────┼──────────────┐
   ▼      ▼              ▼
 Direct  Direct      Manufacturing
materials labor      overhead budget
budget   budget
   └──────┴──────┬───────┘
                 ▼
     Cost of goods sold budget
                 ▼
   Budgeted (pro forma) income statement   ← OPERATING BUDGET
                 │
   Capital expenditure budget ──┐
                 ▼              ▼
             CASH BUDGET   ←  FINANCIAL BUDGET
                 ▼
   Budgeted balance sheet and budgeted statement of cash flows
```

- **Operating budget:** the budgets that lead to the budgeted income statement (sales, production, direct materials, direct labor, overhead, ending inventory, cost of goods sold, and selling and administrative expenses).
- **Financial budget:** the capital expenditure budget, the cash budget, the budgeted balance sheet, and the budgeted statement of cash flows.

Topic 5 shows how to prepare each schedule with a full worked example.

### How it is developed
1. Top management sets strategic goals and key assumptions.
2. The **sales forecast** is prepared first, because almost every other budget depends on it.
3. Each department prepares its budgets, usually with participation of responsible managers.
4. The budget committee reviews, coordinates, and negotiates.
5. The finance team assembles the operating and financial budgets.
6. The board approves the final master budget.

### Benefits and limitations

| Benefits | Limitations |
|---|---|
| Comprehensive: covers all areas and links them | Time-consuming and costly to prepare |
| Forces planning and coordination | Static: based on one level of activity; becomes outdated if conditions change |
| Provides a benchmark for control | Can encourage incremental thinking and budgetary slack |
| Communicates goals | One-year horizon may encourage short-term behavior |

---

## 4.2 Project budget

### Purpose, use, and time frame
A **project budget** plans the costs (and sometimes revenues) of a **specific project** with a defined beginning and end: building a factory, implementing an ERP system, developing a new product, organizing a major event. Its time frame is the **life of the project**, which may be shorter or longer than one year and need not match the fiscal year.

### Components
- **Work breakdown structure (WBS):** the project is broken into phases, tasks, and activities.
- **Costs by task:** labor (internal and contractors), materials, equipment, overhead, travel, and other direct costs.
- **Timeline:** when each cost will be incurred (to plan cash).
- **Contingency reserve** for risks and uncertainties.
- **Revenues or benefits** if the project generates them.

### How it is developed
Estimate the resources for each task in the WBS (bottom-up), schedule them on the project timeline, add overhead allocations and contingency, and compare the total with the funds approved (often through the capital budgeting process).

### Benefits and limitations

| Benefits | Limitations |
|---|---|
| Focuses on all costs of one project, regardless of the fiscal year | Shared resources (people working on several projects) are hard to allocate |
| Allows close monitoring of cost and schedule overruns | Estimates are uncertain, especially for new types of projects |
| Clear accountability for the project manager | May not fit neatly into the annual master budget, so integration is needed |

**When to recommend it:** construction, engineering, consulting, IT implementations, research projects, film production, or any one-time undertaking.

---

## 4.3 Activity-based budgeting (ABB)

### Purpose, use, and time frame
**Activity-based budgeting** applies the logic of activity-based costing (Section D) to budgeting. Instead of budgeting by **cost category** (salaries, supplies, rent) for each department, it budgets the cost of the **activities** needed to produce the expected output. It is usually prepared for **one year**.

### Components and logic
```
Budgeted output (products, services, customers)
   → demand for ACTIVITIES (e.g., number of orders, setups, inspections, calls)
   → resources needed for those activities
   → budgeted COST = activity volume × cost per unit of activity driver
```

### How it is developed
1. Identify the activities (e.g., order processing, machine setups, quality inspection, customer support).
2. Determine the **cost driver** for each activity (e.g., number of orders, number of setups).
3. Forecast the volume of each driver from the sales and production budgets.
4. Determine the cost per unit of each driver (from ABC data).
5. Budgeted activity cost = forecast driver volume × cost per driver unit.
6. Add up the activities to get the department or company budget.

> **Example 4.1: Activity-based budget for a customer service department**
>
> | Activity | Cost driver | Rate per driver | Budgeted driver volume | Budgeted cost |
> |---|---|---|---|---|
> | Order processing | Number of orders | $25 | 4,000 orders | 100,000 |
> | Handling customer calls | Number of calls | $8 | 15,000 calls | 120,000 |
> | Processing returns | Number of returns | $40 | 900 returns | 36,000 |
> | **Total** | | | | **256,000** |
>
> If a new online ordering system is expected to reduce calls by 20%, the budget falls by 3,000 calls × $8 = **$24,000**, and management can see exactly which activity changes and why. A traditional budget ("salaries + 3%") would not reveal this.

### Benefits and limitations

| Benefits | Limitations |
|---|---|
| Links costs to **what causes them** (activities and drivers), giving a better understanding of costs | Requires an activity-based costing system and detailed data; costly to set up and maintain |
| Identifies **non-value-added activities** that can be reduced or eliminated | Selecting activities and drivers involves judgment |
| More accurate budgets when overhead is large and diverse | Some costs (e.g., facility-level costs) do not vary with any activity driver |
| Supports continuous improvement and resource planning | Managers may resist a new way of budgeting |

**When to recommend it:** organizations with large and diverse overhead or support costs, many products or customers with different demands, and those already using ABC (e.g., manufacturers with complex product lines, banks, hospitals, logistics companies).

---

## 4.4 Zero-based budgeting (ZBB)

### Purpose, use, and time frame
**Zero-based budgeting** requires every manager to **justify every expense from zero** each budget period, as if the activity were being started for the first time. The previous year's budget is **not** taken as a starting point. It is usually applied for **one year** to discretionary costs and support functions (administration, marketing, R&D, IT), and sometimes in periodic cycles (e.g., a full ZBB review every few years).

### Components
- **Decision units:** activities or departments that can be evaluated separately.
- **Decision packages:** for each decision unit, the description of the activity, its cost, its benefits, and the consequences of not funding it, often prepared at different service levels (minimum, current, enhanced).
- **Ranking:** packages are ranked by priority (benefit compared with cost).
- **Funding cut-off:** packages are funded in rank order until the available funds run out.

### How it is developed
1. Identify decision units.
2. Each manager prepares decision packages with alternatives and service levels.
3. Higher management ranks all packages.
4. Funds are allocated to packages in order of priority until the budget limit is reached.

> **Example 4.2: Ranking decision packages**
> The marketing department of Nile Cosmetics has a budget limit of $500,000. Packages ranked by management:
>
> | Rank | Decision package | Cost | Cumulative |
> |---|---|---|---|
> | 1 | Minimum social media presence | 150,000 | 150,000 |
> | 2 | Distributor promotions | 180,000 | 330,000 |
> | 3 | Influencer campaign for new product line | 120,000 | 450,000 |
> | 4 | TV advertising (enhanced level) | 200,000 | 650,000 |
>
> Packages 1–3 ($450,000) are funded. Package 4 does not fit within the limit and is rejected (or partly funded if divisible). Last year the department spent $580,000, but under ZBB that figure is not the starting point.

### Benefits and limitations

| Benefits | Limitations |
|---|---|
| Challenges every expense; removes outdated or inefficient activities | Very **time-consuming** and costly; heavy paperwork |
| Avoids building past inefficiencies and slack into budgets | Managers may need training; may resist |
| Links spending to priorities and strategy | Ranking packages across departments involves subjective judgment |
| Encourages managers to think about alternatives and cost-effectiveness | Managers may inflate the importance of their own packages |
| Useful when an organization needs to cut costs or change direction | Can encourage short-term focus if long-term activities (training, research) are hard to justify |

**When to recommend it:** discretionary-cost areas (administration, marketing, research, government agencies), organizations facing cost pressure or a major change in strategy, or when budgets have grown incrementally for years without review.

---

## 4.5 Continuous (rolling) budget

### Purpose, use, and time frame
A **continuous (rolling) budget** always covers a **fixed period ahead, usually 12 months**. As each month (or quarter) ends, it is dropped and a new month (or quarter) is added at the end, so the budget always looks a full year ahead.

```
January:   Budget covers Jan 2026 – Dec 2026
February:  Jan drops off; Jan 2027 is added → covers Feb 2026 – Jan 2027
March:     Feb drops off; Feb 2027 is added → covers Mar 2026 – Feb 2027
```

### Components
The same components as the master budget (sales, production, costs, cash, etc.), updated each period. Near-term months are often detailed, and later months are less detailed.

### How it is developed
At the end of each period, managers review actual results and new information, update the remaining months, and add a new month at the end. Many companies combine an annual budget (for targets and evaluation) with **rolling forecasts** (for planning and resource decisions).

### Benefits and limitations

| Benefits | Limitations |
|---|---|
| Always provides a **12-month planning horizon**; no "year-end cliff" | Time-consuming: budgeting becomes a continuous process |
| More **current and realistic**, because it reflects the latest information | Moving targets can make performance evaluation harder |
| Encourages managers to think ahead continuously | Requires good systems and management commitment |
| Reduces the end-of-year rush to spend ("use it or lose it") | Managers may treat it as routine and not give it real attention |

**When to recommend it:** dynamic environments with rapidly changing conditions (technology, fashion, commodity-dependent businesses), and companies that need continuous forward visibility of cash and capacity.

---

## 4.6 Flexible budget

### Purpose, use, and time frame
A **flexible budget** is prepared for a **range of activity levels**, rather than a single level (a **static** budget). Its main use is **control**: after the period ends, it is adjusted to the **actual level of activity**, so actual costs are compared with what costs **should have been** at that level. It covers the same period as the master budget.

### Components and how it is developed
1. Identify the relevant **activity measure** (units produced, machine hours, patient days, etc.).
2. Separate costs into **variable** (per unit of activity) and **fixed** (total) components, using cost behavior analysis (regression, high-low, account analysis).
3. Build the **flexible budget formula**: total cost = fixed cost + variable cost per unit × activity.
4. Apply the formula to the planned range of activity (for planning) or to the actual activity (for control).

> **Example 4.3: Flexible budget**
> Desert Bottles Co. sells water coolers at $50 each. Variable costs per unit: direct materials $12, direct labor $8, variable overhead $5, variable selling $3 (total $28). Fixed costs per year: manufacturing overhead $120,000, selling and administrative $80,000. The static (master) budget was for 20,000 units.
>
> | | Cost formula | 18,000 units | 20,000 units | 22,000 units |
> |---|---|---|---|---|
> | Sales | $50 per unit | 900,000 | 1,000,000 | 1,100,000 |
> | Variable costs | $28 per unit | 504,000 | 560,000 | 616,000 |
> | **Contribution margin** | $22 per unit | **396,000** | **440,000** | **484,000** |
> | Fixed manufacturing overhead | $120,000 | 120,000 | 120,000 | 120,000 |
> | Fixed selling and administrative | $80,000 | 80,000 | 80,000 | 80,000 |
> | **Operating income** | | **196,000** | **240,000** | **284,000** |
>
> **Using it for control:** actual sales were 22,000 units, and actual variable costs were $630,000. Compared with the static budget ($560,000), costs look $70,000 over budget (unfavorable). But at the actual volume, costs **should** have been $616,000, so the real overspending is only **$14,000 unfavorable**. The other $56,000 is simply the result of selling more units, which is good news. Section C covers these variances in detail (sales-volume variance and flexible-budget variance).

### Benefits and limitations

| Benefits | Limitations |
|---|---|
| Fair performance evaluation: compares actual costs with costs allowed for **actual** activity | Requires reliable separation of fixed and variable costs |
| Separates the effect of volume from the effect of efficiency and spending | Assumes linear cost behavior within the relevant range |
| Useful for planning: shows results at several possible activity levels | Does not by itself evaluate whether the volume achieved was appropriate |

**When to recommend it:** whenever activity levels are uncertain or fluctuate (seasonal businesses, manufacturing, hospitals, hotels), and for any cost-center performance evaluation.

---

## 4.7 Other approaches you should recognize

| Approach | Description |
|---|---|
| **Incremental budgeting** | Starts with the previous period's budget or actual results and adds or subtracts amounts for expected changes (inflation, new activities). Simple and quick, but it **builds past inefficiencies and slack** into the budget and discourages questioning existing activities. It is the opposite of ZBB. |
| **Kaizen budgeting** | Builds **continuous improvement** into the budget: budgeted costs are reduced each period by an expected improvement (e.g., 1% per quarter), reflecting expected efficiency gains. |
| **Life-cycle budgeting** | Estimates revenues and costs over a product's entire life (R&D, design, production, marketing, distribution, customer service, disposal). Useful when most costs are committed early in the design stage. |
| **Static budget** | Prepared for one level of activity only (the master budget is static); compare with the flexible budget. |

---

## 4.8 Comparing the methods and recommending a budget (LOS B.4.d, B.4.e)

| Method | Time frame | Best when... | Main drawback |
|---|---|---|---|
| Master (annual) | One fiscal year | The organization needs an integrated, comprehensive plan (always) | Static, can become outdated |
| Project | Life of the project | The work is a one-time undertaking with a defined start and end | Shared resources; integration with the annual budget |
| Activity-based | Usually one year | Overhead is large and driven by diverse activities | Requires ABC data; costly |
| Zero-based | Usually one year (or periodic) | Discretionary costs need to be justified or cut; strategy changes | Time-consuming |
| Continuous (rolling) | Always 12 months ahead | The environment changes rapidly | Continuous effort; moving targets |
| Flexible | Same as the master budget | Activity levels vary; fair cost control is needed | Needs reliable cost behavior data |

> **Example 4.4: Recommending a budget system (typical exam scenarios)**
> - A government health ministry wants to eliminate programs that no longer serve their purpose after years of 5% annual increases → **zero-based budgeting**.
> - A fashion retailer whose sales depend on rapidly changing trends wants budgets that always look a year ahead → **continuous (rolling) budget**.
> - A logistics company with high, diverse support costs (dispatching, customer handling, warehousing) wants to understand what drives its overhead → **activity-based budgeting**.
> - A hotel whose occupancy varies from 40% to 95% by season wants to evaluate department managers fairly → **flexible budget**.
> - An engineering firm building a desalination plant over three years → **project budget**.

## 4.9 Calculating the impact of incremental changes (LOS B.4.g)

Exam questions often ask for the effect of a change in one assumption on the budget.

> **Example 4.5: Incremental budget**
> The IT department's budget last year was $500,000. For next year: inflation of 4% on all costs, plus one new systems analyst at $30,000 (salary and benefits), and elimination of a $12,000 software license that is no longer needed (before inflation).
> Next year's budget = (500,000 – 12,000) × 1.04 + 30,000 = 507,520 + 30,000 = **$537,520**.

> **Example 4.6: Impact of a change on the flexible budget (using Example 4.3)**
> If the cost of direct materials rises by $1 per unit and volume is 22,000 units, operating income falls by 22,000 × $1 = **$22,000**, from $284,000 to $262,000.
> If, instead, the selling price falls by 4% ($2) and volume rises by 10% from 20,000 to 22,000 units: new contribution margin per unit = 48 – 28 = $20; total CM = 22,000 × 20 = 440,000; operating income = 440,000 – 200,000 = **$240,000**, the same as the original budget: the volume gain exactly offsets the price cut.

---

## 4.10 Exam traps

1. The **master budget** has two parts: the **operating budget** (ending with the budgeted income statement) and the **financial budget** (capital expenditure, cash, budgeted balance sheet, and cash flows).
2. The **sales budget** is always the starting point.
3. **Zero-based budgeting** starts from zero; **incremental budgeting** starts from last year's figures.
4. A **rolling budget** always covers the next 12 months; it does not end at the fiscal year-end.
5. A **flexible budget** is adjusted to **actual activity**; a **static budget** is based on one planned activity level.
6. **Activity-based budgeting** budgets the cost of **activities** using cost drivers, not cost categories.
7. A **project budget** covers the life of the project, not the fiscal year.

---

## Key takeaways
- The master budget integrates operating and financial budgets for one year, starting with the sales forecast.
- Project budgets cover a project's life; activity-based budgets plan activity costs through drivers; zero-based budgets justify every expense from zero; rolling budgets always look 12 months ahead; flexible budgets adjust to actual activity for fair control.
- Choose the method that fits the situation: changing environment (rolling), discretionary costs (ZBB), complex overhead (ABB), variable activity (flexible), one-time undertakings (project).
- Incremental changes are calculated by applying each assumption change to the base budget.
