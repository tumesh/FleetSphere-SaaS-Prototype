# VS-075 | Fleet Performance Analytics

> **FleetSphere architecture working draft** · **Group:** Fleet Intelligence and Analytics · **Status:** Proposed / not vendor-verified.  
> **Classification:** Candidate value stream or supporting capability. Formal end-to-end value stream boundaries require business validation.  
> **Source:** FleetSphere 100-item catalogue and reusable template. All content is a domain-informed design hypothesis, not a claim about a deployed system.

## 0. Record control

| Field | Value |
|---|---|
| ID / Version | VS-075 / v0.1 |
| Name | Fleet Performance Analytics |
| Group | Fleet Intelligence and Analytics |
| Owner | Proposed: BI Analyst |
| Data steward | Proposed: Fleet Director |
| Lifecycle | Draft; validation required |
| Applicability | Commercial, municipal and utility fleet operators; jurisdiction dependent |
| Architecture references | ArchiMate 3.2, BPMN 2.0, FleetSphere logical ERD |
| Evidence maturity | Industry-informed hypothesis; review with fleet SMEs |

## 1. Executive definition and value proposition

- **Business need:** Provide a controlled, traceable process for **fleet performance analytics** across fleet operations.
- **Trigger:** Validated operational and financial data becomes available or an exception requires action.
- **Value proposition:** Improve fleet service continuity, cost transparency, safety and auditability through fleet performance analytics.
- **Customer / beneficiaries:** Operations; Finance; Executives; Data Governance.
- **Entry criteria:** Valid tenant context, authorized user, available upstream information, and applicable policy.
- **Exit criteria:** Published KPI, insight, forecast and decision record; outcome recorded and downstream consumers notified.
- **Scope:** FleetSphere workflows, data, decisions, reporting and handoffs for this capability; exclude external legal determinations and unintegrated third-party execution.
- **Strategic alignment:** Availability, safety, efficiency, sustainability and total cost of ownership.

### Value stream stages

| Stage | Business process activity | Input | Output | Responsible role | Exit / control |
|---|---|---|---|---|---|
| S1 Initiate | Receive and validate request / event | Validated operational and financial data | Validated case | BI Analyst | Authorization and completeness |
| S2 Assess | Assess context, risk and resources | Validated case | Assessment | Fleet Director | Policy and data-quality check |
| S3 Execute | calculate | Approved assessment | Activity record | BI Analyst | Exception handling |
| S4 Verify | Review evidence and close | Activity record | Published KPI, insight, forecast and decision record | Business owner | Audit trail and downstream notification |

## 2. Connected value streams: inputs, outputs and dependencies

**Input:** Validated operational and financial data. **Output:** Published KPI, insight, forecast and decision record. Connections below are proposed directional dependencies; validate contracts and actual event direction during integration design.

| Interface ID | Direction | Connected value stream | Exchanged business object | Mechanism | Frequency | Accountable role | Failure handling | Status |
|---|---|---|---|---|---|---|---|---|
| IF-075-074 | Inbound | [Fleet Data Governance](../../07_Compliance_Risk_and_Governance/VS-074_Fleet_Data_Governance/VS-074_Fleet_Data_Governance.md) (VS-074) | Approved Fleet Data Governance result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-075-073 | Inbound | [Fleet Policy Management](../../07_Compliance_Risk_and_Governance/VS-073_Fleet_Policy_Management/VS-073_Fleet_Policy_Management.md) (VS-073) | Approved Fleet Policy Management result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-075-072 | Inbound | [Claims Management](../../07_Compliance_Risk_and_Governance/VS-072_Claims_Management/VS-072_Claims_Management.md) (VS-072) | Approved Claims Management result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-075-071 | Inbound | [Incident Investigation Management](../../07_Compliance_Risk_and_Governance/VS-071_Incident_Investigation_Management/VS-071_Incident_Investigation_Management.md) (VS-071) | Approved Incident Investigation Management result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-075-070 | Inbound | [Fleet Audit Management](../../07_Compliance_Risk_and_Governance/VS-070_Fleet_Audit_Management/VS-070_Fleet_Audit_Management.md) (VS-070) | Approved Fleet Audit Management result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-075-069 | Inbound | [Fleet Risk Management](../../07_Compliance_Risk_and_Governance/VS-069_Fleet_Risk_Management/VS-069_Fleet_Risk_Management.md) (VS-069) | Approved Fleet Risk Management result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-075-068 | Inbound | [Fleet Insurance Management](../../07_Compliance_Risk_and_Governance/VS-068_Fleet_Insurance_Management/VS-068_Fleet_Insurance_Management.md) (VS-068) | Approved Fleet Insurance Management result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-075-067 | Inbound | [Vehicle Certification Management](../../07_Compliance_Risk_and_Governance/VS-067_Vehicle_Certification_Management/VS-067_Vehicle_Certification_Management.md) (VS-067) | Approved Vehicle Certification Management result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-075-066 | Inbound | [Electronic Logging Device Management](../../07_Compliance_Risk_and_Governance/VS-066_Electronic_Logging_Device_Management/VS-066_Electronic_Logging_Device_Management.md) (VS-066) | Approved Electronic Logging Device Management result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-075-065 | Inbound | [Fleet Regulatory Compliance Management](../../07_Compliance_Risk_and_Governance/VS-065_Fleet_Regulatory_Compliance_Management/VS-065_Fleet_Regulatory_Compliance_Management.md) (VS-065) | Approved Fleet Regulatory Compliance Management result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-075-087 | Inbound | [Fleet Data Integration](../../09_Connected_Fleet_and_Digital_Integration/VS-087_Fleet_Data_Integration/VS-087_Fleet_Data_Integration.md) (VS-087) | Approved Fleet Data Integration result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-075-092 | Inbound | [Fleet Data Platform Management](../../09_Connected_Fleet_and_Digital_Integration/VS-092_Fleet_Data_Platform_Management/VS-092_Fleet_Data_Platform_Management.md) (VS-092) | Approved Fleet Data Platform Management result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-075-076 | Outbound | [Fleet KPI Management](../../08_Fleet_Intelligence_and_Analytics/VS-076_Fleet_KPI_Management/VS-076_Fleet_KPI_Management.md) (VS-076) | Fleet Performance Analytics status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-075-077 | Outbound | [Fleet Cost Analytics](../../08_Fleet_Intelligence_and_Analytics/VS-077_Fleet_Cost_Analytics/VS-077_Fleet_Cost_Analytics.md) (VS-077) | Fleet Performance Analytics status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-075-078 | Outbound | [Vehicle Utilization Analytics](../../08_Fleet_Intelligence_and_Analytics/VS-078_Vehicle_Utilization_Analytics/VS-078_Vehicle_Utilization_Analytics.md) (VS-078) | Fleet Performance Analytics status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-075-079 | Outbound | [Driver Safety Analytics](../../08_Fleet_Intelligence_and_Analytics/VS-079_Driver_Safety_Analytics/VS-079_Driver_Safety_Analytics.md) (VS-079) | Fleet Performance Analytics status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-075-080 | Outbound | [Maintenance Analytics](../../08_Fleet_Intelligence_and_Analytics/VS-080_Maintenance_Analytics/VS-080_Maintenance_Analytics.md) (VS-080) | Fleet Performance Analytics status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-075-081 | Outbound | [Predictive Fleet Analytics](../../08_Fleet_Intelligence_and_Analytics/VS-081_Predictive_Fleet_Analytics/VS-081_Predictive_Fleet_Analytics.md) (VS-081) | Fleet Performance Analytics status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-075-082 | Outbound | [Fleet Benchmarking](../../08_Fleet_Intelligence_and_Analytics/VS-082_Fleet_Benchmarking/VS-082_Fleet_Benchmarking.md) (VS-082) | Fleet Performance Analytics status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-075-083 | Outbound | [Fleet Reporting Management](../../08_Fleet_Intelligence_and_Analytics/VS-083_Fleet_Reporting_Management/VS-083_Fleet_Reporting_Management.md) (VS-083) | Fleet Performance Analytics status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-075-084 | Outbound | [Fleet Decision Intelligence](../../08_Fleet_Intelligence_and_Analytics/VS-084_Fleet_Decision_Intelligence/VS-084_Fleet_Decision_Intelligence.md) (VS-084) | Fleet Performance Analytics status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-075-085 | Outbound | [Vehicle Telematics Management](../../09_Connected_Fleet_and_Digital_Integration/VS-085_Vehicle_Telematics_Management/VS-085_Vehicle_Telematics_Management.md) (VS-085) | Fleet Performance Analytics status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-075-086 | Outbound | [IoT Device Management](../../09_Connected_Fleet_and_Digital_Integration/VS-086_IoT_Device_Management/VS-086_IoT_Device_Management.md) (VS-086) | Fleet Performance Analytics status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-075-087 | Outbound | [Fleet Data Integration](../../09_Connected_Fleet_and_Digital_Integration/VS-087_Fleet_Data_Integration/VS-087_Fleet_Data_Integration.md) (VS-087) | Fleet Performance Analytics status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |

**Cross-domain handoffs:** Use stable `tenant_id`, `asset_id`/`vehicle_id`, event ID and timestamp where applicable. Require schema versioning, idempotency keys, trace IDs, reconciliation, replay and access checks. No cross-tenant event delivery.

## 3. Business capabilities and service catalogue

| Capability ID | Capability | Level | Business service | Current maturity | Target maturity | Application module | Gap |
|---|---|---|---|---|---|---|---|
| CAP-075 | Fleet Performance Analytics | L2 candidate | Fleet Performance Analytics service | Assess | Define after discovery | FleetSphere / Fleet Intelligence and Analytics | Validate workflow completeness and integrations |
| CAP-075-INT | Analytics data exchange | L3 enabling | Inbound/outbound event and API service | Assess | Define | Integration layer | Standardize contracts |

## 4. Business processes and operational workflows

**Proposed BPMN process:** Ingest; validate; calculate; analyze; review; publish.

| Process ID | Process | Trigger | Role | Input | Output | Exception / escalation | Automation candidate |
|---|---|---|---|---|---|---|---|
| BP-075-01 | Initiate and validate fleet performance analytics | Validated operational and financial data | BI Analyst | Upstream record | Accepted request | Missing/invalid data → owner | Validation rules |
| BP-075-02 | Execute and approve | Accepted request | Fleet Director | Approved plan | Published KPI, insight, forecast and decision record | Capacity/policy exception → supervisor | Workflow engine |
| BP-075-03 | Publish and reconcile | Completed record | Data steward | Published KPI, insight, forecast and decision record | Downstream event / report | Delivery failure → retry/dead-letter | Event notification |

**Business rules:** Tenant access, valid asset/driver identifiers, effective dates, segregation of duties, evidence retention, and approval thresholds configured by tenant. **BPMN model:** To be drawn and approved.

## 5. Stakeholders, roles and accountability

| Stakeholder / role | RACI | Responsibility / decision right | Engagement |
|---|---|---|---|
| BI Analyst | A | Own outcome, service policy and approvals | Operational review |
| Fleet Director | R | Execute and validate workflow | Daily / event-driven |
| Operations | C | Provide operational input and review impact | As required |
| FleetSphere Platform Administrator | R (technical) | Access, integrations, monitoring, tenant configuration | Continuous |
| Compliance / Security Officer | C | Review controls, privacy and audit evidence | At design and change |

**Other stakeholder groups:** Operations; Finance; Executives; Data Governance. **Change impacts:** training, mobile/offline access, accessibility, exception management and data stewardship.

## 6. Information, data and logical ERD mapping

**Relevant candidate entities:** KPI Definition; KPI Measurement; KPI Target; Analytics Dataset; Predictive Model; Prediction; Benchmark; Dashboard; Report; Tenant; UserAccount; OrgUnit; Location; AuditEntry.

| Entity | Role in this stream | Logical key | Related entity / FK | Ownership / data quality |
|---|---|---|---|---|
| KPI Definition | Supporting / reference | `k_p_i_definition_id` (proposed) | `tenant_id`; asset/driver links as applicable | Fleet Intelligence and Analytics steward; unique IDs, timestamps, valid status |
| KPI Measurement | Supporting / reference | `k_p_i_measurement_id` (proposed) | `tenant_id`; asset/driver links as applicable | Fleet Intelligence and Analytics steward; unique IDs, timestamps, valid status |
| KPI Target | Supporting / reference | `k_p_i_target_id` (proposed) | `tenant_id`; asset/driver links as applicable | Fleet Intelligence and Analytics steward; unique IDs, timestamps, valid status |
| Analytics Dataset | Primary record | `analytics_dataset_id` (proposed) | `tenant_id`; asset/driver links as applicable | Fleet Intelligence and Analytics steward; unique IDs, timestamps, valid status |
| Predictive Model | Supporting / reference | `predictive_model_id` (proposed) | `tenant_id`; asset/driver links as applicable | Fleet Intelligence and Analytics steward; unique IDs, timestamps, valid status |
| Prediction | Supporting / reference | `prediction_id` (proposed) | `tenant_id`; asset/driver links as applicable | Fleet Intelligence and Analytics steward; unique IDs, timestamps, valid status |
| Benchmark | Supporting / reference | `benchmark_id` (proposed) | `tenant_id`; asset/driver links as applicable | Fleet Intelligence and Analytics steward; unique IDs, timestamps, valid status |
| Dashboard | Supporting / reference | `dashboard_id` (proposed) | `tenant_id`; asset/driver links as applicable | Fleet Intelligence and Analytics steward; unique IDs, timestamps, valid status |
| Report | Supporting / reference | `report_id` (proposed) | `tenant_id`; asset/driver links as applicable | Fleet Intelligence and Analytics steward; unique IDs, timestamps, valid status |

**Input data:** Validated operational and financial data. **Output data:** Published KPI, insight, forecast and decision record. **Quality rules:** non-null identifiers, valid effective periods, deduplicated external references, traceable changes. **Privacy:** minimize driver/location/financial personal data and apply role-based retention. **ERD:** validate PK/FK, cardinalities, ownership and schema names against FleetSphere logical model before DDL.

## 7. Application, technology and integration architecture

| Layer | Proposed component | Responsibility / interface | Nonfunctional consideration |
|---|---|---|---|
| Experience | React / responsive web and mobile | Fleet Performance Analytics dashboard, forms, task queue | Accessibility, localization, offline where needed |
| Domain API | Node.js / NestJS `fleet_intelligence_and_analytics` module | Validate commands, query records, publish events | Tenant-aware authorization, rate limiting |
| Operational data | PostgreSQL | Analytics Dataset and related transactional records | Tenant RLS or dedicated database; auditing |
| Integration | REST/webhooks/event bus | Connect upstream and downstream streams | Schema registry, retry, idempotency |
| Analytics | BI / governed data product | KPI and exception reporting | Data lineage, freshness, access controls |
| Security | OIDC, RBAC/ABAC, encryption | User, service and tenant trust | Least privilege, audit, secrets management |

**Deployment choice:** Shared pool with RLS for smaller tenants; database-per-tenant or dedicated stack for enterprise requirements. **Targets:** latency, RTO/RPO, availability, retention and cost to be set by tenant SLA.

## 8. Regulatory, legal, security and risk requirements

| Requirement / reference | Applicability | Control / evidence | Status |
|---|---|---|---|
| DAMA-DMBOK; ISO 8000 (data quality); ISO 27001 | Candidate reference standards, subject to scope and licensing | Requirements traceability, operational evidence and review | To validate |
| BC / Canadian privacy, transportation and occupational safety laws | Assess by tenant location, vehicle type and processing purpose | Legal applicability assessment; privacy impact assessment | Not assessed |
| Security and tenant segregation | All deployments | Tenant-scoped authorization, encryption, immutable audit trail | Design required |
| Record retention and incident response | Contract / jurisdiction dependent | Retention schedule, incident logs and recovery test | To define |

**Risks:** incorrect data, unauthorized access, inaccurate alerts, service interruption, unsafe automation, integration failure and missing regulatory evidence. **Owner:** Compliance / Legal to determine applicable obligations; this is not legal advice.

## 9. KPIs, value realization and economics

| KPI | Definition / calculation | Baseline | Target | Source | Owner |
|---|---|---|---|---|---|
| Process cycle time | Median elapsed time from accepted request to closed outcome | Measure in pilot | Set after baseline | Workflow timestamps | BI Analyst |
| First-pass completion | Cases completed without rework / total cases | Measure | Set after baseline | Workflow history | Process owner |
| Exception rate | Exceptions / completed cases | Measure | Set after baseline | Event and incident logs | Domain owner |
| Data quality | Valid mandatory fields / assessed records | Measure | Set after baseline | Data quality checks | Data steward |

**Value hypothesis:** Reduced manual work and delays; improved fleet performance analytics traceability. **TCO:** software, integration, training, support and data costs. No invented ROI or vendor prices.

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
| Geotab | Fleet Performance Analytics and adjacent analytics workflows | Established product ecosystem, integrations or specialized UX (verify) | Official product documentation, demo, plan/region and date | Unverified |
| Samsara | Fleet Performance Analytics and adjacent analytics workflows | Established product ecosystem, integrations or specialized UX (verify) | Official product documentation, demo, plan/region and date | Unverified |
| Fleetio | Fleet Performance Analytics and adjacent analytics workflows | Established product ecosystem, integrations or specialized UX (verify) | Official product documentation, demo, plan/region and date | Unverified |

**FleetSphere differentiation hypothesis:** More explicit cross-domain value-stream mapping, configurable multi-tenant packaging and enterprise architecture traceability. **Current vs target:** Concept/prototype vs proposed product; no production feature parity claim. **Decision criteria:** workflow depth, API openness, security, total cost, deployment, regional fit, implementation effort and support.

## 12. AI and automation opportunities

| Use case | Input data | Method | Human oversight | Success test | Risk |
|---|---|---|---|---|---|
| Natural-language fleet insights and forecasting | Analytics Dataset; historical events; approved reference data | Rules, forecasting or optimization model as appropriate | Domain owner approves consequential action | Compare against manual baseline on holdout cases | Data drift, false positives, privacy |
| Natural-language workflow assistant | Authorized task and policy records | Retrieval-augmented generation | User reviews output before execution | Citation accuracy and task success rate | Hallucination and cross-tenant leakage |

**AI controls:** Data minimization, tenant-scoped retrieval, evaluation dataset, audit logs, explainability, drift monitoring, fallback and human approval. Do not autonomously score employees or make disciplinary decisions.

## 13. Requirements, backlog and delivery roadmap

| ID | Requirement | Acceptance criteria | Priority | Phase |
|---|---|---|---|---|
| REQ-075-01 | Create and manage fleet performance analytics records | Authorized tenant user can create, view, update and audit records | Must | MVP candidate |
| REQ-075-02 | Exchange events with connected streams | Valid schema, deduplication, retry and tenant boundary tests pass | Must | Integration |
| REQ-075-03 | Provide role-based dashboards and KPIs | KPI definitions and permissions approved by owner | Should | Analytics |
| REQ-075-04 | Evaluate natural-language fleet insights and forecasting | Pilot meets documented baseline and safety acceptance criteria | Could | AI pilot |

**Delivery sequence:** Discover → Validate process and data → Implement CRUD/workflow → Integrate → Test controls → Pilot → Measure benefits. **Definition of done:** business owner signoff, security review, accessibility test, integration tests and operational support readiness.

## 14. Architecture decisions and traceability

| ADR | Proposed decision | Rationale | Status |
|---|---|---|---|
| ADR-075-01 | Canonical tenant-scoped IDs and event contracts | Prevent cross-domain duplication and cross-tenant leakage | Proposed |
| ADR-075-02 | Domain-owned data, published integration contracts | Reduce coupling between fleet modules | Proposed |

**Traceability:** Business outcome → VS-075 → stages S1–S4 → CAP-075 → BP-075 → Analytics Dataset → API/event → control → KPI → acceptance test.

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

**Review owner:** BI Analyst (proposed) · **Approval:** Pending · **Next review:** TBD.
