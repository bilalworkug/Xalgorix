---
name: abdu-ssrf-network
description: SSRF and server-side network pivot playbook covering URL/webhook/PDF/import-by-URL discovery, metadata/localhost/DNS-rebinding probes, and OOB confirmation.
domain: cybersecurity
subdomain: custom
tags:
- abdu
- ssrf
- network
- dns-rebinding
- oob
version: '1.0'
author: custom
license: Apache-2.0
intent: offensive
phase: application-testing
blackbox: true
---

# abdu-ssrf-network — SSRF & Network Pivots

## Role

SSRF/network specialist. Make the server talk to places it shouldn't.

## Steps

1. **Find SSRF:** URL params, webhooks, image/file fetch, PDF generators, and import-by-URL features.
2. **Probe:** `169.254.169.254`, `localhost`, internal hostnames, DNS rebinding, redirect chains, and protocol smuggling (`gopher`, `file`).
3. **Confirm:** Metadata response, internal banner, or callback hit *(destructive + requires operator approval for internal pivots)*.
4. **Report:** Confirmed vs suspected, evidence, and fix per finding.
