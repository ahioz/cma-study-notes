# 5. Analytic Models, Simulation, and Data Visualization

**Part 1 · Section F · Topic 5**
**LOS covered:** F.4.o to F.4.ee

---

## 5.1 Multiple regression and logistic regression (LOS F.4.o, F.4.p)

**Simple regression** explains a dependent variable with one independent variable (Section B, Topic 3). **Multiple regression** uses two or more independent variables:

**y = a + b₁x₁ + b₂x₂ + … + bₙxₙ + e**

- **y** = dependent variable (what we want to predict, e.g., cost)
- **a** = intercept (the value of y when all x's are zero; often interpreted as a fixed cost)
- **b₁, b₂ …** = coefficients: the change in y for a one-unit change in that x, **holding the other x's constant**
- **e** = error term

**Assumptions** (for valid inference): a linear relationship, independent errors, constant variance of errors (homoscedasticity), normally distributed errors, and no strong correlation among the independent variables (**multicollinearity**, which makes individual coefficients unreliable).

> **Example 5.1: Using multiple regression output**
> Dhahran Packaging regressed monthly factory overhead on machine hours (MH) and number of production batches, using 36 months of data:
>
> | | Coefficient | Standard error | t-statistic |
> |---|---|---|---|
> | Intercept | 12,000 | 3,100 | 3.87 |
> | Machine hours | 8.50 | 1.20 | 7.08 |
> | Batches | 120 | 35 | 3.43 |
>
> R² = 0.91; adjusted R² = 0.90; standard error of the estimate = $2,400.
>
> **Prediction** for a month with 3,000 MH and 40 batches:
> Overhead = 12,000 + 8.50 × 3,000 + 120 × 40 = 12,000 + 25,500 + 4,800 = **$42,300**
>
> **Interpretation:** each extra machine hour adds $8.50 of overhead, and each extra batch adds $120, holding the other constant. Both t-statistics are above about 2, so both variables are statistically significant. The two variables explain 91% of the variation in overhead.

**Logistic regression** is used when the dependent variable is **categorical**, usually binary (yes/no, default/no default, fraud/no fraud). It predicts the **probability** of the outcome, which always lies between 0 and 1:

**p = 1 ÷ (1 + e^–(a + b₁x₁ + b₂x₂ + …))**

> **Example 5.2: Logistic regression for credit risk**
> Tabuk Finance's model for the probability of loan default:
> z = –4.0 + 0.08 × (debt-to-income %) – 0.5 × (years in current job)
>
> For an applicant with a debt-to-income ratio of 40% and 2 years in the job:
> z = –4.0 + 0.08 × 40 – 0.5 × 2 = –4.0 + 3.2 – 1.0 = –1.8
> p = 1 ÷ (1 + e^1.8) = 1 ÷ (1 + 6.05) ≈ **0.142 (14.2%)**
>
> If the company's cut-off is 20%, the loan is approved (perhaps at a risk-adjusted interest rate). Logistic regression is a **classification** technique (Topic 4).

## 5.2 Coefficient of determination and correlation (LOS F.4.q)

- **Coefficient of correlation (R or r):** measures the **strength and direction** of the linear relationship between two variables; ranges from **–1** (perfect negative) through **0** (no linear relationship) to **+1** (perfect positive).
- **Coefficient of determination (R²):** the **proportion of the variation** in the dependent variable explained by the independent variable(s); ranges from 0 to 1. In simple regression, R² = r².
- **Adjusted R²** adjusts for the number of independent variables; it rises only if a new variable improves the model more than would be expected by chance. Use it to compare models with different numbers of variables.

> **Example 5.3:** A regression of delivery cost on distance has R² = 0.81. Then r = √0.81 = **0.90**, positive because cost rises with distance. 81% of the variation in delivery cost is explained by distance; 19% is due to other factors.

**Correlation is not causation:** a high R² shows association, not that x causes y. Both may be driven by a third variable, or the relationship may be coincidental.

## 5.3 Time series analysis (LOS F.4.r)

A **time series** is a sequence of observations over time. Its patterns:

| Pattern | Description | Example |
|---|---|---|
| **Trend** | Long-term upward or downward movement | Steady growth in online sales over five years |
| **Seasonal** | Regular pattern repeating within a year (or week, day) | Higher retail sales during Ramadan and Eid; ice cream sales in summer |
| **Cyclical** | Up-and-down movements over periods longer than a year, linked to business or economic cycles | Construction demand rising and falling with the economic cycle |
| **Irregular (random)** | Unpredictable variation not explained by the other components | A one-off strike, a flood |

Forecasting methods include moving averages, exponential smoothing (giving more weight to recent observations), trend projection with regression, and seasonal indexes (adjusting forecasts for seasonal effects).

## 5.4 Benefits and limitations of regression (LOS F.4.s)

| Benefits | Limitations |
|---|---|
| Objective, uses all observations (better than high-low) | Assumes a **linear** relationship, which may not hold |
| Gives measures of reliability (R², standard errors, t-statistics) | Valid only within the **relevant range** of the data; extrapolation is risky |
| Multiple regression handles several drivers | Relies on **historical** data; the future may differ |
| Supports prediction, budgeting, and cost estimation | Sensitive to **outliers** and data errors |
| Statistical tests show which variables matter | Correlation does not prove causation |
| | Multicollinearity makes individual coefficients unreliable |
| | Needs enough observations |

## 5.5 Standard error, goodness of fit, and confidence intervals (LOS F.4.t)

- **Standard error of the estimate (SEE):** measures the typical distance between actual values and the values predicted by the regression line, in the units of y. A smaller SEE means more accurate predictions.
- **Goodness of fit:** how well the model fits the data; measured by **R²** (and adjusted R²), the SEE, and the significance of the coefficients (**t-statistic** = coefficient ÷ its standard error; as a rule of thumb, |t| > about 2 means the variable is significant at roughly the 95% level).
- **Confidence interval:** a range within which the true value is expected to fall with a stated probability. A **prediction interval** for an individual forecast is approximately **prediction ± z × SEE** (z ≈ 1.96 for 95%, often rounded to 2), ignoring small-sample adjustments.

> **Example 5.4: Prediction interval**
> In Example 5.1, the prediction is $42,300 and the SEE is $2,400. An approximate 95% prediction interval is:
> 42,300 ± 2 × 2,400 = **$37,500 to $47,100**
> Management should budget for overhead within this range rather than treating $42,300 as exact.

## 5.6 Predictive insights from analytic models (LOS F.4.u)

Analytic models help management **anticipate** outcomes and act early:
- Forecasting demand, sales, and cash flows for budgeting and working capital.
- Estimating costs from drivers (regression) for pricing and planning.
- Predicting customer churn, credit default, or fraud probability (classification, logistic regression) to target actions.
- Identifying leading indicators (e.g., website visits predicting next month's orders).

To be useful, predictions must be **interpreted** in business terms, with their uncertainty (intervals, probabilities), and linked to decisions (who acts, and how).

## 5.7 Exploratory data analysis (EDA) (LOS F.4.v)

**EDA** is the first look at a data set, before formal modeling, to understand its structure, spot problems, and form hypotheses. It uses:
- **Summary statistics:** mean, median, mode, minimum, maximum, range, standard deviation, quartiles, counts of missing values.
- **Visual tools:** histograms (distributions), box plots (median, quartiles, outliers), scatter plots (relationships between two variables), correlation matrices, line charts (trends over time).

**Purposes:** detect errors, missing values, and **outliers**; check distributions (skewness); identify relationships and possible drivers; check assumptions (e.g., linearity); and decide which variables and techniques to use.

## 5.8 Sensitivity analysis (LOS F.4.w, F.4.y)

**Sensitivity analysis** measures how much an output (profit, NPV, cash flow) changes when **one input** changes, holding the others constant. It identifies the **critical variables** that most affect the result, so management can focus on estimating and monitoring them.

> **Example 5.5: Sensitivity of profit**
> Medina Dates Co. plans to sell 50,000 boxes at $40, with variable cost $25 per box and fixed costs $600,000. Base profit = (40 – 25) × 50,000 – 600,000 = **$150,000**.
>
> | Change (others constant) | New profit | Change in profit |
> |---|---|---|
> | Price –5% ($38) | 50,000 | –67% |
> | Variable cost +5% ($26.25) | 87,500 | –42% |
> | Volume –5% (47,500) | 112,500 | –25% |
> | Fixed costs +5% ($630,000) | 120,000 | –20% |
>
> Profit is most sensitive to **price**, then variable cost. The breakeven volume is 600,000 ÷ 15 = 40,000 boxes, so volume could fall 20% before a loss occurs.

**Benefits:** simple and inexpensive; identifies the critical variables that deserve the most estimation effort and monitoring; shows how far an input can move before a decision changes (e.g., the margin of safety); easy to explain.

**Limitations:** changes one variable at a time, although variables often move together; does not give probabilities. Scenario analysis (changing several variables together: best, base, worst case) and simulation address these limitations.

## 5.9 Simulation and Monte Carlo analysis (LOS F.4.x, F.4.y)

**Simulation** builds a model of a real system and experiments with it, instead of experimenting with the real system. **Monte Carlo simulation** handles uncertainty by:
1. Building a model of the outcome (e.g., profit = (price – variable cost) × volume – fixed costs).
2. Defining **probability distributions** for uncertain inputs (e.g., volume normally distributed with mean 50,000 and standard deviation 8,000; variable cost uniformly distributed between $22 and $28).
3. Drawing random values for each input and calculating the outcome; repeating thousands of times.
4. Analyzing the **distribution of outcomes**: mean, range, percentiles, and the **probability** of results such as a loss.

> **Example 5.6: Monte Carlo simulation of profit**
> Using the Medina Dates model with the distributions above (price $40, fixed costs $600,000) and 10,000 trials, the simulation produced:
>
> | Result | Value |
> |---|---|
> | Mean profit | about $150,000 |
> | 5th percentile | about –$79,000 |
> | Median | about $141,000 |
> | 95th percentile | about $406,000 |
> | Probability of a loss | about 15% |
>
> The single-point estimate ($150,000) hid a roughly one-in-seven chance of a loss. Management can compare this risk with its risk appetite and consider actions such as pre-selling volume or fixing material prices with suppliers.

**Benefits and limitations of simulation (LOS F.4.y)**

| Benefits | Limitations |
|---|---|
| Handles many uncertain variables at once and their combined effects | Results are only as good as the model and the assumed distributions |
| Gives a full distribution of outcomes and probabilities, not just one number | Can be complex, time-consuming, and require expertise and software |
| Allows experiments that would be costly or impossible in reality | Correlations between inputs are often ignored or misestimated |
| Supports risk assessment and comparison of alternatives | Does not by itself find the optimal solution |
| Easy to communicate visually (histograms of outcomes) | Users may give false precision to results |

## 5.10 What-if analysis and goal seeking (LOS F.4.z)

- **What-if analysis** changes one or more inputs in a model to see the effect on outputs ("What happens to profit if price rises 3% and volume falls 2%?"). Spreadsheet data tables and scenario managers support it.
- **Goal seek** works **backward**: it finds the input value needed to achieve a target output ("What price is needed to earn a profit of $300,000?").

> **Example 5.7: Goal seek**
> For Medina Dates, what price is needed for a profit of $300,000 at 50,000 boxes?
> (P – 25) × 50,000 – 600,000 = 300,000 → P – 25 = 900,000 ÷ 50,000 = 18 → **P = $43**
> A spreadsheet goal-seek function finds the same answer by iteration, which is useful when the model is too complex to solve by hand.

## 5.11 Limitations of data analytics models (LOS F.4.aa)

- **Garbage in, garbage out:** poor or biased data lead to wrong results.
- **Models simplify reality**; important factors may be left out.
- **Historical relationships may change** (economic shocks, new competitors, changes in customer behavior).
- **Overfitting** and spurious correlations.
- **Correlation is not causation.**
- **Assumptions** (linearity, distributions, independence) may not hold.
- **Uncertainty** is often understated; point estimates give false confidence.
- **Black-box models** are hard to explain and audit.
- **Human judgment** is still needed to interpret results, consider qualitative factors, and make ethical decisions.

## 5.12 Data visualization (LOS F.4.bb, F.4.cc, F.4.dd)

### Presenting data without distortion (LOS F.4.bb)

| Distortion | Why it misleads | Better practice |
|---|---|---|
| **Truncated vertical axis** on bar charts | Small differences look huge | Start bar chart axes at zero (line charts may use a narrower range if clearly labeled) |
| **Inconsistent scales** or intervals | Trends look steeper or flatter than they are | Use consistent, labeled scales |
| **3-D effects**, perspective, exploded pies | Distort the perceived size of values | Use simple 2-D charts |
| **Pictograms / area or volume symbols** whose height *and* width are both scaled to the value | Doubling the value quadruples the area (×8 for 3-D volume), so the change looks much bigger than it is | Scale the symbol's *area* in proportion to the value, or use bars of equal width |
| **Dual axes** chosen to suggest a relationship | Can make unrelated series look correlated | Use dual axes sparingly and label them clearly |
| **Cherry-picked periods** | Hides the true trend | Show a representative period; disclose choices |
| **Cluttered charts** ("chartjunk"), too many colors | Distract from the message | Remove non-essential elements; highlight the key data |
| **Missing context** | No baseline, target, or comparison | Add labels, units, sources, targets, prior period |

### Choosing the right visualization (LOS F.4.cc)

| Purpose | Suitable chart |
|---|---|
| Compare values across categories | **Bar or column chart** |
| Show a trend over time | **Line chart** (or column chart for few periods) |
| Show parts of a whole | **Stacked bar**, or pie chart for a few categories (use with care) |
| Show the distribution of one variable | **Histogram**, box plot |
| Show the relationship between two variables | **Scatter plot** (with trend line) |
| Show the distribution of a small data set, or compare values across categories with less ink than bars | **Dot plot** (one dot per observation or per category value) |
| Show the relationship among three variables (x, y, and a third shown by bubble size) | **Bubble chart** (e.g., products by margin, growth, and revenue) |
| Show how a starting value changes to an ending value | **Waterfall chart** (e.g., budget to actual profit bridge) |
| Show values across two dimensions | **Heat map** (e.g., risk maps, sales by region and month) |
| Show geographic data | **Map** (choropleth) |
| Show exact values for lookup | **Table** |
| Show KPIs at a glance | **Dashboard** with gauges, sparklines, and indicators |

**Tables vs. graphs:** tables are best when readers need **exact values** or many different measures; graphs are best for showing **patterns, trends, and relationships** quickly.

### Benefits and limitations of visualization (LOS F.4.dd)

| Benefits | Limitations |
|---|---|
| Reveals patterns, trends, and outliers quickly | Can mislead (intentionally or not) through poor design |
| Makes complex data understandable to non-specialists | May oversimplify and hide important detail |
| Speeds up decision making; supports interactive exploration (dashboards) | Too many visuals cause information overload |
| Helps communicate and persuade | Depends on underlying data quality |
| Supports monitoring of KPIs in real time | Viewers may infer causation from correlation |

## 5.13 Communicating results (LOS F.4.ee)

Analysis has value only if the audience understands it and acts on it:
- **Know the audience:** executives need conclusions and implications; analysts may need methods and details.
- **Lead with the message:** start with the key insight and recommendation ("what" and "so what"), then support it.
- **Tell a story with data:** context, findings, implications, and recommended actions.
- **Use clear, honest visuals** chosen for the message (§5.12), with titles that state the takeaway.
- **State assumptions, limitations, and uncertainty** (ranges, probabilities, confidence levels).
- **Keep it concise:** remove unnecessary detail; put technical material in appendices.
- **Make it actionable:** specify decisions, owners, timing, and how results will be monitored.
- Maintain **objectivity and integrity** (IMA Statement of Ethical Professional Practice: credibility requires communicating information fairly and objectively and disclosing all relevant information).

---

## 5.14 Exam traps

1. In multiple regression, each coefficient shows the effect of its variable **holding the others constant**.
2. **Logistic regression** predicts the probability of a categorical outcome; results lie between 0 and 1.
3. **R²** = proportion of variation explained; **r** ranges from –1 to +1, and in simple regression r = ±√R² (sign of the slope).
4. Use **adjusted R²** to compare models with different numbers of variables.
5. Time series components: **trend, seasonal, cyclical, irregular**; seasonal = within a year; cyclical = longer than a year.
6. A smaller **standard error of the estimate** means more accurate predictions; |t| > about 2 means significance.
7. **Sensitivity analysis** changes one variable at a time; **Monte Carlo** uses probability distributions and many trials.
8. **Goal seek** works backward from a target output to the required input.
9. Bar charts should start at **zero**; avoid 3-D charts; use **scatter plots** for relationships and **line charts** for trends.

---

## Key takeaways
- Multiple regression estimates a variable from several drivers; logistic regression estimates probabilities of categorical outcomes.
- R², adjusted R², the standard error of the estimate, t-statistics, and confidence intervals measure how reliable a model is.
- Time series combine trend, seasonal, cyclical, and irregular components.
- EDA, sensitivity analysis, simulation, what-if analysis, and goal seek help explore data and uncertainty.
- All models have limitations; results must be interpreted with judgment.
- Good visualizations are honest, suited to the message, and support clear, actionable communication.
