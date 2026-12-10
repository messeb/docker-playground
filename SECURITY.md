# Security Policy

## Scope

This repository contains **demo and learning environments**. The examples are intentionally small and are **not production-ready**. Default passwords, self-signed certificates, and development-only settings are part of the demos and are documented as such.

Reports are still welcome when an example:

- contains a real secret, token, or private key that should not be in the repository,
- ships an insecure default that contradicts the example's own security claims (for example the `secure-docker-container` or `secret-handover` projects), or
- includes a vulnerable dependency pinned at a version with a known, exploitable issue.

## Supported versions

Only the current state of the `main` branch is maintained.

## Reporting a vulnerability

**Please do not open a public issue for security problems.**

Report privately via [GitHub Private Vulnerability Reporting](https://github.com/messeb/docker-playground/security/advisories/new).

Please include:

- the affected project folder and file(s),
- steps to reproduce,
- the potential impact, and
- a suggested fix, if you have one.

You can expect an acknowledgement within 7 days. Confirmed issues will be fixed on `main`, and the reporter will be credited unless they prefer otherwise.

## Security practices for contributors

- Never commit real credentials. Use `.env.example` files with placeholder values for anything sensitive.
- Keep the Dependabot alerts for this repository enabled.
- Prefer pinned image tags and minimal base images.
