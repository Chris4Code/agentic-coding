# 2026-12-19 — run 1 — new-chapter-vendor-neutral-toolchains

Live log, written during the run.

**Chapter:** src/vendor-neutral-toolchains.md (new)

## Triggering request

The user first asked whether a management tool exists that combines the FOSS and commercial agentic-coding tools and SDKs found in the book flexibly, so that teams avoid lock-in and choose tooling per project (privacy, compliance). After a `deep-book-research` pass on that question, the user asked:

> Please write a new chapter and also apply the fixes. Please also create a new small setcion in agentic-coding-harnesses.md for ACP.

## Scope targeted

A new chapter answering the question: the kinds of control plane that exist, the open standards between layers, per-project policy and its enforcement, compliance requirements tied to tool choice, a reference architecture, and remaining lock-in. Glossary entries for new terms; link from `SUMMARY.md`.

## Sources consulted

* `notes/2026-12-19-1-no-chapter-vendor-neutral-agent-control-planes/` (raw and summary)
* `notes/2026-12-17-6-security-orchestration-platforms-deep-research/`
* `notes/2026-12-15-5-security-litellm-mcp-gateway-deep-research/`
* `src/security.md` § Orchestration platforms, § Model gateway or injecting egress proxy?, § The gateway as a target, § Audit Logs; `src/hybrid-setups.md` § Data-classification routing
