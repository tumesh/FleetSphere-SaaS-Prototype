# VS-065 | Fleet Regulatory Compliance Management

> **FleetSphere architecture working draft** · **Group:** Compliance, Risk and Governance · **Status:** Proposed / not vendor-verified.  
> **Classification:** Candidate value stream or supporting capability. Formal end-to-end value stream boundaries require business validation.  
> **Source:** FleetSphere 100-item catalogue and reusable template. All content is a domain-informed design hypothesis, not a claim about a deployed system.

## 0. Record control

| Field | Value |
|---|---|
| ID / Version | VS-065 / v0.1 |
| Name | Fleet Regulatory Compliance Management |
| Group | Compliance, Risk and Governance |
| Owner | Proposed: Compliance Manager |
| Data steward | Proposed: Internal Auditor |
| Lifecycle | Draft; validation required |
| Applicability | Commercial, municipal and utility fleet operators; jurisdiction dependent |
| Architecture references | ArchiMate 3.2, BPMN 2.0, FleetSphere logical ERD |
| Evidence maturity | Industry-informed hypothesis; review with fleet SMEs |

## 1. Executive definition and value proposition

- **Business need:** Provide a controlled, traceable process for **fleet regulatory compliance management** across fleet operations.
- **Trigger:** Applicable obligations, incidents and operational evidence becomes available or an exception requires action.
- **Value proposition:** Improve fleet service continuity, cost transparency, safety and auditability through fleet regulatory compliance management.
- **Customer / beneficiaries:** Legal; Regulators; Safety; Insurers.
- **Entry criteria:** Valid tenant context, authorized user, available upstream information, and applicable policy.
- **Exit criteria:** Compliance finding, audit evidence and remediation; outcome recorded and downstream consumers notified.
- **Scope:** FleetSphere workflows, data, decisions, reporting and handoffs for this capability; exclude external legal determinations and unintegrated third-party execution.
- **Strategic alignment:** Availability, safety, efficiency, sustainability and total cost of ownership.

### Value stream stages

| Stage | Business process activity | Input | Output | Responsible role | Exit / control |
|---|---|---|---|---|---|
| S1 Initiate | Receive and validate request / event | Applicable obligations, incidents and operational evidence | Validated case | Compliance Manager | Authorization and completeness |
| S2 Assess | Assess context, risk and resources | Validated case | Assessment | Internal Auditor | Policy and data-quality check |
| S3 Execute | test | Approved assessment | Activity record | Compliance Manager | Exception handling |
| S4 Verify | Review evidence and close | Activity record | Compliance finding, audit evidence and remediation | Business owner | Audit trail and downstream notification |

## 2. Connected value streams: inputs, outputs and dependencies

**Input:** Applicable obligations, incidents and operational evidence. **Output:** Compliance finding, audit evidence and remediation. Connections below are proposed directional dependencies; validate contracts and actual event direction during integration design.

| Interface ID | Direction | Connected value stream | Exchanged business object | Mechanism | Frequency | Accountable role | Failure handling | Status |
|---|---|---|---|---|---|---|---|---|
| IF-065-066 | Inbound | [Electronic Logging Device Management](../../07_Compliance_Risk_and_Governance/VS-066_Electronic_Logging_Device_Management/VS-066_Electronic_Logging_Device_Management.md) (VS-066) | Approved Electronic Logging Device Management result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-065-064 | Inbound | [Energy Efficiency Optimization](../../06_Fuel_Energy_and_Sustainability/VS-064_Energy_Efficiency_Optimization/VS-064_Energy_Efficiency_Optimization.md) (VS-064) | Approved Energy Efficiency Optimization result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-065-063 | Inbound | [EV Battery Health Management](../../06_Fuel_Energy_and_Sustainability/VS-063_EV_Battery_Health_Management/VS-063_EV_Battery_Health_Management.md) (VS-063) | Approved EV Battery Health Management result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-065-062 | Inbound | [EV Charging Management](../../06_Fuel_Energy_and_Sustainability/VS-062_EV_Charging_Management/VS-062_EV_Charging_Management.md) (VS-062) | Approved EV Charging Management result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-065-061 | Inbound | [Fleet Electrification Management](../../06_Fuel_Energy_and_Sustainability/VS-061_Fleet_Electrification_Management/VS-061_Fleet_Electrification_Management.md) (VS-061) | Approved Fleet Electrification Management result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-065-060 | Inbound | [Fleet Emissions Management](../../06_Fuel_Energy_and_Sustainability/VS-060_Fleet_Emissions_Management/VS-060_Fleet_Emissions_Management.md) (VS-060) | Approved Fleet Emissions Management result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-065-059 | Inbound | [Idling Management](../../06_Fuel_Energy_and_Sustainability/VS-059_Idling_Management/VS-059_Idling_Management.md) (VS-059) | Approved Idling Management result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-065-058 | Inbound | [Fuel Fraud Detection](../../06_Fuel_Energy_and_Sustainability/VS-058_Fuel_Fraud_Detection/VS-058_Fuel_Fraud_Detection.md) (VS-058) | Approved Fuel Fraud Detection result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-065-057 | Inbound | [Fuel Card Management](../../06_Fuel_Energy_and_Sustainability/VS-057_Fuel_Card_Management/VS-057_Fuel_Card_Management.md) (VS-057) | Approved Fuel Card Management result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-065-056 | Inbound | [Fuel Cost Management](../../06_Fuel_Energy_and_Sustainability/VS-056_Fuel_Cost_Management/VS-056_Fuel_Cost_Management.md) (VS-056) | Approved Fuel Cost Management result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-065-055 | Inbound | [Fuel Consumption Management](../../06_Fuel_Energy_and_Sustainability/VS-055_Fuel_Consumption_Management/VS-055_Fuel_Consumption_Management.md) (VS-055) | Approved Fuel Consumption Management result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-065-050 | Inbound | [Fatigue and Hours-of-Service Management](../../05_Driver_Management_and_Safety/VS-050_Fatigue_and_Hours_of_Service_Management/VS-050_Fatigue_and_Hours_of_Service_Management.md) (VS-050) | Approved Fatigue and Hours-of-Service Management result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-065-066 | Outbound | [Electronic Logging Device Management](../../07_Compliance_Risk_and_Governance/VS-066_Electronic_Logging_Device_Management/VS-066_Electronic_Logging_Device_Management.md) (VS-066) | Fleet Regulatory Compliance Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-065-067 | Outbound | [Vehicle Certification Management](../../07_Compliance_Risk_and_Governance/VS-067_Vehicle_Certification_Management/VS-067_Vehicle_Certification_Management.md) (VS-067) | Fleet Regulatory Compliance Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-065-068 | Outbound | [Fleet Insurance Management](../../07_Compliance_Risk_and_Governance/VS-068_Fleet_Insurance_Management/VS-068_Fleet_Insurance_Management.md) (VS-068) | Fleet Regulatory Compliance Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-065-069 | Outbound | [Fleet Risk Management](../../07_Compliance_Risk_and_Governance/VS-069_Fleet_Risk_Management/VS-069_Fleet_Risk_Management.md) (VS-069) | Fleet Regulatory Compliance Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-065-070 | Outbound | [Fleet Audit Management](../../07_Compliance_Risk_and_Governance/VS-070_Fleet_Audit_Management/VS-070_Fleet_Audit_Management.md) (VS-070) | Fleet Regulatory Compliance Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-065-071 | Outbound | [Incident Investigation Management](../../07_Compliance_Risk_and_Governance/VS-071_Incident_Investigation_Management/VS-071_Incident_Investigation_Management.md) (VS-071) | Fleet Regulatory Compliance Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-065-072 | Outbound | [Claims Management](../../07_Compliance_Risk_and_Governance/VS-072_Claims_Management/VS-072_Claims_Management.md) (VS-072) | Fleet Regulatory Compliance Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-065-073 | Outbound | [Fleet Policy Management](../../07_Compliance_Risk_and_Governance/VS-073_Fleet_Policy_Management/VS-073_Fleet_Policy_Management.md) (VS-073) | Fleet Regulatory Compliance Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-065-074 | Outbound | [Fleet Data Governance](../../07_Compliance_Risk_and_Governance/VS-074_Fleet_Data_Governance/VS-074_Fleet_Data_Governance.md) (VS-074) | Fleet Regulatory Compliance Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-065-075 | Outbound | [Fleet Performance Analytics](../../08_Fleet_Intelligence_and_Analytics/VS-075_Fleet_Performance_Analytics/VS-075_Fleet_Performance_Analytics.md) (VS-075) | Fleet Regulatory Compliance Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-065-076 | Outbound | [Fleet KPI Management](../../08_Fleet_Intelligence_and_Analytics/VS-076_Fleet_KPI_Management/VS-076_Fleet_KPI_Management.md) (VS-076) | Fleet Regulatory Compliance Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-065-077 | Outbound | [Fleet Cost Analytics](../../08_Fleet_Intelligence_and_Analytics/VS-077_Fleet_Cost_Analytics/VS-077_Fleet_Cost_Analytics.md) (VS-077) | Fleet Regulatory Compliance Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |

**Cross-domain handoffs:** Use stable `tenant_id`, `asset_id`/`vehicle_id`, event ID and timestamp where applicable. Require schema versioning, idempotency keys, trace IDs, reconciliation, replay and access checks. No cross-tenant event delivery.

## 3. Business capabilities and service catalogue

| Capability ID | Capability | Level | Business service | Current maturity | Target maturity | Application module | Gap |
|---|---|---|---|---|---|---|---|
| CAP-065 | Fleet Regulatory Compliance Management | L2 candidate | Fleet Regulatory Compliance Management service | Assess | Define after discovery | FleetSphere / Compliance, Risk and Governance | Validate workflow completeness and integrations |
| CAP-065-INT | Governance data exchange | L3 enabling | Inbound/outbound event and API service | Assess | Define | Integration layer | Standardize contracts |

## 4. Business processes and operational workflows

**Proposed BPMN process:** Identify obligation; assess; test; document; remediate; attest.

| Process ID | Process | Trigger | Role | Input | Output | Exception / escalation | Automation candidate |
|---|---|---|---|---|---|---|---|
| BP-065-01 | Initiate and validate fleet regulatory compliance management | Applicable obligations, incidents and operational evidence | Compliance Manager | Upstream record | Accepted request | Missing/invalid data → owner | Validation rules |
| BP-065-02 | Execute and approve | Accepted request | Internal Auditor | Approved plan | Compliance finding, audit evidence and remediation | Capacity/policy exception → supervisor | Workflow engine |
| BP-065-03 | Publish and reconcile | Completed record | Data steward | Compliance finding, audit evidence and remediation | Downstream event / report | Delivery failure → retry/dead-letter | Event notification |

**Business rules:** Tenant access, valid asset/driver identifiers, effective dates, segregation of duties, evidence retention, and approval thresholds configured by tenant. **BPMN model:** To be drawn and approved.

## 5. Stakeholders, roles and accountability

| Stakeholder / role | RACI | Responsibility / decision right | Engagement |
|---|---|---|---|
| Compliance Manager | A | Own outcome, service policy and approvals | Operational review |
| Internal Auditor | R | Execute and validate workflow | Daily / event-driven |
| Legal | C | Provide operational input and review impact | As required |
| FleetSphere Platform Administrator | R (technical) | Access, integrations, monitoring, tenant configuration | Continuous |
| Compliance / Security Officer | C | Review controls, privacy and audit evidence | At design and change |

**Other stakeholder groups:** Legal; Regulators; Safety; Insurers. **Change impacts:** training, mobile/offline access, accessibility, exception management and data stewardship.

## 6. Information, data and logical ERD mapping

**Relevant candidate entities:** Regulation; Compliance Obligation; Compliance Assessment; Evidence; Risk; Audit; Insurance Policy; Insurance Claim; Fleet Policy; Tenant; UserAccount; OrgUnit; Location; AuditEntry.

| Entity | Role in this stream | Logical key | Related entity / FK | Ownership / data quality |
|---|---|---|---|---|
| Regulation | Supporting / reference | `regulation_id` (proposed) | `tenant_id`; asset/driver links as applicable | Compliance, Risk and Governance steward; unique IDs, timestamps, valid status |
| Compliance Obligation | Primary record | `compliance_obligation_id` (proposed) | `tenant_id`; asset/driver links as applicable | Compliance, Risk and Governance steward; unique IDs, timestamps, valid status |
| Compliance Assessment | Supporting / reference | `compliance_assessment_id` (proposed) | `tenant_id`; asset/driver links as applicable | Compliance, Risk and Governance steward; unique IDs, timestamps, valid status |
| Evidence | Supporting / reference | `evidence_id` (proposed) | `tenant_id`; asset/driver links as applicable | Compliance, Risk and Governance steward; unique IDs, timestamps, valid status |
| Risk | Supporting / reference | `risk_id` (proposed) | `tenant_id`; asset/driver links as applicable | Compliance, Risk and Governance steward; unique IDs, timestamps, valid status |
| Audit | Supporting / reference | `audit_id` (proposed) | `tenant_id`; asset/driver links as applicable | Compliance, Risk and Governance steward; unique IDs, timestamps, valid status |
| Insurance Policy | Supporting / reference | `insurance_policy_id` (proposed) | `tenant_id`; asset/driver links as applicable | Compliance, Risk and Governance steward; unique IDs, timestamps, valid status |
| Insurance Claim | Supporting / reference | `insurance_claim_id` (proposed) | `tenant_id`; asset/driver links as applicable | Compliance, Risk and Governance steward; unique IDs, timestamps, valid status |
| Fleet Policy | Supporting / reference | `fleet_policy_id` (proposed) | `tenant_id`; asset/driver links as applicable | Compliance, Risk and Governance steward; unique IDs, timestamps, valid status |

**Input data:** Applicable obligations, incidents and operational evidence. **Output data:** Compliance finding, audit evidence and remediation. **Quality rules:** non-null identifiers, valid effective periods, deduplicated external references, traceable changes. **Privacy:** minimize driver/location/financial personal data and apply role-based retention. **ERD:** validate PK/FK, cardinalities, ownership and schema names against FleetSphere logical model before DDL.

## 7. Application, technology and integration architecture

| Layer | Proposed component | Responsibility / interface | Nonfunctional consideration |
|---|---|---|---|
| Experience | React / responsive web and mobile | Fleet Regulatory Compliance Management dashboard, forms, task queue | Accessibility, localization, offline where needed |
| Domain API | Node.js / NestJS `compliance_risk_and_governance` module | Validate commands, query records, publish events | Tenant-aware authorization, rate limiting |
| Operational data | PostgreSQL | Compliance Obligation and related transactional records | Tenant RLS or dedicated database; auditing |
| Integration | REST/webhooks/event bus | Connect upstream and downstream streams | Schema registry, retry, idempotency |
| Analytics | BI / governed data product | KPI and exception reporting | Data lineage, freshness, access controls |
| Security | OIDC, RBAC/ABAC, encryption | User, service and tenant trust | Least privilege, audit, secrets management |

**Deployment choice:** Shared pool with RLS for smaller tenants; database-per-tenant or dedicated stack for enterprise requirements. **Targets:** latency, RTO/RPO, availability, retention and cost to be set by tenant SLA.

## 8. Regulatory, legal, security and risk requirements

| Requirement / reference | Applicability | Control / evidence | Status |
|---|---|---|---|
| ISO 37301; ISO 31000; ISO 27001; local laws as applicable | Candidate reference standards, subject to scope and licensing | Requirements traceability, operational evidence and review | To validate |
| BC / Canadian privacy, transportation and occupational safety laws | Assess by tenant location, vehicle type and processing purpose | Legal applicability assessment; privacy impact assessment | Not assessed |
| Security and tenant segregation | All deployments | Tenant-scoped authorization, encryption, immutable audit trail | Design required |
| Record retention and incident response | Contract / jurisdiction dependent | Retention schedule, incident logs and recovery test | To define |

**Risks:** incorrect data, unauthorized access, inaccurate alerts, service interruption, unsafe automation, integration failure and missing regulatory evidence. **Owner:** Compliance / Legal to determine applicable obligations; this is not legal advice.

## 9. KPIs, value realization and economics

| KPI | Definition / calculation | Baseline | Target | Source | Owner |
|---|---|---|---|---|---|
| Process cycle time | Median elapsed time from accepted request to closed outcome | Measure in pilot | Set after baseline | Workflow timestamps | Compliance Manager |
| First-pass completion | Cases completed without rework / total cases | Measure | Set after baseline | Workflow history | Process owner |
| Exception rate | Exceptions / completed cases | Measure | Set after baseline | Event and incident logs | Domain owner |
| Data quality | Valid mandatory fields / assessed records | Measure | Set after baseline | Data quality checks | Data steward |

**Value hypothesis:** Reduced manual work and delays; improved fleet regulatory compliance management traceability. **TCO:** software, integration, training, support and data costs. No invented ROI or vendor prices.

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
| Motive | Fleet Regulatory Compliance Management and adjacent governance workflows | Established product ecosystem, integrations or specialized UX (verify) | Official product documentation, demo, plan/region and date | Unverified |
| Samsara | Fleet Regulatory Compliance Management and adjacent governance workflows | Established product ecosystem, integrations or specialized UX (verify) | Official product documentation, demo, plan/region and date | Unverified |
| Teletrac Navman | Fleet Regulatory Compliance Management and adjacent governance workflows | Established product ecosystem, integrations or specialized UX (verify) | Official product documentation, demo, plan/region and date | Unverified |

**FleetSphere differentiation hypothesis:** More explicit cross-domain value-stream mapping, configurable multi-tenant packaging and enterprise architecture traceability. **Current vs target:** Concept/prototype vs proposed product; no production feature parity claim. **Decision criteria:** workflow depth, API openness, security, total cost, deployment, regional fit, implementation effort and support.

## 12. AI and automation opportunities

| Use case | Input data | Method | Human oversight | Success test | Risk |
|---|---|---|---|---|---|
| Obligation change detection and evidence summarization | Compliance Obligation; historical events; approved reference data | Rules, forecasting or optimization model as appropriate | Domain owner approves consequential action | Compare against manual baseline on holdout cases | Data drift, false positives, privacy |
| Natural-language workflow assistant | Authorized task and policy records | Retrieval-augmented generation | User reviews output before execution | Citation accuracy and task success rate | Hallucination and cross-tenant leakage |

**AI controls:** Data minimization, tenant-scoped retrieval, evaluation dataset, audit logs, explainability, drift monitoring, fallback and human approval. Do not autonomously score employees or make disciplinary decisions.

## 13. Requirements, backlog and delivery roadmap

| ID | Requirement | Acceptance criteria | Priority | Phase |
|---|---|---|---|---|
| REQ-065-01 | Create and manage fleet regulatory compliance management records | Authorized tenant user can create, view, update and audit records | Must | MVP candidate |
| REQ-065-02 | Exchange events with connected streams | Valid schema, deduplication, retry and tenant boundary tests pass | Must | Integration |
| REQ-065-03 | Provide role-based dashboards and KPIs | KPI definitions and permissions approved by owner | Should | Analytics |
| REQ-065-04 | Evaluate obligation change detection and evidence summarization | Pilot meets documented baseline and safety acceptance criteria | Could | AI pilot |

**Delivery sequence:** Discover → Validate process and data → Implement CRUD/workflow → Integrate → Test controls → Pilot → Measure benefits. **Definition of done:** business owner signoff, security review, accessibility test, integration tests and operational support readiness.

## 14. Architecture decisions and traceability

| ADR | Proposed decision | Rationale | Status |
|---|---|---|---|
| ADR-065-01 | Canonical tenant-scoped IDs and event contracts | Prevent cross-domain duplication and cross-tenant leakage | Proposed |
| ADR-065-02 | Domain-owned data, published integration contracts | Reduce coupling between fleet modules | Proposed |

**Traceability:** Business outcome → VS-065 → stages S1–S4 → CAP-065 → BP-065 → Compliance Obligation → API/event → control → KPI → acceptance test.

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

**Review owner:** Compliance Manager (proposed) · **Approval:** Pending · **Next review:** TBD.
