# 3. Forecasting Techniques

**Part 1 · Section B · Topic 3**
**LOS covered:** B.3.a, B.3.b, B.3.c, B.3.d, B.3.e, B.3.f, B.3.g, B.3.h, B.3.i

---

Budgets rest on forecasts: of sales, costs, labor hours, and cash. This topic covers three quantitative techniques the CMA exam tests here: **regression analysis**, **learning curve analysis**, and **expected value**. (Section F covers more advanced analytics such as multiple and logistic regression, time series, and simulation.)

## 3.1 Simple linear regression (LOS B.3.a)

**Regression analysis** estimates the relationship between a **dependent variable** (the item we want to predict, such as total overhead cost or sales) and one or more **independent variables** (the drivers, such as machine hours or advertising spending).

**Simple regression** uses one independent variable:

```
y = a + bx

y = dependent variable (e.g., total overhead cost)
a = intercept (the value of y when x = 0; in cost estimation, the estimated FIXED cost)
b = slope (the change in y for each one-unit change in x; in cost estimation, the VARIABLE cost per unit of the driver)
x = independent variable (e.g., machine hours)
```

The method of **least squares** finds the line that **minimizes the sum of the squared vertical distances** between the actual data points and the line. The formulas:

```
b = [nΣxy – (Σx)(Σy)] ÷ [nΣx² – (Σx)²]
a = (Σy – bΣx) ÷ n          (equivalently, a = ȳ – b·x̄)
```

**Interpreting a and b:** in cost estimation, the regression line splits a **mixed cost** into fixed and variable parts. Be careful: the intercept is the predicted cost at zero activity, which may be **outside the relevant range** (the range of activity in the data); it is an estimate of fixed cost only within that range.

### Measures of fit (overview)
- **Coefficient of correlation (r):** measures the strength and direction of the linear relationship, from –1 to +1. Close to +1 = strong positive relationship.
- **Coefficient of determination (R²):** the proportion of the variation in y explained by x, from 0 to 1. An R² of 0.97 means 97% of the variation in cost is explained by machine hours.
- **Standard error of the estimate:** the typical size of the prediction errors; smaller is better.
- Section F (Topic 5, §5.2 and §5.5) covers these measures, t-statistics, and confidence intervals in more detail.

## 3.2 Calculating a regression result (LOS B.3.c)

> **Example 3.1: Estimating factory overhead**
> Tihama Plastics recorded these monthly figures:
>
> | Month | Machine hours (x) | Overhead cost (y) |
> |---|---|---|
> | 1 | 400 | 18,200 |
> | 2 | 520 | 21,800 |
> | 3 | 610 | 22,900 |
> | 4 | 450 | 19,100 |
> | 5 | 700 | 25,800 |
> | 6 | 580 | 22,100 |
> | **Σ** | **3,260** | **129,900** |
>
> Additional sums: Σxy = 72,058,000; Σx² = 1,831,400; n = 6.
>
> b = (6 × 72,058,000 – 3,260 × 129,900) ÷ (6 × 1,831,400 – 3,260²)
>   = (432,348,000 – 423,474,000) ÷ (10,988,400 – 10,627,600)
>   = 8,874,000 ÷ 360,800 = **$24.60 per machine hour** (24.5953)
>
> a = (129,900 – 24.5953 × 3,260) ÷ 6 = (129,900 – 80,180.7) ÷ 6 = **$8,286.53** per month (estimated fixed overhead)
>
> **Cost equation:** Overhead = $8,286.53 + $24.60 × machine hours
>
> **Forecast for a month with 650 machine hours:** 8,286.53 + 24.5953 × 650 = **$24,274**.
>
> The coefficient of determination for these data is about 0.97, so machine hours explain about 97% of the variation in overhead, and the equation is a reliable predictor within the range of 400 to 700 hours.

**In the exam, you are usually given the equation** (often as computer output) and asked to use it:

> **Example 3.2: Reading regression output**
> A regression of monthly sales (in $000) on advertising spending (in $000) gives:
>
> | | Coefficient |
> |---|---|
> | Intercept | 120 |
> | Advertising | 3.5 |
> | R² | 0.82 |
>
> Predicted sales for advertising of $40,000: 120 + 3.5 × 40 = **$260,000**.
> Interpretation: each additional $1,000 of advertising is associated with $3,500 of additional sales; 82% of the variation in sales is explained by advertising. Correlation does not prove causation; other factors (season, prices, competitor actions) may also matter.

### The high-low method (a simpler alternative)
The **high-low method** uses only the highest and lowest activity levels:

```
Variable cost per unit = (Cost at highest activity – Cost at lowest activity) ÷ (Highest activity – Lowest activity)
Fixed cost = Total cost at either level – Variable cost per unit × Activity at that level
```

Using Example 3.1: variable cost = (25,800 – 18,200) ÷ (700 – 400) = **$25.33 per hour**; fixed cost = 25,800 – 25.33 × 700 = **$8,067**. Forecast at 650 hours = $24,533.

The high-low method is quick but uses only **two observations**, which may be unusual (outliers), so it is less reliable than regression. Note: choose the high and low points by **activity (x)**, not by cost.

## 3.3 Multiple regression (LOS B.3.b)

**Multiple regression** uses **two or more independent variables**:

```
y = a + b₁x₁ + b₂x₂ + ... + bₙxₙ
```

Each coefficient bᵢ shows the change in y for a one-unit change in xᵢ, **holding the other variables constant**.

**Example:** monthly sales of an ice-cream company = 50,000 + 1,200 × (average temperature in °C) + 2.5 × (advertising spending) – 800 × (price per liter).
For 35°C, advertising of $10,000, and a price of $6: 50,000 + 42,000 + 25,000 – 4,800 = **$112,200**.

**When to use it:** when the dependent variable is driven by several factors. Overhead may depend on both machine hours and the number of setups; sales may depend on price, advertising, and season.

**Problem: multicollinearity.** If the independent variables are highly correlated with each other (e.g., direct labor hours and machine hours), it becomes hard to separate their individual effects, and the coefficients become unreliable.

## 3.4 Learning curve analysis (LOS B.3.d)

A **learning curve** describes how the time (and therefore labor cost) required to produce a unit **falls as cumulative production increases**, because workers become more skilled, methods improve, and setups become efficient.

The learning curve is expressed as a **percentage (the learning rate)**: with an 80% learning curve, every time **cumulative output doubles**, the relevant time measure falls to 80% of its previous value (a 20% reduction).

Two models exist:

| Model | What falls to the learning rate at each doubling | Exam relevance |
|---|---|---|
| **Cumulative average-time model** | The **cumulative average time per unit** for all units produced so far | **Required** by the CMA LOS (B.3.e) |
| **Incremental unit-time model** | The time to produce the **last (marginal) unit** | Background knowledge |

Learning curves apply mostly to **labor-intensive**, **new**, or **complex** products (aircraft, ships, custom machinery, software projects). They do not apply to costs that do not depend on labor time, such as direct materials, and the effect fades once production becomes routine (the "steady state").

## 3.5 The cumulative average-time model (LOS B.3.e)

> **Example 3.3: 80% learning curve**
> Saudi Aero Components assembles a new fuselage section. The first unit takes **100 labor hours**. The company expects an **80% cumulative average-time** learning curve. Labor costs $50 per hour.
>
> | Cumulative units (x) | Cumulative average time per unit | Total cumulative time | Time for the additional units |
> |---|---|---|---|
> | 1 | 100.00 | 100.00 | 100.00 (unit 1) |
> | 2 | 80.00 (100 × 0.8) | 160.00 | 60.00 (unit 2) |
> | 4 | 64.00 (80 × 0.8) | 256.00 | 96.00 (units 3–4) |
> | 8 | 51.20 (64 × 0.8) | 409.60 | 153.60 (units 5–8) |
> | 16 | 40.96 | 655.36 | 245.76 (units 9–16) |
>
> **Questions and answers:**
> - Total labor cost for the first 8 units: 409.6 × $50 = **$20,480**.
> - The company has built 4 units and receives an order for 4 more. Incremental hours = 409.6 – 256 = **153.6 hours**, labor cost = **$7,680**. (Using the average of 64 hours × 4 units = 256 hours would overstate the cost, a classic exam trap.)
> - Average labor cost per unit for 16 units: 40.96 × 50 = **$2,048**.

**The general formula (for quantities that are not doublings):**
```
Y = a × X^b

Y = cumulative average time per unit
a = time for the first unit
X = cumulative number of units
b = ln(learning rate) ÷ ln(2)      (for 80%: ln 0.8 ÷ ln 2 = –0.3219)
```
For 3 units: Y = 100 × 3^–0.3219 = 70.21 hours average, total 210.6 hours. On the exam, quantities are usually doublings, so you can use the table method.

**Uses of learning curves:**
- **Budgeting** labor hours and costs for new products.
- **Pricing** and bidding (a company can bid lower on later units, or on a large order, because its costs will fall).
- **Capacity and scheduling** (later units need fewer hours).
- **Make-or-buy** decisions and evaluating supplier quotes.
- **Standard setting:** standards for new products should be adjusted over time; otherwise favorable labor efficiency variances appear just from learning.

## 3.6 Benefits and shortcomings of regression and learning curves (LOS B.3.f)

| | Benefits | Shortcomings |
|---|---|---|
| **Regression** | Uses **all** data points (objective, statistically based); provides measures of reliability (R², standard error); can handle multiple drivers (multiple regression); splits mixed costs into fixed and variable parts | Assumes the relationship is **linear** and **stable**; based on **historical** data, which may not reflect future conditions; reliable only within the **relevant range**; sensitive to outliers; **correlation is not causation**; needs enough data; multicollinearity in multiple regression |
| **Learning curve** | Gives more accurate labor cost estimates for new products; improves pricing, bidding, and scheduling; helps set realistic standards | Hard to estimate the learning rate for a new product; assumes a constant rate (in reality it may change or stop); applies only to labor-related costs; affected by employee turnover, interruptions, and changes in methods; less useful for highly automated processes |

## 3.7 Expected value (LOS B.3.g, B.3.h, B.3.i)

The **expected value (EV)** of a random variable is the **probability-weighted average** of all its possible outcomes:

```
EV = Σ (Outcome × Probability of that outcome)
The probabilities must add up to 1 (100%).
```

> **Example 3.4: Expected sales**
> Delta Furniture estimates next year's sales under three economic scenarios:
>
> | Scenario | Sales | Probability | Outcome × Probability |
> |---|---|---|---|
> | Recession | 800,000 | 0.20 | 160,000 |
> | Normal | 1,000,000 | 0.50 | 500,000 |
> | Boom | 1,300,000 | 0.30 | 390,000 |
> | **Expected value** | | **1.00** | **1,050,000** |
>
> The expected sales of **$1,050,000** are not a possible outcome themselves; they are the average result if the situation could be repeated many times.

### Using expected values for decisions
Expected value is used to choose between alternatives under **risk** (when probabilities can be estimated). The decision rule for a risk-neutral decision-maker: choose the alternative with the **highest expected profit** (or lowest expected cost).

> **Example 3.5: Payoff table**
> A bakery must decide how many trays of a special cake to bake each morning (10, 11, or 12). Each tray costs $30 and sells for $70. Unsold trays are thrown away. Daily demand is 10 trays (probability 0.3), 11 trays (0.5), or 12 trays (0.2).
>
> | Bake \ Demand | 10 (0.3) | 11 (0.5) | 12 (0.2) | Expected profit |
> |---|---|---|---|---|
> | 10 trays | 400 | 400 | 400 | **400** |
> | 11 trays | 370 | 440 | 440 | 0.3×370 + 0.5×440 + 0.2×440 = **419** |
> | 12 trays | 340 | 410 | 480 | 0.3×340 + 0.5×410 + 0.2×480 = **403** |
>
> (Profit = 70 × units sold – 30 × units baked. For example, baking 11 with demand 10: 700 – 330 = 370.)
> **Decision:** bake **11 trays** (highest expected profit of $419).
>
> **Expected value of perfect information (EVPI):** with perfect information, the bakery would always bake exactly the demand: 0.3 × 400 + 0.5 × 440 + 0.2 × 480 = 436. EVPI = 436 – 419 = **$17** per day, the maximum the bakery should pay for a perfect demand forecast.

### Estimating future cash flows with probabilities (LOS B.3.i)
Probabilities can be applied to **cash flow** estimates to produce expected cash flows for budgets and capital investment analysis.

> **Example 3.6**
> A project's year-1 cash inflow is estimated as $200,000 (probability 0.25), $300,000 (0.50), or $360,000 (0.25).
> Expected cash flow = 0.25 × 200,000 + 0.5 × 300,000 + 0.25 × 360,000 = 50,000 + 150,000 + 90,000 = **$290,000**.
> A budget for collections, or a capital budgeting analysis (Part 2), could use $290,000 as the expected year-1 inflow, while also reporting the range to show risk.

### Benefits and shortcomings of expected value (LOS B.3.h)

| Benefits | Shortcomings |
|---|---|
| Combines all possible outcomes and their likelihoods into **one number** for comparing alternatives | **Probabilities are subjective** estimates and may be unreliable |
| Simple to calculate and understand | Gives a long-run **average**; it is most meaningful for **repeated** decisions, less so for one-time decisions |
| Forces managers to think explicitly about uncertainty and different scenarios | **Ignores risk** (the spread of outcomes): two alternatives with the same EV may have very different risks; a risk-averse manager may prefer the one with less variability |
| Basis for more advanced tools (decision trees, EVPI) | The EV may not be a possible actual outcome |
| | Assumes the decision-maker is **risk-neutral** |

To capture risk, analysts also calculate the **standard deviation** or **coefficient of variation** of outcomes, or use scenario and sensitivity analysis and simulation (Section F).

---

## 3.8 Exam traps

1. In y = a + bx, **a = fixed cost** (intercept) and **b = variable cost per unit** of the driver (slope).
2. The intercept may lie **outside the relevant range**; do not interpret it as a real cost at zero activity.
3. **High-low** points are chosen by the **activity level (x)**, not by cost.
4. **R²** is the proportion of variation explained; **r** shows strength and direction.
5. In the **cumulative average-time** model, the **average** time per unit for **all** units falls **to** the learning rate (e.g., to 80% of its previous value) at each doubling. To find the time for **additional** units, subtract total cumulative times.
6. Learning curves affect **labor-driven** costs only, not direct materials.
7. Expected value **ignores risk** and is most useful for repeated decisions.
8. Probabilities must sum to **1**.

---

## Key takeaways
- Simple regression (y = a + bx) estimates fixed and variable components using least squares; multiple regression uses several drivers.
- The high-low method is a quick alternative but relies on only two points.
- Learning curves predict falling labor time as cumulative output doubles; in the cumulative average-time model, the average time for all units falls to the learning rate at each doubling.
- Expected value is the probability-weighted average of outcomes; it supports decisions under risk but ignores the spread of outcomes and depends on subjective probabilities.
