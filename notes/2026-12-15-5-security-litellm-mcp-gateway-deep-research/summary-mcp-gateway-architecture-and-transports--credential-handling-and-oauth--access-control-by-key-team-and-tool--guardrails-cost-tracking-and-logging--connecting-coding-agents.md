# Summary: LiteLLM as an MCP gateway

Full findings: [`raw-mcp-gateway-architecture-and-transports--credential-handling-and-oauth--access-control-by-key-team-and-tool--guardrails-cost-tracking-and-logging--connecting-coding-agents.md`](<./raw-mcp-gateway-architecture-and-transports--credential-handling-and-oauth--access-control-by-key-team-and-tool--guardrails-cost-tracking-and-logging--connecting-coding-agents.md>). This summary is a navigation aid, not a substitute. Take exact figures, quotes, version numbers and citation links from the raw file.

Checked 2026-12-15 against LiteLLM v1.113.5. LiteLLM was **not run**: behaviour is taken from documentation, source code, tests, issues and advisories.

Legend: 🟢 primary source (for product claims: vendor statement or code) · 🟡 corroborated secondary · 🟠 single source · 🔵 inference

## Answer to the central question

🔵 If LiteLLM also fronts MCP servers, the virtual key authorises *tool actions* and not only model spend, and the gateway holds service credentials next to the provider keys. The egress proxy is still needed for git, registries, CLI tools and plain REST. The gateway needs its own egress policy, because it opens the connections to remote MCP servers itself.

## Findings by subtopic

1. **Architecture and transports** 🟢 — One endpoint (`/mcp`, or per server / per toolset) that aggregates the tools of many upstream servers, each name prefixed with the server name. Upstream: Streamable HTTP, SSE, stdio. Also OpenAPI-to-MCP, and tool use through the chat/responses endpoints. In stable releases since v1.65.0 (March 2025). **stdio servers run as child processes of the proxy**; off by default since v1.104.0 (October 2026). No sandbox around them was found in the code read. Support for MCP revision 2026-07-28 is unclear. Documented deployment options: A, one gateway for everything (recommended by LiteLLM); B, separate LLM and MCP gateways.
2. **Credential handling and OAuth** 🟢 — Static values, SigV4, client credentials, per-user OAuth, token exchange and two pass-through modes. Stored credentials are encrypted with `LITELLM_SALT_KEY` (fallback: the master key). **What the sandbox holds depends on the mode**; see the table in the raw file. Short form:
   * *Virtual key only:* static credentials, M2M, per-user credentials stored beforehand.
   * *Gateway session token only:* aggregate `/mcp` OAuth flow. 🟠 Open issue #48168: limits set on the user's key do not apply to such sessions.
   * *Real upstream token in the sandbox:* per-server OAuth flow started by the client, `oauth_delegate` without bridge, `true_passthrough`, client-supplied credential headers.
   * *The user's own identity token in the sandbox:* token exchange (OBO).
3. **Access control** 🟢, with a contradiction — Permissions by key, team, user, agent and organisation, down to the tool. `allowed_params` restricts parameter *names*, not values. **Default for a key without any grant:** two documentation pages say all servers, the code and an end-to-end test say none. Servers are visible to external IP addresses by default (`available_on_public_internet: true`).
4. **Guardrails, cost, logs** 🟢 — Guardrails before, during and after a call, and scanning of tool descriptions; pinning of tool definitions against rug pulls. All need configuration. Pinning does not cover annotations (🟠 open issue #44093). Cost per tool only if a price is configured, so 🔵 a budget alone does not limit tool calls. OpenTelemetry v2 spans per tool call, also to Langfuse.
5. **Connecting coding agents** 🟢 vendor documentation, untested — Configurations for Claude Code, Codex and Cursor. Claude Code (since 2.1.70) disables its own tool search when `ANTHROPIC_BASE_URL` points to a gateway; `ENABLE_TOOL_SEARCH=true` restores it.
6. **Security track record** 🟢/🟡 — 31 advisories in 2026. **Four CVEs in CISA KEV**, two of them MCP-specific: CVE-2026-42271 (stdio command execution, any valid key) and CVE-2026-59822 (MCP authentication bypass). **Two supply-chain compromises:** 1.82.7/1.82.8 (24 March 2026) and 1.107.0 (21 October 2026). The October release had a valid signature and provenance, and its malware read the provider-credential tables.
7. **Open source versus Enterprise** 🟢 — The MCP gateway is in the open-source part. JWT authentication, administrative audit logs and agent identity need Enterprise. No published prices.
8. **Combination with sandboxes and egress proxies** 🔵 — **No source documents this setup.** Only partial evidence (🟠 a personal project that prepared placeholder injection of the virtual key, for model traffic). Derived: a permitted remote MCP server is an exfiltration path that the sandbox's allow-list does not see; a stdio server in the gateway puts third-party code beside all credentials; separate keys for models and MCP are advisable.
9. **Comparable gateways** 🟢, short — Docker MCP Gateway, agentgateway, Envoy AI Gateway, Kong, IBM ContextForge, Microsoft MCP Gateway, Cloudflare portals, Pomerium, Aperture. Docker runs each MCP server in a container. Envoy AI Gateway documents rules on argument *values*. Aperture needs no key in the sandbox.

## Checked again while writing this summary

Read directly in the v1.113.5 source or the original data, in addition to the research pass:

* The per-server OAuth token exchange returns `access_token` and `refresh_token` of the upstream server to the client, except for the bridge mode (`discoverable_endpoints.py`, around lines 1625–1650).
* The test `TestMcpKeyWithoutAccessIsDenied` asserts that a key without a grant sees no tools. An administrator key without its own list and not bound to a team sees all servers (`mcp_server_manager.py`, `get_allowed_mcp_servers`).
* The four CISA KEV entries and their dates.

This confirms what the code says, not how a running instance behaves.

## Corrections and contradictions

* **Sources disagree** on the default MCP access (documentation versus code), on the precondition of CVE-2026-30623 (BerriAI versus NVD) and on the severity of CVE-2026-40217 (advisory versus NVD).
* **October incident:** BerriAI corrected its first explanation of the cause. Use the attack-chain post, not early reports.
* **Envoy AI Gateway** documentation now appears under the name "Agent Router".
* **Book text affected** (quotes in the raw file, § Corrections and contradictions):
  * `src/security.md` § Model gateway or injecting egress proxy?: the table, the diagram, "limited to certain models" (an option, not the default) and "until … its budget is spent" are incomplete or too weak once MCP is used.
  * `src/security.md`, MCP paragraph: "2025 revisions" is outdated; the current revision is 2026-07-28, which deprecates dynamic client registration.
  * `src/local-models.md` § LiteLLM + Langfuse: "Enterprise tier adds SSO, audit logs and guardrails" is imprecise.

## What this means for the book (suggestion, to be confirmed)

1. **`src/security.md`, new subsection after "Model gateway or injecting egress proxy?"**, for example "When the gateway also fronts MCP servers": what changes; a short table of which credential stays in the sandbox per mode; the remote MCP server as an exfiltration path; stdio servers; recommendations (separate keys or gateways, explicit grants, OAuth completed outside the sandbox, own egress policy for the gateway); an adapted diagram.
2. **Same chapter, small corrections:** the table rows and sentences listed above, and the MCP specification revision.
3. **The gateway as a concentrated target:** a short paragraph on the KEV entries and the two supply-chain compromises, with digest pinning and delayed updates. It also applies to `src/local-models.md`, which recommends LiteLLM without mentioning them.
4. **`src/local-models.md`:** one or two sentences on the MCP gateway, and the corrected Enterprise sentence.
5. **Glossary:** "MCP gateway".
6. **Keep out or keep short:** client configurations (they change quickly) and the product comparison (one sentence with links is enough).

Needs a `Research Note:` if used: the access default, the untested OAuth behaviour, and the combined setup, which no source documents.
