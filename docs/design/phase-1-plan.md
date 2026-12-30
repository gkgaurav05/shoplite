# ShopLite Phase 1 — design delivery plan

**Status:** Proposed, v0.1 — 2026-12-30. No production infrastructure or Jira work is authorized by this document.

## Baseline

Requirements: [BRD v0.2](../brd.md), [PRD v0.3](../prd.md), [FRD v0.4](../frd.md) on the default branch, referenced at the start of this design. FRD blob 72bafbcf48231c41eb7dd68809ca0d817f128245. The owner has approved the FR-061 eligibility-clock amendment in conversation, but the documents have not yet been updated. The current merged acceptance criterion remains 15 minutes after provider success; we must not quietly mark it satisfied by a different clock. The separate requirements amendment must land before finalizing refund timing contracts and tests.

The project builds an educational implementation with a mock provider and synthetic data; production cost estimates are planning, not a spending authorization. Phase 0 is complete per the owner. The walkthrough is useful for understanding, not acceptance-test evidence.

## Delivery sequence

| Increment | Complete review deliverable | Review criterion |
|---|---|---|
| 1 — boundaries | [Service boundary and ownership design](service-boundaries.md), [requirement ownership](requirement-ownership.csv), [naming ADR](../adr/0001-naming-conventions.md), [boundary ADR](../adr/0002-service-boundaries.md) | Every requirement has a lead owner, stock has one writer, no cross-service SQL, identity/support/audit/reconciliation have a home |
| 2 — contracts and consistency | Versioned OpenAPI contracts; event catalog and JSON schemas; state machines, transaction and crash-point specification, idempotency rules, saga/reconciliation and refund clock; schema constraints and migration plan | Contracts validate, every state transition maps to the FRD, duplicate/late/concurrent paths have explicit outcomes; FR-061 amendment incorporated after merge |
| 3 — platform and DR | Local topology and AWS architecture; region options, recovery protocol including pre-acknowledgment evidence, fenced failover/failback, per-resource cost model and sensitivity analysis | Compare 60m/5m mandatory and proposed 15m/1m targets; no permanent loss; show realistic cost, including secondary region and regional failure/latency trade-offs |
| 4 — security | Threat model, trust boundaries, role/action matrix and workload permissions; OIDC provider evaluation; CI/CD trust and signature admission; privacy/retention decision record | Every SEC and ABU maps to control and test; no production data or AWS credentials accessed |
| 5 — evidence plan and final review | Requirement-to-design-to-test matrix, PRD slice mapping, SLO/alert/rollout design and drills, remaining ADRs, owner decision log and one-page summary | No orphan requirements or tests, no unresolved blocking design choices, all changes reviewed |

Increment 1 establishes ownership, not a complete saga, deployable code or final topology. Subsequent PRs will be small and reviewed separately. Do not begin Phase 2 until the design is approved; the acceptance tests are run in implementation/testing phases, not claimed by design documents.

## Decisions for the owner

| Decision | Recommendation / default | When |
|---|---|---|
| FR-061 refund clock | Accept documented approved change to start on refund eligibility, aligned with FR-065; owner provides requirements PR, engineering reviews | Before increment 2 is finalized |
| Regional targets | Keep mandatory 60m recovery, up to 5m temporarily missing, zero permanent loss. Evaluate 15m/1m as stretch; do not select on cost guesses | Increment 3 |
| Production budget | Compare options against ₹30,000/month; approve any excess only after a rate-based cost estimate and assumptions | Increment 3 |
| AWS authorization | Owner must confirm organization-approved account, budget and both regions before any resource creation. Local development needs no AWS authorization | Before phase 3 account guardrails/phase 7 resources |
| Retention / deletion | Owner and privacy/compliance representative approve specific retention and deletion rules, including recovery records and backups | Before production, SEC-017 |
| Identity provider | Engineering evaluates local and AWS provider options against FR-001–003, FR-110–111, SEC-005–006, SEC-012 and SEC-027 (not just login functionality). No paid provider commitment yet | Increment 4 |

Routine decisions are proposed in ADRs rather than requested from owner one by one. No decision changes an approved requirement. Any approval of this design PR is not an AWS cost authorization or production privacy-policy approval.

## Review and evidence

The CSV in this increment is an ownership index generated from the FRD rows, not a claim that a requirement is implemented or tested. Subsequent increments add exact design sections and verification references. At the phase gate, review every ID and its acceptance criterion and require an approved design package. Implement unit and integration tests beside feature code in Phase 4; execute the comprehensive tests in Phase 5 and the operational drills in later phases.

## Phase 1 exit checklist

- [ ] Owner reviews service boundaries, IAM ownership and ADRs.
- [ ] All API/event contracts and failure-state protocols reviewed.
- [ ] Threat model links every security and abuse requirement.
- [ ] Costed architecture and DR selection approved; zero-permanent-order-loss mechanism specified and reviewed.
- [ ] Requirement-to-design-to-test index complete; phase/slice allocation agreed.
- [ ] Review evidence and plain-language summary with three understanding questions supplied.
