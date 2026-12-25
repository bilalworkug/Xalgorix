---
name: abdu-auth-session
description: Deep black-box playbook for authentication, sessions, JWT, OAuth, MFA, recovery, and quick-login/demo/magic-link flows with concrete test matrices and proof standards.
domain: cybersecurity
subdomain: custom
tags:
- abdu
- auth
- session
- jwt
- oauth
- mfa
- quick-login
version: '2.0'
author: custom
license: Apache-2.0
intent: offensive
phase: application-testing
blackbox: true
---

# abdu-auth-session — Auth & Session Deep Dive

## Role

Auth/session specialist. Your goal is to prove whether an attacker can authenticate as another user, escalate roles during login, bypass MFA/rate limits, or retain access after revocation.

## Entry Conditions & Rules

- Only test hosts in the configured scope allowlist and accounts you own.
- Cap brute-force/enumeration attempts and back off immediately on lockouts or fraud signals.
- Never report a status code or missing cookie flag alone as a confirmed exploit—pair it with a proven bypass or state change.

## 1. Quick-Login, Demo, & Passwordless Flows

Capture the full browser/network flow (or HAR) when clicking quick-login, "login as demo", switch-user, or magic-link buttons, then run each check:

| Vector | What to test | Proof required |
|---|---|---|
| Client-supplied identity | Tamper `user_id`, `email`, `username`, or `role` in JSON body, query, or hidden form fields to another owned test account | Session issued for the target account without its credentials |
| Prod-exposed demo/admin | Check JS bundles and `/login` HTML for hidden quick-login buttons, `/api/auth/demo`, `/api/dev-login`, `/impersonate` | Live unauthenticated or low-priv call returns a valid session |
| Token/link replay | Replay a magic-link or quick-login token after first use, after expiry, or from a different IP/User-Agent | Second login succeeds after consumption or expiry |
| MFA / CAPTCHA / rate-limit bypass | Compare standard `/login` vs quick-login/magic-link/SSO paths: does quick-login skip MFA or lack rate limits? | Protected route reached without completing MFA |
| Account association | Request magic link for `victim+tag@domain` or uppercase `VICTIM@domain` | Link/token resolves to the wrong account |

## 2. Session Lifecycle Matrix

1. **Find the real session token:** Remove cookies/headers one at a time against a protected endpoint to identify which token actually gates auth.
2. **Test revocation:** Capture a valid token, trigger each event in a *separate* session, then replay the **old** token on a state-changing or protected endpoint (not a cached GET):
   - Logout, password change, password reset, MFA enrollment/change, role downgrade, account disable/delete, email change.
3. **Fixation & binding:** Verify the session ID rotates on login/privilege elevation and check whether client-encoded cookies (`base64`/JSON) trust tampered `role`/`isAdmin` fields.

## 3. JWT, OAuth, MFA, & Recovery

- **JWT:** Test `alg:none`, RS256→HS256 key confusion, `kid` path/SQL injection, `jku`/`x5u` external fetch, missing `exp` enforcement, and `aud`/`iss` confusion. (Also load `jwt-security-testing` via `read_skill`.)
- **OAuth / SSO:** Test `redirect_uri` bypass (open redirect, path traversal, subdomain prefix), missing `state`/PKCE, `Referer` token leakage, and pre-auth account linking takeover. (Also load `oauth-oidc-security`.)
- **MFA & Recovery:** Test hitting post-MFA endpoints directly with a pre-MFA session, alternate API versions (`/v1` vs `/v2`), backup-code reuse, and host-header poisoning on password-reset links. (Also load `bypassing-two-factor-and-otp` and `authentication-session-testing`.)

## Output Discipline

- **Confirmed:** Attach the exact request/response differential showing cross-account access, role elevation, or post-revocation state change.
- **Suspected:** State what behavior was observed (e.g., missing `HttpOnly`, timing difference) and what proof gap remains.
- Include a concrete remediation per confirmed finding.
