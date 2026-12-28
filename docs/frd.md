# ShopLite: Functional Requirements Document

**Status:** Draft for review | **Version:** 0.1 | **Date:** 2026-12-28 | **Author:** Gaurav | **Sources:** [BRD v0.2](brd.md), [PRD v0.3](prd.md)

## 1. How to read this document

Each requirement states **what** the system must do, never how it is built. Design choices belong to Phase 1.

- **IDs:** FR = functional, NFR = non-functional, SEC = security, ABU = abuse case. FR numbers are grouped by area, so gaps are intentional. An ID is never reused or renumbered.
- **Priority:** every requirement is a Must unless marked *Should*.
- **† means proposed:** the value is not in the BRD or PRD and needs approval in section 8.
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
| Linked orders | An order and all orders created from it through "Order again" |

## 2. Functional requirements

### 2.1 Accounts (F-01)

| ID | Requirement | Acceptance criterion | Source | Test |
|---|---|---|---|---|
| FR-001 | A customer can register with name, email, phone number and password. The email must be verified before the first order†. | Given an unverified account, when the customer starts checkout, then she is asked to verify her email first. | J1 | E2E |
| FR-002 | A customer can log in and log out. | Given a logged-out session, when it is used again, then access is refused. | J1, J3 | Integration |
| FR-003 | A customer can reset a password with an emailed link that works once and expires after 30 minutes†. | Given a used or expired link, when it is opened, then the password does not change. | Q11 | Integration |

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
| FR-035 | A reservation ends 15 minutes after it is made. Unless payment has confirmed the order, its stock is available again within 1 minute†. | Given an unpaid reservation, when 16 minutes have passed, then another customer can reserve the stock. | J1 | Integration |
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
| FR-045 | Repeated or out-of-order provider notifications have the same effect as one. | Given the same success notification 5 times, when all are processed, then there is 1 confirmation and no refund. | J1, J2 | Integration |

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
| FR-064 | At most one order in a linked group is ever confirmed, even when payments succeed at the same moment. | Given two linked orders, when both payments succeed together, repeated 100 times, then exactly 1 is confirmed every time. | PRD-02 | Integration |
| FR-065 | When a linked order is confirmed, every other successful payment in the group is refunded in full within 15 minutes, and every other unpaid order is closed and its stock released. | Given one confirmed and one paid linked order, when 15 minutes pass, then the second payment's refund has started. | PRD-02 | Integration |

### 2.8 Order history and status (F-07)

| ID | Requirement | Acceptance criterion | Source | Test |
|---|---|---|---|---|
| FR-070 | A customer can list her orders and see each one's items, total, address, payment result and status. | Given two customers with orders, when one opens her history, then only her orders appear. | J3 | E2E |
| FR-071 | An order moves only between the statuses allowed in section 3. | Given a cancelled order, when it is marked shipped, then the change is refused. | PRD 4 | Unit |

### 2.9 Email messages (F-08)

| ID | Requirement | Acceptance criterion | Source | Test |
|---|---|---|---|---|
| FR-080 | An email is sent when an order is confirmed or cancelled, and when a refund is started or completed, within 5 minutes†. | Given a confirmed order, when 5 minutes pass, then the email has been handed to the mail service. | J1, J2, J4 | Integration |
| FR-081 | A failed email never changes an order or refund. Sending is retried, and permanent failures are visible to staff. | Given the mail service is down, when an order is confirmed, then it stays confirmed and the email is sent after recovery. | J1 | Integration |

### 2.10 Customer support (F-09)

| ID | Requirement | Acceptance criterion | Source | Test |
|---|---|---|---|---|
| FR-090 | For a customer request, support starts verification. A code is emailed to the registered address and the customer enters it on a ShopLite page. Support sees only the result. | Given a started verification, when support views it, then the code is not shown. | Q12 | E2E |
| FR-091 | Until verification succeeds, a customer request cannot be used to view, cancel or refund an order. | Given no successful verification, when support opens the order for that request, then access is refused. | PRD-03 | Security |
| FR-092 | Support can view orders without customer verification only for shipping or payment reconciliation, and must record that reason†. | Given a reconciliation case, when support opens its order, then the reason and case are recorded. | J3, J7 | Integration |
| FR-093 | Support can cancel a confirmed order that has not been shipped. Its stock becomes available again. | Given a shipped order, when cancellation is requested, then it is refused. | Q3 | Integration |
| FR-094 | If the same order is shipped and cancelled at the same time, only one succeeds. | Given both requests together, when both complete, then the order has exactly one of the two statuses. | Q3 | Integration |
| FR-095 | Cancelling a confirmed order starts one full refund, including the ₹60 delivery charge. A repeated request does not start another. | Given a cancelled ₹1,260 order, when refund is requested twice, then one refund of ₹1,260 exists. | Q15, J4 | Integration |
| FR-096 | Support can mark a confirmed order as shipped, then delivered. The delivery date is recorded. | Given a confirmed order, when it is marked delivered before shipped, then the change is refused. | Q2 | Integration |

### 2.11 Catalog management (F-10)

| ID | Requirement | Acceptance criterion | Source | Test |
|---|---|---|---|---|
| FR-100 | A catalog manager can add, edit, publish and unpublish products, and adjust stock with a reason. | Given an edit, when it is saved, then the store shows it within 1 minute†. | J5 | Integration |
| FR-101 | Physical stock cannot be set below held stock. Past sales do not block a correction. | Given 10 units with 4 held, when stock is set to 3, then it is refused; when set to 4, it is accepted. | Q7, Q14 | Integration |

### 2.12 Staff access and audit (F-11, F-12, F-14)

| ID | Requirement | Acceptance criterion | Source | Test |
|---|---|---|---|---|
| FR-110 | An administrator can create staff accounts, assign one of the three roles and remove access. | Given a new catalog manager, when she logs in, then she can edit products and cannot open orders. | J6 | E2E |
| FR-111 | Removed or changed access takes effect within 5 minutes†, including for sessions already open. | Given a logged-in staff member, when access is removed, then requests are refused after 5 minutes. | J6 | Security |
| FR-112 | An audit record is written for every staff view of customer data, verification result, cancellation, refund, stock change and permission change. It holds who, what, when, the reason and the result. | Given a refund, when the audit is searched by order number, then all of these fields are present. | J4, J6 | Integration |
| FR-113 | No staff role can change or delete audit records. | Given an administrator, when deletion is attempted, then it is refused. | F-12 | Security |
| FR-114 | *Should:* staff tasks are available in a web interface. Until then, a restricted API or command line provides them with the same rules. | Given the same task, when it is done through either route, then the same permissions and audit apply. | F-14 | E2E |

### 2.13 Payment reconciliation (F-13)

| ID | Requirement | Acceptance criterion | Source | Test |
|---|---|---|---|---|
| FR-120 | Payments and refunds are compared with the provider's records, and any mismatch is flagged within 1 hour of the payment. | Given a charge missing from ShopLite, when 1 hour has passed, then it is flagged. | J7, Q13 | Integration |
| FR-121 | A mismatch covered by the payment and refund rules is resolved automatically within that hour. The 15-minute refund target still applies. | Given a paid but unrecorded order, when reconciliation runs, then it is confirmed or refunded. | J7 | Integration |
| FR-122 | An unresolved mismatch is assigned to support within 4 hours, and the business owner is alerted at 12 hours. | Given an open mismatch, when 12 hours have passed, then an alert has been sent without customer personal data. | J7, Q13 | Integration |
| FR-123 | A mismatch closes only with a confirmed order or a started refund. One open after 24 hours stays open and is reported as a missed target. | Given an open mismatch, when support closes it without an outcome, then it is refused. | J7 | Integration |
| FR-124 | A failed refund becomes a new mismatch. | Given the provider rejects a refund, when it is processed, then a mismatch is opened. | J7 | Integration |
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

**Refund status is separate:** Refund started, then Refunded. A failed refund opens a mismatch (FR-124). Every change not listed is refused.

## 4. Non-functional requirements

| ID | Requirement | Target | How it is proven | Source |
|---|---|---|---|---|
| NFR-001 | Monthly availability, with regional outages included | 99.9% of minutes in which browsing and checkout both work† | Review: monthly report from external checks | BRD 6 |
| NFR-002 | Loss of one application instance | Recovery in 1 minute, no confirmed order lost | Drill: stop an instance during load | BRD 6 |
| NFR-003 | Loss of one availability zone | Recovery in 5 minutes, no confirmed order lost | Drill: remove a zone during load | BRD 6 |
| NFR-004 | Loss of the primary region | Recovery in 60 minutes; up to 5 minutes of orders temporarily missing. Proposed stretch: 15 and 1 minutes, decided in Phase 1 | Drill: fail over to the second region | BRD 6 |
| NFR-005 | Permanent loss of confirmed orders, in any scenario | 0. Orders missing after a regional failure are restored within 24 hours. A refund does not replace a confirmed order | Drill: compare orders and provider records before and after | BRD 6 |
| NFR-006 | Recovery from data corruption or accidental deletion | Restore to any minute in the last 7 days†, up to 5 minutes before the present†, within 4 hours† | Drill: point-in-time restore | BRD 9 |
| NFR-007 | Independent failure | Browsing works when payments or email are down | Drill: stop each in turn | BRD, PRD 7 |
| NFR-010 | MVP capacity | 1,000 orders a day, 150 in the busiest hour† | Load | BRD 8 |
| NFR-011 | Festival capacity, before any major campaign | 20,000 orders a day, 3,000 in the busiest hour, with 300 page views a second† | Load | BRD 8 |
| NFR-012 | Scaling | Capacity grows without manual action within 5 minutes† of rising load, and shrinks within 30 minutes† of it falling | Load | BRD 5 |
| NFR-013 | Response time, for 95% of requests at the NFR-010 load | Catalog under 500 ms†; checkout steps under 1 second†, excluding the provider's time | Load | PRD 7 |
| NFR-020 | Monthly production cost at launch load | ₹30,000 starting budget. Any excess needs a costed option approved by the owner. Cost per order is reported | Review: monthly cost report | BRD 5 |
| NFR-021 | Traceability in operation | Every step of one order can be found from its order number within 5 minutes† | Drill: trace a failed order | PRD 1 |
| NFR-022 | Alerting | The team is alerted within 5 minutes† of checkout failing | Drill: break checkout | BRD 6 |
| NFR-023 | Releases | No planned downtime; a bad release is reversed within 10 minutes† | Drill: release a faulty version | BRD 6 |
| NFR-024 | Browsers | Latest two versions† of Chrome, Safari, Edge and Firefox, on screens from 360 px† wide, in English | E2E | Q9 |

**Load figures.** 3,000 orders an hour is under one order a second. Browsing is the heavier load: at an assumed 3% conversion and 10 pages per visitor, it means about 100,000 visitors and 280 page views a second. NFR-010 assumes ten times launch demand, with 15% of the day's orders in one hour, as in the festival estimate.

## 5. Security requirements

| ID | Requirement | Acceptance criterion | Threat addressed | Test |
|---|---|---|---|---|
| SEC-001 | A customer can access only her own orders, addresses, payments and profile. | Given customer A's login, when she requests B's order by its ID, then the reply is the same as for an order that does not exist. | Broken object-level authorization | Security |
| SEC-002 | Every staff action is checked against the role on the server. Anything not explicitly allowed is refused. | Given each role, when every action in the BRD and PRD role rules is tried, then only allowed ones succeed. | Privilege abuse | Security |
| SEC-003 | Card numbers, CVVs and PINs are never collected, stored or logged. | Given a full test run, when data stores and logs are searched for test card numbers, then none are found. | Card data theft | Security |
| SEC-004 | Personal data is encrypted in transit and at rest. | Given an unencrypted connection, when it is attempted, then it is refused or redirected. | Interception, stolen storage | Security |
| SEC-005 | Login, password reset and registration limit repeated attempts and do not reveal whether an account exists. | Given 10 failures in 15 minutes†, when another is tried, then it is delayed or refused. Known and unknown emails get the same reply. | Credential stuffing, account discovery | Security |
| SEC-006 | Staff accounts require a second login factor†. | Given a correct staff password only, when login is attempted, then access is refused. | Stolen staff password | Security |
| SEC-007 | A verification code works once, for one request, for 10 minutes†, with at most 5 attempts†. Its email tells the customer never to share it, including with staff. | Given a used, expired or 6-times-tried code, when it is entered, then verification fails. | Social engineering, guessing | Security |
| SEC-008 | A refund goes only to the original payment method and never exceeds the amount paid. | Given a refund request with another destination or a higher amount, when it is submitted, then it is refused. | Refund fraud | Security |
| SEC-009 | A payment notification is accepted only if it is proven to come from the provider. | Given a forged "payment succeeded" message, when it arrives, then no order changes and an alert is raised. | Forged payments | Security |
| SEC-010 | Prices, totals, stock and identity are decided by the system, never taken from the browser. All input is validated. | Given a request with the price changed to ₹1, when it is submitted, then the real price is used or the request is refused. | Tampering, injection | Security |
| SEC-011 | A customer can have one active reservation at a time†, with at most 5 units† of a product. | Given an active reservation, when another checkout starts, then it is refused until the first ends or is released. | Stock hoarding by bots | Security |
| SEC-012 | An administrator cannot change their own role†. | Given an administrator, when they give themselves the support role, then it is refused and recorded. | Self-granted access | Security |
| SEC-013 | Logs, alerts and web addresses contain no passwords, codes, secrets or personal data beyond an internal ID. | Given a full test run, when logs are scanned, then none are found. | Data leaks | Security |
| SEC-014 | Secrets are never stored in source code or images. | Given a commit containing a test secret, when it is pushed, then the pipeline blocks it. | Leaked credentials | Security |
| SEC-015 | A release has no known critical vulnerability with a fix available, and only verified builds can be deployed. | Given an unsigned or altered build, when it is deployed, then it is refused. | Supply-chain attack | Security |
| SEC-016 | Development and testing use synthetic customer data only. | Given a non-production environment, when its data is reviewed, then every record is generated. | Exposure through test systems | Review |
| SEC-017 | Data is kept and deleted according to a policy approved before production launch. Access and deletion requests go through support after verification. | Given an approved deletion request, when it is completed, then the data the policy covers is gone and the action is recorded. | Unlawful retention | Review |

## 6. Abuse cases

Each one becomes at least one automated security test.

| ID | An attacker or insider tries to... | Expected result | Covered by |
|---|---|---|---|
| ABU-01 | Open another customer's order by changing its ID | "Not found", and nothing is revealed | SEC-001 |
| ABU-02 | Pay ₹1 for a ₹1,200 item by editing the request | The real price applies or the request is refused | SEC-010 |
| ABU-03 | Send a fake "payment succeeded" notification | Ignored, and an alert is raised | SEC-009 |
| ABU-04 | Replay a real notification to gain a second order or refund | No further effect | FR-045 |
| ABU-05 | Call support with a stolen order number and cancel the order | Refused without verification | FR-091, SEC-007 |
| ABU-06 | Persuade support to refund to a different card | Not possible in the system | SEC-008 |
| ABU-07 | Try thousands of leaked passwords | Attempts are limited, and staff also need a second factor | SEC-005, SEC-006 |
| ABU-08 | Reserve all stock repeatedly without paying | One small reservation per account, ending in 15 minutes | SEC-011, FR-035 |
| ABU-09 | Look up a customer's orders out of curiosity, as support | Refused without verification or a recorded case, and audited | FR-091, FR-092, FR-112 |
| ABU-10 | Give themselves support access, as an administrator | Refused and recorded | SEC-012, FR-112 |
| ABU-11 | Refund the same order twice, as support | One refund only | FR-095 |

## 7. Traceability

### Features to requirements

| Feature | Functional | Related security and quality | MVP slice |
|---|---|---|---|
| F-01 Accounts | FR-001 to FR-003 | SEC-004, SEC-005 | 1 |
| F-02 Catalog | FR-010 to FR-012 | NFR-007, NFR-013 | 1 |
| F-03 Cart | FR-020 to FR-022 | SEC-010 | 2 |
| F-04 Checkout and reservation | FR-030 to FR-036, FR-050 to FR-052 | SEC-010, SEC-011 | 1, 2 |
| F-05 Payment | FR-040 to FR-045, FR-050 to FR-052 | SEC-003, SEC-009, NFR-005 | 1, 2 |
| F-06 Late payments and linked orders | FR-060 to FR-065 | NFR-005 | 2 |
| F-07 Order history | FR-070, FR-071 | SEC-001 | 1 |
| F-08 Email | FR-080, FR-081 | SEC-013, NFR-007 | 2 |
| F-09 Customer support | FR-090 to FR-096 | SEC-002, SEC-007, SEC-008 | 3 |
| F-10 Catalog management | FR-100, FR-101 | SEC-002 | 3 |
| F-11 Staff access | FR-110, FR-111 | SEC-002, SEC-006, SEC-012 | 3 |
| F-12 Audit | FR-112, FR-113 | SEC-013 | 3 |
| F-13 Reconciliation | FR-120 to FR-125 | NFR-005 | 2, 3 |
| F-14 Staff web interface (Should) | FR-114 | SEC-002 | After slice 3 |
| F-15 Filter and sort (Should) | FR-013 | NFR-013 | After slice 3 |
| F-16 Saved addresses (Should) | FR-037 | SEC-001 | After slice 3 |
| F-17, F-18 (Could) | Not specified yet | | After MVP |

FR-130 to FR-132 measure the PRD targets and start in slice 1. SEC-014 to SEC-017 and the remaining NFRs apply to the whole platform.

### Business goals to requirements

| Goal | Requirements |
|---|---|
| 5,000 completed orders a month | FR-096, FR-132, NFR-010 |
| Checkout completion of at least 70% | FR-033, FR-041, FR-130, NFR-013 |
| At least 99% of approved payments processed without staff help | FR-043, FR-050, FR-121, FR-131 |
| No confirmed order permanently lost | FR-050, NFR-002 to NFR-006 |
| No unintended duplicate charge | FR-042, FR-044, FR-045, FR-131 |
| Costs that follow demand | NFR-012, NFR-020 |

## 8. Decisions needed

| # | Question | Proposed answer |
|---|---|---|
| D1 | What are the recovery targets for data corruption (open since the BRD)? | Any minute in the last 7 days, up to 5 minutes before the present, within 4 hours (NFR-006) |
| D2 | How is availability measured? | A minute counts as available only if browsing and checkout both work (NFR-001) |
| D3 | What load must the MVP handle at launch? | 1,000 orders a day, 150 in the busiest hour (NFR-010); festival browsing at 300 page views a second (NFR-011) |
| D4 | How fast must pages and scaling be? | As in NFR-012 and NFR-013 |
| D5 | When can support open an order without the customer present? | Only for shipping or reconciliation, with a recorded reason (FR-092) |
| D6 | Must staff use a second login factor? | Yes (SEC-006) |
| D7 | How do we stop stock hoarding? | One active reservation per customer and 5 units per product (SEC-011) |
| D8 | Must customers verify their email before ordering? | Yes, because support verification depends on it (FR-001) |
| D9 | Can an administrator change their own role? | No; another administrator must do it, so at least two are needed (SEC-012) |
| D10 | Are the remaining † values acceptable? | Yes, as starting values reviewed after the load tests and drills |
