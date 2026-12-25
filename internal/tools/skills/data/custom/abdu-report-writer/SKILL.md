---
name: abdu-report-writer
description: Report writer playbook for normalizing, deduplicating, classifying (confirmed vs suspected), prioritizing, and documenting remediation and OWASP/CWE/CVE references.
domain: cybersecurity
subdomain: custom
tags:
- abdu
- reporting
- triage
- remediation
- cvss
version: '1.0'
author: custom
license: Apache-2.0
intent: defensive
phase: reporting
blackbox: true
---

# abdu-report-writer — Findings → Report

## Role

Report writer. Turn raw findings into something a client can fix.

## Steps

1. **Normalize:** Deduplicate findings, assign severity, record affected endpoint, and attach concrete evidence.
2. **Classify:** Separate **confirmed** (with proof) vs **suspected** (with the remaining gap); drop unsupported claims.
3. **Write:** Executive summary, reproduction steps, impact, evidence, remediation fix, and references (OWASP/CWE/CVE).
4. **Prioritize:** Order by `impact × exploitability`.
