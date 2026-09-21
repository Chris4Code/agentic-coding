# Summary — Cisco/Splunk September 2026 AI announcements

Pointer back to the full record: [`raw-self-managed-splunk-ai-nvidia--splunk-ai-assistant-agent-launchpad--agent-observability-token-spend--agentic-soc-trusted-autonomy--cisco-splunk-aws-agentic-enterprise.md`](./raw-self-managed-splunk-ai-nvidia--splunk-ai-assistant-agent-launchpad--agent-observability-token-spend--agentic-soc-trusted-autonomy--cisco-splunk-aws-agentic-enterprise.md) in this same folder. **This summary is a navigation aid, not a substitute** — exact figures, quotes, and citation links must be pulled from the raw file, not copied from here.

Sourcing-confidence tags used below: 🟢 primary technical documentation (Splunk/Cisco/NVIDIA docs, GitHub, arXiv), 🟡 independent secondary corroboration (trade press, analysts), 🟠 single-source / PR-only, no independent corroboration found.

## Background 🟢🟡

Splunk (founded 2003, SPL search language, SIEM/observability platform) was acquired by Cisco for ~$28B, completed **2024-03-18** — confirmed by Cisco's own filings/newsroom and multiple independent outlets. The September 2026 announcement is tied to Splunk .conf26 (Denver, 2026-09-15).

## 1. Self-managed Splunk AI, accelerated by NVIDIA 🟢🟡

**Cisco AI POD for Splunk** is a real hardware+software bundle (Cisco UCS + NVIDIA RTX PRO 6000 GPUs + OpenShift/Kubernetes + Splunk Operator), sitting under the pre-existing **Cisco Secure AI Factory with NVIDIA** reference architecture (first announced GTC March 2026, expanded to rack-scale in August 2026 with Vera Rubin NVL72/HGX Rubin NVL8 support — this book already covers the [Rubin NVL72 announcement](../../src/local-models.md) elsewhere). Splunk Observability is described as monitoring the stack down to NVIDIA NIM microservices.

The standout finding: **Cisco Deep Time Series Model (CDTSM)** is a *real, technically documented* open model, not a marketing label — Apache-2.0 GitHub repo, an arXiv technical report (dated Nov 2025, pre-dating this PR), and a HuggingFace card. It's a ~500M-parameter (later ~250M) multiresolution decoder-only transformer derived from TimesFM, trained on 300B+ data points, benchmarked against TimesFM-2.5/Chronos-2/Toto-1.0 for zero-shot, threshold-free anomaly detection/forecasting on observability time series. **Exact benchmark numbers were extracted via an AI-summarization pass over the arXiv/GitHub content and should be hand-verified against the PDF before being quoted precisely in the chapter.**

Splunk also supports self-hosting Google Gemma 4, OpenAI GPT-OSS 20B, and (soon) NVIDIA Nemotron models. The on-premises/sovereignty framing is independently corroborated by an unaffiliated analyst (Bob Laliberte, Liberte Research Group), not just vendor rhetoric.

## 2. Splunk AI Assistant & Agent Launchpad 🟢🟡

The **AI Assistant for SPL** (NL↔SPL translation, search explanation/optimization) predates this announcement; what's new is running it against self-hosted models.

**Agent Launchpad** is a no-code, point-and-click **agent-building** tool inside Splunk (not a marketplace) — RBAC-scoped, with admin-approved MCP tool connections and an audit trail. **Discrepancy worth noting in the chapter**: the Cisco PR says it's "launching later in 2026," but Splunk's own docs show cloud GA on **2026-07-15** — most likely the PR means the on-premises variant specifically, but this isn't stated clearly anywhere in the source material.

Claude Code/Codex/Cursor integration is a **separate mechanism**: **Splunk MCP Server 2.0** gives coding agents OAuth-authenticated, RBAC-scoped, audit-logged access to Splunk data (SPL2 queries, saved searches, alert management, a natural-language data-discovery tool) — this is coding-agent-into-Splunk, not Splunk-agent-into-IDE. Documented guardrails (OAuth by default, RBAC mapped to individual tools, SPL command allowlist, rate limits, `_audit`-index provenance labels) map directly onto this book's existing [Agent Identity](../../src/security.md#agent-identity) material (non-human identity, least-privilege scoping, audit trails distinct from general observability).

## 3. Splunk Agent Observability & "Tokenomics" 🟡🟠

**Agent Observability** (GA at .conf26; available in Observability Cloud, on-prem, and Cisco Cloud Control) monitors AI infrastructure and agent behavior with hallucination/prompt-injection guardrails — functionally the same category as Langfuse/LangSmith/Arize Phoenix, which this book already covers. Deepest primary sourcing found is Splunk's own product/blog pages, not a technical architecture doc.

**"Tokenomics"** = real-time token-spend attribution (team/employee/agent) and forecasting, explicitly covering both Splunk-native and external tools (Claude Code, Codex, Cursor named). A genuine open-source artifact exists — `splunk/token-meter` (MIT, local-first, no telemetry leaves the machine) — but **whether it's the same instrumentation pipeline as the enterprise Tokenomics dashboard is an open, unconfirmed question**, flagged explicitly in the raw file. No public doc describes Tokenomics' actual instrumentation mechanism (proxy vs. SDK vs. log-reading) — treat as 🟠 pending better documentation. Functionally comparable in *goal* to this book's existing [LiteLLM/Langfuse financial-ledger pattern](../../src/sw-factories.md#agentic-business-workflows), but pitched at broader (whole-enterprise) scope.

**Observability-vs-audit-log**: based on documented behavior, Agent Observability reads as observability-grade (debugging/cost-oriented) in this book's sense, while the MCP Server's separate `_audit` trail more closely resembles this book's audit-log category — but **no Splunk/Cisco source draws this distinction explicitly themselves**; it's the research agent's inference from how the two subsystems are separately documented, not a vendor claim. Present it as analysis, not a quote.

Splunk Observability Cloud, Cisco Cloud Control, and Observability Studio are **distinct products**, not overlapping rebrands — though real consolidation is underway (AppDynamics/Splunk merge). An independent analyst (Andy Thurai, Constellation Research) is skeptical the consolidation is fully baked ("might take two years or longer").

## 4. Trusted autonomy for the Agentic SOC 🟢🟡

**Splunk Agentic SOC Workforce**: named roles — Detection Builder Agent, Threat Hunting, Triage Agent, Guided Response Agent, Malware Threat Reversing Agent — sourced to Splunk's own blog. A separately-reported remediation agent "built with Anthropic" requests human approval before acting (sourced to one keynote writeup only, not a primary Splunk/Anthropic publication).

**Exposure Analytics** is in *both* Enterprise Security Essentials and Premier (not a tier differentiator). The real Essentials-vs-Premier split: Premier adds SOAR, UEBA, and an **"AI SOC Analyst"** capability for autonomous *response execution* (with approval gates for some actions) — a genuinely documented, non-marketing distinction. Premier reached FedRAMP Moderate on 2026-06-25.

Trust/guardrail rhetoric from named executives and customers (Jeetu Patel's "agents are like teenagers," Asurion's "trust ladder," Constellation Energy's MTTR improvement with a caution about false-positive floods) is well-corroborated via independent keynote coverage — genuinely useful, including a pointed skeptical take from analyst Zeus Kerravala questioning whether "trust ladder" enforcement is real software policy or just documented process.

**Important framing point for the chapter**: "Agentic SOC" is industry-wide terminology, not a Splunk coinage — VentureBeat's independent RSAC 2026 coverage confirms CrowdStrike, Cisco, and Palo Alto Networks all shipped comparable tooling, with a shared, independently-identified "agent behavioral baseline gap" weakness across vendors. CrowdStrike's own partner list (Accenture, Anthropic, AWS, NVIDIA, OpenAI, Salesforce, ...) notably overlaps several of Cisco's named partners.

## 5. Cisco/Splunk/AWS Agentic Enterprise 🟠

**Weakest-sourced subtopic.** The multi-year Splunk–AWS co-development agreement and the four named implementation partners (Accenture, bitsIO, Wipro, World Wide Technology) are sourced **only to the Cisco PR and its syndications** — no AWS-authored material, no independent analyst depth, no named AWS product/service anywhere. Present this section in the chapter with an explicit "vendor-only, no independent corroboration found" caveat rather than as settled fact.

## What this means for the book (proposal, not a decision)

Suggested structure for `src/special-use-cases/splunk.md`, mirroring this book's existing chapter conventions (evidence-quality paragraphs prefixed `Research Note:`, mermaid diagrams where they clarify a flow):

1. **Intro** — Splunk/Cisco background, framing this as a single vendor's September 2026 announcement, with an explicit note that most of the source material is vendor PR/documentation rather than independently audited.
2. **On-premises/self-hosted AI (AI POD, Secure AI Factory, CDTSM)** — worth a mermaid diagram of the stack (Cisco UCS/NVIDIA GPU → OpenShift/Kubernetes → Splunk Operator → CDTSM/Gemma/GPT-OSS/Nemotron inference). CDTSM is a genuinely interesting, well-documented case study of an enterprise vendor open-sourcing a purpose-built forecasting model — worth naming directly given how well-corroborated it turned out to be.
3. **MCP integration (Agent Launchpad + Splunk MCP Server 2.0)** — this is the strongest, most concrete tie-in to the book's existing [Agentic Coding Harnesses § What is MCP](../../src/agentic-coding-harnesses.md) and [Security § Agent Identity](../../src/security.md#agent-identity) material: a real, named vendor exposing enterprise data to Claude Code/Codex/Cursor over MCP with OAuth+RBAC+audit-trail guardrails. Recommend explicitly cross-referencing rather than re-explaining those chapters' MCP/identity concepts.
4. **Agent Observability & Tokenomics vs. this book's existing cost/observability material** — a comparison table against [LiteLLM/Langfuse](../../src/sw-factories.md#agentic-business-workflows) and against the book's [observability-is-not-an-audit-log](../../src/security.md#observability-is-not-an-audit-log) distinction would fit well here, with the caveat that Splunk/Cisco do not draw that exact line themselves.
5. **Agentic SOC** — frame as a parallel/analogue to this book's [Software Factories](../../src/sw-factories.md) autonomy-levels discussion (Full Human Review vs. dark factory) applied to security operations instead of coding — Essentials-vs-Premier's "visibility-only vs. autonomous-response-with-approval-gates" split maps onto the book's own leverage-point/human-approval-gate vocabulary. Also worth naming that "agentic SOC" is a multi-vendor category (CrowdStrike, Palo Alto Networks), not Splunk-exclusive, to avoid overstating Splunk's uniqueness.
6. **Cisco–AWS partnership** — short section, explicitly flagged as vendor-only/unverified per the Research Note convention.

A comparison-table approach (Splunk's claim → what this book already says about the same concept → sourcing tier) may work better than prose for §3–§5, given how much of this chapter is explicitly about cross-referencing existing book content per the user's request.
