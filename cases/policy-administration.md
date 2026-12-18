# Case Study: Policy Administration Lifecycle — Requirements Across Submission to Renewal

**Organization:** State Farm
**Role:** Business Analyst
**Timeline:** 2019 – 2022
**Type:** Enterprise platform enhancement · Policy administration · Claims
**Scope:** Core policy administration and claims applications · 5+ concurrent workstreams · 3 major releases per year
**Environment:** Fortune 50 insurer, regulated and SOX-governed

---

## The Business Problem

The platform supporting core policy administration and claims had grown through a decade of incremental change. Each stage of the policy lifecycle worked, and the seams between them did not.

The pattern repeated across the lifecycle:

- **Submission intake** captured data the downstream stages could not consume without manual correction
- **Endorsements** triggered recalculation that did not always agree with what billing had already issued
- **Cancellations and reinstatements** left records in states the renewal process had no rule for
- **Renewals** pulled forward data that had changed mid-term, so the renewal reflected a policy that no longer existed
- **Claims intake** could not reliably resolve which policy version applied on the date of loss

Operations absorbed all of it manually. The workarounds were institutional knowledge, undocumented, and held by a handful of long-tenured people. In a regulated environment where every rating and coverage decision has to be defensible, that is a control risk as much as an efficiency problem.

Nobody had a current-state map of the lifecycle end to end. Every team had their stage documented and no one owned the handoffs.

---

## My Role: Business Analyst, Requirements Across the Lifecycle

### Discovery &amp; Elicitation

- Ran requirements elicitation through **discovery sessions, requirements workshops, and stakeholder interviews** with underwriting, policy operations, claims, billing, compliance, engineering, and quality assurance, acting as the **liaison** between business stakeholders and the technical teams
- Documented the **current-state** policy lifecycle end to end as **process maps** through **process modeling** in **BPMN** with **workflow diagrams** and **data flow diagrams** in **Visio** and **Lucidchart**, covering submission, quote, bind, policy issuance, new business, **endorsements**, cancellations, reinstatements, **renewals**, rating, forms and document generation, and the billing and premium accounting interfaces
- Elicited and catalogued the **business rules** that governed each transition, including the undocumented ones operations had been applying by hand, which turned out to be the majority of the exception handling
- Defined the **future-state** workflows and ran **gap analysis, impact analysis, and dependency analysis** across upstream and **downstream** systems, identifying where a change at one stage silently altered behavior at another
- Captured decisions, owners, and open questions in a **decision log**, since the same lifecycle questions recurred across workstreams with different stakeholders each time

### Business Case &amp; Solution Analysis

- Built the **business case** with **ROI and cost-benefit analysis** for each workstream, grounded in the volume of manual correction measured during discovery rather than estimated after
- Produced **level of effort** estimates with architecture and delivery, and a **configuration versus custom build** analysis so platform capability was considered before new development
- Partnered with solution architects, technical leads, and configuration specialists to define functional solutions, documenting **trade-offs, dependencies, and risks** and presenting options to stakeholders based on business value, effort, and platform capability
- Presented findings and recommendations as **executive reporting** in PowerPoint, translating the operational data into **actionable** recommendations and driving the group to **consensus** on sequencing

### Requirements &amp; Specification

- Authored **Business Requirements Documents** and **Functional Requirements Specifications** covering scope, business rules, **data requirements**, and **non-functional requirements** for rating performance, availability during business hours, and auditability
- Produced **functional specifications, use cases, user stories, and testable acceptance criteria** for policy pipeline and claims infrastructure projects across **5+ concurrent workstreams** in **Jira and Confluence**
- Standardized **requirements templates**, which cut mid-sprint scope changes and improved sprint predictability across **4 delivery teams**
- Documented **system interactions, business rules, data flows, interface specifications, and integration requirements** between policy administration, rating, billing, document generation, and claims
- Produced **field-level data mappings** and **data models** for the exchanges between those systems, working from the **database schema** where definitions disagreed
- Documented **Salesforce** case management and workflow requirements for **claims intake**, partnering with the vendor implementation team on field mappings, **validation rules**, and release validation
- Maintained a **requirements traceability matrix** linking each requirement to its specification, test case, approval, and **change control** record, which the **SOX**-governed environment required rather than merely preferred
- Obtained **stakeholder review, validation, and sign-off** on functional requirements before anything entered build

### Testing &amp; Implementation Support

- Defined **test strategy, test scenarios, test cases, and test data**, including the mid-term change, cancellation, and reinstatement cases that only fail with realistic policy data
- Coordinated **system integration testing, regression testing, and user acceptance testing** with **quality assurance** and business SMEs, reviewed **test coverage** against the traceability matrix, and ran **defect triage in ServiceNow** to resolution, clearing **95+ defects per release** ahead of production sign-off
- Performed **functional root cause analysis** with engineering and vendor teams on production incidents, recommending corrective and preventive actions rather than closing recurrences individually
- Built **cutover and contingency plans**, supported **implementation planning**, go-live validation, **release validation**, and **post-release validation** through production verification
- Supported **operational support** and application support teams with documented known issues, business rules, and support procedures after each release

### Reporting &amp; Measurement

- Analyzed claims and policy operational data in **SQL** and published **Tableau and Power BI** dashboards used by senior leadership for prioritization decisions and regulatory risk reviews
- Defined the **KPIs, metric definitions, and data dictionaries** behind those dashboards so the same term meant the same thing to underwriting, operations, and compliance
- Tracked **project scope, schedule, budget, and risk** in **Microsoft Project**, with workstream status in **Smartsheet**

---

## Requirements Artifacts Produced

| Artifact | Purpose |
|---|---|
| End-to-end current-state lifecycle map (BPMN) | First documented view across submission to renewal, including the handoffs |
| Future-state workflows by lifecycle stage | Define the target behavior and where the change lands |
| Business rules catalog | Capture the undocumented rules operations applied by hand |
| Gap, impact &amp; dependency analysis | Surface where a change at one stage altered another |
| Business case with ROI and cost-benefit analysis | Support funding and sequencing per workstream |
| Business Requirements Documents | Scope, business rules, data requirements |
| Functional Requirements Specifications | System behavior, interfaces, non-functional requirements |
| Use cases, user stories &amp; acceptance criteria | Testable, traceable to business rules |
| Field-level data mappings and data models | Policy, rating, billing, document generation, claims |
| Salesforce claims intake requirements | Field mappings, validation rules, release validation |
| Requirements Traceability Matrix | Requirement → spec → test → approval → change record |
| Test strategy, scenarios, cases, and data | SIT, regression, and UAT coverage including exception paths |
| Cutover and contingency plans | Go-live validation and rollback readiness |
| Leadership dashboards in Tableau and Power BI | Prioritization decisions and regulatory risk review |

---

## Outcome

| Metric | Before | After | Change |
|---|---|---|---|
| Operational overhead (gap analysis adopted by 2 departments) | Baseline | ~−15% | ✅ |
| Defects cleared per release ahead of sign-off | — | 95+ | ✅ |
| Mid-sprint scope change | Baseline | Reduced | ✅ |
| Sprint predictability | Baseline | Improved across 4 delivery teams | ✅ |
| Major releases supported per year | 3 | 3, on schedule | ✅ |
| End-to-end lifecycle documentation | None | Current and future state, all stages | ✅ |
| Undocumented business rules | Held by individuals | Catalogued and traceable | ✅ |

---

## Key Artifacts

- [Requirements Traceability Matrix: Working Template](/artifacts/okr-framework.md)
- [Requirements Intake &amp; Prioritization Framework](/artifacts/roadmap-template.md)
- [SQL: Operational Analysis Queries](/artifacts/sql-analysis.md)
- Field-level data mapping workbook (sanitized) — available on request

---

## What I Took From It

**The undocumented rules are the project.** Every lifecycle stage had documentation. What nobody had written down was what operations did when a policy cancelled mid-term with a pending endorsement, and that case ran hundreds of times a month. Getting those rules out of people's heads and into a catalogue was most of the analysis and nearly all of the value.

**Map across the handoffs, not within the stages.** Each team's documentation was accurate for its own stage. Every real defect lived in the gap between two of them, which is why end-to-end mapping found things that a decade of stage-level documentation had not.

**Exception paths need requirements too.** Submission, quote, bind, issue is the happy path and it is also the easy 20% of the work. Cancellations, reinstatements, mid-term changes, and backdated effective dates are where policy administration systems actually break, and where the business rules are both most important and least documented.

**In a SOX environment, traceability buys speed rather than costing it.** Linking requirement to test to approval from the start meant audit requests were answered from the matrix instead of reconstructed. Teams that treated traceability as overhead spent far longer on each request than we did.

**Insurance vocabulary is not optional.** Writing requirements for rating, forms, endorsements, or premium accounting without understanding what they mean to an underwriter produces specifications that pass review and fail in build. The domain learning was the prerequisite, not a nice-to-have.
