# NexaFlow | SOC 2 Readiness & Client Onboarding Case Study

> **Portfolio simulation.** NexaFlow is fictional. All people, systems, metrics, policies, risks, and evidence examples in this repository are illustrative. No real customer data, credentials, production scans, or audit conclusions are included.

## Target role
Associate GRC Analyst / SOC 2 Readiness Analyst / IT Risk Analyst.

## Requirement this project proves
The ability to scope a SOC 2 engagement, translate business services and risks into a defensible control boundary, draft practical policies, map controls to the AICPA Trust Services Criteria (TSC), coordinate stakeholders, plan evidence collection, and communicate a 30-day readiness plan.

## What I built
- Fictional 40-person B2B SaaS company profile and system boundary.
- Scoping memo with in-scope services, systems, dependencies, assumptions, exclusions, and a Type I vs. Type II recommendation.
- Ten core security and operational policies with owners, minimum requirements, and evidence expectations.
- Illustrative control matrix mapped to selected Common Criteria (CC1–CC9) and Availability criteria.
- Client kickoff deck outline and five-minute presenter script.
- 30-day milestone tracker with owners, deliverables, dependencies, and exit criteria.
- Evidence request starter list and production-readiness considerations.

## How to use this repository
1. Start with [the scoping memo](scoping/scoping-memo.md).
2. Review [the policy pack](policies/ten-core-policies.md).
3. Review [the control matrix](controls/control-matrix.md) and challenge whether each control is precise, owned, and evidenced.
4. Use [the kickoff deck](kickoff/kickoff-deck.md) and [five-minute walkthrough script](kickoff/five-minute-walkthrough.md) to rehearse the client meeting.
5. Track delivery using [the 30-day tracker](project-plan/30-day-tracker.csv).
6. Use [the evidence request list](evidence/evidence-request-list.md) to prepare evidence collection.

This is a Markdown/CSV starter kit. To present it in Google Workspace, copy the scoping memo and policies into Google Docs, the tracker into Google Sheets, and the kickoff outline into Google Slides. The script is written for a recorded screen-and-voice walkthrough.

## What I would do differently in production
- Confirm the actual service commitments, customer contracts, data flows, architecture, and legal obligations before finalizing scope.
- Conduct stakeholder interviews and validate the system description with engineering, product, HR, legal, finance, and customer success.
- Obtain the auditor's input on examination period, sampling expectations, carve-outs, complementary user entity controls (CUECs), and subservice organization treatment without allowing the auditor to design management's controls.
- Replace generic policy language with approved, operational procedures and assign named control owners and backups.
- Define evidence quality standards, immutable retention, access restrictions, naming conventions, and a control-to-evidence index.
- Validate each control through walkthroughs and sample testing; record exceptions rather than assuming a control is effective.
- Add risk-based testing for vendor dependencies, cloud configuration, incident response, backup restoration, access reviews, and change management.
- Maintain a change log and formally approve scope changes.

## What I learned
A SOC 2 readiness project is not a policy-writing exercise. The hardest and most valuable work is deciding what system is actually being examined, why each criterion is relevant, who is accountable for each control, and what evidence would persuade an independent reviewer that the control operated. A control statement such as “MFA is enabled” is incomplete unless the population, enforcement point, exceptions, frequency, owner, and retained evidence are clear.

I also learned to distinguish **criteria** from **controls**: the AICPA publishes Trust Services Criteria; the organization designs controls that address them. A mapping is a reasoned relationship, not proof of compliance. Readiness work identifies gaps and prepares management; only an independent CPA firm can perform the SOC 2 examination and issue the report.

## Important limitations
- This is a fictional readiness simulation, not an audit, attestation, certification, legal opinion, or guarantee of compliance.
- No control has been independently tested.
- The illustrative control set is not a complete authoritative checklist of every applicable criterion.
- Final scope and criteria applicability must be confirmed with management and the independent CPA firm.
- The reference framework used is the **2017 Trust Services Criteria with Revised Points of Focus (2022)**. Check the AICPA resource library for current publications and proposed updates before a real engagement.

## References
- AICPA, [2017 Trust Services Criteria (with Revised Points of Focus – 2022)](https://www.aicpa-cima.com/resources/download/2017-trust-services-criteria-with-revised-points-of-focus-2022)
- AICPA, [SOC Suite of Services resource library](https://www.aicpa-cima.com/resources/landing/system-and-organization-controls-soc-suite-of-services)
- AICPA, [2018 SOC 2 Description Criteria (with Revised Implementation Guidance – 2022)](https://www.aicpa-cima.com/resources/download/get-description-criteria-for-your-organizations-soc-2-r-report)

---
**Prepared as a portfolio exercise | Version 1.0 | 3 December 2026**
