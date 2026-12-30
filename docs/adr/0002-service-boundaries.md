# ADR-0002 — Domain services, inventory ownership and orchestrated checkout

- **Status:** Proposed for review
- **Date:** 2026-12-30
- **Related requirements:** FR-001–003, FR-010–037, FR-040–052, FR-060–081, FR-090–132, NFR-005, NFR-007, NFR-010–015, NFR-020, SEC-001–013, SEC-017, SEC-023–024, SEC-027, SEC-031, ABU-01–12 (valid IDs enumerated in [ownership index](../design/requirement-ownership.csv)).

## Context

The MVP is a single retailer with one stock pool. A last-unit reservation, stock-count correction, reservation expiry and order allocation must obey the same invariant, even with independent service replicas. At festival peak, catalog reads are about 300/s and order throughput is under 1/s. We need independent scaling, clear authorization and recoverable state, within the production budget and learning scope.

## Decision

Use five business services: Catalog, Orders, Payments, Identity and Notifications, with a separate mock payment provider test double and an OIDC provider. Each owns its database, schema, credentials and state transitions; no cross-database writes or reads. Catalog owns product and inventory, including the physical/reserved/allocated/held/available invariant, in one transactional module. Orders owns checkout orchestration, immutable order/price snapshots, linked-group winning decision, support cases/verification, and shipment/cancellation transitions. Payments owns money operations, independent provider reconciliation and authenticated callbacks. Identity owns profile and active entitlement data and integrates with the selected OIDC provider. Notifications owns delivery status and retries only.

Use synchronous commands for immediate business decisions, transactional outbox/inbox events for durable asynchronous work. Do not confirm an order until payment succeeded, all stock is secured, exact order/payment data is durably recorded, and independent recovery evidence is durable outside the primary region. Define protocol, event schema and failure-state handling before coding. A timeout remains unknown; retries use the original durable operation identity. Audit is append-only to business staff in owning domains with a restricted collector, rather than a new wide-privilege business service.

The detailed decision and data model are in [service-boundaries.md](../design/service-boundaries.md). This ADR does not choose an OIDC vendor, additional paid infrastructure, DR strategy or change any refund deadline.

## Alternatives considered

| Alternative | Decision and trade-off |
|---|---|
| Put reservations in Orders but physical stock in Catalog | Reject. Two writers would need a distributed invariant across databases for FR-034 and FR-101; read-then-write can admit impossible stock. |
| Put the entire inventory domain in Orders | Technically possible with one writer, but couples browsing/catalog changes to customer order lifecycle and increases Orders' scope and access. |
| Separate Inventory service from Catalog | Technically coherent if both reservations and stock adjustments move with it, and valuable for multi-warehouse/team needs. Defer: adds a deployable, database, failure/latency surface and operational effort not justified by current single-stock-pool scope. |
| Four services with identity code in Orders | Reject for role/profile lifecycle and isolation. Separate Identity makes authz and staff revocation explicit across domains; it adds one small service and operational cost to evaluate in the platform design. |
| Shared writable DB or cross-schema joins | Reject. Couples service deployments, violates ownership/least privilege SEC-023 and makes recovery and security harder. Sharing a physical DB host with isolated logical DBs and roles is distinct and may lower cost; assess resource contention and blast radius. |
| Choreography-only order lifecycle | Reject for core checkout: explicit Orders coordinator gives the linked-group decision, expiry, cancellation/shipment and reconciliation a clear owner. Async events remain useful for downstream notifications and reporting. |

## Consequences and risks

- Catalog stock commands must be transactional, fenced and idempotent. Checkout may refuse on Catalog outage; cached stock is only a display hint.
- Cross-service saga creates temporary in-progress states and compensation; durable decision and crash-recovery protocol must be designed in increments 2–3. An ordinary asynchronous replica alone cannot meet NFR-005. Do not claim RTO, RPO or latency targets from this ADR.
- Identity service adds a deployable and DB; product role controls stay in service. Validate provider against logout invalidation, exact reset TTL, throttling, MFA and revocation requirements before approval.
- Local and AWS topology/cost may share physical DB infrastructure with strict logical isolation, subject to costed comparison and availability drills. No AWS deployment or budget change authorized.
- Revisit dedicated inventory only on measurable operational need; extract the complete inventory module and data ownership together, never introduce dual writers.

## Evidence to collect

Integration tests of 50 concurrent last-unit requests, atomic multi-item reservation, reservation/adjustment race, expiration/confirmation, 100 repeated linked-order races, shipment versus cancellation, duplicate provider events, unknown payment polling and staff authorization. Security test that each service is refused another DB. DR drill compares every acknowledged order from an external client log. Detailed evidence plan will trace every requirement. No application tests have run in Phase 1 increment 1.
