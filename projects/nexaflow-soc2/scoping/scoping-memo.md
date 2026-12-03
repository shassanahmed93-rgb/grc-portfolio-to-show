# SOC 2 Readiness Scoping Memo

**Client:** NexaFlow, Inc. (fictional)  
**Engagement:** SOC 2 readiness and control design  
**Prepared by:** GRC Readiness Consultant (simulation)  
**Date:** 3 December 2026  
**Status:** Draft for management validation

## 1. Executive recommendation

NexaFlow should pursue a SOC 2 examination covering **Security, Availability, and Confidentiality**. Security is the baseline category. Availability is justified by the SaaS service's uptime commitments and customer dependence on the platform. Confidentiality is justified because the service stores customer workflow configurations, business records, and support artifacts designated as confidential.

Begin with a readiness assessment and remediation period. The recommended destination is a **Type II examination**, because enterprise customers need assurance that controls operated consistently over time. Do not represent the company as SOC 2 compliant or certified before an independent CPA examination and report.

## 2. Company and service profile

NexaFlow is a 40-person US-based B2B SaaS provider. It offers a workflow automation platform used by approximately 120 business customers. Customers configure workflows, connect third-party applications, and use the platform to automate routine business processes.

**Service commitments (fictional assumptions to validate):**
- Production service target: 99.9% monthly availability, excluding defined maintenance and customer-caused interruptions.
- Customer data is logically segregated by tenant.
- Administrative access is restricted to authorized personnel and protected by MFA.
- Security incidents affecting customer data are handled under a documented response process and applicable contractual notice terms.
- Customer data is retained and deleted according to contractual and documented retention rules.

These are assumptions for the exercise, not actual promises or validated contract terms.

## 3. Proposed system boundary

**System in scope:** NexaFlow Workflow Automation SaaS, including the production application, supporting infrastructure, personnel, processes, and third-party services necessary to deliver and protect the service.

### In-scope components

| Component | Purpose | Proposed treatment |
|---|---|---|
| AWS production account | Compute, network, storage, identity, logging | In scope |
| Production application/API | Core customer-facing service | In scope |
| Managed PostgreSQL | Application and tenant data | In scope |
| GitHub | Source code, pull requests, CI/CD | In scope |
| Google Workspace | Corporate identity, email, documents | In scope |
| Slack | Internal operational communications | In scope where used for security operations |
| Datadog | Monitoring, alerting, operational logs | In scope |
| Stripe | Subscription billing | Supporting dependency; confirm data handled |
| Backup and recovery services | Backup storage and restoration | In scope |
| Employee and contractor processes | Hiring, onboarding, access, training, termination | In scope |

### Out-of-scope candidates (subject to validation)

- Personal devices not used to access company systems or customer data.
- Marketing website and non-production demo environments that do not process customer data or support production operations.
- Stripe's payment processing environment, to the extent NexaFlow does not store or process cardholder data and relies on Stripe for that function. NexaFlow's integration, credentials, billing records, and vendor oversight remain in scope as applicable.
- Customer-managed third-party systems outside NexaFlow's control. Relevant customer responsibilities should be documented as CUECs where appropriate.

An exclusion is not automatic. If an excluded system can affect the security or availability of the service, it may need to be included or addressed as a dependency.

## 4. Trust Services Criteria decision

| Category | Decision | Rationale |
|---|---|---|
| Security | **In scope** | Foundational protection of information and systems against unauthorized access and damage |
| Availability | **In scope** | Customers rely on the platform; uptime and recovery commitments are assumed |
| Confidentiality | **In scope** | Customer information and workflow configurations are designated confidential |
| Processing Integrity | Defer | No specific customer reliance on complete, valid, accurate, timely, and authorized processing has been established for this initial scope. Reassess if workflow execution accuracy is a contractual commitment |
| Privacy | Defer | The exercise assumes the platform processes limited business contact data but has not established privacy commitments or a need for a privacy category. Legal and data-flow review is required before excluding |

**Important:** Privacy is not excluded merely because personal data is absent from a product description. Confirm data categories, purposes, notices, rights requests, retention, subprocessors, and applicable commitments. Processing Integrity should be reconsidered if customers rely on workflow execution as a critical business process.

## 5. Type I vs. Type II recommendation

| Consideration | Type I | Type II |
|---|---|---|
| What it evaluates | Suitability of control design and implementation at a specified date | Suitability of design and operating effectiveness over a period |
| Evidence emphasis | Point-in-time design and implementation | Repeated evidence and samples across the examination period |
| Customer value | Snapshot of control design | Stronger evidence that controls operated consistently |
| NexaFlow recommendation | Possible interim milestone if buyer deadlines require it | **Preferred target** |

**Recommendation:** Target Type II after readiness remediation and a period of stable control operation. The examination period must be agreed with the independent CPA firm and intended users. A common planning range is several months; this memo does not prescribe an examination period.

A Type I report is not a shortcut to Type II effectiveness. A control that exists on paper but has no operating history will not demonstrate sustained performance.

## 6. Key dependencies and subservice organizations

Management should inventory and assess AWS, GitHub, Google Workspace, Slack, Datadog, Stripe, and any backup, support, identity, or customer messaging providers.

For each provider, capture:
- Service provided and data processed.
- Whether it is material to the in-scope system.
- Contractual security and availability commitments.
- Current independent assurance reports and their periods.
- Complementary subservice organization controls (CSOCs), exceptions, and bridge-letter needs.
- NexaFlow's own vendor monitoring and incident escalation.
- Whether the auditor expects inclusive or carve-out treatment.

Do not assume a vendor's SOC report makes NexaFlow compliant. NexaFlow remains responsible for its own controls and for evaluating relevant vendor controls and CUECs.

## 7. Preliminary risks driving scope

1. Unauthorized access to customer tenants or production infrastructure.
2. Excessive or stale employee and contractor privileges.
3. Vulnerable code or unreviewed production changes.
4. Service disruption or failed recovery.
5. Inadequate detection, escalation, or response to security incidents.
6. Incomplete vendor due diligence and dependency monitoring.
7. Inadequate retention, deletion, or protection of confidential customer data.
8. Incomplete evidence that controls operated throughout the examination period.

## 8. Scope assumptions and open questions

| Question | Owner | Why it matters |
|---|---|---|
| What exact uptime SLA appears in signed customer contracts? | Sales / Legal | Validates Availability commitments |
| What customer data types are stored, including support attachments and logs? | Product / Engineering | Validates Confidentiality and Privacy |
| Are any production services hosted outside AWS? | CTO | Completes system boundary |
| Does NexaFlow use contractors with production access? | HR / Engineering | Access and personnel control population |
| What is the actual backup schedule and last successful restore test? | DevOps | Availability evidence |
| Which vendor reports are available and what period do they cover? | Procurement / GRC | Vendor dependency treatment |
| Does the platform make processing accuracy or timeliness commitments? | Product / Legal | Processing Integrity decision |
| What is the intended customer report deadline? | CEO / Sales | Type I/II planning |

## 9. Deliverables and next steps

1. Obtain management approval of the service boundary and category decisions.
2. Validate data flow and architecture diagrams.
3. Confirm system inventory, vendor inventory, personnel population, and customer commitments.
4. Complete risk assessment and control design.
5. Approve policies and assign control owners.
6. Implement evidence collection and remediation tracking.
7. Conduct readiness walkthroughs and internal testing.
8. Select and engage an independent CPA firm for the examination.

## 10. Approval

This memo is a proposed scope for discussion. Management must approve the final system boundary, service commitments, category selection, and exclusions. The independent CPA firm determines the examination approach and report under applicable professional standards.

| Role | Name (fictional) | Approval |
|---|---|---|
| CEO | Maya Chen | Pending |
| CTO | Daniel Brooks | Pending |
| GRC Owner | Priya Shah | Pending |
| Independent CPA | To be selected | Not engaged |

---
*Portfolio simulation only. Not an audit opinion, legal advice, or compliance determination.*
