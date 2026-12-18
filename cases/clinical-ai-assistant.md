**Live Prototype:** [View Prototype →](/prototypes/clinical-ai-assistant.html)

# Case Study: Clinical Workflow Assistant — Requirements for a Net-New Build

**Organization:** Ochsner Health
**Role:** Senior Business Systems Analyst
**Timeline:** Q3 2023 – Q1 2024
**Type:** Net-new implementation · Provider workflow · Clinical operations
**Platforms:** EHR-integrated clinical application, scheduling and documentation interfaces

---

## The Business Problem

Providers were spending a growing share of each clinic day on documentation rather than patients. The complaint was constant and the cause was vague: everyone agreed there was "too much paperwork," but nobody had quantified which tasks, at which points in the visit, or how much time each one actually cost.

That ambiguity was the real problem. Without a documented current state there was no way to tell a genuine workflow burden from a training gap, and no defensible basis for funding anything.

What discovery established:

- **Duplicate data entry.** The same clinical information was being captured in more than one place across the visit lifecycle
- **Context switching.** Providers left the clinical workflow to complete administrative steps, then had to re-establish where they were
- **After-hours documentation.** A measurable portion of charting happened outside clinic hours, which is both a burnout driver and a retention risk
- **No baseline.** Nobody could say what "better" would look like, so no success criteria existed

---

## My Role: Business Analyst, Discovery Through Acceptance

This was a net-new build with no existing system to anchor requirements against, which put almost all the weight on elicitation and specification quality.

### Discovery &amp; Elicitation

- Ran requirements elicitation through **discovery sessions, stakeholder interviews, and requirements workshops** with providers, clinical operations, nursing, and IT, deliberately including frontline users rather than only department leadership
- Kept a **decision log** of what was agreed, by whom, and what remained open, so the weekly status did not become an archaeology exercise
- Conducted **clinical process walkthroughs**, observing the actual visit workflow instead of relying on how it was described in a conference room, which surfaced three steps nobody had mentioned
- Documented the **current-state workflow** through **process modeling** in **BPMN 2.0** using Visio and Lucidchart, timestamping each administrative task in Excel so the burden was quantified rather than asserted
- Defined the **future-state workflow** and ran **gap and impact analysis** against scheduling, documentation, and downstream billing touchpoints
- Captured **business rules** governing what could be automated, what required provider confirmation, and what had to stay manual for clinical safety

### Business Case &amp; Scoping

- Built the **business case** with **ROI and cost-benefit analysis**, converting the timestamped baseline into projected hours recovered per provider per week
- Produced a **level of effort estimate** and a **configuration versus custom build analysis**, since part of the need could be met through **system configuration** of existing platform capability rather than new development
- Presented the recommendation in PowerPoint as **executive reporting**, with the trade-offs and dependencies between scope tiers made explicit so leadership was choosing, not approving, and drove the group to **consensus** on a tier before build started

### Requirements &amp; Specification

- Authored the **Business Requirements Document** and **Functional Requirements Specification**, covering scope, business rules, data requirements, and **non-functional requirements** for response time, availability during clinic hours, and auditability
- Produced **wireframes and UI prototypes** in Figma and Balsamiq so providers reacted to something concrete rather than a document, which caught two workflow assumptions before build
- Wrote **user stories with testable acceptance criteria** in an epic-feature-story structure, each traceable back to a documented business rule
- Defined **integration and data requirements**: field-level **data mapping** and **data flows** between the application, the EHR platform, and scheduling, with interface specifications documented for each exchange
- Captured **HIPAA** privacy and security requirements in the functional specification and acceptance criteria
- Assembled the **requirements package** handed to delivery: BRD, functional specification, wireframes, **data models**, and the **requirements traceability matrix** linking each business need to its requirement, test case, and acceptance evidence
- Maintained **data dictionaries and metric definitions** alongside the specification, so the same term meant the same thing to the analytics team and the clinical team
- Defined **adoption and usage KPIs with metric definitions** up front, so success was measurable from day one rather than reconstructed later

### Delivery &amp; Testing

- Partnered with the delivery team on **backlog refinement, prioritization, and sprint planning**, participating in **Agile ceremonies** throughout, and ran **sprint demos and solution demonstrations** with clinical stakeholders so feedback arrived during build rather than at UAT
- Tracked initiative milestones, owners, and dependencies in **Smartsheet**, and managed **project scope, schedule, and risk** in Microsoft Project
- Defined **test scenarios, test cases, and test data**, including clinical edge cases drawn from the walkthroughs
- Coordinated **system integration testing, regression testing, and user acceptance testing** with **quality assurance** and provider testers, reviewed **test coverage** against the traceability matrix, drove **defect triage** to resolution, and obtained **stakeholder sign-off** before release

### Release &amp; Post-Production

- Supported **implementation planning**, **release readiness review**, **cutover**, **hypercare**, and **post-release validation**, then handed the application to **operational support** with a documented known-issues list
- Authored **SOPs, user guides, release notes, and training materials**, and partnered with clinical education on rollout
- Tracked adoption against the pre-defined KPIs in **Power BI**, and fed the gap between early adopters and late adopters back into the backlog as targeted enhancements rather than broad retraining

---

## Requirements Artifacts Produced

| Artifact | Purpose |
|---|---|
| Current-state BPMN workflow, time-stamped | Quantify the documentation burden instead of asserting it |
| Future-state workflow | Define the target and the automation boundaries |
| Gap &amp; impact analysis | Surface scheduling, documentation, and billing dependencies |
| Business case with ROI and cost-benefit analysis | Support the funding decision and scope tiering |
| Business Requirements Document | Scope, business rules, data requirements |
| Functional Requirements Specification | System behavior, interfaces, non-functional requirements |
| Wireframes and UI prototypes | Validate workflow assumptions before build |
| User stories &amp; acceptance criteria | Epic-feature-story structure, traceable to business rules |
| Field-level data mapping | Application, EHR platform, scheduling interfaces |
| Requirements Traceability Matrix | Business need → requirement → test case → acceptance |
| Requirements package for delivery | BRD, functional spec, wireframes, data models, and traceability in one handoff |
| Decision log | Decisions, owners, and open questions captured as they were made |
| KPI and metric definitions | Adoption and usage measured consistently from launch |
| SOPs, user guides, training materials | Adoption and knowledge transfer |

---

## Outcome

| Metric | Before | After | Change |
|---|---|---|---|
| Provider paperwork burden | Baseline | −30% | ✅ |
| Adoption lift post-launch | Baseline | +17% | ✅ |
| Launch schedule | — | On schedule | ✅ |
| Workflow assumptions corrected pre-build | — | 2 | ✅ |
| Requirements traceability coverage | — | Full | ✅ |

---

## Key Artifacts

- [User Stories &amp; Acceptance Criteria: Clinical Assistant](/artifacts/user-stories-clinical-ai.md)
- [Requirements Intake &amp; Prioritization Framework](/artifacts/roadmap-template.md)
- Wireframe set (sanitized) — available on request
- Requirements traceability matrix (sanitized) — available on request

---

## What I Took From It

**Observe the workflow, don't just ask about it.** The three steps that mattered most never came up in interviews, because they were so routine that nobody thought to mention them. Thirty minutes of watching a clinic day produced better requirements than three workshops.

**Wireframes are an elicitation tool, not a design deliverable.** Providers could not tell me what they wanted in the abstract, but they could tell me immediately what was wrong with a picture. Two incorrect assumptions surfaced in a fifteen-minute prototype review that would have cost a sprint each to fix after build.

**Define the success metric before you build, or you will negotiate it afterward.** Writing the KPI definitions into the requirements meant adoption was measured against an agreed baseline. On projects where that happens later, the metric quietly becomes whatever the result happened to be.

**On a net-new build, acceptance criteria are the entire contract.** There was no legacy behavior to point at and no "it worked this way before." Every expectation had to be written down, which is uncomfortable at the time and the reason UAT went smoothly.
