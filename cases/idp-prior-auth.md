**Live Prototype:** [View Dashboard →](/prototypes/prior-auth-dashboard.html)

# Case Study: Prior Authorization Document Processing — Discovery to Acceptance

**Organization:** Ochsner Health
**Role:** Senior Business Systems Analyst
**Timeline:** Q3 2022 – Q2 2023
**Type:** Enterprise implementation · Clinical operations · Revenue cycle
**Platforms:** EHR-integrated clinical systems, payer interfaces, document capture engine

---

## The Business Problem

Prior authorization is one of the most friction-heavy processes in healthcare. Clinical staff were manually reviewing hundreds of authorization requests daily: reading PDFs, extracting clinical criteria, cross-referencing payer rules, and re-keying data across disconnected systems.

The current state had four documented problems:

- **Cycle time.** Average processing time exceeded internal SLA targets by 40%
- **Data quality.** Manual re-keying introduced inconsistencies that caused rework and delayed approvals
- **Cost.** High-volume manual review consumed significant FTE hours
- **Patient impact.** Authorization delays translated directly into delayed care

Nobody disputed that it was broken. What nobody had was a documented current state, an agreed future state, or a defensible estimate of what fixing it was worth.

---

## My Role: Business Analyst, Full Lifecycle

I owned the requirements from discovery through acceptance.

### Discovery &amp; Elicitation

- Facilitated **12+ requirements workshops and stakeholder interviews** across clinical operations, revenue cycle, IT, compliance, and the vendor implementation team
- Separated what stakeholders initially asked for from what the process actually required, which changed scope twice before a line of code was written
- Documented the **current-state** workflow in **BPMN 2.0**, identifying **8 distinct decision points** and the business rules governing each
- Defined the **future-state** workflow and ran **gap, impact, and dependency analysis** across upstream intake and downstream billing systems

### Business Case

- Built the **business case** with **ROI and cost-benefit analysis**: projected FTE hours recovered, error-rate reduction, and cycle-time improvement
- Presented findings and recommendation as **executive-level reporting** for funding approval
- Produced an **effort estimate** and a **configuration-versus-custom-build analysis** so the decision weighed cost against platform capability

### Requirements &amp; Specification

- Authored the **Business Requirements Document** and **Functional Requirements Specification**, covering scope, business rules, data requirements, and **non-functional requirements** for throughput, availability, and auditability
- Wrote **40+ user stories with testable acceptance criteria**, each traceable back to a documented business rule and mapped to HEDIS quality goals
- Defined **integration and data requirements**: field-level **data mapping** between the document processing engine, the EHR platform, and payer systems, with **data flows** and interface specifications documented for each exchange
- Partnered with data scientists to define training data strategy, model validation thresholds, and the business logic the model had to honor
- Captured **HIPAA** privacy and security requirements in the functional specification and acceptance criteria, working with Legal and IT on compliance guardrails
- Maintained a **requirements traceability matrix** linking each business need to its requirement, test case, and acceptance evidence

### Delivery &amp; Testing

- Partnered with the delivery squad (engineering, data science, clinical SMEs, QA) on **backlog refinement, prioritization, and sprint planning** across **6 two-week sprints**, holding a **96% sprint completion rate**
- Defined **test scenarios, test cases, and test data**; coordinated **system integration testing, regression testing, and UAT** with QA and clinical SMEs
- Ran **defect triage** to resolution, performing **functional root cause analysis** on recurring issues rather than closing them individually
- Obtained **stakeholder review and sign-off** on functional requirements before production release

### Release &amp; Post-Production

- Supported **release readiness review**, **cutover**, **hypercare**, and **post-production validation**
- Built the monitoring dashboard in **Tableau** on a **SQL** data pipeline, defining the **KPIs and metric definitions** so adoption and accuracy were measured consistently
- Authored **SOPs, user guides, and training materials**, and ran **retrospectives** feeding enhancements into the next quarter's backlog

---

## Requirements Artifacts Produced

| Artifact | Purpose |
|---|---|
| Current-state BPMN process map | Establish the baseline everyone agreed on |
| Future-state process map | Define the target workflow and decision points |
| Gap &amp; impact analysis | Surface dependencies and downstream effects |
| Business case with ROI and cost-benefit analysis | Support the funding decision |
| Business Requirements Document | Scope, business rules, data requirements |
| Functional Requirements Specification | System behavior, interfaces, non-functional requirements |
| User stories &amp; acceptance criteria | 40+, each traceable to a business rule |
| Field-level data mapping | EHR platform, document engine, payer interfaces |
| Requirements Traceability Matrix | Business need → requirement → test case → acceptance |
| Test scenarios &amp; test cases | SIT, regression, and UAT coverage |
| SOPs, user guides, training materials | Adoption and knowledge transfer |

---

## Outcome

| Metric | Before | After | Change |
|---|---|---|---|
| Prior auth processing time | Baseline | −28% | ✅ |
| Annual cost savings | — | $3M+ | ✅ |
| Manual review cycle time | ~8 hrs | &lt;2 hrs | ✅ |
| Clinical claim fulfillment rate | Baseline | Improved | ✅ |
| Sprint completion rate | — | 96% | ✅ |
| Requirements workshops held | — | 12+ | ✅ |
| User stories with acceptance criteria | — | 40+ | ✅ |
| Decision points mapped and automated | — | 8 | ✅ |

---

## Key Artifacts

- [BRD: Prior Auth Document Processing](/artifacts/prd-idp-automation.md)
- [BPMN: Prior Auth Process Maps](../artifacts/bpmn-prior-auth.md) *(coming soon)*
- User story set with acceptance criteria (sanitized) — available on request
- Requirements traceability matrix (sanitized) — available on request

---

## What I Took From It

**Clinical SME availability is the critical path, not engineering capacity.** The most expensive delays came from waiting on clinical sign-off for edge cases. I restructured the elicitation cadence to secure dedicated review time rather than chasing it, and that single change moved more than any tooling decision.

**Traceability is what survives the project.** Six months after go-live, the questions were "why does it behave this way" and "show us the control evidence." Because every requirement was linked to a business rule, a test case, and an approval, both answers came out of the documentation instead of someone's memory.

**Model validation needs a business analyst in the room.** Data scientists optimized for accuracy; clinical operations needed explainability. Bridging that gap meant staying in the model review sessions and writing acceptance criteria against business outcomes, not just model metrics.

**Requirements quality is measured at UAT, not at sign-off.** Acceptance criteria that read fine in a review meeting still failed when QA tried to build test cases from them. Writing criteria a tester can execute without asking a follow-up question is the actual skill.

**The real deliverable was never the automation engine.** It was the workflow change, the training, the adoption, and the reporting that made people trust it enough to rely on it daily.
