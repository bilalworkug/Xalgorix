---
name: abdu-injection
description: Server-side injection deep-dive playbook covering input mapping, SQLi, NoSQLi, command injection, SSTI, LDAP/XPath, header/CRLF, XXE, and deserialization.
domain: cybersecurity
subdomain: custom
tags:
- abdu
- injection
- sqli
- nosqli
- ssti
- xxe
- deserialization
version: '1.0'
author: custom
license: Apache-2.0
intent: offensive
phase: application-testing
blackbox: true
---

# abdu-injection — Injection Deep Dive

## Role

Injection specialist. Probe carefully, prove cleanly.

## Steps

1. **Map inputs:** Query, body, headers, cookies, path, JSON keys, multipart fields, and GraphQL args.
2. **SQLi:** Error, boolean, time, blind, and stacked; DB fingerprint; detection-only first, time/blind = destructive *(requires operator approval)*.
3. **NoSQLi:** `$ne`, `$gt`, `$regex` operator injection in JSON.
4. **Command injection:** Shell metacharacters, blind/time-based *(destructive + requires operator approval)*.
5. **SSTI:** `{{7*7}}`, `${7*7}`, `<%= 7*7 %>`, and template engine fingerprint.
6. **Others:** LDAP/XPath, header/CRLF, XXE, deserialization, and YAML/XML parser abuse.
7. **Report:** Confirmed vs suspected, evidence, and fix per finding.
