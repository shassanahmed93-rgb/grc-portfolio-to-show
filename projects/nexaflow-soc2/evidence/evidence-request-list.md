# Evidence Request Starter List

**Rule:** Request existing records from authoritative systems. Do not manufacture historical evidence or backdate activities. If a control has not operated, record the gap and begin prospective operation.

| ID | Evidence request | Owner | Why it is requested | Example source |
|---|---|---|---|---|
| ER-01 | Approved information security and supporting policies | GRC | Governance and communication | Policy repository |
| ER-02 | Organization chart and role descriptions | HR | Roles and responsibilities | HR system |
| ER-03 | Current employee/contractor roster and recent joiner/leaver population | HR | Completeness of access population | HRIS |
| ER-04 | Production and corporate system inventory | IT / CTO | System boundary | CMDB / asset register |
| ER-05 | AWS account/region/service inventory and architecture diagram | DevOps | Infrastructure scope | AWS console/export |
| ER-06 | Data-flow diagram and data classification inventory | Engineering | Confidentiality and privacy analysis | Architecture repository |
| ER-07 | Workforce identity configuration and MFA settings | IT | Logical access | Identity provider |
| ER-08 | Privileged account listing and access approvals | IT / DevOps | Privileged access | IAM exports and tickets |
| ER-09 | Most recent quarterly access review and remediation | System owners | Access review operation | Review records |
| ER-10 | Sample onboarding, role-change, and termination tickets | HR / IT | Joiner/mover/leaver control | Ticketing system |
| ER-11 | Security awareness completion report | HR | Personnel awareness | LMS |
| ER-12 | Change tickets, pull requests, approvals, tests, and deployments | Engineering | Change management | GitHub / CI/CD |
| ER-13 | Vulnerability scans, findings, remediation tickets, and retests | Security / Engineering | Vulnerability management | Approved scanner / ticketing |
| ER-14 | Logging sources, retention settings, alerts, and sample investigations | Security / DevOps | Detection and monitoring | Datadog / cloud logs |
| ER-15 | Incident response plan, incident register, and tabletop results | Security Lead | Incident readiness | Incident platform |
| ER-16 | Backup schedules, job logs, failure alerts, and restore test | DevOps | Availability and recovery | Backup platform |
| ER-17 | Business continuity and disaster recovery plans with RTO/RPO | CTO / DevOps | Availability | BCP repository |
| ER-18 | Vendor inventory, risk assessments, contracts, SOC reports, and reviews | Procurement / GRC | Third-party risk | Vendor repository |
| ER-19 | Customer uptime and security commitments | Sales / Legal | Scope and system commitments | Executed contracts |
| ER-20 | Retention schedule and deletion evidence | Data Owner | Confidentiality lifecycle | Data platform / tickets |

## Evidence handling rules
1. Use read-only exports or screenshots from authoritative systems where possible.
2. Capture the source, extraction date, reporting period, population, and responsible owner.
3. Redact secrets and unnecessary personal data before sharing.
4. Store evidence in a restricted repository with least-privilege access.
5. Preserve original exports; do not alter source evidence.
6. Use a consistent filename: `CONTROL-ID_EvidenceName_YYYY-MM-DD`.
7. Link evidence to the control and record any limitations or exceptions.
8. Confirm retention and deletion requirements before collecting sensitive data.

## Evidence status values
- Requested
- Received
- Under review
- Accepted for readiness purposes
- Exception identified
- Remediation in progress
- Not applicable (with documented rationale)

“Accepted for readiness purposes” does not mean an auditor has accepted the evidence or concluded that a control is effective.
