# WOC Track B — AI opportunity, sourcing and implementation

Group 2 · IS 3060 · Risk and Governance Lead: Aiden Kortze

## Recommendation and scope

WOC should pilot a centralized CRM queue and human-reviewed AI assistance at Sandy to improve response consistency and reduce repetitive work. Use verified inventory and repair status as supporting context; never let AI promise availability, approve refunds, or release damaged gear. This follows the proposal's substantive Track B recommendation: customer data, interactive dashboards, and responsible AI for decision making and customer support. The proposal's roster labels Track A, but its problem statement explicitly chooses Track B; this document follows the latter and the repository's current README.

The Decathlon proof of concept in [the Lab 10 evidence report](AI_Prototype_and_Outsourcing_Evidence.pdf) is a two-class image classifier (sneaker/bag) tested on two held-out Fashion-MNIST examples. It illustrates how a model can suggest a broad category for employee confirmation. At WOC, a possible analogous application is routing untagged returned gear to a review queue and supporting CRM inquiries about rentals or repairs. It does **not** demonstrate WOC inquiry classification, gear condition, safety, or customer satisfaction gains. A WOC pilot requires separate data, validation and staff approval.

## Business process and decision support

1. Consolidate phone, email, web and social inquiries into a CRM with topic, channel, timestamp, resolution and customer satisfaction fields. Use only approved inventory and repair records for status.
2. Dashboard: calculate response time by channel and topic, resolution rate and satisfaction. Prioritize frequently repeated inquiries; establish a four-week baseline before selecting pilot targets.
3. AI may suggest an inquiry category or draft a response using approved facts; send uncertain, safety-related, refund, or conflicting-status inquiries to a trained employee. The existing Lab 8 prototype demonstrates the instruction/knowledge/review pattern, not a live CRM integration.
4. A staff member checks and edits the draft before sending it; log the final disposition and corrections. Never send autonomously.

## Build, buy or outsource

| Option | Advantages | Constraints |
|---|---|---|
| Build entirely in-house | Strong control and knowledge retention | Scarce specialist capacity; slower start |
| Buy configurable CRM and outsource all customization | Faster access to platform expertise | Vendor dependency; integration, access and recurring licensing risks |
| Hybrid (recommended) | Internal accountability with targeted specialist support; configurable CRM avoids unnecessary bespoke work | Requires clear acceptance criteria, vendor review and handover |

The original Lab 10 research used Upwork searches for computer vision/image classification and image/object recognition, with observed rates of $35/hr for specialist ML engineering, $10/hr for annotation, and $130/hr for a more expensive alternative (November 17, 2026; see evidence PDF page 7). These are historical listing observations, not verified availability or quotes for WOC. Re-screen CRM/AI integration contractors for relevant portfolio, work sample, documentation, security practices, rate and references before any engagement. No candidate was hired.

Use the original budget as an illustrative starting envelope rather than a WOC quote: internal effort $7,680; specialist contracting $3,200; non-labor $1,000; subtotal $11,880; contingency 15% ($1,782); total **$13,662**. Obtain CRM licensing, integration, data migration, hosting and ongoing-support quotes before approval. Internal effort is an opportunity cost. Do not transfer Decathlon's volume, time saving or payback assumptions to WOC without measuring its baseline. Estimate annual capacity value as eligible inquiries per year × observed seconds saved / 3,600 × loaded hourly cost; subtract annual recurring costs and compare with implementation investment. Recalculate at half and full observed volume.

## Sandy implementation roadmap

| Phase | Accountable owner | Exit evidence |
|---|---|---|
| Days 1–30: baseline and design | CRM product owner and Sandy manager | Four-week support baseline, approved data fields, privacy review, staffing and vendor quotes |
| Days 31–59: configure and dry run | IT lead, support shift leads and QA | Sandbox CRM and synthetic inquiry tests, staff training, fallback procedure, sign-off on routing and access controls |
| Days 60–90: supervised pilot | Sandy manager | Weekly dashboard, corrections and incident log; compare four comparable weeks with baseline |
| Months 6–12: conditional expansion | Operations director and IT lead | Independent acceptance review, trained destination staff, rollback and staged store rollout |

### Proposed acceptance gates (targets, not achieved results)

| Measure | Definition | Gate |
|---|---|---|
| Response speed | Median minutes from receipt to first substantive reply, by channel and topic | At least 20% lower than comparable baseline |
| Resolution quality | Resolved inquiries / eligible closed inquiries; also track reopened cases | No deterioration relative to baseline |
| AI review | Reviewed AI-assisted replies / all AI-assisted replies | 100% reviewed, zero unauthorized sends |
| Customer satisfaction | Mean rating among respondents, with response count | No deterioration; examine response bias |
| Adoption | Eligible inquiries captured in CRM / reconciled eligible inquiries | At least 90% over last two pilot weeks |

## Risk register and verification plan

| Risk | Likelihood / impact | Owner | Control and test |
|---|---|---|---|
| Former seasonal staff retain customer-data access | High / high | IT access administrator | Role-based access and MFA; revoke a synthetic leaver account and confirm both new and existing sessions lose access |
| AI gives inaccurate availability or repair status | Medium / high | Sandy manager | Only use verified records; synthetic available-but-under-repair inquiry must be escalated without a promise |
| Customer identifiers leak into an AI tool | Medium / high | CRM product owner | Approved fields only, data minimization and restricted retention; synthetic PII must be excluded from AI inputs |
| Poor routing or confidently incorrect suggestions | Medium / high | QA lead | Freeze a representative held-out test set; report per-topic performance and unknown fallback; employee override required |
| Vendor lock-in or poor handover | Medium / medium | IT lead | Written milestones, documented configuration and exit/export plan; verify handover and rollback in sandbox |

Launch gates must pass on test records before live use. If privacy, review or safety controls fail, disable AI and continue manual support; log the incident, fix, and retest. Expansion is a management decision, not an automated threshold. No WOC pilot or CRM test results are claimed; evidence must be recorded when actually executed.

## Sources and evidence boundaries

- Lab 10 evidence PDF: Decathlon prototype, candidate screenshots, staffing and cost assumptions, recommendation; original classroom tests on November 17, 2026.
- Canvas IS 3060 Track B description and Lab 10 group project notes: customer-support data, CRM, human oversight, AI opportunity and sourcing.
- Group 2 proposal: substantive Track B problem statement, recommendation and assigned risk/governance responsibilities. Personal student identifiers are intentionally omitted.
- Existing Lab 8 evidence demonstrates governed drafting; Lab 2 rental analytics and Labs 3/7 operational prototypes are complementary, not evidence of Track B support outcomes.
- ChatGPT assisted with organizing and adapting the plan; forecasts, thresholds and future tests are explicitly proposed and require human review.
