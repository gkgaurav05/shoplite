# ADR-0001 — ShopLite resource and repository naming

- **Status:** Recorded — naming pattern already agreed in project handoff; additional service names proposed in ADR-0002.
- **Date:** 2026-12-30
- **Related requirements:** SEC-018, SEC-019, SEC-023, SEC-030, NFR-020, NFR-028.

## Context and decision

Use lowercase hyphenated names with `shoplite-<env>-<component>` for environment-specific infrastructure. Three repositories separate application, deployment approval and infrastructure privileges.

| Entity | Naming |
|---|---|
| Application repository | shoplite |
| GitOps repository | shoplite-gitops |
| Infrastructure repository | shoplite-infra |
| Environments | local, dev, prod, dr |
| Service folders | services/catalog, services/orders, services/payments, services/identity, services/notifications, services/web |
| Test double | services/mock-provider |
| ECR repository | shoplite/catalog, shoplite/orders, shoplite/payments, shoplite/identity, shoplite/notifications, shoplite/mock-provider |
| EKS and VPC | shoplite-dev (or shoplite-prod, shoplite-dr) |
| Namespaces | shoplite-dev, shoplite-prod, shoplite-dr, argocd, monitoring as appropriate |
| RDS instance | shoplite-dev-pg; separate logical databases and scoped roles catalog, orders, payments, identity, notifications, mock_provider |
| SNS topic | shoplite-dev-order-events; additional domain topics per contract |
| SQS queue / dead letter | shoplite-dev-notifications, shoplite-dev-notifications-dlq |
| IAM | shoplite-dev-gha-ecr-push; shoplite-dev-orders; equivalent identity per service |
| S3 web bucket | shoplite-dev-web-<account-id> |
| Terraform state bucket | shoplite-tfstate-<account-id> |
| ADR files | docs/adr/0001-naming-conventions.md and sequential four-digit IDs |
| Jira | ShopLite; key still pending owner confirmation, do not create anything |

Every taggable AWS resource receives Project=shoplite, Environment=<env>, ManagedBy=terraform. Names comply with individual AWS service character and uniqueness constraints; globally unique names include approved account ID and region where required, never hard-coded private account details in public examples. Production resources cannot reuse development credentials or accidental resource names. No IAM trust solely on a name; explicitly scope repo/branch, workload and resource identifiers.

## Alternatives and consequences

A single repository for everything reduces administration but couples application CI to deployment and infrastructure privileges. Separate repos permit restricted CI and independent deployment approval (SEC-018/019). A global name without environment is ambiguous for teardown and cost allocation. The chosen pattern increases setup and access-policy management, but improves identity tracing, cost tags and safe isolation.

Verify conventions in Phase 3 (repository skeleton) and Phase 7 (reviewed Terraform tags, names and roles); no resources exist or are approved merely because named here.
