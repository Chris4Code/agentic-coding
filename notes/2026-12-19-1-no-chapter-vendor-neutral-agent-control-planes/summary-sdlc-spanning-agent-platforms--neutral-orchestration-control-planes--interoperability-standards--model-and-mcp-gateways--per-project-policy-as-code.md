# Summary — Vendor-neutral control planes for agentic coding

**Navigation aid only.** The full record is [raw-sdlc-spanning-agent-platforms--neutral-orchestration-control-planes--interoperability-standards--model-and-mcp-gateways--per-project-policy-as-code.md](raw-sdlc-spanning-agent-platforms--neutral-orchestration-control-planes--interoperability-standards--model-and-mcp-gateways--per-project-policy-as-code.md). Take exact figures, quotes, dates, version numbers and citations from the raw file, not from here.

Researched 2026-12-19, web research only; no tool was installed or run. Behaviour statements come from vendor documentation, specifications and announcements.

Legend: 🟢 primary (vendor/spec/repo states it; not independently verified) · 🟡 corroborated secondary · 🟠 single source or snippet only · 🔵 inference

## Answer to the research question

🔵 **No single tool exists** that spans most of the SDLC, lets each project choose its harness, model, tools and sandbox, and runs its control plane on the customer's infrastructure. The market has split into three kinds of "control plane", each covering one part:

1. **SDLC suites with agent marketplaces** (GitLab, GitHub, Atlassian, Harness): broad SDLC coverage, but only a short list of partner agents, which usually call their vendor's cloud model.
2. **Neutral agent orchestrators** (OpenHands, Coder, Tembo, new: LiteLLM Agent Control Plane): many harnesses and any model, mostly self-hostable, but they cover only the coding loop.
3. **Cross-vendor governance consoles and gateways** (JetBrains Air Governance, Claude apps gateway, LiteLLM, agentgateway, Agent Router, Kong, TrueFoundry, Portkey): approved agents, models and MCP servers per group or team, not per project.

The closest option is a **composite reference architecture** (raw file § Synthesis, with a layer diagram): a self-hosted orchestrator, ACP for swapping the harness, a gateway that fails closed per team or project (models and MCP), a sandbox with egress control, and portable files in the repo (AGENTS.md, SKILL.md, MCP lists, devcontainer/OCI).

## Findings by subtopic

### 1. SDLC-spanning agent platforms

- 🟢 **GitLab Duo Agent Platform** (GA 15 Jan 2026) comes closest to "spans the SDLC and is pluggable".
  - External agents (Claude Code, Codex with GitLab-managed credentials; Amazon Q, Gemini with your own credentials; custom agents defined in YAML) run as CI/CD jobs and can be **enabled per project**.
  - **External agents are "Not available on GitLab Duo with self-hosted models"**. GitLab's own agents can use self-hosted models, even with an offline licence.
  - Since 19.3/19.5 (beta), the AI Governance dashboard collects **local** Claude Code, OpenCode, Cursor and Codex sessions through `glab`.
- 🟢 **GitHub Agent HQ**: in practice, two partner agents (Claude, Codex) in public preview on GitHub.com. The policies do not apply to local agents in VS Code.
- 🟢 **Atlassian Jira Automation**, described by Atlassian as "an open control plane for AI coding agents": assigns work to Claude, Grok Build (Cursor), Copilot, Devin, Rovo Dev and others. The openness is at the issue-tracker level, not the execution level. 🟠 Codex status is inconsistent between Atlassian sources.
- 🟡 **Harness** (Cosmos, acquired from Augment Code in Oct 2026): covers the delivery half (CI/CD, security, cost). A self-managed Cosmos was not found.
- 🟢 **JetBrains Air Governance** (formerly JetBrains Central, GA 22 Oct 2026) matches the question most literally: one console for approved agents (Claude Agent, Codex, Gemini CLI, Junie, ACP agents), BYOK providers, company MCP servers and credit limits.
  - Policies apply **per user group, not per project**.
  - No on-premises version was found. It covers development surfaces only.
- 🟢 **Kilo Code**: open-source clients (MIT); the backend is source-available. Kilo itself says BYOC is not full on-premises hosting.
- 🟢/🟠 **Hyperscaler platforms** (Gemini Enterprise Agent Platform, Bedrock AgentCore with Cedar policies, Microsoft Foundry and the Agent Governance Toolkit) are for building enterprise agents, not for hosting coding harnesses per project.
- **Not researched; the raw file makes no claims:** IBM watsonx Orchestrate, Red Hat AI.
- 🟠 The "agent control plane" vendor lists (Traccia, Lyzr, ServiceNow AI Control Tower, Credo AI, …) are secondary or self-promoting. None of them selects coding harnesses.
- The raw file has a comparison table: § 1.3.

### 2. Neutral orchestration control planes

- 🟢 Each product has its own unit of per-project configuration:
  - Coder: a Terraform template.
  - OpenHands: the `.openhands/` directory in the repo, with the agent choice stored per backend.
  - Tembo: a Project, with the "Require a project" admin setting.
  - LiteLLM ACP: an agent definition.
  - The raw file's table in § 2.1 shows where harness, model and MCP are chosen in each.
- 🟢 **Coder's gap:** ACP sub-agents use "the harness's credentials", "don't inherit the chat's MCP servers", and their permission requests are approved automatically. So **Coder's organisation-level model and MCP policy does not bind external harnesses**. No server-side "allowed harnesses per template" setting is documented.
- 🟢 **OpenHands:**
  - Pi and OpenCode are available on local backends only. OpenHands Cloud runs only Claude Code, Codex and Gemini CLI.
  - A subscription login takes priority over an API key. 🔵 That can silently bypass a corporate gateway.
- 🟢 **Tembo:** "harness and model agnostic". BYOK covers many providers. Claude Code can run on a personal subscription through a "copy code / paste" sign-in.
  - 🔵 Whether that flow fits Anthropic's rule against intermediating Claude credentials is an **open question, not a finding of violation**.
- 🟢 **New since 17 Dec:**
  - **LiteLLM Agent Control Plane** (MIT, early; calls OpenCode, Hermes, Claude Managed Agents, Cursor Agents API, Deep Agents).
  - `litellm.agent()` (beta, six harnesses).
  - `kubernetes-sigs/agent-sandbox` (Apache-2.0, a neutral K8s primitive).
  - 🟠 Agor and a few unverified projects.
  - 🔵 LiteLLM's 2026 security record (see the 15 Dec note) makes concentrating everything in it riskier.

### 3. Interoperability standards

- 🟡/🟢 The **Agentic AI Foundation (AAIF, Linux Foundation)** was founded on 9 Dec 2025 with MCP, goose and AGENTS.md. As of 22 Oct 2026 it hosts **10 projects**: A2A, Agent Router (formerly Envoy AI Gateway), agentgateway, AGENTS.md, goose, MCP, Agent Skills, Open Responses, OpenEnv, OpenSandbox. The raw file § 3.1 has the join dates. It has more than 300 members.
- 🟢 **ACP is not an AAIF project.** Zed and JetBrains govern it jointly under an interim model, with the stated aim of moving it to an independent foundation.
  - The registry snapshot of 19 Dec 2026 has **46 entries (45 distinct agents)**, including Claude Agent, Codex, Copilot, Cursor, Devin, Gemini CLI, GitLab Duo, Junie, Kiro CLI and OpenCode.
  - The remote transport is still "a work in progress".
- 🟢 **MCP**: current revision 2026-07-28 (the book already has it right). The official MCP Registry is still a preview.
- 🟢 **AGENTS.md**: more than 60k projects. **Claude Code reads AGENTS.md natively from v2.1.277** if no CLAUDE.md exists; when both exist, it reads CLAUDE.md by default.
- 🟢 **Agent Skills (SKILL.md)**: became an AAIF project on 22 Oct 2026. Anthropic says ">70 platforms" (vendor self-report); a secondary source says "16+". Claude Code's extra frontmatter fields do not work in other tools.
- 🟢 **Agent Plugins (`plugin.json`)**: steered by Amazon, Cursor, Microsoft, OpenAI and Vercel, **without Anthropic**. Claude Code keeps `.claude-plugin/plugin.json`, so plugins are the least converged layer.
- 🟢 **Open Responses**: a multi-provider model API under AAIF. Anthropic and Google are not listed as implementers, so a translating gateway is still needed.
- 🟢 **OTel GenAI semconv**: still **Development** status. It moved to its own repo; v0.1.0 was released on 21 Nov 2026.
- 🟢/🟠 **Dev Container spec**: Coder supports it. Whether Copilot cloud agent, Codex Cloud or Ona read it was **not verified**.
- The raw file § 3.2 has a table: steward × maturity × adoption × which lock-in it removes and which it does not.

### 4. Model and MCP gateways (brief update)

- 🟢 **LiteLLM tag routing** can send confidential teams or projects to local deployments. Team-based tag routing is Enterprise-only.
  - **`allow_fail_open`** makes a tag ban "advisory", so a confidential request can fall through to a default cloud deployment.
  - 🔵 Per-project routing must fail closed.
- 🟢 **Claude apps gateway**, built into the `claude` binary: maps IdP groups to model allow-lists, managed settings and upstreams. Example: EU-region Bedrock for one group. It works for one vendor only.
- 🟡 **Portkey**: gateway open-sourced in March 2026, then acquired by Palo Alto Networks (completed 29 May 2026).
- 🟢 **Kong**: Agent Gateway for A2A traffic. 🟠 The licence split and version numbers are inconsistent between sources.
- 🟢/🟠 **TrueFoundry**: claims VPC, on-premises and air-gapped operation with data residency (vendor claims).
- 🔵 A gateway does not keep code in the EU if the harness or control plane sends session content elsewhere. It also cannot see the harness choice, git or package registries.

### 5. Per-project policy-as-code

- 🟢 Mechanisms exist at every layer: templates, devcontainers, Tembo Projects, `.openhands/`, GitLab external-agent YAML, model and agent allow-lists, MCP allow-lists, and tool-call authorisation (AgentCore Cedar, default-deny; Microsoft Agent Governance Toolkit with YAML/Rego/Cedar). The raw file § 5.1 has the table.
- 🟢 **No shared policy schema across harnesses.** Codex uses `requirements.toml`; Claude Code uses `managed-settings.json` (also deliverable through the Claude apps gateway). 🟠 Codex reportedly continues without managed requirements if the policy fetch fails (fail-open; snippet only).
- 🟢 **Agent Control as Code (ACaC)** (arXiv:2612.03493, Dec 2026) proposes one declaration compiled to Cedar and other enforcement planes. It is a research stage only.
- 🟡 **EU AI Act Digital Omnibus**: new high-risk dates are **2 Dec 2027 (Annex III)** and **2 Aug 2028 (Annex I)**. GPAI obligations are unchanged. Article 4 AI literacy was softened. 🟠 The regulation number and the entry-into-force date are single-source; the Official Journal was not checked.
- 🟢 **NIST CAISI AI Agent Standards Initiative** (17 Feb 2026): no deliverables found yet.
- 🔵 Documented full offline operation: Coder (air-gapped) and GitLab (offline licence, own agents only). Tembo and OpenHands make air-gap claims without guides.

### 6. Remaining gaps and lock-in points

- 🔵 The **orchestrator itself** is a lock-in point: projects, policies and audit history are not portable between orchestrators.
- 🟢/🔵 **Harness policy formats** differ. ACP sub-agents bypass the orchestrator's policies.
- 🟢 **Rules files are converging only partly**: AGENTS.md is close to universal, but precedence and rules directories differ.
- 🟢 **Plugins have split** into two camps.
- 🟢 **Subscription asymmetry**:
  - Anthropic allows a hosted platform to run only the **unmodified Claude Code binary** with the user's own subscription. Third-party harnesses on a Claude subscription are not allowed.
  - OpenAI's "Sign in with ChatGPT" covers participating third-party apps and supported open-source tools.
  - 🟠 A reported Anthropic relaxation from June 2026 is **not confirmed** by a primary source.
- 🔵 Proprietary cloud-agent features and memory stores.
- 🟢 Audit and eval data are not portable while the OTel GenAI semconv is unstable.
- 🟢 Remote ACP is unfinished.
- 🔵 **Governance asymmetry**: the most important seam for swapping harnesses (ACP) has the least neutral governance.
- 🟠 Published lock-in analyses are secondary (Meticulous Research, DataRobot). No independent analyst report on coding-agent lock-in was found.

## Contradictions and named-entity corrections

- An arXiv paper (2609.00006) dates the goose donation to April 2026; the LF and AAIF primary sources say 9 Dec 2025. **The paper is wrong.** The book's goose sentence is correct.
- Agent Router rename date: 9 Sep 2026 per AAIF, 10 Sep per Tetrate and TrueFoundry.
- Envoy AI Gateway is now **Agent Router** (also noted in the 15 Dec note). JetBrains Central is now **JetBrains Air Governance**. Google Vertex AI/Agentspace is now the **Gemini Enterprise Agent Platform** / Gemini Enterprise.
- Codex availability in Atlassian (marketing vs. community FAQ), Kong version numbers, and the Codex managed-policy precedence order are inconsistent between sources.
- The Agent Skills adoption count ranges from "16+" to ">70" depending on the source.
- Coder's docs still link the Claude ACP adapter under `zed-industries/`; it has moved to `agentclientprotocol/claude-agent-acp`.
- **Independent corroboration:** Atlassian's Jira agents page and the ACP registry both list "Grok Build", which supports the Cursor → Grok Build rename that the book currently attributes to press reports.

## What this means for the book (suggestion, to be confirmed)

The raw file § Corrections lists the affected book lines with quotes. Proposals:

1. **Corrections in `src/security.md` § Orchestration platforms:**
   - OpenHands: Pi and OpenCode run on local backends only; a subscription login takes priority over an API key.
   - Coder: ACP sub-agents bypass the model and MCP policy.
   - The "Several agent products side by side" rule: add JetBrains Air and GitLab.
   - The Research Note on the Grok Build rename can cite Atlassian and the ACP registry.
2. **`src/security.md` § Audit Logs:** state the OTel GenAI semconv Development status and v0.1.0; add the Digital Omnibus dates next to the Article 12 sentence (with a `Research Note:` because the Official Journal was not checked).
3. **`src/agentic-coding-harnesses.md`, ACP paragraph:** add its governance (Zed + JetBrains, not AAIF), the registry and its use by orchestrators. A short subsection on the AAIF standards family (AGENTS.md, Agent Skills, Open Responses), with Agent Plugins as the non-AAIF counterpart, and Claude Code reading AGENTS.md.
4. **New content on vendor neutrality.** Options:
   - (a) a new chapter, e.g. "Vendor-Neutral Toolchains", built around the three kinds of control plane, the standards table, the reference architecture diagram (a natural mermaid candidate), and the remaining lock-in points; or
   - (b) a section in `src/hybrid-setups.md` (which already covers data-classification routing and governance), plus the fail-closed routing warning.
   - Option (a) fits the question's breadth better; (b) is less work.
5. **Glossary candidates:** Agentic AI Foundation, Agent Client Protocol (if not already present), Agent Skills, Agent Plugins, Open Responses, policy-as-code / fail-closed routing.

When used, these points need a `Research Note:`:

- the Tembo credential-flow question;
- the Anthropic June 2026 relaxation (unconfirmed);
- Microsoft Foundry and Agent 365, Harness self-hosting and Kong licensing (snippets only);
- dev container support in cloud agents (not verified);
- the composite architecture, which no source documents as a whole.
