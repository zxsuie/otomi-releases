<div align="center">

<img src="assets/banner.svg" alt="Otomi: local-first automation handover workspace" width="100%" />

<br />

**Turn Make.com, n8n, and script workflows into client-ready handover guides.**<br />
Keep every client's API keys in an isolated vault that never leaves your PC.

<br />

[Watch the interactive demo](https://app.supademo.com/demo/cmxt1xbq1000ht10j1tfmtoot?utm_source=link)

[![Download for Windows](https://img.shields.io/badge/Download-Windows%20installer-FB7228?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/zxsuie/otomi-releases/releases/latest)

[![Latest release](https://img.shields.io/github/v/release/zxsuie/otomi-releases?style=flat-square&color=050505&label=latest)](https://github.com/zxsuie/otomi-releases/releases/latest)
![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011%20(x64)-050505?style=flat-square)
[![Downloads](https://img.shields.io/github/downloads/zxsuie/otomi-releases/total?style=flat-square&color=050505)](https://github.com/zxsuie/otomi-releases/releases)

</div>

---

## Why Otomi

If you build automations for clients, the build is only half the job. The other half is the handover: explaining what the workflow does, documenting how to run and fix it, and keeping track of a dozen sets of client API keys.

Otomi is a desktop workspace for that second half.

- **Import** a Make.com or n8n export, or a Python / Node script, and get a parsed flowchart of triggers, steps, and connected services.
- **Generate** a handover guide for the client in minutes, in the style they need.
- **Store** each client's keys in their own encrypted vault, on your machine only.

## Features

<table>
<tr>
<td width="50%" valign="top">

### Blueprint Hub
Drop in a Make.com scenario JSON, an n8n workflow JSON, or a Python / Node script. Otomi extracts the trigger, every step, and each connected service, and draws the workflow as a flowchart.

</td>
<td width="50%"><img src="assets/screenshot-blueprints.jpg" alt="Blueprint Hub" /></td>
</tr>
<tr>
<td width="50%"><img src="assets/screenshot-doc-studio.jpg" alt="Doc Studio" /></td>
<td width="50%" valign="top">

### Doc Studio
Write handover guides in four styles: **team playbook**, **executive brief**, **quick card**, and **tech spec**. Use your own Gemini, OpenAI, Anthropic, or Groq key, a local Ollama model, or the built-in offline generator. Secrets are redacted before any prompt is sent. Export to Markdown, HTML, PDF, or Word.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Client Vault
Group credentials by client and encrypt them with AES-256-GCM. Your master passphrase is never stored. Copied secrets are wiped from the clipboard after 30 seconds.

</td>
<td width="50%"><img src="assets/screenshot-vault.jpg" alt="Client Vault" /></td>
</tr>
</table>

<p align="center"><img src="assets/screenshot-overview.jpg" alt="Otomi overview" width="100%" /></p>

## Free and Pro

Otomi is free to use with limits. Pro is a one-time purchase, not a subscription.

| | Free | Pro |
|---|:---:|:---:|
| Price | \$0 | **\$49 once** |
| Clients | 1 | Unlimited |
| Workflows | 3 | Unlimited |
| Handover guides | 5 | Unlimited |
| Vault secrets | 5 | Unlimited |
| Markdown, HTML, PDF export | Yes | Yes |
| Word (.docx) export | | Yes |
| Your agency branding on guides | | Yes |
| "Prepared with Otomi" footer | Yes | Removed |
| Devices per license | | 3 |

Sample clients included on first launch do not count toward Free limits.

**[Get Otomi Pro](https://buy.polar.sh/polar_cl_iAZ9uzxaXSCTvzVQaPRwkQu7nuYoBh2PXYfao2BWcY2)**. Payments are handled by Polar. Refunds are available within 14 days of purchase.

## Install

1. Download the latest `.msi` (recommended) or `.exe` installer from [Releases](https://github.com/zxsuie/otomi-releases/releases/latest).
2. Run the installer and follow the prompts.
3. Launch Otomi from the Start menu. A short setup guide walks you through your first workflow.

**Requirements:** Windows 10 or 11 (64-bit) and Microsoft Edge WebView2, which is preinstalled on Windows 11 and installed automatically if missing.

> [!NOTE]
> **"Windows protected your PC"?** Otomi installers are not yet code-signed, so Windows SmartScreen may show this prompt for a new release. Click **More info**, then **Run anyway**. Only do this for files downloaded from this repository's Releases page. You can confirm a download is genuine by checking its SHA-256 hash against the one listed in the release notes:
>
> ```powershell
> Get-FileHash .\Otomi-Space-Setup-0.1.0.msi -Algorithm SHA256
> ```

### Activating Pro

After checkout, your `OTOMI-...` license key appears right on the confirmation screen with one-click copy and an **Open Otomi & Activate** button. You can also paste the key into **Settings**. Polar emails your receipt/invoice and Portal link rather than the raw key itself — your license key stays available anytime in the [Polar customer portal](https://polar.sh/otomi/portal) under **Orders -> Benefits**.

## Privacy

Otomi has no account system, no Otomi servers, and no telemetry. Your clients, workflows, guides, and vault live on your PC.

Otomi connects to the internet only to:

| When | Where | What is sent |
|---|---|---|
| You activate or check a Pro license | Polar | Your license key |
| You generate a guide with an AI provider | The provider you choose, with your own key | The workflow summary and your instructions, with detected secrets redacted |
| You use Ollama | Your own machine (localhost) | Nothing leaves your PC |

Full details in [PRIVACY.md](PRIVACY.md).

## FAQ

<details>
<summary><b>Is there a macOS or Linux version?</b></summary>
<br />
Not yet. Otomi currently supports Windows 10 and 11 (64-bit) only.
</details>

<details>
<summary><b>Do I need an AI key?</b></summary>
<br />
No. The built-in offline generator works without one. An AI key (or a local Ollama model) gives you richer, more tailored guides.
</details>

<details>
<summary><b>Where is my data stored, and how do I back it up?</b></summary>
<br />
On your PC, inside the app's local storage. In <b>Settings</b>, use <b>Export Backup (.json)</b> to save everything to a file, and <b>Restore Backup</b> to load it later or on another machine. Vault secrets stay encrypted in the backup.
</details>

<details>
<summary><b>What happens if I forget my vault passphrase?</b></summary>
<br />
Your secrets cannot be recovered. The passphrase is never stored or sent anywhere. You can reset the vault and add your keys again.
</details>

<details>
<summary><b>Can I use Pro on more than one computer?</b></summary>
<br />
Yes, one license activates on up to 3 devices.
</details>

<details>
<summary><b>How do I update?</b></summary>
<br />
Download the newest installer from Releases and run it. Your data is kept.
</details>

## Support

- **Bugs and feature requests:** [open an issue](https://github.com/zxsuie/otomi-releases/issues/new/choose)
- **Billing, licenses, and anything else:** support@otomi.space
- **Security issues:** please do not open a public issue. See [SECURITY.md](SECURITY.md).

Join the [Otomi Community on Discord](https://discord.gg/9NqkW47PdU) to report bugs, request features, and swap Make/n8n/Zapier handover tips with other builders.

---

<p align="center">
<sub>Otomi is proprietary software. Use of the app is governed by the <a href="EULA.md">End User License Agreement</a>.<br />This repository hosts releases and support only; source code is not published.</sub>
</p>
