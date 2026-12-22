# Vendor-Neutral Toolchains

This book describes many tools for agentic coding: harnesses, model gateways, sandboxes, orchestration platforms and quality tools. Some are open source and some are commercial services; some run on premises and some only in a vendor's cloud. A team that uses several of them soon asks whether one management tool can combine them, so that each project can choose its own tools according to its requirements (privacy, data residency, compliance) without being locked in to one vendor.

The short answer, as of December 2026, is **no**. No single product spans most of the software development lifecycle (SDLC), lets each project choose its harness, model, tools and sandbox freely, and runs its own control plane on the customer's infrastructure. The market offers three kinds of partial control plane instead. Each covers one part of the problem. The rest of the gap can be closed with open standards and a layered architecture in which each layer can be replaced.

This chapter describes:

* [why the question arises](#one-contract-per-tool) and what a solution would have to do,
* [the three kinds of control plane](#three-kinds-of-control-plane) that exist today,
* [the open standards](#the-seams-open-standards) that make individual layers replaceable,
* [how per-project requirements can be expressed and enforced](#per-project-policy),
* [a reference architecture](#a-reference-architecture) built from these parts, with [GitLab Self-Managed](#example-gitlab-self-managed-as-the-control-plane) as a worked example, and
* [the lock-in that remains](#remaining-lock-in) even with that architecture.

Research Note: this chapter reflects one research pass from 19 December 2026. Nearly all product statements come from the vendors' own documentation and announcements; no product was installed or tested. Products in this area are renamed, acquired or discontinued within months, so check the linked pages before you decide.

## One contract per tool

JetBrains described the problem from its own experience: ["each tool comes with its own contract, dashboard, and admin settings"](https://blog.jetbrains.com/blog/2026/10/22/air-governance-manage-ai-agents-access-and-spend-throughout-your-organization/), and its first usage report across all AI vendors "took four days to compile by hand". The same fragmentation affects every other aspect of the toolchain: each harness has its own instruction files, its own policy format, its own plugin format and its own way of logging.

A management tool that solves this must meet three requirements at the same time:

1. **SDLC breadth.** It covers most phases: requirements and specification, coding, review, testing, CI/CD, deployment and operation.
2. **Open choice per project.** Each project can select the harness (Claude Code, Codex, Gemini CLI, OpenCode, …), the model provider including self-hosted models, the MCP tools and the sandbox.
3. **A control plane on your own infrastructure.** For confidential or air-gapped projects, the platform that schedules agents and stores their sessions must run in the customer's network. As [Security § Orchestration platforms](./security.md#orchestration-platforms) shows, "self-hosted" often covers only the execution of commands, while prompts, file excerpts and command output still reach the vendor.

## Three kinds of control plane

The products that call themselves a control plane for coding agents fall into three groups. Each group meets at most two of the three requirements.

```mermaid
flowchart LR
    subgraph S["SDLC suites"]
      direction TB
      S1["<b>Examples</b><br/>GitLab, GitHub,<br/>Atlassian Jira, Linear,<br/>Harness"]
      S2["<b>Strength</b><br/>covers most of the SDLC"]
      S3["<b>Limit</b><br/>mostly short partner lists;<br/>partner agents use<br/>their vendors' clouds"]
      S1 ~~~ S2 ~~~ S3
    end
    subgraph N["Neutral orchestrators"]
      direction TB
      N1["<b>Examples</b><br/>OpenHands, Coder, Tembo,<br/>LiteLLM Agent<br/>Control Plane"]
      N2["<b>Strength</b><br/>many harnesses,<br/>any model,<br/>mostly self-hostable"]
      N3["<b>Limit</b><br/>coding loop only"]
      N1 ~~~ N2 ~~~ N3
    end
    subgraph G["Consoles and gateways"]
      direction TB
      G1["<b>Examples</b><br/>JetBrains Air Governance,<br/>model and MCP gateways"]
      G2["<b>Strength</b><br/>cross-vendor policies<br/>and budgets"]
      G3["<b>Limit</b><br/>per group or team, not per<br/>project; no execution"]
      G1 ~~~ G2 ~~~ G3
    end
    S ~~~ N ~~~ G
```

### SDLC suites with agent marketplaces

The large DevOps platforms own the repository, the issue tracker or the pipeline, and therefore cover most of the lifecycle. They have opened up to agents from other vendors, but mostly only to a short list of partners. Linear, with an open Agent API, is the exception.

* **GitLab Duo Agent Platform** ([generally available since 15 January 2026](https://about.gitlab.com/press/releases/2026-01-15-gitlab-announces-duo-agent-platform-general-availability/)) comes closest to the requirements. [External agents](https://docs.gitlab.com/user/duo_agent_platform/agents/external/) such as Claude Code and Codex run as CI/CD jobs, are started by mentions in issues and merge requests or by events such as "merge request created", and are enabled **per project**; custom external agents are defined in YAML. GitLab's own agents can use self-hosted models, even without any connection to GitLab's cloud, and an AI Governance dashboard also collects the sessions of Claude Code, OpenCode, Cursor and Codex running on developers' computers. Whether data stays in the customer's network depends on the kind of agent; see [Example: GitLab Self-Managed as the control plane](#example-gitlab-self-managed-as-the-control-plane).
* **GitHub** advertised Agent HQ as ["Any agent, any way you work"](https://github.blog/news-insights/product-news/welcome-home-agents/). In the current documentation, this means two [third-party agents](https://docs.github.com/en/copilot/concepts/agent-capabilities/about-agents/about-third-party-coding-agents), Claude and Codex, in public preview on GitHub.com. The agent policies do not apply to local agents in VS Code.
* **Atlassian** calls Jira Automation ["an open control plane for AI coding agents"](https://www.atlassian.com/blog/development/scale-agent-impact-with-jira-automation). Jira can [assign work](https://www.atlassian.com/software/jira/agents) to Claude, Grok Build (formerly Cursor), GitHub Copilot, Devin, its own Rovo Dev agent and others, and logs each invocation in its audit trail. The openness is at the issue-tracker level: each agent still runs in its own vendor's cloud.
* **Linear** opened its issue tracker to agents with an [Agent API](https://linear.app/developers/agents) in [May 2025](https://linear.app/changelog/2025-05-20-linear-for-agents). An administrator installs an agent as an app user and chooses the teams it can access. When an issue is delegated to an agent, the agent becomes the issue's *delegate*, and the human assignee [stays responsible](https://linear.app/docs/assigning-issues.md). Linear's directory lists [44 agent integrations](https://linear.app/integrations/agents) (December 2026), among them Codex, Grok Build (still listed as Cursor), GitHub Copilot, Devin, Factory, Warp and Tembo. Triage rules can route issues to a specific agent per team. Since December 2026, [Workbench](https://linear.app/workbench) shows the sessions of all these agents in one view. As with Jira, each third-party agent still runs in its own vendor's cloud. Like Atlassian with Rovo Dev, Linear also runs a coding agent of its own; see [Security § Linear](./security.md#linear).
* **Harness** bought the Cosmos agent platform from Augment Code in [October 2026](https://www.harness.io/press-and-news/harness-acquires-augment-code) and connects it with its delivery, security-testing and cost agents. This covers the delivery half of the lifecycle. A self-managed Cosmos was not found.

### Neutral agent orchestrators

The neutral orchestrators are described in detail, including their isolation and handling of secrets, in [Security § Orchestration platforms](./security.md#orchestration-platforms). In this context, what matters is how they let a project choose its parts:

* **[OpenHands](https://docs.openhands.dev/openhands/usage/agent-canvas/acp-agents.md)** (MIT) runs its own agent and, through the [Agent Client Protocol](./agentic-coding-harnesses.md#agent-client-protocol-acp), Claude Code, Codex and Gemini CLI, plus Pi and OpenCode on local backends. The agent choice is stored per backend; repository-specific setup, skills and hooks live in a [`.openhands/` directory](https://docs.openhands.dev/openhands/usage/customization/repository.md) in the repository. The whole platform can be self-hosted.
* **[Coder](https://coder.com/docs/coder-agents/platform-controls)** (AGPL core) defines each workspace type as a Terraform template, which also sets isolation and egress. Models and MCP servers are configured per organisation and enforced on the server: "A setting that a user can change is a preference, not a policy." Coder runs air-gapped. Other vendors' harnesses run as experimental [ACP sub-agents](https://coder.com/docs/coder-agents/acp-subagents), which use their own credentials and do not inherit the organisation's MCP servers, so Coder's policies do not bind them.
* **[Tembo](https://docs.tembo.io/features/projects.md)** (closed source) is "harness and model agnostic". A *project* combines repositories, a setup script, environment variables and default instructions, and administrators can require that no session runs without one. The control plane can be self-hosted with an Enterprise licence.
* The **[LiteLLM Agent Control Plane](https://github.com/LiteLLM-Labs/litellm-agent-control-plane)** (MIT, early stage) is a new open-source entrant from the LiteLLM team. It calls OpenCode, Hermes, Claude Managed Agents, the Cursor Agents API and Deep Agents through one API, with sessions, schedules and memory, and runs with Docker Compose.

These products cover the coding loop well: an issue, a webhook or a schedule starts an agent, and the result is a pull request. They do not cover deployment or operation, and they reach the rest of the lifecycle only through triggers and MCP tools.

### Governance consoles and gateways

The third group manages access and spending across vendors without running the agents.

* **JetBrains Air Governance** (formerly JetBrains Central, [generally available since 22 October 2026](https://blog.jetbrains.com/blog/2026/10/22/air-governance-manage-ai-agents-access-and-spend-throughout-your-organization/)) matches the question most literally. Administrators define which agents are approved (Claude Agent, Codex, Gemini CLI, Junie and other ACP agents), manage model providers with central bring-your-own-key (JetBrains AI, OpenAI, Anthropic, Amazon Bedrock, Google Vertex AI), configure company-wide MCP servers, and set credit limits. Policies combine providers, models, agents and limits "for different groups of users": per group, not per project. No on-premises version was found, and the scope is the development surfaces (IDE, CLI, web, mobile), not CI/CD or operation.
* **Model and MCP gateways** such as [LiteLLM](./local-models.md#litellm--langfuse), agentgateway, Agent Router (formerly Envoy AI Gateway), Kong and TrueFoundry route requests and enforce allow-lists per team. Anthropic's [Claude apps gateway](https://code.claude.com/docs/en/claude-apps-gateway), which ships inside the `claude` binary, maps identity-provider groups to model allow-lists, managed settings and upstream providers, but only for Claude. The security aspects of gateways are covered in [Security § Model gateway or injecting egress proxy?](./security.md#model-gateway-or-injecting-egress-proxy).

### Comparison

| Product | SDLC phases | Other vendors' agents | Self-hosted models | Control plane on customer infrastructure | Licence |
|---|---|---|---|---|---|
| **GitLab Duo Agent Platform** | plan, code, review, CI, security | Claude Code, Codex, Amazon Q, Gemini, custom YAML agents | own agents only | yes; offline possible for own agents | open core, Duo paid |
| **GitHub Agent HQ** | issue → PR, review, security scan | Claude, Codex (preview) | no, for partner agents | no | closed |
| **Atlassian Jira + Rovo Dev** | issue → cloud agent → PR | Claude, Grok Build, Copilot, Devin and others | not documented | not documented | closed |
| **Linear + Linear Code** | issue → cloud agent → PR, review | Codex, Grok Build, Copilot, Devin, Factory, Warp, Tembo and others | not documented; own agent with BYOK to providers or a gateway | no | closed |
| **Harness + Cosmos** | code, CI/CD, security, cost | "other AI coding tools" alongside | not verified | Cosmos: not found | closed |
| **JetBrains Air Governance** | development surfaces | Claude Agent, Codex, Gemini CLI, Junie, ACP agents | BYOK to cloud providers | not found | closed |
| **OpenHands** | code, review, automations | Claude Code, Codex, Gemini CLI, Pi, OpenCode | yes | yes | MIT; Enterprise commercial |
| **Coder** | code; chats started via API or CI | as CLIs or ACP sub-agents (experimental) | yes (OpenAI-compatible) | yes, also air-gapped | AGPL core |
| **Tembo** | code, review, automations | Claude Code, Codex, Cursor, Amp, OpenCode, Pi and others | via BYOK to cloud providers | yes (Enterprise) | closed |
| **LiteLLM Agent Control Plane** | agent runs and schedules | OpenCode, Hermes, Claude Managed Agents, Cursor Agents API, Deep Agents | via the LiteLLM gateway | yes | MIT |

Research Note: the Harness statement that other coding tools can be used alongside its agents comes from a single secondary source. Microsoft Foundry, Amazon Bedrock AgentCore and Google's Gemini Enterprise Agent Platform were also examined; they are control planes for building enterprise agents on one hyperscaler, not for running coding harnesses per project, and are therefore not in the table. IBM watsonx Orchestrate and Red Hat's offerings were not researched.

## The seams: open standards

A layered toolchain stays replaceable only where two layers meet through an open interface, a *seam*. Where the interface is vendor-specific, replacing either side means rewriting the integration.

### The Agentic AI Foundation

Most of these standards now have a common home. The Linux Foundation [formed the **Agentic AI Foundation (AAIF)**](https://www.linuxfoundation.org/press/linux-foundation-announces-the-formation-of-the-agentic-ai-foundation) on 9 December 2025 with three founding projects: MCP (from Anthropic), goose (from Block) and AGENTS.md (from OpenAI). As of [22 October 2026](https://aaif.io/news/agentic-ai-foundation-announces-four-new-projects), it hosts ten projects: A2A, Agent Router, agentgateway, AGENTS.md, goose, MCP, Agent Skills, Open Responses, OpenEnv and OpenSandbox.

The **Agent Client Protocol (ACP)**, the standard that matters most for replacing a harness, is **not** an AAIF project. It is governed jointly by Zed and JetBrains under an [interim model](https://agentclientprotocol.com/community/governance.md), with the stated aim of moving to an independent foundation. See [Agentic Coding Harnesses § Agent Client Protocol (ACP)](./agentic-coding-harnesses.md#agent-client-protocol-acp).

### What each standard makes replaceable

| Standard | Seam | Steward | Status (December 2026) | What becomes replaceable | What stays vendor-specific |
|---|---|---|---|---|---|
| **[MCP](./agentic-coding-harnesses.md#what-is-mcp)** | agent ↔ tools and data | AAIF | revision [2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28/changelog.md); supported by all major harnesses | tool integrations | allow-lists and credentials per client or gateway |
| **ACP** | client or orchestrator ↔ agent | Zed + JetBrains | protocol v1; [registry](https://cdn.agentclientprotocol.com/registry/v1/latest/registry.json) with 45 agents; remote transport "a work in progress" | the harness under one user interface or orchestrator | the harness's configuration, login and permissions |
| **[A2A](https://aaif.io/blog/a2a-joins-aaif)** | agent ↔ agent | AAIF | v1.0 (March 2026) | delegation between agent frameworks | not used for selecting coding harnesses |
| **[AGENTS.md](https://agents.md/)** | instructions in the repository | AAIF | plain Markdown; "over 60k open-source projects" | one instruction file for most harnesses | precedence rules and rules directories |
| **[Agent Skills](https://agentskills.io/)** (`SKILL.md`) | packaged procedures | AAIF | specification with six frontmatter fields | skill content | install paths and vendor extensions |
| **[Agent Plugins](https://agent-plugins.org/)** (`plugin.json`) | bundle of skills, MCP servers and hooks | Amazon, Cursor, Microsoft, OpenAI, Vercel | 1.0 (August 2026) | plugin packaging for its supporters | Claude Code has its own plugin format |
| **[Open Responses](https://www.openresponses.org/)** | client ↔ model API | AAIF | specification with acceptance tests | model provider, for its implementers | Anthropic and Google are not listed as implementers |
| **OpenAI-compatible Chat Completions** | client ↔ model API | none (de facto) | de facto | model endpoint | differences in tool calling and reasoning fields |
| **[OpenTelemetry GenAI semantic conventions](https://github.com/open-telemetry/semantic-conventions-genai)** | telemetry of model, agent and tool calls | OpenTelemetry (CNCF) | Development; v0.1.0 (21 November 2026) | observability backend | attribute names can still change |
| **[Dev Container spec](https://containers.dev/)**, OCI images | workspace definition | containers.dev; OCI | stable | environment definition | isolation, egress and secrets |

Three details in this table limit what the standards achieve today:

* **Instructions have converged, plugins have not.** AGENTS.md is read by nearly all harnesses, and Claude Code [reads it natively since v2.1.277](https://code.claude.com/docs/en/memory) when no `CLAUDE.md` exists; if both exist, it reads only `CLAUDE.md` by default. Skills share one format, although [Claude Code's own extensions](https://code.claude.com/docs/en/skills) work only in Claude Code. For plugins, Agent Plugins and Claude Code's [`.claude-plugin/plugin.json`](https://code.claude.com/docs/en/plugins-reference) are two separate formats.
* **There is no single model API.** Claude Code speaks the Anthropic Messages API, Codex the OpenAI Responses API, and many local servers the OpenAI Chat Completions API. A neutral model layer therefore still needs a translating gateway.
* **Replacing cloud agents is not standardised yet.** ACP connects local agent processes. Because its remote transport is unfinished, orchestration of cloud agents across vendors still goes through vendor APIs (Claude Managed Agents, Cursor Agents API, assignment in GitHub or Jira).

Research Note: the number of platforms that support Agent Skills differs widely between sources ("16+" in a third-party guide, ">70" in [Anthropic's announcement](https://www.anthropic.com/news/donating-agent-skills-to-the-agentic-ai-foundation)); only the vendor figure is primary.

## Per-project policy

Choosing tools per project only helps if the choice is enforced. A project's requirements — for example "confidential, EU only, no cloud model, only these MCP servers" — must become configuration that the platform cannot silently ignore.

### Where per-project settings live today

| Layer | Mechanism | Granularity |
|---|---|---|
| Environment, isolation, egress | Coder Terraform template, `devcontainer.json`, OCI image | per template or repository |
| Environment and instructions | Tembo project; `.openhands/` directory; AGENTS.md | per project or repository |
| External agents | GitLab custom agent YAML, enabled per project | per project |
| Approved agents | JetBrains Air Governance; GitHub agent policies | per group or organisation |
| Allowed models and providers | Coder organisation settings; Claude apps gateway per identity-provider group; LiteLLM tags per team | per organisation, group or team |
| Allowed MCP servers | Codex `requirements.toml`; Claude Code `managed-settings.json`; organisation-level MCP in Coder and Air Governance | per machine or organisation |
| Single tool calls | Cedar policies in [Amazon Bedrock AgentCore](https://aws.amazon.com/blogs/security/why-policy-in-amazon-bedrock-agentcore-chose-cedar-for-securing-agentic-workflows/) (default-deny); Microsoft's [Agent Governance Toolkit](https://developer.microsoft.com/blog/securing-mcp-a-control-plane-for-agent-tool-execution/) (YAML, Rego or Cedar, preview) | per gateway or tool |

The table shows the main gap: **there is no shared policy schema across harnesses**. [Codex managed configuration](https://developers.openai.com/codex/enterprise/managed-configuration) and [Claude Code managed settings](https://code.claude.com/docs/en/settings) express similar concepts — allowed models, allowed MCP servers, sandbox and approval modes — in different files and formats. A neutral orchestrator would have to translate one project policy into each harness's format, or enforce it outside the harness, at the gateway and in the sandbox. A research proposal, [Agent Control as Code](https://arxiv.org/abs/2612.03493) (December 2026), describes one declaration compiled into several enforcement points such as Cedar rules, but no product implements this for coding harnesses yet.

Two further gaps affect enforcement:

* **Agents that bypass the orchestrator.** Coder's ACP sub-agents use their own credentials and do not inherit Coder's MCP servers. In OpenHands, a harness that is signed in to a personal subscription uses that login instead of an API key in the environment, so a corporate gateway configured through the API key is bypassed.
* **Fail-open defaults.** See the next section.

### Routing per project must fail closed

[Data-classification routing](./hybrid-setups.md#data-classification-routing) sends confidential requests to a local model and others to the cloud. In LiteLLM, this is done with [tags](https://docs.litellm.ai/docs/proxy/tag_routing) on deployments and requests; binding tags to teams is an Enterprise feature. The option `allow_fail_open` lets a request fall through to the default deployments when the tagged ones are unavailable, so "the ban is treated as advisory rather than failing the request". For a confidential project, that default pool may be a cloud model.

```mermaid
flowchart LR
    R["Request from<br/>confidential project"] --> G{"Gateway"}
    G -->|"tag: confidential"| L["Local model"]
    L -.->|"unavailable"| D{"Fail-open<br/>configured?"}
    D -->|"yes"| C["Default pool:<br/>cloud model ✗"]
    D -->|"no"| E["Error ✓"]
```

A per-project routing rule is only a policy if it fails closed: the project's key must not reach any cloud deployment, `allow_fail_open` must not be set, and fallbacks must point only to other local deployments. The same consideration applies to harness policies. According to the Codex documentation, Codex continues without the managed requirements layer if no valid cached policy exists and the policy fetch fails.

Research Note: the fail-open behaviour of Codex was seen only in a search snippet of the Codex documentation, and the precedence order of managed policy sources differs between versions of that documentation.

### Compliance requirements

Regulation pushes towards auditable, per-project records rather than towards specific tools:

* **EU AI Act.** The Digital Omnibus on AI moved the obligations for high-risk systems to [**2 December 2027** for Annex III systems and **2 August 2028** for Annex I systems](https://www.gibsondunn.com/eu-ai-act-omnibus-agreement); the obligations for general-purpose AI models apply unchanged since 2 August 2025, and the AI literacy duty in Article 4 was softened to supporting AI literacy. For coding agents that build ordinary software, AI literacy is the immediately relevant duty; teams that build high-risk systems need the logging described in [Security § Audit Logs](./security.md#audit-logs). Platforms with exportable audit logs and OpenTelemetry telemetry make this easier.
* **NIST** launched an [AI Agent Standards Initiative](https://www.nist.gov/caisi/ai-agent-standards-initiative) on 17 February 2026, covering agent standards, interoperable protocols, and agent identity and authorization. Deliverables were not found yet.
* **Air gap.** Of the platforms examined, only Coder (air-gapped) and GitLab Self-Managed with an offline licence (GitLab's own agents only) document fully offline operation. Tembo and OpenHands claim it without an installation guide.

Research Note: the Digital Omnibus dates are taken from law-firm publications that agree with each other; the text in the Official Journal of the EU was not checked.

## A reference architecture

Because no product meets all three requirements, the closest option is a composite. The following architecture is this book's own synthesis; no source documents it as a whole.

```mermaid
flowchart TB
    P["Per-project policy<br/>classification, residency,<br/>allowed agents, models, MCP servers"]
    SDLC["SDLC triggers<br/>GitLab, GitHub, Jira, CI jobs"] --> O
    P --> O["Self-hosted orchestrator<br/>OpenHands or Coder"]
    O -->|"ACP"| H["Harness<br/>Claude Code, Codex, Gemini CLI,<br/>OpenCode, Pi, …"]
    H --> SB["Sandbox per session<br/>OCI image, devcontainer.json,<br/>egress allow-list,<br/>proxy-inserted secrets"]
    SB --> GW["Gateway<br/>models + MCP,<br/>fail-closed per project"]
    GW -->|"confidential"| LM["Self-hosted models"]
    GW -->|"normal"| CM["Cloud models,<br/>EU regions where required"]
    GW --> MCP["Approved MCP servers"]
    R["Repository<br/>AGENTS.md, SKILL.md, MCP lists"] -.-> H
    O -.->|"OTLP"| T["Telemetry and audit log"]
    GW -.->|"OTLP"| T
```

With this architecture, the following parts can be replaced per project:

* the **model**, behind the gateway, through OpenAI-compatible or Open Responses endpoints;
* the **tools**, through MCP;
* the **instructions and skills**, through AGENTS.md and `SKILL.md`;
* the **environment**, through OCI images and `devcontainer.json`;
* the **harness**, through ACP.

The enforcement points are the gateway and the sandbox with its egress control, both operated by the team itself. The orchestrator is a convenience that can be replaced, as long as everything project-specific is kept in open formats in the repository. A change of orchestrator or harness then costs reconfiguration, not a rewrite.

For air-gapped or strictly confidential projects, the evidence supports only Coder or GitLab Self-Managed with an offline licence and GitLab's own agents, in both cases combined with [local models](./local-models.md). OpenHands is a likely candidate, but without an air-gap guide. On GitLab, an open-source harness such as OpenCode could possibly run air-gapped as a [custom external agent](#example-gitlab-self-managed-as-the-control-plane), but this is not documented.

Research Note: concentrating orchestration, model credentials and MCP credentials in one deployment enlarges the damage of a compromise. LiteLLM in particular had four vulnerabilities in CISA's Known Exploited Vulnerabilities catalogue and two supply-chain compromises in 2026 (see [Security § The gateway as a target](./security.md#the-gateway-as-a-target)).

### Example: GitLab Self-Managed as the control plane

Many teams already run GitLab on their own servers for repositories, issues and CI/CD. The obvious question is how far the same installation can serve as the control plane for coding agents. GitLab is the only product in this chapter that covers most of the SDLC and also documents fully offline operation, so it is a useful test of the reference architecture against a real product.

Whether data stays in the customer's network does not depend on GitLab itself but on the kind of agent. All three kinds run as CI/CD jobs on the customer's runners and are started from issues, merge requests or events; they differ in which model they call:

```mermaid
flowchart LR
    subgraph ON["Customer network"]
      direction LR
      GL["GitLab Self-Managed<br/>issue, merge request<br/>or event"]
      A1["<b>Path 1</b><br/>GitLab's own agents"]
      A2["<b>Path 2</b><br/>custom external agent,<br/>e.g. OpenCode"]
      A3["<b>Path 3</b><br/>Claude Code or Codex<br/>as external agent"]
      AG["Self-hosted<br/>AI Gateway"]
      LM["Self-hosted model,<br/>e.g. vLLM"]
    end
    subgraph OFF["Internet"]
      CP["Proxy on<br/>cloud.gitlab.com"]
      VC["Anthropic or<br/>OpenAI"]
    end
    GL --> A1
    GL -->|"feature flag"| A2
    GL --> A3
    A1 -->|"documented,<br/>offline possible"| AG --> LM
    A2 -.->|"possible,<br/>not documented"| LM
    A3 -->|"session content<br/>leaves the network"| CP --> VC
```

* **Path 1: GitLab's own agents.** They use [self-hosted models](https://docs.gitlab.com/administration/gitlab_duo_self_hosted/) through a self-hosted AI Gateway. With an offline licence, GitLab documents [operation without any connection](https://docs.gitlab.com/administration/gitlab_duo_self_hosted/offline_deployment/) to customers.gitlab.com, cloud.gitlab.com or GitLab's agent service, from GitLab 18.9. The AI Gateway image, the flow executor image and the model server with its weights are copied into the network beforehand, and runners need no internet access.
* **Path 2: custom external agents.** An administrator enables the feature flag `ai_catalog_create_third_party_flows`, which has been required since GitLab 18.8 and is disabled by default, in the Rails console with `Feature.enable(:ai_catalog_create_third_party_flows)`, optionally for one project only. Custom agents can be created only on Self-Managed ("On GitLab.com, you cannot create custom external agents"). A custom agent is defined by a container image, shell commands and the CI/CD variables it receives. GitLab's AI Gateway is involved only when the definition sets `injectGatewayToken: true` for GitLab-managed credentials, which exist only for Claude and Codex. In principle, an image with OpenCode preinstalled can therefore call a self-hosted model in the same network.
* **Path 3: Claude Code and Codex as external agents.** They call their vendors' models; GitLab's [examples](https://docs.gitlab.com/user/duo_agent_platform/agents/external_examples/) route them through a proxy on `cloud.gitlab.com`. The [external agents page](https://docs.gitlab.com/user/duo_agent_platform/agents/external/) states "Not available on GitLab Duo with self-hosted models". Prompts, file excerpts and command output therefore leave the network, even though the job runs on the customer's runner.

The advantages and disadvantages, ordered by the layers of the reference architecture:

| Aspect | Advantages | Disadvantages |
|---|---|---|
| **SDLC coverage** | Issues, merge requests, CI/CD and security scanning in one installation; agents are started by mentions and events | Deployment and operation are GitLab features, not agent features |
| **Agent choice** | Agents are enabled per project; custom agents can wrap any harness that runs in a container | Only Claude Code and Codex are integrated; custom agents depend on a feature flag that is off by default |
| **Models** | GitLab's own agents run on self-hosted models, also offline | Integrated external agents use their vendors' clouds; whether the restriction also covers custom agents is not documented |
| **Isolation** | Jobs run on the customer's runners, in the customer's network | GitLab states that its prompt-injection scanning "is not available for external agents" and that they do not have the same network isolation as GitLab's own agents |
| **Governance** | The [AI Governance dashboard](https://docs.gitlab.com/user/ai-governance/externally-connected-agents/) also shows sessions of Claude Code, OpenCode, Cursor and Codex on developers' computers | The dashboard for those sessions is in beta |
| **Support and stability** | Paths 1 and 3 are documented features | GitLab [warns](https://docs.gitlab.com/administration/feature_flags/) that problems caused by features disabled by default "aren't covered by GitLab Support" and that such features "may change or be removed without notice" |
| **Licensing** | Online licences are billed by usage | External agents need the Premium or Ultimate tier; offline operation needs the GitLab Duo Agent Platform Self-Hosted add-on under an Enterprise License Agreement |
| **Lock-in** | Repository, issues and pipelines are already in GitLab for many teams | GitLab becomes the control plane: CI/CD definitions, AI Catalog entries and agent policies are GitLab-specific and cannot be moved to another orchestrator |

The result depends on the path:

* **GitLab with its own agents and self-hosted models** is a supported option for air-gapped projects, comparable to Coder. The choice of harness is limited to GitLab's agents.
* **GitLab with OpenCode or another open-source harness as a custom agent** would combine an open harness, a self-hosted model and the GitLab integration, but it relies on an unsupported feature flag and on behaviour that GitLab does not document. Test it before relying on it.
* **GitLab with Claude Code or Codex** is convenient, but in terms of data it is not an on-premises setup.

If the custom-agent path does not work, OpenCode can still run against a self-hosted model as an ordinary CI/CD job. That needs neither a Duo licence nor the feature flag, but it loses the Duo integration: starting agents by mentions, the AI Catalog and the governance dashboard.

Research Note: path 2 is this book's inference from GitLab's documentation, not a documented or tested setup. The documentation does not say whether the restriction "Not available on GitLab Duo with self-hosted models" applies to custom external agents or only to the integrated Claude Code and Codex agents. It also does not say whether custom external agents work on an instance with an offline licence, and its only examples (Claude Code and Codex) download tools from the internet at runtime. GitLab's documentation states both that the feature flag for external agents is enabled by default and that the additional flag for creating custom agents is disabled by default. Operating effort, hardware sizing for the self-hosted AI Gateway and model server, and prices were not researched.

## Remaining lock-in

Even with open standards at every seam, these parts stay vendor-specific:

* **The orchestrator.** Each orchestrator has its own model of projects, templates, policies and audit history. None of them can export these to another.
* **Harness policy and plugin formats.** `managed-settings.json`, `requirements.toml` and the plugin formats are not interchangeable (see [Per-project policy](#per-project-policy)).
* **Subscription terms.** [Anthropic](https://code.claude.com/docs/en/legal-and-compliance) allows an end user to sign in to the unmodified Claude Code binary with their own subscription, also where a platform hosts Claude Code, but does not allow third-party developers to offer Claude.ai login or to route requests through consumer-plan credentials. Another harness such as OpenCode or Pi therefore needs an API key or a cloud provider to use Claude models. OpenAI's ["Sign in with ChatGPT"](https://help.openai.com/en/articles/20001542-using-your-chatgpt-plan-in-other-apps-and-sites) lets several ChatGPT plans be used in participating apps, and "supported open-source tools remain available to all ChatGPT users". The choice of harness per project is therefore also a question of billing terms.
* **Cloud-agent features and memory.** Proxy-inserted secrets, egress firewalls, snapshots, review bots and memory stores differ per vendor; no standard covers them.
* **Audit and evaluation data.** Vendors export audit data in their own schemas, and the OpenTelemetry GenAI conventions are not yet stable.
* **Governance of the harness seam.** MCP, AGENTS.md, Agent Skills, A2A and Open Responses are under the AAIF; ACP, the protocol for replacing the harness, is still governed by two vendors.

Research Note: Tembo lets users connect Claude Code to a personal Claude subscription by copying an authentication code from Anthropic's sign-in page into Tembo. Whether this fits Anthropic's rule that third parties may not "collect, store, or intermediate Claude.ai credentials or session tokens" cannot be determined from public documents. A press report that Anthropic relaxed its rules for third-party use from June 2026 could not be confirmed from a primary source.

The gap would close with a stable remote transport for ACP, a shared, harness-neutral policy schema, ACP under a neutral foundation, one plugin format, and stable OpenTelemetry GenAI conventions. Until then, the practical rule is: **own the enforcement points** (gateway, sandbox, egress), **keep project-specific content in open formats** in the repository, and **treat the orchestrator as replaceable**.
