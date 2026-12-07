# Security Policy

Otomi stores client credentials, so we take security reports seriously.

## Supported versions

Only the latest release receives security fixes. Please update to the newest version from [Releases](https://github.com/zxsuie/otomi-releases/releases/latest) before reporting.

| Version | Supported |
|---|---|
| Latest release | Yes |
| Older releases | No |

## Reporting a vulnerability

**Please do not open a public GitHub issue for security problems.**

Report privately by either:

- Using GitHub's [private vulnerability reporting](https://github.com/zxsuie/otomi-releases/security/advisories/new), or
- Emailing **support@otomi.space** with the subject line `SECURITY`.

Please include:

- The Otomi version and Windows version
- What you found and its impact
- Steps to reproduce, or a proof of concept
- Whether you would like to be credited

## What to expect

- Acknowledgement within **3 business days**
- An initial assessment within **10 business days**
- A fix or mitigation timeline once the issue is confirmed
- Credit in the release notes if you want it

Please give us reasonable time to release a fix before sharing details publicly.

## Scope

In scope:

- The Otomi desktop app and its installers published in this repository
- Vault encryption, secret handling, and clipboard clearing
- Secret redaction before AI requests
- License activation and deep-link handling

Out of scope:

- Third-party services (Polar, AI providers) and their own vulnerabilities
- Attacks that require an already compromised machine or administrator access
- SmartScreen warnings caused by unsigned installers (a known limitation)

## How Otomi protects your data

- Vault secrets are encrypted with **AES-256-GCM**, using a key derived from your master passphrase with **PBKDF2-SHA-256 at 600,000 iterations** and a random salt and IV per secret.
- The master passphrase is never stored or transmitted.
- Copied secrets are cleared from the clipboard after 30 seconds.
- Values that look like secrets are redacted before any prompt is sent to an AI provider.
- Ollama connections are limited to your own machine.
- There is no Otomi backend, no telemetry, and no account system.
