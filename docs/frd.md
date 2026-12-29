# ShopLite: Functional Requirements Document

**Status:** Approved | **Version:** 0.4 | **Date:** 2026-12-29 | **Author:** Gaurav | **Sources:** [BRD v0.2](brd.md), [PRD v0.3](prd.md)

## 1. How to read this document

Each requirement states **what** the system must do, not how it is built. Design choices belong to Phase 1. The exception is section 5.2, which records technology constraints already agreed in the project brief.

- **IDs:** FR = functional, NFR = non-functional, SEC = security, ABU = abuse case. FR numbers are grouped by area, so gaps are intentional. An ID is never reused or renumbered.
- **Priority:** every requirement is a Must unless marked *Should*.
- **Source:** J = PRD journey, Q = PRD decision, D = decision in section 8, Brief = the project mentor brief.
- **Test:** Unit, Integration, Contract, E2E, Load, Security, Drill (a rehearsed failure) or Review (checked by a person or a report).
- **Traceability:** every design decision, Jira story and automated test names the IDs it covers, for example `test_fr_042_unknown_payment_blocks_retry`.

**Terms**

| Term | Meaning |
|---|---|
| Reservation | A hold on stock for one checkout, for up to 15 minutes |
| Allocated stock | Stock held for a confirmed order until it is shipped or cancelled |
| Held stock | Active reservations plus allocated stock |
| Available stock | Physical stock minus held stock |
| Definite failure | The provider confirms that no charge was made or will be made |
| Unknown result | No clear answer from the provider, such as a timeout |
| Late payment | A payment that succeeds after its reservation has ended |
| Final outcome | The order is confirmed, shipped, delivered or cancelled, or its payment is refunded. "Not completed" is not final, because a late payment can still confirm the order |
| Acknowledged order | An order the customer has been told is confirmed |
| Temporary loss | An acknowledged order is missing after recovery, but can be restored with its original ID, contents, amount and payment |
| Permanent loss | An acknowledged order cannot be restored that way. A refund does not change this |
| Case | A task the system opens for one order, for shipping or reconciliation |
| Linked orders | An order and all orders created from it through "Order again" |

## 2. Functional requirements

### 2.1 Accounts (F-01)

| ID | Requirement | Acceptance criterion | Source | Test |
|---|---|---|---|---|
| FR-001 | A customer can register with name, email, phone number and password. The email must be verified before the first order. | Given an unverified account, when the customer starts checkout, then she is asked to verify her email first. | J1 | E2E |
| FR-002 | A customer can log in and log out. | Given a logged-out session, when it is used again, then access is refused. | J1, J3 | Integration |
| FR-003 | A customer can reset a password with an emailed link that works once and expires after 30 minutes. | Given a used or expired link, when it is opened, then the password does not change. | Q11 | Integration |

### 2.2 Catalog (F-02, F-15)

| ID | Requirement | Acceptance criterion | Source | Test |
|---|---|---|---|---|
| FR-010 | Anyone can browse published products without logging in. | Given no login, when the catalog is opened, then published products appear and unpublished ones do not. | J1 | E2E |
| FR-011 | Anyone can search products by name and category. | Given no match, when a search runs, then a clear message and a link to all products appear. | J1 | Integration |
| FR-012 | A product page shows the tax-inclusive price and whether the product is available. | Given available stock of 0, when the page is opened, then the product cannot be added to the cart. | J1, Q6 | Integration |
| FR-013 | *Should:* results can be filtered by category and price, and sorted by price. | Given a price filter, when it is applied, then every result is within the range. | F-15 | Integration |

### 2.3 Cart (F-03)

| ID | Requirement | Acceptance criterion | Source | Test |
|---|---|---|---|---|
| FR-020 | A shopper can add, change and remove items, up to the available stock. | Given available stock of 3, when 5 are requested, then the cart offers 3. | J1 | Integration |
| FR-021 | The cart survives logging in or registering. | Given items in a cart, when the shopper logs in, then the same items and quantities remain. | J1 | E2E |
| FR-022 | Adding to the cart does not hold stock. | Given an item in one cart, when another customer buys it, then the purchase is allowed. | J1 | Integration |

### 2.4 Checkout and reservation (F-04, F-16)

| ID | Requirement | Acceptance criterion | Source | Test |
|---|---|---|---|---|
| FR-030 | Orders are accepted only for addresses in Pune, Mumbai, Bengaluru and Delhi. | Given an address elsewhere, when it is submitted, then checkout stops with a clear message. | Q5 | Unit |
| FR-031 | The total is the item prices plus a flat ₹60 delivery charge, shown before payment. | Given items worth ₹1,200, when the total is shown, then it is ₹1,260. | Q5, Q6 | Unit |
| FR-032 | If a price changed since the item was added, the customer must accept the new price before continuing. | Given a changed price, when checkout continues without acceptance, then no reservation is made. | J1 | Integration |
| FR-033 | Before payment, stock is reserved for every item in the order, or for none. | Given one of two items is sold out, when checkout continues, then neither is reserved and the customer sees which is unavailable. | J1 | Integration |
| FR-034 | When several customers want the last unit, exactly one gets the reservation. | Given stock of 1, when 50 reservation requests arrive together, then 1 succeeds and 49 are told it is unavailable. | J1 | Integration |
| FR-035 | A reservation ends 15 minutes after it is made. Unless payment has confirmed the order, its stock is available again within 1 minute. | Given an unpaid reservation, when 16 minutes have passed, then another customer can reserve the stock. | J1 | Integration |
| FR-036 | Item prices and the total are fixed when the reservation is made. | Given a reserved order, when the catalog price changes, then the order total does not. | J1 | Integration |
| FR-037 | *Should:* a customer can save and reuse delivery addresses. | Given a saved address, when she checks out again, then she can select it. | F-16 | E2E |

### 2.5 Payment (F-05)

| ID | Requirement | Acceptance criterion | Source | Test |
|---|---|---|---|---|
| FR-040 | Payment can start only while the order has a valid reservation. | Given an ended reservation, when payment is attempted, then no request is sent to the provider. | J1 | Integration |
| FR-041 | After a definite failure, a new attempt is allowed until the original reservation ends. Attempts never extend it. | Given a decline at minute 10, when she retries, then the reservation still ends at minute 15. | PRD-01 | Integration |
| FR-042 | While a result is unknown, no new attempt is allowed for that order, and the customer is told not to pay again. | Given a payment that timed out, when she presses "Pay" again, then no second charge is requested. | PRD-01 | Integration |
| FR-043 | An unknown result is checked with the provider automatically until it is known. It is never assumed to be a failure. | Given a charge that succeeded but whose response was lost, when the check runs, then the order moves on without customer action. | PRD-01 | Integration |
| FR-044 | Repeated or simultaneous submissions of the same payment cause at most one charge. | Given 10 identical submissions at once, when all complete, then the provider shows 1 charge. | J1 | Integration |
| FR-045 | Repeated copies of the same provider notification have the same effect as one. | Given the same success notification 5 times, when all are processed, then there is 1 confirmation and no refund. | J1, J2 | Integration |
| FR-046 | Different notifications arriving late or out of order never reverse a final outcome. New information about money is never ignored: it opens a mismatch. | Given attempt 1 failed and attempt 2 confirmed the order, when the failure notice for attempt 1 arrives last, then the order stays confirmed. Given a refunded payment, when its delayed success notice arrives, then nothing is confirmed or refunded again. Given an unexpected second charge, when its notice arrives, then a mismatch is opened. | J2, J7 | Integration |

### 2.6 Order confirmation (F-04, F-05)

| ID | Requirement | Acceptance criterion | Source | Test |
|---|---|---|---|---|
| FR-050 | An order is confirmed only when payment has succeeded, stock for every item is secured and the order is durably recorded. | Given a crash after payment but before the order is recorded, when the system recovers, then the order is confirmed or refunded, never left without an outcome. | J1 | Integration |
| FR-051 | "Order confirmed" is shown only after FR-050 is met. Until then the customer sees "Checking payment". | Given payment succeeded but the order is not recorded, when she views it, then "Order confirmed" is not shown. | J1 | E2E |
| FR-052 | At confirmation, reserved stock becomes allocated and no longer expires. | Given a confirmed order, when 15 minutes pass, then its stock is still held. | Q14 | Integration |

### 2.7 Late payments and linked orders (F-06)

| ID | Requirement | Acceptance criterion | Source | Test |
|---|---|---|---|---|
| FR-060 | A late payment confirms the order at its fixed price if every item is available and no linked order is confirmed. | Given a late payment and stock available, when it is processed, then the order is confirmed at the original total. | J2 | Integration |
| FR-061 | Otherwise a full refund is started automatically within 15 minutes of the late payment succeeding. | Given a late payment and one item sold out, when 15 minutes pass, then the full refund has started and the order is not confirmed. | J2 | Integration |
| FR-062 | "Order again" is available only after the reservation has ended. It creates a linked order at current prices. | Given an active reservation, when "Order again" is requested, then it is refused. | J2 | Integration |
| FR-063 | If the first payment is still unknown, the customer must acknowledge a possible temporary extra charge before ordering again. | Given an unknown first payment, when she has not acknowledged, then no linked order is created. The acknowledgement is recorded. | Q16 | E2E |
| FR-064 | At most one order in a linked group is ever confirmed, even when payments succeed at the same moment. | Given two linked orders whose payments succeed together, repeated 100 times: when stock can be secured for at least one, then exactly 1 is confirmed; when stock can be secured for neither, then 0 are confirmed and both payments are refunded in full. | PRD-02 | Integration |
| FR-065 | Every successful payment in a linked group that does not end in the confirmed order is refunded in full, including when no order is confirmed. The refund is started within 15 minutes of the payment becoming eligible, which is when the system knows that it succeeded and that its order will not be confirmed. Completion depends on the provider and bank. Every other unpaid order is closed and its stock released once one is confirmed. | Given one confirmed and one paid linked order, when 15 minutes have passed since the second payment became eligible, then its refund has started, whether or not it has completed. Given two paid orders and no stock, then both refunds have started. | PRD-02 | Integration |

### 2.8 Order history and status (F-07)

| ID | Requirement | Acceptance criterion | Source | Test |
|---|---|---|---|---|
| FR-070 | A customer can list her orders and see each one's items, total, address, payment result and status. | Given two customers with orders, when one opens her history, then only her orders appear. | J3 | E2E |
| FR-071 | An order moves only between the statuses allowed in section 3. | Given a cancelled order, when it is marked shipped, then the change is refused. | PRD 4 | Unit |

### 2.9 Email messages (F-08)

| ID | Requirement | Acceptance criterion | Source | Test |
|---|---|---|---|---|
| FR-080 | An email is sent when an order is confirmed or cancelled, and when a refund is started or completed, within 5 minutes. | Given a confirmed order, when 5 minutes pass, then the email has been handed to the mail service. | J1, J2, J4 | Integration |
| FR-081 | A failed email never changes an order or refund. Sending is retried, and permanent failures are visible to staff. | Given the mail service is down, when an order is confirmed, then it stays confirmed and the email is sent after recovery. | J1 | Integration |

### 2.10 Customer support (F-09)

| ID | Requirement | Acceptance criterion | Source | Test |
|---|---|---|---|---|
| FR-090 | For a customer request, support starts verification. A code is emailed to the registered address and the customer enters it on a ShopLite page. Support sees only the result. | Given a started verification, when support views it, then the code is not shown. | Q12 | E2E |
| FR-091 | Until verification succeeds, a customer request cannot be used to view, cancel or refund an order. Success covers only the order in that request. | Given no successful verification, when support opens the order for that request, then access is refused. Given verification for order A, when support opens order B, then access is refused. | PRD-03 | Security |
| FR-092 | Without customer verification, support can open an order only through an open case that the system created for that order and assigned to that staff member. Staff cannot create, edit or reassign these cases to gain access. | Given a made-up case, a closed case, a case for another order or a case assigned to a colleague, when support uses it to open an order, then access is refused and the attempt is audited. | D5 | Security |
| FR-093 | Support can cancel a confirmed order that has not been shipped. Its stock becomes available again. | Given a shipped order, when cancellation is requested, then it is refused. | Q3 | Integration |
| FR-094 | If the same order is shipped and cancelled at the same time, only one succeeds. | Given both requests together, when both complete, then the order has exactly one of the two statuses. | Q3 | Integration |
| FR-095 | Cancelling a confirmed order starts one full refund, including the ₹60 delivery charge. A repeated request does not start another. | Given a cancelled ₹1,260 order, when refund is requested twice, then one refund of ₹1,260 exists. | Q15, J4 | Integration |
| FR-096 | Support can mark a confirmed order as shipped, then delivered. The delivery date is recorded. | Given a confirmed order, when it is marked delivered before shipped, then the change is refused. | Q2 | Integration |
| FR-097 | A case shows only the data its task needs. Shipping: name, delivery address, phone number and items. Reconciliation: order ID, amounts, and payment and refund records, without name, address or contact details. | Given a reconciliation case, when support opens it, then the delivery address is not returned by the system. | D5 | Security |

### 2.11 Catalog management (F-10)

| ID | Requirement | Acceptance criterion | Source | Test |
|---|---|---|---|---|
| FR-100 | A catalog manager can add, edit, publish and unpublish products, and adjust stock with a reason. | Given an edit, when it is saved, then the store shows it within 1 minute. | J5 | Integration |
| FR-101 | Physical stock cannot be set below held stock. Past sales do not block a correction. | Given 10 units with 4 held, when stock is set to 3, then it is refused; when set to 4, it is accepted. | Q7, Q14 | Integration |

### 2.12 Staff access and audit (F-11, F-12, F-14)

| ID | Requirement | Acceptance criterion | Source | Test |
|---|---|---|---|---|
| FR-110 | An administrator can create staff accounts, assign one of the three roles and remove access. | Given a new catalog manager, when she logs in, then she can edit products and cannot open orders. | J6 | E2E |
| FR-111 | Removed or changed access takes effect within 5 minutes, including for sessions already open. | Given a logged-in staff member, when access is removed, then requests are refused after 5 minutes. | J6 | Security |
| FR-112 | An audit record is written for every staff view of customer data, refused access, verification result, cancellation, refund, stock change and permission change. It holds who, what, when, the case or request, and the result. | Given a refund, when the audit is searched by order number, then all of these fields are present. | J4, J6 | Integration |
| FR-113 | No staff role can change or delete audit records. | Given an administrator, when deletion is attempted, then it is refused. | F-12 | Security |
| FR-114 | *Should:* staff tasks are available in a web interface. Until then, a restricted API or command line provides them with the same rules. | Given the same task, when it is done through either route, then the same permissions and audit apply. | F-14 | E2E |

### 2.13 Payment reconciliation (F-13)

| ID | Requirement | Acceptance criterion | Source | Test |
|---|---|---|---|---|
| FR-120 | Payments and refunds are compared with the provider's records, and any mismatch is flagged within 1 hour of the payment or refund event. | Given a charge missing from ShopLite, when 1 hour has passed, then it is flagged. | J7, Q13 | Integration |
| FR-121 | A mismatch covered by the payment and refund rules is resolved automatically within that hour. The 15-minute refund target still applies. | Given a paid but unrecorded order, when reconciliation runs, then it is confirmed or refunded. | J7 | Integration |
| FR-122 | An unresolved mismatch is assigned to support within 4 hours, and the business owner is alerted at 12 hours. | Given an open mismatch, when 12 hours have passed, then an alert has been sent without customer personal data. | J7, Q13 | Integration |
| FR-123 | A mismatch closes only with a confirmed order or a started refund. One open after 24 hours stays open and is reported as a missed target. | Given an open mismatch, when support closes it without an outcome, then it is refused. | J7 | Integration |
| FR-124 | A failed refund reopens its original mismatch with the original start time, deadlines and any missed-target record. If there was none, a mismatch is opened with its clock starting when the refund was first requested. | Given a mismatch from 26 hours ago whose refund now fails, when it reopens, then it shows 26 hours elapsed, is reported as a missed target and alerts the business owner at once. | J7 | Integration |
| FR-125 | A daily summary shows payments, refunds, mismatches found, resolved and still open. | Given a day's activity, when the summary runs, then its totals match the provider's records or list each difference. | F-13 | Integration |

### 2.14 Measurement

| ID | Requirement | Acceptance criterion | Source | Test |
|---|---|---|---|---|
| FR-130 | Checkout completion is measured as unique checkout sessions with a paid order within 24 hours, divided by all unique checkout sessions started. | Given one session with 3 attempts and 1 paid order, when measured, then it counts once in each part. | Q17 | Unit |
| FR-131 | Declines, technical failures, unintended duplicate charges and temporary extra payments are each reported separately. | Given one of each, when the report runs, then each appears only in its own total. | PRD 8 | Integration |
| FR-132 | Completed orders are counted once, in the month of delivery. | Given an order paid in March and delivered in April, when reported, then it counts in April. | Q1 | Unit |

## 3. Allowed order status changes

| From | To | Cause |
|---|---|---|
| (new) | Awaiting payment | Stock reserved |
| Awaiting payment | Checking payment | Payment submitted |
| Awaiting payment | Not completed | Reservation ended with no payment in progress, or a linked order confirmed |
| Checking payment | Awaiting payment | Definite failure, reservation still valid |
| Checking payment | Confirmed | FR-050 met, on time or late |
| Checking payment | Not completed | Definite failure after the reservation ended, stock unavailable, or a linked order confirmed |
| Not completed | Confirmed | Late payment that meets FR-060 |
| Confirmed | Shipped | Marked by support |
| Confirmed | Cancelled | Cancelled by support |
| Shipped | Delivered | Marked by support |

**Refund status is separate:** Refund started, then Refunded. A failed refund reopens or opens a mismatch (FR-124). Provider notifications can cause only the changes listed here (FR-046). Every change not listed is refused.

## 4. Non-functional requirements

### 4.1 Availability and recovery

| ID | Requirement | Target | How it is proven | Source |
|---|---|---|---|---|
| NFR-001 | Monthly availability, with regional outages included | 99.9% of minutes in which browsing and checkout both work. Payment declines are not failures | Review: monthly report from external checks | BRD 6, D2 |
| NFR-002 | Loss of one application instance | Recovery in 1 minute, no acknowledged order lost | Drill: stop an instance during load, then compare as in NFR-005 | BRD 6 |
| NFR-003 | Loss of one availability zone | Recovery in 5 minutes, no acknowledged order lost | Drill: remove a zone during load, then compare as in NFR-005 | BRD 6 |
| NFR-004 | Loss of the primary region | Service restored in 60 minutes. Temporary loss of at most the last 5 minutes of orders. Proposed stretch of 15 and 1 minutes is decided in Phase 1 | Drill: fail over to the second region, timing both values | BRD 6 |
| NFR-005 | Permanent loss of acknowledged orders, in any scenario | 0. Temporary losses are restored within 24 hours | Drill: the test client keeps its own list of every acknowledged order, stored outside the affected system. After recovery, each one is matched by order ID, items, amount and payment ID. Matching totals alone is not a pass | BRD 6 |
| NFR-006 | Recovery from data corruption or accidental deletion | **Window:** any minute in the last 7 days. **Latest recoverable point:** at most 5 minutes before the failure. **Duration:** service restored within 4 hours of the data-loss incident being detected, including the time taken to decide | Drill: restore to a chosen minute, recording all three values separately | D1 |
| NFR-007 | Independent failure | Browsing works when payments or email are down | Drill: stop each in turn | BRD, PRD 7 |
| NFR-008 | Orders acknowledged after the chosen restore point | Every one is identified and restored within 24 hours. Any that is not yet restored stays visible as an open mismatch | Drill: acknowledge orders, restore to a point before them, then account for every ID on the test client's list | D1, J7 |

### 4.2 Capacity, scaling and speed

| ID | Requirement | Target | How it is proven | Source |
|---|---|---|---|---|
| NFR-010 | MVP workload | 1,000 orders a day; at peak, 150 orders an hour together with 15 page views a second, held for 60 minutes | Load | D3 |
| NFR-011 | Festival workload, before any major campaign | 20,000 orders a day; at peak, 3,000 orders an hour together with 300 page views a second, held for 60 minutes | Load | D3 |
| NFR-012 | Application scaling: the number of running service instances (pods) | Added without manual action within 2 minutes of load rising above the scaling threshold, removed within 30 minutes of it falling | Load: record instance count over time while nodes have spare room | D4, Brief |
| NFR-013 | Response time, for 95% of requests at the NFR-010 and NFR-011 workloads | Catalog under 500 ms; checkout steps under 1 second, excluding the provider's time | Load | D4 |
| NFR-014 | Infrastructure scaling: the number of compute nodes | Added without manual action within 5 minutes of instances having no room to run, removed within 30 minutes of being unneeded | Load: start with full nodes and record node count over time | D4, Brief |
| NFR-015 | Behaviour while scaling out and in | NFR-013 is met, fewer than 0.1% of requests fail for technical reasons, and there are no oversold items, unintended duplicate charges or lost acknowledged orders | Load: run NFR-010 and NFR-011 from low to peak to low, then compare orders as in NFR-005 | D4 |

**Load figures.** 3,000 orders an hour is under one order a second, so browsing is the heavier load. At an assumed 3% conversion and 10 pages per visitor, the festival peak means about 280 page views a second and the MVP peak about 14. Both are rounded up.

### 4.3 Cost, operation and release

| ID | Requirement | Target | How it is proven | Source |
|---|---|---|---|---|
| NFR-020 | Monthly production cost at launch load | ₹30,000 starting budget. Any excess needs a costed option approved by the owner. Cost per order is reported | Review: monthly cost report | BRD 5 |
| NFR-021 | Distributed tracing | Every step of one order, including background steps, can be followed from its order number within 5 minutes | Drill: trace a failed order | Brief |
| NFR-022 | Actionable alerts | The team is alerted within 5 minutes of checkout failing. Each alert states the customer impact, the affected service and the steps to take | Drill: break checkout and follow the alert only | Brief |
| NFR-023 | Releases | No planned downtime; a bad release is reversed within 10 minutes | Drill: release a faulty version | BRD 6 |
| NFR-024 | Browsers | Latest two versions of Chrome, Safari, Edge and Firefox, on screens from 360 px wide, in English | E2E | Q9 |
| NFR-025 | Canary release, on one service (after MVP) | A new version first receives at most 10% of traffic. If its error or speed metrics break the limits, it is rolled back without manual action within 10 minutes | Drill: release a version with injected errors | Brief |
| NFR-026 | Blue-green release, on another service (after MVP) | The new version is checked before it receives customers. Switching over or back takes under 1 minute, and bad metrics switch it back without manual action | Drill: switch, inject errors and confirm the return | Brief |
| NFR-027 | Metrics | Every service reports request rate, errors and response time. Dashboards show these with orders, payments, mismatches and progress against NFR-001 | Review: dashboard checked during the drills | Brief |
| NFR-028 | Logs | Every service writes structured logs to one searchable place, carrying an ID that links them to the order's trace | Integration: one order's logs are found across all services | Brief |

## 5. Security requirements

### 5.1 Product security

| ID | Requirement | Acceptance criterion | Threat addressed | Source | Test |
|---|---|---|---|---|---|
| SEC-001 | A customer can access only her own orders, addresses, payments and profile. | Given customer A's login, when she requests B's order by its ID, then the reply is the same as for an order that does not exist. | Broken object-level authorization | BRD 4 | Security |
| SEC-002 | Every staff action is checked against the role on the server. Anything not explicitly allowed is refused. | Given each role, when every staff action is tried, then only the allowed ones succeed. | Privilege abuse | J4 to J6 | Security |
| SEC-003 | Card numbers, CVVs and PINs are never collected, stored or logged. | Given a full test run, when data stores and logs are searched for test card numbers, then none are found. | Card data theft | BRD 5 | Security |
| SEC-004 | Personal data is encrypted in transit, between the browser and ShopLite and between services. | Given an unencrypted connection to any service, when it is attempted, then it is refused or redirected. | Interception | BRD 5 | Security |
| SEC-005 | Login, password reset and registration limit repeated attempts and do not reveal whether an account exists. | Given 10 failures in 15 minutes, when another is tried, then it is delayed or refused. Known and unknown emails get the same reply. | Credential stuffing, account discovery | J1, D10 | Security |
| SEC-006 | Staff accounts require a second login factor. | Given a correct staff password only, when login is attempted, then access is refused. | Stolen staff password | D6 | Security |
| SEC-007 | A verification code works once, for one request, for 10 minutes, with at most 5 attempts. Its email tells the customer never to share it, including with staff. | Given a used or expired code, or a sixth attempt, when it is entered, then verification fails. | Social engineering, guessing | Q12, D10 | Security |
| SEC-008 | Refunds go only to the original payment method, and all refunds for a payment together never exceed the amount paid. | Given a ₹1,260 payment with ₹1,000 already refunded, when ₹300 more is requested, then it is refused. Another destination is always refused. | Refund fraud | J4 | Security |
| SEC-009 | A payment notification is accepted only if it is proven to come from the provider. | Given a forged "payment succeeded" message, when it arrives, then no order changes and an alert is raised. | Forged payments | J1 | Security |
| SEC-010 | Prices, totals, stock and identity are decided by the system, never taken from the browser. All input is validated. | Given a request with the price changed to ₹1, when it is submitted, then the real price is used or the request is refused. | Tampering, injection | J1 | Security |
| SEC-011 | A customer can have one active reservation at a time, with at most 5 units of a product. | Given an active reservation, when another checkout starts, then it is refused until the first ends or is released. | Stock hoarding | D7 | Security |
| SEC-012 | Administrators cannot grant themselves roles. Production should have at least two administrators, but this never blocks urgent removal of a compromised one. Falling below two raises an alert until a second is appointed. | Given an administrator, when they give themselves the support role, then it is refused and audited. Given two administrators and one compromised, when that one is removed, then access ends as in FR-111, an alert is raised and it stays open until there are two again. | Self-granted access | D9 | Security |
| SEC-013 | Logs, alerts and web addresses contain no passwords, codes, secrets or personal data beyond an internal ID. | Given a full test run, when logs are scanned, then none are found. | Data leaks | BRD 7 | Security |
| SEC-016 | Development and testing use synthetic customer data only. | Given a non-production environment, when its data is reviewed, then every record is generated. | Exposure through test systems | BRD 7 | Review |
| SEC-017 | Data is kept and deleted according to a policy approved before production launch. Access and deletion requests go through support after verification. | Given an approved deletion request, when it is completed, then the data the policy covers is gone and the action is recorded. | Unlawful retention | BRD 9, Q10 | Review |
| SEC-031 | Personal data is encrypted at rest, including backups and copies in the second region. | Given every database, storage bucket, queue and backup, when its settings are checked, then encryption is on. Given an identity without key access, when it reads the data, then it is refused. | Stolen storage or backups | BRD 5 | Security |

### 5.2 Platform and delivery security

| ID | Requirement | Acceptance criterion | Threat addressed | Source | Test |
|---|---|---|---|---|---|
| SEC-014 | Secrets are never stored in source code or images. | Given a commit containing a test secret, when it is pushed, then the pipeline blocks it. | Leaked credentials | Brief | Security |
| SEC-015 | A release has no known critical vulnerability with a fix available, in our code's dependencies or its image. | Given a dependency with a known critical flaw, when the pipeline runs, then the release is blocked. | Known vulnerabilities | Brief | Security |
| SEC-018 | CI signs in to AWS with short-lived credentials only. No AWS access key is stored. | Given the CI settings, when they are searched, then no AWS key exists. Credentials expire within 1 hour, and a job from another repository or an unapproved branch is refused. | Stolen CI credentials | Brief | Security |
| SEC-019 | CI cannot change the Kubernetes cluster. Deployments happen only when the cluster pulls an approved change from the GitOps repository. | Given the CI identity, when it tries to create or change anything in the cluster, then it is refused. | Compromised pipeline | Brief | Security |
| SEC-020 | Every released image has a software bill of materials (SBOM) and build provenance showing its source commit and pipeline. | Given any running image, when its records are requested, then both are found and match its digest. | Unknown components, untraceable builds | Brief | Security |
| SEC-021 | Only images signed by our pipeline can run in the cluster. | Given an unsigned image, or a signed one that was altered, when it is deployed, then the cluster refuses it. | Tampered builds | Brief | Security |
| SEC-022 | Every GitHub Action is pinned to a full commit SHA, including those maintained by GitHub. | Given any action referenced by tag or branch, such as `actions/checkout@v4`, when the change is proposed, then the check fails. | Hijacked pipeline action | Brief | Security |
| SEC-023 | Each service has its own identity with only the access it needs, including to AWS and its own database. | Given the notifications identity, when it tries to read the orders database or another service's queue, then it is refused. | Spread after a break-in | Brief | Security |
| SEC-024 | Network traffic between workloads is denied unless listed. Databases are not reachable from the internet. | Given a test workload, when it contacts a service or database it is not listed for, then the connection fails. | Lateral movement | Brief | Security |
| SEC-025 | Workloads run without root, extra privileges or access to the host. | Given a workload asking for any of these, when it is deployed, then the cluster refuses it. | Container escape | Brief | Security |
| SEC-026 | Services receive secrets at run time from a managed store. Each can read only its own, and secrets can be changed without rebuilding an image. | Given a changed database password, when it is rotated, then the service continues without a new build, and other services cannot read it. | Secret exposure | Brief | Security |
| SEC-027 | Login uses OpenID Connect (OIDC). Every protected user request has its token's issuer, audience, signature and expiry checked. Background communication between services carries no user token, so each service proves its own workload identity instead (SEC-023). | Given a user token that is expired, altered or issued for another application, when it is used, then the request is refused. Given a background message or call without a valid workload identity, when it arrives, then it is refused. | Forged or stolen tokens | Brief | Security |
| SEC-028 | Only ShopLite's own web addresses can call the API from a browser (CORS). | Given a page on another address, when it calls the API with a customer's session, then the browser is not allowed to read the reply. Wildcard addresses are never returned. | Malicious websites | Brief | Security |
| SEC-029 | A Content Security Policy lets the store load scripts only from approved sources, with no inline scripts. | Given an injected script, when the page loads, then the browser blocks it and a report is recorded. | Cross-site scripting | Brief | Security |
| SEC-030 | All cloud infrastructure is created from reviewed code that is scanned before it is applied. | Given code that makes a storage bucket public, when it is proposed, then the check fails. | Insecure cloud settings | Brief | Security |

## 6. Abuse cases

Each one becomes at least one automated security test.

| ID | An attacker or insider tries to... | Expected result | Covered by |
|---|---|---|---|
| ABU-01 | Open another customer's order by changing its ID | "Not found", and nothing is revealed | SEC-001 |
| ABU-02 | Pay ₹1 for a ₹1,200 item by editing the request | The real price applies or the request is refused | SEC-010 |
| ABU-03 | Send a fake "payment succeeded" notification | Ignored, and an alert is raised | SEC-009 |
| ABU-04 | Replay a real notification to gain a second order or refund | No further effect | FR-045 |
| ABU-05 | Call support with a stolen order number and cancel the order | Refused without verification | FR-091, SEC-007 |
| ABU-06 | Persuade support to refund to a different card, or more than was paid in several parts | Not possible in the system | SEC-008 |
| ABU-07 | Try thousands of leaked passwords | Attempts are limited, and staff also need a second factor | SEC-005, SEC-006 |
| ABU-08 | Reserve all stock repeatedly without paying | One small reservation per account, ending in 15 minutes. **Remaining risk:** someone with many verified accounts can still do this, so an alert is raised when at least 20 reservations for the same product expire within any 15 minutes | SEC-011, FR-001, FR-035 |
| ABU-09 | Look up a customer's orders out of curiosity, as support | Refused without verification or an assigned case, and audited | FR-091, FR-092, FR-112 |
| ABU-10 | Give themselves support access, as an administrator | Refused and recorded | SEC-012, FR-112 |
| ABU-11 | Refund the same order twice, as support | One refund only | FR-095, SEC-008 |
| ABU-12 | Invent a "reconciliation" reason, or use an unrelated case, to open an order | Refused and audited, because only the system can open cases | FR-092, FR-097 |
| ABU-13 | Use a compromised pipeline to deploy directly or steal AWS keys | No cluster access and no stored keys; unsigned images are refused | SEC-018, SEC-019, SEC-021 |

## 7. Traceability

### Features to requirements

| Feature | Functional | Related security and quality | MVP slice |
|---|---|---|---|
| F-01 Accounts | FR-001 to FR-003 | SEC-004, SEC-005 | 1 |
| F-02 Catalog | FR-010 to FR-012 | NFR-007, NFR-013 | 1 |
| F-03 Cart | FR-020 to FR-022 | SEC-010 | 2 |
| F-04 Checkout and reservation | FR-030 to FR-036, FR-050 to FR-052 | SEC-010, SEC-011 | 1, 2 |
| F-05 Payment | FR-040 to FR-046, FR-050 to FR-052 | SEC-003, SEC-009, NFR-005 | 1, 2 |
| F-06 Late payments and linked orders | FR-060 to FR-065 | NFR-005 | 2 |
| F-07 Order history | FR-070, FR-071 | SEC-001 | 1 |
| F-08 Email | FR-080, FR-081 | SEC-013, NFR-007 | 2 |
| F-09 Customer support | FR-090 to FR-097 | SEC-002, SEC-007, SEC-008 | 3 |
| F-10 Catalog management | FR-100, FR-101 | SEC-002 | 3 |
| F-11 Staff access | FR-110, FR-111 | SEC-002, SEC-006, SEC-012 | 3 |
| F-12 Audit | FR-112, FR-113 | SEC-013 | 3 |
| F-13 Reconciliation | FR-120 to FR-125 | NFR-005 | 2, 3 |
| F-14 Staff web interface (Should) | FR-114 | SEC-002 | After slice 3 |
| F-15 Filter and sort (Should) | FR-013 | NFR-013 | After slice 3 |
| F-16 Saved addresses (Should) | FR-037 | SEC-001 | After slice 3 |
| F-17, F-18 (Could) | Not specified yet | | After MVP |

FR-130 to FR-132 measure the PRD targets and start in slice 1.

### Platform requirements to project phases

| Phase | Requirements it must prove |
|---|---|
| 3 Foundations | SEC-014, SEC-022 |
| 4 Develop | SEC-010, SEC-013, SEC-016, SEC-027 to SEC-029 |
| 5 Test | NFR-007, NFR-010, NFR-013, NFR-024, SEC-001 to SEC-013 and all abuse cases except ABU-13 |
| 6 Pipeline | SEC-015, SEC-018, SEC-020, SEC-021 (signing), ABU-13 |
| 7 AWS platform | NFR-020, SEC-004, SEC-023, SEC-024, SEC-026, SEC-030, SEC-031 |
| 8 Deploy and release | NFR-012, NFR-014, NFR-023, NFR-025, NFR-026, SEC-019, SEC-021 (enforcement), SEC-025 |
| 9 Observe | NFR-001, NFR-021, NFR-022, NFR-027, NFR-028 |
| 10 Resilience and DR | NFR-002 to NFR-006, NFR-008, NFR-011, NFR-015 |
| Before production launch | SEC-017 |

### Business goals to requirements

| Goal | Requirements |
|---|---|
| 5,000 completed orders a month | FR-096, FR-132, NFR-010 |
| Checkout completion of at least 70% | FR-033, FR-041, FR-130, NFR-013 |
| At least 99% of approved payments processed without staff help | FR-043, FR-050, FR-121, FR-131 |
| No acknowledged order permanently lost | FR-050, NFR-002 to NFR-006, NFR-008 |
| No unintended duplicate charge | FR-042, FR-044 to FR-046, FR-131 |
| Costs that follow demand | NFR-012, NFR-014, NFR-020 |

## 8. Decisions

**Approved by the business owner on 2026-12-29**

| # | Decision | Recorded in |
|---|---|---|
| D1 | Restore to any point in the last 7 days, at most 5 minutes behind the failure, within 4 hours. Permanent loss of acknowledged orders is unacceptable. | NFR-005, NFR-006, NFR-008 |
| D2 | A minute is available when browsing and checkout both work. Declines are not failures. | NFR-001 |
| D3 | MVP: 1,000 orders a day, 150 an hour at peak. Festival: 20,000 a day, 3,000 an hour, 300 page views a second. | NFR-010, NFR-011 |
| D4 | Speed and scaling targets approved, conditional on the measurable workloads now defined. | NFR-010 to NFR-015 |
| D5 | Support works without customer verification only on authorized shipping and reconciliation cases. | FR-092, FR-097 |
| D6 | Staff must use a second login factor. | SEC-006 |
| D7 | One active reservation per customer and 5 units per product, as first controls. | SEC-011 |
| D8 | Customers verify their email before their first order. | FR-001 |
| D9 | Administrators cannot grant themselves roles. Production keeps at least two, without delaying urgent removal. | SEC-012 |
| D10 | The other values proposed in v0.1 are approved as initial targets. | Throughout |
| D11 | The MVP peak includes 15 page views a second. Peak loads are held for 60 minutes with under 0.1% technical failures. | NFR-010, NFR-011, NFR-015 |
| D12 | Instances scale out within 2 minutes and nodes within 5. | NFR-012, NFR-014 |
| D13 | A canary first gets at most 10% of traffic, a blue-green switch takes under 1 minute, and CI credentials last at most 1 hour. | NFR-025, NFR-026, SEC-018 |
| D14 | For a failed refund with no earlier mismatch, the clock starts when the refund was first requested. | FR-124 |
| D15 | Shipping and reconciliation cases show only the data listed for each. | FR-097 |
| D16 | The 4-hour recovery clock starts when the data-loss incident is detected. | NFR-006 |
| D17 | An alert is raised when at least 20 reservations for the same product expire within any 15 minutes. Stronger controls are considered if hoarding happens. | ABU-08 |
