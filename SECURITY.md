# Security Policy

## Security Posture

**HELIX Origin Release Hub** is the public display of HELIX Origin app releases: mirrored release notes (slug-prefixed tags) and the official support hub. By design:

- This repository contains **no binaries and no application code** — downloads live in the App Catalogue; GitHub releases here carry notes only.
- The sync workflow runs with least-privilege permissions (`contents: write` only on the sync job, for release creation and README link refreshes) and short-lived tokens from CI secrets — values are never printed or committed.
- No secret values, tokens, or credentials are ever tracked in this repository (`*.pfx`, `*.key`, `*.p12`, `*.keystore`, `.env*` are gitignored), and the sync never logs token material.
- Release notes are copied verbatim from the catalogue source releases; editing notes here does not change the shipped artifacts.

## Reporting a Vulnerability

If you discover a security flaw — such as a workflow leaking a token, a secrets-handling gap, or unsafe handling of mirrored content — please report it responsibly:

- Open a **Private Security Advisory** on [GitHub Security Advisories](https://github.com/HELIX-Origin-Dev/Release-Hub/security/advisories/new).
- Do not publicly disclose vulnerabilities before a fix is published.
- Include the workflow or script involved, reproduction steps, and expected vs. actual behavior.
