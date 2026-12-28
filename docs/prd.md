# ShopLite: Product Requirements Document

**Status:** Approved | **Version:** 0.3 | **Date:** 2026-12-28 | **Author:** Gaurav | **Source:** [BRD v0.2](brd.md)

## 1. Purpose

This document describes what ShopLite does for its users and what the MVP includes. The BRD explains why we are building it. The FRD will turn each feature here into numbered, testable requirements.

The business owner's decisions are recorded in section 9.

**Product promise:** every successful payment leads to a confirmed, trackable order or, in exceptional cases, a full refund.

## 2. Personas

| Persona | Goal | Main worry |
|---|---|---|
| **Asha, shopper** in Pune, buys on her phone | Find an item, pay quickly, know it is coming | "I paid, but did my order go through?" |
| **Rohan, catalog manager** | Keep products, prices and stock correct | Selling something that is not in stock |
| **Meera, customer support** | Answer order questions, cancel and refund correctly | Not being able to see what happened to a payment |
| **Vikram, administrator** | Give staff the right access and nothing more | Someone seeing customer data without a reason |

## 3. User journeys

### J1. Buy a product (Asha)

| Step | What Asha does | What she sees if it goes wrong |
|---|---|---|
| 1 | Browses or searches the catalog without logging in | No results: a clear message and a way back to all products |
| 2 | Opens a product and sees its price and availability | Sold out: the product is shown as unavailable and cannot be added |
| 3 | Adds items to her cart | Not enough stock: the quantity she can buy |
| 4 | Logs in or registers, and returns to the same cart | Login fails: a message that does not reveal whether the account exists |
| 5 | Enters a delivery address and reviews the total, including the ₹60 delivery charge | Address outside the four launch cities: we do not deliver there yet. Price changed: the new price, which she must accept |
| 6 | Continues to payment; her items are reserved for 15 minutes and the order price is fixed | Last item just sold: which item is unavailable. She is not charged |
| 7 | Pays before the reservation ends | Payment definitely failed: she can try again until the reservation ends |
| 8 | Sees "Order confirmed" with an order number | Result unknown: "We are checking your payment. Do not pay again." |
| 9 | Receives a confirmation message | Message fails: the order stays confirmed and appears in her order history |

**When an order is confirmed**

A successful payment alone does not confirm an order. All three of these must be true:

1. The payment succeeded.
2. Stock for every item is secured for this order.
3. The order is durably recorded, so it survives a crash.

Until then, Asha sees "Checking payment", never "Order confirmed". Once confirmed, the stock stays allocated to the order until it is shipped or cancelled, and the 15-minute limit no longer applies.

**When a new payment attempt is allowed**

| Result of the last attempt | Meaning | New attempt? |
|---|---|---|
| Succeeded | The provider confirms the charge | No. The order moves to confirmation, described above |
| Definitely failed | Declined, or the provider confirms no charge was made or will be made | Yes, while the reservation is valid |
| Unknown | No clear answer, such as a timeout or a lost response | No. Payment is blocked until the provider confirms the result |

- An unknown result is never treated as a failure. We keep checking with the provider until it is known.
- If the reservation ends while the result is unknown, journey J2 applies.
- Pressing "Pay" twice, refreshing the page or losing the connection never creates a second order or a second charge.
- Payment retries never extend the 15 minutes.

### J2. Payment arrives after the reservation ends (Asha)

1. The payment succeeds, but the 15 minutes have passed.
2. If a linked replacement order is already confirmed, the late payment is refunded in full.
3. Otherwise, if every item is still available, the order is confirmed at its original fixed price.
4. If any item is unavailable, the order is not confirmed and a full refund is started automatically.
5. Asha is told which outcome applies. The refund is started within 15 minutes; when the money arrives depends on her bank.

**Replacement orders.** Asha creates one by choosing "Order again" on an order whose reservation has ended. This links the two orders, and the new order uses current prices. If the first payment is still being checked, she must first acknowledge that she may be charged twice for a short time and that the extra payment will be refunded. Buying the same items separately does not create a link.

**Rule for linked orders.** However many linked orders exist, and in whatever order their payments arrive, even at the same moment:

- At most one of them is ever confirmed, and at most one payment is kept.
- The first to be confirmed wins and stays confirmed.
- Every other successful payment is refunded in full. Every other unpaid order is closed and its stock released.
- If none can be confirmed, every successful payment is refunded.

### J3. Track an order (Asha)

1. Asha logs in and opens her order history. She sees only her own orders.
2. She opens an order and sees its items, total, delivery address, payment result and current status.
3. If something is wrong, she sees how to contact support, with her order number ready to quote.

### J4. Cancel and refund an order (Meera)

1. A customer contacts support with an order number.
2. Meera starts verification. ShopLite emails a one-time code to the address registered on the order's account, and the customer enters it herself on a ShopLite page. Meera sees only whether verification succeeded, never the code.
3. Until that succeeds, she shares no order information and changes nothing. An order number, name, phone number or address is not proof of identity.
4. She sees the order's status and payment result, but never card details.
5. If the order has not been shipped, she cancels it and starts the refund with a reason. The stock becomes available again.
6. The refund goes only to the original payment method. It can never be sent to another card, account or person, even if the customer asks.
7. The customer sees the new status and receives an email at the registered address.
8. The system records the verification result, who viewed the order, who refunded it, when and why. A repeated request does not refund twice.

Support never asks for a verification code, password or card details, and the email says so. Support also does not change a registered email as part of a refund request.

### J5. Manage the catalog (Rohan)

1. Rohan adds a product, or changes its details, price or stock.
2. The change appears in the store. Orders already placed keep their original price.
3. He cannot reduce physical stock below the quantity held for customers: items reserved during checkout, plus items in confirmed orders not yet shipped. Past sales never block a legitimate stock correction.
4. He cannot see customer orders or personal information.

### J6. Manage staff access (Vikram)

1. Vikram creates a staff account and gives it a role.
2. He removes access when someone leaves, and it stops working promptly.
3. Every permission change is recorded.
4. His role does not let him see orders or issue refunds by default.

### J7. Resolve a payment that does not match (system, Meera, business owner)

| Stage | What happens | Responsible | Deadline from payment |
|---|---|---|---|
| Detect | Payments are compared with the provider's records and any mismatch is flagged | System | 1 hour |
| Resolve automatically | The J1 and J2 rules confirm the order or start a refund | System | 1 hour |
| Resolve by hand | Anything still open is assigned to support, who investigates and applies the same rules | Customer support | Assigned by 4 hours |
| Escalate | The business owner is alerted and decides the outcome with support | Business owner | 12 hours |
| Close | The payment has a confirmed order, or its refund has been started | Customer support | 24 hours |

These deadlines do not replace the 15-minute target for starting automatic refunds, which still applies.

A payment still open after 24 hours stays visible, is reported to the business owner as a missed target and is never closed without an outcome. A refund that fails enters this process again.

## 4. Order statuses

| Status shown to the customer | Meaning |
|---|---|
| Awaiting payment | Items are reserved and payment is not complete |
| Checking payment | The payment result is not yet known, or the payment succeeded and the order is not confirmed yet |
| Confirmed | Payment succeeded, stock is secured and the order is durably recorded |
| Shipped, Delivered | Updated by customer support; no courier integration in the MVP |
| Not completed | The reservation ended without a confirmed order, or a linked order was confirmed instead |
| Cancelled | Support cancelled a confirmed order |
| Refund started | The provider has accepted the refund request |
| Refunded | The provider confirms the refund is complete |

Every successful payment always has one traceable outcome: confirmed order, refund pending, refunded or reconciliation required.

## 5. Features and priorities

| ID | Feature | Priority | Journeys |
|---|---|---|---|
| F-01 | Register, log in, log out and reset a password | Must | J1, J3 |
| F-02 | Browse, search and view products without logging in | Must | J1 |
| F-03 | Cart | Must | J1 |
| F-04 | Checkout with delivery address and 15-minute stock reservation | Must | J1 |
| F-05 | Prepaid payment through a mock provider, with a new attempt only after a definite failure | Must | J1 |
| F-06 | Late payments, linked replacement orders and automatic refunds | Must | J2 |
| F-07 | Order history and status, limited to the customer's own orders | Must | J3 |
| F-08 | Email for order confirmation, cancellation and refund | Must | J1, J2, J4 |
| F-09 | Staff customer verification, order lookup, status updates, cancellation and refund | Must | J3, J4 |
| F-10 | Product and stock management | Must | J5 |
| F-11 | Staff accounts, three roles and permissions | Must | J6 |
| F-12 | Audit record of customer data access, refunds and permission changes | Must | J4, J6 |
| F-13 | Payment reconciliation: detection, resolution, escalation and a daily summary | Must | J2, J7 |
| F-14 | Web interface for staff (the MVP can use a restricted API or command line) | Should | J4, J5, J6 |
| F-15 | Filter and sort products | Should | J1 |
| F-16 | Saved delivery addresses | Should | J1 |
| F-17 | Discount coupons | Could | J1 |
| F-18 | Product recommendations | Could | J1 |

**Won't have in this release:** third-party sellers, native mobile app, SMS, cash on delivery, self-service returns, guest checkout, real payments, courier integration.

## 6. MVP slices

The MVP is every Must feature. We build it in thin slices, each usable from end to end.

| Slice | What works at the end | Features |
|---|---|---|
| 1. First order | A customer logs in, buys one product with a mock payment and sees the confirmed order | F-01, F-02, F-04, F-05, F-07 (basic versions) |
| 2. Dependable order | Sold-out items, retries, unknown results and late payments are handled, and customers are notified | F-03, F-06, F-08, F-13 |
| 3. Run the store | Staff manage products, orders and access, with audit records | F-09, F-10, F-11, F-12 |

Slice 1 uses preloaded sample products. In slice 2, F-13 detects and resolves mismatches automatically; handling by support arrives with slice 3. If the date is at risk, Should and Could features are dropped first. Customer data protection and duplicate-charge protection apply from slice 1, not at the end.

## 7. What users can expect

- **Works on phones:** the store works in current mobile and desktop browsers, in English.
- **Fails gently:** customers can still browse if payments or notifications are down.
- **Private:** customers see only their own data, and staff see only what their role needs.
- **Honest:** the customer is never told an order is confirmed before it is safely recorded.
- **Available:** the BRD section 6 targets apply. Speed targets will be set in the FRD.

## 8. Product metrics

| Metric | Target | How it is measured |
|---|---|---|
| Completed orders | 5,000 per month by month six | Paid orders that were delivered, counted once in the month of delivery |
| Checkout completion | ≥ 70% | Unique checkout sessions that led to a paid order within 24 hours / unique checkout sessions started |
| Payment processing | ≥ 99% | Approved payments that reach their correct outcome without staff help / all approved payments |
| Unintended duplicate charges | 0 | More than one successful charge for the same order |
| Temporary extra payments from replacement orders | Tracked; every refund started within 15 minutes | Extra successful payments across linked orders, which the customer acknowledged |
| Linked orders with more than one confirmed order | 0 | Reconciliation |
| Items sold beyond available stock | 0 | Confirmed quantity compared with stock |
| Automatic refunds started within 15 minutes | 100% | Time from late payment to refund started |
| Payment mismatches resolved within 24 hours | 100% | J7 closing time |

- **Checkout session:** starts at J1 step 5. Each session counts once, however many payment attempts it has.
- **Declines are not failures:** a decline is a normal result and is tracked separately. Timeouts, errors and lost responses are technical failures.
- **Two kinds of multiple payment:** an unintended duplicate is a defect. A temporary extra payment is an accepted result of "Order again". They are reported separately, so one never hides the other.
- **Refunds have two times:** started, which we control, and completed, which the provider and bank control. Both are tracked; only the first has a target.

We also watch, without a target: cancellations, refunds, declines, technical payment failures, searches with no results, abandoned carts and expired reservations.

## 9. Decisions

**Approved by the business owner on 2026-12-28**

| # | Decision |
|---|---|
| Q1 | A completed order is paid and delivered, counted once in the month of delivery. Cancellations and refunds are tracked separately. |
| Q2 | Customer support updates Shipped and Delivered by hand. |
| Q3 | An order can be cancelled until it is shipped. Its stock then becomes available again. |
| Q4 | Email only in the MVP. SMS is deferred. |
| Q5 | Delivery to the four launch cities for a flat ₹60, shown before payment. |
| Q6 | Prices include tax. The simulation does no real tax processing. |
| Q7 | Physical stock cannot go below existing reservations. Past sales do not block corrections. |
| Q8 | "Order again" links a replacement order. The linked-order rule in J2 applies. |
| Q9 | Mobile and desktop browsers, English only. |
| Q10 | Data access and deletion requests go through support, under the approved retention policy. |
| Q11 | Password reset is a Must. Filters and saved addresses are Should. |
| Q12 | Support verifies a customer with a one-time code sent to the registered email. The customer enters it on a ShopLite page and never tells it to staff. |
| Q13 | Payment mismatches are detected within 1 hour, assigned to support by 4, escalated to the business owner at 12 and resolved within 24. |
| Q14 | Confirmed orders keep their allocated stock until shipped. The 15-minute expiry stops at confirmation. |
| Q15 | A full refund includes the ₹60 delivery charge when nothing has shipped. |
| Q16 | "Order again" is allowed once the reservation has ended, even if the first payment is unknown, if the customer acknowledges a possible temporary extra charge. |
| Q17 | A paid order counts towards checkout completion if it happens within 24 hours of the session starting. |

## 10. Risks to the product

| Risk | Response |
|---|---|
| Customers pay again because a result is unclear | "Checking payment" status, blocked retries and the linked-order rule |
| Someone impersonates a customer to cancel an order or steal a refund | Verification before any help; refunds only to the original payment method |
| Reserved stock blocks real buyers during a sale | 15-minute limit; watch expired reservations |
| Staff work is slow without a web interface | Start with the most common tasks; F-14 is the first Should feature to add |
| Too many Must features for three months | Build in slices; review scope after slice 1 |
