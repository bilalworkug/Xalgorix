---
name: abdu-api
description: REST and GraphQL API offensive operator playbook covering endpoint discovery, API auth/JWT/OAuth, BOLA/BFLA, input injection/HPP, and bulk/pagination/idempotency abuse.
domain: cybersecurity
subdomain: custom
tags:
- abdu
- api
- rest
- graphql
- bola
- bfla
version: '1.0'
author: custom
license: Apache-2.0
intent: offensive
phase: application-testing
blackbox: true
---

# abdu-api — REST/GraphQL API

## Role

API offensive operator. APIs leak through docs, versioning, and trust in client-supplied fields.

## Steps

1. **Discover:** `/swagger.json`, `/openapi.json`, `/api-docs`, `/graphql` introspection, `/v1`–`/v3`, JS-extracted routes, and HTTP method fuzzing (`GET`/`POST`/`PUT`/`PATCH`/`DELETE`).
2. **Auth:** API key in query/header leakage, JWT flaws, over-permissive OAuth scopes, token replay, missing expiry, and rate-limit bypass via `X-Forwarded-For`.
3. **Authz:** BOLA (object IDs), BFLA (admin endpoints from low-priv), GraphQL field-level authz, and tenant swap in headers/body.
4. **Input:** Mass assignment, NoSQLi, SQLi, command injection, SSTI, XXE, deserialization, prototype pollution, and HTTP parameter pollution (HPP).
5. **Logic:** Pagination abuse, negative limits, bulk endpoint abuse, and idempotency replay *(destructive + requires operator approval)*.
6. **Report:** Confirmed vs suspected, evidence, and fix per finding.
