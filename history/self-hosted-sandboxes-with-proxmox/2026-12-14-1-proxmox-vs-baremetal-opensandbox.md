# 2026-12-14 — run 1 — proxmox-vs-baremetal-opensandbox

Live log, written during the run.

## Triggering request

> Regarding the self-hosted-sandboxes-with-proxmox.md chapter in `special-use-cases`, I wonder if using proxmox for sandboxing makes sense atoll compared to e.g. running OpenSandbox on multiple baremetal devices.

followed (after an initial answer drawing on the existing 2026-12-13 notes, which proposed a "Do you need Proxmox at all?" section and a research pass) by:

> Sounds good, BUT I don't want to mix the changes from this task with the changes resulting from the parallel running agent. Please create a dedicated changeset for all resulting changes and stage the changes on that changeset.

The run is therefore done in a separate git worktree on branch `proxmox-vs-baremetal-opensandbox`; all changes are staged there, not committed.

## Scope targeted

`src/special-use-cases/self-hosted-sandboxes-with-proxmox.md` — a possible new section comparing Proxmox-based sandboxing with micro-VM sandbox platforms (OpenSandbox and alternatives) on dedicated bare-metal nodes, plus an extra branch in the "Choosing an option" decision diagram.

## Seeded from

* Explicit subtopics derived from the preceding conversation answer (no source URL).
* Prior notes consulted as context:
  * `notes/2026-12-13-1-self-hosted-sandboxes-with-proxmox-proxmox-sandbox-deep-research/`
  * `notes/2026-12-13-1-security-agent-sandbox-tools/` (OpenSandbox section)
* Chapters consulted: `src/special-use-cases/self-hosted-sandboxes-with-proxmox.md`, `src/security.md` § Sandbox tools.

## Subtopics carried into research

1. OpenSandbox multi-node deployment requirements (Kubernetes, runtimes, KVM, Docker single-host mode, server/SDK architecture, maturity)
2. Operational cost of a bare-metal micro-VM fleet vs Proxmox (K8s operations, upgrades, monitoring, backup)
3. Bare-metal alternatives to OpenSandbox for multi-node fleets (E2B self-hosting/Embed, Matchlock, Kata on Kubernetes, Firecracker-based schedulers)
4. Performance and density: micro-VM on bare metal vs VM per agent
5. Decision criteria: when a hypervisor platform like Proxmox is still the better choice (shared hardware, full-OS agents, small scale)

## Output locations

* Research record: `notes/2026-12-14-1-self-hosted-sandboxes-with-proxmox-proxmox-vs-baremetal-opensandbox/` (raw + summary pair).
