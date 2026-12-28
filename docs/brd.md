# ShopLite: Business Requirements Document

**Status:** Draft for review | **Version:** 0.1 | **Date:** 2026-12-28 | **Author:** Gaurav

## 1. Business problem and model

Retailers that sell through large marketplaces have little control over the customer relationship or the shopping experience. Shoppers, in turn, lose trust in smaller stores when orders go missing, charges are duplicated or order status is unclear.

ShopLite is an online store that sells our own inventory directly to shoppers and earns revenue from product sales. Its promise is dependable ordering: every paid order is honoured and can be tracked.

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
| Restricted, audited staff access | | |

## 5. Constraints

- **Timeline:** MVP within three months. If the date is at risk, features are cut before security or order reliability.
- **Budget:** ₹30,000 per month for production infrastructure. This is a starting point; increases need a costed justification.
- **Data:** no card numbers, CVVs or PINs are collected or stored. Applicable Indian data protection law must be met.

## 6. Resilience targets

| Scenario | Mandatory | Proposed, not approved |
|---|---|---|
| Monthly availability | 99.9% | |
| Application instance failure | Recover in 1 min, no orders lost | |
| Availability zone failure | Recover in 5 min, no orders lost | |
| Regional failure | Recover in 60 min, up to 5 min of orders temporarily missing | 15 min and 1 min |

In every scenario, no acknowledged order is permanently lost and no customer is charged twice. Payments are reconciled within 24 hours, and a refund never silently replaces an acknowledged order. Regional recovery is tested before launch.

## 7. Risks

| Risk | Response |
|---|---|
| Resilience costs more than the budget | Compare costed options before design approval |
| Festival outage: up to ₹36 lakh in sales during the busiest hour (3,000 orders × ₹1,200) | No major campaign until the peak load test passes |
| Demand is lower or higher than estimated | Scale with demand; review targets using real data |
| Customer data is exposed or misused | Role-based access, audit records, synthetic data in testing |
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
| Does a regional outage count towards 99.9%? A 60-minute recovery exceeds the 43 minutes it allows. | Business owner | FRD approval |
| Data retention and deletion policy | Business owner and privacy representative | Production launch |
