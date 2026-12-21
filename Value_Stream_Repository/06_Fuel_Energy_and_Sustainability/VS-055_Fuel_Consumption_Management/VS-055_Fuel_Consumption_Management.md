# VS-055 | Fuel Consumption Management

> **FleetSphere architecture working draft** · **Group:** Fuel, Energy and Sustainability · **Status:** Proposed / not vendor-verified.  
> **Classification:** Candidate value stream or supporting capability. Formal end-to-end value stream boundaries require business validation.  
> **Source:** FleetSphere 100-item catalogue and reusable template. All content is a domain-informed design hypothesis, not a claim about a deployed system.

## 0. Record control

| Field | Value |
|---|---|
| ID / Version | VS-055 / v0.1 |
| Name | Fuel Consumption Management |
| Group | Fuel, Energy and Sustainability |
| Owner | Proposed: Energy Manager |
| Data steward | Proposed: Fuel Administrator |
| Lifecycle | Draft; validation required |
| Applicability | Commercial, municipal and utility fleet operators; jurisdiction dependent |
| Architecture references | ArchiMate 3.2, BPMN 2.0, FleetSphere logical ERD |
| Evidence maturity | Industry-informed hypothesis; review with fleet SMEs |

## 1. Executive definition and value proposition

- **Business need:** Provide a controlled, traceable process for **fuel consumption management** across fleet operations.
- **Trigger:** Trips, fuel purchases, charging sessions and vehicle data becomes available or an exception requires action.
- **Value proposition:** Improve fleet service continuity, cost transparency, safety and auditability through fuel consumption management.
- **Customer / beneficiaries:** Finance; Utilities; Drivers; Sustainability Office.
- **Entry criteria:** Valid tenant context, authorized user, available upstream information, and applicable policy.
- **Exit criteria:** Energy cost, emissions estimate and efficiency actions; outcome recorded and downstream consumers notified.
- **Scope:** FleetSphere workflows, data, decisions, reporting and handoffs for this capability; exclude external legal determinations and unintegrated third-party execution.
- **Strategic alignment:** Availability, safety, efficiency, sustainability and total cost of ownership.

### Value stream stages

| Stage | Business process activity | Input | Output | Responsible role | Exit / control |
|---|---|---|---|---|---|
| S1 Initiate | Receive and validate request / event | Trips, fuel purchases, charging sessions and vehicle data | Validated case | Energy Manager | Authorization and completeness |
| S2 Assess | Assess context, risk and resources | Validated case | Assessment | Fuel Administrator | Policy and data-quality check |
| S3 Execute | calculate | Approved assessment | Activity record | Energy Manager | Exception handling |
| S4 Verify | Review evidence and close | Activity record | Energy cost, emissions estimate and efficiency actions | Business owner | Audit trail and downstream notification |

## 2. Connected value streams: inputs, outputs and dependencies

**Input:** Trips, fuel purchases, charging sessions and vehicle data. **Output:** Energy cost, emissions estimate and efficiency actions. Connections below are proposed directional dependencies; validate contracts and actual event direction during integration design.

| Interface ID | Direction | Connected value stream | Exchanged business object | Mechanism | Frequency | Accountable role | Failure handling | Status |
|---|---|---|---|---|---|---|---|---|
| IF-055-054 | Inbound | [Collision Detection and Response](../../05_Driver_Management_and_Safety/VS-054_Collision_Detection_and_Response/VS-054_Collision_Detection_and_Response.md) (VS-054) | Approved Collision Detection and Response result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-055-053 | Inbound | [Video Safety Monitoring](../../05_Driver_Management_and_Safety/VS-053_Video_Safety_Monitoring/VS-053_Video_Safety_Monitoring.md) (VS-053) | Approved Video Safety Monitoring result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-055-052 | Inbound | [Driver Recognition and Incentive Management](../../05_Driver_Management_and_Safety/VS-052_Driver_Recognition_and_Incentive_Management/VS-052_Driver_Recognition_and_Incentive_Management.md) (VS-052) | Approved Driver Recognition and Incentive Management result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-055-051 | Inbound | [Driver Incident Management](../../05_Driver_Management_and_Safety/VS-051_Driver_Incident_Management/VS-051_Driver_Incident_Management.md) (VS-051) | Approved Driver Incident Management result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-055-050 | Inbound | [Fatigue and Hours-of-Service Management](../../05_Driver_Management_and_Safety/VS-050_Fatigue_and_Hours_of_Service_Management/VS-050_Fatigue_and_Hours_of_Service_Management.md) (VS-050) | Approved Fatigue and Hours-of-Service Management result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-055-049 | Inbound | [Driver Performance Monitoring](../../05_Driver_Management_and_Safety/VS-049_Driver_Performance_Monitoring/VS-049_Driver_Performance_Monitoring.md) (VS-049) | Approved Driver Performance Monitoring result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-055-048 | Inbound | [Driver Coaching and Training](../../05_Driver_Management_and_Safety/VS-048_Driver_Coaching_and_Training/VS-048_Driver_Coaching_and_Training.md) (VS-048) | Approved Driver Coaching and Training result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-055-047 | Inbound | [Driver Safety Management](../../05_Driver_Management_and_Safety/VS-047_Driver_Safety_Management/VS-047_Driver_Safety_Management.md) (VS-047) | Approved Driver Safety Management result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-055-046 | Inbound | [Driver Behavior Monitoring](../../05_Driver_Management_and_Safety/VS-046_Driver_Behavior_Monitoring/VS-046_Driver_Behavior_Monitoring.md) (VS-046) | Approved Driver Behavior Monitoring result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-055-045 | Inbound | [Driver Assignment Management](../../05_Driver_Management_and_Safety/VS-045_Driver_Assignment_Management/VS-045_Driver_Assignment_Management.md) (VS-045) | Approved Driver Assignment Management result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-055-044 | Inbound | [Driver Qualification Management](../../05_Driver_Management_and_Safety/VS-044_Driver_Qualification_Management/VS-044_Driver_Qualification_Management.md) (VS-044) | Approved Driver Qualification Management result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-055-043 | Inbound | [Driver Lifecycle Management](../../05_Driver_Management_and_Safety/VS-043_Driver_Lifecycle_Management/VS-043_Driver_Lifecycle_Management.md) (VS-043) | Approved Driver Lifecycle Management result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-055-056 | Outbound | [Fuel Cost Management](../../06_Fuel_Energy_and_Sustainability/VS-056_Fuel_Cost_Management/VS-056_Fuel_Cost_Management.md) (VS-056) | Fuel Consumption Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-055-057 | Outbound | [Fuel Card Management](../../06_Fuel_Energy_and_Sustainability/VS-057_Fuel_Card_Management/VS-057_Fuel_Card_Management.md) (VS-057) | Fuel Consumption Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-055-058 | Outbound | [Fuel Fraud Detection](../../06_Fuel_Energy_and_Sustainability/VS-058_Fuel_Fraud_Detection/VS-058_Fuel_Fraud_Detection.md) (VS-058) | Fuel Consumption Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-055-059 | Outbound | [Idling Management](../../06_Fuel_Energy_and_Sustainability/VS-059_Idling_Management/VS-059_Idling_Management.md) (VS-059) | Fuel Consumption Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-055-060 | Outbound | [Fleet Emissions Management](../../06_Fuel_Energy_and_Sustainability/VS-060_Fleet_Emissions_Management/VS-060_Fleet_Emissions_Management.md) (VS-060) | Fuel Consumption Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-055-061 | Outbound | [Fleet Electrification Management](../../06_Fuel_Energy_and_Sustainability/VS-061_Fleet_Electrification_Management/VS-061_Fleet_Electrification_Management.md) (VS-061) | Fuel Consumption Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-055-062 | Outbound | [EV Charging Management](../../06_Fuel_Energy_and_Sustainability/VS-062_EV_Charging_Management/VS-062_EV_Charging_Management.md) (VS-062) | Fuel Consumption Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-055-063 | Outbound | [EV Battery Health Management](../../06_Fuel_Energy_and_Sustainability/VS-063_EV_Battery_Health_Management/VS-063_EV_Battery_Health_Management.md) (VS-063) | Fuel Consumption Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-055-064 | Outbound | [Energy Efficiency Optimization](../../06_Fuel_Energy_and_Sustainability/VS-064_Energy_Efficiency_Optimization/VS-064_Energy_Efficiency_Optimization.md) (VS-064) | Fuel Consumption Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-055-065 | Outbound | [Fleet Regulatory Compliance Management](../../07_Compliance_Risk_and_Governance/VS-065_Fleet_Regulatory_Compliance_Management/VS-065_Fleet_Regulatory_Compliance_Management.md) (VS-065) | Fuel Consumption Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-055-066 | Outbound | [Electronic Logging Device Management](../../07_Compliance_Risk_and_Governance/VS-066_Electronic_Logging_Device_Management/VS-066_Electronic_Logging_Device_Management.md) (VS-066) | Fuel Consumption Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-055-067 | Outbound | [Vehicle Certification Management](../../07_Compliance_Risk_and_Governance/VS-067_Vehicle_Certification_Management/VS-067_Vehicle_Certification_Management.md) (VS-067) | Fuel Consumption Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |

**Cross-domain handoffs:** Use stable `tenant_id`, `asset_id`/`vehicle_id`, event ID and timestamp where applicable. Require schema versioning, idempotency keys, trace IDs, reconciliation, replay and access checks. No cross-tenant event delivery.

## 3. Business capabilities and service catalogue

| Capability ID | Capability | Level | Business service | Current maturity | Target maturity | Application module | Gap |
|---|---|---|---|---|---|---|---|
| CAP-055 | Fuel Consumption Management | L2 candidate | Fuel Consumption Management service | Assess | Define after discovery | FleetSphere / Fuel, Energy and Sustainability | Validate workflow completeness and integrations |
| CAP-055-INT | Energy data exchange | L3 enabling | Inbound/outbound event and API service | Assess | Define | Integration layer | Standardize contracts |

## 4. Business processes and operational workflows

**Proposed BPMN process:** Capture; reconcile; calculate; compare; optimize; report.

| Process ID | Process | Trigger | Role | Input | Output | Exception / escalation | Automation candidate |
|---|---|---|---|---|---|---|---|
| BP-055-01 | Initiate and validate fuel consumption management | Trips, fuel purchases, charging sessions and vehicle data | Energy Manager | Upstream record | Accepted request | Missing/invalid data → owner | Validation rules |
| BP-055-02 | Execute and approve | Accepted request | Fuel Administrator | Approved plan | Energy cost, emissions estimate and efficiency actions | Capacity/policy exception → supervisor | Workflow engine |
| BP-055-03 | Publish and reconcile | Completed record | Data steward | Energy cost, emissions estimate and efficiency actions | Downstream event / report | Delivery failure → retry/dead-letter | Event notification |

**Business rules:** Tenant access, valid asset/driver identifiers, effective dates, segregation of duties, evidence retention, and approval thresholds configured by tenant. **BPMN model:** To be drawn and approved.

## 5. Stakeholders, roles and accountability

| Stakeholder / role | RACI | Responsibility / decision right | Engagement |
|---|---|---|---|
| Energy Manager | A | Own outcome, service policy and approvals | Operational review |
| Fuel Administrator | R | Execute and validate workflow | Daily / event-driven |
| Finance | C | Provide operational input and review impact | As required |
| FleetSphere Platform Administrator | R (technical) | Access, integrations, monitoring, tenant configuration | Continuous |
| Compliance / Security Officer | C | Review controls, privacy and audit evidence | At design and change |

**Other stakeholder groups:** Finance; Utilities; Drivers; Sustainability Office. **Change impacts:** training, mobile/offline access, accessibility, exception management and data stewardship.

## 6. Information, data and logical ERD mapping

**Relevant candidate entities:** Vehicle; Fuel Transaction; Fuel Card; Fuel Consumption; Idling Event; EV Battery; Charging Station; Charging Session; Emission Record; Tenant; UserAccount; OrgUnit; Location; AuditEntry.

| Entity | Role in this stream | Logical key | Related entity / FK | Ownership / data quality |
|---|---|---|---|---|
| Vehicle | Supporting / reference | `vehicle_id` (proposed) | `tenant_id`; asset/driver links as applicable | Fuel, Energy and Sustainability steward; unique IDs, timestamps, valid status |
| Fuel Transaction | Supporting / reference | `fuel_transaction_id` (proposed) | `tenant_id`; asset/driver links as applicable | Fuel, Energy and Sustainability steward; unique IDs, timestamps, valid status |
| Fuel Card | Supporting / reference | `fuel_card_id` (proposed) | `tenant_id`; asset/driver links as applicable | Fuel, Energy and Sustainability steward; unique IDs, timestamps, valid status |
| Fuel Consumption | Primary record | `fuel_consumption_id` (proposed) | `tenant_id`; asset/driver links as applicable | Fuel, Energy and Sustainability steward; unique IDs, timestamps, valid status |
| Idling Event | Supporting / reference | `idling_event_id` (proposed) | `tenant_id`; asset/driver links as applicable | Fuel, Energy and Sustainability steward; unique IDs, timestamps, valid status |
| EV Battery | Supporting / reference | `e_v_battery_id` (proposed) | `tenant_id`; asset/driver links as applicable | Fuel, Energy and Sustainability steward; unique IDs, timestamps, valid status |
| Charging Station | Supporting / reference | `charging_station_id` (proposed) | `tenant_id`; asset/driver links as applicable | Fuel, Energy and Sustainability steward; unique IDs, timestamps, valid status |
| Charging Session | Supporting / reference | `charging_session_id` (proposed) | `tenant_id`; asset/driver links as applicable | Fuel, Energy and Sustainability steward; unique IDs, timestamps, valid status |
| Emission Record | Supporting / reference | `emission_record_id` (proposed) | `tenant_id`; asset/driver links as applicable | Fuel, Energy and Sustainability steward; unique IDs, timestamps, valid status |

**Input data:** Trips, fuel purchases, charging sessions and vehicle data. **Output data:** Energy cost, emissions estimate and efficiency actions. **Quality rules:** non-null identifiers, valid effective periods, deduplicated external references, traceable changes. **Privacy:** minimize driver/location/financial personal data and apply role-based retention. **ERD:** validate PK/FK, cardinalities, ownership and schema names against FleetSphere logical model before DDL.

## 7. Application, technology and integration architecture

| Layer | Proposed component | Responsibility / interface | Nonfunctional consideration |
|---|---|---|---|
| Experience | React / responsive web and mobile | Fuel Consumption Management dashboard, forms, task queue | Accessibility, localization, offline where needed |
| Domain API | Node.js / NestJS `fuel_energy_and_sustainability` module | Validate commands, query records, publish events | Tenant-aware authorization, rate limiting |
| Operational data | PostgreSQL | Fuel Consumption and related transactional records | Tenant RLS or dedicated database; auditing |
| Integration | REST/webhooks/event bus | Connect upstream and downstream streams | Schema registry, retry, idempotency |
| Analytics | BI / governed data product | KPI and exception reporting | Data lineage, freshness, access controls |
| Security | OIDC, RBAC/ABAC, encryption | User, service and tenant trust | Least privilege, audit, secrets management |

**Deployment choice:** Shared pool with RLS for smaller tenants; database-per-tenant or dedicated stack for enterprise requirements. **Targets:** latency, RTO/RPO, availability, retention and cost to be set by tenant SLA.

## 8. Regulatory, legal, security and risk requirements

| Requirement / reference | Applicability | Control / evidence | Status |
|---|---|---|---|
| ISO 14001; ISO 14064-1; GHG Protocol; applicable energy rules | Candidate reference standards, subject to scope and licensing | Requirements traceability, operational evidence and review | To validate |
| BC / Canadian privacy, transportation and occupational safety laws | Assess by tenant location, vehicle type and processing purpose | Legal applicability assessment; privacy impact assessment | Not assessed |
| Security and tenant segregation | All deployments | Tenant-scoped authorization, encryption, immutable audit trail | Design required |
| Record retention and incident response | Contract / jurisdiction dependent | Retention schedule, incident logs and recovery test | To define |

**Risks:** incorrect data, unauthorized access, inaccurate alerts, service interruption, unsafe automation, integration failure and missing regulatory evidence. **Owner:** Compliance / Legal to determine applicable obligations; this is not legal advice.

## 9. KPIs, value realization and economics

| KPI | Definition / calculation | Baseline | Target | Source | Owner |
|---|---|---|---|---|---|
| Process cycle time | Median elapsed time from accepted request to closed outcome | Measure in pilot | Set after baseline | Workflow timestamps | Energy Manager |
| First-pass completion | Cases completed without rework / total cases | Measure | Set after baseline | Workflow history | Process owner |
| Exception rate | Exceptions / completed cases | Measure | Set after baseline | Event and incident logs | Domain owner |
| Data quality | Valid mandatory fields / assessed records | Measure | Set after baseline | Data quality checks | Data steward |

**Value hypothesis:** Reduced manual work and delays; improved fuel consumption management traceability. **TCO:** software, integration, training, support and data costs. No invented ROI or vendor prices.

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
| Geotab | Fuel Consumption Management and adjacent energy workflows | Established product ecosystem, integrations or specialized UX (verify) | Official product documentation, demo, plan/region and date | Unverified |
| Webfleet | Fuel Consumption Management and adjacent energy workflows | Established product ecosystem, integrations or specialized UX (verify) | Official product documentation, demo, plan/region and date | Unverified |
| Samsara | Fuel Consumption Management and adjacent energy workflows | Established product ecosystem, integrations or specialized UX (verify) | Official product documentation, demo, plan/region and date | Unverified |

**FleetSphere differentiation hypothesis:** More explicit cross-domain value-stream mapping, configurable multi-tenant packaging and enterprise architecture traceability. **Current vs target:** Concept/prototype vs proposed product; no production feature parity claim. **Decision criteria:** workflow depth, API openness, security, total cost, deployment, regional fit, implementation effort and support.

## 12. AI and automation opportunities

| Use case | Input data | Method | Human oversight | Success test | Risk |
|---|---|---|---|---|---|
| Ev charging optimization and anomalous fuel purchase detection | Fuel Consumption; historical events; approved reference data | Rules, forecasting or optimization model as appropriate | Domain owner approves consequential action | Compare against manual baseline on holdout cases | Data drift, false positives, privacy |
| Natural-language workflow assistant | Authorized task and policy records | Retrieval-augmented generation | User reviews output before execution | Citation accuracy and task success rate | Hallucination and cross-tenant leakage |

**AI controls:** Data minimization, tenant-scoped retrieval, evaluation dataset, audit logs, explainability, drift monitoring, fallback and human approval. Do not autonomously score employees or make disciplinary decisions.

## 13. Requirements, backlog and delivery roadmap

| ID | Requirement | Acceptance criteria | Priority | Phase |
|---|---|---|---|---|
| REQ-055-01 | Create and manage fuel consumption management records | Authorized tenant user can create, view, update and audit records | Must | MVP candidate |
| REQ-055-02 | Exchange events with connected streams | Valid schema, deduplication, retry and tenant boundary tests pass | Must | Integration |
| REQ-055-03 | Provide role-based dashboards and KPIs | KPI definitions and permissions approved by owner | Should | Analytics |
| REQ-055-04 | Evaluate EV charging optimization and anomalous fuel purchase detection | Pilot meets documented baseline and safety acceptance criteria | Could | AI pilot |

**Delivery sequence:** Discover → Validate process and data → Implement CRUD/workflow → Integrate → Test controls → Pilot → Measure benefits. **Definition of done:** business owner signoff, security review, accessibility test, integration tests and operational support readiness.

## 14. Architecture decisions and traceability

| ADR | Proposed decision | Rationale | Status |
|---|---|---|---|
| ADR-055-01 | Canonical tenant-scoped IDs and event contracts | Prevent cross-domain duplication and cross-tenant leakage | Proposed |
| ADR-055-02 | Domain-owned data, published integration contracts | Reduce coupling between fleet modules | Proposed |

**Traceability:** Business outcome → VS-055 → stages S1–S4 → CAP-055 → BP-055 → Fuel Consumption → API/event → control → KPI → acceptance test.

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

**Review owner:** Energy Manager (proposed) · **Approval:** Pending · **Next review:** TBD.
