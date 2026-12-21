# FleetSphere Value Stream Architecture Repository

**100 populated value stream/capability Markdown documents** in **10 domain folders**. Each item has its own folder and a Markdown file named after the value stream. The original reusable template is in `_TEMPLATES/`.

## Navigation

- **Fleet Strategy and Planning**: 8 documents, VS-001 to VS-008
- **Fleet Acquisition and Asset Lifecycle**: 10 documents, VS-009 to VS-018
- **Fleet Operations and Dispatch**: 12 documents, VS-019 to VS-030
- **Fleet Maintenance and Reliability**: 12 documents, VS-031 to VS-042
- **Driver Management and Safety**: 12 documents, VS-043 to VS-054
- **Fuel, Energy and Sustainability**: 10 documents, VS-055 to VS-064
- **Compliance, Risk and Governance**: 10 documents, VS-065 to VS-074
- **Fleet Intelligence and Analytics**: 10 documents, VS-075 to VS-084
- **Connected Fleet and Digital Integration**: 8 documents, VS-085 to VS-092
- **Financial and Commercial Fleet Management**: 8 documents, VS-093 to VS-100

## Cross-reference files

- `Value_Stream_Index.csv`: IDs, names, document paths, primary entity, roles and candidate standards.
- `Value_Stream_Connections.csv`: directed producer-to-consumer relationships. Each is a **proposed** dependency, not a validated production integration.
- Every document links to relevant inbound and outbound value streams.

## Evidence and standards policy

This is an **industry-informed design baseline**, not an audit-certified implementation. Standards such as ArchiMate 3.2, BPMN 2.0, ISO 55001, ISO 39001, ISO 27001, ISO 14001, ISO 37301, ISO 31000 and GHG Protocol are **candidate references**. Their applicability, version, scope and licensing must be verified by architecture, legal, safety and compliance owners. Competitor references are research candidates, not confirmed capability comparisons. All AI ideas and market gaps are hypotheses to validate.

## How to use

1. Select a VS from the index.
2. Validate whether it is truly a value stream or supporting capability.
3. Review and correct the upstream/downstream links with SMEs.
4. Refine BPMN processes, data contracts, entity relationships, RACI, regulations, KPIs and market evidence.
5. Mark approved content with owner, date, sources and version; then publish to ArchiVerse.
