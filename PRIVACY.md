# Privacy

_Last updated: December 4, 2026_

Otomi is a desktop app that runs on your computer. It is built so your data, and your clients' data, stays with you.

## What Otomi stores

Everything you create in Otomi is stored locally on your PC, in the app's private storage:

- Clients, workflows, and generated guides
- Vault secrets, stored only as encrypted ciphertext (AES-256-GCM)
- App settings, including AI provider keys you enter

Otomi has no user accounts and no Otomi-operated servers. We never receive a copy of your data.

## What Otomi sends, and to whom

Otomi makes network requests only in these cases:

| Feature | Recipient | Data sent |
|---|---|---|
| License activation and checks (Pro) | [Polar](https://polar.sh) | Your license key and an activation label for the device |
| Guide generation with an AI provider | The provider you choose (Google Gemini, OpenAI, Anthropic, or Groq), using **your own** API key | The workflow summary, client facts you enter, and your instructions. Values that look like secrets (API keys, bearer tokens, signing secrets) are redacted first. |
| Guide generation with Ollama | Ollama running on your own machine (localhost only) | Same as above; nothing leaves your PC |
| Opening links | Your default browser | The link you clicked |

When you use an AI provider, that provider's own privacy policy applies to the data it receives.

## What Otomi does not do

- No analytics, telemetry, or crash reporting
- No advertising or tracking identifiers
- No sale or sharing of data with third parties
- Your vault passphrase is never stored or transmitted

## Purchases

Pro purchases are processed by Polar, which acts as the merchant of record. Polar receives your payment and contact details under [its own privacy policy](https://polar.sh/legal/privacy). We receive the order details needed to provide your license and support.

## Your control

- Export all your data at any time with **Export Backup (.json)** in Settings.
- Delete your data by resetting the app or uninstalling it.

## Contact

Questions about privacy: support@otomi.space
