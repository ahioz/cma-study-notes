# 2. Costing Systems

**Part 1 · Section D · Topic 2**
**LOS covered:** D.2.a to D.2.j

---

## 2.1 Overview: choosing a costing system (LOS D.2.d, D.2.e)

A costing system assigns costs to products and services. The right system depends on **how the product is made**:

| System | Best for | Cost accumulated by | Examples |
|---|---|---|---|
| **Job order costing** | Distinct, customized units or batches | Individual job | Printing, construction, consulting, furniture made to order, aircraft repair, law and audit firms |
| **Process costing** | Large volumes of identical units produced continuously | Department or process, then averaged over units | Cement, beverages, chemicals, flour, oil refining, pharmaceuticals |
| **Operation (hybrid) costing** | Batches of similar products that share some processes but use different materials | Materials by batch (job style), conversion costs by operation (process style) | Clothing, shoes, electronics assembly |
| **Activity-based costing (ABC)** | Overlay on any system when overhead is large and products differ in how they use support activities | Activities, then cost objects | Multi-product manufacturers, banks, hospitals, logistics firms |
| **Life-cycle costing** | Products whose costs are concentrated before or after production | Product over its whole life | Software, pharmaceuticals, cars, defense contracts |

**Strategic value (LOS D.2.d):** a costing system is not just bookkeeping. Accurate product and customer costs drive pricing, product mix, make-or-buy, customer selection, and process improvement decisions. Distorted costs lead to underpricing complex products, overpricing simple ones, and losing profitable business to competitors with better cost information.

## 2.2 Job order costing (LOS D.2.a, D.2.b)

Each job is a cost object. A **job cost record (job cost sheet)** accumulates:
- **Direct materials**, from materials requisitions.
- **Direct labor**, from labor time records.
- **Manufacturing overhead applied**, using a predetermined (budgeted) overhead rate × actual quantity of the allocation base used by the job (normal costing).

**Predetermined overhead rate = Budgeted manufacturing overhead ÷ Budgeted quantity of the allocation base**

### Cost flows in job order costing
1. Materials purchased → Raw materials inventory.
2. Direct materials requisitioned → WIP (job records); indirect materials → Manufacturing overhead control.
3. Direct labor → WIP; indirect labor → Manufacturing overhead control.
4. Actual overhead costs (utilities, depreciation, rent) → **Manufacturing overhead control** (debit).
5. Overhead applied to jobs → WIP (debit), **Manufacturing overhead allocated (applied)** (credit).
6. Jobs completed → Finished goods.
7. Jobs sold → COGS.
8. At year end, the difference between actual (control) and applied overhead is **over- or underapplied overhead**, disposed of by writing it off to COGS or prorating it (Topic 3, §3.8).

> **Example 2.1: Costing a job**
> Riyadh Print Shop budgets manufacturing overhead of $480,000 and 24,000 direct labor hours for the year: predetermined rate = **$20 per DLH**.
>
> Job 417 (500 printed catalogs) used direct materials of $3,200 and 60 direct labor hours at $25 per hour.
>
> | Cost item | Amount |
> |---|---|
> | Direct materials | 3,200 |
> | Direct labor (60 × $25) | 1,500 |
> | Overhead applied (60 DLH × $20) | 1,200 |
> | **Total job cost** | **5,900** |
> | Cost per catalog (÷ 500) | **11.80** |
>
> If the shop prices jobs at cost plus 40%, the price for Job 417 is 5,900 × 1.40 = **$8,260**.

**Benefits and limitations of job order costing (LOS D.2.e):**
- **Benefits:** gives the cost and profitability of each job; supports cost-based pricing and bidding; lets managers compare actual job costs with estimates and improve future estimates.
- **Limitations:** needs detailed records for every job (materials requisitions, labor time records), so it costs more to run than process costing; usually applies overhead with one volume-based predetermined rate, which can distort job costs when jobs use support activities differently; and produces over- or underapplied overhead that must be disposed of at period end.

**Job costing in service firms:** the same logic applies to consulting engagements, audits, and repair jobs. The main direct cost is professional labor; overhead (office rent, support staff, technology) is applied per professional hour.

## 2.3 Spoilage, rework, and scrap (LOS D.2.c)

| Term | Meaning |
|---|---|
| **Spoilage** | Units that do not meet quality standards and are discarded or sold at a reduced (disposal) value |
| **Rework** | Units that do not meet standards but are repaired and sold as good units |
| **Scrap** | Residual material with minimal sales value (offcuts, shavings) |

**Normal spoilage** is inherent in an efficient production process: it cannot be avoided in the short run and is part of the cost of good units. **Abnormal spoilage** is spoilage above the normal level, caused by inefficiency, machine breakdowns, or poor materials; it is controllable and is **recognized as a loss** in the period, not inventoried.

**Treatment in job order costing**

| Type | Accounting |
|---|---|
| Normal spoilage **specific to a job** (caused by that job's special requirements) | Net cost (cost – disposal value) **stays in that job** |
| Normal spoilage **common to all jobs** | Net cost is charged to **manufacturing overhead control** and spread over all jobs through the overhead rate (the budgeted rate already includes it) |
| **Abnormal spoilage** | Net cost is charged to **Loss from abnormal spoilage** (period expense) |

> **Example 2.2: Spoilage**
> Riyadh Print Shop's Job 418 is 1,000 brochures with total costs of $5,000 ($5 each). After inspection, 50 brochures are spoiled; they can be sold as waste paper for $1 each.
> Net cost of spoilage = 50 × $5 – 50 × $1 = **$200**.
>
> | Case | Entry | Job 418 cost for 950 good units |
> |---|---|---|
> | Normal, specific to Job 418 (the customer's special paper is hard to print) | Spoiled inventory 50; Job 418 credited 50 | 4,950 (≈ $5.21 each) |
> | Normal, common to all jobs | Spoiled inventory 50; MOH control 200; Job 418 credited 250 | 4,750 ($5.00 each) |
> | Abnormal (operator error) | Spoiled inventory 50; Loss from abnormal spoilage 200; Job 418 credited 250 | 4,750 ($5.00 each) |

**Rework** follows the same logic: normal rework specific to a job is charged to the job; normal rework common to all jobs goes to MOH control; abnormal rework is a loss. **Scrap** is usually recognized when sold, as a reduction of the specific job's cost or of MOH control (or as other revenue if immaterial).

Under ABC the same rules apply: normal spoilage is part of the cost of good output (often through the cost of the activities that cause it, such as setups or inspection), and abnormal spoilage is a period loss.

## 2.4 Process costing and equivalent units (LOS D.2.f, conceptual)

In process costing, costs are accumulated by department for a period and divided by the output of that period. Because some units are only partly complete at period end, output is measured in **equivalent units (EU)**: the number of complete units that could have been made with the work actually done.

- 1,000 units 40% complete for conversion = 400 equivalent units of conversion.
- Direct materials are often added at the **start** of the process (ending WIP is 100% complete for materials), while **conversion costs** (direct labor + overhead) are added evenly.
- **Transferred-in costs** from a prior department are treated like materials added at the start of the next department.

**The five steps of process costing**
1. Summarize the flow of physical units.
2. Compute output in equivalent units (separately for each cost category).
3. Summarize total costs to account for.
4. Compute cost per equivalent unit.
5. Assign costs to units completed and to ending WIP.

> **Example 2.3: Equivalent units (no beginning inventory)**
> The Mixing Department of Jeddah Beverages started 10,000 units in March. 8,000 units were completed and transferred out; 2,000 units remain in ending WIP, 40% complete for conversion. Materials are added at the start. Costs: direct materials $50,000; conversion costs $79,200.
>
> | | Physical units | EU materials | EU conversion |
> |---|---|---|---|
> | Completed and transferred | 8,000 | 8,000 | 8,000 |
> | Ending WIP | 2,000 | 2,000 | 800 (2,000 × 40%) |
> | **Total** | **10,000** | **10,000** | **8,800** |
>
> Cost per EU: materials 50,000 ÷ 10,000 = **$5**; conversion 79,200 ÷ 8,800 = **$9**.
> - Completed units: 8,000 × (5 + 9) = **$112,000**
> - Ending WIP: 2,000 × $5 + 800 × $9 = **$17,200**
> - Total = $129,200 = total costs ✓

**Weighted-average vs. FIFO (conceptual):** when there is beginning WIP, the **weighted-average method** combines beginning WIP costs and work with current period costs and work, so all completed units carry one average cost. The **FIFO method** separates them: equivalent units include only work done **this period** (finishing beginning WIP + units started and completed + ending WIP), and cost per EU uses current period costs only. FIFO isolates current-period performance and is better for control; weighted average is simpler. With no beginning WIP, both give the same result.

**Spoilage in process costing:** normal spoilage cost is assigned to the good units that have passed the inspection point: usually the units completed, but also ending WIP if it has passed inspection. Abnormal spoilage is a period loss. Spoiled units are counted in equivalent units up to the inspection point.

## 2.5 Activity-based costing: concepts (LOS D.2.g)

Traditional costing allocates overhead with one volume-based rate (direct labor hours or machine hours). When products differ in volume, complexity, or batch size, this **distorts** costs: high-volume simple products absorb too much overhead (**overcosted**) and low-volume complex products absorb too little (**undercosted**). This is called **cost cross-subsidization**.

**ABC** first assigns resource costs to **activities**, then assigns activity costs to cost objects based on their use of each activity.

| ABC term | Meaning |
|---|---|
| **Resource** | An economic element used to perform activities (salaries, equipment, supplies, space) |
| **Resource cost driver** | Measures the quantity of resources consumed by an activity (e.g., square meters to assign rent to activities; time surveys to assign salaries) |
| **Activity** | A task or group of tasks (setting up machines, processing purchase orders, inspecting, shipping) |
| **Activity cost pool** | The total cost of an activity |
| **Activity cost driver** | Measures how much of an activity a cost object uses (number of setups, number of orders, inspection hours) |
| **Cost object** | Product, service, customer, channel |
| **Value-added activity** | An activity customers are willing to pay for because it adds form, feature, or function (machining, assembly) |
| **Non-value-added activity** | An activity that can be eliminated without reducing value to the customer (moving, storing, waiting, rework, inspection beyond requirements) |

### The cost hierarchy

| Level | Cost varies with | Examples | Typical driver |
|---|---|---|---|
| **Unit level** | Each unit produced | Direct materials, machine power, machining | Units, machine hours |
| **Batch level** | Each batch, regardless of batch size | Setups, purchase orders, material handling, first-item inspection | Number of setups, orders, moves |
| **Product-sustaining level** | Each product line, regardless of volume | Product design, engineering changes, parts administration | Number of change orders, products, parts |
| **Facility-sustaining level** | The facility as a whole | Plant manager salary, building depreciation, security | Usually not driven by products; often not allocated, or allocated arbitrarily |

Traditional systems use unit-level bases for all overhead. Batch-level and product-sustaining costs do not vary with units, which is why traditional costing distorts the cost of low-volume products.

**Steps to implement ABC**
1. Identify activities (activity analysis).
2. Assign resource costs to activity cost pools using resource drivers.
3. Select an activity cost driver for each pool.
4. Compute an activity rate = activity cost pool ÷ total driver quantity.
5. Assign costs to cost objects = activity rate × driver quantity used.

## 2.6 ABC vs. traditional costing: calculation (LOS D.2.h)

> **Example 2.4: ABC reveals cross-subsidization**
> Qassim Pumps makes two products. Manufacturing overhead is $900,000 per year.
>
> | | Standard pump | Custom pump |
> |---|---|---|
> | Units produced | 10,000 | 1,000 |
> | Direct materials per unit | $40 | $200 |
> | Direct labor hours per unit (at $20) | 1.5 | 3.0 |
> | Machine hours per unit | 0.8 | 4.0 |
> | Number of setups | 20 | 80 |
> | Engineering change orders | 10 | 30 |
> | Selling price | $160 | $700 |
>
> **Traditional costing (plantwide rate on DLH)**
> Total DLH = 10,000 × 1.5 + 1,000 × 3 = 18,000. Rate = 900,000 ÷ 18,000 = **$50 per DLH**.
> Overhead per unit: Standard 1.5 × 50 = $75; Custom 3 × 50 = $150.
>
> **ABC**
>
> | Activity | Cost pool | Driver | Total driver | Rate |
> |---|---|---|---|---|
> | Machine setups | 300,000 | Setups | 100 | $3,000 per setup |
> | Engineering | 240,000 | Change orders | 40 | $6,000 per order |
> | Machining | 360,000 | Machine hours | 12,000 | $30 per MH |
>
> | Overhead assigned | Standard | Custom |
> |---|---|---|
> | Setups (20 / 80 × $3,000) | 60,000 | 240,000 |
> | Engineering (10 / 30 × $6,000) | 60,000 | 180,000 |
> | Machining (8,000 / 4,000 MH × $30) | 240,000 | 120,000 |
> | **Total** | **360,000** | **540,000** |
> | **Per unit** | **$36** | **$540** |
>
> **Unit cost comparison**
>
> | | Standard: traditional | Standard: ABC | Custom: traditional | Custom: ABC |
> |---|---|---|---|---|
> | Direct materials | 40 | 40 | 200 | 200 |
> | Direct labor | 30 | 30 | 60 | 60 |
> | Overhead | 75 | 36 | 150 | 540 |
> | **Total unit cost** | **145** | **106** | **410** | **800** |
> | Selling price | 160 | 160 | 700 | 700 |
> | **Margin per unit** | **15** | **54** | **290** | **(100)** |
>
> Traditional costing made the Custom pump look like the star product. ABC shows it **loses $100 per unit**, because it consumes 80% of setups and 75% of engineering with only 9% of units. The Standard pump was overcosted and probably overpriced against competitors. Management should consider raising Custom prices, charging for engineering changes, reducing setup time, or redesigning the product.

**Benefits of ABC**
- More accurate product, service, and customer costs, especially with diverse products and high overhead.
- Better pricing, product mix, and customer profitability decisions.
- Identifies **non-value-added activities** and cost drivers for **activity-based management (ABM)**: reducing activities, not just spending.
- Supports budgeting (activity-based budgeting, Section B).

**Limitations of ABC**
- Costly and time-consuming to design, implement, and maintain.
- Facility-sustaining costs still require arbitrary allocation.
- Selecting drivers involves judgment; data collection can be heavy.
- ABC product costs include fixed costs and are not automatically relevant costs for short-run decisions.
- Not required for external reporting (some ABC costs, such as nonmanufacturing activities, are not inventoriable under GAAP).

**When is ABC most useful?** High overhead relative to direct costs; products that differ greatly in volume, batch size, or complexity; overhead not driven mainly by volume; intense price competition; managers who distrust current costs (for example, the company loses bids on high-volume products and wins bids on complex ones).

**Time-driven ABC (TDABC):** a simpler variant that estimates the cost per minute of capacity for each department and the minutes each activity takes. It avoids extensive interviews and shows unused capacity.

## 2.7 ABC in service businesses (LOS D.2.i)

Service firms have few direct materials and large shared costs, so ABC is often very valuable: banks, hospitals, insurance companies, telecoms, logistics firms, and government agencies use it to cost services and customers.

> **Example 2.5: ABC in a bank**
> Gulf Commercial Bank allocated account servicing costs equally at **$16.50** per account per month. An ABC study found these activity rates: teller transaction $2.50; ATM transaction $0.40; online transaction $0.10; paper statement $1.20; e-statement $0.20.
>
> | Monthly activity | Branch customer | Digital customer |
> |---|---|---|
> | Teller transactions | 8 × 2.50 = 20.00 | 0 |
> | ATM transactions | 10 × 0.40 = 4.00 | 4 × 0.40 = 1.60 |
> | Online transactions | 0 | 60 × 0.10 = 6.00 |
> | Statement | Paper 1.20 | E-statement 0.20 |
> | **ABC cost per month** | **25.20** | **7.80** |
>
> Each account earns a net interest margin of $18.00 per month. Under the flat allocation both accounts look profitable ($1.50 each). Under ABC, the branch customer **loses $7.20** and the digital customer **earns $10.20** per month. The bank can respond with fees on teller transactions, incentives to move customers online, or account packages priced by activity.

**Challenges in services:** output is harder to define, activities are less standardized, and a larger share of costs is facility-sustaining or labor time that must be estimated through surveys or time tracking.

## 2.8 Life-cycle costing (LOS D.2.j)

**Life-cycle costing** accumulates all costs of a product over its entire life, from idea to final customer support and disposal:

| Stage | Costs |
|---|---|
| **Upstream** | Research and development, product and process design, prototypes, testing |
| **Manufacturing** | Materials, labor, overhead, purchasing, production |
| **Downstream** | Marketing, distribution, customer service, warranty, disposal and recycling |

**Why it matters**
- Traditional reporting expenses R&D and marketing in the year incurred and focuses on manufacturing costs, so product profitability over the life is not visible.
- A large share of total life-cycle cost is **committed (locked in)** at the design stage, often 80% or more, even though most costs are **incurred** later. Cost reduction efforts therefore have the most impact before production starts (design for manufacturability, target costing, value engineering).
- Pricing must recover upstream and downstream costs, not only production costs.

**Whole-life cost** (customer view) adds the costs a customer incurs after purchase: operating, maintenance, and disposal. Products with a low price but high running costs may lose to competitors with lower whole-life costs.

> **Example 2.6: Life-cycle profitability**
> Sahara Tech plans a new water purifier with expected life-cycle sales of 20,000 units at $100.
>
> | Stage | Cost |
> |---|---|
> | Research and development | 400,000 |
> | Design and testing | 100,000 |
> | Manufacturing (20,000 × $50) | 1,000,000 |
> | Marketing and distribution | 200,000 |
> | Customer service and recycling | 100,000 |
> | **Total life-cycle cost** | **1,800,000** |
>
> Life-cycle cost per unit = 1,800,000 ÷ 20,000 = **$90**; life-cycle profit = 2,000,000 – 1,800,000 = **$200,000**.
> Upstream costs (500,000) are about 28% of total cost. A pricing decision based only on manufacturing cost ($50 per unit) would hide the need to recover $800,000 of non-manufacturing costs.

---

## 2.9 Exam traps

1. Job order for **unique** jobs; process costing for **homogeneous** units; operation costing for batches sharing processes.
2. Normal costing applies overhead at a **predetermined** rate × **actual** base.
3. Normal spoilage common to all jobs goes to **MOH control**; job-specific normal spoilage stays in the job; abnormal spoilage is a **period loss**.
4. Equivalent units: materials added at the start make ending WIP **100%** complete for materials.
5. FIFO equivalent units count **current period work only**; weighted average includes beginning WIP work.
6. Traditional volume-based rates **overcost high-volume** products and **undercost low-volume, complex** products.
7. Batch-level and product-sustaining costs do **not** vary with units; facility-sustaining costs are not driven by products.
8. ABC costs are not automatically **relevant** costs; ABC is expensive to maintain.
9. Most life-cycle costs are **committed** at design even though they are **incurred** later.

---

## Key takeaways
- Choose job order, process, or hybrid costing according to the production process; costing systems have strategic value for pricing and product decisions.
- Job costing tracks DM, DL, and applied overhead by job; spoilage is normal (product cost) or abnormal (loss).
- Process costing uses equivalent units to spread period costs over complete and partly complete units.
- ABC assigns costs to activities, then to products, using the cost hierarchy, and exposes cross-subsidization.
- ABC works well in services such as banking and health care.
- Life-cycle costing captures upstream, manufacturing, and downstream costs and shows that design decisions lock in most costs.
