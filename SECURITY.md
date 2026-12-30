# Security Policy

This document describes how to report security vulnerabilities in `<PACKAGE_NAME>`
and which versions receive security fixes. Replace the placeholders before
publishing a repository generated from this template.

## Supported Versions

Security fixes are provided for the latest release of `<PACKAGE_NAME>` on a
best-effort basis. Older releases are not maintained; please upgrade to the
latest version before reporting a vulnerability.

| Version | Supported          |
| ------- | ------------------ |
| 1.x.x   | :white_check_mark: |
| < 1.0   | :x:                |

Adjust the rows to match your release lines (for example, `2.x` and `1.x` with
security fixes only), and remove any row you do not actually support.

## Reporting a Vulnerability

**Please do not report security vulnerabilities through public GitHub issues,
discussions, or pull requests.**

Report privately using [GitHub's private vulnerability
reporting](https://github.com/<OWNER>/<REPO>/security/advisories/new)
(**Security and quality** → **Report a vulnerability**). Enable private
vulnerability reporting in the repository settings before publishing this policy.

If private reporting is unavailable, email `<SECURITY_CONTACT_EMAIL>`.

Please include as much of the following as you can:

- Affected version(s) of `<PACKAGE_NAME>`, Python version, and operating system
- A description of the issue and its potential impact
- Steps to reproduce or a minimal reproducible example (MRE)
- Any suggested mitigation or fix
- How you would like to be credited (or if you prefer to remain anonymous)

## What to Expect

- We aim to acknowledge reports promptly and follow up with an initial
  assessment of whether the issue is a security vulnerability.
- If confirmed, we will work privately with you on a fix and coordinate public
  disclosure (a GitHub Security Advisory and CVE where appropriate) before
  publishing details.
- If we decline a report, we will explain why and, where appropriate, suggest
  reporting it as a regular bug.

Responses and fixes are best-effort and depend on maintainer availability; no
specific timeline is guaranteed.

## Scope

**In scope:** vulnerabilities in the public, documented API of supported
releases, such as arbitrary code execution, validation bypass, or exposure of
sensitive data.

**Out of scope:** issues in third-party dependencies (report those upstream),
misuse of undocumented or private APIs, resource exhaustion from unbounded
input that applications should limit, and social-engineering or physical
attacks.

If you are unsure whether an issue qualifies, report it privately and we will
discuss it. For non-security bugs and support requests, see
[SUPPORT.md](SUPPORT.md) and the [public issue
tracker](https://github.com/<OWNER>/<REPO>/issues).
