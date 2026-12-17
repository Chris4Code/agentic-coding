# Research: Orchestration platforms for coding agents, and the sandbox primitives next to them

Date: 2026-12-17. Target chapter: `src/security.md` (sections "Warp and Oz" and "The wider field", to be replaced by "Orchestration platforms").

**Method.** Live web research. Vendor documentation, changelogs, pricing pages, licence files and repository metadata were read directly (mostly the Markdown versions of the docs, some pages filtered by keyword rather than read in full); web search was used to find announcements. "Repository metadata" means the GitHub API response on 2026-12-17.

**Scope.** Products named in the current chapter text, plus established platforms it does not name. Definitions used:

- **Sandbox primitive** – an SDK plus an isolated runtime (create/exec/snapshot API). The adopter builds the orchestration.
- **Orchestration platform** – the layer above: launching, scheduling, tracking and governing many coding agents in parallel, with a fleet view, integrations and triggers.

**Confidence labels.** *Primary-sourced* = read in the vendor's own docs, repo or announcement. *Corroborated secondary* = several independent reports. *Single-source* = one source only. *Search snippet only* = seen in a search result, page not opened. Primary-sourced means the vendor documents it; it does not mean that anybody verified the security property independently. Performance and scale figures are **vendor claims** unless stated otherwise.

**Headline changes since the August 2026 notes**

- Warp launched **Warp Factories** (August 2026). "Oz" now names the web app, CLI and SDK for standalone cloud-agent workflows; the platform underneath is called the "Automation Platform".
- **Coder Tasks has been removed**; **Coder Agents** (GA 9 September 2026) replaces it.
- **Runloop is winding down**: support for existing customers ended 13 November 2026.
- **Deno is joining Cloudflare** (9 October 2026); Deno Deploy shuts down six months after that.
- **Blaxel** was acquired by Baseten (September 2026), **Koyeb** by Mistral AI (February 2026), **Ona** (formerly Gitpod) by OpenAI (announced June 2026).
- **Cursor is now Grok Build**: SpaceX bought its vendor, and the product was renamed on 30 November 2026.
- **Google Jules is closing**: read-only since 11 November 2026, end on 31 December 2026. Its role moves to Antigravity Remote Agents.
- **Conductor** was bought by Meta and its cloud service was closed in November 2026; **Augment Code's Cosmos** was bought by Harness (October 2026).
- **Cloudflare now documents its isolation**: one micro-VM with its own kernel per container instance.

## 1. Warp Oz / Warp Factories

**Status and naming.** Warp, the vendor, launched Oz on 10 February 2026 ([Warp newsroom](https://www.warp.dev/newsroom/2026/2/10/warp-launches-oz-the-orchestration-platform-for-cloud-coding-agents), from the August notes). Warp now leads with **Warp Factories**, "launched in August 2026 … a new and additional product: a control plane for cloud software factories" ([Warp article, 27 August 2026](https://www.warp.dev/articles/warp-terminal-history-and-warp-factories)). Oz is not discontinued: "Existing standalone cloud-agent workflows still use the Oz web app, CLI, SDKs, and API references", while new software factories go to the Warp Factories web app ([Transitioning from Oz to Warp Factories](https://docs.warp.dev/platform/transitioning-from-oz/)). The docs call the shared layer the **Automation Platform** ([platform architecture](https://docs.warp.dev/platform/architecture/)).

**What a factory is.** Workflows defined as code in a versioned tree of YAML and Markdown files rooted at `factory.yaml`, in a format that implements the MIT-licensed Open Factory Spec. A coordinating agent (the "foreman") dispatches configured "workers"; blueprints define stages and human checkpoints ([Warp Factories overview](https://docs.warp.dev/factories/); [factory definition as code](https://docs.warp.dev/factories/factory-as-code/)).

**Execution model.**
- *Triggers:* schedules, integration events (Slack, Linear, Jira, GitHub and others), API/SDK, CLI, and handoff from a local session ([platform architecture](https://docs.warp.dev/platform/architecture/)).
- *Lifecycle:* a run record is created, environment/runner/harness are resolved, the sandbox is provisioned, repositories are cloned and setup commands run, only the allowed secrets are injected, the agent loop runs, output lands as a pull request or reply, and the sandbox is destroyed ([platform architecture](https://docs.warp.dev/platform/architecture/)).
- *Multi-agent orchestration* is one level deep: a parent and its direct children ([multi-agent orchestration](https://docs.warp.dev/platform/orchestration/)).

**Isolation.** Warp-hosted agents "execute in **isolated Docker containers** on Warp-hosted infrastructure (GCP)" ([Enterprise architecture and deployment](https://docs.warp.dev/enterprise/enterprise-features/architecture-and-deployment/), text read in the [enterprise documentation set](https://docs.warp.dev/_llms-txt/enterprise.txt)). The newer factory pages only say "isolated sandboxes" ([Warp-hosted execution](https://docs.warp.dev/factories/warp-hosting/)), and the preview-URL page requires "a Warp-hosted Namespace sandbox" ([Previewing URLs](https://docs.warp.dev/factories/preview-urls/)). So at least part of the hosted fleet seems to run on a third-party sandbox provider; its isolation technology is not documented by Warp. The container statement stays the only explicit one.

**Harnesses.** Warp Agent, Claude Code, Codex and, new, **Pi**; selectable per factory agent. Warp drives the third-party harnesses over the Agent Client Protocol on Linux and macOS runners ([agent harnesses](https://docs.warp.dev/factories/harnesses/)). Cross-harness agent memory is listed only under Enterprise and labelled **Research Preview** ([pricing](https://www.warp.dev/pricing)).

**Self-hosting.** Enterprise plan. Split architecture: the customer runs the open-source worker `oz-agent-worker` (MIT, [repository](https://github.com/warpdotdev/oz-agent-worker)); the **control plane always stays with Warp**. Backends: Docker (default), Kubernetes Jobs, Direct (shares the host OS and kernel), Command (hands the task to an external runtime), one-shot Direct ([self-hosting overview](https://docs.warp.dev/factories/self-hosting/)). The worker only opens outbound connections. The FAQ is explicit that self-hosting "doesn't make Warp's coordination services offline": **no air-gapped mode** ([cloud agent FAQs](https://docs.warp.dev/platform/faqs/)). Prompts, results and transcripts still flow through Warp unless run-data storage is configured separately, and some control-plane data is always retained ([factory security](https://docs.warp.dev/factories/security/)).

**Network egress.** Open by default. A `networkPolicy` (allowed hosts, denied hosts, built-in policies) can be set per factory or per agent; once one is declared, everything outside it is blocked **except always-allowed platform services**, which include Warp's own endpoints, telemetry hosts (Sentry, RudderStack) and `storage.googleapis.com`. Policies cannot remove those hosts ([`networkPolicy` reference](https://docs.warp.dev/factories/factory-as-code/#networkpolicy)). The security page mentions "pending Kubernetes support" for network policy ([factory security](https://docs.warp.dev/factories/security/)). Security-relevant consequence (own inference, not stated by Warp): an always-allowed shared object-storage host is a possible exfiltration path even under a strict policy.

**Credentials.** Managed secrets are delivered from an explicit per-agent allowlist; factory agents that do not act as a specific user get none by default. For the Warp Agent, model credentials are used only at Warp's inference boundary and never enter the sandbox. For **third-party harnesses (Claude Code, Codex, Pi) the provider key or gateway key is delivered into the sandbox** ([factory security](https://docs.warp.dev/factories/security/)). Cloud providers can be reached with short-lived OIDC credentials ([cloud providers](https://docs.warp.dev/platform/integrations/cloud-providers/) – read in the [automation-platform documentation set](https://docs.warp.dev/_llms-txt/automation-platform.txt)).

**Bring your own key/model** (from [pricing](https://www.warp.dev/pricing) and [factory security](https://docs.warp.dev/factories/security/)):
- Terminal/agent plans: own API keys and custom endpoints on **Free** for individuals and organisations with 10 or fewer employees; larger organisations need Business or Enterprise. Business is $50 per user and month, up to 25 seats, with SAML SSO.
- Factories: team-managed keys and endpoints on **Scale** and **Enterprise**. Personal BYOK does not apply to factory runs.
- Enterprise BYOLLM: AWS Bedrock works for factory runs; Gemini Enterprise currently does **not**.
- With the Warp Agent and an own endpoint, model requests come from **Warp's servers**, so a private gateway must accept connections from Warp.

**Governance.** Workspace, team and factory roles; spend limits; an Analytics API; admin policies ([Enterprise roles, in the enterprise documentation set](https://docs.warp.dev/_llms-txt/enterprise.txt)). A dedicated audit log was not found in the documentation; pricing speaks of "auditability" on Enterprise.

**Pricing entry.** Warp Factories: Start $0 plus usage, Scale from $250/month, Enterprise custom ([pricing](https://www.warp.dev/pricing); plan contents in [factory billing](https://docs.warp.dev/support-and-community/plans-and-billing/factory-billing/)). Third-party harnesses need Scale or Enterprise. Self-hosted workers still incur platform charges.

**Licence.** The Warp client was open-sourced on 28 April 2026 ([announcement](https://www.warp.dev/blog/warp-is-now-open-source)); repository metadata shows AGPL-3.0 and about 66,000 stars ([warpdotdev/warp](https://github.com/warpdotdev/warp)). The UI framework crates are MIT (search snippet of the README). The server side is proprietary ([The New Stack](https://thenewstack.io/warp-open-source-client/), search snippet only).

**Confidence:** primary-sourced throughout, except the hosted sandbox provider (one indirect mention) and the proprietary-server statement (secondary).

## 2. Vercel Sandbox

**Classification: sandbox primitive. Alive.**

- Each sandbox runs in its own **Firecracker** micro-VM with a dedicated kernel ([concepts](https://vercel.com/docs/sandbox/concepts)). SDKs for JavaScript and Python plus a CLI ([docs, updated 16 December 2026](https://vercel.com/docs/sandbox)). SDK Apache-2.0 ([vercel/sandbox](https://github.com/vercel/sandbox)).
- **Egress firewall:** `allow-all` is the default; `deny-all` and user-defined policies by domain or CIDR can be switched at runtime. Vercel warns that a domain allowlist constrains the negotiated hostname, not the virtual host a request finally reaches ([sandbox firewall](https://vercel.com/docs/sandbox/concepts/firewall)).
- **Credentials:** managed credentials for GitHub, npm and Vercel's AI Gateway work "without configuring credentials inside the sandbox" ([docs](https://vercel.com/docs/sandbox)).
- **Pricing:** active CPU $0.128/hour, memory $0.0212/GB-hour in `iad1`; Pro allows 10,000 concurrent sandboxes and 24-hour sessions ([pricing](https://vercel.com/docs/sandbox/pricing)).
- Vercel now documents a "software factory" pattern on top of Sandbox, with a deployable template called Foreman ([docs](https://vercel.com/docs/sandbox)). It is a template the adopter deploys and owns, so the classification does not change.

**Confidence:** primary-sourced.

## 3. Cloudflare Sandboxes

**Classification: sandbox primitive. Alive.** The open question of the current chapter is settled.

- **Isolation:** "Each container instance runs in a microVM with its own kernel and network. No other workload on the Cloudflare network shares that kernel. Your image runs as a Linux container inside the VM." ([Containers architecture](https://developers.cloudflare.com/containers/concepts/architecture/)). The sandbox overview says the same ([Sandboxes on Cloudflare](https://developers.cloudflare.com/sandbox/)). Older SDK docs say "VM-based isolation - Each sandbox runs in its own VM" ([Sandbox SDK 0.x architecture](https://developers.cloudflare.com/sandbox/sdk/concepts/architecture/)). Cloudflare does **not** name the virtual machine monitor on the pages read; "Firecracker" must not be claimed.
- **Two environments now:** Containers (micro-VM) and **Dynamic Workers** (isolates in the Workers runtime for JavaScript, Python, WebAssembly) ([overview](https://developers.cloudflare.com/sandbox/)). The second is a different, weaker class of boundary than a VM (own assessment).
- **SDK 1.0:** `@cloudflare/sandbox` 1.0 replaced 0.x; release 1.0.3 is dated 22 October 2026 ([cloudflare/sandbox-sdk](https://github.com/cloudflare/sandbox-sdk)).
- **Shared fate inside one sandbox:** all processes in one container see the same files, processes and localhost ports; Cloudflare tells users to assume the code uses everything it can reach ([sandbox security](https://developers.cloudflare.com/sandbox/concepts/security/)).
- **Egress:** direct Internet access can be switched off (`enableInternet: false` in the overview example). Requires the Workers Paid plan. Hosted-only.
- GA of Containers and Sandboxes in April 2026: [Cloudflare changelog, 13 April 2026](https://developers.cloudflare.com/changelog/post/2026-04-13-containers-sandbox-ga/) (from the August notes).

**Confidence:** primary-sourced, including the isolation.

## 4. Fly.io Sprites

**Classification: sandbox primitive. Alive and actively developed.**

- "Persistent, hardware-isolated Linux VMs", each in a dedicated micro-VM, billed per second, compute free when idle ([Sprites overview](https://docs.fly.io/sprites/)). The docs pages read say "microVM"; the Firecracker attribution comes from the [devclass report](https://www.devclass.com/ai-ml/2026/01/13/flyio-introduces-sprites-lightweight-persistent-vms-to-isolate-agentic-ai/4079557) and Fly's general material (August notes).
- **Sprites 2** is documented as the next version, with its own access procedure and limits ([docs index](https://docs.fly.io/llms.txt)).
- **Egress:** unrestricted by default; opt-in DNS-based allowlist, set from outside and read-only inside the Sprite. Raw IP connections are blocked unless the IP was resolved from an allowed domain; private IP ranges are always blocked ([Sprite networking, Sprites 1](https://docs.fly.io/sprites/concepts/networking)).
- **Credentials:** Connectors let a Sprite call GitHub, OpenRouter or any HTTP API through a gateway without holding the token, with deny-by-default access policies ([docs index](https://docs.fly.io/llms.txt)).
- Checkpoints, restore and forks ([fly.io/sprites](https://fly.io/sprites/)).
- The docs list integrations for Claude Managed Agents and Cursor Cloud Agents ([Sprites overview](https://docs.fly.io/sprites/)): Sprites serve as the execution layer below an orchestration platform. Hosted-only.

**Confidence:** primary-sourced; the VMM name is secondary.

## 5. Runloop

**Classification: was a sandbox primitive. No longer available.**

- The vendor's docs carry the banner: "Runloop is winding down its services. Transition support for existing customers continues through November 13, 2026 at 11:59 PM PT." ([transition guides](https://docs.runloop.ai/docs/transitions/overview)). That date has passed.
- The guides point to the OpenAI Agents API, Tensorlake, Modal and Freestyle ([same page](https://docs.runloop.ai/docs/transitions/overview)).
- `runloop.ai` and `runloop.ai/pricing` answered with a permanent redirect to `openai.com/codex/` on 2026-12-17 (own HTTP request). This suggests a connection to OpenAI, but **no announcement of an acquisition was found**. Do not state it as a fact.

**Confidence:** wind-down primary-sourced; reason unknown.

## 6. Blaxel

**Classification: sandbox primitive. Alive, under new ownership.**

- **Acquired by Baseten**, reported for 10 September 2026 ([The Next Web](https://thenextweb.com/news/baseten-acquires-blaxel-ai-agent-sandboxes), search snippet; vendor posts by [Baseten](https://www.baseten.co/blog/blaxel-is-joining-baseten-to-build-the-future-of-agentic-cloud/) and [Blaxel](https://blaxel.ai/blog/blaxel-is-joining-baseten-to-build-the-future-of-agentic-infrastructure)). Blaxel says it keeps operating (search snippet).
- Micro-VM sandboxes with standby and about 25 ms resume (vendor claim); outbound firewall per domain and a proxy that injects secrets so that code never sees raw keys ([docs index](https://docs.blaxel.ai/llms.txt)).
- **Correction to the August notes:** pricing is public and usage-based, not "contact sales": $0.0000115 per GB RAM and second, free credits up to $200 ([pricing](https://blaxel.ai/pricing)).

**Confidence:** primary-sourced for features and price; acquisition corroborated; performance vendor claim.

## 7. AWS Bedrock AgentCore

**Classification: neither a plain primitive nor an orchestration platform for coding agents.** It is a general platform for building and operating agents: services to assemble, no ready-made coding-agent fleet. Alive.

- Services include Runtime, Memory, Gateway, Identity, Code Interpreter, Browser and, new, **Harness**: "a managed agent loop that lets you define and invoke AI agents with a single API call" ([overview](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html)).
- **Isolation:** each Runtime session runs in a dedicated micro-VM with isolated CPU, memory and filesystem; it ends after 15 minutes of inactivity or 8 hours, and memory is sanitised ([Runtime: microVMs](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-how-it-works.html)). AWS does not name Firecracker on the pages read.
- Works with any framework and with models in or outside Bedrock ([overview](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html)).
- No fleet view, repository setup or issue-tracker triggers for coding agents were found in the overview; the adopter builds them.

**Confidence:** primary-sourced; the classification is an own judgement.

## 8. Koyeb

**Classification: sandbox primitive. Alive, being absorbed.**

- Acquired by **Mistral AI**, announced 17 February 2026 ([Koyeb blog](https://www.koyeb.com/blog/koyeb-is-joining-mistral-ai-to-build-the-future-of-ai-infrastructure); [TechCrunch](https://techcrunch.com/2026/02/17/mistral-ai-buys-koyeb-in-first-acquisition-to-back-its-cloud-ambitions), search snippets). Koyeb said it continues to run and gradually becomes part of Mistral Compute.
- The docs still list Sandboxes (quickstart, lifecycle, file operations, commands, ports) on 2026-12-17 ([Koyeb sandbox docs](https://www.koyeb.com/docs/sandboxes)). No end-of-life date was found. The isolation technology was not re-verified in this pass.

**Confidence:** acquisition corroborated; future of the sandbox product unknown.

## 9. Deno Deploy sandboxes (Deno Sandbox)

**Classification: sandbox primitive. Being shut down with its platform.**

- "The entire Deno team is joining Cloudflare" and "**Deno Deploy will continue operating for six months before shutting down**" ([Deno blog, 9 October 2026](https://deno.com/blog/cloudflare)). That gives roughly April 2027. Deno Sandbox is a Deno Deploy product ("brings instant Linux microVMs to Deno Deploy", [docs](https://docs.deno.com/sandbox/)); the post does not mention it separately, so its end with Deploy is an inference, although a strong one.
- Technically notable: per-sandbox `allowNet`, and secrets that never enter the sandbox but are substituted in outbound requests to approved hosts ([docs](https://docs.deno.com/sandbox/)).

**Confidence:** primary-sourced; the end of the Sandbox product itself is inferred.

## 10. Northflank

**Classification: application platform with a sandbox primitive, plus a young hosted coding-agent environment ("Cloud Harness"). Not a full orchestration platform (own judgement).** Alive.

- **Cloud Harness** provides "coding environments that let you run coding agents like Claude or Codex in isolated, secure environments", on Northflank's cloud or in the customer's own cloud ([quickstart](https://northflank.com/docs/v1/application/cloud-harness/quickstart.md)). A harness is connected to a Git repository, keeps `/home/harness` as persistent storage, is private or shared with the team, and runs until it is paused or deleted ([configuration](https://northflank.com/docs/v1/application/cloud-harness/configure-and-manage-cloud-harnesses.md)). The [docs index](https://northflank.com/docs/llms.txt) lists API endpoints for harnesses. Issue-tracker triggers, schedules for agent tasks and a fleet view were not found on the pages read.
- **Isolation on the managed cloud:** automatic. CPU sandboxes run in micro-VMs, GPU sandboxes under gVisor ([sandboxes on Northflank's cloud](https://northflank.com/docs/v1/application/sandboxes/sandboxes-on-northflank-cloud.md)). The product page names Cloud Hypervisor, with gVisor for GPUs ([product page](https://northflank.com/product/sandboxes)). **Firecracker is not named** on the pages read.
- **Isolation in the customer's cloud (BYOC) is not automatic.** Northflank installs Kata Containers and gVisor; the runtime class `none` means ordinary containers. Micro-VMs need bare metal or nested virtualisation ([sandboxes in your own cloud](https://northflank.com/docs/v1/application/sandboxes/sandboxes-in-your-own-cloud.md)).
- **Egress and credentials:** the product page advertises egress control by domain name, egress secrets, mTLS and Tailscale ([product page](https://northflank.com/product/sandboxes)). In Cloud Harness, environment variables and secret files put the credential inside the environment ([configuration](https://northflank.com/docs/v1/application/cloud-harness/configure-and-manage-cloud-harnesses.md)).
- **Pricing:** $0.01667 per vCPU-hour and $0.00833 per GB-hour; BYOC $0.02083 per node vCPU-hour, memory not billed ([pricing](https://northflank.com/pricing)).
- On-premise and bare metal: claimed in a [vendor blog post](https://northflank.com/blog/modal-vs-vercel-sandbox) (August notes), not re-verified. Air-gapped: not documented on the pages read.

**Confidence:** primary-sourced; on-premise claim single-source (vendor blog).

## 11. Coder

**Classification: orchestration platform, self-hosted.** Coder started as a platform for cloud development environments and now has its own agent orchestration.

**Coder Tasks no longer exists.** It was deprecated in v2.34 and then removed, including the Tasks API ([migration guide](https://coder.com/docs/coder-agents/tasks-to-chats-migration)). Its replacement is **Coder Agents**: beta on 6 May 2026 ([announcement](https://coder.com/blog/introducing-coder-agents), search snippet), **generally available since 9 September 2026** ([GA post](https://coder.com/blog/coder-agents-ga)). Coder says about 70% of beta workloads were started through the API (vendor claim, GA post).

**Execution model.** Developers work in a chat interface or call the Chats API. Coder's **own agent loop runs in the control plane**, not in the workspace. The workspace only executes tool calls, over a tunnel that it opens outbound. Consequence: **LLM credentials stay in the control plane and never enter the workspace** ([architecture](https://coder.com/docs/coder-agents/architecture)). A workspace is whatever the Terraform template provisions: VM, container or Kubernetes pod. The agent selects a template, can run sub-agents in parallel and acts with the identity and permissions of the developer ([Coder Agents](https://coder.com/docs/coder-agents)). A built-in scheduler was not found; CI jobs and scripts start agents through the API.

**Isolation.** Not a product property but a template decision. The documentation lists VMs, gVisor, Kata and Nitro as options and combines them with Kubernetes NetworkPolicy, an egress proxy, OpenShell or Cilium ([sandboxing agents](https://coder.com/docs/templates/extending-templates/sandbox-agents)). The agent loop and the administrator's MCP servers are outside the sandbox. The isolation guide states that "Sandboxing in Coder is at an early stage" ([agent isolation](https://coder.com/docs/coder-agents/platform-controls/agent-isolation)).

**Harnesses.** The native agent; Claude Code, Codex and others as CLIs in a workspace; external agents as sub-agents over the Agent Client Protocol (experimental, and their tool permission requests are approved automatically) ([ACP sub-agents](https://coder.com/docs/coder-agents/acp-subagents)).

**Agent Relay** (introduced 4 September 2026, Premium) is the second way to use Coder: cloud-hosted Claude Code or Cursor sessions execute their tool calls in short-lived Coder workspaces. Orchestration and inference stay with the agent vendor, so this mode is not air-gapped ([Agent Relay](https://coder.com/docs/agent-relay)).

**Deployment and models.** Completely self-hosted: VPC, on-premise or **air-gapped**. There is no SaaS. Anthropic, OpenAI, Google, Azure, Bedrock, OpenRouter, Vercel AI Gateway or any OpenAI-compatible endpoint, **including a self-hosted model** ([models](https://coder.com/docs/coder-agents/models)).

**Governance and egress.** AI Governance, now part of Premium, consists of the **AI Gateway** (central keys, audit of prompts, tokens and tool calls, MCP management, budgets) and the **Agent Firewall** (allowlist by domain and HTTP verb per process) ([AI Governance](https://coder.com/docs/ai-governance)). The Agent Firewall, formerly Agent Boundaries, is **being phased out** in favour of sandboxed workspaces ([Agent Firewall](https://coder.com/docs/ai-governance/agent-firewall)).

**Licence and price.** Core AGPL-3.0, the `enterprise` directory under a commercial licence; about 17,700 stars, release v2.40.2 of 15 December 2026 ([repository](https://github.com/coder/coder)). Community is free. Premium is sold per user and year without a public price ([pricing](https://coder.com/pricing)). **Limit:** Community and Premium run at most **five agents concurrently in the whole deployment**; further ones wait. Unlimited concurrency needs the AI Premium licence, which reports usage to Coder hourly; air-gapped customers must arrange this separately ([licensing and usage](https://coder.com/docs/coder-agents/licensing-usage)).

**Confidence:** primary-sourced.

## 12. microsandbox

**Classification: sandbox primitive (embeddable library, no daemon). Alive, still beta.** Apache-2.0, about 9,500 stars, release v0.8.5 on 11 December 2026. Micro-VMs on Linux (KVM), macOS (Apple Silicon) and Windows (WHP). The vendor now claims average boot times **below 100 ms** (the current chapter says about 200 ms). Secrets never enter the VM. The README announces a hosted "microsandbox cloud" ([repository](https://github.com/superradcompany/microsandbox)). The libkrun basis comes from the August notes and was not seen again in the README.

**Confidence:** primary-sourced; boot time vendor claim.

## 13. Arrakis

**Classification: sandbox primitive. Dormant.** AGPL-3.0, about 900 stars. The last push and the last release are both dated **2 June 2025**; the repository is not archived ([repository](https://github.com/abshkbh/arrakis)). A security component without updates for 18 months should not be recommended (own judgement). Cloud Hypervisor micro-VMs with snapshot "backtracking" are described in the August notes.

**Confidence:** primary-sourced (repository metadata).

## 14. hopx.ai

**Classification: sandbox primitive. Site alive, repository quiet.** Firecracker micro-VMs, about 100 ms start (vendor claim), $0.000014 per vCPU-second and $0.0000045 per GiB-second ([hopx.ai](https://hopx.ai/)). Repository MIT, 286 stars, last push 9 July 2026, last release 29 December 2025 ([hopx-ai/hopx](https://github.com/hopx-ai/hopx)). **The bring-your-own-cloud and on-premise option in the current chapter was not found** on the homepage, in the [docs index](https://docs.hopx.ai/llms.txt) or in the README.

**Confidence:** primary-sourced; the on-premise claim is unsupported today.

## 15. Established orchestration platforms not mentioned so far

### Devin (Cognition)

**What it is.** A hosted autonomous software engineer with its own harness, presented on 12 March 2024 ([announcement](https://cognition.com/blog/introducing-devin)). The former Windsurf editor is now part of the product as Devin Desktop ([docs](https://docs.devin.ai/)).

**Execution model.** The "brain" always runs in Cognition's cloud; tools run in a separate development machine. Enterprise Cloud: "each session on its own isolated machine". Customer Dedicated Deployment: a single-tenant VPC that **Cognition hosts**, connected by PrivateLink or IPSec ([deployment overview](https://docs.devin.ai/enterprise/deployment/overview)). The hypervisor is not documented. **Devin Outposts** runs sessions on the customer's own VMs, containers, Kubernetes or Macs. The agent loop stays in Cognition's cloud, the connection is outbound HTTPS only, and isolation is the customer's responsibility ([Outposts](https://docs.devin.ai/cloud/outposts/overview)).

**Triggers.** Web, Slack, Teams, GitHub, Linear, Jira, API; schedules, events and webhooks through [Automations](https://docs.devin.ai/product-guides/automations). Sessions can start child sessions.

**Harness and models.** Own agent only. A general bring-your-own-model option is not documented on the pages read.

**Egress and credentials.** [Security Profiles](https://docs.devin.ai/product-guides/security-profiles) restrict hosts or CIDR ranges and MCP servers and can make Git read-only; an enterprise can set a mandatory minimum. [Devin Connect](https://docs.devin.ai/enterprise/deployment/devin-connect) is a default-deny gateway to private services with an audit log. [Secrets](https://docs.devin.ai/product-guides/secrets) are redacted in output but available to the session.

**Governance and price.** SSO, SCIM, RBAC, IP allowlists, usage budgets ([docs](https://docs.devin.ai/)). Free; Pro $20; Max $200; Teams $80 per month for up to 100 members; Enterprise custom ([pricing](https://devin.ai/pricing)). Closed source. Not air-gapped (the docs index lists air-gapped variants only for the federal Desktop/CLI).

**Adoption evidence.** Listed as a Challenger in Gartner's 2026 Magic Quadrant for Enterprise AI Coding Agents ([Virtualization Review](https://virtualizationreview.com/articles/2026/06/05/ai-firms-push-cloud-giants-from-leaders-quadrant-in-gartner-ai-coding-report.aspx); Cognition's placement from a search summary).

**Confidence:** primary-sourced.

### Cursor cloud agents, now Grok Build

**What it is.** Cursor introduced "Background Agent for parallel task execution" in version 0.50 ([changelog](https://cursor.com/changelog/0-50), May 2025 by general knowledge, date not shown in the text read). They were later renamed cloud agents. SpaceX bought the vendor Anysphere for a reported $60 billion (closed August 2026), and the product was renamed **Grok Build** on 30 November 2026 ([The New Stack](https://thenewstack.io/spacex-cursor-grok-build/); [Analytics India Magazine](https://analyticsindiamag.com/ai-news/goodbye-cursor-spacex-rebrands-ai-coding-tool-as-grok-build); details from search snippets). The Cursor site itself now says "Cursor is now Grok Build", and its docs redirect to `docs.grok.com`.

**Execution model.** Each agent has its own **Firecracker-based micro-VM**, in a separate AWS account ([security](https://docs.grok.com/build/agents-window/cloud-agent/security.md)). The environment comes from an agent-led setup, a snapshot or a Dockerfile. Several repositories are possible. Start from web, desktop, iOS, Slack, Teams, GitHub, Linear, Jira or API; [Automations](https://docs.grok.com/build/agents-window/cloud-agent/automations.md) add schedules, events and webhooks.

**Harness and models.** Own harness only, with a curated selection of models from several vendors. Whether own API keys also work for cloud agents could not be confirmed.

**Self-hosted execution.** [Self-hosted machines](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted.md) and, on Enterprise, [pools](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/pool.md) run tool calls in the customer's network, outbound only. Agent loop and inference stay with the vendor: not air-gapped.

**Egress and credentials.** Three modes: allow all, default list plus own list, own list only; Enterprise can lock the choice. A few vendor and source-control domains are always allowed, and the control does **not** apply to self-hosted machines ([network security](https://docs.grok.com/build/agents-window/cloud-agent/security-network.md)). Besides environment variables and redacted runtime secrets there are **HTTP secrets**: the VM sees a placeholder, and the egress proxy inserts the value. The docs state openly that agents execute commands automatically and that prompt injection can lead to data exfiltration ([security](https://docs.grok.com/build/agents-window/cloud-agent/security.md)).

**Governance and price.** Audit logs and streaming to a SIEM, customer-managed keys, service accounts ([security](https://docs.grok.com/build/agents-window/cloud-agent/security.md)). Cloud agents start with Premium at $30 per month ([pricing](https://grok.com/pricing)). Closed source.

**Adoption evidence.** Leader in the Gartner Magic Quadrant ([Virtualization Review](https://virtualizationreview.com/articles/2026/06/05/ai-firms-push-cloud-giants-from-leaders-quadrant-in-gartner-ai-coding-report.aspx)).

**Confidence:** technology primary-sourced; acquisition price and dates secondary. The product name may keep changing.

### OpenHands

**What it is.** The most widely used open-source option in this list: MIT, about 95,800 stars, v1.54.0 of 12 December 2026 ([repository](https://github.com/OpenHands/OpenHands)). **Agent Canvas** is the open-source control centre for conversations and automations, with an Agent Server and an Automation Server behind it ([architecture](https://docs.openhands.dev/openhands/usage/agent-canvas/architecture.md)).

**Execution and isolation.** Depends on the backend: a host process (no isolation), a container, or one hardened container per conversation ([Docker execution](https://docs.openhands.dev/openhands/usage/agent-canvas/backend-setup/docker-execution.md)). Enterprise runs one pod per conversation on Kubernetes, optionally with Sysbox (not on AKS) ([enterprise architecture](https://docs.openhands.dev/enterprise/architecture.md)). These are shared-kernel containers, not micro-VMs, unless the adopter supplies a stronger runtime (own assessment).

**Harnesses and models.** The OpenHands agent or, over ACP, **Claude Code, Codex, Gemini CLI, Pi and OpenCode** ([ACP agents](https://docs.openhands.dev/openhands/usage/agent-canvas/acp-agents.md)). Any LLM, including local ones.

**Triggers.** Cron schedules and webhook events (GitHub, Slack, Linear and others) in all editions ([Enterprise vs. open source](https://docs.openhands.dev/enterprise/enterprise-vs-oss.md)).

**Deployment and governance.** Enterprise is self-hosted: Docker Compose on one VM for a trial, Helm on Kubernetes for production. It adds SSO/SAML, RBAC, central audit logs, and a LiteLLM proxy with budgets ([Enterprise](https://docs.openhands.dev/enterprise.md); [comparison](https://docs.openhands.dev/enterprise/enterprise-vs-oss.md)). Vendor statement: "Nothing leaves your environment". An explicit air-gapped installation guide was not found; OpenHands' own blog calls air-gapped operation "a stricter requirement" that also needs local inference and no phone-home ([blog](https://www.openhands.dev/blog/open-source-ai-coding-agents)).

**Egress and credentials.** The Helm chart contains a NetworkPolicy that **must be switched on**; hostname allowlists need an own proxy or firewall ([sandbox network access](https://docs.openhands.dev/enterprise/k8s-install/sandbox-network-access.md)). The Secret Registry passes secrets as environment variables when a command refers to them ([secrets](https://docs.openhands.dev/sdk/guides/secrets.md)), so the process in the sandbox can read them.

**Price.** Open source free; Teams $500 per month including 10 users, self-hosted, up to 5,000 sessions per month; Enterprise custom ([pricing](https://www.openhands.dev/pricing)). Enterprise components have a commercial licence. The hosted OpenHands Cloud is still documented but missing from the pricing page.

**Confidence:** primary-sourced.

### Factory (Droids)

**What it is.** Droids became generally available on 28 May 2025 ([Factory](https://factory.com/news/factory-is-ga)). Own harness, independent of the model vendor.

**Execution model.** Droid Computers (persistent hosted machines), Environments (fresh sandboxes from a snapshot), or the user's own machine. The isolation technology of the hosted machines is **not documented**. **Factory Private** runs sandboxes in the customer's VPC or data centre. It is in **private preview**, and the control plane is hosted by Factory by default ([network and deployment](https://docs.factory.com/enterprise/network-and-deployment)).

**Triggers.** Slack, Linear, Jira, Teams, Google Chat; automations by schedule, event or webhook; API, `droid exec` and SDKs ([docs](https://docs.factory.com/)).

**Own keys.** Personal keys work in CLI and desktop, not in the hosted web app ([BYOK](https://docs.factory.com/model-independence/byok)).

**Air-gapped.** Supported for the **CLI only**, without the hosted functions ([air-gapped deployment](https://docs.factory.com/enterprise/airgapped-deployment)). This is a single agent in a closed network, not an air-gapped fleet platform.

**Credentials, governance, price.** Secrets become environment variables at runtime ([prerequisites](https://docs.factory.com/environments/prerequisites)). SSO, SCIM, audit logging and admin controls from the Business plan ([organisation pricing](https://docs.factory.com/pricing/organizations)). Pro $20 per month; Teams $60 per month plus $40 per person, up to 10 seats ([pricing](https://factory.com/pricing)). Closed source.

**Confidence:** primary-sourced; isolation undocumented. Factory was not mentioned in the Gartner coverage found.

### GitHub Copilot in the cloud (Copilot cloud agent)

**What it is.** The Copilot coding agent entered public preview on 19 May 2025 ([GitHub changelog](https://github.blog/changelog/2025-05-19-github-copilot-coding-agent-in-public-preview/)). **Agent HQ**, the idea of GitHub as the place to run any agent, followed on 28 October 2025 ([GitHub blog](https://github.blog/news-insights/company-news/welcome-home-agents/)). The documentation now calls the whole "Copilot in the cloud" ([overview](https://docs.github.com/en/copilot/concepts/copilot-surfaces/copilot-on-github)).

**Execution model.** Three environments: a GitHub-hosted **cloud sandbox** (default), **GitHub Actions** (setup steps, larger and **self-hosted runners**), and a **custom environment** (own Linux machine or codespace, public preview, single user) ([cloud sandboxes](https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/about-cloud-sandboxes); [custom environments](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/create-a-custom-environment)). GitHub calls the cloud sandbox "an isolated Linux environment" and does not name the technology.

**Harnesses.** Copilot's own agent, plus **Anthropic Claude** and **OpenAI Codex** as third-party agents, both in **public preview** ([third-party agents](https://docs.github.com/en/copilot/concepts/agent-capabilities/about-agents/about-third-party-coding-agents)).

**Triggers.** Issues, pull-request comments, the Agents tab, mobile, IDE, CLI, API, Slack, Teams, Jira, Linear, Azure Boards and scheduled automations ([plans and docs navigation](https://docs.github.com/en/copilot/get-started/plans)).

**Egress.** A firewall with a recommended allowlist is on by default. Documented gaps: it covers only processes started through the Bash tool (and the built-in Playwright server in cloud sandboxes), not other MCP servers or setup steps, and GitHub itself names a "bypass potential" ([firewall](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/coding-agent/customize-the-agent-firewall)).

**Own models.** Users and enterprises can add own models ([BYOK](https://docs.github.com/en/copilot/concepts/models/bring-your-own-key)), but availability depends on the surface; it was not confirmed for cloud sessions.

**Governance and price.** Enterprise policy, repository selection, and audit events with `actor_is_agent` and a session ID, searchable for 180 days ([audit events](https://docs.github.com/en/copilot/reference/agentic-audit-log-events)). Paid plans from $10 per month ([plans](https://docs.github.com/en/copilot/get-started/plans)). Not available on GitHub Enterprise Server ([same page](https://docs.github.com/en/copilot/get-started/plans)). Closed source.

**Adoption evidence.** Gartner Leader ([GitHub](https://github.blog/news-insights/company-news/github-recognized-as-a-leader-in-the-gartner-magic-quadrant-for-enterprise-ai-coding-agents-for-the-third-year-in-a-row/), search result).

**Confidence:** primary-sourced; sandbox technology undocumented.

### Claude Code in the cloud and Claude Managed Agents

Two different products of Anthropic.

**Claude Code cloud sessions** started as a research preview on 20 October 2025 ([announcement](https://claude.com/blog/claude-code-on-the-web)).
- *Execution:* a fresh VM per session, approximately 4 vCPUs, 16 GB RAM and 30 GB disk ([cloud environments](https://code.claude.com/docs/en/cloud-environments.md)). The hypervisor is not named.
- *Harness and models:* Claude Code with Claude models only.
- *Triggers:* web, mobile, desktop, `claude --cloud`; [cloud scheduled tasks](https://code.claude.com/docs/en/routines) by schedule, API or GitHub event (research preview).
- *Egress:* levels None, Limited (allowlist of package registries, GitHub and cloud SDKs, default), and Full, plus own domains ([access levels](https://code.claude.com/docs/en/cloud-environments.md)).
- *Credentials:* the GitHub token stays outside the VM; a proxy swaps a scoped credential for it. **Network secrets** are added by a proxy after the request has left the VM. Ordinary environment variables are readable by anybody who uses the environment. Network secrets do not exist in self-hosted environments ([same page](https://code.claude.com/docs/en/cloud-environments.md)).
- *[Self-hosted environments](https://code.claude.com/docs/en/self-hosted-environments):* public beta for Team and Enterprise. Runners in the customer's network poll outbound; Anthropic keeps the control plane and, by default, inference. Isolation and egress are then the customer's task.
- *Limits:* not available to organisations with zero data retention ([cloud sessions](https://code.claude.com/docs/en/claude-code-on-the-web)).
- *Price:* from Pro, $20 per month ([pricing](https://claude.com/pricing)); no separate charge for the VM ([cloud sessions](https://code.claude.com/docs/en/claude-code-on-the-web)).

**Claude Managed Agents** is an API (beta): Anthropic runs the agent loop, tools run in an Anthropic-hosted container per session or in a [self-hosted sandbox](https://platform.claude.com/docs/en/managed-agents/choosing-an-environment) ([overview](https://platform.claude.com/docs/en/managed-agents/overview)). It is a building block for an own platform, not a finished fleet product (own classification).

**Adoption evidence.** Gartner Leader ([Virtualization Review](https://virtualizationreview.com/articles/2026/06/05/ai-firms-push-cloud-giants-from-leaders-quadrant-in-gartner-ai-coding-report.aspx)).

**Confidence:** primary-sourced.

### OpenAI Codex Cloud

**What it is.** Launched on 16 May 2025 as "a cloud-based software engineering agent that can work on many tasks in parallel" ([OpenAI](https://openai.com/index/introducing-codex/)). There are now two generations: the current **Codex Cloud** and **Codex Cloud (Legacy)**. The legacy one still carries Code Review and the GitHub and Linear integrations, and OpenAI plans to deprecate it ([cloud environments](https://learn.chatgpt.com/docs/environments/cloud-environments.md)).

**Execution model.** **One VM per task**: 4 vCPUs, 16 GiB RAM, 32 GiB disk on Pro, Business and Enterprise. Environments are published with prepared repositories and tools; task state is recoverable for up to seven days. Tasks start from web, desktop, mobile, Slack or Teams ([cloud environments](https://learn.chatgpt.com/docs/environments/cloud-environments.md)). The hypervisor is not named.

**Harness and models.** Codex with OpenAI models only.

**Egress and credentials.** Restricted access with a package-manager preset and own domains, or unrestricted access. **Network secrets**: programs see a placeholder, the proxy inserts the value for allowed destinations (HTTPS, port 443). Private services are reachable through Tailscale or a cloud identity ([cloud environments](https://learn.chatgpt.com/docs/environments/cloud-environments.md)). The legacy product blocks the Internet during the agent phase by default ([legacy access](https://learn.chatgpt.com/docs/cloud/internet-access.md)).

**Deployment.** Hosted only. No self-hosted variant of Codex Cloud was found; self-hosted GitHub Enterprise Server is not supported ([cloud environments](https://learn.chatgpt.com/docs/environments/cloud-environments.md)). Alternatives within OpenAI: the Agents API with [self-hosted environments](https://developers.openai.com/api/docs/guides/agents-api/environments/self-hosted.md), and Ona (below).

**Governance.** Workspace-wide policies in [Agent Security](https://learn.chatgpt.com/docs/enterprise/agent-security.md), audit export through the [Compliance API](https://learn.chatgpt.com/docs/enterprise/compliance-api.md). Included in ChatGPT plans; the lowest current price was not checked.

**Adoption evidence.** "5 million" weekly Codex users in all forms, not only cloud ([OpenAI on Ona](https://openai.com/index/openai-to-acquire-ona/), vendor claim); Gartner Leader ([OpenAI](https://openai.com/index/gartner-2026-agentic-coding-leader), search result).

**Confidence:** primary-sourced.

### Ona (formerly Gitpod)

**What it is.** A platform for agent environments in the customer's cloud account. OpenAI announced the acquisition on 11 June 2026 ([OpenAI](https://openai.com/index/openai-to-acquire-ona/)); the website now says "Part of OpenAI" ([ona.com](https://ona.com/)).

**Execution model.** **Ona Cloud is retired** ([billing](https://ona.com/docs/ona/billing/overview)). What remains is Enterprise with runners in the customer's AWS or GCP account; Ona hosts the management plane ([runners](https://ona.com/docs/ona/runners/overview)). One isolated VM per environment, built from a Dev Container definition. Automations start manually, by schedule, pull request or webhook, with at most 25 actions in parallel ([limits](https://ona.com/docs/ona/automations/plans-and-limits)).

**Harness.** Now Codex, with new model connections limited to OpenAI and OpenAI models on Bedrock. Claude Code and others can still control environments from outside through the CLI ([agent environments](https://ona.com/docs/ona/environments/agent-environments)).

**Governance.** **Veto** blocks executables in the kernel by content hash ([Veto](https://ona.com/docs/ona/guardrails/veto)), a notable control that the other platforms do not document. SSO, SCIM, audit logs. A built-in domain allowlist was not found. Price on request.

**Confidence:** primary-sourced. **Outlook uncertain:** an independent future is not documented.

### Google Jules and Antigravity Remote Agents

**Jules is closing.** Public since 19 May 2025, out of beta on 6 August 2025. On 29 October 2026 Google announced the end: **read-only after 11 November 2026, shutdown on 31 December 2026**. The notice points to lessons flowing into Antigravity and offers an export ([Jules changelog](https://jules.google/docs/changelog/)). Reported by several media, for example [TechRadar](https://techradar.com/pro/google-kills-off-jules-its-ai-coding-agent-which-promised-to-do-all-the-jobs-you-didnt-want-to) (search result).

**Antigravity Remote Agents** is the functional successor: sessions in "an isolated, Google-managed cloud environment", from web, app or CLI, with scheduled automations and parallel agents (`/swarm`). Network secrets are injected by a proxy and never visible in the environment. The **default permission preset runs all commands without asking**. Available for Google AI Pro and Ultra and, rolling out gradually, for Gemini Team plans and Workspace; **not for Gemini Enterprise** accounts on Google Cloud ([Remote Agents](https://antigravity.google/docs/remote-agents/)). It must be very new: on 31 October 2026 [TestingCatalog](https://www.testingcatalog.com/cloud-execution-is-coming-to-antigravity-soon/) still wrote that cloud execution was not available. An egress allowlist and the isolation technology were not found.

**Confidence:** primary-sourced.

### Tembo

**What it is.** The closest functional counterpart to Warp Oz: a vendor-neutral control plane that runs **Claude Code, Codex, Cursor, Amp and others** in parallel ([docs](https://docs.tembo.io/llms.txt); [pricing page](https://www.tembo.io/pricing)). Tembo was a managed-Postgres company and changed to coding agents in 2025 (secondary sources, search summary).

- **Isolation:** "Each session runs in a dedicated Linux VM, and no two sessions share the same VM" ([sandbox overview](https://docs.tembo.io/features/sandbox/overview.md)). VMM not named.
- **Triggers:** schedules and events, for example from GitHub, Linear, Slack, Jira or Sentry ([automations](https://docs.tembo.io/features/automations.md)); public API.
- **Self-hosting, including the control plane:** Helm chart on EKS or GKE; sessions run in VMs on separate hosts with nested virtualisation, so each has its own kernel outside the cluster. Needs a licence key; Azure planned for this variant ([Kubernetes overview](https://docs.tembo.io/features/self-hosted/kubernetes/overview.md); [architecture](https://docs.tembo.io/features/self-hosted/kubernetes/architecture.md)). The product page claims "full air-gap support" ([self-hosted](https://www.tembo.io/self-hosted)); no technical guide for it was found.
- **Models:** own keys for OpenAI, Anthropic, xAI, OpenRouter, Bedrock and Vertex, or existing subscriptions ([models](https://docs.tembo.io/features/models.md)).
- **Credentials:** injected into every session as environment variables ([environment variables](https://docs.tembo.io/features/sandbox/environment-variables.md)), therefore readable by the agent. A domain allowlist for the hosted service was not found.
- **Price:** Pro-level plan $60, Max $200 per month; SSO and self-hosting only in Enterprise ([pricing](https://www.tembo.io/pricing)). Closed source.
- **Adoption evidence is thin:** customer numbers in secondary sources contradict each other (from 30 paying to more than 10,000 customers).

**Confidence:** technology primary-sourced; adoption not corroborated.

### Amp Orbs

**What it is.** Amp, originally from Sourcegraph and now an independent company ([about](https://ampcode.com/about); origin from general knowledge), runs each agent thread in an "orb", a fresh hosted machine ([Orbs](https://ampcode.com/docs/orbs)).

- Own harness only, several models; own keys and external subscriptions without extra fee below Enterprise ([pricing](https://ampcode.com/docs/pricing)).
- **[Self-hosted orbs](https://ampcode.com/docs/orbs/self-hosted) on every plan, including the free one**, a notable difference from most competitors. Connection outbound only; agent loop and inference stay on Amp's servers, and tool output (file contents, command output, diffs) is stored there. A Helm chart covers GKE, EKS and AKS.
- Schedules and webhooks ([automations](https://ampcode.com/docs/orbs/automations)). Short-lived OIDC credentials or secrets as variables ([secrets](https://ampcode.com/docs/orbs/handling-secrets)). An egress allowlist and the isolation technology of hosted orbs were not found.
- Free, then $20 per month; SSO from Teams, SCIM in Enterprise ([pricing](https://ampcode.com/docs/pricing)). Closed source.

**Confidence:** primary-sourced; launch date of Orbs not found.

### Harness Cosmos (formerly Augment Code)

Harness announced the purchase of Augment Code's products on 8 October 2026 ([Harness](https://www.harness.io/press-and-news/harness-acquires-augment-code)). Secondary reports speak of selected assets: Cosmos, the Auggie CLI and the context engine ([SD Times](https://sdtimes.com/software-factory/harness-acquires-augment-code-assets-to-advanced-autonomous-sdlc/), search result). Cosmos runs "Experts" (agent configurations) on schedules and on events from GitHub, Jira, Linear and Slack ([docs index](https://docs.augmentcode.com/llms.txt)).

- Each session starts from "a fresh isolated snapshot" ([cloud environments](https://docs.augmentcode.com/cosmos/environments/cloud.md)); isolation technology not documented on this page.
- Self-hosted daemons run tools **directly on the host** and separate sessions by Git worktree at best; that is not a security boundary (own assessment). All LLM calls go to Augment ([self-hosted environments](https://docs.augmentcode.com/cosmos/environments/daemons.md); [workspaces](https://docs.augmentcode.com/cosmos/environments/daemon-workspaces.md)).
- Secrets are exported into the VM at boot ([secrets](https://docs.augmentcode.com/cosmos/config-secrets.md)).
- $20 or $100 per month for up to 50 seats plus usage; SSO in Enterprise ([pricing](https://www.augmentcode.com/pricing)).

**Confidence:** primary-sourced; product in transition.

### Others checked briefly

- **Kiro Web (AWS):** browser agent with one sandbox per task, autonomous mode, schedules, GitHub and GitLab, configurable Internet access ([Kiro Web](https://kiro.dev/docs/web/); [sandbox](https://kiro.dev/docs/web/sandbox/)). A vendor agent with cloud execution; governance and self-hosting were not examined. AWS is a Gartner Challenger.
- **Conductor:** desktop runner for parallel agents; bought by Meta, cloud service read-only on 13 November and closed on 20 November 2026 ([AlternativeTo](https://alternativeto.net/news/2026/11/conductor-0-93-0-sets-cloud-shutdown-dates-after-meta-move/), search snippet). Tembo publishes a [migration guide](https://docs.tembo.io/migrate-from-conductor.md).
- **Agent Orchestrator** (Apache-2.0, about 16,000 stars, very active): supervises Claude Code, Codex and many other agents, as a **desktop application** ([repository](https://github.com/OrchestratorInc/agent-orchestrator)). No isolation boundary of its own was verified.
- **OpenAI Symphony:** Apache-2.0, about 28,500 stars, but last release v0.0.3 and last push on 15 September 2026 ([repository](https://github.com/openai/symphony)). Preview level.

### Ranking: which platforms deserve a book subsection

The ranking is an own judgement. Criteria: fits the definition, adoption evidence, documentation quality of the security properties, and outlook.

| Rank | Platform | Recommendation | Reason |
|---|---|---|---|
| 1 | Warp Oz / Factories | Subsection | Existing anchor; multi-harness; well documented |
| 2 | Coder | Subsection | Only fully self-hosted platform with documented air-gapped operation and own models; model keys never in the workspace |
| 3 | OpenHands | Subsection | Open source with by far the most stars here; multi-harness; self-hosted |
| 4 | Cursor cloud agents / Grok Build | Subsection | Gartner Leader; documented Firecracker isolation and secret-injecting proxy |
| 5 | GitHub Copilot in the cloud | Subsection | Gartner Leader; integrated where the code is; third-party agents |
| 6 | Claude Code in the cloud | Subsection | Gartner Leader; well-documented credential proxy; self-hosted beta. Mention Managed Agents in one sentence |
| 7 | OpenAI Codex Cloud | Subsection | Gartner Leader; VM per task. Treat **Ona** here in one or two sentences |
| 8 | Devin | Subsection | On the market since March 2024; Gartner Challenger; documented Outposts |
| 9 | Factory | Subsection, shorter | Established, but isolation undocumented and private deployment only in preview |
| 10 | Tembo | Short subsection or mention | Best functional match to Oz and strong self-hosting, but weak adoption evidence |
| – | Amp Orbs, Harness Cosmos, Antigravity Remote Agents, Kiro Web | One sentence each | Real products, but new, in transition, or poorly documented isolation |
| – | Ona | No own subsection | Cloud service retired, Codex only, future inside OpenAI open |
| – | Jules, Conductor Cloud, Runloop | Leave out | Closing or closed |
| – | Conductor (desktop), Agent Orchestrator | Leave out | Desktop runners, no governed cloud fleet |
| – | Symphony | Leave out | Too early |
| – | Northflank, Vercel, Cloudflare, Sprites, Blaxel, Koyeb, microsandbox, hopx.ai, AgentCore | Not in this section | Primitives or general platforms; one short paragraph can point to them |
| – | Deno Sandbox, Arrakis | Leave out | Shutting down / dormant |

## Comparison table

"n. d." = not documented on the pages read. Sources are in the sections above.

| Platform | Isolation per agent | Harnesses | Customer infrastructure | Own model/key | Egress allowlist | Credential kept out of the sandbox | Open source | Entry price |
|---|---|---|---|---|---|---|---|---|
| Warp Oz / Factories | Docker container (docs of Enterprise); "isolated sandboxes" (Factories) | Warp, Claude Code, Codex, Pi | Execution only (Enterprise) | Yes, by plan | Yes, with always-allowed hosts | Model key for Warp Agent yes; third-party harnesses no | Client AGPL-3.0; server no | Factories $0 + usage; Scale $250/month |
| Coder | Template decides (container to VM) | Own; CLIs in workspace; ACP experimental | Everything, incl. air-gapped | Yes, incl. self-hosted | Through template; Agent Firewall being phased out | LLM key yes | Core AGPL-3.0 | Free (5 concurrent agents) |
| OpenHands | None, container or pod (Sysbox optional) | Own; Claude Code, Codex, Gemini CLI, Pi, OpenCode | Everything | Yes, incl. local | NetworkPolicy, must be enabled; hostnames need own proxy | No (environment variables) | MIT; Enterprise parts commercial | Free; Teams $500/month |
| Cursor / Grok Build | Firecracker micro-VM | Own | Execution only | Not confirmed for cloud agents | Yes; not on self-hosted machines | Yes, with HTTP secrets | No | $30/month |
| GitHub Copilot | Isolated Linux environment, technology n. d. | Own; Claude and Codex (preview) | Execution through self-hosted Actions runners | Not confirmed for cloud | Yes, default on, documented gaps | n. d. | No | $10/month |
| Claude Code cloud | VM per session | Claude Code | Execution only (beta) | No | Yes, default limited | Yes, GitHub token and network secrets | No | $20/month |
| Codex Cloud | VM per task | Codex | No | No | Yes | Yes, with network secrets | Harness yes; cloud no | ChatGPT plan, price not checked |
| Devin | Own machine per session, VMM n. d. | Own | Execution only (Outposts); dedicated VPC is vendor-hosted | n. d. | Yes (Security Profiles) | No (redacted in output) | No | Free; Pro $20/month |
| Factory | n. d. | Own (Droid) | Execution, private preview; CLI air-gapped | CLI/desktop | Through organisation policy | No (environment variables) | No | Free; Pro $20/month |
| Tembo | VM per session | Claude Code, Codex, Cursor, Amp and others | Everything (EKS/GKE) | Yes | n. d. for hosted service | No (environment variables) | No | $60/month |
| Ona | VM per environment | Codex | Execution in AWS/GCP | Bedrock (OpenAI models) | n. d. | No (environment variables) | Legacy Gitpod repository only | On request |
| Amp Orbs | Own machine, technology n. d. | Own | Execution only, all plans | Yes | n. d. | OIDC option; secrets as variables | No | Free; $20/month |

**Patterns (own synthesis).**

1. **"Self-hosted" usually means only execution.** Warp, Cursor/Grok Build, Claude Code, Devin, Ona and Amp keep the control plane, and most of them also the agent loop and inference, with the vendor. Tool output therefore leaves the network. Only Coder, OpenHands Enterprise and Tembo document the control plane on customer infrastructure.
2. **The customer takes over isolation and egress control together with the machine.** Vendor allowlists and secret proxies often do not apply there (documented for Cursor/Grok Build and Claude Code).
3. **Proxy-injected secrets have become common** (Cursor/Grok Build, Claude Code, Codex Cloud, Antigravity). Several other platforms still pass environment variables.
4. **Harness choice separates neutral platforms** (Warp, Coder, OpenHands, Tembo, partly GitHub) from the platforms of agent vendors.

## Corrections to the current book text

1. **Oz naming:** Warp now leads with Warp Factories (August 2026); Oz remains for standalone cloud-agent workflows.
2. **Oz harnesses:** Pi is a fourth harness. Cross-harness memory is an Enterprise **Research Preview**, not a general feature.
3. **Oz self-hosting:** only execution; Warp hosts the control plane, and there is no offline mode.
4. **Table, "Bring your own model" for Oz** ("Business tier (key); Enterprise (BYOLLM)"): individuals and small organisations can use own keys on lower plans; for Factories, team keys need Scale or Enterprise.
5. **Table, "Open source" for Oz** ("No"): the Warp **client** is AGPL-3.0 since 28 April 2026; the server is proprietary.
6. **"Docker container is the weakest boundary":** still the only explicit statement in Warp's docs, but the Factories docs mention a Namespace sandbox. Phrase it with this limit.
7. **Cloudflare Sandboxes:** the Research Note is outdated. Cloudflare documents one micro-VM with its own kernel per container instance; do not name Firecracker.
8. **Runloop:** remove; support ended on 13 November 2026.
9. **Deno Deploy:** shuts down six months after 9 October 2026.
10. **Blaxel** belongs to Baseten, **Koyeb** to Mistral AI.
11. **Northflank** ("Kata, Firecracker or gVisor"): current docs name Kata/Cloud Hypervisor micro-VMs and gVisor, not Firecracker. In the customer's cloud, isolation must be switched on.
12. **Coder Tasks** was removed. Replace by Coder Agents (GA 9 September 2026) and Agent Relay. Aider and Goose as examples come from the old feature.
13. **microsandbox:** vendor claim is now below 100 ms, not about 200 ms; still beta.
14. **Arrakis:** no activity since June 2025.
15. **hopx.ai:** the on-premise and bring-your-own-cloud claim was not found any more; remove sentence and note.
16. **AWS Bedrock AgentCore** is a general agent platform, not a hosted-sandbox product only.

## What could not be confirmed

- Why Runloop closes, and whether OpenAI bought it.
- Isolation technology of the hosted sandboxes of GitHub, Factory, Devin, Codex Cloud, Claude Code, Amp and Cosmos beyond the words "VM" or "isolated".
- Own API keys for cloud sessions of Cursor/Grok Build and GitHub Copilot.
- Air-gapped operation of OpenHands Enterprise and Tembo beyond marketing statements.
- Reliable customer numbers for Tembo, Factory and Coder Agents.
- Independent verification of any isolation claim in this note. All are vendor documentation.

## Addendum: second check of selected claims (2026-12-17)

After the research pass, the most consequential claims were checked again directly on the vendor pages. Confirmed: Cloudflare's micro-VM per container instance, the removal of Coder Tasks, Coder's limit of five concurrent agents and its "No API keys in workspaces" design, Runloop's wind-down, Deno Deploy's shutdown, the Cursor rename on cursor.com, Firecracker and HTTP secrets in Grok Build, Warp's hosted control plane and key delivery for third-party harnesses, Pi as a Warp harness, Codex Cloud's network secrets, Devin Outposts, Tembo's VM per session, and the bypass warning for GitHub's agent firewall.

Details that go beyond the sections above:

- **Grok Build, default egress:** "The agent has internet access by default." The modes are "Allow all network access", "Default + allowlist" and "Allowlist only". The same page warns that a wildcard for the artifact-upload S3 host "opens egress to every bucket in the region and creates an exfiltration path for a prompt-injected agent" ([network security](https://docs.grok.com/build/agents-window/cloud-agent/security-network.md)).
- **Claude Code self-hosted environments:** the Claude Code process itself runs on the customer's runner. "Session content goes to Anthropic in both cases", but model requests can be routed to Amazon Bedrock or Google Cloud's Agent Platform. This qualifies "Own model/key: No" in the comparison table ([self-hosted environments](https://code.claude.com/docs/en/self-hosted-environments.md)).
- **Devin Security Profiles:** a network policy applies to shell commands, browsing, package installs and scripts, but not to MCP servers (managed separately) and not to "Local Hands" tools, which run on the user's computer ([Security Profiles](https://docs.devin.ai/product-guides/security-profiles.md)).
- **OpenHands:** the runtime for new conversations can be the host or a container, and a server that does not offer Docker starts conversations locally ([Docker execution](https://docs.openhands.dev/openhands/usage/agent-canvas/backend-setup/docker-execution.md)).
- **Factory, Droid sandbox:** an operating-system sandbox (Seatbelt on macOS, bubblewrap and seccomp on Linux, Microsoft MXC on Windows) that must be switched on with `sandbox.enabled`, for a user, a project or the organisation. Once enabled, network access is denied except for Factory's own domains, WorkOS authentication domains and the listed `allowedDomains`; reads are allowed everywhere, writes only in the working directory ([Sandbox](https://docs.factory.com/autonomy-and-safety/sandbox)). Whether and how it is applied on the hosted machines is not stated on this page. Customer-side sandboxes are provisioned by "OpenCompute" ([OpenCompute](https://docs.factory.com/opencompute/overview)).

## Sources

All accessed on 2026-12-17 unless the text marks them as August notes or search results.

1. Warp newsroom – <https://www.warp.dev/newsroom/2026/2/10/warp-launches-oz-the-orchestration-platform-for-cloud-coding-agents>
2. Warp article, 27 August 2026 – <https://www.warp.dev/articles/warp-terminal-history-and-warp-factories>
3. Transitioning from Oz to Warp Factories – <https://docs.warp.dev/platform/transitioning-from-oz/>
4. platform architecture – <https://docs.warp.dev/platform/architecture/>
5. Warp Factories overview – <https://docs.warp.dev/factories/>
6. factory definition as code – <https://docs.warp.dev/factories/factory-as-code/>
7. multi-agent orchestration – <https://docs.warp.dev/platform/orchestration/>
8. Enterprise architecture and deployment – <https://docs.warp.dev/enterprise/enterprise-features/architecture-and-deployment/>
9. enterprise documentation set – <https://docs.warp.dev/_llms-txt/enterprise.txt>
10. Warp-hosted execution – <https://docs.warp.dev/factories/warp-hosting/>
11. Previewing URLs – <https://docs.warp.dev/factories/preview-urls/>
12. agent harnesses – <https://docs.warp.dev/factories/harnesses/>
13. pricing – <https://www.warp.dev/pricing>
14. repository – <https://github.com/warpdotdev/oz-agent-worker>
15. self-hosting overview – <https://docs.warp.dev/factories/self-hosting/>
16. cloud agent FAQs – <https://docs.warp.dev/platform/faqs/>
17. factory security – <https://docs.warp.dev/factories/security/>
18. `networkPolicy` reference – <https://docs.warp.dev/factories/factory-as-code/#networkpolicy>
19. cloud providers – <https://docs.warp.dev/platform/integrations/cloud-providers/>
20. automation-platform documentation set – <https://docs.warp.dev/_llms-txt/automation-platform.txt>
21. factory billing – <https://docs.warp.dev/support-and-community/plans-and-billing/factory-billing/>
22. announcement – <https://www.warp.dev/blog/warp-is-now-open-source>
23. warpdotdev/warp – <https://github.com/warpdotdev/warp>
24. The New Stack – <https://thenewstack.io/warp-open-source-client/>
25. concepts – <https://vercel.com/docs/sandbox/concepts>
26. docs, updated 16 December 2026 – <https://vercel.com/docs/sandbox>
27. vercel/sandbox – <https://github.com/vercel/sandbox>
28. sandbox firewall – <https://vercel.com/docs/sandbox/concepts/firewall>
29. pricing – <https://vercel.com/docs/sandbox/pricing>
30. Containers architecture – <https://developers.cloudflare.com/containers/concepts/architecture/>
31. Sandboxes on Cloudflare – <https://developers.cloudflare.com/sandbox/>
32. Sandbox SDK 0.x architecture – <https://developers.cloudflare.com/sandbox/sdk/concepts/architecture/>
33. cloudflare/sandbox-sdk – <https://github.com/cloudflare/sandbox-sdk>
34. sandbox security – <https://developers.cloudflare.com/sandbox/concepts/security/>
35. Cloudflare changelog, 13 April 2026 – <https://developers.cloudflare.com/changelog/post/2026-04-13-containers-sandbox-ga/>
36. Sprites overview – <https://docs.fly.io/sprites/>
37. devclass report – <https://www.devclass.com/ai-ml/2026/01/13/flyio-introduces-sprites-lightweight-persistent-vms-to-isolate-agentic-ai/4079557>
38. docs index – <https://docs.fly.io/llms.txt>
39. Sprite networking, Sprites 1 – <https://docs.fly.io/sprites/concepts/networking>
40. fly.io/sprites – <https://fly.io/sprites/>
41. transition guides – <https://docs.runloop.ai/docs/transitions/overview>
42. The Next Web – <https://thenextweb.com/news/baseten-acquires-blaxel-ai-agent-sandboxes>
43. Baseten – <https://www.baseten.co/blog/blaxel-is-joining-baseten-to-build-the-future-of-agentic-cloud/>
44. Blaxel – <https://blaxel.ai/blog/blaxel-is-joining-baseten-to-build-the-future-of-agentic-infrastructure>
45. docs index – <https://docs.blaxel.ai/llms.txt>
46. pricing – <https://blaxel.ai/pricing>
47. overview – <https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html>
48. Runtime: microVMs – <https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-how-it-works.html>
49. Koyeb blog – <https://www.koyeb.com/blog/koyeb-is-joining-mistral-ai-to-build-the-future-of-ai-infrastructure>
50. TechCrunch – <https://techcrunch.com/2026/02/17/mistral-ai-buys-koyeb-in-first-acquisition-to-back-its-cloud-ambitions>
51. Koyeb sandbox docs – <https://www.koyeb.com/docs/sandboxes>
52. Deno blog, 9 October 2026 – <https://deno.com/blog/cloudflare>
53. docs – <https://docs.deno.com/sandbox/>
54. quickstart – <https://northflank.com/docs/v1/application/cloud-harness/quickstart.md>
55. configuration – <https://northflank.com/docs/v1/application/cloud-harness/configure-and-manage-cloud-harnesses.md>
56. docs index – <https://northflank.com/docs/llms.txt>
57. sandboxes on Northflank's cloud – <https://northflank.com/docs/v1/application/sandboxes/sandboxes-on-northflank-cloud.md>
58. product page – <https://northflank.com/product/sandboxes>
59. sandboxes in your own cloud – <https://northflank.com/docs/v1/application/sandboxes/sandboxes-in-your-own-cloud.md>
60. pricing – <https://northflank.com/pricing>
61. vendor blog post – <https://northflank.com/blog/modal-vs-vercel-sandbox>
62. migration guide – <https://coder.com/docs/coder-agents/tasks-to-chats-migration>
63. announcement – <https://coder.com/blog/introducing-coder-agents>
64. GA post – <https://coder.com/blog/coder-agents-ga>
65. architecture – <https://coder.com/docs/coder-agents/architecture>
66. Coder Agents – <https://coder.com/docs/coder-agents>
67. sandboxing agents – <https://coder.com/docs/templates/extending-templates/sandbox-agents>
68. agent isolation – <https://coder.com/docs/coder-agents/platform-controls/agent-isolation>
69. ACP sub-agents – <https://coder.com/docs/coder-agents/acp-subagents>
70. Agent Relay – <https://coder.com/docs/agent-relay>
71. models – <https://coder.com/docs/coder-agents/models>
72. AI Governance – <https://coder.com/docs/ai-governance>
73. Agent Firewall – <https://coder.com/docs/ai-governance/agent-firewall>
74. repository – <https://github.com/coder/coder>
75. pricing – <https://coder.com/pricing>
76. licensing and usage – <https://coder.com/docs/coder-agents/licensing-usage>
77. repository – <https://github.com/superradcompany/microsandbox>
78. repository – <https://github.com/abshkbh/arrakis>
79. hopx.ai – <https://hopx.ai/>
80. hopx-ai/hopx – <https://github.com/hopx-ai/hopx>
81. docs index – <https://docs.hopx.ai/llms.txt>
82. announcement – <https://cognition.com/blog/introducing-devin>
83. docs – <https://docs.devin.ai/>
84. deployment overview – <https://docs.devin.ai/enterprise/deployment/overview>
85. Outposts – <https://docs.devin.ai/cloud/outposts/overview>
86. Automations – <https://docs.devin.ai/product-guides/automations>
87. Security Profiles – <https://docs.devin.ai/product-guides/security-profiles>
88. Devin Connect – <https://docs.devin.ai/enterprise/deployment/devin-connect>
89. Secrets – <https://docs.devin.ai/product-guides/secrets>
90. pricing – <https://devin.ai/pricing>
91. Virtualization Review – <https://virtualizationreview.com/articles/2026/06/05/ai-firms-push-cloud-giants-from-leaders-quadrant-in-gartner-ai-coding-report.aspx>
92. changelog – <https://cursor.com/changelog/0-50>
93. The New Stack – <https://thenewstack.io/spacex-cursor-grok-build/>
94. Analytics India Magazine – <https://analyticsindiamag.com/ai-news/goodbye-cursor-spacex-rebrands-ai-coding-tool-as-grok-build>
95. security – <https://docs.grok.com/build/agents-window/cloud-agent/security.md>
96. Automations – <https://docs.grok.com/build/agents-window/cloud-agent/automations.md>
97. Self-hosted machines – <https://docs.grok.com/build/agents-window/cloud-agent/self-hosted.md>
98. pools – <https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/pool.md>
99. network security – <https://docs.grok.com/build/agents-window/cloud-agent/security-network.md>
100. pricing – <https://grok.com/pricing>
101. repository – <https://github.com/OpenHands/OpenHands>
102. architecture – <https://docs.openhands.dev/openhands/usage/agent-canvas/architecture.md>
103. Docker execution – <https://docs.openhands.dev/openhands/usage/agent-canvas/backend-setup/docker-execution.md>
104. enterprise architecture – <https://docs.openhands.dev/enterprise/architecture.md>
105. ACP agents – <https://docs.openhands.dev/openhands/usage/agent-canvas/acp-agents.md>
106. Enterprise vs. open source – <https://docs.openhands.dev/enterprise/enterprise-vs-oss.md>
107. Enterprise – <https://docs.openhands.dev/enterprise.md>
108. blog – <https://www.openhands.dev/blog/open-source-ai-coding-agents>
109. sandbox network access – <https://docs.openhands.dev/enterprise/k8s-install/sandbox-network-access.md>
110. secrets – <https://docs.openhands.dev/sdk/guides/secrets.md>
111. pricing – <https://www.openhands.dev/pricing>
112. Factory – <https://factory.com/news/factory-is-ga>
113. network and deployment – <https://docs.factory.com/enterprise/network-and-deployment>
114. docs – <https://docs.factory.com/>
115. BYOK – <https://docs.factory.com/model-independence/byok>
116. air-gapped deployment – <https://docs.factory.com/enterprise/airgapped-deployment>
117. prerequisites – <https://docs.factory.com/environments/prerequisites>
118. organisation pricing – <https://docs.factory.com/pricing/organizations>
119. pricing – <https://factory.com/pricing>
120. GitHub changelog – <https://github.blog/changelog/2025-05-19-github-copilot-coding-agent-in-public-preview/>
121. GitHub blog – <https://github.blog/news-insights/company-news/welcome-home-agents/>
122. overview – <https://docs.github.com/en/copilot/concepts/copilot-surfaces/copilot-on-github>
123. cloud sandboxes – <https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/about-cloud-sandboxes>
124. custom environments – <https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/create-a-custom-environment>
125. third-party agents – <https://docs.github.com/en/copilot/concepts/agent-capabilities/about-agents/about-third-party-coding-agents>
126. plans and docs navigation – <https://docs.github.com/en/copilot/get-started/plans>
127. firewall – <https://docs.github.com/en/copilot/how-tos/use-copilot-agents/coding-agent/customize-the-agent-firewall>
128. BYOK – <https://docs.github.com/en/copilot/concepts/models/bring-your-own-key>
129. audit events – <https://docs.github.com/en/copilot/reference/agentic-audit-log-events>
130. GitHub – <https://github.blog/news-insights/company-news/github-recognized-as-a-leader-in-the-gartner-magic-quadrant-for-enterprise-ai-coding-agents-for-the-third-year-in-a-row/>
131. announcement – <https://claude.com/blog/claude-code-on-the-web>
132. cloud environments – <https://code.claude.com/docs/en/cloud-environments.md>
133. cloud scheduled tasks – <https://code.claude.com/docs/en/routines>
134. Self-hosted environments – <https://code.claude.com/docs/en/self-hosted-environments>
135. cloud sessions – <https://code.claude.com/docs/en/claude-code-on-the-web>
136. pricing – <https://claude.com/pricing>
137. self-hosted sandbox – <https://platform.claude.com/docs/en/managed-agents/choosing-an-environment>
138. overview – <https://platform.claude.com/docs/en/managed-agents/overview>
139. OpenAI – <https://openai.com/index/introducing-codex/>
140. cloud environments – <https://learn.chatgpt.com/docs/environments/cloud-environments.md>
141. legacy access – <https://learn.chatgpt.com/docs/cloud/internet-access.md>
142. self-hosted environments – <https://developers.openai.com/api/docs/guides/agents-api/environments/self-hosted.md>
143. Agent Security – <https://learn.chatgpt.com/docs/enterprise/agent-security.md>
144. Compliance API – <https://learn.chatgpt.com/docs/enterprise/compliance-api.md>
145. OpenAI on Ona – <https://openai.com/index/openai-to-acquire-ona/>
146. OpenAI – <https://openai.com/index/gartner-2026-agentic-coding-leader>
147. ona.com – <https://ona.com/>
148. billing – <https://ona.com/docs/ona/billing/overview>
149. runners – <https://ona.com/docs/ona/runners/overview>
150. limits – <https://ona.com/docs/ona/automations/plans-and-limits>
151. agent environments – <https://ona.com/docs/ona/environments/agent-environments>
152. Veto – <https://ona.com/docs/ona/guardrails/veto>
153. Jules changelog – <https://jules.google/docs/changelog/>
154. TechRadar – <https://techradar.com/pro/google-kills-off-jules-its-ai-coding-agent-which-promised-to-do-all-the-jobs-you-didnt-want-to>
155. Remote Agents – <https://antigravity.google/docs/remote-agents/>
156. TestingCatalog – <https://www.testingcatalog.com/cloud-execution-is-coming-to-antigravity-soon/>
157. docs – <https://docs.tembo.io/llms.txt>
158. pricing page – <https://www.tembo.io/pricing>
159. sandbox overview – <https://docs.tembo.io/features/sandbox/overview.md>
160. automations – <https://docs.tembo.io/features/automations.md>
161. Kubernetes overview – <https://docs.tembo.io/features/self-hosted/kubernetes/overview.md>
162. architecture – <https://docs.tembo.io/features/self-hosted/kubernetes/architecture.md>
163. self-hosted – <https://www.tembo.io/self-hosted>
164. models – <https://docs.tembo.io/features/models.md>
165. environment variables – <https://docs.tembo.io/features/sandbox/environment-variables.md>
166. about – <https://ampcode.com/about>
167. Orbs – <https://ampcode.com/docs/orbs>
168. pricing – <https://ampcode.com/docs/pricing>
169. Self-hosted orbs – <https://ampcode.com/docs/orbs/self-hosted>
170. automations – <https://ampcode.com/docs/orbs/automations>
171. secrets – <https://ampcode.com/docs/orbs/handling-secrets>
172. Harness – <https://www.harness.io/press-and-news/harness-acquires-augment-code>
173. SD Times – <https://sdtimes.com/software-factory/harness-acquires-augment-code-assets-to-advanced-autonomous-sdlc/>
174. docs index – <https://docs.augmentcode.com/llms.txt>
175. cloud environments – <https://docs.augmentcode.com/cosmos/environments/cloud.md>
176. self-hosted environments – <https://docs.augmentcode.com/cosmos/environments/daemons.md>
177. workspaces – <https://docs.augmentcode.com/cosmos/environments/daemon-workspaces.md>
178. secrets – <https://docs.augmentcode.com/cosmos/config-secrets.md>
179. pricing – <https://www.augmentcode.com/pricing>
180. Kiro Web – <https://kiro.dev/docs/web/>
181. sandbox – <https://kiro.dev/docs/web/sandbox/>
182. AlternativeTo – <https://alternativeto.net/news/2026/11/conductor-0-93-0-sets-cloud-shutdown-dates-after-meta-move/>
183. migration guide – <https://docs.tembo.io/migrate-from-conductor.md>
184. repository – <https://github.com/OrchestratorInc/agent-orchestrator>
185. repository – <https://github.com/openai/symphony>
