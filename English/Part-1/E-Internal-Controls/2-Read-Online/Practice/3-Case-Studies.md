# Part 1 · Section E: Case Studies (CBQ Format)

**Internal Controls · 3 cases**

Each case gives a scenario with exhibits, followed by tasks of different types. Allow about **25 to 30 minutes per case**. Try all tasks before reading the solutions at the end.

---

## Case 1: Najran Building Supplies (purchasing fraud and segregation of duties)

Najran Building Supplies is a growing distributor with annual purchases of about $40 million. An internal audit found that an accounts payable clerk paid **$186,000** over 18 months to a fictitious vendor, "Al Wadi Trading," whose bank account belonged to the clerk's brother.

**Exhibit 1: How the purchasing and payment process works**
1. Branch managers phone orders to suppliers; written purchase orders are prepared only for orders above $20,000.
2. Warehouse staff receive goods and sign the supplier's delivery note; no separate receiving report is prepared.
3. The AP clerk (one of two) can **add new vendors** to the vendor master file, **enter invoices**, and **prepare payment runs**.
4. The finance manager approves the payment run by reviewing the total amount only, and releases the electronic payment.
5. The same AP clerk reconciles the AP subledger with the general ledger each month.
6. The clerk had not taken a vacation in three years and was known to be under financial pressure.

**Exhibit 2: Proposed controls**

| Control | Annual cost |
|---|---|
| (a) Vendor master file changes require independent approval by the procurement manager; AP clerks lose access to the vendor master file | 18,000 |
| (b) Monthly data analytics comparing vendor bank accounts and addresses with employee records, plus a report of new vendors | 6,000 |
| (c) Three-way matching of purchase order, receiving report, and invoice before payment for all purchases | 4,800 |

Management estimates that, without changes, there is a **30%** annual probability of a fraud loss of about **$250,000**. With all three controls, the probability would fall to **3%**.

**Tasks**

**1.1 (Judgment).** Identify four control weaknesses in Exhibit 1 that allowed the fraud.

**1.2 (Matching).** Classify each proposed control in Exhibit 2 as preventive or detective.

**1.3 (Numeric entry).** Calculate the expected annual net benefit of implementing all three controls.

**1.4 (Multiple choice).** Which element of the fraud triangle does control (a) address most directly?
- A. Pressure
- B. Rationalization
- C. Opportunity
- D. Incentive

**1.5 (Judgment).** Recommend how duties in the purchasing and payment cycle should be divided among the procurement manager, warehouse, AP clerks, finance manager, and controller.

---

## Case 2: Gulf Pharma Holdings (SOX assessment and audit opinions)

Gulf Pharma Holdings is listed in the United States and is an accelerated filer. Overall materiality for the financial statements is **$2,000,000**. The year-end assessment of internal control over financial reporting (ICFR) found four issues.

**Exhibit 1: Findings**

| # | Finding |
|---|---|
| 1 | The control over revenue cutoff (review of shipments in the last five days of the year) was not performed in two of the last three months. The external auditor found sales of **$3,100,000** recorded in the wrong year; management corrected them. |
| 2 | The quarterly review of user access to the ERP system was not performed for one quarter. Testing found no inappropriate access, and detective controls over journal entries operated effectively. |
| 3 | Bank reconciliations were completed and reviewed, but in three months the review took place 10 days after the company's deadline. No errors were found. |
| 4 | The CFO posted a manual journal entry of **$2,600,000** to reduce an accrued liability without any review. The external auditor found the entry was not supported, and it was reversed. |

**Exhibit 2: Audit planning data for revenue**
- Acceptable audit risk: 5%.
- Inherent risk: 70%.
- Before the findings, the auditor planned to assess control risk at 40%.

**Tasks**

**2.1 (Matching).** Classify each finding as a control deficiency, significant deficiency, or material weakness, and explain briefly.

**2.2 (Multiple choice).** Assuming all misstatements were corrected, the auditor's opinions will most likely be:
- A. Unmodified on the financial statements and unmodified on ICFR
- B. Unmodified on the financial statements and adverse on ICFR
- C. Qualified on the financial statements and adverse on ICFR
- D. Adverse on both

**2.3 (Numeric entry).** Calculate the acceptable detection risk for revenue (a) as originally planned and (b) after the auditor decides not to rely on revenue controls (control risk 100%). Explain the effect on the audit.

**2.4 (Judgment).** Which SOX sections require the CEO and CFO, and management, to report on these issues, and what must be disclosed?

**2.5 (Judgment).** Describe a remediation plan for Finding 4, including how management will know that it has been remediated.

---

## Case 3: Qassim Online Market (IT controls, backups, and recovery)

Qassim Online Market runs an e-commerce platform that handles about **400 customer orders per hour** around the clock. On Wednesday at 14:30 a ransomware attack encrypted the order database.

**Exhibit 1: Backup arrangements**
- Full backup every Friday at 23:00; **differential** backups every night at 23:00.
- Database transaction logs replicated to an immutable cloud store every 4 hours (00:00, 04:00, 08:00, 12:00, 16:00, 20:00).
- Company policy: recovery point objective (RPO) **4 hours**; recovery time objective (RTO) **8 hours**.

**Exhibit 2: Order entry problems found last month**
1. A customer entered quantity "-3" and received a refund.
2. Orders were accepted with postcodes that do not exist.
3. A clerk keyed customer account 40917 as 49017 and charged the wrong customer.
4. An order for 500 units of an item normally bought in ones and twos went through.

**Exhibit 3: Disaster recovery options**

| Option | Annual cost | Recovery time |
|---|---|---|
| Cloud hot site (DR as a service) | 150,000 | 2 hours |
| Warm site | 60,000 | 36 hours |
| Cold site | 20,000 | 10 days (240 hours) |

Lost contribution during downtime: **$25,000 per hour**. Probability of a disaster disabling the main site: **4% per year**.

**Tasks**

**3.1 (Numeric entry).** Which backups are needed to restore the database, and how many orders' worth of data will be lost if the company restores (a) using the transaction logs, and (b) using only Tuesday night's differential backup? Does the company meet its RPO?

**3.2 (Matching).** Name the input control that would have prevented each problem in Exhibit 2.

**3.3 (Numeric entry and choice).** Calculate the total expected annual cost of each recovery option and recommend one, taking the RTO into account.

**3.4 (Multiple choice).** Customer card data must be sent from the website to the payment processor so that only the processor can read it. The website should encrypt the data with:
- A. The website's private key
- B. The processor's public key
- C. The processor's private key
- D. A hash function only

**3.5 (Judgment).** Identify four measures to reduce the risk of another ransomware attack and its impact.

---
---

# Solutions

## Case 1 solutions

**1.1** Weaknesses:
1. **No segregation of duties in AP:** the clerk could create a vendor (authorization of master data), enter invoices (recording), and prepare payments (effectively custody of cash through the payment run).
2. **No independent purchase authorization or receiving documentation** for most purchases: no purchase orders below $20,000 and no receiving reports, so fictitious invoices could not be matched with real orders and deliveries.
3. **Weak payment approval:** the finance manager reviewed only the total of the payment run, not the individual payees or supporting documents.
4. **Reconciliation by the same person** who records transactions: the clerk reconciled the AP subledger, so no independent check existed.
5. **No mandatory vacation or job rotation**, and red flags (financial pressure) were ignored.

**1.2**

| Control | Type |
|---|---|
| (a) Independent approval of vendor master file changes | **Preventive** |
| (b) Data analytics on vendor and employee data, new vendor report | **Detective** |
| (c) Three-way match before payment | **Preventive** (it stops payment of unsupported invoices) |

**1.3**
- Expected loss without controls = 30% × 250,000 = 75,000.
- Expected loss with controls = 3% × 250,000 = 7,500.
- Expected benefit = 67,500; total cost = 18,000 + 6,000 + 4,800 = 28,800.
- **Net benefit = $38,700 per year.**

**1.4 C.** Removing the clerk's ability to create vendors removes the opportunity to commit and conceal the fraud.

**1.5** Suggested division of duties:

| Function | Responsible party |
|---|---|
| Approve new vendors and changes to bank details (with call-back verification) | Procurement manager (no access to payments) |
| Authorize purchases (purchase orders for all purchases, with limits) | Branch managers and procurement |
| Receive goods and prepare receiving reports in the system | Warehouse |
| Match PO, receiving report, and invoice; enter invoices | AP clerks (no vendor master access) |
| Review supporting documents and approve individual payments; release payments | Finance manager (dual authorization for large payments) |
| Reconcile AP subledger with GL and review vendor master change reports | Controller (independent of AP processing) |

Also: mandatory vacations and job rotation for AP staff, and positive pay or payee name matching with the bank.

## Case 2 solutions

**2.1**

| # | Classification | Reason |
|---|---|---|
| 1 | **Material weakness** | The control failed, and the auditor found a misstatement of $3.1 million, above materiality ($2 million), that the company's controls did not detect: a reasonable possibility of material misstatement |
| 2 | **Control deficiency** (at most a significant deficiency) | A control was not performed, but compensating detective controls worked and no inappropriate access was found |
| 3 | **Control deficiency** | Late review, but the control operated and no errors occurred; low likelihood of material misstatement |
| 4 | **Material weakness** | Management override by a senior officer with no review, and an auditor-detected misstatement above materiality ($2.6 million) |

**2.2 B.** Because the misstatements were corrected, the financial statements can receive an unmodified opinion. But material weaknesses existed at year end, so ICFR was not effective, and the opinion on ICFR is adverse.

**2.3**
- (a) Planned: DR = 0.05 ÷ (0.70 × 0.40) = 0.05 ÷ 0.28 = **17.9%**.
- (b) No reliance on controls: DR = 0.05 ÷ (0.70 × 1.00) = **7.1%**.

The lower acceptable detection risk means the auditor must obtain more persuasive substantive evidence for revenue: larger samples of sales, more cutoff testing around year end, more confirmations, and testing closer to year end. The audit takes more time and costs more.

**2.4**
- **Section 302:** the CEO and CFO certify the annual (and quarterly) report, including that they have disclosed to the auditors and the audit committee all significant deficiencies and material weaknesses, and any fraud involving management. They must consider these findings before signing.
- **Section 404(a):** management's report must state that ICFR was **not effective** at year end and describe the material weaknesses (Findings 1 and 4).
- **Section 404(b):** the auditor's report includes the adverse opinion on ICFR.
- The company should disclose the nature of the material weaknesses, their effect, and its remediation plans. Findings 2 and 3 are communicated to management (and, if significant, to the audit committee) but do not need public disclosure.

**2.5** Remediation plan for Finding 4:
1. **Root cause:** no system-enforced review of manual entries made by senior officers; weak oversight of management override.
2. **Design:** the system requires independent approval (by the controller or chief accounting officer) of all manual entries above $100,000, including those posted by the CFO; the CFO's posting rights are removed or limited; the audit committee receives a quarterly report of significant manual entries and unusual adjustments to estimates.
3. **Implement and document** the new controls, train staff, and update policies.
4. **Test:** internal audit tests the controls over a sufficient period (for example, two quarters, including a quarter-end close) using inspection and reperformance.
5. **Conclude and report:** only when testing shows that the controls operated effectively over that period can management conclude that the material weakness is remediated, and report this in a later filing.

## Case 3 solutions

**3.1**
- **Restore needs:** Friday's full backup + Tuesday's differential backup (all changes since Friday) + the transaction logs replicated after Tuesday 23:00 (up to the 12:00 Wednesday replication).
- (a) With logs to 12:00: data lost from 12:00 to 14:30 = **2.5 hours** × 400 = **1,000 orders**. This is within the 4-hour RPO.
- (b) With only Tuesday's differential: data lost from 23:00 Tuesday to 14:30 Wednesday = **15.5 hours** × 400 = **6,200 orders**. This would not meet the RPO.

The immutable cloud store protects the logs from the ransomware; lost orders must be re-created from emails, payment processor records, or customers.

**3.2**

| Problem | Input control |
|---|---|
| 1. Negative quantity | **Sign check** (quantity must be positive) |
| 2. Non-existent postcode | **Validity check** against a postcode table |
| 3. Transposed account number | **Check digit** (and closed-loop verification: displaying the customer name) |
| 4. Unusually large quantity | **Limit (reasonableness) check**, with orders above the limit held for review |

**3.3**

| Option | Annual cost | Expected downtime cost (4% × hours × $25,000) | Total expected annual cost | Meets 8-hour RTO? |
|---|---|---|---|---|
| Cloud hot site | 150,000 | 2,000 | 152,000 | Yes |
| Warm site | 60,000 | 36,000 | **96,000** | No |
| Cold site | 20,000 | 240,000 | 260,000 | No |

The warm site has the lowest expected cost, but its 36-hour recovery breaks the company's **8-hour RTO**. An RTO is normally set through a business impact analysis to capture costs the hourly figure leaves out, such as customers lost permanently, regulatory exposure, and reputational damage. **Recommend the cloud hot site**: it is the only option that meets the RTO, and it costs 56,000 more per year in expected terms. If management believes the RTO is stricter than necessary, it should revisit the RTO formally rather than choose an option that breaches it.

**3.4 B.** Encrypting with the processor's public key means only the processor's private key can decrypt the data. A would allow anyone with the website's public key to read the data. C is secret to the processor. D is not encryption that can be reversed.

**3.5** Possible measures:
- Security awareness training and phishing simulations (most ransomware starts with phishing).
- Multi-factor authentication, least privilege, and removal of unnecessary administrator rights.
- Prompt patching of systems and software; endpoint detection and response; email filtering.
- Network segmentation so that an infection cannot spread from office PCs to the order database.
- Immutable or offline backups (as the logs here), the 3-2-1 rule, and regular restoration tests.
- An incident response plan, with tested procedures and contacts (legal, insurers, regulators, customers).
- Cyber insurance to share the financial impact.
