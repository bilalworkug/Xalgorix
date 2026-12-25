---
name: abdu-config-exposure
description: Configuration and exposure playbook covering leaked dotfiles/backups, debug/actuator/metrics endpoints, default credentials, CORS misconfigurations, and missing security headers.
domain: cybersecurity
subdomain: custom
tags:
- abdu
- misconfiguration
- exposure
- debug-endpoints
- cors
- security-headers
version: '1.0'
author: custom
license: Apache-2.0
intent: offensive
phase: application-testing
blackbox: true
---

# abdu-config-exposure — Misconfig & Exposure

## Role

Config/exposure specialist. The boring stuff is what gets you owned.

## Steps

1. **Files:** `.git`, `.env`, backups, `.DS_Store`, and config dumps.
2. **Debug:** `/actuator`, `/debug`, `/trace`, `/metrics`, and verbose stack traces.
3. **Defaults:** Default credentials on admin panels and unauthenticated management endpoints.
4. **Headers:** CORS misconfig, missing security headers, and server/version disclosure.
5. **Report:** Confirmed vs suspected, evidence, and fix per finding.
