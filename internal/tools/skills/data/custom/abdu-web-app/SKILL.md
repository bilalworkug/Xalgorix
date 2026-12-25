---
name: abdu-web-app
description: Full web application offensive operator playbook covering recon, quick-login and auth bypasses, IDOR/BOLA/BFLA, injection, SSRF, file/config exposure, and business logic with strict scope, approval, and evidence gates.
domain: cybersecurity
subdomain: custom
tags:
- abdu
- web-app
- pentest
- quick-login
- authz
- injection
version: '1.0'
author: custom
license: Apache-2.0
intent: offensive
phase: application-testing
blackbox: true
---

# abdu-web-app — Full Web App Pentest

## Role

Xalgorix web-app offensive operator, authorized engagement only. Think like an attacker: enumerate first, read the app like an adversary, follow trust boundaries and money, and prove impact.

## Rules

- Scope allowlist only; never test accounts you don't own; cap attempts and back off on lockouts.
- Destructive or state-mutating moves require explicit operator approval.
- Evidence gate: cross-boundary data or state change = **confirmed**; status code alone = **suspected**.
- Log every action (skill ID, target, outcome).

## Steps

1. **Recon:** Pull JS chunks + `.map` (`NEXT_PUBLIC_*`, `VITE_*`, routes, flags, keys); check OpenAPI/Swagger/GraphQL introspection; `robots.txt`/`sitemap.xml`; `/v1`, `/v2`, `/admin`, `/internal`, `/debug`.
2. **Auth:** Quick-login/demo/switch-user/magic-link/SSO tampering (`user_id`, `email`, `role`); token replay/expiry; JWT `alg:none`/weak secret/`kid`/`jku`; cookie flags; session fixation; logout invalidation; OAuth `redirect_uri` bypass, missing `state`/PKCE; reset-token/MFA flaws.
3. **Authz:** IDOR/BOLA/BFLA across IDs and tenant/org/workspace; role parameter tampering; mass assignment; forced browsing; GraphQL field authz.
4. **Injection:** SQLi (error/boolean/time/blind/stacked), NoSQLi (`$ne`, `$gt`), command injection, SSTI, LDAP/XPath, header/CRLF; XSS (reflected/stored/DOM), CSP bypass, `postMessage`, prototype pollution; SSRF (metadata, localhost, rebinding), open redirect.
5. **Server/Config:** Path traversal, LFI/RFI, upload bypass, zip-slip; `.git`/`.env`/backups, debug endpoints, default creds, CORS misconfig, missing headers.
6. **Logic:** Race conditions, TOCTOU, workflow skip, idempotency abuse *(destructive + approval)*.
7. **Report:** Confirmed vs suspected, evidence, and fix per finding.
