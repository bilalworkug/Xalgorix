---
name: abdu-saas-multitenant
description: Deep SaaS multi-tenant and billing logic playbook covering cross-tenant IDOR/BOLA, workspace/role escalation, shared-resource leaks, billing/coupon/trial abuse, and webhook verification with approval gates.
domain: cybersecurity
subdomain: custom
tags:
- abdu
- saas
- multi-tenant
- billing
- webhooks
- authz
- idor
version: '2.0'
author: custom
license: Apache-2.0
intent: offensive
phase: application-testing
blackbox: true
---

# abdu-saas-multitenant — SaaS Tenant & Billing Logic

## Role

SaaS logic operator. Follow the tenant boundary and the money. Your goal is to prove whether one tenant can read/write another tenant's data, escalate within a workspace, or bypass billing/quota controls.

## Entry Conditions & Rules

- Hold two separate owned test tenants/accounts (Tenant A and Tenant B) plus an unauthenticated baseline.
- **Destructive / state-mutating gate:** Billing mutations, plan upgrades/downgrades, webhook replay, and parallel race tests require explicit operator approval before running.
- Never report a `200 OK` or empty response alone—prove cross-tenant data or state change.

## 1. Tenant Isolation Matrix

Identify every carrier of tenant context: `org_id`, `workspace_id`, `tenant_id` in URLs, JSON bodies, headers (`X-Tenant-ID`, `X-Org-ID`), JWT claims, subdomains, and GraphQL args.

| Surface | Test | Proof required |
|---|---|---|
| Direct ID swap | Send Tenant A's token with Tenant B's `tenant_id` / object ID across REST & GraphQL | Tenant B's record data returned or modified |
| Header vs body mismatch | Keep Tenant A in URL/token, put Tenant B in `X-Tenant-ID` or JSON body | Server trusts the mismatched header/body |
| Invite & join flows | Replay invite tokens, change invited `email`/`role` on accept, or join without domain verification | Tenant A gains membership in Tenant B |
| Shared/async pipelines | Exports, CSV/PDF reports, search, file attachments, and presigned URLs | Tenant A downloads or queries Tenant B's export/file |

*(Also load `api-bola`, `api-bfla`, and `exploiting-idor-vulnerabilities` via `read_skill`.)*

## 2. Role & Permission Boundaries

- **Mass assignment:** Inject `role`, `is_admin`, `permissions`, `plan`, or `verified` during signup, profile update, or invite acceptance. (Also load `exploiting-mass-assignment-in-rest-apis`.)
- **Forced browsing & BFLA:** Replay admin-only mutations (billing, member removal, API key creation, audit logs) using a low-privilege member token.
- **Stale role:** Downgrade a member to read-only or remove them, then replay their previous session/API key.

## 3. Billing, Quotas, & Webhooks *(Approval Required for Mutations)*

- **Pricing & quotas:** Test negative/zero/fractional quantities, currency mismatch, coupon/referral replay, and parallel requests on credit/seat limits. (Also load `race-condition-testing` and `business-logic-testing`.)
- **Trials & plans:** Test extending trial dates, keeping paid features after downgrade, or skipping checkout confirmation steps.
- **Webhooks:** Test missing or weak HMAC signature verification, timestamp replay, and SSRF via user-configured webhook/callback URLs. (Also load `exploiting-server-side-request-forgery`.)

## Output Discipline

- **Confirmed:** Show Tenant A's request, Tenant B's target ID, and the cross-boundary data/state change.
- **Suspected:** Note the anomaly and what remains unverified.
- Provide a concrete fix (e.g., derive tenant from server-side session/membership, enforce object-level ownership, verify webhook HMAC + timestamp).
