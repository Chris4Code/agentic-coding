# Raw research: coding-agent sandbox tools (Eclipse Enclave and comparable FOSS / commercial tools)

Research pass run live in a Claude Code session on 2026-12-13 (web search + direct fetches of primary
pages). This file keeps the complete per-tool findings as gathered; see the matching `summary-*.md`
for a navigation index. Sourcing per fact is given inline as the URL it came from.

Fetch caveats recorded during the run:

* `docs.docker.com/ai/sandboxes/security/workspace/` returned the same text as the "Isolation layers"
  page; its content is folded into the Docker Sandboxes section.
* `github.com/anthropic-experimental/sandbox-runtime` (now served as `anthropics/sandbox-runtime`)
  was read verbatim only for its first ~40k of ~184k characters; facts marked **[summary]** come from
  a model-extracted summary of the remainder, not verbatim text, and the last ~44k characters were
  not read.
* Matchlock was researched only through a VirtusLab blog post (2026-02-11), not its own repository
  (`github.com/jingkaihe/matchlock`, not fetched).
* `github.com/alibaba/OpenSandbox` serves the content of `opensandbox-group/OpenSandbox`.

---

## 1. Eclipse Enclave

Sources read:
- Homepage: https://enclave.eclipse.dev/
- EclipseSource blog (2026-09-08): https://eclipsesource.com/blogs/2026/09/08/eclipse-enclave-sandbox-for-ai-coding-agents/
- Eclipse Foundation 1.0 press release (2026-11-19): https://newsroom.eclipse.org/news/announcements/eclipse-foundation-launches-eclipse-enclave-10-bringing-security-and-choice
- InfoWorld (2026-11-19): https://www.infoworld.com/article/4251051/ai-coding-agents-need-a-safe-place-to-work-eclipse-is-building-the-sandbox-to-give-it-to-them.html
- Docs intro: https://enclave.eclipse.dev/docs/
- Security README: https://github.com/eclipse-enclave/enclave/tree/main/docs/security
- Also surfaced, not fetched: TheiaCon 2026 talk post https://eclipsesource.com/blogs/2026/12/01/theiacon-2026-eclipse-enclave-talk/ ; DEV Community https://dev.to/paullovelace/eclipse-enclave-10-puts-your-ai-coding-agent-in-a-sandbox-4aah ; Eclipse project page https://projects.eclipse.org/projects/ecd.enclave

The security README is the most technical source and is treated as the reference where sources conflict.

### What it is
- Open-source sandbox for AI coding agents. Homepage: "Each one runs in its own isolated container, with your files and network access under your control."
- Origin: built by EclipseSource in late 2025 as an internal tool called "YOLOArena" (blog). Press release: "originated at EclipseSource, an Eclipse Foundation member organisation."

### Origin and dates
- Contributed to the Eclipse Foundation in July 2026 (InfoWorld).
- Open-source availability announced 2026-09-08 (blog): "a few weeks old", but "The code has been in daily use for months."
- 1.0 announced 2026-11-19 (press release; InfoWorld same day).

### Architecture and container runtime
- Backends (security README): Rootful Docker "Default"; Rootless Podman "Supported with `--backend podman`"; Rootless Docker "Not supported"; QEMU "Experimental, no restricted egress."
- Blog: "Docker is the default containerization backend, but there is an experimental QEMU microVM backend in the repository."
- Docs: each session "runs in a container with its own filesystem, process tree, and network stack."
- README: "it is not a hardened container-escape boundary." Blog: it "narrows an agent's access to your machine rather than acting as a runtime escape boundary."
- Each Docker/Podman session has its own bridge network (Docker "Always isolated"; Podman with netavark "isolate=strict").
- The gateway runs privileged (`NET_ADMIN`, `NET_RAW`) and "shares the tool's network namespace, so a gateway vulnerability can weaken policy."

### Network gateway and egress allow-list
- README: "a gateway sidecar (dnsmasq, iptables and ipset, an HTTP/TLS proxy) that enforces the domain allowlist by DNS and Host/SNI."
- Homepage: "Agents reach only the domains on your allowlist; everything else is blocked and logged."
- Example (blog): `enclave network add-domain eclipsesource.com --global`.
- README limits: "An allowed IP is reachable on any port; ports other than 80 and 443 skip the proxy and the log." "The allowlist is destination policy, not content policy."
- Blog: the allowlist "decides which hosts an agent can reach, not what those hosts send back."
- Unrestricted mode: gateway "only observes" and "enforces nothing". `--disable-gateway` runs without one.

### Placeholder secrets
- Blog: "Secrets can be declared explicitly so that they show up inside the container only as placeholders, and the gateway swaps in the real credential on the way out."
- README: "Credentials with an HTTP release rule appear as placeholders; the gateway releases the real value only in the configured header to matching HTTPS hosts."
- Docs intro: injected "only into requests to matching allowlisted hosts."
- Not covered: "Credential files and secrets without a release rule can hold real values in the config or auth store." Docs intro: other credentials are "exposed inside the container as mounted files or environment variables."
- README: "A configured SSH key is available to every session of every project and tool."
- Host environment variables pass only when an extension declares them or `--pass-env` selects them.
- Host-side storage location of real values: in docs/auth.md, not fetched.

### Filesystem and mount model
- Blog: agent "sees the directory you started from, mounted at the same absolute path as on the host"; "One level up does not exist as far as the agent is concerned." Host home config and environment trimmed.
- README: project is "a writable host bind mount by default, so agent changes are real host changes." `--project-mount readonly` makes it read-only.
- `--add-readonly-dir <path>`, `--pass-env <KEYS>`, `--host-config passthrough` (blog).
- Refused mounts (README): home and its parents, hidden home entries, per-user application data, Enclave's roots, the SSH agent socket; override only via `--allow-sensitive-mounts`, "never config."
- "Enclave refuses to run as root" unless `--allow-root`.
- Git: "an agent can still install hooks or redirect Git to an unprotected config, affecting later Git commands on the host." `--worktree-metadata readonly|none` exists.
- Per-project config lives outside the worktree, so neither the repo nor a session can write it.
- Image inbox: read-only per-project inbox for explicitly imported host images (PNG/JPEG; EXIF not stripped).

### Git push and outward actions
- Homepage governance list includes "Monitor git pull and push operations" — stated as a goal, not a shipped feature.
- README: "SSH on port 22 bypasses the proxy, so pushes never appear in `network.log`."
- HTTPS pushes through the gateway not described in pages read (docs/git.md not fetched).
- Parallel agents are meant to use git worktrees ("plain git with no extra setup," homepage).

### Supported agents (sources differ)
- Homepage: Claude Code, Codex CLI, OpenCode, "Theia AI, Pi, and more."
- Docs intro: "Claude Code, Codex, Copilot, OpenCode, Pi, Theia, and other AI coding agents."
- Blog: "Claude Code, Codex CLI, OpenCode, Theia AI, Pi, and Mistral Vibe out of the box, each running in YOLO mode."
- InfoWorld: "Claude Code, Codex, OpenCode, GitHub Copilot CLI, Pi, and Eclipse Theia"; Antigravity and Playwright MCP in a separate enclave-extensions repo.
- Press release: "Claude Code, Codex, OpenCode, and other coding agents."

### Platform support
- Homepage: "Linux, macOS & Windows via WSL2." Blog: "It runs on Linux and macOS natively, and on Windows through WSL2."
- InfoWorld: binaries for Linux and macOS (incl. arm64), deb and rpm packages, Windows launcher via WSL2; self-updates on "a stable and a rolling channel."
- Blog: "It needs a rootful Docker daemon with buildx; rootless Docker is not supported yet."
- Conflict: InfoWorld says "Rootless session operation on Podman and Docker"; README says rootless Docker not supported. README followed.

### License
- MIT (homepage, blog, press release, docs).

### Audit and logging
- Homepage: "Connection and request audit logging." Docs: "The gateway logs every connection it proxies and every lookup it blocks."
- README limits: "The network log records decisions, not all traffic." In coarse mode, "successful DNS lookups are not logged." "A missing event proves nothing." In unrestricted mode, "only TCP 80 and 443 are logged at all."
- `--network-log=full` stores "request and response headers, bodies, and WebSocket messages on the host," with known released secret values replaced by placeholders.
- Homepage governance goals (stated as goals): "Log every outbound network request," "Keep a complete audit trail of agent activity"; EU CRA and AI Act alignment as something the project "can grow toward."

### MCP handling
- Homepage: sessions persist "including custom skills and MCP servers."
- Homepage goal: "Govern the skills, MCP servers, and plugins available per session." Blog: "a natural next step."
- No documented per-session MCP allow-list or gateway control found.

### Session commands
- `enclave`, `enclave --tool codex`, `enclave continue`, `enclave ps`, `enclave --background --name <name>`, `enclave attach <name>`, `enclave devcontainer generate` (homepage, blog).
- HomeShell graphical companion is a preview: "there is no stable release yet" (docs intro).

### Stated limitations (collected)
- Not "a hardened container-escape boundary"; allow-list is destination policy only; log has gaps; secrets without a release rule hold real values; SSH pushes bypass proxy and log; QEMU backend experimental and unrestricted; rootless Docker unsupported.
- InfoWorld quotes Eclipse Foundation's Mashologu: "We're not suggesting that Enclave makes autonomous agents completely safe."

---

## 2. Docker Sandboxes (`sbx`)

Sources: https://docs.docker.com/ai/sandboxes/security/isolation/ ; https://www.docker.com/products/docker-sandboxes/ ; https://docs.docker.com/ai/sandboxes/security/workspace/ (same text as isolation page). Search also surfaced: https://www.docker.com/blog/untrusted-autonomous-workload-ai-sandboxes (Docker Captain post) and https://guidebook.devops.uis.cam.ac.uk/explanations/development/docker-sandboxes-for-agentic-ai/ (University of Cambridge DevOps guidebook) — these two were seen only as search-result snippets.

- What: Docker's CLI `sbx` running each agent in a microVM. Product page: "Run Claude Code, Codex, and many other agents at full speed in MicroVM environments. Local or cloud. One CLI."
- License: none stated on Docker pages read. Warski (2026-06-03): "closed-source, requires Docker login."
- Isolation: "Every sandbox runs inside a lightweight microVM with its own Linux kernel." Each sandbox has its own private Docker Engine (agent can build/run containers without touching the host daemon). Product page: "A VMM we built ourselves." Docs list five layers: hypervisor, network, Docker Engine, workspace, credential proxy.
- Network egress: "All outbound TCP traffic passes through a proxy on your host that enforces network policy." "TCP connections are allowed only when a policy rule matches the destination." UDP off by default (experimental opt-in), ICMP blocked, internal DNS resolver. Search snippets: default policy chosen at first login (Captain post: "Open" allows all but private/metadata ranges); Cambridge guide recommends a "Balanced" profile and `sbx policy log` / `sbx policy allow`.
- Credentials: host proxy injects auth headers; "Credential values are never stored inside the VM." Only the forward proxy injects credentials for AI services. SSH agent forwarding on by default (any process in the sandbox can ask the forwarded agent to sign). MCP server credentials in the "sbx secret store". Mechanism is header injection, not placeholder substitution. Captain post snippet: proxy terminates TLS and re-encrypts with its own CA.
- Filesystem: Mountless; Direct mount ("the agent has read-write access to your working tree"); Clone mode (`--clone`: repo read-only at /run/sandbox/source, agent works on a private clone — still reads untracked/gitignored files incl. `.env`). Symlinks outside workspace not followed; hard links to outside files can be modified through the workspace path.
- Agents (product FAQ): Claude Code, Codex, Gemini, Kiro, Cursor, GitHub Copilot, Warp, NanoClaw "and more".
- Platforms: macOS, Windows, Linux; standalone CLI ("No. sbx installs as its own CLI."); product page shows sbx v0.53.0.
- Maturity: not stated as preview/GA on pages read; "New" label and a Preview Program page. A search snippet notes one Docker page labels the feature EXPERIMENTAL; the Cambridge guide calls its use a provisional trial.
- Pricing: "Start locally on Docker Sandboxes for free. Cloud compute is metered by the second. Bring your own key for model inference." Cloud from Micro (1 vCPU / 2 GB) $0.07/h to XL (16 vCPU / 32 GB) $1.12/h. Search snippet: paid "Docker AI Governance" tier adds centrally managed network, filesystem and MCP policies across an organisation's local sandboxes.
- Stated limitations: direct mount gives "broad write access" incl. Git hooks and CI config — review after each session; sandbox environment files can declare host-side commands (sbx asks for approval); local stdio MCP servers run on the host, outside the VM; FAQ: agents run with `--dangerously-skip-permissions` as the default; cloud behaviour documented separately.

---

## 3. Anthropic sandbox-runtime (`srt`)

Source: https://github.com/anthropic-experimental/sandbox-runtime (served as anthropics/sandbox-runtime). Search also surfaced the npm package `@anthropic-ai/sandbox-runtime` and a MarkTechPost article (2026-10-24) https://www.marktechpost.com/2026/10/24/anthropic-sandbox-runtime-ai-agent-sandbox/ (snippet only).

- What: "A lightweight sandboxing tool for enforcing filesystem and network restrictions on arbitrary processes at the OS level, without requiring a container." `npm install -g @anthropic-ai/sandbox-runtime`; `srt` CLI wraps a command; TS/JS library with `SandboxManager`. The sandbox behind Claude Code's Bash tool; page: "developed for Claude Code." Can also wrap other agents, MCP servers and CLI tools (search snippets).
- License: Apache-2.0; ~7.5k stars.
- Isolation: OS-level. macOS: sandbox-exec with Seatbelt profiles. Linux: bubblewrap; the sandboxed process's network namespace is removed entirely. Linux deps: bubblewrap, socat, ripgrep. Windows: alpha — dedicated `srt-sandbox` local user, WFP egress filter, write-restricted token [summary].
- Network: "By default, all network access is denied." HTTP + SOCKS5 proxy on the host; on Linux reached via bind-mounted Unix sockets. Domain allow/deny lists with wildcards and optional :port. Proxy blocks loopback, link-local, metadata addresses [summary]. Experimental TLS termination (`network.tlsTerminate`) enables request filtering (`network.filterRequest`) [summary].
- Credentials [summary]: `credentials` block with `envVars` and `files`; `mode: "deny"` withholds the value; `mode: "mask"` places a sentinel inside the sandbox and the proxy substitutes the real value on egress to `injectHosts` (default: allowedDomains). Masking requires `network.tlsTerminate` unless `allowPlaintextInject`. File masking Linux-only.
- Filesystem: "By default, read access is allowed everywhere." "By default, write access is denied everywhere." Lists in `~/.srt-settings.json`.
- Maturity: "Beta Research Preview"; "APIs and configuration formats may evolve." Verbatim: "As of v0.0.76." Windows alpha; TLS termination experimental [summary]. Search results disagree on latest version (0.0.49 in one listing vs. v0.0.81 in another article).
- Limitations [summary]: Unix sockets blocked by default; if seccomp is unavailable on Linux, "sockets are unrestricted and a warning is shown"; `allowAppleEvents`: "the sandbox no longer provides code-execution isolation"; some Windows TLS clients fail inside the sandbox.

---

## 4. VirtusLab Sandcat

Sources: https://github.com/virtuslab/sandcat ; marketing page https://virtuslab.github.io/visdom-security/ (search snippet); Warski comparison (section 7).

- What: "A Docker & dev container setup for securely running AI agents in `--dangerous` mode." Supports Claude Code, Cursor CLI, Codex CLI, GitHub Copilot CLI.
- License: Apache-2.0, "Copyright (C) 2026 VirtusLab"; ~206 stars. Part of VirtusLab's Visdom platform.
- Isolation: Docker containers (no VM).
- Network: "All container traffic is routed through a transparent mitmproxy via WireGuard." Allow/deny list engine for HTTP/S and DNS; raw TCP/UDP otherwise dropped. Marketing page: tools need no individual proxy configuration.
- Credentials: "A secret substitution system injects credentials at the proxy level so the container never sees real values." Marketing page: agent sees a placeholder; proxy substitutes the real secret only for approved hosts; a placeholder sent to a non-allowed host is rejected (diagram shows 403). Optional 1Password integration; proxy TUI.
- Setup: `sandcat init`, `sandcat run`; requires docker with compose and yq.
- Limitations (Warski): no Docker inside the sandbox (docker-in-docker would need NET_ADMIN); Java/Node CA trust needs special setup (JAVA_TOOL_OPTIONS etc.).
- Attribution discrepancy: the Matchlock blog's PS links Sandcat to github.com/softwaremill/sandcat and calls it a SoftwareMill project; the repo read (VirtusLab/sandcat) is copyrighted VirtusLab, and Warski links VirtusLab/sandcat. (SoftwareMill and VirtusLab are related companies — not verified in this pass.)

---

## 5. Matchlock

Source: https://virtuslab.com/blog/ai/matchlock-your-agents-bulletproof-cage/ (VirtusLab blog, 2026-02-11 — a third-party write-up, not the project's own repo).

- What: "a CLI tool for running AI agents in ephemeral microVMs with network allowlisting and secret injection via MITM proxy." Creator: Jingkai He. Go; MIT (per blog).
- Isolation: Firecracker micro-VMs on Linux; Apple Virtualization.framework on macOS; in-guest agent drops capabilities and installs a seccomp-BPF filter.
- Network: deny by default; `--allow-host`. Linux: nftables DNAT of 80/443 to a transparent proxy. macOS: gVisor-based user-space TCP/IP stack at L4.
- Credentials: `--secret ANTHROPIC_API_KEY@api.anthropic.com`; inside the VM the variable holds a placeholder like `SANDBOX_SECRET_a1b2c3d4`; host MITM proxy swaps in the real key only for that host — "The real API key never enters the VM."
- Filesystem: workspace via FUSE over vsock; copy-on-write per-sandbox filesystem discarded on exit; README lists filesystem controls as WIP.
- Agents: runs any OCI image; examples with Claude Code and Codex.
- Platforms: Linux, macOS; `brew tap jingkaihe/essentials && brew install matchlock`; Python and Go SDKs.
- Maturity: "v0.1.6, 132 commits, 2 contributors as of this writing" (Feb 2026).
- Limitations: creator on HN: "the unsafe tool call/HTTP request problem probably needs to be solved at a different layer" — sandboxing does not stop injection that uses allow-listed APIs; blog asks for MCP support, audit logging and benchmarks (none described as existing).

---

## 6. agent-sandbox / `agentbox` (Matt Olson)

Source: https://github.com/mattolson/agent-sandbox

- What: "Secure local dev environment for collaboration with AI coding agents." CLI `agentbox`. README: "This project is still in early-stage development. You may experience breaking changes between releases."
- License: MIT; ~217 stars.
- Isolation: Docker containers; target "Colima + Docker Engine on Apple Silicon. Should work with any Docker-compatible runtime."
- Network: mitmproxy sidecar (`enforcer.py`) checks CONNECT tunnels and decrypted requests against policy (scheme, method, path, query rules; non-match → 403) + iptables (`init-firewall.sh`) blocking all direct outbound except the Docker bridge. Public package registries such as PyPI "intentionally not allowed by default."
- Credentials: "Secret injection conducted in the proxy, so the agent container never sees secrets such as API keys." Host secrets in `~/.config/agent-sandbox/secrets`, mounted read-only into the proxy only; policy can inject an HTTP header from a host secret file; git auth via a `client_shim` of kind `git-askpass`.
- Filesystem: "Minimal mounts: only the repo workspace + project-scoped agent state."
- Agents: Claude Code, Codex, Hermes full CLI support; Gemini, OpenCode, Pi, Factory, Copilot "Preview"; VS Code and JetBrains devcontainer support (varies per agent).
- Version: install example pins v0.17.1.
- Limitations: "Local dev is inherently best-effort sandboxing."; proxy does not inspect request bodies or response content; devcontainer mode opens an IDE management channel separate from the network policy; git tokens stored in the container grant access to every repo the token covers.
- A similar project, https://github.com/gbrindisi/agentbox (configures an iptables default-deny OUTPUT policy as root, then drops to an unprivileged user so the agent cannot alter the rules), surfaced in search only; not fetched.

---

## 7. OpenSandbox

Source: https://github.com/alibaba/OpenSandbox (content of opensandbox-group/OpenSandbox).

- What: "Secure, Fast, and Extensible Sandbox runtime for AI agents." Server + SDK platform; an Agentic AI Foundation (AAIF) project; originated in Alibaba's GitHub organisation.
- License: Apache-2.0; ~18.4k stars.
- Isolation: multi-tier — standard containers, or VM-isolated runtimes (Kata, confidential PeerPods); a "Fast Sandbox" runtime uses Firecracker with OverlayBD on Kubernetes.
- Network: "enforce per-sandbox outbound policies or upstream proxy forwarding" (details in docs not read).
- Credentials: Credential Vault — "Let agents call external services through outbound TLS credential injection without exposing real credentials to sandbox workloads."
- Agents: example guides for Claude Code, Gemini CLI, Codex CLI, LangGraph, DeerFlow.
- Platforms: Docker locally, Kubernetes for deployment; Python 3.10+ server; SDKs in Python, Java/Kotlin, TypeScript, C#, Go.
- Maturity: `opensandbox-server@1.3.0`, `opensandbox-mcp==1.3.0`; OpenSSF Best Practices badge; README: "current umbrella releases have a tracked signing and provenance gap." 65.3 ms P50 create benchmark is self-reported.

---

## 8. Comparison: Docker Sandboxes vs. Sandcat (Adam Warski, 2026-06-03)

Source: https://warski.org/blog/docker-sandboxes-sbx-vs-sandcat/

- Isolation: sbx microVM ("an extra layer of security") vs. Sandcat Docker container.
- Both use a MITM proxy to substitute API keys / GitHub tokens ("both offer secret substitution (as in: Anthropic, OpenAI API keys, GitHub tokens). Like in Sandcat, there's a MITM proxy which does the substitution."); both need a custom CA in the sandbox; CA-trust problems (Java, Node ignoring the system store) affect both.
- Both filter network traffic, configured differently.
- IDE: Sandcat is primarily a devcontainer (native IDE integration); sbx runs from a terminal, IDE use needs a code-server kit.
- Docker-in-sandbox: sbx yes, Sandcat no.
- License: sbx "closed-source, requires Docker login"; Sandcat "fully OSS & malleable."
- Shared: mounting host directories and "running coding agents 'dangerously'."
- Conclusion: sbx for stronger isolation and Docker-in-sandbox; Sandcat for devcontainer and open-source use.

---

## Sources (deduplicated)

1. https://enclave.eclipse.dev/
2. https://enclave.eclipse.dev/docs/
3. https://github.com/eclipse-enclave/enclave/tree/main/docs/security
4. https://eclipsesource.com/blogs/2026/09/08/eclipse-enclave-sandbox-for-ai-coding-agents/
5. https://newsroom.eclipse.org/news/announcements/eclipse-foundation-launches-eclipse-enclave-10-bringing-security-and-choice
6. https://www.infoworld.com/article/4251051/ai-coding-agents-need-a-safe-place-to-work-eclipse-is-building-the-sandbox-to-give-it-to-them.html
7. https://docs.docker.com/ai/sandboxes/security/isolation/
8. https://www.docker.com/products/docker-sandboxes/
9. https://github.com/anthropic-experimental/sandbox-runtime
10. https://github.com/virtuslab/sandcat
11. https://virtuslab.github.io/visdom-security/ (search snippet only)
12. https://virtuslab.com/blog/ai/matchlock-your-agents-bulletproof-cage/
13. https://github.com/mattolson/agent-sandbox
14. https://github.com/alibaba/OpenSandbox
15. https://warski.org/blog/docker-sandboxes-sbx-vs-sandcat/
16. https://www.docker.com/blog/untrusted-autonomous-workload-ai-sandboxes (search snippet only)
17. https://guidebook.devops.uis.cam.ac.uk/explanations/development/docker-sandboxes-for-agentic-ai/ (search snippet only)
18. https://www.marktechpost.com/2026/10/24/anthropic-sandbox-runtime-ai-agent-sandbox/ (search snippet only)
