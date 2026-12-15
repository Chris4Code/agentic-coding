# Summary — Network-layer identity and access control for agents (product-agnostic)

Full research: `raw-network-layer-as-iam-for-agents--vlans-and-802-1x--sdn-and-microsegmentation--mesh-vpns-and-identity-based-overlays--on-premise-foss-solutions.md` (same folder; 118 numbered sources).

**This summary is a navigation aid, not a substitute.** Pull exact figures, quotes, dates, versions and links from the raw file, not from here.

Research date: 2026-12-15. Target: planned product-agnostic subsection under `src/security.md` § Agent Identity. Tailscale-specific material is in `notes/2026-12-14-1-security-tailscale-agent-identity-deep-research/`.

Legend: 🟢 primary (for vendor pages: the vendor says it, not that it works as claimed) · 🟡 corroborated secondary · 🟠 single source or search snippet only · ⚪ could not be corroborated · 🔵 this research's own inference

---

## 1. Network layer as IAM for agents — 🟢 principles, 🟡 agent-specific guidance

- **Core statement 🔵:** the network layer answers "which node may reach which service". It normally doesn't answer "for which human" or "for which action".
- **NIST SP 800-207 🟢:** network location alone does not imply trust. It names three approaches: enhanced identity governance, micro-segmentation, software-defined perimeter. The "implicit trust zone" behind the last enforcement point should be as small as possible. 🔵 Five agents in one VM share one such zone, so the network can't tell them apart.
- **NIST SP 800-207A 🟢 (best normative anchor):** network-tier policies alone "are insufficient", and purely identity-based policies are not recommended either. It requires an authenticated service identity *and* an authenticated end user. The document covers cloud-native applications, not AI agents.
- **Five Eyes "Careful Adoption of Agentic AI" 🟢 (May 2026):** asks for segmentation between agent environments *and* a cryptographically anchored identity per agent. ⚠️ Read from the Canadian copy; a newer Australian edition could not be opened.
- **Cloud Security Alliance 🟢 (as CSA opinion):** uses a coding agent as its example. "Valid identity alone does not solve this problem." It separates *connection-defined* from *topology-defined* segmentation.
- **Anthropic's zero-trust guide 🟡:** segmentation is "a backstop", identity-based isolation the primary control. Quoted second-hand by two vendors; the full guide was not read.
- **Strength levels 🔵:** 0 location (IP, VLAN) → 1 platform metadata (tags, labels, security groups) → 2 cryptographic node identity (EAP-TLS, WireGuard key, Nebula certificate) → 3 attested workload identity (SPIFFE, cloud agent identity) → 4 level 2 or 3 plus a user-bound token. Only level 4 expresses agent and human together.
- Raw §1.3 maps the IAM functions (identification, authentication, authorization, lifecycle, audit) to what this layer can and can't provide 🔵.

## 2. VLANs and 802.1X — 🟢 protocols, 🟠 hypervisor interaction

- A VLAN tag is membership, not authentication. It has no encryption of its own (802.1X *with MACsec* can encrypt per hop), 4094 IDs, subnet-level granularity and no expiry.
- 802.1X with EAP-TLS authenticates a device by certificate. RADIUS can then assign the VLAN dynamically, which translates an identity into a segment. MAC Authentication Bypass is weak.
- A hypervisor can set a VLAN tag per VM network card, outside the guest. 802.1X doesn't fit trunk uplinks well (documented for one switch vendor only).
- 🔵 Role for agents: 802.1X authenticates the *host*; VLANs separate *classes* of agent VMs. ⚪ No source applies 802.1X to AI agents.

## 3. SDN and microsegmentation — 🟢

- VXLAN removes the VLAN number limit, but adds no identity or security of its own.
- Kubernetes NetworkPolicy selects pods by label at layers 3 and 4. **AdminNetworkPolicy has been superseded by ClusterNetworkPolicy** (v1beta1, not GA).
- Cilium derives identity from **pod labels**, so whoever may set labels assigns network rights 🔵. It offers domain-based egress rules. **Its SPIRE-based mutual authentication is deprecated (1.20); don't recommend it.**
- Istio ambient and Linkerd give a workload a certificate-based identity. Istio can match the mTLS peer and a JWT principal in one policy.
- **kubernetes-sigs/agent-sandbox:** the default policy blocks internal ranges, the metadata address and cluster DNS, but **leaves the public internet open**. Policies apply per template, not per sandbox.

## 4. Mesh VPNs and overlays — 🟢 mechanisms, ⚪ for "not found" entries

- Generic model: key pair per node, control plane, enrollment credential, tags or groups, default-deny policy, enforcement on the nodes, relay, ephemeral nodes.
- Plain WireGuard binds keys to tunnel addresses. It has no groups, enrollment or expiry.
- **Secretless (OIDC) enrollment for machines is the main differentiator.** It is documented for Tailscale and, as a mechanism, for OpenZiti (external JWT signers). 🔵 Using OpenZiti this way for CI or agents is inference; no official recipe was found. For Nebula, NetBird, Netmaker, Headscale, ZeroTier, Firezone and Pangolin no such enrollment was found.
- **Machine identities often don't expire by default.** NetBird peers enrolled by setup key are exempt from expiry. Nebula certificates do expire.
- ZeroTier's flow rules allow everything by default.

## 5. On-premise FOSS — 🟢 versions and licences, 🟡 edition gaps

- **Clearly FOSS:** FreeRADIUS, PacketFence, OPNsense, Open vSwitch/OVN, Cilium, Calico, Istio, Linkerd, SPIRE, Headscale, Nebula, OpenZiti, Firezone, Pomerium Core.
- **Check the licence:**
  - NetBird: server parts are AGPLv3. Traffic event logging needs a commercial licence when self-hosted.
  - Netmaker: the `pro/` directory is paid. Pangolin: AGPLv3, with some files commercially licensed.
  - Teleport: AGPLv3 source, but the official Community binaries are limited to companies with fewer than 100 employees and under 10 million USD revenue.
  - ZeroTier: the controller is source-available for non-commercial use only.
  - HashiCorp Boundary: Business Source License, so not FOSS.
- NetBird **Agent Network** is beta, open source and self-hostable: a proxy maps the tunnel to an identity and injects the LLM key.
- Pomerium can proxy MCP servers with per-tool policies and keep the user identity. Service accounts are a paid feature.

## 6. On-premise commercial — 🟠/🟡, the weakest section

- **Fully on-premise operation documented or claimed by the vendor:** VMware vDefend, Cisco ISE, NetFoundry, Teleport Enterprise, the Fortinet firewall. HPE Aruba ClearPass is background knowledge only.
- **Agent features not confirmed on-premise:** Illumio, Akamai Guardicore, Zero Networks, Elisity, Tigera Lynx. Cisco's agent features (Duo, Secure Access) are cloud services.
- 🔵 For most classic segmentation vendors, "agent support" in 2026 means discovery and visibility. A cryptographic identity per agent with a link to a human owner was documented only for Teleport Enterprise, Cisco Duo (cloud) and Tigera Lynx.
- Broadcom's "Agentic Zero Trust" was announced as a *plan*, not as available.

## 7. Cloud — 🟢 AWS and Google, 🟡 Azure, 🟠 SASE vendors except Cloudflare

- **AWS:** VPC Lattice auth policies and VPC endpoint policies consume IAM identity directly. Security groups are membership only. *IAM identity for agents and workloads* (a SPIFFE identity per agent) is a **preview** from December 2026.
- **Google Cloud:** the most complete link between agent identity and network control 🔵. Agent Identity issues SPIFFE-based certificates valid for 24 hours. VPC Service Controls accept agent identities as principals (**GA 2026-06-29**). Agent Gateway is default-deny and partly preview.
- **Azure:** Entra has a strong agent identity, but Global Secure Access controls agents only for Copilot Studio, not per agent.
- **Cloudflare Mesh 🟢 (April 2026, formerly WARP Connector):** names the gap openly: "Gateway sees your device identity but not the agent's". The planned agent identity model was not found to be available.
- Twingate, Zscaler and Netskope/Aembit: 🟠 or vendor claims only.

## 8. Comparison and selection — facts 🟢, ratings and team-size advice 🔵

- Raw §8.1 has an eight-column comparison table; §8.5 has starting points by team size.
- **Enforcement must sit outside the guest.** Istio documents that a pod can bypass its own sidecar 🟢.
- **Both must match:** Red Hat (2026-06-10) 🟢 shows mTLS for the service and a JWT for the human, verified independently. One implementation.
- **Overlay as egress bypass 🔵:** an encrypted overlay started inside the sandbox hides the destinations from the egress proxy. No source documents this exact case; supporting facts are in raw §8.3. If an overlay is wanted, run its client outside the sandbox, one identity per sandbox.
- **Limit 🔵:** matching both identities doesn't stop an injected agent that misuses its valid identity and token from the right network.

---

## Corrections to earlier notes and assumptions

- **NetBird does have an agent product** (Agent Network, beta). The 2026-12-14 note reported none.
- **Cloudflare WARP Connector is now Cloudflare Mesh** and supports headless Linux nodes. The 2026-12-14 note left this open.
- **OpenZiti's external JWT signers are documented.** The 2026-12-14 note left this open.
- Twingate's secretless enrollment is still unconfirmed.

## Re-verify before quoting

All preview/GA labels, version numbers and prices; the Five Eyes quotes; the Anthropic quote; everything marked "snippet only" in the raw file (Cisco ISE/TrustSec, Akamai, Palo Alto, Zscaler, the Broadcom 802.1X article); Calico's open-source versus paid split; Firezone's self-hosting support.

## What this means for the book (suggestions — for the user to confirm)

1. **`src/security.md`, product-agnostic subsection `### Network-layer agent identity`**, replacing the Tailscale-centred plan:
   - what the layer decides and what it can't (SP 800-207A, strength levels, one agent per node as precondition);
   - the three building blocks: VLAN/802.1X, SDN/microsegmentation, mesh VPN/overlay, with a shortened comparison table;
   - rules for agents: enforcement outside the guest, secretless enrollment, expiry, both identities must match;
   - when the layer is worth it and when a sandbox platform with egress policy and credential injection already covers the need;
   - on-premise solutions (FOSS and commercial, with licence notes), then cloud solutions;
   - `Research Note:` paragraphs for the overlay bypass, the weak evidence on commercial agent features, and preview status in the cloud.
2. **New chapter `src/special-use-cases/`** for the Tailscale-specific solution, based on the 2026-12-14 notes.
3. Leave version numbers out of the prose. Most will be outdated within weeks.
4. **Glossary candidates:** network-layer agent identity, microsegmentation, mesh VPN, 802.1X, ClusterNetworkPolicy; Tailscale terms link to the new chapter.
