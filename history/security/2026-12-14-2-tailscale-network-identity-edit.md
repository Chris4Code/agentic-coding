# 2026-12-14 · run 2 · tailscale-network-identity-edit

**Skill:** edit-chapter
**Chapter:** src/security.md
**Scope:** § Agent Identity (new subsection after "Integrating agent identity in a small company"), § Identity Provisioning and Standards, § Role Management and Access Control, § Privacy Gateways › Tools; `src/glossary.md`

## Trigger

User approved the integration plan proposed after run 1 (`2026-12-14-1-tailscale-agent-identity-deep-research`),
plus a follow-up question "Does using tailnet even make sense if OpenSandbox is used?" — answered in chat
by analysis (no source covers the combination); user then asked: "Yes please include that paragraph in
the planned subsection."

## Source / inputs

* `notes/2026-12-14-1-security-tailscale-agent-identity-deep-research/` (raw + summary).
* Existing chapter text on OpenSandbox (§ Sandbox tools) and `notes/2026-12-13-1-security-agent-sandbox-tools/`.

## Confirmed direction

1. New subsection "Network-layer agent identity (Tailscale and similar mesh VPNs)": pattern (per-agent tag,
   ephemeral node, WIF enrollment reusing GitHub OIDC, grants to `svc:` Services, policy tests), second-factor
   idea (app token + WhoIs-verified tag), two pitfalls (tagged-node key expiry off by default; OAuth client
   secrets never expire), limitation (no on-behalf-of principal; Cloudflare same gap), alternatives
   (Headscale, NetBird, Cloudflare Zero Trust), two-layer mermaid diagram, "when it is worth it vs. redundant
   with a sandbox platform like OpenSandbox" paragraph flagged as analysis via Research Note, at most one
   dated pricing sentence.
2. One sentence in Identity Provisioning and Standards (Tailscale accepts WIF OIDC tokens).
3. Role Management: app capabilities as lightweight PDP with PEP in the app; Tailscale PAM (beta) as JIT example + Research Note.
4. Aperture short entry (credential-holding AI gateway).
5. Glossary: tailnet, tagged node, grants / app capabilities, Aperture.
