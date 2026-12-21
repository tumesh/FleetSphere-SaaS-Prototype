# VS-019 | Fleet Operations Management

> **FleetSphere architecture working draft** · **Group:** Fleet Operations and Dispatch · **Status:** Proposed / not vendor-verified.  
> **Classification:** Candidate value stream or supporting capability. Formal end-to-end value stream boundaries require business validation.  
> **Source:** FleetSphere 100-item catalogue and reusable template. All content is a domain-informed design hypothesis, not a claim about a deployed system.

## 0. Record control

| Field | Value |
|---|---|
| ID / Version | VS-019 / v0.1 |
| Name | Fleet Operations Management |
| Group | Fleet Operations and Dispatch |
| Owner | Proposed: Dispatcher |
| Data steward | Proposed: Field Operations Coordinator |
| Lifecycle | Draft; validation required |
| Applicability | Commercial, municipal and utility fleet operators; jurisdiction dependent |
| Architecture references | ArchiMate 3.2, BPMN 2.0, FleetSphere logical ERD |
| Evidence maturity | Industry-informed hypothesis; review with fleet SMEs |

## 1. Executive definition and value proposition

- **Business need:** Provide a controlled, traceable process for **fleet operations management** across fleet operations.
- **Trigger:** Available assets, qualified drivers and service demand becomes available or an exception requires action.
- **Value proposition:** Improve fleet service continuity, cost transparency, safety and auditability through fleet operations management.
- **Customer / beneficiaries:** Drivers; Customers; Field Service; Safety.
- **Entry criteria:** Valid tenant context, authorized user, available upstream information, and applicable policy.
- **Exit criteria:** Executed trip, location events and utilization evidence; outcome recorded and downstream consumers notified.
- **Scope:** FleetSphere workflows, data, decisions, reporting and handoffs for this capability; exclude external legal determinations and unintegrated third-party execution.
- **Strategic alignment:** Availability, safety, efficiency, sustainability and total cost of ownership.

### Value stream stages

| Stage | Business process activity | Input | Output | Responsible role | Exit / control |
|---|---|---|---|---|---|
| S1 Initiate | Receive and validate request / event | Available assets, qualified drivers and service demand | Validated case | Dispatcher | Authorization and completeness |
| S2 Assess | Assess context, risk and resources | Validated case | Assessment | Field Operations Coordinator | Policy and data-quality check |
| S3 Execute | allocate | Approved assessment | Activity record | Dispatcher | Exception handling |
| S4 Verify | Review evidence and close | Activity record | Executed trip, location events and utilization evidence | Business owner | Audit trail and downstream notification |

## 2. Connected value streams: inputs, outputs and dependencies

**Input:** Available assets, qualified drivers and service demand. **Output:** Executed trip, location events and utilization evidence. Connections below are proposed directional dependencies; validate contracts and actual event direction during integration design.

| Interface ID | Direction | Connected value stream | Exchanged business object | Mechanism | Frequency | Accountable role | Failure handling | Status |
|---|---|---|---|---|---|---|---|---|
| IF-019-018 | Inbound | [Fleet Asset Valuation](../../02_Fleet_Acquisition_and_Asset_Lifecycle/VS-018_Fleet_Asset_Valuation/VS-018_Fleet_Asset_Valuation.md) (VS-018) | Approved Fleet Asset Valuation result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-019-017 | Inbound | [Fleet Disposal Management](../../02_Fleet_Acquisition_and_Asset_Lifecycle/VS-017_Fleet_Disposal_Management/VS-017_Fleet_Disposal_Management.md) (VS-017) | Approved Fleet Disposal Management result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-019-016 | Inbound | [Fleet Replacement Management](../../02_Fleet_Acquisition_and_Asset_Lifecycle/VS-016_Fleet_Replacement_Management/VS-016_Fleet_Replacement_Management.md) (VS-016) | Approved Fleet Replacement Management result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-019-015 | Inbound | [Fleet Asset Lifecycle Management](../../02_Fleet_Acquisition_and_Asset_Lifecycle/VS-015_Fleet_Asset_Lifecycle_Management/VS-015_Fleet_Asset_Lifecycle_Management.md) (VS-015) | Approved Fleet Asset Lifecycle Management result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-019-014 | Inbound | [Vehicle Assignment Management](../../02_Fleet_Acquisition_and_Asset_Lifecycle/VS-014_Vehicle_Assignment_Management/VS-014_Vehicle_Assignment_Management.md) (VS-014) | Approved Vehicle Assignment Management result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-019-013 | Inbound | [Vehicle Configuration Management](../../02_Fleet_Acquisition_and_Asset_Lifecycle/VS-013_Vehicle_Configuration_Management/VS-013_Vehicle_Configuration_Management.md) (VS-013) | Approved Vehicle Configuration Management result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-019-012 | Inbound | [Fleet Asset Registration](../../02_Fleet_Acquisition_and_Asset_Lifecycle/VS-012_Fleet_Asset_Registration/VS-012_Fleet_Asset_Registration.md) (VS-012) | Approved Fleet Asset Registration result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-019-011 | Inbound | [Vehicle Onboarding](../../02_Fleet_Acquisition_and_Asset_Lifecycle/VS-011_Vehicle_Onboarding/VS-011_Vehicle_Onboarding.md) (VS-011) | Approved Vehicle Onboarding result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-019-010 | Inbound | [Equipment Procurement](../../02_Fleet_Acquisition_and_Asset_Lifecycle/VS-010_Equipment_Procurement/VS-010_Equipment_Procurement.md) (VS-010) | Approved Equipment Procurement result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-019-009 | Inbound | [Vehicle Procurement](../../02_Fleet_Acquisition_and_Asset_Lifecycle/VS-009_Vehicle_Procurement/VS-009_Vehicle_Procurement.md) (VS-009) | Approved Vehicle Procurement result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-019-020 | Outbound | [Vehicle Dispatch Management](../../03_Fleet_Operations_and_Dispatch/VS-020_Vehicle_Dispatch_Management/VS-020_Vehicle_Dispatch_Management.md) (VS-020) | Fleet Operations Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-019-021 | Outbound | [Route Planning and Optimization](../../03_Fleet_Operations_and_Dispatch/VS-021_Route_Planning_and_Optimization/VS-021_Route_Planning_and_Optimization.md) (VS-021) | Fleet Operations Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-019-022 | Outbound | [Vehicle Scheduling](../../03_Fleet_Operations_and_Dispatch/VS-022_Vehicle_Scheduling/VS-022_Vehicle_Scheduling.md) (VS-022) | Fleet Operations Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-019-023 | Outbound | [Real-Time Fleet Monitoring](../../03_Fleet_Operations_and_Dispatch/VS-023_Real_Time_Fleet_Monitoring/VS-023_Real_Time_Fleet_Monitoring.md) (VS-023) | Fleet Operations Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-019-024 | Outbound | [Vehicle Location Tracking](../../03_Fleet_Operations_and_Dispatch/VS-024_Vehicle_Location_Tracking/VS-024_Vehicle_Location_Tracking.md) (VS-024) | Fleet Operations Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-019-025 | Outbound | [Geofencing Management](../../03_Fleet_Operations_and_Dispatch/VS-025_Geofencing_Management/VS-025_Geofencing_Management.md) (VS-025) | Fleet Operations Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-019-026 | Outbound | [Trip Management](../../03_Fleet_Operations_and_Dispatch/VS-026_Trip_Management/VS-026_Trip_Management.md) (VS-026) | Fleet Operations Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-019-027 | Outbound | [Fleet Utilization Management](../../03_Fleet_Operations_and_Dispatch/VS-027_Fleet_Utilization_Management/VS-027_Fleet_Utilization_Management.md) (VS-027) | Fleet Operations Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-019-028 | Outbound | [Fleet Availability Management](../../03_Fleet_Operations_and_Dispatch/VS-028_Fleet_Availability_Management/VS-028_Fleet_Availability_Management.md) (VS-028) | Fleet Operations Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-019-029 | Outbound | [Mobile Workforce Coordination](../../03_Fleet_Operations_and_Dispatch/VS-029_Mobile_Workforce_Coordination/VS-029_Mobile_Workforce_Coordination.md) (VS-029) | Fleet Operations Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-019-030 | Outbound | [Fleet Productivity Optimization](../../03_Fleet_Operations_and_Dispatch/VS-030_Fleet_Productivity_Optimization/VS-030_Fleet_Productivity_Optimization.md) (VS-030) | Fleet Operations Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-019-031 | Outbound | [Preventive Maintenance Management](../../04_Fleet_Maintenance_and_Reliability/VS-031_Preventive_Maintenance_Management/VS-031_Preventive_Maintenance_Management.md) (VS-031) | Fleet Operations Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |

**Cross-domain handoffs:** Use stable `tenant_id`, `asset_id`/`vehicle_id`, event ID and timestamp where applicable. Require schema versioning, idempotency keys, trace IDs, reconciliation, replay and access checks. No cross-tenant event delivery.

## 3. Business capabilities and service catalogue

| Capability ID | Capability | Level | Business service | Current maturity | Target maturity | Application module | Gap |
|---|---|---|---|---|---|---|---|
| CAP-019 | Fleet Operations Management | L2 candidate | Fleet Operations Management service | Assess | Define after discovery | FleetSphere / Fleet Operations and Dispatch | Validate workflow completeness and integrations |
| CAP-019-INT | Operations data exchange | L3 enabling | Inbound/outbound event and API service | Assess | Define | Integration layer | Standardize contracts |

## 4. Business processes and operational workflows

**Proposed BPMN process:** Receive request; plan; allocate; dispatch; monitor; close trip.

| Process ID | Process | Trigger | Role | Input | Output | Exception / escalation | Automation candidate |
|---|---|---|---|---|---|---|---|
| BP-019-01 | Initiate and validate fleet operations management | Available assets, qualified drivers and service demand | Dispatcher | Upstream record | Accepted request | Missing/invalid data → owner | Validation rules |
| BP-019-02 | Execute and approve | Accepted request | Field Operations Coordinator | Approved plan | Executed trip, location events and utilization evidence | Capacity/policy exception → supervisor | Workflow engine |
| BP-019-03 | Publish and reconcile | Completed record | Data steward | Executed trip, location events and utilization evidence | Downstream event / report | Delivery failure → retry/dead-letter | Event notification |

**Business rules:** Tenant access, valid asset/driver identifiers, effective dates, segregation of duties, evidence retention, and approval thresholds configured by tenant. **BPMN model:** To be drawn and approved.

## 5. Stakeholders, roles and accountability

| Stakeholder / role | RACI | Responsibility / decision right | Engagement |
|---|---|---|---|
| Dispatcher | A | Own outcome, service policy and approvals | Operational review |
| Field Operations Coordinator | R | Execute and validate workflow | Daily / event-driven |
| Drivers | C | Provide operational input and review impact | As required |
| FleetSphere Platform Administrator | R (technical) | Access, integrations, monitoring, tenant configuration | Continuous |
| Compliance / Security Officer | C | Review controls, privacy and audit evidence | At design and change |

**Other stakeholder groups:** Drivers; Customers; Field Service; Safety. **Change impacts:** training, mobile/offline access, accessibility, exception management and data stewardship.

## 6. Information, data and logical ERD mapping

**Relevant candidate entities:** Dispatch Request; Dispatch Order; Dispatch Assignment; Vehicle; Driver; Trip; Route; Vehicle Position; Geofence; Utilization Record; Tenant; UserAccount; OrgUnit; Location; AuditEntry.

| Entity | Role in this stream | Logical key | Related entity / FK | Ownership / data quality |
|---|---|---|---|---|
| Dispatch Request | Primary record | `dispatch_request_id` (proposed) | `tenant_id`; asset/driver links as applicable | Fleet Operations and Dispatch steward; unique IDs, timestamps, valid status |
| Dispatch Order | Supporting / reference | `dispatch_order_id` (proposed) | `tenant_id`; asset/driver links as applicable | Fleet Operations and Dispatch steward; unique IDs, timestamps, valid status |
| Dispatch Assignment | Supporting / reference | `dispatch_assignment_id` (proposed) | `tenant_id`; asset/driver links as applicable | Fleet Operations and Dispatch steward; unique IDs, timestamps, valid status |
| Vehicle | Supporting / reference | `vehicle_id` (proposed) | `tenant_id`; asset/driver links as applicable | Fleet Operations and Dispatch steward; unique IDs, timestamps, valid status |
| Driver | Supporting / reference | `driver_id` (proposed) | `tenant_id`; asset/driver links as applicable | Fleet Operations and Dispatch steward; unique IDs, timestamps, valid status |
| Trip | Supporting / reference | `trip_id` (proposed) | `tenant_id`; asset/driver links as applicable | Fleet Operations and Dispatch steward; unique IDs, timestamps, valid status |
| Route | Supporting / reference | `route_id` (proposed) | `tenant_id`; asset/driver links as applicable | Fleet Operations and Dispatch steward; unique IDs, timestamps, valid status |
| Vehicle Position | Supporting / reference | `vehicle_position_id` (proposed) | `tenant_id`; asset/driver links as applicable | Fleet Operations and Dispatch steward; unique IDs, timestamps, valid status |
| Geofence | Supporting / reference | `geofence_id` (proposed) | `tenant_id`; asset/driver links as applicable | Fleet Operations and Dispatch steward; unique IDs, timestamps, valid status |
| Utilization Record | Supporting / reference | `utilization_record_id` (proposed) | `tenant_id`; asset/driver links as applicable | Fleet Operations and Dispatch steward; unique IDs, timestamps, valid status |

**Input data:** Available assets, qualified drivers and service demand. **Output data:** Executed trip, location events and utilization evidence. **Quality rules:** non-null identifiers, valid effective periods, deduplicated external references, traceable changes. **Privacy:** minimize driver/location/financial personal data and apply role-based retention. **ERD:** validate PK/FK, cardinalities, ownership and schema names against FleetSphere logical model before DDL.

## 7. Application, technology and integration architecture

| Layer | Proposed component | Responsibility / interface | Nonfunctional consideration |
|---|---|---|---|
| Experience | React / responsive web and mobile | Fleet Operations Management dashboard, forms, task queue | Accessibility, localization, offline where needed |
| Domain API | Node.js / NestJS `fleet_operations_and_dispatch` module | Validate commands, query records, publish events | Tenant-aware authorization, rate limiting |
| Operational data | PostgreSQL | Dispatch Request and related transactional records | Tenant RLS or dedicated database; auditing |
| Integration | REST/webhooks/event bus | Connect upstream and downstream streams | Schema registry, retry, idempotency |
| Analytics | BI / governed data product | KPI and exception reporting | Data lineage, freshness, access controls |
| Security | OIDC, RBAC/ABAC, encryption | User, service and tenant trust | Least privilege, audit, secrets management |

**Deployment choice:** Shared pool with RLS for smaller tenants; database-per-tenant or dedicated stack for enterprise requirements. **Targets:** latency, RTO/RPO, availability, retention and cost to be set by tenant SLA.

## 8. Regulatory, legal, security and risk requirements

| Requirement / reference | Applicability | Control / evidence | Status |
|---|---|---|---|
| ISO 39001 (road traffic safety); applicable transport rules | Candidate reference standards, subject to scope and licensing | Requirements traceability, operational evidence and review | To validate |
| BC / Canadian privacy, transportation and occupational safety laws | Assess by tenant location, vehicle type and processing purpose | Legal applicability assessment; privacy impact assessment | Not assessed |
| Security and tenant segregation | All deployments | Tenant-scoped authorization, encryption, immutable audit trail | Design required |
| Record retention and incident response | Contract / jurisdiction dependent | Retention schedule, incident logs and recovery test | To define |

**Risks:** incorrect data, unauthorized access, inaccurate alerts, service interruption, unsafe automation, integration failure and missing regulatory evidence. **Owner:** Compliance / Legal to determine applicable obligations; this is not legal advice.

## 9. KPIs, value realization and economics

| KPI | Definition / calculation | Baseline | Target | Source | Owner |
|---|---|---|---|---|---|
| Process cycle time | Median elapsed time from accepted request to closed outcome | Measure in pilot | Set after baseline | Workflow timestamps | Dispatcher |
| First-pass completion | Cases completed without rework / total cases | Measure | Set after baseline | Workflow history | Process owner |
| Exception rate | Exceptions / completed cases | Measure | Set after baseline | Event and incident logs | Domain owner |
| Data quality | Valid mandatory fields / assessed records | Measure | Set after baseline | Data quality checks | Data steward |

**Value hypothesis:** Reduced manual work and delays; improved fleet operations management traceability. **TCO:** software, integration, training, support and data costs. No invented ROI or vendor prices.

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
| Samsara | Fleet Operations Management and adjacent operations workflows | Established product ecosystem, integrations or specialized UX (verify) | Official product documentation, demo, plan/region and date | Unverified |
| Verizon Connect | Fleet Operations Management and adjacent operations workflows | Established product ecosystem, integrations or specialized UX (verify) | Official product documentation, demo, plan/region and date | Unverified |
| Webfleet | Fleet Operations Management and adjacent operations workflows | Established product ecosystem, integrations or specialized UX (verify) | Official product documentation, demo, plan/region and date | Unverified |
| Geotab | Fleet Operations Management and adjacent operations workflows | Established product ecosystem, integrations or specialized UX (verify) | Official product documentation, demo, plan/region and date | Unverified |

**FleetSphere differentiation hypothesis:** More explicit cross-domain value-stream mapping, configurable multi-tenant packaging and enterprise architecture traceability. **Current vs target:** Concept/prototype vs proposed product; no production feature parity claim. **Decision criteria:** workflow depth, API openness, security, total cost, deployment, regional fit, implementation effort and support.

## 12. AI and automation opportunities

| Use case | Input data | Method | Human oversight | Success test | Risk |
|---|---|---|---|---|---|
| Dynamic routing, eta and dispatch recommendations | Dispatch Request; historical events; approved reference data | Rules, forecasting or optimization model as appropriate | Domain owner approves consequential action | Compare against manual baseline on holdout cases | Data drift, false positives, privacy |
| Natural-language workflow assistant | Authorized task and policy records | Retrieval-augmented generation | User reviews output before execution | Citation accuracy and task success rate | Hallucination and cross-tenant leakage |

**AI controls:** Data minimization, tenant-scoped retrieval, evaluation dataset, audit logs, explainability, drift monitoring, fallback and human approval. Do not autonomously score employees or make disciplinary decisions.

## 13. Requirements, backlog and delivery roadmap

| ID | Requirement | Acceptance criteria | Priority | Phase |
|---|---|---|---|---|
| REQ-019-01 | Create and manage fleet operations management records | Authorized tenant user can create, view, update and audit records | Must | MVP candidate |
| REQ-019-02 | Exchange events with connected streams | Valid schema, deduplication, retry and tenant boundary tests pass | Must | Integration |
| REQ-019-03 | Provide role-based dashboards and KPIs | KPI definitions and permissions approved by owner | Should | Analytics |
| REQ-019-04 | Evaluate dynamic routing, ETA and dispatch recommendations | Pilot meets documented baseline and safety acceptance criteria | Could | AI pilot |

**Delivery sequence:** Discover → Validate process and data → Implement CRUD/workflow → Integrate → Test controls → Pilot → Measure benefits. **Definition of done:** business owner signoff, security review, accessibility test, integration tests and operational support readiness.

## 14. Architecture decisions and traceability

| ADR | Proposed decision | Rationale | Status |
|---|---|---|---|
| ADR-019-01 | Canonical tenant-scoped IDs and event contracts | Prevent cross-domain duplication and cross-tenant leakage | Proposed |
| ADR-019-02 | Domain-owned data, published integration contracts | Reduce coupling between fleet modules | Proposed |

**Traceability:** Business outcome → VS-019 → stages S1–S4 → CAP-019 → BP-019 → Dispatch Request → API/event → control → KPI → acceptance test.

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

**Review owner:** Dispatcher (proposed) · **Approval:** Pending · **Next review:** TBD.
