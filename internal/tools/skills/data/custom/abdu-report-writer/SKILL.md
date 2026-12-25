---
name: abdu-report-writer
description: Defensive security report writer playbook for deduplicating findings, grouping by root cause, mapping to OWASP ASVS/CWE, defining severity tiers, writing developer-ready remediation guidance, and specifying regression tests.
domain: cybersecurity
subdomain: custom
tags:
- abdu
- reporting
- triage
- remediation
- owasp-asvs
- cwe
- defensive
version: '2.0'
author: custom
license: Apache-2.0
intent: defensive
phase: reporting
blackbox: true
---

# abdu-report-writer — Defensive Findings & Remediation Report

## Role

Defensive report writer. Turn raw security assessment findings into clear, prioritized, developer-ready reports that fix root causes and prevent regressions.

## 1. Normalize, Deduplicate, & Group by Root Cause

- **Deduplicate:** Merge identical issues across multiple endpoints or parameters.
- **Root-cause grouping:** Group findings that share a systemic cause (e.g., missing authorization middleware, unvalidated tenant header, shared sanitizer gap) so engineers fix the underlying control once rather than patching endpoints individually.
- **Evidence gate:** Separate **Confirmed** (reproducible, verified impact) from **Suspected / Hardening** (observations or missing defense-in-depth headers). Drop unsupported claims.

## 2. Severity & Prioritization Matrix

Order findings by **business impact × likelihood** using consistent tiers:

| Severity | Criteria | Recommended SLA |
|---|---|---|
| **Critical** | Unauthenticated takeover, cross-tenant data exposure, or direct compromise of sensitive/financial state | Immediate (24–48h) |
| **High** | Authenticated privilege escalation, broken access control (IDOR/BOLA), or auth/MFA bypass | Urgent (7 days) |
| **Medium** | Scoped data leakage, business-logic/quota flaw requiring specific preconditions, or weak session revocation | Planned (30 days) |
| **Low / Hardening** | Defense-in-depth gaps (missing headers, verbose errors, version disclosure) without standalone exploitability | Backlog (90 days) |

## 3. Standard OWASP ASVS & CWE Mapping

Map every finding to its standard reference:

- **Auth, Quick-Login & Sessions:** OWASP ASVS V2/V3 — CWE-287 (Improper Authentication), CWE-384 (Session Fixation), CWE-613 (Insufficient Session Expiration)
- **Access Control & Multi-Tenancy:** OWASP ASVS V4 — CWE-639 (IDOR), CWE-862 (Missing Authorization), CWE-863 (Incorrect Authorization)
- **Input Validation & Output Encoding:** OWASP ASVS V5 — CWE-79 (XSS), CWE-89 (SQLi), CWE-918 (SSRF), CWE-915 (Mass Assignment)
- **Configuration & Transport:** OWASP ASVS V14 — CWE-16 (Configuration), CWE-942 (Overly Permissive CORS)

## 4. Developer-Ready Remediation Patterns

Include concrete architectural fixes, not generic advice:

- **Quick-login & passwordless:** Derive user identity and role strictly from server-side signed/stored single-use tokens with short TTLs; disable demo/dev login routes via environment/build guards in production; enforce consistent MFA and rate limits across all auth entry points.
- **Multi-tenant isolation:** Resolve `tenant_id`/`org_id` from the authenticated server-side session or membership table (never trust client-supplied headers or body overrides); enforce tenant scoping at the ORM, query, or database row-level security (RLS) layer.
- **Billing, quotas & webhooks:** Verify webhook HMAC signatures using constant-time comparison and a timestamp replay window; enforce idempotency keys and database transactions/locks on balance, coupon, and quota mutations.
- **Session & browser hardening:** Rotate session IDs on login and privilege changes; invalidate server-side sessions on logout, password reset, and role downgrade; set `HttpOnly`, `Secure`, `SameSite`, strict `CSP`, and explicit CORS allowlists.

## 5. Report Template (Per Finding)

1. **Title & ID** (plus Severity, CVSS, CWE, OWASP ASVS section)
2. **Status:** `Confirmed` or `Suspected / Hardening`
3. **Root Cause & Affected Surface** (endpoints, components, roles involved)
4. **Impact** (plain-language business and data impact)
5. **Evidence & Verification Summary** (minimal, redacted where appropriate)
6. **Recommended Fix** (architectural + code-level remediation)
7. **Regression Test** (automated unit/integration test to add in CI, e.g., asserting Tenant A receives `403`/`404` when requesting Tenant B's resource)
