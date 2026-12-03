# SOC 2 Illustrative Control Matrix

**System:** NexaFlow Workflow Automation SaaS  
**Framework reference:** 2017 Trust Services Criteria with Revised Points of Focus (2022)  
**Status:** Proposed control design, not tested

The AICPA publishes criteria, not a universal prescriptive control checklist. The controls below are tailored illustrative activities intended to address selected criteria. Final applicability and control design must be validated against the actual system and the independent CPA firm's examination approach.

| ID | Control activity | Owner | Frequency | Example evidence | TSC mapping |
|---|---|---|---|---|---|
| GOV-01 | Executive management approves security policies and assigns security responsibilities. | CEO / GRC | Annual and on change | Approved policy register, meeting minutes | CC1.1, CC1.2, CC1.3 |
| GOV-02 | Personnel acknowledge the code of conduct and complete security training. | HR | Onboarding and annual | Acknowledgements, LMS export | CC1.4, CC1.5, CC2.2 |
| RSK-01 | Management maintains a risk register, rates risks, assigns owners, and tracks treatment. | GRC | Annual and on material change | Risk register, treatment approvals | CC3.1, CC3.2, CC3.3, CC3.4 |
| MON-01 | Control owners perform periodic control self-assessments and track deficiencies to closure. | GRC | Quarterly | Review checklist, issue log | CC4.1, CC4.2 |
| POL-01 | Security policies are documented, approved, communicated, and reviewed. | GRC | Annual | Policy version history, acknowledgements | CC5.1, CC5.2, CC5.3 |
| IAM-01 | Workforce and privileged access is provisioned only after documented approval and least-privilege review. | IT / System Owner | Each request | Tickets, access export, role mapping | CC6.1, CC6.2 |
| IAM-02 | MFA is enforced for workforce identity and privileged access; exceptions are approved and monitored. | IT | Continuous; monthly exception review | Identity configuration export, exception log | CC6.1, CC6.2 |
| IAM-03 | Access is reviewed by managers/system owners and inappropriate access is removed. | System Owners | Quarterly | Dated review evidence, remediation tickets | CC6.2, CC6.3 |
| IAM-04 | Terminated workforce access is disabled within the defined SLA and assets are recovered. | HR / IT | Each termination | HR notification, identity logs, asset checklist | CC6.2, CC6.3 |
| IAM-05 | Production access is restricted to approved personnel and logged. | DevOps | Continuous; quarterly review | AWS IAM roles, privileged access logs | CC6.1, CC6.6, CC6.8 |
| DATA-01 | Customer data is classified and protected through approved encryption and access restrictions. | Engineering | Continuous; annual design review | Data inventory, encryption settings, access policy | CC6.1, CC6.7 |
| OPS-01 | Security events are centrally logged, monitored, and escalated through documented alert workflows. | Security / DevOps | Continuous; monthly review | Logging config, alert samples, incident tickets | CC7.1, CC7.2 |
| OPS-02 | Security incidents are triaged, documented, escalated, and reviewed after closure. | Security Lead | Each incident; annual exercise | Incident register, tabletop report | CC7.3, CC7.4, CC7.5 |
| OPS-03 | Backups are monitored and restoration is tested against approved recovery objectives. | DevOps | Daily monitoring; annual restore test | Backup logs, restore test report, corrective actions | A1.2, A1.3 |
| OPS-04 | Availability and capacity metrics are monitored and service disruptions are escalated. | SRE / DevOps | Continuous | Datadog dashboards, alerts, incident records | A1.1, A1.2 |
| CHG-01 | Production changes require a ticket, peer review, testing, and authorized deployment. | Engineering | Each change | PR approvals, test results, deployment logs | CC8.1 |
| VUL-01 | Vulnerabilities are identified, risk-ranked, assigned, remediated, and retested. | Security / Engineering | Risk-based schedule | Scan reports, tickets, retest evidence | CC7.1, CC7.2 |
| VEND-01 | Critical vendors are risk-tiered and reviewed before onboarding and periodically thereafter. | Procurement / GRC | Onboarding; annual | Vendor inventory, due diligence, assurance review | CC9.2 |
| VEND-02 | Vendor incidents and material service changes are monitored and escalated. | Vendor Owner | Ongoing | Vendor review, incident communications | CC9.2, CC7.4 |
| BCP-01 | Management maintains and tests continuity and recovery plans for critical services. | CTO / DevOps | Annual and after material change | BCP/DR plan, exercise report | A1.2, A1.3 |
| CONF-01 | Confidential information is shared only with authorized parties using approved channels. | Data Owner | Continuous; periodic review | Sharing settings, DLP alerts, access logs | C1.1, C1.2 |
| CONF-02 | Data retention and secure deletion follow approved schedules and contractual requirements. | Data Owner / Engineering | Scheduled; at request where applicable | Retention schedule, deletion logs, tickets | C1.1, C1.2 |

## Evidence quality standard

Each evidence item should show:
- **Who:** identifiable actor, approver, or system owner.
- **What:** the control activity or configuration demonstrated.
- **When:** date/time and relevant period.
- **Population:** the complete population or a documented basis for sample selection.
- **Result:** outcome, exception, and follow-up action.
- **Integrity:** source system, export method, and protection against unauthorized alteration.

## Control testing prompts

1. Is the control statement specific enough to test?
2. Is the owner a role with authority and capacity to perform it?
3. Is the frequency appropriate to the risk?
4. Does the evidence demonstrate the activity occurred, rather than merely that a policy exists?
5. Is the population complete and is the sample defensible?
6. Are exceptions recorded, risk-assessed, and remediated?
7. Does the mapping address the criterion's intent, not just share a keyword?

## Important mapping notes

- A control may map to multiple criteria, and a criterion may be addressed by multiple controls.
- This matrix intentionally shows selected mappings, not a complete criterion-by-criterion crosswalk.
- CC6–CC9 are Common Criteria families; Availability has additional A-series criteria. Confidentiality has C-series criteria.
- Confirm criterion numbering and wording against the current AICPA publication before real use.
- A control design description does not prove implementation or operating effectiveness.
