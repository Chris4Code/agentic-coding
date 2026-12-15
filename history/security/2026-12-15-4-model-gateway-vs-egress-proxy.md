# 2026-12-15 — run 4 — model-gateway-vs-egress-proxy

Live log, written during the run.

## Triggering request

The user asked whether LiteLLM is used only for model access keys, and a credential-injecting egress proxy only for on-premise and arbitrary cloud services but not for the agent's own model. They then confirmed ("Yes") the offer to add a short section with a diagram to the Security chapter.

## Scope targeted

New subsection on how a model gateway and an injecting egress proxy relate, at the end of § Workspace Containers. Cross-links from `src/local-models.md` § API key hygiene and `src/glossary.md`.

## Sources consulted

No new research. Existing book content and notes only:

* `src/security.md` § Sandbox tools: Eclipse Enclave and comparable tools.
* `src/local-models.md` § LiteLLM + Langfuse, § Security + Key Management.
* `notes/2026-08-29-3-local-models-frontends-proxies-terminals-security/` (LiteLLM virtual keys).
