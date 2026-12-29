# 4. Data Analytics and Business Intelligence

**Part 1 · Section F · Topic 4**
**LOS covered:** F.4.a to F.4.n

---

## 4.1 Big Data and its characteristics (LOS F.4.a)

**Big Data** refers to data sets so large, fast, or varied that traditional data processing tools cannot handle them effectively. It is usually described by the **four Vs**:

| V | Meaning | Example |
|---|---|---|
| **Volume** | The enormous **amount** of data generated and stored | Billions of card transactions; years of sensor readings |
| **Velocity** | The **speed** at which data are generated and must be processed, often in real time | Stock trades, website clicks, GPS signals from delivery trucks |
| **Variety** | The many **types and formats** of data | Transaction records, emails, images, videos, social media posts, sensor data |
| **Veracity** | The **quality, accuracy, and trustworthiness** of the data | Duplicate records, fake reviews, sensor errors, inconsistent sources |

A fifth V, **value**, is often added: Big Data is useful only if it produces insights that create value.

**Sources:** transaction systems, the Internet of Things (IoT) sensors, mobile devices, social media, websites, external data providers, public data.

## 4.2 Structured, semi-structured, and unstructured data (LOS F.4.b)

| Type | Description | Examples | Storage and analysis |
|---|---|---|---|
| **Structured** | Organized in a predefined format of rows and columns with defined data types | General ledger entries, sales tables, payroll records | Relational databases; SQL |
| **Semi-structured** | Not in fixed tables, but contains tags or markers that organize elements | XML and JSON files, email (header fields plus free text), XBRL financial reports, log files | NoSQL databases, parsers |
| **Unstructured** | No predefined model or organization | Free text documents, contracts, social media posts, images, audio, video | Data lakes; NLP, computer vision |

Most of the world's data are unstructured, which is why text analytics and AI are increasingly important.

## 4.3 From data to action (LOS F.4.c)

Data create value only when they lead to better decisions and actions:

| Stage | Meaning | Example (a retail chain) |
|---|---|---|
| **Data** | Raw, unprocessed facts | Point-of-sale records of every item sold |
| **Information** | Data organized and summarized to have meaning | Sales by store and product this month vs. last year |
| **Knowledge** | Understanding of patterns and relationships from information and experience | Sales of cold drinks rise sharply above 35°C and on weekends |
| **Insight** | A new, actionable understanding that answers "so what?" | Stores near the corniche run out of cold drinks on hot weekends, losing an estimated 6% of drink sales |
| **Action** | A decision taken based on the insight | Increase deliveries to those stores on Fridays when hot weather is forecast |

**Decision** and **action** close the loop; results are then measured, generating new data.

## 4.4 Opportunities and challenges of Big Data (LOS F.4.d)

| Opportunities | Challenges |
|---|---|
| Better understanding of customers (personalization, churn prediction) | Data quality and veracity problems |
| Improved forecasting and planning | Privacy, consent, and regulatory compliance |
| Real-time monitoring of operations and risks | Cybersecurity risk of large concentrated data stores |
| Fraud detection and continuous auditing | Cost of infrastructure and tools |
| New products, services, and business models | Shortage of skilled data professionals |
| Cost reduction through process optimization | Integrating data from many sources and formats |
| Competitive advantage from unique data | Risk of bias and misleading correlations ("correlation is not causation") |
| | Information overload; difficulty turning analysis into action |

## 4.5 Data as a strategic asset (LOS F.4.e)

Organizations increasingly treat data as a **strategic asset**, comparable to physical or financial assets, because data:
- Supports competitive advantage (unique customer data, proprietary analytics).
- Improves decisions throughout the value chain.
- Can be **monetized** directly (selling data or data-based services) or indirectly (better targeting, pricing, risk management).
- Has value that can be lost through poor quality, breaches, or misuse.

Treating data as an asset requires **data governance** (Topic 2): ownership, quality standards, security, life cycle management, and measurement of its value. Note that most internally generated data does not appear on the balance sheet under current accounting standards, even when it is very valuable.

## 4.6 Business intelligence (BI) (LOS F.4.f)

**Business intelligence (BI)** is the set of technologies, processes, and practices for collecting, integrating, analyzing, and presenting business data to support better decisions.

**BI components**
- **Data sources:** ERP, CRM, spreadsheets, external data.
- **Data integration** (ETL) into a **data warehouse** or data marts (Topic 1).
- **Analysis tools:** OLAP, queries, statistical analysis, data mining.
- **Presentation:** reports, **dashboards**, scorecards, data visualization, alerts.
- **Self-service BI:** tools that allow business users (not only IT) to build their own reports and visualizations.

BI traditionally focuses on **descriptive and diagnostic** analysis (what happened and why), while **advanced analytics** adds predictive and prescriptive analysis (§4.12).

## 4.7 Data mining (LOS F.4.g)

**Data mining** is the process of discovering useful **patterns, relationships, and anomalies** in large data sets using statistical, mathematical, and machine learning techniques.

| Technique | What it finds | Example |
|---|---|---|
| **Classification** | Assigns items to **predefined** categories | Whether a loan applicant will default (yes/no) |
| **Clustering** | Groups similar items **without predefined** categories | Customer segments based on buying behavior |
| **Association (market basket analysis)** | Items that occur together | Customers who buy printers often buy paper within a week |
| **Regression** | Relationship between variables to predict a numeric value | Predicting sales from price and advertising |
| **Anomaly (outlier) detection** | Unusual items that differ from the norm | Unusual journal entries, duplicate payments, fraudulent claims |
| **Sequence / time-series analysis** | Patterns over time | Seasonal demand patterns |
| **Text mining** | Patterns in unstructured text | Themes in customer complaints |

## 4.8 Challenges of data mining (LOS F.4.h)

- **Data quality:** incomplete, inaccurate, or inconsistent data produce misleading patterns.
- **Spurious correlations:** with enough variables, some will appear related by chance.
- **Overfitting:** models that fit historical data too closely fail on new data (§4.11).
- **Privacy and ethics:** use of personal data; discriminatory outcomes from biased data.
- **Complexity and interpretability** of models.
- **Scalability and cost** of processing large data sets.
- **Skills:** need for both technical and business expertise.
- **Turning results into action:** patterns must be relevant and actionable.

## 4.9 Analytics as an iterative process: art and science (LOS F.4.i)

Data analytics is **iterative**: analysts rarely get the right answer on the first try. They define a question, explore data, build a model, evaluate the results, and then refine the question, data, or model, repeating the cycle.

- **Science:** rigorous methods, statistics, algorithms, testing hypotheses, validating models, documenting steps so results can be reproduced.
- **Art:** asking the right business questions, choosing which data and variables matter, interpreting results in context, judging whether a pattern makes business sense, and communicating findings persuasively.

Good analysts combine technical skill with **business understanding, skepticism, and communication**.

## 4.10 Structured Query Language (SQL) (LOS F.4.j)

**SQL** is the standard language for working with relational databases. The main parts of a query:

| Clause | Purpose |
|---|---|
| `SELECT` | Columns (fields) to return; can include calculations and aggregate functions (`SUM`, `COUNT`, `AVG`, `MIN`, `MAX`) |
| `FROM` | Table(s) to use |
| `JOIN ... ON` | Combine rows from related tables using keys (`INNER JOIN` returns matching rows only; `LEFT JOIN` returns all rows of the left table plus matches) |
| `WHERE` | Filter **rows** before grouping |
| `GROUP BY` | Group rows to compute aggregates per group |
| `HAVING` | Filter **groups** after aggregation |
| `ORDER BY` | Sort results (`ASC` or `DESC`) |

Other commands: `INSERT` (add rows), `UPDATE` (change rows), `DELETE` (remove rows), `CREATE TABLE` (define structure).

> **Example 4.1: SQL queries**
> Using the Customers and Invoices tables of Hail Office Supplies (Topic 1, Example 1.1):
>
> **Query 1: invoices above $5,000 in March 2026, largest first**
> ```sql
> SELECT Invoice_No, Customer_ID, Amount
> FROM Invoices
> WHERE Amount > 5000
>   AND Date BETWEEN '2026-03-01' AND '2026-03-31'
> ORDER BY Amount DESC;
> ```
> Result: 5001 (C101, 12,400), 5003 (C101, 8,600).
>
> **Query 2: total sales by customer name, only customers with total above $10,000**
> ```sql
> SELECT c.Name, SUM(i.Amount) AS Total_Sales
> FROM Customers c
> INNER JOIN Invoices i ON c.Customer_ID = i.Customer_ID
> GROUP BY c.Name
> HAVING SUM(i.Amount) > 10000;
> ```
> Result: Najd Clinics, 21,000. (Jouf Schools, with 3,150, is excluded by `HAVING`.)
>
> **Query 3: customers whose invoices exceed their credit limit in total (audit test)**
> ```sql
> SELECT c.Customer_ID, c.Credit_Limit, SUM(i.Amount) AS Billed
> FROM Customers c
> JOIN Invoices i ON c.Customer_ID = i.Customer_ID
> GROUP BY c.Customer_ID, c.Credit_Limit
> HAVING SUM(i.Amount) > c.Credit_Limit;
> ```

**Use in auditing and analysis:** SQL lets accountants test entire populations: duplicate invoices (same vendor, amount, and date), payments on weekends, entries posted by unauthorized users, gaps in sequences.

## 4.11 The data mining process and model fit (LOS F.4.k, F.4.l)

A widely used process model is **CRISP-DM (Cross-Industry Standard Process for Data Mining)**:

| Phase | Activities |
|---|---|
| **1. Business understanding** | Define the business objective and success criteria; translate into an analytics problem |
| **2. Data understanding** | Collect initial data; describe and explore it; check quality |
| **3. Data preparation** | Select, clean, transform, and integrate data (preprocessing, Topic 2); usually the longest phase |
| **4. Modeling** | Select techniques (classification, regression, clustering); build and tune models |
| **5. Evaluation** | Assess model results against business objectives; review the process; decide whether to deploy |
| **6. Deployment** | Put the model into use (reports, scoring systems, decision rules); monitor and maintain |

The process is **iterative**: evaluation often sends the team back to earlier phases.

### Model fit: overfitting and underfitting (LOS F.4.l)

| Problem | Meaning | Symptom |
|---|---|---|
| **Underfitting** | The model is **too simple** to capture the real pattern | Poor performance on both training data and new data |
| **Good fit** | The model captures the real pattern but not the noise | Similar, good performance on training and new data |
| **Overfitting** | The model is **too complex** and learns the noise and random quirks of the training data | Excellent performance on training data, poor performance on new data |

**How to detect and prevent overfitting**
- Split data into a **training set** (to build the model), a **validation set** (to tune it), and a **test (holdout) set** (to measure performance on unseen data); or use **cross-validation**.
- Prefer simpler models when performance is similar (parsimony).
- Use more data; limit the number of variables; apply regularization techniques.

> **Example 4.2: Detecting overfitting**
> Asir Bank builds two models to predict loan defaults:
>
> | Model | Accuracy on training data | Accuracy on test data |
> |---|---|---|
> | A (simple logistic regression, 8 variables) | 84% | 82% |
> | B (very deep decision tree, 120 variables) | 98% | 71% |
>
> Model B is **overfitted**: it memorized the training data, including noise, and generalizes poorly. Model A should be preferred.

## 4.12 Types of analytics (LOS F.4.m)

| Type | Question answered | Techniques | Example |
|---|---|---|---|
| **Descriptive** | What happened? | Reports, dashboards, summary statistics, data visualization | Sales fell 8% in Q2 |
| **Diagnostic** | Why did it happen? | Drill-down, variance analysis, correlation, root-cause analysis | The fall came from two regions where a competitor cut prices |
| **Predictive** | What is likely to happen? | Regression, time-series forecasting, machine learning, classification | Without action, sales will fall another 5% in Q3 |
| **Prescriptive** | What should we do? | Optimization, simulation, decision models, recommendation engines | Lower prices by 4% in the two regions and increase promotion; this maximizes expected profit |

The types increase in **complexity and value**: descriptive analytics is most common; prescriptive analytics provides the most direct guidance for decisions.

## 4.13 Clustering vs. classification (LOS F.4.n)

| | Classification | Clustering |
|---|---|---|
| Learning type | **Supervised** (training data have known labels) | **Unsupervised** (no labels) |
| Goal | Assign new items to **predefined** classes | Discover **natural groupings** in data |
| Output | Predicted class for each item (e.g., "fraud" / "not fraud") | Groups of similar items, which analysts then interpret and name |
| Example techniques | Decision trees, logistic regression, neural networks, k-nearest neighbors | k-means clustering, hierarchical clustering |
| Business examples | Approving or rejecting credit; flagging suspicious transactions; predicting customer churn (yes/no) | Customer segmentation; grouping stores with similar sales patterns; identifying unusual groups of expense claims |

---

## 4.14 Exam traps

1. The four Vs: **volume, velocity, variety, veracity** (veracity = data quality and trustworthiness).
2. XML, JSON, XBRL, and email are **semi-structured**; images and free text are **unstructured**.
3. Chain: **data → information → knowledge → insight → action**.
4. **WHERE** filters rows before grouping; **HAVING** filters groups after aggregation.
5. **CRISP-DM** order: business understanding, data understanding, data preparation, modeling, evaluation, deployment.
6. **Overfitting** = great on training data, poor on new data; detect with a **holdout test set**.
7. **Descriptive** (what happened), **diagnostic** (why), **predictive** (what will happen), **prescriptive** (what to do).
8. **Classification** is supervised with predefined classes; **clustering** is unsupervised.

---

## Key takeaways
- Big Data is characterized by volume, velocity, variety, and veracity, and comes in structured, semi-structured, and unstructured forms.
- Data must be turned into information, knowledge, and insight, and then into action, to create value.
- Data is a strategic asset that needs governance; BI and data mining extract patterns and support decisions.
- SQL lets accountants query and test complete data sets.
- CRISP-DM structures data mining projects; models must be validated on unseen data to avoid overfitting.
- Analytics progresses from descriptive and diagnostic to predictive and prescriptive; classification and clustering serve different purposes.
