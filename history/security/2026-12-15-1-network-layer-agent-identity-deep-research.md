# 2026-12-15 · run 1 · network-layer-agent-identity-deep-research

**Skill:** deep-book-research
**Chapter:** src/security.md
**Scope:** planned product-agnostic subsection on network-layer agent identity under `## Agent Identity`

## Trigger

User request, after reviewing the structure preview of run `2026-12-14-2-tailscale-network-identity-edit`:
"I would rather keep the new section 'Network-layer agent identity (Tailscale and similar mesh VPNs)'
product agnostic and introduce a new special-use-cases chapter to describe a tailscale specific solution
in detail. The new section in security.md should describe how an additional network layer (mesh VPNs,
VLANs, SDN) can be used to implement IAM for agents; which comercial and FOSS solutions exist for on
premise use; which cloud solutions are most relevant. Please do a deep-book-research regording the new
topics for the new section in security.md"

## Seed

Explicit subtopics from the request (no source URL).

## Inputs consulted

* `src/security.md` § Agent Identity, § Workspace Containers, § Role Management and Access Control.
* `src/special-use-cases/self-hosted-sandboxes-with-proxmox.md` § Proxmox firewall / SDN.
* Prior notes: `notes/2026-12-14-1-security-tailscale-agent-identity-deep-research/`,
  `notes/2026-12-13-1-self-hosted-sandboxes-with-proxmox-proxmox-sandbox-deep-research/`,
  `notes/2026-09-03-1-security-security-chapter-deep-research/`.
* Live web research (2026-12-15).

## Subtopic list

1. Network layer as IAM for agents (principles, standards, what it can and cannot decide)
2. VLANs and 802.1X network access control
3. SDN and microsegmentation
4. Mesh VPNs and identity-based overlays
5. On-premise FOSS solutions
6. On-premise commercial solutions
7. Cloud solutions
8. Comparison and selection guidance for agent workloads
