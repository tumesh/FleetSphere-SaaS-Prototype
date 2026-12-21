# VS-087 | Fleet Data Integration

> **FleetSphere architecture working draft** · **Group:** Connected Fleet and Digital Integration · **Status:** Proposed / not vendor-verified.  
> **Classification:** Candidate value stream or supporting capability. Formal end-to-end value stream boundaries require business validation.  
> **Source:** FleetSphere 100-item catalogue and reusable template. All content is a domain-informed design hypothesis, not a claim about a deployed system.

## 0. Record control

| Field | Value |
|---|---|
| ID / Version | VS-087 / v0.1 |
| Name | Fleet Data Integration |
| Group | Connected Fleet and Digital Integration |
| Owner | Proposed: IoT Architect |
| Data steward | Proposed: Platform Operator |
| Lifecycle | Draft; validation required |
| Applicability | Commercial, municipal and utility fleet operators; jurisdiction dependent |
| Architecture references | ArchiMate 3.2, BPMN 2.0, FleetSphere logical ERD |
| Evidence maturity | Industry-informed hypothesis; review with fleet SMEs |

## 1. Executive definition and value proposition

- **Business need:** Provide a controlled, traceable process for **fleet data integration** across fleet operations.
- **Trigger:** Device events, asset identity and API requests becomes available or an exception requires action.
- **Value proposition:** Improve fleet service continuity, cost transparency, safety and auditability through fleet data integration.
- **Customer / beneficiaries:** Fleet IT; Security; Device Vendors; Data Consumers.
- **Entry criteria:** Valid tenant context, authorized user, available upstream information, and applicable policy.
- **Exit criteria:** Validated event, synchronized data and actionable alert; outcome recorded and downstream consumers notified.
- **Scope:** FleetSphere workflows, data, decisions, reporting and handoffs for this capability; exclude external legal determinations and unintegrated third-party execution.
- **Strategic alignment:** Availability, safety, efficiency, sustainability and total cost of ownership.

### Value stream stages

| Stage | Business process activity | Input | Output | Responsible role | Exit / control |
|---|---|---|---|---|---|
| S1 Initiate | Receive and validate request / event | Device events, asset identity and API requests | Validated case | IoT Architect | Authorization and completeness |
| S2 Assess | Assess context, risk and resources | Validated case | Assessment | Platform Operator | Policy and data-quality check |
| S3 Execute | validate | Approved assessment | Activity record | IoT Architect | Exception handling |
| S4 Verify | Review evidence and close | Activity record | Validated event, synchronized data and actionable alert | Business owner | Audit trail and downstream notification |

## 2. Connected value streams: inputs, outputs and dependencies

**Input:** Device events, asset identity and API requests. **Output:** Validated event, synchronized data and actionable alert. Connections below are proposed directional dependencies; validate contracts and actual event direction during integration design.

| Interface ID | Direction | Connected value stream | Exchanged business object | Mechanism | Frequency | Accountable role | Failure handling | Status |
|---|---|---|---|---|---|---|---|---|
| IF-087-088 | Inbound | [Fleet API Management](../../09_Connected_Fleet_and_Digital_Integration/VS-088_Fleet_API_Management/VS-088_Fleet_API_Management.md) (VS-088) | Approved Fleet API Management result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-087-085 | Inbound | [Vehicle Telematics Management](../../09_Connected_Fleet_and_Digital_Integration/VS-085_Vehicle_Telematics_Management/VS-085_Vehicle_Telematics_Management.md) (VS-085) | Approved Vehicle Telematics Management result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-087-091 | Inbound | [Fleet Automation Management](../../09_Connected_Fleet_and_Digital_Integration/VS-091_Fleet_Automation_Management/VS-091_Fleet_Automation_Management.md) (VS-091) | Approved Fleet Automation Management result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-087-075 | Inbound | [Fleet Performance Analytics](../../08_Fleet_Intelligence_and_Analytics/VS-075_Fleet_Performance_Analytics/VS-075_Fleet_Performance_Analytics.md) (VS-075) | Approved Fleet Performance Analytics result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-087-074 | Inbound | [Fleet Data Governance](../../07_Compliance_Risk_and_Governance/VS-074_Fleet_Data_Governance/VS-074_Fleet_Data_Governance.md) (VS-074) | Approved Fleet Data Governance result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-087-093 | Outbound | [Fleet Total Cost of Ownership Management](../../10_Financial_and_Commercial_Fleet_Management/VS-093_Fleet_Total_Cost_of_Ownership_Management/VS-093_Fleet_Total_Cost_of_Ownership_Management.md) (VS-093) | Fleet Data Integration status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-087-075 | Outbound | [Fleet Performance Analytics](../../08_Fleet_Intelligence_and_Analytics/VS-075_Fleet_Performance_Analytics/VS-075_Fleet_Performance_Analytics.md) (VS-075) | Fleet Data Integration status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |

**Cross-domain handoffs:** Use stable `tenant_id`, `asset_id`/`vehicle_id`, event ID and timestamp where applicable. Require schema versioning, idempotency keys, trace IDs, reconciliation, replay and access checks. No cross-tenant event delivery.

## 3. Business capabilities and service catalogue

| Capability ID | Capability | Level | Business service | Current maturity | Target maturity | Application module | Gap |
|---|---|---|---|---|---|---|---|
| CAP-087 | Fleet Data Integration | L2 candidate | Fleet Data Integration service | Assess | Define after discovery | FleetSphere / Connected Fleet and Digital Integration | Validate workflow completeness and integrations |
| CAP-087-INT | Connected Fleet data exchange | L3 enabling | Inbound/outbound event and API service | Assess | Define | Integration layer | Standardize contracts |

## 4. Business processes and operational workflows

**Proposed BPMN process:** Authenticate; ingest; validate; enrich; route; monitor; recover.

| Process ID | Process | Trigger | Role | Input | Output | Exception / escalation | Automation candidate |
|---|---|---|---|---|---|---|---|
| BP-087-01 | Initiate and validate fleet data integration | Device events, asset identity and API requests | IoT Architect | Upstream record | Accepted request | Missing/invalid data → owner | Validation rules |
| BP-087-02 | Execute and approve | Accepted request | Platform Operator | Approved plan | Validated event, synchronized data and actionable alert | Capacity/policy exception → supervisor | Workflow engine |
| BP-087-03 | Publish and reconcile | Completed record | Data steward | Validated event, synchronized data and actionable alert | Downstream event / report | Delivery failure → retry/dead-letter | Event notification |

**Business rules:** Tenant access, valid asset/driver identifiers, effective dates, segregation of duties, evidence retention, and approval thresholds configured by tenant. **BPMN model:** To be drawn and approved.

## 5. Stakeholders, roles and accountability

| Stakeholder / role | RACI | Responsibility / decision right | Engagement |
|---|---|---|---|
| IoT Architect | A | Own outcome, service policy and approvals | Operational review |
| Platform Operator | R | Execute and validate workflow | Daily / event-driven |
| Fleet IT | C | Provide operational input and review impact | As required |
| FleetSphere Platform Administrator | R (technical) | Access, integrations, monitoring, tenant configuration | Continuous |
| Compliance / Security Officer | C | Review controls, privacy and audit evidence | At design and change |

**Other stakeholder groups:** Fleet IT; Security; Device Vendors; Data Consumers. **Change impacts:** training, mobile/offline access, accessibility, exception management and data stewardship.

## 6. Information, data and logical ERD mapping

**Relevant candidate entities:** Telematics Device; Device Assignment; Sensor; Sensor Reading; Telemetry Event; Digital Twin; Integration Connection; API Client; Workflow Definition; Tenant; UserAccount; OrgUnit; Location; AuditEntry.

| Entity | Role in this stream | Logical key | Related entity / FK | Ownership / data quality |
|---|---|---|---|---|
| Telematics Device | Supporting / reference | `telematics_device_id` (proposed) | `tenant_id`; asset/driver links as applicable | Connected Fleet and Digital Integration steward; unique IDs, timestamps, valid status |
| Device Assignment | Supporting / reference | `device_assignment_id` (proposed) | `tenant_id`; asset/driver links as applicable | Connected Fleet and Digital Integration steward; unique IDs, timestamps, valid status |
| Sensor | Supporting / reference | `sensor_id` (proposed) | `tenant_id`; asset/driver links as applicable | Connected Fleet and Digital Integration steward; unique IDs, timestamps, valid status |
| Sensor Reading | Supporting / reference | `sensor_reading_id` (proposed) | `tenant_id`; asset/driver links as applicable | Connected Fleet and Digital Integration steward; unique IDs, timestamps, valid status |
| Telemetry Event | Supporting / reference | `telemetry_event_id` (proposed) | `tenant_id`; asset/driver links as applicable | Connected Fleet and Digital Integration steward; unique IDs, timestamps, valid status |
| Digital Twin | Supporting / reference | `digital_twin_id` (proposed) | `tenant_id`; asset/driver links as applicable | Connected Fleet and Digital Integration steward; unique IDs, timestamps, valid status |
| Integration Connection | Primary record | `integration_connection_id` (proposed) | `tenant_id`; asset/driver links as applicable | Connected Fleet and Digital Integration steward; unique IDs, timestamps, valid status |
| API Client | Supporting / reference | `a_p_i_client_id` (proposed) | `tenant_id`; asset/driver links as applicable | Connected Fleet and Digital Integration steward; unique IDs, timestamps, valid status |
| Workflow Definition | Supporting / reference | `workflow_definition_id` (proposed) | `tenant_id`; asset/driver links as applicable | Connected Fleet and Digital Integration steward; unique IDs, timestamps, valid status |

**Input data:** Device events, asset identity and API requests. **Output data:** Validated event, synchronized data and actionable alert. **Quality rules:** non-null identifiers, valid effective periods, deduplicated external references, traceable changes. **Privacy:** minimize driver/location/financial personal data and apply role-based retention. **ERD:** validate PK/FK, cardinalities, ownership and schema names against FleetSphere logical model before DDL.

## 7. Application, technology and integration architecture

| Layer | Proposed component | Responsibility / interface | Nonfunctional consideration |
|---|---|---|---|
| Experience | React / responsive web and mobile | Fleet Data Integration dashboard, forms, task queue | Accessibility, localization, offline where needed |
| Domain API | Node.js / NestJS `connected_fleet_and_digital_integration` module | Validate commands, query records, publish events | Tenant-aware authorization, rate limiting |
| Operational data | PostgreSQL | Integration Connection and related transactional records | Tenant RLS or dedicated database; auditing |
| Integration | REST/webhooks/event bus | Connect upstream and downstream streams | Schema registry, retry, idempotency |
| Analytics | BI / governed data product | KPI and exception reporting | Data lineage, freshness, access controls |
| Security | OIDC, RBAC/ABAC, encryption | User, service and tenant trust | Least privilege, audit, secrets management |

**Deployment choice:** Shared pool with RLS for smaller tenants; database-per-tenant or dedicated stack for enterprise requirements. **Targets:** latency, RTO/RPO, availability, retention and cost to be set by tenant SLA.

## 8. Regulatory, legal, security and risk requirements

| Requirement / reference | Applicability | Control / evidence | Status |
|---|---|---|---|
| ISO 27001; ISO/IEC 30141 (IoT reference architecture); MQTT/HTTPS | Candidate reference standards, subject to scope and licensing | Requirements traceability, operational evidence and review | To validate |
| BC / Canadian privacy, transportation and occupational safety laws | Assess by tenant location, vehicle type and processing purpose | Legal applicability assessment; privacy impact assessment | Not assessed |
| Security and tenant segregation | All deployments | Tenant-scoped authorization, encryption, immutable audit trail | Design required |
| Record retention and incident response | Contract / jurisdiction dependent | Retention schedule, incident logs and recovery test | To define |

**Risks:** incorrect data, unauthorized access, inaccurate alerts, service interruption, unsafe automation, integration failure and missing regulatory evidence. **Owner:** Compliance / Legal to determine applicable obligations; this is not legal advice.

## 9. KPIs, value realization and economics

| KPI | Definition / calculation | Baseline | Target | Source | Owner |
|---|---|---|---|---|---|
| Process cycle time | Median elapsed time from accepted request to closed outcome | Measure in pilot | Set after baseline | Workflow timestamps | IoT Architect |
| First-pass completion | Cases completed without rework / total cases | Measure | Set after baseline | Workflow history | Process owner |
| Exception rate | Exceptions / completed cases | Measure | Set after baseline | Event and incident logs | Domain owner |
| Data quality | Valid mandatory fields / assessed records | Measure | Set after baseline | Data quality checks | Data steward |

**Value hypothesis:** Reduced manual work and delays; improved fleet data integration traceability. **TCO:** software, integration, training, support and data costs. No invented ROI or vendor prices.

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
| Geotab | Fleet Data Integration and adjacent connected fleet workflows | Established product ecosystem, integrations or specialized UX (verify) | Official product documentation, demo, plan/region and date | Unverified |
| Samsara | Fleet Data Integration and adjacent connected fleet workflows | Established product ecosystem, integrations or specialized UX (verify) | Official product documentation, demo, plan/region and date | Unverified |
| Webfleet | Fleet Data Integration and adjacent connected fleet workflows | Established product ecosystem, integrations or specialized UX (verify) | Official product documentation, demo, plan/region and date | Unverified |

**FleetSphere differentiation hypothesis:** More explicit cross-domain value-stream mapping, configurable multi-tenant packaging and enterprise architecture traceability. **Current vs target:** Concept/prototype vs proposed product; no production feature parity claim. **Decision criteria:** workflow depth, API openness, security, total cost, deployment, regional fit, implementation effort and support.

## 12. AI and automation opportunities

| Use case | Input data | Method | Human oversight | Success test | Risk |
|---|---|---|---|---|---|
| Anomaly detection, event correlation and digital twin inference | Integration Connection; historical events; approved reference data | Rules, forecasting or optimization model as appropriate | Domain owner approves consequential action | Compare against manual baseline on holdout cases | Data drift, false positives, privacy |
| Natural-language workflow assistant | Authorized task and policy records | Retrieval-augmented generation | User reviews output before execution | Citation accuracy and task success rate | Hallucination and cross-tenant leakage |

**AI controls:** Data minimization, tenant-scoped retrieval, evaluation dataset, audit logs, explainability, drift monitoring, fallback and human approval. Do not autonomously score employees or make disciplinary decisions.

## 13. Requirements, backlog and delivery roadmap

| ID | Requirement | Acceptance criteria | Priority | Phase |
|---|---|---|---|---|
| REQ-087-01 | Create and manage fleet data integration records | Authorized tenant user can create, view, update and audit records | Must | MVP candidate |
| REQ-087-02 | Exchange events with connected streams | Valid schema, deduplication, retry and tenant boundary tests pass | Must | Integration |
| REQ-087-03 | Provide role-based dashboards and KPIs | KPI definitions and permissions approved by owner | Should | Analytics |
| REQ-087-04 | Evaluate anomaly detection, event correlation and digital twin inference | Pilot meets documented baseline and safety acceptance criteria | Could | AI pilot |

**Delivery sequence:** Discover → Validate process and data → Implement CRUD/workflow → Integrate → Test controls → Pilot → Measure benefits. **Definition of done:** business owner signoff, security review, accessibility test, integration tests and operational support readiness.

## 14. Architecture decisions and traceability

| ADR | Proposed decision | Rationale | Status |
|---|---|---|---|
| ADR-087-01 | Canonical tenant-scoped IDs and event contracts | Prevent cross-domain duplication and cross-tenant leakage | Proposed |
| ADR-087-02 | Domain-owned data, published integration contracts | Reduce coupling between fleet modules | Proposed |

**Traceability:** Business outcome → VS-087 → stages S1–S4 → CAP-087 → BP-087 → Integration Connection → API/event → control → KPI → acceptance test.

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

**Review owner:** IoT Architect (proposed) · **Approval:** Pending · **Next review:** TBD.
