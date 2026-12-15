# Agent Identity with Tailscale

[Security § Network-layer agent identity](../security.md#network-layer-agent-identity) explains how a network layer can decide which services an agent may reach, independently of the tokens the agent holds. This chapter applies that idea with one product. **Tailscale** is a mesh VPN based on WireGuard with a hosted control plane. Its private network, the **tailnet**, connects laptops, servers, CI runners and sandboxes under one access policy.

Tailscale is a realistic option for small teams and small to mid-size companies, because it needs no network hardware, no Kubernetes cluster and no identity infrastructure of its own. It covers one half of the problem: it identifies *the agent* and limits *what that agent can reach*. It does not identify the human the agent works for, and it does not control what the agent does at GitHub or in a cloud account. The token-based measures from [Integrating agent identity in a small company](../security.md#integrating-agent-identity-in-a-small-company) remain necessary.

## One tag per agent

A device in a tailnet belongs either to a user or to one or more **tags**. Tailscale describes [tags](https://tailscale.com/kb/1068/tags) as "essentially service accounts, but with more flexibility". They are its form of [non-human identity](../security.md#agent-identity).

Two rules follow for agents:

* **Use one tag per agent role**, for example `tag:agent-pr-review` and `tag:agent-deploy`. A single `tag:agent` for everything would be a shared service account again.
* **Restrict who may assign the tag.** The `tagOwners` section of the policy file controls this. It determines who can create a node with that agent's permissions.

Tagging a device *removes* its user identity. This has consequences for delegation, described in [Limits](#limits).

## Joining without a stored secret

An agent's node must join the tailnet without an interactive login. Three methods are available:

| Method | Stored secret | Suitable for |
|---|---|---|
| **Workload identity federation** | None | CI jobs and cloud workloads whose platform issues OIDC tokens |
| **OAuth client** that creates auth keys | Client secret, which never expires | An orchestrator that starts sandboxes on your own server |
| **Auth key** created by hand | The key, valid for up to 90 days | Experiments |

[Workload identity federation](https://tailscale.com/docs/features/workload-identity-federation) has been [generally available](https://tailscale.com/blog/workload-identity-ga) on all plans since February 2026. It accepts OIDC tokens from GitHub Actions, AWS, Google Cloud, Azure and any other issuer that is publicly accessible. An agent in GitHub Actions therefore joins with the same kind of token that the [Security chapter](../security.md#identity-provisioning-and-standards) recommends for cloud access:

```yaml
permissions:
  id-token: write   # lets the job request an OIDC token from GitHub

steps:
  - name: Join the tailnet
    uses: tailscale/github-action@v4
    with:
      oauth-client-id: ${{ secrets.TS_OAUTH_CLIENT_ID }}
      audience: ${{ secrets.TS_AUDIENCE }}
      tags: tag:agent-pr-review
```

The two values are identifiers, not credentials. Tailscale checks the token's issuer and subject against a *federated identity* that you configure once, and that identity also fixes the permitted tags. Restrict the subject to the repository and branch that may run the agent. The [GitHub Action](https://tailscale.com/kb/1276/tailscale-github-action) creates an ephemeral node and logs it out when the workflow ends.

Outside GitHub Actions, the Tailscale client accepts the token directly:

```bash
tailscale up --client-id="${CLIENT_ID}" --id-token="${IDENTITY_TOKEN}" \
  --advertise-tags=tag:agent-pr-review
```

Sandboxes on your own server often have no OIDC issuer that Tailscale can reach. In that case, let the orchestrator hold an [OAuth client](https://tailscale.com/kb/1215/oauth-clients) and create one **single-use, ephemeral, tagged** key per sandbox. The client secret stays with the orchestrator and never enters a sandbox.

## Limiting what each agent can reach

Access rules are written as [grants](https://tailscale.com/kb/1324/grants) in one policy file. Once you replace the initial allow-all rule, everything that no grant permits is blocked. The following example lets the review agent reach one internal API and nothing else:

```json
{
  "groups": { "group:platform": ["alice@example.com"] },
  "tagOwners": {
    "tag:agent-pr-review": ["group:platform"],
    "tag:internal-api":    ["group:platform"],
    "tag:prod-db":         ["group:platform"]
  },
  "grants": [
    {
      "src": ["tag:agent-pr-review"],
      "dst": ["tag:internal-api"],
      "ip":  ["tcp:443"],
      "app": { "example.com/cap/internal-api": [{ "actions": ["read"] }] }
    }
  ],
  "tests": [
    {
      "src":    "tag:agent-pr-review",
      "accept": ["tag:internal-api:443"],
      "deny":   ["tag:prod-db:5432"]
    }
  ]
}
```

* **`ip`** sets the reachable protocol and port.
* **`app`** carries [application permissions](#letting-internal-services-recognize-the-agent) for the target service.
* **`tests`** works like a unit test for the policy. Tailscale [rejects a policy change](https://tailscale.com/kb/1337/policy-syntax) that breaks a test, which is useful if agents or scripts may propose changes to the file.

Instead of a tag, a grant can also point at a [Tailscale Service](https://tailscale.com/kb/1552/tailscale-services), a stable name such as `svc:internal-api`. The rule then stays valid when the service moves to another machine.

Agents cannot reach back into developer machines over [Tailscale SSH](https://tailscale.com/kb/1193/tailscale-ssh), because a tagged node can never open a Tailscale SSH session to a user-owned device. A regular SSH server on such a machine is governed by the grants like any other service. In the other direction, *check mode* can force developers to re-authenticate before they open a session in an agent's sandbox.

Research Note: the policy above is an illustrative example assembled from the documented syntax. It has not been tested against a live tailnet.

## Letting internal services recognize the agent

A service inside the tailnet can ask its local Tailscale client who is calling (*WhoIs*). The answer contains the node, its user or tags, and the permissions from the `app` field of the matching grant. Because it comes from the control plane and not from the request, the caller cannot forge it.

This allows the check recommended in the [Security chapter](../security.md#rules-for-agent-workloads): the service accepts a request only if the token is valid **and** the connection comes from the expected tag.

```mermaid
sequenceDiagram
    participant A as Agent node<br/>tag:agent-pr-review
    participant S as Internal service
    participant T as Local Tailscale client<br/>(on the service's host)
    A->>S: request + token (agent acts for Alice)
    Note over A,S: the connection exists only if a grant allows it
    S->>T: WhoIs(caller address)
    T->>S: tag:agent-pr-review, actions: read
    S->>S: tag expected? token valid? action permitted by both?
    S->>A: result, logged with agent and human
```

The permissions in the `app` field are called [app capabilities](https://tailscale.com/kb/1537/grants-app-capabilities). Tailscale only transports them; the service has to enforce them. In the terms of [Role Management and Access Control](../security.md#role-management-and-access-control), the policy file supplies the decision and the service is the enforcement point. A Tailscale engineer [uses this for MCP servers](https://tailscale.com/blog/model-for-mcp-connectivity-lee-briggs): the grant lists the tools a caller may use, and the server offers only those. Standard software such as PostgreSQL does not read app capabilities. For it, Tailscale controls only whether a connection is possible.

**A common mistake:** [`tailscale serve`](https://tailscale.com/kb/1312/serve) adds headers such as `Tailscale-User-Login` to requests that it forwards to a web application. These headers "are not populated for traffic originating from tagged devices". An application that relies on them does not recognize an agent. Use WhoIs, or start Serve with `--accept-app-caps`, which also forwards the granted app capabilities of tagged callers.

## Where to run the Tailscale client

Run the client **outside** the sandbox, with one client per sandbox. An agent that can read the node key holds the network identity itself, and traffic in the encrypted tunnel bypasses the sandbox's egress proxy. The [Security chapter](../security.md#when-the-extra-layer-is-worth-it) explains the reasons and alternatives.

In GitHub Actions this separation does not exist: the agent and the Tailscale client run on the same runner. There, the short life of the node and a narrow grant are the main protection.

## Aperture: keeping provider keys away from agents

[Aperture](https://tailscale.com/docs/aperture/how-aperture-works) is Tailscale's AI gateway, [generally available](https://tailscale.com/blog/aperture-ga) since August 2026. It holds the API keys of the LLM providers and the credentials of connected MCP and HTTP services. Agents call the gateway without a key, and Aperture identifies them by their tailnet identity. For a tagged node, the caller name is built from its tags.

This gives LLM and MCP traffic the [credentials-outside-the-sandbox](../security.md#sandbox-tools-eclipse-enclave-and-comparable-tools) property without a separate proxy. It also provides quotas per user, agent or run, and hooks that can remove [personal data](../security.md#privacy-gateways) before a request leaves the company. The drawback is concentration: all provider keys are held in one place.

If your sandbox platform already injects credentials, Aperture mainly adds usage attribution and quotas.

## Privileged Access Management

[Tailscale PAM](https://tailscale.com/blog/tailscale-pam-beta) grants time-limited access after an approval in Slack and records sessions. It is a possible tool for the [just-in-time elevation](../security.md#role-management-and-access-control) described in the Security chapter.

Research Note: PAM has been in beta with a waitlist since August 2026. The announcement does not mention AI agents, so using it for agents is untested.

## Default settings to change

Four defaults work against the rule "one identity per agent, scoped narrowly, expiring soon":

* **Tagged nodes do not expire.** Key expiry is switched off when a device is tagged at its first login. Use ephemeral nodes for agents, or switch expiry on again for long-running agent hosts.
* **An expired auth key does not remove nodes.** [Devices that joined with it](https://tailscale.com/kb/1085/auth-keys) stay connected. To cut off an agent, delete its node.
* **Ephemeral nodes are removed with a delay** of [30 to 60 minutes](https://tailscale.com/kb/1111/ephemeral-nodes) after their last activity. Run `tailscale logout` at the end of a job, or start the client with `--state=mem:`, to remove the node immediately.
* **OAuth client secrets never expire.** They stay valid even after their creator leaves the company. Prefer workload identity federation, and rotate the secrets you cannot avoid.

## Limits

* **No link to the human.** A node has a user *or* a tag. An agent on a developer's laptop acts with that developer's full network access; an agent on a tagged node has no connection to a person. The human must be named in an application token, such as a GitHub App user token. Tailscale's own OIDC server [tsidp](https://tailscale.com/docs/features/tsidp) offers token exchange, but is labelled experimental.
* **No control over public services.** GitHub, AWS and other SaaS products see only the token the agent presents. [App connectors](https://tailscale.com/kb/1281/app-connectors) can route such traffic through a fixed IP address, but add no identity. Aperture is the exception for the services connected to it.
* **Trust in the hosted control plane.** Tailscale's servers distribute the public keys and could in principle add a node. [Tailnet Lock](https://tailscale.com/kb/1226/tailnet-lock) prevents this by requiring a signature from your own nodes. It cannot be combined with device approval, and auth keys for unattended nodes must be signed in advance.

Research Note: the Tailnet Lock documentation lists only the Personal and Enterprise plans and does not mention OAuth clients or workload identity federation. Whether it works with the enrollment methods recommended above could not be confirmed. The same applies to tagged nodes requesting tokens from tsidp.

## Pricing

As of December 2026, the [list prices](https://tailscale.com/pricing) are:

| Plan | Price per user and month | Ephemeral minutes per month |
|---|---|---|
| **Personal** | Free, up to 6 users | 1,000 |
| **Standard** | $8 | 1,000 |
| **Premium** | $18 | 10,000 |
| **Enterprise** | Custom | Custom |

Agents on tagged nodes do not occupy a user seat. The pricing page lists 50 tagged devices as included and $1 per month for each additional one. An ephemeral node uses the minute allowance instead, and counts as a normal tagged device once it is connected for more than four hours. 1,000 minutes correspond to about 100 agent runs of ten minutes. Tailscale states that it does not currently enforce these limits. Aperture and PAM are separate extensions without a published price.

## Headscale: the self-hosted alternative

[Headscale](https://headscale.net/stable/about/features/) is an independent open-source control server that works with the normal Tailscale clients. It removes the dependency on Tailscale's control plane and the price per user. Tags, grants, ephemeral nodes and Tailscale SSH are available.

The main disadvantage for agents is enrollment. Workload identity federation and OAuth clients are not documented, so nodes join with pre-authentication keys that you have to protect and rotate. App capabilities are documented only for some built-in functions, and Tailscale Services, Aperture and PAM are not part of it. If enrollment without a stored secret matters *and* the control plane must be self-hosted, compare OpenZiti in [Security § On-premise solutions](../security.md#on-premise-solutions).

## Recommended starting point

1. Define one tag per agent role and replace the allow-all rule with grants.
2. Add `tests` that assert which systems agents must *not* reach, for example production databases.
3. Let CI agents join through workload identity federation, as ephemeral nodes.
4. Start one sandbox per agent, with the Tailscale client outside it.
5. Keep using GitHub Apps and short-lived cloud credentials for everything outside the tailnet.
6. In your own services, check the caller's tag in addition to the token.
