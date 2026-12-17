# Raw research: how OpenCode and Pi sandbox by default

Research date: 2026-12-17. Primary sources were downloaded and read directly; two web searches were used for cross-checking.

## OpenCode default sandboxing

**Sourcing: primary (SECURITY.md, documentation, source code).**

* Repository: `sst/opencode` now redirects to `anomalyco/opencode`; MIT licence, default branch `dev`. Latest release at the time of research: v2.6.0 (2026-12-17).
* [SECURITY.md](https://github.com/anomalyco/opencode/blob/dev/SECURITY.md) (identical on `dev` and at tag v2.6.0), section "No Sandbox": "OpenCode does **not** sandbox the agent. The permission system exists as a UX feature to help users stay aware of what actions the agent is taking - it prompts for confirmation before executing commands, writing files, etc. However, it is not designed to provide security isolation. If you need true isolation, run OpenCode inside a Docker container or VM."
* Out of scope for security reports, same file: "Sandbox escapes: The permission system is not a sandbox"; "MCP server behavior: External MCP servers you configure are outside our trust boundary". Server mode is opt-in and unauthenticated unless `OPENCODE_SERVER_PASSWORD` is set.
* [Permissions documentation](https://opencode.ai/docs/permissions/) (V2). Rules have `action`, `resource` and `effect` (`allow`, `deny`, `ask`); the last matching rule wins. "Every agent, including custom agents, starts with this ordered base policy":
  * `*` / `*` → allow
  * `read` / `*.env` → ask
  * `read` / `*.env.*` → ask
  * `read` / `*.env.example` → allow
* Paths outside the project: "Because no default rule asks for `external_directory`, reads and edits outside the Location and worktree proceed without a prompt."
* Shell: "`shell` runs with the host user's filesystem, process, and network authority. Directory inference from command text is best effort, so prefer a narrow shell allowlist instead of patterns intended to recognize every dangerous command."
* Shipped agents: `build` uses the base policy plus questions; `plan` denies edits except files under `~/.opencode/plan`, but shell stays allowed by the base policy.
* `policies` can hard-deny an action after rules and saved approvals; global and Console-managed policies override project configuration.
* Source check at v2.6.0: the base policy above is the default `permissions` array in [`packages/schema/src/agent.ts`](https://github.com/anomalyco/opencode/blob/v2.6.0/packages/schema/src/agent.ts).
* **V1 differs.** V1 uses other field and action names (`permission`, `bash`, `task`). According to a search result summarising the [V1 documentation](https://opencode.ai/v1/docs/permissions/), `doom_loop` and `external_directory` default to "ask" there. The V1 page itself was not opened.

**Discrepancy.** SECURITY.md says that the permission system "prompts for confirmation before executing commands, writing files, etc.", while the V2 documentation and source allow both without a prompt. The documentation and source describe the actual default; the SECURITY.md wording applies only when `ask` rules are configured.

**Unverified.** A [DEV Community article](https://dev.to/uenyioha/os-level-sandboxing-kernel-isolation-for-ai-agents-3fdg) was summarised by the search as describing an OpenCode sandbox dispatcher (bwrap, gVisor, Firecracker) with a hardened mode. This was not found in the mainline file tree and contradicts SECURITY.md. Third-party wrappers such as [opencode-bubblewrap](https://github.com/dontdrinkandroot/opencode-bubblewrap) exist; they were not evaluated.

## Pi default sandboxing

**Sourcing: primary (README, SECURITY.md, documentation, example source).**

* Repository: `badlogic/pi-mono` now redirects to `earendil-works/pi`; MIT licence. npm package `@earendil-works/pi-coding-agent` (formerly `@mariozechner/pi-coding-agent`). Latest release at the time of research: v1.10.0 (2026-12-11).
* [README](https://github.com/earendil-works/pi), "Permissions & Containerization": "Pi does not include a built-in permission system for restricting filesystem, process, network, or credential access. By default, it runs with the permissions of the user and process that launched it."
* [SECURITY.md](https://github.com/earendil-works/pi/blob/main/SECURITY.md), out of scope: "Local code execution or sandboxing behavior (the Pi coding agent intentionally does not have a sandbox)" and "Prompt injection attacks". Also: files like `AGENTS.md` or instructions in comments "can be used to prompt inject the coding agent trivially and this cannot be protected against."
* [Security documentation](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/security.md): Pi "does not ask for approval before every tool call". "Watching the transcript, using project trust, and reviewing changes do not create a security boundary." The working folder "does not prevent commands from accessing other paths available to the Pi process."
* **Project trust** (same page): Pi asks before loading project settings, MCP servers (`.pi/mcp.json`), extensions, skills, prompts, themes and system-prompt files from a folder; `defaultProjectTrust` is `"ask"`. "Project trust does not limit what tool calls can access or affect." `AGENTS.md` and `CLAUDE.md` load regardless of trust unless context loading is disabled. Non-interactive modes skip untrusted resources unless overridden.
* [Containerization documentation](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/containerization.md), four methods:
  * *Plain Docker*: the whole Pi process in a container; credentials are passed into the container.
  * *Docker Sandboxes*: the whole process in a managed sandbox; provider credentials stay on the host and are substituted by the proxy.
  * *NVIDIA OpenShell*: the whole process in a local or remote sandbox with filesystem, process, network, credential and inference policies.
  * *Gondolin extension*: Pi stays on the host; built-in tools and `!` commands run in a local Linux micro-VM (QEMU, Node.js 23.6 or newer). Other extension tools still run on the host. Commands inherit the host environment, so provider keys in environment variables can be visible in the VM: "Do not use this pattern as a credential boundary unless you remove sensitive variables".
* [permission-gate example extension](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/examples/extensions/permission-gate.ts): asks before bash commands matching `rm -rf`, `sudo`, or `chmod`/`chown` 777, and blocks them without a UI. It is an example, not a default.

## Sources

1. https://github.com/anomalyco/opencode/blob/dev/SECURITY.md
2. https://opencode.ai/docs/permissions/
3. https://github.com/anomalyco/opencode/blob/v2.6.0/packages/schema/src/agent.ts
4. https://opencode.ai/v1/docs/permissions/ (search result only)
5. https://dev.to/uenyioha/os-level-sandboxing-kernel-isolation-for-ai-agents-3fdg (search result only)
6. https://github.com/dontdrinkandroot/opencode-bubblewrap (search result only)
7. https://github.com/earendil-works/pi
8. https://github.com/earendil-works/pi/blob/main/SECURITY.md
9. https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/security.md
10. https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/containerization.md
11. https://github.com/earendil-works/pi/blob/main/packages/coding-agent/examples/extensions/permission-gate.ts
