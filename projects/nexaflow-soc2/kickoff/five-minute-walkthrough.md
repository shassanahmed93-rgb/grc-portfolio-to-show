# Five-Minute Recorded Kickoff Walkthrough Script

**Recording format:** Screen recording of the kickoff deck with voice narration  
**Target duration:** 5 minutes  
**Presenter:** GRC Readiness Consultant (portfolio simulation)  
**Audience:** Fictional NexaFlow leadership and control owners

> Recording status: Script prepared. No recording is included in this repository. Record the walkthrough using your own screen recorder, then add the resulting MP4 or an unlisted video link here.

## 0:00–0:35 | Opening

“Good morning, everyone, and thanks for making the time. Today we're kicking off NexaFlow's SOC 2 readiness engagement. The purpose of this meeting is to agree on the service we're assessing, the proposed Trust Services Categories, who owns each workstream, and what we need to accomplish in the first 30 days.

One important distinction before we begin: this is a readiness engagement. We will help management assess and prepare its controls and evidence. An independent CPA firm performs the SOC 2 examination and issues the report.”

## 0:35–1:15 | Business context and scope

“NexaFlow is a fictional 40-person B2B SaaS company delivering workflow automation to approximately 120 business customers. For this exercise, we're assuming the production service runs on AWS with a managed PostgreSQL database, source code and deployment workflows in GitHub, workforce collaboration through Google Workspace and Slack, and operational monitoring through Datadog.

Our proposed boundary includes the production application, infrastructure, customer data, supporting teams, and the processes that keep the service secure and available. We will validate the architecture, data flows, environments, support tools, and contractor access before treating this as final.”

## 1:15–2:00 | Criteria and report type

“We're proposing Security, Availability, and Confidentiality. Security is foundational. Availability is relevant because customers depend on the service and we assume uptime and recovery commitments. Confidentiality is relevant because customer information and workflow configurations are designated confidential.

We're deferring Processing Integrity until we confirm whether customers rely on specific processing accuracy or timeliness commitments. We're also deferring Privacy pending a proper data-flow and legal review. We should never exclude a category simply because we haven't asked the right questions yet.

Our destination is a Type II examination. Type I looks at design and implementation at a point in time. Type II also evaluates operating effectiveness over an examination period. That means consistent execution and evidence matter, not just having policies written.”

## 2:00–2:50 | Workstreams and owners

“We'll organize the work into scope, risk assessment, policy governance, access management, secure development, security operations, availability and recovery, vendor risk, and evidence management.

The CEO is the executive sponsor and approves major decisions. The CTO owns technical scope and remediation. Engineering and DevOps own technical controls. HR owns personnel lifecycle and training records. Procurement and Finance support vendor records. Sales and Customer Success help us validate customer commitments. The GRC lead coordinates the control matrix, risk register, evidence requests, and progress reporting.

Every control needs one accountable owner, even when several teams contribute.”

## 2:50–3:40 | Evidence expectations

“Let's talk about evidence. A policy tells us what should happen. Evidence helps demonstrate what actually happened.

For an access review, I don't just need a screenshot saying ‘review complete.’ I need the system population, the reviewer, the date, the decisions, and proof that inappropriate access was removed. For a production change, I need the ticket, peer review, test results, and deployment record. For backups, I need job status and a restoration test, not just a configuration screen.

Please don't create evidence retrospectively or edit source exports to make them look complete. If something is missing, we'll record the gap and agree on remediation.”

## 3:40–4:30 | 30-day plan and working rhythm

“In the first five days, we'll validate scope, stakeholders, architecture, and customer commitments. By day ten, we'll have an initial risk assessment, vendor inventory, policy owners, and control owners. By day twenty, we'll prioritize gaps and establish evidence collection. By day thirty, we'll complete initial walkthroughs, review available evidence, and present a remediation plan to management.

We'll meet weekly for 30 minutes. The tracker will show an owner, due date, status, blocker, and evidence link for every action. Raise blockers early. Critical security issues should go directly to the CTO and executive sponsor.”

## 4:30–5:00 | Close and call to action

“Before we close, I need confirmation of the proposed categories, the production boundary, the executive sponsor, and the control owners. Our first requests are the current architecture and data-flow diagrams, system and user inventories, vendor list, customer uptime commitments, and the list of personnel or contractors with production access.

The measure of success is not a large folder of policies. It's a clear scope, accountable owners, controls that operate consistently, and evidence that can stand up to independent review. Thank you. Let's get started.”

## Recording checklist

- [ ] Show title slide and fictional-company disclaimer.
- [ ] Keep narration between 4:45 and 5:15.
- [ ] Use a clean desktop and readable zoom.
- [ ] Do not show personal email, customer data, secrets, or private browser tabs.
- [ ] Export MP4 at 1080p where possible.
- [ ] Add recording date and duration to this file.
- [ ] Add a link to the video or commit the file if repository size permits.
