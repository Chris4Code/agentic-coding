# 2026-12-14 · run 1 · tailscale-agent-identity-deep-research

**Skill:** deep-book-research
**Chapter:** src/security.md
**Scope:** `## Agent Identity` (esp. `### Integrating agent identity in a small company`, `### Identity Provisioning and Standards`) and adjacent `### Role Management and Access Control`

## Trigger

User question: "Regarding 'Agent Identity' in the Security chapter, would Tailscale's tailnet also be an
option for small teams and small to mid size companies?" — answered from general knowledge with the
caveat that no notes back Tailscale specifics; user then asked: "Please do the deep-book-research first
and then decide how the results can be used in the book."

## Inputs consulted

* `src/security.md` § Agent Identity, § Identity Provisioning and Standards, § Role Management and Access Control.
* Prior notes: `notes/2026-09-03-1-security-security-chapter-deep-research/` (identity, SPIFFE, workload
  identity federation, zero trust), `notes/2026-12-13-1-self-hosted-sandboxes-with-proxmox-proxmox-sandbox-deep-research/`
  (AgentLab's single-use per-VM Tailscale keys — the only prior Tailscale mention in notes).
* Live web research (2026-12-14).

## Subtopic list (explicit, from the request)

1. Tagged nodes and ephemeral / pre-approved auth keys as non-human identities
2. ACLs / grants and app capabilities for least-privilege agent reach
3. Identity-aware internal services (tailscale serve identity headers, tsnet, whois, tsidp)
4. Workload identity federation / OAuth clients for keyless auth-key minting in CI and sandboxes
5. Tailscale's AI/agent-specific offerings (e.g. AI gateway / "Aperture", MCP-related)
6. Limits (no on-behalf-of user for tagged nodes, no SaaS coverage)
7. Pricing tiers for small teams
8. Alternatives (NetBird, Headscale, Cloudflare Zero Trust)
