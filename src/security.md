# Security

A coding agent runs shell commands, changes files and calls services, and it decides what to do next based on text that it reads. Some of that text comes from untrusted sources, such as a dependency's README, an issue comment or a web page. The model cannot reliably distinguish data from instructions, so a manipulated text can turn the agent against its own user. This chapter therefore does not rely on the agent behaving correctly. It describes controls around the agent that limit the possible damage and make its actions traceable:

* [Workspace Containers](#workspace-containers) – isolating the agent's commands, files and network access, and keeping credentials out of its reach.
* [Agent Identity](#agent-identity) – giving each agent its own identity with limited, short-lived permissions for the services it calls.
* [Handling Prompt Injection](#handling-prompt-injection) – why injected instructions cannot simply be filtered out, and which designs limit their effect.
* [Audit Logs](#audit-logs) – recording what an agent was told, what it decided and what it did.
* [Privacy Gateways](#privacy-gateways) – removing sensitive data from requests before they reach a cloud model.

No single control is sufficient. A sandbox does not stop a prompt injection, and an agent with a narrowly scoped identity can still misuse the permissions it has. The controls are meant to be combined. Security aspects specific to self-hosted models, such as inference servers without authentication, are covered in [Local Models § Security and key management](./local-models.md#security-and-key-management).

## Workspace Containers

An autonomous coding agent has shell, network and file-write access. A **workspace container**, or **agent sandbox**, is the isolated boundary these actions run inside, so that a bad tool call or a prompt-injected instruction (see [Handling Prompt Injection](#handling-prompt-injection)) cannot reach the host. "Container" is used loosely here: the boundary can be anything from a syscall filter to a virtual machine.

This section starts with the [threat model](#the-threat-model-is-exfiltration-not-kernel-escape) and the [controls](#what-a-coding-agent-sandbox-restricts) that follow from it. It then describes the [isolation technologies](#the-isolation-spectrum), what current agents [ship by default](#how-current-agents-sandbox-by-default), and the [limits](#where-the-container-does-not-help) of any sandbox. The product overview goes from light to heavy: [sandbox tools](#sandbox-tools-eclipse-enclave-and-comparable-tools) for a workstation, [sandbox primitives](#sandbox-primitives-e2b-daytona-modal) for building your own platform, and [orchestration platforms](#orchestration-platforms) for a fleet of agents. The last part covers [gateways and proxies](#model-gateway-or-injecting-egress-proxy) that keep credentials outside the sandbox.

### The threat model is exfiltration, not kernel escape

The realistic attacker against a coding agent does not hold a kernel exploit. They hold a paragraph of text — in a dependency's README, a GitHub issue, a web page the agent fetched, a comment in the code — that the agent reads and acts on (see [Handling Prompt Injection](#handling-prompt-injection)). The damage is whatever the agent then does with its shell and network. So a workspace container is sized against four concrete risks:

* **Data and credential exfiltration.** The agent reads source, `.env`, `~/.ssh`, `~/.aws`, or a cloud metadata endpoint, then sends it out — a `curl` to an attacker host, a `git push` to an attacker remote, a package it publishes, a crafted DNS lookup. Anthropic's engineering write-up states the rule directly: effective sandboxing needs *both* filesystem and network isolation — "without network isolation, a compromised agent could exfiltrate sensitive files like SSH keys; without filesystem isolation, a compromised agent could escape the sandbox" ([Claude Code sandboxing](https://www.anthropic.com/engineering/claude-code-sandboxing)).
* **Destructive local writes** outside the repository — `rm -rf`, overwritten dotfiles, a touched sibling checkout.
* **Unwanted outward actions** — pushing branches, opening PRs, publishing to npm or PyPI, calling internal APIs, spending on cloud resources.
* **Supply-chain execution** — `npm install` / `pip install` run arbitrary install scripts *inside* the workspace with whatever the sandbox grants.

### What a coding-agent sandbox restricts

Four controls follow from these risks:

* **Filesystem write scope** — ideally the repository working tree only; read scope is usually wider but should still exclude secret stores.
* **Network egress** — default-deny with a small allow-list (the model API, the package registries the build needs, the Git host). This is the highest-value control, because exfiltration is the dominant risk.
* **Secrets in the environment** — do not mount `~/.aws`, `~/.ssh`, or `.env`, or expose the cloud metadata endpoint, unless the task needs them; when it does, use short-lived scoped credentials (see [Agent Identity](#agent-identity)).
* **Outbound repository actions** — `git push`, PR creation, and registry publish gated behind human review rather than granted ambiently.

```mermaid
flowchart TD
    subgraph SB["Workspace sandbox"]
      FS["Repository working tree"]
      AG["Agent shell and tools"]
      AG -->|"writes allowed"| FS
    end
    AG ---x|"blocked"| HF["Writes to other host files<br/>Secrets: ~/.ssh · ~/.aws · .env"]
    AG --->|"push, PR, publish"| HR["Human review"]
    AG --->|"other network traffic"| PX["Egress proxy<br/>(outside the sandbox)"]
    HR -->|"approved"| PX
    PX -->|"allowed"| OK["Model API, Git host<br/>package registry"]
    PX --x|"blocked"| NO["Every other host"]
```

### The isolation spectrum

The controls above define what the sandbox restricts. The isolation technology determines how hard it is to break out of it. The available technologies form a spectrum from weakest to strongest:

```mermaid
flowchart LR
    A["In-process<br/>syscall restriction<br/><i>seccomp · Landlock · Seatbelt</i>"] --> B["Shared-kernel<br/>container<br/><i>devcontainer · Docker</i>"]
    B --> C["User-space kernel<br/><i>gVisor / runsc</i>"]
    C --> D["Micro-VM<br/>per agent<br/><i>Firecracker · Kata · Cloud Hypervisor</i>"]

    A -.-> A1["Claude Code (opt-in) · Codex CLI"]
    B -.-> B1["Warp Oz · Daytona default"]
    C -.-> C1["Modal · Cloud Run"]
    D -.-> D1["E2B · Vercel Sandbox · Fly.io"]

    E["weaker isolation · faster start · higher density"] <-....-> F["stronger isolation · slower start · own guest kernel"]
```

* **In-process command restriction** — a light local mode that uses operating-system mechanisms (bubblewrap, seccomp and Landlock on Linux, Seatbelt on macOS) to restrict what the agent's commands may do. The commands still run directly on the host kernel, only with fewer permissions. Claude Code and Codex CLI ship this kind of sandbox; [How current agents sandbox by default](#how-current-agents-sandbox-by-default) compares them.
* **Devcontainers / plain Docker** — a container that shares the host's kernel. This is the common baseline, but a kernel exploit escapes it. Daytona uses it by default, and Warp Oz gives each agent a Docker container.
* **gVisor** — a user-space "application kernel" that intercepts the sandboxed workload's syscalls and services most of them itself, so only a small allow-listed set reaches the host kernel ([gVisor performance guide](https://gvisor.dev/docs/architecture_guide/performance/)). It imposes no cost on CPU-bound work but adds a structural per-syscall overhead (~10× for small syscalls) and slows I/O-heavy workloads. Used by **Modal Sandboxes** and Google Cloud Run. In a self-hosted Kubernetes cluster it is the common middle rung: `runsc` plus a `RuntimeClass` is stronger than a container and cheaper than a VM.
* **Kata Containers** — an OCI-compatible runtime that boots a lightweight KVM VM (with its own guest kernel) per pod, at roughly 50–100 ms to boot the VM and 100–200 MiB overhead. The time until a container or pod is ready is longer: [1.9 s on bare metal](https://arxiv.org/pdf/2501.04580) in one vendor's test. Daytona's opt-in stronger-isolation mode; also selectable on Northflank.
* **Firecracker / KVM micro-VMs** — a real VM boundary per agent, the strongest option. AWS's Firecracker boots to application code in under 125 ms with under 5 MiB of overhead per micro-VM ([USENIX NSDI '20](https://www.usenix.org/conference/nsdi20/presentation/agache)) and powers AWS Lambda; it is used by **E2B**, **Vercel Sandbox** and **Fly.io** (Machines and Sprites). Cloud Hypervisor is a similar Rust VMM with a richer device model.

The products named here are described in the subsections on [sandbox tools](#sandbox-tools-eclipse-enclave-and-comparable-tools), [sandbox primitives](#sandbox-primitives-e2b-daytona-modal) and [orchestration platforms](#orchestration-platforms).

Which level is sufficient depends mainly on whether a human reviews the agent's actions:

* **Human-reviewed agent, self-hosted setup.** The practical baseline is a rootless devcontainer or Docker sandbox — non-root user, read-only mounts where possible — with an egress allow-list. At this trust level the dominant risk is [credential or data exfiltration rather than kernel escape](#the-threat-model-is-exfiltration-not-kernel-escape), so the egress control matters more than the isolation level.
* **Unattended agent.** Move up to a gVisor or micro-VM boundary per agent (via E2B's self-hosted runtime, Fly Machines, Kata on Kubernetes, or microsandbox), keep the egress allow-list, and keep ambient cloud credentials out of the sandbox environment. This applies especially to agents driven by a [local model](./local-models.md#agent-sandboxes), which has no provider-side moderation layer.

### How current agents sandbox by default

| Agent | Isolation mechanism | Network egress | Sandbox on by default |
|---|---|---|---|
| **Claude Code** | bubblewrap (Linux) / Seatbelt (macOS) around the Bash tool | default-deny allow-list via an out-of-sandbox proxy | no — opt-in configuration |
| **OpenAI Codex CLI** | Landlock + seccomp (Linux) / Seatbelt (macOS) / AppContainer (Windows) | blocked in `workspace-write` mode | **yes** |
| **GitHub Copilot cloud agent** | GitHub-hosted cloud sandbox or GitHub Actions runner | built-in agent firewall, recommended allow-list | **yes** (firewall default-on) |
| **Devin / Grok Build (formerly Cursor) cloud agents** | one cloud machine per session | open by default, [can be restricted](#orchestration-platforms) | VM boundary only |
| **OpenCode** | none; permission rules only | unrestricted | no — no built-in sandbox |
| **Pi** | none; no permission system either | unrestricted | no — no built-in sandbox |

* **Claude Code.** The sandboxed Bash tool scopes writes to the working directory and routes network access only through a Unix-domain socket to a proxy running *outside* the sandbox, which enforces an allowed-domain list ([Claude Code sandboxing docs](https://code.claude.com/docs/en/sandboxing)). Anthropic reports the sandbox removes roughly 84% of permission prompts. The reference devcontainer ships an `init-firewall.sh` that builds the `iptables`/`ipset` allow-list from GitHub's published ranges plus the package and model endpoints. `--dangerously-skip-permissions` ("YOLO mode") disables the permission prompts and is safe only inside a credential-less container.
* **OpenAI Codex CLI.** Sandboxed by default — per Simon Willison's [November 2025 investigation](https://simonwillison.net/2025/Nov/9/codex-sandbox-investigation/), the only major coding agent that is. Modes are read-only, `workspace-write` (writes to the working directory, no network), and `danger-full-access`.
* **GitHub Copilot cloud agent (formerly "coding agent").** The agent firewall is default-on "to help protect against prompt injection and data exfiltration", with a recommended allow-list of OS and container registries. Documented gap: [the firewall does not apply to MCP servers or configured setup steps](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall).
* **OpenCode.** Its security policy states that OpenCode "does **not** sandbox the agent" and calls the permission system "a UX feature", not an isolation mechanism ([SECURITY.md](https://github.com/anomalyco/opencode/blob/dev/SECURITY.md)). The [default rules](https://opencode.ai/docs/permissions/) of version 2 are also permissive: only reading `.env` files triggers a prompt. Shell commands run with the user's full rights, and files outside the project can be read and edited without a prompt. Rules with the effect `ask` or `deny` can tighten this, but they do not replace a sandbox. For isolation, the project recommends a Docker container or a VM.
* **Pi.** Pi "intentionally does not have a sandbox" ([SECURITY.md](https://github.com/earendil-works/pi/blob/main/SECURITY.md)), and it has no built-in permission system. It runs with the rights of the user who started it and does not ask before every tool call. Its *project trust* prompt controls only whether project settings, extensions and MCP servers are loaded from a folder, not what the agent can do afterwards ([security docs](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/security.md)). The project documents [four ways to isolate it](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/containerization.md): plain Docker, [Docker Sandboxes](#sandbox-tools-eclipse-enclave-and-comparable-tools), NVIDIA OpenShell, and the Gondolin extension. Gondolin runs only the built-in tools in a local micro-VM, while Pi itself and other extensions stay on the host.

OpenCode and Pi therefore need an external sandbox before they run unattended. [Sandbox tools](#sandbox-tools-eclipse-enclave-and-comparable-tools) describes suitable options; Eclipse Enclave, for example, supports both.

Research Note: OpenCode's security policy says that the permission system prompts before executing commands and writing files. The version 2 documentation and the source code (checked at v2.6.0, December 2026) allow both by default, and the text above follows them.

Research Note: the "only major agent sandboxed by default" characterisation is Simon Willison's, from a single hands-on comparison in November 2025. It describes the tools' out-of-the-box configuration at that time, which each vendor revises frequently — verify against current defaults before relying on it.

### Where the container does not help

* **The agent needs real credentials to do its job.** To push a branch or call an internal API it must hold a working token; a prompt-injected agent then holds it too. Short-lived, narrowly-scoped credentials ([Agent Identity](#agent-identity)) shrink this exposure but do not close it. [Placeholder credentials](#sandbox-tools-eclipse-enclave-and-comparable-tools) go one step further: the sandbox contains only a placeholder, and a proxy outside inserts the real token into requests to approved hosts. The agent then cannot leak the token, but it can still misuse it. Through the proxy, it can push a malicious commit, call the internal API, or send data to the approved host, which leads to the next point.
* **The allow-list is itself an exfiltration channel.** Once the agent is subverted, its permitted outbound paths — the package registry, the telemetry endpoint, the Git remote — carry data out just as well as a blocked host would. Egress *filtering* raises the bar; it is not a wall.
* **Supply-chain code runs with the agent's privileges** inside the sandbox, including its allowed egress.
* **MCP servers and setup steps frequently run outside the sandbox** (explicit for Copilot, common elsewhere), reintroducing unrestricted network and filesystem.
* **Containment is not prevention.** The sandbox bounds what a subverted agent can do; it does nothing to stop the agent being subverted. If a sandboxed agent still has private data, untrusted input, and any outbound path, the lethal trifecta (see [Handling Prompt Injection](#handling-prompt-injection)) is intact.

The following diagram shows the paths that remain open in the same sandbox:

```mermaid
flowchart TD
    IN["Untrusted input<br/>README, issue, web page"] -->|"prompt injection"| AG
    subgraph SB["Workspace sandbox"]
      AG["Subverted agent"] -->|"runs with the<br/>agent's privileges"| SC["Supply-chain code<br/>(install scripts)"]
    end
    AG --> PX["Egress proxy"]
    SC --> PX
    AG -->|"tool calls"| MCP["MCP servers, setup steps<br/>(outside the sandbox)"]
    PX -->|"stolen data,<br/>misused credentials"| OK["Approved hosts"]
    MCP -->|"unrestricted"| ANY["Host files<br/>any network host"]
```

### Sandbox tools: Eclipse Enclave and comparable tools

The agents' built-in sandboxes ([table above](#how-current-agents-sandbox-by-default)) differ from vendor to vendor, most are off by default, and OpenCode and Pi have none. A separate class of tools wraps *any* coding-agent CLI in a sandbox that already applies the controls described above. These tools are aimed at a **developer workstation** or a **self-hosted agent runner**, where you want to let an agent run unattended without giving it the host.

Most of these tools share one mechanism beyond filesystem scope and egress filtering: **credentials never enter the sandbox.** Inside the sandbox, the agent sees a placeholder string or no value at all. A proxy *outside* the sandbox inserts the real key or token only into requests to a host that is approved for that credential. This narrows the first gap listed in [Where the container does not help](#where-the-container-does-not-help). A subverted agent can still *use* the credential against the approved host, but it can no longer read the credential and send it anywhere else.

```mermaid
sequenceDiagram
    participant A as Agent (in sandbox)
    participant P as Gateway / proxy (outside sandbox)
    participant API as api.anthropic.com (approved)
    participant X as attacker.example (not allowed)
    Note over A: env ANTHROPIC_API_KEY = SANDBOX_SECRET_a1b2
    A->>P: request + header "x-api-key: SANDBOX_SECRET_a1b2"
    P->>API: same request, placeholder replaced by real key
    A->>P: request carrying the placeholder
    P--xX: blocked (host not on allow-list) and logged
```

**Eclipse Enclave** ([enclave.eclipse.dev](https://enclave.eclipse.dev/)) is an MIT-licensed sandbox from the Eclipse Foundation. It started as an internal tool at EclipseSource and was contributed to the Foundation in July 2026. Version 1.0 was released on 19 November 2026 ([press release](https://newsroom.eclipse.org/news/announcements/eclipse-foundation-launches-eclipse-enclave-10-bringing-security-and-choice)). Enclave starts Claude Code, Codex, OpenCode, Pi, Theia AI and other agent CLIs in "YOLO mode" (no permission prompts), each session in its own container. It runs on Linux and macOS, and on Windows through WSL2.
* *Filesystem scope:* only the directory Enclave was started from is mounted, at the same absolute path as on the host. Enclave refuses to mount the home directory, hidden home entries or the SSH-agent socket unless you pass an explicit command-line flag; a config file cannot enable this. The project can also be mounted read-only. This covers *destructive local writes* and keeps `~/.ssh` and `~/.aws` out of reach.
* *Egress:* a gateway sidecar (dnsmasq, iptables/ipset and an HTTP/TLS proxy) enforces a per-project domain allow-list by DNS and by Host/SNI. It blocks and logs everything else. This covers *exfiltration*, and the log feeds the [audit trail](#audit-logs).
* *Secrets:* credentials that have a release rule appear in the container only as placeholders. The gateway releases the real value only in the configured header and only to matching HTTPS hosts.
* *Parallelism:* one session per git worktree, with `enclave ps` and `enclave attach` to manage several sessions.
* *Limits stated by the project* ([security docs](https://github.com/eclipse-enclave/enclave/tree/main/docs/security)): Enclave is "not a hardened container-escape boundary". The default backend is rootful Docker, and the QEMU micro-VM backend is experimental and has no egress restriction. The allow-list is "destination policy, not content policy". Ports other than 80 and 443 bypass the proxy and the log, so SSH `git push` is not logged. Secrets without a release rule are visible inside the container with their real values. The agent can install Git hooks that later run on the host. Governing which MCP servers and plugins each session may use is listed as a goal, not as a shipped feature.

**Docker Sandboxes** (`sbx`, [docker.com](https://www.docker.com/products/docker-sandboxes/)) is Docker's commercial counterpart. Each agent runs in a **micro-VM with its own Linux kernel** and its own private Docker Engine, so the agent can build and run containers without access to the host's daemon. A proxy on the host enforces a per-destination TCP policy, and UDP and ICMP are blocked by default. The proxy also injects AI-service credentials as request headers; according to Docker, "credential values are never stored inside the VM" ([isolation docs](https://docs.docker.com/ai/sandboxes/security/isolation/)). Three workspace modes are available: *mountless*, *direct mount* (read-write on the working tree) and *clone* (the agent works on a private clone of a read-only mount). It supports Claude Code, Codex, Gemini, Copilot, Cursor, Kiro and others, on macOS, Windows and Linux. Local use is free; cloud sandboxes are billed per second, from $0.07/h (1 vCPU / 2 GB) to $1.12/h (16 vCPU / 32 GB). Compared with Enclave, the micro-VM adds the kernel-escape protection [recommended for unattended agents](#the-isolation-spectrum). The documented gaps are similar: SSH-agent forwarding is on by default, local stdio MCP servers run on the host outside the VM (the MCP gap described above), and a direct mount lets the agent modify Git hooks and CI configuration.

**Anthropic sandbox-runtime** (`srt`, Apache-2.0, [GitHub](https://github.com/anthropic-experimental/sandbox-runtime)) is the bubblewrap/Seatbelt sandbox behind Claude Code's Bash tool, released as a standalone CLI and library. It is the lightest option: OS-level restriction with no container or VM. Network access is denied by default and goes through an HTTP/SOCKS proxy on the host that applies domain allow and deny lists. Reads are allowed everywhere, and writes are denied unless a path is allow-listed. Its credential configuration can withhold a variable or *mask* it (a placeholder inside the sandbox, substituted by the proxy for allowed hosts). Because `srt` wraps any process, it can also confine an MCP server or another agent, not only Claude Code. Its status is "Beta Research Preview", Windows support is alpha, and it gives no protection against kernel exploits.

**VirtusLab Sandcat** (Apache-2.0, [GitHub](https://github.com/virtuslab/sandcat)) is a Docker and devcontainer setup for Claude Code, Codex CLI, Cursor CLI and Copilot CLI. All container traffic, including DNS, is routed over WireGuard into a transparent mitmproxy that applies allow and deny lists. This works without proxy configuration in each tool, and raw TCP/UDP traffic to other destinations is dropped. Secrets are substituted at the proxy, and a placeholder sent to a host that is not allowed is rejected. Sandcat can also read secrets from 1Password. Because it is a devcontainer, IDE integration works out of the box. It cannot run Docker inside the sandbox.

**agent-sandbox** (`agentbox`, MIT, [GitHub](https://github.com/mattolson/agent-sandbox)) combines a Docker container with two egress layers. A mitmproxy sidecar checks each request against **method, path and query rules**, not only against the destination host, and an iptables firewall blocks every direct outbound connection. Host secrets are mounted only into the proxy container. The workspace mount is limited to the repository plus project-scoped agent state. Request-level rules are the only feature among these tools that partly addresses the [allow-list-as-channel](#where-the-container-does-not-help) problem. For example, a policy can allow `GET` requests to a package registry but deny publishing. The project describes itself as early-stage and as "best-effort sandboxing", and the proxy does not inspect request bodies.

**Matchlock** (MIT, Go, [GitHub](https://github.com/jingkaihe/matchlock)) runs each agent in an ephemeral **Firecracker micro-VM** on Linux, or under Apple's Virtualization.framework on macOS. It uses deny-by-default egress (`--allow-host`), placeholder secrets that are bound to a single host (`--secret ANTHROPIC_API_KEY@api.anthropic.com`), and a copy-on-write filesystem that is discarded on exit. On Linux, egress filtering is a transparent proxy on the host (nftables DNAT on ports 80/443), which inserts the real credentials in flight, and host directories are never shared with the guest ([README](https://github.com/jingkaihe/matchlock)). It is a lightweight way to combine micro-VM isolation with placeholder secrets on a single workstation, without running a sandbox server stack such as E2B's ([VirtusLab write-up](https://virtuslab.com/blog/ai/matchlock-your-agents-bulletproof-cage/)).

**OpenSandbox** (Apache-2.0, [GitHub](https://github.com/alibaba/OpenSandbox)) started in Alibaba's GitHub organisation and is now a project of the Agentic AI Foundation. It operates at platform scale: a server with SDKs in Python, Java/Kotlin, TypeScript, C# and Go, on Docker or on Kubernetes. Docker mode is meant for "single-host development and testing" ([architecture](https://github.com/opensandbox-group/OpenSandbox/blob/main/docs/architecture/index.md)); running on several machines requires Kubernetes. The isolation runtime is configurable: plain container, gVisor, Kata, confidential PeerPods or Firecracker. The native Firecracker backend is available only on Kubernetes. It provides per-sandbox egress policies and a *Credential Vault* that injects credentials into outbound TLS traffic. Neither works for sandboxes that use gVisor ([runtime matrix](https://github.com/opensandbox-group/OpenSandbox/blob/main/docs/guides/secure-container.md)). It is a self-hosted alternative to the [hosted primitives](#sandbox-primitives-e2b-daytona-modal) for teams that run agents on their own cluster. [Self-Hosted Sandboxes with Proxmox](./special-use-cases/self-hosted-sandboxes-with-proxmox.md#proxmox-or-a-dedicated-micro-vm-fleet) compares it with one Proxmox VM per agent.

| Tool | Licence / model | Isolation | Egress control | Credentials stay outside | Best fit |
|---|---|---|---|---|---|
| **Eclipse Enclave** | MIT, FOSS | Container (rootful Docker / rootless Podman); micro-VM experimental | Domain allow-list (DNS + SNI), logged | Placeholder, released per host | Workstation, many agent CLIs |
| **Docker Sandboxes** | Commercial; local free, cloud metered | Micro-VM + private Docker Engine | Host proxy, per-destination TCP policy | Header injection by host proxy | Workstation or cloud, needs Docker-in-sandbox |
| **Anthropic srt** | Apache-2.0, FOSS | OS-level (bubblewrap / Seatbelt) | Domain allow/deny via host proxy | Mask or deny | Lightest wrapper; also for MCP servers |
| **Sandcat** | Apache-2.0, FOSS | Container / devcontainer | Transparent mitmproxy, allow/deny lists | Placeholder substitution | IDE-centric devcontainer workflow |
| **agent-sandbox** | MIT, FOSS (early-stage) | Container / devcontainer | mitmproxy with method/path rules + iptables | Proxy-side injection | Request-level policy |
| **Matchlock** | MIT, FOSS | Firecracker / Virtualization.framework micro-VM | Deny-by-default host allow-list | Placeholder bound to host | Micro-VM isolation on one machine |
| **OpenSandbox** | Apache-2.0, FOSS | Container, gVisor, Kata, PeerPods, Firecracker | Per-sandbox outbound policy (not with gVisor) | Credential Vault (TLS injection; not with gVisor) | Self-hosted Kubernetes cluster, SDK-driven |
| E2B, Daytona, Modal, Northflank, Coder, Warp Oz | see [Sandbox primitives](#sandbox-primitives-e2b-daytona-modal) and [Orchestration platforms](#orchestration-platforms) | | | | Hosted or self-hosted fleets |

Choosing between them follows the guidance in [The isolation spectrum](#the-isolation-spectrum). When a human reviews the agent's output, the egress allow-list and the credentials-outside pattern matter more than the isolation rung, so a container-based tool (Enclave, Sandcat, agent-sandbox) is sufficient. When agents run unattended, especially with a non-moderated local model, choose a micro-VM tool (Docker Sandboxes, Matchlock, OpenSandbox with Firecracker or Kata). None of the tools removes the remaining limits from [Where the container does not help](#where-the-container-does-not-help). The allow-listed hosts remain an exfiltration channel. Supply-chain code runs with the agent's grants. Containment does not prevent prompt injection: Matchlock's author says that "the unsafe tool call/HTTP request problem probably needs to be solved at a different layer".

Research Note: Matchlock's own repository (checked December 2026, install example at version 0.2.4) confirms the Firecracker/Virtualization.framework design, the transparent egress proxy and the placeholder secrets, but marks the project as "Experimental". The copy-on-write filesystem discarded on exit is described only in the VirtusLab blog post (February 2026, version 0.1.6).

Research Note: Docker Sandboxes is described as closed source based on one independent comparison ([Adam Warski, June 2026](https://warski.org/blog/docker-sandboxes-sbx-vs-sandcat/)), because the Docker pages consulted state no licence. Docker labels the product "New" and runs a preview programme, so defaults and pricing may change.

Research Note: the list of agents that Eclipse Enclave supports out of the box differs between the project homepage, the EclipseSource blog, the press release and InfoWorld's coverage. InfoWorld also reports rootless Docker support, but the project's own security documentation says rootless Docker is not supported. The text above follows the project documentation. Sandcat's repository carries a VirtusLab copyright, while one secondary source attributes it to SoftwareMill.

### Sandbox primitives: E2B, Daytona, Modal

The tools above wrap an existing agent CLI. Teams that build their own agent platform need a lower-level building block that they can control from code. **E2B**, **Daytona** and **Modal** sell a **sandbox primitive**: an SDK plus an isolated runtime, driven by a `create()` / `exec()` / snapshot API. The adopter writes everything above that layer: the orchestration, the fleet view, the cross-agent memory and the harness integration.

* **E2B** ("Environment to Business") is an open-source (Apache-2.0) runtime that boots one **Firecracker micro-VM per sandbox**, each with its own kernel — a hardware-virtualization boundary ([e2b-dev/runtime](https://github.com/e2b-dev/runtime), formerly `e2b-dev/infra`). Python and JavaScript SDKs, plus dedicated Code Interpreter and Desktop (Xfce + VNC, for computer-use agents) SDKs. Both the SDK and the runtime repos are Apache-2.0, and **self-hosting is documented for a single machine**. The runtime gives each sandbox a per-sandbox nftables egress firewall with SNI/Host-based domain allow and deny lists, and keeps secret values off the control plane.

  For self-hosting, the **E2B Embed** package runs the whole stack, Firecracker sandboxes included, on a single Linux host with KVM, deployed via Docker Compose, Terraform (GCP, AWS, Azure) or a Kubernetes manifest. Embed is "one machine, by design"; for larger installations, E2B refers to its commercial offers, and its "Private cloud" option is still in development ([Embed README](https://github.com/e2b-dev/runtime/blob/main/embed/README.md)). On your own hardware this means bare metal or a VM with nested virtualization enabled; Ubuntu 24.04 and 12 GiB RAM are recommended, and each sandbox reserves its full guest memory in hugepages ([e2b-dev/runtime](https://github.com/e2b-dev/runtime); [Embed Compose guide](https://github.com/e2b-dev/runtime/blob/main/embed/compose/README.md)). [Self-Hosted Sandboxes with Proxmox](./special-use-cases/self-hosted-sandboxes-with-proxmox.md#option-3-micro-vm-sandbox-tools-inside-a-proxmox-vm) discusses what running it nested inside a VM costs.

  E2B markets sandbox start at roughly 150 ms. Pricing is a monthly plan plus per-second compute; Perplexity and Manus are named users ([E2B docs](https://docs.e2b.dev/)).

* **Daytona** repositioned from an open-source self-hosted dev-environment manager into "secure and elastic infrastructure for running AI-generated code" ([daytona.io](https://www.daytona.io/)). Its headline claim is sub-90 ms sandbox creation. It offers stateful snapshots and a declarative image builder, with Python and TypeScript SDKs. The core repo is dual-licensed AGPL-3.0 / Apache-2.0, but **it was archived on 3 October 2026** and "will receive no further updates, fixes, or releases"; core development had moved to a private codebase by June 2026 ([daytonaio/daytona](https://github.com/daytonaio/daytona)). The open-source Daytona is therefore a frozen artifact and the live product is the hosted service. Self-hosting the agent runtime ("Bring Your Own Compute") is an undocumented Enterprise arrangement, unlike E2B's public single-machine path. Pricing is a signup credit plus per-second CPU/memory/GPU billing.

  Research Note: Daytona's sub-90 ms figure is a vendor claim; one independent benchmark measured roughly 197 ms end-to-end (create, exec, cleanup) and characterised 90 ms as a best case with the image already cached. A reported \$24M Series A in early 2026 is single-source and unconfirmed against a primary announcement.

* **Modal** is a general-purpose serverless compute platform (Python functions, cron jobs, GPU batch jobs); **Sandboxes are one primitive within it**, "secure containers for executing untrusted user or agent code." Modal Sandboxes are isolated with **gVisor**. The API is `Sandbox.create()` / `sandbox.exec()` with a default 5-minute lifetime configurable to 24 hours; sandboxes take Modal's code-defined Images, Volumes and Secrets, support inbound tunnels and egress filtering, and can request GPUs. **Filesystem snapshots** (stored as a diff, 30-day default TTL) and **experimental memory snapshots** (a full RAM + filesystem clone with running processes, 7-day TTL) support save-and-restore of agent state ([Modal Sandboxes guide](https://modal.com/docs/guide/sandboxes)). Modal is **cloud-only — there is no self-hosted or on-premise option** — and the Sandbox CPU and memory rates are roughly 3× Modal's base compute rate ([Modal pricing](https://modal.com/pricing)).

The three primitives differ mainly in isolation strength and in where they can run:

| Dimension | **E2B** | **Daytona** | **Modal Sandboxes** |
|---|---|---|---|
| Isolation per sandbox | Firecracker micro-VM | Container (Kata micro-VM opt-in) | gVisor |
| Isolation strength | Strongest | Weak default / strong opt-in | Middle |
| Self-hostable | Yes, single machine (E2B Embed); larger via E2B | Enterprise only, undocumented | No |
| Model | Any | Any | Any (can also host the model on GPU) |
| Open source | Yes (SDK + infra) | Partial; repo archived October 2026 | No |
| Target user | Platform builders embedding code execution | Agent builders wanting fast cold start | Teams already on Modal |

Other products offer a comparable primitive:

* **[Vercel Sandbox](https://vercel.com/docs/sandbox)** — one Firecracker micro-VM per sandbox, priced on active CPU, hosted only. Outbound traffic is open by default; a firewall with domain and CIDR rules is available.
* **[Cloudflare Sandboxes](https://developers.cloudflare.com/sandbox/)** — an SDK over Cloudflare Containers, hosted only. Each container instance runs in a micro-VM "with its own kernel and network" ([architecture](https://developers.cloudflare.com/containers/concepts/architecture/)). Cloudflare does not name the virtual machine monitor.
* **[Fly.io Sprites](https://docs.fly.io/sprites/)** — persistent micro-VMs that cost no compute while idle, hosted only. A DNS-based egress allow-list is opt-in.
* **[Blaxel](https://docs.blaxel.ai/llms.txt)** (part of Baseten since September 2026) and **[Koyeb](https://www.koyeb.com/docs/sandboxes)** (part of Mistral AI since February 2026) — hosted sandboxes; Blaxel adds an egress firewall and a secret-injecting proxy.
* **[Northflank](https://northflank.com/product/sandboxes)** — an application platform with sandboxes that also runs in the customer's own cloud. On Northflank's cloud, micro-VMs (gVisor for GPU workloads) are used automatically. In the customer's cloud, the isolation runtime must be selected, and without it the workload runs in ordinary containers ([docs](https://northflank.com/docs/v1/application/sandboxes/sandboxes-in-your-own-cloud.md)).
* **[microsandbox](https://github.com/superradcompany/microsandbox)** — an open-source (Apache-2.0) library that starts micro-VMs on a single Linux, macOS or Windows machine; still in beta.
* **[AWS Bedrock AgentCore](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html)** — a broader platform for building agents of any kind. Its Runtime gives each session a dedicated micro-VM.

Three products that appear in many older overviews are no longer a good choice. **Runloop** ended its support for existing customers on [13 November 2026](https://docs.runloop.ai/docs/transitions/overview). **Deno Deploy**, which includes Deno Sandbox, [shuts down](https://deno.com/blog/cloudflare) six months after 9 October 2026. The open-source **[Arrakis](https://github.com/abshkbh/arrakis)** has had no activity since June 2025.

### Orchestration platforms

An **orchestration platform** provides the layer that a primitive leaves to the adopter. It starts coding agents from a chat, an issue, a schedule or an API call, gives each one an environment with the repositories, tracks the runs, and applies rules for access, secrets and cost. The team does not build its own sandboxing and tracking infrastructure. In return, it accepts the platform's decisions about isolation, egress and credentials.

Two questions separate the platforms. The first is **which agents they run**: some are neutral and run Claude Code, Codex and others side by side, while the platforms of the agent vendors run mainly their own agent. The second is **what "self-hosted" means**. In most cases, it covers only the execution of commands:

```mermaid
flowchart LR
    subgraph A["Fully hosted"]
      direction TB
      A1["Vendor:<br/>control plane + model access"] --> A2["Vendor:<br/>sandbox"]
    end
    subgraph B["Self-hosted execution"]
      direction TB
      B1["Vendor:<br/>control plane"]
      B2["Customer:<br/>worker + sandbox"] -->|"outbound connection,<br/>session content"| B1
    end
    subgraph C["Fully self-hosted"]
      direction TB
      C1["Customer:<br/>control plane"] --> C2["Customer:<br/>sandbox"]
      C1 -.-> C3["Model API or<br/>local model"]
    end
    A ~~~ B ~~~ C
```

With self-hosted execution, the repository checkout stays in the customer's network, but session content such as prompts, file excerpts and command output normally still reaches the vendor. The customer also takes over the isolation and the egress control of the worker machines, because the vendor's own controls often do not apply there. Of the platforms below, only Coder, OpenHands and Tembo document a control plane on the customer's infrastructure.

#### Warp Oz and Warp Factories

**Warp** is a Rust, GPU-accelerated terminal that has repositioned itself as an "agentic development environment", with a blocks-based UI and an in-terminal coding agent. **Oz**, launched on 10 February 2026, is Warp's cloud platform for running, managing and governing many coding agents in parallel. In August 2026, Warp added [Warp Factories](https://docs.warp.dev/factories/), where a coordinating agent distributes work to configured worker agents. The workflow, including its human checkpoints, is defined in versioned YAML and Markdown files. Oz [remains available](https://docs.warp.dev/platform/transitioning-from-oz/) for standalone cloud-agent workflows; Warp directs new software factories to the new product.

* **Execution and isolation.** An environment bundles the sandbox, the Git repositories and the startup commands. Runs start from schedules, Slack, Linear, Jira, GitHub, the API or the CLI. Warp's enterprise documentation states that hosted agents run in [isolated Docker containers](https://docs.warp.dev/enterprise/enterprise-features/architecture-and-deployment/), a weaker boundary than a micro-VM or gVisor.
* **Harnesses and models.** Oz runs **Claude Code, OpenAI Codex, Pi and Warp's own agent** [side by side](https://docs.warp.dev/factories/harnesses/). Memory shared across harnesses is an Enterprise research preview. Using your own key or model depends on the plan; see [Local Models § Sandbox platforms with a self-hosted model](./local-models.md#sandbox-platforms-with-a-self-hosted-model).
* **Deployment.** Cloud-hosted by default. On the Enterprise plan, an open-source worker runs the agents on the customer's Docker, Kubernetes or bare hosts. [The control plane stays with Warp](https://docs.warp.dev/factories/self-hosting/), and there is no offline mode. A stronger runtime can be used underneath the worker.
* **Egress and credentials.** Egress is open until a [`networkPolicy`](https://docs.warp.dev/factories/factory-as-code/#networkpolicy) is declared. Some hosts always remain allowed, among them telemetry services and `storage.googleapis.com`. Because anyone can create a storage bucket there, it is a possible exfiltration path. The model key of Warp's own agent never enters the sandbox, but the keys for Claude Code, Codex and Pi [are delivered into it](https://docs.warp.dev/factories/security/).
* **Licence and price.** The client is open source (AGPL-3.0) since April 2026; the server is proprietary. Factories start at $0 plus usage; third-party harnesses need the Scale plan (from $250 per month) or Enterprise ([pricing](https://www.warp.dev/pricing)).

Research Note: the Docker statement comes from Warp's enterprise documentation. The newer Factories pages speak only of "isolated sandboxes", and [one page](https://docs.warp.dev/factories/preview-urls/) mentions a "Namespace sandbox", so part of the hosted fleet may use a different technology. That the server is proprietary is taken from a press report.

#### Coder

**[Coder](https://coder.com/)** is a self-hosted platform for development environments that are defined as Terraform templates. Its agent platform, **Coder Agents**, has been [generally available since 9 September 2026](https://coder.com/blog/coder-agents-ga). It replaces Coder Tasks, which [has been removed](https://coder.com/docs/coder-agents/tasks-to-chats-migration). Developers start agents in a chat interface, and scripts or CI jobs start them through an API. A built-in scheduler was not found in the documentation.

* **Execution and isolation.** The agent loop runs in Coder's control plane, and the workspace only executes the tool calls. A workspace is whatever the template creates: a VM, a container or a Kubernetes pod. Isolation is therefore the template author's decision; the documentation describes [gVisor, Kata and VMs](https://coder.com/docs/templates/extending-templates/sandbox-agents) as options. Coder itself says that sandboxing is ["at an early stage"](https://coder.com/docs/coder-agents/platform-controls/agent-isolation).
* **Harnesses and models.** Coder has its own agent. Claude Code, Codex and others can run as CLIs in a workspace or, experimentally, as [sub-agents](https://coder.com/docs/coder-agents/acp-subagents), whose permission requests are then approved automatically. Such sub-agents use "the harness's credentials, independently of the providers configured for Coder Agents", and they do not inherit the MCP servers of the chat, so Coder's organisation-level model and MCP policy does not apply to them. Any OpenAI-compatible endpoint works, [including a self-hosted model](https://coder.com/docs/coder-agents/models).
* **Deployment.** Self-hosted only: in a private cloud, on-premise or air-gapped. A separate feature, [Agent Relay](https://coder.com/docs/agent-relay), lets cloud-hosted Claude Code or Cursor sessions run their commands in Coder workspaces. In that mode, the agent vendor keeps the orchestration.
* **Egress and credentials.** Model credentials exist [only in the control plane](https://coder.com/docs/coder-agents/architecture), so code in the workspace cannot steal them. Egress is controlled in the template, for example with a Kubernetes NetworkPolicy or a proxy. The older [Agent Firewall](https://coder.com/docs/ai-governance/agent-firewall) is being phased out. Agents act with the identity and permissions of the developer who started them.
* **Licence and price.** The core is AGPL-3.0, and the enterprise features are commercial. Without the AI Premium licence, at most [five agents run at the same time](https://coder.com/docs/coder-agents/licensing-usage) in the whole deployment. The central gateway with audit and budgets belongs to the paid [AI Governance](https://coder.com/docs/ai-governance) features.

#### OpenHands

**[OpenHands](https://github.com/OpenHands/OpenHands)** is an open-source (MIT) agent platform. Its control centre, *Agent Canvas*, manages conversations and automations, and cron schedules and webhooks from GitHub, Slack or Linear start agents in [all editions](https://docs.openhands.dev/enterprise/enterprise-vs-oss.md). The commercial Enterprise edition adds single sign-on, roles, central audit logs and budgets.

* **Execution and isolation.** The boundary depends on the configuration. A conversation can run as a process on the host without isolation, or in its own [hardened Docker container](https://docs.openhands.dev/openhands/usage/agent-canvas/backend-setup/docker-execution.md). If the server does not offer Docker, conversations run on the host. Enterprise uses [one Kubernetes pod per conversation](https://docs.openhands.dev/enterprise/architecture.md), optionally hardened with Sysbox. These are shared-kernel containers; micro-VM isolation needs an additional runtime.
* **Harnesses and models.** Besides its own agent, OpenHands runs **[Claude Code, Codex and Gemini CLI](https://docs.openhands.dev/openhands/usage/agent-canvas/acp-agents.md)** through the [Agent Client Protocol](./agentic-coding-harnesses.md#agent-client-protocol-acp); **Pi and OpenCode** are offered only on local backends, not in OpenHands Cloud. The agent choice is stored per backend. If a harness is signed in to a subscription, it uses that login and ignores an API key in the environment, which can bypass a company gateway that is configured through the key. Its own agent works with any model, including local ones.
* **Deployment.** Self-hosted, including the control plane: Docker Compose on one VM for a trial, Helm on Kubernetes for production.
* **Egress and credentials.** The Helm chart contains a NetworkPolicy that [must be switched on](https://docs.openhands.dev/enterprise/k8s-install/sandbox-network-access.md). An allow-list by host name needs your own proxy or firewall. Secrets are passed as [environment variables](https://docs.openhands.dev/sdk/guides/secrets.md), so a subverted agent can read them.
* **Price.** The open-source edition is free; self-hosted Teams costs $500 per month including 10 users ([pricing](https://www.openhands.dev/pricing)).

Research Note: OpenHands states that "nothing leaves your environment" with Enterprise, but no installation guide for air-gapped operation was found. Its own [Linear integration page](https://docs.openhands.dev/openhands/usage/cloud/project-management/linear-integration.md) is still marked "Coming soon" (December 2026); the integration uses a Linear API key and a webhook rather than Linear's Agent API.

#### Grok Build cloud agents (formerly Cursor)

**Cursor** was [renamed Grok Build](https://cursor.com/) at the end of November 2026, after SpaceX had bought its vendor Anysphere. Its cloud agents run independently of the IDE. They start from the web, desktop and mobile apps, Slack, Teams, GitHub, Linear, Jira or the API, and [Automations](https://docs.grok.com/build/agents-window/cloud-agent/automations.md) add schedules and events.

* **Execution and isolation.** Every agent has its own [Firecracker-based micro-VM](https://docs.grok.com/build/agents-window/cloud-agent/security.md), in an AWS account separate from the rest of the production system. The environment comes from a setup run, a snapshot or a Dockerfile and can contain several repositories.
* **Harnesses and models.** Only the product's own agent, with a selection of models from several vendors.
* **Deployment.** Hosted, or with [self-hosted machines](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted.md) that execute the tool calls in the customer's network. The agent loop and the model access stay with the vendor, which receives file contents, terminal output and diffs.
* **Egress and credentials.** Internet access is open by default and [can be restricted](https://docs.grok.com/build/agents-window/cloud-agent/security-network.md) to an allow-list, which Enterprise administrators can lock. These settings do not apply to self-hosted machines. *HTTP secrets* leave only a placeholder in the VM, and the egress proxy inserts the real value. The documentation states openly that agents run commands without approval and that prompt injection can lead to exfiltration.
* **Price.** Cloud agents start with the $30 per month plan ([pricing](https://grok.com/pricing)); audit logs can be streamed to a SIEM on Enterprise. Closed source.

Research Note: the acquisition and the date of the rename are known from press reports. The product's website confirms only the new name, and the new name is independently confirmed by Atlassian's [Jira agents page](https://www.atlassian.com/software/jira/agents), which lists "Grok Build (Cursor)", and by the [ACP registry](https://cdn.agentclientprotocol.com/registry/v1/latest/registry.json). Whether your own API keys work for cloud agents could not be confirmed.

#### GitHub Copilot cloud agent

The **Copilot cloud agent**, introduced as the Copilot coding agent in [May 2025](https://github.blog/changelog/2025-05-19-github-copilot-coding-agent-in-public-preview/), works directly where the code is hosted. An issue or a pull-request comment starts a session, and the result is a pull request. Sessions can also start from the IDE, the CLI, the API, Slack, Teams, Jira or Linear, and on a schedule.

* **Execution and isolation.** By default, each session runs in a [GitHub-hosted cloud sandbox](https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/about-cloud-sandboxes), described as "an isolated Linux environment" without naming the technology. GitHub Actions runners are the alternative.
* **Harnesses and models.** Copilot's own agent, plus **Anthropic Claude and OpenAI Codex** as [third-party agents](https://docs.github.com/en/copilot/concepts/agent-capabilities/about-agents/about-third-party-coding-agents), both in public preview.
* **Deployment.** Hosted. Execution can move to the customer's network with self-hosted Actions runners. The agent is not available on GitHub Enterprise Server.
* **Egress and credentials.** This is one of the few platforms with an [egress firewall](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/coding-agent/customize-the-agent-firewall) that is on by default. It does not cover setup steps and most MCP servers, and GitHub warns that "sophisticated attacks may bypass the firewall".
* **Governance and price.** [Audit events](https://docs.github.com/en/copilot/reference/agentic-audit-log-events) mark actions that were performed by an agent and carry a session ID, which helps with the attribution described in [Audit Logs](#audit-logs). Paid plans start at $10 per month ([plans](https://docs.github.com/en/copilot/get-started/plans)). Closed source.

#### Claude Code cloud sessions

Anthropic has offered **Claude Code cloud sessions** since [October 2025](https://claude.com/blog/claude-code-on-the-web). Developers start them from the web, mobile and desktop apps or the CLI. [Scheduled tasks](https://code.claude.com/docs/en/routines), a research preview, add schedules, API calls and GitHub events.

* **Execution and isolation.** Each session gets a [fresh VM](https://code.claude.com/docs/en/cloud-environments.md) with about 4 vCPUs and 16 GB RAM. The hypervisor is not named.
* **Harnesses and models.** Only Claude Code with Claude models.
* **Deployment.** Hosted, or with [self-hosted environments](https://code.claude.com/docs/en/self-hosted-environments.md) (public beta for Team and Enterprise). Claude Code then runs on the customer's machines. Model requests can go through Amazon Bedrock or Google Cloud, but the control plane stays with Anthropic and receives the session content. Isolation and egress control become the customer's task.
* **Egress and credentials.** The default access level allows only package registries, GitHub and cloud SDKs. The GitHub token stays outside the VM: a proxy exchanges a restricted credential for the real one. *Network secrets* are also inserted by a proxy after the request has left the VM, but they do not exist in self-hosted environments. Ordinary environment variables can be read by everyone who uses the environment.
* **Limits and price.** Not available to organisations with [zero data retention](https://code.claude.com/docs/en/claude-code-on-the-web). Included from the $20 per month Pro plan ([pricing](https://claude.com/pricing)). Closed source.

[Claude Managed Agents](https://platform.claude.com/docs/en/managed-agents/overview) (beta) is a separate product: an API on which teams build their own agent platform, not a finished one.

#### OpenAI Codex Cloud

**Codex Cloud** started in [May 2025](https://openai.com/index/introducing-codex/) as a cloud agent that works on many tasks in parallel. The current version starts tasks from the web, desktop and mobile apps, Slack and Teams. An older version, *Codex Cloud (Legacy)*, still provides code review and the GitHub and Linear integrations, and OpenAI [plans to deprecate it](https://learn.chatgpt.com/docs/environments/cloud-environments.md).

* **Execution and isolation.** [One VM per task](https://learn.chatgpt.com/docs/environments/cloud-environments.md) with 4 vCPUs and 16 GiB RAM on the paid plans examined (Pro, Business, Enterprise). Environments contain prepared repositories and tools. The hypervisor is not named.
* **Harnesses and models.** Only Codex with OpenAI models.
* **Deployment.** Hosted only. For agents in the customer's own AWS or Google Cloud account, OpenAI has **[Ona](https://ona.com/docs/ona/runners/overview)** (formerly Gitpod), whose acquisition it [announced in June 2026](https://openai.com/index/openai-to-acquire-ona/). Ona runs one VM per environment and now focuses on Codex.
* **Egress and credentials.** Internet access is either restricted to a package-manager preset plus your own domains, or unrestricted. For *network secrets*, programs see a placeholder, and a proxy inserts the real value for the allowed HTTPS hosts.
* **Governance and price.** Enterprise administrators set policies for the [whole workspace](https://learn.chatgpt.com/docs/enterprise/agent-security.md) and export audit data through a [Compliance API](https://learn.chatgpt.com/docs/enterprise/compliance-api.md). Included in ChatGPT plans. The Codex CLI is open source; the cloud service is not.

#### Devin

**Devin** from Cognition was [presented in March 2024](https://cognition.com/blog/introducing-devin) as an autonomous software engineer and is the oldest product in this list. Sessions start from the web, Slack, Teams, GitHub, Linear, Jira or the API, and from [schedules and events](https://docs.devin.ai/product-guides/automations). A session can start child sessions.

* **Execution and isolation.** The agent loop always runs in Cognition's cloud, and the commands run on a separate machine. Each session has its [own isolated machine](https://docs.devin.ai/enterprise/deployment/overview); the technology is not named.
* **Harnesses and models.** Only Devin's own agent. An option for your own model was not found in the documentation.
* **Deployment.** Hosted, or as a dedicated private cloud that Cognition operates. With [Devin Outposts](https://docs.devin.ai/cloud/outposts/overview), the commands run on the customer's machines, which need only outbound HTTPS. Cognition makes the customer responsible for isolating these machines.
* **Egress and credentials.** [Security Profiles](https://docs.devin.ai/product-guides/security-profiles) restrict the reachable hosts, the MCP servers and the Git permissions. An enterprise can make a minimum profile mandatory. The host list does not apply to MCP servers, which are permitted separately. [Secrets](https://docs.devin.ai/product-guides/secrets) are hidden in the output but available to the session.
* **Price.** Free entry plan, Pro for $20 and Teams for $80 per month ([pricing](https://devin.ai/pricing)). Single sign-on, roles and budgets are available for organisations. Closed source.

#### Factory

**Factory** calls its agents *Droids*; they have been generally available since [May 2025](https://factory.com/news/factory-is-ga). Droids start from Slack, Teams, Linear, Jira, the API and the CLI, and from automations with schedules, events or webhooks.

* **Execution and isolation.** Droids run on persistent hosted machines, in fresh sandboxes created from a snapshot, or on the user's own machine. The isolation technology of the hosted variants is not documented.
* **Harnesses and models.** Only Factory's own agent, with models from several vendors. [Your own keys](https://docs.factory.com/model-independence/byok) work in the CLI and the desktop app, not in the hosted web app.
* **Deployment.** Hosted. [Factory Private](https://docs.factory.com/enterprise/network-and-deployment) places the sandboxes in the customer's private cloud, but it is a private preview, and the control plane stays with Factory by default. [Air-gapped operation](https://docs.factory.com/enterprise/airgapped-deployment) is possible only for the CLI, without the orchestration functions.
* **Egress and credentials.** Droid has its own [operating-system sandbox](https://docs.factory.com/autonomy-and-safety/sandbox), which restricts commands with bubblewrap or Seatbelt and allows network access only to listed domains. It must be enabled in the settings, and an organisation can enable it for everyone. Secrets become [environment variables](https://docs.factory.com/environments/prerequisites) at runtime, so the agent can read them.
* **Price.** Pro costs $20 per month ([pricing](https://factory.com/pricing)); audit logs and single sign-on start with the Business plan. Closed source.

#### Tembo

**[Tembo](https://docs.tembo.io/llms.txt)** is the closest functional counterpart to Warp Oz: a neutral control plane that runs agents from different vendors in parallel. [Automations](https://docs.tembo.io/features/automations.md) react to schedules and to events from GitHub, Linear, Slack, Jira or Sentry.

* **Execution and isolation.** Each session runs in a [dedicated Linux VM](https://docs.tembo.io/features/sandbox/overview.md). The hypervisor is not named.
* **Harnesses and models.** **Claude Code, Codex, Cursor, Amp** and others, with [your own keys](https://docs.tembo.io/features/models.md) for the common model providers or with existing subscriptions.
* **Deployment.** Hosted or, with an Enterprise licence, [self-hosted including the control plane](https://docs.tembo.io/features/self-hosted/kubernetes/overview.md) on Amazon EKS or Google GKE. The sessions then run in VMs on separate hosts, which need nested virtualization.
* **Egress and credentials.** Secrets are passed to every session as [environment variables](https://docs.tembo.io/features/sandbox/environment-variables.md). A domain allow-list for the hosted service was not found.
* **Price.** From $60 per month ([pricing](https://www.tembo.io/pricing)). Closed source.

Research Note: how widely Tembo is used could not be corroborated; the customer numbers in secondary sources contradict each other. The claim of "full air-gap support" appears only on the [product page](https://www.tembo.io/self-hosted), without a technical guide.

#### Linear

**[Linear](https://linear.app/)** is an issue tracker, and most platforms above use it as a trigger source. In 2026, it also became a platform for its own coding agent. *Linear Agent* [started in March 2026](https://linear.app/changelog/2026-03-24-introducing-linear-agent) as an assistant for issues and roadmaps. With [coding sessions](https://linear.app/changelog/2026-06-11-coding-sessions) in June 2026, it began to write code, with Claude Code and Codex as harnesses. The [December 2026 release](https://linear.app/changelog/2026-12-17-orbit-launches) calls this cloud coding agent **Linear Code** and adds **Workbench** (beta), a view in which users start, track and review agent runs. For its own agent, Linear meets the definition at the start of this section. For agents from other vendors, it only dispatches the work and displays the status; see [Vendor-Neutral Toolchains § SDLC suites with agent marketplaces](./vendor-neutral-toolchains.md#sdlc-suites-with-agent-marketplaces).

* **Execution and isolation.** Each session runs in a cloud sandbox that Linear manages. An [environment](https://linear.app/docs/linear-cloud-coding-agent) has one primary repository, runtime versions, a prepare script and a CPU and memory size. Sessions start from Workbench, from an issue delegated to Linear, from a comment or a Slack thread, and from [Automations](https://linear.app/docs/automations), which react to schedules, triage events, GitHub events and inbound webhooks. The isolation technology is not documented.
* **Harnesses and models.** Linear's agent uses Claude Code or Codex. Administrators choose which models are available, including open-weight models ([September 2026](https://linear.app/changelog/2026-09-24-new-controls-for-linear-coding-agent)). With [bring your own key](https://linear.app/changelog/2026-11-12-bring-your-own-key), model requests go to the customer's provider account or to a gateway that offers the OpenAI Responses or Anthropic Messages API. Workbench also lists the sessions of third-party cloud agents, "Codex, Cursor, Devin, or an agent you built" ([Workbench](https://linear.app/workbench)). These agents run in their vendors' clouds, and Workbench shows only what they report. In local mode, Workbench runs Codex or Claude Code on the user's own computer.
* **Deployment.** Hosted only. A region setting can restrict EU workspaces to the EU.
* **Egress and credentials.** Environment secrets are available only while the sandbox is prepared, for example to fetch private dependencies, and not while the agent runs. A value that the agent needs at runtime must be stored as a normal variable, which the agent can read. Secrets are visible to everyone who can run a session in the environment. Previews use the services and credentials configured in the environment, so Linear advises development data and scoped credentials. A general egress policy is not documented. What ships is still decided by the repository: pushing needs write access, and branch protection and required reviews apply.
* **Governance and price.** An administrator enables the agent; then any member with a linked GitHub account can delegate work to it. Spending limits apply per workspace and per user. Model tokens are billed at the provider's rates without markup, plus sandbox runtime ([August 2026](https://linear.app/changelog/2026-08-20-coding-environments)); with your own key, the provider bills the tokens directly. Linear's [audit log](https://linear.app/docs/audit-log) (Enterprise) records access and settings events; it does not describe a record of what agents do in a session. Closed source.

Research Note: the isolation technology of the sandboxes, their egress policy and an audit trail of session actions are not documented. The billing unit for sandbox runtime is inconsistent: the August 2026 changelog names "$0.25 per 20-minute block", while the current documentation bills in 5-minute increments.

#### Other platforms

Four further products are new or in transition. [Amp Orbs](https://ampcode.com/docs/orbs) runs Amp's own agent on hosted machines and offers [self-hosted execution](https://ampcode.com/docs/orbs/self-hosted) even on the free plan. Cosmos, formerly from Augment Code, [was bought by Harness](https://www.harness.io/press-and-news/harness-acquires-augment-code) in October 2026; its self-hosted variant runs tools [directly on the host](https://docs.augmentcode.com/cosmos/environments/daemons.md). [Antigravity Remote Agents](https://antigravity.google/docs/remote-agents/) is Google's successor to **Jules**, which [shuts down](https://jules.google/docs/changelog/) on 31 December 2026. [Kiro Web](https://kiro.dev/docs/web/) is the browser version of AWS's Kiro agent, with one sandbox per task.

#### Comparison

| Platform | Isolation per agent | Agents it runs | On customer infrastructure | Egress allow-list | Secrets kept outside the sandbox | Open source |
|---|---|---|---|---|---|---|
| **Warp Oz** | Docker container (see note above) | Warp, Claude Code, Codex, Pi | Execution only | Optional; some hosts always allowed | Only the model key of Warp's agent | Client only |
| **Coder** | Set by the template, container to VM | Own; others as CLI or sub-agent | Everything, also air-gapped | Set up in the template | Model keys | Core |
| **OpenHands** | None, container or pod | Own, Claude Code, Codex, Gemini CLI; Pi, OpenCode on local backends | Everything | Optional; host names need your own proxy | No | Yes; Enterprise parts commercial |
| **Grok Build** | Firecracker micro-VM | Own | Execution only | Optional; not on self-hosted machines | Yes (HTTP secrets) | No |
| **GitHub Copilot** | Isolated Linux environment | Own; Claude and Codex (preview) | Execution only (Actions runners) | **On by default**, with gaps | Not documented | No |
| **Claude Code cloud** | VM | Claude Code | Execution only (beta) | **On by default** | Yes (GitHub token, network secrets) | No |
| **Codex Cloud** | VM | Codex | No | Available | Yes (network secrets) | CLI only |
| **Devin** | Own machine | Own | Execution only | Optional (Security Profiles) | No | No |
| **Factory** | Not documented | Own | Execution only (private preview) | Optional (Droid's own sandbox) | No | No |
| **Tembo** | VM | Claude Code, Codex, Cursor, Amp and others | Everything | Not found | No | No |
| **Linear** | Not documented | Own agent on Claude Code or Codex; third-party agents only dispatched | No | Not documented | Partly (secrets only during setup) | No |

For the threat model of this chapter, the last columns matter more than the isolation column. A VM per session protects the vendor's host and the other customers, but it does not stop a subverted agent from sending out a secret that it can read. The following rules help with the choice:

* **Code must not leave your network:** Coder or OpenHands, combined with a [local model](./local-models.md#sandbox-platforms-with-a-self-hosted-model). Self-hosted execution alone is not enough, because the session content still reaches the vendor.
* **Several agent products side by side:** Warp Oz, OpenHands or Tembo. JetBrains Air with [Air Governance](./vendor-neutral-toolchains.md#governance-consoles-and-gateways) and the [external agents of GitLab Duo](./vendor-neutral-toolchains.md#sdlc-suites-with-agent-marketplaces) also run agents from several vendors, and Coder does so experimentally through ACP sub-agents. How far these products avoid vendor lock-in is discussed in [Vendor-Neutral Toolchains](./vendor-neutral-toolchains.md).
* **One agent product, little operating effort:** the cloud service of its vendor. Restrict egress before the first unattended run, and store credentials as proxy-inserted secrets where the platform offers them.

Research Note: all statements on isolation, egress and secrets in this section come from the vendors' own documentation (December 2026). No independent verification was found. "Not documented" and "not found" refer to the pages that were read. The selection of platforms is this book's own judgement, and the products change quickly, so check the linked pages before you decide.

### Model gateway or injecting egress proxy?

Independent of the product, the question remains how the agent uses credentials without holding them. Most of the [sandbox tools](#sandbox-tools-eclipse-enclave-and-comparable-tools) solve this with a proxy outside the sandbox. A model gateway such as [LiteLLM](./local-models.md#litellm--langfuse) and an egress proxy that injects credentials both keep real keys away from the agent. They work at different levels, and one does not replace the other:

| | Model gateway (LiteLLM) | Injecting egress proxy |
|---|---|---|
| Credential in the sandbox | A [virtual key](./local-models.md#api-key-hygiene): a real credential, but revocable, and it can be limited to a budget and to certain models | A placeholder, or no value at all |
| Decides based on | Model, token usage, cost; for MCP also server and tool | Destination host |
| Covers | Model calls, to cloud and local models; optionally [MCP tool calls](#when-the-gateway-also-fronts-mcp-servers) | HTTP(S) requests to any approved host: model APIs, SaaS APIs, on-premise services |
| Main purpose | Budgets, routing, fallbacks, cost attribution | Keeping secrets out of the sandbox, restricting destinations |

The egress proxy is therefore not limited to services *other than* the model. The agent's own model key is a typical use case: Docker Sandboxes injects AI-service credentials, and Matchlock's documented example binds `ANTHROPIC_API_KEY` to `api.anthropic.com`. The gateway, in turn, also helps with local models. Inference servers have [no authentication by default](./local-models.md#inference-servers-have-no-authentication-by-default), and the gateway can provide it, as long as clients can reach the inference port only through the gateway.

For model traffic, there are three possible setups:

* **Egress proxy only.** The proxy inserts the provider key directly. This is sufficient for a single developer, but provides no budgets, routing or cost attribution.
* **Gateway only.** The sandbox holds a virtual key. A subverted agent can read and leak it, and anyone who can reach the gateway can then use it until it is revoked or, for model calls, its budget is spent. Set the budget and the permitted models explicitly: a key without a model list [can use all models](https://github.com/BerriAI/litellm/issues/21540), unless its team restricts them. Without separate egress control, the agent can also send data to any other host.
* **Both.** The sandbox holds a placeholder, the egress proxy replaces it with the virtual key, and the gateway calls the model with the provider key. This suits teams that run unattended agents.

```mermaid
flowchart LR
    subgraph SB["Sandbox"]
        AG["Agent<br/>(placeholders only)"]
    end
    AG -->|"all outbound traffic"| PX["Egress proxy<br/>host allow-list<br/>holds virtual key and service tokens"]
    PX -->|"virtual key"| GW["Model gateway (LiteLLM)<br/>budgets, routing<br/>holds provider keys"]
    PX -->|"service token"| SV["Approved services<br/>(Git host, SaaS API, on-premise API)"]
    PX --x|"blocked"| OT["Any other host"]
    GW -->|"provider key"| CM["Cloud model API"]
    GW --> LM["Local inference server<br/>(private interface)"]
```

In the combined setup, set the agent's model base URL to the gateway, and put the gateway on the egress allow-list *instead of* the provider's API host. Otherwise the agent can reach the provider directly, for example with a key it found in the repository, and bypass budgets and logging.

Two limits remain. The proxy can insert a credential only into traffic it can decrypt and rewrite, which in practice means HTTP(S). SSH keys and database passwords need a different mechanism, such as [short-lived credentials](#agent-identity). In addition, a subverted agent can still *use* every injected credential against its approved host.

Research Note: no source was found in the research for this book that documents the combined setup end to end. It is derived from the documented behaviour of the individual tools.

### When the gateway also fronts MCP servers

LiteLLM can also act as an [MCP gateway](https://docs.litellm.ai/docs/mcp). It offers the tools of many MCP servers through one endpoint, controls access to them by key, team and tool, and stores the credentials for the servers behind it. This feature is part of the open-source version. It changes the picture above in three ways:

* **The virtual key authorizes actions, not only model calls.** A leaked key can be used to call tools, for example to change a ticket or read a database. A budget limits this only if you [configure a price](https://docs.litellm.ai/docs/mcp_cost) for the tool calls.
* **Service credentials move into the gateway.** It then holds tokens for systems such as the Git host or the ticket system next to the model provider keys.
* **The gateway opens connections to remote MCP servers itself.** The egress proxy of the sandbox sees only requests to the gateway, not the final destination.

The egress proxy is still necessary. Git, package registries, command-line tools and plain REST calls do not pass through an MCP gateway.

```mermaid
flowchart LR
    subgraph SB["Sandbox"]
        AG["Agent and MCP client<br/>(placeholders only)"]
    end
    AG -->|"all outbound traffic"| PX["Egress proxy of the sandbox<br/>holds virtual keys and service tokens"]
    PX -->|"virtual key"| GW["LiteLLM<br/>models, MCP servers, tool permissions<br/>holds provider keys and MCP credentials"]
    PX -->|"service token"| SV["Git host, registries, REST APIs"]
    PX --x|"blocked"| OT["Any other host"]
    GW --> EP["Egress policy of the gateway"]
    EP -->|"provider key"| CM["Cloud model API"]
    EP -->|"MCP credential"| RM["Remote MCP servers"]
    GW --> OM["Own MCP servers<br/>in separate containers"]
```

#### Which credential stays in the sandbox

With an MCP gateway, real tokens do not automatically stay outside the sandbox. This depends on how the gateway [authenticates to the MCP server](https://docs.litellm.ai/docs/auth_overview):

| Authentication to the MCP server | What the MCP client in the sandbox holds | Real MCP server token in the sandbox? |
|---|---|---|
| Fixed API key or token, or OAuth client credentials | Virtual key | No |
| Per-user credential or OAuth login, stored in LiteLLM beforehand | Virtual key | No |
| OAuth login at LiteLLM's combined `/mcp` endpoint | Session token of the gateway | No |
| Token exchange on behalf of a user ([RFC 8693](https://docs.litellm.ai/docs/mcp_obo_auth)) | Credential for LiteLLM and the user's own identity token | No, but the user's token is |
| OAuth login for a single server, started by the client | Virtual key and the access and refresh token of the MCP server | **Yes** |
| `oauth_delegate` (without its `dcr_bridge` option), `true_passthrough`, or credentials sent in client headers | The token of the MCP server, in most cases plus the virtual key | **Yes** |

As in the setup without MCP, an egress proxy can replace the virtual key with a placeholder. For sandboxed agents, use one of the first two rows. Complete OAuth logins outside the sandbox, in the LiteLLM user interface or through its API, and do not let the agent start them.

#### Remote MCP servers as an exfiltration path

Suppose the sandbox may connect only to the gateway. A subverted agent can still call a permitted tool and pass the contents of a file as an argument. The gateway then sends this data to the remote MCP server, and the egress proxy of the sandbox records only a normal request to the gateway. Tools that load a URL, write a comment or send a message have the same effect. LiteLLM's [deployment guide](https://docs.litellm.ai/docs/mcp_deployment) also points out that remote servers mean "data leaving the perimeter".

The server and tool permissions in the gateway are therefore part of your egress control, and the gateway needs its own outbound allow-list.

#### Recommendations

* **Grant access explicitly.** Give each key only the servers and tools it needs. A granted server exposes [all its tools](https://docs.litellm.ai/docs/mcp_control) unless you restrict them. The setting `allowed_params` checks parameter *names*, not values, so it cannot express "only this repository". Enforce such limits through the scope of the upstream credential.
* **Use separate keys for models and for MCP.** A leaked model key then cannot call tools, and a leaked MCP key cannot spend the model budget.
* **Consider separate gateways.** LiteLLM recommends one gateway for everything, but also documents a setup with [separate LLM and MCP gateways](https://docs.litellm.ai/docs/mcp_deployment), in which a compromised MCP gateway does not expose the model keys.
* **Keep stdio servers disabled.** LiteLLM starts them as child processes, so third-party code runs directly next to all stored credentials. They have been [off by default](https://docs.litellm.ai/blog/october-townhall-updates) since version 1.104.0 (October 2026). Run such servers in their own containers and connect them through HTTP.
* **Pin tool definitions and enable guardrails.** LiteLLM can [freeze tool names, descriptions and input schemas](https://docs.litellm.ai/docs/mcp_control) against rug-pull attacks, and [scan tool descriptions and arguments](https://docs.litellm.ai/docs/mcp_guardrail). Both must be configured.

Other MCP gateways set different priorities. [Docker MCP Gateway](https://docs.docker.com/ai/mcp-catalog-and-toolkit/mcp-gateway/) runs the MCP servers in isolated containers, [Envoy AI Gateway](https://theagentrouter.ai/docs/capabilities/mcp/) supports rules on argument values, and [Aperture](./special-use-cases/agent-identity-with-tailscale.md#aperture-keeping-provider-keys-away-from-agents) identifies agents by their network identity, so they need no key for the gateway.

Research Note: the sources disagree on which MCP servers a key can reach if no permissions are set. LiteLLM's [permission documentation](https://docs.litellm.ai/docs/mcp_control) says every server. The source code of version 1.113.5 and its [end-to-end test](https://github.com/BerriAI/litellm/blob/v1.113.5/tests/e2e/mcp/test_mcp_key_access_e2e.py) say none, except for servers that are explicitly open to all keys. Test this with a new key before you rely on it.

Research Note: the credential table is based on LiteLLM's documentation and source code (version 1.113.5, December 2026), not on tests with a running instance. For the combined `/mcp` login, a single [open issue](https://github.com/BerriAI/litellm/issues/48168) reports that the budget and tool permissions of the user's key do not apply to such sessions. No source was found that documents an MCP gateway together with a sandbox and an injecting egress proxy; the exfiltration path and the combined setup are derived from how the components work.

### The gateway as a target

A gateway protects credentials from the agent, but it also collects them in one place. An attacker who controls the gateway process can read all of them, because the process must be able to decrypt them. LiteLLM shows that this risk is real. In 2026 it was affected in two ways:

* **Exploited vulnerabilities.** CISA lists four LiteLLM vulnerabilities in its [catalogue of known exploited vulnerabilities](https://www.cisa.gov/known-exploited-vulnerabilities-catalog). [CVE-2026-42208](https://github.com/BerriAI/litellm/security/advisories/GHSA-r75f-5x8p-qvmc) allowed SQL injection without a login. Two concern the MCP feature: [CVE-2026-42271](https://github.com/BerriAI/litellm/security/advisories/GHSA-v4p8-mg3p-g94g) allowed command execution with any valid key, and [CVE-2026-59822](https://github.com/BerriAI/litellm/security/advisories/GHSA-7488-6r32-c95q) allowed attackers to bypass MCP authentication. The fourth, [CVE-2026-40217](https://github.com/BerriAI/litellm/security/advisories/GHSA-wxxx-gvqv-xp7p), affected custom guardrail code. All four are fixed since version 1.84.0, but later versions had [further critical vulnerabilities](https://github.com/BerriAI/litellm/security/advisories), so use a current version.
* **Compromised releases.** On 24 March 2026, the PyPI versions [1.82.7 and 1.82.8](https://docs.litellm.ai/blog/security-update-march-2026) contained malware that steals credentials. On 21 October 2026, version [1.107.0](https://docs.litellm.ai/blog/security-incident-oct-21-2026) was malicious on PyPI and as a container image, including the `latest` tag. It had a valid signature, because it came from the real release pipeline, and it [read the stored provider credentials](https://socket.dev/blog/litellm-compromise) from the LiteLLM database.

This is not an argument against gateways: without one, the same keys are spread over many machines. But operate the gateway like a secret store:

* Install security updates quickly, but do not install other new releases on the day they appear. Pin the container image by digest instead of using `latest`.
* Make the gateway reachable only from the networks that need it, and restrict its outbound traffic.
* Give every stored credential the smallest possible scope.
* Set a separate `LITELLM_SALT_KEY`, which encrypts the stored credentials. Without it, LiteLLM [uses the master key](https://docs.litellm.ai/docs/proxy/security_encryption_faq).
* Prepare for a compromise: you need to be able to replace all provider keys, virtual keys and MCP credentials at short notice.

## Agent Identity

An agent that only reads and writes files inside its [workspace sandbox](#workspace-containers) needs no identity of its own. The moment it calls a service — an internal API, a database, a CI system, the Git host, a cloud account — that service has to decide whether to answer, and that decision needs a subject to attach the answer to. Reusing a human developer's credentials, a shared "automation" service account, or a static API key is the path of least resistance, and each option fails a different way:

* **Attribution.** A shared subject makes the audit log unanswerable: you cannot tell which agent — or which human behind which agent — read a customer record or triggered a deploy.
* **Least privilege.** Shared accounts accrete the union of every caller's permissions and never shed them, so every agent on the account inherits the most-privileged caller's reach.
* **Revocation.** You cannot disable one misbehaving agent without breaking every other user of the same credential.
* **Lifecycle.** A person's access is removed when they leave; an agent tied to a long-lived key silently outlives the project it was created for.

The category term for a login that is not a person — service accounts, CI runners, workload identities, bots, and now agents — is a **non-human identity (NHI)**. NHIs already outnumber human identities in most organisations; published vendor estimates range from [about 45 to 1](https://securityboulevard.com/2026/07/the-agent-identity-problem-non-human-identities-outnumber-humans-45-to-1-and-ai-agents-are-making-it-worse/) to [more than 80 to 1](https://www.cyberark.com/press/machine-identities-outnumber-humans-by-more-than-80-to-1-new-report-exposes-the-exponential-threats-of-fragmented-identity-security/), and agents are accelerating the growth.

Research Note: the specific NHI-to-human ratios (45:1, 80:1, and 144:1 appear in different 2026 reports) are vendor-published, use varying definitions of "machine identity", and disagree by more than a factor of three. Treat the direction — NHIs greatly outnumber humans and are growing fast with agents — as well supported and any single figure as illustrative only.

### The agent and its principal are two subjects

When a developer asks an agent to open a pull request, two identities are involved: the **agent** (a stable non-human identity) and the **initiating human** (its principal). Both belong in the request token and in the audit record. The authorization decision should be the **intersection** of what the agent is allowed to do and what that human is allowed to do — never their union. An agent that could act with more authority than the person who invoked it is a privilege-escalation path (the classic *confused deputy*); enterprise agent-identity designs are converging on carrying an explicit delegation or "actor" claim alongside the agent's own identity so the resource server can enforce that intersection.

### Integrating agent identity into an enterprise IAM

Large organisations already run an identity provider (IdP) — Microsoft Entra ID, Okta, Ping, Google Cloud — and the direction across all of them is to make an agent a first-class principal in that existing system rather than a side channel of API keys.

* **Microsoft Entra Agent ID**, announced at Microsoft Build in May 2025 and generally available in 2026, gives each agent a directory object in Entra ID with its own object ID. Per Microsoft's documentation the agent identities [hold no credentials of their own](https://learn.microsoft.com/en-us/entra/agent-id/what-are-agent-identities) and acquire tokens through an "agent identity blueprint"; Conditional Access and ID Protection policies extend to them. Agents built on non-Microsoft platforms are onboarded through [workload identity federation](#identity-provisioning-and-standards).
* **Okta**, **Ping**, and **Google** have each shipped agent-identity features in the same window; Okta's [Cross-App Access](#identity-provisioning-and-standards) is the one with a public specification.

### Integrating agent identity in a small company

A small team usually has no formal NHI governance and no IdP-driven provisioning. The practical identity layer is the tooling already in use:

* **GitHub organisation.** Give each agent its own **GitHub App installation** or a **fine-grained personal access token** scoped to the minimum set of repositories and permissions, with a short expiry — never a shared organisation-wide token. For cloud access from a workflow, use **GitHub Actions OIDC** to exchange the run's identity token for a short-lived cloud credential instead of storing a static key.
* **Google Workspace / SaaS.** Prefer per-integration service accounts and API keys over domain-wide delegation, which grants broad impersonation rights that are hard to scope down later.

The rule is the same at both scales: **one identity per agent, scoped narrowly, expiring soon.**

### Network-layer agent identity

The identities described so far live in application tokens: the receiving service checks a credential that arrives with the request. A second, independent control sits one layer below. If each agent runs on its own network node, the *network* can decide which services that node may reach, before any token is presented. This section describes how VLANs, software-defined networking (SDN) and mesh VPNs implement that control, and which products exist for on-premise and cloud use. [Agent Identity with Tailscale](./special-use-cases/agent-identity-with-tailscale.md) works through one solution in detail.

#### What the network layer can decide

The network layer answers **"which node may reach which service?"**. It normally does not answer "for which human?" or "for which action?". NIST draws the same line for cloud-native applications in [SP 800-207A](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-207A.pdf). Network-tier policies "are insufficient" on their own, but purely identity-based policies are not recommended either. NIST asks for both tiers, with an authenticated service *and* an authenticated end user.

| IAM function | What the network layer contributes | What it cannot provide |
|---|---|---|
| **Identification** | Node name, certificate, tag or label | The human behind the request, or the task |
| **Authentication** | Strong if the node proves possession of a private key; weak if only an IP address or VLAN is checked | Proof that the agent still behaves as intended |
| **Authorization** | Reachable destinations and ports | Permissions such as "may open a pull request but not merge it" |
| **Revocation** | Remove the node, or let its certificate expire | Revocation of application tokens the agent already holds |
| **Audit** | Which node connected where, and when | What happened inside an encrypted session |

The main benefit for agents is that this control still works after a successful [prompt injection](#handling-prompt-injection). A subverted agent with a valid token cannot use it against a system it has no network path to.

The main precondition is **one agent per node**. Five agents in one VM share one network identity, and no network rule can tell them apart.

#### Building blocks

**VLANs and 802.1X.** A VLAN separates a physical network into segments. A hypervisor can assign each VM to a VLAN from outside the guest, so root inside the VM cannot change the assignment, provided the port is not a trunk that carries several VLANs. Membership in a VLAN proves nothing about the sender, however. It is containment, not identity. Adding **IEEE 802.1X** with certificates (EAP-TLS) changes this: a device must authenticate before the switch forwards its traffic, and a RADIUS server (backend server that checks credentials and enforces access rules) can then [assign the VLAN](https://www.rfc-editor.org/rfc/rfc3580) that belongs to that identity. What is authenticated is the agent *host*, not the individual agent. VLANs therefore suit a separation by class, such as "agents with internet access" and "agents with access to internal services".

**SDN and microsegmentation.** Here the platform enforces rules per VM or per pod instead of per subnet. The tools differ in what they treat as an identity:

* Kubernetes [NetworkPolicy](https://kubernetes.io/docs/concepts/services-networking/network-policies/) selects pods by label. [Cilium](https://docs.cilium.io/en/stable/security/network/identity/) derives a security identity from those labels and adds domain-based egress rules. Labels are not cryptographic: whoever may set pod labels can grant network access.
* Service meshes such as [Istio](https://istio.io/latest/docs/concepts/security/) and [Linkerd](https://linkerd.io/2/features/automatic-mtls/) give each workload a short-lived certificate and authenticate every connection with mutual TLS.

Check the defaults before relying on them. The Kubernetes project [agent-sandbox](https://github.com/kubernetes-sigs/agent-sandbox) creates a network policy for each sandbox template that blocks private address ranges, the cloud metadata address and the cluster DNS, but leaves the **public internet open**. That protects the internal network, not against exfiltration.

**Mesh VPNs and identity-based overlays.** Each node holds its own key pair, and a control plane distributes public keys and access rules. Policies refer to tags or groups instead of IP addresses, and traffic between nodes is encrypted. The overlay works across sites, clouds and home networks, which VLANs and cluster policies do not. The products differ mainly in how a machine without a human login joins, and in whether its identity expires.

| | Identity basis | Granularity | Expiry | Encryption | Effort | Best fit |
|---|---|---|---|---|---|---|
| **VLAN** | None, location only | VM port, subnet | None | No | Low | Baseline separation, any size |
| **VLAN + 802.1X** | Device certificate | Host | Certificate, session | Only with MACsec | Medium to high | Companies with managed switches |
| **Kubernetes policy** | Pod label, service account | Pod | With the pod | Optional | Medium | Teams already on Kubernetes |
| **Service mesh** | Workload certificate | Pod, service account | Short, automatic | Mutual TLS | High | Platform teams |
| **Mesh VPN** | Node key or certificate, tag | Node | Depends on the product | Yes | Low to medium | Small teams, several locations |

Research Note: the effort and best-fit ratings in this table are this book's own assessment. They are not taken from a published comparison.

#### Rules for agent workloads

1. **Enforce outside the sandbox.** An agent with a shell can change routes, environment variables and local firewall rules. The [enforcement point](#role-management-and-access-control) belongs on the hypervisor, the node kernel, a gateway or the target. Istio's documentation gives a concrete example: a pod can [bypass its own sidecar](https://istio.io/latest/docs/ops/best-practices/security/), so the sidecar alone does not secure outbound traffic.
2. **Enroll without a stored secret where possible.** A reusable enrollment key is a shared static credential again. [Workload identity federation](#identity-provisioning-and-standards) avoids it, if the product supports it.
3. **Let the identity expire.** Machine nodes are often exempt from expiry by default. Use ephemeral nodes or short-lived certificates.
4. **Require both identities to match.** The connection must come from the expected agent node, *and* the request must carry a token that names the human and the permitted scope. A token stolen from the sandbox is then useless from any other node. [Red Hat](https://next.redhat.com/2026/06/10/wiring-zero-trust-identity-for-ai-agents-spiffe-token-exchange-and-kagenti/) demonstrates the pattern with mutual TLS for the service and a JWT for the user: "a compromised service can't forge the JWT, and a stolen JWT can't bypass mTLS".

```mermaid
flowchart LR
    subgraph N["Node: one agent per sandbox"]
        A["Agent"]
    end
    A -->|"connection + user-bound token"| E{"Network enforcement<br/>(outside the sandbox)<br/>may this node reach<br/>this service?"}
    E -->|"no"| X["Dropped and logged"]
    E -->|"yes"| S{"Target service<br/>is the token valid for<br/>this agent AND this human?"}
    S -->|"no"| R["Rejected"]
    S -->|"yes"| OK["Action executed,<br/>both identities logged"]
```

The last rule also closes the gap that the network layer leaves open. A connection usually represents a machine *or* a user, never an agent acting for a user, so the [second subject](#the-agent-and-its-principal-are-two-subjects) has to travel in the token. Cloudflare states this limit openly for its own product: when a local coding agent reaches an internal service, "Gateway sees your device identity but not the agent's" ([Cloudflare Mesh](https://blog.cloudflare.com/mesh/)). Matching both identities still does not stop an injected agent that misuses its valid identity and valid token from its own node. Narrow scopes and approval gates remain necessary.

#### When the extra layer is worth it

Sandbox platforms such as [OpenSandbox](#sandbox-tools-eclipse-enclave-and-comparable-tools) already provide an egress policy per sandbox and inject credentials from outside. Whether a further network layer adds anything depends on where the agents run:

* **Worth it** if agents run in several environments (a cluster, CI runners, workstations, an on-premise server) and need one policy across all of them, if they must reach private services in another network without exposing those services publicly, or if an internal service must distinguish one agent from another.
* **Mostly redundant** if all sandboxes and the services they call run in one cluster. The platform's egress policy, Kubernetes network policies and service-account tokens already cover that case, and an overlay would be a second policy system to maintain.
* **Not needed** for a single developer whose agents run on one workstation behind an egress proxy.

If you combine a mesh VPN with a sandbox, the placement of the VPN client matters. *Inside* the sandbox, the node key sits within the agent's reach, and the encrypted tunnel hides the real destinations from the egress proxy. The VPN's access rules then become the only egress control for that traffic. *Outside* the sandbox, on the host or a gateway, the key is safe and the egress policy stays effective, but all sandboxes behind one client share one identity. The clean solution is one client per sandbox, running outside it. For the same reason, a sandbox's egress allow-list should not include the relay and control servers of VPN products the agent is not supposed to use.

Research Note: no source was found that documents a mesh VPN bypassing the egress proxy of an agent sandbox, or the combination of OpenSandbox with a mesh VPN. Both follow from how the tools work: overlay relays forward traffic they [cannot decrypt](https://docs.netbird.io/about-netbird/how-netbird-works), and clients can run [without a TUN device](https://tailscale.com/kb/1112/userspace-networking).

#### On-premise solutions

**FOSS.** The network components are mature and permissively licensed or GPL. The overlays and access proxies need a closer look at their licences:

| Category | Solutions | Notes |
|---|---|---|
| **802.1X and firewall** | [FreeRADIUS](https://github.com/FreeRADIUS/freeradius-server), [PacketFence](https://www.packetfence.org/), [OPNsense](https://github.com/opnsense/core) | FreeRADIUS is the RADIUS server; PacketFence is a complete network access control suite; OPNsense routes and filters between VLANs |
| **SDN** | [Open vSwitch](https://www.openvswitch.org/) with [OVN](https://www.ovn.org/en/releases/), [Cilium](https://github.com/cilium/cilium), [Calico](https://github.com/projectcalico/calico) | OVN serves VMs, Cilium and Calico serve Kubernetes. For Proxmox's built-in SDN see [Self-Hosted Sandboxes with Proxmox](./special-use-cases/self-hosted-sandboxes-with-proxmox.md#sdn) |
| **Service mesh** | [Istio](https://github.com/istio/istio), [Linkerd](https://github.com/linkerd/linkerd2) | The Linkerd project itself publishes only edge releases |
| **Overlay, fully open** | [OpenZiti](https://github.com/openziti/ziti), [Nebula](https://github.com/slackhq/nebula), [Headscale](https://github.com/juanfont/headscale) | OpenZiti can enroll nodes with [tokens from an external OIDC issuer](https://netfoundry.io/docs/openziti/active/learn/core-concepts/security/authentication/external-jwt-signers). Nebula signs groups into expiring certificates from your own CA. Headscale is a self-hosted control server for Tailscale clients |
| **Overlay, open core** | [NetBird](https://github.com/netbirdio/netbird) | Server parts are AGPLv3. Self-hosted [traffic event logging](https://docs.netbird.io/about-netbird/self-hosted-vs-cloud) needs a commercial licence, which weakens the audit function. [Agent Network](https://docs.netbird.io/agent-network) (beta) keeps the LLM provider key on the server side |
| **Identity-aware proxy** | [Pomerium](https://github.com/pomerium/pomerium), [Teleport Community](https://github.com/gravitational/teleport) | Pomerium can proxy [MCP servers with policies per tool](https://www.pomerium.com/docs/capabilities/mcp), but service accounts are a paid feature. Teleport's free binaries are [limited](https://goteleport.com/docs/feature-matrix/) to companies with fewer than 100 employees and under 10 million USD revenue |

Two products that are often listed as open source are not, for a company that hosts them itself. The [ZeroTier](https://github.com/zerotier/ZeroTierOne) controller is source-available for non-commercial use only, and [HashiCorp Boundary](https://github.com/hashicorp/boundary) uses the Business Source License.

Research Note: OpenZiti documents enrollment with external tokens as a general mechanism. No official guide for CI jobs or coding agents was found, so test it before planning around it. For Nebula, Headscale and NetBird, no enrollment of machines through OIDC was found in the documentation, which does not prove that it is missing.

**Commercial.** These products can be operated on premise:

* **[Teleport Enterprise](https://goteleport.com/docs/feature-matrix/)** issues short-lived certificates and includes an agent identity that is linked to a human owner. It is realistic for small teams as well as large ones.
* **NetFoundry** is the commercial offering behind OpenZiti, with gateways for [MCP](https://netfoundry.io/docs/mcp-gateway/intro) and [LLM](https://netfoundry.io/docs/llm-gateway/intro) traffic.
* **[VMware vDefend](https://www.vmware.com/docs/vmw-vdefend-ds)** (Broadcom) enforces segmentation in the hypervisor, based on tags and VM attributes. It is an add-on to VMware Cloud Foundation and therefore mainly relevant for companies that already run it.
* **Cisco ISE** assigns network access and security groups based on 802.1X identities. Cisco's agent-specific functions, announced in [March 2026](https://newsroom.cisco.com/c/r/newsroom/en/us/a/y2026/m03/cisco-reimagines-security-for-the-agentic-workforce.html), belong to its cloud services.

Research Note: the evidence for commercial products consists mostly of vendor statements. Illumio, Akamai Guardicore, Zero Networks, Elisity and Tigera also advertise segmentation for AI agents, but it could not be confirmed that their agent features run fully on premise. Broadcom [announced](https://community.broadcom.com/blogs/michelle-plato/2026/09/02/agentic-zero-trust-and-threat-defense-new-vmware-v) its "Agentic Zero Trust" functions in September 2026 as a plan. The description of Cisco ISE rests on search excerpts, because the product pages could not be read.

#### Cloud solutions

In a cloud, the provider already knows each workload's identity. The relevant question is whether its *network* controls can use that identity:

* **Google Cloud** connects the two most completely. [Agent Identity](https://docs.cloud.google.com/iam/docs/agent-identity-overview) gives each agent a SPIFFE-based identity with a certificate that is valid for 24 hours. [VPC Service Controls](https://docs.cloud.google.com/vpc-service-controls/docs/release-notes), which put a perimeter around Google APIs, have accepted agent identities in their rules since June 2026. [Agent Gateway](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/gateways/agent-gateway-overview) blocks every connection that no IAM policy allows.
* **AWS** evaluates IAM policies on the network path. [VPC Lattice auth policies](https://docs.aws.amazon.com/vpc-lattice/latest/ug/auth-policies.html) decide per service which IAM principal may call it, and VPC endpoint policies do the same for AWS services. Security groups, by contrast, express membership only. A separate [IAM identity per agent](https://aws.amazon.com/blogs/security/aws-iam-now-gives-each-ai-agent-and-workload-its-own-identity-preview/) is available as a preview.
* **Microsoft Azure** has a strong agent identity in [Entra Agent ID](#integrating-agent-identity-into-an-enterprise-iam), but the link to network control is limited. [Global Secure Access](https://learn.microsoft.com/en-us/entra/global-secure-access/concept-secure-web-ai-gateway-agents) filters the traffic of Copilot Studio agents with one baseline policy per tenant, not per agent.
* **Cloudflare** is the most relevant provider-neutral service. [Mesh](https://blog.cloudflare.com/mesh/) connects headless nodes, devices and Cloudflare Workers. Distinct identities for nodes and agents are an announced goal without a date.

Research Note: several of these functions are new. AWS's agent identity is a preview, and Agent Gateway is in preview or limited preview for Google Kubernetes Engine, Cloud Run and cross-cloud use. Check the current status before building on them.

### Identity Provisioning and Standards

Issuing an identity per agent only scales if creating, updating, and destroying those identities is automated and standardised. Four mechanisms matter, in rough order of maturity.

**SCIM — provisioning and deprovisioning.** The **System for Cross-domain Identity Management** ([RFC 7643](https://www.rfc-editor.org/rfc/rfc7643) core schema, [RFC 7644](https://www.rfc-editor.org/rfc/rfc7644) protocol, 2015) is the REST API an IdP uses to create and remove accounts in downstream applications automatically as people join, move, and leave. Extending it to agents is active standards work: [`draft-abbey-scim-agent-extension`](https://datatracker.ietf.org/doc/draft-abbey-scim-agent-extension/) ("SCIM Agents and Agentic Applications Extension", first published October 2025) adds an **`Agent`** resource (the non-human workload — its identifier, capabilities, and operational boundaries) and an **`AgenticApplication`** resource (the platform that hosts and orchestrates agents). At IETF 125 (March 2026) the SCIM working group began [consolidating competing proposals](https://datatracker.ietf.org/meeting/125/materials/slides-125-scim-scim-agentic-draft-progress-00) into one.

Research Note: this SCIM agent extension is sometimes described as "the new IETF SCIM standard for agents". That overstates its status. It is an individual Internet-Draft under active consolidation in the working group — carrying the standard disclaimer that it is "not endorsed by the IETF and has no formal standing in the IETF standards process" — not an adopted working-group document and not a published standard. The direction is real and several identity vendors are engaging with it; a conformant, shipped implementation is not yet.

**OAuth for agents — Cross-App Access.** Okta's [Cross-App Access](https://www.okta.com/newsroom/press-releases/okta-introduces-cross-app-access-to-help-secure-ai-agents-in-the/) (announced June 2025), formally the *Identity Assertion Authorization Grant*, is an OAuth extension for the case where an agent in one application needs to call a second application on the user's behalf. The client exchanges a user-identity assertion at the IdP for an intermediate token (an **ID-JAG**), which the target application's authorization server validates before issuing a short-lived, narrowly-scoped access token. The value is that every agent-to-app and app-to-app hop is visible to, and policy-controlled by, the central IdP rather than mediated by opaque stored tokens. It builds on two in-progress IETF drafts for cross-domain identity chaining.

**Workload identity federation.** Exchange a platform-native identity token — a GitHub Actions OIDC token, a Kubernetes service-account token, a cloud instance identity document — for a cloud credential, with no long-lived secret stored anywhere. This is already standard practice for CI and applies directly to agents running in those same environments. Some mesh VPNs accept the same tokens to enroll an agent as a network node (see [Network-layer agent identity](#network-layer-agent-identity)).

**SPIFFE / SPIRE.** The [SPIFFE](https://spiffe.io/docs/latest/spire-about/spire-concepts/) standard and its SPIRE reference implementation (both CNCF-graduated) give every workload a **SPIFFE ID** delivered as a short-lived **SVID** (an X.509 certificate or JWT). Before issuing one, SPIRE performs *node attestation* and *workload attestation* — checking properties such as the Kubernetes namespace, service account, and container image — so identity is bound to *what the workload is and where it runs* rather than to a shared secret. HashiCorp and others argue this is [the right foundation for agent identity](https://www.hashicorp.com/en/blog/spiffe-securing-the-identity-of-agentic-ai-and-non-human-actors) precisely because agents are workloads that call other agents, tools, and model providers and need mutually-authenticated, secret-less identity between them.

**Decentralised identifiers (DIDs).** A research strand proposes [W3C Decentralised Identifiers and Verifiable Credentials](https://arxiv.org/abs/2511.02841) as an identity substrate for **agent-to-agent trust across organisational boundaries**, where no single IdP spans both parties: each agent controls a DID and presents third-party-issued credentials at the start of an interaction.

Research Note: DID/VC-for-agents is genuine, active work (conference papers, draft DID methods, standards-body positioning) but has no production adoption as of late 2026. The "public blockchain / distributed ledger" framing specifically is weak — the serious proposals use DIDs, and the common DID methods (`did:web`, `did:key`) require no ledger at all. For an enterprise setting the honest summary is: SCIM, OAuth, and workload identity federation are where real deployments are; DIDs are a plausible future for cross-organisation agent trust, not current practice.

```mermaid
sequenceDiagram
    participant U as Developer (principal)
    participant A as Agent
    participant IdP as Identity provider
    participant App as Internal service
    U->>A: "open a PR for issue #421"
    A->>IdP: agent identity + user assertion (on-behalf-of)
    IdP->>A: short-lived token<br/>scope = agent grants ∩ user grants
    A->>App: call with scoped token
    App->>App: validate audience, scope, expiry
    App->>A: result (logged with both identities)
```

### Role Management and Access Control

Identity answers *who the agent is*; access control answers *what it may do*. Three models appear in agent deployments:

* **RBAC (role-based).** The agent holds one or more roles. Coarse, but sufficient for "this agent is a CI runner".
* **ABAC / policy-based.** Decisions come from attributes and rules evaluated by a policy engine — [AWS Cedar](https://www.cedarpolicy.com/) or [Open Policy Agent](https://www.openpolicyagent.org/) (Rego) are the common choices — which is what you need when the answer depends on data classification, environment, or time of day.
* **ReBAC (relationship-based).** Decisions come from a graph of relationships (`user → agent`, `agent → repo`, `agent → tool`), the Google Zanzibar model, implemented by [OpenFGA](https://openfga.dev/docs/authorization-concepts). Vendors market this for agents explicitly, to enforce that an agent in a [retrieval](./rags.md) pipeline can reach only the documents authorised for that session.

**Enforcement pattern.** Separate the **Policy Decision Point (PDP)** from the **Policy Enforcement Point (PEP)**. The agent runtime is the PEP: it intercepts every tool call and asks the PDP (Cedar / OPA / OpenFGA) for a yes or no, passing the agent, the action, and the resource. A framework paper on delegation in agentic systems states the core invariant plainly: an agent's effective permissions must be the **intersection** of its own grants and the delegating user's grants, never a superset.

**Scope: project, not company.** Prefer roles scoped to a single repository or project. A company-wide role on an agent is the anti-pattern — a single [prompt-injected](#handling-prompt-injection) agent then has the reach to exfiltrate or damage everything that role can touch.

**Enterprise integration.** Bind the agent's identity to existing authorization infrastructure rather than building a parallel one: Entra roles, **AWS IAM roles** assumed with session policies and permission boundaries (a hard ceiling on what a session can ever do), Kubernetes RBAC bound to a SPIFFE identity, with OPA/Cedar/OpenFGA as the shared PDP.

**Small-company integration: GitHub is the access-control layer.** Repository and team **permission levels** (read / triage / write / maintain / admin), **branch protection** (no direct pushes to `main`, PR required), **`CODEOWNERS`** (forces review by the right people), **environment protection rules** (required reviewers and a wait timer before a deploy job runs), and **fine-grained token / GitHub App permissions** scoped per repository together express a practical least-privilege policy with no new infrastructure: *the agent may write, but every change reaches* `main` *only through a protected-branch PR that a human approves.*

**Just-in-time elevation.** Run the agent on a minimal baseline and have it request a scoped, time-boxed grant when a specific task genuinely needs more, approved by a human or a policy. This keeps the standing permission set small without blocking legitimate work.

**The software-factory case.** A [software factory](./sw-factories.md) running many agents in parallel has a large *aggregate* permission footprint even when each agent is individually well-scoped. The mitigations compound: a distinct identity per agent (never a shared "factory" account), ephemeral per-run credentials, per-task scoping, and **human approval gates on the irreversible or outward-facing actions** — merge, deploy, publish, spend. The [OWASP LLM Prompt Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html) reaches the same list: least privilege, per-agent scoped tokens, and explicit user approval for privileged operations.

```mermaid
flowchart TD
    LLM["Agent (LLM)"] -->|"proposes tool call<br/>+ typed arguments"| PEP["Runtime / PEP"]
    PEP -->|"query: agent, action, resource"| PDP["Policy engine / PDP<br/>(Cedar / OPA / OpenFGA)"]
    PDP -->|"deny"| BLOCK["Reject, return error to agent"]
    PDP -->|"allow"| CRED["Mint per-call scoped<br/>short-lived credential"]
    CRED --> IRR{"Irreversible or<br/>outward-facing?"}
    IRR -->|"yes"| HUMAN["Human approval gate"]
    IRR -->|"no"| EXEC["Execute tool"]
    HUMAN -->|"approved"| EXEC
    EXEC --> LOG[("Audit log<br/>identity · args · decision")]
```

## Handling Prompt Injection

### What it is

**Prompt injection** is untrusted input causing an LLM to follow instructions it was not meant to follow, because the model processes instructions and data in one undifferentiated token stream. The term is Simon Willison's, by analogy with SQL injection. It is distinct from **jailbreaking** — getting a model to violate its own safety training; a coding agent can be perfectly "aligned" and still be prompt-injected.

* **Direct** injection: the attacker is the user, typing the malicious instruction.
* **Indirect** injection: the instruction arrives inside content the agent ingests while working. For a coding agent that surface is wide — a dependency's README or package description, a GitHub issue or PR comment (see [Issue trackers as a trigger surface](#issue-trackers-as-a-trigger-surface)), a docstring or code comment, CI and build logs, a web page the agent browsed, an `AGENTS.md` or rules file in a cloned repository, and the *descriptions* of the MCP tools it loads.

The [OWASP Top 10 for LLM Applications](https://genai.owasp.org/resource/owasp-top-10-for-llm-applications-2025/) ranks this **LLM01**. The local-model angle — no provider-side filter between an injected instruction and `rm -rf` — is in [Local Models § Prompt injection and excessive agency](./local-models.md#prompt-injection-and-excessive-agency).

### Why it cannot simply be prevented

There is no separate control channel. Instructions and data enter the same sequence, [self-attention](./basics.md#key-value-store) relates every token to every other, and the model carries no representation of *provenance* — a token from the system prompt and a token from a fetched web page are the same kind of object. Tagging the untrusted span with a special embedding does not help: the model still has to read the span to act on it, and the words inside it still carry instruction-like meaning. The [KV cache](./basics.md#key-value-store) is a speed optimisation, not a trust boundary. Post-training (RLHF, instruction-hierarchy tuning — [OpenAI, 2024](https://arxiv.org/abs/2404.13208)) makes naive overrides *less* likely, not impossible.

Willison's **lethal trifecta** is the useful framing for agent builders: an agent can be made to steal data when it has all three of (1) access to private data, (2) exposure to untrusted content, and (3) a way to communicate outward. Remove any one leg and the exfiltration path breaks. Coding agents routinely have all three at once — the repository, the browsed dependency, and `git push` or network.

The 2025 consensus, across Willison and the "Design Patterns for Securing LLM Agents against Prompt Injections" paper, is that a general-purpose agent cannot be given a reliable guarantee against prompt injection — so the productive question is which *constrained* agent designs still do useful work. Once an agent has read untrusted input, it must be structurally unable to let that input trigger a consequential action.

Research Note: the widely-repeated "attention is bidirectional" explanation for prompt injection is imprecise for the decoder-only models coding agents use — those apply *causal* (left-to-right) attention. The accurate statement is that each token the model generates attends back over the entire prior context, trusted and untrusted alike, with no field marking which is which.

### The Dual-LLM Pattern and CaMeL

**Dual-LLM** (Simon Willison, [April 2023](https://simonwillison.net/2023/Apr/25/dual-llm-pattern/)) splits the agent in two:

* a **privileged LLM** that sees only trusted input, holds every tool, and runs the loop;
* a **quarantined LLM** that processes untrusted content and has *no* tools;
* a **controller** — ordinary code — that passes data between them by reference. The quarantined model's outputs are stored in variables (`$VAR1`, `$VAR2`); the privileged model sees only the variable names, never the untrusted text or a summary derived from it.

Willison is blunt that this is a constrained, awkward design — complex to build, degraded UX, still vulnerable to social-engineering the human — not a finished answer.

**CaMeL** ("Defeating Prompt Injections by Design", [Google DeepMind and ETH Zürich, 2025](https://arxiv.org/abs/2503.18813)) closes the gap where an *extracted value* from untrusted data still flows into a sensitive call. The privileged LLM emits code in a restricted interpreter; the quarantined LLM only parses untrusted data into typed values; every value carries a **capability** recording its provenance; a policy engine checks each data flow before a side-effecting call runs — `send_email()` proceeds only if the recipient address came from a trusted source. The paper reports it resolves the AgentDojo benchmark while providing *guarantees* against unintended actions and data exfiltration, rather than a probabilistic detection score. The costs: no free-form reasoning over untrusted text in the privileged path, and security policies that must be written and maintained, which drift toward approval fatigue if drawn too broadly.

Both sit in a six-pattern taxonomy (Action-Selector, Plan-Then-Execute, LLM Map-Reduce, Dual LLM, Code-Then-Execute, Context-Minimisation) from the [Design Patterns paper](https://arxiv.org/abs/2506.08837). Full Dual-LLM or CaMeL deployments remain rare in production; the sub-ideas — fix the tool plan before ingesting untrusted content, strip content once a structured query is derived — appear piecemeal in real frameworks.

### Spotlighting and Content Delimiters

When untrusted data must go into a single prompt, **spotlighting** (Microsoft, [arXiv 2403.14720](https://arxiv.org/abs/2403.14720)) tries to keep the model aware of which span is data:

* **Delimiting** — wrap the untrusted text in a randomised marker and instruct the model to treat everything inside as data;
* **Datamarking** — interleave a marker token between every word of the untrusted text, a continuous "this is data" signal;
* **Encoding** — transform the untrusted text (Base64, ROT13) so any embedded instruction is visually broken.

Microsoft's paper reports attack success falling from about 50% to under 3% with datamarking, and to near zero with encoding, at little task-quality cost; Azure runs spotlighting in production behind Prompt Shields.

Research Note: those figures are from 2024 on 2023-era models (GPT-3.5-Turbo, `text-davinci-003`) and the paper does not evaluate frontier models. Encoding is also self-undermining — a model capable enough to read Base64 is capable enough to follow an instruction hidden in it. Delimiting is the weakest form, and adaptive attackers defeat it with delimiter injection, context-switching, or a multi-turn setup. Treat prompt-level segregation as a cheap speed bump that stops opportunistic injections and makes the untrusted span explicit in logs — never as the control you rely on.

### LLM Firewalls

An **LLM firewall** (also "AI gateway" or "semantic firewall") inspects inputs and outputs around the model call — inline and blocking, or alongside and monitoring. The detection layer comes in two forms:

* **Deterministic** — regex and signature matching for known injection strings and obvious obfuscation. Sub-millisecond and exact on known payloads, but evaded by paraphrase, translation, or novel phrasing, and prone to false positives on text that merely quotes an attack ("our docs warn against 'ignore previous instructions'…").
* **Classifier models** — small fine-tuned models (Meta's **Prompt Guard 2**, at 86M and 22M parameters; the ONNX classifier inside Protect AI's **LLM Guard**) that score an input's similarity to known attacks. They catch novel phrasings at millisecond latency, but carry a real false-positive rate and can be *out-computed*: a guard much smaller than the target model is beaten by an encoded payload the larger model still decodes ([Controlled-Release Prompting, 2025](https://arxiv.org/abs/2510.01529)).

Meta's Prompt Guard 2 model card reports about 97.5% recall of jailbreak prompts at a 3.9% false-positive rate for the 86M model. **Prompt Guard 2 is a binary classifier — benign or malicious**; the three-way benign / injection / jailbreak scheme belonged to Prompt Guard 1.

The products span open source and platform features: **NVIDIA NeMo Guardrails** (a programmable rail system — input, dialog, retrieval, execution, output — in the Colang DSL), **Protect AI LLM Guard** (a stack of input/output "scanners"; note the repository is now archived and Protect AI is part of Palo Alto Networks), **Guardrails AI** (schema validation with a validate-and-reask loop), and **Meta LlamaFirewall** — four components: Prompt Guard 2, an experimental chain-of-thought auditor **AlignmentCheck**, the code scanner **CodeShield**, and custom scanners; the paper reports AgentDojo attack success dropping from 17.6% to 1.75% with the components combined. Platform offerings include **Cloudflare Firewall for AI**, **AWS Bedrock Guardrails** (including formal "Automated Reasoning" policy checks, GA August 2025), and **Azure AI Prompt Shields**.

Research Note: independent, cross-tool efficacy numbers are thin and inconsistent — one evaluation put NeMo Guardrails at 0% bypass but a 16.2% false-positive rate, and another found a lightweight classifier flagging a large fraction of *benign* agentic traffic as harmful. Guardrails are defense-in-depth; the [OWASP cheat sheet](https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html) is explicit that they are not a solution, and every serious source treats a single detector gate as insufficient.

### Zero-Trust for AI Agents

The containment layer applies zero-trust principles per *tool call*, not per session: never trust, always verify; least privilege; assume the agent is already compromised. In practice — "the agent proposes, the runtime disposes":

* the LLM only ever *proposes* a tool call; deterministic code decides and executes;
* tools take **strictly typed arguments** (a JSON schema), never a free-form shell or SQL string;
* every call passes a **policy check** ([Role Management and Access Control](#role-management-and-access-control));
* the runtime mints a **per-call, short-lived, scoped credential** instead of handing the agent a standing token;
* egress stays on the workspace allow-list ([Workspace Containers](#workspace-containers));
* **irreversible or outward-facing actions — merge, deploy, publish, send, pay — pass through a human approval gate.**

This is also where **MCP** needs care. The [MCP authorization specification](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization) (current revision: 2026-07-28) makes the server an OAuth 2.1 resource server, requires PKCE, and uses **Resource Indicators ([RFC 8707](https://www.rfc-editor.org/rfc/rfc8707))** to bind a token to one audience so it cannot be replayed elsewhere. An MCP server must not pass the token it received from the client on to another service. The 2026-07-28 revision also deprecates dynamic client registration in favour of Client ID Metadata Documents. The MCP-specific attacks the runtime must assume: **tool poisoning** (a hidden instruction inside a tool's description), **rug-pull** (a tool's definition changes after the user approved it), **confused-deputy** proxy flows, and hidden-text concealment in tool metadata the approval UI does not render. NSA and CISA published MCP-security guidance in 2026.

Research Note: government guidance for agentic AI is still early. CISA and its Five Eyes partners published agentic-AI security guidance in May 2026, and NIST launched an AI-agent standards initiative in February 2026 — but the latter is an initiative announcement, not a finished framework, and both were read here through secondary summaries rather than the primary documents.

### Issue trackers as a trigger surface

Most [orchestration platforms](#orchestration-platforms) start agents from an issue tracker: someone assigns or delegates an issue to the agent, or mentions the agent in a comment. The issue text and its comments then become part of the agent's prompt. Whoever can write that text can attempt an [indirect prompt injection](#what-it-is), and the agent that reads it usually has write access to a repository.

That text often comes from outside the team. Linear is a well-documented example. [Linear Asks](https://linear.app/docs/linear-asks) creates an issue from every incoming email; a restriction on the sender is not documented. Customer requests from support tools and Slack threads also flow into issues, and Linear's coding agent [uses them as context](https://linear.app/changelog/2026-06-11-coding-sessions). Triage rules can [delegate new issues to an agent](https://linear.app/docs/assigning-issues.md) automatically, and Linear's own agent can start working on an issue as soon as it enters triage ([Automations](https://linear.app/docs/automations)). Together, these steps form a path from an external email to an agent with repository write access, and no human has to read the text first. The path contains all three legs of the [lethal trifecta](#why-it-cannot-simply-be-prevented): the repository and workspace data (private data), the email text (untrusted content), and the pull request, comments and connected tools (outward communication).

```mermaid
flowchart LR
    E["External sender<br/>email, support ticket,<br/>Slack thread"] --> I["New issue<br/>in triage"]
    I -->|"triage rule<br/>delegates automatically"| A["Coding agent"]
    R["Private repository,<br/>workspace data"] --> A
    A --> O["Pull request,<br/>comments, MCP tools"]
    O -.->|"possible exfiltration"| E
```

A comparable attack has been demonstrated on GitHub. In [May 2025](https://invariantlabs.ai/blog/mcp-github-vulnerability), Invariant Labs showed that a malicious issue in a public repository could take over an agent that used the official GitHub MCP server; the agent then copied data from a private repository into a public pull request. The authors call this a **toxic agent flow** and classify it as an architectural problem of the agent system, not as a bug in the server. They recommend giving an agent only the repositories it needs, ideally one repository per session.

The controls follow from the trigger path:

* **Decide who may trigger a run.** Linear's Automations have *trusted trigger sources*: whether an issue may start a run depends on its source and on who submitted it, and external sources such as email and Slack must be enabled explicitly. GitHub's [Copilot integration for Linear](https://docs.github.com/en/copilot/how-tos/copilot-integrations/integrate-cloud-agent-with-linear) accepts triggers only from users with write access to the repository, but comments by other users still become context.
* **Know whose identity the run uses.** When a triage rule delegates an issue to Codex, Codex runs "under the account of the issue creator" ([OpenAI](https://learn.chatgpt.com/docs/third-party/linear)). The permissions of the run follow the author of the issue, not the administrator who wrote the rule.
* **Restrict what the agent can read.** Linear's [OAuth scopes](https://linear.app/developers/oauth-2-0-authentication) are coarse; there is nothing narrower than `read`. The main restriction is the set of teams chosen when an administrator installs the agent. The [Linear MCP server](https://linear.app/docs/mcp) can be limited to teams since December 2026, but workspace-level data remains readable.
* **Read frozen input.** Linear's [developer guidelines](https://linear.app/developers/agent-best-practices) warn that comments can be edited and recommend that agents read *agent activities*, which are snapshots of the user input. Otherwise, someone can change the text between the moment a human looks at it and the moment the agent reads it.
* **Keep external intake away from write access.** Issues created from email or customer channels should not be delegated automatically to an agent that can push code. Route them to a human, or to an agent that only reads and comments.

Research Note: Linear publishes no guidance on prompt injection, and no incident involving Linear issues was found. Demonstrations of injections through Linear issues come only from a security vendor's marketing post and from automated audits of agent skills. The default setting of the trusted trigger sources is not documented, nor whether it also applies to triage rules that delegate to third-party agents. Whether guests in a Linear workspace can trigger agents is not stated explicitly; guests can generally take the same actions as members in their teams.

### Agentic SOC: governing agents with agents

Everything above frames governance as a runtime feature — a policy engine deciding per call, a human approving the irreversible step. A parallel, still-forming development pushes into the *outer* loop instead: using autonomous agents to monitor for and respond to the very failures this section describes — a compromised credential, a poisoned MCP tool, an agent that quietly exercised poor judgment under an injected instruction — the way a security-operations team already triages any other class of incident. The industry term for this, used by multiple security vendors, is **Agentic SOC**; [Special Use Cases § Splunk](./special-use-cases/splunk.md#agentic-soc-autonomy-levels-applied-to-security-operations) covers one vendor's version in depth. It is a direct answer to a problem no single agent's own runtime can resolve from the inside: Cisco's own president named the exact ambiguity at Splunk's .conf26 keynote — "It is actually very hard to distinguish between whether there's a breach, or some agent was poisoned because of an external prompt, or the agent just exercised poor judgment."

The autonomy split vendors ship there mirrors, rather than replaces, the zero-trust pattern above: a detection/triage/investigation tier where an agent enriches and explains an alert but a human still decides, and a response tier — gated the same way as [the irreversible-action rule above](#zero-trust-for-ai-agents) — where an agent may execute a *pre-approved* remediation autonomously and must otherwise hand off to a human. The load-bearing point for this chapter is that a governing agent is not exempt from the rest of it: it needs its own scoped [Agent Identity](#agent-identity), is subject to the same [Role Management and Access Control](#role-management-and-access-control), and its own actions belong in the [Audit Logs](#audit-logs) below — enforcement is a job an agent can do, not a reason to relax the guardrails that apply to every other agent in this chapter.

## Audit Logs

An agent audit log is the forensic and compliance record of what an agent was told, what it decided, and what it did. It is distinct from the tracing dashboards a team runs for debugging and cost — a distinction worth stating first, because teams often assume the second covers the first.

### Observability is not an audit log

[Langfuse](./local-models.md#litellm--langfuse), LangSmith, Arize Phoenix and similar tools capture traces for debugging, evaluation, and cost attribution. That data is typically sampled, mutable, short-retention, and often truncates prompt and tool content. A security audit log has the opposite requirements: **complete** (no sampling), **immutable and tamper-evident**, **access-controlled**, **longer-retention**, and it must cover identity, every authorization decision, and every human approval. You need both; a tracing dashboard does not satisfy the audit requirement.

### What to record

* The **full prompt** assembled for each model call: system and developer messages, the user request, and **every tool result, retrieved document, and fetched page that entered context** — this is what lets you reconstruct an [indirect prompt injection](#handling-prompt-injection) after the fact.
* **Every tool call**: name, arguments, result, and whether it was allowed, denied, or human-approved.
* The **model and version**, sampling parameters, and each plan or decision step (with the reasoning trace where the model exposes one).
* **Identity**: the agent principal *and* the on-behalf-of human ([Agent Identity](#agent-identity)), plus the credential and scope used.
* **Policy decisions and approvals**: which policy fired, who approved, when.
* Correlating session / trace / span IDs.

### Tamper-evidence

A compromised agent — or a careless one — can try to edit its own trail. Three complementary controls:

* **Append-only / WORM storage** — write-once media or an object store with a retention lock; stops casual overwriting.
* **Hash-chaining** — each entry stores a sequence number, the hash of the previous entry, and its own hash over a canonical encoding of its fields, so any later modification breaks the chain and is detectable. This catches a privileged insider who bypasses the append-only control.
* **Ship logs off-host** to a separate trust domain in real time, so the record exists somewhere the agent's credentials cannot reach.

### Standards and compliance

* The **OpenTelemetry GenAI semantic conventions** define typed spans for agent invocations, model generations, tool calls, and guardrail checks; prompt and response **content capture is a separate, opt-in mechanism** emitted as structured log events correlated to the span, so it can be filtered or dropped at the collector without touching application code. The conventions still have **Development** status, so attribute names can change. They have moved to a separate repository, [`semantic-conventions-genai`](https://github.com/open-telemetry/semantic-conventions-genai), whose first release, v0.1.0, was published on 21 November 2026.
* **EU AI Act Article 12** requires high-risk AI systems to **automatically** record events over their lifetime, and **Article 19** requires providers to retain those logs — "automatically" meaning the system generates them itself; manual documentation does not satisfy it. Under the Digital Omnibus on AI, the obligations for high-risk systems apply from [**2 December 2027** for Annex III systems and from **2 August 2028** for Annex I systems](https://www.gibsondunn.com/eu-ai-act-omnibus-agreement). **SOC 2** and **ISO/IEC 42001** impose parallel audit-trail expectations.

Research Note: whether a given agentic coding workflow counts as "high-risk" under the EU AI Act is context-dependent and unsettled. Treat Articles 12 and 19 as the shape of a well-run audit log rather than as a confirmed obligation for every deployment. The Digital Omnibus dates are taken from law-firm publications that agree with each other; the text in the Official Journal of the EU was not checked.

### PII in the log

The audit log now contains everything the agent saw — source code, secrets, customer data — so it inherits the sensitivity of its most sensitive entry. It needs the same redaction, encryption, access control (with its own access audit), and retention limits as any store of that data, which is the direct link to the next section.

## Privacy Gateways

A privacy gateway is a proxy between the developer or agent and a cloud model that **detects and removes sensitive data from a request before it leaves the perimeter**, and optionally restores it in the response.

### How it works

Run a detector — a rules-plus-NLP recognizer, a small classifier, or a local model — over the outbound prompt; replace each detected entity (names, credentials, internal hostnames, account numbers) with a placeholder; send the redacted prompt to the frontier model; map placeholders back to real values in the returned text if the flow needs it.

```mermaid
flowchart LR
    A["Agent / developer"] -->|"raw prompt"| G["Privacy gateway"]
    G -->|"detect + mask<br/>(Presidio / classifier / local LLM)"| G
    G -->|"redacted prompt"| C["Cloud model"]
    C -->|"response with placeholders"| G
    G -->|"re-hydrate (if reversible)"| A
    G -.->|"placeholder ↔ value map"| V[("Vault (sensitive)")]
```

### Tools

* **Microsoft Presidio** (open source) — an analyzer (regex + NLP + context recognizers) and an anonymizer (replace / redact / mask / hash / encrypt). Reversible if you keep the entity-to-placeholder map. Integrated as a guardrail in [LiteLLM](./local-models.md#litellm--langfuse), which can mask or block configured entity types on the request path.
* **LLM Guard's `Anonymize` / `Deanonymize` scanners** — Presidio-backed, with a session-keyed store for rehydration.
* **Skyflow LLM Privacy Vault** — deterministic tokenization: sensitive values are swapped for format-preserving tokens with no mathematical relation to the original; the plaintext stays in the vault, and detokenization on the response is gated by the vault's own access control.
* **Secret scanning at the gateway** — `gitleaks` / `trufflehog`-style regex and entropy checks for API keys and private keys on the outbound prompt, to block or redact before egress. The gateway is a natural enforcement point because every call passes through it.
* Commercial gateways in this space include Private AI, Nightfall, Protecto, and the DLP features of Cloudflare's AI Gateway.


### Trade-offs

* **Reversible tokenization vs irreversible masking.** Reversible preserves utility and lets you rehydrate answers, but the map or vault becomes a high-value target and another system to secure and audit. Irreversible masking is safer but breaks any task that needs the real value.
* **Broken context.** Redacting names, hostnames, or code identifiers degrades the model's reasoning — coreference breaks, and code that references a redacted symbol stops making sense. Over-redaction kills utility; under-redaction leaks.
* **Latency.** An extra detection pass on every request, plus a second pass on the output.
* **The detector is imperfect.** Named-entity recall is below 100% — it misses novel formats, obfuscated secrets, and domain-specific identifiers, and a local-LLM sanitiser can itself be prompt-injected. For code, "source identifiers" such as internal hostnames and proprietary package or algorithm names are not standard PII entities and need custom recognizers.

### The contractual complement: Zero Data Retention

A technical gateway pairs with a contractual control. Under a **[Zero Data Retention](./local-models.md#open-router)** agreement the provider does not persist prompts or responses after the request completes and does not train on them. Both OpenAI and Anthropic offer ZDR, but only under a negotiated enterprise agreement — not on standard pay-as-you-go plans — and providers may still retain safety-classifier outputs. For many enterprises ZDR is the more load-bearing control, because it also covers the data the gateway fails to catch.

Research Note: August 2026 reporting framed OpenAI's zero-retention system against a headline that "Anthropic requires data logs". That concerned a specific safety-logging context and does not contradict Anthropic's standing ZDR offering — it should not be read as "Anthropic has no ZDR".

### Connection to audit logs

The gateway is the natural place to also emit the **redacted** copy of the audit record, and its placeholder-to-value map is itself sensitive: it belongs in the same tamper-evident, access-controlled, retention-limited store as the [audit log](#audit-logs), with its own access audit.
