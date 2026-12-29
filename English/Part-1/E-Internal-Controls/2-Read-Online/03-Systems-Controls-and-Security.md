# 3. Systems Controls and Security Measures

**Part 1 · Section E · Topic 3**
**LOS covered:** E.2.a to E.2.n

---

## 3.1 Segregation of duties in the IT environment (LOS E.2.a)

Computerized systems concentrate many functions, so segregation must be built into the **IT organization** itself. The main IT functions to separate:

| Function | Responsibility | Should NOT |
|---|---|---|
| **Systems analysts** | Analyze user needs and design systems | Write production code or operate the system |
| **Application programmers (developers)** | Write, test, and change programs | Have access to live (production) data or programs, or operate the computer |
| **Computer operators** | Run the system day to day, schedule jobs | Change programs or have programming knowledge of the code |
| **Data / tape librarian** | Store and control data files, backups, and program libraries | Run programs |
| **Database administrator (DBA)** | Design, maintain, and control access to the database | Initiate transactions |
| **Security administrator** | Manage user IDs, passwords, access rights, security monitoring | Initiate or approve business transactions |
| **Data control group** | Monitor input and output, reconcile control totals, distribute output | Change data or programs |
| **End users** | Initiate and authorize transactions | Change programs or have unrestricted access to system files |

**Key principles**
- **Separate systems development from operations:** programmers must not be able to put unauthorized changes into production or access live data.
- **Separate the IT department from user departments:** IT should not initiate or authorize transactions.
- **Least privilege:** each user receives only the access needed for the job.
- **Separate environments:** development, testing, and production, with formal migration procedures.

## 3.2 Threats to information systems (LOS E.2.b)

| Threat | Description |
|---|---|
| **Input manipulation** | Entering false, altered, or unauthorized data (the most common computer fraud, because it needs little technical skill): fictitious vendor invoices, altered pay rates |
| **Program alteration** | Changing program code to commit fraud (e.g., the "salami" technique of rounding fractions of cents into an account, or a program that skips a specific account) |
| **Direct file alteration** | Changing data files directly, bypassing normal application controls (e.g., with database utilities) |
| **Data theft** | Stealing confidential data: customer lists, credit card numbers, trade secrets |
| **Sabotage** | Deliberately destroying or damaging hardware, software, or data (often by disgruntled employees); **logic bombs** that trigger destruction on a date or event |
| **Viruses** | Malicious code that attaches to programs or files and spreads when they run |
| **Worms** | Self-replicating malware that spreads across networks without attaching to files |
| **Trojan horses** | Programs that appear useful but contain hidden malicious functions (e.g., opening a back door) |
| **Theft** | Physical theft of hardware (laptops, phones, storage devices) and the data on them |
| **Phishing** | Fraudulent messages that appear to be from trusted sources to trick users into revealing credentials or installing malware; **spear phishing** targets specific people; **business email compromise** impersonates executives to order payments |

Other threats: ransomware, denial-of-service attacks, social engineering, unauthorized access by former employees, natural disasters, power failures, and errors by authorized users.

## 3.3 Systems development and change controls (LOS E.2.c)

Controls over **developing and changing systems** make sure that new or changed programs do what they should, and only that:
- A formal **systems development life cycle (SDLC)** with phases, approvals, and documentation (Section F).
- **User involvement** in defining requirements and in testing.
- **Management approval** at key stages (feasibility, design, go-live).
- **Testing** in a separate test environment: unit, system, integration, and **user acceptance testing** with test data, before conversion.
- **Documentation** of systems, programs, and procedures.
- **Program change control:** all changes are requested in writing, approved, tested, and moved into production by someone other than the programmer; changes are logged and compared periodically with authorized requests; production libraries are protected.
- **Post-implementation review** to compare actual results with expected benefits.
- **Internal audit involvement** in significant developments, to make sure controls and audit trails are designed in.

## 3.4 Physical access controls (LOS E.2.d)

Physical controls protect hardware, facilities, and storage media:
- Locating data centers in secure areas with no signs, few entrances, and no windows.
- **Access cards, PINs, biometrics** (fingerprint, iris, face recognition), security guards, and visitor logs.
- **Mantraps** (double-door entries) to prevent tailgating.
- Video surveillance and alarms.
- Environmental controls: fire suppression, temperature and humidity control, uninterruptible power supply (UPS) and generators, raised floors against flooding.
- Cable locks and asset tags for laptops; encryption of portable devices.

## 3.5 Logical access controls (LOS E.2.e)

Logical controls restrict access to **programs, data, and the database** through software:
- **User identification and authentication:** unique user IDs plus something the user **knows** (password, PIN), **has** (token, smart card, phone), or **is** (biometrics). **Multi-factor authentication (MFA)** combines two or more of these.
- **Password policies:** minimum length and complexity, periodic change or breach-based change, lockout after failed attempts, no sharing.
- **Authorization:** **access control lists** and **role-based access control** define what each user may read, write, change, or delete (least privilege).
- **Database controls:** the DBMS restricts access to tables and fields (views, subschemas); only the DBA can change the database structure.
- **Automatic log-off** of idle sessions; terminal restrictions by location and time.
- **Logs and monitoring:** recording of logins, failed attempts, and changes; review of access logs; periodic recertification of user access rights by managers.
- Prompt removal of access when employees leave or change jobs.

## 3.6 Application controls: input, processing, and output (LOS E.2.f)

**General controls** (also called IT general controls) apply to the whole IT environment: organization and SoD, systems development and change management, physical and logical access, computer operations, backup and recovery. **Application controls** apply to specific applications (payroll, sales, purchasing) and are grouped into input, processing, and output controls.

### Input controls
Input is where most errors and much fraud enter the system.

| Control | What it does | Example |
|---|---|---|
| **Field (format) check** | Each field contains the right type of characters | Letters in a numeric quantity field are rejected |
| **Validity check** | Value matches an approved list or master file | Customer number must exist in the customer master file |
| **Limit (reasonableness) check** | Value does not exceed a limit | Hours worked per week ≤ 60 |
| **Range check** | Value falls within upper and lower limits | Discount between 0% and 15% |
| **Completeness check** | All required fields are filled | An order cannot be saved without a delivery address |
| **Sign check** | Value has the right sign | Quantity received cannot be negative |
| **Check digit** | A digit calculated from the other digits detects transcription and transposition errors | See Example 3.1 |
| **Sequence check** | Documents are in order; gaps and duplicates are reported | Prenumbered invoices |
| **Batch totals** | Totals computed before input are compared with totals computed by the system | See Example 3.2 |
| **Closed-loop verification** | System displays related data for the user to confirm | Entering an account number displays the customer name |
| **Preformatted screens, drop-down lists, default values** | Reduce keying errors | Date pickers |
| **Key verification** | Data entered twice by different operators and compared | Critical data entry |

> **Example 3.1: Check digit (Luhn method)**
> A customer account base number is 5274. Working from the right, double every second digit starting with the rightmost: 4 → 8; 7 → 7; 2 → 4; 5 → 5. Sum = 8 + 7 + 4 + 5 = 24. Check digit = the amount needed to reach the next multiple of 10 = **6**, so the full account number is **52746**.
>
> When 52746 is entered, the system checks: 6 + (4 × 2 = 8) + 7 + (2 × 2 = 4) + 5 = 30, divisible by 10 → valid.
> If a clerk transposes digits and enters 25746: 6 + 8 + 7 + (5 × 2 = 10 → 1 + 0 = 1) + 2 = 24, not divisible by 10 → **rejected**.

> **Example 3.2: Batch control totals**
> An accounts payable clerk batches four vendor invoices before data entry:
>
> | Vendor number | Invoice amount |
> |---|---|
> | 1041 | 1,250.00 |
> | 2210 | 830.50 |
> | 1187 | 2,400.00 |
> | 3005 | 519.50 |
>
> - **Financial total** (a meaningful sum): 5,000.00
> - **Hash total** (a sum with no meaning, used only for control): vendor numbers 1041 + 2210 + 1187 + 3005 = **7,443**
> - **Record count:** 4
>
> After input, the system computes the same three totals. If the operator keys vendor 1187 as 1178, the financial total and record count still agree, but the hash total (7,434) does not, revealing the error.

### Processing controls
Processing controls make sure that data are processed **completely and accurately**, using the right files and programs:
- **Run-to-run (control) totals:** totals are carried from one processing stage to the next and compared.
- **Reconciliation** of control accounts with subsidiary ledgers.
- **Internal file labels** (header and trailer records) to make sure the correct file and version are used.
- **Cross-footing and zero-balance checks** (e.g., debits = credits; a clearing account should be zero after processing).
- **Database concurrency controls** (record locking) to prevent two users updating the same record at once.
- **Error logs and suspense files**, with follow-up of rejected transactions.
- **Audit trails:** logs of who did what and when, so that every transaction can be traced from source to report and back.

### Output controls
Output controls make sure that output is accurate, complete, and reaches **only authorized** recipients:
- **Reconciliation** of output totals with input and processing totals (by the data control group).
- **Review** of output by users for reasonableness.
- **Distribution controls:** lists of authorized recipients, secure printing, encrypted reports.
- **Disposal controls:** shredding of sensitive reports; secure deletion of electronic files.
- Control over **negotiable output**, such as checks: prenumbered stock kept secure, signature controls.

## 3.7 Storage controls (LOS E.2.g)

Storage controls protect data **at rest**:
- **Internal and external file labels**, version control.
- **Read-only / write-protection** of master files and program libraries.
- **Access controls** on storage systems and databases.
- **Encryption** of stored data, especially on portable devices and in the cloud.
- **Backups** (§3.12) and retention schedules.
- **Secure disposal** of storage media (wiping, degaussing, physical destruction).

## 3.8 Internet and network risks (LOS E.2.h)

Connecting to the internet exposes the organization to:
- **Malware** (viruses, worms, Trojans, ransomware, spyware) delivered through email, downloads, or infected websites.
- **Phishing and social engineering.**
- **Denial-of-service (DoS) and distributed DoS (DDoS)** attacks that overload servers.
- **Interception (eavesdropping, man-in-the-middle)** of data in transit, especially on unsecured Wi-Fi.
- **Spoofing:** forging email addresses, IP addresses, or websites.
- **Hacking** and exploitation of software vulnerabilities (e.g., SQL injection into web forms).
- **Password attacks** (brute force, credential stuffing with stolen passwords).
- **Risks from remote work, mobile devices, and cloud services.**

**Internet vs. secured transmission lines.** A secured (leased, private, or dedicated) line or a value-added network (VAN) links known parties over a channel that the organization or a trusted carrier controls, so outsiders cannot easily reach or read the traffic. The internet is a public network: data pass through many computers and networks that the organization does not control, any connected party can try to reach the organization's systems, and the sender cannot be sure who is at the other end. Interception, alteration, spoofing, and unauthorized access are therefore far more likely. Because the channel itself cannot be trusted, protection must travel with the data: this is why **encryption** (and authentication through digital signatures and certificates, §3.9) is much more necessary on the internet than on a secured line. A **VPN** gives the internet some of the protection of a private line by encrypting traffic through a "tunnel".

Responses include firewalls, encryption, antivirus and endpoint protection, patch management, MFA, intrusion detection and prevention systems, virtual private networks (VPNs), security awareness training, and penetration testing (Section F).

## 3.9 Encryption (LOS E.2.i)

**Encryption** converts readable data (**plaintext**) into an unreadable form (**ciphertext**) using an algorithm and a **key**; only someone with the correct key can decrypt it. It protects data both **in transit** and **at rest**.

| | Symmetric (private-key) encryption | Asymmetric (public-key) encryption |
|---|---|---|
| Keys | One shared secret key encrypts and decrypts | A **key pair**: a public key (shared openly) and a private key (kept secret) |
| Speed | Fast; suitable for large volumes of data | Slower |
| Main problem | Securely distributing the shared key | Need to verify that a public key really belongs to its owner |
| Typical use | Encrypting files, databases, disks | Exchanging symmetric keys securely; digital signatures |

**How asymmetric encryption is used**
- **Confidentiality:** the sender encrypts with the **recipient's public key**; only the recipient's **private key** can decrypt.
- **Digital signature (authentication and integrity):** the sender creates a **hash** (a fixed-length digest) of the message and encrypts it with the **sender's private key**; the recipient decrypts it with the sender's public key and compares it with a new hash of the message. A match proves who sent it and that it was not changed (and supports **non-repudiation**).
- **Digital certificates:** issued by a trusted **certificate authority (CA)**, they bind a public key to an identity. They underpin **TLS/HTTPS** connections to websites.

In practice, systems combine both: asymmetric encryption is used to exchange a session key, and symmetric encryption is used for the data.

**Key management** (generating, storing, rotating, revoking keys) is critical: losing keys means losing data; stolen keys make encryption worthless. Longer keys are harder to break.

## 3.10 Firewalls (LOS E.2.j)

A **firewall** is hardware and/or software that monitors and controls network traffic between a trusted internal network and untrusted networks (such as the internet), allowing or blocking traffic according to rules.

| Type | How it works |
|---|---|
| **Packet-filtering firewall** | Examines each packet's header (source and destination address, port) against rules; fast but basic |
| **Stateful inspection firewall** | Tracks the state of connections and allows packets that belong to an established, legitimate session |
| **Application-level (proxy) firewall** | Acts as an intermediary for specific applications (web, email), examining content; more secure, slower |
| **Next-generation firewall** | Combines stateful inspection with deep packet inspection, intrusion prevention, and application awareness |

- A **demilitarized zone (DMZ)** is a separate network segment between two firewalls where public-facing servers (web, email) are placed, so that a breach of these servers does not give direct access to the internal network.
- **Intrusion detection systems (IDS)** monitor traffic and alert on suspicious activity; **intrusion prevention systems (IPS)** also block it.
- Firewalls do not protect against threats that bypass them (an infected USB drive, an insider, phishing that tricks a user), so they are one layer of **defense in depth**.

## 3.11 Flowcharts (LOS E.2.k)

Flowcharts document how a system or process works, so that controls and weaknesses can be identified.

| Type | Shows |
|---|---|
| **Document flowchart** | The flow of documents and information among departments (useful for evaluating SoD) |
| **System flowchart** | The relationship among inputs, processing, storage, and outputs in a computer system |
| **Program flowchart** | The logic of a specific computer program |
| **Data flow diagram (DFD)** | The flow of data among processes, data stores, and external entities, without physical details |

**Common symbols:** document (rectangle with wavy bottom), manual operation (trapezoid), computer process (rectangle), decision (diamond), online storage / database (cylinder), off-page connector, flow lines with arrows, terminal (rounded rectangle for start or end), and file (triangle for offline storage).

**Use in control evaluation:** auditors and managers review flowcharts to see whether incompatible duties are performed by the same department, where documents are approved, where reconciliations occur, and where documents could be lost or altered.

## 3.12 Backup of data and programs (LOS E.2.l)

Data and programs must be backed up regularly and copies stored **offsite** (in a secure location away from the main site, or in the cloud), so that a fire, flood, theft, or ransomware attack does not destroy both the original and the backup.

| Backup type | What it copies | Restore requires | Trade-off |
|---|---|---|---|
| **Full** | All data | The last full backup | Slowest to create, fastest to restore, most storage |
| **Incremental** | Data changed since the **last backup of any type** | Last full + **every** incremental since | Fastest to create; slowest restore |
| **Differential** | Data changed since the **last full backup** | Last full + **the latest** differential | Middle ground |

> **Example 3.3: Restoring after a failure**
> Hafr Al Batin Bank takes a full backup every Sunday night. The server fails on Thursday morning.
> - With **incremental** backups each night from Monday to Wednesday, restoration needs Sunday's full backup + the Monday, Tuesday, and Wednesday incrementals (4 sets).
> - With **differential** backups, restoration needs Sunday's full backup + Wednesday's differential (2 sets).

**Good practices**
- The **3-2-1 rule:** keep at least three copies of data, on two different types of media, with one copy offsite.
- **Grandfather-father-son** rotation (daily, weekly, monthly backups) for older versions.
- Keep at least one copy **offline or immutable** to protect against ransomware.
- Encrypt backups and control access to them.
- **Test restorations** regularly; an untested backup may not work.
- Continuous replication (mirroring) for critical systems that cannot lose data.

## 3.13 Business continuity planning (LOS E.2.m)

A **business continuity plan (BCP)** is a plan to keep the **entire business** operating (not just IT) during and after a disruption: natural disasters, pandemics, cyber attacks, loss of a key supplier, or loss of key personnel.

**Steps**
1. **Business impact analysis (BIA):** identify critical processes and the effect of interruptions over time; set the **recovery time objective (RTO)**, the maximum acceptable time to restore a process, and the **recovery point objective (RPO)**, the maximum acceptable amount of data loss measured in time (e.g., RPO of 4 hours means backups or replication at least every 4 hours).
2. **Risk assessment** of threats and vulnerabilities.
3. **Strategies:** alternative sites, remote work, backup suppliers, cross-training, insurance.
4. **Plan documentation:** roles and responsibilities, contact lists, communication plans (employees, customers, regulators, media).
5. **Training and testing:** walkthroughs, tabletop exercises, simulations, full tests.
6. **Maintenance:** update the plan as the business changes.

## 3.14 Disaster recovery planning and recovery sites (LOS E.2.n)

A **disaster recovery plan (DRP)** is the IT part of business continuity: how to **restore IT systems, data, and communications** after a disaster.

| Recovery site | Description | Recovery time | Cost |
|---|---|---|---|
| **Hot site** | Fully equipped facility with hardware, software, network, and current (or nearly current) data; ready to run | Hours (or minutes if mirrored) | Highest |
| **Warm site** | Facility with hardware and connections but without current data and software fully loaded; needs setup | Days | Moderate |
| **Cold site** | Space with power, cooling, and wiring only; equipment must be delivered and installed | Weeks | Lowest |

Other options: **mirrored sites** (real-time duplicates of the primary site), **reciprocal agreements** with another organization (inexpensive but unreliable), and **cloud-based disaster recovery** (Disaster Recovery as a Service), which offers fast recovery without owning a second site.

> **Example 3.4: Choosing a recovery site**
> A regional payments processor estimates that downtime costs **$400,000 per day** and that the probability of a disaster disabling its data center is **5% per year**.
>
> | Option | Annual cost | Recovery time | Expected downtime cost (5% × days × $400,000) | Total expected annual cost |
> |---|---|---|---|---|
> | Hot site | 240,000 | 4 hours (0.17 day) | 3,333 | 243,333 |
> | Warm site | 90,000 | 2 days | 40,000 | **130,000** |
> | Cold site | 30,000 | 14 days | 280,000 | 310,000 |
>
> On expected cost, the warm site is cheapest. But if a two-day outage would breach regulatory requirements or cause customers to leave permanently (costs not captured in the daily estimate), the RTO set in the BIA may require a hot site. The decision depends on the RTO and RPO, not on expected cost alone.

---

## 3.15 Exam traps

1. **Programmers must not have access to production programs or live data**; operators must not change programs.
2. **Input manipulation** is the most common computer fraud.
3. A **hash total** is a meaningless sum used only for control; a **record count** counts items; a **financial total** sums amounts.
4. A **check digit** detects transcription and transposition errors in identification numbers; a **validity check** compares with a master file; a **limit check** tests an upper bound; a **range check** tests both bounds.
5. **General controls** cover the whole IT environment; **application controls** are input, processing, and output controls for specific applications.
6. Asymmetric encryption: encrypt with the **recipient's public key** for confidentiality; sign with the **sender's private key** for authentication.
7. A **DMZ** holds public-facing servers between firewalls.
8. **Incremental** restore = full + all incrementals; **differential** restore = full + last differential.
9. **Hot** site = fastest, most expensive; **cold** site = slowest, cheapest.
10. **BCP** covers the whole business; **DRP** covers IT recovery. **RTO** = time to restore; **RPO** = acceptable data loss.

---

## Key takeaways
- Segregate IT functions: development, operations, data control, security administration, and users.
- Threats range from input manipulation and program alteration to malware and phishing.
- Systems development and change controls make sure that only authorized, tested programs reach production.
- Physical and logical access controls protect facilities, programs, and data; MFA and least privilege are central.
- Input, processing, output, and storage controls protect data accuracy and completeness throughout its life.
- Encryption, firewalls, and layered defenses address internet risks.
- Backups stored offsite, business continuity plans, and disaster recovery sites allow recovery from disruptions within the required RTO and RPO.
