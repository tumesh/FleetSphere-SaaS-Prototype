# VS-093 | Fleet Total Cost of Ownership Management

> **FleetSphere architecture working draft** · **Group:** Financial and Commercial Fleet Management · **Status:** Proposed / not vendor-verified.  
> **Classification:** Candidate value stream or supporting capability. Formal end-to-end value stream boundaries require business validation.  
> **Source:** FleetSphere 100-item catalogue and reusable template. All content is a domain-informed design hypothesis, not a claim about a deployed system.

## 0. Record control

| Field | Value |
|---|---|
| ID / Version | VS-093 / v0.1 |
| Name | Fleet Total Cost of Ownership Management |
| Group | Financial and Commercial Fleet Management |
| Owner | Proposed: Fleet Finance Manager |
| Data steward | Proposed: Procurement Analyst |
| Lifecycle | Draft; validation required |
| Applicability | Commercial, municipal and utility fleet operators; jurisdiction dependent |
| Architecture references | ArchiMate 3.2, BPMN 2.0, FleetSphere logical ERD |
| Evidence maturity | Industry-informed hypothesis; review with fleet SMEs |

## 1. Executive definition and value proposition

- **Business need:** Provide a controlled, traceable process for **fleet total cost of ownership management** across fleet operations.
- **Trigger:** Operational costs, asset records and supplier invoices becomes available or an exception requires action.
- **Value proposition:** Improve fleet service continuity, cost transparency, safety and auditability through fleet total cost of ownership management.
- **Customer / beneficiaries:** Finance; Business Units; Suppliers; Executive Sponsor.
- **Entry criteria:** Valid tenant context, authorized user, available upstream information, and applicable policy.
- **Exit criteria:** Reconciled expense, allocated chargeback and investment case; outcome recorded and downstream consumers notified.
- **Scope:** FleetSphere workflows, data, decisions, reporting and handoffs for this capability; exclude external legal determinations and unintegrated third-party execution.
- **Strategic alignment:** Availability, safety, efficiency, sustainability and total cost of ownership.

### Value stream stages

| Stage | Business process activity | Input | Output | Responsible role | Exit / control |
|---|---|---|---|---|---|
| S1 Initiate | Receive and validate request / event | Operational costs, asset records and supplier invoices | Validated case | Fleet Finance Manager | Authorization and completeness |
| S2 Assess | Assess context, risk and resources | Validated case | Assessment | Procurement Analyst | Policy and data-quality check |
| S3 Execute | reconcile | Approved assessment | Activity record | Fleet Finance Manager | Exception handling |
| S4 Verify | Review evidence and close | Activity record | Reconciled expense, allocated chargeback and investment case | Business owner | Audit trail and downstream notification |

## 2. Connected value streams: inputs, outputs and dependencies

**Input:** Operational costs, asset records and supplier invoices. **Output:** Reconciled expense, allocated chargeback and investment case. Connections below are proposed directional dependencies; validate contracts and actual event direction during integration design.

| Interface ID | Direction | Connected value stream | Exchanged business object | Mechanism | Frequency | Accountable role | Failure handling | Status |
|---|---|---|---|---|---|---|---|---|
| IF-093-092 | Inbound | [Fleet Data Platform Management](../../09_Connected_Fleet_and_Digital_Integration/VS-092_Fleet_Data_Platform_Management/VS-092_Fleet_Data_Platform_Management.md) (VS-092) | Approved Fleet Data Platform Management result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-093-091 | Inbound | [Fleet Automation Management](../../09_Connected_Fleet_and_Digital_Integration/VS-091_Fleet_Automation_Management/VS-091_Fleet_Automation_Management.md) (VS-091) | Approved Fleet Automation Management result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-093-090 | Inbound | [Fleet Event Monitoring](../../09_Connected_Fleet_and_Digital_Integration/VS-090_Fleet_Event_Monitoring/VS-090_Fleet_Event_Monitoring.md) (VS-090) | Approved Fleet Event Monitoring result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-093-089 | Inbound | [Fleet Digital Twin Management](../../09_Connected_Fleet_and_Digital_Integration/VS-089_Fleet_Digital_Twin_Management/VS-089_Fleet_Digital_Twin_Management.md) (VS-089) | Approved Fleet Digital Twin Management result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-093-088 | Inbound | [Fleet API Management](../../09_Connected_Fleet_and_Digital_Integration/VS-088_Fleet_API_Management/VS-088_Fleet_API_Management.md) (VS-088) | Approved Fleet API Management result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-093-087 | Inbound | [Fleet Data Integration](../../09_Connected_Fleet_and_Digital_Integration/VS-087_Fleet_Data_Integration/VS-087_Fleet_Data_Integration.md) (VS-087) | Approved Fleet Data Integration result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-093-086 | Inbound | [IoT Device Management](../../09_Connected_Fleet_and_Digital_Integration/VS-086_IoT_Device_Management/VS-086_IoT_Device_Management.md) (VS-086) | Approved IoT Device Management result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-093-085 | Inbound | [Vehicle Telematics Management](../../09_Connected_Fleet_and_Digital_Integration/VS-085_Vehicle_Telematics_Management/VS-085_Vehicle_Telematics_Management.md) (VS-085) | Approved Vehicle Telematics Management result | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-093-094 | Outbound | [Fleet Leasing Management](../../10_Financial_and_Commercial_Fleet_Management/VS-094_Fleet_Leasing_Management/VS-094_Fleet_Leasing_Management.md) (VS-094) | Fleet Total Cost of Ownership Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-093-095 | Outbound | [Fleet Contract Management](../../10_Financial_and_Commercial_Fleet_Management/VS-095_Fleet_Contract_Management/VS-095_Fleet_Contract_Management.md) (VS-095) | Fleet Total Cost of Ownership Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-093-096 | Outbound | [Fleet Vendor Management](../../10_Financial_and_Commercial_Fleet_Management/VS-096_Fleet_Vendor_Management/VS-096_Fleet_Vendor_Management.md) (VS-096) | Fleet Total Cost of Ownership Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-093-097 | Outbound | [Fleet Expense Management](../../10_Financial_and_Commercial_Fleet_Management/VS-097_Fleet_Expense_Management/VS-097_Fleet_Expense_Management.md) (VS-097) | Fleet Total Cost of Ownership Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-093-098 | Outbound | [Fleet Chargeback Management](../../10_Financial_and_Commercial_Fleet_Management/VS-098_Fleet_Chargeback_Management/VS-098_Fleet_Chargeback_Management.md) (VS-098) | Fleet Total Cost of Ownership Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-093-099 | Outbound | [Fleet Financial Reporting](../../10_Financial_and_Commercial_Fleet_Management/VS-099_Fleet_Financial_Reporting/VS-099_Fleet_Financial_Reporting.md) (VS-099) | Fleet Total Cost of Ownership Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-093-100 | Outbound | [Fleet Investment Optimization](../../10_Financial_and_Commercial_Fleet_Management/VS-100_Fleet_Investment_Optimization/VS-100_Fleet_Investment_Optimization.md) (VS-100) | Fleet Total Cost of Ownership Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |
| IF-093-004 | Outbound | [Fleet Investment Planning](../../01_Fleet_Strategy_and_Planning/VS-004_Fleet_Investment_Planning/VS-004_Fleet_Investment_Planning.md) (VS-004) | Fleet Total Cost of Ownership Management status and evidence | Event/API or controlled handoff | On state change | Fleet domain owner | Validate payload, retry, audit | Proposed |

**Cross-domain handoffs:** Use stable `tenant_id`, `asset_id`/`vehicle_id`, event ID and timestamp where applicable. Require schema versioning, idempotency keys, trace IDs, reconciliation, replay and access checks. No cross-tenant event delivery.

## 3. Business capabilities and service catalogue

| Capability ID | Capability | Level | Business service | Current maturity | Target maturity | Application module | Gap |
|---|---|---|---|---|---|---|---|
| CAP-093 | Fleet Total Cost of Ownership Management | L2 candidate | Fleet Total Cost of Ownership Management service | Assess | Define after discovery | FleetSphere / Financial and Commercial Fleet Management | Validate workflow completeness and integrations |
| CAP-093-INT | Finance data exchange | L3 enabling | Inbound/outbound event and API service | Assess | Define | Integration layer | Standardize contracts |

## 4. Business processes and operational workflows

**Proposed BPMN process:** Capture; validate; reconcile; allocate; analyze; report.

| Process ID | Process | Trigger | Role | Input | Output | Exception / escalation | Automation candidate |
|---|---|---|---|---|---|---|---|
| BP-093-01 | Initiate and validate fleet total cost of ownership management | Operational costs, asset records and supplier invoices | Fleet Finance Manager | Upstream record | Accepted request | Missing/invalid data → owner | Validation rules |
| BP-093-02 | Execute and approve | Accepted request | Procurement Analyst | Approved plan | Reconciled expense, allocated chargeback and investment case | Capacity/policy exception → supervisor | Workflow engine |
| BP-093-03 | Publish and reconcile | Completed record | Data steward | Reconciled expense, allocated chargeback and investment case | Downstream event / report | Delivery failure → retry/dead-letter | Event notification |

**Business rules:** Tenant access, valid asset/driver identifiers, effective dates, segregation of duties, evidence retention, and approval thresholds configured by tenant. **BPMN model:** To be drawn and approved.

## 5. Stakeholders, roles and accountability

| Stakeholder / role | RACI | Responsibility / decision right | Engagement |
|---|---|---|---|
| Fleet Finance Manager | A | Own outcome, service policy and approvals | Operational review |
| Procurement Analyst | R | Execute and validate workflow | Daily / event-driven |
| Finance | C | Provide operational input and review impact | As required |
| FleetSphere Platform Administrator | R (technical) | Access, integrations, monitoring, tenant configuration | Continuous |
| Compliance / Security Officer | C | Review controls, privacy and audit evidence | At design and change |

**Other stakeholder groups:** Finance; Business Units; Suppliers; Executive Sponsor. **Change impacts:** training, mobile/offline access, accessibility, exception management and data stewardship.

## 6. Information, data and logical ERD mapping

**Relevant candidate entities:** Fleet Expense; Cost Center; Cost Allocation; Lease; Lease Payment; Supplier; Fleet Contract; Supplier Invoice; Chargeback; TCO Model; Investment Evaluation; Tenant; UserAccount; OrgUnit; Location; AuditEntry.

| Entity | Role in this stream | Logical key | Related entity / FK | Ownership / data quality |
|---|---|---|---|---|
| Fleet Expense | Primary record | `fleet_expense_id` (proposed) | `tenant_id`; asset/driver links as applicable | Financial and Commercial Fleet Management steward; unique IDs, timestamps, valid status |
| Cost Center | Supporting / reference | `cost_center_id` (proposed) | `tenant_id`; asset/driver links as applicable | Financial and Commercial Fleet Management steward; unique IDs, timestamps, valid status |
| Cost Allocation | Supporting / reference | `cost_allocation_id` (proposed) | `tenant_id`; asset/driver links as applicable | Financial and Commercial Fleet Management steward; unique IDs, timestamps, valid status |
| Lease | Supporting / reference | `lease_id` (proposed) | `tenant_id`; asset/driver links as applicable | Financial and Commercial Fleet Management steward; unique IDs, timestamps, valid status |
| Lease Payment | Supporting / reference | `lease_payment_id` (proposed) | `tenant_id`; asset/driver links as applicable | Financial and Commercial Fleet Management steward; unique IDs, timestamps, valid status |
| Supplier | Supporting / reference | `supplier_id` (proposed) | `tenant_id`; asset/driver links as applicable | Financial and Commercial Fleet Management steward; unique IDs, timestamps, valid status |
| Fleet Contract | Supporting / reference | `fleet_contract_id` (proposed) | `tenant_id`; asset/driver links as applicable | Financial and Commercial Fleet Management steward; unique IDs, timestamps, valid status |
| Supplier Invoice | Supporting / reference | `supplier_invoice_id` (proposed) | `tenant_id`; asset/driver links as applicable | Financial and Commercial Fleet Management steward; unique IDs, timestamps, valid status |
| Chargeback | Supporting / reference | `chargeback_id` (proposed) | `tenant_id`; asset/driver links as applicable | Financial and Commercial Fleet Management steward; unique IDs, timestamps, valid status |
| TCO Model | Supporting / reference | `t_c_o_model_id` (proposed) | `tenant_id`; asset/driver links as applicable | Financial and Commercial Fleet Management steward; unique IDs, timestamps, valid status |
| Investment Evaluation | Supporting / reference | `investment_evaluation_id` (proposed) | `tenant_id`; asset/driver links as applicable | Financial and Commercial Fleet Management steward; unique IDs, timestamps, valid status |

**Input data:** Operational costs, asset records and supplier invoices. **Output data:** Reconciled expense, allocated chargeback and investment case. **Quality rules:** non-null identifiers, valid effective periods, deduplicated external references, traceable changes. **Privacy:** minimize driver/location/financial personal data and apply role-based retention. **ERD:** validate PK/FK, cardinalities, ownership and schema names against FleetSphere logical model before DDL.

## 7. Application, technology and integration architecture

| Layer | Proposed component | Responsibility / interface | Nonfunctional consideration |
|---|---|---|---|
| Experience | React / responsive web and mobile | Fleet Total Cost of Ownership Management dashboard, forms, task queue | Accessibility, localization, offline where needed |
| Domain API | Node.js / NestJS `financial_and_commercial_fleet_management` module | Validate commands, query records, publish events | Tenant-aware authorization, rate limiting |
| Operational data | PostgreSQL | Fleet Expense and related transactional records | Tenant RLS or dedicated database; auditing |
| Integration | REST/webhooks/event bus | Connect upstream and downstream streams | Schema registry, retry, idempotency |
| Analytics | BI / governed data product | KPI and exception reporting | Data lineage, freshness, access controls |
| Security | OIDC, RBAC/ABAC, encryption | User, service and tenant trust | Least privilege, audit, secrets management |

**Deployment choice:** Shared pool with RLS for smaller tenants; database-per-tenant or dedicated stack for enterprise requirements. **Targets:** latency, RTO/RPO, availability, retention and cost to be set by tenant SLA.

## 8. Regulatory, legal, security and risk requirements

| Requirement / reference | Applicability | Control / evidence | Status |
|---|---|---|---|
| IFRS/GAAP as applicable; IFRS 16 for leases where applicable; ISO 55001 | Candidate reference standards, subject to scope and licensing | Requirements traceability, operational evidence and review | To validate |
| BC / Canadian privacy, transportation and occupational safety laws | Assess by tenant location, vehicle type and processing purpose | Legal applicability assessment; privacy impact assessment | Not assessed |
| Security and tenant segregation | All deployments | Tenant-scoped authorization, encryption, immutable audit trail | Design required |
| Record retention and incident response | Contract / jurisdiction dependent | Retention schedule, incident logs and recovery test | To define |

**Risks:** incorrect data, unauthorized access, inaccurate alerts, service interruption, unsafe automation, integration failure and missing regulatory evidence. **Owner:** Compliance / Legal to determine applicable obligations; this is not legal advice.

## 9. KPIs, value realization and economics

| KPI | Definition / calculation | Baseline | Target | Source | Owner |
|---|---|---|---|---|---|
| Process cycle time | Median elapsed time from accepted request to closed outcome | Measure in pilot | Set after baseline | Workflow timestamps | Fleet Finance Manager |
| First-pass completion | Cases completed without rework / total cases | Measure | Set after baseline | Workflow history | Process owner |
| Exception rate | Exceptions / completed cases | Measure | Set after baseline | Event and incident logs | Domain owner |
| Data quality | Valid mandatory fields / assessed records | Measure | Set after baseline | Data quality checks | Data steward |

**Value hypothesis:** Reduced manual work and delays; improved fleet total cost of ownership management traceability. **TCO:** software, integration, training, support and data costs. No invented ROI or vendor prices.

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
| Fleetio | Fleet Total Cost of Ownership Management and adjacent finance workflows | Established product ecosystem, integrations or specialized UX (verify) | Official product documentation, demo, plan/region and date | Unverified |
| Motive | Fleet Total Cost of Ownership Management and adjacent finance workflows | Established product ecosystem, integrations or specialized UX (verify) | Official product documentation, demo, plan/region and date | Unverified |
| Verizon Connect | Fleet Total Cost of Ownership Management and adjacent finance workflows | Established product ecosystem, integrations or specialized UX (verify) | Official product documentation, demo, plan/region and date | Unverified |

**FleetSphere differentiation hypothesis:** More explicit cross-domain value-stream mapping, configurable multi-tenant packaging and enterprise architecture traceability. **Current vs target:** Concept/prototype vs proposed product; no production feature parity claim. **Decision criteria:** workflow depth, API openness, security, total cost, deployment, regional fit, implementation effort and support.

## 12. AI and automation opportunities

| Use case | Input data | Method | Human oversight | Success test | Risk |
|---|---|---|---|---|---|
| Cost anomaly detection and tco optimization | Fleet Expense; historical events; approved reference data | Rules, forecasting or optimization model as appropriate | Domain owner approves consequential action | Compare against manual baseline on holdout cases | Data drift, false positives, privacy |
| Natural-language workflow assistant | Authorized task and policy records | Retrieval-augmented generation | User reviews output before execution | Citation accuracy and task success rate | Hallucination and cross-tenant leakage |

**AI controls:** Data minimization, tenant-scoped retrieval, evaluation dataset, audit logs, explainability, drift monitoring, fallback and human approval. Do not autonomously score employees or make disciplinary decisions.

## 13. Requirements, backlog and delivery roadmap

| ID | Requirement | Acceptance criteria | Priority | Phase |
|---|---|---|---|---|
| REQ-093-01 | Create and manage fleet total cost of ownership management records | Authorized tenant user can create, view, update and audit records | Must | MVP candidate |
| REQ-093-02 | Exchange events with connected streams | Valid schema, deduplication, retry and tenant boundary tests pass | Must | Integration |
| REQ-093-03 | Provide role-based dashboards and KPIs | KPI definitions and permissions approved by owner | Should | Analytics |
| REQ-093-04 | Evaluate cost anomaly detection and TCO optimization | Pilot meets documented baseline and safety acceptance criteria | Could | AI pilot |

**Delivery sequence:** Discover → Validate process and data → Implement CRUD/workflow → Integrate → Test controls → Pilot → Measure benefits. **Definition of done:** business owner signoff, security review, accessibility test, integration tests and operational support readiness.

## 14. Architecture decisions and traceability

| ADR | Proposed decision | Rationale | Status |
|---|---|---|---|
| ADR-093-01 | Canonical tenant-scoped IDs and event contracts | Prevent cross-domain duplication and cross-tenant leakage | Proposed |
| ADR-093-02 | Domain-owned data, published integration contracts | Reduce coupling between fleet modules | Proposed |

**Traceability:** Business outcome → VS-093 → stages S1–S4 → CAP-093 → BP-093 → Fleet Expense → API/event → control → KPI → acceptance test.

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

**Review owner:** Fleet Finance Manager (proposed) · **Approval:** Pending · **Next review:** TBD.
