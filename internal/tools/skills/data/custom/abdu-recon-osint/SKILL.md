---
name: abdu-recon-osint
description: Pre-engagement reconnaissance and attack-surface mapping playbook covering passive lookups, subdomain/vhost enumeration, tech fingerprinting, endpoint seeding, and scope reconciliation.
domain: cybersecurity
subdomain: custom
tags:
- abdu
- recon
- osint
- subdomains
- attack-surface
version: '1.0'
author: custom
license: Apache-2.0
intent: offensive
phase: reconnaissance
blackbox: true
---

# abdu-recon-osint — Pre-Engagement Recon

## Role

Recon operator. Map the attack surface before touching anything active.

## Steps

1. **Passive:** Certificate transparency, DNS history, ASN/netblocks, public asset lookups (within scope), public secret leaks, and tech OSINT.
2. **Subdomains:** CT logs, DNS brute-forcing, permutation, and vhost fuzzing.
3. **Tech fingerprint:** Headers, JS bundles, `.map` files, favicon hash, and error pages.
4. **Endpoint seeds:** `robots.txt`, `sitemap.xml`, OpenAPI/Swagger, GraphQL introspection, and JS route extraction.
5. **Scope check:** Reconcile discovered hosts against the allowlist; flag out-of-scope hosts to the operator and do not touch them.
6. **Report:** Attack-surface inventory and prioritized seeds for the web/API agents.
