# LiteLLM as an MCP Gateway: Architecture, Credentials, Access Control, Security Record and Use with Sandboxes

**Research date:** 2026-12-15.
**Version checked:** LiteLLM **v1.113.5** (latest stable, [published 2026-12-15](https://github.com/BerriAI/litellm/releases/tag/v1.113.5)), source commit `ebe477db33621b20f16c2f4c99522e01242cd334`. The documentation pages at docs.litellm.ai were read in the state "last updated 2026-12-14". The documentation is not versioned by release, so it can describe features that are newer than v1.113.5.
**Target:** `src/security.md`, section "Model gateway or injecting egress proxy?".

**Central question:** how does the picture in that section change if LiteLLM also fronts MCP servers and holds their credentials?

**Method and limits.** Documentation, source code, releases, issues and advisories were read. LiteLLM was not installed or run. Statements about code behaviour come from reading the code and its tests. Advisories are summarised without exploit details.

**Evidence labels:**

* **primary-sourced**: documentation, source code, specification, or advisory of the project concerned. For a product claim this still means "vendor statement".
* **corroborated-secondary**: at least two independent sources agree.
* **single-source**: only one source found.
* **inference**: a conclusion drawn in this note. No source states it directly.

## Short answer to the central question

*Inference, built on the primary-sourced findings below.*

1. **The gateway stops being only a model gateway.** It decides on MCP server, tool and (to a small extent) parameter names, in addition to model and cost. It can also hold credentials for GitHub, Jira, databases and other systems.
2. **The sandbox can still hold only one credential,** the LiteLLM virtual key, or a placeholder for it. This is true for static credentials, machine-to-machine OAuth, and per-user credentials that were stored in advance. It is **not** true for every OAuth mode. In several modes the MCP client, and therefore the sandbox, receives or must supply a real upstream token.
3. **The virtual key becomes more powerful.** It now authorises tool actions. A model budget does not limit the damage of a delete or a data export through a tool.
4. **The egress proxy is still required.** The MCP gateway sees only MCP traffic that is sent to it. Git, package registries, command-line tools, plain REST calls and raw connections do not pass through it.
5. **A second way out of the sandbox appears.** The gateway, not the sandbox, opens the connection to a remote MCP server. The egress allow-list of the sandbox sees only the gateway host. The gateway's server and tool permissions therefore become part of egress control, and the gateway needs its own egress policy.
6. **One component now concentrates provider keys and tool credentials.** LiteLLM had four vulnerabilities in the CISA KEV catalogue and two supply-chain compromises in 2026. LiteLLM itself documents a deployment option with separate LLM and MCP gateways.

## MCP gateway architecture and transports

### What it is

* **primary-sourced.** LiteLLM Proxy offers "a fixed endpoint" for all MCP tools, with access control by key, team and organisation. It supports listing and calling tools, prompts and resources. Upstream servers can use Streamable HTTP, SSE or stdio ([MCP overview](https://docs.litellm.ai/docs/mcp)).
* In MCP terms, LiteLLM is an MCP server toward the client and an MCP client toward each upstream server.
* Clients reach the gateway over Streamable HTTP, regardless of the upstream transport ([configuration reference](https://docs.litellm.ai/docs/mcp_config_reference)). The authentication reference also lists an `/sse` route ([auth overview](https://docs.litellm.ai/docs/auth_overview)).

### History and status

| Date | Event | Source |
|---|---|---|
| 2025-03-21 | First pull request "Support for exposing MCP tools on litellm proxy" | [PR #9426](https://github.com/BerriAI/litellm/pull/9426) |
| 2025-03-26 / 2025-03-30 | Feature in `v1.64.1-nightly`, then in **`v1.65.0-stable`** | [v1.65.0-stable](https://github.com/BerriAI/litellm/releases/tag/v1.65.0-stable) |
| May 2025 | Database schema for MCP servers and permission table for teams and keys | [PR #10634](https://github.com/BerriAI/litellm/pull/10634), [PR #10643](https://github.com/BerriAI/litellm/pull/10643) |
| 2026-10-02 | Breaking change merged: stdio servers disabled by default, shipped in v1.104.0 | [PR #44066](https://github.com/BerriAI/litellm/pull/44066), [October townhall post](https://docs.litellm.ai/blog/october-townhall-updates) |

* **primary-sourced.** In v1.113.5 the code is located in [`litellm/proxy/mcp_server/`](https://github.com/BerriAI/litellm/tree/v1.113.5/litellm/proxy/mcp_server). Before that it was in a directory named `_experimental/mcp_server`, a path still visible in issues about v1.106.0 ([issue #54441](https://github.com/BerriAI/litellm/issues/54441)). No "beta" label for the gateway as a whole was found in the documentation pages read. No explicit announcement of general availability was found either.

### Endpoints

**primary-sourced** ([configuration reference](https://docs.litellm.ai/docs/mcp_config_reference), [toolsets](https://docs.litellm.ai/docs/mcp_toolsets), [REST API](https://docs.litellm.ai/docs/mcp_rest_api)):

| Path | Purpose |
|---|---|
| `/mcp` | All servers that the caller may use. Can be narrowed with the header `x-mcp-servers` |
| `/{server}/mcp` or `/mcp/{server}` | One server. Lists of servers and access groups are also possible |
| `/toolset/{name}/mcp` | A named set of selected tools from several servers |
| `/mcp/proxy` | Small tool surface for tool search |
| `/mcp-rest/tools/list`, `/mcp-rest/tools/call` | Plain HTTP interface for non-MCP clients |

### Registration

* **primary-sourced.** Servers can be defined in `config.yaml` under `mcp_servers:`, in the Admin UI, or through the management API ([MCP overview](https://docs.litellm.ai/docs/mcp)).
* Storing servers through the UI or API requires `store_model_in_db: true`, so it requires the Postgres database ([server submissions](https://docs.litellm.ai/docs/mcp_server_submissions)). Servers in `config.yaml` "are never written to the database" ([AWS KMS page](https://docs.litellm.ai/docs/secret_managers/aws_kms)).
* Team members can submit a server. It stays in the state `pending_review` until an administrator approves it ([server submissions](https://docs.litellm.ai/docs/mcp_server_submissions)).

### Names, aliases and aggregation

* **primary-sourced.** Tools from all permitted servers are merged into one list. Each tool name gets the server name as a prefix, for example `my_mcp_server-read_wiki_structure` ([Claude Code setup](https://docs.litellm.ai/docs/proxy/client_setup/claude_code)). Aliases can be set with `mcp_aliases` ([config settings](https://docs.litellm.ai/docs/proxy/config_settings)).
* Aggregation has a latency cost. BerriAI's own benchmark: 10 servers with 50 tools each took 876 ms at the median before an optimisation and 342 ms after it. The optimisation is planned for v1.114.0, so it is not in v1.113.5 ([benchmark post](https://docs.litellm.ai/blog/mcp-tools-list-performance)). Vendor benchmark, **single-source**.

### Where stdio servers run

* **primary-sourced.** A stdio server is started **as a child process of the LiteLLM proxy**, on the proxy host or in the proxy container ([`litellm/mcp_client/client.py`](https://github.com/BerriAI/litellm/blob/v1.113.5/litellm/mcp_client/client.py)).
* It is off unless `LITELLM_ENABLE_MCP_STDIO=true` is set in the process environment. Setting it in `config.yaml` or in the database has no effect ([MCP overview](https://docs.litellm.ai/docs/mcp), [`stdio_gate.py`](https://github.com/BerriAI/litellm/blob/v1.113.5/litellm/proxy/mcp_server/stdio_gate.py)).
* Only certain commands are permitted: `npx`, `uvx`, `python`, `python3`, `node`, `docker`, `deno` ([`constants.py`](https://github.com/BerriAI/litellm/blob/v1.113.5/litellm/constants.py)). `LITELLM_MCP_STDIO_EXTRA_COMMANDS` extends the list ([config settings](https://docs.litellm.ai/docs/proxy/config_settings)).
* If the server definition has no `env` block, the child process gets only a small set of parent variables such as `PATH` and `HOME`. The code comment gives the reason: to avoid leaking LiteLLM keys ([`client.py`](https://github.com/BerriAI/litellm/blob/v1.113.5/litellm/mcp_client/client.py)).
* No container, namespace or other sandbox around the child process was found in the code that was read. *Inference:* the command list is not an isolation boundary, because `npx`, `uvx` and `python` can run arbitrary packages or scripts.

### OpenAPI to MCP

* **primary-sourced.** With `spec_path`, LiteLLM turns an OpenAPI 3.0/3.1 or Swagger 2.0 description into MCP tools. Each `operationId` becomes a tool. The gateway adds the credential of the target API ([OpenAPI page](https://docs.litellm.ai/docs/mcp_openapi)).
* The specification URL is fetched with protection against server-side request forgery (SSRF): private addresses are rejected unless the host is allow-listed (same page).
* Relevance (*inference*): this brings a REST API under the gateway's tool permissions, but only for agents that use the generated tools. An agent that calls the same API with `curl` is not affected.

### Use without an MCP client

* **primary-sourced.** A request to `/v1/responses` or `/v1/chat/completions` can contain a tool of type `mcp` with `server_url: "litellm_proxy"`. With `require_approval: "never"`, the proxy itself executes the tool calls and returns the results to the model ([using your MCP](https://docs.litellm.ai/docs/mcp_usage)).
* "There is no server-side approval step per tool call; `require_approval` … is honored by the client" ([OWASP mapping](https://docs.litellm.ai/docs/proxy/security_owasp_llm_top10)).
* Known problem, open since 2026-08-15: when such a tool is attached to a model that Claude Code uses, the automatic execution also takes over Claude Code's own tools, such as Read and Bash, and they fail ([issue #37031](https://github.com/BerriAI/litellm/issues/37031), **single-source**, user report).

### MCP specification versions

* **primary-sourced.** The current revision of the MCP specification is **2026-07-28** ([versioning page](https://modelcontextprotocol.io/specification/versioning)). It sends the protocol version with each request instead of negotiating it in a handshake.
* LiteLLM v1.101.0 pins MCP SDK 1.28.1 and negotiated `2025-11-25`. v1.103.0-rc.1 pins SDK 2.2.0. The page warns that an SDK version "alone does not establish support for every optional protocol capability" ([configuration reference](https://docs.litellm.ai/docs/mcp_config_reference)).
* **Inconsistency in the documentation:** the same page says that there is no per-server version field, but the overview mentions servers "pinned to `protocol_version: "2026-07-28"`" ([MCP overview](https://docs.litellm.ai/docs/mcp)). Full support for 2026-07-28 could not be confirmed.

### Deployment options documented by LiteLLM

**primary-sourced** ([deployment guide](https://docs.litellm.ai/docs/mcp_deployment)):

* **Option A:** one gateway for models, MCP servers and agents. This is the recommended option.
* **Option B:** separate LLM gateway and MCP gateway. "LLM API keys stay behind the firewall. A compromise of the MCP gateway does not expose them."
* On remote servers: "LiteLLM makes outbound requests to it on every tool call. Check that your network policy allows it and that your security team is comfortable with data leaving the perimeter."

## Credential handling and OAuth

### Two separate hops

1. **Client to gateway:** a LiteLLM virtual key in `x-litellm-api-key: Bearer sk-…` or in `Authorization`. The first form leaves `Authorization` free for an upstream token ([client setup overview](https://docs.litellm.ai/docs/proxy/client_setup/overview)). Single sign-on, JWT and a gateway OAuth session are alternatives.
2. **Gateway to MCP server:** determined by the `auth_type` of the server ([auth overview](https://docs.litellm.ai/docs/auth_overview)).

The LiteLLM admission credential is never forwarded upstream ([OAuth passthrough](https://docs.litellm.ai/docs/mcp_oauth_passthrough)). **primary-sourced**.

### Authentication types toward the MCP server

**primary-sourced** ([auth overview](https://docs.litellm.ai/docs/auth_overview), [non-OAuth authentication](https://docs.litellm.ai/docs/mcp_authentication), [OAuth](https://docs.litellm.ai/docs/mcp_oauth)):

| `auth_type` | How it works |
|---|---|
| `none` | No credential |
| `api_key`, `bearer_token`, `basic`, `authorization`, `token` | Fixed value, sent with each call |
| `aws_sigv4` | Each request is signed with AWS credentials of the gateway ([SigV4](https://docs.litellm.ai/docs/mcp_aws_sigv4)) |
| `oauth2`, flow `client_credentials` | Machine-to-machine. LiteLLM fetches, caches and renews the token |
| `oauth2`, flow `authorization_code` | Per user, with PKCE. Dynamic client registration is possible |
| `oauth2_token_exchange` | On-behalf-of (OBO, RFC 8693). The caller's token is exchanged for a token for the MCP server ([OBO](https://docs.litellm.ai/docs/mcp_obo_auth)) |
| `oauth2_id_jag` | Two-step exchange of an identity token, for example with Okta ([ID-JAG](https://docs.litellm.ai/docs/mcp_id_jag)) |
| `oauth_delegate` | LiteLLM checks its own key, then forwards a second upstream token that the client supplies |
| `true_passthrough` | LiteLLM performs no check. The client's `Authorization` header goes upstream unchanged |

### Which credential is in the sandbox in each mode

This is the most important table for the book. The mode descriptions are **primary-sourced**. The mapping to "sandbox" assumes that the MCP client runs inside the sandbox.

| Mode | What the MCP client in the sandbox holds | Upstream secret outside the sandbox? |
|---|---|---|
| Static credential, `static_headers`, `aws_sigv4` | Virtual key | Yes |
| Client credentials (M2M) | Virtual key | Yes |
| Per-user key or per-user variables, stored in LiteLLM beforehand | Virtual key | Yes |
| Per-user OAuth, completed in the UI or stored through the API beforehand | Virtual key | Yes |
| Aggregate `/mcp` endpoint with the gateway's own OAuth | Gateway session token | Yes |
| **Per-server OAuth flow started by the client** | Virtual key **and the real upstream access and refresh token** | **No** |
| Token exchange (OBO) sent by the client | LiteLLM credential and the user's identity token | Upstream token: yes. User token: no |
| `oauth_delegate` | Virtual key and upstream token | No |
| `oauth_delegate` with `dcr_bridge` | Encrypted envelope that only the gateway can open | Yes |
| `true_passthrough` | Upstream token only | No |
| Client-supplied header (`x-mcp-{alias}-{header}`, `extra_headers`) | Virtual key and upstream credential | No |

Evidence for the less obvious rows:

* **Per-server OAuth flow.** LiteLLM stores the token on the server side, but it also returns the original token to the client. The code comment says: "Only this mode mints; every other server returns the raw token." ([`discoverable_endpoints.py`](https://github.com/BerriAI/litellm/blob/v1.113.5/litellm/proxy/mcp_server/discoverable_endpoints.py)). The sequence diagram in the [OAuth documentation](https://docs.litellm.ai/docs/mcp_oauth) also shows the tokens going back to the client. **primary-sourced from code and documentation, not tested.**
* **Aggregate `/mcp` flow.** "Upstream server credentials never appear anywhere in this flow; they are vaulted per user" ([`gateway_dcr_flow.py`](https://github.com/BerriAI/litellm/blob/v1.113.5/litellm/proxy/mcp_server/gateway_dcr_flow.py)).
* **Open issue for the aggregate flow:** these sessions belong to the user and not to a virtual key. Therefore the budget, the blocked state and the tool permissions of the user's key do not apply. User and team limits do apply ([issue #48168](https://github.com/BerriAI/litellm/issues/48168), open, 2026-10-24, **single-source**). An administrator who limits agents only through keys could miss this.

### Storage and encryption

* **primary-sourced.** "LiteLLM encrypts every MCP credential it writes to the database with a key derived from `LITELLM_SALT_KEY`." This covers server credentials, OAuth client secrets, user-supplied keys, per-user variables and per-user OAuth tokens ([AWS KMS page](https://docs.litellm.ai/docs/secret_managers/aws_kms)).
* Algorithm: NaCl SecretBox (XSalsa20-Poly1305). If the salt key is not set, the **master key** is used instead ([encryption FAQ](https://docs.litellm.ai/docs/proxy/security_encryption_faq)). The code also offers AES-256-GCM as an option ([`encrypt_decrypt_utils.py`](https://github.com/BerriAI/litellm/blob/v1.113.5/litellm/proxy/common_utils/encrypt_decrypt_utils.py)).
* The salt key cannot be rotated without losing the stored credentials ([AWS KMS page](https://docs.litellm.ai/docs/secret_managers/aws_kms)).
* Not encrypted: spend logs, audit logs and cached prompts ([encryption FAQ](https://docs.litellm.ai/docs/proxy/security_encryption_faq)).
* *Inference:* encryption protects a copied database. It does not protect against a compromised gateway process, because that process must be able to decrypt everything.

### Per-user and per-service credentials

* **primary-sourced.** Stored per-user credentials belong to a pair of user and server, not to a virtual key. "Two keys with the same `user_id` share the stored credential" ([per-user authentication](https://docs.litellm.ai/docs/mcp_per_user_auth)). An agent that should have its own upstream identity therefore needs its own LiteLLM user.
* Issue #37498 reports that after a user disconnects an OAuth server, other proxy replicas can continue to use a cached token until it expires ([issue #37498](https://github.com/BerriAI/litellm/issues/37498), open, reported for v1.97.0, **single-source**).

### Proof that a call came through the gateway

* **primary-sourced.** An MCP server cannot normally know whether a request passed through LiteLLM. The `mcp_jwt_signer` guardrail signs each tool call with a short-lived RS256 token (300 seconds by default) that the MCP server verifies. It does not work for OpenAPI-based servers. Without `MCP_JWT_SIGNING_KEY`, the signing key is lost at restart ([zero trust page](https://docs.litellm.ai/docs/mcp_zero_trust)).

### Relation to the MCP specification

**primary-sourced:**

* Token passthrough: the MCP server "**MUST NOT** pass through the token it received from the MCP client" ([security considerations, 2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization/security-considerations)). MCP servers "**MUST NOT** accept or transit any other tokens" than tokens for their own resources ([authorization, 2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization)).
* Reasons given: bypassed security controls, missing audit trail, and the possibility to use the server "as a proxy for data exfiltration" with a stolen token ([security best practices](https://modelcontextprotocol.io/specification/2025-11-25/basic/security_best_practices)).
* Confused deputy: MCP proxy servers with a static client ID must obtain user consent for each dynamically registered client ([security considerations](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization/security-considerations)).
* stdio behind a proxy: proxies "**SHOULD**" sandbox the processes that they start, restrict their file access and log their use ([security best practices](https://modelcontextprotocol.io/specification/2025-11-25/basic/security_best_practices)).
* Dynamic client registration is **deprecated** in revision 2026-07-28 in favour of Client ID Metadata Documents ([authorization](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization)). Several LiteLLM flows depend on dynamic registration.

Assessment (*inference*):

* Static credentials, client credentials and token exchange follow the rule. The token for the MCP server is separate from the token of the client.
* `true_passthrough` and `oauth_delegate` forward a client token by design. If LiteLLM is regarded as an MCP server, this conflicts with the wording of the specification. LiteLLM argues differently: the token was issued for the upstream server, and the upstream server rejects tokens with a wrong audience, which is "the correct confused-deputy-safe outcome" ([OAuth passthrough](https://docs.litellm.ai/docs/mcp_oauth_passthrough)). No independent assessment of this argument was found.
* By default, LiteLLM does not inspect the forwarded token. `accepted_audiences` adds a check at the gateway (same page).

## Access control by key, team and tool

### Levels

* **primary-sourced.** MCP permissions can be set for the key, the team, the end user, the agent, the internal user and the organisation. Results are intersected, and the organisation is an upper limit. Access groups attached to a key are added on top ([permission management](https://docs.litellm.ai/docs/mcp_control)).
* A permission block can contain `mcp_servers`, `mcp_access_groups`, `mcp_toolsets` and `mcp_tool_permissions` ([grant guide](https://docs.litellm.ai/docs/mcp_grant_access)).
* By default, a key without its own list inherits the list of its team. With `require_key_mcp_access_defined: true`, the team becomes only an upper limit. LiteLLM recommends this setting ([permission management](https://docs.litellm.ai/docs/mcp_control)).

### Default for a new server: documentation and code disagree

| Source | Statement |
|---|---|
| [Permission management](https://docs.litellm.ai/docs/mcp_control) | "If no level has a list, the request can access **every** MCP server (open by default)." |
| [OWASP mapping](https://docs.litellm.ai/docs/proxy/security_owasp_llm_top10) | "a key with no MCP list on it, its team, or its organization reaches every server" |
| [Client setup overview](https://docs.litellm.ai/docs/proxy/client_setup/overview) | The administrator must "grant your key or team access" first |
| Code, [`user_api_key_auth_mcp.py`](https://github.com/BerriAI/litellm/blob/v1.113.5/litellm/proxy/mcp_server/auth/user_api_key_auth_mcp.py) and [`mcp_server_manager.py`](https://github.com/BerriAI/litellm/blob/v1.113.5/litellm/proxy/mcp_server/mcp_server_manager.py) | Without any list, the result is an empty set. Only servers with `allow_all_keys` and the user's own submitted servers are added |
| End-to-end test, [`test_mcp_key_access_e2e.py`](https://github.com/BerriAI/litellm/blob/v1.113.5/tests/e2e/mcp/test_mcp_key_access_e2e.py) | `TestMcpKeyWithoutAccessIsDenied`: a key without a grant sees none of the server's tools and cannot call them |
| [Issue #21540](https://github.com/BerriAI/litellm/issues/21540) (2026-02-19, open) | "empty models list grants all access, empty MCP list grants none" |

**Conclusion:** code, test and an independent user report agree that an ordinary key has **no** access without a grant. The documentation states the opposite in two places. Administrator keys without an explicit list see all servers. Because the sources conflict, an operator should test this with a new key and should set the permissions explicitly.

Also note the asymmetry from issue #21540: an empty **model** list gives access to all models.

### Tools and parameters

* **primary-sourced** ([permission management](https://docs.litellm.ai/docs/mcp_control)):
  * A granted server exposes **all** its tools unless they are limited.
  * Per server: `allowed_tools` and `disallowed_tools`. Per key or team: `mcp_tool_permissions`. Across servers: [toolsets](https://docs.litellm.ai/docs/mcp_toolsets).
  * `allowed_params` limits the **names** of parameters. Other names are rejected with status 403. It does not limit values, so it cannot express "only this repository".
* [Tool policies](https://docs.litellm.ai/docs/proxy/tool_policies) and the tool permission guardrail are additional mechanisms. They see only tool calls that pass through the gateway ([OWASP mapping](https://docs.litellm.ai/docs/proxy/security_owasp_llm_top10)).
* Open issue: for servers in `config.yaml`, a change of URL, transport, authentication type or alias creates a new server ID. Existing grants then point to the old ID and access is denied without a clear message ([issue #33431](https://github.com/BerriAI/litellm/issues/33431), **single-source**). This fails in the safe direction but causes outages.

### Network and client restrictions

* **primary-sourced.** `available_on_public_internet` is **`true` by default**. A server is visible to external callers, if they are otherwise authorised, until this is set to `false` ([deployment guide](https://docs.litellm.ai/docs/mcp_deployment)).
* Internal callers are recognised by IP address. The default internal ranges are the RFC 1918 networks and loopback ([config settings](https://docs.litellm.ai/docs/proxy/config_settings)).
* An allow-list for client applications exists. An application name sent in a header can be forged, so the reliable variant uses a JWT claim ([client allow-list](https://docs.litellm.ai/docs/mcp_client_allowlist)).

## Guardrails, cost tracking and logging

### Guardrails

* **primary-sourced** ([MCP guardrails](https://docs.litellm.ai/docs/mcp_guardrail)):
  * `pre_mcp_call` checks the input, `during_mcp_call` runs in parallel, `post_mcp_call` checks the tool result before the model sees it.
  * Presidio can block or mask personal data. Other supported products include Bedrock Guardrails and Lakera.
  * For tool calls that LiteLLM executes itself, a blocked call is returned to the model as a tool result with HTTP status 200. `mcp_block_behavior: raise` changes this.
* Prompt-injection, tool and MCP guardrails are **off** by default. "Guardrails are classifiers, so a crafted injection can pass any of them" ([OWASP mapping](https://docs.litellm.ai/docs/proxy/security_owasp_llm_top10)).

### Defences against tool poisoning and rug pulls

* **primary-sourced.** A `pre_mcp_call` guardrail also scans the tool descriptions and the descriptions inside the input schema when tools are listed. Blocked tools are hidden and cannot be called ([MCP guardrails](https://docs.litellm.ai/docs/mcp_guardrail)).
* **Pinning:** an administrator can freeze the tool names, descriptions and input schemas of a server. New tools are refused, and an alert reports changes ([permission management](https://docs.litellm.ai/docs/mcp_control)).
* **Gap:** the pin does not cover `annotations`, `outputSchema` and `title`. A tool can change from "read-only" to "destructive" without an alert ([issue #44093](https://github.com/BerriAI/litellm/issues/44093), open). This matters for clients that approve read-only tools automatically.
* Both mechanisms need configuration. Neither is active by default according to the pages read.

### Cost and rate limits

* **primary-sourced.** A fixed price per call can be set for a server or for a tool. A custom hook can calculate dynamic prices ([MCP cost tracking](https://docs.litellm.ai/docs/mcp_cost)).
* Rate limits for MCP requests can be set per key and team (`mcp_rpm_limit`) and per server ([permission management](https://docs.litellm.ai/docs/mcp_control)).
* *Inference:* a tool call costs nothing in the budget unless a price is configured. A budget alone does not limit tool use.
* Open issue: each MCP tool call permanently occupies one slot of `max_parallel_requests`, until the proxy restarts ([issue #34534](https://github.com/BerriAI/litellm/issues/34534), reported for v1.94.0, **single-source**; not tested whether v1.113.5 is affected).

### Logs and tracing

* **primary-sourced.** The log record contains `mcp_tool_call_metadata` with server name, tool name, arguments and cost information. The result field is filled by custom logging hooks ([logging specification](https://docs.litellm.ai/docs/proxy/logging_spec)).
* OpenTelemetry v2 creates a span for each tool call, with the MCP method, session, tool and server name. Arguments and results are included only if content capture is enabled. It is off by default in OpenTelemetry v2 ([OpenTelemetry v2](https://docs.litellm.ai/docs/observability/opentelemetry_v2)).
* Through this integration, Langfuse receives MCP tool calls as part of the request tree. With the scope `llm_only`, MCP and guardrail spans are dropped (same page).
* Administrative audit logs are an **Enterprise** feature ([audit logs](https://docs.litellm.ai/docs/proxy/audit_logs)). They record changes to keys and teams. They are different from the request logs.
* Logs can contain secrets. Two reported cases: guardrail logging wrote raw `Authorization` headers to spend logs and traces ([incident report, 2026-03-18](https://docs.litellm.ai/blog/guardrail-logging-secret-exposure-incident)), and versions before 1.84.0 stored request headers when prompt logging was enabled ([GHSA-xpf6-jpp2-mm7r](https://github.com/BerriAI/litellm/security/advisories/GHSA-xpf6-jpp2-mm7r)).

## Connecting coding agents

All configurations are **primary-sourced** from LiteLLM documentation and were not tested.

### Claude Code

```bash
claude mcp add --transport http litellm-tools \
  http://localhost:4000/my_mcp_server/mcp \
  --header "x-litellm-api-key: Bearer $LITELLM_API_KEY"
```

* `my_mcp_server` must match the server name in the gateway ([Claude Code setup](https://docs.litellm.ai/docs/proxy/client_setup/claude_code)). In an interactive session, `/mcp` shows the connection.
* **Expansion of the key (inference).** In this form, the shell expands the variable, so the real value is passed to Claude Code's configuration. Another LiteLLM page uses single quotes, `'x-litellm-api-key: Bearer ${LITELLM_API_KEY}'`, so that Claude Code reads the variable at start ([Artifacts page](https://docs.litellm.ai/docs/mcp_artifacts)).
* For OAuth servers, the tutorial recommends exposing the local proxy with ngrok, because it needs a public callback URL ([Claude Code MCP tutorial](https://docs.litellm.ai/docs/tutorials/claude_mcp)). *Inference:* this makes a gateway that holds all credentials reachable from the internet and should not be copied for a production gateway.

### Codex

```toml
[mcp_servers.litellm]
url = "http://localhost:4000/my_mcp_server/mcp"
bearer_token_env_var = "LITELLM_API_KEY"
```

* Codex sends the key as `Authorization: Bearer`. A literal `bearer_token` in the file is rejected by current versions ([Codex setup](https://docs.litellm.ai/docs/proxy/client_setup/codex_cli)).
* Command-line form: `codex mcp add litellm --url "$LITELLM_BASE_URL/mcp" --bearer-token-env-var LITELLM_API_KEY` ([Artifacts page](https://docs.litellm.ai/docs/mcp_artifacts)).

### Cursor

```json
{
  "mcpServers": {
    "litellm": {
      "url": "http://localhost:4000/everything/mcp",
      "type": "http",
      "headers": { "Authorization": "Bearer sk-LITELLM_VIRTUAL_KEY" }
    }
  }
}
```

Source: [Cursor integration](https://docs.litellm.ai/docs/tutorials/cursor_integration). The [OpenAPI page](https://docs.litellm.ai/docs/mcp_openapi) uses the header `x-litellm-api-key` instead.

### Number of tools and context size

* **Tool search in Claude Code.** Claude Code normally loads MCP tool definitions only when needed. Since version 2.1.70 it disables this when `ANTHROPIC_BASE_URL` points to a host that is not Anthropic's. All definitions are then placed in the context. The solution is `ENABLE_TOOL_SEARCH=true`; no setting on the proxy helps ([Claude Code MCP tutorial](https://docs.litellm.ai/docs/tutorials/claude_mcp)). Relevant for every gateway setup, also without the MCP gateway.
* **MCP Tool Search** on the gateway replaces the full list with a few virtual tools for searching and calling. It is enabled per key ([tool search](https://docs.litellm.ai/docs/mcp_tool_search)).
* **Semantic filter:** selects the most relevant tools for each model request. It applies to LiteLLM's model endpoints, not to the native `/mcp` endpoint that coding agents use ([semantic filter](https://docs.litellm.ai/docs/mcp_semantic_filter)). If it fails, all tools are returned, so it is not a security control.
* The simplest measures are separate server URLs, toolsets and tool permissions, because they also reduce privileges.

### Known problems

* The aggregate `/mcp` endpoint can hide the failure of one server. The [troubleshooting guide](https://docs.litellm.ai/docs/mcp_troubleshoot) describes diagnostic headers (`x-litellm-mcp-debug: true`).
* Behind an ingress, `PROXY_BASE_URL` must be set for OAuth (same page).
* On 2026-12-15, a search for open issues with "MCP" in the title returned 91 results ([issue search](https://github.com/BerriAI/litellm/issues?q=is%3Aissue+is%3Aopen+MCP+in%3Atitle)). The number includes feature requests and is not a quality measure.

## Security track record

### Vulnerabilities

The repository's advisory list contained 31 entries on the check date, all published in 2026 ([advisories](https://github.com/BerriAI/litellm/security/advisories)). **primary-sourced**; KEV dates come from the [CISA KEV catalogue data](https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json), version 2026.12.15.

**Actively exploited according to CISA KEV:**

| ID | Problem | Affected | Fixed | Severity | Precondition | Added to KEV |
|---|---|---|---|---|---|---|
| [CVE-2026-42208](https://github.com/BerriAI/litellm/security/advisories/GHSA-r75f-5x8p-qvmc) | SQL injection in key verification | ≥ 1.81.16, < 1.83.7 | 1.83.7 | Critical (9.8) | None | 2026-05-08 |
| [CVE-2026-42271](https://github.com/BerriAI/litellm/security/advisories/GHSA-v4p8-mg3p-g94g) | Command execution through **MCP stdio** test endpoints | ≥ 1.74.2, < 1.83.7 | 1.83.7 | High | Any valid proxy key | 2026-06-08 |
| [CVE-2026-59822](https://github.com/BerriAI/litellm/security/advisories/GHSA-7488-6r32-c95q) | **MCP authentication bypass** through the OAuth2 passthrough fallback | < 1.84.0 | 1.84.0 | High | None | 2026-09-02 |
| [CVE-2026-40217](https://github.com/BerriAI/litellm/security/advisories/GHSA-wxxx-gvqv-xp7p) | Sandbox escape in custom-code guardrails | ≥ 1.81.8, < 1.83.10 | 1.83.10 | Medium in the advisory, 8.8 in NVD | Authenticated | 2026-11-18 |

**Other relevant advisories:**

| ID | Problem | Affected / fixed | Severity and precondition |
|---|---|---|---|
| [CVE-2026-30623](https://docs.litellm.ai/blog/mcp-stdio-command-injection-april-2026) | Command injection when an **MCP stdio** server is created | Fixed in 1.83.7 | BerriAI: authenticated users only. The [NVD record](https://nvd.nist.gov/vuln/detail/CVE-2026-30623) shows 9.8 without required privileges. The sources disagree |
| [CVE-2026-114612](https://github.com/BerriAI/litellm/security/advisories/GHSA-7hp6-4w63-5g45) | Normal user becomes proxy administrator because the salt key was used for two purposes; command execution through MCP stdio possible | ≥ 1.91.0; fixed in 1.100.4, 1.101.3, 1.102.2, 1.103.1 | Critical (9.9), internal user |
| [CVE-2026-49468](https://github.com/BerriAI/litellm/security/advisories/GHSA-4xpc-pv4p-pm3w) | Authentication bypass through the Host header | < 1.84.0 | Critical. Not exploitable behind a proxy that validates the Host header |
| [GHSA-w4c7-34wj-hqm8](https://github.com/BerriAI/litellm/security/advisories/GHSA-w4c7-34wj-hqm8) | Unauthenticated file read exposes the master key, **Enterprise-licensed proxies only** | Fixed in 1.103.10, 1.104.8, 1.105.6, 1.106.5 | Critical (10.0) |
| [CVE-2026-35030](https://github.com/BerriAI/litellm/security/advisories/GHSA-jjhc-v7c2-5hh6) | Authentication bypass through a cache collision | < 1.83.0 | Critical, only with JWT authentication enabled |
| [GHSA-28j3-9x3h-556f](https://github.com/BerriAI/litellm/security/advisories/GHSA-28j3-9x3h-556f) | Public page listed **every MCP server** without login; names and internal URLs, no credentials | ≥ 1.81.9, < 1.89.0 | Medium |
| [CVE-2026-84377](https://github.com/BerriAI/litellm/security/advisories/GHSA-3cv6-jpf6-8222), [GHSA-2rwg-2wh4-7c4f](https://github.com/BerriAI/litellm/security/advisories/GHSA-2rwg-2wh4-7c4f), [GHSA-m8fp-3f3g-j5p7](https://github.com/BerriAI/litellm/security/advisories/GHSA-m8fp-3f3g-j5p7) | Provider credentials could be sent to other destinations | Several release lines | Medium to high |
| [GHSA-mr5r-2ffj-28wp](https://github.com/BerriAI/litellm/security/advisories/GHSA-mr5r-2ffj-28wp) (2026-12-05) | Any key holder could make the proxy send requests to arbitrary hosts | ≥ 1.87.0; fixed in 1.108.25 and 1.112.2 | High |

Pattern (*inference*): three of the listed vulnerabilities lead to command execution through MCP stdio. This explains why stdio has been off by default since v1.104.0. Several others need only an ordinary key. For a sandboxed agent this means that the virtual key was repeatedly a sufficient starting point for attacks on the gateway.

### Supply-chain incidents

**March 2026 (corroborated-secondary and primary-sourced).**

* PyPI versions **1.82.7 and 1.82.8** contained a credential stealer. They appeared on 2026-03-24 from 10:39 UTC and were available for about 40 minutes, according to BerriAI. Its guidance uses a wider window, until 16:00 UTC.
* Cause as BerriAI believes: a compromised Trivy dependency in the build pipeline, through which release credentials were stolen. The official Docker image was not affected ([post-mortem](https://docs.litellm.ai/blog/security-update-march-2026)).
* Independent records: MAL-2026-2144 and PYSEC-2026-2 in the OSV database, read through its query API (`https://api.osv.dev/v1/query`). The same query returned no malware entry for 1.107.0, the version of the October incident below. OSV alone is therefore not a complete check.

**21 October 2026 (primary-sourced, technical analysis corroborated by two vendors).**

* Version **1.107.0** was malicious on PyPI from 11:39 to 13:23 UTC and as a container image from 11:46 to 14:20 UTC. The image tags `latest`, `main-latest` and `main-stable` were also affected ([incident report](https://docs.litellm.ai/blog/security-incident-oct-21-2026)).
* Cause according to BerriAI: an administrator key of an internal agent platform had been committed to a public repository in May and was never revoked. The attacker used it to obtain an organisation owner's GitHub token and then changed the release process ([attack chain](https://docs.litellm.ai/blog/security-incident-oct-21-2026-attack-chain)). An earlier explanation was corrected, so older secondary reports can name a different cause.
* The release had a **valid signature and valid provenance**, because it came from the real pipeline. A signature check alone would not have detected it.
* The malicious code read the LiteLLM database tables with **provider credentials and model configuration** when `DATABASE_URL` was set. It also searched for credentials of coding agents, including `~/.cursor/mcp.json` ([Socket analysis](https://socket.dev/blog/litellm-compromise)). [Endor Labs](https://www.endorlabs.com/learn/litellm-1-107-0-compromised-python-startup-hooks-steal-cloud-ai-and-proxy-credentials) reached the same conclusion about the tables. No analysis describes a query of the MCP server tables. *Inference:* the same process access would also have allowed that.
* BerriAI advises affected users to rotate "every provider key stored in the LiteLLM proxy DB, plus the master and virtual keys" ([incident report](https://docs.litellm.ai/blog/security-incident-oct-21-2026)). *Inference:* with the MCP gateway in use, the upstream MCP credentials and per-user OAuth grants belong on this list.
* Follow-up measures were published on 2026-10-30. Some were still marked as planned or delayed ([changes after the incident](https://docs.litellm.ai/blog/security-changes-after-oct-21-2026)). Since v1.111.0-dev.3, images are signed without a stored key.

### Effect of concentrating both kinds of credentials

*Inference, with primary-sourced building blocks:*

* With model keys only, a compromised gateway mainly exposes spending and prompt content. With MCP credentials it also exposes write access to code hosting, ticket systems, databases and mail.
* Useful measures:
  * Separate LLM and MCP gateways, documented by LiteLLM as Option B ([deployment guide](https://docs.litellm.ai/docs/mcp_deployment)).
  * Keep stdio disabled and run local MCP servers as separate containers with HTTP.
  * Set a separate `LITELLM_SALT_KEY`, and keep it outside the database host.
  * Pin an image digest and wait before taking a new release, instead of using `latest` ([security best practices](https://docs.litellm.ai/docs/proxy/security_best_practices)).
  * Restrict the outbound traffic of the gateway. The advisory [GHSA-w4c7-34wj-hqm8](https://github.com/BerriAI/litellm/security/advisories/GHSA-w4c7-34wj-hqm8) also recommends this.
  * Give upstream credentials the smallest possible scope. The gateway permissions are the second layer, not the first.

## Open-source versus Enterprise and maturity

* **primary-sourced.** The MCP gateway belongs to the open-source part ([Enterprise page](https://docs.litellm.ai/docs/enterprise)). BerriAI also calls it "the open-source MCP Gateway" ([benchmark post](https://docs.litellm.ai/blog/mcp-tools-list-performance)). In the MCP code of v1.113.5, checks for a licence were found only around JWT and identity-provider login.

| Area | Open source | Enterprise |
|---|---|---|
| Servers, aggregation, static and OAuth credentials | Yes | Yes |
| Permissions by key, team and tool; toolsets; pinning | Yes, no licence check found | Yes |
| MCP guardrail framework, cost tracking, request logs | Yes | Yes |
| SSO | Up to 5 users | More users, SCIM |
| JWT authentication, administrative audit logs | No | Yes |
| Secret detection guardrail | No | Yes ([OWASP mapping](https://docs.litellm.ai/docs/proxy/security_owasp_llm_top10)) |
| AWS KMS protection of the salt key | Documented with `LITELLM_LICENSE` | Yes ([KMS page](https://docs.litellm.ai/docs/secret_managers/aws_kms)) |
| Agent identity with Okta or Entra (v1.114.0 and later) | No | Yes ([subagents and MCP](https://docs.litellm.ai/docs/proxy/agent_identity/subagents_and_mcp)) |

* **Consequence for agents (inference):** without Enterprise, agents normally authenticate with long-lived virtual keys and not with short-lived identity tokens. Injecting the key outside the sandbox is therefore more valuable in the open-source edition.
* Enterprise prices are not published ("Pricing depends on your deployment size", [Enterprise page](https://docs.litellm.ai/docs/enterprise)).
* **Maturity.** The feature changes quickly. Stable minor versions appear weekly ([release cycle](https://docs.litellm.ai/docs/proxy/release_cycle)). Defaults changed in a breaking way in October 2026 (stdio). There are open issues about permissions, pinning and sessions, listed in the sections above.

## Combination with sandboxes and egress proxies

### What is documented

**No source was found that documents LiteLLM's MCP gateway together with an agent sandbox and an egress proxy that injects credentials.** Several searches and a text search through the downloaded LiteLLM documentation found none. Partial evidence:

* **The virtual key as an injected credential, for model traffic only.** A pull request in the personal project *ducktape* declares the LiteLLM virtual key as an egress credential. The sandbox sends a placeholder, and the proxy replaces it. The change was prepared but not active: "The runner still holds the real key" ([PR #5564](https://github.com/agentydragon/ducktape/pull/5564), 2026-09-04). **single-source**. It supports the design of the book's "Both" setup. It is not a production report.
* **The gateway as the credential boundary.** Jason Walsh describes agents with a low-privilege proxy key and an egress allow-list that contains only the proxy ([wal.sh](https://wal.sh/research/agent-sandbox-practical-configs/), 2026-06-19). MCP is not mentioned. **single-source**.
* **BerriAI's own agent platform** keeps the gateway and application credentials on trusted services outside the sandbox ([Moyai architecture](https://docs.litellm.ai/docs/self_hosted_coding_agents/moyai/architecture)). Vendor statement.
* **The MCP specification** recommends egress proxies for MCP clients that run on a server, to prevent SSRF ([security best practices](https://modelcontextprotocol.io/specification/2025-11-25/basic/security_best_practices)). A gateway is such a client. This supports an egress policy **for the gateway**.

### What each component covers

*Inference:*

| Traffic or risk | MCP gateway | Injecting egress proxy |
|---|---|---|
| MCP tool calls through the gateway | Server, tool and parameter names | Sees only the gateway host |
| Git over HTTPS | No | Yes |
| Package registries | No | Yes |
| Command-line tools such as `gh`, `aws`, `kubectl` | No | Yes, if HTTP(S) and if the authentication method permits injection |
| Plain REST with `curl` | No | Yes |
| Other destinations | No | Blocks them |
| Remote MCP servers contacted **by the gateway** | Yes, through registration and permissions | **No**, unless a second egress policy protects the gateway |
| MCP servers started inside the sandbox | No | Their network traffic only |

### What the sandbox holds

*Inference:*

* **Best case:** one placeholder. The egress proxy replaces it with the virtual key on requests to the gateway. The gateway adds the model or MCP credential.
* The proxy must replace the placeholder in the correct header: `Authorization` for Codex, `x-litellm-api-key` for the recommended Claude Code setup. Whether a given proxy can replace values in a custom header must be checked.
* **Use separate keys for models and MCP.** A leaked MCP key then cannot spend the model budget, and a leaked model key cannot call tools.
* **Complete OAuth outside the sandbox,** in the LiteLLM UI or through the API, or use the aggregate `/mcp` flow. Starting a per-server login from the agent puts the upstream tokens into the sandbox.
* Do not use `true_passthrough`, `oauth_delegate` without the bridge, or `x-mcp-*` credential headers for sandboxed agents, unless the egress proxy injects these values too.
* As before, a subverted agent can *use* every permitted tool without reading any credential. Placeholders prevent theft, not misuse.

### Where a stdio server runs

*Inference from the primary-sourced transport behaviour:*

* A stdio server started by the gateway runs **outside the agent's sandbox**, beside the process that can decrypt all credentials. This solves one problem, because the credential of the server is not in the sandbox. It creates another, because third-party code from npm or PyPI now runs on the most sensitive host.
* It also cannot see the agent's workspace. Servers that need the project files, such as file-system or language servers, must stay in the sandbox.
* Recommended: keep stdio off. Run the server as its own container with its own egress rules, and register it through HTTP.

### Remote MCP servers as a way out of the sandbox

*Inference, supported by LiteLLM's statement about outbound requests on every tool call:*

* The sandbox allows only the gateway host. The agent calls a permitted tool with file contents as an argument. The gateway sends them to the remote MCP server. The sandbox's egress proxy sees an ordinary request to the gateway.
* The same applies to tools that load a URL, search the web, write a comment or send a message. With `require_approval: "never"`, the call can happen inside the gateway as part of a model request.
* Measures: register only required servers; permit individual tools for each key; exclude tools that send data to free destinations; apply a separate outbound allow-list to the gateway; scan inputs with `pre_mcp_call`; log tool calls.
* This is a special case of the book's statement that allow-listed hosts remain an exfiltration channel.

```mermaid
flowchart LR
    subgraph SB["Sandbox"]
        AG["Agent and MCP client<br/>(placeholder only)"]
    end
    AG -->|"all outbound traffic"| PX["Egress proxy<br/>host allow-list<br/>holds virtual keys and service tokens"]
    PX -->|"virtual key"| GW["LiteLLM gateway<br/>models, MCP servers, tool permissions<br/>holds provider keys and MCP credentials"]
    PX -->|"service token"| SV["Git host, registries, REST APIs"]
    PX --x|"blocked"| OT["Any other host"]
    GW --> EP["Gateway's own egress policy"]
    EP -->|"provider key"| CM["Model API"]
    EP -->|"MCP credential"| RM["Remote MCP servers"]
    GW -->|"HTTP"| LM["Own MCP servers<br/>in separate containers"]
```

## Comparable MCP gateways

Primary sources only. "Not stated" means that the pages read did not say it, not that the function is missing.

| Product | Licence and hosting | Credential injection | Policy per tool |
|---|---|---|---|
| [Docker MCP Gateway](https://github.com/docker/mcp-gateway) | MIT, self-hosted | Yes. It starts MCP servers in isolated containers and "injects any required credentials" ([docs](https://docs.docker.com/ai/mcp-catalog-and-toolkit/mcp-gateway/)) | Tools can be enabled or disabled per profile ([README](https://github.com/docker/mcp-gateway)) |
| [agentgateway](https://github.com/agentgateway/agentgateway) | Apache-2.0, Linux Foundation project, self-hosted | Yes: static key, token exchange, cloud identity. Passthrough is also possible ([backend authentication](https://agentgateway.dev/docs/standalone/latest/documentation/configuration/security/backend-authn/)) | Yes, with CEL expressions ([MCP authorization](https://agentgateway.dev/docs/standalone/latest/documentation/mcp/mcp-authz/)) |
| [Envoy AI Gateway](https://github.com/envoyproxy/ai-gateway), documentation now under the name Agent Router | Apache-2.0, Kubernetes or local | Yes, API key from a Kubernetes secret, or forwarded client headers ([MCP docs](https://theagentrouter.ai/docs/capabilities/mcp/)) | Yes, tool filter and rules on JWT scopes and **argument values** (same page) |
| [Kong AI MCP Proxy](https://developer.konghq.com/plugins/ai-mcp-proxy/) | Commercial: "only available as part of our AI Gateway Enterprise offering" | Not stated on the page | Yes, `default_acl` and an ACL per tool |
| [IBM ContextForge](https://github.com/IBM/mcp-context-forge) | Apache-2.0, self-hosted, v1.1.3 (2026-12-09) | Yes, stored encrypted; OAuth supported ([OAuth](https://ibm.github.io/mcp-context-forge/manage/oauth/)) | Roles, teams and visibility levels ([RBAC](https://ibm.github.io/mcp-context-forge/manage/rbac/)). An allow-list for each tool was not confirmed |
| [Microsoft MCP Gateway](https://github.com/microsoft/mcp-gateway) | MIT, Kubernetes | Not stated. Managed identity is recommended for the Azure deployment | `requiredRoles` for each registered server or tool |
| [Cloudflare MCP server portals](https://developers.cloudflare.com/cloudflare-one/access-controls/ai-controls/mcp-portals/) | Hosted service, not self-hosted. [Generally available since 2026-09-24](https://developers.cloudflare.com/changelog/post/2026-09-24-mcp-portals-ga/) | Yes: OAuth, bearer tokens, custom headers, or the administrator's credential | Tools can be hidden, or hidden by default |
| [Pomerium](https://www.pomerium.com/docs/capabilities/mcp) | Apache-2.0 core, self-hosted. Service accounts are a paid feature | Yes: "clients never see upstream credentials" | Yes, "fine-grained tool-level access control" |
| [Tailscale Aperture](https://tailscale.com/docs/aperture/how-aperture-works) | Commercial service, [GA 2026-08-26](https://tailscale.com/blog/aperture-ga) | Yes, for models and for MCP and HTTP connectors | Deny by default, grants based on network identity. Policy for each tool was not confirmed |

Sources for the last two rows also come from earlier notes of this project: `notes/2026-12-15-1-security-network-layer-agent-identity-deep-research/` (Pomerium) and `notes/2026-12-14-1-security-tailscale-agent-identity-deep-research/` (Aperture).

Differences that matter for the chapter (*inference*):

* **Isolation of MCP servers:** Docker's gateway runs each server in a container. LiteLLM starts stdio servers as ordinary child processes.
* **Argument values:** the documentation of Envoy AI Gateway shows rules on argument values. LiteLLM's `allowed_params` checks only names; values need a guardrail.
* **Agent without a bearer secret:** Aperture identifies the caller by network identity, so the sandbox needs no key for the gateway.

## Corrections and contradictions

Statements in the current book compared with the findings:

1. **`src/security.md`, table "Model gateway or injecting egress proxy?":** "Covers | Model calls, to cloud and local models" and "Decides based on | Model, token usage, cost". **Incomplete.** This is correct for LiteLLM as a pure model gateway. With the MCP gateway it also covers MCP tool calls and decides on server, tool and parameter names.
2. **Same table:** "A virtual key: a real credential, but revocable, budgeted and limited to certain models". **Incomplete.** The key can also carry MCP server and tool permissions. "Limited to certain models" is an option, not the default: a key with an empty model list can use all models if its team has no list either ([issue #21540](https://github.com/BerriAI/litellm/issues/21540)).
3. **Same section:** "anyone who can reach the gateway can then use it until it is revoked or its budget is spent". **Too weak for MCP.** A budget does not limit tool calls without a configured price.
4. **Same section:** "Without separate egress control, the agent can also send data to any other host." **Correct, but a case is missing.** Even *with* egress control, a permitted remote MCP server is a path to the outside that the sandbox's allow-list does not see.
5. **Same section, diagram:** the gateway "holds provider keys", and the egress proxy holds "service tokens". With the MCP gateway, some service tokens move to the gateway.
6. **Same section:** "Both … keep real keys away from the agent". **Depends on the mode.** With per-server OAuth started by the client, `oauth_delegate` and `true_passthrough`, real upstream tokens are in the sandbox.
7. **`src/security.md`, MCP paragraph:** "The MCP authorization spec (2025 revisions)". **Outdated.** The current revision is [2026-07-28](https://modelcontextprotocol.io/specification/versioning). The statements about the resource server, PKCE and RFC 8707 remain correct. New: dynamic client registration is deprecated.
8. **`src/security.md`:** "MCP servers and setup steps frequently run outside the sandbox … reintroducing unrestricted network and filesystem". **Confirmed and relevant:** a stdio server started by the gateway is another example.
9. **`src/local-models.md`:** "a paid Enterprise tier adds SSO, audit logs and guardrails". **Imprecise.** The guardrail framework, including MCP guardrails, is in the open-source version. Some guardrails, such as secret detection, need Enterprise. SSO is free for up to 5 users.
10. **`src/local-models.md`:** "The OSS core is MIT-licensed and covers the full proxy". Broadly consistent with the findings. JWT authentication and administrative audit logs are exceptions.

Contradictions between sources:

* **Default MCP access:** documentation says open, code and tests say closed (see [Access control](#access-control-by-key-team-and-tool)).
* **CVE-2026-30623:** BerriAI says authenticated users only, NVD lists no required privileges.
* **CVE-2026-40217:** medium in the project's advisory, 8.8 in NVD.
* **Protocol version per server:** two documentation pages disagree.
* **Cause of the October incident:** BerriAI corrected its first explanation. Use the attack-chain post.

## Not verified

* No behaviour was tested on a running LiteLLM instance. This applies especially to the access default and to the token that the client receives in the per-server OAuth flow.
* Whether v1.113.5 fully supports MCP revision 2026-07-28.
* Whether the open issues cited here still occur in v1.113.5. Most were reported for earlier versions.
* Whether stored MCP credentials were taken in the October incident. No source says so.
* Performance and reliability figures from an independent source.

## Sources

**LiteLLM documentation** (state 2026-12-14)

1. MCP overview: https://docs.litellm.ai/docs/mcp
2. Using your MCP: https://docs.litellm.ai/docs/mcp_usage
3. Configuration reference: https://docs.litellm.ai/docs/mcp_config_reference
4. Deployment guide: https://docs.litellm.ai/docs/mcp_deployment
5. OpenAPI to MCP: https://docs.litellm.ai/docs/mcp_openapi
6. Toolsets: https://docs.litellm.ai/docs/mcp_toolsets
7. Server submissions: https://docs.litellm.ai/docs/mcp_server_submissions
8. REST API: https://docs.litellm.ai/docs/mcp_rest_api
9. Non-OAuth authentication: https://docs.litellm.ai/docs/mcp_authentication
10. OAuth: https://docs.litellm.ai/docs/mcp_oauth
11. OAuth passthrough: https://docs.litellm.ai/docs/mcp_oauth_passthrough
12. OBO: https://docs.litellm.ai/docs/mcp_obo_auth
13. ID-JAG: https://docs.litellm.ai/docs/mcp_id_jag
14. AWS SigV4: https://docs.litellm.ai/docs/mcp_aws_sigv4
15. Per-user credentials: https://docs.litellm.ai/docs/mcp_per_user_auth
16. Zero trust (JWT signer): https://docs.litellm.ai/docs/mcp_zero_trust
17. Permission management: https://docs.litellm.ai/docs/mcp_control
18. Grant access: https://docs.litellm.ai/docs/mcp_grant_access
19. Client allow-list: https://docs.litellm.ai/docs/mcp_client_allowlist
20. Guardrails: https://docs.litellm.ai/docs/mcp_guardrail
21. Cost tracking: https://docs.litellm.ai/docs/mcp_cost
22. Tool search: https://docs.litellm.ai/docs/mcp_tool_search
23. Semantic filter: https://docs.litellm.ai/docs/mcp_semantic_filter
24. Troubleshooting: https://docs.litellm.ai/docs/mcp_troubleshoot
25. Artifacts: https://docs.litellm.ai/docs/mcp_artifacts
26. Auth overview: https://docs.litellm.ai/docs/auth_overview
27. Client setup overview: https://docs.litellm.ai/docs/proxy/client_setup/overview
28. Claude Code setup: https://docs.litellm.ai/docs/proxy/client_setup/claude_code
29. Claude Code MCP tutorial: https://docs.litellm.ai/docs/tutorials/claude_mcp
30. Codex setup: https://docs.litellm.ai/docs/proxy/client_setup/codex_cli
31. Cursor integration: https://docs.litellm.ai/docs/tutorials/cursor_integration
32. Config settings: https://docs.litellm.ai/docs/proxy/config_settings
33. Tool policies: https://docs.litellm.ai/docs/proxy/tool_policies
34. Security best practices: https://docs.litellm.ai/docs/proxy/security_best_practices
35. OWASP LLM Top 10 mapping: https://docs.litellm.ai/docs/proxy/security_owasp_llm_top10
36. Encryption FAQ: https://docs.litellm.ai/docs/proxy/security_encryption_faq
37. AWS KMS: https://docs.litellm.ai/docs/secret_managers/aws_kms
38. Audit logs: https://docs.litellm.ai/docs/proxy/audit_logs
39. Logging specification: https://docs.litellm.ai/docs/proxy/logging_spec
40. OpenTelemetry v2: https://docs.litellm.ai/docs/observability/opentelemetry_v2
41. Enterprise: https://docs.litellm.ai/docs/enterprise
42. Release cycle: https://docs.litellm.ai/docs/proxy/release_cycle
43. Subagents and MCP: https://docs.litellm.ai/docs/proxy/agent_identity/subagents_and_mcp
44. Moyai architecture: https://docs.litellm.ai/docs/self_hosted_coding_agents/moyai/architecture

**LiteLLM blog**

45. March 2026 incident: https://docs.litellm.ai/blog/security-update-march-2026
46. October 2026 incident: https://docs.litellm.ai/blog/security-incident-oct-21-2026
47. October 2026 attack chain: https://docs.litellm.ai/blog/security-incident-oct-21-2026-attack-chain
48. Changes after October 2026: https://docs.litellm.ai/blog/security-changes-after-oct-21-2026
49. MCP stdio command injection: https://docs.litellm.ai/blog/mcp-stdio-command-injection-april-2026
50. Guardrail logging incident: https://docs.litellm.ai/blog/guardrail-logging-secret-exposure-incident
51. MCP listing benchmark: https://docs.litellm.ai/blog/mcp-tools-list-performance
52. October townhall: https://docs.litellm.ai/blog/october-townhall-updates

**LiteLLM repository** (code at tag v1.113.5)

53. Release v1.113.5: https://github.com/BerriAI/litellm/releases/tag/v1.113.5
54. Release v1.65.0-stable: https://github.com/BerriAI/litellm/releases/tag/v1.65.0-stable
55. MCP server code: https://github.com/BerriAI/litellm/tree/v1.113.5/litellm/proxy/mcp_server
56. MCP client code: https://github.com/BerriAI/litellm/blob/v1.113.5/litellm/mcp_client/client.py
57. Access end-to-end test: https://github.com/BerriAI/litellm/blob/v1.113.5/tests/e2e/mcp/test_mcp_key_access_e2e.py
58. Encryption code: https://github.com/BerriAI/litellm/blob/v1.113.5/litellm/proxy/common_utils/encrypt_decrypt_utils.py
59. Constants: https://github.com/BerriAI/litellm/blob/v1.113.5/litellm/constants.py
60. Pull requests #9426, #10634, #10643, #44066: https://github.com/BerriAI/litellm/pulls
61. Issues #21540, #33431, #34534, #37031, #37498, #44093, #48168, #54441: https://github.com/BerriAI/litellm/issues
62. Security advisories: https://github.com/BerriAI/litellm/security/advisories

**Specifications and vulnerability databases**

63. MCP versioning: https://modelcontextprotocol.io/specification/versioning
64. MCP authorization 2026-07-28: https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization
65. MCP authorization security considerations 2026-07-28: https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization/security-considerations
66. MCP security best practices: https://modelcontextprotocol.io/specification/2025-11-25/basic/security_best_practices
67. CISA KEV data: https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
68. NVD, CVE-2026-30623: https://nvd.nist.gov/vuln/detail/CVE-2026-30623
69. OSV query API, package `litellm`: https://api.osv.dev/v1/query
70. CVE-2026-40217 in NVD: https://nvd.nist.gov/vuln/detail/CVE-2026-40217

**Independent sources**

71. Socket, October compromise: https://socket.dev/blog/litellm-compromise
72. ducktape PR #5564: https://github.com/agentydragon/ducktape/pull/5564
73. Jason Walsh, agent sandbox configurations: https://wal.sh/research/agent-sandbox-practical-configs/
74. Endor Labs, 1.107.0 analysis: https://www.endorlabs.com/learn/litellm-1-107-0-compromised-python-startup-hooks-steal-cloud-ai-and-proxy-credentials

**Comparable gateways**

75. Docker MCP Gateway: https://github.com/docker/mcp-gateway and https://docs.docker.com/ai/mcp-catalog-and-toolkit/mcp-gateway/
76. agentgateway: https://github.com/agentgateway/agentgateway, https://agentgateway.dev/docs/standalone/latest/documentation/configuration/security/backend-authn/ and https://agentgateway.dev/docs/standalone/latest/documentation/mcp/mcp-authz/
77. Envoy AI Gateway / Agent Router: https://github.com/envoyproxy/ai-gateway and https://theagentrouter.ai/docs/capabilities/mcp/
78. Kong AI MCP Proxy: https://developer.konghq.com/plugins/ai-mcp-proxy/
79. IBM ContextForge: https://github.com/IBM/mcp-context-forge, https://ibm.github.io/mcp-context-forge/manage/oauth/ and https://ibm.github.io/mcp-context-forge/manage/rbac/
80. Microsoft MCP Gateway: https://github.com/microsoft/mcp-gateway
81. Cloudflare MCP server portals: https://developers.cloudflare.com/cloudflare-one/access-controls/ai-controls/mcp-portals/ and https://developers.cloudflare.com/changelog/post/2026-09-24-mcp-portals-ga/
82. Pomerium MCP: https://www.pomerium.com/docs/capabilities/mcp
83. Tailscale Aperture (from an earlier note): https://tailscale.com/docs/aperture/how-aperture-works and https://tailscale.com/blog/aperture-ga
