# Requirements Traceability Matrix: Working Template

**Artifact type:** Reusable BA template · requirements management and audit evidence
**Used on:** Enterprise clinical and revenue cycle platform · policy administration and claims platform
**Audience:** Business analysts, quality assurance, delivery leads, compliance, and whoever answers the audit question six months after go-live

---

## What traceability is actually for

Traceability gets taught as documentation hygiene. It is not. It is the mechanism that answers four questions nobody can answer from memory:

1. **Did we build what the business asked for?** Forward trace: business need to requirement to design to test to acceptance
2. **Why does the system do this?** Backward trace: production behavior back to the requirement and the business rule that caused it
3. **Is anything untested?** Coverage analysis: requirements with no linked test case
4. **What breaks if we change this?** Impact analysis: everything downstream of a requirement under change control

In a regulated environment the fourth question is where the value concentrates. When HIPAA, SOX, or an internal audit asks for control evidence, a maintained matrix produces it in minutes. Without one, somebody spends a week reconstructing it and the reconstruction is a guess.

---

## What one row represents

A row is one requirement, traced across its whole life. Not one story, not one ticket. If a requirement spawns three stories, the row links all three.

| Column | Contents | Why it earns the column |
|---|---|---|
| Req ID | `REQ-{module}-{nnn}` | Stable identifier that survives tool migrations |
| Business need | The originating problem, one sentence | Lets a reader see why without opening another document |
| Source | Stakeholder, workshop, decision log entry, regulation, or defect | Where to go when the requirement is challenged |
| Requirement statement | What the system must do | The requirement itself, stated testably |
| Type | Functional, non-functional, data, interface, regulatory | Drives who reviews it and how it gets tested |
| Priority | Must / Should / Could / Won't | The prioritization decision, recorded not remembered |
| Business rule ref | `BR-nnn` | Separates the rule from the requirement implementing it |
| BRD / FRS ref | Business Requirements Document or Functional Requirements Specification section | Forward link into the specification |
| Design / interface ref | Design document, data mapping, or interface specification ID | Where the solution design lives |
| User story | Jira or Azure DevOps key | Delivery link |
| Acceptance criteria ref | AC ID or EARS statement ID | What "done" means, testably |
| Test case ID | System integration testing, regression testing, and user acceptance testing case IDs | Coverage evidence |
| Test result | Pass / fail / blocked, with run date | Execution evidence |
| Defect ref | Linked defects and resolution status | Shows the issue was found and closed, not just found |
| Sign-off | Business owner name and date | The approval that makes it an accepted requirement |
| Release | Version the requirement shipped in | Audit and rollback reference |
| Status | Draft / approved / in build / tested / accepted / deferred | Current state at a glance |
| Change ref | Change control record for any post-approval change | Why the requirement differs from the signed version |

---

## Worked example

Three rows from an eligibility verification enhancement, sanitized.

| Req ID | Business need | Requirement statement | Type | Business rule | User story | Acceptance criteria | Test cases | Result | Sign-off | Status |
|---|---|---|---|---|---|---|---|---|---|---|
| REQ-ELIG-012 | Staff re-key insurance data the system already holds | When a patient record has an active coverage record, the system shall pre-populate the eligibility request from the stored coverage | Functional | BR-034 coverage precedence | ELIG-241 | AC-012.1 to AC-012.4 | SIT-088, REG-141, UAT-022 | Pass 11 Mar | J. Okafor 14 Mar | Accepted |
| REQ-ELIG-013 | Failed eligibility checks disappear with no owner | When an eligibility response returns an error, the system shall route the request to the exception queue with the payer error code preserved | Functional | BR-037 exception routing | ELIG-242 | AC-013.1 to AC-013.3 | SIT-089, UAT-023 | Pass 11 Mar | J. Okafor 14 Mar | Accepted |
| REQ-ELIG-014 | Response delays block registration at the desk | The system shall return an eligibility response or a timeout notice within 8 seconds at the 95th percentile | Non-functional | — | ELIG-243 | AC-014.1 | PERF-019 | Fail 09 Mar, pass 18 Mar after DEF-0442 | J. Okafor 20 Mar | Accepted |

Row three is the one worth noticing. A non-functional requirement, a failed first test, a linked defect, a re-test, and only then sign-off. That is what a real matrix looks like. A matrix with no failures in it has not been maintained, it has been written at the end.

---

## Coverage analysis

Run these three checks before every gate. Each one takes minutes and catches the thing that otherwise surfaces in production.

**Orphan requirements.** Requirements with no linked test case. These ship untested and nobody notices until a user finds the gap.

**Orphan tests.** Test cases with no linked requirement. Either the requirement was never documented, or the test is checking something nobody asked for. Both are worth knowing.

**Unapproved builds.** Requirements in build status with no business sign-off. This is the one that causes rework, because the thing being built was never confirmed.

A simple pivot over the matrix answers all three. In Excel it is a pivot table. Against a requirements database it is a SQL query joining requirements to test cases and filtering for nulls.

---

## How a change ripples

When an approved requirement changes, the matrix tells you what to reopen.

```
Requirement changes
  → Business rule still valid?        Check BR ref
  → Specification updated?            Check BRD / FRS ref
  → Design or data mapping affected?  Check design / interface ref
  → Stories need rewriting?           Check user story links
  → Acceptance criteria still true?   Check AC ref
  → Which tests must re-run?          Check test case IDs
  → Does sign-off still stand?        Re-approval required
  → Change control record created?    Change ref
```

Without this, the honest answer to "what else does this affect" is a guess made by whoever happens to remember the build. With it, the answer is a filter.

---

## Using it as audit evidence

In HIPAA-governed and SOX-governed environments, the matrix is usually the fastest path to control evidence.

- **"Show us the requirement behind this control."** Backward trace from the system behavior
- **"Show us it was tested before release."** Test case ID, result, and run date on the row
- **"Show us who approved it."** Sign-off column with name and date
- **"Show us it has not changed since approval."** Change ref, empty or pointing to an approved change record

The practical value is that nobody has to go find the people who worked on it. The row is the answer.

---

## Tooling

| Where it lives | Works well when | Watch out for |
|---|---|---|
| Confluence table linked to Jira | Stories and tests already live in Jira | Links break on project migration. Keep the Req ID stable and independent |
| Azure DevOps with linked work items | Requirements, tests, and defects in one tool | Native traceability is real but coverage reporting needs configuring |
| Excel or Smartsheet | Smaller programs, or a vendor-heavy engagement | Version control. One owner, one source file, or it forks within a month |
| Requirements management tool | Large regulated programs | Only as good as the discipline. The tool does not maintain it for you |

Whichever it is, the Req ID must be independent of the tool. Tools change. The requirement history should not have to.

---

## Definition of ready, from the matrix view

A requirement is ready to enter a sprint when its row has:

- [ ] Requirement statement written testably
- [ ] Type and priority assigned
- [ ] Business rule referenced, or explicitly none
- [ ] Specification section linked
- [ ] Acceptance criteria written and linked
- [ ] Planned test cases and test data identified with quality assurance
- [ ] Dependencies identified
- [ ] Business owner review and sign-off recorded

Half-filled rows at sprint entry are the leading indicator of mid-sprint scope change.

---

## What I have learned maintaining one

**Maintain it during, not after.** A matrix assembled at the end of a project is a reconstruction and everyone knows it. Fifteen minutes a week during the build produces something an auditor will accept. A week at the end produces something that merely looks complete.

**The backward trace is what people actually use.** Teams build the matrix for the forward trace, then spend the next year using it to answer "why does it do this." Optimize the business need and business rule columns for someone reading them cold.

**Non-functional requirements are where traceability usually breaks.** Performance, availability, and security requirements get written, then quietly never tested, because they do not fit a user story template. The coverage check catches them. Nothing else does.

**Stable IDs matter more than the tool.** Projects move from Jira to Azure DevOps, vendors change, programs get reorganized. The requirement ID is the thread that survives all of it, which is why it should never encode a tool, a sprint, or a team name.
