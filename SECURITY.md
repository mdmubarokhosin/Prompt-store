# Security Policy

## Scope

This repository is a **Markdown-only prompt collection**. It contains documentation, prompts and committed media files. It ships no executable application code, runs no servers, and stores no user data — so its attack surface is correspondingly small. Reports in the following areas are in scope:

- Malicious or misleading content (e.g. a prompt or document containing injection instructions aimed at AI coding agents, hidden credential-harvesting instructions, or obfuscated harmful payloads).
- Committed files that should never be published: secrets, API keys, tokens, private configuration, or personal data.
- Supply-chain concerns: the repository's single GitHub Actions workflow (`.github/workflows/markdown-validation.yml`), which uses Python's standard library only and pulls no third-party packages.
- Compromised links: any referenced external asset that has been hijacked or repurposed (the prompts hot-link CDN assets such as images.higgs.ai, Google Fonts and jsDelivr; we cannot continuously monitor those providers).

Out of scope: the behaviour of the *pages the prompts describe* — those are instructions for your own local builds, not software published here. Vulnerabilities you discover while building a page from a prompt belong in that project's context, not this repository's security process.

## Reporting a Vulnerability

**Preferred: use GitHub's private vulnerability reporting.** Open the repository's **Security** tab and use *Report a vulnerability*. This notifies the maintainer privately and keeps details out of public view until a fix is in place.

If private reporting is unavailable for any reason, open a regular issue **without reproducing the harmful payload or secret in the issue text** — describe the location (file and rough section) and the nature of the problem, and the maintainer will follow up privately.

**Please do not:**

- Open a public issue containing secrets, exploit details, or prompt-injection payloads.
- Test injection techniques against third-party services referenced by the prompts.

## What to Include

- File path and, if possible, line or section.
- Nature of the problem (leaked credential, prompt-injection content, workflow risk, hijacked link).
- How you verified it, without exposing sensitive values (redact keys/tokens).
- Any suggested remediation.

## Response Process

1. The maintainer acknowledges the report as soon as practicable.
2. If confirmed, the offending content is removed or fixed promptly, and all commits or releases that included it are identified.
3. If a leaked secret was involved, it must be **revoked by its owner immediately** — removal from git history does not invalidate it.
4. A `CHANGELOG.md` entry records the fix without reproducing sensitive details.

## Handling Secrets You Find Here

If you believe you have found a credential in this repository, do not use it, copy it, or share it. Report it through the process above. The Prompt Store's audit (see `PROJECT_AUDIT_REPORT.md`) found **no secrets, credentials, tokens, or private configuration files** at the time of the 2026-12-18 reorganization, and the validation workflow guards against accidental additions.

## Policy Notes

- No private security contact address (email or external channel) is published for this repository; the GitHub-native reporting process above is the official channel. Do not invent or trust any other contact claiming to be the maintainer.
- The repository's license status is documented in the [README](README.md#license-and-credits).
