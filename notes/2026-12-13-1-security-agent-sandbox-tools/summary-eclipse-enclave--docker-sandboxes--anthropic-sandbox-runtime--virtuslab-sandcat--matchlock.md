# Summary: coding-agent sandbox tools (Eclipse Enclave and comparable tools)

Navigation aid for `raw-eclipse-enclave--docker-sandboxes--anthropic-sandbox-runtime--virtuslab-sandcat--matchlock.md`
in this folder. Not a substitute: take exact figures, quotes and citations from the raw file.

Legend: 🟢 primary source (project's own docs/repo) · 🟡 corroborated secondary · 🟠 single source / unverified

## Per tool

* **Eclipse Enclave** 🟢 — MIT, Eclipse Foundation (from EclipseSource's internal "YOLOArena"; contributed July 2026, OSS Sept 2026, 1.0 on 2026-11-19). Per-session container (rootful Docker default, rootless Podman, experimental unrestricted QEMU micro-VM). Gateway sidecar (dnsmasq + iptables/ipset + HTTP/TLS proxy) enforces a domain allow-list by DNS and Host/SNI and logs decisions. Placeholder secrets released by the gateway only in a configured header to matching HTTPS hosts. Mounts only the start directory (same absolute path); refuses home/SSH-agent mounts. Self-declared non-goals/gaps: "not a hardened container-escape boundary", destination not content policy, non-80/443 ports skip proxy and log, SSH pushes not logged, secrets without release rule hold real values, MCP/skill governance is a roadmap goal. Agent list varies by source (🟡).
* **Docker Sandboxes (`sbx`)** 🟢 — closed-source (🟠 Warski's characterisation; no license on Docker pages). Micro-VM per agent with own kernel and private Docker Engine; host proxy enforces TCP egress policy, UDP/ICMP off; credentials injected as headers by host proxy, never in the VM; mountless / direct / clone workspace modes. Local free, cloud $0.07–$1.12/h. Gaps: SSH agent forwarding on by default, local stdio MCP servers run on host, direct mount exposes Git hooks/CI config. Org policy tier "Docker AI Governance" 🟠 (search snippet only).
* **Anthropic sandbox-runtime (`srt`)** 🟢 — Apache-2.0, "Beta Research Preview". OS-level (bubblewrap / Seatbelt; Windows alpha), no container; the Claude Code Bash-tool sandbox as a reusable CLI/library. Default-deny network via host HTTP/SOCKS proxy; reads allowed, writes denied by default. Credential `mask` mode (sentinel + proxy substitution) and `deny` mode — 🟡 from the partially-summarised part of the README.
* **VirtusLab Sandcat** 🟢 — Apache-2.0 Docker/devcontainer setup; all traffic via WireGuard into a transparent mitmproxy with allow/deny lists; placeholder secret substitution, rejected for non-allowed hosts; 1Password integration. No Docker-in-sandbox. Attribution discrepancy SoftwareMill vs VirtusLab 🟠.
* **Matchlock** 🟠 — single secondary source (VirtusLab blog, Feb 2026, v0.1.6). MIT, Go CLI; Firecracker (Linux) / Virtualization.framework (macOS) micro-VMs; deny-by-default egress with `--allow-host`; placeholder secrets bound to a host; COW filesystem discarded on exit.
* **agent-sandbox / `agentbox`** 🟢 — MIT, early-stage. Docker + mitmproxy policy sidecar (method/path rules) + iptables; proxy-side secret injection, host secrets mounted only into the proxy; minimal mounts; devcontainer for VS Code/JetBrains. Self-described "best-effort sandboxing".
* **OpenSandbox** 🟢 — Apache-2.0, AAIF project from Alibaba's org; server + multi-language SDK platform on Docker/Kubernetes; container, Kata, PeerPods or Firecracker runtimes; per-sandbox egress policy; Credential Vault with outbound TLS credential injection. Self-reported benchmark; acknowledged signing/provenance gap.

## Cross-cutting findings

* A common pattern across all tools: **credentials never enter the sandbox** — the agent sees a placeholder (Enclave, Sandcat, Matchlock, srt `mask`) or nothing (Docker sbx, agentbox, OpenSandbox), and a proxy outside the sandbox adds the real value only on requests to an approved host. This narrows the "agent needs real credentials" gap in `src/security.md`: a stolen placeholder is worthless off the allow-list — but the agent can still *use* the credential against the approved host.
* Every tool's egress control is destination-based (domain / SNI); only agentbox and srt (experimental) add request-level rules. The "allow-list is itself an exfiltration channel" caveat stands for all of them.
* MCP servers remain a gap: Docker runs local stdio MCP on the host; Enclave's MCP governance is a goal.

## Corrections / discrepancies flagged

* Enclave rootless Docker: InfoWorld says supported, project README says not — README followed.
* Sandcat: linked as SoftwareMill in the Matchlock blog, VirtusLab-copyrighted in its repo.
* srt latest version differs across listings (0.0.49 / 0.0.76 / 0.0.81).

## What this means for the book (suggestion)

Add a subsection under `src/security.md` § Workspace Containers mapping each tool's offering to the four threats (exfiltration, destructive writes, outward actions, supply chain) and the gaps in "Where the container does not help", cross-referencing the hosted primitives (E2B, Daytona, Modal, Coder, Northflank) already covered in `src/local-models.md` § Agent Sandboxes rather than repeating them. Research Notes for Matchlock (single secondary source), Docker sbx license and governance tier, and the Sandcat attribution.
