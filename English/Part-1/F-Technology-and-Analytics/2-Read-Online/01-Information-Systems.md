# 1. Information Systems

**Part 1 · Section F · Topic 1**
**LOS covered:** F.1.a to F.1.i

---

## 1.1 The accounting information system in the value chain (LOS F.1.a)

An **accounting information system (AIS)** collects, records, stores, and processes data to produce information for decision makers. It is made up of **people, procedures, data, software, IT infrastructure, and internal controls**.

The AIS adds value to the organization's **value chain** (Section D, Topic 5) by:
- Improving the **quality and lowering the cost** of products and services (e.g., monitoring machine performance, reducing waste).
- Improving **efficiency** of operations (automating routine work such as invoicing and payments).
- Supporting better **decision making** with timely, relevant, reliable information.
- Improving **sharing of knowledge** and communication across functions.
- Making the supply chain more efficient (e.g., electronic data interchange with suppliers, vendor-managed inventory).
- Strengthening the **internal control structure** (authorizations, audit trails, segregation enforced by the system).

**Data vs. information:** data are raw facts (an invoice number, a quantity); information is data that has been organized and processed so that it is useful (aged receivables report). Useful information is **relevant, reliable, complete, timely, understandable, verifiable, and accessible**.

## 1.2 Transaction cycles and the general ledger (LOS F.1.b)

Business activities are grouped into **transaction cycles**, each with its own documents, controls, and links to the general ledger.

| Cycle | Main activities | Typical documents and records | Key controls |
|---|---|---|---|
| **Revenue (order-to-cash)** | Sales order entry, credit approval, shipping, billing, cash collection | Customer order, sales order, picking list, bill of lading, invoice, remittance advice | Credit limits, matching shipping to invoices, segregation of cash receipt and recording, lockbox |
| **Expenditure (procure-to-pay)** | Requisitioning, purchasing, receiving, approving invoices, paying suppliers | Purchase requisition, purchase order, receiving report, vendor invoice, check or payment voucher | Approved vendor list, three-way match, independent payment approval, vendor master file controls |
| **Production (conversion)** | Product design, planning and scheduling, production operations, cost accounting | Bill of materials, operations list, master production schedule, materials requisition, job time tickets | Production authorization, physical controls over inventory, standard cost variance reporting |
| **Human resources / payroll** | Hiring, training, timekeeping, payroll processing, benefits, termination | Employee master file, time cards, payroll register, pay slips, tax forms | Separate HR (authorizes employees and rates) from payroll processing and distribution; review of payroll changes |
| **Financing** | Issuing and repaying debt and equity, paying interest and dividends, investing excess cash | Loan agreements, share registers, board minutes, cash budgets | Board authorization, independent trustees and registrars, reconciliations |
| **Property, plant, and equipment (fixed assets)** | Acquisition, depreciation, maintenance, disposal | Capital expenditure requests, fixed asset register, disposal authorizations | Capital budgeting approval, asset tagging and periodic counts, approval of disposals |

**General ledger and reporting system:** every cycle sends summary journal entries to the **general ledger (GL)**. The GL and reporting system:
1. Updates the GL from cycle subsystems (and adjusting entries from the controller).
2. Posts adjusting entries (accruals, deferrals, estimates, revaluations, corrections).
3. Prepares financial statements (balance sheet, income statement, cash flows).
4. Produces managerial reports (budgets vs. actual, responsibility reports, dashboards).

**Controls over the GL:** restricted access to post entries, review of manual journal entries, reconciliation of subsidiary ledgers to control accounts, trial balance, audit trail, and a chart of accounts with consistent coding (the **chart of accounts** design determines what reports can be produced).

## 1.3 Challenges of separate (non-integrated) systems (LOS F.1.c)

Many organizations grew with **separate systems** for each function (one package for accounting, another for inventory, spreadsheets for budgeting). This causes:
- **Data redundancy:** the same data (customer addresses, product prices) stored in several places.
- **Data inconsistency:** different versions of the truth when updates are made in one system but not others.
- **Manual re-entry and interfaces:** more errors, more work, delays.
- **Difficult reporting and analysis:** combining data across systems is slow and error-prone; no single view of the customer or product.
- **Weak controls and audit trails** across systems; spreadsheets with little access control.
- **Higher IT costs:** many systems to maintain, license, and integrate.
- **Slow decision making** and closing processes.

## 1.4 Enterprise resource planning (ERP) systems (LOS F.1.d, F.1.e)

An **ERP system** integrates all business processes and functions (finance, purchasing, inventory, manufacturing, sales, HR, logistics) through **one common database** and a set of modules. (Its supply-chain role is described in Section D, Topic 4.)

**How ERP integrates the organization (LOS F.1.e)**
- **Single database:** each data element is stored once and shared by all modules.
- **Real-time updating:** a sales order entered in the sales module immediately updates inventory, production planning, receivables, and the GL.
- **Standardized processes** across locations, often based on "best practice" process designs built into the software.
- **Cross-functional workflow:** approvals move automatically through the organization.
- **Extended ERP:** links with suppliers (supply chain management), customers (customer relationship management), and partners.
- **Consolidated reporting** for multiple entities, currencies, and accounting standards.

**Benefits and costs of ERP (LOS F.1.d)**

| Benefits | Costs and risks |
|---|---|
| Single version of the truth; consistent data | High cost of software, hardware, consulting, and training |
| Real-time information for decisions | Long, complex implementation; many failures and overruns |
| Better coordination of departments and supply chain | Processes may have to change to fit the software, or costly customization is needed |
| Standardized, efficient processes; elimination of redundant data entry | Employee resistance and learning curve |
| Stronger internal controls and audit trails | Dependence on one vendor; upgrades can be disruptive |
| Faster closing and consolidated reporting | Data migration and cleansing problems |
| Scalability for growth | A failure can affect all functions at once |

**Cloud ERP** (software as a service) reduces up-front investment and provides automatic upgrades, but raises data security, availability, and vendor lock-in concerns (Topic 3).

## 1.5 Databases and database management systems (LOS F.1.f)

A **database** is a shared, integrated collection of logically related data. A **database management system (DBMS)** is the software that creates, maintains, and controls access to the database (e.g., Oracle Database, Microsoft SQL Server, MySQL, PostgreSQL).

**Data hierarchy:** character → field (attribute) → record (row) → file or table → database.

**Relational database**
- Stores data in **tables (relations)** of rows (records, tuples) and columns (attributes).
- Each table has a **primary key**: a field (or combination) that uniquely identifies each row (e.g., Customer_ID).
- A **foreign key** is a field in one table that refers to the primary key of another table, creating the relationship (e.g., Customer_ID in the Invoices table).
- Tables are linked through these keys, so data are stored once and combined through queries (usually written in **SQL**, Topic 4).

**Integrity rules**
- **Entity integrity:** every primary key is unique and not null.
- **Referential integrity:** a foreign key must match an existing primary key (an invoice cannot refer to a customer who does not exist).

**Normalization** organizes tables to reduce redundancy and avoid **anomalies**: update anomalies (changing a customer address in many rows), insert anomalies (cannot record a new customer until the customer buys something), and delete anomalies (deleting the only invoice deletes the customer's data).

> **Example 1.1: A small relational design**
> Hail Office Supplies stores sales data in three tables:
>
> **Customers**
>
> | Customer_ID (PK) | Name | City | Credit_Limit |
> |---|---|---|---|
> | C101 | Najd Clinics | Riyadh | 50,000 |
> | C102 | Jouf Schools | Sakaka | 20,000 |
>
> **Invoices**
>
> | Invoice_No (PK) | Customer_ID (FK) | Date | Amount |
> |---|---|---|---|
> | 5001 | C101 | 2026-03-02 | 12,400 |
> | 5002 | C102 | 2026-03-03 | 3,150 |
> | 5003 | C101 | 2026-03-09 | 8,600 |
>
> **Invoice_Lines** (primary key = Invoice_No + Line_No)
>
> | Invoice_No (FK) | Line_No | Product_ID | Qty | Unit_Price |
> |---|---|---|---|---|
> | 5001 | 1 | P20 | 40 | 210 |
> | 5001 | 2 | P35 | 10 | 400 |
>
> The customer's city is stored once in Customers. If Najd Clinics moves, one row changes. Referential integrity prevents an invoice for customer "C999" that does not exist. A query joining Customers and Invoices shows total sales to Najd Clinics = 12,400 + 8,600 = 21,000.

**DBMS components and functions**
- **Data dictionary:** describes each data element (name, type, size, owner, who can access it).
- **Data definition language (DDL):** creates and changes the structure (schema).
- **Data manipulation language (DML):** adds, changes, deletes data.
- **Data query language:** retrieves data (SQL SELECT).
- **Access controls, concurrency controls, backup and recovery, logging.**
- The **database administrator (DBA)** manages the database (Section E).

**Other database models:** hierarchical and network (older), object-oriented, and **NoSQL** databases (document, key-value, graph, column stores) that handle large volumes of unstructured or semi-structured data with flexible schemas.

## 1.6 Data warehouses, data marts, and data lakes (LOS F.1.g)

| | Operational (transactional) database | Data warehouse | Data mart | Data lake |
|---|---|---|---|---|
| Purpose | Run daily operations (online transaction processing, OLTP) | Analysis and reporting across the organization (online analytical processing, OLAP) | Analysis for one function or department | Store large volumes of raw data of all types for future analysis |
| Data | Current, detailed, constantly updated | Historical, integrated from many sources, cleaned, read-mostly | Subset of the warehouse (or built separately) | Raw structured, semi-structured, and unstructured data |
| Structure | Normalized | Often dimensional (star schema: fact tables and dimension tables) | Dimensional | Schema defined when the data is read ("schema on read") |
| Users | Clerks, operational staff | Analysts, managers | Department managers and analysts | Data scientists |

**Building a data warehouse:** data are **extracted** from source systems, **transformed** (cleaned, standardized, combined), and **loaded** into the warehouse (**ETL**). Some modern platforms load first and transform inside the warehouse (**ELT**).

**OLAP tools** let users analyze data in multiple dimensions (a "data cube"): **slice and dice** (look at a subset, e.g., one region), **drill down** (from yearly to monthly to daily sales), **roll up** (summarize), and **pivot** (rotate dimensions).

**Benefits:** a single, consistent source for analysis; history for trend analysis; analysis does not slow down operational systems; supports BI and data mining (Topic 4).

## 1.7 Enterprise performance management (EPM) (LOS F.1.h, F.1.i)

**Enterprise performance management (EPM)**, also called **corporate performance management (CPM)** or **business performance management (BPM)**, is a set of processes and software that help an organization **plan, budget, forecast, consolidate, report, and analyze** its performance against strategy.

**Typical EPM capabilities**
- Strategic planning and strategy maps; **balanced scorecards** and KPIs (Section C).
- **Budgeting, planning, and forecasting**, including driver-based plans and rolling forecasts.
- **Financial consolidation and close management** (intercompany eliminations, currency translation).
- **Profitability and cost management** (product, customer, channel profitability; ABC).
- **Reporting, dashboards, and analytics**; regulatory and management reporting.
- Scenario modeling and what-if analysis.

**EPM vs. ERP:** ERP records and processes **transactions** (what happened); EPM uses data from ERP and other sources to **plan, model, and evaluate** performance (what should happen and why results differ).

**How EPM supports planning and budgeting (LOS F.1.i)**
- **One integrated planning model** shared by all departments, replacing disconnected spreadsheets.
- **Driver-based budgeting:** budgets built from operational drivers (units, headcount, prices) so that changing a driver updates all related figures.
- **Rolling forecasts** and fast reforecasting when conditions change.
- **Scenario and sensitivity analysis** for strategic decisions.
- **Workflow and version control:** submissions, approvals, and audit trail.
- **Linking budgets to strategy and KPIs**, and comparing actual results with plans in real time.
- Faster **consolidation** and reporting, freeing analysts for analysis rather than data gathering.

---

## 1.8 Exam traps

1. The AIS includes **people, procedures, data, software, infrastructure, and controls**, not just software.
2. In the **expenditure cycle**, the key control is the **three-way match** (PO, receiving report, invoice).
3. In payroll, **HR authorizes** employees and pay rates; payroll processes; someone else distributes pay.
4. Separate systems cause **redundancy and inconsistency**; ERP uses **one database**.
5. A **primary key** uniquely identifies a row; a **foreign key** links to another table's primary key.
6. **Referential integrity** prevents orphan records; **normalization** prevents update, insert, and delete anomalies.
7. Data **warehouse** = integrated, historical, organization-wide; data **mart** = subset for one department; data **lake** = raw data of all types.
8. **OLTP** runs operations; **OLAP** supports analysis (drill down, slice and dice).
9. **EPM** plans and evaluates performance; **ERP** processes transactions.

---

## Key takeaways
- The AIS adds value by improving quality, efficiency, decisions, knowledge sharing, and internal control.
- Transactions flow through revenue, expenditure, production, payroll, financing, and fixed asset cycles into the general ledger.
- Separate systems create redundancy, inconsistency, and weak controls; ERP integrates processes through one database, at significant cost and risk.
- Relational databases store data in linked tables with primary and foreign keys, managed by a DBMS.
- Data warehouses, marts, and lakes support analysis without burdening operational systems.
- EPM systems integrate planning, budgeting, forecasting, consolidation, and performance reporting.
