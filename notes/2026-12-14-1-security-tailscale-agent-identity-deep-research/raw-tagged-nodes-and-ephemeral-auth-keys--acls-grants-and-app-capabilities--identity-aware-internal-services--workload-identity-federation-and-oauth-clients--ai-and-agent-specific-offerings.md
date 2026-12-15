# Tailscale as an Agent Identity and Network-Segmentation Layer for Small Teams

- **Research date:** 2026-12-14
- **Method:** Live web research (Claude web search + page fetches). Primary sources are tailscale.com docs (`/kb/...` and `/docs/...`, which redirect to each other), tailscale.com blog posts, Tailscale GitHub repos, and the official documentation of alternative products. Secondary sources are trade press (Network World, SiliconANGLE, WorkOS blog) and pricing trackers.
- **Research question:** Is a Tailscale tailnet a viable agent identity or network-segmentation option for small teams and small-to-mid-size companies? How does it fit next to token-based identity (GitHub Apps, OIDC workload identity federation, SPIFFE/SPIRE)? The working assumption is that it is a network-layer complement, not a replacement.

**Evidence labels used throughout:**
- **primary-sourced**: stated on an official Tailscale (or vendor) doc page, blog post, or repo fetched during this pass.
- **corroborated-secondary**: stated by independent secondary sources that agree with each other or with a primary source.
- **single-source**: one source only, not cross-checked.
- **could not be corroborated**: searched for, but not found or confirmed.

Cross-reference: the book's earlier notes mention Tailscale only in connection with AgentLab (`github.com/nibzard/agentlab`), a Proxmox sandbox orchestrator that mints single-use Tailscale keys per VM. See `notes/2026-12-13-1-self-hosted-sandboxes-with-proxmox-proxmox-sandbox-deep-research/`. This note does not repeat that material.

---

## 1. Tagged nodes and ephemeral / pre-approved / reusable auth keys as non-human identities

### Tags are Tailscale's service-account model (primary-sourced)

- Tailscale's [Tags doc](https://tailscale.com/kb/1068/tags) says: "Tailscale tags are how you authenticate and identify non-user devices, such as servers and ephemeral nodes." It calls tags "essentially service accounts, but with more flexibility." One device can carry several tags.
- Tags are defined in the `tagOwners` section of the tailnet policy file. "Only designated tag owners can apply tags to devices; each tag can have as many owners as necessary." Owners can be users, groups, or other tags. Users with the Owner, Admin, or Network admin role can apply any tag, even one they do not own ([Tags](https://tailscale.com/kb/1068/tags)).
- **Identity replacement, not addition.** A device has either a user identity or a tag identity, never both. In the doc's words: "Adding a tag to a device removes the associated user." Re-authenticating the device as a user removes its tags ([Tags](https://tailscale.com/kb/1068/tags)). This matters for the book's "two subjects per request" model: once a node is tagged, the human who enrolled it is no longer part of its network identity (see Section 6).
- Tailscale's guidance is to "Only use tags for non-human machines". It advises against using tags for end-user laptops or phones ([Tags](https://tailscale.com/kb/1068/tags)).
- **Key expiry.** When a tag is applied and the device is authenticated for the first time, node key expiry is disabled by default. Changing tags without re-authenticating leaves key expiry unchanged ([Tags](https://tailscale.com/kb/1068/tags); also stated in [Auth keys](https://tailscale.com/kb/1085/auth-keys)). For agent identity this means a tagged node's credential lives indefinitely unless the node is ephemeral or an admin turns expiry back on. That is the opposite of the book's "expiring soon" rule.

### Auth key types (primary-sourced, [Auth keys](https://tailscale.com/kb/1085/auth-keys))

| Key property | Behaviour |
|---|---|
| One-off | "They can only be used to connect a device or server one time." Tailscale revokes the key automatically after use. |
| Reusable | Can enroll many devices. Tailscale warns that a stolen reusable key is risky and recommends keeping it in a secrets vault. |
| Ephemeral | For short-lived workloads. Inactive nodes are removed automatically. A restarted workload rejoins as a new node. |
| Pre-approved | Skips manual device approval when device approval is enabled for the tailnet. |
| Tagged | Applies the key's tags to every device that uses it. |

- **Auth key expiry:** the maximum is 90 days, and you can choose any value from 1 to 90. If you set nothing, the key gets the maximum, so the effective default is 90 days ([Auth keys](https://tailscale.com/kb/1085/auth-keys)).
- **Auth key expiry ≠ device expiry:** "If an auth key expires, any device authorized by it remains authorized until its node key expires." Node keys expire after 180 days by default, and the default can be changed. Tagged devices have key expiry disabled by default ([Auth keys](https://tailscale.com/kb/1085/auth-keys)).

### Ephemeral nodes (primary-sourced, [Ephemeral nodes](https://tailscale.com/kb/1111/ephemeral-nodes))

- Ephemeral nodes are meant for "containers, cloud functions, and CI/CD systems". They are removed automatically after inactivity and get a new IP address each time they are recreated.
- **Cleanup timing:** "Ephemeral devices are auto-removed anywhere normally from 30 to 60 minutes after the last activity." The doc notes that this window may change.
- **Immediate removal:** `tailscale logout` removes an ephemeral node at once. When `tailscaled` runs with `--state=mem:` (Tailscale v1.30 or later), it logs out by itself on exit, which "immediately removes the device from your tailnet." In-memory state requires v1.22 or later. Tailscale recommends `tailscale logout` as the last step of deployment scripts.
- **Billing interaction:** ephemeral usage draws on a monthly pool of minutes. A node that stays in the tailnet for four hours or more stops counting against the pool and is treated as a standard tagged device ([Ephemeral nodes](https://tailscale.com/kb/1111/ephemeral-nodes); [Pricing](https://tailscale.com/pricing)).

### Assessment for agent identity

A pattern of tagged + ephemeral + pre-approved + one-off key per agent run maps well onto "one identity per agent, scoped narrowly, expiring soon":
- The identity is per node: one node per agent, sandbox, or VM.
- The scope comes from the tag's grants (Section 2).
- The lifetime is bounded by process exit, `tailscale logout`, or the 30–60-minute cleanup.

The weak spots are:
- **Long-lived tagged nodes.** Non-ephemeral tagged nodes have no node key expiry by default.
- **Reusable keys.** A reusable key is a shared static secret. Tailscale itself warns about it.

Both are primary-sourced configuration facts. The fit judgment is this note's own analysis.

---

## 2. ACLs / grants, tag owners, app capabilities, autogroups, device posture, Tailscale SSH

### Grants (primary-sourced, [Grants](https://tailscale.com/kb/1324/grants))

- "Grants can do everything ACLs can, plus they facilitate application-level permissions and route filtering." Grants and legacy ACLs can coexist in one policy file, and Tailscale recommends grants for most cases.
- **Fields:**
  - `src` / `dst` accept selectors: users, groups, tags, roles, plus special destinations such as `autogroup:internet` and Tailscale Services (`svc:web-server`).
  - `ip` sets network-layer capabilities, for example `"ip": ["tcp:443", "udp:53"]`.
  - `app` sets application-layer capabilities in the form `"domainName/capabilityName"`, optionally with JSON parameters.
  - `via` adds route awareness (traffic through specific routers or exit nodes).
  - `srcPosture` adds device-posture conditions. "Device posture checks only apply to the source (`src`) of a grant, not to the destination (`dst`)."
- **Default deny:** only `accept` exists in ACLs, and grants imply accept. A `tests` section can assert expected allow/deny results. A policy change that breaks a test is rejected ([Policy syntax](https://tailscale.com/kb/1337/policy-syntax)). This gives least-privilege agent policies a regression test, much like a unit test for policy.
- **GA date for grants:** the Grants doc page does not state one (it shows only "Last validated Jul 24, 2026"). **Could not be corroborated** in this pass.

### App capabilities (primary-sourced, [Grants app capabilities](https://tailscale.com/kb/1537/grants-app-capabilities))

- App capabilities "extend Tailscale's access control system beyond traditional network traffic rules". The policy file carries an application-defined JSON blob, and the destination application enforces it.
- **How applications read them:**
  - LocalAPI queries, which the doc recommends for code.
  - `tsnet`, for embedded Go programs.
  - `tailscale serve`, which can forward them in a request header.
  - `tailscale whois`, intended for debugging.
- **Tailscale's own examples:**
  - golink admin (`tailscale.com/cap/golink`).
  - setec secrets (`tailscale.com/cap/secrets`), with per-secret get / put / info / activate / delete actions and wildcard paths.
  - TailSQL data sources (`tailscale.com/cap/tailsql`).
  - Taildrive read-only vs read-write access.
  - Kubernetes, with optional session recording.
- **Why this matters for agents.** An app capability is the closest Tailscale gets to application-level authorization. A grant can say "`tag:pr-review-agent` may call `svc:internal-api` on tcp:443 **and** carries `{"actions":["read"]}` for `example.com/cap/internal-api`". Enforcement then happens in the destination service, which reads the capability through WhoIs. A third-party (but Tailscale-employee-authored) MCP example uses exactly this pattern (`jaxxstorm.com/cap/mcp` with `"tools": ["*"]`) to filter which MCP tools a caller may use ([Lee Briggs, Tailscale blog, 2025-08-04](https://tailscale.com/blog/model-for-mcp-connectivity-lee-briggs)). The pattern is primary-sourced. Using it for agents is this note's inference, supported by the Briggs post.

### Tag owners and autogroups (primary-sourced, [Policy syntax](https://tailscale.com/kb/1337/policy-syntax))

- Relevant autogroups:
  - `autogroup:member`: direct tailnet members.
  - `autogroup:tagged`: all tagged devices, usable as src/dst/tagOwner/autoApprover.
  - `autogroup:self`: the source user's own devices.
  - `autogroup:internet`: exit-node access.
  - Role groups: `autogroup:admin`, `autogroup:owner`, plus `autogroup:network-admin`, `it-admin`, `auditor`, and `billing-admin` on Standard plans and above.
  - `autogroup:shared`.
  - `autogroup:danger-all`: source-only, includes sources outside the tailnet.
- "`autogroup:self` only applies to user-owned devices." It cannot be combined with `autogroup:tagged`. So a rule like "a developer's agent may only reach that developer's machines" **cannot** be written with `autogroup:self` if the agent runs on a tagged node. Each agent needs its own explicitly named tag.
- `tagOwners` acts as a control on which humans (or which automation tags) may mint a given agent identity. This is useful for separation of duties, for example allowing only `group:platform` to own `tag:agent-prod`.

### Device posture (primary-sourced, [Device posture](https://tailscale.com/kb/1288/device-posture))

- Posture attributes come from three sources:
  - Built-in host data such as OS and Tailscale version, on all plans.
  - MDM/EDR integrations and geolocation, on Standard, Premium, and Enterprise.
  - Custom attributes set through the postures API, on Premium and Enterprise.
- Custom posture attributes set by an orchestrator are a plausible way to mark a node as "a sandbox built from image X, attested by our orchestrator". This is a weak, admin-asserted form of workload attestation, not cryptographic attestation like SPIRE. The posture feature is primary-sourced. The agent-attestation use is this note's inference and is **not** documented by Tailscale as an agent pattern.

### Tailscale SSH and check mode (primary-sourced, [Tailscale SSH](https://tailscale.com/kb/1193/tailscale-ssh))

- SSH rules have two actions. `accept` relies on the existing tailnet authentication. `check` forces periodic re-authentication. The default `checkPeriod` is 12 hours, configurable from 1 minute to 168 hours, or `"always"`. When both an `accept` and a `check` rule match, the more restrictive `check` rule applies.
- **Tagged sources are limited.** The permitted SSH pairs are:
  - user → own devices
  - user → tagged device
  - tagged → tagged

  A tagged device therefore **cannot SSH into a user-owned device**. An SSH rule from a tagged source **cannot use check mode**, since there is no human to re-authenticate.
- **Agent relevance:**
  - Check mode is a human-in-the-loop control for *humans* SSHing into agent sandboxes. It cannot gate an agent's own SSH.
  - Tagged-to-tagged SSH (agent node → sandbox node) is allowed. It is a static grant with no step-up.
  - Tailscale warns that `"always"` can disrupt automation such as Ansible.
- SSH session recording exists. On the pricing page, recording is listed under the separately sold PAM extension ("K8s, DB, and SSH recording") ([Pricing](https://tailscale.com/pricing)). The exact plan gating of SSH recording versus PAM was **not fully clear** from the pricing page extraction.

---

## 3. Identity-aware internal services

### `tailscale serve` identity headers (primary-sourced, [Serve](https://tailscale.com/kb/1312/serve))

- Serve adds `Tailscale-User-Login`, `Tailscale-User-Name`, and `Tailscale-User-Profile-Pic` (the last one only if the IdP supplies a photo) to proxied requests.
- **Tagged callers get no identity headers:** "These identity headers are not populated for traffic originating from tagged devices." This is the key finding for this subtopic. An internal service behind `tailscale serve` sees *who the human is* for human callers, but sees nothing in these headers for an agent on a tagged node.
- A separate `Tailscale-App-Capabilities` header is forwarded only when Serve is started with `--accept-app-caps`. It is forwarded when "a user or tagged node that makes a request has been granted any of the app capabilities specified." Tagged agents *can* therefore present their granted capabilities to a Serve-fronted app, even though they present no user identity.

### LocalAPI WhoIs (primary-sourced)

- The canonical server-side lookup is WhoIs on the caller's tailnet IP. It returns the user login (if any), a stable node ID, tags, and granted capabilities. The [app capabilities doc](https://tailscale.com/kb/1537/grants-app-capabilities) recommends LocalAPI for programmatic access. The [tsidp doc](https://tailscale.com/docs/features/tsidp) states that tsidp "uses LocalAPI `whois` to identify the caller". The [building tsidp post (2025-10-30)](https://tailscale.com/blog/building-tsidp) describes calling `.WhoIs` on the `/authorize` endpoint.
- **How Aperture handles tagged callers (primary-sourced, [How Aperture works](https://tailscale.com/docs/aperture/how-aperture-works)):**
  - Aperture identifies the caller from the remote IP via Tailscale. "This identity is trustworthy because it comes from Tailscale's control plane, not from the client."
  - Tagged devices without a user get a **synthetic login built from their sorted tags**, for example `tag:api,tag:prod`.
  - A device with neither a user nor tags is denied.

  This is a concrete, primary-sourced example of an identity-aware service treating a tag set as the principal name.

### tsnet (primary-sourced, [tsnet](https://tailscale.com/kb/1244/tsnet))

- `tsnet` "lets you embed Tailscale inside a Go program". It uses a userspace network stack. Each `tsnet.Server` with its own `Hostname` registers as its own device, and the doc notes that one program can run several services with different IPs, access rules, and identities. Authentication works through an interactive login URL or a pre-supplied auth key. Since February 2026 it can also use workload identity federation, so no static auth key is needed ([WIF GA post](https://tailscale.com/blog/workload-identity-ga)).
- **Language scope:**
  - The tsnet doc covers **Go only** (primary-sourced).
  - Network World reports new SDKs for Rust, Python, C, C++, and Elixir announced at TailscaleUp 2026 ([Network World, 2026-08-31](https://www.networkworld.com/article/4215616/tailscale-expands-from-vpn-into-a-full-connectivity-platform.html)). Tailscale's own "easier building with Tailscale" post (2026-08-31) appeared in search results, but its content was not fetched. This is **single-source (secondary)** until verified on tailscale.com.
  - The 2025 Briggs post noted that tsnet was practical only for Go and pointed to a proof-of-concept `libtailscale` for other languages ([Briggs](https://tailscale.com/blog/model-for-mcp-connectivity-lee-briggs)).
- Tailscale's use-case page says: "Tsnet embeds Tailscale directly in your agent, turning it into a node with an identity across every environment" ([Secure AI agent connectivity](https://tailscale.com/use-cases/secure-ai-agent-connectivity)). This is marketing, but it is primary-sourced as Tailscale's own positioning.

### tsidp: Tailscale's OIDC/OAuth identity provider (primary-sourced)

- **What it does:** tsidp is a Tailscale-aware OIDC/OAuth authorization server that runs on the tailnet as a tsnet node. It issues ID and access tokens to OIDC-capable apps such as Grafana and Proxmox, based on the caller's WhoIs identity ([tsidp docs](https://tailscale.com/docs/features/tsidp); [GitHub tailscale/tsidp](https://github.com/tailscale/tsidp)). It uses Funnel to expose only the app-facing endpoints publicly, while `/authorize` stays reachable from the tailnet only ([Building tsidp, 2025-10-30](https://tailscale.com/blog/building-tsidp)).
- **Status:** the docs call it "an experimental project" that "is under active development and might experience breaking changes". The GitHub README calls it "an experimental, work in progress, community project". The app-capability schema "might change at any time".
- **MCP support:**
  - tsidp "supports endpoints required and suggested by the MCP Authorization specification", including Dynamic Client Registration (RFC 7591) ([tsidp docs](https://tailscale.com/docs/features/tsidp)).
  - The [DCR for MCP post (Remy Guercio, 2025-08-26)](https://tailscale.com/blog/dynamic-client-registration-dcr-for-mcp-ai) announced this. It named RFC 8707 (resource indicators) as part of the MCP requirements and said Tailscale planned RFC 8693 token exchange.
  - In the current repo/docs, STS token exchange exists behind `TSIDP_ENABLE_STS=1` / `-enable-sts`. It is governed by `users` and `resources` fields in the `tailscale.com/cap/tsidp` grant ([tsidp docs](https://tailscale.com/docs/features/tsidp); [repo](https://github.com/tailscale/tsidp)).
- **Access control:** the admin UI and DCR are denied by default and enabled per user through `allow_admin_ui` / `allow_dcr` in a grant. `extraClaims` injects custom claims into tokens. Grant changes take effect immediately.
- **Tagged callers:** neither the docs nor the README say whether a tagged node can obtain tokens from tsidp. **Could not be corroborated.**
- **Relevance:** RFC 8693 token exchange is the standard mechanism for on-behalf-of (OBO) delegation. tsidp's experimental STS is therefore the one Tailscale component that could, in principle, carry the "agent + human principal" pair that the book's chapter calls for. It is experimental. No Tailscale documentation found in this pass describes an agent-OBO flow end-to-end.

### Tailscale Services (primary-sourced)

- Services publish internal resources under stable MagicDNS names (`svc:<name>` → `<name>.<tailnet>.ts.net`). Each service gets a TailVIP (an IPv4/IPv6 pair) and one or more advertising hosts ([Services doc](https://tailscale.com/kb/1552/tailscale-services)). TailVIPs only accept inbound connections. Only TCP is supported (UDP only through Linux layer-3 endpoints).
- **Host requirement:** "Any device you want to use as a Service host must use a tag-based identity." Hosts are advertised with `tailscale serve --service=...` and need admin approval unless auto-approved.
- **Grants integration:** a Service can be a grant destination (`dst: ["svc:web-server"]`).
- **Timeline:**
  - Public beta on **2025-10-28** ([Services beta](https://tailscale.com/blog/services-beta)).
  - **GA on 2026-02-19**, on all plans, with up to 10 services per tailnet including Personal ([Services GA](https://tailscale.com/blog/services-ga)). The GA details come from the search summary of the GA post. The post date is primary.
  - Clients v1.94+ no longer need `accept-routes` to use services.
- **Agent relevance:** a grant from an agent tag to a Service name (not to a host) keeps agent policy stable while backends move. This is the closest Tailscale analogue to "grant the agent access to *this API*", as opposed to "this IP:port".

---

## 4. Workload identity federation, OAuth clients, GitHub Action, Kubernetes operator

### OAuth clients (primary-sourced, [OAuth clients](https://tailscale.com/kb/1215/oauth-clients))

- OAuth clients use the OAuth 2.0 client-credentials flow (client ID + secret) to get API access tokens. "An OAuth access token expires after 1 hour. This time cannot be modified."
- **Scopes** limit what a token can do, for example `dns:read`, `devices:core`, and `auth_keys`.
- **Tags are mandatory for auth keys:** "All auth keys created from an OAuth client must use tags." When a client has the `auth_keys` scope, it is bound to one or more tags, and every key it mints must use them.
- **Direct node enrollment:** the client secret can be passed directly to `tailscale up --auth-key=<secret>?ephemeral=…&preauthorized=…` together with `--advertise-tags`. `ephemeral` defaults to **true** and `preauthorized` defaults to **false**.
- **The client itself does not expire.** It keeps working even if the user who created it leaves the tailnet. Only access tokens expire. The client secret is shown only once. The client secret is therefore a long-lived static secret, and it is exactly the kind of credential that workload identity federation exists to remove.

### Workload identity federation (primary-sourced)

- **Timeline:**
  - Public beta on **2025-10-30**, on all plans ([WIF beta](https://tailscale.com/blog/workload-identity-beta)).
  - **GA on 2026-02-19**: "production-ready and available today on all Tailscale plans" ([WIF GA](https://tailscale.com/blog/workload-identity-ga)).
- **Mechanism:** you configure a *federated identity* in the admin console, Terraform, the Go client, or the API ([WIF doc](https://tailscale.com/docs/features/workload-identity-federation)). It has these parts:
  - **Issuer**: preset or custom.
  - **Subject** pattern on `sub`, with `*` wildcards.
  - Optional **custom claims**.
  - **Scopes**.
  - **Tags** that registered nodes will carry. Tags given to `--advertise-tags` must match.
  - **Audience**: `api.tailscale.com/<client ID>`, or the Entra app client ID for Azure.
- **Two uses:**
  1. Token exchange for a short-lived Tailscale **API access token**. The doc gives no duration ("short-lived").
  2. Node registration by passing the signed OIDC JWT to `tailscale up --id-token`.
- **Providers in the doc:** AWS (IAM outbound identity federation), GitHub Actions (`id-token: write`), Google Cloud, Microsoft Azure (managed identity + Entra app), and any custom issuer with a public OIDC discovery endpoint. The beta post additionally named GitLab CI/CD, Buildkite, and CircleCI. This is primary-sourced, but the two sources list different provider sets. The doc's "custom issuer" option presumably covers the others.
- **tsnet** supports WIF since the GA. The **Kubernetes operator** WIF support was "now available in beta" as of 2026-02-19 ([WIF GA](https://tailscale.com/blog/workload-identity-ga)). Whether it has reached GA since then **could not be corroborated** in this pass.

### Tailscale GitHub Action (primary-sourced, [GitHub Action doc](https://tailscale.com/kb/1276/tailscale-github-action))

- Current examples use `tailscale/github-action@v4`.
- **Authentication options:**
  - Workload identity federation (recommended: "We recommend that you use workload identity federation for authentication"), with the `auth_keys` scope and `id-token: write`.
  - OAuth client.
  - Auth key.
- **Ephemeral by default:** "The GitHub Action logs out the ephemeral node immediately after the CI workflow completes." At least one tag is required, and the runner is identified by its tag.
- **Corroborated-secondary:** a WorkOS interview with Tailscale PM Remy Guercio says CI agents join "via GitHub's federated OIDC with tags" and get a node per run ([WorkOS, 2026-01-27](https://workos.com/blog/tailscale-ai-gateway-agents-identity)).

**Significance for the book:** a GitHub Actions–hosted agent can join the tailnet using *the same GitHub OIDC token* the chapter already describes for cloud credentials. No Tailscale secret needs to be stored in GitHub. This links Tailscale directly into the chapter's existing "workload identity federation" subsection.

### Kubernetes operator (partially primary-sourced)

- The [operator doc](https://tailscale.com/kb/1236/kubernetes-operator) lists:
  - An API server proxy ("secure, private Kubernetes API access by exposing the Kubernetes control plane over your tailnet").
  - Ingress and egress proxies.
  - Hosting of session recorders, exit nodes, and subnet routers.
- The fetched overview page did **not** describe operator authentication (OAuth client and tags), API-server impersonation through grants, or the WIF status. Those details are on sub-pages that were not fetched. Only the WIF-beta status is primary-sourced (via the GA post). Kubernetes is also listed among the app-capability examples (with optional session recording) in the [app capabilities doc](https://tailscale.com/kb/1537/grants-app-capabilities).

### Tailnet creation API (primary-sourced docs; use-case framing secondary)

- An alpha API creates and deletes "API-only" tailnets. It requires an OAuth client from a pre-approved tailnet ([Tailnets API doc](https://tailscale.com/kb/1572/tailnet-creation-api)). It was first announced in the October 2025 "multiple tailnets" alpha post ([multiple tailnets alpha](https://tailscale.com/blog/multiple-tailnets-alpha); the post was not fetched, the summary came from search).
- Network World frames it as a way to create isolated tailnets for "a continuous integration job or a temporary AI agent workspace" ([Network World](https://www.networkworld.com/article/4215616/tailscale-expands-from-vpn-into-a-full-connectivity-platform.html)). The WorkOS interview mentions customers creating ephemeral tailnets for per-customer isolation. **Corroborated-secondary** for the use case. **Alpha** status is primary.

---

## 5. Tailscale's AI/agent-specific offerings

### Aperture: exists, and is Tailscale's AI gateway (primary-sourced)

**Status timeline (all primary-sourced from tailscale.com blog post dates):**

| Date | Milestone | Source |
|---|---|---|
| 2026-01-27 | Private alpha. "an AI gateway that provides visibility into coding agent usage". Names Claude Code, Codex, Gemini CLI, and custom agent frameworks. Attaches user and machine identity, for example a tagged bot like `tag:pr-review-bot`. | [Aperture private alpha](https://tailscale.com/blog/aperture-private-alpha) |
| 2026-02-17 | Open alpha with waitlist (press coverage) | [SiliconANGLE](https://siliconangle.com/2026/02/17/secure-networking-startup-tailscale-launches-identity-linked-governance-ai-tools-agents/) (secondary; corroborated by VMblog and SecurityBrief headlines in search results) |
| 2026-03-23 | Self-serve alpha, no waitlist. "can be purchased for use separately from paid Tailscale plans" | [Aperture self-serve](https://tailscale.com/blog/aperture-self-serve) |
| 2026-04-23 | Public beta. Quotas for "users, groups, agents, or even individual agent runs". Pre-LLM-call hooks for PII stripping and guardrails. Log retention can be reduced to zero, with S3 export. Included free on the Personal plan during beta. | [Aperture public beta](https://tailscale.com/blog/aperture-public-beta) |
| 2026-08-26 | **GA** at TailscaleUp 2026. Adds cost controls, request/response hooks, guardrails, logging, an MCP + API proxy, token purchasing, and two MCP endpoints ("Tailscale" and "Tailscale SSH") that let Aperture and coding agents add nodes to a tailnet and reach them over Tailscale SSH, with user approval of each machine | [Aperture GA](https://tailscale.com/blog/aperture-ga) |

- **Corroboration of GA:** Network World (2026-08-31) independently reports Aperture GA at TailscaleUp → **corroborated-secondary**.
- **Inconsistency:** some Tailscale docs and the use-case page still describe Aperture as being in its "Alpha and Beta period" with no published pricing ([Securing AI use case](https://www.tailscale.com/use-cases/securing-ai)). Treat GA (2026-08-26) as current, and note that the docs lag.
- **How it works ([How Aperture works](https://tailscale.com/docs/aperture/how-aperture-works)):**
  - The gateway holds the provider credentials. Clients authenticate with their Tailscale identity, resolved from the remote IP via the control plane.
  - Tagged devices get a synthetic tag-set login.
  - Access is deny-by-default and governed by grants: "Access control uses roles assigned through grants, keyed on Tailscale identity".
  - Connectors using the `mcp` protocol make Aperture act as an MCP server toward clients and an MCP client toward remote MCP servers. Per-user OAuth 2.0 connectors require a one-time authorization in the Aperture UI.
- **Built on Vercel:** Vercel's case study says Aperture is built on Vercel AI Gateway and Vercel Sandbox ([Vercel customer story](https://vercel.com/customers/how-tailscale-built-a-customer-facing-model-router-on-ai-gateway)). This came from the search summary only, and the page was not fetched → **single-source**.
- **Pricing:** the pricing page lists Aperture as a "platform extension" (contact sales). The GA post mentions included starter tokens and token purchasing, with no prices ([Pricing](https://tailscale.com/pricing); [Aperture GA](https://tailscale.com/blog/aperture-ga)).
- **"Aperture Plus"** (browser-based access without a system VPN, isolated sessions) is mentioned in Network World only → **single-source**.

**Relevance to the book:** Aperture is the official, productized form of the chapter's "keep credentials outside the sandbox / egress proxy injects credentials" pattern. Model-provider API keys stay in the gateway. Agents authenticate by tailnet identity, and usage is attributed per user or per tag set. This directly addresses the gap where Tailscale on its own does not cover public SaaS APIs (Section 6) for one class of SaaS: LLM providers, plus MCP/HTTP APIs added as connectors.

### Tailscale PAM (from the Border0 acquisition)

- **Acquisition:** Tailscale acquired Border0 on **2026-03-17**, its first acquisition ([Border0 joins Tailscale](https://tailscale.com/blog/border0-joins-tailscale), date from search results; corroborated by BetaKit and Bloomberg headlines in search results). Bloomberg framed the deal around AI agents "spilling onto servers" (headline only) → **corroborated-secondary** for the acquisition, **single-source** for the agent framing.
- **Tailscale PAM beta:** announced **2026-08-27**, with a waitlist ([Tailscale PAM beta](https://tailscale.com/blog/tailscale-pam-beta)). Features include just-in-time access requests approved through Slack, time-limited access, and session logs/recordings for supported protocols. Connections are brokered so that shared credentials are not distributed. The blog post itself does **not** mention AI agents. Network World describes it as adding "credential injection and just-in-time access" → the credential-injection wording is **secondary only**.
- **Relevance:** JIT elevation is in the book's access-control section. Tailscale PAM is a candidate concrete product for that section, but it is in beta and sold separately.

### MCP-related guidance and patterns

- **Tailscale positioning (primary-sourced, marketing):** "MCP servers become nodes and authenticated network endpoints" reachable only by agents with a Tailscale identity and explicit permission. "A single policy file controls which agents or nodes can call each other" ([Secure AI agent connectivity](https://tailscale.com/use-cases/secure-ai-agent-connectivity)).
- **Lee Briggs, "A model for MCP connectivity" (Tailscale blog, 2025-08-04; original 2025-06-08):**
  - The MCP server runs inside the tailnet over Streamable HTTP and is never exposed publicly.
  - A local Go proxy forwards Tailscale identity.
  - The server reads an app capability (`jaxxstorm.com/cap/mcp`, `"tools": ["*"]`, `"resources": ["*"]`) to decide which tools a caller may use ([Briggs](https://tailscale.com/blog/model-for-mcp-connectivity-lee-briggs)).
  - He notes these limits: Go-only tsnet, local clients only, and that the MCP spec had no published auth at the time.
- **Identity-aware MCP echo server** by Remy Guercio: it uses `tailscale serve` identity headers so the MCP server sees the logged-in user's email ([github.com/remyguercio/tailscale-mcp-echo](https://awesome.ecosyste.ms/projects/github.com%2Fremyguercio%2Ftailscale-mcp-echo), found via search only → **single-source**). The DCR post references the same pattern ([DCR for MCP](https://tailscale.com/blog/dynamic-client-registration-dcr-for-mcp-ai)) → corroborated.
- **tsidp for MCP auth:** see Section 3 (experimental, with DCR and optional STS).
- **Community "Tailscale MCP servers"** (paulsmith/tailscale-mcp-server, yawlabs/tailscale-mcp, and others) let an agent *administer* Tailscale. They are not about agent identity. They are third-party and out of scope.

---

## 6. Limits for the agent-identity use case

1. **Tagged nodes lose the on-behalf-of principal (primary-sourced).**
   - "Adding a tag to a device removes the associated user" ([Tags](https://tailscale.com/kb/1068/tags)).
   - Serve identity headers "are not populated for traffic originating from tagged devices" ([Serve](https://tailscale.com/kb/1312/serve)).
   - `autogroup:self` does not apply to tagged devices ([Policy syntax](https://tailscale.com/kb/1337/policy-syntax)).
   - Tagged sources cannot use SSH check mode ([Tailscale SSH](https://tailscale.com/kb/1193/tailscale-ssh)).

   Consequence: a tailnet identity is *either* "agent" (tag) *or* "human" (user), never "agent acting for human". The two-subject model the book recommends cannot be expressed at the network layer.

   The partial workaround is to run the agent on the developer's own *user-owned* device, for example Claude Code on a laptop. The agent then inherits the human's full network reach, and attribution becomes "this human" rather than "this agent". The WorkOS interview notes that Tailscale distinguishes "a developer running a coding agent on a laptop" (user identity) from "an autonomous agent in a GitHub Actions workflow" (tag identity) ([WorkOS](https://workos.com/blog/tailscale-ai-gateway-agents-identity)). It does not describe any combination of the two. The intersection-of-permissions model therefore has to be implemented at the application layer, for example through tsidp STS (experimental), an OBO token from the corporate IdP, or Aperture's per-user OAuth connectors.

2. **Network layer, coarse-grained by default (primary-sourced plus inference).**
   - The `ip` grants authorize `proto:port` to a host, tag, or Service.
   - Anything finer requires the destination application to read app capabilities via WhoIs/tsnet/Serve headers ([App capabilities](https://tailscale.com/kb/1537/grants-app-capabilities)).
   - Off-the-shelf services (Postgres, a vendor's HTTP API) will not read Tailscale capabilities. For them, Tailscale can only answer "may this node open a TCP connection to port 5432", not "may it run `DROP TABLE`".

3. **No coverage of public SaaS/cloud APIs by default.**
   - GitHub, AWS, and model provider APIs authenticate with their own tokens. Being on a tailnet does not change that.
   - **App connectors** route traffic for configured SaaS domains through a tagged Linux connector with a public IP, for egress IP allowlisting. The docs describe only routing and optional IP allowlisting, **not** credential or identity injection ([App connectors](https://tailscale.com/kb/1281/app-connectors)). They are available on all plans.
   - Exit nodes (`autogroup:internet`) work the same way.
   - These give *egress control and a fixed source IP* (useful for SaaS IP allowlists and as a choke point), but the SaaS provider still sees one shared IP and whatever API token the agent presents.
   - **Aperture** is the exception for LLM providers and configured MCP/HTTP connectors: the gateway holds the credential and attributes use to the tailnet identity (Section 5). For GitHub, AWS, and similar services, the book's existing GitHub-App / OIDC-federation guidance remains necessary.

4. **A compromised agent node keeps its ACL reach until removed (primary-sourced mechanics, inference on impact).**
   - Tagged non-ephemeral nodes have key expiry disabled by default.
   - Auth key expiry does not de-authorize enrolled devices ([Auth keys](https://tailscale.com/kb/1085/auth-keys)).
   - Ephemeral cleanup takes 30–60 minutes after the last activity, not immediately, unless the node logs out ([Ephemeral nodes](https://tailscale.com/kb/1111/ephemeral-nodes)).
   - Revocation means deleting the device via the admin console or API. Exposure is bounded by how quickly that happens, plus the grant scope.
   - OAuth client secrets do not expire ([OAuth clients](https://tailscale.com/kb/1215/oauth-clients)). A leaked secret with the `auth_keys` scope can mint new tagged nodes until the client is revoked.
   - Mitigations: per-run ephemeral nodes via WIF, narrow per-agent tags, `tests` in the policy file, and short-lived OAuth access tokens (1 h).

5. **Coordination-server trust (primary-sourced).**
   - By default, Tailscale's coordination server distributes node public keys, so it could in principle add a node.
   - **Tailnet Lock** requires new node keys to be signed by trusted keys you control, so that "Tailscale infrastructure cannot add an unauthorized node" ([Tailnet Lock](https://tailscale.com/kb/1226/tailnet-lock); [Tailnet Lock white paper](https://tailscale.com/docs/concepts/tailnet-lock-whitepaper), via search summary).
   - **Caveats relevant to agents:**
     - Tailnet Lock and device approval are mutually exclusive.
     - Unattended enrollment needs *pre-signed* auth keys, which act like a signing key if leaked.
     - The doc says Tailnet Lock "is available for the Personal and Enterprise plans". As extracted, this would exclude Standard/Premium. That looks surprising and **should be re-verified** before it goes in the book.
     - Compatibility of Tailnet Lock with OAuth-client-minted keys, WIF, and the Kubernetes operator is **not documented** on the fetched page → could not be corroborated.
   - Self-hosting the control plane (Headscale, Section 8) is the other way to remove this trust dependency.

6. **Vendor concentration (inference, secondary support).** The Briggs post itself acknowledges that "some people may object to Tailscale sitting in the middle of an open standard" (MCP) ([Briggs](https://tailscale.com/blog/model-for-mcp-connectivity-lee-briggs)). Aperture centralizes provider keys in one gateway, which makes it a high-value target. The WorkOS article does not address this (critique derived from the article, not stated in it).

---

## 7. Pricing tiers for small teams (as of December 2026)

**Primary source: [tailscale.com/pricing](https://tailscale.com/pricing), fetched 2026-12-14, and [Pricing v4 blog, 2026-04-08](https://tailscale.com/blog/pricing-v4).**

- **Plan restructuring on 2026-04-08 (primary-sourced):**
  - Personal Plus was retired. The free Personal plan now supports "up to six users".
  - Business plans moved from usage-based to "simple, predictable seat-based pricing".
  - **Starter became Standard.**
  - Self-serve business plans gained SCIM, device posture, user management APIs, and webhooks.
  - Existing plans keep their price "for at least another 12 months".
- **Current plans and list prices (primary-sourced, pricing page):**

| Plan | Price string on page | Notes |
|---|---|---|
| Personal | "$0 Free forever" | Up to 6 users, unlimited user devices |
| Standard | "$8 Per user, per month" | Unlimited users. Successor to Starter. |
| Premium | "$18 Per user, per month" | "Everything in Standard, plus…" (network flow logs, log streaming, just-in-time access, custom posture attributes, non-default SSH check periods, 300 ACL groups) |
| Enterprise | "Custom" | Annual invoice option, custom device limits |

  - The pricing page shows only monthly per-user figures. Annual discounts are not stated.
  - The Starter price before the change was $6/user/month according to a pricing tracker ([PricingSaaS](https://pricingsaas.com/companies/tailscale/diffs/2026Q2)) → single-source (secondary). The Tailscale FAQ confirms only that the price "slightly increased".
- **How non-human nodes are counted (primary-sourced):**
  - "A tagged resource is a device that is owned by a tag rather than a user identity."
  - "50 tagged resources included; add more for $1/month each." Tagged resources "do not automatically increase or decrease based on usage", unlike seats.
  - Ephemeral resources draw from a **monthly minute pool**. As extracted, the pool is 1,000 minutes on Personal and Standard and 10,000 on Premium. A device present for more than four hours stops counting against the pool and becomes a standard tagged resource.
  - There is also a line "$5 Per month for every 5 devices" (context: an add-on for user devices on some plan; not fully resolved in extraction).
  - Seats are billed at the start of the month "based on the number of seats". Users provisioned by SCIM "do not occupy a seat until they log in".
- **Implication for agents:** agents on tagged nodes do **not** consume user seats. They consume tagged-resource slots (50 included, then $1 each per month) or ephemeral minutes. A small team running a few long-lived agent hosts plus per-run ephemeral sandboxes fits comfortably inside the included allowances. Heavy per-run ephemeral usage (1,000 min ≈ 16.7 h per month on Standard) may push toward Premium or minute top-ups. This is arithmetic on primary figures. The ephemeral minute values come from a structured extraction of the pricing table and should be re-checked on the live page before quoting in the book.
- **Extensions sold separately:** Aperture ("Unified governance for AI agents") and PAM ("K8s, DB, and SSH recording") are listed as platform extensions (contact sales) ([Pricing](https://tailscale.com/pricing)). During its beta, Aperture was included for Personal-plan users ([Aperture beta](https://tailscale.com/blog/aperture-public-beta)).
- **Feature availability notes (primary-sourced):**
  - App connectors, workload identity federation, and Services are on all plans.
  - Custom posture attributes require Premium or Enterprise.
  - MDM/EDR posture integrations require Standard and above.
  - Tailnet Lock is listed as "Personal and Enterprise" (see the caveat in Section 6).

---

## 8. Alternatives and how they handle non-human / workload identity

### Headscale (open-source, self-hosted Tailscale-compatible control server) (primary-sourced)

- **Features:** the features page lists tags, ACLs, grants, ephemeral nodes, pre-auth keys, and Tailscale SSH as supported. Funnel, Serve, and network flow logs have tracking issues ([Headscale features](https://headscale.net/stable/about/features/)).
- **Release notes ([GitHub releases](https://github.com/juanfont/headscale/releases)):**
  - **v0.28.0** adopted Tailscale's "a device is either user-owned or tagged" model, validated against `tagOwners` (from release-note mirrors via search → corroborated-secondary).
  - **v0.29.0** (17 Jun 2026 per the releases page) added **grants** alongside ACLs:
    - The `app` field covers Taildrive and peer relay capabilities.
    - `via` is supported.
    - The SSH `check` action was added, with approval via OIDC or the `headscale auth` CLI.
    - Tagged sources cannot use check mode.
    - Policies using the `funnel` cap, `ipPool`, `autogroup:admin`, or `autogroup:owner` are rejected at load.
  - The latest release is v0.29.8 (26 Nov 2026).
  - v0.29.7 (30 Oct 2026) is a security release: a pre-auth key is now required to re-register an expired tagged node.
- **Gaps versus Tailscale SaaS for agent identity:** OAuth clients with scopes, workload identity federation, device posture, app connectors, Services, and Tailnet Lock are **not mentioned** on the features page or in the v0.29.x release notes. They are treated as absent here (**could not be corroborated as supported**). Aperture and PAM are Tailscale-hosted products and are not available. Arbitrary app capabilities in grants beyond Taildrive and peer relay are not documented as supported.
- **Implication:** Headscale removes the coordination-server trust dependency and the per-seat cost. Non-human enrollment still works, through pre-auth keys + tags + ephemeral nodes. However, it falls back to static pre-auth keys (no OIDC federation) and lacks the newer identity-aware features.

### NetBird (open source, WireGuard-based) (primary-sourced)

- **Setup keys** come in one-off and reusable variants. The expiry is pre-filled at 7 days in the dashboard, and an empty field means **never expires**. Revoking a key does not disconnect machines it already enrolled. Reusable keys can have usage limits. Keys can auto-assign peers to groups ([NetBird setup keys](https://docs.netbird.io/manage/peers/register-machines-using-setup-keys)).
- **Ephemeral peers** are removed "after staying offline for more than 10 minutes", which is faster than Tailscale's 30–60 min ([NetBird setup keys](https://docs.netbird.io/manage/peers/register-machines-using-setup-keys)).
- **Service users** are non-interactive, API-only accounts with personal access tokens (1–365-day validity) for API automation ([NetBird public API](https://docs.netbird.io/manage/public-api)).
- **Posture checks:**
  - Client version, country/region, peer network range, OS version, running process.
  - Since NetBird 0.81.0, a **certificate check**: the peer must hold a certificate from your own CA and prove possession of its private key ([NetBird posture checks](https://docs.netbird.io/manage/access-control/posture-checks)). This is closer to cryptographic workload attestation than Tailscale's admin-set custom attributes.
  - Plan availability is not stated on the docs page. NetBird's knowledge hub says the Business plan → secondary.
- **Not found:** an equivalent to Tailscale's OIDC workload identity federation or to app capabilities / identity headers. Agent-specific NetBird features → **could not be corroborated** (searched, nothing found).

### Cloudflare Zero Trust (Access, service tokens, MCP portals) (primary-sourced)

- **Service tokens:**
  - Client ID + Client Secret sent as `CF-Access-Client-Id` / `CF-Access-Client-Secret` headers. Policies must use the **Service Auth** action.
  - The default duration is `8760h` (1 year), and the CLI accepts `forever`. Refreshing a token extends its expiry without changing the secret.
  - New secrets use a `cfast_` prefix from 2026-08-26.
  - A single-header mode exists for clients limited to one header.
  
  ([Cloudflare service tokens](https://developers.cloudflare.com/cloudflare-one/identity/service-tokens/))
- **Agent guidance ([Authenticate agents](https://developers.cloudflare.com/cloudflare-one/access-controls/authenticate-agents/), modified 2026-12-07):**
  1. `cloudflared`: "your agent authenticates under your user identity" (the interactive developer case).
  2. Service tokens for "headless or automated workflows where no browser is available".
  3. Managed OAuth for coding agents: resource metadata discovery, DCR, and PKCE, with access tokens defaulting to 900 s plus refresh tokens.
- **MCP server portals:** service-token access for autonomous agents was added on 2026-06-26 ([changelog](https://developers.cloudflare.com/changelog/post/2026-06-26-mcp-portal-service-tokens/)), and portals went GA on 2026-09-24 ([changelog](https://developers.cloudflare.com/changelog/post/2026-09-24-mcp-portals-ga/)). Upstream servers that require per-user OAuth are excluded from service-token sessions, because a service token cannot complete a per-user grant. This is the same on-behalf-of gap Tailscale has, stated explicitly by Cloudflare.
- **Comparison:** Cloudflare's model is application-layer (HTTP proxy with identity headers/JWTs), not a mesh VPN. That makes it stronger at the HTTP-API level and weaker for arbitrary TCP between agent hosts. Its service tokens are long-lived static secrets by default. Tailscale offers OIDC federation instead. WARP connector behaviour for headless agents **could not be corroborated** in this pass. Tailscale publishes its own "Cloudflare AI Gateway vs. Aperture" comparison page ([tailscale.com/compare/cloudflare-ai-gateway](https://tailscale.com/compare/cloudflare-ai-gateway), vendor-authored, seen in search results only).

### Twingate (primary-sourced docs; marketing for agent claims)

- **Service accounts** let headless clients connect without human login and are authorized by **service keys**. Keys default to a 365-day expiry, and revoked keys cannot be reactivated ([Twingate service accounts guide](https://twingate.com/docs/service-accounts-guide); [Services](https://twingate.com/docs/services)). The Linux headless setup is `twingate setup --headless <service_key.json>`.
- The CI/CD docs say service accounts are an **Enterprise** feature ([Twingate CI/CD](https://www.twingate.com/docs/cicd-pipelines-with-twingate)).
- Twingate's "agentic workflows" product page (2026-12-10) claims "secretless authentication using short-lived tokens issued by your infrastructure" and per-agent identities ([Twingate agentic workflows](https://www.twingate.com/product/agentic-workflows)). This is marketing, and the matching OIDC setup docs were not found → **single-source**.

### OpenZiti (primary-sourced docs, brief)

- Every connection uses mutual TLS. Identities map an X.509 certificate to a named entity, and enrollment uses a one-time JWT that expires 24 h after identity creation. A third-party CA can be used, with auto-enrollment. Identity types (User/Device/Service) "are functionally equivalent" ([OpenZiti identities](https://netfoundry.io/docs/openziti/learn/core-concepts/identities/overview); openziti.io now redirects to netfoundry.io).
- OpenZiti offers an embedded-SDK model (zero-trust inside the app), analogous to tsnet, but this was not verified on a fetched page in this pass. External JWT signers (OIDC) were not covered by the fetched page → **could not be corroborated** here.

### ZeroTier

- Not researched in this pass → **could not be corroborated**. No claims are made.

---

## Synthesis: fit for the book's Agent Identity section

*This section is analysis and judgment built on the primary-sourced facts above. It is not itself a sourced claim.*

1. **Tailscale is a viable, low-cost network-identity and segmentation layer for small teams. It is a complement to token-based identity, not a replacement.**
   - Tagged + ephemeral nodes, enrolled via workload identity federation (GA 2026-02-19) or short-lived OAuth-minted keys, provide a per-agent, revocable, attributable *network* identity. Each agent becomes its own node with its own tag, is reachable only where grants allow, is removed when the run ends, and its traffic is attributable in logs.
   - This matches the "one identity per agent, scoped narrowly, expiring soon" rule *at the network layer*. The caveat is that non-ephemeral tagged nodes have key expiry off by default, so "expiring soon" has to be configured deliberately.

2. **It does not satisfy the two-subject rule.** A tailnet identity is either a human or a tag. Tagged nodes lose user identity, `tailscale serve` does not send user headers for them, and `autogroup:self` and SSH check mode do not apply to them. The on-behalf-of principal must travel in an application-layer token:
   - a GitHub App user-to-server token,
   - an Entra Agent ID / Okta ID-JAG token,
   - an RFC 8693 token exchange. Tailscale's own tsidp has an experimental STS implementation.

   The book should say this plainly. Tailscale answers "which agent is this, and may it reach this host/service at all?" It does not answer "for which human, and may it perform this action?"

3. **Where it adds real value for small teams:**
   - **Network segmentation for sandboxes.** Default-deny grants from `tag:agent-*` to specific `svc:` Services, plus no inbound access to developer laptops (tagged → user-owned SSH is impossible by design). This complements the chapter's sandbox and egress-restriction material.
   - **A second factor next to the API token.** An internal API can require *both* a valid application token *and* a WhoIs result showing the expected agent tag. A stolen token alone is then useless off-tailnet. This is the analogue of SPIFFE's "attested workload identity + application authorization", without running SPIRE.
   - **App capabilities** offer per-service, policy-file-driven authorization data (JSON in grants) for in-house services that are willing to read WhoIs. This is a lightweight ABAC-ish PDP with the PEP in the app. It is suitable for internal MCP servers.
   - **Credentials outside the sandbox.** Aperture (GA 2026-08-26) is a productized egress proxy for LLM and MCP/HTTP connectors that keeps provider keys out of agent environments and attributes usage per user or tag set. Tailscale PAM (beta, 2026-08-27) covers JIT human access with recordings.
   - **CI agents** join via the same GitHub Actions OIDC token the chapter already recommends, with no stored Tailscale secret.

4. **What it does not do:**
   - It does not authorize actions on public SaaS (GitHub, AWS, Google Workspace). App connectors and exit nodes only provide egress routing and a fixed IP. The chapter's GitHub-App / fine-grained-PAT / Workspace-service-account guidance stays necessary.
   - It does not provide cryptographic workload attestation comparable to SPIRE. Posture attributes are admin- or integration-asserted. NetBird's certificate posture check is somewhat closer.
   - It does not remove trust in the vendor's control plane unless Tailnet Lock (with plan and feature caveats) or Headscale (with feature gaps: no OIDC federation, no posture, no Services) is used.

5. **Suggested book placement:** a short subsection or `Research Note`-bounded paragraph under the small-company material, framed as "network-layer agent identity (Tailscale and similar mesh VPNs)". It should include:
   - The pattern: per-agent tag + ephemeral + WIF/OAuth enrollment + grants to Services + app capabilities.
   - The explicit limitation: there is no on-behalf-of principal at the network layer.
   - A pointer to Aperture as the credential-isolating gateway option.
   - One mermaid diagram showing the two layers: tailnet identity (WhoIs: tag) plus application token (agent + human), evaluated together at the service.
   - Headscale, NetBird, and Cloudflare Access as alternatives in a compact comparison table.

---

## Sources

1. Tailscale – Tags: https://tailscale.com/kb/1068/tags
2. Tailscale – Auth keys: https://tailscale.com/kb/1085/auth-keys
3. Tailscale – Ephemeral nodes: https://tailscale.com/kb/1111/ephemeral-nodes
4. Tailscale – Grants: https://tailscale.com/kb/1324/grants
5. Tailscale – Grants app capabilities: https://tailscale.com/kb/1537/grants-app-capabilities
6. Tailscale – Policy syntax (autogroups, tests): https://tailscale.com/kb/1337/policy-syntax
7. Tailscale – Device posture: https://tailscale.com/kb/1288/device-posture
8. Tailscale – Tailscale SSH: https://tailscale.com/kb/1193/tailscale-ssh
9. Tailscale – Serve (identity headers): https://tailscale.com/kb/1312/serve
10. Tailscale – tsnet: https://tailscale.com/kb/1244/tsnet
11. Tailscale – tsidp docs: https://tailscale.com/docs/features/tsidp
12. GitHub – tailscale/tsidp: https://github.com/tailscale/tsidp
13. Tailscale blog – Building tsidp (2025-10-30): https://tailscale.com/blog/building-tsidp
14. Tailscale blog – Dynamic Client Registration for MCP & AI agents (2025-08-26): https://tailscale.com/blog/dynamic-client-registration-dcr-for-mcp-ai
15. Tailscale – Services doc: https://tailscale.com/kb/1552/tailscale-services
16. Tailscale blog – Services beta (2025-10-28): https://tailscale.com/blog/services-beta
17. Tailscale blog – Services GA (2026-02-19): https://tailscale.com/blog/services-ga
18. Tailscale – OAuth clients: https://tailscale.com/kb/1215/oauth-clients
19. Tailscale – Workload identity federation doc: https://tailscale.com/docs/features/workload-identity-federation
20. Tailscale blog – Workload identity beta (2025-10-30): https://tailscale.com/blog/workload-identity-beta
21. Tailscale blog – Workload identity GA (2026-02-19): https://tailscale.com/blog/workload-identity-ga
22. Tailscale – GitHub Action: https://tailscale.com/kb/1276/tailscale-github-action
23. Tailscale – Kubernetes operator: https://tailscale.com/kb/1236/kubernetes-operator
24. Tailscale – Tailnets (creation) API: https://tailscale.com/kb/1572/tailnet-creation-api
25. Tailscale blog – Multiple tailnets alpha: https://tailscale.com/blog/multiple-tailnets-alpha
26. Tailscale blog – Aperture private alpha (2026-01-27): https://tailscale.com/blog/aperture-private-alpha
27. Tailscale blog – Aperture self-serve (2026-03-23): https://tailscale.com/blog/aperture-self-serve
28. Tailscale blog – Aperture public beta (2026-04-23): https://tailscale.com/blog/aperture-public-beta
29. Tailscale blog – Aperture GA (2026-08-26): https://tailscale.com/blog/aperture-ga
30. Tailscale – How Aperture works: https://tailscale.com/docs/aperture/how-aperture-works
31. Tailscale – Securing AI use case: https://www.tailscale.com/use-cases/securing-ai
32. Tailscale – Secure AI agent connectivity use case: https://tailscale.com/use-cases/secure-ai-agent-connectivity
33. Tailscale blog – A model for MCP connectivity, Lee Briggs (2025-08-04): https://tailscale.com/blog/model-for-mcp-connectivity-lee-briggs
34. Tailscale blog – Border0 joins Tailscale (2026-03-17): https://tailscale.com/blog/border0-joins-tailscale
35. Tailscale blog – Tailscale PAM beta (2026-08-27): https://tailscale.com/blog/tailscale-pam-beta
36. Tailscale – App connectors: https://tailscale.com/kb/1281/app-connectors
37. Tailscale – Tailnet Lock: https://tailscale.com/kb/1226/tailnet-lock
38. Tailscale – Tailnet Lock white paper: https://tailscale.com/docs/concepts/tailnet-lock-whitepaper
39. Tailscale – Pricing: https://tailscale.com/pricing
40. Tailscale blog – Pricing v4 (2026-04-08): https://tailscale.com/blog/pricing-v4
41. Tailscale – Cloudflare AI Gateway vs. Aperture: https://tailscale.com/compare/cloudflare-ai-gateway
42. Network World – Tailscale expands from VPN into a full connectivity platform (2026-08-31): https://www.networkworld.com/article/4215616/tailscale-expands-from-vpn-into-a-full-connectivity-platform.html
43. SiliconANGLE – Tailscale launches identity-linked governance for AI tools and agents (2026-02-17): https://siliconangle.com/2026/02/17/secure-networking-startup-tailscale-launches-identity-linked-governance-ai-tools-agents/
44. WorkOS blog – Tailscale AI gateway / agents identity interview (2026-01-27): https://workos.com/blog/tailscale-ai-gateway-agents-identity
45. Vercel – How Tailscale built a customer-facing model router on AI Gateway: https://vercel.com/customers/how-tailscale-built-a-customer-facing-model-router-on-ai-gateway
46. PricingSaaS – Tailscale pricing diff 2026Q2: https://pricingsaas.com/companies/tailscale/diffs/2026Q2
47. remyguercio/tailscale-mcp-echo (via ecosyste.ms): https://awesome.ecosyste.ms/projects/github.com%2Fremyguercio%2Ftailscale-mcp-echo
48. Headscale – Features: https://headscale.net/stable/about/features/
49. GitHub – juanfont/headscale releases: https://github.com/juanfont/headscale/releases
50. NetBird – Setup keys: https://docs.netbird.io/manage/peers/register-machines-using-setup-keys
51. NetBird – Public API / service users: https://docs.netbird.io/manage/public-api
52. NetBird – Posture checks: https://docs.netbird.io/manage/access-control/posture-checks
53. Cloudflare – Access service tokens: https://developers.cloudflare.com/cloudflare-one/identity/service-tokens/
54. Cloudflare – Authenticate agents: https://developers.cloudflare.com/cloudflare-one/access-controls/authenticate-agents/
55. Cloudflare changelog – MCP portal service tokens (2026-06-26): https://developers.cloudflare.com/changelog/post/2026-06-26-mcp-portal-service-tokens/
56. Cloudflare changelog – MCP server portals GA (2026-09-24): https://developers.cloudflare.com/changelog/post/2026-09-24-mcp-portals-ga/
57. Twingate – Service accounts guide: https://twingate.com/docs/service-accounts-guide
58. Twingate – Services / service keys: https://twingate.com/docs/services
59. Twingate – CI/CD pipelines: https://www.twingate.com/docs/cicd-pipelines-with-twingate
60. Twingate – Agentic workflows product page: https://www.twingate.com/product/agentic-workflows
61. OpenZiti (NetFoundry docs) – Identities overview: https://netfoundry.io/docs/openziti/learn/core-concepts/identities/overview
