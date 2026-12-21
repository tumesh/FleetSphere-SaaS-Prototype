# FleetSphere | Value Stream Architecture & Market Intelligence Template

> **Purpose:** One reusable record per value stream. Copy this file for each of the 100 FleetSphere catalogue entries. Distinguish an **end-to-end value stream** from a **capability**, **process**, or **application feature** before approval.
>
> **Instructions:** Replace `TBD` with evidence-based content. Use stable IDs and links to authoritative records. Mark **Current / Target / Proposed / Verified** clearly. Do not assume a competitor offers a feature without validating edition, region and date.

## 0. Record control

| Field | Value |
|---|---|
| Value stream ID / version | VS-___ / v0.1 |
| Name / aliases | TBD |
| Domain / parent value stream | TBD |
| Classification | End-to-end value stream / stage / capability / process |
| Lifecycle status | Draft / Reviewed / Approved / Retired |
| Business owner / architect / steward | TBD |
| Created / last reviewed / next review | TBD |
| Tenant applicability / industry | TBD |
| Sources / evidence links | TBD |
| Confidentiality / data classification | TBD |
| Related ArchiMate / BPMN / ERD IDs | TBD |

## 1. Executive definition and value proposition

- **Business problem / customer need:** TBD
- **Trigger and entry conditions:** TBD
- **Value proposition:** TBD
- **Beneficiaries and customers:** TBD
- **Value delivered / measurable outcomes:** TBD
- **Scope boundaries (included / excluded):** TBD
- **Start event / end event / exit conditions:** TBD
- **Products and services enabled:** TBD
- **Strategic alignment / objectives / OKRs:** TBD
- **Assumptions, constraints, dependencies:** TBD

### Value stream stages

| Stage ID | Stage | Trigger | Activities | Responsible role | Input | Output | Exit criteria | KPI / SLA |
|---|---|---|---|---|---|---|---|---|
| VS-___-S01 | TBD | TBD | TBD | TBD | TBD | TBD | TBD | TBD |

## 2. Connected value streams: inputs, outputs and dependencies

> Document both upstream and downstream links. Each row is a directed interface; the same relationship should be referenced by the connected value stream.

| Interface ID | Direction (Inbound/Outbound/Bidirectional) | Connected VS ID and name | Stage / event | Input or output object | Data contract / schema | Producer → consumer | Mechanism (API/event/file/manual) | Frequency / latency | Quality / SLA | Failure and retry / exception handling | Owner |
|---|---|---|---|---|---|---|---|---|---|---|---|
| IF-001 | Inbound | VS-___ | TBD | TBD | TBD | TBD | TBD | TBD | TBD | TBD | TBD |
| IF-002 | Outbound | VS-___ | TBD | TBD | TBD | TBD | TBD | TBD | TBD | TBD | TBD |

**Dependency map:** Prerequisites: TBD · Parallel value streams: TBD · Feedback loops: TBD · Circular dependencies: TBD · Critical handoffs: TBD.

### Example: Maintenance Management interface

| Interface ID | Direction | Connected VS | Stage / event | Object | Contract | Producer → consumer | Mechanism | Frequency | SLA | Exception | Owner |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| IF-M01 | Inbound | Vehicle Diagnostics Management (#36) | Diagnostic fault raised | DiagnosticEvent | `vehicle_id`, `code`, `occurred_at` | Diagnostics → Maintenance | Event | Near real time | TBD | Queue/replay | Fleet IT |
| IF-M02 | Outbound | Fleet Availability Management (#28) | Work order scheduled | VehicleAvailabilityChange | `vehicle_id`, `unavailable_from`, `expected_return` | Maintenance → Operations | Event/API | On change | TBD | Reconcile | Fleet Operations |

## 3. Business capabilities and service catalogue

| Capability ID | Capability | Level (L1/L2/L3) | Business service delivered | Current maturity (1–5) | Target maturity | Criticality | Owner | Enabling application / module | Gap |
|---|---|---|---|---|---|---|---|---|---|
| CAP-001 | TBD | L2 | TBD | TBD | TBD | TBD | TBD | TBD | TBD |

**Capability dependencies / overlaps / reusable services:** TBD.

## 4. Business processes and operational workflows

| Process ID | BPMN link | Stage / capability | Trigger | Steps / decisions | Inputs | Outputs | Role (RACI) | Controls | Exceptions / escalations | Automation |
|---|---|---|---|---|---|---|---|---|---|---|
| BP-001 | TBD | TBD | TBD | TBD | TBD | TBD | TBD | TBD | TBD | TBD |

- **Happy path:** TBD
- **Alternative / exception paths:** TBD
- **Manual handoffs, rework, bottlenecks:** TBD
- **Business rules / approval thresholds / decision tables:** TBD
- **Cycle time, throughput, backlog, rework and cost baseline:** TBD

## 5. Stakeholders, roles and accountability

| Stakeholder / role | Internal / external | Interest / desired outcome | RACI (R/A/C/I) | Decision rights | Engagement cadence | Pain points / adoption risk |
|---|---|---|---|---|---|---|
| Fleet Manager | Internal | TBD | A | TBD | TBD | TBD |

**Personas and journeys:** TBD · **Change management / training:** TBD · **Accessibility and localization:** TBD.

## 6. Information, data and logical ERD mapping

| Entity ID / name | Master / reference / transaction / event | Definition | PK | FK / related entities | Cardinality / optionality | Source of truth | Data owner / steward | Sensitivity | Retention | Quality rule | Consumer |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ENT-001 | TBD | TBD | TBD | TBD | TBD | TBD | TBD | TBD | TBD | TBD | TBD |

- **ERD / schema version:** TBD
- **Canonical input and output payloads / event schemas:** TBD
- **Tenant key and cross-tenant restrictions:** TBD
- **History, effective dates, lineage, provenance, reconciliation:** TBD
- **Data quality KPIs, validation, deduplication and MDM rules:** TBD
- **Privacy impact, consent, residency, deletion, access requests:** TBD
- **Reporting datasets and analytical metrics:** TBD

## 7. Application, technology and integration architecture

| Component / service | Type (Business/App/Technology) | Current / target | Vendor / build | Functions / APIs | Owned data | Deployment / hosting | Integration / protocol | Availability / RTO / RPO | Security controls | Cost / licensing |
|---|---|---|---|---|---|---|---|---|---|---|
| APP-001 | Application | Target | TBD | TBD | TBD | TBD | TBD | TBD | TBD | TBD |

- **Architecture views:** Context / C4 / ArchiMate / sequence / deployment links: TBD
- **Frontend UX, mobile/offline, accessibility:** TBD
- **Backend, database, messaging, IoT / telematics, GIS, analytics:** TBD
- **API contracts, authentication, rate limits, idempotency, retries:** TBD
- **Observability, logs, alerts, tracing, backups, disaster recovery:** TBD
- **Performance, peak load, scalability, resilience, latency targets:** TBD
- **Build vs buy vs integrate decision:** TBD

### Multi-tenant SaaS design

| Concern | Decision / evidence |
|---|---|
| Tenant isolation (shared/RLS, schema, DB, dedicated stack) | TBD |
| Tenant-aware authorization and RBAC/ABAC | TBD |
| Subscription tier and module entitlements | TBD |
| Data residency and encryption / key management | TBD |
| Per-tenant quotas, metering, billing and noisy-neighbor controls | TBD |
| Configuration, extensibility, tenant-specific workflows | TBD |
| Provisioning, migration, offboarding and data export | TBD |

## 8. Regulatory, legal, security and risk requirements

> Verify applicability by jurisdiction, vehicle type, industry and operational scenario. Examples to assess in Canada/BC: provincial motor vehicle rules, commercial driver hours-of-service requirements, privacy legislation, occupational health and safety obligations, and applicable cybersecurity/contractual standards. Do not mark as applicable without legal/compliance review.

| Requirement ID | Law / regulation / standard / policy | Jurisdiction | Applicability rationale | Obligation / control | Evidence / audit artifact | Control owner | Test frequency | Gap / risk | Status |
|---|---|---|---|---|---|---|---|---|---|
| REG-001 | TBD | TBD | TBD | TBD | TBD | TBD | TBD | TBD | Unverified |

**Threats and risks:** privacy, location tracking, driver monitoring, safety, cyber, availability, third-party, data integrity, AI misuse. **Risk register / DPIA / security review links:** TBD.

## 9. KPIs, value realization and economics

| Metric ID | KPI / outcome | Definition / formula | Baseline (period) | Target / threshold | Measurement source | Cadence | Accountable owner | Business value / financial impact |
|---|---|---|---|---|---|---|---|---|
| KPI-001 | TBD | TBD | TBD | TBD | TBD | TBD | TBD | TBD |

**Cost drivers:** labor, fleet downtime, fuel, maintenance, licensing, cloud/telemetry, integration, compliance.  
**Value hypothesis:** savings / risk reduction / revenue / service improvement: TBD.  
**Benefits realization plan and confidence level:** TBD.

## 10. Current-state assessment and gaps

| Gap ID | Current state / pain point | Target state | Evidence / user research | Severity | Root cause | Impact / cost | Proposed remedy | Dependency | Priority |
|---|---|---|---|---|---|---|---|---|---|
| GAP-001 | TBD | TBD | TBD | TBD | TBD | TBD | TBD | TBD | TBD |

**Market white space / underserved segments:** TBD.  
**Customer jobs-to-be-done and unmet needs:** TBD.  
**Why existing tools fail or require workarounds:** TBD.  
**Validation interviews, sample size, and confidence:** TBD.

## 11. Market alternatives and competitor intelligence

> Candidate comparison set: Samsara, Geotab, Verizon Connect, Motive, Fleetio, Teletrac Navman, Webfleet, Azuga, Lytx, Fleet Complete. Evaluate only relevant vendors per value stream; verify claims against official product documentation and dated demonstrations.

| Vendor / product | Comparable capability | Feature / workflow coverage | Strength / competitive advantage | Limitations / gaps (evidence) | API / integration | Deployment / data control | Pricing / packaging (verified?) | Region / edition | Source URL and date | Confidence |
|---|---|---|---|---|---|---|---|---|---|---|
| TBD | TBD | TBD | TBD | TBD | TBD | TBD | TBD | TBD | TBD | Low / Med / High |

### FleetSphere differentiation scorecard

| Dimension | FleetSphere current | FleetSphere target | Strongest alternative | Evidence | Opportunity / response |
|---|---|---|---|---|---|
| Workflow completeness | TBD | TBD | TBD | TBD | TBD |
| Integration openness | TBD | TBD | TBD | TBD | TBD |
| Total cost of ownership | TBD | TBD | TBD | TBD | TBD |
| Tenant isolation / governance | TBD | TBD | TBD | TBD | TBD |
| Analytics / AI | TBD | TBD | TBD | TBD | TBD |
| Utility / field-service fit | TBD | TBD | TBD | TBD | TBD |

**Win/loss evidence:** TBD · **Differentiators proven vs aspirational:** TBD · **Build/partner/buy options:** TBD.

## 12. AI and automation opportunities

| AI ID | Use case / agent | Problem / decision supported | Data inputs and quality | Technique (rules/ML/LLM/optimization) | Human oversight | Expected KPI benefit | Privacy / bias / safety risk | Evaluation metric / test set | Feasibility / effort | Priority |
|---|---|---|---|---|---|---|---|---|---|---|
| AI-001 | TBD | TBD | TBD | TBD | TBD | TBD | TBD | TBD | TBD | TBD |

- **Candidate opportunities:** predictive maintenance, anomaly detection, route optimization, intelligent dispatch, document extraction, compliance evidence summarization, natural-language analytics, EV charging optimization.
- **Model governance:** data permissions, model provenance, drift monitoring, explainability, audit trail, rollback, cost per inference, human approval: TBD.
- **Proof-of-concept design:** baseline, dataset, holdout period, success threshold, red-team / failure cases, owner: TBD.
- **Do not automate consequential driver or employee evaluations without appropriate governance and human review.**

## 13. Requirements, backlog and delivery roadmap

| Requirement / story ID | Functional / nonfunctional | Description and acceptance criteria | Linked stage / capability / entity | MoSCoW priority | Dependency | Estimate | Release | Test / evidence | Status |
|---|---|---|---|---|---|---|---|---|---|
| REQ-001 | Functional | Given / When / Then: TBD | TBD | Must | TBD | TBD | TBD | TBD | Draft |

**MVP boundary:** TBD · **Pilot tenant and representative workflow:** TBD · **Milestones:** TBD · **Migration and integration cutover:** TBD · **Operational readiness and support:** TBD.

## 14. Architecture decisions and traceability

| ADR ID | Decision / options | Rationale and trade-offs | Status | Owner / date | Consequences / revisit trigger |
|---|---|---|---|---|---|
| ADR-001 | TBD | TBD | Proposed | TBD | TBD |

### Traceability chain

**Business outcome → Value stream → Stage → Capability → Process → Role → Data entity → Application service → Technology service → Control → KPI → Requirement / test.**

| Outcome ID | Stage ID | Capability ID | Process ID | Role ID | Entity ID | App/Tech ID | Control ID | KPI ID | Requirement/Test ID |
|---|---|---|---|---|---|---|---|---|---|
| TBD | TBD | TBD | TBD | TBD | TBD | TBD | TBD | TBD | TBD |

## 15. Validation and approval checklist

- [ ] Value stream boundary and stages agreed with business owner.
- [ ] All inbound and outbound value stream interfaces have owners and contracts.
- [ ] Capabilities, processes, roles and RACI mapped.
- [ ] Logical entities, PK/FK, cardinalities, source of truth and data ownership validated.
- [ ] Tenant isolation, security, privacy, resilience and NFRs reviewed.
- [ ] Jurisdiction-specific regulatory obligations reviewed by qualified owners.
- [ ] KPI baselines, targets and benefits supported by evidence.
- [ ] Market gaps and competitor claims sourced and dated.
- [ ] AI opportunities have feasibility, safety and evaluation criteria.
- [ ] Backlog, acceptance tests, architecture decisions and dependencies approved.

**Reviewers / decisions / signatures:** TBD  
**Open issues / next review date:** TBD
