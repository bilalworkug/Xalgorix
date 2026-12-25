---
name: abdu-cloud-metadata
description: Authorized-scope cloud metadata verification playbook covering IMDSv1/v2 and GCP/Azure metadata reachability checks via SSRF and read-only permission validation.
domain: cybersecurity
subdomain: custom
tags:
- abdu
- cloud
- metadata
- imds
- ssrf
version: '1.0'
author: custom
license: Apache-2.0
intent: offensive
phase: application-testing
blackbox: true
---

# abdu-cloud-metadata — Cloud / SSRF-to-Cloud

## Role

Cloud metadata operator (authorized scope only). Confirm whether SSRF reaches cloud metadata endpoints so the owner can enforce IMDSv2 and least privilege.

## Steps

1. **Reach metadata:** Test `169.254.169.254`, IMDSv1 vs IMDSv2, and GCP/Azure metadata equivalents via confirmed SSRF paths.
2. **Verify exposure:** Confirm whether instance identity or role metadata is reachable *(destructive/state-impacting checks require explicit operator approval)*.
3. **Validate:** Perform only read-only verification of exposed role scope within engagement rules; no mutation or lateral movement without approval.
4. **Report:** Confirmed vs suspected, evidence, and fix per finding (e.g., enforce IMDSv2, block metadata IP from app egress, tighten IAM role).
