# ShopLite — service boundaries and data ownership

**Status:** Proposed design v0.1 · 2026-12-30 · Phase 1 increment 1  
**Baseline:** [FRD v0.4](../frd.md), [PRD v0.3](../prd.md), [BRD v0.2](../brd.md).  
**Decision:** [ADR-0002](../adr/0002-service-boundaries.md). [Requirement ownership index](requirement-ownership.csv).

## 1. Goals and context

One retailer, one stock pool, 500–1,000 products; prepaid mock payments, no external marketplace, courier integration or guest checkout. Catalog browsing is public; checkout requires a verified customer and uses server-validated prices. At festival peak the FRD calls for 300 page views/sec and 3,000 orders/hour (0.833 orders/sec); the catalog is read-heavy, but order/payment consistency matters more than raw throughput. Avoid a service per table, shared write databases, and premature extraction.

```mermaid
flowchart LR
  U[Customer / restricted staff client] --> G[API gateway]
  G --> C[Catalog]
  G --> O[Orders]
  G --> I[Identity]
  G --> P[Payments webhook route]
  U --> IDP[OIDC provider]
  I --> IDP
  O -->|reserve or allocate| C
  O -->|authorize payment or refund| P
  O -->|profile / current entitlement| I
  P -->|mock charge / query / refund| M[Independent mock provider]
  M -->|signed callback| P
  C --> B[SNS and SQS]
  O --> B
  P --> B
  I --> B
  B --> O
  B --> P
  B --> N[Notifications]
  N -->|resolve registered email under narrow scope| I
  N --> E[Email adapter]
  C --> CD[(Catalog DB)]
  O --> OD[(Orders DB)]
  P --> PD[(Payments DB)]
  I --> ID[(Identity DB)]
  N --> ND[(Notifications DB)]
  M --> MD[(Mock ledger DB)]
```

OIDC is an external identity provider component (local evaluation and AWS selection later), not a shortcut around authorization. Diagram edges are logical, not blanket network permits; only listed calling identities and endpoint permissions will be enabled. Internal calls do not route through the public gateway. API/event schemas and transport details are increment 2; exact deployment architecture is increment 3.

## 2. Recommended independently deployable business services

| Service | Responsibilities | Owned data (logical schema names, not migration DDL) | Not owned |
|---|---|---|---|
| Catalog (FastAPI) | Public catalog/search, publication and price, inventory reservation/expiry/allocation/release/shipment stock accounting, stock adjustments; administer products | product, product_price_version, stock, reservation, reservation_line, per_customer_reservation_guard, allocation, stock_operation, staff_audit, outbox, inbox | Order lifecycle, customer profile, payment state |
| Orders (FastAPI) | Cart, checkout, delivery eligibility/fee, fixed-price order, linked group winner, state machine, saga, customer order history, support verification/cases, shipment/cancellation, fulfillment metrics | cart, cart_line, checkout_session, order, order_line, order_delivery_snapshot, order_group, confirmation_intent, state_transition, verification_request, support_case, order_payment_projection, mismatch_case, staff_audit, outbox, inbox | Authoritative stock, provider ledger, credentials |
| Payments (FastAPI) | Charge and refund attempts, provider adapter/signature verification, polling unknowns, money reconciliation and amount/destination limits | payment_attempt, provider_event, provider_payment, refund, refund_attempt, payment_mismatch, provider_cursor, reconciliation_daily, staff_audit, outbox, inbox | Order confirmation or stock allocation, business support permissions |
| Identity (FastAPI control plane + OIDC provider) | Identity link, verified profiles, address book (Should), role/entitlement revocation, staff provisioning; provider handles credentials/MFA/token minting; service maintains authoritative current staff roles | identity_subject, profile, address, staff_entitlement, session_revocation, verification policy metadata, staff_audit, outbox, inbox | Orders or refunds, stock; passwords/OTP secrets in general profile DB |
| Notifications (Go) | Template and durable mail work, dedupe, retries, permanently failed delivery visibility; no order mutation | notification_job, delivery_attempt, inbox, outbox | Order/payment records, general customer list or direct DB access |

A separate **test double**, the mock payment provider, owns its own durable synthetic-provider ledger, event log and idempotent charge/refund keys. It is isolated from Payments data and credentials; the provider's ledger intentionally supports a lost response, delayed callback, repeat callback and delayed/failed refund. A mock provider is not a sixth customer-facing domain service. Real card fields and real money must never enter any ShopLite service (SEC-003).

One logical PostgreSQL database and restricted credentials per service plus separate mock ledger; databases may initially share a physical PostgreSQL host/instance to reduce expense, but application roles must not have cross-database access. Each service controls its own migrations and no foreign keys cross databases. An internal opaque UUID is used across services. Only the owner modifies its authoritative facts. Read models and cached copies are non-authoritative.

## 3. Core ownership and consistency rules

### Catalog: one writer for inventory (FR-012, FR-022, FR-032–036, FR-052, FR-060, FR-093, FR-096, FR-100–101, SEC-010–011)

For each product: physical >= reserved + allocated >= 0; held = reserved + allocated; available = physical - held. Counts are nonnegative integers. Reserved quantities represent active reservations; allocated represents committed stock held until shipped or cancelled. Historical sales do not count as held. Both stock adjustment and reservation transactions serialize on the same stock rows; no other service has UPDATE permission.

- Validate all product IDs, quantities (max 5 per product), publication and current price version; take deterministic locks on sorted product IDs, then compare and update in one PostgreSQL transaction. If any line fails, all holds roll back (FR-033). Two reads followed by unconditional subtraction is invalid.
- Serialize one active reservation per customer in a customer-guard row, regardless of HTTP retries or order-service replicas. Apply the original 15-minute expiration using database time; lock and release due reservations idempotently by minute 16, and enforce expiry at admission, not merely via a delayed timer. When payment can legitimately start, issue an authoritative reservation validation/grant bound to the order and attempt, with original expiry; no provider submission may be newly admitted after expiry.
- Return price version and immutable tax-inclusive item amounts in integer paise from Catalog. If current price differs from the customer's accepted quote, refuse and request fresh acceptance, without holding any stock. Orders adds the fixed 6000 paise delivery fee and persists immutable item/total/address snapshots.
- All writes (reserve, expire, allocate, late re-reserve, release, ship, adjust) require a durable idempotency key, input fingerprint and operation record in the same transaction as stock changes. Repeated key/same intent returns recorded result; reuse with different payload is rejected.
- At confirmation convert the reservation into allocation atomically, with no change to physical count; late success needs all items available and a winning linked-order decision from Orders. At cancellation release allocated quantities; at shipment reduce both physical and allocated once. Retain per-order stock operations and reject illegal transitions/duplicate effects.
- Rohan's stock edit is not a direct DB edit: authorized Catalog command, mandatory reason and audit; physical below held is rejected in the same transaction as validation. The display may be cached; write admission never relies on a cache.
- A terminal order outcome and stock transition span service boundaries. The next increment must specify the durable decision/fencing/compensation protocol, including a confirmation in progress at the expiry boundary: an unconfirmed reservation cannot be indefinitely extended, and stock for a durable confirmed decision cannot be released. A temporary cross-service gap is not permission to oversell, expose confirmation early, or miss the expiry rule.

Example 1: 50 checkout requests for 1 available unit; exactly 1 reservation and 49 unavailable responses (FR-034). Example 2: 10 physical, 2 reserved, 2 allocated; 4 held and 6 available. Reject adjustment to 3; accept 4, leaving 0 available (FR-101). A racing adjustment and reservation use the same locks, so a stale held count cannot make physical negative or below held.

### Orders: orchestration and durable decision owner

Orders coordinates checkout; it does not replicate a writable stock balance. Customer identity comes from a verified subject, never a browser-supplied customer ID. Cart persistence can use an opaque guest cart reference linked/merged on login; no stock hold. Validate delivery city and quote acceptance server-side. A new checkout/session or explicit replacement creates its own durable order ID; retries of the same command cannot create new orders. Price and address snapshots preserve the contract after future edits.

Order state follows only the FRD status transition table; internal saga/verification/mismatch states are separate from the customer lifecycle. Checking payment remains visible while result is unknown, including after the reservation expires. Not completed is nonfinal if a later success can still be confirmed. The order group is a transactionally locked aggregate; durable candidate/winner records prevent competing workers from confirming two linked members. A losing candidate can never authorize another confirmation, and all non-winning successful charges become full refunds per FR-065. The workflow must survive crash/replay; definitive winner cannot be overwritten, even if cancelled later. The exact cross-service saga and recovery journal ordering will be specified and tested in increments 2–3.

Confirmation is gated on three facts (FR-050–052): verified success from Payments, stock secured by Catalog, durable order record. Additionally, **before any customer-visible acknowledgment or confirmation email**, durable recovery information sufficient to reconstruct the exact acknowledged order (ID, line items, amount, payment ID and the required order state) must exist outside the primary region and survive corruption/deletion (NFR-005, NFR-008). A background copy after acknowledgment is insufficient; no acknowledgment when this condition cannot be met. Record version/decision ID and encrypted immutable recovery evidence; regional protocol and cost choice are open. Local persistence alone cannot demonstrate NFR-005.

Orders serializes shipment versus cancellation on one authoritative order row and records the required effects in the same transaction as the durable decision (FR-093–096). Complete/replay Catalog release or shipment and Payments refund using idempotent command IDs. A cancel and ship cannot both win. Shipping case grants are system-issued; no arbitrary support search.

### Payments: money truth and independent reconciliation

Payments stores attempts before remote calls; each attempt has a durable business key used unchanged with the provider. Only a definite provider failure allows a new attempt for the same order, and only with a valid original reservation. Concurrent submissions serialize against one open attempt; timeouts/ambiguous outcomes remain unknown, including after local restarts. Query the provider using the same attempt key until known; any provider response/callback is authenticated and persisted before downstream event publication. A duplicate provider event or stale terminal transition must not trigger a second charge, confirmation or refund. Contradictory new money creates a payment mismatch, never silently ignored.

Refund initiation is authorized by Orders business decision (not a staff-entered destination). Payments enforces unique full-refund intent, original method, cumulative cap including in-flight refund commitments, stable provider refund key, and polls uncertain results. Refund started means provider has accepted initiation, not merely a message queued. Refund completed follows provider evidence. FR-061 v0.4 and FR-065 have different clock origins; maintain provider success, discovery, eligibility, refund request and provider acceptance timestamps independently. Owner-approved amendment still awaits merge; no silent clock reset.

Payments compares the independent provider ledger with internal records at least frequently enough to meet FR-120–121's one-hour deadlines. Payments owns transaction/refund discrepancy evidence; Orders owns business resolution, case assignment, escalation and the 24h open/missed outcome. Use stable mismatch IDs, original provider-event time, and original refund-request time when applicable. Failed refunds reopen the same mismatch and preserve deadlines, not a fresh cycle (FR-124). Payments builds provider-matched daily reconciliation totals; Orders builds deduplicated session and delivered-order reports, combining Payment aggregates via contract. Reporting never drives truth.

### Identity, authorization, privacy and support

OIDC provider handles credential/second factor lifecycle; Identity owns customer profile, verified email state, staff entitlement and current session-authz version. Do not assume provider features alone meet FR-001–003, FR-111 or SEC-005–006; provider evaluation and test evidence are required. Every protected ingress validates issuer, audience, signature and expiry, then checks subject, active session/role freshness (staff access changes effect within 5 minutes, including existing sessions). Logout invalidates the session even if JWT lifetime remains; role operations fail closed if current authority cannot be checked within bounds. No administrator self-grant; below two enabled production admins is an alert, not a reason to block urgent revocation. One authorized role per staff account. No default staff access to customer data.

Orders owns request-scoped support verification and system-created case assignment, and must retrieve the customer's *registered* email via narrow Identity permissions. On a verified request Asha enters the code on ShopLite (10m, single use, 5 attempts; no support visibility). Notification worker receives only scoped delivery instruction; encrypt OTP payload at rest, avoid logs and purge it when no longer needed. Store verifier as a keyed hash, compare securely, enforce atomic limits and consume once. Support can only see the matching verified order or assigned, open system case, never a colleague's case or arbitrary order. Shipping projection includes the permitted address, phone, items and name; reconciliation projection includes order ID and amounts/transaction details only (FR-090–097, SEC-007–008). Catalog manager can mutate products/stock and never see customer orders; admin can manage staff but cannot view orders or refund.

Audit is a cross-cutting data requirement, not an extra broad-privilege service. Each domain appends immutable-to-staff audit events with actor ID, action, resource ID, case/request ID, outcome and timestamp; a change and its audit commit together, a read or denial writes before response. The app has INSERT-only audit permissions (separate migration/backup role); no staff API for editing/deleting; read access restricted to an authorized operational audit role, not ordinary business staff. Aggregate copies using an outbox and narrow collector identity, with separate append-only retention controlled by platform policy. Redact secrets, personal data, codes, raw payloads and addresses. Data policy SEC-017 is an owner/privacy decision, not assumed by this design.

### Notifications and asynchronous reliability

Notifications subscribes to order confirmed/cancelled, refund started/completed and scoped mail instructions. It writes inbox/delivery work transactionally, uses event and semantic keys to avoid duplicate mail effects where the adapter supports it, hands mail to provider within 5 minutes under healthy conditions, retries on failure and exposes permanent failure to permitted staff without broad order access. Failure never changes order/payment outcome (FR-080–081, NFR-007). Email provider's possible ambiguous response is tracked separately; do not treat exactly-once delivery as guaranteed.

Publish important events via transactional outbox; acknowledge queue messages only after durable inbox+state transition. SNS/SQS standard delivery can be repeated and reordered, so consumers dedupe, enforce state/version guards and fetch authoritative facts if needed. Use durable retry schedules, dead-letter queue, alarming and safe redrive. Never send an end-user token in a background message (SEC-027); authenticate workload identity and restrict topics/queues, service endpoints and database access. Event payloads carry opaque IDs and minimal data, not free-form PII. Service contracts and specific event names/schema follow in increment 2.

## 4. Operational and MVP implications

- Catalog needs scalable read path (cache only public non-authoritative projections). Order/Payment service workers scale with traffic and queue age; horizontal scaling cannot replace a transactional invariant. Identity can be shared across customer/staff surfaces while business authorization remains in owning service.
- Browsing remains functional if email or mock payment provider is down (NFR-007). Checkout fails safely; unknown is not decline, and email retries do not block confirmation. Domain stores are separate security/failure boundaries even if the early local installation shares a physical database host.
- Slice 1: accounts, catalog, seeded products, core checkout/payment, order history, stable keys and baseline security/confirmation durability. Slice 2: full cart, retries, late/linked flows, notifications, automatic reconciliation (some infrastructure built earlier to protect slice 1). Slice 3: support, shipping/cancellation/refund, catalog management, staff administration, audit and manual reconciliation. Should features follow the Must slices, Could features are out of current implementation.
- A single Inventory module is cohesive with Catalog in the MVP; separate Inventory service could reuse this internal boundary later. Do not split merely because checkout is a different user journey. The decision reduces an extra network call, independent database and ownership complexity while preserving modularity. Reconsider if separate inventory locations, independent teams, substantial write contention, or divergent stock scaling emerge.
- API gateway routes, authentication, request limits and correlation IDs are edge controls; no business lifecycle or database access. TLS between workloads, least privilege workload identities, default-deny network and encryption at rest apply to all ownership edges (SEC-004, SEC-023–027, SEC-031). Secrets, scan/sign, GitOps, progressive release and observability belong to subsequent design increments.

## 5. Verification of this design, not runtime evidence

| Check | Proof planned |
|---|---|
| FR-033/034/101 | Integration: all-or-none cart; 50 parallel reservations for last unit; concurrent reservation vs stock adjustment; assert physical >= held and no negative available |
| FR-035/052 | Integration: fake clock around 15/16m boundaries, expiry versus successful allocation; confirmed allocation never expires |
| SEC-011/ABU-08 | Parallel checkout same account plus max units; multiple accounts alert at >=20 expired in 15 minutes |
| FR-040–046 | Ten simultaneous payment submissions; dropped callback/response; five duplicate notices; out-of-order and unexpected new charge |
| FR-050/051/NFR-005 | Crash every durability boundary, including after provider success, before and after independent recovery write, before and after acknowledgment; external client compares every acknowledged ID, items, amount and payment ID |
| FR-060–065 | Repeat simultaneous linked successes 100 times, both stock-available and no-stock cases; refund full, one winner or zero, never two |
| FR-093–096/SEC-008 | Race shipping versus cancellation, repeat refund, alternate destination and cap attempts |
| FR-090–092/097/112–113, SEC-001/002/007/012 | Role/action and own-object matrix, one-time code, wrong case/assignee, access revocation, denial audit, no staff edits/deletes |
| SEC-023/024/027 | Notification service cannot read another DB/queue; unauthorized workload call/message and invalid user token rejected |
| FR-120–125 | Simulated provider discrepancies, 1/4/12/24h clock, failed refund reopen and daily ledger-matched report |

These are designs and planned acceptance evidence. We have not implemented, provisioned or executed these runtime tests.

