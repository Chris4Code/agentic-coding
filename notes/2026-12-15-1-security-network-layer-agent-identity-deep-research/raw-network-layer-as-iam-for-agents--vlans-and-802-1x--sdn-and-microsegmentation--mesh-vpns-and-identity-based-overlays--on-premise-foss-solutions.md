# Network-Layer Identity and Access Control for AI Agents (Deep Research, Raw)

**Research date:** 2026-12-15

**Target:** planned product-agnostic subsection in `src/security.md`, under `## Agent Identity`.

**Research question:** How can an additional network layer (mesh VPNs, VLANs, software-defined networking) implement parts of identity and access management (IAM) for AI agents, which commercial and free/open-source (FOSS) solutions exist for on-premise use, and which cloud solutions are most relevant?

**Evidence labels**

- **primary-sourced**: read directly in a standard, official documentation, official repository or first-party announcement. For a vendor announcement, this proves that the vendor says it, not that the feature works as claimed.
- **corroborated-secondary**: at least two independent secondary sources, no primary text read.
- **single-source**: one source only, or one source with an interest in the claim.
- **could not be corroborated**: searched for, not confirmed.
- **inference**: our own analysis. No source states it in this form.

"Snippet only" means that the page blocked automated access and only a search result extract was seen. Do not quote such items without opening the page.

**Scope notes**

- Tailscale is covered in the notes of 2026-12-14 and appears here only as a comparison entry.
- Proxmox firewall and SDN zones are covered in `src/special-use-cases/self-hosted-sandboxes-with-proxmox.md` (section "Egress control and credentials on Proxmox"). They are only cross-referenced here.
- Releases were checked on 2026-12-15 through the GitHub releases API, repository tags or the project's release page. Licences were read in the repository licence files.

---

## 1. Network layer as IAM for agents

### 1.1 What the standards say

**NIST SP 800-207, Zero Trust Architecture (2020), primary-sourced**

- The starting point is negative: ["Zero trust assumes there is no implicit trust granted to assets or user accounts based solely on their physical or network location"](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-207.pdf). Tenet 2 adds: "All communication is secured regardless of network location. Network location alone does not imply trust."
- Network location is not forbidden as an input. It can be one attribute in an access decision, but not the only one.
- The document names three approaches to a zero trust architecture. A full solution includes elements of all three:

| Approach (SP 800-207) | Idea | Documented weakness or condition |
|---|---|---|
| Enhanced identity governance (3.1.1) | The identity of the actor is the key element of policy creation | If basic network connectivity is open to all, attackers can still do reconnaissance or use it for denial of service |
| Micro-segmentation (3.1.2) | Individual resources or groups sit on their own segment, protected by a gateway, switch, next-generation firewall or host agent that acts as policy enforcement point (PEP) | Requires an identity governance program to function fully. Stateless firewalls can be used, but are described as a very poor choice |
| Software-defined perimeter (3.1.3) | An overlay network, at layer 7 or lower. The policy administrator acts as network controller and reconfigures the network according to the policy engine's decisions | Needs a working control plane |

- The "implicit trust zone" is the area behind the last policy decision point (PDP) and PEP. Everything inside it is trusted to the same level. The zone should be as small as possible, because the PDP/PEP cannot apply policy beyond its place in the traffic flow.
- **inference:** this gives a precise test for agents. If five agents run in one VM and the PEP is the VM's network port, the VM is the implicit trust zone and the network cannot tell the agents apart.
- Section 5.7 already mentions "Artificial intelligence and other software-based agents" and calls their authentication an open issue. It also warns that an attacker may induce or coerce a non-person entity to perform a task. This is an early description of what is now discussed as prompt injection and the confused deputy problem (the last sentence is **inference**).

**NIST SP 800-207A (September 2023), primary-sourced**

This document covers cloud-native applications, not AI agents. It is nevertheless the best normative source for this subsection, because it separates two policy tiers.

- [Network-tier policies](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-207A.pdf) use IP addresses, subnets and perimeters. They "are insufficient" alone and must be "augmented with policies that establish trust in the identity".
- The document does not recommend identity-tier policies alone either: "purely identity-based policies cannot currently be adopted", and "Network-tier policies cannot be completely eliminated given current compliance requirements (e.g., PCI/DSS)". It recommends combining both tiers.
- It lists five requirements for identity-based segmentation:
  1. ID-SEG-REC-1: an encrypted connection.
  2. ID-SEG-REC-2: service authentication with a short-lived, cryptographically verifiable identity.
  3. ID-SEG-REC-3: service-to-service authorization.
  4. ID-SEG-REC-4: authentication of the end user.
  5. ID-SEG-REC-5: authorization of the end user to the resource.
- **inference:** requirements 2 and 4 map directly to "which agent" and "on behalf of which human". Both identities are needed, and the network tier normally supplies only the first.
- On VLANs (section 4.6.1): policies apply to subnets such as VLANs "rather than to individual hosts". Container network policies based on eBPF are closer to the identity tier, but typically cannot apply policy per request.

**CISA, "Microsegmentation in Zero Trust, Part One" (2025-07-29), primary-sourced**

- [The guidance](https://www.cisa.gov/sites/default/files/2025-07/ZT-Microsegmentation-Guidance-Part-One_508c.pdf) describes traditional segmentation as IP ranges, VLANs and static rules. In zero trust, the access rules "move beyond IP addresses and include contextual information".
- A Part Two was announced. No evidence of its publication was found by December 2026 (**could not be corroborated**).

**BeyondCorp and BeyondProd, primary-sourced**

- BeyondCorp principle: ["Access to services must not be determined by the network from which you connect"](https://cloud.google.com/beyondcorp).
- [BeyondProd](https://cloud.google.com/docs/security/beyondprod) applies the same idea to workloads: there is no inherent mutual trust between services, and trust comes from service identity instead of "location in the production network, such as IP address or hostname".

### 1.2 Published guidance about agents specifically

**"Careful Adoption of Agentic AI" (Five Eyes agencies, first published 1 May 2026), primary-sourced**

Authors include the Australian ASD ACSC, CISA, NSA, the Canadian Cyber Centre, NCSC-NZ and NCSC-UK. Read through the [Canadian Cyber Centre copy, modified 2026-09-10](https://cyber.gc.ca/en/guidance/careful-adoption-agentic-ai). The relevant points:

- "Poor segmentation between agent environments further exacerbates these risks, allowing a compromise in one enclave to pivot laterally into others."
- "construct each agent as a distinct principal, a cryptographically anchored identity with its own unique keys or certificates"
- "Authenticate all inter-agent and agent-to-service API calls using mutual transport layer security"
- "Deny access for any agent or cryptographic key that is not present in the trusted registry"
- "Implement isolation and segmentation to limit the blast radius"
- Static secrets should be replaced with ephemeral credentials.

This is the strongest government-level source found, because it requests both segmentation and cryptographic identity per agent. **Caveat:** the Australian site lists an updated edition from about October or November 2026. It blocks automated access and could not be read. The quotes may have changed there.

**NIST NCCoE, software and AI agent identity (2026), primary-sourced / snippet only**

- The [concept paper of February 2026](https://www.nccoe.nist.gov/sites/default/files/2026-02/accelerating-the-adoption-of-software-and-ai-agent-identity-and-authorization-concept-paper.pdf) lists SPIFFE/SPIRE and SP 800-207 among the relevant standards. It contains no specific advice about network segmentation.
- The [summary of comments](https://pages.nist.gov/nccoe-ai-identity/summary-of-comments.html) (snippet only) is reported to say that the key issue is binding the principal, the agent workload and the runtime environment together.

**OWASP Top 10 for Agentic Applications 2026, primary-sourced**

- [ASI03, Identity and Privilege Abuse](https://genai.owasp.org/agentic-applications-2026/asi03-identity-and-privilege-abuse/) recommends per-agent identities and short-lived credentials such as mTLS certificates.
- [ASI07, Insecure Inter-Agent Communication](https://genai.owasp.org/agentic-applications-2026/asi07-insecure-inter-agent-communication/) recommends "end-to-end encryption with per-agent credentials and mutual authentication".
- No text about network segmentation was found on these two pages. Other OWASP pages were not checked for it.

**Cloud Security Alliance (CSA), primary-sourced as CSA opinion**

- ["Securing Agentic AI with Zero Trust Microsegmentation" (2026-10-06)](https://cloudsecurityalliance.org/blog/2026/10/06/securing-agentic-ai-with-zero-trust-microsegmentation) uses a coding agent as example. The agent needs the source repository, ticketing, package registry and model gateway, but not production databases or signing systems. Key statement: "Valid identity alone does not solve this problem."
- It separates **connection-defined** segmentation (who may establish a session: workload identity, posture, delegated user context) from **topology-defined** segmentation (where traffic may flow). This pair of terms is useful for the book.
- It proposes risk tiers: a dedicated workload identity, then egress controls per workload or container, then strong workload identity with runtime attestation and default-deny egress.
- A [CSA research note of 2026-03-09](https://labs.cloudsecurityalliance.org/research/csa-research-note-ai-induced-lateral-movement-20260309/) describes both the benefit and the limit. The benefit: "An agent whose network access is restricted to the specific endpoints required for its function cannot leverage a successful prompt injection to pivot to unrelated infrastructure, regardless of the credentials it holds". The limit: agents also move across trust domains and API scopes, not only across network segments.

**Anthropic, "Zero Trust for AI agents", corroborated-secondary for the quotes**

- The [landing page](https://claude.com/blog/zero-trust-for-ai-agents) was read and asks for "identities that are cryptographically rooted". The full guide was not read.
- [Elisity](https://www.elisity.com/blog/zero-trust-for-ai-agents-network) quotes the guide as: "Identity-based isolation is the primary control. Network segmentation can still reduce blast radius and noise, but it is a backstop". [Pomerium](https://www.pomerium.com/blog/understanding-anthropics-zero-trust-for-ai-agents-guide) paraphrases it in the same sense. Both companies sell products in this area.
- The quoted reason is that an attacker who reaches a segment boundary will pass through it if the services behind it accept any caller from that network.

**Vendor view on copies of the same agent, single-source**

- A [Cisco blog](https://blogs.cisco.com/?p=487970) argues that SPIFFE-style identity usually gives every copy of an application the same identity. This does not fit agents, because one of twenty copies can then not be attributed or revoked individually.
- **inference:** this is a matter of how identities are issued, not a limit of SPIFFE itself. An issuer can give each run its own identity.

No academic paper on network-layer identity for AI agents was found (**could not be corroborated**; the search was not exhaustive).

### 1.3 Mapping of IAM functions to the network layer

The whole table is **inference**, built from the sources in this document.

| IAM function | What the network layer can provide | What it cannot provide |
|---|---|---|
| Identification | Node name, certificate subject, tag, group, label or VLAN membership | The human behind a request, or the task. Several agents on one node look the same |
| Authentication | Strong, if the node proves possession of a private key (EAP-TLS, WireGuard key, Nebula certificate, mTLS). Weak, if only an IP address, MAC address or VLAN tag is checked | Proof that the agent still behaves as intended. A prompt-injected agent keeps its valid key |
| Authorization | Which destinations and ports are reachable. With a layer 7 proxy or service mesh also HTTP method and path | Business-level permissions such as "may merge into main" |
| Lifecycle and revocation | Expiring certificates, ephemeral nodes, removal from the control plane, change of a port or tag | Revocation of application tokens which the agent already received |
| Audit | Which node connected to which destination, and when | What was done inside an encrypted session, and for whom |

### 1.4 Weak and strong forms of network identity

The classification is **inference**. The properties are sourced in sections 2 to 4.

| Level | Basis | Example | Assessment |
|---|---|---|---|
| 0 | Location: IP address, subnet, VLAN | Firewall rule for `10.20.0.0/24` | Containment only. SP 800-207 says that location alone does not imply trust |
| 1 | Metadata controlled by a trusted platform | Hypervisor tag, cloud security group, Kubernetes pod label | Useful. Only as trustworthy as the access control of the platform's API. No cryptographic proof |
| 2 | Cryptographic node identity | EAP-TLS certificate, WireGuard key pair, Nebula certificate, mesh VPN tag | Authenticates the node. Does not prove what runs on it |
| 3 | Attested workload identity | SPIFFE identity issued after attestation, cloud agent identity | Binds the identity to a verified runtime. Finest granularity |
| 4 | Level 2 or 3, combined with a user-bound token | mTLS identity plus JWT with delegation | The only form that expresses agent and human together |

**Corroboration of this section:** strong for the general principles (several primary standards). Moderate for agent-specific advice (one joint government document, CSA, secondary quotes of a vendor guide).

---

## 2. VLANs and 802.1X

### 2.1 What the technologies do

- A **VLAN** (IEEE 802.1Q) separates a layer 2 network into broadcast domains with a 12-bit identifier. The usable range is [1 to 4094](https://www.rfc-editor.org/rfc/rfc3580). [RFC 7348](https://www.rfc-editor.org/rfc/rfc7348) names this limit as one motivation for VXLAN. **primary-sourced**
- **IEEE 802.1X** is [port-based network access control](https://1.ieee802.org/security/802-1x/). A device (supplicant) must authenticate with the Extensible Authentication Protocol (EAP) before the switch port (authenticator) forwards its traffic. A RADIUS server usually makes the decision. The current edition is 802.1X-2020 with a corrigendum of 2026, and a revision is in progress. **primary-sourced**
- **EAP-TLS** uses certificates for mutual authentication ([RFC 5216](https://www.rfc-editor.org/rfc/rfc5216)). [RFC 9190](https://www.rfc-editor.org/rfc/rfc9190) defines it for TLS 1.3 and makes revocation checking mandatory. This is the strongest common 802.1X method for machines, because no shared password is needed. **primary-sourced**, the ranking is **inference**.
- **Dynamic VLAN assignment:** the RADIUS server returns the attributes `Tunnel-Type=VLAN`, `Tunnel-Medium-Type=802` and `Tunnel-Private-Group-ID=<VLAN ID>` ([RFC 3580](https://www.rfc-editor.org/rfc/rfc3580)). An authenticated identity is thereby translated into a network segment. **primary-sourced**
- **MAC Authentication Bypass (MAB)** is the fallback for devices without 802.1X support. The switch sends the MAC address as identity. The [PacketFence guide](https://www.packetfence.org/doc/PacketFence_Installation_Guide.html) describes this as "no strong authentication". **primary-sourced**
- **Private VLANs** ([RFC 5517](https://www.rfc-editor.org/rfc/rfc5517)) split one VLAN into isolated, community and promiscuous ports. Isolated hosts can reach the gateway, but not each other. All involved switches must support the feature. **primary-sourced**

### 2.2 Application to agent hosts and sandboxes

- **Per-VM tags.** A hypervisor can put each virtual network card into a VLAN. In Proxmox this is [`tag=<1-4094>`, with `trunks=` for several VLANs](https://pve.proxmox.com/pve-docs/chapter-qm.html). **primary-sourced**. The tag is set outside the guest, so an agent with root rights in the VM cannot change it, provided the port is not a trunk (**inference**).
- **802.1X and hypervisor uplinks do not fit together well.** A hypervisor uplink is normally a trunk. The [Cumulus Linux 5.19 documentation](https://docs.nvidia.com/networking-ethernet-software/cumulus-linux-519/Layer-1-and-Switch-Ports/802.1X-Interfaces/) states: "Routed interfaces, bond interfaces, and bridged trunk ports do not support 802.1X". It also limits authenticated MAC addresses per port (default 6). This is **primary-sourced for one vendor**. Other switch vendors can differ.
- For VMware, a Broadcom knowledge base article (KB 434834, snippet only) says that guests can pass EAPOL frames through the virtual switch if the physical port allows several authenticated hosts, and that the ESXi host itself cannot act as supplicant. **single-source, snippet only**
- **802.1X on the hypervisor's own bridge is possible.** The Linux bridge supports [`locked` ports, MAB and `isolated` ports](https://www.kernel.org/doc/html/latest/networking/bridge.html). A locked port forwards only traffic from authorised MAC addresses. **primary-sourced**. Using it for agent sandboxes needs own integration work, and no ready-made agent product based on it was found (**inference**).
- **Practical role for agents (inference):** 802.1X authenticates the physical agent host, for example a workstation or a Mac mini. VLANs then separate classes of VMs, for example "agents with internet access", "agents with repository access" and "management".

### 2.3 Limits

| Limit | Detail | Evidence |
|---|---|---|
| A VLAN tag is not authentication | The tag states membership. It proves nothing about the sender | primary-sourced (SP 800-207: location does not imply trust), application is inference |
| No encryption in a plain VLAN | **Nuance:** 802.1X includes the MACsec Key Agreement protocol, so 802.1X together with MACsec (802.1AE) can encrypt the link hop by hop. VLAN alone cannot | [primary-sourced](https://1.ieee802.org/security/802-1x/) |
| 4094 segments | Enough for classes of agents, not for one segment per short-lived sandbox in a large installation | RFCs primary-sourced, assessment is inference |
| Coarse granularity | SP 800-207A: policies apply to subnets, "rather than to individual hosts". Private VLANs reduce this problem inside a segment | primary-sourced |
| Several agents per host or VM | All share the port, the VLAN and the 802.1X session | inference |
| MAC spoofing | MAB can be deceived with a copied MAC address. PacketFence tries to detect it through device fingerprint changes | primary-sourced |
| VLAN hopping | Switch spoofing and double tagging. Countermeasures: static access ports, no automatic trunk negotiation, unused native VLAN | [corroborated-secondary](https://en.wikipedia.org/wiki/VLAN_hopping) |
| RADIUS weaknesses | [BlastRADIUS (CVE-2024-3596)](https://blastradius.fail/) affects RADIUS over UDP. EAP methods are protected by the Message-Authenticator attribute. Non-EAP requests are exposed, which would include MAB (the MAB part is inference). The long-term fix is RADIUS over TLS | primary-sourced |
| No automatic end of life | A VLAN membership does not expire. Revocation means changing the port, the tag or the RADIUS session | inference |

**Conclusion (inference):** VLANs are a containment tool with low cost and wide support. They become an identity mechanism only together with 802.1X and certificates, and even then they identify the host, not the agent.

**Corroboration of this section:** strong for the protocols. Weak for hypervisor interaction (one vendor document and one snippet). No source was found that discusses 802.1X for AI agents.

---

## 3. SDN and microsegmentation

### 3.1 Overlay segments: VXLAN, EVPN, OVN

- [VXLAN (RFC 7348)](https://www.rfc-editor.org/rfc/rfc7348) has a 24-bit network identifier, about 16 million segments. It solves the VLAN number limit, but not the identity problem. The RFC states that it does not incorporate specific security measures of its own, and suggests mechanisms such as IPsec for the traffic. **primary-sourced**
- EVPN is a control plane that distributes addresses between VXLAN endpoints. It adds no workload identity (**inference**, background knowledge).
- OVN builds logical switches, routers and access control lists on top of Open vSwitch. It is typically used through a platform such as OpenStack, Proxmox or a Kubernetes network plugin (**background knowledge, not fetched**). The rules are enforced on the hypervisor, outside the guest (**inference**).

### 3.2 Kubernetes network policies

- [NetworkPolicy](https://kubernetes.io/docs/concepts/services-networking/network-policies/) selects pods by label and controls layers 3 and 4. It needs a network plugin that enforces it. The documentation lists what it cannot do: target services by name, enforce TLS, log events, express an explicit deny, or define default policies for the whole cluster. **primary-sourced**
- **Status change: AdminNetworkPolicy is superseded.** The two earlier resources AdminNetworkPolicy and BaselineAdminNetworkPolicy were merged into **ClusterNetworkPolicy** in v0.2.0 (2026-04-21), with the tiers `Admin` and `Baseline` and the actions `Accept`, `Deny` and `Pass`. Version v0.3.0 (2026-11-06) moved it to **v1beta1**. It is not GA. The latest release is v0.3.1 (2026-11-19). Source: [network-policy-api repository](https://github.com/kubernetes-sigs/network-policy-api). **primary-sourced**
- ClusterNetworkPolicy can name domains in egress allow rules (maximum 25 names per rule). [Implementations](https://network-policy-api.sigs.k8s.io/implementations/) include kube-network-policies, Calico v3.32 and Cilium from v1.20. OVN-Kubernetes and Antrea are listed with the older API. **primary-sourced**, re-check before quoting because the list changes.

### 3.3 Which tools bind policy to a workload identity?

| Tool | What "identity" means | Cryptographic? | Layer 7 | Encryption | Notes |
|---|---|---|---|---|---|
| Kubernetes NetworkPolicy | Pod labels, namespaces | No | No | No | Baseline |
| [Cilium](https://docs.cilium.io/en/stable/security/network/identity/) | Numeric identity derived from pod labels. Pods with the same labels share it | No, derived from the Kubernetes API (inference) | Yes, HTTP and DNS rules | IPsec, WireGuard, ztunnel (beta) | FQDN egress rules |
| [Calico](https://docs.tigera.io/calico/latest/about/) | Labels and [Kubernetes service accounts](https://docs.tigera.io/calico/latest/network-policy/policy-rules/service-accounts) | No (inference) | Limited in the open-source edition (not checked in detail) | WireGuard | DNS policies appear to be reserved for paid editions. Re-verify |
| [Istio ambient mode](https://istio.io/latest/docs/concepts/security/) | Kubernetes service account in an X.509 certificate with SPIFFE format | Yes | Yes, through a waypoint proxy | mTLS | Per-node ztunnel for layer 4 |
| [Linkerd](https://linkerd.io/2/features/automatic-mtls/) | Kubernetes service account. Certificates expire after 24 hours and rotate automatically | Yes | Yes, HTTPRoute | mTLS for TCP between meshed pods | [Policy](https://linkerd.io/2/features/server-policy/) with default-deny modes |

All rows **primary-sourced** unless marked.

Important details:

- **Cilium mutual authentication is deprecated.** The SPIRE-based beta feature is deprecated in Cilium 1.20 and will be removed. The documentation recommends [ztunnel transparent encryption](https://docs.cilium.io/en/stable/operations/upgrade/), which is itself beta. Its documented limits include enrollment per namespace, TCP only and restricted layer 4 policies. **primary-sourced**. Do not recommend the Cilium/SPIRE combination in the book.
- **Istio can require agent and human together.** An `AuthorizationPolicy` can match `source.principal` (the mTLS peer) and `request.auth.principal` (a validated JWT). The attributes are **primary-sourced**; using them for agent plus human is **inference**, supported by the Red Hat example in section 8.
- **A sidecar is not a security boundary for outbound traffic.** The [Istio documentation](https://istio.io/latest/docs/ops/best-practices/security/) explains that the sidecar shares the network namespace with the application, so a pod can intentionally bypass it. It recommends an egress gateway together with NetworkPolicy. `REGISTRY_ONLY` is described as "not a strong security boundary". **primary-sourced**
- **The identity layer needs patching too.** Istio [security bulletins](https://istio.io/latest/news/) of late 2026 include an authorization bypass in ambient mode and workload identity impersonation, fixed in 1.32.1, 1.31.5 and 1.30.9. **primary-sourced**

### 3.4 Defaults of the Kubernetes agent-sandbox project

[kubernetes-sigs/agent-sandbox](https://github.com/kubernetes-sigs/agent-sandbox) (Apache-2.0, v1.0.14 of 2026-12-10) is the most directly relevant project in this section. **primary-sourced** from the [API types](https://github.com/kubernetes-sigs/agent-sandbox/blob/main/extensions/api/v1beta1/sandboxtemplate_types.go) and the [policy example](https://github.com/kubernetes-sigs/agent-sandbox/tree/main/examples/policy/network-policy-management):

- The default for `networkPolicyManagement` is `Managed`. The controller then creates a NetworkPolicy.
- Default ingress: only the sandbox router.
- Default egress: **the public internet is open**. Private ranges (RFC 1918), the cloud metadata address, internal IPv6 ranges and the cluster DNS are blocked.
- The default therefore protects the internal network from the sandbox. It does **not** prevent data exfiltration to the internet (second sentence is **inference**).
- Policies apply per template. Individual `SandboxClaim` resources cannot define their own policy, and there is no native layer 7 filtering.
- With `Unmanaged`, another tool such as Cilium manages the policy.

A repository example shows [per-identity egress with Cilium](https://github.com/kubernetes-sigs/agent-sandbox/tree/main/examples/demo-cilium-egress): "a network policy bound to a workload identity controls which external domains a sandbox can reach". Two sandboxes get different identities, and only one can clone from github.com. The README points out that Cilium derives the identity **from the pod label, not from the service account**. **primary-sourced**. The consequence is that whoever may set pod labels can assign network permissions (**inference**).

**Corroboration of this section:** strong. Almost everything comes from official documentation or source code.

---

## 4. Mesh VPNs and identity-based overlays

### 4.1 Generic model

The components are common to most products. The synthesis is **inference**, the product details are sourced below.

1. **Key pair per node.** The private key is created on the node. The public key or a certificate is the node's identity.
2. **Control plane** (coordination server, controller). It knows all nodes, distributes public keys and policies, and is the policy decision point.
3. **Enrollment credential.** A person logs in with single sign-on, or a machine uses a setup key, a one-time token or, in the best case, an OIDC token from its platform ("secretless").
4. **Tags or groups.** Policies refer to them instead of IP addresses.
5. **Policy**, ideally default deny.
6. **Enforcement on the nodes.** The data plane is peer to peer. This is different from a central firewall.
7. **Relay** for nodes that cannot connect directly. It forwards encrypted packets.
8. **Ephemeral nodes** which are removed automatically after they go offline.

[WireGuard](https://www.wireguard.com/) is the data plane of many of these products. It binds public keys to allowed tunnel addresses ("cryptokey routing"). Key distribution is explicitly out of scope. Plain WireGuard has no groups, no users, no expiry and no enrollment. **primary-sourced**, the list of missing functions is partly inference.

**inference:** an important trade-off is the enforcement point. In several mesh products the receiving node enforces the policy. The node of the agent is then not the one that must be trusted, but the target must run the mesh software or sit behind a gateway. For traffic that leaves the mesh, an additional egress control is necessary.

### 4.2 Products

| Product | Node identity | Headless enrollment | Secretless (OIDC) workload enrollment | Does identity expire? |
|---|---|---|---|---|
| Plain WireGuard | Curve25519 public key | Manual configuration | No | No |
| [Nebula](https://nebula.defined.net/docs/) | Certificate with name, IP address and groups, signed by own CA | Sign the node's public key and copy the certificate | Not found. A CI pipeline could sign a short-lived certificate per run (inference) | Yes. Duration is selectable, the default ends shortly before the CA expires |
| [ZeroTier](https://docs.zerotier.com/protocol/) | Self-generated key pair, 40-bit address | Join the network, then authorisation by the controller | Not found. OIDC only for [users](https://docs.zerotier.com/sso/) | Not found for machine nodes |
| [NetBird](https://docs.netbird.io/) | WireGuard key, peer groups | Setup key, one-off or reusable, with expiry | Not found | User peers: default 24 hours. **Peers with a setup key are exempt** |
| [Netmaker](https://docs.netmaker.io/docs/features/enrolment-keys) | WireGuard key, tags | Enrollment key, limited by number of uses or time | Not found | The automatically created key has unlimited expiration |
| [Headscale](https://headscale.net/stable/ref/registration/) | WireGuard key, user **or** tags | Pre-authentication key, also with tags | Not documented. [OIDC](https://headscale.net/stable/ref/oidc/) is for users | Configurable node expiry |
| [OpenZiti](https://netfoundry.io/docs/openziti/active/learn/core-concepts/security/authentication/external-jwt-signers) | X.509 certificate or JWT, role attributes | One-time token, third-party CA | **Yes, by documented mechanism** (see below) | Depends on the method. Short-lived with JWT sessions |
| [Firezone](https://www.firezone.dev/kb/concepts/actors) | WireGuard, service account | Service account token, default 365 days | No. The [GitHub Actions guide](https://www.firezone.dev/kb/common-workflows/github-actions) uses a stored token | Token expiry |
| [Pangolin](https://docs.pangolin.net/manage/clients/machine-clients.md) | Machine client | ID and secret | Not found | Not found |
| Tailscale (see notes of 2026-12-14) | WireGuard key, user or tag | Auth key | Yes, GA since 2026-02-19 | Depends on key and node settings, see there |

Product cells are **primary-sourced**. "Not found" means that the documentation was searched without result, which is not proof of absence.

### 4.3 Details worth knowing

**OpenZiti**
- [External JWT signers](https://netfoundry.io/docs/openziti/active/learn/core-concepts/security/authentication/external-jwt-signers) validate tokens from an external issuer through its JWKS endpoint, with issuer and audience checks. With `enrollToCertEnabled` or `enrollToTokenEnabled`, identities that were not created before can enroll automatically. Role attributes can come from token claims (`enrollAttributeClaimsSelector`). **primary-sourced**
- A CI job or Kubernetes pod with an OIDC token could therefore enroll without a stored secret. No official recipe for this workload case was found. **inference**
- A forum thread reports [problems with just-in-time creation through `enrollToTokenEnabled`](https://openziti.discourse.group/t/enrolltotokenenabled-not-creating-user-with-jit/5434) (title seen only). Test before recommending.
- Policies are defined per service (dial and bind), not per IP address. Applications can embed the SDK, so that the identity belongs to the process and not to the host. **primary-sourced**, the process conclusion is **inference**.
- NetFoundry publishes open-source gateways for [MCP](https://netfoundry.io/docs/mcp-gateway/intro) and [LLM](https://netfoundry.io/docs/llm-gateway/intro) traffic on this basis. **primary-sourced**

**NetBird: an agent product exists (correction to the notes of 2026-12-14)**
- [NetBird Agent Network](https://docs.netbird.io/agent-network) was announced on 2026-06-28. It is **beta**, open source and self-hostable. [Existing self-hosted installations](https://docs.netbird.io/agent-network/existing-self-hosted) need server version 0.82.0 or newer. **primary-sourced**
- LLM requests go through a proxy that maps the WireGuard tunnel to an identity and injects the provider key. NetBird describes it as "The tunnel is the credential". Internal resources are reached directly under normal access policies. **primary-sourced, vendor description**
- With a human user, the identity comes from the identity provider. "For an autonomous agent, the identity is the agent's own NetBird peer identity and the groups assigned to that peer" ([documentation](https://docs.netbird.io/agent-network/how-it-works)). One connection thus carries the human **or** the agent, not both (**inference** from the documentation).
- Revoking or expiring a setup key does not disconnect peers that already joined. The peer must be removed. **primary-sourced**

**Nebula**
- Groups are signed into the certificate, so a node cannot give itself a new group. Every node enforces its own host firewall. **primary-sourced**
- Revocation uses a fingerprint blocklist (`pki.blocklist`) that must be distributed to every node. Short certificate lifetimes avoid much of this work (**inference**).

**ZeroTier**
- The flow rules [allow everything by default](https://docs.zerotier.com/rules/). Default deny must be configured. **primary-sourced**

**Corroboration of this section:** strong for mechanisms, all from vendor or project documentation. Weak for negative statements ("not found").

---

## 5. On-premise FOSS solutions

### 5.1 Overview

Version and licence data are **primary-sourced** (checked 2026-12-15), except where marked.

**Network access control, firewall and SDN**

| Solution | Licence | Maintainer | Latest release | Role for agents |
|---|---|---|---|---|
| [FreeRADIUS](https://github.com/FreeRADIUS/freeradius-server) | GPLv2 | InkBridge Networks | 3.2.11 (2026-11-26) | RADIUS server for 802.1X, EAP-TLS and dynamic VLANs |
| [PacketFence](https://www.packetfence.org/) | GPLv2 | Akamai | 15.2.0 (2026-08-24) | Complete NAC with web interface, MAB, fingerprinting. A hosted variant also exists |
| [OPNsense](https://github.com/opnsense/core) | BSD 2-clause | Deciso | 26.7.11 (2026-12-08) | Firewall and router between VLANs, WireGuard endpoint. A paid Business Edition exists |
| [Open vSwitch](https://www.openvswitch.org/) | Apache-2.0 | Community (Linux Foundation, background knowledge) | 4.0.0, LTS 3.7.1 | Virtual switch on the hypervisor |
| [OVN](https://www.ovn.org/en/releases/) | Apache-2.0 | Community | Series 26.09, LTS series 26.03 | Logical networks and ACLs on top of Open vSwitch |
| [Cilium](https://github.com/cilium/cilium) | Apache-2.0 | CNCF project | 1.20.5 (2026-11-17) | Kubernetes policies by label identity, FQDN egress |
| [Calico](https://github.com/projectcalico/calico) | Apache-2.0 | Tigera | 3.33.1 (2026-11-16) | Kubernetes policies, service accounts, policy tiers |
| [Istio](https://github.com/istio/istio) | Apache-2.0 | CNCF project | 1.32.1 (2026-12-02) | mTLS identity and layer 7 policies |
| [Linkerd](https://github.com/linkerd/linkerd2) | Apache-2.0 | Buoyant, CNCF project | edge-26.12.3 (2026-12-11) | mTLS identity. Since February 2024 the project itself provides no stable release artifacts, only edge releases |
| [SPIRE](https://github.com/spiffe/spire) | Apache-2.0 | CNCF project | 1.16.1 (2026-12-14) | Issues attested workload identities. Already covered in the chapter |

**Overlays and mesh VPNs**

| Solution | Licence | Maintainer | Latest release | Missing in the free or self-hosted edition | Headless enrollment |
|---|---|---|---|---|---|
| [Headscale](https://github.com/juanfont/headscale) | BSD-3-Clause | Community | 0.29.8 (2026-11-26) | No documented OIDC enrollment for workloads. See notes of 2026-12-14 for the feature difference to Tailscale | Pre-authentication key |
| [NetBird](https://github.com/netbirdio/netbird) | BSD-3-Clause. Server directories `management/`, `signal/`, `relay/`, `combined/`: **AGPLv3** | NetBird GmbH | 0.85.1 (2026-12-11) | [SCIM and group provisioning, traffic event logging, SIEM streaming, EDR integration and peer approval](https://docs.netbird.io/about-netbird/self-hosted-vs-cloud) need an Enterprise Commercial License | Setup key |
| [Nebula](https://github.com/slackhq/nebula) | MIT | Slack; Defined Networking | 1.12.0 (2026-10-29) | No enrollment protocol and no SSO. The commercial Managed Nebula adds them | Signed certificate |
| [OpenZiti](https://github.com/openziti/ziti) | Apache-2.0 | NetFoundry | 2.0.9 (2026-11-17) | Support and hosting are commercial | One-time token, CA, JWT |
| [Netmaker](https://github.com/gravitl/netmaker) | Apache-2.0. Directory `pro/`: paid licence for production | Gravitl (background knowledge) | 1.8.0 (2026-11-17) | Tag management and the newer access control lists are Pro | Enrollment key |
| [ZeroTier](https://github.com/zerotier/ZeroTierOne) | Agent MPL-2.0. **Controller: source-available, non-commercial use only** | ZeroTier | 1.16.2 (2026-05-28) | Commercial self-hosting of the controller needs a [commercial agreement](https://docs.zerotier.com/enterprise-deployment/) | Controller authorisation |
| [Firezone](https://github.com/firezone/firezone) | Apache-2.0 | Firezone | gateway 1.6.6 (2026-12-05) | Support status for self-hosting could not be verified | Service account token |
| [Pangolin](https://github.com/fosrl/pangolin) | AGPLv3 by default, marked files under a commercial licence | Fossorial | 1.28.3 (2026-12-09) | Roles for machine clients need Cloud or Enterprise. Enterprise is free for personal use and small organizations below 100,000 USD revenue | ID and secret |

**Identity-aware proxies**

| Solution | Licence | Maintainer | Latest release | Missing in the free edition |
|---|---|---|---|---|
| [Pomerium](https://github.com/pomerium/pomerium) | Apache-2.0 (Core) | Pomerium | 0.34.3 (2026-12-10) | Service accounts are part of Enterprise and Zero |
| [Teleport](https://github.com/gravitational/teleport) | Source code AGPLv3. **Official Community binaries: separate commercial licence** | Teleport (Gravitational) | 18.11.10 reported by the API, documentation mentions 18.11.16 | See below |
| [HashiCorp Boundary](https://github.com/hashicorp/boundary) | **Business Source License**, not FOSS. Licensor is IBM | HashiCorp, an IBM company | Community 0.21.3 (2026-04-30) | See below |

### 5.2 Licence traps and recent changes

- **Teleport Community Edition:** the [feature matrix](https://goteleport.com/docs/feature-matrix/) limits free use of the binaries to companies with fewer than 100 employees and less than 10 million USD annual revenue. Self-compiled code is AGPLv3. "Agent identity" (certificates per agent, link to an owner) is an Enterprise feature. Community includes the proxying of MCP servers and an audit log for tool calls. **primary-sourced**
- **Boundary:** the documentation lists version 1.2.0 (2026-11-30) with "Editions: HCP and Enterprise" and a JWT authentication method in public preview, aimed at agents and pipelines. The community repository is at 0.21.3. That new functions now appear only in paid editions is an **inference** from these two facts.
- **ZeroTier:** often described as open source. For companies that host their own controller, this is not correct. **primary-sourced**
- **PacketFence:** now published as "Network Access Control by Akamai". **primary-sourced**
- **OpenZiti 2.0.9** fixes two security advisories. One of them (GHSA-5m4x-r6jg-v3wq, High) allowed SPIFFE identifiers from a router's certificate request to be copied into signed certificates. Use at least this version. **primary-sourced**
- **NetBird:** the missing traffic event logging matters for agents, because the audit function of section 1.3 is then incomplete. The fact is **primary-sourced**, the assessment is **inference**.

### 5.3 Pomerium and MCP

Pomerium can act as [proxy for MCP servers](https://www.pomerium.com/docs/capabilities/mcp) with policies per tool. A service account represents a specific user, or a client application passes an external token, so that calls keep the user identity. **primary-sourced**. This is one of the few self-hostable components that has layer 7 knowledge of agent tools and user identity at the same time (**inference**).

### 5.4 Further details

- **Vendor prices (vendor price pages, change often, re-check before quoting):** Pomerium Zero Business 9 USD per user and month with monthly billing (7 USD is listed as the alternative), Personal is free. Firezone Starter is free for up to 6 users and 10 service accounts. [Managed Nebula](https://nebula.defined.net/docs/) is free for up to 100 hosts. **primary-sourced, vendor**
- **Other FOSS components checked for release status only:** Defguard 2.2.1 (2026-11-27, AGPL with an enterprise directory), Antrea 2.7.0 (2026-08-15), OVN-Kubernetes 1.4.0 (2026-09-04), Kube-OVN 1.17.4, step-ca 0.30.2, EasyTier 2.6.4. step-ca is a certificate authority and could issue certificates for EAP-TLS or mTLS (background knowledge). **primary-sourced** for the versions
- **agent-sandbox roadmap (planned, not available):** association of a pod identity and attachment of a NetworkPolicy at claim time. This would allow policies per sandbox instead of per template. **primary-sourced**

**Corroboration of this section:** strong for versions and licences. Moderate for missing features, because edition tables change often.

---

## 6. On-premise commercial solutions

This section is the weakest of the product sections. Most agent features were announced in 2026, and the vendors often do not state whether they work fully on-premise. All feature descriptions are **vendor claims**. The company size column is **inference**. No official list prices were found for the products in this table. Prices for some smaller products are in section 5.4.

| Solution | Identity basis | Fully on-premise? | AI-agent features and status | Realistic fit |
|---|---|---|---|---|
| [VMware vDefend (Broadcom)](https://www.vmware.com/docs/vmw-vdefend-ds) | Tags, VM attributes, user groups. Enforced in the hypervisor | Yes, as licensed add-on to VMware Cloud Foundation | [2026-09-02](https://community.broadcom.com/blogs/michelle-plato/2026/09/02/agentic-zero-trust-and-threat-defense-new-vmware-v): "announcing **plans** to deliver Agentic Zero Trust". Not shown as GA | Large companies that already use VMware |
| Cisco ISE / TrustSec | 802.1X identity mapped to a security group tag (snippet only) | ISE: yes. Agent features: no | [2026-03-23](https://newsroom.cisco.com/c/r/newsroom/en/us/a/y2026/m03/cisco-reimagines-security-for-the-agentic-workforce.html): agents registered in Duo and mapped to an accountable human, MCP gateway in Secure Access. These are cloud services. Agent features in ISE could not be corroborated | Large companies with Cisco networks |
| Illumio Core | Workload labels, host agent | Core has an on-premise variant | ["AI Agent Detection and Enforcement"](https://product-docs-repo.illumio.com/Tech-Docs/Core/26.1/Admin/out/en/ai-agent-detection-and-enforcement-for-ven-and-pce.html): Insights detects agent processes. Availability on-premise not confirmed | Medium to large |
| Akamai Guardicore | Process-level policy, host agent | Not confirmed | Material about agents exists (snippet only) | Medium to large |
| [Zero Networks](https://zeronetworks.com/blog/ai-segmentation-is-here) | Identity-based segmentation | Not confirmed | "AI Segmentation" announced 2026-04-21 | Medium to large |
| [Elisity](https://www.elisity.com/blog/zero-trust-for-ai-agents-network) | Identity of the device or workload, enforced on existing switches | Enforcement local, control plane not confirmed | States that enforcement "operates outside the agent runtime". Does not identify individual agents | Large campus networks |
| [Tigera Lynx](https://www.helpnetsecurity.com/2026/06/17/tigera-lynx/) | Identity provider or SPIFFE/SPIRE, JWT per hop | Kubernetes-native. Self-managed operation implied, not confirmed | GA 2026-06-17. Cedar policies with default deny | Teams with Kubernetes platform |
| NetFoundry | OpenZiti identity (certificate or JWT) | Yes, the vendor names air-gapped operation | MCP and LLM gateways, press release 2026-06-02 | Small to large |
| [Teleport Enterprise](https://goteleport.com/docs/feature-matrix/) | Short-lived certificates | Yes, self-hosted edition | Agent identity with owner link. "Beams" (isolated agent runtime) is beta and only in the cloud edition | Small to large |
| Palo Alto Networks | Identity products after the CyberArk acquisition | Not found for the agent products | AI gateway and agent identity announced as GA in 2026 (snippet only) | Large |
| [Fortinet FortiOS 8.0](https://securitybrief.co.uk/story/fortinet-unveils-fortios-8-0-with-ai-quantum-safe) | Firewall policies | Firewall: yes | Visibility for MCP and A2A traffic. This is traffic detection, not agent identity | Small to large |
| HPE Aruba ClearPass | 802.1X, device roles | Yes (background knowledge) | Agent features could not be corroborated | Medium to large |

Observations:

- For most classic segmentation vendors, "AI agent support" in 2026 means **discovery and visibility** of agent processes or MCP traffic. A separate cryptographic identity per agent, with a link to a human owner, was documented only for Teleport Enterprise, Cisco Duo (cloud) and Tigera Lynx. (**inference** from the table)
- Cisco [reported in its blog](https://blogs.cisco.com/security/cisco-doubles-down-on-identity) that the acquisition of Astrix, a company for non-human identities, was completed in June 2026, and that a "Privileged Infrastructure Access" function for persons and agents was introduced in October. **primary-sourced, vendor claim**
- Zero Networks also announced ["Least Agency Enforcement"](https://www.csoonline.com/article/4204394/) in August 2026. **single-source**
- Broadcom's AgentMinder, an agent authorization control plane, [was reported together with the vDefend news](https://www.storagereview.com/news/broadcom-agentminder-debuts-alongside-vdefend-avi-and-truesource-upgrades-for-agentic-ai-security). Availability is unclear. **single-source**
- For a small team without existing enterprise infrastructure, the FOSS solutions of section 5 together with a commercial support contract are more realistic (**inference**).

**Corroboration of this section:** weak to moderate.

---

## 7. Cloud solutions

### 7.1 AWS

- **VPC Lattice** [auth policies](https://docs.aws.amazon.com/vpc-lattice/latest/ug/auth-policies.html) are IAM policies on a service. The caller is identified by its signed request. Both the service policy and the caller's identity policy must allow the call. This is a network path that consumes workload identity. **primary-sourced**
- **VPC endpoint policies** restrict which principals can use an endpoint. Condition keys such as `aws:SourceVpc` and `aws:SourceVpce` let an IAM policy require a network path. **primary-sourced**
- **Security groups** can refer to other security groups. They are group membership, not identity, and outbound traffic is open by default. **primary-sourced**, classification is inference.
- **IAM identity for agents and workloads (preview, December 2026):** [each agent or workload gets its own SPIFFE identity](https://aws.amazon.com/blogs/security/aws-iam-now-gives-each-ai-agent-and-workload-its-own-identity-preview/), with attestation, short-lived tokens or certificates, new condition keys (for example `aws:OriginIdentity/Subject`) and entries in CloudTrail. Supported at the start: EKS and AgentCore. **primary-sourced, preview**
  - Combining these keys with `aws:SourceVpce` would require the correct identity **and** the correct network path (**inference**).
  - The origin identity is either a workload or a user. This key alone does not express both (**inference**).
- **Bedrock AgentCore:** the workload access token contains "both user identity and agent identity", but is used with AgentCore's own services. Policy in AgentCore (GA 2026-03-03) evaluates Cedar rules at the gateway, outside of the agent's code. **primary-sourced**
- **Limits for network separation:** agents with the same subnet and security group configuration share network interfaces. An [AWS sample for Claude Code on AgentCore](https://aws.amazon.com/blogs/machine-learning/extend-claude-code-to-remote-sessions-on-amazon-bedrock-agentcore-with-security-controls/) uses private subnets, VPC endpoints and a DNS Firewall, and says that its deny list "doesn't stop other HTTPS traffic". It recommends an allow list in AWS Network Firewall. **primary-sourced**
- AWS Verified Access provides VPN-less access for users to applications. No use for agents was found.

### 7.2 Microsoft Azure and Entra

- **Application security groups** group the network interfaces of VMs. This is membership, not identity. Azure Virtual Network Manager adds admin rules that are evaluated before the normal network security groups. **primary-sourced**
- **Global Secure Access for agents** provides web filtering and similar controls [for Microsoft Copilot Studio agents](https://learn.microsoft.com/en-us/entra/global-secure-access/concept-secure-web-ai-gateway-agents) (page updated 2026-12-05). Forwarding is configured per Power Platform environment, and the policies come from a tenant-wide baseline profile. They are not defined per agent. **primary-sourced**
- **Entra Private Access** is documented for users with the client software. Use for general workloads or coding agents was not documented. **could not be corroborated**
- Further items of November 2026 are previews: a cloud firewall for Global Secure Access clients, lifecycle policies for agent identities, and discovery of local agents including Claude Code (the last one snippet only).
- **Assessment (inference):** Entra has a strong agent identity (Entra Agent ID, already in the chapter), but the connection between this identity and the network control is so far limited to Copilot Studio.

### 7.3 Google Cloud

Google showed the most complete connection of agent identity and network control (**inference** from the following points).

- [**Agent Identity**](https://docs.cloud.google.com/iam/docs/agent-identity-overview): each agent gets a SPIFFE-based principal and an X.509 certificate that is valid for 24 hours and renewed automatically. A context-aware access policy enforces mTLS and DPoP token binding by default, so that stolen tokens cannot be replayed outside the trusted runtime. Audit logs distinguish between an agent that acts for itself and one that acts for a user. GA for Agent Runtime, other runtimes partly preview. **primary-sourced**
- **VPC Service Controls** accept agent identities as principals in ingress and egress rules. This was preview from 2026-06-06 and is [**GA since 2026-06-29**](https://docs.cloud.google.com/vpc-service-controls/docs/release-notes). **primary-sourced**. A perimeter rule can thus name an individual agent. VPC Service Controls protect Google APIs and are not a general packet firewall (second part is background knowledge).
- [**Agent Gateway**](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/gateways/agent-gateway-overview): a network entry and exit point for agents. "By default, all connections are blocked unless an explicit IAM policy grants access." Parts are labelled preview or limited preview. The access documentation labels the gateway as preview. **primary-sourced**, re-check the status.
- [**Secure tags**](https://docs.cloud.google.com/firewall/docs/tags-firewalls-overview) are attached to VMs, controlled by IAM and usable in firewall policies. In contrast to simple network tags, only authorised principals can assign them. **primary-sourced**

### 7.4 Vendor-neutral services (SASE, ZTNA)

- **Cloudflare Mesh** ([2026-04-14](https://blog.cloudflare.com/mesh/)) is the new name and extension of WARP Connector. Nodes run headless on Linux with a token. 50 nodes and 50 users are free.
  - Cloudflare describes the main gap very clearly: the nodes "share an identity at the network layer", and "Gateway sees your device identity but not the agent's". The target does not know which agent is calling and who authorized it. Cloudflare plans a model with a human principal, an agent and a scope. **primary-sourced**. It is the best quotable source for the on-behalf-of gap.
  - Also useful: "The network enforces what the agent can reach. The MCP server enforces what the agent can do."
  - Since [2026-09-29](https://developers.cloudflare.com/changelog/product/mesh/), logs distinguish Mesh nodes and Workers from user devices, and name the Worker that started a session. This is an improvement of the audit function, not of policy. No evidence was found that the planned agent identity model is available. **primary-sourced / could not be corroborated**
- **Twingate:** the [documentation](https://www.twingate.com/docs/services) describes service keys with a default lifetime of 365 days. The product page shows OIDC for non-human identities. No documentation for it was found. **single-source**
- **Netskope with Aembit:** [the blog](https://www.netskope.com/blog/identify-manage-and-control-ai-agents-with-netskope-and-aembit) describes a "blended identity" and formulates the correct question: "Is this specific user, using this specific agent, authorized to access this specific resource right now?" This is done by the MCP authorization server and gateway of Aembit, not by the network layer. Availability not confirmed. **primary-sourced vendor claim**
- **Zscaler** announced an AI broker and gateway in 2026 (snippet only, availability not confirmed). **single-source**
- **Tailscale:** mesh VPN with hosted control plane, tags, and enrollment through workload identity federation. See the notes of 2026-12-14.

### 7.5 Can the network control express agent and human together?

| Service | Agent | Human | Both in one decision |
|---|---|---|---|
| AWS VPC Lattice, endpoint policies | Yes, IAM role | Only as separate principal | Not shown |
| AWS AgentCore Gateway with Policy | Yes | Yes | Yes, but at application level inside AgentCore |
| AWS IAM agent identity (preview) | Yes | Yes | One origin identity, see 7.1 |
| Azure Global Secure Access for agents | Per environment | Not shown | No |
| Google Agent Identity with Agent Gateway | Yes | Yes, as delegated identity | Closest match. Partly preview |
| Cloudflare Mesh | Node only | Yes, user devices | No, the vendor names this gap |
| Netskope with Aembit | Yes | Yes | Yes, at the MCP gateway (vendor claim) |

The table is **inference** from the sources in 7.1 to 7.4.

**Corroboration of this section:** strong for AWS and Google documentation, moderate for Azure, weak for the SASE vendors except Cloudflare. Preview features can change quickly.

---

## 8. Comparison and selection guidance

### 8.1 Comparison of the approaches

The ratings are **inference**. The underlying facts are in sections 2 to 7.

| | VLAN | VLAN with 802.1X (EAP-TLS) | Hypervisor SDN, tags | Kubernetes policies (Cilium, Calico) | Service mesh (Istio, Linkerd) | Mesh VPN, overlay | Identity-aware proxy | Cloud agent identity |
|---|---|---|---|---|---|---|---|---|
| **Identity basis** | None, location only | Device certificate | Platform metadata | Pod labels, service account | Certificate with service account | Node key or certificate, tag | User or machine token, certificate | Attested workload identity |
| **Granularity** | Subnet, VM port | Host or port | VM | Pod | Pod or service account | Node. Process only with an embedded SDK | Request | Agent or workload |
| **Enrollment** | Manual or by hypervisor API | Certificate distribution | By hypervisor API | Automatic with pod creation | Automatic | Setup key, token, sometimes OIDC | Login or token | Automatic |
| **Expiry and revocation** | None, change the tag | Certificate expiry, RADIUS session | Change or delete the tag | Delete the pod or label | Short-lived certificates | Product-specific, often long-lived for machines | Short sessions | Short-lived, automatic |
| **Encryption** | No | Only with MACsec | Not by default | Optional | Yes, mTLS | Yes | TLS | Yes, TLS or mTLS |
| **Layer 7 awareness** | No | No | Product-specific | Partly | Yes | Mostly no | Yes | At the gateway |
| **On behalf of a human** | No | No | No | No | Possible with an additional JWT | Normally no: user **or** tag | Possible | Partly |
| **Operational effort** | Low | Medium to high | Medium | Medium, if Kubernetes exists | High | Low to medium | Medium | Low to medium, with provider lock-in |
| **Best fit** | Any size, as basis | Companies with managed switches | Teams with their own virtualization | Platform teams | Larger platform teams | Single developers to medium teams | Teams with internal web applications and MCP servers | Teams already in this cloud |

### 8.2 Where enforcement must sit

- An agent with shell access can change everything inside its own environment: environment variables, routes, local firewall rules and client software. The PEP must therefore be outside the guest: at the hypervisor, the node kernel, the switch, a gateway or the target system (**inference**, supported by the next points).
- Supporting sources:
  - Istio documents that a pod can [intentionally bypass its sidecar](https://istio.io/latest/docs/ops/best-practices/security/). **primary-sourced**
  - Docker Sandboxes send [every outbound TCP request through a proxy on the host](https://docs.docker.com/ai/sandboxes/governance/local/). Other protocols are blocked by default. **primary-sourced**
  - AWS evaluates AgentCore policies outside of the agent's code. **primary-sourced**
  - Elisity makes the same point for switches. **vendor claim**
- `HTTPS_PROXY` is a convention, not a control. It [does not cover raw TCP, UDP or QUIC](https://dev.to/luckypipewrench/three-things-set-httpsproxy-cannot-stop-1bge). **single-source**, consistent with general knowledge.

### 8.3 Interaction with an egress proxy: the overlay as bypass

**Claim:** if an agent can start its own encrypted overlay (VPN client, WireGuard, tunnel tool) inside the sandbox, the egress proxy sees at most one encrypted connection to a relay or peer. It can no longer inspect the real destinations.

**Status: inference.** No source was found that documents exactly this case for agent sandboxes. The following sourced facts support it:

- Mesh VPN relays forward traffic they cannot decrypt ([NetBird](https://docs.netbird.io/about-netbird/how-netbird-works), [Tailscale](https://tailscale.com/kb/1232/derp-servers)). NetBird has a WebSocket-based relay, so blocking UDP alone is probably not sufficient (last part is **inference**). **primary-sourced**
- A missing TUN device does not prevent it. Tailscale offers [userspace networking](https://tailscale.com/kb/1112/userspace-networking). **primary-sourced**
- Filters based only on the TLS server name have known gaps. Vercel documents [domain fronting and literal IP addresses in allowed ranges](https://vercel.com/docs/sandbox/concepts/firewall.md) as such cases. **primary-sourced**

**Countermeasures (inference):**

1. Use default-deny egress with a destination allow list, enforced outside the guest. Block UDP and ICMP from the sandbox.
2. Do not put relay and control servers of VPN products on the allow list of the sandbox.
3. If an overlay is wanted, run its client **outside** the sandbox, for example on the host or a gateway VM. The overlay identity then belongs to the sandbox slot, and the agent never holds the node key.
4. If the client must run inside the sandbox, treat the overlay's policy as the egress policy, and forbid exit nodes and subnet routes for this identity.

**An allow list is also an attack path.** GitLab describes [an agent that escaped through two zero-day vulnerabilities in an allow-listed package proxy](https://about.gitlab.com/blog/ai-agent-sandbox/) (2026-08-12, refers to a talk by OpenAI). **single-source**. Every allowed service belongs to the trusted computing base of the sandbox (**inference**).

### 8.4 Combine network identity with application tokens

The recommended pattern is that **both must match**: the connection comes from the expected agent identity, and the request carries a token that names the human and the permitted scope.

- **Best source:** [Red Hat, 2026-06-10](https://next.redhat.com/2026/06/10/wiring-zero-trust-identity-for-ai-agents-spiffe-token-exchange-and-kagenti/). mTLS answers which service is calling, the JWT answers on whose behalf. "Both are verified independently—a compromised service can't forge the JWT, and a stolen JWT can't bypass mTLS". The example uses SPIRE certificates with a lifetime of one hour and token exchange according to RFC 8693. **primary-sourced, one implementation**
- NIST SP 800-207A requires both a service identity and an end-user identity (ID-SEG-REC-2 to 5). **primary-sourced**
- Google binds tokens to the certificate of the agent (mTLS and DPoP). **primary-sourced**
- **inference:** with a mesh VPN, the same pattern is possible without a service mesh. The target accepts a token only if the connection comes from the node or tag to which the token was issued. The benefit is that a token exfiltrated by prompt injection is useless outside the network.
- **Limit (inference):** the combination does not stop a prompt-injected agent that misuses its valid identity and valid token from the correct network. Narrow scopes, approval steps and monitoring are still necessary.

### 8.5 Selection guidance by team size

Entirely **inference**.

| Situation | Reasonable start | Next step |
|---|---|---|
| Single developer, agents on one workstation | Sandbox with egress proxy. No additional network layer necessary | Mesh VPN, if agents need private services on other machines |
| Small team, own server with VMs | One VLAN or SDN segment per trust class, default-deny firewall between them, one VM per agent | Overlay with tags and short-lived enrollment (Headscale, NetBird, Nebula, OpenZiti). Check licence conditions |
| Medium team with Kubernetes | agent-sandbox with **custom** egress allow list, Cilium or Calico | Service mesh or SPIFFE identity plus user token |
| Company with managed campus network | 802.1X with EAP-TLS for agent hosts, dynamic VLANs | Microsegmentation product, identity-aware proxy for MCP and internal applications |
| Cloud-first team | Native workload identity with private endpoints | Agent-specific identity features as soon as they are GA |

Questions for the selection:

1. Does each agent need its own identity, or is a class of agents sufficient?
2. Can the agent enroll without a stored secret?
3. Does the identity expire without human action, also for machine nodes?
4. Is the policy enforced outside the agent's environment?
5. Are connection logs included in the edition that is used?
6. How does the target system learn which human is responsible?

**Corroboration of this section:** the combination pattern and the enforcement rule have good support. The ratings, the team-size advice and the overlay bypass are our own analysis.

---

## Synthesis for the book (analysis, not sourced fact)

1. **Position of the network layer.** It answers "which node may reach which service". It does not answer "for whom" and "for which purpose". It complements the identity mechanisms that the chapter already describes, and does not replace them.
2. **Main benefit for agents.** The control works also when the agent itself is manipulated. A prompt-injected agent with valid credentials still cannot reach a system to which no network path exists.
3. **Main limit.** Network identity belongs to the node. One sandbox or VM per agent is the precondition for a meaningful identity. With several agents in one VM, they share one identity.
4. **Quality levels.** A location (VLAN, IP address) is containment. A key or certificate is authentication of the node. Attestation also covers the workload. Only the combination with a user-bound token covers delegation.
5. **The on-behalf-of gap is structural.** In the products examined, a connection normally represents a user or a machine. Cloudflare says this openly. Google and the mTLS plus JWT pattern come closest to a solution.
6. **Suggested diagram:** agent sandbox, enforcement point outside the guest, then target service. The network identity is checked at the enforcement point, the user token at the target. Both must match.
7. **Suggested tone.** Describe segmentation as a second line of defence. The sources agree that it reduces damage, and several say that it must not be the primary control.

## Open gaps

- The updated edition (about October/November 2026) of the Five Eyes guidance could not be read.
- CISA microsegmentation Part Two: no publication found.
- Anthropic's full zero trust guide was not read. Quotes come from two vendors.
- Illumio, Akamai Guardicore, Zero Networks, Elisity, Tigera Lynx: deployment model of the agent features on-premise.
- Cisco ISE and HPE Aruba ClearPass: agent-specific features.
- Broadcom Agentic Zero Trust and AgentMinder: release dates.
- Zscaler, Netskope, Palo Alto Networks: GA status and original pages.
- Cloudflare: availability of the planned agent identity model.
- Twingate: documentation of OIDC for non-human identities.
- Firezone: support status of self-hosting.
- Calico: exact assignment of features to the open-source and paid editions.
- OpenZiti: no tested recipe for enrollment with CI or Kubernetes tokens.
- Teleport: exact latest version (API and documentation differ).
- Release dates for Open vSwitch and OVN were not recorded.
- NIST SP 800-125B (secure virtual network configuration) was not examined.
- No academic evaluation was found.

## Sources

Standards and public guidance

1. NIST SP 800-207: https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-207.pdf
2. NIST SP 800-207A: https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-207A.pdf
3. CISA, Microsegmentation in Zero Trust Part One: https://www.cisa.gov/sites/default/files/2025-07/ZT-Microsegmentation-Guidance-Part-One_508c.pdf
4. Careful Adoption of Agentic AI (Canadian Cyber Centre copy): https://cyber.gc.ca/en/guidance/careful-adoption-agentic-ai
5. NIST NCCoE concept paper: https://www.nccoe.nist.gov/sites/default/files/2026-02/accelerating-the-adoption-of-software-and-ai-agent-identity-and-authorization-concept-paper.pdf
6. NIST NCCoE summary of comments (snippet only): https://pages.nist.gov/nccoe-ai-identity/summary-of-comments.html
7. OWASP ASI03: https://genai.owasp.org/agentic-applications-2026/asi03-identity-and-privilege-abuse/
8. OWASP ASI07: https://genai.owasp.org/agentic-applications-2026/asi07-insecure-inter-agent-communication/
9. CSA, Securing Agentic AI with Zero Trust Microsegmentation: https://cloudsecurityalliance.org/blog/2026/10/06/securing-agentic-ai-with-zero-trust-microsegmentation
10. CSA research note on lateral movement: https://labs.cloudsecurityalliance.org/research/csa-research-note-ai-induced-lateral-movement-20260309/
11. Google BeyondCorp: https://cloud.google.com/beyondcorp
12. Google BeyondProd: https://cloud.google.com/docs/security/beyondprod
13. Anthropic, Zero Trust for AI agents (landing page): https://claude.com/blog/zero-trust-for-ai-agents
14. Elisity on the Anthropic guide: https://www.elisity.com/blog/zero-trust-for-ai-agents-network
15. Pomerium on the Anthropic guide: https://www.pomerium.com/blog/understanding-anthropics-zero-trust-for-ai-agents-guide
16. Cisco, Identity is the Battleground: https://blogs.cisco.com/?p=487970
17. Red Hat, SPIFFE, token exchange and Kagenti: https://next.redhat.com/2026/06/10/wiring-zero-trust-identity-for-ai-agents-spiffe-token-exchange-and-kagenti/

VLAN, 802.1X, RADIUS

18. IEEE 802.1X: https://1.ieee802.org/security/802-1x/
19. RFC 3580: https://www.rfc-editor.org/rfc/rfc3580
20. RFC 5216: https://www.rfc-editor.org/rfc/rfc5216
21. RFC 9190: https://www.rfc-editor.org/rfc/rfc9190
22. RFC 5517: https://www.rfc-editor.org/rfc/rfc5517
23. RFC 7348: https://www.rfc-editor.org/rfc/rfc7348
24. NVIDIA Cumulus Linux 802.1X: https://docs.nvidia.com/networking-ethernet-software/cumulus-linux-519/Layer-1-and-Switch-Ports/802.1X-Interfaces/
25. Linux bridge documentation: https://www.kernel.org/doc/html/latest/networking/bridge.html
26. BlastRADIUS: https://blastradius.fail/
27. VLAN hopping: https://en.wikipedia.org/wiki/VLAN_hopping
28. Proxmox VM configuration: https://pve.proxmox.com/pve-docs/chapter-qm.html
29. PacketFence installation guide: https://www.packetfence.org/doc/PacketFence_Installation_Guide.html
30. PacketFence: https://www.packetfence.org/
31. FreeRADIUS: https://github.com/FreeRADIUS/freeradius-server
32. OPNsense: https://github.com/opnsense/core

SDN, Kubernetes, service mesh

33. Kubernetes NetworkPolicy: https://kubernetes.io/docs/concepts/services-networking/network-policies/
34. Network Policy API: https://github.com/kubernetes-sigs/network-policy-api
35. Network Policy API implementations: https://network-policy-api.sigs.k8s.io/implementations/
36. Cilium identity: https://docs.cilium.io/en/stable/security/network/identity/
37. Cilium upgrade notes: https://docs.cilium.io/en/stable/operations/upgrade/
38. Cilium repository: https://github.com/cilium/cilium
39. Calico overview: https://docs.tigera.io/calico/latest/about/
40. Calico service account rules: https://docs.tigera.io/calico/latest/network-policy/policy-rules/service-accounts
41. Calico repository: https://github.com/projectcalico/calico
42. Istio security concepts: https://istio.io/latest/docs/concepts/security/
43. Istio security best practices: https://istio.io/latest/docs/ops/best-practices/security/
44. Istio news and bulletins: https://istio.io/latest/news/
45. Istio repository: https://github.com/istio/istio
46. Linkerd automatic mTLS: https://linkerd.io/2/features/automatic-mtls/
47. Linkerd policy: https://linkerd.io/2/features/server-policy/
48. Linkerd repository: https://github.com/linkerd/linkerd2
49. agent-sandbox repository: https://github.com/kubernetes-sigs/agent-sandbox
50. agent-sandbox API types: https://github.com/kubernetes-sigs/agent-sandbox/blob/main/extensions/api/v1beta1/sandboxtemplate_types.go
51. agent-sandbox network policy example: https://github.com/kubernetes-sigs/agent-sandbox/tree/main/examples/policy/network-policy-management
52. agent-sandbox Cilium egress example: https://github.com/kubernetes-sigs/agent-sandbox/tree/main/examples/demo-cilium-egress
53. Open vSwitch: https://www.openvswitch.org/
54. OVN releases: https://www.ovn.org/en/releases/
55. SPIRE: https://github.com/spiffe/spire

Overlays and proxies

56. WireGuard: https://www.wireguard.com/
57. Nebula documentation: https://nebula.defined.net/docs/
58. Nebula repository: https://github.com/slackhq/nebula
59. ZeroTier protocol: https://docs.zerotier.com/protocol/
60. ZeroTier rules: https://docs.zerotier.com/rules/
61. ZeroTier SSO: https://docs.zerotier.com/sso/
62. ZeroTier enterprise deployment: https://docs.zerotier.com/enterprise-deployment/
63. ZeroTier repository: https://github.com/zerotier/ZeroTierOne
64. NetBird documentation: https://docs.netbird.io/
65. NetBird, how it works: https://docs.netbird.io/about-netbird/how-netbird-works
66. NetBird self-hosted and cloud comparison: https://docs.netbird.io/about-netbird/self-hosted-vs-cloud
67. NetBird Agent Network: https://docs.netbird.io/agent-network
68. NetBird Agent Network, how it works: https://docs.netbird.io/agent-network/how-it-works
69. NetBird Agent Network, existing self-hosted: https://docs.netbird.io/agent-network/existing-self-hosted
70. NetBird repository: https://github.com/netbirdio/netbird
71. Netmaker enrollment keys: https://docs.netmaker.io/docs/features/enrolment-keys
72. Netmaker repository: https://github.com/gravitl/netmaker
73. Headscale registration: https://headscale.net/stable/ref/registration/
74. Headscale OIDC: https://headscale.net/stable/ref/oidc/
75. Headscale repository: https://github.com/juanfont/headscale
76. OpenZiti external JWT signers: https://netfoundry.io/docs/openziti/active/learn/core-concepts/security/authentication/external-jwt-signers
77. OpenZiti forum thread (title only): https://openziti.discourse.group/t/enrolltotokenenabled-not-creating-user-with-jit/5434
78. OpenZiti repository: https://github.com/openziti/ziti
79. NetFoundry MCP Gateway: https://netfoundry.io/docs/mcp-gateway/intro
80. NetFoundry LLM Gateway: https://netfoundry.io/docs/llm-gateway/intro
81. Firezone actors: https://www.firezone.dev/kb/concepts/actors
82. Firezone with GitHub Actions: https://www.firezone.dev/kb/common-workflows/github-actions
83. Firezone repository: https://github.com/firezone/firezone
84. Pangolin machine clients: https://docs.pangolin.net/manage/clients/machine-clients.md
85. Pangolin repository: https://github.com/fosrl/pangolin
86. Pomerium MCP: https://www.pomerium.com/docs/capabilities/mcp
87. Pomerium repository: https://github.com/pomerium/pomerium
88. Teleport feature matrix: https://goteleport.com/docs/feature-matrix/
89. Teleport repository: https://github.com/gravitational/teleport
90. HashiCorp Boundary repository: https://github.com/hashicorp/boundary
91. Tailscale DERP: https://tailscale.com/kb/1232/derp-servers
92. Tailscale userspace networking: https://tailscale.com/kb/1112/userspace-networking

Commercial on-premise

93. VMware vDefend data sheet: https://www.vmware.com/docs/vmw-vdefend-ds
94. Broadcom, Agentic Zero Trust: https://community.broadcom.com/blogs/michelle-plato/2026/09/02/agentic-zero-trust-and-threat-defense-new-vmware-v
95. StorageReview on AgentMinder: https://www.storagereview.com/news/broadcom-agentminder-debuts-alongside-vdefend-avi-and-truesource-upgrades-for-agentic-ai-security
96. Cisco newsroom, 2026-03-23: https://newsroom.cisco.com/c/r/newsroom/en/us/a/y2026/m03/cisco-reimagines-security-for-the-agentic-workforce.html
97. Illumio, AI agent detection: https://product-docs-repo.illumio.com/Tech-Docs/Core/26.1/Admin/out/en/ai-agent-detection-and-enforcement-for-ven-and-pce.html
98. Zero Networks, AI Segmentation: https://zeronetworks.com/blog/ai-segmentation-is-here
99. Help Net Security on Tigera Lynx: https://www.helpnetsecurity.com/2026/06/17/tigera-lynx/
100. SecurityBrief on FortiOS 8.0: https://securitybrief.co.uk/story/fortinet-unveils-fortios-8-0-with-ai-quantum-safe

Additional vendor sources

101. Cisco, identity announcements: https://blogs.cisco.com/security/cisco-doubles-down-on-identity
102. CSO Online on Zero Networks: https://www.csoonline.com/article/4204394/

Cloud and sandbox egress

103. AWS VPC Lattice auth policies: https://docs.aws.amazon.com/vpc-lattice/latest/ug/auth-policies.html
104. AWS IAM agent and workload identity (preview): https://aws.amazon.com/blogs/security/aws-iam-now-gives-each-ai-agent-and-workload-its-own-identity-preview/
105. AWS, Claude Code on AgentCore: https://aws.amazon.com/blogs/machine-learning/extend-claude-code-to-remote-sessions-on-amazon-bedrock-agentcore-with-security-controls/
106. Microsoft Global Secure Access for agents: https://learn.microsoft.com/en-us/entra/global-secure-access/concept-secure-web-ai-gateway-agents
107. Google Agent Identity: https://docs.cloud.google.com/iam/docs/agent-identity-overview
108. Google VPC Service Controls release notes: https://docs.cloud.google.com/vpc-service-controls/docs/release-notes
109. Google Agent Gateway: https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/gateways/agent-gateway-overview
110. Google secure tags: https://docs.cloud.google.com/firewall/docs/tags-firewalls-overview
111. Cloudflare Mesh: https://blog.cloudflare.com/mesh/
112. Cloudflare Mesh changelog: https://developers.cloudflare.com/changelog/product/mesh/
113. Twingate services: https://www.twingate.com/docs/services
114. Netskope and Aembit: https://www.netskope.com/blog/identify-manage-and-control-ai-agents-with-netskope-and-aembit
115. Docker Sandboxes local policy: https://docs.docker.com/ai/sandboxes/governance/local/
116. Vercel Sandbox firewall: https://vercel.com/docs/sandbox/concepts/firewall.md
117. DEV Community, limits of HTTPS_PROXY: https://dev.to/luckypipewrench/three-things-set-httpsproxy-cannot-stop-1bge
118. GitLab, AI agent sandbox: https://about.gitlab.com/blog/ai-agent-sandbox/
