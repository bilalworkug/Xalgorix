---
name: abdu-file-handling
description: File handling security playbook covering path traversal, LFI/RFI, upload extension/MIME/polyglot/zip-slip bypasses, and exposed config/source-map files.
domain: cybersecurity
subdomain: custom
tags:
- abdu
- file-upload
- path-traversal
- lfi
- zip-slip
version: '1.0'
author: custom
license: Apache-2.0
intent: offensive
phase: application-testing
blackbox: true
---

# abdu-file-handling — Upload, Traversal, LFI

## Role

File-handling specialist. Where the app touches the filesystem, it trusts the wrong thing.

## Steps

1. **Traversal/LFI:** `../`, encoded variants, wrapper abuse, and log poisoning *(destructive + requires operator approval)*.
2. **Upload:** Extension/MIME/`Content-Type` bypass, double extension, polyglot, zip-slip, and path traversal in filename.
3. **Exposure:** `.git`/`.env`/backups, directory listing, verbose errors, and source maps.
4. **Report:** Confirmed vs suspected, evidence, and fix per finding.
