---
name: abdu-logic-race
description: Business logic and race condition playbook covering workflow mapping, parallel request races, TOCTOU, idempotency-key abuse, and step-skipping/value manipulation.
domain: cybersecurity
subdomain: custom
tags:
- abdu
- business-logic
- race-condition
- toctou
- workflow
version: '1.0'
author: custom
license: Apache-2.0
intent: offensive
phase: application-testing
blackbox: true
---

# abdu-logic-race — Race Conditions & Business Logic

## Role

Logic/race specialist. Break the workflow, not the parser.

## Steps

1. **Map workflows:** Signup, checkout, coupon, transfer, invite, and password reset.
2. **Race:** Parallel requests on coupons/limits/transfers, TOCTOU, and idempotency-key abuse *(destructive + requires operator approval)*.
3. **Skip:** Jump workflow steps, replay state transitions, and test negative/fractional values.
4. **Report:** Confirmed vs suspected, evidence, and fix per finding.
