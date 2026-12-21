# VS-009 | Vehicle Procurement

> **FleetSphere architecture working draft** · **Group:** Fleet Acquisition and Asset Lifecycle · **Status:** Proposed / not vendor-verified.  
> **Classification:** Candidate value stream or supporting capability. Formal end-to-end value stream boundaries require business validation.  
> **Source:** FleetSphere 100-item catalogue and reusable template. All content is a domain-informed design hypothesis, not a claim about a deployed system.

## 0. Record control

| Field | Value |
|---|---|
| ID / Version | VS-009 / v0.1 |
| Name | Vehicle Procurement |
| Group | Fleet Acquisition and Asset Lifecycle |
| Owner | Proposed: Fleet Asset Manager |
| Data steward | Proposed: Asset Accountant |
| Lifecycle | Draft; validation required |
| Applicability | Commercial, municipal and utility fleet operators; jurisdiction dependent |
| Architecture references | ArchiMate 3.2, BPMN 2.0, FleetSphere logical ERD |
| Evidence maturity | Industry-informed hypothesis; review with fleet SMEs |

## 1. Executive definition and value proposition

- **Business need:** Provide a controlled, traceable process for **vehicle procurement** across fleet operations.
- **Trigger:** Approved demand and acquisition request becomes available or an exception requires action.
- **Value proposition:** Improve fleet service continuity, cost transparency, safety and auditability through vehicle procurement.
- **Customer / beneficiaries:** Operations; Finance; Suppliers; Maintenance.
- **Entry criteria:** Valid tenant context, authorized user, available upstream information, and applicable policy.
- **Exit criteria:** Registered asset, assigned custodian, and lifecycle status; outcome recorded and downstream consumers notified.
- **Scope:** FleetSphere workflows, data, decisions, reporting and handoffs for this capability; exclude external legal determinations and unintegrated third-party execution.
- **Strategic alignment:** Availability, safety, efficiency, sustainability and total cost of ownership.

### Value stream stages

| Stage | Business process activity | Input | Output | Responsible role | Exit / control |
|---|---|---|---|---|---|
| S1 Initiate | Receive and validate request / event | Approved demand and acquisition request | Validated case | Fleet Asset Manager | Authorization and completeness |
| S2 Assess | Assess context, risk and resources | Validated case | Assessment | Asset Accountant | Policy and data-quality check |
| S3 Execute | approve | Approved assessment | Activity record | Fleet Asset Manager | Exception handling |
| S4 Verify | Review evidence and close | Activity record | Registered asset, assigned custodian, and lifecycle status | Business owner | Audit trail and downstream notification |

## 2. Connected value streams: inputs, outputs and dependencies

**Input:** Approved demand and acquisition request. **Output:** Registered asset, assigned custodian, and lifecycle status. Connections below are proposed directional dependencies; validate contracts and actual event direction during integration design.

| Interface ID | Direction | Connected value stream | Exchanged business object | Mechanism | Frequency | Accountable role | Failure handling | Status |
|---|---|---|---|---|---|---|---|---|
| IF-009-008 | Inbound | [Fleet Technology Planning](../../01_Fleet_Strategy_and_Planning/VS-008_Fleet_Technology_Planning/VS-008_Fleet_Technology_Planning.md) (VS-008) | Approved Fleet Technology Planning result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-009-007 | Inbound | [Fleet Sustainability Planning](../../01_Fleet_Strategy_and_Planning/VS-007_Fleet_Sustainability_Planning/VS-007_Fleet_Sustainability_Planning.md) (VS-007) | Approved Fleet Sustainability Planning result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-009-006 | Inbound | [Fleet Lifecycle Planning](../../01_Fleet_Strategy_and_Planning/VS-006_Fleet_Lifecycle_Planning/VS-006_Fleet_Lifecycle_Planning.md) (VS-006) | Approved Fleet Lifecycle Planning result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-009-005 | Inbound | [Fleet Budget Management](../../01_Fleet_Strategy_and_Planning/VS-005_Fleet_Budget_Management/VS-005_Fleet_Budget_Management.md) (VS-005) | Approved Fleet Budget Management result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-009-004 | Inbound | [Fleet Investment Planning](../../01_Fleet_Strategy_and_Planning/VS-004_Fleet_Investment_Planning/VS-004_Fleet_Investment_Planning.md) (VS-004) | Approved Fleet Investment Planning result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-009-003 | Inbound | [Fleet Capacity Planning](../../01_Fleet_Strategy_and_Planning/VS-003_Fleet_Capacity_Planning/VS-003_Fleet_Capacity_Planning.md) (VS-003) | Approved Fleet Capacity Planning result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-009-002 | Inbound | [Fleet Demand Planning](../../01_Fleet_Strategy_and_Planning/VS-002_Fleet_Demand_Planning/VS-002_Fleet_Demand_Planning.md) (VS-002) | Approved Fleet Demand Planning result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-009-001 | Inbound | [Fleet Strategy Management](../../01_Fleet_Strategy_and_Planning/VS-001_Fleet_Strategy_Management/VS-001_Fleet_Strategy_Management.md) (VS-001) | Approved Fleet Strategy Management result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-009-010 | Outbound | [Equipment Procurement](../../02_Fleet_Acquisition_and_Asset_Lifecycle/VS-010_Equipment_Procurement/VS-010_Equipment_Procurement.md) (VS-010) | Vehicle Procurement status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-009-011 | Outbound | [Vehicle Onboarding](../../02_Fleet_Acquisition_and_Asset_Lifecycle/VS-011_Vehicle_Onboarding/VS-011_Vehicle_Onboarding.md) (VS-011) | Vehicle Procurement status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-009-012 | Outbound | [Fleet Asset Registration](../../02_Fleet_Acquisition_and_Asset_Lifecycle/VS-012_Fleet_Asset_Registration/VS-012_Fleet_Asset_Registration.md) (VS-012) | Vehicle Procurement status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-009-013 | Outbound | [Vehicle Configuration Management](../../02_Fleet_Acquisition_and_Asset_Lifecycle/VS-013_Vehicle_Configuration_Management/VS-013_Vehicle_Configuration_Management.md) (VS-013) | Vehicle Procurement status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-009-014 | Outbound | [Vehicle Assignment Management](../../02_Fleet_Acquisition_and_Asset_Lifecycle/VS-014_Vehicle_Assignment_Management/VS-014_Vehicle_Assignment_Management.md) (VS-014) | Vehicle Procurement status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-009-015 | Outbound | [Fleet Asset Lifecycle Management](../../02_Fleet_Acquisition_and_Asset_Lifecycle/VS-015_Fleet_Asset_Lifecycle_Management/VS-015_Fleet_Asset_Lifecycle_Management.md) (VS-015) | Vehicle Procurement status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-009-016 | Outbound | [Fleet Replacement Management](../../02_Fleet_Acquisition_and_Asset_Lifecycle/VS-016_Fleet_Replacement_Management/VS-016_Fleet_Replacement_Management.md) (VS-016) | Vehicle Procurement status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-009-017 | Outbound | [Fleet Disposal Management](../../02_Fleet_Acquisition_and_Asset_Lifecycle/VS-017_Fleet_Disposal_Management/VS-017_Fleet_Disposal_Management.md) (VS-017) | Vehicle Procurement status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-009-018 | Outbound | [Fleet Asset Valuation](../../02_Fleet_Acquisition_and_Asset_Lifecycle/VS-018_Fleet_Asset_Valuation/VS-018_Fleet_Asset_Valuation.md) (VS-018) | Vehicle Procurement status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-009-019 | Outbound | [Fleet Operations Management](../../03_Fleet_Operations_and_Dispatch/VS-019_Fleet_Operations_Management/VS-019_Fleet_Operations_Management.md) (VS-019) | Vehicle Procurement status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-009-020 | Outbound | [Vehicle Dispatch Management](../../03_Fleet_Operations_and_Dispatch/VS-020_Vehicle_Dispatch_Management/VS-020_Vehicle_Dispatch_Management.md) (VS-020) | Vehicle Procurement status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-009-021 | Outbound | [Route Planning and Optimization](../../03_Fleet_Operations_and_Dispatch/VS-021_Route_Planning_and_Optimization/VS-021_Route_Planning_and_Optimization.md) (VS-021) | Vehicle Procurement status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |

**Cross-domain handoffs:** Use stable `tenant_id`, `asset_id`/`vehicle_id`, event ID and timestamp where applicable. Require schema versioning, idempotency keys, trace IDs, reconciliation, replay and access checks. No cross-tenant event delivery.

## 3. Business capabilities and service catalogue

| Capability ID | Capability | Level | Business service | Current maturity | Target maturity | Application module | Gap |
|---|---|---|---|---|---|---|---|
| CAP-009 | Vehicle Procurement | L2 candidate | Vehicle Procurement service | Assess | Define after discovery | FleetSphere / Fleet Acquisition and Asset Lifecycle | Validate workflow completeness and integrations |
| CAP-009-INT | Asset Lifecycle data exchange | L3 enabling | Inbound/outbound event and API service | Assess | Define | Integration layer | Standardize contracts |

## 4. Business processes and operational workflows

**Proposed BPMN process:** Specify; source; approve; receive; register; assign; retire.

| Process ID | Process | Trigger | Role | Input | Output | Exception / escalation | Automation candidate |
|---|---|---|---|---|---|---|---|
| BP-009-01 | Initiate and validate vehicle procurement | Approved demand and acquisition request | Fleet Asset Manager | Upstream record | Accepted request | Missing/invalid data → owner | Validation rules |
| BP-009-02 | Execute and approve | Accepted request | Asset Accountant | Approved plan | Registered asset, assigned custodian, and lifecycle status | Capacity/policy exception → supervisor | Workflow engine |
| BP-009-03 | Publish and reconcile | Completed record | Data steward | Registered asset, assigned custodian, and lifecycle status | Downstream event / report | Delivery failure → retry/dead-letter | Event notification |

**Business rules:** Tenant access, valid asset/driver identifiers, effective dates, segregation of duties, evidence retention, and approval thresholds configured by tenant. **BPMN model:** To be drawn and approved.

## 5. Stakeholders, roles and accountability

| Stakeholder / role | RACI | Responsibility / decision right | Engagement |
|---|---|---|---|
| Fleet Asset Manager | A | Own outcome, service policy and approvals | Operational review |
| Asset Accountant | R | Execute and validate workflow | Daily / event-driven |
| Operations | C | Provide operational input and review impact | As required |
| FleetSphere Platform Administrator | R (technical) | Access, integrations, monitoring, tenant configuration | Continuous |
| Compliance / Security Officer | C | Review controls, privacy and audit evidence | At design and change |

**Other stakeholder groups:** Operations; Finance; Suppliers; Maintenance. **Change impacts:** training, mobile/offline access, accessibility, exception management and data stewardship.

## 6. Information, data and logical ERD mapping

**Relevant candidate entities:** Fleet Asset; Vehicle; Equipment; Purchase Order; Acquisition; Asset Assignment; Asset Valuation; Supplier; Tenant; UserAccount; OrgUnit; Location; AuditEntry.

| Entity | Role in this stream | Logical key | Related entity / FK | Ownership / data quality |
|---|---|---|---|---|
| Fleet Asset | Supporting / reference | `fleet_asset_id` (proposed) | `tenant_id`; asset/driver links as applicable | Fleet Acquisition and Asset Lifecycle steward; unique IDs, timestamps, valid status |
| Vehicle | Primary record | `vehicle_id` (proposed) | `tenant_id`; asset/driver links as applicable | Fleet Acquisition and Asset Lifecycle steward; unique IDs, timestamps, valid status |
| Equipment | Supporting / reference | `equipment_id` (proposed) | `tenant_id`; asset/driver links as applicable | Fleet Acquisition and Asset Lifecycle steward; unique IDs, timestamps, valid status |
| Purchase Order | Supporting / reference | `purchase_order_id` (proposed) | `tenant_id`; asset/driver links as applicable | Fleet Acquisition and Asset Lifecycle steward; unique IDs, timestamps, valid status |
| Acquisition | Supporting / reference | `acquisition_id` (proposed) | `tenant_id`; asset/driver links as applicable | Fleet Acquisition and Asset Lifecycle steward; unique IDs, timestamps, valid status |
| Asset Assignment | Supporting / reference | `asset_assignment_id` (proposed) | `tenant_id`; asset/driver links as applicable | Fleet Acquisition and Asset Lifecycle steward; unique IDs, timestamps, valid status |
| Asset Valuation | Supporting / reference | `asset_valuation_id` (proposed) | `tenant_id`; asset/driver links as applicable | Fleet Acquisition and Asset Lifecycle steward; unique IDs, timestamps, valid status |
| Supplier | Supporting / reference | `supplier_id` (proposed) | `tenant_id`; asset/driver links as applicable | Fleet Acquisition and Asset Lifecycle steward; unique IDs, timestamps, valid status |

**Input data:** Approved demand and acquisition request. **Output data:** Registered asset, assigned custodian, and lifecycle status. **Quality rules:** non-null identifiers, valid effective periods, deduplicated external references, traceable changes. **Privacy:** minimize driver/location/financial personal data and apply role-based retention. **ERD:** validate PK/FK, cardinalities, ownership and schema names against FleetSphere logical model before DDL.

## 7. Application, technology and integration architecture

| Layer | Proposed component | Responsibility / interface | Nonfunctional consideration |
|---|---|---|---|
| Experience | React / responsive web and mobile | Vehicle Procurement dashboard, forms, task queue | Accessibility, localization, offline where needed |
| Domain API | Node.js / NestJS `fleet_acquisition_and_asset_lifecycle` module | Validate commands, query records, publish events | Tenant-aware authorization, rate limiting |
| Operational data | PostgreSQL | Vehicle and related transactional records | Tenant RLS or dedicated database; auditing |
| Integration | REST/webhooks/event bus | Connect upstream and downstream streams | Schema registry, retry, idempotency |
| Analytics | BI / governed data product | KPI and exception reporting | Data lineage, freshness, access controls |
| Security | OIDC, RBAC/ABAC, encryption | User, service and tenant trust | Least privilege, audit, secrets management |

**Deployment choice:** Shared pool with RLS for smaller tenants; database-per-tenant or dedicated stack for enterprise requirements. **Targets:** latency, RTO/RPO, availability, retention and cost to be set by tenant SLA.

## 8. Regulatory, legal, security and risk requirements

| Requirement / reference | Applicability | Control / evidence | Status |
|---|---|---|---|
| ISO 55001; ISO 9001; applicable procurement and vehicle registration rules | Candidate reference standards, subject to scope and licensing | Requirements traceability, operational evidence and review | To validate |
| BC / Canadian privacy, transportation and occupational safety laws | Assess by tenant location, vehicle type and processing purpose | Legal applicability assessment; privacy impact assessment | Not assessed |
| Security and tenant segregation | All deployments | Tenant-scoped authorization, encryption, immutable audit trail | Design required |
| Record retention and incident response | Contract / jurisdiction dependent | Retention schedule, incident logs and recovery test | To define |

**Risks:** incorrect data, unauthorized access, inaccurate alerts, service interruption, unsafe automation, integration failure and missing regulatory evidence. **Owner:** Compliance / Legal to determine applicable obligations; this is not legal advice.

## 9. KPIs, value realization and economics

| KPI | Definition / calculation | Baseline | Target | Source | Owner |
|---|---|---|---|---|---|
| Process cycle time | Median elapsed time from accepted request to closed outcome | Measure in pilot | Set after baseline | Workflow timestamps | Fleet Asset Manager |
| First-pass completion | Cases completed without rework / total cases | Measure | Set after baseline | Workflow history | Process owner |
| Exception rate | Exceptions / completed cases | Measure | Set after baseline | Event and incident logs | Domain owner |
| Data quality | Valid mandatory fields / assessed records | Measure | Set after baseline | Data quality checks | Data steward |

**Value hypothesis:** Reduced manual work and delays; improved vehicle procurement traceability. **TCO:** software, integration, training, support and data costs. No invented ROI or vendor prices.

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
| Fleetio | Vehicle Procurement and adjacent asset lifecycle workflows | Established product ecosystem, integrations or specialized UX (verify) | Official product documentation, demo, plan/region and date | Unverified |
| Geotab | Vehicle Procurement and adjacent asset lifecycle workflows | Established product ecosystem, integrations or specialized UX (verify) | Official product documentation, demo, plan/region and date | Unverified |
| Samsara | Vehicle Procurement and adjacent asset lifecycle workflows | Established product ecosystem, integrations or specialized UX (verify) | Official product documentation, demo, plan/region and date | Unverified |

**FleetSphere differentiation hypothesis:** More explicit cross-domain value-stream mapping, configurable multi-tenant packaging and enterprise architecture traceability. **Current vs target:** Concept/prototype vs proposed product; no production feature parity claim. **Decision criteria:** workflow depth, API openness, security, total cost, deployment, regional fit, implementation effort and support.

## 12. AI and automation opportunities

| Use case | Input data | Method | Human oversight | Success test | Risk |
|---|---|---|---|---|---|
| Replacement timing and residual value prediction | Vehicle; historical events; approved reference data | Rules, forecasting or optimization model as appropriate | Domain owner approves consequential action | Compare against manual baseline on holdout cases | Data drift, false positives, privacy |
| Natural-language workflow assistant | Authorized task and policy records | Retrieval-augmented generation | User reviews output before execution | Citation accuracy and task success rate | Hallucination and cross-tenant leakage |

**AI controls:** Data minimization, tenant-scoped retrieval, evaluation dataset, audit logs, explainability, drift monitoring, fallback and human approval. Do not autonomously score employees or make disciplinary decisions.

## 13. Requirements, backlog and delivery roadmap

| ID | Requirement | Acceptance criteria | Priority | Phase |
|---|---|---|---|---|
| REQ-009-01 | Create and manage vehicle procurement records | Authorized tenant user can create, view, update and audit records | Must | MVP candidate |
| REQ-009-02 | Exchange events with connected streams | Valid schema, deduplication, retry and tenant boundary tests pass | Must | Integration |
| REQ-009-03 | Provide role-based dashboards and KPIs | KPI definitions and permissions approved by owner | Should | Analytics |
| REQ-009-04 | Evaluate replacement timing and residual value prediction | Pilot meets documented baseline and safety acceptance criteria | Could | AI pilot |

**Delivery sequence:** Discover → Validate process and data → Implement CRUD/workflow → Integrate → Test controls → Pilot → Measure benefits. **Definition of done:** business owner signoff, security review, accessibility test, integration tests and operational support readiness.

## 14. Architecture decisions and traceability

| ADR | Proposed decision | Rationale | Status |
|---|---|---|---|
| ADR-009-01 | Canonical tenant-scoped IDs and event contracts | Prevent cross-domain duplication and cross-tenant leakage | Proposed |
| ADR-009-02 | Domain-owned data, published integration contracts | Reduce coupling between fleet modules | Proposed |

**Traceability:** Business outcome → VS-009 → stages S1–S4 → CAP-009 → BP-009 → Vehicle → API/event → control → KPI → acceptance test.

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

**Review owner:** Fleet Asset Manager (proposed) · **Approval:** Pending · **Next review:** TBD.
