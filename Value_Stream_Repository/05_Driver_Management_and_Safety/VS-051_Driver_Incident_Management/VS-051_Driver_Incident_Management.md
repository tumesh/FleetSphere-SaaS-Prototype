# VS-051 | Driver Incident Management

> **FleetSphere architecture working draft** · **Group:** Driver Management and Safety · **Status:** Proposed / not vendor-verified.  
> **Classification:** Candidate value stream or supporting capability. Formal end-to-end value stream boundaries require business validation.  
> **Source:** FleetSphere 100-item catalogue and reusable template. All content is a domain-informed design hypothesis, not a claim about a deployed system.

## 0. Record control

| Field | Value |
|---|---|
| ID / Version | VS-051 / v0.1 |
| Name | Driver Incident Management |
| Group | Driver Management and Safety |
| Owner | Proposed: Safety Manager |
| Data steward | Proposed: Compliance Officer |
| Lifecycle | Draft; validation required |
| Applicability | Commercial, municipal and utility fleet operators; jurisdiction dependent |
| Architecture references | ArchiMate 3.2, BPMN 2.0, FleetSphere logical ERD |
| Evidence maturity | Industry-informed hypothesis; review with fleet SMEs |

## 1. Executive definition and value proposition

- **Business need:** Provide a controlled, traceable process for **driver incident management** across fleet operations.
- **Trigger:** Driver assignment, trip and safety event becomes available or an exception requires action.
- **Value proposition:** Improve fleet service continuity, cost transparency, safety and auditability through driver incident management.
- **Customer / beneficiaries:** Drivers; HR; Insurer; Regulators.
- **Entry criteria:** Valid tenant context, authorized user, available upstream information, and applicable policy.
- **Exit criteria:** Verified qualification, safety response and corrective action; outcome recorded and downstream consumers notified.
- **Scope:** FleetSphere workflows, data, decisions, reporting and handoffs for this capability; exclude external legal determinations and unintegrated third-party execution.
- **Strategic alignment:** Availability, safety, efficiency, sustainability and total cost of ownership.

### Value stream stages

| Stage | Business process activity | Input | Output | Responsible role | Exit / control |
|---|---|---|---|---|---|
| S1 Initiate | Receive and validate request / event | Driver assignment, trip and safety event | Validated case | Safety Manager | Authorization and completeness |
| S2 Assess | Assess context, risk and resources | Validated case | Assessment | Compliance Officer | Policy and data-quality check |
| S3 Execute | investigate | Approved assessment | Activity record | Safety Manager | Exception handling |
| S4 Verify | Review evidence and close | Activity record | Verified qualification, safety response and corrective action | Business owner | Audit trail and downstream notification |

## 2. Connected value streams: inputs, outputs and dependencies

**Input:** Driver assignment, trip and safety event. **Output:** Verified qualification, safety response and corrective action. Connections below are proposed directional dependencies; validate contracts and actual event direction during integration design.

| Interface ID | Direction | Connected value stream | Exchanged business object | Mechanism | Frequency | Accountable role | Failure handling | Status |
|---|---|---|---|---|---|---|---|---|
| IF-051-053 | Inbound | [Video Safety Monitoring](../../05_Driver_Management_and_Safety/VS-053_Video_Safety_Monitoring/VS-053_Video_Safety_Monitoring.md) (VS-053) | Approved Video Safety Monitoring result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-051-054 | Inbound | [Collision Detection and Response](../../05_Driver_Management_and_Safety/VS-054_Collision_Detection_and_Response/VS-054_Collision_Detection_and_Response.md) (VS-054) | Approved Collision Detection and Response result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-051-043 | Inbound | [Driver Lifecycle Management](../../05_Driver_Management_and_Safety/VS-043_Driver_Lifecycle_Management/VS-043_Driver_Lifecycle_Management.md) (VS-043) | Approved Driver Lifecycle Management result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-051-031 | Inbound | [Preventive Maintenance Management](../../04_Fleet_Maintenance_and_Reliability/VS-031_Preventive_Maintenance_Management/VS-031_Preventive_Maintenance_Management.md) (VS-031) | Approved Preventive Maintenance Management result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-051-055 | Outbound | [Fuel Consumption Management](../../06_Fuel_Energy_and_Sustainability/VS-055_Fuel_Consumption_Management/VS-055_Fuel_Consumption_Management.md) (VS-055) | Driver Incident Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-051-071 | Outbound | [Incident Investigation Management](../../07_Compliance_Risk_and_Governance/VS-071_Incident_Investigation_Management/VS-071_Incident_Investigation_Management.md) (VS-071) | Driver Incident Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |

**Cross-domain handoffs:** Use stable `tenant_id`, `asset_id`/`vehicle_id`, event ID and timestamp where applicable. Require schema versioning, idempotency keys, trace IDs, reconciliation, replay and access checks. No cross-tenant event delivery.

## 3. Business capabilities and service catalogue

| Capability ID | Capability | Level | Business service | Current maturity | Target maturity | Application module | Gap |
|---|---|---|---|---|---|---|---|
| CAP-051 | Driver Incident Management | L2 candidate | Driver Incident Management service | Assess | Define after discovery | FleetSphere / Driver Management and Safety | Validate workflow completeness and integrations |
| CAP-051-INT | Safety data exchange | L3 enabling | Inbound/outbound event and API service | Assess | Define | Integration layer | Standardize contracts |

## 4. Business processes and operational workflows

**Proposed BPMN process:** Verify qualifications; monitor; investigate; coach; document closure.

| Process ID | Process | Trigger | Role | Input | Output | Exception / escalation | Automation candidate |
|---|---|---|---|---|---|---|---|
| BP-051-01 | Initiate and validate driver incident management | Driver assignment, trip and safety event | Safety Manager | Upstream record | Accepted request | Missing/invalid data → owner | Validation rules |
| BP-051-02 | Execute and approve | Accepted request | Compliance Officer | Approved plan | Verified qualification, safety response and corrective action | Capacity/policy exception → supervisor | Workflow engine |
| BP-051-03 | Publish and reconcile | Completed record | Data steward | Verified qualification, safety response and corrective action | Downstream event / report | Delivery failure → retry/dead-letter | Event notification |

**Business rules:** Tenant access, valid asset/driver identifiers, effective dates, segregation of duties, evidence retention, and approval thresholds configured by tenant. **BPMN model:** To be drawn and approved.

## 5. Stakeholders, roles and accountability

| Stakeholder / role | RACI | Responsibility / decision right | Engagement |
|---|---|---|---|
| Safety Manager | A | Own outcome, service policy and approvals | Operational review |
| Compliance Officer | R | Execute and validate workflow | Daily / event-driven |
| Drivers | C | Provide operational input and review impact | As required |
| FleetSphere Platform Administrator | R (technical) | Access, integrations, monitoring, tenant configuration | Continuous |
| Compliance / Security Officer | C | Review controls, privacy and audit evidence | At design and change |

**Other stakeholder groups:** Drivers; HR; Insurer; Regulators. **Change impacts:** training, mobile/offline access, accessibility, exception management and data stewardship.

## 6. Information, data and logical ERD mapping

**Relevant candidate entities:** Driver; Driver License; Qualification; Duty Log; Behavior Event; Coaching Session; Safety Incident; Video Evidence; Corrective Action; Tenant; UserAccount; OrgUnit; Location; AuditEntry.

| Entity | Role in this stream | Logical key | Related entity / FK | Ownership / data quality |
|---|---|---|---|---|
| Driver | Primary record | `driver_id` (proposed) | `tenant_id`; asset/driver links as applicable | Driver Management and Safety steward; unique IDs, timestamps, valid status |
| Driver License | Supporting / reference | `driver_license_id` (proposed) | `tenant_id`; asset/driver links as applicable | Driver Management and Safety steward; unique IDs, timestamps, valid status |
| Qualification | Supporting / reference | `qualification_id` (proposed) | `tenant_id`; asset/driver links as applicable | Driver Management and Safety steward; unique IDs, timestamps, valid status |
| Duty Log | Supporting / reference | `duty_log_id` (proposed) | `tenant_id`; asset/driver links as applicable | Driver Management and Safety steward; unique IDs, timestamps, valid status |
| Behavior Event | Supporting / reference | `behavior_event_id` (proposed) | `tenant_id`; asset/driver links as applicable | Driver Management and Safety steward; unique IDs, timestamps, valid status |
| Coaching Session | Supporting / reference | `coaching_session_id` (proposed) | `tenant_id`; asset/driver links as applicable | Driver Management and Safety steward; unique IDs, timestamps, valid status |
| Safety Incident | Supporting / reference | `safety_incident_id` (proposed) | `tenant_id`; asset/driver links as applicable | Driver Management and Safety steward; unique IDs, timestamps, valid status |
| Video Evidence | Supporting / reference | `video_evidence_id` (proposed) | `tenant_id`; asset/driver links as applicable | Driver Management and Safety steward; unique IDs, timestamps, valid status |
| Corrective Action | Supporting / reference | `corrective_action_id` (proposed) | `tenant_id`; asset/driver links as applicable | Driver Management and Safety steward; unique IDs, timestamps, valid status |

**Input data:** Driver assignment, trip and safety event. **Output data:** Verified qualification, safety response and corrective action. **Quality rules:** non-null identifiers, valid effective periods, deduplicated external references, traceable changes. **Privacy:** minimize driver/location/financial personal data and apply role-based retention. **ERD:** validate PK/FK, cardinalities, ownership and schema names against FleetSphere logical model before DDL.

## 7. Application, technology and integration architecture

| Layer | Proposed component | Responsibility / interface | Nonfunctional consideration |
|---|---|---|---|
| Experience | React / responsive web and mobile | Driver Incident Management dashboard, forms, task queue | Accessibility, localization, offline where needed |
| Domain API | Node.js / NestJS `driver_management_and_safety` module | Validate commands, query records, publish events | Tenant-aware authorization, rate limiting |
| Operational data | PostgreSQL | Driver and related transactional records | Tenant RLS or dedicated database; auditing |
| Integration | REST/webhooks/event bus | Connect upstream and downstream streams | Schema registry, retry, idempotency |
| Analytics | BI / governed data product | KPI and exception reporting | Data lineage, freshness, access controls |
| Security | OIDC, RBAC/ABAC, encryption | User, service and tenant trust | Least privilege, audit, secrets management |

**Deployment choice:** Shared pool with RLS for smaller tenants; database-per-tenant or dedicated stack for enterprise requirements. **Targets:** latency, RTO/RPO, availability, retention and cost to be set by tenant SLA.

## 8. Regulatory, legal, security and risk requirements

| Requirement / reference | Applicability | Control / evidence | Status |
|---|---|---|---|
| ISO 39001; applicable hours-of-service and privacy requirements | Candidate reference standards, subject to scope and licensing | Requirements traceability, operational evidence and review | To validate |
| BC / Canadian privacy, transportation and occupational safety laws | Assess by tenant location, vehicle type and processing purpose | Legal applicability assessment; privacy impact assessment | Not assessed |
| Security and tenant segregation | All deployments | Tenant-scoped authorization, encryption, immutable audit trail | Design required |
| Record retention and incident response | Contract / jurisdiction dependent | Retention schedule, incident logs and recovery test | To define |

**Risks:** incorrect data, unauthorized access, inaccurate alerts, service interruption, unsafe automation, integration failure and missing regulatory evidence. **Owner:** Compliance / Legal to determine applicable obligations; this is not legal advice.

## 9. KPIs, value realization and economics

| KPI | Definition / calculation | Baseline | Target | Source | Owner |
|---|---|---|---|---|---|
| Process cycle time | Median elapsed time from accepted request to closed outcome | Measure in pilot | Set after baseline | Workflow timestamps | Safety Manager |
| First-pass completion | Cases completed without rework / total cases | Measure | Set after baseline | Workflow history | Process owner |
| Exception rate | Exceptions / completed cases | Measure | Set after baseline | Event and incident logs | Domain owner |
| Data quality | Valid mandatory fields / assessed records | Measure | Set after baseline | Data quality checks | Data steward |

**Value hypothesis:** Reduced manual work and delays; improved driver incident management traceability. **TCO:** software, integration, training, support and data costs. No invented ROI or vendor prices.

## 10. Current-state assessment and market gaps

| Gap / hypothesis | Evidence required | Business impact | Proposed FleetSphere response | Priority |
|---|---|---|---|---|
| Fragmented workflows and manual handoffs | Customer interviews and workflow observation | Rework and latency | Unified task and event history | Validate |
| Limited cross-stream traceability | Interface inventory / API review | Incomplete operational context | Linked value stream events and entities | Validate |
| Tenant-specific reporting and integration complexity | Pilot tenant requirements | Implementation cost | Configurable connectors and KPIs | Validate |

**Underserved market segment to test:** Utility and field-service fleets needing end-to-end lifecycle integration. **Research plan:** interview operators, compare vendor editions and measure task completion time. Do not label these as proven competitor weaknesses.

## 11. Market alternatives and competitor intelligence

| Candidate competitor | Relevant comparison | Possible advantage to investigate | Evidence needed | Status |
|---|---|---|---|---|
| Lytx | Driver Incident Management and adjacent safety workflows | Established product ecosystem, integrations or specialized UX (verify) | Official product documentation, demo, plan/region and date | Unverified |
| Motive | Driver Incident Management and adjacent safety workflows | Established product ecosystem, integrations or specialized UX (verify) | Official product documentation, demo, plan/region and date | Unverified |
| Samsara | Driver Incident Management and adjacent safety workflows | Established product ecosystem, integrations or specialized UX (verify) | Official product documentation, demo, plan/region and date | Unverified |
| Azuga | Driver Incident Management and adjacent safety workflows | Established product ecosystem, integrations or specialized UX (verify) | Official product documentation, demo, plan/region and date | Unverified |

**FleetSphere differentiation hypothesis:** More explicit cross-domain value-stream mapping, configurable multi-tenant packaging and enterprise architecture traceability. **Current vs target:** Concept/prototype vs proposed product; no production feature parity claim. **Decision criteria:** workflow depth, API openness, security, total cost, deployment, regional fit, implementation effort and support.

## 12. AI and automation opportunities

| Use case | Input data | Method | Human oversight | Success test | Risk |
|---|---|---|---|---|---|
| Risk event triage and privacy-aware safety insights | Driver; historical events; approved reference data | Rules, forecasting or optimization model as appropriate | Domain owner approves consequential action | Compare against manual baseline on holdout cases | Data drift, false positives, privacy |
| Natural-language workflow assistant | Authorized task and policy records | Retrieval-augmented generation | User reviews output before execution | Citation accuracy and task success rate | Hallucination and cross-tenant leakage |

**AI controls:** Data minimization, tenant-scoped retrieval, evaluation dataset, audit logs, explainability, drift monitoring, fallback and human approval. Do not autonomously score employees or make disciplinary decisions.

## 13. Requirements, backlog and delivery roadmap

| ID | Requirement | Acceptance criteria | Priority | Phase |
|---|---|---|---|---|
| REQ-051-01 | Create and manage driver incident management records | Authorized tenant user can create, view, update and audit records | Must | MVP candidate |
| REQ-051-02 | Exchange events with connected streams | Valid schema, deduplication, retry and tenant boundary tests pass | Must | Integration |
| REQ-051-03 | Provide role-based dashboards and KPIs | KPI definitions and permissions approved by owner | Should | Analytics |
| REQ-051-04 | Evaluate risk event triage and privacy-aware safety insights | Pilot meets documented baseline and safety acceptance criteria | Could | AI pilot |

**Delivery sequence:** Discover → Validate process and data → Implement CRUD/workflow → Integrate → Test controls → Pilot → Measure benefits. **Definition of done:** business owner signoff, security review, accessibility test, integration tests and operational support readiness.

## 14. Architecture decisions and traceability

| ADR | Proposed decision | Rationale | Status |
|---|---|---|---|
| ADR-051-01 | Canonical tenant-scoped IDs and event contracts | Prevent cross-domain duplication and cross-tenant leakage | Proposed |
| ADR-051-02 | Domain-owned data, published integration contracts | Reduce coupling between fleet modules | Proposed |

**Traceability:** Business outcome → VS-051 → stages S1–S4 → CAP-051 → BP-051 → Driver → API/event → control → KPI → acceptance test.

## 15. Validation and approval checklist

- [ ] Confirm whether this item is an end-to-end value stream, a stage, a capability or a process.
- [ ] Confirm inbound/outbound connected value streams and directional contracts.
- [ ] Review process stages, RACI, business rules and exception paths with domain SMEs.
- [ ] Verify entity names, primary/foreign keys, cardinalities and data stewardship.
- [ ] Validate tenant isolation, authorization, privacy, resilience and audit requirements.
- [ ] Determine applicable laws and standards with qualified compliance/legal owners.
- [ ] Baseline KPIs and quantify value hypotheses using operational data.
- [ ] Validate competitor features, editions, region, pricing and evidence dates.
- [ ] Evaluate AI opportunities with human oversight and measurable pilot criteria.
- [ ] Approve architecture decisions, roadmap and acceptance tests.

**Review owner:** Safety Manager (proposed) · **Approval:** Pending · **Next review:** TBD.
