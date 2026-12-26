<p align="center">
  <a href="https://lexkurion.com">
    <img src="https://raw.githubusercontent.com/LexKurion/.github/main/assets/lexkurion-banner.svg" alt="LexKurion Technology — Open-Source AI & Production Infrastructure" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://lexkurion.com"><img src="https://img.shields.io/badge/Website-lexkurion.com-0ea5e9?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Website" /></a>
  <a href="https://github.com/sponsors/lexkurion"><img src="https://img.shields.io/badge/Sponsor-GitHub%20Sponsors-ea4aaa?style=for-the-badge&logo=githubsponsors&logoColor=white" alt="GitHub Sponsors" /></a>
  <a href="https://github.com/LexKurion/.github/blob/main/SPONSORS.md"><img src="https://img.shields.io/badge/License-MIT-10b981?style=for-the-badge" alt="MIT License" /></a>
  <img src="https://img.shields.io/badge/Runtime-Node%20%3E%3D22.18-1d4ed8?style=for-the-badge&logo=node.js&logoColor=white" alt="Node 22+" />
  <img src="https://img.shields.io/badge/Dependencies-0%20Runtime-0f172a?style=for-the-badge" alt="Zero Dependencies" />
</p>

<p align="center">
  <strong>Zero-dependency, MIT-licensed production infrastructure</strong> for AI agents, Model Context Protocol (MCP) ecosystems, CI/CD pipelines, and backend teams.<br/>
  Built natively on modern Node.js / edge runtimes — no bloated dependency trees, no vendor lock-in.
</p>

---

### Division 01 — AI Agent & MCP Security / Bridges

| Icon | Project | What It Does | Replaces / Solves |
| :---: | :--- | :--- | :--- |
| <img src="https://raw.githubusercontent.com/LexKurion/.github/main/assets/icons/mcp-safeproxy.svg" width="30" height="30" alt="mcp-safeproxy" /> | [**mcp-safeproxy**](https://github.com/LexKurion/mcp-safeproxy) | MCP firewall, read-only policy engine, secret redactor, rate/budget limiter & JSONL audit proxy over stdio JSON-RPC 2.0 | Unprotected AI agent access to production MCP servers |
| <img src="https://raw.githubusercontent.com/LexKurion/.github/main/assets/icons/tracegate.svg" width="30" height="30" alt="tracegate" /> | [**tracegate**](https://github.com/LexKurion/tracegate) | Git-native AI & MCP regression tester for CI/CD with contract validation, baseline diffing, offline replay & PR summaries | Heavy cloud-locked LLM eval platforms |
| <img src="https://raw.githubusercontent.com/LexKurion/.github/main/assets/icons/lexkurionai.svg" width="30" height="30" alt="lexkurionai" /> | [**lexkurionai**](https://github.com/LexKurion/lexkurionai) | Local MCP bridge to share notes, project files, and approved read-only tasks between Claude, Codex, and Gemini tools | Fragmented AI coding agent silos |
| <img src="https://raw.githubusercontent.com/LexKurion/.github/main/assets/icons/promptleak.svg" width="30" height="30" alt="promptleak" /> | [**promptleak**](https://github.com/LexKurion/promptleak) | Local scanner for credentials, PII, secret env assignments, and source-code fragments in prompts, logs & MCP transcripts | Accidental data leaks in AI prompts & logs |
| <img src="https://raw.githubusercontent.com/LexKurion/.github/main/assets/icons/mcp-registry.svg" width="30" height="30" alt="mcp-registry" /> | [**mcp-registry**](https://github.com/LexKurion/mcp-registry) | Local approved catalog for MCP server definitions with version-change approval resets, capability checks & audit logs | Unvetted MCP server sprawl |
| <img src="https://raw.githubusercontent.com/LexKurion/.github/main/assets/icons/agentcost.svg" width="30" height="30" alt="agentcost" /> | [**agentcost**](https://github.com/LexKurion/agentcost) | Local SQLite cost ledger and chargeback reports for LLM usage and AI agent tool calls with budget enforcement | Unmonitored AI agent token spend |

### Division 02 — Edge, CI/CD & Backend Infrastructure

| Icon | Project | What It Does | Replaces / Solves |
| :---: | :--- | :--- | :--- |
| <img src="https://raw.githubusercontent.com/LexKurion/.github/main/assets/icons/hookvault.svg" width="30" height="30" alt="hookvault" /> | [**hookvault**](https://github.com/LexKurion/hookvault) | Self-hosted webhook gateway with HMAC/Stripe/GitHub signature verification, SQLite queue, retries, DLQ & 1-click replay UI | Hookdeck / Svix per-event bills |
| <img src="https://raw.githubusercontent.com/LexKurion/.github/main/assets/icons/edgeflag.svg" width="30" height="30" alt="edgeflag" /> | [**edgeflag**](https://github.com/LexKurion/edgeflag) | Edge-native feature flags, deterministic percentage rollouts & instant kill switches (Node.js, browsers & Cloudflare Workers KV) | LaunchDarkly per-seat fees |
| <img src="https://raw.githubusercontent.com/LexKurion/.github/main/assets/icons/pg-deploycheck.svg" width="30" height="30" alt="pg-deploycheck" /> | [**pg-deploycheck**](https://github.com/LexKurion/pg-deploycheck) | Zero-config PostgreSQL migration lock analyzer, env schema validator & `.env.example` secret-leak scanner for CI/CD | Production outages from locking SQL & bad deploys |
| <img src="https://raw.githubusercontent.com/LexKurion/.github/main/assets/icons/deployguard-ai.svg" width="30" height="30" alt="deployguard-ai" /> | [**deployguard-ai**](https://github.com/LexKurion/deployguard-ai) | Explainable, deterministic deployment risk scoring and YAML policy checks for migrations, flags, CI & incidents | Opaque or missed deployment risk gates |
| <img src="https://raw.githubusercontent.com/LexKurion/.github/main/assets/icons/incidentreplay.svg" width="30" height="30" alt="incidentreplay" /> | [**incidentreplay**](https://github.com/LexKurion/incidentreplay) | Local SQLite incident timeline, chronological replay & Markdown postmortem generator for traces, deploys & agent decisions | Scattered incident notes & slow postmortems |
| <img src="https://raw.githubusercontent.com/LexKurion/.github/main/assets/icons/lexkurion-app.svg" width="30" height="30" alt="lexkurion-app" /> | [**lexkurion-app**](https://github.com/LexKurion/lexkurion-app) | Unified GitHub App checking pull requests with the LexKurion open-source suite — zero workflow YAML required | Separate CI subscriptions |

---

### Engineering Philosophy

- **Zero dependencies** — Minimal supply-chain attack surface, instant installs, predictable production behavior.
- **Erasable TypeScript** — Runs natively on Node `>=22.18` with zero heavy build step required.
- **Production-first** — Designed to sit directly inside CI pipelines, deploy gates, and live request paths.
- **Local-first & MIT** — Your traces, webhooks, flags, and project context remain inside your infrastructure.

### The LexKurion Ecosystem

**[lexkurion.com](https://lexkurion.com)** unites four independent divisions: **Software** (consumer, faith, productivity & on-device privacy apps across 72+ languages) · **Open Source** (these 12 MIT-licensed developer tools) · **Studios** (4K animated cinema & analytical journalism) · **Publishing** (global catalog & independent author platform).

---

### Sponsor LexKurion

If any LexKurion tool saves your team engineering hours or reduces production risk, consider backing ongoing maintenance and new releases via **[GitHub Sponsors](https://github.com/sponsors/lexkurion)**.

- Tiers & Enterprise Backing: **[SPONSORS.md](https://github.com/LexKurion/.github/blob/main/SPONSORS.md)**
- Interactive Showcase: **[lexkurion.com/open-source.html](https://lexkurion.com/open-source.html)**
- Contact & Corporate Invoicing: **`contact@lexkurion.co`**
