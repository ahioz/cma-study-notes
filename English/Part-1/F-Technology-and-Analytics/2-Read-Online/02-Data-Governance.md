# 2. Data Governance

**Part 1 · Section F · Topic 2**
**LOS covered:** F.2.a to F.2.f

---

## 2.1 Data governance and data management (LOS F.2.a)

**Data governance** is the overall framework of **policies, roles, responsibilities, standards, and processes** that ensures data are managed as a valuable organizational asset: accurate, consistent, secure, available to those who need it, and used in compliance with laws and ethics. It answers: *who* can take *what* action with *which* data, *when*, and by *what* method.

**Data management** is the day-to-day execution of those policies: the technical and operational activities of acquiring, storing, integrating, protecting, and delivering data (database administration, data integration, data quality, master data management, metadata management, backup).

| | Data governance | Data management |
|---|---|---|
| Focus | Decision rights, accountability, policies, oversight | Implementation and operation |
| Question | What should be done, and who is accountable? | How is it done? |
| Typical owners | Data governance council, chief data officer, data owners | IT, database administrators, data engineers, data stewards |

**Key roles**
- **Data governance council (committee):** senior business and IT leaders who approve data policies and resolve disputes.
- **Chief data officer (CDO):** executive responsible for data strategy and governance.
- **Data owners:** business managers accountable for a data domain (e.g., the CFO for financial data, the sales director for customer data); they decide on access and quality standards.
- **Data stewards:** subject experts who maintain data definitions, quality rules, and metadata day to day.
- **Data custodians:** IT staff who store, secure, and back up the data.

**Elements of a data governance program**
- Data policies and standards (definitions, naming, formats, classification, retention).
- **Data quality** management: accuracy, completeness, consistency, timeliness, validity, uniqueness.
- **Master data management (MDM):** one authoritative version of key entities (customers, suppliers, products, chart of accounts).
- **Metadata management** and data dictionaries ("data about data").
- **Data security and privacy:** classification (public, internal, confidential, restricted), access rights, encryption, compliance with privacy laws (e.g., the EU GDPR, California CCPA, Saudi Arabia's Personal Data Protection Law).
- Data lineage (where data came from and how they were transformed).
- Monitoring and metrics (data quality scorecards).

**Benefits:** trustworthy data for decisions and reporting, regulatory compliance, lower cost of errors and rework, better analytics, and reduced risk of breaches.

## 2.2 Data governance frameworks (LOS F.2.b)

### COSO Internal Control–Integrated Framework
The COSO framework (Section E, Topic 2) applies to data through:
- **Principle 13** (information and communication): the organization obtains or generates and uses **relevant, quality information**. Quality information is accessible, correct, current, protected, retained, sufficient, timely, valid, and verifiable.
- **Principle 11:** general controls over technology (access, change management, operations).
- **Control activities** over data input, processing, and output; and **monitoring** of data quality.

### COBIT
**COBIT (Control Objectives for Information and Related Technologies)**, issued by **ISACA**, is a framework for the **governance and management of enterprise information and technology (I&T)**. COBIT 2019:
- Separates **governance** (evaluate, direct, monitor, the board's role) from **management** (plan, build, run, monitor, management's role).
- Organizes **40 governance and management objectives** into five domains:

| Domain | Area | Examples |
|---|---|---|
| **EDM** – Evaluate, Direct and Monitor | Governance | Ensure governance framework, benefits delivery, risk optimization, stakeholder engagement |
| **APO** – Align, Plan and Organize | Management | Manage strategy, enterprise architecture, budget, human resources, risk, security, **data** |
| **BAI** – Build, Acquire and Implement | Management | Manage programs, requirements, solutions, organizational change, IT changes, knowledge |
| **DSS** – Deliver, Service and Support | Management | Manage operations, service requests and incidents, problems, continuity, security services, business process controls |
| **MEA** – Monitor, Evaluate and Assess | Management | Manage performance monitoring, internal control, compliance, assurance |

- Uses a **goals cascade** from stakeholder needs to enterprise goals to alignment goals to governance and management objectives.
- Identifies **components** (processes, organizational structures, policies, information, culture, people and skills, services and infrastructure) and uses **capability levels** to assess processes.
- Is designed to integrate with other frameworks (COSO, ISO 27001, ITIL).

Other frameworks include the **DAMA-DMBOK** (data management body of knowledge), **ISO/IEC 27001** (information security management), and the **NIST Cybersecurity Framework** (identify, protect, detect, respond, recover, with "govern" added in version 2.0).

## 2.3 The data life cycle (LOS F.2.c)

The data life cycle describes the stages data pass through from creation to destruction. Controls and governance apply at every stage.

| Stage | Description | Governance and control concerns |
|---|---|---|
| **1. Data capture** | Creating or acquiring data: data entry, sensors, transactions, acquisition from outside sources | Input validation, source reliability, consent for personal data |
| **2. Data maintenance** | Processing data into usable form: cleansing, integrating, enriching, storing | Data quality rules, ETL controls, master data management |
| **3. Data synthesis** | Creating new data values by applying logic or inference to other data (e.g., computing a credit score or customer segment) | Validation of logic and assumptions, documentation |
| **4. Data usage** | Applying data to tasks: running processes, making decisions | Access rights, appropriate use, privacy restrictions |
| **5. Data analytics** | Analyzing data to find patterns, insights, and predictions | Model validation, avoiding bias and misinterpretation |
| **6. Data publication** | Sending data to a location **outside the organization** (e.g., statements to customers, filings to regulators, public reports). Once data has left the organization, it cannot be recalled | Accuracy review, confidentiality, release approvals; once published, data cannot be recalled |
| **7. Data archival** | Moving data no longer in active use to long-term storage, from which it can be restored if needed | Retention schedules, secure and retrievable storage |
| **8. Data purging** | Permanently deleting data at the end of its useful and required life | Legal retention requirements, secure deletion, legal holds |

## 2.4 Data preprocessing (LOS F.2.d)

Raw data are rarely ready for analysis. **Data preprocessing** prepares them; it often takes most of the time in an analytics project.

| Step | Purpose | Examples |
|---|---|---|
| **Data consolidation (integration)** | Combine data from multiple sources into one consistent data set | Merging sales from the ERP with web traffic and CRM data; matching customer records across systems |
| **Data cleaning (cleansing)** | Detect and correct errors and inconsistencies | Removing duplicates, fixing invalid values, handling **missing values** (delete, impute with mean or median, flag), identifying **outliers**, standardizing formats |
| **Data transformation** | Convert data into forms suitable for analysis | **Normalization/scaling** (e.g., to a 0–1 range), aggregation (daily to monthly), creating new variables (ratios, age from date of birth), encoding categories into numbers, discretization (age groups) |
| **Data reduction** | Reduce volume while keeping the information needed | Selecting relevant variables (feature selection), sampling, dimensionality reduction (combining correlated variables), aggregation |

> **Example 2.1: Preparing customer data for a churn analysis**
> Jazan Telecom combines billing data (ERP), complaints (call center system), and app usage (web logs).
> - **Consolidation:** records are matched on a standardized customer ID; 3% of records with different IDs in two systems are matched on phone number and name.
> - **Cleaning:** 1,200 duplicate customer records are merged; dates in three formats are standardized; 4% of records missing "contract start date" are imputed from the first invoice date; monthly bills above $10,000 for individual customers are investigated as possible errors.
> - **Transformation:** "tenure in months" is calculated from contract dates; monthly usage is converted into average daily minutes; contract type is coded as 0/1 variables.
> - **Reduction:** of 140 available fields, 18 are selected based on business relevance and correlation analysis; a 20% random sample is used for initial model development.

**Garbage in, garbage out:** the quality of analytics depends on the quality of the data; preprocessing decisions (e.g., how missing values are filled) should be documented because they affect results.

## 2.5 Records management and retention (LOS F.2.e)

A **record retention policy** specifies **which records** must be kept, **for how long**, in **what form**, **where**, and **how they are destroyed**. It balances legal requirements, business needs, storage costs, and privacy obligations.

**Considerations**
- **Legal and regulatory requirements:** tax laws (e.g., the US IRS generally requires records supporting a return to be kept at least three years, longer in some cases, and employment tax records four years; many other tax authorities require five to ten years), securities laws (SOX Section 802 makes destruction of records to obstruct investigations a crime; auditors keep audit workpapers seven years), labor laws, and industry rules (banking, health care).
- **Business needs:** contracts, warranties, intellectual property, historical analysis.
- **Privacy laws:** personal data must not be kept longer than necessary for its purpose (the GDPR "storage limitation" principle); people may have a right to erasure.
- **Litigation holds:** when litigation or an investigation is anticipated, normal destruction must be **suspended** for relevant records.
- **Format and accessibility:** electronic records must remain readable as technology changes (migration to new formats).
- **Secure destruction** at the end of the retention period (shredding, secure deletion), with documentation.

A **records retention schedule** lists each record type with its retention period, legal reference, owner, and disposal method.

## 2.6 Tools to protect against cyberattacks (LOS F.2.f)

| Tool | What it does |
|---|---|
| **Penetration testing** | Authorized, simulated attacks by internal or external "ethical hackers" to find exploitable weaknesses before real attackers do; can be black box (no information given), white box (full information), or gray box |
| **Vulnerability scanning and testing** | Automated tools that scan systems for known weaknesses (missing patches, misconfigurations, open ports, weak passwords); run regularly, with results prioritized for remediation |
| **Biometric authentication** | Uses physical or behavioral characteristics (fingerprint, face, iris, voice, typing pattern) to verify identity; hard to share or steal, but raises privacy concerns and cannot be changed if compromised |
| **Advanced (next-generation) firewalls** | Combine stateful inspection with deep packet inspection, application awareness, intrusion prevention, and threat intelligence (Section E, Topic 3) |
| **Access controls** | Multi-factor authentication, role-based access, least privilege, privileged access management, regular access reviews, zero-trust architecture ("never trust, always verify": every access request is authenticated and authorized, inside or outside the network) |

**Other important defenses:** encryption, endpoint detection and response, security information and event management (SIEM) systems that collect and analyze logs, patch management, email filtering, network segmentation, data loss prevention tools, security awareness training and phishing simulations, an **incident response plan** (prepare, detect and analyze, contain, eradicate, recover, learn), and cyber insurance.

**Penetration testing vs. vulnerability scanning:** scanning finds **potential** weaknesses broadly and frequently; penetration testing tries to **exploit** them to show real impact, less often and in more depth.

---

## 2.7 Exam traps

1. **Data governance** sets policies, roles, and accountability; **data management** carries them out.
2. **Data owners** are accountable business managers; **data stewards** maintain quality and definitions; **data custodians** (IT) store and protect data.
3. **COBIT** (ISACA) separates governance (**EDM**) from management (**APO, BAI, DSS, MEA**).
4. COSO **Principle 13** deals with relevant, quality information.
5. Data life cycle order: **capture, maintenance, synthesis, usage, analytics, publication, archival, purging**.
6. **Synthesis** creates new data by applying logic to existing data; **publication** sends data outside the organization and cannot be recalled.
7. Preprocessing steps: **consolidation, cleaning, transformation, reduction**.
8. **Litigation holds** override normal destruction schedules.
9. **Penetration testing** exploits weaknesses; **vulnerability scanning** identifies them.

---

## Key takeaways
- Data governance treats data as an asset, with clear decision rights, roles, and standards; data management executes them.
- COSO and COBIT provide frameworks for controlling information and technology.
- The data life cycle runs from capture to purging, with controls at each stage.
- Preprocessing (consolidation, cleaning, transformation, reduction) makes data fit for analysis.
- Record retention policies balance legal, business, and privacy requirements, with litigation holds and secure destruction.
- Penetration testing, vulnerability scanning, biometrics, advanced firewalls, and strong access controls protect against cyberattacks.
