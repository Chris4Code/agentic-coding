# Summary — Linear: hosted agent execution, vendor-neutral dispatch, issue-tracker trigger security

Raw export: [raw-linear-hosted-agent-execution--linear-as-vendor-neutral-dispatch-layer--issue-tracker-trigger-security.md](./raw-linear-hosted-agent-execution--linear-as-vendor-neutral-dispatch-layer--issue-tracker-trigger-security.md)

This summary is a navigation aid, not a substitute. Pull exact figures, quotes, dates, scope names and citation links from the raw file (section numbers given below), not from here.

Confidence tags: 🟢 primary (Linear's or the vendor's own docs/changelog) · 🟡 corroborated secondary · 🟠 single source (often a vendor self-report) · ⚪ not found / undocumented.

---

## 1. Linear hosted agent execution (raw § 1)

- 🟢 **Headline:** the book's implicit assumption that "Linear only appears as a trigger source" is **outdated**. Between March and December 2026, Linear built its own agent and its own cloud coding agent (raw § 1.1).
- 🟢 **Timeline** (raw § 1.2), key steps:
  - Linear MCP server: 2025-05-01.
  - "Linear for Agents": 2025-05-20. Agents became app users that can be assigned and mentioned.
  - Triage/Product Intelligence: 2025-08. It suggests triage changes and does not write code.
  - **Linear Agent** public beta: 2026-03-24. At launch it did not write code.
  - Code Intelligence: 2026-05-14. Gives the agent repository access through the GitHub integration.
  - **Coding sessions**: 2026-06-11. "Linear Agent can now write code using Claude Code and Codex", running in the cloud.
  - Environments and pricing: 2026-08-20.
  - Secrets only during setup, and model allowlists: 2026-09-24.
  - BYOK: 2026-11-12.
  - Team-scoped MCP access, and Loops renamed to **Automations** with webhook triggers: 2026-12-03.
  - **Orbit launch / Workbench (beta), Linear Code, Review Agent, Autopilot (coming soon)**: changelog dated 2026-12-17. The event itself was on 2026-12-09 according to secondary sources only 🟡.
- 🟢 **The execution layer** (raw § 1.3), from the Linear Code docs:
  - **Enablement and triggers:** an admin enables it. Any member with a linked GitHub account can delegate work to it. Pushing changes or opening a PR needs repository write access.
  - **Environments:** one primary repository per environment, with runtimes, a prepare script, and CPU/memory sizes.
  - **Secrets:** available only during sandbox preparation, not while the agent runs. They are visible to anyone who can run a session in that environment.
  - **Models and region:** model allowlists and a region setting; EU workspaces can choose "EU only".
  - **Governance** falls back on the repository's own permissions, checks and branch protection.
- 🟢 **Workbench** shows Linear's own agent and third-party cloud agents in one view ("Codex, Cursor, Devin, or an agent you built"). Third-party sessions appear through the Agent API, but they still run in the vendor's cloud. Workbench's local mode runs Codex or Claude Code on the user's own machine.
- ⚪ **Not documented:**
  - the sandbox isolation technology (container, gVisor or micro-VM);
  - the outbound egress policy;
  - an audit trail of what happens inside a coding session.
- 🟠 **Billing conflict:** the changelog says "$0.25 per 20-minute block", while the docs say "5-minute increments". Sandbox sizes and prices come only from secondary sources.
- 🟠 **Vendor self-reports:** coding agents are installed in more than 75% of enterprise workspaces, and the automated first pass resolves about 30% of incoming bug reports.
- ⚠️ A docs sentence maps the BYOK providers to the harnesses in what looks like reverse order. Verify it on the page before quoting (raw § 1.3).
- ⚪ No acquisition by Linear and no formal harness partnership found (raw § 1.4).
- 🟢 **Verdict against the book's definition** (raw § 1.5, table):
  - **For its own agent (Linear Code), Linear qualifies as an orchestration platform.** It meets all four criteria: it starts runs, provides environments with repositories, tracks runs, and applies rules for access, secrets and cost.
  - **For third-party agents, Linear is only a dispatch and tracking layer**, the same situation the book describes for Jira.
  - Linear itself never uses "orchestration platform" or "control plane". Its closest framing is "route work to the right actor" in the CEO's essay "Issue tracking is dead".

## 2. Linear as a vendor-neutral dispatch layer (raw § 2)

- 🟢 **Agent API mechanics** (raw § 2.1, exact names there):
  - **Identity and ownership:** the agent installs with `actor=app`, which needs an admin. Delegating an issue makes the agent the `delegate`, and the human stays the `assignee`.
  - **Events:** `AgentSessionEvent` with the actions `created` and `prompted`.
  - **Activities:** `thought`, `elicitation`, `action`, `response`, `error`.
  - **States:** `pending`, `active`, `error`, `awaitingInput`, `complete`, `stale`.
  - **Timing:** 5 s for the webhook response, 10 s for the agent's first activity, 30 min before a session goes stale.
  - **Guidance:** workspace- and team-level instructions are passed to the agent as `guidance`.
  - **Billing:** agents are not billable seats.
- 🟢 **Vendor integrations** (raw § 2.2, full table). Linear's directory lists 44 agent integrations.
  - **Confirmed via the Agent API:** Warp/Oz, Devin, Factory, GitHub Copilot, Grok Build, Codex, Tembo, Sentry Agent.
  - **GitHub Copilot for Linear:** public preview from 2025-10-28, generally available from 2026-07-23.
  - **Grok Build:** its docs call the Linear app "Build" (`@Build`), but Linear's directory still lists it as "Cursor".
  - **Codex:** OpenAI still lists the Linear integration under Codex Cloud (Legacy), with deprecation planned but no date. Its Linear page doesn't mention this.
  - **OpenHands:** its Linear docs are marked "Coming soon". It uses an API key and a webhook rather than the Agent API, and it is not in Linear's directory.
  - **Claude Code:** there is no first-party Anthropic agent that can be delegated Linear issues; feature request anthropics/claude-code#12925 is still open. Claude Code is reachable from Linear only through Linear's coding sessions, Workbench's local mode, or third-party bridges. Linear's "Claude" integration is an MCP connector.
  - ⚪ **Not found:** Linear agent integrations for Google Jules or CodeRabbit. Codegen, a launch partner in May 2025, is no longer in the directory.
- 🟢 **Routing and admin controls** (raw § 2.3):
  - Team access is chosen per agent at install.
  - Triage rules can delegate issues to agents (Business/Enterprise). Vendors add their own filters: Devin by team, status or label; Grok Build by repository label; Tembo by label.
  - Third-party app approvals: 2026-09-03.
  - **Linear MCP server:** Streamable HTTP, a read-only endpoint, OAuth 2.1, and team scoping since 2026-12-03. The team scoping does not cover workspace-level data.

## 3. Issue-tracker trigger security (raw § 3)

- 🟢 **OAuth scopes** (raw § 3.1 table): `read`, `write`, `issues:create`, `comments:create`, `admin` (user actor only), `app:assignable`, `app:mentionable`, `customer:*`, `initiative:*` and others. The granularity is coarse: there is nothing narrower than `read`, so **team access is the main way to narrow access**.
- 🟢 **Install and trigger** (raw § 3.2):
  - Only admins can install agents.
  - "Any user with access to the selected teams can interact with the agent."
  - Guests "take the same actions as Members" within their teams. ⚪ Whether guests can trigger agents is not stated explicitly.
  - **Vendor-side restrictions:**
    - **Copilot:** only users with write access to the repository can trigger it, but comments by others still become context.
    - **Codex:** when a triage rule delegates automatically, Codex runs "under the account of the issue creator".
    - **Linear Code:** any member with a linked GitHub account can delegate work.
- 🟢/⚪ **Audit** (raw § 3.3):
  - The Linear audit log is Enterprise-only and covers access, subscription and settings events. It does not mention agents.
  - OAuth revocation entries were added on 2026-09-24.
  - Actions done through `actor=app` are attributed to the app user.
  - ⚪ No audit trail of actions inside a session.
  - Anthropic's Claude Tag docs recommend a dedicated seat "so its activity shows under that seat in Linear's audit log". This is slightly broader than the scope Linear documents for its audit log.
- 🟢 **Injection surface** (raw § 3.4):
  - **Linear Asks:** every incoming email creates an issue, with no sender restriction documented.
  - **Customer requests and integrations:** customer requests, Intercom, Zendesk and Slack sync bring external text into issues, and coding sessions and the Review Agent use it as context.
  - **Automatic hand-off:** triage rules or automations can hand new issues to agents automatically.
  - The step from external text to an agent with repository write access is **this research's inference**, built from documented parts.
- 🟢 **Linear's mitigations:**
  - **"Trusted trigger sources"** for Automations: an issue's source and who submitted it decide whether it may trigger a run, and external sources (Slack, email) must be enabled explicitly. ⚪ The default is not documented, and neither is whether the setting also covers triage rules that delegate to third-party agents.
  - **Editable comments:** Linear's best practices warn that comments can be edited and recommend reading Agent Activities, which are frozen snapshots.
- ⚪ No prompt-injection guidance from Linear and no documented incidents involving Linear.
  - 🟠 Permit.io (a vendor demo) shows an injection hidden in a Linear issue.
  - 🟠 Snyk audits on skills.sh flag that Linear MCP tools return outsider-authored text.
  - PromptArmor's risk report on Orbit was not read.
- 🟢🟡 **Analogous primary case:** Invariant Labs, "GitHub MCP Exploited" (2025-05-26), the "toxic agent flow". A malicious public issue leads an agent to leak data from a private repository into a public PR. The authors call it an architectural issue, not a server bug.

## Named-entity corrections / flags

- "Linear appears only as a trigger source" (the implicit position in `src/security.md`): outdated, see § 1.
- **Grok Build:** the app name in Linear differs between sources ("Build" vs. "Cursor").
- **Codex Cloud (Legacy):** the book's current statement stays accurate. It is still unclear which Codex version handles Linear.
- **Claude Code cloud sessions:** no Linear trigger exists. Don't add one.
- **OpenHands:** its Linear integration is incomplete ("Coming soon") and does not use the Agent API. The book currently says "cron schedules and webhooks from GitHub, Slack or Linear start agents in all editions", which matches OpenHands' own claim but not the "Coming soon" state of its docs. Worth a check.
- **Copilot:** Linear is a confirmed trigger, generally available since 2026-07-23.

## What this means for the book (suggestions; for the user to confirm)

1. **`src/security.md` § Orchestration platforms:** add a `#### Linear` subsection, kept short. Linear's own coding agent (Linear Code, coding sessions) meets the definition. It uses Claude Code and Codex as harnesses, has documented secrets, cost and model controls, and its isolation and egress are undocumented. For third-party agents, Linear is a dispatch and tracking layer (Workbench), not an execution layer. Add a row to the comparison table. A `Research Note:` should cover the undocumented isolation and egress, the missing session audit trail, and the billing conflict.
2. **`src/security.md` § Handling Prompt Injection:** add a short paragraph or subsection, "Issue trackers as a trigger surface". It would cover:
   - external intake (email, Slack, customer requests) combined with triage rules that delegate automatically, mapped to the lethal trifecta;
   - the mitigations: trusted trigger sources, write-access requirements for triggering (Copilot), team access, and reading frozen activities instead of editable comments;
   - the Invariant Labs case as the primary analogue;
   - a `Research Note:` that no incident involving Linear is documented.

   A mermaid flow from external email to a PR would fit here.
3. **`src/vendor-neutral-toolchains.md` § SDLC suites with agent marketplaces:** add a Linear bullet next to Jira. Linear has an open Agent API with 44 agent integrations, delegation that leaves the human as assignee, routing by team and triage rule, and Workbench as one view over all agents. Each third-party agent still runs in its vendor's cloud. Unlike Jira, Linear also runs its own agent.
4. **Glossary:** possible new terms are *delegate (Linear)* and *toxic agent flow*. Add only if the text uses them.
