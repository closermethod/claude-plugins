# RFP sections

Starting text for seven common RFP sections.

## Company overview

- **Section:** Company Overview / Background
- **Template:** [Company Name] is a [Series A / Series B / Bootstrapped] [SaaS / API / platform] company headquartered in [City, Country], founded in [Year]. We serve [N] customers across [industries / geographies] including [3-5 named logos with permission]. Our product solves [problem statement] by [key differentiator]. Annual revenue: [if disclosable / 'not publicly disclosed']. Team size: [N]. Funding: [$X raised from investors A, B, C].
- **Typical length:** 150-300 words

### Common pitfalls

- Listing customer logos without permission
- Inflating team size or revenue
- Burying differentiation in jargon

## Technical architecture

- **Section:** Technical Architecture
- **Template:** Our platform is a [multi-tenant SaaS / single-tenant deployment / hybrid] built on [AWS / GCP / Azure] in [regions]. Core stack: [language: TypeScript/Python/etc.] backend services, [Postgres / Snowflake] data layer, [Kubernetes / ECS] orchestration. APIs expose [REST / GraphQL / gRPC] interfaces. Service mesh: [Istio / Linkerd / none]. Observability: [Datadog / New Relic / Honeycomb]. CI/CD: [GitHub Actions / GitLab CI / CircleCI]. Deployment cadence: [N times per day / per week].
- **Typical length:** 250-500 words

### Common pitfalls

- Vague 'enterprise architecture' without specifics
- Promising microservices when monolith is fine
- Disclosing internal IP-sensitive details

## Integrations

- **Section:** Integrations
- **Template:** We integrate natively with: [list of named integrations grouped by category, CRM (Salesforce, HubSpot), MAP (Marketo, HubSpot), data warehouse (Snowflake, BigQuery, Redshift), identity (Okta, Azure AD, Google Workspace), comms (Slack, Microsoft Teams), ticketing (Zendesk, Intercom)]. Public API: [REST / GraphQL] documented at [URL]. Webhooks supported for [events]. Custom integrations available via [Zapier / Make / Workato] or our SDK. iPaaS partners: [Workato, Tray.io, Boomi].
- **Typical length:** 200-400 words

### Common pitfalls

- Listing integrations as 'available' when they're via Zapier (not native)
- Not noting which require specific subscription tier

## Pricing

- **Section:** Pricing
- **Template:** Our pricing is tiered: [Tier 1, Starter] at $[X]/mo for [feature scope and limits]; [Tier 2, Pro] at $[X]/mo for [expanded scope]; [Tier 3, Enterprise] custom-quoted based on [seats / volume / data residency / SSO / dedicated support]. Volume discounts available at [N seats / $X annual contract value]. [Multi-year discount: 5-15%]. Payment terms: [Net 30 / Net 60 / annual prepay]. Implementation/onboarding: [included in Enterprise / one-time fee at lower tiers].
- **Typical length:** Variable; often best in a separate pricing exhibit

### Common pitfalls

- Discounting before procurement asks
- Hiding total cost (calc per seat * users)
- Not breaking out training/implementation cost

## Sla support

- **Section:** Support & SLA
- **Template:** Support tiers: [Email-only Starter / 8x5 Business / 24x7 Enterprise]. Initial response time SLA: [P1 = 1hr, P2 = 4hr, P3 = 1 business day]. Dedicated CSM: included at [Pro+ / Enterprise]. Implementation: [self-serve / guided onboarding (X hours) / dedicated implementation team]. Training: [self-serve docs + recorded videos / live training sessions / custom enablement program]. Customer Success cadence: [monthly / quarterly business reviews]. Status page: [URL]. Historical uptime: [99.97%]. Service credits per SLA breach: documented in MSA Section [N].
- **Typical length:** 200-400 words

### Common pitfalls

- Promising 24x7 you can't deliver
- Not specifying response vs resolution times
- Forgetting to include the credit calculation

## Competitive displacement

- **Section:** Why us vs incumbent
- **Template:** We understand you currently use [Incumbent Vendor]. Common reasons our customers replace [Incumbent]: (1) [pain 1, typically pricing / feature gap / vendor lock-in / poor support / outdated UI / slow innovation cadence]; (2) [pain 2]; (3) [pain 3]. Migration path from [Incumbent] is [self-serve via our import tool / managed migration in 4-8 weeks / parallel-run for 30 days]. Switching customers historically see [outcome metric] within [timeframe]. Reference customers who switched: [available under NDA].
- **Typical length:** 300-500 words

### Common pitfalls

- Disparaging the incumbent (looks unprofessional)
- Overpromising migration ease
- Not addressing data portability concerns

## References

- **Section:** Customer References
- **Template:** Reference customers willing to speak (with NDA in place): (1) [Industry] [Size] customer using us for [use case] for [N years]. Contact via [our CSM]. (2) [Industry] [Size] customer with similar profile to yours. (3) [Public case study URL] for [outcome]. Logos available with permission (request via NDA). Public reviews: [G2: 4.X stars, N reviews] [TrustRadius: top quadrant].
- **Typical length:** 150-250 words

### Common pitfalls

- Sharing reference contact info without warning the reference first
- Listing references that don't match the prospect's profile

---

Source: https://github.com/closermethod/sales-engineering-mcp (content last reviewed 2026-Q2). Outputs are structured starting templates based on publicly-documented security frameworks (SOC2, ISO 27001, HIPAA, GDPR, NIST CSF, PCI-DSS). They are NOT (a) a substitute for the actual content of your security program, (b) legal advice, (c) a certified audit attestation, (d) a guarantee of compliance. Replace bracketed placeholders with your specific facts. Have qualified security and legal counsel review before submitting any actual RFP or security questionnaire.
