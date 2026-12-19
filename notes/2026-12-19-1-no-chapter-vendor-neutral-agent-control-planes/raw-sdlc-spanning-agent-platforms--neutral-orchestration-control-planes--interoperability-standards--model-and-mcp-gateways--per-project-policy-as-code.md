# Vendor-neutral control planes for agentic coding — raw research (2026-12-19)

- **Date:** 2026-12-19
- **Research question:** Is there a management tool (control plane) that combines most of the FOSS and commercial agentic-coding tools and SDKs flexibly, so that teams avoid vendor lock-in and can choose their tooling per project according to requirements (privacy, data residency, compliance such as EU AI Act/GDPR/air-gap)? If not, which combination of neutral layers and open standards gets closest, and what gaps remain?
- **Method:** Web research only (web search, page fetches, GitHub API, raw doc `.md` endpoints, the ACP registry JSON). **No tool was installed or run.** Behaviour statements are taken from vendor documentation, specifications and announcements, not from tests.
- **Prior art read first:** `src/security.md` § Orchestration platforms, § Model gateway or injecting egress proxy?, § Audit Logs; `notes/2026-12-17-6-security-orchestration-platforms-deep-research/`; `notes/2026-12-15-5-security-litellm-mcp-gateway-deep-research/`; grep over `src/agentic-coding-harnesses.md`, `src/quality.md`, `src/hybrid-setups.md`, `src/sw-factories.md`. This note extends those; it does not repeat the platform-by-platform isolation/egress analysis already in `src/security.md`.

**Legend**

- 🟢 primary — the vendor, specification, standards body or repository states it (not independently verified).
- 🟡 corroborated — two or more independent secondary sources agree.
- 🟠 single secondary source or search snippet only.
- 🔵 my own inference or synthesis.

---

## 1. SDLC-spanning agent platforms

### 1.1 What "spanning the SDLC" and "pluggable" mean here

🔵 To answer the question, a candidate must do two things at once:

1. **Span** most phases: requirements/spec → code → review → test → CI/CD → deploy → operate/incident.
2. **Accept third-party parts per project**: other vendors' harnesses (Claude Code, Codex, Gemini CLI, OpenCode, …), other model providers including self-hosted models, other MCP tools, other sandboxes.

Most products do one of the two. Products that span the SDLC are the large DevOps suites (GitLab, GitHub, Atlassian, Harness), and they own the repository, the issue tracker or the pipeline. Products that are neutral about agents and models (OpenHands, Coder, Tembo, JetBrains Air Governance) cover the "code and review" part well and reach the rest only through triggers (issues, webhooks, alerts) and through MCP.

### 1.2 Candidates

#### GitLab Duo Agent Platform — closest to "SDLC-spanning and pluggable"

- 🟢 GitLab announced general availability of the Duo Agent Platform on 15 January 2026 ([press release](https://about.gitlab.com/press/releases/2026-01-15-gitlab-announces-duo-agent-platform-general-availability/)); the self-hosted docs list the Agent Platform as "Generally available" from GitLab 18.8 ([Duo Self-Hosted docs](https://docs.gitlab.com/administration/gitlab_duo_self_hosted/)).
- 🟢 **External agents.** "An external agent is any agent, such as Claude Code, Codex, or Cursor, that connects to GitLab." They are enabled in the AI Catalog, run **in CI/CD pipelines**, and are triggered by mentions in issues, epics and merge requests, or by trigger events (merge request ready/created/approved/conflict, work item created, work item status changed — added in 18.x–19.4) ([External agents docs](https://docs.gitlab.com/user/duo_agent_platform/agents/external/)).
  - GitLab-tested integrations: Claude Code, OpenAI Codex, Amazon Q, Gemini. Claude Code and Codex agents use **GitLab-managed credentials** through GitLab's AI Gateway; "GitLab-managed credentials are available for only Anthropic Claude and OpenAI Codex." Amazon Q and "Develop with Gemini" need your own credentials; Amazon Q is GitLab.com only.
  - **Custom external agents** are defined in YAML (`image:`, `commands:`, `variables:`, `injectGatewayToken:`, and since 19.2 `id_tokens:` for OIDC to a secrets manager). On Self-Managed this needs the `ai_catalog_create_third_party_flows` feature flag.
  - Enabling per **project** by a maintainer was introduced in 18.10 (flag removed in 18.11) — i.e. agent choice is a per-project setting.
  - **Model information box on the same page: "Not available on GitLab Duo with self-hosted models."** So the external agents (Claude Code, Codex) cannot be pointed at GitLab's self-hosted model path; they call the third-party provider.
  - GitLab itself lists the risks: GitLab's prompt-injection scanning "is not available for external agents"; external agents "do not have the same level of network isolation and security restrictions" as native agents.
- 🟢 **Self-hosted models for GitLab's own agents.** "GitLab Duo Agent Platform Self-Hosted" uses on-premises or private-cloud models (vLLM, Bedrock, Azure OpenAI, …) through a self-hosted AI Gateway; with an **offline licence**, the instance does not connect to GitLab's cloud components, and GitLab-managed models are not available. A hybrid mode chooses per **feature** between the self-hosted gateway and GitLab's gateway ([Duo Self-Hosted docs](https://docs.gitlab.com/administration/gitlab_duo_self_hosted/)).
- 🟢 **Governance of agents GitLab does not run.** Since GitLab 19.3/19.5 (beta, "Limited availability"), the AI Governance dashboard can show sessions of **Claude Code, OpenCode, Cursor and Codex running on a developer's computer**: the `glab` CLI reads each agent's local transcript and sends it to the GitLab project that matches the Git remote ([Connect external agents to the AI Governance dashboard](https://docs.gitlab.com/user/ai-governance/externally-connected-agents/)). 🔵 This is the first documented case found of a DevOps platform ingesting *local* sessions of competitor harnesses into a central audit view.
- SDLC coverage 🔵: planning (work items), code, review (MR triggers), CI/CD (agents run as pipeline jobs), security (GitLab's own security scanning around the MR). Deploy/operate are GitLab's own features, not agent-specific.
- Licence 🔵 (general knowledge, not re-checked this pass): GitLab is open-core; Duo features are in the paid tiers (the docs mark external agents Premium/Ultimate).

#### GitHub Agent HQ / Copilot cloud agent

- 🟢 Third-party coding agents are "currently in public preview". Partner agents: **Claude** (installs the `anthropic code agent` GitHub App) and **Codex** (`openai code agent`). They are enabled by user, organisation or enterprise policy ("Agents" section of AI controls); "These policies do not apply to **local** agents in Visual Studio Code." Sessions consume Actions minutes and AI credits; generated code is scanned with CodeQL, secret scanning and the Advisory Database ([Third-party coding agents](https://docs.github.com/en/copilot/concepts/agent-capabilities/about-agents/about-third-party-coding-agents)).
- 🟡 Agent HQ was announced at GitHub Universe in October 2025 as "Any agent, any way you work" ([GitHub blog](https://github.blog/news-insights/product-news/welcome-home-agents/)); Claude and Codex became assignable in February 2026 ([GitHub blog](https://github.blog/2026-02-04-pick-your-agent-use-claude-and-codex-on-agent-hq/)). Jules and Devin were named among planned partners in 2025 coverage 🟠, but the current docs list only Claude and Codex.
- 🔵 So the "any agent" claim is in practice **two partner agents, in preview, on GitHub-hosted runners**, with no self-hosted model path for those agents. The control plane is GitHub.com (the agent is not on GitHub Enterprise Server, per `src/security.md`).
- 🟢 Side note: GitHub now recommends a `managed-settings.json` file for enterprise MCP allow-lists; the private-registry enforcement mode is in public preview and "not the recommended method" ([MCP private registry enforcement](https://docs.github.com/en/enterprise-cloud@latest/copilot/reference/enterprise-administrators/mcp-private-registry-enforcement)).

#### Atlassian (Jira, Rovo Dev)

- 🟢 Atlassian describes Jira Automation as "an open control plane for AI coding agents" (29 July 2026). GitHub Copilot, Cursor and Claude are available as native automation action steps; triggers are Jira events or schedules; each step takes a system prompt; every invocation is logged in Jira's audit trail; available "to all Jira customers on a paid plan with Rovo enabled" ([Atlassian blog](https://www.atlassian.com/blog/development/scale-agent-impact-with-jira-automation)).
- 🟢 The Jira agents page (current) lists Claude, **"Grok Build (Cursor)"**, GitHub Copilot, Devin, the Jira Coding Agent (Rovo Dev), BearQ (testing), Replit and Lovable as assignable agents ([Jira agents](https://www.atlassian.com/software/jira/agents)). 🔵 This independently corroborates the book's statement that Cursor was renamed Grok Build.
- 🟠 Claude Agent for Jira is built on Anthropic's Claude Managed Agents, billed by Anthropic against the customer's API token ([Atlassian blog](https://www.atlassian.com/blog/company-news/claude-agent-for-jira)). Codex status is inconsistent between marketing ("assign … Codex") and a community FAQ ("coming soon") 🟠.
- 🔵 Rovo Dev itself is Atlassian's own harness with a model selector (Claude, GPT); the openness is at the **issue tracker** level (Jira assigns to other vendors' cloud agents), not at the execution level. Hosting of the agent integrations (Cloud vs Data Center) is not stated; linked docs are Jira Cloud docs.

#### Harness (Cosmos, Software Delivery Agent)

- 🟢 Harness acquired Cosmos from Augment Code in October 2026 ([press release](https://www.harness.io/press-and-news/harness-acquires-augment-code)); the book already notes this. 🟡 Harness positions Cosmos as a "software factory" agent fleet triggered by PRs, alerts and webhooks, linked to Harness's delivery, security-testing and cost agents and its Software Delivery Knowledge Graph via MCP ([Harness blog](https://www.harness.io/blog/harness-acquires-augment-code-cosmos), [The New Stack](https://thenewstack.io/harness-augment-cosmos-acquisition/)).
- 🟠 Harness says teams can use other AI coding tools instead of Cosmos and still use the Harness agents (DevOps.com). 🔵 That makes Harness SDLC-spanning on the *delivery* half (CI/CD, security, cost), but not a host for third-party harnesses.
- Self-managed hosting for Cosmos: **not found**. The book already notes the self-hosted Cosmos variant runs tools directly on the host.

#### JetBrains Air and Air Governance (formerly JetBrains Central) — the cross-vendor *management console*

- 🟢 **Air Governance became generally available on 22 October 2026**, "Formerly known as JetBrains Central", described as "the organization layer of JetBrains Air". It "works with Claude Agent, Codex, Gemini CLI, Junie, and other ACP-compatible agents, across … IDEs, the CLI, web browsers, and mobile" ([JetBrains blog, 22 Oct 2026](https://blog.jetbrains.com/blog/2026/10/22/air-governance-manage-ai-agents-access-and-spend-throughout-your-organization/)). In the console, admins can:
  - set AI credit limits per user, team and service account;
  - manage providers and **centralised BYOK** (JetBrains AI, OpenAI, Anthropic, Amazon Bedrock, Google Vertex AI);
  - "Define which AI agents are approved for use throughout the organization";
  - configure company-level MCP servers;
  - "Create AI policies that combine approved providers, models, agents, and credit limits for different groups of users";
  - see costs by user, agent, model/provider and AI-outcome metrics.
- 🟢 Roadmap items in the same post: MCP server propagation to third-party CLIs; GitHub Copilot support via "Air Gateway"; connections to cloud agents; managing skills across teams. Price: part of the Business plan, USD 20 per developer per month, plus separately purchased AI credits.
- 🟢 JetBrains reports its own AI spend "grew roughly tenfold in the first half of 2026" and the tool now manages usage of "roughly 2,300 people at JetBrains" (vendor self-report).
- 🟡 JetBrains Central was announced on 24 March 2026 as an "open system for agentic software development" with Google Cloud, Anthropic and OpenAI named as launch partners ([JetBrains blog](https://blog.jetbrains.com/blog/2026/03/24/introducing-jetbrains-central-an-open-system-for-agentic-software-development/), [InfoWorld](https://www.infoworld.com/article/4149535/new-jetbrains-platform-manages-ai-coding-agents.html)). Air (the ADE) launched as public preview in March 2026 and Air in IDEs as EAP in October 2026 🟠 ([JetBrains Air blog](https://blog.jetbrains.com/air/2026/03/12/air-launches-as-public-preview/), [Air in IDEs EAP](https://blog.jetbrains.com/ai/2026/10/air-in-ides-eap/)).
- **Policy granularity:** "for different groups of users" — group-based, not per-repository/per-project. 🔵
- **Self-hosting:** not stated in the GA post; the console is JetBrains' organisation console. An on-premises variant was **not found** in this pass. 🔵 For air-gapped projects this is therefore not yet the answer.
- SDLC coverage 🔵: development surfaces (IDE, CLI, web, mobile) and cloud runs; not CI/CD, deploy or operate.

#### Kilo Code

- 🟢 Kilo's own "open" page: the VS Code extension, JetBrains plugin and CLI are MIT-licensed; the Gateway and Cloud backend are source-available, with security and abuse-protection code excluded ([kilo.ai/open](https://kilo.ai/open)). Enterprise offers SSO/SCIM, RBAC, audit, routing through approved providers, EU data residency, custom gateways and BYOC cloud-agent execution; Kilo states BYOC and local inference are **not** full on-premises hosting ([kilo.ai/enterprise](https://kilo.ai/enterprise)) 🟢 (vendor marketing).
- 🔵 Kilo is model-neutral but harness-specific (its own agent).

#### Hyperscaler agent platforms (general-purpose, not coding-specific)

- **Google:** 🟡 Vertex AI was succeeded by the **Gemini Enterprise Agent Platform** (announced 22 April 2026 at Cloud Next); Agentspace was folded into Gemini Enterprise ([Google Cloud blog](https://cloud.google.com/blog/products/ai-machine-learning/introducing-gemini-enterprise-agent-platform), [The Register](https://www.theregister.com/2026/04/22/google_enterprise/)). Note that Anthropic's own legal page now says "Google Cloud's Agent Platform" when listing third-party inference providers ([Claude Code legal](https://code.claude.com/docs/en/legal-and-compliance)) — consistent with the rename. Coding-agent product: Antigravity (and its Remote Agents, successor to Jules; already in the book).
- **AWS:** 🟢 Policy in Amazon Bedrock AgentCore became GA on 3 March 2026: natural-language policies are converted to **Cedar** and evaluated on every tool call through AgentCore Gateway, default-deny once a policy is attached ([AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/03/policy-amazon-bedrock-agentcore-generally-available), [AWS Security Blog](https://aws.amazon.com/blogs/security/why-policy-in-amazon-bedrock-agentcore-chose-cedar-for-securing-agentic-workflows/)). 🟠 Amazon Agent Registry reached GA on 6 August 2026 under a new `agent-registry` namespace and stores skill packages (search snippets of AWS release notes). Coding agent: Kiro (Kiro CLI is in the ACP registry, see § 3).
- **Microsoft:** 🟠 Foundry Agent Service hosted agents accept custom code in other frameworks (Agent Framework, LangGraph), expose Responses and A2A, and a "Toolbox" exposes tools through one MCP endpoint (Build 2026 dev blogs, via search snippets: [hosted agents](https://devblogs.microsoft.com/foundry/hosted-agents-build26/), [Agent Service](https://devblogs.microsoft.com/foundry/agent-service-build2026/)). 🟢 Microsoft's **Agent Governance Toolkit** (MIT, public preview, April 2026) is a runtime layer between MCP clients and tool servers that evaluates each tool call against YAML, OPA/Rego or Cedar policies; it "does not yet correlate sequences of individually-allowed calls" ([Microsoft developer blog](https://developer.microsoft.com/blog/securing-mcp-a-control-plane-for-agent-tool-execution/)). Agent 365 is described by third parties as a control plane for agents 🟠; not verified.
- 🔵 These platforms are vendor-cloud control planes for *building and running* agents. They are not designed to host Claude Code/Codex sessions per project, and they bind the control plane to one hyperscaler.
- **IBM watsonx Orchestrate / Red Hat AI:** not researched in this pass — **no claim made**. Red Hat is listed as an Open Responses implementer (§ 3).

#### "Agent control plane" / governance vendors

- 🟠 A vendor-written comparison (Traccia, updated 3 Nov 2026, ranks itself first) lists Traccia, Lyzr Opencontroller, Microsoft Agent 365, Amazon Bedrock AgentCore and ServiceNow AI Control Tower as "AI agent control planes" ([traccia.ai](https://traccia.ai/blog/top-ai-agent-control-planes/)). 🔵 These are enterprise-agent governance/observability layers; none was found to run or select coding harnesses per project.
- 🟠 A market-research outlook names Credo AI, Holistic AI, Portkey and TrueFoundry as independent governance vendors for multi-vendor estates ([Meticulous Research](https://www.meticulousresearch.com/meticulous-next/ai-agent-governance-the-next-control-layer-for-enterprises)) — analyst framing, secondary.
- Gateway-centred suites (TrueFoundry, Portkey, Kong): see § 4.

### 1.3 Comparison table

| Platform | SDLC phases covered (🔵 from docs) | Third-party harnesses | Models incl. self-hosted | Control plane on customer infra | Licence |
|---|---|---|---|---|---|
| GitLab Duo Agent Platform | plan, code, review, CI (agents run as pipeline jobs), security; governance view of local agents | Claude Code, Codex (managed creds); Amazon Q, Gemini (own creds); custom YAML agents | Own agents: yes (self-hosted gateway, offline licence). External agents: **no** | Yes (Self-Managed; offline possible for own agents) | Open-core; Duo in paid tiers |
| GitHub Copilot / Agent HQ | issue → PR, review, security scan | Claude, Codex (preview) | Not for partner agents | No (GitHub.com) | Closed |
| Atlassian Jira + Rovo Dev | plan/issue → cloud agent → PR | Claude, Grok Build, Copilot, Devin, … as assignees | Rovo Dev: Claude/GPT selection | Not documented (Cloud docs) | Closed |
| Harness (Cosmos + agents) | code → CI/CD → security → cost | "other AI coding tools" alongside (🟠) | not verified | Cosmos: not found | Closed |
| JetBrains Air + Air Governance | develop (IDE/CLI/web/mobile), cloud runs | Claude Agent, Codex, Gemini CLI, Junie, ACP agents | BYOK OpenAI/Anthropic/Bedrock/Vertex | Not found | Closed (Junie/ACP adapters partly open) |
| OpenHands | code, review, automations (cron, GitHub/Slack/Linear webhooks) | Claude Code, Codex, Gemini CLI, Pi, OpenCode (ACP) | Any LiteLLM-supported, local | Yes | MIT core; Enterprise commercial |
| Coder Agents | code (workspaces), API/CI-started chats | Own agent; others as CLIs or ACP sub-agents (experimental) | Any OpenAI-compatible | Yes, air-gapped | AGPL core; premium features |
| Tembo | code, review, automations (GitHub/Linear/Slack/Jira/Sentry) | Claude Code, Codex, Cursor, Amp, OpenCode, Pi, … | BYOK incl. Bedrock, Vertex; subscriptions | Yes (Enterprise, EKS/GKE) | Closed |
| Warp Oz / Factories | code + factory workflows | Warp, Claude Code, Codex, Pi | plan-dependent | No (execution only) | Client AGPL, server closed |
| LiteLLM Agent Control Plane | runs/schedules agents across runtimes | OpenCode, Hermes, OpenClaw, Deep Agents, Claude Managed Agents, Cursor Agents API | via LiteLLM gateway | Yes (Docker Compose) | MIT (early) |

🔵 **Finding:** No product found combines (a) SDLC breadth, (b) open harness/model choice per project, and (c) a self-hostable control plane. GitLab comes closest on (a)+(c) but closes the model choice for third-party agents; OpenHands/Coder/Tembo come closest on (b)+(c) but cover the coding loop, not deploy/operate; JetBrains Air Governance is the most explicit cross-vendor *policy console* but is hosted and group-based.

---

## 2. Neutral orchestration control planes

### 2.1 How per-project configuration is expressed

| Product | Unit of per-project config | Where harness choice lives | Where model choice lives | Where tool/MCP choice lives | Team/tenant policy |
|---|---|---|---|---|---|
| **Coder** | Terraform **template** per workspace type (VM/container/pod; isolation and egress set here) ([sandbox agents](https://coder.com/docs/templates/extending-templates/sandbox-agents)); dev containers discovered from `devcontainer.json` ([Dev Containers](https://coder.com/docs/workspaces/devcontainers)) | Coder's own agent in the control plane; external harnesses as `~/.coder/acp/<name>.json` files **inside the workspace** (experimental `chat-acp-subagents`) | **Organisation-scoped** model list; providers deployment-wide; optional BYOK and personal overrides, both off by default | Organisation-scoped MCP servers | Organisations; deployment vs organisation system prompts; "Enforcement, not defaults" — admin settings enforced server-side |
| **OpenHands** | `.openhands/` directory in the repo (`setup.sh`, skills, hooks); org/user skills; Agent Canvas automations synced to Git | "The agent choice is stored per **backend**, so switching backends can switch agents" | LLM profiles; any LiteLLM provider, local models | Skills, MCP servers, plugins (bundles of skills, hooks, MCP servers) | Enterprise: SSO, roles, audit, budgets |
| **Tembo** | **Project** = repositories + setup script + env vars + default agent instructions + session sizes (snapshotted) | Chosen per session in the composer or in automation run options | Workspace model catalogue; BYOK per model; personal subscriptions | Built-in skills/MCP tools in the sandbox | Admin "**Require a project**" setting; roles |
| **LiteLLM Agent Control Plane** | Agent definition in UI (tools + skills) | "Select your agent and the runtime you want to run it on" | LiteLLM gateway model groups | Tools and skills selected per agent | Master key; teams via gateway |

Sources: Coder — [Models](https://coder.com/docs/coder-agents/models), [Platform controls](https://coder.com/docs/coder-agents/platform-controls), [ACP sub-agents](https://coder.com/docs/coder-agents/acp-subagents). OpenHands — [Repository customization](https://docs.openhands.dev/openhands/usage/customization/repository.md), [ACP Agents](https://docs.openhands.dev/openhands/usage/agent-canvas/acp-agents.md), [docs index](https://docs.openhands.dev/llms.txt). Tembo — [Projects](https://docs.tembo.io/features/projects.md), [Models](https://docs.tembo.io/features/models.md). LiteLLM — [repo README](https://github.com/LiteLLM-Labs/litellm-agent-control-plane). All 🟢.

### 2.2 Details worth keeping

**Coder (🟢)**

- Coder's design principle, verbatim: "platform teams should have full control over how agents operate, and developers should have zero configuration burden"; "A setting that a user can change is a preference, not a policy." Because the agent loop runs in the control plane, "there is no local configuration for developers to modify" ([Platform controls](https://coder.com/docs/coder-agents/platform-controls)).
- Provider types: Anthropic, OpenAI, Google, Azure OpenAI, AWS Bedrock, OpenAI Compatible (catch-all for self-hosted models, internal gateways, LiteLLM), OpenRouter, Vercel AI Gateway. GitHub Copilot cannot back Coder Agents because only an official Copilot client can mint its per-request token ([Models](https://coder.com/docs/coder-agents/models)).
- ACP sub-agents: "ACP subagents use the harness's credentials, independently of the providers configured for Coder Agents"; they "don't inherit the chat's Model Context Protocol (MCP) servers"; "Coder automatically approves tool permission requests received through the adapter" ([ACP sub-agents](https://coder.com/docs/coder-agents/acp-subagents)). 🔵 So **organisation-level model and MCP policy does not apply to external harnesses run as sub-agents** — a key gap for per-project compliance.
- Agent choice per project in Coder 🔵: expressed indirectly — which harnesses are installed in a template's image and which `~/.coder/acp/*.json` files exist. There is no documented server-side "allowed harnesses per template" policy.

**OpenHands (🟢)**

- ACP providers and default commands: Claude Code `npx -y @agentclientprotocol/claude-agent-acp`; Codex `npx -y @zed-industries/codex-acp`; Gemini CLI `--acp`; Pi `pi-acp`; OpenCode `opencode-ai acp`. **"Pi and OpenCode are offered on local backends only … OpenHands Cloud runs only Claude Code, Codex, and Gemini CLI."** The provider list comes from the OpenHands SDK registry ([ACP Agents](https://docs.openhands.dev/openhands/usage/agent-canvas/acp-agents.md)).
- Credentials: ACP agents authenticate "two ways: a subscription login, or an API key"; when the CLI is signed in to a subscription, an API key in the environment is **not** used (Codex, Gemini CLI, Claude Code all prefer the login). 🔵 For a compliance-driven project that must route via a corporate gateway, the backend must not carry a personal subscription login, otherwise the gateway is silently bypassed.
- Path-triggered rules "behave like Claude Code 'rules'"; Plugins bundle skills, hooks, MCP servers, agents and commands ([docs index](https://docs.openhands.dev/llms.txt)).
- Release cadence: v1.55.0–v1.57.0 published 18 Dec 2026 (GitHub API).

**Tembo (🟢)**

- "Tembo is harness and model agnostic. Pick the right tool for each session" ([docs index](https://docs.tembo.io/index.md)).
- Projects are snapshotted environments (disk + memory incl. running processes); admins can force **"Require a project"** so no session or automation runs without one ([Projects](https://docs.tembo.io/features/projects.md)).
- BYOK: OpenAI, Anthropic, xAI, Cursor, OpenRouter, Neon AI Gateway, AWS Bedrock, GCP Vertex AI; BYOK inference costs $0 through Tembo but VM compute is billed. Subscriptions: ChatGPT (Plus/Pro/Business/Edu/Enterprise) for Codex, OpenCode, Pi; **Claude subscription for Claude Code** — the flow is "sign in to your Claude account … click **Copy code** … paste the authentication code" into Tembo; the connection is personal ([Models](https://docs.tembo.io/features/models.md)).
- 🔵 Whether this paste-the-code flow fits Anthropic's rule that developers "may not collect, store, or intermediate Claude.ai credentials or session tokens — sign-in to a Claude account must complete through Anthropic's own flow" ([Claude Code legal](https://code.claude.com/docs/en/legal-and-compliance)) is **not determinable from public documents**. Anthropic separately permits an end user "signing in to the unmodified Claude Code binary with their own Claude subscription, including where a platform hosts Claude Code". Flag as an open compliance question, not a finding of violation.
- Self-hosted on Kubernetes (EKS, GKE; also Azure deploy docs exist) with every session in its own VM ([docs index](https://docs.tembo.io/llms.txt)).

### 2.3 New entrants / changes since the 17 Dec 2026 notes

- 🟢 **LiteLLM Agent Control Plane** (repo `LiteLLM-Labs/litellm-agent-control-plane`, formerly `BerriAI/litellm-agent-platform`; MIT; created 7 May 2026; last push 16 Dec 2026): "1 place to call all your agents — OpenCode, Hermes, Claude Managed Agents, Cursor Agents API, Deep Agents". Manages a unified API across runtimes, access ("no Bedrock or Anthropic console access required"), sessions, cron schedules and memory; quick start via Docker Compose with Postgres ([README via GitHub API](https://github.com/LiteLLM-Labs/litellm-agent-control-plane)). 🟠 MarkTechPost (16 May 2026) described it as Kubernetes-based with per-session sandboxes via the `agent-sandbox` CRD, "Alpha public preview" ([MarkTechPost](https://www.marktechpost.com/2026/05/16/meet-litellm-agent-platform-a-kubernetes-based-self-hosted-infrastructure-layer-for-isolated-agent-sandboxes-and-persistent-session-management-in-production/)).
- 🟢 **`litellm.agent()`** (beta) in the LiteLLM SDK drives six harnesses — Claude Code (`claude -p --output-format stream-json`), Codex (`codex exec --json`), OpenCode, Pi, Deep Agents, Tool Loop — "never by scraping a terminal", with a capability table (permission modes, tool filtering, skills) and `CapabilityUnsupported` raised rather than falling back to a looser mode ([Supported harnesses](https://docs.litellm.ai/docs/harness/supported), [Agents in the LiteLLM SDK](https://docs.litellm.ai/docs/harness)). A related repo `LiteLLM-Labs/lite-harness` ("Unified API for running OpenCode, Claude Code, Codex agents"; last push 22 Oct 2026).
  - 🔵 Caution carried over from the 15 Dec note: LiteLLM had four CISA-KEV CVEs and two supply-chain compromises in 2026. Concentrating harness orchestration *and* model/MCP credentials in one LiteLLM deployment enlarges that blast radius.
- 🟢 **kubernetes-sigs/agent-sandbox** (Apache-2.0, ~4.9k stars): "isolated, stateful, singleton workloads, ideal for … AI agent runtimes"; v1.0.13–v1.0.15 released 3–17 Dec 2026 (GitHub API). 🔵 A neutral Kubernetes primitive that control planes can build on.
- 🟠 **Agor** (`preset-io/agor`, ~1.5k stars, active Dec 2026): self-hosted multiplayer workspace for Claude Code, Codex and Gemini on isolated git branches (search snippet; licence field "NOASSERTION").
- 🟠 Listed only in awesome-lists/vendor pages, not verified: GratefulAgents (AGPL, Kubernetes control plane for coding agents), Agenttier, AgentBox, Cezar.
- No December 2026 launch of a new neutral control plane was found.

---

## 3. Interoperability standards (the seams)

### 3.1 Governance body: Agentic AI Foundation (AAIF)

- 🟡 The Linux Foundation formed the **Agentic AI Foundation** on **9 December 2025**, anchored by **MCP** (Anthropic), **goose** (Block) and **AGENTS.md** (OpenAI) ([LF press release](https://www.linuxfoundation.org/press/linux-foundation-announces-the-formation-of-the-agentic-ai-foundation), [TechCrunch](https://techcrunch.com/2025/12/09/openai-anthropic-and-block-join-new-linux-foundation-effort-to-standardize-the-ai-agent-era/), [InfoQ](https://www.infoq.com/news/2025/12/agentic-ai-foundation)). Platinum membership lists differ slightly between sources (ITS FOSS: AWS, Anthropic, Block, Bloomberg, Cloudflare, Google, Microsoft, OpenAI; InfoQ lists AWS, Bloomberg, Cloudflare, Google, Microsoft besides the three contributors) 🟠.
- 🟢 **Hosted projects as of 22 October 2026 (10):** A2A, Agent Router, agentgateway, AGENTS.md, goose, MCP, and four added that day: **Agent Skills** (Anthropic), **Open Responses** (OpenAI), **OpenEnv** (Hugging Face), **OpenSandbox** (Alibaba) ([AAIF announcement](https://aaif.io/news/agentic-ai-foundation-announces-four-new-projects)).
- Join dates:
  - **agentgateway**: donated by Solo.io to the Linux Foundation in August 2025; became AAIF's **fourth** hosted project on **4 June 2026** 🟡 ([agentgateway blog](https://agentgateway.dev/blog/2026-06-04-agentgateway-joins-aaif/), [Solo.io](https://www.solo.io/blog/agentgateway-joins-aaif-as-an-open-gateway-for-agentic-ai-infrastructure), [IT Brief](https://itbrief.com.au/story/agentic-ai-foundation-adds-agentgateway-as-hosted-project)).
  - **A2A**: joined AAIF on **17 August 2026** (from its earlier Linux Foundation home); A2A v1.0, the first stable spec, shipped March 2026 🟢 ([AAIF blog](https://aaif.io/blog/a2a-joins-aaif)), 🟠 Axios exclusive same day.
  - **Agent Router** (formerly **Envoy AI Gateway**): renamed and joined AAIF on 9 September 2026 per AAIF (Tetrate/TrueFoundry say 10 September); CRDs, `aigw` CLI, images, Helm charts and Go module path unchanged; Apache-2.0 🟡 ([AAIF blog](https://aaif.io/blog/agent-router-joins-aaif), [Tetrate](https://tetrate.io/blog/agent-router-joins-aaif)).
- 🟢 AAIF reports passing 300 members within its first year ([AAIF news index](https://aaif.io/news/)); 🟢 earlier counts: 97 new members (Feb 2026), 57 new members bringing the total to 247 (Aug 2026).
- 🟠 Contradiction: a July 2026 arXiv source-code study of coding-agent harnesses states that Block donated goose to AAIF "in April 2026" ([arXiv 2609.00006](https://arxiv.org/pdf/2609.00006), via search snippet). The LF and AAIF primary sources date goose's contribution to the 9 Dec 2025 founding. Treat the paper's date as an error.

### 3.2 Standards table

| Standard | What seam it standardises | Steward | Maturity (Dec 2026) | Adoption by harnesses/platforms | Lock-in it removes | Lock-in it does **not** remove |
|---|---|---|---|---|---|---|
| **MCP** | Agent ↔ tools/data | AAIF (LF) | Spec **2026-07-28** (5th release; stateless core; formal deprecation policy) | Universal across major harnesses | Tool integrations portable across harnesses | Tool *policy* (allow-lists, credentials) is per client/gateway |
| **ACP** (Agent Client Protocol) | Client/IDE/orchestrator ↔ agent (JSON-RPC over stdio; remote "work in progress") | **Zed + JetBrains** (interim joint governance; aim: independent foundation) — **not** AAIF | Protocol v1 (repo v1.26.0, 16 Dec 2026; schema v2.0.0-beta) | Registry: 46 entries incl. Claude Agent, Codex, Copilot CLI, GitLab Duo, Junie, Kiro CLI, Cursor, Devin, Grok Build, Gemini CLI, OpenCode, goose, Mistral Vibe, Qwen Code | Swap the *harness* under one UI/orchestrator (OpenHands, Coder, Air, Zed) | Harness config, auth, permissions, MCP inheritance remain harness-specific |
| **A2A** | Agent ↔ agent delegation | AAIF (since 17 Aug 2026) | v1.0 (March 2026) | Enterprise agent platforms (Foundry, Kong); little in coding harnesses found | Cross-framework agent delegation | Not used for coding-harness selection |
| **AGENTS.md** | Repo instructions for agents | AAIF | Plain Markdown convention | "over 60k open-source projects"; Codex, Jules, Factory, Aider, goose, opencode, Zed, Warp, VS Code, Devin, Junie, Amp, Cursor, Gemini CLI, Kilo, Copilot agent, Ona, Windsurf, Augment; **Claude Code since v2.1.277** | One instruction file for many harnesses | Precedence rules differ; harness-specific extensions (imports, rules dirs) |
| **Agent Skills** (`SKILL.md`) | Packaged procedural knowledge | AAIF (since 22 Oct 2026) | Spec at agentskills.io (6 frontmatter fields) | ">70 agent platforms" per Anthropic | Skill content portable | Install paths, vendor frontmatter extensions |
| **Agent Plugins** (`plugin.json`) | Bundle of skills + MCP + hooks | Steering committee Amazon, Cursor, Microsoft, OpenAI, Vercel | 1.0 (Aug 2026) | ChatGPT, Codex, Cursor, Copilot, Kiro, VS Code | Plugin packaging | **Anthropic not a member**; Claude Code uses `.claude-plugin/plugin.json` |
| **Open Responses** | Client ↔ model API (Responses-style) | AAIF; "a Series of LF Projects, LLC" | Spec + acceptance tests | NVIDIA, Vercel, OpenRouter, Hugging Face, LM Studio, Databricks, Red Hat, AWS, Ollama, OpenAI, vLLM, Llama Stack | Multi-provider model interface | Anthropic and Google not listed; Claude Code speaks Anthropic Messages |
| **OpenAI-compatible Chat Completions** | Client ↔ model API (de facto) | none (de facto) | De facto | Coder, OpenHands (via LiteLLM), gateways, local servers | Swap model endpoint | Feature drift (tool-calling, reasoning fields) |
| **OTel GenAI semconv** | Telemetry of LLM/agent/tool/MCP calls | OpenTelemetry (CNCF) | **Development**; moved to own repo; **v0.1.0 on 21 Nov 2026**, schema URL `…/semconv-genai-dev/X.Y.Z-dev` | Gateways, Langfuse, Claude apps gateway (OTLP), many SDKs | Observability backend choice | Attribute names may still change |
| **Dev Container spec** | Workspace definition | containers.dev (open spec) | Stable, widely supported | Coder (devcontainer discovery), VS Code, Codespaces | Environment definition portable | Isolation, egress and secrets not covered |
| **OCI images** | Packaging of sandbox images | OCI (LF) | Stable | Universal | Image portability | Runtime isolation choice |
| **OpenSandbox protocol** | Sandbox lifecycle/execution API | AAIF (since 22 Oct 2026) | Young | Alibaba origin | Pluggable sandbox runtimes | Not adopted by the commercial platforms found |
| **Agent Router / agentgateway** | Gateway layer (LLM, MCP, A2A traffic) | AAIF | Production releases | Kubernetes Gateway API ecosystems | Open gateway layer | Gateway config formats differ |

Sources per row are given in § 3.3. ERC-8004/Agent Network Protocol-style identity protocols: not researched in depth this pass (ERC-8004 already in the book's glossary).

### 3.3 Per-standard details

**MCP**

- 🟢 Revision **2026-07-28** removes the initialize handshake and `Mcp-Session-Id` (stateless core), adds a Specification Feature Lifecycle and Deprecation Policy (12-month minimum deprecation window per AAIF's pre-release post), formalises Extensions, and deprecates Roots, Sampling and Logging ([MCP changelog](https://modelcontextprotocol.io/specification/2026-07-28/changelog.md), [AAIF migration post](https://aaif.io/blog/mcp-2026-07-28-whats-changing-and-how-to-migrate), [Claude blog](https://claude.com/blog/bringing-mcp-2026-07-28-to-claude)); 🟡 [The Register](https://theregister.com/ai-and-ml/2026/07/29/mcp-gets-an-enterprise-makeover/5280027). The book already states the current revision correctly in `src/security.md`.
- 🟢 **Official MCP Registry** (registry.modelcontextprotocol.io): "currently in preview. Breaking changes or data resets may occur before general availability"; metadata only for **publicly accessible** servers in `server.json`; namespace via DNS verification ([MCP Registry](https://modelcontextprotocol.io/registry/about)). The live API serves `/v0.1/servers` with schema `2025-12-11` (checked 19 Dec 2026). 🟠 Enterprises are expected to run private sub-registries that mirror and filter it (Atlan, Towards AI).

**ACP**

- 🟢 Governance: "an interim governance model … ACP is jointly governed by Zed and JetBrains … while working toward transitioning to an independent foundation"; structure modelled on MCP (contributors, maintainers, core maintainers, two lead core maintainers, steering group) ([ACP governance](https://agentclientprotocol.com/community/governance.md)). **ACP is not an AAIF project** (absent from the 10-project list).
- 🟢 Transports: local agents as editor subprocesses, JSON-RPC over stdio; remote agents over HTTP or WebSocket, but "full remote-agent support is still a work in progress" ([agentclientprotocol.com](https://agentclientprotocol.com/)).
- 🟢 Registry launched 28 January 2026 by Zed and JetBrains; launch agents named: Claude Code, Codex CLI, GitHub Copilot CLI, OpenCode, Gemini CLI ([Zed blog](https://zed.dev/blog/acp-registry), [JetBrains blog](https://blog.jetbrains.com/ai/2026/01/acp-agent-registry/)).
- 🟢 **Registry snapshot 19 Dec 2026** (`cdn.agentclientprotocol.com/registry/v1/latest/registry.json`, last-modified 19 Dec 2026 07:57 GMT): **46 entries** (OpenCode listed twice under two IDs → 45 distinct agents): Amp (community wrapper), Google Antigravity, Auggie CLI, Autohand Code, Bob, Claude Agent, Cline, Codebuddy Code, Codex, Cortex Code, Corust Agent, crow-cli, Cursor, DeepAgents, Devin, DimCode, Dirac, Factory Droid, fast-agent, Gemini CLI, GitHub Copilot, GitLab Duo, GLM Agent, goose, Grok Build, Harn, Junie, Kilo, Kimchi, Kimi CLI (Legacy), Kimi Code, Kiro CLI, MiniMax Code, Minion Code, Mistral Vibe, Muse Code, Nova, OpenCode, pi ACP, Poolside, Qoder CLI, Qwen Code, siGit Code, Stakpak, VT Code. Authors of the Claude adapter: "Anthropic, Zed Industries, JetBrains" (repo `agentclientprotocol/claude-agent-acp`); Codex adapter: "OpenAI, JetBrains s.r.o, Zed Industries"; Kiro: Amazon; GitLab Duo: GitLab; Devin: Cognition.
  - 🟠 heise counted nine agents at launch; a June 2026 DEV post claimed ~50.
  - 🔵 Note: Coder's docs still link the Claude adapter at `zed-industries/claude-agent-acp`; the registry and OpenHands use `@agentclientprotocol/claude-agent-acp` — the adapter has moved to the ACP organisation.
- 🟢 Clients: Zed, JetBrains IDEs, Emacs, Neovim, Qt Creator, Visual Studio (Poolside), VS Code extensions, many terminal and web clients ([ACP clients](https://agentclientprotocol.com/get-started/clients.md)); orchestrators OpenHands, Coder and JetBrains Air use it to run foreign harnesses (§ 2).

**A2A** — see § 3.1. 🔵 No coding-agent orchestrator found that uses A2A to delegate to Claude Code/Codex; ACP fills that role in the coding space.

**AGENTS.md**

- 🟢 "stewarded by the Agentic AI Foundation"; "used by over 60k open-source projects"; supporter list as in the table ([agents.md](https://agents.md/)); repo `agentsmd/agents.md`, MIT.
- 🟢 **Claude Code now reads AGENTS.md natively (v2.1.277+)**: when there is no `CLAUDE.md`/`.claude/CLAUDE.md`/`CLAUDE.local.md` in the working directory or above, Claude reads every `AGENTS.md` and `.claude/AGENTS.md` upward; with both present it reads only CLAUDE.md by default (configurable via a "Project instructions" setting). Not read: `AGENTS.local.md`, `AGENTS.override.md`, `.agents/`. Reading is implemented as a built-in plugin that can be disabled; before v2.1.281 Bedrock sessions and sessions with telemetry disabled read CLAUDE.md only ([Claude Code memory docs](https://code.claude.com/docs/en/memory)). The agents.md site's list does not (yet) name Claude Code.

**Agent Skills**

- 🟢 Spec: a skill is "a folder containing a `SKILL.md` file" with at least `name` and `description`, loaded by progressive disclosure ([agentskills.io](https://agentskills.io/)); repo `agentskills/agentskills` (Apache-2.0).
- 🟢 Donated to AAIF on 22 Oct 2026 including name, logo, GitHub org and domain; "More than 70 agent platforms, including ChatGPT, Cursor, GitHub Copilot, and VS Code, have integrated Agent Skills since we published the standard in December 2025"; Anthropic claims 1 million skills published and nearly 280 million installs ([Anthropic](https://www.anthropic.com/news/donating-agent-skills-to-the-agentic-ai-foundation)) — vendor self-report.
- 🟢 Claude Code: skills "follow the Agent Skills open standard" but Claude Code adds extensions (invocation control, subagent execution, dynamic context injection); "Outside Claude Code, you can use only the fields in the Agent Skills spec" (six frontmatter fields) ([Claude Code skills](https://code.claude.com/docs/en/skills)).
- 🟠 Install paths differ per tool (e.g. `.github/skills/`, `.claude/skills/`, `.agents/skills/`) — "portable in format but not in install path" (third-party guides).

**Agent Plugins**

- 🟢 "an open, vendor-neutral standard" for packaging Agent Skills, MCP servers and hooks; layout: `plugin.json` at the root, `skills/`, `mcp.json`, `hooks.json`; distribution, installation, permissions and UX remain "under each client's control"; initial Technical Steering Committee core maintainers from **Amazon, Cursor, Microsoft, OpenAI, Vercel** ([agent-plugins.org](https://agent-plugins.org/)).
- 🟠 Announced 6 August 2026; launch support ChatGPT, Codex, Cursor, GitHub Copilot, Kiro, VS Code; GitHub helped shape 1.0; criticism from Dax Raad (opencode/SST) as "a thin standard" ([The Next Web](https://thenextweb.com/news/openai-agent-plugins-open-standard-skills-mcp)).
- 🟢 Claude Code's plugin manifest lives at `.claude-plugin/plugin.json` ([Claude Code plugins reference](https://code.claude.com/docs/en/plugins-reference)); its docs do not mention Agent Plugins. OpenHands also has its own plugin bundles. 🔵 Plugins are therefore **the least converged** layer: skills converged on one format, plugin packaging has two camps.

**Open Responses**

- 🟢 "an open-source specification and ecosystem for building multi-provider, interoperable LLM interfaces" based on the OpenAI Responses API; "a Series of LF Projects, LLC"; acceptance tests to validate an API; implementers shown: NVIDIA, Vercel, OpenRouter, Hugging Face, LM Studio, Databricks, Red Hat, AWS, Ollama, OpenAI, vLLM, Llama Stack ([openresponses.org](https://www.openresponses.org/)). Launched January 2026 🟡 ([InfoQ](https://www.infoq.com/news/2026/02/openai-open-responses), [Simon Willison](https://simonwillison.net/b/9247)); hosted by AAIF from 22 Oct 2026 🟢.
- 🟠 Several implementations (Ollama, OpenRouter, Databricks) are stateless and ignore `previous_response_id` (secondary).
- 🔵 Anthropic and Google are not listed; Claude Code speaks the Anthropic Messages API and Codex speaks OpenAI Responses (per the LiteLLM harness table). A neutral model layer therefore still needs a translating gateway rather than one wire format.

**OpenTelemetry GenAI semantic conventions**

- 🟢 The pages on opentelemetry.io are now marked "Moved"; the conventions live in `open-telemetry/semantic-conventions-genai`, covering "spans, metrics, and events for GenAI clients, MCP (Model Context Protocol), and provider-specific conventions"; first release **v0.1.0 on 21 Nov 2026**; schema URL uses a `semconv-genai-dev/X.Y.Z-dev` pattern ([repo README](https://github.com/open-telemetry/semantic-conventions-genai), [opentelemetry.io](https://opentelemetry.io/docs/specs/semconv/gen-ai/)). 🟡 Status still Development, no stabilisation timeline ([dev.to](https://dev.to/azena-ai/opentelemetrys-genai-semantic-conventions-are-not-stable-yet-heres-what-actually-shipped-in-2026-3mke), [Greptime](https://greptime.com/blogs/2026-05-09-opentelemetry-genai-semantic-conventions)).

**Dev Container spec**

- 🟢 Coder discovers `devcontainer.json` files in workspaces and gives each container its own agent; Linux-only ([Coder Dev Containers](https://coder.com/docs/workspaces/devcontainers)); containers.dev lists supporting tools ([containers.dev](https://containers.dev/supporting.html)). 🟠 Thoughtworks Radar recommends dev containers as coding-agent sandboxes ([Thoughtworks](https://www.thoughtworks.com/radar/tools/dev-containers)). Whether Copilot cloud agent, Codex Cloud or Ona read `devcontainer.json`: **not verified** in this pass.

---

## 4. Model and MCP gateways as a swappable layer (brief update)

(Prior note `2026-12-15-5` covers LiteLLM in depth and lists comparable gateways; only new or decision-relevant facts here.)

| Gateway | Models | MCP | A2A | Open source | Per-team/project routing | Notes (Dec 2026) |
|---|---|---|---|---|---|---|
| **LiteLLM** | yes | yes | — | MIT core; JWT, admin audit, agent identity need Enterprise | **Tag-based routing**; **team-based tag routing is Enterprise**; old team-based routing deprecated | `allow_fail_open` turns a tag ban into "advisory" — see below |
| **agentgateway** | yes | yes | yes | Apache-2.0, AAIF | Kubernetes Gateway API policies | standalone binary or K8s control plane |
| **Agent Router** (ex-Envoy AI Gateway) | yes | yes | — | Apache-2.0, AAIF | Envoy Gateway CRDs | argument-value rules (per 15 Dec note) |
| **Portkey** | yes | yes | — | Gateway fully open-sourced 24 Mar 2026 (Apache-2.0 🟠) | yes | **Acquired by Palo Alto Networks** (announced 30 Apr, completed 29 May 2026) as core AI Gateway for Prisma AIRS 🟡 |
| **Kong AI Gateway** | yes | MCP gateway + MCP registry | **Agent Gateway** (A2A) GA in 3.14, April 2026 🟢 | Kong Gateway OSS; AI/Konnect features commercial (licence split not verified) | yes | version numbering in sources inconsistent (3.14 vs "2.0/2.2") 🟠 |
| **TrueFoundry** | yes | yes | — | Closed | yes | VPC/on-prem/air-gapped claims; data residency across inference, MCP, telemetry (vendor) 🟢/🟠 |
| **Claude apps gateway** (Anthropic) | Claude only, upstreams Bedrock, Claude Platform on AWS, Google Cloud Agent Platform, Microsoft Foundry, Anthropic API | — | — | Ships inside the `claude` binary (`claude gateway --config gateway.yaml`) | **IdP groups → model allow-lists, managed-settings policies and upstreams** ("Send each team to its own upstream"); OTLP telemetry | vendor-specific; gateway sessions do not fetch claude.ai server-managed settings |
| **Coder AI Gateway** | yes | — | — | AI Governance (paid) | organisation-scoped models | — |
| **GitLab AI Gateway (self-hosted)** | yes | — | — | GitLab | per-feature hybrid | offline licence possible |

Sources: LiteLLM [tag routing](https://docs.litellm.ai/docs/proxy/tag_routing), [team-based routing (deprecated)](https://docs.litellm.ai/docs/proxy/team_based_routing); Portkey [GlobeNewswire](https://www.globenewswire.com/news-release/2026/03/24/3261574/0/en/Portkey-s-Gateway-is-Now-Fully-Open-Source-Processing-over-1-Trillion-Tokens-Every-Day.html), [The New Stack](https://thenewstack.io/palo-alto-portkey-ai-gateway/), [Tetrate](https://tetrate.io/learn/ai/portkey-palo-alto-acquisition); Kong [Agent Gateway](https://konghq.com/blog/product-releases/kong-agent-gateway), [press release](https://konghq.com/company/press-room/press-release/kong-ai-gateway-now-supports-agent-to-agent-traffic-becoming-the-most-comprehensive-ai-gateway-for-the-agentic-era); TrueFoundry [data residency press release](https://www.truefoundry.com/press-room/truefoundrys-ai-gateway-helps-companies-meet-global-data-residency-requirements), [Claude Code governance blog](https://truefoundry.com/blog/claude-code-governance-with-ai-gateway); Anthropic [Claude apps gateway](https://code.claude.com/docs/en/claude-apps-gateway); Coder [Models](https://coder.com/docs/coder-agents/models); GitLab [Duo Self-Hosted](https://docs.gitlab.com/administration/gitlab_duo_self_hosted/).

**Data-classification routing ("confidential project → local model")**

- 🟢 LiteLLM: deployments carry `tags`; requests carry tags in the body or `x-litellm-tags` header; teams can carry tags (Enterprise) so a team's keys only reach deployments with that tag; there are negation tags (denylist), required tags (AND), regex tags (e.g. by `User-Agent` for Claude Code), and **`allow_fail_open`**, which, when set, lets a request fall through to the `default`-tagged pool when the tagged pool is unavailable ("the ban is treated as advisory rather than failing the request") ([tag routing](https://docs.litellm.ai/docs/proxy/tag_routing)).
  - 🔵 For a confidential project, a fail-open fallback to a cloud deployment would defeat the purpose. Per-project routing must be **fail-closed**: no default-tagged cloud deployment reachable by that team's key, `allow_fail_open` unset, and fallbacks restricted to local deployments.
- 🟢 Claude apps gateway: per-IdP-group upstream ("Send each team to its own upstream"), e.g. EU-region Bedrock for one group ([Claude apps gateway](https://code.claude.com/docs/en/claude-apps-gateway)).
- 🔵 EU data residency is available through hyperscaler regional endpoints (Bedrock, Vertex/Agent Platform, Foundry) behind any of these gateways, through Kilo Enterprise (🟢 vendor), or by self-hosted models. A gateway alone does **not** keep code in the EU if the harness or control plane sends session content elsewhere (see `src/security.md`: "self-hosted" often covers execution only).
- 🔵 The gateway becomes the natural **policy enforcement point for models and MCP**, but it cannot see or constrain the harness choice, git, package registries or the control plane's own traffic.

---

## 5. Per-project policy-as-code

### 5.1 Mechanisms found

| Layer | Mechanism | Granularity | Enforced where | Source |
|---|---|---|---|---|
| Environment/isolation/egress | Coder Terraform templates (VM/container/pod, NetworkPolicy/proxy) | per template (≈ per project type) | Coder provisioner/infrastructure | 🟢 Coder docs |
| Environment | `devcontainer.json`, OCI image | per repository | builder/runtime | 🟢 containers.dev, Coder |
| Environment + agent instructions | Tembo Projects; "Require a project" | per project | Tembo control plane | 🟢 Tembo docs |
| Repo setup and rules | `.openhands/` (setup.sh, skills, hooks), path-triggered rules | per repository | OpenHands agent server | 🟢 OpenHands docs |
| Agent factory workflow, egress | Warp Factories YAML, `networkPolicy` | per factory | Warp control plane / worker | 🟢 (in book) |
| External agent definition | GitLab custom external agent YAML (`image`, `commands`, `variables`, `id_tokens`), enable per project | per project | GitLab CI/CD | 🟢 GitLab docs |
| Allowed models/providers | Coder org-scoped models; Air Governance group policies; Claude apps gateway IdP groups; LiteLLM team tags | per org/group/team | control plane or gateway | 🟢 |
| Allowed agents (harnesses) | **Air Governance** "Define which AI agents are approved"; GitHub "Agents" policies; GitLab per-project enablement in AI Catalog | org/group (Air), org/enterprise (GitHub), **project** (GitLab) | vendor console | 🟢 |
| Allowed MCP servers | Codex `requirements.toml` (MCP allow-lists, sandbox/approval policy); Claude Code `managed-settings.json`/server-managed settings; GitHub enterprise `managed-settings.json`; Air Governance company-level MCP; Coder org-level MCP; private MCP sub-registries | machine/org | harness (client-side) or gateway | 🟢/🟠 |
| Tool-call authorization | AgentCore Policy (Cedar, default-deny at Gateway, GA Mar 2026); Microsoft Agent Governance Toolkit (YAML/Rego/Cedar, preview); OPA in Vercel AI SDK tool approvals; Agent Router argument-value rules | per gateway/tool | gateway/runtime | 🟢/🟠 |
| Cross-layer declaration | **Agent Control as Code (ACaC)** — research proposal | per agent system | compiler targets (e.g. Cedar) | 🟢 arXiv |

Details:

- 🟢 **Codex managed configuration**: "Requirements" are admin-enforced and cannot be overridden; "managed defaults" can be changed by the user. Sources: `/etc/codex/requirements.toml`, cloud-managed policy from ChatGPT Business/Enterprise, macOS MDM; contents include allowed approval policies, sandbox modes, web search, network access, MCP server allow-lists and feature pins ([Codex managed configuration](https://developers.openai.com/codex/enterprise/managed-configuration)). 🟠 (snippet) If no valid cached policy exists and the fetch fails, "Codex continues without the managed requirements layer" — fail-open. Precedence order differs between doc versions 🟠.
- 🟢 **Claude Code managed settings**: delivered via `managed-settings.json`, MDM/OS policy, server-managed settings from the claude.ai admin console **or a self-hosted Claude apps gateway**, or an embedding host via the SDK `managedSettings` option ([Claude Code settings](https://code.claude.com/docs/en/settings)).
- 🔵 Both are *harness-specific* policy formats with overlapping semantics (model allow-list, MCP allow-list, sandbox/permission mode). There is **no shared policy schema across harnesses**; a neutral control plane must translate one project policy into N vendor formats or enforce at the gateway/sandbox instead.
- 🟢 **AgentCore Policy**: natural-language policies converted to Cedar; associating a Policy with a Gateway "blocks everything by default" ([AWS Security Blog](https://aws.amazon.com/blogs/security/why-policy-in-amazon-bedrock-agentcore-chose-cedar-for-securing-agentic-workflows/)).
- 🟢 **ACaC** (He & Yu, arXiv:2612.03493, v1 2 Dec 2026, v2 9 Dec 2026): one versioned declaration of hard policies, mandates, defeasible tenets and post-action obligations, compiled into preflight checks, native authorization rules (Cedar named), execution contracts and obligation monitors; verification with Cedar, Z3, TLA+; in 720 live episodes deterministic preflight reduced unnecessary escalations to zero; code at `openkedge/kedgespec` ([arXiv](https://arxiv.org/abs/2612.03493)). 🔵 Research-stage; it is the clearest statement of the "one policy, many enforcement planes" idea but no product implements it for coding harnesses.
- 🟠 **Snowflake** markets an "Agentic Control Plane" for agent governance ([Snowflake](https://www.snowflake.com/en/artificial-intelligence/ai-governance/control-plane/)) — data-platform agents, not coding.

### 5.2 Compliance frameworks — only where tied to tooling choice

- **EU AI Act (Digital Omnibus on AI)**
  - 🟡 Provisional agreement 6 May 2026 ([Gibson Dunn](https://www.gibsondunn.com/eu-ai-act-omnibus-agreement)); Parliament plenary 16 June 2026 and Council final approval 29 June 2026; published and in force (one source: entry into force 27 July 2026) 🟠 ([Cuatrecasas](https://www.cuatrecasas.com/en/global/intellectual-property/art/council-eu-approves-digital-omnibus-ai), [Orrick](https://www.orrick.com/ja-JP/Insights/2026/07/EU-AI-Act-Update-Digital-Omnibus-Finalizes-8-Compliance-Changes), [Loyens & Loeff](https://www.loyensloeff.com/fr/insights/news--events/news/eu-ai-act-key-amendments-adopted-under-digital-omnibus-package/)). One secondary source gives the number "Regulation (EU) 2026/1744" 🟠 — not verified against the Official Journal.
  - 🟡 New dates: high-risk **Annex III → 2 December 2027**, **Annex I → 2 August 2028**; GPAI obligations unchanged (since 2 August 2025); Article 50 transparency from 2 August 2026, with systems already on the market getting until 2 December 2026 for the Art. 50(2) marking obligation; Article 4 AI literacy softened to "take measures to support the development of AI literacy" ([Gibson Dunn](https://www.gibsondunn.com/eu-ai-act-omnibus-agreement), [Commission AI literacy Q&A](https://digital-strategy.ec.europa.eu/en/faqs/ai-literacy-questions-answers)).
  - 🔵 For coding agents used internally to build ordinary software, the practically relevant duties are AI literacy (Art. 4) and, for teams *building* high-risk systems, logging/record-keeping duties from December 2027. The Act does not prescribe which coding tool to use; it pushes towards **auditable, per-project records** of what the agent did — which favours control planes with exportable audit logs and OTel telemetry.
- **NIST**: 🟢 CAISI launched the **AI Agent Standards Initiative** on 17 February 2026 with pillars on industry-led standards, community-led interoperable protocols, and research on agent identity/authorization and security ([NIST](https://www.nist.gov/caisi/ai-agent-standards-initiative), [NIST news](https://nist.gov/news-events/news/2026/02/announcing-ai-agent-standards-initiative-interoperable-and-secure)). Deliverables after launch: not found. NIST AI RMF and ISO/IEC 42001 (management-system standard): 🔵 general knowledge; no 2026 coding-agent-specific guidance found tying them to tool choice. The book already mentions ISO/IEC 42001 in § Audit Logs.
- **GDPR/air-gap** 🔵: the decisive technical question is where session content (prompts, file excerpts, command output) goes — see `src/security.md`. Of the platforms examined, full offline operation is documented for Coder (air-gapped) and GitLab (offline licence, own agents only); Tembo claims air-gap on its product page only; OpenHands Enterprise claims "nothing leaves your environment" without an air-gap guide (book Research Note).

---

## 6. Remaining gaps and lock-in points

1. **Control plane** 🔵 — Each orchestrator (OpenHands, Coder, Tembo, Warp, GitLab, Air Governance) has its own project/template/policy model; none exports to another. Switching orchestrators means re-creating projects, automations, policies and audit history.
2. **Harness policy formats** 🟢/🔵 — Claude Code `managed-settings.json`, Codex `requirements.toml`, GitHub `managed-settings.json` (Copilot), Coder org settings, Air Governance policies: overlapping concepts, no shared schema (§ 5.1). External harnesses run through ACP often **bypass** the orchestrator's model/MCP policy (Coder sub-agents use "the harness's credentials" and don't inherit MCP servers; permission requests auto-approved).
3. **Instruction and rules files** 🟢 — Converging: AGENTS.md is read by most harnesses and by Claude Code since v2.1.277, but precedence differs (Claude Code prefers CLAUDE.md when both exist); rules directories (`.claude/rules/`, Cursor rules, OpenHands path-triggered rules) are not standardised.
4. **Skills vs plugins** 🟢 — Skills converged on `SKILL.md` (AAIF). Plugin packaging split: Agent Plugins (`plugin.json`, Amazon/Cursor/Microsoft/OpenAI/Vercel) vs Claude Code (`.claude-plugin/plugin.json`) vs OpenHands plugins. Vendor frontmatter extensions to SKILL.md are not portable.
5. **Subscription-bound harness access** 🟢
   - **Anthropic** (current legal page): OAuth/subscription authentication "is intended exclusively for purchasers of Claude Free, Pro, Max, Ultra, Team, and Enterprise subscription plans and is designed to support ordinary use of Claude Code and other native Anthropic applications"; developers "should use API key authentication"; "Anthropic does not permit third-party developers to offer Claude.ai login into their own applications, or to route requests through Free, Pro, Max, or Ultra plan credentials on behalf of their users"; but it does not prevent "an end user from signing in to the unmodified Claude Code binary with their own Claude subscription, including where a platform hosts Claude Code". Platforms that preinstall or run Claude Code must agree to the Commercial Terms, must not modify the binary, and must not "pay for, resell, or intermediate Claude usage" ([Claude Code legal](https://code.claude.com/docs/en/legal-and-compliance)). 🟡 History: subscription OAuth in third-party tools was blocked from January 2026 and the ban was spelled out on 19–20 February 2026 ([The Register](https://www.theregister.com/2026/02/20/anthropic_clarifies_ban_third_party_claude_access)); 🟠 a May 2026 email reportedly restored Agent SDK/`claude -p`/third-party use on a separate credit pool from 15 June 2026 — **not confirmed** by a primary source.
     - 🔵 Consequence: a neutral orchestrator can run **Claude Code** with a user's own subscription (OpenHands, Tembo do this), but not **Pi/OpenCode against Claude models** with that subscription; those need an API key or a cloud provider. Per-project harness choice is therefore constrained by billing terms, not just technology.
   - **OpenAI** 🟢: "Sign in with ChatGPT" lets Go, Plus, Pro and Business plans be used in participating commercial apps "subject to the applicable plan and administrator controls"; an app's weekly limit is "a cap - not a separate pool of usage"; "Supported open-source tools remain available to all ChatGPT users"; partner directory on learn.chatgpt.com ([OpenAI Help](https://help.openai.com/en/articles/20001542-using-your-chatgpt-plan-in-other-apps-and-sites), [developer quickstart](https://developers.openai.com/siwc/quickstart)). 🟠 Announced at DevDay 29 Sept 2026 with 16 launch partners incl. Devin, Warp, Amp, Pi, OpenCode, OpenClaw (The New Stack, via snippet).
     - 🔵 Asymmetry: OpenAI's subscription is portable into third-party harnesses; Anthropic's subscription is portable only as "the unmodified Claude Code binary".
6. **Proprietary cloud-agent features** 🔵 — Proxy-injected secrets, egress firewalls, snapshotting, cloud-agent memory and code review bots differ per vendor (detailed in `src/security.md`); none is exposed through a standard.
7. **Memory/context stores** 🔵 — Warp's cross-harness memory (Enterprise preview), LiteLLM Agent Control Plane "Memory", Claude Code auto memory, Hermes skills: all proprietary formats; no standard found.
8. **Observability and eval data** 🟢/🔵 — OTel GenAI semconv is still Development (v0.1.0); vendors' audit exports (GitHub audit events, Codex Compliance API, GitLab AI audit report, Air Governance analytics) use their own schemas. GitLab's ingestion of local Claude Code/OpenCode/Cursor/Codex transcripts depends on parsing each agent's local transcript format.
9. **Remote ACP** 🟢 — ACP's remote transport is "a work in progress", so cloud-agent orchestration across vendors still uses vendor APIs (Claude Managed Agents, Cursor Agents API, GitHub/Jira assignment) rather than one protocol.
10. **Standards governance asymmetry** 🔵 — MCP, AGENTS.md, Skills, A2A, Open Responses are under AAIF; ACP is under Zed+JetBrains interim governance; Agent Plugins under its own five-company committee without Anthropic. The layer that matters most for harness swapping (ACP) is the one with the least neutral governance.

**Published analyses on lock-in/portability (secondary)**

- 🟠 Meticulous Research outlook: independent governance vendors are positioned for multi-vendor estates; hyperscalers "must open up to govern third-party agents" (market forecast).
- 🟠 DataRobot blog: most large enterprises in 2026 run "a hybrid: platform-native controls where they standardize, plus a control plane for cross-fleet visibility" ([DataRobot](https://www.datarobot.com/blog/agentic-ai-enterprise-deployment-architecture/)).
- 🟠 Third-party guide: SKILL.md is "portable in format but not in install path".
- 🟠 Dax Raad's criticism of Agent Plugins as "a thin standard" (via The Next Web).
- 🟢 JetBrains' own motivation for Air Governance: "each tool comes with its own contract, dashboard, and admin settings"; first cross-vendor usage report "took four days to compile by hand" (vendor narrative, but a concrete first-hand account of the problem).
- No independent analyst report specifically on coding-agent lock-in was found.

---

## Corrections to existing book text

1. **`src/security.md` § Orchestration platforms → OpenHands, "Harnesses and models"**
   - Book: "Besides its own agent, OpenHands runs **Claude Code, Codex, Gemini CLI, Pi and OpenCode** through the Agent Client Protocol."
   - Refinement: "Pi and OpenCode are offered on **local** backends only … OpenHands Cloud runs only Claude Code, Codex, and Gemini CLI"; the agent choice "is stored per backend". Subscription logins take priority over API keys ([ACP Agents](https://docs.openhands.dev/openhands/usage/agent-canvas/acp-agents.md)). 🟢
2. **`src/security.md` § Orchestration platforms → comparison guidance**
   - Book: "**Several agent products side by side:** Warp Oz, OpenHands or Tembo."
   - Addition: JetBrains Air (with Air Governance, GA 22 Oct 2026) and GitLab Duo Agent Platform external agents (Claude Code, Codex in CI/CD) also run several vendors' agents; Coder via ACP sub-agents (experimental). 🟢
3. **`src/security.md` § Orchestration platforms → Coder**
   - Book: Claude Code, Codex and others can run "experimentally, as sub-agents, whose permission requests are then approved automatically."
   - Addition: ACP sub-agents use "the harness's credentials, independently of the providers configured for Coder Agents" and "don't inherit the chat's MCP servers" — so Coder's organisation-level model and MCP policy does not apply to them ([ACP sub-agents](https://coder.com/docs/coder-agents/acp-subagents)). 🟢
4. **`src/security.md` § Audit Logs → Standards and compliance**
   - Book: "The **OpenTelemetry GenAI semantic conventions** define typed spans …" (no status given).
   - Addition: still **Development** status; moved to the separate `semantic-conventions-genai` repository; first tagged release v0.1.0 on 21 Nov 2026 with a `-dev` schema URL ([repo](https://github.com/open-telemetry/semantic-conventions-genai)). 🟢
   - Book: "**EU AI Act Article 12** requires high-risk AI systems to **automatically** record events …"
   - Addition: under the Digital Omnibus on AI, high-risk obligations for Annex III systems apply from **2 December 2027** and for Annex I systems from **2 August 2028** ([Gibson Dunn](https://www.gibsondunn.com/eu-ai-act-omnibus-agreement)) 🟡.
5. **`src/agentic-coding-harnesses.md` line ~182 (ACP)**
   - Book: "ACP connects code editors to the AI agents themselves."
   - Addition: ACP is governed jointly by Zed and JetBrains under an interim model (not AAIF); the ACP Registry lists 45 distinct agents as of 19 Dec 2026, including Claude Agent, Codex, GitHub Copilot, Gemini CLI, Junie, Kiro CLI, Cursor, Devin, GitLab Duo, OpenCode, goose; it is also used by orchestrators (OpenHands, Coder, JetBrains Air), not only editors. 🟢
6. **`src/agentic-coding-harnesses.md` line 38 (Goose)** — "now governed under the Linux Foundation's Agentic AI Foundation" is **correct** (founding project, 9 Dec 2025). The arXiv claim of an April 2026 donation is wrong (see § 3.1).
7. **Book has no mention of** Agent Skills/AGENTS.md being AAIF projects, Agent Plugins, Open Responses, Agent Router, JetBrains Air Governance, GitLab external agents, the Claude apps gateway, or Claude Code reading AGENTS.md natively. Not corrections — gaps.
8. **Corroboration of an existing Research Note:** the book says the Cursor → Grok Build rename "is known from press reports". Atlassian's own Jira agents page now lists "**Grok Build (Cursor)**" ([Jira agents](https://www.atlassian.com/software/jira/agents)) and the ACP registry lists a "Grok Build" agent — independent corroboration. 🟢

---

## Synthesis

**Direct answer (🔵 inference from the evidence above):** No. As of 19 December 2026 there is **no single management tool** that combines most FOSS and commercial agentic-coding tools across the whole SDLC, lets each project pick its harness, model, tools and sandbox freely, and runs its own control plane on the customer's infrastructure. The market has split into three kinds of "control plane", each covering one part:

1. **SDLC suites with agent marketplaces** (GitLab Duo Agent Platform, GitHub Agent HQ, Atlassian Jira Automation, Harness). They span planning → CI/CD → security, and accept a few named third-party agents. The pluggability ends at a short partner list, and third-party agents usually call their vendor's cloud model (GitLab: external agents "Not available on GitLab Duo with self-hosted models"). GitLab is the strongest here: it is self-hostable, enables agents per project, defines custom agents in YAML, and since 19.5 even ingests local Claude Code/OpenCode/Cursor/Codex sessions into an AI Governance dashboard.
2. **Neutral agent orchestrators** (OpenHands, Coder, Tembo; Warp with a vendor-held control plane; newly the MIT LiteLLM Agent Control Plane). They run many harnesses and any model, increasingly through **ACP**. They are self-hostable (OpenHands, Coder air-gapped, Tembo Enterprise), but they cover the coding loop, not deploy/operate. Their per-project unit (Coder template, `.openhands/` + backend, Tembo project) does not yet carry an "allowed harness/model/tool" policy that also binds the foreign harness (Coder's ACP sub-agents bypass its model and MCP policy).
3. **Cross-vendor governance consoles and gateways** (JetBrains Air Governance; Claude apps gateway; LiteLLM, agentgateway, Agent Router, Kong, TrueFoundry, Portkey/Palo Alto). They set approved agents, models, MCP servers and budgets per **group/team**, and route per team. Air Governance is the product that most literally matches "manage which AI agents, models, and providers your teams use" across vendors. It is hosted, group-based rather than per project, and covers only development surfaces.

**Closest reference architecture today (🔵 a composite, not a product):**

```
Per-project policy (in the repo or the platform's config)
  │  e.g. classification=confidential, residency=EU, allowed harnesses, allowed MCP servers
  ▼
Orchestrator / control plane, self-hosted ............ OpenHands or Coder (or Tembo Enterprise)
  │  project unit: Coder template / .openhands + backend / Tembo project
  │  harness seam: ACP (Claude Agent, Codex, Gemini CLI, OpenCode, Pi, Junie, …)
  ▼
Sandbox per session ................................... template VM/pod, agent-sandbox CRD, OpenSandbox; OCI + devcontainer.json
  │  egress allow-list + proxy-injected secrets (see src/security.md)
  ▼
Gateway layer (fail-closed per team/project) .......... LiteLLM / agentgateway / Agent Router (models + MCP),
  │                                                      or the vendor gateway (Claude apps gateway) for one vendor
  ├─► confidential → local/self-hosted models (OpenAI-compatible / Open Responses)
  └─► normal → EU-region cloud endpoints (Bedrock, Agent Platform, Foundry, Anthropic/OpenAI)
Portable repo content ................................. AGENTS.md, Agent Skills (SKILL.md), MCP server definitions
Telemetry ............................................. OTLP with OTel GenAI semconv (still Development)
SDLC hooks ............................................ GitLab/GitHub/Jira triggers and CI jobs calling the orchestrator API
```

With this composite, the following become swappable per project: the model (gateway + OpenAI-compatible/Open Responses), the tools (MCP), the instructions and skills (AGENTS.md, SKILL.md), the environment (OCI/devcontainer), and — via ACP — the harness. The following stay **locked**:

- the orchestrator itself, with its project and policy model;
- each harness's own policy format (`managed-settings.json`, `requirements.toml`, …) and plugin format;
- subscription terms (Anthropic allows only the unmodified Claude Code binary with a personal subscription; OpenAI's "Sign in with ChatGPT" is broader);
- cloud-agent features and memory stores;
- audit and evaluation data, until OTel GenAI semconv stabilises.

**What would close the gap (🔵):**

- a stable remote ACP transport, so that cloud agents can also be swapped;
- a shared, harness-neutral policy schema (the ACaC research proposal points this way) that orchestrators compile into each harness's managed settings and into gateway rules;
- ACP moving to a neutral foundation, as its governance page announces;
- convergence of plugin packaging (Agent Plugins vs Claude Code plugins);
- stable OTel GenAI conventions, so that audit trails are portable.

**Practical recommendation for per-project choice (🔵):** Treat the **gateway** (models + MCP, fail-closed per team/project) and the **sandbox/egress layer** as the enforcement points that you own. Treat the orchestrator as a replaceable convenience. Keep everything project-specific in open formats inside the repository: AGENTS.md, SKILL.md, MCP server lists, the devcontainer/OCI definition, and a policy file. Then a change of orchestrator or harness costs reconfiguration, not a rewrite. For air-gapped or strictly confidential projects, the evidence supports only Coder (documented air-gap) or GitLab Self-Managed with an offline licence and GitLab's own agents, combined with local models. OpenHands is a likely candidate, but without an air-gap guide.

---

## Sources

1. https://about.gitlab.com/press/releases/2026-01-15-gitlab-announces-duo-agent-platform-general-availability/
2. https://docs.gitlab.com/administration/gitlab_duo_self_hosted/
3. https://docs.gitlab.com/user/duo_agent_platform/agents/external/
4. https://docs.gitlab.com/user/ai-governance/externally-connected-agents/
5. https://docs.github.com/en/copilot/concepts/agent-capabilities/about-agents/about-third-party-coding-agents
6. https://github.blog/news-insights/product-news/welcome-home-agents/
7. https://github.blog/2026-02-04-pick-your-agent-use-claude-and-codex-on-agent-hq/
8. https://docs.github.com/en/enterprise-cloud@latest/copilot/reference/enterprise-administrators/mcp-private-registry-enforcement
9. https://www.atlassian.com/blog/development/scale-agent-impact-with-jira-automation
10. https://www.atlassian.com/software/jira/agents
11. https://www.atlassian.com/blog/company-news/claude-agent-for-jira
12. https://www.harness.io/press-and-news/harness-acquires-augment-code
13. https://www.harness.io/blog/harness-acquires-augment-code-cosmos
14. https://thenewstack.io/harness-augment-cosmos-acquisition/
15. https://blog.jetbrains.com/blog/2026/10/22/air-governance-manage-ai-agents-access-and-spend-throughout-your-organization/
16. https://blog.jetbrains.com/blog/2026/03/24/introducing-jetbrains-central-an-open-system-for-agentic-software-development/
17. https://www.infoworld.com/article/4149535/new-jetbrains-platform-manages-ai-coding-agents.html
18. https://blog.jetbrains.com/air/2026/03/12/air-launches-as-public-preview/
19. https://blog.jetbrains.com/ai/2026/10/air-in-ides-eap/
20. https://kilo.ai/open
21. https://kilo.ai/enterprise
22. https://cloud.google.com/blog/products/ai-machine-learning/introducing-gemini-enterprise-agent-platform
23. https://www.theregister.com/2026/04/22/google_enterprise/
24. https://aws.amazon.com/about-aws/whats-new/2026/03/policy-amazon-bedrock-agentcore-generally-available
25. https://aws.amazon.com/blogs/security/why-policy-in-amazon-bedrock-agentcore-chose-cedar-for-securing-agentic-workflows/
26. https://devblogs.microsoft.com/foundry/hosted-agents-build26/
27. https://devblogs.microsoft.com/foundry/agent-service-build2026/
28. https://developer.microsoft.com/blog/securing-mcp-a-control-plane-for-agent-tool-execution/
29. https://traccia.ai/blog/top-ai-agent-control-planes/
30. https://www.meticulousresearch.com/meticulous-next/ai-agent-governance-the-next-control-layer-for-enterprises
31. https://www.datarobot.com/blog/agentic-ai-enterprise-deployment-architecture/
32. https://www.snowflake.com/en/artificial-intelligence/ai-governance/control-plane/
33. https://coder.com/docs/coder-agents/models
34. https://coder.com/docs/coder-agents/platform-controls
35. https://coder.com/docs/coder-agents/acp-subagents
36. https://coder.com/docs/templates/extending-templates/sandbox-agents
37. https://coder.com/docs/workspaces/devcontainers
38. https://docs.openhands.dev/llms.txt
39. https://docs.openhands.dev/openhands/usage/customization/repository.md
40. https://docs.openhands.dev/openhands/usage/agent-canvas/acp-agents.md
41. https://docs.tembo.io/llms.txt
42. https://docs.tembo.io/index.md
43. https://docs.tembo.io/features/projects.md
44. https://docs.tembo.io/features/models.md
45. https://github.com/LiteLLM-Labs/litellm-agent-control-plane
46. https://www.marktechpost.com/2026/05/16/meet-litellm-agent-platform-a-kubernetes-based-self-hosted-infrastructure-layer-for-isolated-agent-sandboxes-and-persistent-session-management-in-production/
47. https://docs.litellm.ai/docs/harness
48. https://docs.litellm.ai/docs/harness/supported
49. https://github.com/kubernetes-sigs/agent-sandbox
50. https://github.com/preset-io/agor
51. https://www.linuxfoundation.org/press/linux-foundation-announces-the-formation-of-the-agentic-ai-foundation
52. https://techcrunch.com/2025/12/09/openai-anthropic-and-block-join-new-linux-foundation-effort-to-standardize-the-ai-agent-era/
53. https://www.infoq.com/news/2025/12/agentic-ai-foundation
54. https://itsfoss.com/news/agentic-ai-foundation-launch/
55. https://aaif.io/news/
56. https://aaif.io/news/agentic-ai-foundation-announces-four-new-projects
57. https://aaif.io/blog/a2a-joins-aaif
58. https://aaif.io/blog/agent-router-joins-aaif
59. https://tetrate.io/blog/agent-router-joins-aaif
60. https://agentgateway.dev/blog/2026-06-04-agentgateway-joins-aaif/
61. https://www.solo.io/blog/agentgateway-joins-aaif-as-an-open-gateway-for-agentic-ai-infrastructure
62. https://itbrief.com.au/story/agentic-ai-foundation-adds-agentgateway-as-hosted-project
63. https://agentgateway.dev/docs/
64. https://arxiv.org/pdf/2609.00006
65. https://modelcontextprotocol.io/specification/2026-07-28/changelog.md
66. https://aaif.io/blog/mcp-2026-07-28-whats-changing-and-how-to-migrate
67. https://claude.com/blog/bringing-mcp-2026-07-28-to-claude
68. https://theregister.com/ai-and-ml/2026/07/29/mcp-gets-an-enterprise-makeover/5280027
69. https://modelcontextprotocol.io/registry/about
70. https://registry.modelcontextprotocol.io/v0.1/servers
71. https://agentclientprotocol.com/
72. https://agentclientprotocol.com/community/governance.md
73. https://agentclientprotocol.com/get-started/clients.md
74. https://cdn.agentclientprotocol.com/registry/v1/latest/registry.json
75. https://github.com/agentclientprotocol/agent-client-protocol
76. https://zed.dev/blog/acp-registry
77. https://blog.jetbrains.com/ai/2026/01/acp-agent-registry/
78. https://agents.md/
79. https://github.com/agentsmd/agents.md
80. https://code.claude.com/docs/en/memory
81. https://agentskills.io/
82. https://github.com/agentskills/agentskills
83. https://www.anthropic.com/news/donating-agent-skills-to-the-agentic-ai-foundation
84. https://code.claude.com/docs/en/skills
85. https://agent-plugins.org/
86. https://thenextweb.com/news/openai-agent-plugins-open-standard-skills-mcp
87. https://code.claude.com/docs/en/plugins-reference
88. https://www.openresponses.org/
89. https://github.com/openresponses/openresponses
90. https://www.infoq.com/news/2026/02/openai-open-responses
91. https://simonwillison.net/b/9247
92. https://github.com/open-telemetry/semantic-conventions-genai
93. https://opentelemetry.io/docs/specs/semconv/gen-ai/
94. https://dev.to/azena-ai/opentelemetrys-genai-semantic-conventions-are-not-stable-yet-heres-what-actually-shipped-in-2026-3mke
95. https://greptime.com/blogs/2026-05-09-opentelemetry-genai-semantic-conventions
96. https://containers.dev/supporting.html
97. https://www.thoughtworks.com/radar/tools/dev-containers
98. https://docs.litellm.ai/docs/proxy/tag_routing
99. https://docs.litellm.ai/docs/proxy/team_based_routing
100. https://www.globenewswire.com/news-release/2026/03/24/3261574/0/en/Portkey-s-Gateway-is-Now-Fully-Open-Source-Processing-over-1-Trillion-Tokens-Every-Day.html
101. https://thenewstack.io/palo-alto-portkey-ai-gateway/
102. https://tetrate.io/learn/ai/portkey-palo-alto-acquisition
103. https://konghq.com/blog/product-releases/kong-agent-gateway
104. https://konghq.com/company/press-room/press-release/kong-ai-gateway-now-supports-agent-to-agent-traffic-becoming-the-most-comprehensive-ai-gateway-for-the-agentic-era
105. https://www.truefoundry.com/press-room/truefoundrys-ai-gateway-helps-companies-meet-global-data-residency-requirements
106. https://truefoundry.com/blog/claude-code-governance-with-ai-gateway
107. https://code.claude.com/docs/en/claude-apps-gateway
108. https://code.claude.com/docs/en/settings
109. https://developers.openai.com/codex/enterprise/managed-configuration
110. https://arxiv.org/abs/2612.03493
111. https://www.gibsondunn.com/eu-ai-act-omnibus-agreement
112. https://www.cuatrecasas.com/en/global/intellectual-property/art/council-eu-approves-digital-omnibus-ai
113. https://www.orrick.com/ja-JP/Insights/2026/07/EU-AI-Act-Update-Digital-Omnibus-Finalizes-8-Compliance-Changes
114. https://www.loyensloeff.com/fr/insights/news--events/news/eu-ai-act-key-amendments-adopted-under-digital-omnibus-package/
115. https://digital-strategy.ec.europa.eu/en/faqs/ai-literacy-questions-answers
116. https://www.nist.gov/caisi/ai-agent-standards-initiative
117. https://nist.gov/news-events/news/2026/02/announcing-ai-agent-standards-initiative-interoperable-and-secure
118. https://code.claude.com/docs/en/legal-and-compliance
119. https://www.theregister.com/2026/02/20/anthropic_clarifies_ban_third_party_claude_access
120. https://help.openai.com/en/articles/20001542-using-your-chatgpt-plan-in-other-apps-and-sites
121. https://developers.openai.com/siwc/quickstart
