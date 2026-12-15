# Summary — Tailscale as agent identity / network-segmentation layer for small teams

Full research: `raw-tagged-nodes-and-ephemeral-auth-keys--acls-grants-and-app-capabilities--identity-aware-internal-services--workload-identity-federation-and-oauth-clients--ai-and-agent-specific-offerings.md` (same folder; 61 numbered sources).

**This summary is a navigation aid, not a substitute.** Pull exact figures, quotes, dates and citation links from the raw file, not from here.

Research date: 2026-12-14. Target chapter: `src/security.md` § Agent Identity (small-company subsection, Identity Provisioning and Standards) and § Role Management and Access Control.

Legend: 🟢 primary (official vendor docs/blog/repo) · 🟡 corroborated secondary · 🟠 single-source · ⚪ could not be corroborated · 🔵 this research's own inference/analysis

---

## 1. Tagged nodes, auth keys, ephemeral nodes — 🟢

- Tailscale's docs call tags "essentially service accounts". They are its non-human identity model, and their owners are controlled through `tagOwners` in the policy file.
- **A device is *either* user-owned *or* tagged, never both.** Adding a tag removes the user identity.
- **Auth key types:** one-off, reusable (Tailscale itself warns about these), ephemeral, pre-approved, and tagged. Auth keys last at most 90 days, which is also the effective default.
- **When an auth key expires, nodes it already enrolled stay authorised.** Node keys expire after 180 days by default, but **key expiry is disabled by default for tagged nodes**. That works against the book's "expiring soon" rule unless you configure it deliberately.
- **Ephemeral nodes** are removed 30–60 minutes after their last activity, or immediately on `tailscale logout` or a `--state=mem:` exit.
- 🔵 A tagged, ephemeral, pre-approved, one-off key per agent run maps well onto "one identity per agent, scoped narrowly, expiring soon" at the network layer.

## 2. Grants, app capabilities, autogroups, posture, SSH — 🟢 (grants GA date ⚪)

- **Grants are the successor to ACLs.** Their fields are `src`/`dst`, `ip` (proto:port), `app` (application capabilities as JSON), `via` and `srcPosture`.
- The policy is default-deny, and its **`tests` section works as policy regression tests**.
- **App capabilities** are JSON blobs in grants that the destination app reads through LocalAPI WhoIs, tsnet or a Serve header. This is Tailscale's lightweight application-layer authorization. Examples include setec secrets and golink.
- 🟢 A Tailscale engineer (Lee Briggs, Tailscale blog 2025-08-04) used app capabilities to filter MCP tools.
- `autogroup:self` **does not apply to tagged devices**, so each agent needs its own explicit tag.
- **Device posture:** custom attributes require Premium or Enterprise. 🔵 They are only a weak, admin-asserted form of attestation, not cryptographic like SPIRE.
- **SSH:** a tagged node **cannot SSH into a user-owned device**, and tagged sources **cannot use check mode**.

## 3. Identity-aware internal services — 🟢 (tsidp tagged-caller support ⚪; non-Go SDKs 🟠)

- **The headline finding:** `tailscale serve` identity headers (`Tailscale-User-Login` and others) "**are not populated for traffic originating from tagged devices**".
- `Tailscale-App-Capabilities` *is* forwarded to tagged callers when Serve runs with `--accept-app-caps`.
- **WhoIs** is the canonical server-side lookup. It returns the user (if any), node ID, tags and capabilities.
- **Aperture identifies a tagged caller by a synthetic login made from its sorted tags** (e.g. `tag:api,tag:prod`).
- **tsnet:** each embedded Go server is its own node. It supports workload identity federation since 2026-02. SDKs for Rust, Python, C, C++ and Elixir are 🟠, reported by Network World only.
- **tsidp** is an OIDC/OAuth server on the tailnet and is officially "**experimental**". It has DCR for MCP (blog 2025-08-26) and an optional RFC 8693 token-exchange (STS) endpoint behind a flag. 🔵 That makes it the only Tailscale piece that could in principle carry agent + human (on-behalf-of). No end-to-end flow is documented, and ⚪ it is unknown whether tagged nodes can get tokens from it.
- **Tailscale Services:** beta 2025-10-28, GA 2026-02-19, available on all plans. Each service gets a stable `svc:` name usable as a grant destination, and **hosts must be tagged**.

## 4. Workload identity federation, OAuth clients, GitHub Action, K8s — 🟢 (K8s operator auth details ⚪)

- **OAuth clients:** their access tokens last 1 hour, fixed. Every auth key they mint must carry tags. **The client secret never expires** and survives the creator leaving, so it is a long-lived static secret.
- **Workload identity federation:** beta 2025-10-30, **GA 2026-02-19, available on all plans**.
  - Supported issuers: GitHub Actions, AWS, GCP, Azure and custom OIDC issuers. The beta post also named GitLab, Buildkite and CircleCI.
  - Matching is on the issuer and a `sub` pattern, and the federated identity is bound to tags.
  - Uses: API token exchange, or `tailscale up --id-token`.
- **GitHub Action v4:** workload identity federation is the recommended setup. It creates an ephemeral, tagged node that is logged out when the workflow ends.
- 🔵 An agent running in GitHub Actions can therefore **join the tailnet with the same GitHub OIDC token** the chapter already recommends for cloud credentials, with no stored Tailscale secret.
- The **Kubernetes operator**'s workload identity federation support was beta as of 2026-02-19. ⚪ Whether it has reached GA since is unknown.
- **The tailnet creation API** (ephemeral, isolated tailnets) is alpha 🟢. Its use for agent workspaces is 🟡 (Network World, WorkOS).

## 5. AI/agent offerings — Aperture 🟢 (GA), PAM 🟢 (beta), MCP patterns 🟢/🟠

- **Aperture (AI gateway) is real and GA.** Timeline: private alpha 2026-01-27 → self-serve alpha 2026-03-23 → public beta 2026-04-23 → **GA 2026-08-26** at TailscaleUp. The GA is also reported by Network World 🟡.
  - It holds the LLM-provider and MCP/HTTP connector credentials and identifies callers by tailnet identity. Access is deny-by-default through grants.
  - Features include quotas per user/group/agent/run, pre-LLM hooks for PII stripping and guardrails, and two MCP endpoints that let agents add nodes and reach them over SSH, with user approval.
  - Pricing: it is a separately sold "platform extension" (contact sales).
  - Note that **some Tailscale docs still say alpha/beta**. Treat GA as current.
  - 🟠 single-source claims: "Aperture Plus" (Network World only); built on Vercel AI Gateway and Sandbox (Vercel case study, search summary only).
  - 🔵 **Aperture is a productized form of the chapter's "credentials stay outside the sandbox / egress proxy injects them" pattern**, for LLM and MCP traffic.
- **Tailscale PAM:**
  - Tailscale acquired Border0 on 2026-03-17 🟡. The framing of the deal around AI agents comes from a Bloomberg headline only 🟠.
  - PAM went **beta on 2026-08-27** with a waitlist. It offers just-in-time access approved in Slack, time-limited access and session recording. The blog post does *not* mention agents. "Credential injection" appears in secondary sources only.
  - It is a candidate for the chapter's JIT-elevation paragraph.
- **MCP patterns:** MCP servers can run as tailnet nodes, filtered by app capabilities (Briggs) 🟢. Remy Guercio's echo server reads the identity headers 🟠, corroborated by the DCR post. Community "Tailscale MCP servers" are tools for administering Tailscale and are out of scope.

## 6. Limits — mechanics 🟢, consequences 🔵

1. **There is no on-behalf-of principal at the network layer.** A tailnet identity is either a human (user) or an agent (tag), never "agent for human". Several facts confirm this: the tag removes the user, Serve sends no headers for tagged callers, `autogroup:self` doesn't apply, and check mode isn't available.
   - 🟡 A WorkOS interview with Tailscale's PM distinguishes a "coding agent on laptop" (user identity) from a "GitHub Actions agent" (tag) but describes no way to combine them.
   - The intersection-of-permissions rule must be enforced in an application token: a GitHub App user token, Entra/Okta ID-JAG, or tsidp STS (experimental).
2. **Coarse by default.** An `ip` grant only controls whether a node may open a connection to a port. Finer control works only where the service reads app capabilities, which off-the-shelf services (Postgres, vendor APIs) don't.
3. **No coverage of public SaaS or cloud APIs.** App connectors and exit nodes only route egress and give a fixed source IP 🟢. They inject no identity or credentials. Aperture is the exception, for LLM and MCP/HTTP connectors.
4. **A compromised agent node keeps its reach until it is removed.** The reasons:
   - Tagged nodes don't expire by default.
   - An expired auth key doesn't de-authorize nodes it enrolled.
   - Ephemeral cleanup can take up to 60 minutes.
   - An OAuth secret with the `auth_keys` scope can keep minting nodes until it is revoked.

   Mitigations: per-run ephemeral nodes via workload identity federation, narrow tags, and policy tests.
5. **You trust Tailscale's control plane.** Tailnet Lock lets you sign new nodes yourself, with caveats:
   - It is mutually exclusive with device approval.
   - Unattended enrollment needs pre-signed keys.
   - ⚠️ The plan line "Personal and Enterprise" (which would exclude Standard and Premium) needs **re-verification**.
   - ⚪ Compatibility with workload identity federation and OAuth-minted keys is undocumented.
6. 🔵 **Vendor concentration.** Aperture puts all provider keys in one high-value gateway.

## 7. Pricing (Dec 2026) — 🟢 (some table values need re-check)

- The **2026-04-08 restructure** retired Personal Plus, made Personal free for up to 6 users, renamed Starter to **Standard** and switched to seat-based pricing. Self-serve plans gained SCIM and posture.
- **List prices:** Personal $0 · Standard **$8/user/month** · Premium **$18/user/month** · Enterprise custom.
  - The previous Starter price of $6 comes from one pricing tracker only 🟠.
- **Agents use no user seats.** Tagged resources: **50 included, then $1/month each**. Ephemeral nodes draw from a monthly minute pool, extracted as 1,000 minutes on Personal and Standard and 10,000 on Premium (⚠️ re-check on the live page). After 4 hours online, an ephemeral node counts as a regular tagged resource.
- **Plan availability:** workload identity federation, Services and app connectors are on all plans. Custom posture needs Premium or above. Aperture and PAM are separately sold extensions.

## 8. Alternatives — 🟢 (Twingate agent claims 🟠; ZeroTier not researched)

- **Headscale** (self-hosted, open source):
  - v0.28 adopted the "user *or* tagged" model. v0.29.0 (2026-06-17) added grants and SSH check mode. The latest release is v0.29.8 (2026-11-26).
  - ⚪ Not supported or not documented: workload identity federation, OAuth clients, posture, Services, Tailnet Lock and arbitrary app capabilities. Aperture and PAM are unavailable.
  - It removes trust in the vendor's control plane and the seat cost, but leaves only static pre-auth keys for enrolling machines.
- **NetBird** (open source):
  - Setup keys: an empty expiry means **never expires**. Ephemeral peers are removed after **10 minutes** offline.
  - Service users get PATs valid for 1–365 days.
  - Since v0.81.0 it has a **certificate posture check** (the peer proves it holds a key certified by your own CA), which is closer to cryptographic attestation than Tailscale.
  - ⚪ No equivalent of OIDC workload identity federation or app capabilities.
- **Cloudflare Zero Trust:**
  - It works at the application layer (an HTTP proxy), not as a mesh network.
  - Service tokens are valid for 1 year by default and can be set to `forever`. The "authenticate agents" guidance offers three modes: user identity via cloudflared, service tokens, or managed OAuth with 900-second tokens.
  - MCP portals gained service-token access on 2026-06-26 and went GA on 2026-09-24.
  - **Cloudflare explicitly excludes per-user-OAuth upstreams from service-token sessions.** That is the same on-behalf-of gap Tailscale has.
- **Twingate:** service accounts with service keys valid for 365 days, an Enterprise feature. Its "agentic workflows" secretless claims are 🟠 marketing only.
- **OpenZiti:** identities are mTLS X.509 certificates, enrolled with a one-time JWT valid for 24 hours. Coverage was brief.
- **ZeroTier:** not researched.

---

## Corrections / misattributions flagged

- **The earlier chat answer (2026-12-14) hedged on Aperture and workload identity federation.** Both are real and GA: workload identity federation since 2026-02-19, Aperture since 2026-08-26.
- **Tailscale docs lag the blog on Aperture's status.** Some pages still say alpha/beta.
- **"Starter" is now "Standard".** Any book text naming "Starter" would be outdated.
- **Re-verify before quoting:** the ephemeral minute pools, the Tailnet Lock plan line and the "$5 per 5 devices" line, all extracted from the pricing page.

## What this means for the book (suggestions — for the user to confirm)

The research confirms the working assumption: **Tailscale is a network-layer complement to token-based agent identity, not a replacement.** Possible uses in `src/security.md`:

1. **A new short subsection under § Agent Identity, e.g. `### Network-layer agent identity with a mesh VPN (Tailscale)`**, after "Integrating agent identity in a small company". It would cover:
   - the pattern: one tag per agent + ephemeral node + enrollment via workload identity federation, reusing GitHub OIDC + grants to `svc:` Services + policy `tests`;
   - the "second factor" idea: an internal API requires both an application token and a WhoIs-verified agent tag (a lightweight SPIFFE analogue without SPIRE);
   - the two configuration pitfalls (tagged nodes don't expire by default; OAuth secrets never expire);
   - a `Research Note:` or explicit limitation paragraph: no on-behalf-of principal at the network layer, and Cloudflare shows the same gap, so this is structural rather than vendor-specific;
   - a brief mention of the alternatives (Headscale, NetBird, Cloudflare Zero Trust), with Headscale's missing workload identity federation as the main trade-off.

   A mermaid diagram showing the two layers would help: tailnet (which agent, may it reach this service) → application token (for which human, may it do this action) → SaaS/cloud via OIDC.
2. **§ Workload identity federation:** one sentence noting that Tailscale accepts the same OIDC tokens to enroll nodes.
3. **§ Role Management and Access Control:**
   - app capabilities as a lightweight policy-decision point whose enforcement point is the app itself (in-house services and MCP servers);
   - Tailscale PAM (beta) as a JIT-elevation example, with a `Research Note:` on its beta status.
4. **§ Workspace Containers / credentials-outside-the-sandbox material:** Aperture as a GA, productized credential-isolating gateway for LLM and MCP traffic, alongside the existing tools overview. Possible cross-link with the Proxmox chapter's AgentLab mention.
5. **Glossary candidates:** tailnet, tagged node / tag (Tailscale), grants / app capabilities, Aperture (AI gateway), possibly tsidp.
6. Keep pricing figures out of the main prose, or confine them to a short dated sentence. They changed in April 2026 and will likely change again.
