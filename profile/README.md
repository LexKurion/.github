# LexKurion

Open-source **zero-dependency production infrastructure** for AI agents, CI/CD pipelines, and modern backend teams.

Every tool in the LexKurion suite is MIT-licensed, runs natively on modern Node.js / edge runtimes with zero bloated dependencies, and solves one high-risk production problem or replaces an overpriced SaaS subscription.

## Open-Source Suite

| Project | What It Does | Replaces / Solves |
| :--- | :--- | :--- |
| [**mcp-safeproxy**](https://github.com/LexKurion/mcp-safeproxy) | MCP firewall, read-only policy engine, secret redactor, rate/budget limiter & JSONL audit proxy over stdio JSON-RPC 2.0 | Unprotected AI agent access to production MCP servers |
| [**tracegate**](https://github.com/LexKurion/tracegate) | Git-native AI & MCP regression tester for CI/CD with contract validation, baseline diffing, offline replay & GitHub Actions summaries | Heavy cloud-locked LLM eval platforms |
| [**hookvault**](https://github.com/LexKurion/hookvault) | Self-hosted webhook gateway with HMAC/Stripe/GitHub signature verification, SQLite durable queue, retries, DLQ & 1-click replay dashboard | Hookdeck / Svix per-event bills |
| [**edgeflag**](https://github.com/LexKurion/edgeflag) | Edge-native feature flags, deterministic percentage rollouts & instant kill switches (Node.js, browsers & Cloudflare Workers KV) | LaunchDarkly per-seat fees |
| [**pg-deploycheck**](https://github.com/LexKurion/pg-deploycheck) | Zero-config PostgreSQL migration lock analyzer, env schema validator & `.env.example` secret-leak scanner for CI/CD | Production outages from locking SQL & bad deploys |
| [**lexkurionai**](https://github.com/LexKurion/lexkurionai) | Local MCP bridge to share notes, files, and approved read-only tasks between Claude, GPT/Codex, and Gemini tools | Fragmented AI coding agent workflows |
| [**promptleak**](https://github.com/LexKurion/promptleak) | Local scanner for credentials, PII, secret env assignments, and source-code fragments in prompts, logs, and MCP transcripts | Accidental data leaks in AI prompts & logs |
| [**agentcost**](https://github.com/LexKurion/agentcost) | Local SQLite cost ledger and chargeback reports for LLM usage and AI agent tool calls with budget enforcement | Unmonitored AI agent token spend |
| [**deployguard-ai**](https://github.com/LexKurion/deployguard-ai) | Explainable, deterministic deployment risk scoring and YAML policy checks for migrations, flags, CI, and incidents | Opaque or missed deployment risk gates |
| [**mcp-registry**](https://github.com/LexKurion/mcp-registry) | Local approved catalog for MCP server definitions with version-change approval resets, capability checks & SQLite/JSONL audit logs | Unvetted MCP server sprawl |
| [**incidentreplay**](https://github.com/LexKurion/incidentreplay) | Local SQLite incident timeline, chronological replay, and Markdown postmortem generator for traces, deploys & agent decisions | Scattered incident notes & slow postmortems |
| [**lexkurion-app**](https://github.com/LexKurion/lexkurion-app) | Companion application repository for the LexKurion open-source suite | — |

## Philosophy

- **Zero dependencies:** Smaller supply-chain attack surface, instant installs, predictable performance.
- **Erasable TypeScript:** Native Node 22.18+ / 26+ TypeScript execution with no build step required.
- **Production-first:** Built to sit in CI pipelines, deploy gates, and live request paths.
- **Local-first & self-hostable:** Your traces, webhooks, and flags stay in your infrastructure.

## Links

- Website: [lexkurion.com](https://lexkurion.com)
- Contact: `contact@lexkurion.co`

---

## Sponsor LexKurion

If any LexKurion tool saves your team engineering hours or reduces production risk, consider sponsoring development via [GitHub Sponsors](https://github.com/sponsors/lexkurion). See [SPONSORS.md](https://github.com/LexKurion/.github/blob/main/SPONSORS.md) for individual and corporate tiers.
