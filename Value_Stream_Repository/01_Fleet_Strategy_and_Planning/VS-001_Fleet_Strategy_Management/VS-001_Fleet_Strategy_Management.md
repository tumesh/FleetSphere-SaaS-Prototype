# VS-001 | Fleet Strategy Management

> **FleetSphere architecture working draft** · **Group:** Fleet Strategy and Planning · **Status:** Proposed / not vendor-verified.  
> **Classification:** Candidate value stream or supporting capability. Formal end-to-end value stream boundaries require business validation.  
> **Source:** FleetSphere 100-item catalogue and reusable template. All content is a domain-informed design hypothesis, not a claim about a deployed system.

## 0. Record control

| Field | Value |
|---|---|
| ID / Version | VS-001 / v0.1 |
| Name | Fleet Strategy Management |
| Group | Fleet Strategy and Planning |
| Owner | Proposed: Fleet Director |
| Data steward | Proposed: Finance Partner |
| Lifecycle | Draft; validation required |
| Applicability | Commercial, municipal and utility fleet operators; jurisdiction dependent |
| Architecture references | ArchiMate 3.2, BPMN 2.0, FleetSphere logical ERD |
| Evidence maturity | Industry-informed hypothesis; review with fleet SMEs |

## 1. Executive definition and value proposition

- **Business need:** Provide a controlled, traceable process for **fleet strategy management** across fleet operations.
- **Trigger:** Approved planning assumptions becomes available or an exception requires action.
- **Value proposition:** Improve fleet service continuity, cost transparency, safety and auditability through fleet strategy management.
- **Customer / beneficiaries:** Executive Sponsor; Fleet Operations; Procurement; Sustainability Office.
- **Entry criteria:** Valid tenant context, authorized user, available upstream information, and applicable policy.
- **Exit criteria:** Approved fleet plan and investment priorities; outcome recorded and downstream consumers notified.
- **Scope:** FleetSphere workflows, data, decisions, reporting and handoffs for this capability; exclude external legal determinations and unintegrated third-party execution.
- **Strategic alignment:** Availability, safety, efficiency, sustainability and total cost of ownership.

### Value stream stages

| Stage | Business process activity | Input | Output | Responsible role | Exit / control |
|---|---|---|---|---|---|
| S1 Initiate | Receive and validate request / event | Approved planning assumptions | Validated case | Fleet Director | Authorization and completeness |
| S2 Assess | Assess context, risk and resources | Validated case | Assessment | Finance Partner | Policy and data-quality check |
| S3 Execute | assess trade-offs | Approved assessment | Activity record | Fleet Director | Exception handling |
| S4 Verify | Review evidence and close | Activity record | Approved fleet plan and investment priorities | Business owner | Audit trail and downstream notification |

## 2. Connected value streams: inputs, outputs and dependencies

**Input:** Approved planning assumptions. **Output:** Approved fleet plan and investment priorities. Connections below are proposed directional dependencies; validate contracts and actual event direction during integration design.

| Interface ID | Direction | Connected value stream | Exchanged business object | Mechanism | Frequency | Accountable role | Failure handling | Status |
|---|---|---|---|---|---|---|---|---|

| IF-001-002 | Outbound | [Fleet Demand Planning](../../01_Fleet_Strategy_and_Planning/VS-002_Fleet_Demand_Planning/VS-002_Fleet_Demand_Planning.md) (VS-002) | Fleet Strategy Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-001-003 | Outbound | [Fleet Capacity Planning](../../01_Fleet_Strategy_and_Planning/VS-003_Fleet_Capacity_Planning/VS-003_Fleet_Capacity_Planning.md) (VS-003) | Fleet Strategy Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-001-004 | Outbound | [Fleet Investment Planning](../../01_Fleet_Strategy_and_Planning/VS-004_Fleet_Investment_Planning/VS-004_Fleet_Investment_Planning.md) (VS-004) | Fleet Strategy Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-001-005 | Outbound | [Fleet Budget Management](../../01_Fleet_Strategy_and_Planning/VS-005_Fleet_Budget_Management/VS-005_Fleet_Budget_Management.md) (VS-005) | Fleet Strategy Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-001-006 | Outbound | [Fleet Lifecycle Planning](../../01_Fleet_Strategy_and_Planning/VS-006_Fleet_Lifecycle_Planning/VS-006_Fleet_Lifecycle_Planning.md) (VS-006) | Fleet Strategy Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-001-007 | Outbound | [Fleet Sustainability Planning](../../01_Fleet_Strategy_and_Planning/VS-007_Fleet_Sustainability_Planning/VS-007_Fleet_Sustainability_Planning.md) (VS-007) | Fleet Strategy Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-001-008 | Outbound | [Fleet Technology Planning](../../01_Fleet_Strategy_and_Planning/VS-008_Fleet_Technology_Planning/VS-008_Fleet_Technology_Planning.md) (VS-008) | Fleet Strategy Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-001-009 | Outbound | [Vehicle Procurement](../../02_Fleet_Acquisition_and_Asset_Lifecycle/VS-009_Vehicle_Procurement/VS-009_Vehicle_Procurement.md) (VS-009) | Fleet Strategy Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-001-010 | Outbound | [Equipment Procurement](../../02_Fleet_Acquisition_and_Asset_Lifecycle/VS-010_Equipment_Procurement/VS-010_Equipment_Procurement.md) (VS-010) | Fleet Strategy Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-001-011 | Outbound | [Vehicle Onboarding](../../02_Fleet_Acquisition_and_Asset_Lifecycle/VS-011_Vehicle_Onboarding/VS-011_Vehicle_Onboarding.md) (VS-011) | Fleet Strategy Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-001-012 | Outbound | [Fleet Asset Registration](../../02_Fleet_Acquisition_and_Asset_Lifecycle/VS-012_Fleet_Asset_Registration/VS-012_Fleet_Asset_Registration.md) (VS-012) | Fleet Strategy Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-001-013 | Outbound | [Vehicle Configuration Management](../../02_Fleet_Acquisition_and_Asset_Lifecycle/VS-013_Vehicle_Configuration_Management/VS-013_Vehicle_Configuration_Management.md) (VS-013) | Fleet Strategy Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |

**Cross-domain handoffs:** Use stable `tenant_id`, `asset_id`/`vehicle_id`, event ID and timestamp where applicable. Require schema versioning, idempotency keys, trace IDs, reconciliation, replay and access checks. No cross-tenant event delivery.

## 3. Business capabilities and service catalogue

| Capability ID | Capability | Level | Business service | Current maturity | Target maturity | Application module | Gap |
|---|---|---|---|---|---|---|---|
| CAP-001 | Fleet Strategy Management | L2 candidate | Fleet Strategy Management service | Assess | Define after discovery | FleetSphere / Fleet Strategy and Planning | Validate workflow completeness and integrations |
| CAP-001-INT | Fleet Strategy data exchange | L3 enabling | Inbound/outbound event and API service | Assess | Define | Integration layer | Standardize contracts |

## 4. Business processes and operational workflows

**Proposed BPMN process:** Review demand; model scenarios; assess trade-offs; approve roadmap.

| Process ID | Process | Trigger | Role | Input | Output | Exception / escalation | Automation candidate |
|---|---|---|---|---|---|---|---|
| BP-001-01 | Initiate and validate fleet strategy management | Approved planning assumptions | Fleet Director | Upstream record | Accepted request | Missing/invalid data → owner | Validation rules |
| BP-001-02 | Execute and approve | Accepted request | Finance Partner | Approved plan | Approved fleet plan and investment priorities | Capacity/policy exception → supervisor | Workflow engine |
| BP-001-03 | Publish and reconcile | Completed record | Data steward | Approved fleet plan and investment priorities | Downstream event / report | Delivery failure → retry/dead-letter | Event notification |

**Business rules:** Tenant access, valid asset/driver identifiers, effective dates, segregation of duties, evidence retention, and approval thresholds configured by tenant. **BPMN model:** To be drawn and approved.

## 5. Stakeholders, roles and accountability

| Stakeholder / role | RACI | Responsibility / decision right | Engagement |
|---|---|---|---|
| Fleet Director | A | Own outcome, service policy and approvals | Operational review |
| Finance Partner | R | Execute and validate workflow | Daily / event-driven |
| Executive Sponsor | C | Provide operational input and review impact | As required |
| FleetSphere Platform Administrator | R (technical) | Access, integrations, monitoring, tenant configuration | Continuous |
| Compliance / Security Officer | C | Review controls, privacy and audit evidence | At design and change |

**Other stakeholder groups:** Executive Sponsor; Fleet Operations; Procurement; Sustainability Office. **Change impacts:** training, mobile/offline access, accessibility, exception management and data stewardship.

## 6. Information, data and logical ERD mapping

**Relevant candidate entities:** Fleet Strategy; Strategic Objective; Demand Forecast; Capacity Plan; Investment Plan; Fleet Budget; Fleet Asset; Tenant; UserAccount; OrgUnit; Location; AuditEntry.

| Entity | Role in this stream | Logical key | Related entity / FK | Ownership / data quality |
|---|---|---|---|---|
| Fleet Strategy | Primary record | `fleet_strategy_id` (proposed) | `tenant_id`; asset/driver links as applicable | Fleet Strategy and Planning steward; unique IDs, timestamps, valid status |
| Strategic Objective | Supporting / reference | `strategic_objective_id` (proposed) | `tenant_id`; asset/driver links as applicable | Fleet Strategy and Planning steward; unique IDs, timestamps, valid status |
| Demand Forecast | Supporting / reference | `demand_forecast_id` (proposed) | `tenant_id`; asset/driver links as applicable | Fleet Strategy and Planning steward; unique IDs, timestamps, valid status |
| Capacity Plan | Supporting / reference | `capacity_plan_id` (proposed) | `tenant_id`; asset/driver links as applicable | Fleet Strategy and Planning steward; unique IDs, timestamps, valid status |
| Investment Plan | Supporting / reference | `investment_plan_id` (proposed) | `tenant_id`; asset/driver links as applicable | Fleet Strategy and Planning steward; unique IDs, timestamps, valid status |
| Fleet Budget | Supporting / reference | `fleet_budget_id` (proposed) | `tenant_id`; asset/driver links as applicable | Fleet Strategy and Planning steward; unique IDs, timestamps, valid status |
| Fleet Asset | Supporting / reference | `fleet_asset_id` (proposed) | `tenant_id`; asset/driver links as applicable | Fleet Strategy and Planning steward; unique IDs, timestamps, valid status |

**Input data:** Approved planning assumptions. **Output data:** Approved fleet plan and investment priorities. **Quality rules:** non-null identifiers, valid effective periods, deduplicated external references, traceable changes. **Privacy:** minimize driver/location/financial personal data and apply role-based retention. **ERD:** validate PK/FK, cardinalities, ownership and schema names against FleetSphere logical model before DDL.

## 7. Application, technology and integration architecture

| Layer | Proposed component | Responsibility / interface | Nonfunctional consideration |
|---|---|---|---|
| Experience | React / responsive web and mobile | Fleet Strategy Management dashboard, forms, task queue | Accessibility, localization, offline where needed |
| Domain API | Node.js / NestJS `fleet_strategy_and_planning` module | Validate commands, query records, publish events | Tenant-aware authorization, rate limiting |
| Operational data | PostgreSQL | Fleet Strategy and related transactional records | Tenant RLS or dedicated database; auditing |
| Integration | REST/webhooks/event bus | Connect upstream and downstream streams | Schema registry, retry, idempotency |
| Analytics | BI / governed data product | KPI and exception reporting | Data lineage, freshness, access controls |
| Security | OIDC, RBAC/ABAC, encryption | User, service and tenant trust | Least privilege, audit, secrets management |

**Deployment choice:** Shared pool with RLS for smaller tenants; database-per-tenant or dedicated stack for enterprise requirements. **Targets:** latency, RTO/RPO, availability, retention and cost to be set by tenant SLA.

## 8. Regulatory, legal, security and risk requirements

| Requirement / reference | Applicability | Control / evidence | Status |
|---|---|---|---|
| TOGAF / ArchiMate 3.2; ISO 55001 (asset management) | Candidate reference standards, subject to scope and licensing | Requirements traceability, operational evidence and review | To validate |
| BC / Canadian privacy, transportation and occupational safety laws | Assess by tenant location, vehicle type and processing purpose | Legal applicability assessment; privacy impact assessment | Not assessed |
| Security and tenant segregation | All deployments | Tenant-scoped authorization, encryption, immutable audit trail | Design required |
| Record retention and incident response | Contract / jurisdiction dependent | Retention schedule, incident logs and recovery test | To define |

**Risks:** incorrect data, unauthorized access, inaccurate alerts, service interruption, unsafe automation, integration failure and missing regulatory evidence. **Owner:** Compliance / Legal to determine applicable obligations; this is not legal advice.

## 9. KPIs, value realization and economics

| KPI | Definition / calculation | Baseline | Target | Source | Owner |
|---|---|---|---|---|---|
| Process cycle time | Median elapsed time from accepted request to closed outcome | Measure in pilot | Set after baseline | Workflow timestamps | Fleet Director |
| First-pass completion | Cases completed without rework / total cases | Measure | Set after baseline | Workflow history | Process owner |
| Exception rate | Exceptions / completed cases | Measure | Set after baseline | Event and incident logs | Domain owner |
| Data quality | Valid mandatory fields / assessed records | Measure | Set after baseline | Data quality checks | Data steward |

**Value hypothesis:** Reduced manual work and delays; improved fleet strategy management traceability. **TCO:** software, integration, training, support and data costs. No invented ROI or vendor prices.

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
| Geotab | Fleet Strategy Management and adjacent fleet strategy workflows | Established product ecosystem, integrations or specialized UX (verify) | Official product documentation, demo, plan/region and date | Unverified |
| Samsara | Fleet Strategy Management and adjacent fleet strategy workflows | Established product ecosystem, integrations or specialized UX (verify) | Official product documentation, demo, plan/region and date | Unverified |
| Fleetio | Fleet Strategy Management and adjacent fleet strategy workflows | Established product ecosystem, integrations or specialized UX (verify) | Official product documentation, demo, plan/region and date | Unverified |

**FleetSphere differentiation hypothesis:** More explicit cross-domain value-stream mapping, configurable multi-tenant packaging and enterprise architecture traceability. **Current vs target:** Concept/prototype vs proposed product; no production feature parity claim. **Decision criteria:** workflow depth, API openness, security, total cost, deployment, regional fit, implementation effort and support.

## 12. AI and automation opportunities

| Use case | Input data | Method | Human oversight | Success test | Risk |
|---|---|---|---|---|---|
| Scenario optimization and fleet demand forecasting | Fleet Strategy; historical events; approved reference data | Rules, forecasting or optimization model as appropriate | Domain owner approves consequential action | Compare against manual baseline on holdout cases | Data drift, false positives, privacy |
| Natural-language workflow assistant | Authorized task and policy records | Retrieval-augmented generation | User reviews output before execution | Citation accuracy and task success rate | Hallucination and cross-tenant leakage |

**AI controls:** Data minimization, tenant-scoped retrieval, evaluation dataset, audit logs, explainability, drift monitoring, fallback and human approval. Do not autonomously score employees or make disciplinary decisions.

## 13. Requirements, backlog and delivery roadmap

| ID | Requirement | Acceptance criteria | Priority | Phase |
|---|---|---|---|---|
| REQ-001-01 | Create and manage fleet strategy management records | Authorized tenant user can create, view, update and audit records | Must | MVP candidate |
| REQ-001-02 | Exchange events with connected streams | Valid schema, deduplication, retry and tenant boundary tests pass | Must | Integration |
| REQ-001-03 | Provide role-based dashboards and KPIs | KPI definitions and permissions approved by owner | Should | Analytics |
| REQ-001-04 | Evaluate scenario optimization and fleet demand forecasting | Pilot meets documented baseline and safety acceptance criteria | Could | AI pilot |

**Delivery sequence:** Discover → Validate process and data → Implement CRUD/workflow → Integrate → Test controls → Pilot → Measure benefits. **Definition of done:** business owner signoff, security review, accessibility test, integration tests and operational support readiness.

## 14. Architecture decisions and traceability

| ADR | Proposed decision | Rationale | Status |
|---|---|---|---|
| ADR-001-01 | Canonical tenant-scoped IDs and event contracts | Prevent cross-domain duplication and cross-tenant leakage | Proposed |
| ADR-001-02 | Domain-owned data, published integration contracts | Reduce coupling between fleet modules | Proposed |

**Traceability:** Business outcome → VS-001 → stages S1–S4 → CAP-001 → BP-001 → Fleet Strategy → API/event → control → KPI → acceptance test.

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

**Review owner:** Fleet Director (proposed) · **Approval:** Pending · **Next review:** TBD.
