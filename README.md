# FleetSphere: multi-tenant fleet SaaS frontend prototype

Open `index.html` in a modern browser, then navigate between the four pages. No installation required.

## Pages
- `index.html`: public product and pricing site
- `portal.html`: tenant subscription and user management demo
- `fleet.html`: fleet operations, maintenance and 100-entry catalogue
- `admin.html`: provider administration demo

## Important limitations
This is a **frontend prototype**, not a production SaaS service. Browser localStorage holds demo data and is shared between pages on the same origin. It does not enforce tenant isolation, authentication, RBAC, billing, real-time GPS or API integrations. Buttons update only local demo state. Company details and prices are intentionally not invented. The 100 items are a catalogue; only sample fleet and maintenance workflows are interactive.

## Production architecture proposal
React/TypeScript UI applications; NestJS API gateway and domain modules; PostgreSQL with enforced tenant isolation and RLS or database-per-tenant; Entra External ID/OIDC; event streaming for telemetry; billing provider integration; audit logging, encryption, monitoring, CI/CD and automated tests. Enforce authorization and entitlements server-side.
