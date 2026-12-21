# VS-031 | Preventive Maintenance Management

> **FleetSphere architecture working draft** · **Group:** Fleet Maintenance and Reliability · **Status:** Proposed / not vendor-verified.  
> **Classification:** Candidate value stream or supporting capability. Formal end-to-end value stream boundaries require business validation.  
> **Source:** FleetSphere 100-item catalogue and reusable template. All content is a domain-informed design hypothesis, not a claim about a deployed system.

## 0. Record control

| Field | Value |
|---|---|
| ID / Version | VS-031 / v0.1 |
| Name | Preventive Maintenance Management |
| Group | Fleet Maintenance and Reliability |
| Owner | Proposed: Maintenance Planner |
| Data steward | Proposed: Service Manager |
| Lifecycle | Draft; validation required |
| Applicability | Commercial, municipal and utility fleet operators; jurisdiction dependent |
| Architecture references | ArchiMate 3.2, BPMN 2.0, FleetSphere logical ERD |
| Evidence maturity | Industry-informed hypothesis; review with fleet SMEs |

## 1. Executive definition and value proposition

- **Business need:** Provide a controlled, traceable process for **preventive maintenance management** across fleet operations.
- **Trigger:** Asset condition, fault alert and service schedule becomes available or an exception requires action.
- **Value proposition:** Improve fleet service continuity, cost transparency, safety and auditability through preventive maintenance management.
- **Customer / beneficiaries:** Drivers; Parts Supplier; Operations; Safety.
- **Entry criteria:** Valid tenant context, authorized user, available upstream information, and applicable policy.
- **Exit criteria:** Completed repair, updated availability and maintenance cost; outcome recorded and downstream consumers notified.
- **Scope:** FleetSphere workflows, data, decisions, reporting and handoffs for this capability; exclude external legal determinations and unintegrated third-party execution.
- **Strategic alignment:** Availability, safety, efficiency, sustainability and total cost of ownership.

### Value stream stages

| Stage | Business process activity | Input | Output | Responsible role | Exit / control |
|---|---|---|---|---|---|
| S1 Initiate | Receive and validate request / event | Asset condition, fault alert and service schedule | Validated case | Maintenance Planner | Authorization and completeness |
| S2 Assess | Assess context, risk and resources | Validated case | Assessment | Service Manager | Policy and data-quality check |
| S3 Execute | prioritize | Approved assessment | Activity record | Maintenance Planner | Exception handling |
| S4 Verify | Review evidence and close | Activity record | Completed repair, updated availability and maintenance cost | Business owner | Audit trail and downstream notification |

## 2. Connected value streams: inputs, outputs and dependencies

**Input:** Asset condition, fault alert and service schedule. **Output:** Completed repair, updated availability and maintenance cost. Connections below are proposed directional dependencies; validate contracts and actual event direction during integration design.

| Interface ID | Direction | Connected value stream | Exchanged business object | Mechanism | Frequency | Accountable role | Failure handling | Status |
|---|---|---|---|---|---|---|---|---|
| IF-031-030 | Inbound | [Fleet Productivity Optimization](../../03_Fleet_Operations_and_Dispatch/VS-030_Fleet_Productivity_Optimization/VS-030_Fleet_Productivity_Optimization.md) (VS-030) | Approved Fleet Productivity Optimization result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-031-029 | Inbound | [Mobile Workforce Coordination](../../03_Fleet_Operations_and_Dispatch/VS-029_Mobile_Workforce_Coordination/VS-029_Mobile_Workforce_Coordination.md) (VS-029) | Approved Mobile Workforce Coordination result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-031-028 | Inbound | [Fleet Availability Management](../../03_Fleet_Operations_and_Dispatch/VS-028_Fleet_Availability_Management/VS-028_Fleet_Availability_Management.md) (VS-028) | Approved Fleet Availability Management result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-031-027 | Inbound | [Fleet Utilization Management](../../03_Fleet_Operations_and_Dispatch/VS-027_Fleet_Utilization_Management/VS-027_Fleet_Utilization_Management.md) (VS-027) | Approved Fleet Utilization Management result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-031-026 | Inbound | [Trip Management](../../03_Fleet_Operations_and_Dispatch/VS-026_Trip_Management/VS-026_Trip_Management.md) (VS-026) | Approved Trip Management result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-031-025 | Inbound | [Geofencing Management](../../03_Fleet_Operations_and_Dispatch/VS-025_Geofencing_Management/VS-025_Geofencing_Management.md) (VS-025) | Approved Geofencing Management result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-031-024 | Inbound | [Vehicle Location Tracking](../../03_Fleet_Operations_and_Dispatch/VS-024_Vehicle_Location_Tracking/VS-024_Vehicle_Location_Tracking.md) (VS-024) | Approved Vehicle Location Tracking result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-031-023 | Inbound | [Real-Time Fleet Monitoring](../../03_Fleet_Operations_and_Dispatch/VS-023_Real_Time_Fleet_Monitoring/VS-023_Real_Time_Fleet_Monitoring.md) (VS-023) | Approved Real-Time Fleet Monitoring result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-031-022 | Inbound | [Vehicle Scheduling](../../03_Fleet_Operations_and_Dispatch/VS-022_Vehicle_Scheduling/VS-022_Vehicle_Scheduling.md) (VS-022) | Approved Vehicle Scheduling result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-031-021 | Inbound | [Route Planning and Optimization](../../03_Fleet_Operations_and_Dispatch/VS-021_Route_Planning_and_Optimization/VS-021_Route_Planning_and_Optimization.md) (VS-021) | Approved Route Planning and Optimization result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-031-020 | Inbound | [Vehicle Dispatch Management](../../03_Fleet_Operations_and_Dispatch/VS-020_Vehicle_Dispatch_Management/VS-020_Vehicle_Dispatch_Management.md) (VS-020) | Approved Vehicle Dispatch Management result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-031-019 | Inbound | [Fleet Operations Management](../../03_Fleet_Operations_and_Dispatch/VS-019_Fleet_Operations_Management/VS-019_Fleet_Operations_Management.md) (VS-019) | Approved Fleet Operations Management result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-031-032 | Outbound | [Predictive Maintenance Management](../../04_Fleet_Maintenance_and_Reliability/VS-032_Predictive_Maintenance_Management/VS-032_Predictive_Maintenance_Management.md) (VS-032) | Preventive Maintenance Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-031-033 | Outbound | [Corrective Maintenance Management](../../04_Fleet_Maintenance_and_Reliability/VS-033_Corrective_Maintenance_Management/VS-033_Corrective_Maintenance_Management.md) (VS-033) | Preventive Maintenance Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-031-034 | Outbound | [Vehicle Inspection Management](../../04_Fleet_Maintenance_and_Reliability/VS-034_Vehicle_Inspection_Management/VS-034_Vehicle_Inspection_Management.md) (VS-034) | Preventive Maintenance Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-031-035 | Outbound | [Maintenance Work Order Management](../../04_Fleet_Maintenance_and_Reliability/VS-035_Maintenance_Work_Order_Management/VS-035_Maintenance_Work_Order_Management.md) (VS-035) | Preventive Maintenance Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-031-036 | Outbound | [Vehicle Diagnostics Management](../../04_Fleet_Maintenance_and_Reliability/VS-036_Vehicle_Diagnostics_Management/VS-036_Vehicle_Diagnostics_Management.md) (VS-036) | Preventive Maintenance Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-031-037 | Outbound | [Maintenance Scheduling](../../04_Fleet_Maintenance_and_Reliability/VS-037_Maintenance_Scheduling/VS-037_Maintenance_Scheduling.md) (VS-037) | Preventive Maintenance Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-031-038 | Outbound | [Parts and Inventory Management](../../04_Fleet_Maintenance_and_Reliability/VS-038_Parts_and_Inventory_Management/VS-038_Parts_and_Inventory_Management.md) (VS-038) | Preventive Maintenance Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-031-039 | Outbound | [Maintenance Cost Management](../../04_Fleet_Maintenance_and_Reliability/VS-039_Maintenance_Cost_Management/VS-039_Maintenance_Cost_Management.md) (VS-039) | Preventive Maintenance Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-031-040 | Outbound | [Warranty Management](../../04_Fleet_Maintenance_and_Reliability/VS-040_Warranty_Management/VS-040_Warranty_Management.md) (VS-040) | Preventive Maintenance Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-031-041 | Outbound | [Vehicle Reliability Management](../../04_Fleet_Maintenance_and_Reliability/VS-041_Vehicle_Reliability_Management/VS-041_Vehicle_Reliability_Management.md) (VS-041) | Preventive Maintenance Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-031-042 | Outbound | [Breakdown and Roadside Assistance Management](../../04_Fleet_Maintenance_and_Reliability/VS-042_Breakdown_and_Roadside_Assistance_Management/VS-042_Breakdown_and_Roadside_Assistance_Management.md) (VS-042) | Preventive Maintenance Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-031-043 | Outbound | [Driver Lifecycle Management](../../05_Driver_Management_and_Safety/VS-043_Driver_Lifecycle_Management/VS-043_Driver_Lifecycle_Management.md) (VS-043) | Preventive Maintenance Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |

**Cross-domain handoffs:** Use stable `tenant_id`, `asset_id`/`vehicle_id`, event ID and timestamp where applicable. Require schema versioning, idempotency keys, trace IDs, reconciliation, replay and access checks. No cross-tenant event delivery.

## 3. Business capabilities and service catalogue

| Capability ID | Capability | Level | Business service | Current maturity | Target maturity | Application module | Gap |
|---|---|---|---|---|---|---|---|
| CAP-031 | Preventive Maintenance Management | L2 candidate | Preventive Maintenance Management service | Assess | Define after discovery | FleetSphere / Fleet Maintenance and Reliability | Validate workflow completeness and integrations |
| CAP-031-INT | Maintenance data exchange | L3 enabling | Inbound/outbound event and API service | Assess | Define | Integration layer | Standardize contracts |

## 4. Business processes and operational workflows

**Proposed BPMN process:** Inspect; diagnose; prioritize; schedule; repair; verify; close.

| Process ID | Process | Trigger | Role | Input | Output | Exception / escalation | Automation candidate |
|---|---|---|---|---|---|---|---|
| BP-031-01 | Initiate and validate preventive maintenance management | Asset condition, fault alert and service schedule | Maintenance Planner | Upstream record | Accepted request | Missing/invalid data → owner | Validation rules |
| BP-031-02 | Execute and approve | Accepted request | Service Manager | Approved plan | Completed repair, updated availability and maintenance cost | Capacity/policy exception → supervisor | Workflow engine |
| BP-031-03 | Publish and reconcile | Completed record | Data steward | Completed repair, updated availability and maintenance cost | Downstream event / report | Delivery failure → retry/dead-letter | Event notification |

**Business rules:** Tenant access, valid asset/driver identifiers, effective dates, segregation of duties, evidence retention, and approval thresholds configured by tenant. **BPMN model:** To be drawn and approved.

## 5. Stakeholders, roles and accountability

| Stakeholder / role | RACI | Responsibility / decision right | Engagement |
|---|---|---|---|
| Maintenance Planner | A | Own outcome, service policy and approvals | Operational review |
| Service Manager | R | Execute and validate workflow | Daily / event-driven |
| Drivers | C | Provide operational input and review impact | As required |
| FleetSphere Platform Administrator | R (technical) | Access, integrations, monitoring, tenant configuration | Continuous |
| Compliance / Security Officer | C | Review controls, privacy and audit evidence | At design and change |

**Other stakeholder groups:** Drivers; Parts Supplier; Operations; Safety. **Change impacts:** training, mobile/offline access, accessibility, exception management and data stewardship.

## 6. Information, data and logical ERD mapping

**Relevant candidate entities:** Maintenance Plan; Maintenance Schedule; Work Order; Inspection; Defect; Diagnostic Event; Part; Inventory Stock; Failure Event; Tenant; UserAccount; OrgUnit; Location; AuditEntry.

| Entity | Role in this stream | Logical key | Related entity / FK | Ownership / data quality |
|---|---|---|---|---|
| Maintenance Plan | Primary record | `maintenance_plan_id` (proposed) | `tenant_id`; asset/driver links as applicable | Fleet Maintenance and Reliability steward; unique IDs, timestamps, valid status |
| Maintenance Schedule | Supporting / reference | `maintenance_schedule_id` (proposed) | `tenant_id`; asset/driver links as applicable | Fleet Maintenance and Reliability steward; unique IDs, timestamps, valid status |
| Work Order | Supporting / reference | `work_order_id` (proposed) | `tenant_id`; asset/driver links as applicable | Fleet Maintenance and Reliability steward; unique IDs, timestamps, valid status |
| Inspection | Supporting / reference | `inspection_id` (proposed) | `tenant_id`; asset/driver links as applicable | Fleet Maintenance and Reliability steward; unique IDs, timestamps, valid status |
| Defect | Supporting / reference | `defect_id` (proposed) | `tenant_id`; asset/driver links as applicable | Fleet Maintenance and Reliability steward; unique IDs, timestamps, valid status |
| Diagnostic Event | Supporting / reference | `diagnostic_event_id` (proposed) | `tenant_id`; asset/driver links as applicable | Fleet Maintenance and Reliability steward; unique IDs, timestamps, valid status |
| Part | Supporting / reference | `part_id` (proposed) | `tenant_id`; asset/driver links as applicable | Fleet Maintenance and Reliability steward; unique IDs, timestamps, valid status |
| Inventory Stock | Supporting / reference | `inventory_stock_id` (proposed) | `tenant_id`; asset/driver links as applicable | Fleet Maintenance and Reliability steward; unique IDs, timestamps, valid status |
| Failure Event | Supporting / reference | `failure_event_id` (proposed) | `tenant_id`; asset/driver links as applicable | Fleet Maintenance and Reliability steward; unique IDs, timestamps, valid status |

**Input data:** Asset condition, fault alert and service schedule. **Output data:** Completed repair, updated availability and maintenance cost. **Quality rules:** non-null identifiers, valid effective periods, deduplicated external references, traceable changes. **Privacy:** minimize driver/location/financial personal data and apply role-based retention. **ERD:** validate PK/FK, cardinalities, ownership and schema names against FleetSphere logical model before DDL.

## 7. Application, technology and integration architecture

| Layer | Proposed component | Responsibility / interface | Nonfunctional consideration |
|---|---|---|---|
| Experience | React / responsive web and mobile | Preventive Maintenance Management dashboard, forms, task queue | Accessibility, localization, offline where needed |
| Domain API | Node.js / NestJS `fleet_maintenance_and_reliability` module | Validate commands, query records, publish events | Tenant-aware authorization, rate limiting |
| Operational data | PostgreSQL | Maintenance Plan and related transactional records | Tenant RLS or dedicated database; auditing |
| Integration | REST/webhooks/event bus | Connect upstream and downstream streams | Schema registry, retry, idempotency |
| Analytics | BI / governed data product | KPI and exception reporting | Data lineage, freshness, access controls |
| Security | OIDC, RBAC/ABAC, encryption | User, service and tenant trust | Least privilege, audit, secrets management |

**Deployment choice:** Shared pool with RLS for smaller tenants; database-per-tenant or dedicated stack for enterprise requirements. **Targets:** latency, RTO/RPO, availability, retention and cost to be set by tenant SLA.

## 8. Regulatory, legal, security and risk requirements

| Requirement / reference | Applicability | Control / evidence | Status |
|---|---|---|---|
| ISO 55001; ISO 14224 (reliability data, where applicable); OEM instructions | Candidate reference standards, subject to scope and licensing | Requirements traceability, operational evidence and review | To validate |
| BC / Canadian privacy, transportation and occupational safety laws | Assess by tenant location, vehicle type and processing purpose | Legal applicability assessment; privacy impact assessment | Not assessed |
| Security and tenant segregation | All deployments | Tenant-scoped authorization, encryption, immutable audit trail | Design required |
| Record retention and incident response | Contract / jurisdiction dependent | Retention schedule, incident logs and recovery test | To define |

**Risks:** incorrect data, unauthorized access, inaccurate alerts, service interruption, unsafe automation, integration failure and missing regulatory evidence. **Owner:** Compliance / Legal to determine applicable obligations; this is not legal advice.

## 9. KPIs, value realization and economics

| KPI | Definition / calculation | Baseline | Target | Source | Owner |
|---|---|---|---|---|---|
| Process cycle time | Median elapsed time from accepted request to closed outcome | Measure in pilot | Set after baseline | Workflow timestamps | Maintenance Planner |
| First-pass completion | Cases completed without rework / total cases | Measure | Set after baseline | Workflow history | Process owner |
| Exception rate | Exceptions / completed cases | Measure | Set after baseline | Event and incident logs | Domain owner |
| Data quality | Valid mandatory fields / assessed records | Measure | Set after baseline | Data quality checks | Data steward |

**Value hypothesis:** Reduced manual work and delays; improved preventive maintenance management traceability. **TCO:** software, integration, training, support and data costs. No invented ROI or vendor prices.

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
| Fleetio | Preventive Maintenance Management and adjacent maintenance workflows | Established product ecosystem, integrations or specialized UX (verify) | Official product documentation, demo, plan/region and date | Unverified |
| Teletrac Navman | Preventive Maintenance Management and adjacent maintenance workflows | Established product ecosystem, integrations or specialized UX (verify) | Official product documentation, demo, plan/region and date | Unverified |
| Samsara | Preventive Maintenance Management and adjacent maintenance workflows | Established product ecosystem, integrations or specialized UX (verify) | Official product documentation, demo, plan/region and date | Unverified |

**FleetSphere differentiation hypothesis:** More explicit cross-domain value-stream mapping, configurable multi-tenant packaging and enterprise architecture traceability. **Current vs target:** Concept/prototype vs proposed product; no production feature parity claim. **Decision criteria:** workflow depth, API openness, security, total cost, deployment, regional fit, implementation effort and support.

## 12. AI and automation opportunities

| Use case | Input data | Method | Human oversight | Success test | Risk |
|---|---|---|---|---|---|
| Failure prediction, parts demand and technician scheduling | Maintenance Plan; historical events; approved reference data | Rules, forecasting or optimization model as appropriate | Domain owner approves consequential action | Compare against manual baseline on holdout cases | Data drift, false positives, privacy |
| Natural-language workflow assistant | Authorized task and policy records | Retrieval-augmented generation | User reviews output before execution | Citation accuracy and task success rate | Hallucination and cross-tenant leakage |

**AI controls:** Data minimization, tenant-scoped retrieval, evaluation dataset, audit logs, explainability, drift monitoring, fallback and human approval. Do not autonomously score employees or make disciplinary decisions.

## 13. Requirements, backlog and delivery roadmap

| ID | Requirement | Acceptance criteria | Priority | Phase |
|---|---|---|---|---|
| REQ-031-01 | Create and manage preventive maintenance management records | Authorized tenant user can create, view, update and audit records | Must | MVP candidate |
| REQ-031-02 | Exchange events with connected streams | Valid schema, deduplication, retry and tenant boundary tests pass | Must | Integration |
| REQ-031-03 | Provide role-based dashboards and KPIs | KPI definitions and permissions approved by owner | Should | Analytics |
| REQ-031-04 | Evaluate failure prediction, parts demand and technician scheduling | Pilot meets documented baseline and safety acceptance criteria | Could | AI pilot |

**Delivery sequence:** Discover → Validate process and data → Implement CRUD/workflow → Integrate → Test controls → Pilot → Measure benefits. **Definition of done:** business owner signoff, security review, accessibility test, integration tests and operational support readiness.

## 14. Architecture decisions and traceability

| ADR | Proposed decision | Rationale | Status |
|---|---|---|---|
| ADR-031-01 | Canonical tenant-scoped IDs and event contracts | Prevent cross-domain duplication and cross-tenant leakage | Proposed |
| ADR-031-02 | Domain-owned data, published integration contracts | Reduce coupling between fleet modules | Proposed |

**Traceability:** Business outcome → VS-031 → stages S1–S4 → CAP-031 → BP-031 → Maintenance Plan → API/event → control → KPI → acceptance test.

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

**Review owner:** Maintenance Planner (proposed) · **Approval:** Pending · **Next review:** TBD.
