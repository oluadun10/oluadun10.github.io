**Live Prototype:** [View Prototype →](/prototypes/fhir-ehr-integration.html)

# Case Study: EHR Integration &amp; Interoperability Requirements — Integrated Care MVP

**Organization:** Ochsner Health
**Role:** Senior Business Systems Analyst
**Timeline:** Q2 2024 – Q4 2024
**Type:** System integration · Interoperability · Net-new MVP
**Platforms:** FHIR-based APIs, EHR platforms, scheduling, registration, and billing interfaces

---

## The Business Problem

Patients moving between care settings were arriving without their record arriving with them. Clinical and administrative data lived in separate EHR systems that did not exchange it reliably, so the same patient looked like a different person depending on which system you asked.

The operational consequences were specific:

- **Duplicate records.** The same patient existed more than once, with care history split across the copies
- **Repeated intake.** Patients re-supplied information the organization already held, which reads to a patient as institutional carelessness
- **Care gaps.** Clinicians made decisions without the full history because retrieving it was slower than working around it
- **Manual reconciliation.** Staff bridged the gap by hand, which does not scale and introduces its own error rate

The technical answer, FHIR-based exchange, was not controversial. The hard part was that nobody had documented what data actually needed to move, in which direction, under what business rules, or what "matched" meant for a patient record.

---

## My Role: Business Analyst, Integration Requirements

Integration work fails on ambiguity, not on technology. My job was to remove the ambiguity before anyone built an interface.

### Discovery &amp; Elicitation

- Facilitated requirements elicitation through **discovery sessions, requirements workshops, and stakeholder interviews** across clinical operations, registration, scheduling, revenue cycle, IT, compliance, and the vendor integration team, serving as the **liaison** between business stakeholders and the technical teams
- Worked as the functional **subject matter expert** on the exchange model, which meant being the person engineering came to when a specification was ambiguous
- Documented **current-state** data exchange: what moved, what did not, and where staff were manually bridging the gap, mapped through **process modeling** in **BPMN 2.0** with **workflow diagrams** and **data flow diagrams** in Visio and Lucidchart
- Defined the **future-state** exchange model and ran **gap, impact, and dependency analysis** across every upstream and downstream system touching the patient record
- Elicited the **business rules** that mattered most and that nobody had written down: patient matching criteria, record precedence when two systems disagreed, and the handling rules for partial or conflicting data

### Requirements &amp; Specification

- Authored the **Business Requirements Document** and **Functional Requirements Specification**, covering scope, business rules, data requirements, and **non-functional requirements** for latency, availability, error handling, and auditability
- Produced **field-level data mappings** and **data models** between the source and target systems, working from each platform's **database schema** to resolve the cases where the same clinical concept carried different names, formats, or allowed values
- Covered the exchanges that operations depended on daily, including patient demographics, scheduling, **eligibility**, and the downstream billing touchpoints
- Defined **integration requirements** for the FHIR resources in scope, documenting each exchange: trigger, direction, payload, required and optional fields, and failure behavior
- Analyzed **REST API, JSON, and XML interface specifications** and validated API responses in **Postman** against the documented business rules before anything entered UAT
- Specified **data quality, data governance, and reconciliation requirements**, including the exception path for records that could not be matched automatically, because the unmatched cases are where integrations quietly break
- Maintained **data dictionaries and metric definitions** for the exchanged fields, so the analytics team and the clinical team were not quietly counting different things
- Captured **HIPAA** privacy and security requirements, **role-based access control**, minimum necessary access, and audit logging in the system requirements and acceptance criteria, and supported **change control** and audit evidence requests after release
- Wrote **user stories with testable acceptance criteria** and maintained a **requirements traceability matrix** linking each business need to its requirement, interface specification, test case, and acceptance evidence

### Delivery &amp; Testing

- Partnered with architects, the integration team, and the vendor on **solution design review**, confirming each interface met the approved requirements rather than a reasonable interpretation of them
- Defined **test strategy, test scenarios, test cases, and test data** in **Azure DevOps**, including the mismatch and partial-data cases that only appear with realistic data, and reviewed **test coverage** against the traceability matrix with **quality assurance**
- Coordinated **system integration testing, regression testing, and user acceptance testing** with QA and business SMEs, drove **defect triage** and **functional root cause analysis** to resolution, and obtained **stakeholder sign-off**
- Ran **solution demonstrations** for operations and compliance stakeholders before go-live, so the people who would live with the exception queue saw it working first

### Release &amp; Post-Production

- Supported **implementation planning**, **release readiness review**, **cutover**, **hypercare**, and **post-release validation**, monitoring exchange volumes and exception queues through the stabilization window
- Built reconciliation and exception reporting in **SQL** against the **data warehouse** in **Databricks**, published in **Power BI**, so the exception queue had an owner and a trend line instead of being a background inbox
- Authored **interface documentation, SOPs, user guides, training materials, and release notes**, and ran knowledge transfer with the **operational support** team

---

## Requirements Artifacts Produced

| Artifact | Purpose |
|---|---|
| Current-state data flow diagrams | Document what actually moved between systems today |
| Future-state exchange model | Define direction, triggers, and payloads per interface |
| Gap, impact &amp; dependency analysis | Surface every system touching the patient record |
| Business rules catalog | Patient matching, record precedence, conflict handling |
| Business Requirements Document | Scope, business rules, data requirements |
| Functional Requirements Specification | Interface behavior, error handling, non-functional requirements |
| Field-level data mapping | Source to target, including format and value translation |
| FHIR resource and interface specifications | Trigger, direction, payload, required fields, failure behavior |
| Data quality &amp; reconciliation requirements | Exception handling for unmatched and partial records |
| User stories &amp; acceptance criteria | Traceable to business rules and interface specs |
| Requirements Traceability Matrix | Business need → requirement → interface → test → acceptance |
| Exception and reconciliation reporting | Ongoing data quality visibility post-launch |

---

## Outcome

| Metric | Before | After | Change |
|---|---|---|---|
| Regional care gaps | Present | Closed | ✅ |
| Cross-system patient data exchange | Manual bridging | Automated with exception path | ✅ |
| HIPAA privacy and security requirements | Implicit | Documented and traceable | ✅ |
| Integrated Care MVP launch | — | Delivered | ✅ |
| Interface specifications validated pre-UAT | — | All in scope | ✅ |

---

## Key Artifacts

- [SQL: Data Validation &amp; Reconciliation Queries](/artifacts/sql-analysis.md)
- [BRD template and structure](/artifacts/prd-idp-automation.md)
- Field-level data mapping workbook (sanitized) — available on request
- Interface specification set (sanitized) — available on request

---

## What I Took From It

**The business rules are the integration.** The FHIR resources were the easy part and well documented by the standard. What took the time was getting agreement on what counts as the same patient, which system wins when two disagree, and what happens to a record that matches on three fields out of four. Those answers did not exist until someone sat in a room and forced the decision.

**Specify the failure path or inherit it.** Integrations are designed around the happy path and then live or die on exceptions. Writing the unmatched-record handling into requirements, with an owner and a queue, is the difference between a working interface and a silent backlog nobody notices for a quarter.

**Validate interfaces before UAT, not during it.** Checking API responses and field mappings in Postman against the documented business rules caught mismatches while they were still cheap. Defects found at UAT cost a release cycle and the credibility of the next estimate.

**The same word means different things in different systems.** A field called the same thing in two EHRs can carry different formats, different allowed values, and different clinical meaning. Field-level mapping is tedious and it is where the real analysis happens.
