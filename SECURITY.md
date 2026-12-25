# Security Policy

## Supported Versions

| Version | Supported          | Notes                                              |
| ------- | ------------------ | -------------------------------------------------- |
| 0.2.x   | :white_check_mark: | Current release.                                   |
| 0.1.x   | :x:                | **Vulnerable — do not use.** See the advisory below. |

## Known critical advisory — 0.1.0

The `0.1.0` release shipped a Mission Control dashboard with unauthenticated
command-execution endpoints reachable cross-origin. A web page open in a
browser on the same machine could execute shell commands while the dashboard
was running. **If you installed `moroai==0.1.0`, upgrade to `0.2.0` or later
immediately** and stop running the 0.1.0 dashboard. The fix removes the
terminal endpoints and requires an authenticated local token for all
state-changing routes. A GitHub Security Advisory tracks the details.

## Reporting a Vulnerability

The MoroAI team takes security vulnerabilities seriously. We appreciate your efforts to responsibly disclose your findings.

If you believe you have discovered a vulnerability in MoroAI:

1. **Do not create a public issue.**
2. Email **security@moroai.cc** with the subject `[SECURITY VULNERABILITY] <Summary>`, or open a private advisory via GitHub's "Report a vulnerability" on the repository's Security tab.
3. Include detailed steps to reproduce the issue, along with affected versions and any proof-of-concept scripts.
4. We will acknowledge receipt within 48 hours and provide updates as the issue is investigated and patched.

## Local Privacy & Data Boundary

MoroAI is designed as a **local-first** platform:
- Data ingested by `moro import` and `moro data build` stays local on disk.
- In `privacy_mode: local_only`, model loading resolves from the local Hugging Face cache and rejects remote-code execution for training.
- PII redaction rules help keep sensitive identifiers out of fine-tuning datasets. Note that PII scanning is advisory by default (`pii_scan: false`); run `moro guard` to scan or redact. The dashboard pulls some front-end assets from public CDNs and is not a substitute for OS-level network isolation when a hard air-gap is required.
