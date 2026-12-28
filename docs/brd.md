# ShopLite: Business Requirements Document

**Status:** Draft for review | **Version:** 0.2 | **Date:** 2026-12-28 | **Author:** Gaurav

## 1. Business problem and model

Retailers that sell through large marketplaces have little control over the customer relationship or the shopping experience. Shoppers, in turn, lose trust in smaller stores when orders go missing, charges are duplicated or order status is unclear.

ShopLite is an online store that sells our own inventory directly to shoppers and earns revenue from product sales. Its promise is dependable ordering: every successful payment leads to a confirmed, trackable order or, in exceptional cases, a full refund.

## 2. Goals (by month six)

| Goal | Target |
|---|---|
| Completed orders | 5,000 per month (about ₹60 lakh gross sales) |
| Paid orders / unique checkout sessions started | ≥ 70% |
| Approved payments processed without technical failure | ≥ 99%; every exception traced and resolved |

## 3. Audience and stakeholders

- **Customers:** shoppers in Pune, Mumbai, Bengaluru and Delhi buying lifestyle products, accessories and household items.
- **Business owner:** approves scope, budget and targets.
- **Staff:** catalog manager, customer support, administrator.
- **Privacy/compliance representative:** approves data policy with the owner.
- **Engineering:** delivers and operates the platform.

## 4. Scope

| MVP | After MVP | Out of scope for now |
|---|---|---|
| Registration and login | Festival-level capacity | Third-party sellers |
| Catalog (500–1,000 products) and search | Recommendations | Native mobile app |
| Ordering and prepaid payment | Discount coupons | Cash on delivery |
| Order history, status and confirmations | Advanced release automation | Self-service returns |
| Staff-assisted cancellations and refunds | | |
| Automatic refund, started within 15 minutes, when a late payment cannot become an order | | |
| Customers can access only their own orders and personal information | | |
| Restricted, audited staff access | | |

## 5. Constraints

- **Timeline:** commercial MVP within three months. If the date is at risk, features are cut before security or order reliability.
- **Budget:** ₹30,000 per month for production infrastructure. This is a starting point; increases need a costed justification.
- **Learning implementation:** ShopLite is a simulated business. The version we build uses a mock payment provider and never processes real money. It follows a separate 18-week learning roadmap, not the three-month commercial deadline.
- **Data:** no card numbers, CVVs or PINs are collected or stored. Applicable Indian data protection law must be met.

## 6. Resilience targets

| Scenario | Mandatory | Proposed, not approved |
|---|---|---|
| Monthly availability | 99.9% | |
| Application instance failure | Recover in 1 min, no orders lost | |
| Availability zone failure | Recover in 5 min, no orders lost | |
| Regional failure | Recover in 60 min, up to 5 min of orders temporarily missing | 15 min and 1 min |
| Data corruption or accidental deletion | Business data can be restored to a point before the fault; targets set in the FRD | |

In every scenario, no acknowledged order is permanently lost and no customer is charged twice. Payments are reconciled within 24 hours, and a refund never silently replaces an acknowledged order. Regional recovery is tested before launch.

**Decision (business owner, 2026-12-28):** regional outages count towards the 99.9% availability target. The owner accepts that a 60-minute regional recovery can meet its own target and still cause that month's availability target to be missed, because 99.9% allows about 43 minutes in a 30-day month.

## 7. Risks

| Risk | Response |
|---|---|
| Resilience costs more than the budget | Compare costed options before design approval |
| Festival outage: potential gross sales exposure of up to ₹36 lakh in the busiest hour (3,000 orders × ₹1,200), not a guaranteed loss | No major campaign until the peak load test passes |
| Demand is lower or higher than estimated | Scale with demand; review targets using real data |
| Customer data is exposed or misused, including one customer seeing another's data | Customers limited to their own data, role-based staff access, audit records, synthetic data in testing |
| Three months is too short for the MVP | Protect must-haves; defer the rest |

## 8. Assumptions

- Average order value is ₹1,200.
- Orders per day: 100 at launch, 1,000 after one year, 2,000 in the high-growth case and 20,000 at festival peak.
- The three months start when this document is approved.

These are planning estimates, not validated figures.

## 9. Open decisions

| Decision | Owner | Needed by |
|---|---|---|
| Adopt the stronger regional targets? | Business owner | Design approval |
| Recovery targets for data corruption or accidental deletion | Business owner | FRD approval |
| Data retention and deletion policy | Business owner and privacy representative | Production launch |
