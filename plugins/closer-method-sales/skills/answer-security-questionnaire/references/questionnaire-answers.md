# Common security questionnaire answers

Ten common questions, the ways they are phrased, and a starting answer with blanks to fill.

## Encryption at rest

### Common phrasing

- What encryption standard do you use for data at rest?
- Is data encrypted at rest?
- Do you use strong encryption algorithms?
- **Template response:** All customer data is encrypted at rest using AES-256-GCM. Encryption keys are managed via [AWS KMS / GCP KMS / HashiCorp Vault] with automatic key rotation every [90 / 365] days. Database-level encryption (e.g., RDS encryption) is also enabled as defense-in-depth.

### Placeholders to fill

- KMS provider
- key rotation cadence

### Common followups

- Who has access to encryption keys?
- How are keys rotated?
- Is there a key escrow?

## Encryption in transit

### Common phrasing

- What protocols do you use for data in transit?
- Is data encrypted in transit?
- What TLS version do you support?
- **Template response:** All data in transit is encrypted using TLS 1.2 minimum (TLS 1.3 preferred). HSTS is enforced on all customer-facing endpoints. Internal service-to-service communication uses mTLS within our [VPC / service mesh].

### Placeholders to fill

- service mesh name (Istio, Linkerd, etc.)

### Common followups

- Do you support TLS 1.0/1.1?
- Are you using strong cipher suites?
- Who manages your certificates?

## Access control least privilege

### Common phrasing

- How do you implement least privilege?
- What is your access management approach?
- Do you use role-based access control?
- **Template response:** We follow least-privilege access using role-based access control (RBAC) with [identity provider, Okta / Microsoft Entra / Google Workspace]. All employee access is provisioned via IdP groups; access is reviewed quarterly per our access review SOP. Production access is restricted to a defined on-call rotation; just-in-time elevation is logged via [PAM solution / Teleport / etc.]. SSO + MFA are mandatory for all staff and SaaS tools.

### Placeholders to fill

- IdP
- PAM solution

### Common followups

- What's your access review cadence?
- Who has admin access?
- How do you offboard?

## Vulnerability management

### Common phrasing

- How do you handle vulnerabilities?
- What is your patching cadence?
- Do you do penetration testing?
- **Template response:** We use [Snyk / Dependabot / GitHub Advanced Security] for SCA, [Trivy / AWS Inspector] for container scanning, and [Burp / OWASP ZAP] in CI for DAST. Critical CVEs are patched within 7 days; High within 30 days; Medium within 60 days; Low at next sprint. Annual third-party penetration test conducted by [pentest firm]. Most recent penetration test: [date]. Findings remediation tracked to closure with re-test.

### Placeholders to fill

- SCA tool
- pentest firm
- last pentest date

### Common followups

- What CVEs are currently open?
- Can we see your latest pentest report?
- What is your bug bounty program?

## Incident response

### Common phrasing

- What is your incident response process?
- How do you handle security incidents?
- Do you have a CSIRT?
- **Template response:** We maintain a documented Incident Response Plan aligned to NIST 800-61. Roles: Incident Commander, Comms Lead, Technical Lead, Legal/Privacy Lead. Severity levels P0-P4 with defined response SLAs (P0 within 15 min). Customer notification within [4-24 hours] of confirmed incident affecting customer data. Annual tabletop exercises conducted; most recent: [date]. Post-incident reviews are documented and shared with affected customers.

### Placeholders to fill

- customer notification window
- last tabletop date

### Common followups

- What was your last incident?
- Who is the on-call?
- What is your forensics process?

## Data retention

### Common phrasing

- How long do you retain customer data?
- What is your data retention policy?
- Can customers request deletion?
- **Template response:** Customer-controlled data is retained while the contract is active. Upon termination, customer data is deleted within [30 / 60 / 90] days unless legal hold applies. Backups follow a [N]-day retention window then are purged. Customers can request earlier deletion via [support@company / DPO contact]; deletion is confirmed in writing within [30] days per GDPR Article 17 (Right to Erasure). Audit logs retained [12-24] months for compliance.

### Placeholders to fill

- deletion window
- backup retention
- audit log retention

### Common followups

- What happens to backups after deletion?
- Do you delete from sub-processors too?
- How do you handle legal holds?

## Subprocessors

### Common phrasing

- List your sub-processors.
- Who has access to customer data?
- Do you notify before adding sub-processors?
- **Template response:** Our current sub-processor list is maintained at [URL]. Categories: cloud infrastructure ([AWS / GCP / Azure] in [regions]), monitoring ([Datadog / New Relic]), customer support tooling ([Zendesk / Intercom]), email delivery ([SendGrid / Postmark]), authentication ([Auth0 / Okta]). We provide 30 days notice before adding new sub-processors via [email subscription / DPA notification]. Customers may object to sub-processor changes via [process].

### Placeholders to fill

- sub-processor URL
- specific vendors per category
- regions

### Common followups

- Are sub-processors in EU / US?
- Do they have their own SOC 2?
- What's your DPA term with each?

## Data residency

### Common phrasing

- Where is data stored?
- Can we choose a data region?
- Do you support EU data residency?
- **Template response:** Customer data is stored in [primary region: us-east-1 / eu-west-1 / etc.]. We support customer-elected data residency in [list of available regions]. EU customer data can be hosted exclusively in EU regions ([eu-west-1 Ireland, eu-central-1 Frankfurt]) on request; cross-border transfers are governed by SCCs 2021. Backups are stored in [same / paired region]. We do NOT replicate to regions other than those agreed contractually.

### Placeholders to fill

- regions supported
- backup region

### Common followups

- Is metadata also EU-only?
- What about logs/telemetry?
- How do you handle global customers?

## Uptime sla

### Common phrasing

- What is your uptime SLA?
- What is your historical uptime?
- Do you offer service credits?
- **Template response:** We commit to 99.9% monthly uptime ([8.7 hrs/year downtime]) for [tier], escalating to 99.95% for Enterprise. Excluded: scheduled maintenance (with 7-day notice), customer-caused issues, force majeure. Service credits: [10% credit < 99.9%, 25% credit < 99.0%, 50% credit < 95%]. Status page: [status.company.com]. Historical 12-month uptime: [99.97%].

### Placeholders to fill

- SLA percentages
- credit tiers
- status page URL
- actual historical uptime

### Common followups

- What's your RTO/RPO?
- How are credits calculated?
- What about regional failures?

## Ai data usage

### Common phrasing

- Do you train AI on customer data?
- Is customer data sent to OpenAI / Anthropic?
- What is your AI data policy?
- **Template response:** We do NOT train any model, our own or third-party, on customer data. When customer data is sent to LLM providers ([Anthropic / OpenAI / Google]), we use enterprise contracts with zero-data-retention provisions ([Anthropic Workspaces / OpenAI ZDR / Google Vertex no-retention]). Customer data sent to LLM APIs is not retained beyond the request. We document each LLM provider in our DPA and update sub-processor list when models change. Customer can opt out of AI features entirely via [setting].

### Placeholders to fill

- LLM providers used
- ZDR contract status
- opt-out method

### Common followups

- Can you prove zero-retention?
- What model versions?
- Do you log prompts?

---

Source: https://github.com/closermethod/sales-engineering-mcp (content last reviewed 2026-Q2). Outputs are structured starting templates based on publicly-documented security frameworks (SOC2, ISO 27001, HIPAA, GDPR, NIST CSF, PCI-DSS). They are NOT (a) a substitute for the actual content of your security program, (b) legal advice, (c) a certified audit attestation, (d) a guarantee of compliance. Replace bracketed placeholders with your specific facts. Have qualified security and legal counsel review before submitting any actual RFP or security questionnaire.
