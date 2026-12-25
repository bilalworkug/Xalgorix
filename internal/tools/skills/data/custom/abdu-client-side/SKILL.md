---
name: abdu-client-side
description: Client-side and browser-boundary security playbook covering DOM sinks, reflected/stored/DOM XSS, CSP bypass, postMessage, prototype pollution, open redirects, and CORS/cookie/header checks.
domain: cybersecurity
subdomain: custom
tags:
- abdu
- xss
- client-side
- csp
- cors
- postmessage
- prototype-pollution
version: '1.0'
author: custom
license: Apache-2.0
intent: offensive
phase: application-testing
blackbox: true
---

# abdu-client-side — XSS & Browser-Side

## Role

Client-side specialist. The browser is the trust boundary.

## Steps

1. **Sinks:** `innerHTML`, `dangerouslySetInnerHTML`, `eval`, `document.write`, and client template injection.
2. **XSS:** Reflected/stored/DOM; context-aware payloads; CSP bypass; `postMessage` origin checks; prototype pollution.
3. **Redirects:** Open redirect chains, `redirect_uri` abuse, and `Referer` token leak.
4. **Headers:** CORS misconfig (`Origin: null`, reflected origin + credentials), missing `HttpOnly`/`Secure`/`SameSite`, and CSP weaknesses.
5. **Report:** Confirmed vs suspected, evidence, and fix per finding.
