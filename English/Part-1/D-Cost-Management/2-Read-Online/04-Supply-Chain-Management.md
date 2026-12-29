# 4. Supply Chain Management

**Part 1 · Section D · Topic 4**
**LOS covered:** D.4.a to D.4.j

---

## 4.1 What is supply chain management? (LOS D.4.a)

A **supply chain** is the flow of goods, services, information, and money from the original suppliers of raw materials, through manufacturers and distributors, to the final customer, and back (returns, recycling).

**Supply chain management (SCM)** is the coordination of all these activities across companies to deliver customer value at the lowest total cost. It covers:
- **Planning:** demand forecasting, capacity and inventory planning.
- **Sourcing:** supplier selection, contracts, and supplier relationships.
- **Making:** production scheduling and quality.
- **Delivering:** warehousing, transportation, order fulfillment.
- **Returning:** reverse logistics, after-sales service.

**Why it matters to management accountants**
- Inventory, logistics, and purchasing are large costs; the supply chain determines working capital needs.
- Decisions in one company affect costs in others. The **bullwhip effect** (small changes in customer demand create larger and larger swings in orders upstream, because each party adds safety stock and orders in batches) increases inventory and stockouts across the chain. Sharing demand information, smaller and more frequent orders, and stable pricing reduce it.
- Collaboration tools: **vendor-managed inventory (VMI)**, shared forecasts (collaborative planning, forecasting, and replenishment), electronic data interchange, long-term contracts with fewer suppliers.
- Risks: supplier failure, disruption of transport routes, geopolitical events, single sourcing, cyber attacks on partners. Risk mitigation: dual sourcing, safety stock for critical items, supplier monitoring, near-shoring.

## 4.2 Lean resource management (LOS D.4.b, D.4.c)

**Lean** is a management philosophy, originating in the Toyota Production System, that seeks to **maximize customer value while minimizing waste**. Waste is any activity that consumes resources without adding value for the customer.

**Five lean principles**
1. **Identify value** from the customer's point of view.
2. **Map the value stream:** all steps that bring a product from order to delivery; remove steps that do not add value.
3. **Create flow:** make the remaining steps flow smoothly, without interruptions, batches, or waiting.
4. **Establish pull:** produce only what the customer demands, when it is demanded (JIT).
5. **Seek perfection:** continuous improvement (kaizen).

**The eight wastes** (often remembered as DOWNTIME)

| Waste | Example |
|---|---|
| **D**efects | Scrap, rework, warranty returns |
| **O**verproduction | Making more or earlier than needed: the worst waste, because it hides other problems |
| **W**aiting | Idle workers or machines waiting for materials, approvals, or setups |
| **N**on-utilized talent | Not using employees' ideas and skills |
| **T**ransportation | Unnecessary movement of materials between locations |
| **I**nventory | Excess raw materials, WIP, or finished goods |
| **M**otion | Unnecessary movement of people (searching for tools, walking) |
| **E**xtra processing | More work or higher quality than the customer requires |

**Lean tools:** value stream mapping, 5S (sort, set in order, shine, standardize, sustain), cellular manufacturing (work cells that complete a product family), setup time reduction (single-minute exchange of dies), kanban, visual management, error-proofing (poka-yoke), and total productive maintenance.

**Lean accounting:** traditional costing can conflict with lean (absorption costing rewards building inventory; detailed variance reports per operation encourage large batches). Lean companies often use **value stream costing**: costs are collected by value stream (product family) with few allocations, measured weekly, together with nonfinancial measures such as cycle time, on-time delivery, and first-pass yield.

**Benefits of lean (LOS D.4.c)**
- Lower inventory and carrying costs; less floor space.
- Shorter lead times and faster response to customers.
- Higher quality and less rework and scrap.
- Higher productivity and employee involvement.
- Better cash flow (less cash tied up in working capital).

## 4.3 Material requirements planning (MRP) (LOS D.4.d)

**MRP** is a computerized **push** system that plans purchases and production of components based on the **master production schedule** (what end products will be made and when).

**Inputs**
1. **Master production schedule:** quantities and timing of finished products, based on forecasts and orders.
2. **Bill of materials:** the components and quantities required for each product (product structure).
3. **Inventory records:** quantities on hand and on order, lead times.

**Output:** a time-phased schedule of planned orders: what to buy or make, how much, and when, so that components arrive just as needed (**gross requirements – on hand – scheduled receipts = net requirements**, offset by lead time).

**MRP II (manufacturing resource planning)** extends MRP to all resources (labor, machine capacity, finance) and is a forerunner of ERP.

| | Advantages | Disadvantages |
|---|---|---|
| MRP | Reduces stockouts and excess inventory; coordinates purchasing and production; good for complex products with many components | Depends on accurate forecasts, bills of materials, and inventory records; push system can still build inventory when forecasts are wrong |

## 4.4 Just-in-time (JIT) (LOS D.4.e)

**JIT** is a **pull** system: goods are produced and materials are purchased **only when needed** by the next stage, in the exact quantity needed. Production is triggered by actual demand, often through **kanban** cards or signals that authorize replacement of what was used.

**Characteristics of JIT**
- Minimal inventories at every stage; inventory is seen as hiding problems (poor quality, unreliable suppliers, long setups).
- Few, reliable, often nearby suppliers with long-term partnerships and frequent small deliveries.
- **Zero defects:** quality at the source, because there is no safety stock to cover defective units; workers can stop the line.
- Short **setup times** to allow small batches.
- **Manufacturing cells** and multi-skilled workers.
- Preventive maintenance to avoid breakdowns.

**Accounting effects of JIT**
- **Backflush costing:** with little WIP, costs are recorded when output is completed or sold, and the system "works backward" to record materials and conversion costs, eliminating detailed WIP tracking.
- More costs become direct to manufacturing cells (cell workers, cell equipment), so fewer costs must be allocated.
- Variable vs. absorption costing differences become small because inventory changes are small.
- Performance measures shift to throughput time, on-time delivery, defect rates, and inventory turns.

**Risks of JIT:** vulnerability to supply disruptions (strikes, natural disasters, shipping delays), dependence on supplier quality, and the need for stable demand.

> **Example 4.1: Financial effect of JIT**
> Al Majmaah Electronics plans to move to JIT. Average inventory would fall from $2,000,000 to $500,000. The annual carrying cost rate (cost of capital, storage, insurance, obsolescence) is 15%. More frequent deliveries would increase ordering and freight costs by $60,000 per year.
>
> Carrying cost saving = (2,000,000 – 500,000) × 15% = $225,000
> Net annual saving = 225,000 – 60,000 = **$165,000**
>
> In addition, the company frees $1,500,000 of cash once, and may save warehouse space and reduce scrap from obsolete stock.

## 4.5 Enterprise resource planning (ERP) (LOS D.4.f)

**ERP** is an integrated software system that links all business functions (finance, purchasing, inventory, manufacturing, sales, human resources, logistics) through a **single database**. A transaction entered once updates every module: a sales order checks inventory, schedules production, generates the invoice, and updates the general ledger.

**Benefits**
- One version of the truth: consistent, real-time data across the organization.
- Better planning and coordination (MRP is a module of ERP).
- Standardized processes and stronger internal controls.
- Faster closing and reporting.
- Extended ERP links suppliers and customers (supply chain management, customer relationship management modules).

**Costs and risks**
- High implementation cost and time; heavy consulting and training.
- Processes often must be changed to fit the software (or costly customization).
- Implementation failures, data migration problems, and user resistance.
- Dependence on one vendor.
- Cloud ERP reduces up-front investment but introduces data security and vendor risks (Section F).

## 4.6 Outsourcing (LOS D.4.g)

**Outsourcing** means buying goods or services from an external provider instead of producing them internally: manufacturing components, IT, payroll, logistics, call centers.

**Benefits**
- Lower cost (provider economies of scale, specialization, lower labor costs).
- Focus on **core competencies**.
- Access to expertise and technology; flexibility to scale up or down; converting fixed costs into variable costs.

**Risks and costs**
- Loss of control over quality, delivery, and confidentiality.
- Dependence on the supplier; switching costs; supplier may raise prices later.
- Loss of internal skills and knowledge; reputational risk (supplier labor practices).
- Hidden costs: contract management, monitoring, transition.

**Decision rule (make or buy):** compare the outside price with the **relevant (avoidable) cost** of making, plus any **opportunity cost** of the capacity used. Unavoidable fixed costs are irrelevant (this analysis is developed further in Part 2, Section C: Decision Analysis).

> **Example 4.2: Outsourcing a component**
> Abha Motors makes 20,000 valves per year. Its full cost per valve is $38: DM $14, DL $9, variable overhead $5, and allocated fixed overhead $10 ($200,000 in total). If valves are bought, $80,000 of the fixed overhead (a leased machine and a supervisor) can be avoided. A supplier offers valves at $31. The freed space could be rented for $25,000 per year.
>
> | | Make | Buy |
> |---|---|---|
> | Variable costs (20,000 × $28) | 560,000 | — |
> | Avoidable fixed costs | 80,000 | — |
> | Purchase price (20,000 × $31) | — | 620,000 |
> | Rental income from freed space | — | (25,000) |
> | **Relevant cost** | **640,000** | **595,000** |
>
> Buying saves **$45,000** per year. Comparing the $31 price with the $38 full cost would overstate the saving, because $120,000 of fixed overhead remains whether the company makes or buys. Qualitative factors (supplier quality and reliability, confidentiality of the design) must also be considered.

## 4.7 Capacity levels and their effects (LOS D.4.h, D.4.i)

| Capacity level | Definition | Type |
|---|---|---|
| **Theoretical (ideal) capacity** | Maximum output at full efficiency 100% of the time, with no breakdowns, maintenance, or setups | Supply-based; unattainable |
| **Practical capacity** | Theoretical capacity less unavoidable interruptions (maintenance, holidays, setups) | Supply-based; attainable |
| **Normal capacity utilization** | Average expected demand over a period long enough to even out seasonal and cyclical swings (often 2 to 3 years) | Demand-based |
| **Master-budget capacity utilization** | Expected demand for the coming year only | Demand-based |

The choice of **denominator level** for the fixed overhead rate affects:
- **Product cost per unit:** a larger denominator gives a lower fixed overhead per unit.
- **Pricing:** cost-based prices depend on the unit cost.
- **Production-volume variance:** the difference between budgeted fixed overhead and fixed overhead applied.
- **Performance evaluation and inventory values.**

> **Example 4.3: Effect of the denominator level**
> Dammam Steel Pipes has budgeted fixed manufacturing overhead of $1,200,000. Capacity measures: theoretical 120,000 units; practical 100,000; normal 90,000; master budget 80,000. Actual production is 80,000 units.
>
> | Denominator | Fixed OH rate per unit | Fixed OH applied (80,000 units) | Production-volume variance |
> |---|---|---|---|
> | Theoretical 120,000 | $10.00 | 800,000 | 400,000 U |
> | Practical 100,000 | $12.00 | 960,000 | 240,000 U |
> | Normal 90,000 | $13.33 | 1,066,667 | 133,333 U |
> | Master budget 80,000 | $15.00 | 1,200,000 | 0 |
>
> With practical capacity, the $240,000 variance measures the **cost of unused capacity** (20,000 units × $12), which management can see and act on: find new customers, rent out space, or reduce capacity.

### Why practical capacity is usually recommended (LOS D.4.i)

- **Product costs reflect only the capacity customers actually use.** Customers should not pay for unused capacity.
- **Avoids the downward demand spiral:** with master-budget capacity, a fall in demand raises the fixed cost per unit, which leads to higher prices, which reduces demand further, which raises costs again.
- **Makes unused capacity visible** as a separate cost to be managed.
- **Consistent with financial reporting principles:** IFRS (IAS 2) and US GAAP allocate fixed overhead to inventory on the basis of **normal capacity** and expense the cost of abnormally low production or idle plant instead of adding it to inventory. Using practical capacity internally applies the same idea: the cost of unused capacity is a period cost, not part of the cost of good units. Note that the GAAP/IFRS basis is normal capacity, not practical capacity. A company that uses practical capacity internally may need to adjust inventory for external reporting if the difference is material.

**Theoretical capacity** is unattainable and creates large unfavorable variances that demotivate. **Normal capacity** smooths costs across years and is useful for long-term pricing. **Master-budget capacity** gives the closest match between applied and actual costs in the year but hides unused capacity.

**Tax and reporting:** if the production-volume variance is written off to COGS, the denominator choice affects operating income only through the change in inventory. When production exceeds sales, a larger denominator (lower fixed rate) defers less fixed overhead in inventory and gives lower income. When sales exceed production, it gives higher income. When production equals sales, income is the same under any denominator. A larger denominator always gives lower inventory values under absorption costing.

## 4.8 Theory of constraints (TOC) (LOS D.4.j)

The **theory of constraints** holds that every system has at least one **constraint (bottleneck)**, a resource whose capacity is lower than the demand placed on it, and the output of the whole system is limited by that constraint. Increasing efficiency at non-bottleneck resources only builds inventory.

**TOC measures**

| Measure | Definition |
|---|---|
| **Throughput contribution (throughput margin)** | Sales revenue – **direct materials** (the only truly variable cost in the short run, under TOC) |
| **Investment (inventory)** | Materials, WIP, finished goods, R&D, equipment, buildings |
| **Operating expenses** | All other costs (including direct labor and overhead), treated as fixed in the short run |

Goal: **increase throughput** while decreasing investment and operating expenses.

**The five focusing steps**
1. **Identify** the constraint.
2. **Exploit** the constraint: get the most from it (prioritize products with the highest throughput per constraint unit, avoid idle time, inspect before the bottleneck so it does not waste time on defective units).
3. **Subordinate** everything else to the constraint: non-bottleneck resources work at the pace of the bottleneck.
4. **Elevate** the constraint: add capacity (extra shift, new machine, outsourcing) if worthwhile.
5. **Repeat:** once a constraint is broken, find the next one; do not let inertia become the constraint.

**Drum-buffer-rope (DBR):** the bottleneck is the **drum** that sets the pace; a **buffer** of inventory before the bottleneck keeps it from ever being idle; the **rope** releases materials into the process only at the rate the drum consumes them.

> **Example 4.4: Using the bottleneck**
> Al Baha Bakery's oven is the bottleneck: 2,000 hours per month. Other costs (labor, rent, utilities) are $400,000 per month and are fixed in the short run.
>
> | | Cake X | Cake Y |
> |---|---|---|
> | Selling price | $50 | $80 |
> | Direct materials | $20 | $30 |
> | **Throughput contribution per unit** | **$30** | **$50** |
> | Oven time per unit | 6 minutes (0.1 h) | 15 minutes (0.25 h) |
> | **Throughput per oven hour** | **$300** | **$200** |
> | Monthly demand | 15,000 | 6,000 |
>
> Oven hours needed for all demand: 15,000 × 0.1 + 6,000 × 0.25 = 3,000 hours > 2,000 available.
>
> **Exploit:** give priority to X (higher throughput per **bottleneck hour**, even though Y has the higher margin per unit).
> - X: 15,000 units use 1,500 hours → throughput 450,000.
> - Y: remaining 500 hours → 2,000 units → throughput 100,000.
> - Total throughput 550,000; operating income = 550,000 – 400,000 = **$150,000**.
>
> If Y were prioritized: Y 6,000 units (1,500 hours) = 300,000; X with 500 hours = 5,000 units = 150,000; total 450,000; income $50,000. The right priority adds **$100,000** per month.
>
> **Elevate:** an extra oven shift adds 200 hours for $25,000 per month. X demand is already met, so the extra hours go to Y: 200 ÷ 0.25 = 800 units × $50 = $40,000. Net gain = **$15,000** per month, so the shift is worthwhile.

**Throughput accounting vs. traditional costing:** TOC treats labor and overhead as fixed in the short run and focuses on throughput per constraint unit. It is a short-run optimization tool; ABC and full costing are more suitable for long-run pricing and product mix decisions. Throughput (super-variable) costing for inventory is described in Topic 1, §1.5.

---

## 4.9 Exam traps

1. **JIT is pull**, **MRP is push**.
2. **Overproduction** is the worst lean waste because it hides other problems.
3. JIT requires **high quality and reliable suppliers**; it uses **backflush costing**.
4. ERP uses **one integrated database**; MRP is part of ERP.
5. In make-or-buy, include only **avoidable** fixed costs and add the **opportunity cost** of capacity.
6. **Practical capacity** is attainable and recommended; theoretical capacity is not attainable.
7. Using master-budget capacity can cause the **downward demand spiral**.
8. Under TOC, throughput = sales – **direct materials only**.
9. Rank products by throughput **per unit of the constraint**, not per unit of product.
10. Improving a **non-bottleneck** resource does not increase output.

---

## Key takeaways
- SCM coordinates suppliers, production, and distribution to deliver value at the lowest total cost; information sharing reduces the bullwhip effect.
- Lean eliminates waste through value, value stream, flow, pull, and perfection; JIT is the pull production system at its heart.
- MRP plans component needs from the master schedule; ERP integrates all functions in one database.
- Outsourcing decisions compare the purchase price with avoidable costs plus opportunity costs, and weigh qualitative risks.
- The denominator capacity level affects unit costs, prices, and variances; practical capacity shows the cost of unused capacity.
- TOC maximizes throughput by exploiting, subordinating to, and elevating the bottleneck.
