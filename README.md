# Otomi

> **AI Automation Specialist Studio** — A local-first, zero-cloud desktop platform built for AI automation consultants, agency builders, and workflow engineers.

---

## Why Otomi?

AI Automation Specialists typically juggle 10–30 client accounts across Make.com, n8n, and custom Python scripts. Their biggest time sinks and operational risks are:
1. **Lost Blueprints & Workflow Sprawl:** Scenarios are scattered across client workspaces and random JSON exports.
2. **Client Credential Leaks:** API keys and webhook secrets stored in plaintext `.env` files or Notion notes.
3. **Unpaid Hours Documenting:** Agonizing over writing client SOPs, manual setup guides, and drawing flowcharts.

**Otomi solves this locally on your Windows machine with zero server bills.**

---

## Core Capabilities

### 1. Unified Blueprint Hub
- Drag & Drop ingestion of **Make.com scenario JSONs**, **n8n workflow JSONs**, and **Python / Node automation scripts**.
- Automatic node parser extracts triggers, services, and execution paths.
- Generates interactive **Mermaid.js** architecture flowcharts.

### 2. Client-Isolated Secret Vault
- Encrypted with **AES-256-GCM** using **PBKDF2** (100,000 iterations) directly in-memory via the native Web Crypto API.
- Filter secrets by Client (OpenAI Keys, Twilio Auth Tokens, Supabase Secrets, Webhook endpoints).
- Single-click copy with clipboard clearing.
- **100% Local-First:** Your clients' keys never leave your PC.

### 3. AI-Powered Auto-Documentation & SOP Studio (BYOK)
- **Bring Your Own Key (BYOK):** Connect directly to **Google Gemini**, **OpenAI**, **Groq**, **Anthropic**, or local **Ollama**.
- 1-Click generation of production-ready Client Standard Operating Procedures (SOPs).
- Exports to **Clean Markdown**, **Standalone HTML**, or **Print-to-PDF**.

---

## Quickstart

### Development Mode (Web/Browser Preview)
```bash
# Install dependencies
npm install

# Run live development server
npm run dev
```
Navigate to `http://localhost:1420` in your browser.

### Desktop App (Tauri v2)
Ensure the Rust toolchain (`rustup`) is installed:
```bash
# Install Tauri CLI
cargo install tauri-cli --version "^2.0.0"

# Run native desktop window
cargo tauri dev

# Build standalone Windows installer (.msi / .exe)
cargo tauri build
```

---

## Tech Stack (Zero Infrastructure Cost)
- **Shell:** Tauri v2 (Rust)
- **Frontend:** React 18 + TypeScript + Tailwind CSS
- **Visuals:** Mermaid.js + Lucide Icons
- **Cryptography:** Native Web Crypto API (SubtleCrypto: AES-GCM + PBKDF2)
- **Persistence:** Local Storage / SQLite with complete JSON export & restore
