# Case Study: Process Improvement &amp; Agile Delivery — Policy Administration and Claims

**Organization:** State Farm
**Role:** Business Analyst · Scrum Master
**Timeline:** 2019 – 2021
**Type:** Process improvement · Delivery transformation · Requirements standardization
**Scope:** 52-person department · 4 delivery teams · enterprise policy administration and claims platform
**Environment:** Fortune 50 insurer, regulated and SOX-governed

---

## The Business Problem

A 52-person department supporting core policy administration and claims applications was delivering on a Waterfall cadence that no longer matched how the business needed to work. Three major releases a year, long requirement-to-delivery gaps, and a regulatory environment where nothing could be rushed without evidence.

The symptoms were visible before the causes were:

- **Slow time-to-market.** Business need to production ran long enough that requirements aged before delivery
- **Scope churn mid-cycle.** Requirements arrived incomplete, then changed, and the cost landed on delivery teams
- **Inconsistent requirements quality.** Every analyst had a personal format, so downstream teams spent time interpreting rather than building
- **Opaque status.** Leadership could not see where work actually was, so reporting consumed effort that produced nothing
- **Slow ticket resolution.** Incident and change requests moved through an unclear path across engineering, QA, and business operations

This was presented as "we should go Agile." Treating it that way would have installed ceremonies on top of unchanged problems. I treated it as a process analysis problem first.

---

## My Role: Business Analyst, Process Analysis Through Rollout

### Current-State Analysis

- Facilitated **discovery sessions, stakeholder interviews, and process workshops** across claims, policy administration, engineering, QA, and business operations, acting as the **liaison** between business stakeholders and the technical teams
- Covered the full policy lifecycle the department supported, including new business, **endorsements**, cancellations, and **renewals**, so the analysis followed the work rather than the org chart
- Documented **current-state process flows, workflow diagrams, and data flow diagrams** through **process modeling** in **Visio** and Lucidchart for policy administration and claims system interactions, end to end rather than team by team
- Applied **Lean Six Sigma** methods to identify bottlenecks, handoff delays, and rework loops, separating the steps that added value from the ones that existed because they always had
- Ran **gap analysis** against the target operating model and quantified where cycle time was actually being lost

### Business Case &amp; Framework Design

- Built the **business case** with **cost-benefit analysis**, grounded in the measured cycle-time losses rather than general Agile claims
- Designed the **future-state delivery model**: a Scrum-of-Scrums framework across 4 delivery teams, with defined intake, prioritization, and escalation paths
- Presented findings and the recommendation to leadership in PowerPoint as **executive reporting**, with the trade-offs, dependencies, and change burden stated plainly, and worked the room to **consensus** rather than leaving the decision ambiguous
- Managed **project scope, schedule, budget, and risk** in Microsoft Project through the rollout, and tracked workstream status in **Smartsheet**

### Requirements Standardization

- Authored the **BA documentation standards** later adopted department-wide: a standard **BRD** and **functional specification** structure, a **user story** and **acceptance criteria** format, and a definition of ready for requirements entering a sprint
- Standardized **requirements templates**, which cut mid-sprint scope changes and improved sprint predictability across 4 delivery teams
- Established **requirements traceability** practice so each requirement linked to its test case and approval, which the regulated and SOX-governed environment required rather than merely preferred, and aligned it with the existing **change control** process
- Defined what a complete **requirements package** looked like at handoff: BRD, functional specification, **data models**, acceptance criteria, and traceability, so delivery teams stopped receiving half of one
- Mentored and onboarded incoming **junior analysts** against the standards, shortening ramp-up and removing the per-analyst variation in deliverable quality, and served as the **subject matter expert** others came to when a specification was contested

### Delivery, Testing &amp; Operations

- Gathered and documented business and functional requirements in **Jira and Confluence** across **5+ concurrent workstreams**, supporting three major releases per year
- Produced **functional specifications, use cases, user stories, and acceptance criteria** for policy pipeline and claims infrastructure projects
- Documented **Salesforce** case management and workflow requirements for claims intake, partnering with the vendor implementation team on **field mappings, validation rules, and release validation**
- Coordinated **business acceptance testing, user acceptance testing, and defect triage in ServiceNow** with **quality assurance** and business SMEs, reviewing **test coverage** before each gate and clearing **95+ defects per release** ahead of production sign-off
- Built **cutover and contingency plans**, supported **implementation planning** and go-live validation through production verification and **post-release validation**, and worked **cross-functional** escalations when a release threatened the Friday invoicing window
- Restructured incident and change request routing in **ServiceNow** across engineering, QA, and business operations, reducing ticket resolution time **35%**
- Facilitated Scrum ceremonies for teams of 8 to 12 in a **SAFe** environment

### Measurement

- Analyzed claims and policy operational data in **SQL** and published **Tableau and Power BI** reporting used by senior leadership for prioritization decisions and regulatory risk reviews
- Defined the **KPIs, metric definitions, and data dictionaries** for delivery health so improvement was measured against an agreed baseline rather than claimed, and turned the analysis into **actionable** recommendations leadership could act on in the next quarter
- Worked across the **SDLC** from intake through production support, which is what made the end-to-end process analysis credible to the teams being asked to change

---

## Artifacts Produced

| Artifact | Purpose |
|---|---|
| Current-state process flows and data flow diagrams | Establish the measured baseline across claims and policy admin |
| Lean Six Sigma bottleneck and rework analysis | Separate value-adding steps from inherited ones |
| Gap analysis against target operating model | Quantify where cycle time was lost |
| Business case with cost-benefit analysis | Support the transformation decision |
| Future-state delivery model | Scrum-of-Scrums across 4 teams, with intake and escalation paths |
| BA documentation standards | Department-wide BRD, spec, user story, and definition-of-ready formats |
| Standardized requirements templates | Reduce mid-sprint scope change and interpretation cost |
| Salesforce claims intake requirements | Field mappings, validation rules, release validation |
| Cutover and contingency plans | Go-live validation and rollback readiness |
| Delivery KPI and metric definitions | Measure improvement against an agreed baseline |
| Leadership reporting in Tableau and Power BI | Prioritization decisions and regulatory risk reviews |

---

## Outcome

| Metric | Before | After | Change |
|---|---|---|---|
| Time-to-market | Baseline | −28% | ✅ |
| Cost savings identified (SQL-driven analysis) | — | $1M+ | ✅ |
| Ticket resolution time | Baseline | −35% | ✅ |
| Operational overhead (gap analysis adopted by 2 departments) | Baseline | ~−15% | ✅ |
| Defects cleared per release ahead of sign-off | — | 95+ | ✅ |
| Mid-sprint scope changes | Baseline | Reduced | ✅ |
| Sprint predictability | Baseline | Improved across 4 teams | ✅ |
| BA documentation standards | Per-analyst | Department-wide | ✅ |

---

## Key Artifacts

- [Requirements Intake &amp; Prioritization Framework](/artifacts/roadmap-template.md)
- [SQL: Operational Analysis Queries](/artifacts/sql-analysis.md)
- BA documentation standards (sanitized) — available on request
- Current-state and future-state process flows (sanitized) — available on request

---

## What I Took From It

**"Go Agile" is a symptom, not a requirement.** The request was a framework. The problem was handoff delay, incomplete requirements, and no shared definition of ready. Mapping the current state first meant the framework was designed against measured bottlenecks instead of installed as a template, which is why it held.

**Standardizing requirements bought more than the ceremonies did.** Mid-sprint scope change was the single largest drag on predictability, and most of it traced back to requirements entering a sprint before they were complete. A written definition of ready, applied consistently, moved the number more than any change to how meetings ran.

**In a regulated environment, traceability is the enabling condition, not overhead.** Agile delivery and SOX controls are only in tension if requirements, approvals, and test evidence are not linked. Building the links into the standard meant speed and auditability stopped competing.

**Adoption is a change management problem, not a documentation problem.** Writing the standards took weeks. Getting 52 people to use them took onboarding, examples, and sustained follow-through. The analysts who were handed a template without the reasoning behind it reverted first.
