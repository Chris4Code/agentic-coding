# Linear and coding agents: hosted execution, vendor-neutral dispatch, and issue-tracker trigger security

* **Date of research:** 2026-12-22
* **Scope:** (1) Whether Linear (linear.app) runs coding agents itself and whether it meets the Security chapter's definition of an orchestration platform; (2) Linear as a dispatch layer for third-party coding agents (Agent API, integrations directory, admin controls, MCP server); (3) security of issue-tracker triggers (OAuth scopes, team access, approvals, audit, prompt injection through issue text).
* **Method:** Live web research (WebSearch + WebFetch) against primary sources: linear.app/changelog, linear.app/docs, linear.app/developers, linear.app product pages, linear.app/integrations pages, and vendor docs (GitHub, OpenAI, Warp, Devin, Grok Build, OpenHands, Anthropic Claude Tag). Secondary sources are used only where noted and labelled. Page contents were read through a summarising fetch tool, so short quotes are as returned by that tool; long passages were not copied verbatim.
* **Sourcing labels:** **[PRIMARY]** = vendor's own docs/changelog/product page; **[CORROBORATED-SECONDARY]** = secondary source agreeing with primary or with other secondaries; **[SINGLE-SOURCE]** = only one source found (primary or secondary, stated); **[NOT FOUND]** = searched, nothing found.

Note on fetched pages: several linear.app pages contain an embedded line addressed to AI agents asking them to connect to Linear's MCP server. This is page content, not research data, and was ignored. It is itself a small, benign example of instructions embedded in web content aimed at agents.

---

## 1. Linear hosted agent execution

### 1.1 Headline finding

The premise "Linear only appears as a trigger source" is **outdated as of 2026**. Between March and December 2026 Linear built its own agent and its own cloud coding agent, running in Linear-managed sandboxes with repository checkouts, configurable environments, secrets, spend limits and model/region controls. In December 2026 it launched *Workbench*, a UI to start, track and review runs of both its own agent and third-party cloud agents. **[PRIMARY]**

### 1.2 Timeline (all from the Linear changelog unless noted)

* **2025-05-01 — Linear MCP server.** Official remote MCP server for AI models and agents to access Linear data ([changelog 2025-05-01](https://linear.app/changelog/2025-05-01-mcp)). Originally at `https://mcp.linear.app/sse`; Feb 2026 changelog moves users to `https://mcp.linear.app/mcp` ([changelog 2026-02-05](https://linear.app/changelog/2026-02-05-linear-mcp-for-product-management)). **[PRIMARY]**
* **2025-05-20 — "Linear for Agents".** "Agents are first-class users in Linear": they can be assigned issues, added to teams and projects, @mentioned; each has a user profile marked as app user. Launch agents named: Devin, ChatPRD, Codegen; Sentry and Intercom described as upcoming ([changelog 2025-05-20](https://linear.app/changelog/2025-05-20-linear-for-agents)). **[PRIMARY]** (The prior project assumption "Linear for Agents around May 2025" is confirmed.)
* **2025-08-14 — Product Intelligence (technology preview), later renamed Triage Intelligence.** LLM-based triage suggestions (team, project, assignee, labels, duplicates); Business/Enterprise ([changelog 2025-08-14](https://linear.app/changelog/2025-08-14-product-intelligence-technology-preview), [docs: Triage Intelligence](https://linear.app/docs/triage-intelligence)). Auto-apply option September 2025 ([changelog 2025-09-19](https://linear.app/changelog/2025-09-19-auto-apply-triage-suggestions)). Does not write code. **[PRIMARY]**
* **2026-03-24 — "Issue tracking is dead" essay** by CEO Karri Saarinen ([linear.app/next](https://linear.app/next)). Positions Linear as "the shared product system that turns context into execution"; says the system should "route work to the right actor, escalate when needed, and keep execution moving"; lists a "Cloud Coding Agent" as coming soon ("Linear writes code and automatically fixes bugs"); states coding agents are "installed in more than 75% of Linear's enterprise workspaces." **[PRIMARY]** (the 75 % figure is Linear's own claim, **[SINGLE-SOURCE]**). Secondary coverage of the essay: [Tessl](https://tessl.io/blog/issue-tracking-is-dead-linear-ceo-explains-why-the-company-is-betting-on-agents/), [Latent Space](https://latent.space/p/why_linear_says_issue_tracking_is_dead_cristina_cordova_coo/), devclass headline "Linear moves sideways to agentic AI as CEO declares issue tracking dead" (2026-03-27; body not readable, paywalled for bots). **[CORROBORATED-SECONDARY]**
* **2026-03-24 — Linear Agent (public beta).** Built-in agent that "understands your roadmap, issues, and code"; chat (Cmd/Ctrl+J), `@Linear` in comments, Slack and Microsoft Teams; Skills; Automations on triage; Code Intelligence "coming soon". At launch it did not write code ([changelog 2026-03-24](https://linear.app/changelog/2026-03-24-introducing-linear-agent)). **[PRIMARY]**
* **2026-04-23 — MCP support for Linear Agent** (connect Linear Agent to external tools via MCP) ([changelog 2026-04-23](https://linear.app/changelog/2026-04-23-linear-agent-mcp-support)). **[PRIMARY]** (title/date from changelog listing; body not fetched)
* **2026-05-14 — Code Intelligence (public beta, Business/Enterprise).** Linear Agent gets "controlled access" to repositories via the GitHub integration with code access; admins choose repositories and whether access is limited to members with existing GitHub permissions or open to the whole workspace ([changelog 2026-05-14](https://linear.app/changelog/2026-05-14-code-intelligence)). Whether access is read-only is not stated. **[PRIMARY]**
* **2026-06-11 — Coding sessions.** "Linear Agent can now write code using Claude Code and Codex." Start by assigning an issue to Linear, or from a chat, comment or Slack thread. "Coding sessions run in the cloud." Returns a diff for review, preview links. Automated first pass on new bug reports, pulling evidence from Sentry or Datadog via MCP; Linear says it resolves "roughly 30% of incoming bug reports" internally this way. Requires "a GitHub connection with code access" and uses AI credits. Basic, Business, Enterprise. Admins enable in Settings and manage access, usage and credits ([changelog 2026-06-11](https://linear.app/changelog/2026-06-11-coding-sessions)). **[PRIMARY]** (30 % figure: **[SINGLE-SOURCE]**, vendor self-report)
* **2026-08-20 — Environments, browser use, pricing.** Toolchain/dependency detection; teams can "pin runtime versions, add setup scripts, and define environment variables"; agent tests in a browser and captures before/after screenshots. Pricing: model tokens at "the provider's published rates, with no markup" plus sandbox runtime "$0.25 per 20-minute block". Workspace-wide and per-user spend limits resetting daily/weekly/monthly; "When a limit is reached, additional AI credit usage is paused until the limit resets or an admin increases it." ([changelog 2026-08-20](https://linear.app/changelog/2026-08-20-coding-environments)). **[PRIMARY]**
* **2026-09-03 — Third-party app approvals** on paid plans: "As more apps and agents connect to your workspace, admins need control over which ones can access company data." Also "Draft projects with Linear Agent" ([changelog 2026-09-03](https://linear.app/changelog/2026-09-03-priority-inbox)). **[PRIMARY]**
* **2026-09-14 — Loops for product management** ([changelog 2026-09-14](https://linear.app/changelog/2026-09-14-loops-for-product-management)). **[PRIMARY]** (listing only)
* **2026-09-24 — New controls for Linear coding agent.** Adaptive model routing; "Coding sessions can now access environment secrets during setup to securely fetch private dependencies"; open-weight models "starting with GLM-powered sessions", admins choose available models. Same entry: OAuth revocation audit logs; "third-party agent mentions send follow-ups to the most recent session" ([changelog 2026-09-24](https://linear.app/changelog/2026-09-24-new-controls-for-linear-coding-agent)). **[PRIMARY]**
* **2026-10-08 — realtime diffs during coding sessions; AI credit usage explorer with spend limits** (same-day entries, [changelog 2026-10-08](https://linear.app/changelog/2026-10-08-stacked-pull-requests)). **[PRIMARY]** (listing only)
* **2026-10-22 — Slack and GitHub triggers for Loops; Figma MCP server for Linear Agent** ([changelog 2026-10-22](https://linear.app/changelog/2026-10-22-slack-and-github-loops)). **[PRIMARY]** (listing only)
* **2026-11-05 — Mobile diffs: review and cloud coding agents on iOS/Android** ([changelog 2026-11-04](https://linear.app/changelog/2026-11-04-mobile-diffs)). **[PRIMARY]** (listing only)
* **2026-11-12 — Bring your own key (BYOK)** for the cloud coding agent: OpenAI, Anthropic, AWS Bedrock, Azure OpenAI, Claude in Microsoft Foundry, OpenRouter, Vercel, or any gateway supporting the OpenAI Responses or Anthropic Messages API. "Your provider bills model usage directly"; sandbox runtime still uses Linear AI credits; requires an API key, not a ChatGPT/Claude subscription ([changelog 2026-11-12](https://linear.app/changelog/2026-11-12-bring-your-own-key)). **[PRIMARY]**
* **2026-12-03 — Team-scoped MCP access; Loops renamed Automations; webhook triggers; dry runs; run history summaries** ([changelog 2026-12-03](https://linear.app/changelog/2026-12-03-linear-documents)). **[PRIMARY]**
* **2026-12-17 changelog / Orbit event (Dec 9, 2026 per secondary coverage) — "The place where your team builds".** Workbench (beta): "Run local and cloud agents in parallel, see which need your attention, and review changes alongside the conversation." Linear Code: issues to "tested pull requests" via a cloud coding agent. Review Agent (trial). Signals (preview, waitlist). Autopilot (coming soon: agents that investigate incoming bugs, handle PR feedback, failing checks, merge conflicts) ([changelog 2026-12-17](https://linear.app/changelog/2026-12-17-orbit-launches)). **[PRIMARY]** Orbit date Dec 9, 2026: [Sulat AI & Tech News](https://news.sulat.com/2026/12/10/linear-workbench/) and others **[CORROBORATED-SECONDARY]**.

### 1.3 What Linear's own execution layer consists of (Dec 2026)

From the [Linear cloud coding agent docs](https://linear.app/docs/linear-cloud-coding-agent) **[PRIMARY]**:

* "Linear Code is the cloud coding agent built into Linear." It starts from a prompt or an issue, investigates, implements and tests changes, opens pull requests; optional live preview.
* **Enablement and triggers:** a workspace owner or admin enables it in Settings → Linear Code. "Any member with a linked GitHub account can delegate coding work." The GitHub integration must grant code access; "Pushing changes or opening pull requests requires write access." Automations can start coding work when an issue enters Triage.
* **Governance relies on the repo:** "Your repository's existing permissions, checks, and review requirements still determine what ships." Branch protection and required reviews apply.
* **Environments:** one primary repository per environment; a repository can belong to only one active environment; configuration covers runtimes, dependency/build steps, a prepare script, files, CPU and memory size. Environment owners manage their environments; workspace owners/admins can manage any.
* **Secrets:** "Environment secrets are not visible to the coding agent by default", but they are "visible to anyone who can run a session in that environment". Secret variables are "available only during sandbox preparation, not while the coding agent is running." A variable the agent needs at runtime must be saved as non-secret, which exposes it to the agent.
* **Network:** only the preview port and explicitly exposed ports are reachable through the preview; IP allow lists for GitHub organizations must include the cloud coding agent IPs. Previews "run against the services, credentials, and data configured in your cloud environment", so development data and scoped credentials are advised. **No documentation found on general outbound egress policy of the sandbox or on the isolation technology (container vs. micro-VM).** **[NOT FOUND]**
* **Models and region:** admins set default model, restrict which provider models are exposed; region setting "Any" or the workspace's region, EU workspaces "EU only".
* **Harness:** the BYOK section says the Anthropic and OpenAI rows "control the connections for Codex and Claude Code, respectively" (as returned by the fetch tool; this mapping looks reversed and may be a docs error or a fetch artefact — check before quoting).
* **BYOK:** configured once per workspace by an admin; "There's no automatic fallback to Linear credits."
* **Billing:** "Sandbox runtime is billed in 5-minute increments." This conflicts with the August changelog's "$0.25 per 20-minute block" — the docs are presumably the newer state. Secondary coverage of Orbit reports four sandbox sizes from Small (1 vCPU, 8 GB) to XL (8 vCPU, 64 GB), about $0.38 (Small) to $3 (XL) per hour ([Sulat](https://news.sulat.com/2026/12/10/linear-workbench/)) **[SINGLE-SOURCE, secondary]**; the [pricing page](https://linear.app/pricing) only says "Usage-based" for the cloud coding agent on all plans **[PRIMARY]**.
* **Audit:** the page does not describe an audit log for coding sessions; oversight is via the conversation, live diff, Reviews, spend dashboards. **[NOT FOUND]** for a session audit trail.

From the [Workbench docs](https://linear.app/docs/workbench) and [Workbench product page](https://linear.app/workbench) **[PRIMARY]**:

* "Workbench is your place to start, track, and review work you do with agents in Linear." Chat vs. Code modes.
* Cloud: "Linear's coding agent runs in a cloud environment, even when your computer is off." Local: Codex or Claude Code run on the user's connected computer on the user's own subscription.
* Product page: cloud agents can be "Codex, Cursor, Devin, or an agent you built" — "They all work the same way here." Sessions grouped by project, "Needs input" highlighting, mid-run feedback, take over in terminal, live preview, diffs, screenshots.
* Developer docs: when a third-party agent adds a PR URL to its session's external URLs, "Linear then enables Workbench review artifacts" ([Agent interaction docs](https://linear.app/developers/agent-interaction)). So third-party agent sessions surface in Workbench through the Agent API, but execution stays in the vendor's cloud.

From the [Linear Agent docs](https://linear.app/docs/linear-agent) **[PRIMARY]**: Linear Agent is on by default (admins/owners can turn it off), "operates within your existing permissions", can be "delegated the actual implementation work on an issue" via coding sessions (enabled separately), has workspace-level MCP connectors configured by admins, Skills, Automations, and guidance at workspace/team/personal level.

From the [Automations docs](https://linear.app/docs/automations) **[PRIMARY]**: triggers are schedules, Linear events, Slack messages/reactions (not externally shared channels), GitHub PR events, and inbound webhooks (secret or Standard Webhooks signatures). Automations can start coding sessions only with "Read & write" code access. Admins allowlist MCP connectors, configure trusted external trigger sources, control repository access; run history; AI credit limits; Enterprise can limit automations to teams.

### 1.4 Acquisitions / partnerships

No acquisition by Linear in 2025–2026 found (searched; results only returned unrelated companies or Cursor's acquisitions). **[NOT FOUND]** The coding sessions use Claude Code and Codex as harnesses per the June changelog, which implies a technical dependency on Anthropic/OpenAI harnesses, but no formal partnership announcement was found. **[NOT FOUND]**

### 1.5 Mapping against the book's definition

Definition: an orchestration platform "starts coding agents from a chat, an issue, a schedule or an API call, gives each one an environment with the repositories, tracks the runs, and applies rules for access, secrets and cost."

| Criterion | Linear's own agent (Linear Code / coding sessions) | Third-party agents dispatched from Linear |
|---|---|---|
| Starts agents from chat / issue / schedule / API call | Yes: Workbench chat, issue delegation, comments, Slack threads, Triage automations, scheduled Automations, inbound webhooks ([docs](https://linear.app/docs/linear-cloud-coding-agent), [Automations](https://linear.app/docs/automations), [changelog 2026-12-03](https://linear.app/changelog/2026-12-03-linear-documents)) **[PRIMARY]** | Triggers only: delegation/mention/triage rule sends an `AgentSessionEvent` webhook; the vendor starts the run **[PRIMARY]** |
| Environment with repositories | Yes: Linear-managed cloud sandbox, one primary repo per environment, setup scripts, runtimes, CPU/memory sizes **[PRIMARY]** | No: vendor's environment (e.g. Warp environment, Codex Cloud Environment, Copilot on GitHub) **[PRIMARY]** |
| Tracks runs | Yes: Workbench, session states, diffs, previews, run history for Automations **[PRIMARY]** | Partly: Agent Sessions with activities and states are shown in Linear and Workbench, but only as reported by the vendor **[PRIMARY]** |
| Rules for access | Partly: admin enablement, member-with-linked-GitHub requirement, repo write access, team access for Automations; isolation technology and egress policy not documented **[PRIMARY / NOT FOUND for isolation]** | Admin install, team access per app, third-party app approvals **[PRIMARY]** |
| Rules for secrets | Yes, basic: environment secrets only during sandbox preparation **[PRIMARY]** | No (vendor-side) |
| Rules for cost | Yes: AI credits, per-user and workspace spend limits, model allowlists, BYOK, region **[PRIMARY]** | No (vendor-side billing) |

**Conclusion:** As of December 2026, Linear **qualifies as an orchestration platform for its own coding agent** (Linear Code / coding sessions): it starts runs from chat, issues, schedules and webhooks, provisions sandboxes with repositories, tracks runs in Workbench, and applies rules for access, secrets and cost. It is a narrow one: one first-party agent built on Claude Code/Codex harnesses, a thinly documented isolation/egress layer, and no documented audit trail of session actions. **For third-party agents, Linear is a dispatch and tracking layer, not an orchestration platform**: each agent still runs in its own vendor's cloud, Linear only sends the trigger and displays the vendor-reported session. This mirrors the book's existing description of Jira ("The openness is at the issue-tracker level"), with the addition that Linear now also runs its own agent and offers a unified Workbench view over both. Linear's own materials do not use the terms "orchestration platform" or "control plane" ([linear.app/agents](https://linear.app/agents), [linear.app/next](https://linear.app/next)); the CEO essay's "route work to the right actor" is the closest framing. **[PRIMARY]**

---

## 2. Linear as a vendor-neutral dispatch layer

### 2.1 Technical mechanics of the Agent API

From [developers: Agents getting started](https://linear.app/developers/agents), [Agent interaction](https://linear.app/developers/agent-interaction), [Agent best practices](https://linear.app/developers/agent-best-practices), [OAuth 2.0](https://linear.app/developers/oauth-2-0-authentication), [docs: Agents API](https://linear.app/docs/agents-api) **[PRIMARY]**:

* **Identity:** an agent is an OAuth application installed with `actor=app` in the authorization URL, so it becomes an *app user* instead of acting as the installing human. This supersedes older `actor=application` references. "The actor is not a permission. Scopes control access." `actor=app` installs require a workspace admin and cannot also request the `admin` scope. Client-credentials tokens use the app actor, are valid 30 days and access all public teams.
* **Delegation vs. assignment:** "Assigning an issue to your app now sets it as the `delegate`, not the `assignee`." The human assignee stays responsible ("The assignee remains responsible for the work, while the agent contributes on their behalf" — [docs: assigning issues](https://linear.app/docs/assigning-issues.md)). Agents cannot be project members or project leads even with `app:assignable`.
* **Agent sessions:** created automatically when the agent is mentioned or delegated an issue. Webhook category "Agent session events"; `AgentSessionEvent` actions `created` ("triggered by a user mention or delegation") and `prompted` (user message into an existing session, in `agentActivity.body`).
* **Timing:** the webhook receiver must respond within 5 seconds; after `created` the agent must emit an activity or set an external URL within 10 seconds or the session is marked unresponsive; follow-up activities can be sent for up to 30 minutes before the session is considered `stale` (recoverable by sending another activity).
* **Session states:** `pending`, `active`, `error`, `awaitingInput`, `complete`, `stale` — derived automatically from the last emitted activity.
* **Activity types (agent-emitted):** `thought`, `elicitation`, `action` (tool call with optional `result`), `response`, `error`. `prompt` is user-generated; "An agent cannot generate a `prompt` type activity." `thought` and `action` can be ephemeral.
* **Context:** `promptContext` (formatted string with issue details, comments, guidance), plus `agentSession.issue`, `agentSession.comment`, `previousComments`, `guidance`. Guidance comes from workspace, parent-team or team level instructions.
* **Progress display:** `agentSessionUpdate` with `externalUrls` (label + url; `addedExternalUrls`/`removedExternalUrls`); deprecated `externalLink`. Plans (technology preview): steps with `pending`, `inProgress`, `completed`, `canceled`; full-plan replacement only. Signals (optional activity metadata; Devin docs mention a stop signal). `issueRepositorySuggestions` query ranks candidate repositories.
* **Best practices:** set itself as delegate when implementing; move the issue to the first `started` status; if an automation delegated, keep it in triage and leave assignment to a human. "Comments may not be reliable to read from, as they are editable" — rely on Agent Activities as "frozen-in-time snapshots of user input".
* **Permission webhooks:** `PermissionChange` with action `teamAccessChanged`, payload `canAccessAllPublicTeams`, `addedTeamIds`, `removedTeamIds`.
* **Billing:** agents are not billable seats; developing agents is free. Public distribution via the integrations directory.
* Linear's engineering blog has a post on the Agent Interaction SDK ([Linear blog](https://linear.app/blog/our-approach-to-building-the-agent-interaction-sdk)) — not read in this pass.

### 2.2 Vendor integrations (checked individually)

Linear's agent directory ([linear.app/integrations/agents](https://linear.app/integrations/agents), fetched 2026-12-22) lists 44 agent integrations, including Codex, Cursor, GitHub Copilot, Factory, Sentry Agent, Devin, ChatPRD, Cyrus (Claude Code-powered), Boxes.dev, Comma, Merlin, Kadmo, ThriveOnDev, Pullfrog, Superconductor, Replicas, Tembo, Warp, QA Wolf, Sinatra, cto.new, Blocks, and others. **[PRIMARY]** Linear's agents page names Linear Agent, Cursor, OpenAI Codex, Devin, Sentry, ChatPRD, Oz by Warp, Factory, Tembo ([linear.app/agents](https://linear.app/agents)). **[PRIMARY]**

| Vendor | Trigger in Linear | Where it runs / result | Source | Level |
|---|---|---|---|---|
| **Warp (Oz)** | Assign to @warp or tag @warp in issue/comment | Cloud agent clones environment repos; posts task list and live session link; PR "in your name" or summary. Integration created against a specific environment (`oz integration create linear --environment <ENV_ID>`); available to all Warp team members; "Pull request attribution follows the run's execution identity, not necessarily the requester." Enterprise can self-host | [Linear: Warp](https://linear.app/integrations/warp), [Warp docs](https://docs.warp.dev/platform/integrations/linear.md) | PRIMARY |
| **Devin** | Assign, @devin mention, `@skills:` labels (older `!` labels), automation triggers filterable by team/status/skill | Devin session; session and PRs linked to issue; admin selects teams during authorization; stop signal; private-session replies need write access | [Linear: Devin](https://linear.app/integrations/devin), [Devin docs](https://docs.devin.ai/integrations/linear.md) | PRIMARY |
| **Factory** | @Factory mention or assign | Droid in "isolated remote workspace in the cloud"; live agent activity; PR + summary; admin enables, then "@Factory is available as an assignee on all teams" | [Linear: Factory](https://linear.app/integrations/factory) | PRIMARY (Linear directory text, presumably vendor-authored) |
| **GitHub Copilot cloud agent** | Assign GitHub Copilot or @mention; agent chat panel | Draft PR "[WIP]" in issue Links; public preview 2025-10-28, GA 2026-07-23. Install needs GitHub org owner + Linear workspace admin. "Only users with write access to the specified repository can trigger Copilot cloud agent." Full issue description and comments are captured as context and "stored in the pull request" | [GitHub docs](https://docs.github.com/en/copilot/how-tos/copilot-integrations/integrate-cloud-agent-with-linear), [GitHub changelog 2025-10-28](https://github.blog/changelog/2025-10-28-github-copilot-for-linear-available-in-public-preview), [GitHub changelog 2026-07-23](https://github.blog/changelog/2026-07-23-copilot-cloud-agent-for-linear-is-now-generally-available/), [Linear changelog 2025-10-28](https://linear.app/changelog/2025-10-28-github-copilot-agent) | PRIMARY (GA date from changelog URL/title) |
| **Grok Build (formerly Cursor)** | Select **Build** as assignee or mention `@Build`; triage rules ("requires a human assignee for rules to fire") | Cloud Agents; repo chosen from `[repo=owner/repository]`, `repo` label group, project labels, or default; "filters out non-development work automatically"; admin-only connection; account linking on first use | [Grok Build docs](https://docs.grok.com/build/agents-window/integrations/linear.md) | PRIMARY |
| (same, Linear side) | Linear's directory still lists the app as **Cursor** ("Turns issues into pull requests using Cursor cloud agents"; Pro or Ultra plan; admin installs from Cursor dashboard) | — | [Linear: Cursor](https://linear.app/integrations/cursor) | PRIMARY — naming discrepancy: Grok Build docs say the app appears as "Build"; a secondary source says it is still listed as "Cursor" ([agentpedia](https://agentpedia.codes/blog/cursor-cloud-agents-explained)) |
| **OpenAI Codex** | Assign to Codex or @Codex; triage rules can auto-delegate new issues | Runs as a Codex cloud task/"cloud chat" in a Codex Cloud Environment chosen from issue context or named in the mention (e.g. "@Codex fix the above in openai/codex"); posts task link; Enterprise admin must enable the "Codex for Linear" connector. With triage auto-delegation, "Codex runs chats under the account of the issue creator" | [Linear: Codex](https://linear.app/integrations/codex), [OpenAI docs: Linear](https://learn.chatgpt.com/docs/third-party/linear) | PRIMARY |
| (Codex legacy status) | — | "**Codex Cloud (Legacy)** continues to support Code Review and the Linear and GitHub integrations." "We plan to deprecate this experience." No date | [OpenAI: cloud environments](https://learn.chatgpt.com/docs/environments/cloud-environments.md) | PRIMARY — the Linear-integration page itself does not mention legacy status, so it is unclear whether the Linear integration has moved to the new Codex Cloud |
| **Tembo** | Assign, mention, or designated label | Cloud agent with choice of Claude Code, Cursor, Amp, Gemini, OpenCode, Codex; moves issue to In progress; PR | [Linear: Tembo](https://linear.app/integrations/tembo) | PRIMARY (directory) |
| **OpenHands** | `@openhands` in comments or `openhands` label | OpenHands Cloud; docs for Linear marked "Coming soon"; partial steps use a Linear API key with `Read` and `Create comments` scopes plus a webhook | [OpenHands docs: PM overview](https://docs.openhands.dev/openhands/usage/cloud/project-management/overview.md), [Linear integration page](https://docs.openhands.dev/openhands/usage/cloud/project-management/linear-integration.md) | PRIMARY (incomplete docs). Not in Linear's agent directory; uses API key + webhook rather than the Agent API |
| **Sentry Agent (Seer)** | Mention in issue | Seer root-cause runs in Sentry, results posted back; each user connects own Sentry account; HMAC-signed webhooks; no PR mentioned | [Linear: Sentry Agent](https://linear.app/integrations/sentry-agent), [Sentry cookbook](https://sentry.io/cookbook/fix-bugs-sentry-agent-linear) | PRIMARY |
| **Claude / Claude Code (Anthropic)** | No first-party delegation agent found | Linear's "Claude" integration is an MCP connector (`claude mcp add --transport http linear-server https://mcp.linear.app/mcp`) for Claude apps and Claude Code; Claude Tag (Claude in Slack) connects to Linear with an API key from a dedicated seat, credential injected by Agent Proxy outside the sandbox. Feature request anthropics/claude-code#12925 "Assign issues to Claude Code to trigger cloud agent sessions" (opened 2025-12-03) is still open, ~159 thumbs-up, no visible staff reply. Claude Code reachable from Linear only via Linear's own coding sessions (Claude Code as harness), Workbench local mode, or third-party bridges (Cyrus, Merlin, Comma, Kadmo, Boxes.dev, ThriveOnDev; unofficial nerdimite/claude-code-linear-agent) | [Linear: Claude](https://linear.app/integrations/claude), [Claude Tag docs](https://claude.com/docs/claude-tag/admins/connections/linear.md), [GitHub issue #12925](https://github.com/anthropics/claude-code/issues/12925), [nerdimite repo](https://github.com/nerdimite/claude-code-linear-agent) | PRIMARY for connector/issue; absence of first-party agent = [NOT FOUND] |
| **ChatPRD** | Assign/mention | Requirements, issue management (not a coding agent) | [Linear changelog 2025-05-20](https://linear.app/changelog/2025-05-20-linear-for-agents) | PRIMARY |
| **Codegen** | — | Launch partner May 2025; not in the Dec 2026 directory list | [Linear changelog 2025-05-20](https://linear.app/changelog/2025-05-20-linear-for-agents) | PRIMARY (launch); current status [NOT FOUND] |
| **Google Jules** | — | No Linear agent integration found in Linear's directory | — | NOT FOUND |
| **CodeRabbit** | — | Not in Linear's agent directory list | — | NOT FOUND |
| **Charlie** | — | Shown in Linear docs image alt text in the assignee menu ("Charlie", with "Charlie1" collision example); not in the fetched directory list | [docs: agents in Linear](https://linear.app/docs/agents-in-linear) | SINGLE-SOURCE |

Note: OpenAI's **Symphony** (already in the book's harness chapter) polls Linear among other boards; secondary sources describe it as built on Linear ([MindStudio](https://www.mindstudio.ai/blog/linear-ceo-issue-tracking-dead-openai-symphony-built-on-linear)). **[SINGLE-SOURCE, secondary]**

### 2.3 Routing and admin controls

* **Team access per agent:** "Installation includes choosing which teams the agent can access"; "Once installed, any user with access to the selected teams can interact with the agent." Admins review in AI & Agents settings → Installed Agents ([docs: agents in Linear](https://linear.app/docs/agents-in-linear)); admins can change/revoke team access at any time ([developers](https://linear.app/developers/agents)). **[PRIMARY]**
* **Routing to different agents:** triage rules can "delegate issues to an agent as part of the same flow"; rules run top-down; the agent must have access to the issue's team ([docs: assigning issues](https://linear.app/docs/assigning-issues.md)); Business/Enterprise. Vendors add their own routing (Devin automation triggers by team/status/label; Grok Build repo labels; Tembo labels). So per-team/per-label routing to different agents is possible by combining team access, triage rules and vendor-side filters. **[PRIMARY]**
* **Agent guidance:** workspace- and team-level "Additional guidance" (team overrides workspace), delivered to agents as `guidance` in the session ([docs](https://linear.app/docs/agents-in-linear), [developers](https://linear.app/developers/agent-interaction)). Each vendor decides how to apply it (secondary note: [opentools](https://opentools.ai/news/linear-ai-workbench-review-agent-pricing-beta-guide)). **[PRIMARY]**
* **Allowed apps:** third-party app approvals (2026-09-03), paid plans; enabled by workspace owner (Enterprise) or admin (other paid plans) in Settings → Administration → Security; members request approval with a reason ([docs: third-party application approvals](https://linear.app/docs/third-party-application-approvals)). Pricing page calls it "Third-party app management", Basic and up ([pricing](https://linear.app/pricing)). **[PRIMARY]**
* **"Control plane" framing:** none found from Linear. Linear frames agents as "Artificial colleagues" and "full members of your Linear workspace" ([linear.app/agents](https://linear.app/agents)); Workbench is "Start, steer, and review work across all your agents" ([linear.app/workbench](https://linear.app/workbench)). Secondary coverage calls Workbench "a cloud IDE for coding agents" ([Sulat](https://news.sulat.com/2026/12/10/linear-workbench/)). **[PRIMARY]** for the absence in Linear's own pages.
* **Linear MCP server** ([docs: MCP](https://linear.app/docs/mcp)) **[PRIMARY]**: Streamable HTTP at `https://mcp.linear.app/mcp`, read-only endpoint `https://mcp.linear.app/mcp/readonly`, legacy `/sse` "no longer available"; OAuth 2.1 with dynamic client registration, or bearer token / API key; tools to find, create and update issues, projects, comments; team-scoped access chosen at authorization ("only applies to team data and not workspace data"; changelog 2026-12-03: "Team restrictions apply to both reading and making changes; workspace-level data remains available"); admin options for Claude/ChatGPT managed authentication and Okta enterprise-managed auth; 25-day refresh window. Agents use it to read and write Linear data from external harnesses (e.g. Claude Code, ChatGPT, Linear Documents "work with Linear Agent or your own agent through MCP"). The MCP server is listed as in scope in Linear's vulnerability disclosure policy ([linear.app/security/vulnerability](https://linear.app/security/vulnerability)). **[PRIMARY]**

---

## 3. Issue-tracker trigger security

### 3.1 OAuth scopes (exact names)

From [developers: OAuth 2.0](https://linear.app/developers/oauth-2-0-authentication) **[PRIMARY]**:

| Scope | Meaning | Restriction |
|---|---|---|
| `read` | Read access; always included, default | — |
| `write` | Write access to the user's account | — |
| `issues:create` | Create/update issues and attachments, subscribe, upload files | — |
| `comments:create` | Create issue comments, upload files; cannot edit comments | — |
| `timeSchedule:write` | Create/modify time schedules | — |
| `admin` | Admin-level endpoints | user actor only (not with `actor=app`) |
| `oauth:create` | Create OAuth applications | — |
| `app:assignable` | Users can delegate issues to the app (not ordinary assignment) | app actor only |
| `app:mentionable` | Users can mention the app | app actor only |
| `customer:read` / `customer:write` | Customer data | app actor only |
| `initiative:read` / `initiative:write` | Initiatives | app actor only |
| `customView:read` | Workspace-wide shared views | app actor only |

Note that there is no read scope narrower than `read`: an agent with `read` can read everything in the teams it has access to. Scope granularity is coarse (`read`/`write`), with team access as the main narrowing control.

### 3.2 Who installs, team scoping, guests

* **Install:** "App users are installed and managed by workspace admins"; `actor=app` installation requires admin permissions ([docs: Agents API](https://linear.app/docs/agents-api)). **[PRIMARY]**
* **Team-scoped:** yes — admins choose teams at install and can change later; client-credentials tokens default to all public teams ([OAuth docs](https://linear.app/developers/oauth-2-0-authentication)). **[PRIMARY]**
* **What agents cannot do:** "Agents can't sign in to the app, access admin functions, or manage users" ([docs](https://linear.app/docs/agents-in-linear)). **[PRIMARY]**
* **Who can trigger:** Linear: "any user with access to the selected teams can interact with the agent." Guests "Take the same actions as Members" within the teams they are explicitly added to ([docs: members and roles](https://linear.app/docs/members-roles)). Linear's docs do not explicitly say whether guests can delegate to or mention agents; by the general rule they likely can within their teams. **[NOT FOUND]** as an explicit statement. The members doc also warns that "enabled integrations are accessible to guests, which could expose data outside their teams." **[PRIMARY]**
* **Vendor-side trigger restrictions:**
  * GitHub Copilot: only users with write access to the target repo can trigger; others' comments still become context ([GitHub docs](https://docs.github.com/en/copilot/how-tos/copilot-integrations/integrate-cloud-agent-with-linear)). **[PRIMARY]**
  * Linear Code: "Any member with a linked GitHub account can delegate coding work"; push/PR needs write access ([docs](https://linear.app/docs/linear-cloud-coding-agent)). **[PRIMARY]**
  * Codex, Grok Build, Warp: account linking on first use; Warp available to all Warp team members ([OpenAI](https://learn.chatgpt.com/docs/third-party/linear), [Grok Build](https://docs.grok.com/build/agents-window/integrations/linear.md), [Warp](https://docs.warp.dev/platform/integrations/linear.md)). **[PRIMARY]**
  * Codex triage auto-delegation runs "under the account of the issue creator" — i.e. the identity, not the person who configured the rule, determines the run. **[PRIMARY]**
  * Devin: linking lets Devin "recognize who triggered a ticket"; no documented restriction on who may trigger. **[PRIMARY]**
  * Sentry Agent: each user connects their own Sentry account, so access follows their Sentry permissions. **[PRIMARY]**

### 3.3 Audit

* Linear audit log: Enterprise only; workspace owners only; tracks "events related to account access, subscriptions, and settings changes" with IP and country; 90-day retention; streamable to a webhook for SIEM ([docs: audit log](https://linear.app/docs/audit-log), [pricing](https://linear.app/pricing)). The page does not mention agents, app users, or API actions. **[PRIMARY]**
* OAuth revocation audit log entries added 2026-09-24 ([changelog](https://linear.app/changelog/2026-09-24-new-controls-for-linear-coding-agent)). **[PRIMARY]**
* Attribution: with `actor=app`, resources are created as the application (app user with its own profile page showing issue activity), whereas `actor=user` creates them as the authorising human ([OAuth docs](https://linear.app/developers/oauth-2-0-authentication), [changelog 2025-05-20](https://linear.app/changelog/2025-05-20-linear-for-agents)). The delegating human remains the assignee. **[PRIMARY]** Anthropic's Claude Tag docs recommend a dedicated Linear seat for Claude's API key "so its activity shows under that seat in Linear's audit log" ([Claude Tag](https://claude.com/docs/claude-tag/admins/connections/linear.md)) **[PRIMARY, Anthropic]** — note this slightly overstates Linear's documented audit-log scope (access/settings events).
* No documented audit trail of actions inside Linear Code sandboxes beyond conversation, diffs, Automations run history. **[NOT FOUND]**
* Compliance: SOC 2 Type II, ISO/IEC 27001:2022, HIPAA BAA on request, GDPR commitment; security page says nothing about AI/agents ([linear.app/security](https://linear.app/security)). **[PRIMARY]**
* Incident (not agent-related): 2026-03-24 bug exposed user-specific data to other users within the same workspace (~00:07–01:10 UTC), no cross-workspace access; post-incident audit found no malicious abuse ([Linear post-mortem](https://linear.app/blog/linear-incident-on-mar-24th-2026)). **[PRIMARY]** (details partly via search summary)

### 3.4 Who can write text that reaches agents (injection surface)

* **Linear Asks:** requests from Slack (`/ask`), email ("Each incoming email creates a new issue in Linear" — no sender restriction documented), web forms (only "People in your identity provider ... after signing in") ([docs: Linear Asks](https://linear.app/docs/linear-asks)). Business/Enterprise. **[PRIMARY]**
* **Customer requests and integrations** (Intercom, Zendesk, Sentry, Slack sync) feed customer/external text into issues; coding sessions explicitly draw on "customer requests" and discussions as context ([changelog 2026-06-11](https://linear.app/changelog/2026-06-11-coding-sessions)); Review Agent uses "customer requests" as context ([changelog 2026-12-17](https://linear.app/changelog/2026-12-17-orbit-launches)). **[PRIMARY]**
* **Triage auto-delegation:** triage rules can delegate new issues to agents; Linear Code and Automations can start coding work when an issue enters Triage; Linear's bug-report first pass runs before an engineer sees the report. Combined with email/Slack intake, this creates a path from externally authored text to an agent with repository write access. **[PRIMARY for each component; the combined risk is this research's inference]**
* **Linear's mitigation — trusted trigger sources (Automations):** "Whether an issue can trigger an automation depends on its source and who submitted or reviewed its content, not simply whether it was created inside Linear." External sources (named: Slack messages, emails) must be enabled per automation; workspace owners configure allowed sources in Settings → Features → Automations → Capabilities → Trusted trigger sources ([docs: Automations](https://linear.app/docs/automations)). Default not stated. Also: "Web access can send workspace content to external services." Grok Build notes Linear "requires a human assignee for rules to fire" for triage delegation. **[PRIMARY]** Whether trusted-trigger-sources also governs triage rules delegating to third-party agents is **[NOT FOUND]**.
* **Editable comments:** Linear's best practices warn that comments are editable and recommend reading Agent Activities as frozen snapshots ([best practices](https://linear.app/developers/agent-best-practices)) — relevant to time-of-check/time-of-use manipulation. **[PRIMARY]**
* **GitHub Copilot:** acknowledges that comments by users without write access feed into context ([GitHub docs](https://docs.github.com/en/copilot/how-tos/copilot-integrations/integrate-cloud-agent-with-linear)). **[PRIMARY]**
* **Linear guidance on prompt injection:** none found in Linear docs, developer docs or security page (searched `site:linear.app "prompt injection"`). **[NOT FOUND]**
* **Documented incidents via Linear:** none found. **[NOT FOUND]** A vendor demo by Permit.io shows an indirect prompt injection hidden in a Linear issue steering an MCP-connected agent ([Permit.io Substack](https://permit.substack.com/p/the-agents-alibi-why-prompt-injection)) — **[SINGLE-SOURCE, secondary, vendor marketing]**. Snyk audits of Linear-related agent skills on skills.sh flag that Linear MCP tools (`list_issues`, `get_issue`, `list_comments`, `get_document`) return "outsider-authored" text into the LLM context ([skills.sh Snyk audit example](https://www.skills.sh/marcioaltoe/skills/linear/security/snyk)) — **[SINGLE-SOURCE, secondary]**. PromptArmor publishes a risk report on Linear's Orbit AI features ([PromptArmor](https://promptarmor.com/vendors/linear-orbit-ai-features-security-risk-report)) — content not read.
* **Analogous primary case (GitHub):** Invariant Labs, "GitHub MCP Exploited", 2025-05-26 (Marco Milanta, Luca Beurer-Kellner): a malicious issue in a public repo hijacks an agent using the official GitHub MCP server, which then leaks private-repository data into a public PR; defined as "use of indirect prompt injection to trigger a malicious tool use sequence, a _toxic agent flow_"; not a server bug but "a fundamental architectural issue that must be addressed at the agent system level"; mitigations: granular permissions (only needed repositories, one repo per session), continuous monitoring ([Invariant Labs](https://invariantlabs.ai/blog/mcp-github-vulnerability)). **[PRIMARY]**, widely covered (e.g. [heise](https://heise.de/-10400040), [devclass](https://www.devclass.com/ai-ml/2025/05/27/researchers-warn-of-prompt-injection-vulnerability-in-github-mcp-with-no-obvious-fix/1623458)) **[CORROBORATED-SECONDARY]**.
* **Lethal trifecta mapping (inference):** an issue-triggered coding agent holds private data (repo, workspace context, environment variables), consumes untrusted content (issue/comment/customer-request text, possibly from email or Slack intake), and has outward communication (PR creation, comments, MCP connectors, web access in Automations). Linear Code's design partly limits the third leg (preview ports only; secrets only at preparation time), but sandbox egress policy is undocumented.

---

## Open questions / not found

* Isolation technology of Linear Code sandboxes (container, gVisor, micro-VM) and outbound egress policy: not documented. **[NOT FOUND]**
* Audit trail for actions inside coding sessions and for third-party agent actions in the Enterprise audit log: not documented. **[NOT FOUND]**
* Whether guests can delegate issues to / mention agents: not explicitly stated (general rule: guests take the same actions as members within their teams).
* Default setting of "Trusted trigger sources"; whether it also gates triage rules that delegate to third-party agents.
* Sandbox billing: changelog (Aug 2026) "$0.25 per 20-minute block" vs. docs "5-minute increments"; sandbox size prices only from secondary sources.
* Harness/provider mapping sentence in the BYOK docs looks reversed (Anthropic ↔ Codex); verify on the page before citing.
* Whether the Codex Linear integration still runs on Codex Cloud (Legacy) or has moved to the new Codex Cloud; OpenAI's environment page still lists Linear under Legacy, with deprecation planned but undated.
* Linear app name for Grok Build in Linear ("Build" per Grok Build docs vs. "Cursor" on Linear's directory page).
* No first-party Anthropic Claude Code delegation agent for Linear (feature request open); confirm before stating that "Claude Code cloud sessions" can be triggered from Linear.
* Google Jules, CodeRabbit: no Linear agent integration found. Codegen (2025 launch partner) not in Dec 2026 directory.
* No Linear acquisition or formal harness partnership found.
* Orbit event date (Dec 9, 2026) only from secondary sources; Linear changelog entry is dated Dec 17.

## Sources

1. Linear changelog — MCP server (2025-05-01): https://linear.app/changelog/2025-05-01-mcp
2. Linear changelog — Linear MCP for product management (2026-02-05): https://linear.app/changelog/2026-02-05-linear-mcp-for-product-management
3. Linear changelog — Linear for Agents (2025-05-20): https://linear.app/changelog/2025-05-20-linear-for-agents
4. Linear changelog — Product Intelligence technology preview (2025-08-14): https://linear.app/changelog/2025-08-14-product-intelligence-technology-preview
5. Linear changelog — Auto-apply triage suggestions (2025-09): https://linear.app/changelog/2025-09-19-auto-apply-triage-suggestions
6. Linear changelog — GitHub Copilot agent (2025-10-28): https://linear.app/changelog/2025-10-28-github-copilot-agent
7. Linear — "Issue tracking is dead", Karri Saarinen (2026-03-24): https://linear.app/next
8. Linear changelog — Introducing Linear Agent (2026-03-24): https://linear.app/changelog/2026-03-24-introducing-linear-agent
9. Linear changelog — Linear Agent MCP support (2026-04-23): https://linear.app/changelog/2026-04-23-linear-agent-mcp-support
10. Linear changelog — Code Intelligence (2026-05-14): https://linear.app/changelog/2026-05-14-code-intelligence
11. Linear changelog — Coding sessions (2026-06-11): https://linear.app/changelog/2026-06-11-coding-sessions
12. Linear changelog — Coding environments, browser use, pricing (2026-08-20): https://linear.app/changelog/2026-08-20-coding-environments
13. Linear changelog — Priority inbox / third-party app approvals (2026-09-03): https://linear.app/changelog/2026-09-03-priority-inbox
14. Linear changelog — Loops for product management (2026-09-14): https://linear.app/changelog/2026-09-14-loops-for-product-management
15. Linear changelog — New controls for Linear coding agent (2026-09-24): https://linear.app/changelog/2026-09-24-new-controls-for-linear-coding-agent
16. Linear changelog — Stacked pull requests (2026-10-08): https://linear.app/changelog/2026-10-08-stacked-pull-requests
17. Linear changelog — Slack and GitHub Loops (2026-10-22): https://linear.app/changelog/2026-10-22-slack-and-github-loops
18. Linear changelog — Mobile diffs (2026-11-05): https://linear.app/changelog/2026-11-04-mobile-diffs
19. Linear changelog — Bring your own key (2026-11-12): https://linear.app/changelog/2026-11-12-bring-your-own-key
20. Linear changelog — Linear Documents, team-scoped MCP, Automations (2026-12-03): https://linear.app/changelog/2026-12-03-linear-documents
21. Linear changelog — Orbit launches (2026-12-17): https://linear.app/changelog/2026-12-17-orbit-launches
22. Linear changelog index: https://linear.app/changelog
23. Linear docs — Linear cloud coding agent: https://linear.app/docs/linear-cloud-coding-agent
24. Linear docs — Workbench: https://linear.app/docs/workbench
25. Linear product page — Workbench: https://linear.app/workbench
26. Linear docs — Linear Agent: https://linear.app/docs/linear-agent
27. Linear docs — Automations: https://linear.app/docs/automations
28. Linear docs — AI agents in Linear: https://linear.app/docs/agents-in-linear
29. Linear docs — Agents API: https://linear.app/docs/agents-api
30. Linear docs — Assign and delegate issues: https://linear.app/docs/assigning-issues.md
31. Linear docs — Triage Intelligence: https://linear.app/docs/triage-intelligence
32. Linear docs — Third-party application approvals: https://linear.app/docs/third-party-application-approvals
33. Linear docs — Audit log: https://linear.app/docs/audit-log
34. Linear docs — Members and roles: https://linear.app/docs/members-roles
35. Linear docs — Linear Asks: https://linear.app/docs/linear-asks
36. Linear docs — MCP server: https://linear.app/docs/mcp
37. Linear developers — Agents getting started: https://linear.app/developers/agents
38. Linear developers — Agent interaction: https://linear.app/developers/agent-interaction
39. Linear developers — Agent best practices: https://linear.app/developers/agent-best-practices
40. Linear developers — OAuth 2.0 authentication: https://linear.app/developers/oauth-2-0-authentication
41. Linear blog — Our approach to building the Agent Interaction SDK (not read): https://linear.app/blog/our-approach-to-building-the-agent-interaction-sdk
42. Linear — Agents page: https://linear.app/agents
43. Linear — Agent integrations directory: https://linear.app/integrations/agents
44. Linear — Pricing: https://linear.app/pricing
45. Linear — Security: https://linear.app/security
46. Linear — Vulnerability disclosure: https://linear.app/security/vulnerability
47. Linear — Incident post-mortem, 2026-03-24: https://linear.app/blog/linear-incident-on-mar-24th-2026
48. Linear integration — Warp: https://linear.app/integrations/warp
49. Warp docs — Linear integration: https://docs.warp.dev/platform/integrations/linear.md
50. Linear integration — Devin: https://linear.app/integrations/devin
51. Devin docs — Linear: https://docs.devin.ai/integrations/linear.md
52. Linear integration — Factory: https://linear.app/integrations/factory
53. Linear integration — Tembo: https://linear.app/integrations/tembo
54. Linear integration — Sentry Agent: https://linear.app/integrations/sentry-agent
55. Sentry cookbook — Fix bugs with Sentry agent in Linear: https://sentry.io/cookbook/fix-bugs-sentry-agent-linear
56. Linear integration — Codex: https://linear.app/integrations/codex
57. OpenAI docs — Codex in Linear: https://learn.chatgpt.com/docs/third-party/linear
58. OpenAI docs — Cloud environments (Codex Cloud Legacy): https://learn.chatgpt.com/docs/environments/cloud-environments.md
59. Linear integration — Cursor: https://linear.app/integrations/cursor
60. Grok Build docs — Linear integration: https://docs.grok.com/build/agents-window/integrations/linear.md
61. Agentpedia — Cursor cloud agents explained (secondary): https://agentpedia.codes/blog/cursor-cloud-agents-explained
62. GitHub docs — Integrating Copilot cloud agent with Linear: https://docs.github.com/en/copilot/how-tos/copilot-integrations/integrate-cloud-agent-with-linear
63. GitHub changelog — Copilot for Linear public preview (2025-10-28): https://github.blog/changelog/2025-10-28-github-copilot-for-linear-available-in-public-preview
64. GitHub changelog — Copilot cloud agent for Linear GA (2026-07-23): https://github.blog/changelog/2026-07-23-copilot-cloud-agent-for-linear-is-now-generally-available/
65. OpenHands docs — Project management integrations overview: https://docs.openhands.dev/openhands/usage/cloud/project-management/overview.md
66. OpenHands docs — Linear integration: https://docs.openhands.dev/openhands/usage/cloud/project-management/linear-integration.md
67. Linear integration — Claude (MCP connector): https://linear.app/integrations/claude
68. Anthropic Claude Tag docs — Connect Linear: https://claude.com/docs/claude-tag/admins/connections/linear.md
69. GitHub — anthropics/claude-code issue #12925: https://github.com/anthropics/claude-code/issues/12925
70. GitHub — nerdimite/claude-code-linear-agent (unofficial): https://github.com/nerdimite/claude-code-linear-agent
71. Invariant Labs — GitHub MCP Exploited (2025-05-26): https://invariantlabs.ai/blog/mcp-github-vulnerability
72. heise — Attack via GitHub MCP server (secondary): https://heise.de/-10400040
73. devclass — Prompt injection vulnerability in GitHub MCP (secondary): https://www.devclass.com/ai-ml/2025/05/27/researchers-warn-of-prompt-injection-vulnerability-in-github-mcp-with-no-obvious-fix/1623458
74. Permit.io — The Agent's Alibi (secondary, vendor): https://permit.substack.com/p/the-agents-alibi-why-prompt-injection
75. skills.sh — Snyk audit of a Linear skill (secondary): https://www.skills.sh/marcioaltoe/skills/linear/security/snyk
76. PromptArmor — Linear Orbit AI features risk report (not read): https://promptarmor.com/vendors/linear-orbit-ai-features-security-risk-report
77. Sulat AI & Tech News — Linear launches the Workbench (secondary): https://news.sulat.com/2026/12/10/linear-workbench/
78. opentools — Linear Workbench, Review Agent pricing (secondary): https://opentools.ai/news/linear-ai-workbench-review-agent-pricing-beta-guide
79. Tessl — Issue tracking is dead coverage (secondary): https://tessl.io/blog/issue-tracking-is-dead-linear-ceo-explains-why-the-company-is-betting-on-agents/
80. Latent Space — Why Linear says issue tracking is dead (secondary): https://latent.space/p/why_linear_says_issue_tracking_is_dead_cristina_cordova_coo/
81. MindStudio — Symphony built on Linear (secondary): https://www.mindstudio.ai/blog/linear-ceo-issue-tracking-dead-openai-symphony-built-on-linear
