# Requirements Intake &amp; Prioritization Framework

**Artifact type:** Reusable BA framework · governance and intake
**Used on:** Enterprise clinical and revenue cycle platform · policy administration and claims platform
**Audience:** Business analysts, product owners, domain owners, delivery leads, and the governance board that funds the work

---

## Why this exists

Most intake processes fail the same way. Requests arrive as one-line asks, sit in a queue nobody owns, get prioritized by whoever escalated loudest, and reach delivery teams incomplete. The team then absorbs the cost as mid-sprint scope change and everyone blames Agile.

This framework moves the work that causes that failure to the front: validate the submission before it enters the pipeline, scope it enough to estimate it, score it against criteria agreed in advance, and make the governance decision visible.

It is deliberately platform-agnostic. I have run it with intake in ServiceNow and the backlog in Jira, and with intake in a Smartsheet form and the backlog in Azure DevOps. The mechanics change, the gates do not.

---

## The lifecycle

```
1. INTAKE          Request submitted · completeness validated
2. QUALIFICATION   Duplicate check · routing · owner assigned
3. DISCOVERY       Elicitation · current/future state · gap and impact analysis
4. SCOPING         Business case · level of effort · configuration vs. custom build
5. PRIORITIZATION  Weighted scoring · governance board review
6. APPROVAL        Decision recorded · funded, deferred, or declined
7. HANDOFF         Requirements package to delivery · traceability established
```

Each stage gate has an owner, an entry condition, and an artifact. A request that cannot clear a gate goes back with a specific reason, not a silence.

---

## Gate 1: Intake and submission validation

The submitter completes a structured intake form. The analyst reviews and validates the submittal for completeness, accuracy, and compliant data before it enters enterprise review, because a request that enters the pipeline incomplete stays incomplete.

**Required at submission**

| Field | Why it is required |
|---|---|
| Requesting area and executive sponsor | Establishes who owns the decision, not just who asked |
| Problem statement | What is happening today and what it costs. Not a proposed solution |
| Affected business process | Anchors the request to a process we can map |
| Systems touched | Surfaces integration and downstream dependencies early |
| Volume and frequency | The input to any benefit calculation |
| Regulatory or compliance driver | HIPAA, SOX, or audit findings change the prioritization path |
| Desired outcome and success measure | If nobody can say what better looks like, discovery starts there |
| Requested date and the business reason behind it | Separates a real deadline from a preference |

**Validation checklist before the request moves on**

- [ ] Problem stated as a problem, not a solution
- [ ] Named business owner who can make decisions and sign off
- [ ] No existing request covers the same need (duplicate check against the open queue)
- [ ] Systems and interfaces identified at least provisionally
- [ ] Regulatory driver confirmed or ruled out
- [ ] Success measure stated in terms someone could later verify

**Common rejection reason:** the request names a system change rather than a business problem. "Add a field to the intake screen" is an answer to a question nobody wrote down. Sending it back with "what breaks today if we do nothing" usually reframes it within a day.

---

## Gate 2: Qualification and routing

- Deduplicate against the open queue and the known-issues log. Recurring requests often share a root cause that a single change resolves
- Classify as enhancement, defect, compliance, or new capability. Compliance and defect items follow an expedited path and bypass scoring
- Assign the analyst owner and the domain owner
- Set the discovery turnaround expectation. Roughly two weeks is realistic for a cross-system request; one week is achievable when stakeholders are responsive and the process is already documented

---

## Gate 3: Discovery

Requirements elicitation through discovery sessions, requirements workshops, and stakeholder interviews with the business, operational, clinical or underwriting, technical, and compliance stakeholders the request touches.

**Produced at this gate**

- Current-state process map and workflow diagrams in BPMN 2.0 using Visio or Lucidchart
- Future-state process model with the change clearly marked
- Business rules catalog, including the rules nobody has written down
- Gap, impact, and dependency analysis across upstream and downstream systems
- Data requirements: field-level data mapping, data flows, and the database schema implications
- Decision log capturing what was agreed, by whom, and what remains open
- Non-functional requirements where they apply: performance, availability, security, access control, privacy, and auditability

**The elicitation question that does the most work:** "what do you do today when this goes wrong?" The exception path is where the real business rules live, and it is almost never in the original request.

---

## Gate 4: Scoping and business case

Scoping produces enough to make a funding decision defensible, not a full specification. Full requirements come after approval.

**Business case inputs**

| Input | How it is derived |
|---|---|
| Current-state cost | Volume × handle time × loaded cost per hour, from the discovery baseline |
| Expected benefit | Hours recovered, error reduction, cycle time, or avoided penalty |
| ROI and cost-benefit analysis | Benefit against level of effort and ongoing support cost |
| Level of effort estimate | Ballpark from architecture and delivery, with the assumptions stated |
| Configuration vs. custom build analysis | Whether existing platform capability meets the requirement |
| Risk and dependency summary | What else must be true, and what breaks if it is not |

Estimates at this stage are rough on purpose. The honest output is a range with the assumptions visible, so governance is weighing options rather than approving a number that will move anyway.

---

## Gate 5: Prioritization

Scored against criteria agreed before any request was submitted, which is the point. Weights are set by the governance board and reviewed quarterly.

| Criterion | Weight | Scored on |
|---|---|---|
| Regulatory or compliance exposure | 25% | Mandated, audit finding, or discretionary |
| Business value | 20% | Revenue, cost, or risk impact from the business case |
| Operational impact | 15% | Users affected × frequency × severity of the current workaround |
| Strategic alignment | 15% | Fit with stated organizational priorities for the period |
| Effort and complexity | 15% | Inverse scored. Lower effort scores higher |
| Dependency risk | 10% | Inverse scored. Fewer blocking dependencies score higher |

**How to use the score.** The score orders the conversation, it does not make the decision. A request that scores third and unblocks two others belongs above a request that scores second. The value of scoring is that it forces the trade-off into the open, where someone has to defend reordering it.

**What the board sees:** a one-page summary per request with the problem, the recommendation, the score, the estimate range, dependencies, and what happens if it is deferred. Not the full discovery pack.

[A working version of this scoring model, applied to 26 revenue cycle requests, is live here.](https://oluadun10.github.io/rcm-automation-cockpit/)

---

## Gate 6: Approval and decision record

The governance board, operating as an enhancement board or demand review forum depending on the organization, approves, defers, or declines. The analyst records the decision, the rationale, and the date, because the same request returns in two quarters and the rationale is the only thing that prevents relitigating it from scratch.

Deferred requests get a review date, not an open-ended hold. A queue of indefinitely deferred items is how stakeholders learn to stop submitting.

---

## Gate 7: Handoff to delivery

An approved request becomes a requirements package, not a ticket.

**The package contains**

- Business Requirements Document and Functional Requirements Specification
- Epics, user stories, use cases, and testable acceptance criteria
- Process maps, data models, data mappings, and interface specifications
- Wireframes or UI prototypes where the change is user-facing
- Requirements Traceability Matrix seeded with business need, requirement, and planned test case
- Definition of ready confirmed before the work enters a sprint

**Definition of ready**

- [ ] Acceptance criteria a tester can execute without asking a follow-up question
- [ ] Dependencies identified and sequenced
- [ ] Data requirements and mappings documented
- [ ] Non-functional requirements stated where they apply
- [ ] Business owner has completed review, validation, and sign-off
- [ ] Test approach agreed with quality assurance

This gate is where most of the benefit comes from. Mid-sprint scope change is usually not a discipline problem on the delivery side. It is requirements entering a sprint before they were finished.

---

## Reporting and governance cadence

| Cadence | Audience | Content |
|---|---|---|
| Weekly | Analyst and domain owners | Queue aging, requests stalled at a gate, blockers needing escalation |
| Biweekly | Delivery leads | Approved pipeline, upcoming handoffs, dependency conflicts |
| Monthly | Governance board | Scored pipeline, approvals, deferrals, capacity against demand |
| Quarterly | Executive leadership | Throughput, cycle time by gate, delivered benefit against business case, weighting review |

Reporting is built on the intake data in SQL and published to Power BI or Tableau dashboards, so status is self-serve rather than assembled by hand each month. The executive view translates operational data into actionable recommendations, not a status dump.

**Metrics worth tracking**

- Intake volume and approval rate
- Cycle time by gate, which shows where the pipeline actually stalls
- Percentage of requests returned at validation, which measures intake quality over time
- Mid-sprint scope change rate, the lagging indicator that this framework is working
- Delivered benefit against business case estimate, which keeps future estimates honest

Metric definitions and a data dictionary sit alongside the dashboard, so the same term means the same thing to the board and to the delivery teams.

---

## Adapting it

**Smaller organization or single platform:** collapse qualification into intake and discovery into scoping. Keep the validation checklist and the definition of ready, which carry most of the value.

**Regulated environment:** the decision record and traceability matrix are not optional. Link requirement to approval to test evidence from the start and change control, audit, and control-evidence requests answer themselves.

**Where there is no governance board yet:** start by scoring and publishing the queue anyway. Making the trade-offs visible tends to create the forum faster than asking for one.

---

## What I have learned running it

**The validation gate is the whole framework.** Everything downstream depends on requests arriving complete. Returning an incomplete submission feels obstructive in week one and becomes normal by week four, once submitters see that complete requests move faster.

**Agreeing the weights before anything is submitted removes most of the argument.** Nobody can object to a criterion in the abstract. They can object vigorously to one applied to their request. Set the weights in a quiet month.

**A deferred decision still has to be a decision.** The queue items that damage credibility are not the declines, they are the ones that sat with no answer. People will accept no. They will stop submitting after silence.

**Scoring is a conversation tool, not an oracle.** The moment the number starts making decisions, people start gaming the inputs. Used to structure the discussion and force trade-offs into the open, it holds.
