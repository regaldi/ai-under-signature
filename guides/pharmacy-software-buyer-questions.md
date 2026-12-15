# Pharmacy and 503B software: what to ask a vendor

Short answers to the questions that come up when a compounding pharmacy or a 503B outsourcing facility buys software. Each section ends with a link to the full practice note on regaldi.ai, where the primary sources are cited line by line.

General information, not legal or regulatory advice. Each facility remains responsible for its own compliance.

---

## 1. Is the software built for 503A or for 503B?

Sections 503A and 503B of the Federal Food, Drug, and Cosmetic Act describe two kinds of compounding operations. The difference runs through the data model of the software.

| Dimension | 503A compounding pharmacy | 503B outsourcing facility |
|---|---|---|
| Compounds for | An identified patient, on a prescription | Without patient-specific prescriptions; may distribute across state lines at scale |
| Unit of record | The prescription and the dispensing event | The batch and its electronic batch record |
| Primary oversight | State Board of Pharmacy | FDA, under cGMP (21 CFR Parts 210 and 211) |
| Practice standards | USP General Chapters <795>, <797>, <800> | Current Good Manufacturing Practice |
| Dating | Beyond-Use Date under USP <795> and <797> | Expiration dating supported by stability under cGMP, with BUD provisions where applicable |
| Traceability | Prescription to patient; component lots supporting recall | Lot genealogy in both directions: component lot to unit shipped, unit to every input |
| Release | Pharmacist final verification under the pharmacy's permit | Quality-unit release with documented signatures and segregation of duties |

**Where projects go wrong.** Carrying a 503A model into a 503B build. A dispensing system tracks prescriptions. An outsourcing facility needs a manufacturing record: a Master Formulation Record under change control, an electronic batch record whose phases gate on their checks, environmental monitoring bound to the session it covers, and an audit trail that satisfies 21 CFR Part 11. The reverse error also costs money: full cGMP recordkeeping imposed on a 503A pharmacy the law does not require it of.

**Ask the vendor:**

1. Which section does the data model assume, 503A or 503B, and where is that visible in the record structure?
2. For 503B: where does the electronic batch record live, and what stops a phase from advancing on an open requirement?
3. For 503A: how is the Beyond-Use Date assigned, shown at the point of pick, and escalated as it approaches?
4. When a recall question arrives, is the answer a query or a reconstruction from paper?

Full note: [503A vs 503B: what changes for the software](https://regaldi.ai/notes/503a-vs-503b-software/) · FDA: [human drug compounding laws](https://www.fda.gov/drugs/human-drug-compounding/human-drug-compounding-laws)

---

## 2. What does 21 CFR Part 11 actually require of an audit trail?

One provision, [21 CFR 11.10(e)](https://www.ecfr.gov/current/title-21/chapter-I/subchapter-A/part-11/subpart-B/section-11.10): secure, computer-generated, time-stamped audit trails that independently record the date and time of operator entries and actions that create, modify or delete electronic records. Record changes shall not obscure previously recorded information.

| Word in the rule | What it means for software |
|---|---|
| Secure | Neither an operator nor an administrator can quietly amend or delete trail entries |
| Computer-generated | The system writes the entry as a side effect of the action. Nobody has to remember to log |
| Time-stamped | The time comes from the system, not from a field the operator types |
| Independently record | There is no path through the system that leaves no entry |
| Shall not obscure | A correction adds a new entry beside the old one. The prior value stays readable |

Part 11 does not name a technology. It does not require blockchain or any particular database. A hash chain is one defensible way to make alteration detectable. The honest term is **tamper-evident**. No system can truthfully promise tamper-proof.

No software makes a facility Part 11 compliant, because most of Part 11's controls are procedural and belong to the facility.

**Ask the vendor to show, not tell:**

1. The trail entry for a record I just changed. Does it carry who, what, when and the prior value?
2. An attempt to update or delete a trail entry as an administrator. What refuses it, the application or the database?
3. A walk of the chain. Is there a built-in verification that detects a broken link?
4. An export of the trail for an inspector. Is it human-readable and complete?

Full note: [What Part 11 actually requires of an audit trail](https://regaldi.ai/notes/part-11-audit-trail/)

---

## 3. The vendor says "validated". What should that mean?

GAMP 5 is the pharmaceutical industry's working framework for computerized system validation. The deeper the system's novelty and risk, the deeper the validation.

| GAMP 5 category | What it is | Validation depth |
|---|---|---|
| 3 · Non-configured | Off-the-shelf product used as installed | Lightest: verify installation and intended use |
| 4 · Configured | A product configured to the process | Verify the configuration against requirements |
| 5 · Custom | Software written for the operation | Full lifecycle: the buyer's process is the specification |

A Category 5 package includes a User Requirements Specification, functional and design specifications, qualification protocols (IQ, OQ, PQ), a traceability matrix and a supplier assessment.

**Authored or executed.** A validation package exists in two states. *Authored* means the protocols and specifications are written against the system. *Executed* means the facility has run them, recorded the results and resolved the deviations. Execution belongs to each facility and precedes regulated use. A vendor who says "validated" without saying which state, and for which facility, has not told you much.

Computerized system validation is not FDA approval, clearance or inspection, and it does not transfer between facilities.

Full note: [GAMP 5 Category 5: validating custom-built pharmacy software](https://regaldi.ai/notes/gamp-5-category-5-custom-software/) · ISPE: [GAMP 5, second edition](https://ispe.org/publications/guidance-documents/gamp-5-guide-2nd-edition)

---

## 4. Can the pharmacy record and transcribe calls?

Three bodies of law meet on one phone line.

| Law | The question it asks | What follows |
|---|---|---|
| HIPAA | What is the recording? | A recorded patient call held by a pharmacy is protected health information, and the pharmacy is the covered entity. A vendor that hosts or processes recordings belongs under a business associate agreement |
| State law | Who must consent to recording? | Most states accept one-party consent. A significant minority, Florida and California among them, require all parties to consent |
| TCPA | May an artificial voice place this outbound call? | The FCC has confirmed that AI-generated voices are artificial voices. Calls placed with one require the consent the statute prescribes |

**What the software should provide:** consent as a setting the pharmacy controls, with the captured consent stored against the contact. The transcript bound to the interaction record, not kept in a side tool. A retention period the pharmacy sets. Access by role, logged.

No software makes a pharmacy HIPAA-compliant. The software provides the mechanism. The pharmacy, as the covered entity, decides the policy and owns the obligation.

Full note: [HIPAA and call recording in a pharmacy](https://regaldi.ai/notes/hipaa-call-recording-pharmacy/)

---

## 5. Which tasks stay with the pharmacist?

In Florida, the list of tasks that may not be delegated to a pharmacy technician includes the final check of dosage and directions, prospective drug review and patient counseling. See [Rule 64B16-27.420, F.A.C.](https://www.flrules.org/gateway/RuleNo.asp?id=64B16-27.420) Software can prepare the context around each of these and record the outcome. It should not perform the professional act, and it should never override or dismiss a drug utilization review alert.

In Regaldi's process map for pharmacies, 38 recurring processes are listed. The software runs 22 with a person confirming or signing, prepares 12 for a person to decide, and leaves 4 with the pharmacist. See [process maps by profession](../reference/process-maps-by-profession.md) and [regaldi.ai/industries/pharmacies](https://regaldi.ai/industries/pharmacies/).

---

## More practice notes

- [What an electronic batch record must hold under 21 CFR 211.188](https://regaldi.ai/notes/electronic-batch-records-211-188/)
- [Controlled-substance reconciliation under 21 CFR 1304](https://regaldi.ai/notes/controlled-substance-reconciliation-compounding/)
- [USP <797> documentation: where errors actually happen](https://regaldi.ai/notes/usp-797-documentation-errors/)
- [All practice notes](https://regaldi.ai/notes/)

---

## Where Regaldi fits

Regaldi builds pharmacy systems to order, through an implementation. Regaldi Herald is a CRM for the dispensing pharmacy, in production at a compounding pharmacy since 2025. Regaldi Ledger is an ERP for 503B sterile production: built, with a GAMP 5 Category 5 validation package authored, and awaiting facility activation. Regaldi is a software and implementation practice. It is not an FDA-approved or FDA-inspected entity and does not practice pharmacy.

An engagement starts with a diagnostic of one workflow. [Request a diagnostic discussion](https://regaldi.ai/pricing/?utm_source=github&utm_medium=referral&utm_campaign=field-guide) or write to office@regaldi.ai. Please do not send patient information.

*Published by Regaldi LLC. Last reviewed: 2026-12-15.*
