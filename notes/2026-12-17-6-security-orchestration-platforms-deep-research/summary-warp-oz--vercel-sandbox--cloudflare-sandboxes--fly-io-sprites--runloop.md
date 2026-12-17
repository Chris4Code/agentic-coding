# Summary — Orchestration platforms for coding agents (Warp Oz, alternatives, neighbouring sandbox primitives)

**Navigation aid only.** The full record is [raw-warp-oz--vercel-sandbox--cloudflare-sandboxes--fly-io-sprites--runloop.md](raw-warp-oz--vercel-sandbox--cloudflare-sandboxes--fly-io-sprites--runloop.md). Take exact figures, quotes, dates and citations from the raw file, not from here.

Confidence: 🟢 primary (vendor documents it; not independently verified) / 🟡 corroborated secondary / 🟠 single source or snippet only.

## Cross-cutting findings

- 🟢 **"Self-hosted" usually covers only execution.** Warp, Grok Build, Claude Code, Devin, Ona and Amp keep the control plane. Coder, OpenHands Enterprise and Tembo document it on customer infrastructure.
- 🟢 **The customer takes over isolation and egress control with the machine.** Vendor allow-lists and secret proxies often do not apply to self-hosted execution (documented for Grok Build and Claude Code).
- 🟢 **Proxy-injected secrets** are documented for Grok Build, Claude Code, Codex Cloud and Antigravity; several others pass environment variables.
- No isolation claim in the note was verified by an independent party.

## Orchestration platforms

| Platform | Confidence | Key points |
|---|---|---|
| Warp Oz / Warp Factories | 🟢 | Factories (August 2026) now leads; Pi added as harness; control plane always with Warp; client AGPL-3.0 |
| Coder | 🟢 | Tasks removed, Coder Agents GA 9 September 2026; agent loop in the control plane; air-gapped possible; five concurrent agents without AI Premium |
| OpenHands | 🟢 | MIT; five foreign harnesses over ACP; container or pod, host process possible; egress policy must be enabled |
| Cursor cloud agents → Grok Build | 🟢 technology / 🟡 acquisition and rename date | Firecracker; HTTP secrets; Internet open by default |
| GitHub Copilot in the cloud | 🟢 | Cloud sandbox now default; Claude and Codex in preview; firewall on by default with documented gaps |
| Claude Code cloud sessions | 🟢 | VM per session; limited egress by default; GitHub token outside the VM; self-hosted beta |
| OpenAI Codex Cloud | 🟢 | VM per task; network secrets; hosted only |
| Devin | 🟢 | Own machine per session; Outposts; Security Profiles |
| Factory | 🟢, isolation undocumented | Customer-side sandboxes in private preview; air-gapped for the CLI only |
| Tembo | 🟢 technology / 🟠 adoption | Closest functional match to Oz; control plane self-hostable |
| Ona, Amp Orbs, Harness Cosmos, Antigravity Remote Agents, Kiro Web | 🟢, partly examined | Single-vendor future, new, or in transition |

## Primitives and other products

- 🟢 Alive: Vercel Sandbox, Cloudflare Sandboxes, Fly.io Sprites, microsandbox (beta), Northflank (application platform), AWS Bedrock AgentCore (general agent platform).
- 🟡 New owners: Blaxel (Baseten), Koyeb (Mistral AI).
- 🟢 Closed, closing or dormant: Runloop, Deno Deploy, Google Jules, Arrakis (no activity since June 2025). Conductor's cloud service 🟠.

## Corrections to earlier statements

The raw file lists 16 corrections to the chapter. The most important: Cloudflare now documents a micro-VM per container instance; Coder Tasks no longer exists; Oz self-hosting covers execution only; hopx.ai's on-premise claim was not found any more; Northflank's docs do not name Firecracker.

**Do not state as fact:** that OpenAI acquired Runloop (only a redirect was seen); that Cloudflare uses Firecracker; "Docker container" for all Warp-hosted agents (the Factories docs also mention a Namespace sandbox).

## What this means for the book

Suggestion, not a decision: one section "Orchestration platforms" in `src/security.md` with a subsection each for the first ten platforms in the table, a short paragraph for the others, and a comparison table. The primitives from "The wider field" fit better into "Sandbox primitives". `src/local-models.md` needs the matching corrections for Warp, Coder and Arrakis.
