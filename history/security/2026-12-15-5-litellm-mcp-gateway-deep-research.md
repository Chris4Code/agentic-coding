# 2026-12-15 — run 5 — litellm-mcp-gateway-deep-research

Live log, written during the run.

**Skill:** deep-book-research
**Chapter:** src/security.md

## Triggering request

> Please do a deep-book-research regarding LiteLLM's MCP gateway feature

Follow-up to run 4 of the same day (`2026-12-15-4-model-gateway-vs-egress-proxy`), which left this feature out because the existing notes did not cover it.

## Seed

No source URL and no explicit subtopic list. The subtopics were derived from the questions raised by `src/security.md` § Model gateway or injecting egress proxy? (which credential the sandbox holds, what the component decides on, what it covers, how it is combined with an egress proxy).

## Subtopics targeted

1. MCP gateway architecture and transports
2. Credential handling and OAuth
3. Access control by key, team and tool
4. Guardrails, cost tracking and logging
5. Connecting coding agents
6. Security track record
7. Open-source versus Enterprise features and maturity
8. Combination with sandboxes and egress proxies
9. Comparable MCP gateways

## Prior art consulted

* `notes/2026-08-29-3-local-models-frontends-proxies-terminals-security/` (LiteLLM proxy and virtual keys; no MCP gateway coverage).
* `notes/2026-12-14-1-security-tailscale-agent-identity-deep-research/` (Aperture as an LLM and MCP gateway).
* `notes/2026-12-15-1-security-network-layer-agent-identity-deep-research/` (Pomerium, NetFoundry MCP gateways).
