# Security framework attestations

Starting wording for SOC 2 Type II, ISO 27001, HIPAA, GDPR, NIST CSF and PCI DSS, with what each one covers.

## Soc2 type 2

- **Framework:** SOC 2 Type II
- **Issuing authority:** AICPA
- **Typical scope:** Trust Services Criteria: Security (mandatory) + optional Availability, Processing Integrity, Confidentiality, Privacy
- **Audit period:** Minimum 6 months continuous; annual recertification
- **Attestation template:** [Company Name] maintains a SOC 2 Type II report covering the Trust Services Criteria of Security[, Availability, Confidentiality]. Our most recent audit was conducted by [Auditor Firm] for the period [Start Date] to [End Date]. The full report is available under NDA on request via [Email or Vanta/Drata customer portal].

### Common questionnaire questions

- Do you have a current SOC 2 Type II report?
- What was the audit period?
- Who is the auditor?
- Are there any qualified opinions or exceptions in the report?
- How frequently is the audit performed?
- **Response pattern:** Affirmative + provide auditor + period + offer NDA-gated access. Never share publicly without NDA.
- **Typical setup time:** 12-18 months from start to first Type II report
- **Typical cost band:** $25K-$80K annual audit + $20K-$60K Vanta/Drata/Tugboat tooling

### Common pitfalls

- Sharing report without NDA, your auditor will ding you on the next audit
- Promising controls you don't have, Type II tests OPERATING effectiveness over the audit period
- Saying 'we're SOC 2' when you only have Type I (point in time), buyers will ask

## Iso 27001

- **Framework:** ISO/IEC 27001:2022
- **Issuing authority:** ISO + accredited certification body
- **Typical scope:** Information Security Management System (ISMS) covering 93 controls in Annex A
- **Audit period:** 3-year certification cycle: initial audit, surveillance audit (yearly), recertification (year 3)
- **Attestation template:** [Company Name] is certified to ISO/IEC 27001:2022. Certificate number: [Cert No]. Issued by [Certification Body Name] on [Date]. Valid through [Expiry Date]. Scope of certification: [e.g., 'design, development, and operation of [Product Name] SaaS platform']. Certificate available on request.

### Common questionnaire questions

- Are you ISO 27001 certified?
- Which version (2013 or 2022)?
- What is your scope of certification?
- Who is your certification body?
- When does it expire?
- **Response pattern:** Affirm with certificate number + scope + cert body + expiry. Always note 2022 (current) vs 2013 (legacy).
- **Typical setup time:** 9-15 months from gap analysis to certification
- **Typical cost band:** $15K-$40K cert body + $30K-$80K consultant/internal lift

### Common pitfalls

- Stating 'ISO 27001 compliant' instead of 'certified', these are different (compliance is self-declared, certification is third-party audited)
- Letting cert lapse without surveillance audits
- Scope-shrinking to pass audit then claiming full coverage in sales materials

## Hipaa

- **Framework:** HIPAA / HITECH
- **Issuing authority:** U.S. HHS Office for Civil Rights (no formal certification body, self-attested with audit support)
- **Typical scope:** Privacy Rule + Security Rule + Breach Notification Rule for Protected Health Information (PHI)
- **Audit period:** Continuous; OCR audits may occur
- **Attestation template:** [Company Name] supports HIPAA-compliant operations as a Business Associate. We sign Business Associate Agreements (BAAs) with covered entities. Our Security Rule controls include: encryption at rest (AES-256) and in transit (TLS 1.2+), access controls per least privilege, audit logging, BCP/DR, employee training, incident response plan with breach notification within 60 days. Our HIPAA program is reviewed annually by [Auditor or 'internal compliance team']. Penetration testing performed [annually/quarterly] by [Pentest Firm].

### Common questionnaire questions

- Will you sign a BAA?
- What encryption standards do you use for PHI?
- Do you have a designated HIPAA Privacy Officer?
- How are breaches notified and within what timeframe?
- What is your HIPAA training cadence?
- **Response pattern:** Affirm BAA willingness. Specify encryption + access controls + breach timeline. Note 'HIPAA-aligned' or 'HIPAA-supportive' rather than 'HIPAA-certified' (which doesn't exist).
- **Typical setup time:** 6-12 months from policy work to confident BA status
- **Typical cost band:** $10K-$30K legal + $20K-$50K technical controls + ongoing

### Common pitfalls

- Saying 'HIPAA certified', there is no such thing
- Refusing to sign BAA but processing PHI, this is the entire HIPAA violation
- Forgetting Breach Notification Rule timeline (60 days for affected individuals; immediate for media if 500+ in a state)

## Gdpr

- **Framework:** EU General Data Protection Regulation (GDPR)
- **Issuing authority:** Lead Supervisory Authority per EU member state
- **Typical scope:** All personal data of EU/EEA data subjects
- **Audit period:** Continuous; supervisory authorities can audit at any time
- **Attestation template:** [Company Name] processes personal data in compliance with the EU General Data Protection Regulation (Regulation (EU) 2016/679). We sign Data Processing Agreements (DPAs) including Standard Contractual Clauses (SCCs 2021) for cross-border transfers. Our DPA template is available at [URL]. Lead supervisory authority: [Member State DPA, typically based on EU establishment]. DPO contact: [dpo@company.com]. Personal data breach notification: within 72 hours to supervisory authority and to data subjects without undue delay where required.

### Common questionnaire questions

- Are you GDPR compliant?
- Do you have a Data Protection Officer (DPO)?
- What is your lead supervisory authority?
- Do you sign DPAs with SCCs?
- How do you handle Data Subject Access Requests (DSARs)?
- What sub-processors do you use?
- Where is data stored geographically?
- **Response pattern:** Affirm. Specify DPO/Privacy Officer. Provide SCC version (2021). List sub-processors. State data residency. DSAR turnaround 30 days standard.
- **Typical setup time:** 3-9 months from privacy program inception
- **Typical cost band:** $15K-$50K legal/DPO retainer + ongoing tooling

### Common pitfalls

- Confusing GDPR with EU-US Data Privacy Framework (DPF), they are layered, not equivalent
- Missing the 72-hour breach notification window
- Sub-processor list staleness, must be current and notified before changes
- Treating non-EU customers as EU-protected when they aren't (over-application)

## Nist csf

- **Framework:** NIST Cybersecurity Framework 2.0
- **Issuing authority:** NIST (voluntary framework, not certifiable)
- **Typical scope:** 6 functions: Govern, Identify, Protect, Detect, Respond, Recover
- **Audit period:** Self-assessed; some governments mandate alignment
- **Attestation template:** [Company Name] aligns to the NIST Cybersecurity Framework 2.0. We have mapped our security controls to NIST CSF Functions: Govern, Identify, Protect, Detect, Respond, Recover. Our current maturity tier across functions: [Tier 1 Partial / Tier 2 Risk Informed / Tier 3 Repeatable / Tier 4 Adaptive]. Detailed mapping is available under NDA.

### Common questionnaire questions

- Do you align to NIST CSF?
- What is your current maturity tier?
- Provide your CSF Profile mapping for the [Govern / Identify / Protect / Detect / Respond / Recover] functions
- **Response pattern:** Affirm alignment (NOT 'certified', CSF is not certifiable). Specify maturity tier honestly. Offer NDA-gated profile mapping.
- **Typical setup time:** 3-6 months mapping + ongoing maturity work
- **Typical cost band:** $0 (framework is free) + internal mapping effort

### Common pitfalls

- Saying 'NIST CSF certified', there is no certification
- Claiming Tier 4 maturity without continuous improvement evidence
- Mapping controls without documenting the mapping

## Pci dss

- **Framework:** PCI DSS 4.0
- **Issuing authority:** PCI Security Standards Council (audited by QSA for Level 1)
- **Typical scope:** Payment card data (cardholder data + sensitive authentication data)
- **Audit period:** Annual ROC for Level 1 (>6M transactions); SAQ for lower levels
- **Attestation template:** [Company Name] is PCI DSS [Level 1 / Level 2 / Level 3 / Level 4] compliant under version 4.0. Our most recent [Report on Compliance / Self-Assessment Questionnaire ([SAQ A / SAQ A-EP / SAQ D-Merchant / SAQ D-Service Provider])] was completed on [Date] and is valid through [Date]. QSA: [QSA firm name, if applicable]. Our Attestation of Compliance (AoC) is available on request under NDA.

### Common questionnaire questions

- Are you PCI DSS compliant?
- What level / SAQ type?
- Who is your QSA (if Level 1)?
- When does your AoC expire?
- Do you store, process, or transmit cardholder data?
- **Response pattern:** If you avoid touching card data via tokenization (e.g., Stripe Elements), say so explicitly, many companies don't need full PCI scope.
- **Typical setup time:** 6-18 months depending on level
- **Typical cost band:** $30K-$200K+ for Level 1 RoC; $5K-$30K for SAQ-D

### Common pitfalls

- Claiming PCI compliance without specifying level, 'Level 1' vs 'SAQ A' are very different
- Forgetting to renew AoC annually
- Scope-creeping into PCI when you could tokenize and stay out

---

Source: https://github.com/closermethod/sales-engineering-mcp (content last reviewed 2026-Q2). Outputs are structured starting templates based on publicly-documented security frameworks (SOC2, ISO 27001, HIPAA, GDPR, NIST CSF, PCI-DSS). They are NOT (a) a substitute for the actual content of your security program, (b) legal advice, (c) a certified audit attestation, (d) a guarantee of compliance. Replace bracketed placeholders with your specific facts. Have qualified security and legal counsel review before submitting any actual RFP or security questionnaire.
