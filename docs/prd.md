# ShopLite: Product Requirements Document

**Status:** Draft for review | **Version:** 0.1 | **Date:** 2026-12-28 | **Author:** Gaurav | **Source:** [BRD v0.2](brd.md)

## 1. Purpose

This document describes what ShopLite does for its users and what the MVP includes. The BRD explains why we are building it. The FRD will turn each feature here into numbered, testable requirements.

Items marked **(proposed)** are not in the BRD and need the business owner's approval. They are collected in section 9.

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
| 5 | Enters a delivery address and reviews the total | Price changed: the new price, which she must accept before continuing |
| 6 | Continues to payment; her items are reserved for 15 minutes | Last item just sold: which item is unavailable. She is not charged |
| 7 | Pays before the reservation ends | Declined or payment service down: she can retry until the reservation ends |
| 8 | Sees "Order confirmed" with an order number | Result unknown: "We are checking your payment. Do not pay again." |
| 9 | Receives a confirmation message | Message fails: the order stays confirmed and appears in her order history |

Pressing "Pay" twice, refreshing the page or losing the connection never creates a second order or a second charge. Retrying does not extend the 15 minutes.

### J2. Payment arrives after the reservation ends (Asha)

1. The payment succeeds, but the 15 minutes have passed.
2. If Asha already has a confirmed replacement order, the late payment is refunded.
3. Otherwise, if every item is still available, the order is confirmed at the original price.
4. If any item is unavailable, the order is not confirmed and a full refund is started automatically.
5. Asha is told which outcome applies. Refunds start within 15 minutes; how soon the money arrives depends on her bank.

A replacement order is one Asha starts from the unpaid order using "Order again", which links the two **(proposed)**. Buying the same items separately does not count as a replacement.

### J3. Track an order (Asha)

1. Asha logs in and opens her order history. She sees only her own orders.
2. She opens an order and sees its items, total, delivery address, payment result and current status.
3. If something is wrong, she sees how to contact support, with her order number ready to quote.

### J4. Cancel and refund an order (Meera)

1. A customer contacts support with an order number.
2. Meera finds the order and sees its status and payment result, but never card details.
3. She cancels the order, if it has not been shipped **(proposed)**, and starts the refund with a reason.
4. The customer sees the new status and receives a message.
5. The system records who viewed the order, who refunded it, when and why. A repeated request does not refund twice.

### J5. Manage the catalog (Rohan)

1. Rohan adds a product, or changes its details, price or stock.
2. The change appears in the store. Orders already placed keep their original price.
3. He cannot reduce stock below the quantity already reserved or sold **(proposed)**.
4. He cannot see customer orders or personal information.

### J6. Manage staff access (Vikram)

1. Vikram creates a staff account and gives it a role.
2. He removes access when someone leaves, and it stops working promptly.
3. Every permission change is recorded.
4. His role does not let him see orders or issue refunds by default.

## 4. Order statuses

| Status shown to the customer | Meaning |
|---|---|
| Awaiting payment | Items are reserved and payment is not complete |
| Checking payment | Payment was attempted and its result is not yet known |
| Confirmed | Payment succeeded and the order is safely recorded |
| Shipped, Delivered **(proposed)** | Updated by staff; no courier integration in the MVP |
| Not completed | Payment failed or the reservation ended |
| Cancelled | Support cancelled a confirmed order |
| Refund in progress, Refunded | Shown alongside a cancelled or uncompleted order |

Every successful payment always has one traceable outcome: confirmed order, refund pending, refunded or reconciliation required.

## 5. Features and priorities

| ID | Feature | Priority | Journeys |
|---|---|---|---|
| F-01 | Register, log in, log out and reset a password | Must | J1, J3 |
| F-02 | Browse, search and view products without logging in | Must | J1 |
| F-03 | Cart | Must | J1 |
| F-04 | Checkout with delivery address and 15-minute stock reservation | Must | J1 |
| F-05 | Prepaid payment through a mock provider, with safe retry | Must | J1 |
| F-06 | Late-payment handling and automatic refund | Must | J2 |
| F-07 | Order history and status, limited to the customer's own orders | Must | J3 |
| F-08 | Order confirmation, cancellation and refund messages | Must | J1, J2, J4 |
| F-09 | Staff order lookup, cancellation and refund | Must | J4 |
| F-10 | Product and stock management | Must | J5 |
| F-11 | Staff accounts, three roles and permissions | Must | J6 |
| F-12 | Audit record of customer data access, refunds and permission changes | Must | J4, J6 |
| F-13 | Daily payment reconciliation report for staff | Must | J2, J4 |
| F-14 | Web interface for staff (the MVP can use a restricted API or command line) | Should | J4, J5, J6 |
| F-15 | Filter and sort products | Should | J1 |
| F-16 | Saved delivery addresses | Should | J1 |
| F-17 | Discount coupons | Could | J1 |
| F-18 | Product recommendations | Could | J1 |

**Won't have in this release:** third-party sellers, native mobile app, cash on delivery, self-service returns, guest checkout, real payments, courier integration.

## 6. MVP slices

The MVP is every Must feature. We build it in thin slices, each usable from end to end.

| Slice | What works at the end | Features |
|---|---|---|
| 1. First order | A customer logs in, buys one product with a mock payment and sees the confirmed order | F-01, F-02, F-04, F-05, F-07 (basic versions) |
| 2. Dependable order | Sold-out items, retries, unknown results and late payments are handled, and customers are notified | F-03, F-06, F-08, F-13 |
| 3. Run the store | Staff manage products, orders and access, with audit records | F-09, F-10, F-11, F-12 |

Slice 1 uses preloaded sample products. If the date is at risk, Should and Could features are dropped first. Customer data protection and duplicate-charge protection apply from slice 1, not at the end.

## 7. What users can expect

- **Works on phones:** the store works in mobile and desktop browsers **(proposed)**.
- **Fails gently:** customers can still browse if payments or notifications are down.
- **Private:** customers see only their own data, and staff see only what their role needs.
- **Honest:** the customer is never told an order is confirmed before it is safely recorded.
- **Available:** the BRD section 6 targets apply. Speed targets will be set in the FRD.

## 8. Product metrics

| Metric | Target | How it is measured |
|---|---|---|
| Completed orders | 5,000 per month by month six | Confirmed orders not later cancelled or refunded **(proposed)** |
| Checkout completion | ≥ 70% | Paid orders / unique checkout sessions started (J1, step 5) |
| Payment processing | ≥ 99% | Approved payments that reach their correct outcome without staff help |
| Duplicate charges or orders | 0 | Reconciliation report |
| Items sold beyond available stock | 0 | Confirmed quantity compared with stock |
| Automatic refunds started within 15 minutes | 100% | Time from late payment to refund start |
| Payments reconciled within 24 hours | 100% | Reconciliation report |

We will also watch, without a target yet: searches with no results, abandoned carts, expired reservations and declined payments. These explain why checkout completion moves.

## 9. Questions for the business owner

| # | Question | Proposed answer |
|---|---|---|
| Q1 | What counts as a "completed" order? | Confirmed and not later cancelled or refunded |
| Q2 | Who updates orders to Shipped and Delivered? No current role covers it. | Customer support, by hand, in the MVP |
| Q3 | Until when can a confirmed order be cancelled? | Until it is shipped; its stock is then made available again |
| Q4 | How are customers notified? | Email only in the MVP; SMS later |
| Q5 | Where do we deliver, and is there a delivery charge? | The four launch cities; one flat charge shown before payment |
| Q6 | Do prices include tax? | Yes, prices shown include tax |
| Q7 | Can staff reduce stock below what is reserved or sold? | No |
| Q8 | How is a replacement order identified? | "Order again" links it to the unpaid order |
| Q9 | Which devices and languages do we support? | Current mobile and desktop browsers; English only |
| Q10 | How do customers ask for a copy or deletion of their data? | Through support, once the retention policy is approved |
| Q11 | Do you approve the features added beyond the BRD: password reset, product filters and saved addresses? | Yes; password reset is a Must, the other two are Should |

## 10. Risks to the product

| Risk | Response |
|---|---|
| Customers pay again because a result is unclear | "Checking payment" status, clear wording and duplicate protection |
| Reserved stock blocks real buyers during a sale | 15-minute limit; watch expired reservations |
| Staff work is slow without a web interface | Start with the most common tasks; F-14 is the first Should feature to add |
| Too many Must features for three months | Build in slices; review scope after slice 1 |
